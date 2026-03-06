# Solfège + Cello Practice App - Product and Build Plan

## 1. Product Goal

Build a web app that helps children learn and practice **solfège through cello playing**, starting with beginner-to-early-intermediate players who already touch the instrument but lack structured ear training, pitch recognition, rhythm reading, and note-to-fingerboard mapping.

This is not just a generic music quiz app with a cello skin on top. If you build it that way, it will be shallow and forgettable.

The real value is combining four things in one loop:

1. **See** - notes, intervals, rhythms, fingerboard positions, strings
2. **Hear** - reference pitch, melodic patterns, rhythm playback
3. **Sing** - solfège syllables before playing
4. **Play on cello** - validate pitch/rhythm against the actual instrument

That loop is the product.

---

## 2. Product Thesis

Most music learning apps split into separate silos:

- ear training
- sight reading
- instrument practice
- teacher-led assignments

For a child learning cello, that separation is inefficient.

A stronger product connects:

- **solfège syllable** -> `Do Re Mi`
- **written note** -> staff position
- **cello fingering** -> string + finger
- **heard sound** -> pitch target
- **performed sound** -> microphone input + feedback

The app should help the learner build a mental bridge between abstract music reading and physical cello execution.

---

## 3. Primary User

### Initial target
A child around your daughter’s level:
- learns cello with a teacher
- may read some notes but not confidently
- lacks structured solfège training
- needs short, motivating, game-like practice
- benefits from visual clarity and immediate feedback

### Secondary user
A parent who:
- wants guided practice at home
- is not necessarily a trained musician
- needs clear progression and easy setup

### Future users
- violin / viola / double bass students
- piano students
- general beginner musicians

---

## 4. Core User Problems

### For the child
- Solfège feels abstract and boring
- Hard to connect written notes to cello strings/fingers
- Pitch accuracy is unclear without a teacher present
- Rhythm practice is frustrating
- Practice lacks structure and motivation

### For the parent
- Hard to know what to practice
- Hard to tell if the child is playing correctly
- Practice sessions drift or become repetitive
- No clean progression path

### Strategic insight
If you only build exercises, you built homework.
If you build **clear progression + instant feedback + tiny wins**, you built an actual product.

---

## 5. Product Principles

1. **Cello-first**, not “generic music app with cello added later”
2. **Short sessions** - 5 to 10 minutes should feel meaningful
3. **Immediate feedback** - every interaction should teach
4. **Progressive complexity** - avoid dumping full music theory early
5. **Audio-first UX** - hearing and reproducing matter more than text explanations
6. **Child-friendly but not childish**
7. **Parent-operable** - setup must be simple
8. **Teacher-compatible** - future feature, but architecture should allow teacher-assigned lessons

---

## 6. Core Learning Pillars

The app should be organized around these pillars:

### A. Pitch and solfège recognition
The learner hears or sees a note and identifies / sings / plays it.

### B. Cello note mapping
The learner understands:
- which string
- which finger
- where the note sits on the staff
- how it sounds

### C. Rhythm literacy
The learner claps, taps, counts, or plays simple rhythms.

### D. Ear-to-instrument transfer
The learner hears a note or pattern and reproduces it on cello.

### E. Reading-to-playing transfer
The learner sees notes on a staff and plays them correctly.

---

## 7. MVP Scope

Do not try to build “Duolingo for music” in v1. That’s fantasy thinking. The MVP should prove one thing:

> A child can use the app independently to improve note recognition and basic cello pitch matching through short guided exercises.

### MVP modules

#### 1. Onboarding
- Parent creates account
- Adds child profile
- Chooses instrument: cello
- Chooses level: absolute beginner / beginner / early reader
- Quick microphone test
- Optional tuning reference setup

#### 2. Practice Home
- “Start today’s practice”
- “Continue last lesson”
- Progress streak
- XP / stars / badges if useful, but not dominant

#### 3. Note Explorer
Interactive screen showing:
- note on staff
- solfège name
- letter name
- cello string + finger
- playback audio
- optional fingerboard visualization

Initial scope:
- open strings
- first finger notes
- maybe low second / high second later

#### 4. Listen and Identify
Exercises:
- hear a note, choose solfège
- hear a note, choose staff note
- hear a note, choose correct cello position

#### 5. Sing Then Play
Flow:
- app plays note
- child sings solfège
- child plays on cello
- app checks approximate pitch match

