# Status Stacking

## Overview

The Status Stacking system determines how individual status stacks accumulate, interact, reach completion thresholds and compete for retention within a status pool.

### Core Principles

- Status stacks accumulate within their corresponding status pools.
- Physical and magical stacks of the same status share the same underlying pool within their ownership context.
- Stored offensive DMG, including applicable stored critical properties, universally determines individual stack strength wherever strength-based replacement applies.
- Only strictly stronger incoming stacks replace retained individual stacks.
- FIFO selects the oldest among equally weak retained stacks when an incoming stack qualifies for replacement.
- Individual contributor attribution is preserved.
- FIFO governs ordinary stack decay and limited cleansing rather than replacement between differently valued stacks.
- Physical statuses support a primary active pool and a secondary effectless accumulation pool.
- Individual status and combination mechanics may explicitly override universal stacking rules.

See [[Status Application]], [[Status Ownership]] and [[Status Combinations]].

---

## 1. Status Stack Properties

Each individual stack stores its applicable properties.

These may include:

- Status Type.
- Damage Category.
- Intrinsic status effect or strength, where applicable.
- Stored offensive DMG.
- Stored critical properties.
- Original contributor.
- Originating damage source.
- Application timestamp.
- Status-specific properties.

Not every status requires every property.

Stored properties are determined when the stack is created unless an individual mechanic explicitly allows subsequent modification.

Intrinsic status effects remain relevant to the stack's actual mechanical effect but do not determine its universal replacement priority.

See [[Status Damage]].

---

## 2. Maximum Stack Counts

The fundamental physical and elemental statuses generally possess a six-stack completion threshold.

### Physical Statuses

| Status | Primary Completion Threshold | Enhanced Status | Secondary Capacity |
|---|---:|---|---:|
| [[Slash]] | 6 | Laceration | 6 |
| [[Impact]] | 6 | Fracture | 6 |
| [[Puncture]] | 6 | Breach | 6 |

Fracture additionally supports zero to six enhancement stacks. Fracture enhancement and secondary Impact accumulation are separate mechanics.

Secondary stacks do not increase the active ordinary physical stack limit or grant ordinary physical effects.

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

The Magical Puncture stack possesses the lowest stored offensive DMG in the primary pool.

A stronger Physical Puncture application replaces the Magical Puncture stack.

The resulting primary pool contains:

- Six Physical Puncture stacks.
- Zero Magical Puncture stacks.

The displaced Magical Puncture stack is routed into the secondary pool according to the secondary accumulation rules. It provides no ordinary vulnerability while secondary.

The corresponding active DMG Vulnerability distribution adjusts accordingly.

See [[Puncture]] and [[Status Damage]].

---

## 4. Weakest-Value Replacement

When a status pool reaches its maximum stack count, subsequent successful applications compete against the existing stacks wherever strength-based replacement applies.

### Universal Strength Criterion

Stored offensive DMG is the sole universal individual stack-strength comparison criterion for all seven fundamental statuses:

- Slash.
- Impact.
- Puncture.
- Fire.
- Ice.
- Lightning.
- Poison.

Applicable stored critical properties are included in the comparison. The exact stored offensive DMG calculation remains defined by the corresponding status.

The actual intrinsic effect of a stack, such as flat DEF reduction, vulnerability or slow strength, does not receive separate comparison priority.

Explicitly established individual mechanics may override this rule. This rule does not itself change how a status calculates its actual effect, whether it can critically strike, or which kinds of completed sets it retains.

### Replacement Candidate Selection

1. Identify the retained stack with the lowest applicable stored offensive DMG.
2. If multiple retained stacks share the lowest value, select the oldest through FIFO.
3. Compare the incoming stack's stored offensive DMG against the selected value.
4. Replace the selected stack only if the incoming value is strictly higher.

An equally strong incoming stack cannot replace a retained stack merely because it is newer. FIFO breaks ties between existing replacement candidates; it does not permit equal-strength replacement.

---

## 5. Incoming Stack Evaluation

An incoming stack is compared against the weakest existing stack in the relevant full pool.

| Incoming Stack | Replacement Result |
|---|---|
| Stronger | Replaces the weakest stack |
| Equally strong | No replacement |
| Weaker | No replacement |

### Replacement

A newly applied replacement stack:

- Retains its own stored properties.
- Retains its own contributor attribution.
- Receives its own application timestamp.
- Becomes the newest stack in the FIFO order of the pool it enters.

