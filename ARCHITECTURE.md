# Architecture Deep Dive

This document covers the key engineering decisions behind AutoCoach in more detail.

---

## System Overview

AutoCoach is a native iOS app (Swift/SwiftUI, iOS 26+) that generates and delivers personalized workouts using on-device AI. The architecture prioritizes three constraints:

1. **Privacy** — personal data (calendar events, health metrics) never leaves the device
2. **Offline capability** — the core workout flow works without a network connection
3. **Adaptability** — every component is designed to adjust to changing user context

---

## On-Device AI Layer

### Why On-Device?

The original architecture used Anthropic's Claude API for workout generation. The migration to Apple's Foundation Models framework was driven by:

- **Latency**: Eliminating a network round-trip for the primary user action (generating a workout)
- **Privacy**: Calendar context and workout history stay on-device entirely
- **Cost**: No per-token API costs for the core feature
- **Offline**: Workout generation works in airplane mode

### @Generable: Structured Output Without Parsing

The Foundation Models framework's `@Generable` macro is the linchpin of the AI layer. Instead of asking the model for JSON and parsing it, we define Swift types that the model populates directly:

```swift
@Generable struct GenerableWorkout { ... }
@Generable struct GenerableCoachResponse { ... }
@Generable struct GenerableWeeklySummary { ... }
```

This eliminates an entire class of bugs (malformed JSON, missing fields, type mismatches) and lets the compiler enforce the contract between the AI and the rest of the app. There are 15+ `@Generable` types in the codebase.

### Session Management

The AI layer maintains separate `LanguageModelSession` instances for different contexts:

- **Conversation sessions** — retain chat history for multi-turn coaching
- **Tool-enabled sessions** — have access to calendar and workout data via function calling
- **One-shot sessions** — for isolated tasks like voice callout generation

Sessions reset when the user changes their coach personality to prevent tone leakage across personas.

### Streaming UX

Workout generation streams token-by-token:

```swift
let stream = session.streamResponse(to: prompt, generating: GenerableWorkout.self)
for try await partial in stream {
    // UI updates incrementally as the workout builds
}
```

This gives the user immediate visual feedback — exercises appear one by one rather than after a loading spinner.

---

## State Machine: Chat Workflow

### The Problem

A naive chatbot approach (send message → get response) breaks down for structured tasks like building a workout plan. The AI needs specific information before it can generate something useful, but users communicate in unpredictable order.

### The Solution

`ChatWorkflowManager` models the conversation as a finite state machine with 10 states:

```
                    ┌─────────────────────────┐
                    │          idle            │
                    └─────┬───────────┬───────┘
                          │           │
              ┌───────────▼──┐   ┌────▼──────────┐
              │ interviewing │   │ awaitingGoals  │
              └───────┬──────┘   └────┬───────────┘
                      │               │
           ┌──────────▼─────┐  ┌──────▼───────────┐
           │injuryAssessment│  │awaitingEquipment  │
           └──────────┬─────┘  └──────┬───────────┘
                      │               │
              ┌───────▼──────┐ ┌──────▼───────────┐
              │ readyToBuild │ │awaitingDuration   │
              └──────────────┘ └──────┬───────────┘
                                      │
                              ┌───────▼──────┐
                              │  generating  │
                              └───────┬──────┘
                                      │
                            ┌─────────▼────────┐
                            │  verifyingPlan   │
                            └─────────┬────────┘
                                      │
                            ┌─────────▼────────┐
                            │ generatingPlan   │
                            └──────────────────┘
```

### The Rule of 3

The coach enforces a minimum information threshold: it must collect **Frequency**, **Duration**, and **Physical State** before offering to generate a plan. This is tracked via a `WorkoutRequestBuffer` that exposes an `isComplete` / `isPlanComplete` check.

The system prompt includes: *"NEVER include [GENERATE_PLAN:N] until you have Frequency, Duration, AND Physical State."*

### Phase Detection

`CoachPromptBuilder.detectPhase()` classifies each user message into conversation phases (`greeting`, `clarifyingInjury`, `readyToBuild`, `postPlan`) using regex with `\b` word boundaries. This prevents false positives — "warmup" doesn't trigger injury detection for "arm."

### RAII Cleanup

A `WorkoutFlowToken` ensures the workflow resets regardless of how a generation flow ends (success, error, cancellation). The token's `deinit` calls `resetWorkflow()`, borrowing the RAII pattern from C++ for Swift's ARC-based lifecycle.