For MVP, you can skip singing analysis and only analyze cello pitch.
But the UX should still encourage singing first.

#### 6. Play the Note
Flow:
- app shows note
- child plays it
- app checks:
  - pitch
  - sustain stability
  - maybe attack timing later

#### 7. Simple Rhythm Practice
- clap or tap rhythm
- later transfer rhythm to open-string bowing
- start with quarter, half, whole, paired eighths

#### 8. Lesson/Level Progression
A basic path:
- open strings
- first finger notes
- note pairs
- short note sequences
- very short melodies

#### 9. Parent Dashboard
Basic version only:
- sessions completed
- notes practiced
- accuracy trend
- areas needing work

---

## 8. Non-MVP Features to Defer

These are attractive distractions. Park them.

- full sheet music library
- real-time multiplayer
- teacher portal
- AI-generated full curriculum
- advanced bow tracking from camera
- detailed vibrato / tone-quality analysis
- recording studio features
- social feed
- marketplace
- multi-instrument support in v1
- elaborate 3D cello model

You are building an educational loop, not a science fair demo.

---

## 9. Feature Breakdown in Detail

## 9.1 Onboarding

### Goals
- get the child into practice fast
- calibrate microphone input
- choose learning level
- set expectations for session length

### Screens
1. Welcome
2. Parent account / auth
3. Child profile creation
4. Instrument selection
5. Skill level
6. Microphone permission
7. Audio calibration
8. Ready screen

### Data captured
- child name
- age range
- instrument
- level
- preferred notation language
- session duration preference
- whether solfège style is movable-do or fixed-do

### Important product decision
Pick one solfège system first.
For an MVP, **fixed-do or simple note+solfège pairing** is easier.
If you try to support every pedagogy from day 1, you’re already bloating the product.

---

## 9.2 Note Explorer

### Purpose
A sandbox for learning notes before assessment.

### UI areas
- staff view
- cello string/finger diagram
- solfège label
- letter note label
- audio playback button
- previous / next note controls
- “practice this note” CTA

### Example note card
- Note: D
- Solfège: Re
- String: D string open
- Fingering: open
- Staff position: specific line/space
- Audio examples:
  - pure tone / piano reference
  - cello reference

### Future enhancement
Toggle between:
- staff only
- fingerboard only
- both

---

## 9.3 Listening Exercises

### Exercise types
1. Hear a note -> choose solfège
2. Hear a note -> choose staff note
3. Hear a note -> choose string/finger
4. Hear two notes -> identify higher/lower
5. Hear short pattern -> pick matching notation

### Mechanics
- 3-option multiple choice for children at low levels
- instant correction
- replay allowed
- small explanation after errors

### Content sequencing
Start with tiny note sets:
- C, D, E
- then add G, A
- expand gradually

This matters. If you present the whole range at once, you’re not challenging the child, you’re sabotaging them.

---

## 9.4 Play Detection

### MVP goal
Detect whether the played cello note approximately matches the expected target pitch.

### What to detect
- fundamental frequency
- whether note is within tolerance
- how stable the pitch is over a short sustained window

### Suggested rules
- ignore very short attacks at first
- require 500-1000 ms stable sustain
- accept within a cents tolerance band
- show “too high”, “too low”, or “good”

### UX feedback
- green if close enough
- upward/downward indicator for intonation correction
- short audio confirmation after success

### Technical caution
Cello pitch detection is noisy. Bow attacks, room noise, overtones, and beginner tone instability will mess with simplistic logic.

So do not pretend this is trivial. Architect for iterative improvement.

---

## 9.5 Rhythm Module

### MVP rhythm features
- visual rhythm cards
- tap-the-rhythm
- clap-the-rhythm
- open-string bow rhythm imitation

### Concepts
- whole note
- half note
- quarter note
- paired eighths
- rests later

### Validation
Start with simple tap timing validation.
Do not start with full audio onset detection for bowed rhythm unless you enjoy debugging false negatives.

---

## 9.6 Guided Lessons

### Lesson structure template
Each lesson should have:
1. warmup
2. introduce concept
3. guided examples
4. assessment
5. reward + summary

### Example lesson
**Lesson: Open D and Open A**
- hear D and A
- identify which is higher
- see both on staff
- play D
- play A
- short rhythm on open strings
- finish with mini melody

### Session duration
Target:
- 5 min default
- 10 min extended
- optional free practice