It does not inherit the removed stack's age or contributor.

A previously stored stack transferred between physical pools is not a newly created stack. It retains its original application timestamp, stored properties and contributor attribution.

### Non-Replacing Applications

An incoming stack that does not qualify for weakest-value replacement can still represent a successful status application.

Consequently:

- Eligible durations refresh according to [[Status Duration]].
- Applicable successful-hit mechanics may activate.
- The existing retained stack remains unchanged.
- If a primary physical pool is full, an incoming stack that cannot replace its weakest stack is instead routed into the secondary pool.
- If no further eligible storage or progression exists, the incoming stack is discarded.

Equal-strength applications can refresh eligible durations but do not replace retained stacks. They can still fill an available secondary slot when routed there by the physical overflow rules.

Fixed-duration effects and individual status exceptions may prevent duration refreshing.

See [[Status Application]] and [[Status Duration]].

---

## 6. Weakest-Value Replacement Example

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

If this is a primary physical pool, the displaced 100-DMG stack is offered to its secondary pool. Otherwise, the displaced stack is removed unless an individual mechanic establishes another use for it.

An incoming value of exactly 100 would not qualify for replacement in the original pool.

---

## 7. Critical DMG & Replacement

Stored Critical DMG contributes toward replacement priority wherever applicable.

### Example

| Stack | Base DMG | Critical Multiplier | Stored DMG |
|---|---:|---:|---:|
| A | 100 | 1.2 | 120 |
| B | 110 | 1.0 | 110 |
| Incoming | 115 | 1.0 | 115 |

The incoming stack replaces Stack B.

Stack A remains because its stored Critical DMG is higher.

### Excluded Properties

Replacement priority does not account for intrinsic status effects or dynamic target-side modifiers.

Examples:

- Intrinsic flat DEF reduction.
- Intrinsic DMG Vulnerability or slow strength.
- Current Physical DEF.
- Current Magical DEF.
- Current DMG Vulnerability.
- Status DMG Resistance.
- Temporary target-side damage mitigation.

Changes to these properties do not dynamically reorder stack retention priority.

This does not introduce new critical rolls or cause critical hits to amplify effects that are individually defined as non-critical.

See [[Critical Hits]] and [[Status Damage]].

---

## 8. Maintaining Powerful Stacks

Powerful existing stacks can remain active through subsequent weaker successful applications.

### Example

A player temporarily receives a significant offensive buff and applies six powerful Slash stacks.

After the buff expires:

- The original stacks retain their stored offensive values.
- Weaker successful Slash applications refresh the eligible primary duration.
- The weaker incoming stacks do not replace primary stacks and are routed into the secondary pool.
- The secondary pool can accumulate these stacks until full, after which only strictly stronger candidates replace its weakest retained stacks.
- The original powerful primary stacks remain active.

### General Rules

- Offensive buff expiration does not reduce existing stored stack values.
- Existing powerful stacks can theoretically be maintained indefinitely through successful applications where refreshing is permitted.
- There is currently no independent maximum lifetime for individual stacks solely because of their age.
- For physical statuses, the secondary timer is refreshed only by successful applications reaching the overflow stage, as described in Section 11.1.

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
3. The 250 stack cannot replace a primary stack because the weakest remaining value is 300.

### Resulting Pool

300, 400, 500, 600, 350, 450.

For a primary physical pool, the displaced 100 and 200 stacks and the incoming 250 stack are offered to the secondary pool in that order. If the secondary pool was empty, it now contains those three stacks. Their original application timestamps determine their FIFO order.

For another status pool without an applicable secondary mechanic, the displaced and rejected values are removed under its ordinary rules.

### Additional Rules

- Each successful application is evaluated independently.
- Earlier applications can influence subsequent replacement eligibility.
- Multiple successful applications do not inherently represent multiple direct attack hits.
- Individual threshold-triggered mechanics are resolved according to their respective status rules.
- Combination eligibility is evaluated after all successful status applications belonging to the originating hit have been processed.
- Eligible combinations resolve sequentially in the established priority hierarchy; eligibility is reevaluated after each activation.
- A completed set may not be consumed twice.

See [[Status Application]] and [[Status Combinations]].

---

## 10. FIFO — First In, First Out

FIFO determines ordinary chronological stack removal.

### FIFO Applications

Unless individually specified differently, FIFO governs:

