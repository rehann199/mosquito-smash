# Engineering Challenges

Outcomes describe intended behaviour of the design; no metrics are claimed.

---

## 1. A thousand levels from a number

**Problem**
Hand-authoring and shipping 1,000 level files is heavy and error prone.

**Engineering approach**
Each level is generated from its number with a fixed seed; only the stars earned are stored.

**Trade-offs**
Tuning the generator changes existing levels, so changes are made carefully.

**Outcome**
A long campaign costs almost nothing in app size or saved data.

---

## 2. Game rules outside the game loop

**Problem**
Rules buried in rendering code cannot be tested.

**Engineering approach**
Movement, hits, scoring and level generation are pure Dart, with Flame handling presentation.

**Trade-offs**
Two layers to keep consistent.

**Outcome**
Behaviour is covered by fast tests.

---

## 3. Distinct enemies from small rules

**Problem**
Variety is what keeps a one-touch game interesting.

**Engineering approach**
Each flier type changes one thing: speed, toughness, visibility, splitting or boss behaviour.

**Trade-offs**
Combinations need balancing.

**Outcome**
Later worlds feel different without new controls.
