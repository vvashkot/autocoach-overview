# AutoCoach

**The fitness app that negotiates with your calendar so you don't have to.**

AutoCoach is a native iOS app that uses on-device AI to generate personalized workouts, coach users through sessions with voice guidance, and adapt to their real-world schedule — all while keeping personal data private by design.

<!-- ![AutoCoach Hero](assets/hero.png) -->

---

## The Problem

Most fitness apps treat schedules as an afterthought. They hand you a rigid 12-week plan and guilt-trip you when life gets in the way. The result: most users churn within two weeks.

AutoCoach starts from a different thesis: **"Permission to be Human."** Instead of demanding compliance, the app reads your calendar, finds realistic windows, and builds workouts that fit — then adapts when plans change.

---

## How It Works

```
┌──────────────┐     ┌───────────────────┐     ┌────────────────┐
│   Calendar    │────▶│  Conflict Engine   │────▶│  Slot Finder   │
│  (EventKit)  │     │  (on-device only)  │     │  (15-min grid) │
└──────────────┘     └───────────────────┘     └───────┬────────┘
                                                        │
                     ┌───────────────────┐              │
                     │  Coach Interview   │◀────────────┘
                     │  (state machine)   │
                     └────────┬──────────┘
                              │
               ┌──────────────▼──────────────┐
               │   On-Device AI Generation    │
               │  (Apple Intelligence / @Generable) │
               └──────────────┬──────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
   ┌─────────────┐   ┌──────────────┐   ┌──────────────┐
   │   Warm-Up   │   │  Main Work   │   │  Cool-Down   │
   │    Block     │   │    Block     │   │    Block     │
   └─────────────┘   └──────────────┘   └──────────────┘
```

1. **Calendar scan** — EventKit reads the user's schedule and filters to blocking events (skips all-day, birthdays, free/tentative). AutoCoach sees "Busy 2–3 PM," never "Therapy appointment."
2. **Slot negotiation** — A 15-minute-grid algorithm finds open windows between 6 AM and 10 PM, preferring today. If a conflict arises, it suggests the next gap instead of canceling.
3. **Coach interview** — A conversational state machine gathers three inputs (Frequency, Duration, Physical State) before generating anything. No premature plans.
4. **Workout generation** — On-device Apple Intelligence produces structured, type-safe workouts via `@Generable` — no JSON parsing, no network round-trip for the core flow.
5. **Live session** — Audio-first workout player with voice cues, rest timers, set tracking, and inline editing. Works fully offline.

---

## Technical Highlights

### On-Device AI with Structured Output

AutoCoach runs workout generation and coaching entirely on-device using Apple's Foundation Models framework (iOS 26+). The key architectural choice: **`@Generable` types replace JSON parsing entirely.**

```swift
// The AI returns structured Swift types directly — no serialization layer
@Generable
struct GenerableWorkout {
    var blocks: [GenerableBlock]
    var estimatedDuration: Int
    var coachNotes: String
}
```

Responses stream token-by-token to the UI via `session.streamResponse(to:generating:)`, so users see the workout build in real time. Separate `LanguageModelSession` instances isolate conversation context from tool-enabled flows, and sessions reset on personality change to prevent context drift.

### CoreML Weight Prediction with Safety Rails

A `SmartWeightPredictor` CoreML model suggests progressive overload targets based on workout history. Since it was trained on a small dataset (N=55, primarily kettlebell exercises), the system wraps predictions in multiple safety layers:

| Guard | Rule |
|-------|------|
| Bounds check | 5–500 lbs allowed |
| Max jump | 15% increase per session |
| Training set check | Falls back to rule-based logic for unknown exercises |
| Monitoring | Tracks ML vs. fallback usage rate; alerts when fallback > 50% |

This "trust but verify" approach lets the model improve over time while never suggesting something dangerous.

### Calendar Privacy Model

Calendar integration follows a strict **free/busy-only** contract:

- `isBlockingEvent()` filters out all-day events, birthday calendars, and free/tentative availability
- Only time slots (not event titles or details) reach the AI layer
- A `privacyNotice.md` prompt template reinforces the boundary in every AI interaction
- Every calendar-adjacent UI element displays a shield icon with "Parsed locally on device"

The PRD captures it simply: *"AutoCoach sees 'Busy', not 'Therapy'."*

### Conversational State Machine

The chat workflow is modeled as a 10-state finite machine (`ChatWorkflowManager`) that enforces the "Rule of 3" — the coach must gather Frequency, Duration, and Physical State before offering to generate a plan.

```
idle → interviewing → injuryAssessment → readyToBuild
  ↓                                          ↓
awaitingGoals → awaitingEquipment → awaitingDuration → generating
                                                          ↓
                                              verifyingPlan → generatingPlan
```

Phase detection uses whole-word regex matching (`\b` boundaries) to avoid false positives like "arm" in "warmup." A `WorkoutFlowToken` (RAII pattern) guarantees cleanup — when the token deallocates, the workflow resets regardless of how the flow ended.

### Prompt Engineering Architecture