- Natural individual stack decay.
- Limited stack cleansing.
- Selection between equally valued weakest retained stacks when replacement is otherwise eligible.
- Combination priority between eligible completed partner sets within the same priority tier.

### Important Distinction

FIFO does not determine ordinary replacement priority between stacks of different strength. Equal-strength incoming stacks do not replace existing individual stacks.

| Mechanic | Priority |
|---|---|
| Ordinary replacement | Strictly higher stored offensive DMG than the weakest retained stack |
| Equally weak retained candidates | Oldest candidate |
| Equal-strength incoming stack | No replacement; eligible refreshing and overflow still apply |
| Natural individual stack decay | Oldest stack |
| Limited stack cleansing | Oldest applicable stack |
| Competing completed partner sets | Oldest eligible completion timestamp within the same priority tier |

A powerful stack can therefore be preserved through repeated weaker applications but still be removed first when natural FIFO decay or cleansing occurs.

### Physical Combination Cleansing

Physical combinations retain sufficient constituent and contributor records for their applicable cleansing resolution.

Older documentation describes a six-to-three FIFO reduction of remembered constituents followed by comparison with independently accumulated stacks, leaving three ordinary stacks per constituent. This is not a universal rule where a subsequently reviewed combination or the revised physical combination reconstruction framework establishes a different procedure.

Follow the applicable individual combination note and [[Status Cleansing]]. In particular, [[Viral Wounds]] uses its own partial and full cleansing rules, and the proportional constituent reconstruction established in the reviewed physical combination notes must not be replaced by the obsolete FIFO-only restoration procedure.

See [[Status Duration]] and [[Status Cleansing]].

---

## 11. Enhanced Physical Statuses

Physical statuses reach their enhanced state upon fulfilling their primary completion requirements.

- Slash becomes Laceration.
- Impact becomes Fracture.
- Puncture becomes Breach.

### General Rules

- A completed primary physical pool becomes eligible for physical status combinations.
- The underlying stored stack properties remain relevant where required.
- Continued applications to a full primary pool follow secondary accumulation and the respective enhanced status mechanics.
- Individual enhanced statuses may possess additional progression systems.
- Cleansing or natural decay below the required primary threshold removes the corresponding enhanced state where applicable.
- A full secondary physical pool is also eligible for combinations, including while its primary pool is being rebuilt after combination consumption.

### Individual Mechanics

Enhanced physical statuses are not required to use identical:

- Additional enhancement stack counts.
- Damage formulas.
- Duration behavior.
- Stack decay.
- Stored-value retention.
- Combination effects and consumption exceptions.

See [[Slash]], [[Impact]] and [[Puncture]].

### 11.1. Universal Secondary Physical Accumulation

Every ordinary physical status pool has two distinct accumulation layers within the same ownership context and against the same enemy.

| Pool | Capacity | Ordinary Status Effects | Combination Eligibility |
|---|---:|---|---|
| Primary | 6 | Active | At completion |
| Secondary | 6 | None | At completion |

The primary pool must fill before new applications can overflow into the secondary pool. The secondary pool is not a second simultaneously active ordinary physical effect.

#### Primary Accumulation

- While the primary pool contains fewer than six stacks, successful applications fill available primary slots.
- Reaching six primary stacks establishes the ordinary enhanced status and completion timestamp.
- The application that fills the sixth primary slot does not itself create an additional secondary stack.
- Subsequent successful applications to an already completed primary pool enter the overflow procedure.

#### Overflow Procedure

For each successful incoming application when the primary pool is full:

1. Identify the weakest primary stack using stored offensive DMG, with FIFO among equally weak retained candidates.
2. If the incoming stack is strictly stronger, replace the weakest primary stack and route the displaced stack into the secondary pool.
3. Otherwise, keep the primary pool unchanged and route the incoming stack itself into the secondary pool.
4. If the secondary pool has an available slot, retain the routed stack.
5. If the secondary pool is full, compare the routed stack against its weakest retained stack using the same universal comparison rules.
6. Replace that secondary stack only if the routed stack is strictly stronger; otherwise discard the routed stack.

Each ordinary physical application provides at most one new stack to the primary/secondary accumulation system. Moving a primary stack into the secondary pool does not duplicate it. Fracture enhancement is a separate, explicitly established progression mechanic.

#### Stored Properties

A primary stack displaced into the secondary pool retains its original:

