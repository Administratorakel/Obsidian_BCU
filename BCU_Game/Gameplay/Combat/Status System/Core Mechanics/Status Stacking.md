# Status Stacking

## Overview

The Status Stacking system determines how individual status stacks accumulate, interact, reach completion thresholds and compete for retention within a status pool.

### Core Principles

- Status stacks accumulate within their corresponding status pools.
- Physical and magical stacks share the same underlying status pool.
- Stronger stacks receive retention priority.
- Equally strong stacks prioritize newer contributions.
- Individual contributor attribution is preserved.
- FIFO governs ordinary stack removal rather than stack replacement.
- Individual status mechanics may override universal stacking rules.

See [[Status Application]] and [[Status Ownership]].

---

## 1. Status Stack Properties

Each individual stack stores its applicable properties.

These may include:

- Status Type.
- Damage Category.
- Status strength.
- Stored offensive DMG.
- Stored critical properties.
- Original contributor.
- Originating damage source.
- Application timestamp.
- Status-specific properties.

Not every status requires every property.

Stored properties are determined when the stack is created unless an individual mechanic explicitly allows subsequent modification.

See [[Status Damage]].

---

## 2. Maximum Stack Counts

The fundamental physical and elemental statuses generally possess a six-stack completion threshold.

### Physical Statuses

| Status | Completion Threshold | Enhanced Status |
|---|---:|---|
| [[Slash]] | 6 | Laceration |
| [[Impact]] | 6 | Fracture |
| [[Puncture]] | 6 | Breach |

### Elemental Statuses

| Status | Completion Threshold | Sixth-Stack Payoff |
|---|---:|---|
| [[Fire]] | 6 | Combustion |
| [[Ice]] | 6 | Freeze |
| [[Lightning]] | 6 | Lightning Discharge |
| [[Poison]] | 6 | Poisonous Strikes |

### Individual Exceptions

The six-stack threshold does not universally determine:

- Maximum enhanced stack counts.
- Maximum combination stack counts.
- Maximum stored DMG.
- Maximum status strength.
- Maximum number of completed sets.
- Additional status progression mechanics.

These properties are defined individually.

Otherworldly statuses are reviewed separately.

See [[Instability]] and [[Coptering]].

---

## 3. Physical & Magical Stacks

Physical and magical stacks of the same status belong to the same status pool.

### Universal Rules

- Both Damage Categories contribute equally toward completion thresholds.
- Both Damage Categories compete equally during stack replacement.
- Neither Damage Category receives preferential retention.
- Each stack preserves its original Damage Category.
- The distribution of physical and magical stacks can change dynamically through subsequent applications.

### Example

An enemy possesses:

- Five Physical Puncture stacks.
- One Magical Puncture stack.

The Magical Puncture stack possesses the lowest retention priority.

A stronger Physical Puncture application replaces the Magical Puncture stack.

The resulting pool contains:

- Six Physical Puncture stacks.
- Zero Magical Puncture stacks.

The corresponding DMG Vulnerability distribution adjusts accordingly.

See [[Puncture]] and [[Status Damage]].

---

## 4. Weakest-Value Replacement

When a status pool reaches its maximum stack count, subsequent successful applications compete against the existing stacks.

The weakest existing stack is evaluated for replacement.

### Replacement Priority

Stack strength is evaluated using the following criteria, in order:

1. Effective stored status strength.
2. Stored offensive DMG.
3. Application timestamp.

### Primary Criterion — Status Strength

The stack possessing the lowest intrinsic status strength receives the lowest retention priority.

This criterion applies when the strength of the status varies between individual stacks.

### Secondary Criterion — Stored DMG

If the compared stacks possess equal status strength, their stored offensive DMG determines replacement priority.

The stack possessing the lower stored DMG receives the lower retention priority.

Stored Critical DMG is included where applicable.

### Tertiary Criterion — Application Timestamp

If both status strength and stored offensive DMG are identical, the oldest stack receives the lowest retention priority.

This ensures FIFO replacement between otherwise identical stacks.

---

## 5. Incoming Stack Evaluation

An incoming stack is compared against the weakest existing stack.