---

## Calendar Integration

### Privacy Architecture

The calendar system follows a **free/busy-only** contract:

```
┌──────────────┐     ┌────────────────────┐     ┌──────────────┐
│  User's Real │     │   isBlockingEvent  │     │  Time Slots  │
│   Calendar   │────▶│    (filter layer)  │────▶│  (no titles, │
│              │     │                    │     │  no details) │
└──────────────┘     └────────────────────┘     └──────────────┘
```

`isBlockingEvent()` applies four filters:
1. Skip all-day events (conferences, holidays — not time-blocking)
2. Skip birthday calendar events
3. Skip events marked as `.free` or `.notSupported` availability
4. Only pass through events that genuinely block the time slot

The result: the AI layer receives a list of busy time ranges. It never sees event titles, attendees, locations, or notes.

### Slot Finding Algorithm

`findNextAvailableSlots()` operates on a 15-minute grid between 6 AM and 10 PM:

1. Ceil current time to the next 15-minute boundary
2. Walk the grid forward, checking each slot against cached busy ranges
3. Prefer today's remaining slots before moving to tomorrow
4. Return the first N available windows that fit the requested duration

Scheduled workouts are created as EventKit events with a 15-minute pre-alarm reminder.

---

## Prompt Engineering

### Template Architecture

Prompts live in `Prompts/*.md` — Markdown files versioned alongside the code. This enables:

- **Code review** of prompt changes in PRs
- **Independent testing** of prompts without app builds
- **Caching** — prompts are loaded once at startup and cached in memory

### Prewarm Strategy

At app launch, `prewarmPrompts()` loads all 6 core templates on a background thread:

```swift
Task.detached(priority: .utility) {
    await promptCache.prewarm(["generateWorkout", "coachDialogue", ...])
}
```

A single-flight mechanism (`_promptLoadTasks` dictionary) prevents duplicate loads if multiple callers request the same prompt simultaneously.

### Personality Injection

Each of the 4 coach personalities provides a `systemPromptInstructions` block that's injected into every prompt. These include explicit examples:

- **GOOD**: "Life happens. Let's adjust." (Supportive)
- **FORBIDDEN**: "You failed to complete your workout." (All personalities)

The personality also controls voice callout variants — the Drill Sergeant says "Drop and give me twenty!" where the Supportive coach says "Great work, take your time."

---

## Data Layer

### SwiftData + CloudKit

All persistence uses SwiftData with CloudKit sync enabled:

- `SDWorkout`, `SDExercise`, `SDSetLog` — workout history with full rep/weight detail
- `SDUserProfile` — goals, equipment, personality preferences
- `SDWorkoutPlan`, `SDPlannedWorkout` — multi-week progressive programs
- `SDChatSession`, `SDChatMessage` — conversation history
- `SDEquipmentItem` — detailed equipment inventory

Relationships use `.cascade` delete rules to prevent orphaned records. All properties are optional for CloudKit compatibility.

### Migration Strategy

The data layer handles backward compatibility through computed properties:

- `resolvedEquipmentItems` migrates a legacy `[String]` equipment array to the newer `SDEquipmentItem` relationship
- `CoachPersonality.from(legacyString:)` maps old personality strings to the current enum

---

## Audio System

### Design Constraint

The workout player must work with the phone in a pocket and earbuds in. This drives several decisions:

- **`.ambient` audio category with `.mixWithOthers`** — coach voice plays over the user's music instead of interrupting it
- **Distinct audio signatures** — Start, Rest, and Halfway events have different tonal patterns so users can distinguish them without looking
- **3-2-1 countdown** — spoken countdown before each new exercise gives time to get into position

### Callout Generation

When Apple Intelligence is available, `VoiceManager` generates context-aware callouts:

```
"Nice work on those goblet squats — 3 sets down. 
 Take 90 seconds, then we're moving to Romanian deadlifts."
```

When it's not available (offline, older device), `getPersonalityFallback()` provides pre-written callouts for 12+ event types, varied by personality.

---

## Testing & CI

- **Xcode Cloud** runs builds via `ci_scripts/`
- **StoreKit testing** via `Subscriptions.storekit` configuration
- Unit tests in `AutoCoachTests/`, UI tests in `AutoCoachUITests/`