- Stored offensive DMG and applicable stored critical properties.
- Intrinsic status properties.
- Damage Category.
- Individual contributor attribution.
- Application timestamp.

Entering the secondary pool does not reset a displaced stack's age. A new incoming stack retains its own original application timestamp whether it is routed directly into the secondary pool or first retained in the primary pool.

#### Secondary Effect Restrictions

Secondary stacks do not independently provide:

- Slash DoT.
- Impact flat DEF reduction.
- Puncture DMG Vulnerability.
- Additional ordinary Laceration, Fracture or Breach effects.

Stored secondary values are available for eligible combinations according to the individual combination's mechanics.

#### Independent Duration and Decay

- The secondary pool possesses its own independent expiration timer and gradual FIFO decay.
- The primary and secondary timers each retain the greater of their current remaining duration and the applicable incoming duration whenever refreshing is permitted.
- Successful applications that reach the overflow procedure refresh both eligible timers, including applications that do not replace any retained stack.
- Fixed-duration or otherwise non-refreshable effects are not automatically extended.
- While the primary pool is incomplete, successful applications rebuild and refresh only the primary pool. Existing secondary stacks continue their independent natural decay.
- Secondary refreshing resumes through subsequent successful overflow applications once the primary pool is full again.
- Failed or prevented status applications cannot add stacks or refresh either timer.
- Natural secondary decay removes the oldest retained secondary stack and restarts the applicable decay timer if stacks remain.
- Decay intervals and other numerical values remain governed by the corresponding status and [[Status Duration]].

#### Primary Threshold Loss

If natural decay or cleansing causes a completed primary pool to fall below six stacks, discard its entire secondary pool immediately.

This is distinct from intentional primary consumption by an eligible combination. Combination consumption does not discard the secondary pool solely because the primary count has decreased.

#### Cleansing

Ordinary physical cleansing affects both primary and secondary pools according to applicable cleansing rules. FIFO governs ordinary stack removal. If the primary pool falls below its required completion threshold because of cleansing, the remaining secondary pool is discarded.

Fracture enhancement cleansing follows the specialized order in Section 11.4.

The exact number of stacks removed by a particular cleanse and allocation where a cleanse specifies a limited scope follow [[Status Cleansing]] and the individual cleansing effect; no new numerical cleansing formula is established here.

### 11.2. Primary and Secondary Combination Consumption

When both completed physical pools qualify for the same combination:

- The primary pool is selected first.
- Its active physical effects are consumed or incorporated according to the individual combination's mechanics.
- The secondary pool remains intact and effectless.
- This intentional consumption does not count as natural decay or cleansing.

A completed secondary pool remains eligible for combinations even when the primary pool is incomplete or empty after combination consumption, provided all other activation requirements are fulfilled.

If the secondary pool is selected:

- Consume its contributing completed set according to the individual combination's requirements.
- Do not consume or weaken the primary pool merely because a secondary set was used.
- The secondary pool did not independently provide ordinary physical effects before incorporation.

After primary consumption, new physical applications rebuild the primary pool first. They cannot replenish or refresh the surviving secondary pool before reaching the overflow stage again.

#### Example

| Event | Primary Slash | Secondary Slash | Poison |
|---|---:|---:|---:|
| Laceration completed | 6 | 0 | 0 |
| Additional Slash applications | 6 | 6 | 0 |
| Poison completes | 6 | 6 | 6 |
| Eligible Viral Wounds activation consumes the primary set | 0 | 6 | 0 |
| Further applications before secondary decay | 2 | 6 | 6 |
| Eligible subsequent Viral activation consumes the secondary set | 2 | 0 | 0 |

The example assumes all combination eligibility and priority requirements are fulfilled. The secondary set remains available even though ordinary Laceration has not yet been restored.

This primary-first rule prevents preferentially preserving ordinary enhanced effects while simultaneously incorporating equivalent physical effects into a new combination.

See [[Status Combinations]] and [[Viral Wounds]].

### 11.3. Completion Timestamps and Universal Priority

Every eligible completed pool retains its own completion timestamp, distinct from its individual stack application timestamps.

- Replacing a retained stack does not reset the pool's completion timestamp.
- Duration refreshing does not reset the pool's completion timestamp.
- Losing completion and subsequently regaining it establishes a new completion timestamp.
- Primary and secondary pool completion records are independent.
- An effectless secondary set surviving primary consumption retains its original completion timestamp until it loses completion or is consumed.