| Incoming Stack | Result |
|---|---|
| Stronger | Replaces the weakest stack |
| Equally strong | Replaces the oldest equally valued weakest stack |
| Weaker | Is rejected |

### Replacement

A replacement stack:

- Retains its own stored properties.
- Retains its own contributor attribution.
- Receives its own application timestamp.
- Becomes the newest stack in the FIFO order.

It does not inherit the removed stack's age or contributor.

### Rejected Applications

An incoming stack rejected through weakest-value replacement can still represent a successful status application.

Consequently:

- Eligible shared durations are refreshed.
- Applicable successful-hit mechanics may activate.
- The stronger existing stack remains unchanged.
- The rejected stack does not become part of the stored pool.

Fixed-duration effects and individual status exceptions may prevent duration refreshing.

See [[Status Application]] and [[Status Duration]].

---

## 6. Weakest-Value Replacement Example

Assuming all stacks possess identical intrinsic status strength:

| FIFO Position | Stored DMG |
|---|---:|
| 1 — Oldest | 200 |
| 2 | 100 |
| 3 | 400 |
| 4 | 300 |
| 5 | 600 |
| 6 — Newest | 500 |

An incoming stack possesses 350 stored DMG.

The weakest existing stack possesses 100 stored DMG and is therefore replaced.

### Resulting Pool

| FIFO Position | Stored DMG |
|---|---:|
| 1 — Oldest | 200 |
| 2 | 400 |
| 3 | 300 |
| 4 | 600 |
| 5 | 500 |
| 6 — Newest | 350 |

The oldest stack was not removed because it was not the weakest stack.

The newly applied stack becomes the newest contribution.

---

## 7. Critical DMG & Replacement

Stored Critical DMG contributes toward replacement priority wherever applicable.

### Example

| Stack | Base DMG | Critical Multiplier | Stored DMG |
|---|---:|---:|---:|
| A | 100 | 1.2 | 120 |
| B | 110 | 1.0 | 110 |
| Incoming | 115 | 1.0 | 115 |

Assuming equal intrinsic status strength, the incoming stack replaces Stack B.

Stack A remains because its stored Critical DMG is higher.

### Excluded Properties

Replacement priority does not account for dynamic target-side modifiers.

Examples:

- Physical DEF.
- Magical DEF.
- DMG Vulnerability.
- Status DMG Resistance.
- Temporary target-side damage mitigation.

Changes to these properties do not dynamically reorder stack retention priority.

See [[Critical Hits]] and [[Status Damage]].

---

## 8. Maintaining Powerful Stacks

Powerful existing stacks can remain active through subsequent weaker successful applications.

### Example

A player temporarily receives a significant offensive buff and applies six powerful Slash stacks.

After the buff expires:

- The original stacks retain their stored offensive values.
- Weaker successful Slash applications refresh the eligible shared duration.
- The weaker incoming stacks are rejected.
- The original powerful stacks remain active.

### General Rules

- Offensive buff expiration does not reduce existing stored stack values.
- Existing powerful stacks can theoretically be maintained indefinitely through successful applications.
- There is currently no independent maximum lifetime for individual stacks solely because of their age.

### Balancing

Indefinite retention is intentional for now.

Potential abuse through temporary offensive buffs should be evaluated during balancing rather than prevented through additional universal restrictions.

See [[Status Balancing]].

---

## 9. Multiple Stacks From One Hit

When one damage instance successfully applies multiple stacks, each incoming stack is processed sequentially.

Every incoming stack evaluates the current state of the corresponding pool.

### Example

Existing stored DMG values:

100, 200, 300, 400, 500, 600.

Incoming stored DMG values:

350, 450, 250.

### Resolution

1. The 350 stack replaces the 100 stack.
2. The 450 stack replaces the 200 stack.
3. The 250 stack is rejected because the weakest remaining stack possesses 300 stored DMG.

### Resulting Pool

300, 400, 500, 600, 350, 450.

### Additional Rules

- Each successful application is evaluated independently.
- Earlier applications can influence subsequent replacement eligibility.
- Multiple successful applications do not inherently represent multiple direct attack hits.
- Individual threshold-triggered mechanics are resolved according to their respective status rules.
- Combination eligibility is evaluated after all successful status applications belonging to the originating hit have been processed.