---

## 9.7 Progression System

### Trackable dimensions
- note recognition
- pitch matching
- rhythm timing
- lesson completion
- consistency / streaks

### Leveling model
Use mastery thresholds, not pure completion.

Example:
- “Note recognized correctly 8 of last 10 attempts”
- “Pitch matched within tolerance in 7 of last 10 attempts”

### Why this matters
Completion-based progress is fake progress.
Mastery-based progression is harder to build, but it produces actual educational value.

---

## 10. Curriculum Design

## 10.1 Suggested first curriculum sequence

### Phase 1 - Open strings
- C, G, D, A recognition
- low/high comparison
- open string mapping
- simple rhythm on open strings

### Phase 2 - First finger notes
Depending on pedagogy:
- E on D string
- B on A string
- etc.

### Phase 3 - Small note sets
- 2 to 4 notes per lesson
- staff reading + playing

### Phase 4 - Short melodic fragments
- 2 to 4 notes in sequence
- call-and-response

### Phase 5 - Basic interval feel
- step up / down
- repeated note
- skip

## 10.2 Content model per concept
Each concept should have:
- explanation
- demo
- drill
- assessment
- review scheduling

This is where spaced repetition can help later.

---

## 11. Game Design Layer

Use game design carefully. Most “gamification” is decorative nonsense.

### Good game mechanics
- short streaks
- visible progress bar
- star rating per lesson
- unlocks tied to mastery
- collectible practice themes or avatars
- daily mini-goal

### Bad game mechanics
- noisy reward spam
- manipulative timers
- tons of currencies
- irrelevant cosmetics too early

### Suggested MVP rewards
- stars
- badges for consistency
- unlock next melody/theme after mastery

---

## 12. Technical Architecture

## 12.1 Suggested web stack

Given your background, a practical stack:

- **Frontend framework**: Next.js or TanStack Start
- **Language**: TypeScript
- **UI**: Tailwind CSS + shadcn/ui
- **State**: Zustand or TanStack Query + local UI state
- **Backend**: Supabase initially
- **Database**: Postgres via Supabase
- **Auth**: Supabase Auth
- **Storage**: Supabase Storage
- **Audio analysis**: browser Web Audio API + custom pitch detection layer
- **Charts / progress**: Recharts
- **Content definitions**: JSON/MDX/config-driven curriculum
- **Testing**: Vitest + Testing Library + Playwright
- **Deployment**: Vercel
- **Analytics**: PostHog or Plausible
- **Error monitoring**: Sentry

### My recommendation
Use **TanStack Start + TypeScript + Tailwind + shadcn/ui + Supabase** if you want architectural flexibility and better alignment with your current stack preferences.

Use **Next.js** only if you want the shortest path with broad ecosystem defaults.

---

## 12.2 High-level architecture

```text
Client App
├─ Practice UI
├─ Audio Capture Layer
├─ Pitch Detection Engine
├─ Lesson Engine
├─ Progress UI
└─ Offline/Local Cache

Backend / BaaS
├─ Auth
├─ User Profiles
├─ Child Profiles
├─ Curriculum Content
├─ Practice Session Records
├─ Attempt Results
└─ Progress / Mastery Aggregation
```

### Key subsystems
1. **Curriculum engine**
2. **Exercise runner**
3. **Audio engine**
4. **Scoring engine**
5. **Progress engine**
6. **Parent reporting**

---

## 13. Frontend App Structure

## 13.1 Suggested route map

```text
/
├─ /login
├─ /onboarding
├─ /dashboard
├─ /practice
│  ├─ /today
│  ├─ /lesson/:lessonId
│  ├─ /exercise/:exerciseId
│  └─ /summary
├─ /explore
│  ├─ /notes
│  ├─ /strings
│  └─ /rhythm
├─ /parent
│  ├─ /progress
│  ├─ /settings
│  └─ /profiles
└─ /admin
   ├─ /content
   └─ /curriculum
```

## 13.2 Suggested component taxonomy

```text
components/
├─ app-shell/
├─ lesson/
├─ exercise/
├─ music/
│  ├─ staff/
│  ├─ note-card/
│  ├─ fingerboard/
│  ├─ rhythm-display/
│  └─ tuner/
├─ audio/
├─ feedback/
├─ rewards/
└─ charts/
```

## 13.3 Suggested domain modules