The universal resolution hierarchy is:

1. New combinations and genuine combination progression, at equal priority.
2. Combination maintenance, including eligible duration refreshing and strength improvement without genuine progression.
3. Ordinary sixth-stack payoffs, when no eligible combination takes priority.

Elemental and physical combinations have equal priority within the same tier. When they compete for the same completed set, the oldest eligible completed partner set determines priority through FIFO. If competing combinations have identical priority and completion timestamps, select randomly between them rather than comparing stored DMG or applying a fixed family order.

The primary-first physical pool selection rule applies when both physical pools are eligible for the same combination.

Resolve all eligible combinations sequentially and reevaluate the current state after each activation. No completed set may be consumed twice. Restrictions exclude ineligible candidates without consuming their prepared sets solely because activation is blocked.

Immediately reevaluate prepared combinations when applicable World Stabilization restrictions expire or when an existing combination expires and removes an activation restriction. A further successful status application is not required if the prepared sets remain eligible.

See [[Status Combinations]] and [[World Stabilization]].

### 11.4. Impact and Fracture Enhancement Integration

Fracture differs from Laceration and Breach through its additional enhancement progression. It can participate in Impact combinations from Fracture (0); reaching six enhancement stacks is not required.

#### Independent Progression

- Six primary Impact stacks establish Fracture (0).
- Its established flat DEF reductions and default 10% physical and 10% magical DEF reductions remain governed by [[Impact]].
- Subsequent successful Impact applications simultaneously contribute to Fracture enhancement and the primary/secondary overflow procedure.
- Enhancement and secondary accumulation proceed independently. Secondary Impact does not wait until Fracture (6).
- Fracture enhancement retains up to six additional enhancement records. These are separate from the six active primary flat-reduction records and the six effectless secondary records for the purposes of the revised progression system.
- Each enhancement stack grants its established additional 2.5% corresponding DEF reduction. This is independent of the stored offensive DMG used for replacement.
- Enhancement records preserve their own Damage Category, stored offensive DMG, applicable stored critical properties, contributor attribution and application timestamp.
- Primary flat DEF reduction continues to be calculated from primary retained Impact stacks. Enhancement does not create another independent set of six flat DEF reductions.

#### Enhancement at Maximum Capacity

Once six enhancement stacks are retained:

- Compare incoming eligible enhancement contributions with the weakest enhancement stack by stored offensive DMG.
- Only strictly stronger incoming contributions replace existing enhancement records.
- FIFO selects between equally weak retained candidates.
- A replacement changes the corresponding physical or magical percentage-based DEF reduction if its Damage Category differs.
- Weaker or equal contributions do not replace enhancement stacks but can refresh eligible durations and participate in the independent primary/secondary routing procedure.

#### Enhancement Duration and Decay

- Primary Impact and Fracture enhancement share one timer.
- Secondary Impact maintains its own independent timer.
- Natural enhancement decay removes enhancement progression through FIFO before the primary Impact pool begins losing its underlying stacks.
- Losing an enhancement stack does not itself discard or reduce the secondary pool.
- When Fracture (0) naturally reverts to Impact (5), the remaining secondary pool is discarded because the primary pool has fallen below six stacks through natural decay.

#### Enhancement Cleansing

Limited Impact cleansing removes Fracture enhancement stacks first through FIFO. Once the enhancement count reaches zero, further applicable cleansing removes primary Impact stacks through FIFO.

Secondary Impact is also affected by ordinary Impact cleansing. If primary cleansing reduces the primary pool below six stacks, discard the remaining secondary pool.

#### Combination Consumption

- If the primary Fracture pool is selected for an Impact combination, its current enhancement stacks are incorporated along with the primary constituent. The individual combination determines preservation or modification of those effects.
- If the secondary Impact pool is selected, the existing primary Impact pool and Fracture enhancement progression remain unaffected by that consumption.

These rules supersede the older model in which enhancement progression depended on replacing an unenhanced primary Impact record. They do not establish new numerical DEF formulas or change individually established Impact combination effects.

See [[Impact]], [[Status Duration]] and [[Status Cleansing]].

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

The universal secondary physical accumulation mechanic does not automatically create additional secondary pools for elemental statuses.

Individual stack-strength comparisons use stored offensive DMG wherever strength-based replacement applies. Individual elemental completed-set behavior remains governed by its own mechanics.

