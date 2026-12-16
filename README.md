<div align="center">

<img src="assets/branding/app-icon.png" alt="Mosquito Smash Slingshot app icon" width="110" />

# Mosquito Smash Slingshot

**A one-touch slingshot game: pull, aim and snap mosquitoes before they wake the sleeper.**

**Android**<br/>
Flutter · Flame · Dart · Firebase

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![For sale](https://img.shields.io/badge/Product-For%20sale-7C4DFF)

<table>
  <tr>
    <td><img src="assets/screenshots/mosquito-smash-gameplay.webp" width="250" alt="Slingshot aimed at a mosquito above a sleeping character" /></td>
    <td><img src="assets/screenshots/mosquito-smash-aim.webp" width="250" alt="Aiming guide from the slingshot to a target" /></td>
  </tr>
</table>
<sub>Google Play store graphics.</sub>

</div>

---

## Live App

<p>
  <a href="https://play.google.com/store/apps/details?id=co.fwglobal.buzzoff"><img alt="Get it on Google Play" src="https://img.shields.io/badge/Google%20Play-Get%20the%20app-414141?style=for-the-badge&logo=googleplay&logoColor=white" /></a>
</p>

<!-- fw-sale:start -->
## Reach & Availability

| | |
|---|---|
| **Product sale** | This is a Future Watch product and it is **available to buy or license** for your own business. [Ask about buying Mosquito Smash Slingshot](https://futurewatch.co/contact?type=product&ref=mosquito-smash) or email [rehan@futurewatch.co](mailto:rehan@futurewatch.co). |
<!-- fw-sale:end -->

## Product at a Glance

|  |  |
|---|---|
| **What it is** | A casual arcade game about defending a night's sleep |
| **Platform** | Android (Flutter and Flame) |
| **Content** | 1,000 levels across 10 worlds, an endless mode and 30 daily challenges |
| **Enemies** | Fast, tough, fading, splitting and boss mosquitoes, plus fireflies you should not hit |
| **Controls** | One finger: pull back and release |
| **Languages** | 20 interface languages |
| **Code size** | About 30k lines of Dart, with 73 test files |


## Live Product Showcase

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/mosquito-smash-gameplay.webp" width="220" alt="Slingshot aimed at a mosquito above a sleeping character"/><br/><sub><b>Protect the sleep</b><br/>Snap before they bite</sub></td>
    <td align="center"><img src="assets/screenshots/mosquito-smash-aim.webp" width="220" alt="Aiming guide from the slingshot to a target"/><br/><sub><b>Pull, aim, snap</b><br/>One-touch control</sub></td>
    <td align="center"><img src="assets/screenshots/mosquito-smash-bites.webp" width="220" alt="Four stages of bites waking the sleeper"/><br/><sub><b>Bites</b><br/>Four bites ends the round</sub></td>
    <td align="center"><img src="assets/screenshots/mosquito-smash-high-score.webp" width="220" alt="High score panel with level stars"/><br/><sub><b>Beat your best</b><br/>Stars and scores</sub></td>
  </tr>
</table>

## Key Features

- **Slingshot aiming.** A dotted guide shows the shot before release.
- **Ten worlds.** Difficulty and enemy mix change as you progress.
- **Endless and daily.** Score chasing and a fresh challenge.
- **Stars.** Levels award stars for performance.
- **Leaderboard.** Local scores mirrored to the cloud.

## Engineering Highlights

### A thousand levels from a number
- **Problem:** hand-authoring and shipping 1,000 level files is heavy and error prone.
- **Approach:** each level is generated from its number with a fixed seed; only the stars earned are stored.
- **Outcome:** a long campaign costs almost nothing in app size or saved data.

### Game rules outside the game loop
- **Problem:** rules buried in rendering code cannot be tested.
- **Approach:** movement, hits, scoring and level generation are pure Dart, with Flame handling presentation.
- **Outcome:** behaviour is covered by fast tests.

### Distinct enemies from small rules
- **Problem:** variety is what keeps a one-touch game interesting.
- **Approach:** each flier type changes one thing: speed, toughness, visibility, splitting or boss behaviour.
- **Outcome:** later worlds feel different without new controls.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Mosquito Smash Slingshot system overview diagram" width="900" />
</p>

```mermaid
flowchart LR
    N[Level number] --> G[Seeded generator]
    G --> F[Flier waves]
    T[Pull and release] --> H{Hit?}
    F --> H
    H -->|yes| S[Score]
    H -->|missed bites| W[Sleeper wakes]
    S --> ST[Stars saved]
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| Game | Flutter, Flame, `flame_audio` |
| State | `flutter_riverpod` |
| Logic | Pure Dart, seeded generation |
| Firebase | Leaderboard, analytics, crash reporting |
| Monetisation | In-app purchases and ad mediation |


## Documentation

| Read | For |
|---|---|
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | End-to-end write-up |
| [Architecture](docs/ARCHITECTURE.md) | Layers, flows and diagrams |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Product overview](docs/PRODUCT_OVERVIEW.md) | Features and flows |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |


## Source Code

This repository is a portfolio showcase for a production application. Production source code is maintained privately. See [RIGHTS.md](RIGHTS.md) for usage terms.
