# Architecture

All diagrams are original and conceptual. They describe responsibilities, not production class or file names.

## 1. Layers

```mermaid
flowchart TD
    L0[Screens]
    L1[Flame game]
    L2[Game logic]
    L3[Storage]
    L0 --> L1 --> L2 --> L3
    L3 --> X0[Firebase]
    L3 --> X1[Store And Ads]
    L3 --> X2[Device]
```

## 2. Main flow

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

## 3. Responsibilities

| Layer | Responsibility |
|---|---|
| Screens | World map, level, endless, daily, shop |
| Flame game | Rendering, input and effects |
| Game logic | Seeded levels, fliers, hits, scoring |
| Storage | Stars, scores and settings |


## 4. Connected systems

| System | Used for |
|---|---|
| Firebase | Leaderboard mirror, Analytics and crash reports |
| Store And Ads | Play Billing purchases, Ad mediation |
| Device | Touch input, Sound and music |