```text
src/
├─ domains/
│  ├─ auth/
│  ├─ profiles/
│  ├─ curriculum/
│  ├─ lessons/
│  ├─ exercises/
│  ├─ audio/
│  ├─ pitch/
│  ├─ scoring/
│  ├─ progress/
│  └─ analytics/
```

---

## 14. Backend and Data Model

## 14.1 Core entities

### users
Parent account owner.

### child_profiles
Per child learner profile.

### instruments
Cello first, extensible later.

### lessons
Structured lesson definitions.

### exercises
Atomic exercise units.

### note_sets
Defined groups of notes per level.

### attempts
Each answer or play attempt.

### practice_sessions
A full session containing multiple attempts.

### mastery
Aggregated skill state per child per concept.

### rewards
Badges / unlocks.

---

## 14.2 Suggested schema sketch

```sql
users
- id
- email
- created_at

child_profiles
- id
- user_id
- name
- age_range
- instrument
- level
- solfege_mode
- created_at

curriculum_units
- id
- slug
- title
- type
- level
- metadata_json

lessons
- id
- unit_id
- slug
- title
- order_index
- estimated_minutes
- content_json

exercise_attempts
- id
- child_profile_id
- lesson_id
- exercise_type
- prompt_json
- response_json
- score
- accuracy
- feedback_json
- created_at

practice_sessions
- id
- child_profile_id
- started_at
- ended_at
- summary_json

mastery_records
- id
- child_profile_id
- skill_key
- mastery_score
- last_practiced_at
- needs_review_at

achievements
- id
- child_profile_id
- key
- unlocked_at
```

---

## 15. Curriculum Content Model

Keep lesson content config-driven.

That means lesson definitions should live in structured content files, not hardcoded inside React components.

## 15.1 Example lesson config

```json
{
  "id": "lesson-open-d-a",
  "title": "Open D and Open A",
  "estimatedMinutes": 6,
  "goals": [
    "Recognize D and A by sound",
    "Map both notes to cello strings",
    "Play both notes with stable pitch"
  ],
  "steps": [
    {
      "type": "intro-note",
      "notes": ["D4", "A4"]
    },
    {
      "type": "listen-identify",
      "noteSet": ["D4", "A4"],
      "rounds": 5
    },
    {
      "type": "play-note",
      "target": "D4",
      "rounds": 3
    },
    {
      "type": "play-note",
      "target": "A4",
      "rounds": 3
    },
    {
      "type": "rhythm-tap",
      "patternSet": ["quarter-quarter-half"]
    }
  ],
  "successCriteria": {
    "minAccuracy": 0.7
  }
}
```

This is important because AI-assisted development works better when content and logic are cleanly separated.

---

## 16. Audio and Pitch Detection Strategy

This is the hardest technical area. Treat it like a real engineering risk, because it is.

## 16.1 What the browser can do
With Web Audio API you can:
- capture microphone audio
- inspect time-domain buffers
- inspect frequency-domain data
- run pitch estimation algorithms client-side

## 16.2 Candidate pitch detection approaches
- autocorrelation
- YIN / CMNDF style algorithms
- existing JS libraries for pitch detection
- AudioWorklet-based streaming analysis

## 16.3 MVP recommendation
Start simple:
1. capture mic input
2. run frame-by-frame pitch estimation
3. smooth pitch values over a short time window
4. compare against expected target pitch

### Good enough MVP checks
- is the note roughly correct?
- is it too high or too low?
- was it sustained long enough?

### Do not overpromise
You are not measuring “beautiful cello tone” in v1.
You are checking approximate beginner intonation.

## 16.4 Audio pipeline sketch

```text
Microphone input
-> AudioContext
-> Analyzer / Worklet
-> Pitch estimator
-> Smoothing / confidence filter
-> Compare with target pitch
-> Feedback engine
-> Persist attempt result
```

## 16.5 Challenges
- room noise
- sibling background noise
- bow scrape
- unstable beginner sustain
- octave confusion
- harmonics / overtone dominance
- laptop mic quality variation

## 16.6 Product mitigation
- calibration step
- “quiet room” prompt
- require sustained note
- confidence threshold
- replay and retry UX
- allow manual “skip audio validation” mode for some exercises

---

## 17. Music Representation

You need a clean internal model.

## 17.1 Suggested note domain model

