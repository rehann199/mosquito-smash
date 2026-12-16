# Technical Case Study: Mosquito Smash Slingshot

A one-touch slingshot game: pull, aim and snap mosquitoes before they wake the sleeper. It is based on read-only inspection of the project. No source is reproduced; descriptions are deliberately high level.

## 1. Context

Mosquito Smash Slingshot is a quick arcade game with one gesture. Mosquitoes drift toward a sleeping character and you flick them away before the bites add up.

## 2. Requirements that shaped the design

| Area | Requirement |
|---|---|
| Simplicity | Playable with one thumb |
| Scale | A long campaign without large assets |
| Testability | Rules run without a device |
| Reach | 20 interface languages |


## 3. Architecture

The main parts, from the interface down: Screens; Flame game; Game logic; Storage. See [ARCHITECTURE.md](ARCHITECTURE.md) for diagrams.

## 4. Key decisions

### A thousand levels from a number

Hand-authoring and shipping 1,000 level files is heavy and error prone. So each level is generated from its number with a fixed seed; only the stars earned are stored. Tuning the generator changes existing levels, so changes are made carefully.

### Game rules outside the game loop

Rules buried in rendering code cannot be tested. So movement, hits, scoring and level generation are pure Dart, with Flame handling presentation. Two layers to keep consistent.

### Distinct enemies from small rules

Variety is what keeps a one-touch game interesting. So each flier type changes one thing: speed, toughness, visibility, splitting or boss behaviour. Combinations need balancing.

## 5. Technology

| Layer | Technology |
|---|---|
| Game | Flutter, Flame, `flame_audio` |
| State | `flutter_riverpod` |
| Logic | Pure Dart, seeded generation |
| Firebase | Leaderboard, analytics, crash reporting |
| Monetisation | In-app purchases and ad mediation |