See [[Fire]], [[Ice]], [[Lightning]] and [[Poison]].

---

## 13. Completed-Set Replacement

When a new completed set competes with an existing completed set, strongest-value retention applies by default, subject to the individually established completed-set mechanics.

### Replacement Rules

| Incoming Completed Set | Existing General Set-Level Behavior |
|---|---|
| Stronger | Replaces the existing set where permitted |
| Equally strong | Replaces the existing set where the established set-level mechanic permits equal replacement |
| Weaker | Existing set is retained |

Completed sets are compared through their applicable total stored values.

The exact strength calculation is determined by the corresponding status or combination.

The strict greater-than rule in Sections 4–5 governs individual stack replacement, including individual constituents of completed physical pools and other pools using individual strength-based retention. It does not silently rewrite separately established whole-set or whole-combination activation and replacement rules. Those mechanics must be reviewed individually if their equality behavior is to change.

### Successful Completed-Set Replacement

Where permitted, a successful whole-set replacement:

- Replaces the existing stored set values.
- Updates contributor attribution.
- Updates applicable contributor eligibility.
- Represents a new completion event where the individual mechanic actually creates a new completed set.

Replacing an individual stack within an already completed pool does not create a new completion event or change the pool's FIFO completion priority.

### Non-Replacing Completed Sets

A rejected weaker completed set:

- Does not replace the stronger stored values.
- Can refresh eligible durations.
- Does not inherently transfer the existing set's DMG attribution.

Duration refreshing, extension retention and fixed-duration restrictions are documented separately.

See [[Status Duration]].

---

## 14. Combination Replacement

Combination replacement is distinct from replacement of individual fundamental status stacks. Completed-set replacement principles apply where their individual combination mechanics permit them.

### General Rules

- Stronger activations receive retention priority where whole-combination replacement is permitted.
- Equally strong activations qualify for whole-combination replacement only where the established individual mechanic permits it.
- Weaker activations preserve the stronger existing stored values.
- Individual combinations may prohibit or restrict replacement.
- Applicable combination participation and ownership restrictions must be fulfilled.
- World Stabilization must permit activation.
- Genuine combination progression has equal priority to new combinations; ordinary refreshing or strength improvements without progression are maintenance.

### Physical Combinations

Enemy-wide physical combinations distinguish between:

- Ownership or registration of the retained combination, where applicable.
- DMG attribution.
- Combination participation.
- Individual retained constituent strength.

Where an individual combination permits it, an eligible incoming contribution can refresh an existing effect, improve retained constituent values or provide applicable participation credit and personal benefits without replacing the entire combination.

Individually reviewed shared physical combinations may instead prohibit whole-combination replacement and duration refreshing, while allowing dynamic constituent improvement. Do not treat older exclusive-ownership or weaker-contribution refreshing rules as overriding these reviewed mechanics.

Individual constituent replacement uses the universal stored-offensive-DMG comparison and requires strictly stronger values unless an explicit exception applies.

[[Viral Wounds]] retains one incorporated Slash set and one incorporated Poison set independently of its individual Viral Stack count, ownership and strength records. Its specialized progression, maintenance and replacement rules take priority over generic whole-combination replacement.

See [[Status Combinations]], [[Status Ownership]] and [[World Stabilization]].

---

## 15. Merging Status Pools

When independently owned status pools merge through party formation or party membership changes, their existing stack counts are not added together.

### Merged Stack Count

**Merged Stack Count = Largest Original Stack Count**

The strongest available stacks from all merging pools are retained until the resulting stack count is reached.

### Selection Priority

Retained stacks are selected using their stored offensive DMG, including applicable stored critical properties. Intrinsic status strength is not an independent comparison criterion.

Where equally strong existing contributions compete for retention during an actual ownership-pool merge, the existing merge-specific preference for the newer application timestamp remains applicable. This is a selection between already retained records during a merge, not permission for equal-strength incoming applications to replace existing stacks during ordinary accumulation.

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

The precise merging behavior for independently retained secondary physical pools, their completion timestamps, and Fracture enhancement records has not been separately established by the secondary accumulation review. Preserve the existing ownership framework without automatically adding pool counts, granting free overflow or inventing a cross-layer transfer rule. Resolve these integration details through [[Status Ownership]].

See [[Status Ownership]] and [[Status Duration]].

---

## 16. Merging Completed Sets