```ts
type NoteId = string;

type MusicalNote = {
  id: NoteId;
  midi: number;
  scientific: string;     // e.g. D4
  letter: string;         // D
  solfege: string;        // Re
  frequencyHz: number;
  instrumentPositions: Array<{
    instrument: "cello";
    string: "C" | "G" | "D" | "A";
    finger: "open" | "1" | "2-low" | "2-high" | "3" | "4";
    positionLabel?: string;
  }>;
  staff: {
    clef: "bass" | "tenor";
    lineOrSpaceIndex: number;
  };
};
```

## 17.2 Why this matters
If you hack this together with random note strings everywhere, future expansion will turn into garbage fast.

Model notes properly from the start.

---

## 18. UX Recommendations

## 18.1 UX style
- large tap targets
- minimal text
- strong audio cues
- obvious next step
- low cognitive load
- supportive error messaging

## 18.2 Feedback examples
Good:
- “A bit higher”
- “Try the D string again”
- “Nice - that matched”
- “Listen once more”

Bad:
- “Incorrect”
- “Pitch deviation exceeded threshold”
- “Attempt failed”

Do not expose engineering language to children.

## 18.3 Accessibility
- clear contrast
- optional dyslexia-friendly font
- captions for spoken instruction
- reduced-motion mode
- parent text separate from child text where useful

---

## 19. Design System Guidance

### Design direction
A calm, focused, slightly playful music-learning aesthetic.

### Suggested visual motifs
- warm wood-inspired tones for cello context
- clear pitch indicators
- card-based lessons
- music notation with clean spacing
- minimal clutter

### Avoid
- hyper-gamified casino UI
- cluttered dashboards
- too many decorative animations
- cramped notation rendering

---

## 20. External Libraries to Evaluate

These are categories, not commitments.

### Music notation rendering
- VexFlow
- abcjs
- OpenSheetMusicDisplay

### Audio / pitch utilities
- pitchfinder
- custom autocorrelation/YIN implementation
- Tone.js for playback, not primary analysis

### Charts
- Recharts

### Forms and validation
- React Hook Form
- Zod

### State and data
- TanStack Query
- Zustand

### Logging / analytics
- PostHog
- Sentry

### Recommendation
Prototype notation and pitch detection in isolation before locking your app architecture around them.

That is not optional. If you skip this, you’re guessing.

---

## 21. AI Usage Opportunities Inside the Product

Use AI where it creates leverage, not as glitter.

### Good AI use cases
- generate lesson variants from structured curriculum rules
- generate parent summaries
- suggest next practice set based on weak skills
- produce child-friendly encouragement copy
- assist with content authoring workflows

### Bad AI use cases
- fake “AI teacher” chat in MVP
- vague music explanations through LLM prompt spaghetti
- real-time pitch analysis via remote LLM calls
- replacing deterministic scoring with probabilistic nonsense

For the core learning loop, deterministic systems win.

---

## 22. Personalization Strategy

### Inputs for personalization
- age range
- level
- recent mistakes
- practiced note set
- session duration preference
- pace of progression

### Outputs
- recommended lesson
- targeted review cards
- weaker-note repetition
- easier/harder rhythm track

This can be rule-based at first.
Do not jump to ML just because you can.

---

## 23. Metrics and Product Success

## 23.1 Product metrics
- daily active practice users
- weekly retention
- average session length
- lesson completion rate
- exercise retry rate
- microphone setup completion rate

## 23.2 Learning metrics
- note recognition accuracy
- pitch matching improvement over time
- rhythm accuracy
- mastery progression speed
- review retention

## 23.3 Most important early metric
**Repeat practice sessions per week**
If the child does not come back voluntarily or with minimal prompting, the product is not yet compelling.

---

## 24. MVP Build Phases

## Phase 0 - Technical feasibility spikes
Before full app build, test the risky parts.

### Spike A - pitch detection in browser
- test cello open strings
- test first finger notes
- test noisy room
- test different microphones

### Spike B - note rendering
- render simple bass clef notes
- highlight target note
- animate lesson flow

### Spike C - lesson engine
- define config format
- render multiple exercise types from config

Deliverable:
- a small playground app
- clear technical decision notes

## Phase 1 - Foundation
- auth
- child profile
- app shell
- curriculum config system
- lesson player skeleton
- progress persistence

## Phase 2 - Core exercises
- note explorer
- listen and identify
- play note validation
- simple summary screen

## Phase 3 - Rhythm and progression
- tap rhythm
- mastery model
- daily practice path
- parent progress view