Prompts are versioned Markdown templates (`Prompts/` directory) loaded and cached at startup:

| Template | Purpose |
|----------|---------|
| `generateWorkout.md` | Structured workout generation |
| `coachDialogue.md` | Conversational coaching with personality |
| `generatePlan.md` | Multi-week progressive programs |
| `weeklyRetro.md` | End-of-week reflection and adaptation |
| `postWorkoutFeedback.md` | RPE-driven next-session adjustments |
| `suggestProgression.md` | Weight/rep progression logic |
| `weeklyAdjust.md` | Mid-week plan modifications |
| `privacyNotice.md` | Privacy boundary reinforcement |

Prompts are prewarmed at launch via `Task.detached(priority: .utility)` with single-flight loading to prevent duplicate work. Cache invalidation triggers when equipment selections change.

### Four Coach Personalities

Each personality (`supportive`, `drillSergeant`, `analytical`, `snarky`) carries its own:

- System prompt instructions with explicit GOOD/FORBIDDEN example phrasing
- Greeting openers and data confirmation styles
- 12+ voice callout variants (workout start, set complete, rest prompts, etc.)
- Accent color and icon for UI theming

The personality system follows the product's core UX rule: **the AI is a partner, never a judge.** Even the Drill Sergeant persona uses challenge-based language, not shame.

### Audio-First Workout UX

The workout player is designed for the gym floor — phone in pocket, earbuds in:

- `VoiceManager` uses `AVSpeechSynthesizer` with `.ambient` + `.mixWithOthers` so coaching plays over music
- Distinct audio signatures for Start, Rest, and Halfway events
- 3-2-1 countdown transitions between exercises
- Large-typography UI for glanceable progress
- AI-generated context-aware voice callouts when Apple Intelligence is available, with personality-specific fallbacks when it's not

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    SwiftUI Views                     │
│  HomeView · WorkoutView · ChatView · PlansView       │
└──────────────────────┬──────────────────────────────┘
                       │ @Environment / @Observable
┌──────────────────────▼──────────────────────────────┐
│                     AppModel                         │
│              (global app state hub)                   │
└──┬──────────┬───────────┬───────────┬───────────────┘
   │          │           │           │
   ▼          ▼           ▼           ▼
┌────────┐ ┌──────────┐ ┌─────────┐ ┌──────────────┐
│ Found. │ │ Calendar │ │  Voice  │ │   SwiftData  │
│ Models │ │ Manager  │ │ Manager │ │  + CloudKit  │
│Service │ │(EventKit)│ │  (AVF)  │ │              │
└────────┘ └──────────┘ └─────────┘ └──────────────┘
```

- **100% Swift / SwiftUI** — no UIKit bridges, no third-party UI libraries
- **SwiftData + CloudKit** for persistence and cross-device sync
- **Service layer** with dedicated managers for AI, calendar, voice, and data
- **Async/await** throughout — no completion handler chains
- **Prompt templates as Markdown files** — version-controlled, cacheable, testable independently

---

## Product Design

### UX Philosophy

AutoCoach's UX is built around four phases, each designed to reduce friction:

| Phase | Goal | Key Moment |
|-------|------|------------|
| **Onboarding** | Build trust instantly | Show calendar blocks *before* asking for permission — prove the value first |
| **Planning** | Negotiate, don't dictate | "Found a gap at 6:30 PM" instead of "Your workout is at 6:30 PM" |
| **Working Out** | Audio-first, glanceable | Large type, voice cues, phone stays in pocket |
| **Recovery** | Adapt, don't punish | Post-workout RPE drives next session; weekly retro celebrates consistency |

### Language Rules

The app enforces tone at every layer — from prompt templates to error messages:

| Instead of... | AutoCoach says... |
|---------------|-------------------|
| "You missed your workout" | "Let's find another time" |
| "Network Error 404" | "Whoops, I lost connection" |
| "Invalid input" | "Let me ask that differently" |
| "Failed to generate" | "Give me another moment" |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| UI | SwiftUI, Swift Charts |
| AI | Apple Foundation Models (`@Generable`), CoreML |
| NLP | NaturalLanguage framework (exercise normalization) |
| Persistence | SwiftData + CloudKit sync |
| Calendar | EventKit (read-only, on-device) |
| Audio | AVFoundation (speech synthesis) |
| Auth | Firebase Authentication |
| Analytics | Firebase Analytics |
| CI | Xcode Cloud (`ci_scripts/`) |

---

## Screenshots

> Screenshots coming soon. The app features a dark-mode-first design with an orange accent palette, large workout typography, and card-based layouts.

<!--
| Home | Workout | Coach Chat |
|------|---------|------------|
| ![Home](assets/home.png) | ![Workout](assets/workout.png) | ![Chat](assets/chat.png) |
-->

---

## Status

AutoCoach is in active development as a personal project. It is not open source — this repository exists to document the architecture, design decisions, and engineering approach.

---

## Author

Built by [Charlie Anderson](https://github.com/charlieanderson)

---

*"The best workout plan is the one you actually do."*