See [[Status Application]] and [[Status Combinations]].

---

## 10. FIFO — First In, First Out

FIFO determines ordinary chronological stack removal.

### FIFO Applications

Unless individually specified differently, FIFO governs:

- Natural individual stack decay.
- Limited stack cleansing.
- Removal priority between equally valued weakest stacks.

### Important Distinction

FIFO does not determine ordinary replacement priority between stacks of different strength.

| Mechanic | Priority |
|---|---|
| Ordinary replacement | Weakest value |
| Equal-value replacement | Oldest stack |
| Natural individual stack decay | Oldest stack |
| Limited stack cleansing | Oldest stack |

A powerful stack can therefore be preserved through repeated weaker applications but still be removed first when natural FIFO decay or cleansing occurs.

### Physical Combination Cleansing

Physical combination cleansing uses two consecutive stack selection procedures.

1. Reduce both remembered constituent sets from six to three stacks through FIFO.
2. Compare the surviving stacks with independently accumulated stacks through strongest-value retention.

Exactly three ordinary stacks of each constituent status remain.

Physical combinations must preserve sufficient individual constituent stack records to resolve this procedure.

See [[Status Cleansing]].

See [[Status Duration]] and [[Status Cleansing]].

---

## 11. Enhanced Physical Statuses

Physical statuses reach their enhanced state upon fulfilling their completion requirements.

- Slash becomes Laceration.
- Impact becomes Fracture.
- Puncture becomes Breach.

### General Rules

- Enhanced states become eligible for physical status combinations.
- The underlying stored stack properties remain relevant where required.
- Continued applications follow the respective enhanced status mechanics.
- Individual enhanced statuses may possess additional progression systems.
- Cleansing below the required stack threshold removes the corresponding enhanced state where applicable.

### Individual Mechanics

Enhanced physical statuses are not required to use identical:

- Additional stack counts.
- Damage formulas.
- Duration behavior.
- Stack decay.
- Stored-value retention.
- Combination consumption rules.

See [[Slash]], [[Impact]] and [[Puncture]].

---

## 12. Completed Elemental Sets

Elemental statuses can produce completed sets or sixth-stack payoffs upon reaching their completion thresholds.

Their exact behavior is determined individually.

### Completed Set Properties

Where applicable, completed sets retain:

- Their contributing stacks.
- Total stored offensive DMG.
- Damage Category distribution.
- Contributor attribution.
- Completion timestamp.
- Remaining duration.
- Status-specific stored properties.

### Building Additional Sets

Individual elemental mechanics determine whether new stacks can accumulate while a completed set remains active.

The accumulating pool and completed set may possess:

- Independent stored properties.
- Independent or shared durations.
- Independent contribution tracking.
- Separate replacement rules.

See [[Fire]], [[Ice]], [[Lightning]] and [[Poison]].

---

## 13. Completed-Set Replacement

When a new completed set competes with an existing completed set, strongest-value retention applies by default.

### Replacement Rules

| Incoming Completed Set | Result |
|---|---|
| Stronger | Replaces the existing set |
| Equally strong | Replaces the existing set |
| Weaker | Existing set is retained |

Completed sets are compared through their applicable total stored values.

The exact strength calculation is determined by the corresponding status or combination.

### Stronger or Equal Completed Sets

A successful replacement:

- Replaces the existing stored set values.
- Updates contributor attribution.
- Updates applicable contributor eligibility.
- Represents a new completion event where permitted.

### Weaker Completed Sets

A rejected weaker completed set:

- Does not replace the stronger stored values.
- Can refresh eligible durations.
- Does not inherently transfer the existing set's DMG attribution.

Duration refreshing, extension retention and fixed-duration restrictions are documented separately.

See [[Status Duration]].

---

## 14. Combination Replacement

Universal completed-set replacement principles also apply to combinations unless their individual mechanics override them.

### General Rules

- Stronger activations receive retention priority.
- Equally strong activations qualify for replacement.
- Weaker activations preserve the stronger existing stored values.
- Individual combinations may prohibit or restrict replacement.
- Combination participation restrictions must be fulfilled.
- World Stabilization must permit activation.

### Physical Combinations

Enemy-wide physical combinations distinguish between:

- Ownership of the retained combination instance.
- DMG attribution.
- Combination participation.

A weaker contribution from an eligible independent party can refresh the existing combination without replacing its stored values.

The contributing party may still receive participation credit and eligible personal buffs.

See [[Status Combinations]], [[Status Ownership]] and [[World Stabilization]].

---

## 15. Merging Status Pools

When independently owned status pools merge through party formation or party membership changes, their existing stack counts are not added together.

### Merged Stack Count

**Merged Stack Count = Largest Original Stack Count**

The strongest available stacks from all merging pools are retained until the resulting stack count is reached.

### Selection Priority

Retained stacks are selected using:

1. Highest intrinsic status strength.
2. Highest stored offensive DMG.
3. Newest application timestamp.

### Example

| Player A | Player B |
|---:|---:|
| 100 | 150 |
| 200 | 180 |
| 300 | 350 |
| 400 | — |

The largest original pool contains four stacks.

The merged pool retains the four strongest available values:

200, 300, 350, 400.

### Additional Rules

- Original contributor attribution is preserved.
- Original application timestamps are preserved.
- Retained stacks preserve their chronological FIFO order.
- Original stored properties are preserved.
- Merging cannot artificially reach a completion threshold merely by adding existing stack counts together.
- The merged ordinary pool inherits the longest remaining duration without receiving a free duration reset.

See [[Status Ownership]] and [[Status Duration]].

---

## 16. Merging Completed Sets

Active completed sets are not reconstructed by merging their individual contributing stacks.

Instead, the strongest existing completed set survives intact.

### Selection Rules

- Stronger completed sets receive priority.
- Equally strong completed sets prioritize the newer completed set.
- The retained set preserves its remaining duration.
- Original contributor attribution is preserved.
- Original stored properties are preserved.
- Merging does not reactivate the retained set.
- Merging does not refresh its duration.

Individual completed-set mechanics may require specialized handling.

See [[Status Ownership]].

---

## 17. Replacement & Contributor Attribution

Individual stack ownership remains attributable to its original contributor even within a party-shared pool.

### Replacement

When a new stack replaces an existing stack:

- Future DMG originating from the replaced stack is attributed to the new contributor.
- Previously dealt DMG remains attributed to the original contributor.
- Previously generated aggro remains unchanged.
- Previously earned participation credit remains unchanged.

### Rejected Applications

A rejected weaker application does not acquire attribution over the retained stack.

Combination participation is a separate mechanic and may award credit for weaker contributions without transferring ownership or DMG attribution.

See [[Status Ownership]] and [[Participation and Loot]].

---

## 18. Special Rules & Exceptions

Individual status and combination mechanics take priority over universal stacking rules where explicitly established.

Potential exceptions include:

- Locked stored values.
- Additional enhanced stacks.
- Specialized progression systems.
- Prohibited replacement.
- Individually configured stack limits.
- Specialized completed-set retention.
- Alternative stack removal priorities.
- Combination-specific vulnerability progression.

Exceptions must be documented within their respective individual notes.

Where relevant, players should be informed through status descriptions, tooltips or appropriate combat feedback.

See [[Status Visuals]].

---

## Remaining Development

- Review individual enhanced status progression.
- Review elemental completed-set behavior.
- Reconcile older FIFO replacement rules with weakest-value replacement.
- Review individually established strict-strength replacement requirements.
- Review threshold resolution when multiple stacks are applied through one hit.
- Evaluate indefinite retention of powerful stacks during balancing.
- Review Otherworldly stacking mechanics individually.

See [[Status Consolidation]] and [[Status Balancing]].

---

## Related Notes

- [[Status]]
- [[Status Application]]
- [[Status Duration]]
- [[Status Damage]]
- [[Status Ownership]]
- [[Status Resistance]]
- [[Status Combinations]]
- [[Status Cleansing]]
- [[Status Spreading]]
- [[World Stabilization]]
- [[Status Balancing]]
- [[Status Visuals]]
- [[Slash]]
- [[Impact]]
- [[Puncture]]
- [[Fire]]
- [[Ice]]
- [[Lightning]]
- [[Poison]]
- [[Critical Hits]]
- [[Participation and Loot]]