## Phase 4 - Polish
- onboarding improvements
- rewards
- analytics
- content expansion
- better feedback quality

---

## 25. Suggested 8-Week Delivery Plan

## Week 1
- product definition
- scope lock
- technical spikes for audio + notation
- pick stack and repo structure

## Week 2
- auth
- data model
- child profiles
- dashboard shell
- seed curriculum structure

## Week 3
- note explorer
- note domain model
- notation rendering
- audio playback references

## Week 4
- listen-and-identify exercises
- scoring
- persistence
- result UI

## Week 5
- microphone capture
- pitch detection MVP
- play-note exercise
- success/failure feedback

## Week 6
- lesson runner
- practice session summaries
- progress aggregation
- parent dashboard basics

## Week 7
- rhythm tapping module
- rewards/streaks
- better onboarding
- calibration flow

## Week 8
- testing
- analytics
- performance polish
- deploy alpha
- run practice with real child user

---

## 26. Testing Strategy

## 26.1 Unit tests
Test:
- note mapping logic
- scoring functions
- progression rules
- lesson config parsing
- mastery calculations

## 26.2 Integration tests
Test:
- onboarding flow
- lesson completion
- progress persistence
- retry logic

## 26.3 End-to-end tests
Use Playwright for:
- account creation
- child profile setup
- starting a practice session
- completing non-audio exercises

## 26.4 Audio testing strategy
Audio is messy.
You will need:
- recorded sample fixtures
- mocked pitch streams
- optional manual QA scenarios

Do not rely only on automated browser audio tests. That would be lazy and misleading.

---

## 27. Performance Considerations

- minimize heavy real-time re-renders during audio capture
- isolate audio analysis from UI thread where possible
- use AudioWorklet / worker strategy if needed
- lazy-load heavier notation or chart modules
- cache curriculum content
- support tablet and laptop use smoothly

---

## 28. Security and Privacy

This is a child-oriented product. Behave accordingly.

### Minimum requirements
- parent-owned accounts
- minimal child PII
- no unnecessary recordings stored
- explicit microphone permission flow
- clear privacy policy if public-facing
- secure auth and RLS if using Supabase

### Recommendation
Do not store raw audio in MVP unless there is a very clear benefit.
Store only analysis results and session metadata.

---

## 29. Risks and Mitigations

## Risk 1 - Pitch detection is unreliable
**Mitigation**:
- calibration
- sustained-note requirement
- confidence threshold
- limited note range
- fallback non-audio exercises

## Risk 2 - Curriculum is weak
**Mitigation**:
- validate with cello teacher input
- start tiny
- observe real child usage
- revise based on confusion points

## Risk 3 - App is educational but boring
**Mitigation**:
- short sessions
- instant feedback
- visible progress
- unlockable milestones
- musical mini-goals

## Risk 4 - Too much scope
**Mitigation**:
- one instrument
- one age band
- one practice loop
- ruthless feature cuts

## Risk 5 - Parent setup friction
**Mitigation**:
- fast onboarding
- simple mic test
- obvious lesson start
- no complex settings upfront

---

## 30. Recommended MVP Success Definition

The MVP is successful if:
1. a child can complete a 5-minute session mostly independently
2. the app correctly guides practice on a small note set
3. pitch feedback is useful often enough to help, not frustrate
4. parents can see simple progress
5. the child returns for repeated sessions

If you do not achieve that, adding AI glitter or extra features will not save the product.

---

## 31. Future Roadmap

## Near-term
- more cello positions and notes
- review scheduling
- short songs
- teacher mode
- tuning mode
- better rhythm engine

## Mid-term
- violin / viola support
- assignments from teacher
- duet/call-response modes
- melody playback and imitation
- adaptive lesson sequencing

## Long-term
- camera-assisted posture hints
- ensemble practice
- repertoire-linked exercises
- richer sound-quality analysis
- marketplace / teacher content packs

---

## 32. Concrete Repo Bootstrap Recommendation

## 32.1 Repo shape

```text
solfege-cello-app/
├─ apps/
│  └─ web/
├─ packages/
│  ├─ ui/
│  ├─ music-core/
│  ├─ curriculum/
│  ├─ audio-engine/
│  └─ types/
├─ supabase/
│  ├─ migrations/
│  └─ seed.sql
├─ docs/
└─ README.md
```