Active completed sets are not reconstructed by merging their individual contributing stacks under the existing whole-set merge rules.

Instead, the strongest existing completed set survives intact.

### Selection Rules

- Stronger completed sets receive priority.
- Equally strong completed sets prioritize the newer completed set under the established merge-specific selection rules.
- The retained set preserves its remaining duration.
- Original contributor attribution is preserved.
- Original stored properties are preserved.
- Merging does not reactivate the retained set.
- Merging does not refresh its duration.

Individual completed-set mechanics may require specialized handling. These whole-set merging rules do not automatically determine how secondary physical pools or Fracture enhancement records merge.

See [[Status Ownership]].

---

## 17. Replacement & Contributor Attribution

Individual stack ownership remains attributable to its original contributor even within a party-shared pool.

### Replacement

When a new stack replaces an existing active stack:

- Future DMG or applicable active effects of the new stack follow its original contributor.
- Previously dealt DMG remains attributed to the original contributor.
- Previously generated aggro remains unchanged.
- Previously earned participation credit remains unchanged.

### Displacement into Secondary Storage

If the replaced primary physical stack enters the secondary pool:

- It retains its original contributor and all stored properties.
- It stops providing its ordinary active status effect.
- Any later incorporation into an eligible combination uses its preserved contribution records according to the individual combination's mechanics.
- Displacement is not a transfer of attribution to the incoming primary contributor.

### Non-Replacing Applications

A successful weaker or equal application does not acquire attribution over a stronger retained stack.

If the incoming stack is stored in the secondary pool, it retains its own original contributor attribution. If it is discarded, it does not become a retained damage contribution.

Combination participation is a separate mechanic and may award credit for eligible contributions without transferring ownership or actual DMG attribution.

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

Exceptions must be documented within their respective individual notes. Older contradictory universal rules are not intentional individual exceptions merely because they remain in an unsynchronized note.

Where relevant, players should be informed through status descriptions, tooltips or appropriate combat feedback.

Stored offensive values remain hidden from players. Successful strength improvements can be communicated through subtle visual feedback such as a brief glow. Exact presentation remains a topic for [[Status Visuals]].

---

## 19. Superseded Mechanics & Documentation Synchronization

The following previous universal individual stacking rules are superseded:

- Comparing intrinsic status strength before stored offensive DMG.
- Automatically replacing an equally strong retained individual stack with a newer incoming stack.
- Discarding all excess physical applications solely because the active physical pool is full.
- Treating physical secondary accumulation as an additional active source of ordinary physical effects.
- Preferentially consuming secondary physical pools when an eligible primary pool is available for the same combination.
- Discarding surviving secondary stacks merely because the primary pool is intentionally consumed by a combination.
- Refreshing secondary pools through applications that are still rebuilding an incomplete primary pool.
- Requiring the primary pool to be completed again before consuming an already completed secondary pool that survived combination consumption.
- Making Fracture enhancement dependent on replacing an unenhanced primary record or requiring maximum enhancement before secondary Impact accumulation begins.
- Resetting a completed pool's combination priority through ordinary stack replacement or duration refreshing.
- Resolving exact competing combination priority ties by higher stored DMG or a fixed internal status order.

The universal secondary accumulation, Fracture integration and combination priority review (questions 1–26) is mechanically finalized. The rules documented here take precedence over contradictory legacy descriptions in the other notes awaiting synchronization.

Related documentation synchronization includes [[Status Duration]], [[Status Cleansing]], [[Slash]], [[Impact]], [[Puncture]], [[Status Combinations]], [[World Stabilization]], [[Viral Wounds]] and [[Status]].

---

## Remaining Development

- Review elemental completed-set behavior and distinguish individual-stack replacement from whole-set replacement.
- Synchronize individual status and combination notes with the universal stored-offensive-DMG comparison and strict individual replacement rule.
- Reconcile older FIFO ordinary replacement references and outdated physical combination cleansing restoration references.
- Integrate revised secondary physical accumulation and Fracture records with party joining, leaving, merging and disbanding rules.
- Implement the finalized sequential combination resolution and completion timestamp tracking; review technical ordering of generated application and damage events without changing the established priority hierarchy.
- Evaluate indefinite retention of powerful stacks during balancing.
- Finalize secondary stack decay intervals and detailed status visualization during balancing and implementation.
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
- [[Viral Wounds]]
- [[Critical Hits]]
- [[Participation and Loot]]