### Why this structure
Even if the initial app is small, separating music logic and curriculum early will keep the codebase from becoming a swamp.

## 32.2 Package responsibilities

### `music-core`
- note model
- intervals
- cello fingering map
- notation helpers
- scoring helpers

### `curriculum`
- lesson config
- level definitions
- exercise schemas

### `audio-engine`
- microphone capture abstraction
- pitch estimation
- smoothing/confidence filters
- note comparison logic

### `ui`
- reusable UI components
- lesson cards
- progress widgets
- music-specific visuals

---

## 33. Suggested Initial Backlog

## Epic 1 - Foundation
- initialize monorepo or app repo
- auth
- design system setup
- database schema
- seeded child profile / lessons

## Epic 2 - Music domain
- note dictionary
- cello fingerboard mapping
- solfège mapping
- notation rendering proof

## Epic 3 - Lesson system
- lesson JSON schema
- lesson runner
- exercise renderer
- summary screen

## Epic 4 - Audio validation
- mic permission flow
- pitch detection
- target matching
- retry UX

## Epic 5 - Progress system
- session persistence
- mastery scoring
- dashboard charts

## Epic 6 - Parent-facing polish
- onboarding
- settings
- simple reports

---

## 34. Prompt Package for Codex / AI Editor

Use prompts like these to keep generation focused.

## Prompt 1 - project bootstrap
```text
Create a production-grade TypeScript web app for a child-focused cello solfège trainer.
Use [chosen stack].
Architect the app around these domains:
- auth
- child profiles
- curriculum
- lesson runner
- exercises
- audio pitch detection
- progress tracking

Requirements:
- config-driven lesson definitions
- reusable music domain models
- clear separation between UI and learning logic
- testable modules
- accessible child-friendly UI
- parent dashboard shell

Start by generating the project structure, shared types, route skeletons, state/data layer, and placeholder screens.
Do not implement every feature deeply yet.
```

## Prompt 2 - music core package
```text
Create a music-core module for a cello solfège practice app.
Implement:
- note domain types
- solfège mapping
- cello string and finger position mapping for beginner notes
- note comparison helpers
- frequency and cents calculations
- utility functions with tests

Make the API clean, deterministic, and extensible for future instruments.
```

## Prompt 3 - lesson engine
```text
Build a lesson engine that renders exercises from structured lesson configuration.
Support these exercise types:
- intro-note
- listen-identify
- play-note
- rhythm-tap

Use discriminated unions for exercise schemas.
Return normalized progress and scoring outputs.
Include tests.
```

## Prompt 4 - pitch detection prototype
```text
Build a browser-based pitch detection prototype for cello note matching.
Use the Web Audio API and a simple robust pitch estimation approach.
Expose:
- microphone setup
- pitch stream subscription
- smoothing/confidence filtering
- note target comparison
- user feedback states: too-low, too-high, matched, unstable, no-signal

Optimize for maintainability and explain tradeoffs in code comments.
```

---

## 35. Development Order Recommendation

Build in this order:

1. note domain model
2. lesson config system
3. lesson runner UI
4. note explorer
5. listening exercises
6. persistence + progress
7. pitch detection spike
8. play-note exercise
9. rhythm
10. parent dashboard

That order is not random.

If you start with auth, dashboards, and decorative screens before validating the learning loop, you’re doing startup theater.

---

## 36. Brutal Truths Before You Start

1. **The hardest part is not the UI.** It’s educational quality plus reliable audio feedback.
2. **Your daughter is not “the market.”** She is one user and one test case.
3. **If the curriculum is weak, the app is weak.** Nice components will not rescue it.
4. **If pitch detection is flaky, trust dies fast.**
5. **You do not need AI in the core loop to make this valuable.**
6. **The MVP should feel like one excellent practice companion, not a music platform.**

---

## 37. Recommended Immediate Next Actions

1. Decide the stack:
   - TanStack Start or Next.js
   - Supabase or other backend
2. Define the first 12 to 20 beginner cello notes/concepts
3. Create 5 sample lessons in JSON
4. Build two technical spikes:
   - notation rendering
   - browser pitch detection
5. Only then scaffold the full product repo

---

## 38. Final Recommendation

Build the first version around this promise:

> “In 5 minutes a day, a beginner cello student can better recognize, hear, and play core notes with solfège support.”

That is focused enough to build, test, and improve.

Everything broader can come later.

