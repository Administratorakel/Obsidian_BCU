# Puncture & Breach

**Identity:** Increasing vulnerability through structural openings  
**Status Family:** Physical  
**Damage Type:** Puncture  
**Damage Categories:** Physical and Magical  
**Maximum Primary Stacks:** 6  
**Maximum Secondary Stacks:** 6 (effectless until incorporated into a combination)  
**Base Stack Duration:** Undetermined  
**Enhanced Status:** Breach

---

## Overview

Puncture creates openings within the physical or magical structure of an affected entity, increasing its vulnerability to corresponding incoming DMG.

Reaching six primary Puncture stacks transforms the ordinary status into Breach, introducing additional Stability Barrier DMG and enabling Puncture status combinations.

Unlike Impact, Puncture increases incoming DMG rather than directly reducing DEF. Further successful applications to an already full primary pool follow the universal primary/secondary overflow procedure. The secondary pool has its own duration, provides no ordinary Vulnerability or Barrier DMG bonus, and can supply a completed Puncture constituent to eligible combinations.

The completed secondary accumulation, strict stored offensive DMG comparison and universal combination priority rules in [[Status Stacking]] and [[Status Duration]] supersede contradictory older interpretations in this note. Explicit individual combination and weapon exceptions remain applicable.

---

## 1. Puncture Core Mechanics

- Puncture increases incoming DMG of the corresponding Damage Category.
- Puncture exists in two Damage Categories:
    - Physical Puncture.
    - Magical Puncture.
- Physical Puncture increases incoming physical DMG.
- Magical Puncture increases incoming magical DMG.
- Both Damage Categories belong to the same status.
- Each eligible ownership context maintains a primary pool of up to six active stacks and a secondary pool of up to six effectless stacks against the affected entity.
- Physical and magical stacks share the capacity of their respective pool. They do not have separate six-stack limits by Damage Category.
- Individual stacks possess exactly one Damage Category.
- Hybrid stacks do not exist.
- Puncture does not directly reduce DEF.
- Only primary stacks grant ordinary Puncture Vulnerability. Breach's ordinary enhanced Barrier effect requires a completed primary pool.
- Secondary stacks preserve their stored properties and can be consumed by compatible combinations when the secondary pool is complete, but do not grant another ordinary Puncture or Breach effect.

See [[Status Application]] and [[Status Stacking]].

---

## 2. Status Application

Puncture follows the universal status application mechanics.

### Application Sources

Puncture can originate from:

- Ordinary attacks.
- Abilities.
- Explicitly guaranteed applications.
- Weapon-specific mechanics.
- Individually established secondary status effects.

### Application Properties

- Physical and magical Puncture share the corresponding Puncture Chance.
- Individual Damage Categories are determined through the universal application rules.
- Multiple Puncture stacks can be applied through a single attack.
- Each successful application receives its own stored offensive properties, original contributor and application timestamp.
- Successful applications initially fill primary and, after primary completion, follow the overflow rules in Section 8.
- A successful application need not replace a retained stack to count as successful or refresh eligible timers.
- A failed or prevented application does not add a stack, replace a stack or refresh either ordinary pool.
- Individual combinations may establish special application-routing or improvement mechanics. Do not automatically duplicate a contribution into an ordinary pool when an explicit individual combination rule routes it elsewhere.

Puncture applications remain subject to applicable resistance, immunity and established application restrictions, including any individually applicable World Stabilization restriction.

See [[Status Application]], [[Status Resistance]] and [[World Stabilization]].

---

## 3. Individual Stack Strength

Each active primary Puncture stack provides 2.5% DMG Vulnerability corresponding to its Damage Category.

### Physical Puncture

Each active physical Puncture stack provides:

- 2.5% physical DMG Vulnerability.

### Magical Puncture

Each active magical Puncture stack provides:

- 2.5% magical DMG Vulnerability.

### Fixed Intrinsic Strength

The intrinsic Vulnerability strength of each ordinary Puncture stack is independent of:

- Originating offensive DMG.
- Enemy DEF.
- Critical strikes.
- Stored offensive DMG.

All ordinary Puncture stacks therefore possess equal intrinsic status strength under the current design. This intrinsic strength is an effect property, not a separate retention comparison criterion. Stored offensive DMG, including applicable stored critical properties, is the sole universal individual stack-strength comparison criterion.

A stored secondary stack possesses its applicable individual properties, but its ordinary Vulnerability remains inactive while stored in secondary. Retaining a secondary value does not increase the active Vulnerability total.

### Additive Accumulation

Vulnerability originating from retained primary stacks within the same Puncture pool accumulates additively.

The current maximum ordinary Vulnerability within one Damage Category is 15%. Across both Damage Categories, a completed primary pool supplies a total of 15 percentage points distributed according to its retained stacks. Secondary accumulation does not increase either limit.

---

## 4. Stored Stack Properties

Each Puncture stack remembers its applicable:

- Original contributor.
- Ownership context.
- Damage Category.
- Intrinsic Vulnerability strength.
- Stored offensive DMG.
- Applicable stored critical properties.
- Application timestamp.
- Additional explicitly established source properties.

Primary and secondary pools also track their own remaining duration and completion timestamp separately from each stack's application timestamp.

### Stored Offensive DMG

Stored offensive DMG does not determine the fundamental 2.5% Vulnerability strength.

It remains relevant for:

- Weakest-value replacement in either ordinary pool.
- Individual combination scaling.
- Applicable combination strength comparisons.
- Individual contributor attribution where required.

Original stored properties remain preserved through applicable ownership changes. When a primary stack is displaced into secondary, it retains its original offensive value, applicable critical properties, Damage Category, attribution and timestamp. Moving between the two pools does not create another copy of that stack or reset its age.

See [[Status Stacking]], [[Status Damage]] and [[Status Ownership]].

---

## 5. Critical Strike Interaction

Critical strikes do not increase ordinary Puncture Vulnerability.

### Fundamental Vulnerability

- A non-critical active Puncture stack provides 2.5% corresponding Vulnerability.
- An active Puncture stack possessing applicable stored critical properties also provides 2.5% corresponding Vulnerability.
- Critical properties do not independently increase Breach's accumulated ordinary Vulnerability.
- Neither critical nor non-critical secondary Puncture stacks provide ordinary Vulnerability while retained in secondary.

### Stored Critical Properties

Applicable stored critical properties remain relevant to the stored offensive DMG comparison used for individual stack replacement.

They may also contribute to individually established Puncture combination calculations.

Individual combinations determine their applicable critical interactions. Do not introduce a new critical strike calculation or an additional Vulnerability multiplier solely because the universal comparison rule includes applicable stored critical properties.

See [[Critical Hits]], [[Status Damage]] and [[Status Stacking]].

---

## 6. Ordinary Puncture Progression

| Primary Stacks | Status | Ordinary Effect |
|---|---|---|
| 0 | None | No Puncture Vulnerability |
| 1–5 | Puncture | Accumulated corresponding Vulnerability |
| 6 | Breach | Accumulated Vulnerability, additional Barrier DMG and combination eligibility |

Reaching six primary Puncture stacks immediately transforms the status into Breach and establishes the primary completion timestamp.

The sixth primary Puncture stack provides its ordinary 2.5% corresponding Vulnerability before transformation, subject to combination resolution and the effects actually retained for the triggering hit. The application that completes primary does not also create a secondary stack.

There is no separate active six-stack ordinary Puncture state.

### Secondary Progression

| Secondary Stacks | Ordinary Effect | Combination Eligibility |
|---|---|---|
| 0 | None | No completed secondary set |
| 1–5 | None | Incomplete |
| 6 | None | Completed secondary set available for eligible combinations |

The secondary pool does not transform into another active Breach instance. Its completion timestamp is independent of primary completion.

When a valid combination consumes primary, the secondary pool remains stored and continues its independent decay. A completed secondary set can still fulfill the Puncture requirement of a compatible combination while primary is incomplete or empty, provided the other requirements and restrictions permit activation.

---

## 7. Breach

Breach is the enhanced ordinary form of Puncture.

### Core Mechanics

- Represents six accumulated primary Puncture stacks.
- Preserves all six individual stacks and their stored properties.
- Preserves the accumulated Vulnerability of all six active stacks.
- Exists as a single enhanced ordinary status per eligible primary ownership context.
- Does not possess additional enhanced stack progression.
- Increases incoming DMG against Stability Barriers.
- Enables Puncture status combinations.

### Vulnerability Preservation

Reaching Breach does not inherently increase ordinary corresponding DMG Vulnerability beyond the six accumulated active Puncture stacks.

Breach's standalone enhanced benefit is its additional Stability Barrier DMG.

### Additional Applications

Further successful Puncture applications during Breach follow universal strict weakest-value replacement and secondary accumulation.

The primary pool cannot retain more than six underlying Puncture stacks. Up to six additional stacks can be stored in secondary through overflow, but they are not additional active Breach stacks and do not increase ordinary Vulnerability or additional Barrier DMG.

Unlike [[Impact]] / Fracture, Breach has no separate enhanced progression records. Its two ordinary layers are primary and secondary only.

A completed secondary set can be incorporated into an eligible combination according to the applicable individual rules. This does not independently grant an additional ordinary Breach effect before incorporation.

---

## 8. Weakest-Value Replacement & Secondary Accumulation

### Replacement Priority

Use stored offensive DMG, including applicable stored critical properties, as the sole universal strength comparison criterion for individual Puncture stacks.

1. Identify the weakest retained candidate by stored offensive DMG.
2. If multiple retained candidates share the lowest value, select the oldest through FIFO.
3. Replace that candidate only when the incoming stored offensive DMG is strictly higher.

Equal or weaker incoming individual values do not replace retained stacks. An equally strong incoming value cannot replace an existing value merely because the incoming application is newer.

### Fixed Intrinsic Strength

All ordinary Puncture stacks currently possess the same intrinsic strength of 2.5% corresponding Vulnerability. Intrinsic Vulnerability strength does not receive separate comparison priority. Damage Category and application timestamp do not outweigh stored offensive DMG; FIFO only selects among equally weak retained candidates.

### Primary and Secondary Routing

For each successful ordinary Puncture application:

1. If primary contains fewer than six stacks, add the incoming stack to primary. Completing the sixth slot establishes Breach and the primary completion timestamp but does not itself produce a secondary stack.
2. If primary is already full, compare the incoming stored offensive DMG with its weakest retained candidate.
3. If strictly stronger, retain the incoming stack in primary and route the displaced primary stack into secondary with all its original stored properties, contributor attribution and application timestamp.
4. Otherwise, preserve primary unchanged and route the incoming stack itself into secondary.
5. If secondary contains fewer than six stacks, retain the routed stack. Completing its sixth slot establishes its own completion timestamp.
6. If secondary is full, select its weakest retained candidate using the same stored-DMG comparison and FIFO tie selection. Replace it only if the routed stack is strictly stronger. Otherwise discard the routed stack.

One ordinary successful application introduces at most one new stored Puncture stack across primary and secondary. Transferring a displaced primary stack into secondary does not duplicate it.

### Active Vulnerability Distribution

- Physical and magical stacks compete within the same applicable pool.
- Replacing a primary stack with one of a different Damage Category immediately changes the active Vulnerability distribution.
- Replacing, adding or discarding a secondary stack does not independently change active Vulnerability or Breach Barrier DMG.
- Retained incoming stacks preserve their own calculated stored properties and original contributor attribution.
- A newly applied stack has its own application timestamp. A displaced stack entering secondary preserves its original timestamp.
- A completed pool's completion timestamp is not reset by ordinary replacement or duration refreshing.

### Non-Replacing Applications

A successful equal or weaker application:

- Counts as a successful status application.
- Refreshes eligible ordinary timers according to Section 19, even if its routed value cannot be retained in secondary.
- Does not replace an existing value with an equal or weaker value.
- Does not modify the active primary Vulnerability distribution unless another valid resolution event changes primary.
- Does not transfer attribution of an existing retained stack.
- Can fill an available secondary slot or improve secondary through a strictly stronger comparison against that pool.

Failed or prevented applications do not refresh either timer.

### FIFO Distinction

FIFO governs ordinary natural decay, ordinary limited cleansing and selection among equally weak retained replacement candidates. It does not permit equal incoming individual values to replace existing values. Completion-timestamp FIFO used for combination priority is separate from individual stack application-timestamp FIFO.

Physical combination cleansing and proportional constituent reconstruction follow [[Status Cleansing]] and the applicable individual combination note, not an automatic FIFO reduction of incorporated records.

See [[Status Stacking]], [[Status Duration]] and [[Status Cleansing]].

---

## 9. Replacement Example

Breach contains the following six primary Puncture stacks. Secondary is initially empty.

| Application Order | Damage Category | Stored Offensive DMG |
|---|---|---:|
| 1 — Oldest | Physical | 200 |
| 2 | Magical | 100 |
| 3 | Physical | 400 |
| 4 | Magical | 300 |
| 5 | Physical | 600 |
| 6 — Newest | Physical | 500 |

### Initial Vulnerability

- Physical primary stacks: 4.
- Magical primary stacks: 2.
- Physical Vulnerability: 10%.
- Magical Vulnerability: 5%.

### Weaker Incoming Application

An incoming physical Puncture stack possesses 80 stored offensive DMG.

- The weakest primary stack possesses 100 stored offensive DMG.
- The incoming stack does not qualify to replace primary.
- The incoming physical 80 stack enters the available secondary pool.
- Existing primary Vulnerability remains unchanged.
- Both eligible timers refresh independently according to their remaining and incoming durations.

### Stronger Incoming Application

An incoming physical Puncture stack possesses 350 stored offensive DMG.

- The weakest primary stack possesses 100 stored offensive DMG.
- The incoming stack replaces the corresponding magical primary stack.
- The incoming physical stack becomes the newest primary contribution.
- The displaced magical 100 stack enters secondary, preserving its original application timestamp and other stored properties.

### Resulting Vulnerability

- Physical primary stacks: 5.
- Magical primary stacks: 1.
- Physical Vulnerability: 12.5%.
- Magical Vulnerability: 2.5%.
- Secondary contains the physical 80 and magical 100 stacks, neither supplying ordinary Vulnerability.

The total ordinary Vulnerability remains 15 percentage points distributed across the two Damage Categories. Stored offensive DMG changes independently of total fundamental Vulnerability strength.

### Equal-Strength Incoming Application

An incoming magical stack possesses 200 stored offensive DMG, equal to the weakest current primary stack.

- Primary remains unchanged.
- The incoming magical 200 stack enters an available secondary slot.
- Its Damage Category does not cause a primary replacement merely because it differs from the retained candidate.
- Both eligible timers refresh independently.

### Full Secondary Pool

Assume subsequent overflow has filled secondary with six records. A routed value that equals or is below the weakest secondary value is discarded without replacing it. A strictly stronger routed value replaces the weakest secondary candidate, selecting the oldest among equally weak candidates. Even if no stored value changes, successful overflow can refresh both eligible timers.

No new formula for Vulnerability, Barrier DMG or combination scaling is established by these examples.

---

## 10. DMG Vulnerability

Puncture and Breach increase incoming DMG according to their respective physical and magical **primary** stack distribution.

### Formulas

**Physical Vulnerability = Physical Primary Puncture Stacks × 2.5%**

**Magical Vulnerability = Magical Primary Puncture Stacks × 2.5%**

### Breach Vulnerability Distribution

| Physical Primary Stacks | Magical Primary Stacks | Physical Vulnerability | Magical Vulnerability |
|---:|---:|---:|---:|
| 6 | 0 | 15% | 0% |
| 5 | 1 | 12.5% | 2.5% |
| 4 | 2 | 10% | 5% |
| 3 | 3 | 7.5% | 7.5% |
| 2 | 4 | 5% | 10% |
| 1 | 5 | 2.5% | 12.5% |
| 0 | 6 | 0% | 15% |

### Independent Damage Categories

Physical Vulnerability only amplifies applicable physical DMG.

Magical Vulnerability only amplifies applicable magical DMG.

Secondary Puncture does not appear in these ordinary Vulnerability formulas. If incorporated into a combination, its values contribute according to the individual combination's rules, not as a second independently active ordinary Puncture pool.

---

## 11. DMG Calculation

Puncture and Breach amplify applicable incoming DMG after corresponding DEF calculations.

### Calculation Order

1. Determine incoming offensive DMG.
2. Resolve applicable corresponding DEF calculations.
3. Determine effective corresponding DMG Vulnerability.
4. Apply the corresponding Vulnerability modifiers.
5. Resolve remaining applicable damage mechanics.

The complete damage calculation follows [[Damage Calculation]].

### Vulnerability Aggregation

- Identical Vulnerability sources use strongest-value aggregation.
- Different applicable Vulnerability sources stack additively.
- Physical and magical Vulnerability are calculated independently.
- Individual mechanics may establish specific aggregation exceptions.
- An ordinary secondary Puncture pool contributes no active Vulnerability to aggregation.

See [[Status Damage]].

---

## 12. Affected Damage Sources

Puncture and Breach can amplify applicable corresponding DMG originating from:

- Normal attacks.
- Heavy attacks.
- Abilities.
- Damage over Time.
- Other status-generated DMG.
- Combination-generated DMG.
- Other individually established damage sources.

### Damage Category Requirement

The affected damage component must correspond to the applicable Vulnerability Damage Category.

### Provisional Scope

Application to all corresponding damage sources remains provisional.

Individual status effects and combinations may establish specific Vulnerability exclusions or interactions. See Section 17 for Breach's distinct additional Stability Barrier DMG.

See [[Status Damage]] and [[Status Balancing]].

---

## 13. Dynamic Vulnerability

Puncture and Breach Vulnerability is calculated dynamically.

### General Rules

- Every applicable incoming damage instance references the currently effective Vulnerability values.
- Existing DoT effects dynamically respond to changes in Vulnerability.
- Vulnerability is not permanently recorded within a status's stored offensive DMG when that status is applied.
- Natural primary decay immediately modifies the applicable Vulnerability distribution.
- Primary replacement immediately modifies the applicable Vulnerability distribution where the Damage Category distribution changes.
- Primary cleansing immediately modifies the applicable Vulnerability distribution.
- Consumption of primary through a combination removes the consumed ordinary effects; the combination determines which constituent effects it preserves, modifies or replaces.
- Secondary accumulation, replacement and decay do not independently alter ordinary Vulnerability. Secondary consumption does not remove existing primary Vulnerability.

Changes to effective Vulnerability do not inherently modify previously stored offensive properties.

See [[Status Damage]] and [[Status Combinations]].

---

## 14. Triggering-Hit Vulnerability

Successful Puncture applications are resolved before calculating the triggering hit's final DMG.

### General Rules

- Newly retained primary Puncture stacks can amplify the attack responsible for applying them.
- Newly retained primary replacement stacks can affect the triggering hit.
- Transformation into Breach can introduce its applicable additional Stability Barrier DMG before the triggering hit resolves.
- Newly activated Puncture combinations can introduce applicable Vulnerability before the triggering hit resolves.
- Process applicable successful status applications belonging to the originating hit and resolve eligible combinations according to the universal priority framework. The effects remaining or produced by that resolution govern the final triggering-hit calculation.

### Non-Replacing and Secondary Applications

An equal or weaker incoming value that does not change primary does not introduce additional ordinary Vulnerability. A value retained only in secondary likewise introduces no additional ordinary Vulnerability or ordinary Breach Barrier DMG. The triggering hit can still benefit from previously retained primary effects or any individually applicable combination effect activated through a completed secondary set.

### Avoiding Recursive Calculations

The originating offensive DMG stored by an incoming Puncture stack is determined before target-side mitigation and Vulnerability.

The Vulnerability introduced by that stack does not recursively increase its own stored offensive value.

See [[Status Application]], [[Status Combinations]] and [[Status Damage]].

---

## 15. Cross-Party Vulnerability

Puncture and Breach affect the enemy universally.

All attackers can benefit from applicable effective Vulnerability regardless of their ownership context.

### Identical Sources

Independent instances of the same Puncture or Breach Vulnerability source do not ordinarily stack additively.

Only the strongest applicable corresponding Vulnerability takes effect.

### Independent Damage Categories

Physical and magical Vulnerability are evaluated independently.

The strongest physical and magical Vulnerability values do not need to originate from the same ownership context.

### Example

| Ownership Context | Physical Vulnerability | Magical Vulnerability |
|---|---:|---:|
| Party A | 15% | 0% |
| Party B | 5% | 10% |
| Effective Vulnerability | 15% | 10% |

The effective physical Vulnerability originates from Party A.

The effective magical Vulnerability originates from Party B.

Both parties retain their independent underlying ordinary status pools. This example refers to active primary contributions only; their secondary records do not affect the comparison.

### Expiration

When the strongest applicable Vulnerability expires or becomes ineffective, the next strongest active applicable value becomes effective.

Independent status pools do not refresh each other's ordinary durations. The secondary pool of an ownership context is not a fallback source of ordinary Vulnerability when its primary effect expires.

See [[Status Ownership]] and [[Status Damage]].

---

## 16. Different Vulnerability Sources

Vulnerability originating from different applicable mechanics stacks additively by default.

### General Rules

- Ordinary Puncture and Breach Vulnerability follows its applicable source identity.
- Independent instances of identical sources compete through strongest-value aggregation.
- Different Vulnerability sources can increase total effective Vulnerability.
- Physical and magical Vulnerability remain independently calculated.
- Individual combinations may establish specific source interactions or exclusions.

### Limitations

The 15% maximum within one Damage Category represents ordinary Puncture's six-active-primary-stack limit within one ownership context. Secondary accumulation does not create an additional 15% ordinary Vulnerability.

This does not establish a universal total Vulnerability cap.

Potential limitations on accumulated Vulnerability remain subject to numerical balancing.

See [[Status Damage]] and [[Status Balancing]].

---

## 17. Breach Stability Barrier DMG

Breach increases incoming DMG against Stability Barriers.

### General Application

The additional Barrier-specific DMG applies to all applicable attacks against the affected entity, regardless of:

- Weapon type.
- Damage Type.
- Damage Category.
- Whether the attack applies another Puncture stack.
- Which player attacks the affected entity.

The additional effect is not restricted to the contributor responsible for creating Breach.

Ordinary Breach's additional Barrier DMG depends on its completed active primary pool. Completing or maintaining secondary does not provide another ordinary Barrier-specific bonus. If secondary is incorporated into a combination, the combination's individual rules determine its Barrier interaction.

### Ordinary Vulnerability

Breach's accumulated ordinary Puncture Vulnerability remains applicable according to the general damage and Stability Barrier rules.

The additional Barrier-specific DMG is distinct from ordinary corresponding Vulnerability.

### Non-Overflow Rule

Additional Barrier-specific DMG generated by Breach cannot carry over into HP DMG when the Stability Barrier is destroyed.

Only ordinary damage components follow the applicable general Barrier overflow rules.

### Example

An attack possesses:

- 100 ordinary applicable DMG.
- 50 additional Barrier-specific DMG generated by Breach.

The additional 50 Barrier-specific DMG can contribute toward destroying the Stability Barrier.

Any unused portion of that additional 50 DMG cannot be transferred into HP DMG.

The exact resolution of the ordinary damage component follows the general Stability Barrier system.

The values used in this example are illustrative.

### Remaining Development

- Exact additional Barrier DMG value.
- Exact additional Barrier DMG formula.
- Applicable status-generated damage interactions.
- Independent Barrier DEF interactions.
- Cross-party Breach Barrier modifier aggregation.
- Contribution attribution for additional Barrier-specific DMG.

See [[Stability Barrier System]], [[Status Damage]] and [[Status Balancing]].

---

## 18. Natural Status Synergies

Puncture can amplify applicable DMG generated by other statuses without forming an actual status combination.

### Physical Vulnerability

Physical Puncture and Breach amplify applicable physical status DMG.

### Magical Vulnerability

Magical Puncture and Breach amplify applicable magical status DMG.

### Slash & Laceration

Puncture and Breach can amplify corresponding Slash and Laceration DMG despite Slash's provisional complete corresponding DEF penetration.

### Impact & Fracture

Puncture Vulnerability can coexist with Impact and Fracture DEF reduction.

These mechanics modify different target-side properties.

### Combination Independence

Natural status synergies:

- Do not require Breach.
- Do not inherently consume either status.
- Do not require actual combination activation.
- Can benefit eligible independent ownership contexts.

Only active ordinary Puncture effects, or effects provided through an individually established combination, supply applicable Vulnerability. Secondary Puncture does not independently amplify another status.

### Combination Restrictions

Puncture cannot directly form a status combination with Slash or Impact.

See [[Slash]], [[Impact]] and [[Status Damage]].

---

## 19. Shared Duration & Independent Secondary Timer

Puncture and Breach share the same ordinary primary base duration. Within one ownership context, all active physical and magical primary stacks share one expiration timer. The secondary pool has its own independent shared expiration timer for its retained physical and magical stacks.

Individual ordinary stacks do not possess independent expiration timers.

### Successful Applications

For each eligible timer:

**Resulting Duration = max(Current Remaining Duration, Incoming Duration)**

- While primary is incomplete, successful applications fill and refresh primary only, including the application that completes the sixth primary slot.
- Once primary is already full, a subsequent successful overflow application refreshes both eligible timers independently.
- Overflow includes stronger primary replacement followed by displacement into secondary and direct routing into secondary when the incoming value is equal or weaker than the weakest primary value.
- Both eligible timers can refresh even if secondary is full and the routed value fails to replace any retained value.
- Shorter incoming durations cannot shorten either existing timer.
- Equal or weaker applications do not replace individual stored values but can still refresh eligible timers and supply available secondary storage.
- If a valid combination consumes primary, secondary retains its existing timer and continues its independent decay while primary rebuilds.
- While primary is incomplete after consumption, new applications cannot replenish or refresh the surviving secondary pool.
- Secondary refreshing resumes only after primary is complete again and another successful application reaches overflow.
- Replacing a retained stack or refreshing its pool does not reset a still-complete pool's completion timestamp.
- Combination duration refreshing, extensions and fixed-duration restrictions follow the individual combination's own rules.

### Failed Applications

Failed or prevented applications refresh neither ordinary timer.

### Independent Ownership Contexts

Independent players and parties possess independent primary and secondary Puncture durations.

One ownership context cannot ordinarily maintain another context's status through new ordinary applications.

### Base Duration

The exact ordinary Puncture and Breach base duration remains undecided. The applicable incoming duration and independent secondary decay follow the universal physical duration rules. No new Puncture duration or decay interval is established by the secondary pool review.

See [[Status Duration]], [[Status Stacking]] and [[Status Ownership]].

---

## 20. Breach Natural Decay

Breach follows gradual natural FIFO decay of its active primary pool. The secondary pool follows its own independent gradual FIFO decay.

### Natural Primary Expiration

When ordinary Breach reaches its primary expiration point:

- The oldest retained primary Puncture stack is removed through FIFO, irrespective of its stored offensive DMG.
- Breach reverts to ordinary Puncture with five primary stacks.
- The removed stack's corresponding 2.5% Vulnerability disappears.
- The remaining five primary stacks retain their stored properties and original attribution.
- The additional ordinary Stability Barrier DMG is removed.
- The primary completion timestamp is lost.
- The entire remaining secondary pool is immediately discarded, including its stored records, timer and completion timestamp, because primary has fallen below six through natural decay.
- No remaining secondary stack automatically refills primary.
- Eligibility from the previous completed Puncture pools is lost until an eligible pool is completed again.

### Remaining Vulnerability

The remaining ordinary Puncture Vulnerability is recalculated according to the surviving physical and magical primary stack distribution.

### Independent Secondary Expiration

When the secondary timer expires, remove the oldest retained secondary stack and restart the applicable decay timer if stacks remain. Losing secondary completion clears its completion timestamp. Secondary decay does not reduce primary, remove active Breach, or modify ordinary Vulnerability or Barrier DMG.

### Combination Consumption Exception

Intentional consumption of primary through a valid combination is not natural primary decay. It therefore does not discard the surviving secondary pool. Section 33 describes primary-first combination consumption and continued secondary eligibility.

### World Stabilization

Natural Breach decay does not itself trigger World Stabilization.

See [[Status Duration]] and [[Status Stacking]].

---

## 21. Ordinary Puncture Natural Decay

Ordinary Puncture gradually loses its remaining primary stacks through FIFO.

### Primary Decay Procedure

When the applicable primary expiration timer ends:

1. Remove the oldest remaining ordinary primary Puncture stack.
2. Remove its corresponding 2.5% Vulnerability.
3. Preserve the remaining individual stack properties and original contributor attribution.
4. Restart the applicable primary decay timer if stacks remain.
5. Remove the ordinary active status and its primary timer completely if no primary stacks remain.

The threshold-loss rule applies when natural primary decay removes completion from a previously completed pool. A secondary pool retained specifically through valid primary combination consumption continues its independent decay while primary is incomplete. Do not automatically erase that surviving pool merely because a rebuilding primary pool contains fewer than six stacks.

### Secondary Decay Procedure

When the independent secondary timer ends:

1. Remove the oldest retained secondary Puncture stack through FIFO.
2. Preserve the remaining secondary records, including original stored values, categories, attribution and timestamps.
3. Clear the secondary completion timestamp if completion is lost.
4. Restart the applicable secondary decay timer if stacks remain.
5. Remove the secondary pool and its timer when no records remain.

This procedure supplies no ordinary Vulnerability removal event because the secondary records provided no ordinary Vulnerability. Secondary decay does not affect the primary timer or the active primary effect.

### Restoring Breach

Applying an eligible sixth primary Puncture stack immediately transforms ordinary Puncture into Breach.

The additional ordinary Stability Barrier DMG becomes active again. A new primary completion timestamp is established. Applicable combination eligibility is then evaluated according to the universal priority rules. The sixth primary application does not itself refresh or supply another secondary record; ordinary overflow resumes with a further successful application while primary is full.

If a scheduled natural expiration and eligible refreshing application or activation occur on the same simulation tick, follow the application-before-expiration and individual event-ordering rules in [[Status Duration]].

The final natural decay interval remains subject to numerical balancing.

See [[Status Duration]] and [[Status Stacking]].

---

## 22. Status Lifecycle

### Primary Ascending Progression

Puncture (1–5) → Breach (6 primary)

### Primary Descending Progression

Breach → Puncture (5–1) → No active ordinary status

### Secondary Progression

After primary completion, subsequent successful overflow applications can build secondary from one through six effectless stacks. Secondary completion makes its stored constituent set available to eligible combinations. It has no separate enhanced ordinary status name or independent active Breach effect.

### General Rules

- There is no separate active ordinary Puncture state containing six stacks.
- Breach preserves six underlying active primary Puncture records.
- There are no additional universal Breach enhancement stacks.
- Secondary is a separate accumulation pool, not additional Breach enhancement progression.
- Primary and secondary completion timestamps are independent.
- Natural primary threshold loss and cleansing discard secondary according to the universal rules.
- Valid primary combination consumption preserves the secondary pool, which remains effectless and continues its own natural decay.
- New applications rebuild primary before they can replenish or refresh secondary again.
- Secondary consumption leaves the primary pool and its ordinary effects unchanged.
- Individual combinations can incorporate or modify the effects and stored values of their consumed Puncture constituent.

---

## 23. Multiplayer Ownership

### Solo Players

Independent solo players ordinarily maintain independent primary and secondary Puncture pools against the affected entity.

### Parties

Members of the same party contribute to a shared ordinary Puncture accumulation system against the affected entity.

- The six-primary-stack capacity and six-secondary-stack capacity are shared within the party, not granted individually to every member.
- Physical and magical contributions share the respective pool capacities.
- Weakest-value replacement evaluates the retained contributions collectively within the applicable pool.
- Eligible successful applications refresh the applicable shared primary and secondary timers according to overflow rules.
- Individual stored properties, timestamps and original contributor attribution remain preserved.
- The party can prepare a completed secondary constituent without granting a second ordinary Breach effect.

### Independent Parties

Independent parties maintain separate Puncture primary and secondary pools.

They do not ordinarily replace or refresh another party's retained ordinary stacks.

Their effective ordinary Vulnerability follows the universal enemy-wide aggregation framework, using active primary effects rather than secondary records.

### Party Changes

Party joining, leaving, merging and disbanding follow [[Status Ownership]], [[Status Stacking]] and [[Status Duration]].

Existing contributions do not automatically disappear or transfer when their original contributors change ownership contexts. Original attribution remains preserved. Do not add independent pool counts together to create free completion or assume that a merging operation transfers a completed secondary pool into primary.

The exact reconciliation of independently retained secondary records, primary threshold exceptions, completion timestamps and durations during ownership-context merging remains a cross-system implementation topic. No additional merging or duration-reset formula is established here.

### Companions

Companion-generated Puncture follows the applicable owner-based contribution and attribution rules.

---

## 24. Contribution & Attribution

Puncture primarily generates offensive debuffs rather than independently dealing status DMG.

### Stored Stack Attribution

Each retained stack preserves its original contributor.

Successful replacement introduces the incoming contributor's stored properties for the corresponding replaced record. Previously earned contribution credit remains preserved.

A primary stack transferred into secondary retains its original contributor and stored attribution records. It ceases supplying ordinary Vulnerability from primary but remains available as a stored secondary contribution. Later incorporation into a combination follows its individual contribution and actual DMG attribution rules.

### Combination Contribution

Stored Puncture values may contribute toward individually established combination calculations and participation credit, whether sourced from a completed primary or secondary set.

Actual combination DMG attribution remains distinct from ordinary status ownership, retained constituent attribution and combination participation registration.

### Ordinary Status Application Contribution

The universal applicability and numerical weighting of ordinary status application contribution credit remain subject to development.

Successful applications that do not replace a value remain successful; no new contribution weighting or additional credit is granted solely because a primary record enters secondary.

See [[Impact]] for the established non-replacing application contribution interaction during Fracture progression.

### Aggro

Ordinary Puncture applications do not inherently generate additional status application aggro.

Any independently generated applicable DMG follows ordinary aggro attribution.

### Remaining Development

- Contribution weighting of non-damaging Vulnerability effects.
- Attribution of additional Breach Barrier DMG.
- Universal status application contribution credit.
- Consistent attribution of stored secondary values subsequently incorporated into combinations.

See [[Participation and Loot]], [[Status Ownership]] and [[Targeting and Aggro]].

---

## 25. Resistance & Immunity

### Status Chance Resistance

Puncture applications follow ordinary Status Chance Resistance.

Explicitly guaranteed applications bypass ordinary Status Chance Resistance but remain subject to applicable application restrictions.

### Application Immunity

Puncture Application Immunity prevents corresponding Puncture applications from succeeding. Prevented applications cannot build primary or secondary, replace stored values, or refresh either ordinary timer.

### Effect Immunity

Applicable Effect Immunity may suppress corresponding Vulnerability or other applicable effects without necessarily preventing underlying Puncture accumulation.

Individual enemy mechanics determine applicable exceptions. Successful permitted applications can still follow ordinary pool routing even when the affected entity is immune to the active effect.

### Status DMG Resistance

Ordinary Puncture does not independently generate status DMG.

Status DMG Resistance does not inherently reduce its non-damaging Vulnerability strength.

Individual effects may establish specialized interactions.

### Duration Resistance

Puncture and Breach currently follow the provisional physical status rule of ignoring resistance-based duration adjustments. Primary and secondary remain governed by their independent ordinary timers and the established physical duration rules.

See [[Status Resistance]] and [[Status Duration]].

---

## 26. Ordinary Puncture Cleansing

Limited cleansing of ordinary Puncture follows FIFO and affects both ordinary primary and secondary pools within the applicable scope.

### Removed Stacks

- Removing a primary stack removes its corresponding active 2.5% Vulnerability.
- Removing a secondary stack removes only that stored record and its potential availability for a later combination; it does not remove an additional active Vulnerability modifier.
- Natural decay and ordinary cleansing use the oldest applicable retained records, not the weakest stored offensive DMG.
- When cleansing reduces completed primary below six stacks, discard its remaining secondary pool immediately. This includes its timer and completion timestamp.

### Remaining Stacks

Surviving stacks preserve their:

- Intrinsic Vulnerability strength.
- Damage Category.
- Stored offensive DMG.
- Applicable stored critical properties.
- Application timestamp.
- Contributor attribution.
- Remaining duration of the relevant surviving ordinary pool.

Cleansing does not refresh or inherently shorten the surviving timer. Losing completion removes that pool's completion timestamp; if completion is later regained, the pool receives a new completion timestamp.

### Complete Cleansing

Complete ordinary Puncture cleansing removes both ordinary pools and their associated timers and completion records, including any active Breach effect in scope. Independent ownership contexts follow the applicable universal cleansing scope.

### Cleansing Allocation

Ordinary physical cleansing affects both layers. The exact number of records removed and allocation of a particular limited cleanse follow [[Status Cleansing]] and the individual cleansing effect. Do not introduce an unconfirmed primary-only, secondary-only, or globally shared stack budget merely to resolve an implementation detail.

Ordinary Puncture cleansing is distinct from cleansing an incorporated Puncture constituent within an active combination. The latter follows the individual combination and universal combination cleansing rules.

See [[Status Cleansing]], [[Status Duration]] and [[Status Stacking]].

---

## 27. Breach Cleansing

Removing any of Breach's six remembered active primary Puncture stacks reduces the status below its completion threshold.

### Limited Cleansing

When limited cleansing removes one or more primary stacks:

- Breach is removed.
- Additional ordinary Stability Barrier DMG is removed.
- Surviving underlying primary stacks become ordinary Puncture stacks.
- Surviving ordinary Vulnerability remains preserved.
- Remaining stored offensive properties, categories and attribution remain preserved.
- Primary completion is lost.
- Any remaining secondary pool is discarded because cleansing has reduced completed primary below six.
- Eligibility from those previous completed ordinary Puncture sets is lost until an eligible pool is completed again.

Ordinary limited Puncture cleansing also affects secondary according to the applicable cleanse. Removing secondary records alone does not remove Breach or its primary Vulnerability and does not change primary's timer or completion timestamp.

### Example

A context possesses Breach and a completed secondary pool. An applicable limited cleanse removes one primary stack.

- The oldest applicable primary Puncture stack is removed through FIFO.
- Its corresponding 2.5% Vulnerability disappears.
- Breach's additional ordinary Stability Barrier DMG is removed.
- Primary reverts to ordinary Puncture with five stacks.
- The surviving primary timer is preserved.
- Any remaining secondary records are discarded; their timer and completion timestamp end.

This example does not establish the number of records that the same cleanse directly removes from secondary. The primary threshold-loss consequence applies regardless of that allocation.

### Complete Cleansing

Complete ordinary Breach cleansing removes the underlying primary and secondary Puncture records and their associated effects and timers within its scope.

### Combination Consumption Distinction

Valid primary consumption by an eligible Puncture combination is not cleansing. The completed secondary pool survives intentional primary consumption. Cleansing the active combination itself is governed separately by Section 34 and the applicable individual combination rules.

See [[Status Cleansing]] and [[Status Duration]].

---

## 28. Contributor Absence & Enemy Transformation

### Contributor Absence

Existing Puncture and Breach contributions remain active or stored, as appropriate, when their originating contributor:

- Dies.
- Disconnects.
- Leaves the affected area.
- Changes parties.

Original stored properties and contributor attribution remain preserved in the applicable pool. Ordinary ownership and duration rules continue governing the retained contributions. A secondary record remains effectless and continues its independent timer; contributor absence does not itself promote or duplicate it into primary.

### Enemy Transformation

Enemy transformation without actual death does not inherently remove existing Puncture or Breach, including retained secondary records and their independent timer.

Individual enemy mechanics may establish exceptions.

See [[Status Ownership]] and [[Status Duration]].

---

## 29. Healing & Invulnerability

### Healing

Ordinary healing does not inherently remove Puncture or Breach.

Healing abilities possessing explicitly established cleansing effects may remove applicable stacks according to their scope and cleansing mechanics.

### Invulnerability

Invulnerability does not inherently remove existing Puncture or Breach or suspend their ordinary duration and decay.

Applicable incoming DMG remains subject to the corresponding invulnerability rules.

Existing Vulnerability remains governed by its ordinary mechanics. Secondary remains effectless and continues its independent duration and decay unless an explicit individual mechanic establishes otherwise.

See [[Status Damage]] and [[Status Cleansing]].

---

## 30. Puncture Status Combinations

An incomplete ordinary Puncture pool cannot by itself fulfill the ordinary physical completion requirement of a Puncture combination.

Both a completed primary pool (Breach) and a completed secondary pool can provide the Puncture constituent, subject to the universal and individual combination requirements. Secondary does not need to become an active ordinary Breach instance before consumption.

### Existing Combinations

| Elemental Partner | Combination |
|---|---|
| [[Fire]] | [[Internal Combustion]] |
| [[Ice]] | [[Frost Penetration]] |
| [[Lightning]] | [[Short Circuit]] |
| [[Poison]] | [[Toxic Infiltration]] |

### General Requirements

- An eligible completed Puncture pool must be available within the applicable ownership context.
- The required compatible elemental completion conditions must be fulfilled within the applicable context.
- Solo players and parties can activate combinations.
- One player can supply both constituent statuses.
- Different members of the same party can supply the respective constituent statuses.
- Combination eligibility is evaluated automatically.
- Applicable active-family, ownership, participation and individual restrictions must be fulfilled.
- Applicable World Stabilization restrictions must permit activation.
- A completed secondary pool can remain eligible while primary is incomplete following valid primary combination consumption.
- If both physical pools qualify for the same combination, primary is selected first.
- A restriction preventing activation does not by itself consume a prepared set.

### Universal Combination Priority

The priority hierarchy for eligible opportunities is:

1. New combinations and genuine combination progression, at equal priority.
2. Combination maintenance, including eligible duration refreshing or retained-value improvement that does not constitute genuine progression.
3. Ordinary sixth-stack payoffs, when no eligible combination takes priority.

Elemental and physical combinations have equal priority within the same tier. When they compete for the same completed set, choose the oldest eligible completed partner set according to its completion timestamp. If competing combinations have identical priority and completion timestamps, select randomly between them. Stored offensive DMG and a predetermined physical/elemental or status-family order are not additional tie-breakers for genuinely simultaneous equal-priority combination opportunities.

The primary-first rule applies when both physical pools qualify for the same combination. Resolve eligible combinations sequentially and reevaluate the current state after each successful activation. No completed set may be consumed twice. Explicit individual preservation mechanics remain governed by the corresponding combination.

For applications originating from one hit, process the relevant successful applications before checking competing combination eligibility. See [[Status Combinations]] for individual exceptions and precise event ordering.

### Completion Timestamps

Each pool records its own completion timestamp on reaching six stacks. Refreshing or replacing a stack in a still-complete pool does not change that timestamp. Losing completion and subsequently regaining it creates a new timestamp. Consumption removes the consumed pool's completion record without resetting the other pool's completion record.

### Automatic Reevaluation

Immediately reevaluate prepared combinations when applicable World Stabilization restrictions expire or when a previously blocking combination expires. A further successful application is not required if the prepared constituents remain complete and otherwise eligible. Resolve any competition according to the universal hierarchy.

### Terminology

These remain referred to as Puncture combinations. The term Breach refers to the completed ordinary active primary state, not a second ordinary effect granted by completed secondary.

See [[Status Combinations]], [[Status Stacking]], [[Status Duration]] and [[World Stabilization]].

---

## 31. Puncture Combination Scaling

Each Puncture combination possesses individually designed scaling mechanics.

### Potential Scaling Properties

Depending on the combination:

- Stored offensive DMG of remembered Puncture stacks.
- Applicable stored critical properties.
- Physical and magical Vulnerability distribution associated with the incorporated constituent.
- Preserved Breach Barrier DMG, where the individual combination establishes that effect.
- Stored elemental contributions.
- Specialized combination progression.

### Fundamental Vulnerability Distinction

The fixed 2.5% ordinary Vulnerability of each active primary Puncture stack does not imply that every completed Puncture constituent possesses identical combination strength.

Stored offensive values remain available for individually established combination calculations. The secondary pool retains the necessary constituent records but supplies no ordinary Vulnerability or ordinary Barrier-specific bonus before incorporation.

When a combination uses secondary, its own rules determine how those stored values contribute to the combination effect. Do not assume that secondary consumption automatically duplicates ordinary Breach, preserves an additional ordinary Barrier bonus, or grants a second independently active set of Vulnerability modifiers.

No universal scaling formula exists for all Puncture combinations. The universal strict stored-offensive-DMG comparison governs individual stack retention, not every whole-set or whole-combination scaling formula.

---

## 32. Puncture Combination Ownership

Puncture combinations follow the revised shared physical combination framework and their explicit individual mechanics. Distinguish ordinary ownership-context-specific accumulation from enemy-wide retained combination state, stored contributor attribution and participation.

### Enemy-Wide Instances and Ownership Limits

Do not treat legacy exclusive ownership transfer, once-per-party contribution, or coexistence of different active Puncture combinations as universal defaults. The revised shared physical combination rules and individual notes govern eligibility and concurrent effects. Applicable ownership or active-family restrictions must still be checked before activation. Individual progression and maintenance exceptions remain valid.

### Contributions to Existing Combinations

Eligible contributions may provide:

- Genuine combination progression.
- Combination maintenance.
- Retained constituent improvement where individually permitted.
- Participation credit.
- Individually established contributor-specific benefits.

Refreshing and complete combination replacement occur only when the individual combination permits them. Actual combination DMG attribution remains distinct from participation credit and applicable combination registration.

Where eligible individual constituent replacement applies, use the universal stored-offensive-DMG comparison requiring strictly stronger values unless an explicit individual exception applies. Do not infer universal whole-combination replacement from this individual-stack rule.

An existing combination can restrict further activation or route applicable incoming contributions according to its own rules. A completed secondary set does not automatically bypass a restriction. Existing ordinary primary and secondary pools remain distinct from incorporated combination records, even where an individual combination retains or improves constituent values.

The remaining synchronization of legacy ownership and participation documentation is governed by [[Status Combinations]] and [[Status Ownership]]. The revised framework is not a reason to silently overwrite individual Puncture combination mechanics before their respective reconciliation.

See [[Status Ownership]], [[Status Combinations]] and [[World Stabilization]].

---

## 33. Breach Incorporation Into Combinations

Puncture combinations incorporate their eligible Puncture constituent according to their individual mechanics.

### Preserved Vulnerability

Existing Breach Vulnerability can remain effective in an applicable incorporated form during a Puncture combination, according to the individual combination's established preservation and modification behavior.

A completed secondary constituent provides stored Puncture values for the same compatibility requirement, but does not independently supply ordinary Vulnerability before incorporation. Its use does not remove or weaken the active primary pool merely because a Puncture combination activates.

### Stability Barrier DMG

Breach's additional Stability Barrier DMG may be:

- Preserved.
- Enhanced.
- Modified.
- Replaced by a specialized Barrier mechanic.

The corresponding individual combination determines its exact behavior. Incorporating secondary does not automatically create a duplicate independent ordinary Breach Barrier bonus. Preserve the established non-overflow rule for ordinary additional Breach Barrier DMG; individual combination-specific Barrier effects follow their own rules.

### Primary and Secondary Consumption

When both completed Puncture pools qualify for the same combination:

- Select primary first.
- Consume or incorporate the selected primary constituent according to the individual combination's established rules.
- Its active ordinary Vulnerability and Breach-specific effects are incorporated, converted or removed according to that combination.
- The secondary pool remains intact and effectless, retaining its stored records, original completion timestamp if complete, and independent remaining duration.
- Intentional primary consumption does not count as natural decay or cleansing.

After primary consumption, new ordinary applications rebuild primary before they can replenish or refresh secondary. An existing complete secondary set remains available for an eligible combination even if primary is incomplete or empty.

When secondary is selected:

- Consume its contributing completed set according to the individual combination's requirements.
- Do not consume or weaken the primary pool merely because the secondary set was used.
- Primary retains its existing ordinary Vulnerability, applicable Breach effect if complete, remaining duration and completion timestamp.
- Secondary did not independently supply ordinary Vulnerability or Barrier DMG before incorporation.

A consumed set cannot be consumed again. Any individual mechanic that explicitly preserves a set continues to govern that set, subject to the applicable eligibility and event-resolution rules.

### Example — Independent Consumption

| Event | Primary Puncture | Secondary Puncture |
|---|---:|---:|
| Breach reached | 6 | 0 |
| Six subsequent successful overflow applications | 6 | 6 |
| Eligible combination consumes primary | 0 | 6 |
| Two new ordinary Puncture applications | 2 | 6 |
| Eligible further combination consumes secondary | 2 | 0 |

The example assumes secondary does not decay in the interval and a compatible elemental set plus all relevant restrictions permit each activation. The second activation is not guaranteed merely because six secondary stacks are available; an active combination, stabilization or other individual restriction can prevent it.

### Individual Combination Properties

Each combination determines:

- Preservation or modification of ordinary Vulnerability.
- Additional Vulnerability progression.
- Stability Barrier DMG behavior.
- Stored offensive DMG scaling.
- Applicable duration.
- Applicable improvement, refreshing or replacement behavior.
- Specialized progression.
- Whether incorporated Puncture effects decay.
- Behavior of additional Puncture applications, including individual routing into existing combination improvement.
- Expiration effects.
- Lingering phases.
- Individual exceptions.

### Additional Puncture Applications

Continued ordinary Puncture applications may contribute toward independently rebuilding Breach and secondary accumulation where permitted.

Any special routing or interaction between independently accumulated Puncture and incorporated Breach is determined by the individual combination and revised shared physical combination framework. Do not grant simultaneous ordinary accumulation and combination improvement from the same application unless the applicable mechanics explicitly allow both.

### Expiration

Transition back into ordinary Puncture or Breach upon combination expiration is not a universal rule.

Individual combinations determine their applicable expiration behavior. Expiration can remove an activation restriction and therefore triggers immediate eligibility reevaluation.

### Remembered Constituent Stacks

Physical combinations must retain sufficient information about their original and subsequently retained constituent stacks to resolve individual combination scaling, improvement, attribution and potential cleansing reconstruction.

Remembered constituent records are distinct from independently accumulated primary and secondary Puncture records. Do not duplicate retained values as additional ordinary active Puncture stacks merely because a combination preserves a related effect.

See [[Status Combinations]], [[Status Cleansing]], [[Status Stacking]] and [[Status Duration]].

---

## 34. Puncture Combination Cleansing

Follow the revised shared physical combination cleansing framework and the individual combination's explicit rules rather than the older exclusive-owner FIFO restoration procedure.

### Constituent Reconstruction

For combinations using proportional reconstruction, reconstruct ordinary constituent contributions for their respective contributing groups from currently retained values: 50% of each group's applicable retained constituent value divided over three ordinary stacks per contributed constituent, with strongest-three comparison where applicable.

Preserve appropriate stored properties, Damage Category and contributor attribution according to the applicable individual reconstruction rules. Puncture's fixed ordinary 2.5% Vulnerability and its stored offensive DMG are distinct properties. The proportional reconstruction of stored offensive values does not establish a new ordinary per-stack Vulnerability formula or transfer a combination-specific Vulnerability bonus into ordinary stacks.

Do not invent conversion formulas for specialized stored values. Individually established cleansing exceptions take precedence.

### Independently Accumulated Puncture

Compare eligible reconstructed records with independently accumulated ordinary records according to the applicable reconstruction rule, rather than adding free records above its specified count.

Reconstructed ordinary Puncture does not itself retain Breach, additional Breach Barrier DMG or combination-specific modifiers. Apply its ordinary Vulnerability according to the retained stack category distribution and its ordinary status duration according to the applicable reconstruction rules.

The precise interaction of reconstruction with independently accumulated primary and secondary records remains a synchronization topic for [[Status Cleansing]]. This review does not establish an additional secondary reconstruction, redistribution or promotion formula. Where ordinary cleansing reduces completed primary below six, discard remaining secondary according to the universal threshold-loss rule.

### Complete Entity Cleansing

Complete entity cleansing also removes reconstructed ordinary constituent stacks and both ordinary Puncture pools within its scope, in addition to the applicable active combination effects.

### World Stabilization

Combination cleansing does not itself trigger a new Puncture Stabilization restriction. Existing stabilization remains unaffected. Individual combination-specific rules remain applicable.

See [[Status Cleansing]], [[Status Duration]] and [[World Stabilization]].

---

## 35. Puncture Stabilization

Puncture Stabilization restricts applicable Puncture combination activation. Follow the revised enemy-wide/shared physical framework and individual combination exceptions in [[World Stabilization]], rather than treating legacy personal and party-wide restrictions as universal.

### Ordinary Accumulation During Stabilization

Where stabilization restricts combination activation rather than ordinary application:

- Ordinary Puncture applications remain possible.
- Ordinary primary Puncture stacks can accumulate.
- Breach can be reached.
- Breach's ordinary enhanced effects remain available.
- Secondary accumulation through ordinary overflow remains possible.
- Eligible ordinary replacement and duration refreshing remain possible.
- Restricted Puncture combinations cannot activate until their applicable restrictions permit activation.

Prepared constituent sets are not consumed solely because activation is blocked. They retain their applicable ordinary timer and decay behavior. Secondary remains effectless.

### Application Restrictions

Where an individually established restriction prevents ordinary Puncture application itself, it prevents the restricted application from adding or replacing primary or secondary records, contributing toward ordinary completion, or refreshing either timer. Guaranteed applications do not inherently bypass such a restriction.

A combination-only restriction does not automatically impose an ordinary application restriction.

### Unaffected Mechanics

A combination-only stabilization restriction does not inherently prevent:

- Direct Puncture DMG.
- Ordinary attacks.
- Abilities.
- Other status applications.
- Benefiting from existing applicable Vulnerability.
- Benefiting from existing applicable Breach Barrier modifiers.
- Ordinary accumulation permitted within the actual restriction's scope.
- Activation of otherwise eligible combinations outside the actual restriction's scope.

Any individually established application restriction applies only within its actual scope.

### Automatic Reevaluation

Immediately reevaluate prepared Puncture combinations when applicable stabilization expires or a blocking active combination ends. No additional application is required if the prepared sets remain complete and otherwise eligible. Apply the universal combination priority hierarchy and the primary-first selection rule when both physical pools qualify for the same combination.

### Individual Stabilization Timing

Each Puncture combination determines its applicable stabilization duration and timing relative to active and lingering phases.

Natural Breach or ordinary Puncture decay does not itself trigger stabilization.

See [[World Stabilization]], [[Status Combinations]] and the individual combination notes.

---

## 36. Visual Representation

### Established Ordinary Puncture Representation

- Physical Puncture stacks are represented through a grayish color.
- Magical Puncture stacks are represented through a pinkish color.
- One shared ordinary status icon displays the total active primary stack count.
- Color distribution indicates the number of active physical and magical stacks.

### Established Breach Representation

- Breach is displayed as a single enhanced ordinary status.
- Its underlying primary Puncture stacks are not displayed as six separate active status effects.
- Breach must remain distinguishable from ordinary Puncture.

### Secondary Accumulation Representation

The secondary pool must not appear to grant a second active ordinary Puncture or Breach effect. Its stored count, availability for combinations and independent duration should be distinguishable from the active primary Vulnerability display when that information is presented.

The exact layered indicator, tooltip, secondary duration display and completion feedback remain deferred to [[Status Visuals]]. Stored offensive values remain hidden from players. Successful retained stack improvements should use a subtle glow or comparable feedback consistent with the established shared physical combination visualization principles; exact presentation and which ordinary pool events require separate feedback remain design topics rather than new numerical mechanics.

### Additional Visual Requirements

- Ordinary primary stack accumulation.
- Remaining shared primary duration.
- Active physical and magical Vulnerability distribution.
- Changes in distribution through primary stack replacement.
- Transformation into Breach.
- Additional Stability Barrier DMG.
- Reversion into ordinary Puncture.
- Natural primary and secondary decay.
- Partial and complete cleansing.
- Secondary storage, completion and consumption without implying active Vulnerability.
- Combination activation.
- Constituent reconstruction following applicable combination cleansing.
- Applicable Puncture Stabilization.

### Undetermined Visual Properties

- Final ordinary Puncture icon.
- Final Breach icon.
- Exact grayish and pinkish color values.
- Underlying Vulnerability distribution during Breach.
- Additional Stability Barrier DMG feedback.
- Application and completion VFX.
- Secondary pool count and timer representation.
- Feedback for displacement, successful retention improvement and consumption of the selected physical pool.

See [[Status Visuals]].

---

## 37. Lore

Puncture represents openings created within the physical or magical structure of an entity.

These openings increase the entity's vulnerability to corresponding incoming DMG.

Repeated applications increasingly compromise the entity's structural integrity.

Breach represents a sufficiently compromised structure that Stability Barriers become more vulnerable to incoming attacks.

Gradual status decay represents the world attempting to stabilize the affected entity again.

Continued Puncture applications actively counteract this stabilization.

The transition from Breach back into ordinary Puncture represents gradual structural restoration rather than immediate recovery.

Ordinary status decay is distinct from explicit World Stabilization restrictions associated with physical combinations.

Secondary accumulation is a mechanical storage layer for future combinations, not an additional active set of ordinary structural openings. No further lore-specific consequence or additional ordinary effect is established solely by introducing this layer.

---

## 38. Current Parameter Overview

| Parameter | Current Value | Classification |
|---|---|---|
| Maximum primary stacks | 6 | Established |
| Maximum secondary stacks | 6 | Established |
| Ordinary effect of secondary stacks | None | Established |
| Enhanced ordinary status | Breach | Established |
| Additional Breach enhancement progression stacks | None | Established |
| Active underlying stacks during Breach | 6 primary | Established |
| Vulnerability per active physical stack | 2.5% | Current design |
| Vulnerability per active magical stack | 2.5% | Current design |
| Maximum ordinary Vulnerability per Damage Category | 15% | Derived current value |
| Intrinsic strength influenced by offensive DMG | No | Established |
| Intrinsic strength influenced by critical strikes | No | Established |
| Individual stack-strength comparison | Stored offensive DMG only | Established |
| Applicable stored critical properties used for replacement | Yes | Established |
| Replacement qualification | Strictly higher stored offensive DMG | Established |
| Equal incoming individual replacement | Not permitted | Established |
| Equally weak retained candidates | Oldest first (FIFO) | Established |
| Additional Breach Barrier DMG | Undetermined | Balancing |
| Additional Barrier-specific DMG overflow into HP | Not permitted | Established |
| Base status duration | Undetermined | Balancing |
| Primary and secondary durations | Independent shared timers | Established |
| Eligible duration refresh formula | Maximum of remaining and incoming duration | Established |
| Secondary replenishment and refreshing | Successful overflow after primary completion | Established |
| Natural decay interval | Undetermined | Balancing |
| Natural decay | FIFO within applicable pool | Established |
| Limited ordinary cleansing | Both pools; FIFO | Established |
| Secondary on natural/cleansing primary threshold loss | Discarded | Established |
| Secondary on valid primary combination consumption | Preserved | Established |
| Physical constituent selection if both qualify | Primary first | Established |
| Completed secondary with incomplete primary after consumption | Eligible subject to other requirements | Established |
| Pool completion timestamp on refreshing/replacement | Unchanged while complete | Established |
| Universal exact combination-priority tie | Random selection | Established |
| Reevaluation after applicable restriction expires | Immediate | Established |
| Physical stack color | Grayish | Established |
| Magical stack color | Pinkish | Established |

---

## 39. Special Rules & Exceptions

Puncture possesses the following established individual mechanics:

- Fixed ordinary Vulnerability strength of 2.5% per active primary stack.
- Intrinsic Vulnerability strength is independent of originating offensive DMG, enemy DEF and critical strikes.
- Stored offensive DMG, including applicable stored critical properties, determines individual stack retention. Intrinsic effect strength is not an additional comparison criterion.
- Only strictly higher stored offensive DMG qualifies for individual replacement. FIFO selects among equally weak retained candidates; equal incoming values do not replace.
- Physical and magical Vulnerability are independently calculated.
- Breach preserves six underlying active primary Puncture stacks and does not possess additional enhanced stack progression.
- Breach introduces additional Stability Barrier DMG. Additional Barrier-specific DMG generated by ordinary Breach cannot overflow into HP DMG.
- Puncture Vulnerability dynamically affects applicable incoming DMG. Newly retained ordinary effects and applicable combinations can affect the triggering hit.
- The secondary pool retains up to six effectless records through ordinary overflow and does not independently grant Vulnerability or Breach Barrier DMG.
- A primary record displaced into secondary retains its original stored properties, Damage Category, attribution and application timestamp.
- Primary and secondary possess independent timers and gradual FIFO decay. Each eligible timer uses the greater of its remaining duration and incoming duration.
- Ordinary applications fill primary before reaching overflow. While rebuilding incomplete primary after consumption, they cannot replenish or refresh secondary until primary is full and another overflow application occurs.
- Ordinary cleansing affects both pools. If natural decay or cleansing reduces completed primary below six, discard remaining secondary.
- Valid primary combination consumption preserves secondary and its timer. Completed secondary remains eligible while primary is incomplete following that consumption. Secondary consumption leaves primary ordinary effects unaffected.
- When both physical pools qualify for the same combination, primary takes precedence. Individual combination effects and constituent preservation rules remain applicable.
- Pool completion timestamps are distinct from individual stack timestamps and remain unchanged through refreshing and replacement while completion persists.
- Universal combination priority, oldest eligible partner completion and random selection on exact ties apply. Immediately reevaluate prepared combinations when a relevant restriction expires.
- Physical Puncture stacks use a grayish visual representation. Magical Puncture stacks use a pinkish visual representation. Breach is represented as a single enhanced ordinary status.

Explicit individual combination and weapon mechanics may establish further exceptions.

### Superseded Interpretations

The following older interpretations no longer represent the revised universal mechanics:

- Limiting all ordinary stored Puncture records to a single six-stack pool.
- Treating intrinsic status strength as a separate replacement criterion.
- Allowing equal incoming individual values to replace retained records through FIFO.
- Automatically discarding every successful weaker application without first evaluating secondary overflow.
- Treating all Puncture records as active or as sharing one timer.
- Refreshing secondary through new primary-only applications while primary is incomplete.
- Requiring ordinary Breach to be active for every Puncture combination when a completed secondary set survives valid primary consumption.
- Consuming secondary before primary when both qualify for the same combination.
- Discarding secondary solely because primary was intentionally consumed by a valid combination.
- Resetting completed-pool FIFO priority whenever a retained stack improves or its duration refreshes.
- Using stored DMG or a fixed internal status order as a universal tie-breaker between genuinely simultaneous equal-priority combinations.
- Treating older exclusive-owner, once-per-party participation, FIFO combination cleansing reconstruction or personal/party-wide stabilization rules as universal defaults despite the later revised shared physical combination framework.

The updated universal notes and explicit individual combination rules govern those interactions. No new Puncture combination-specific numerical scaling, duration, preservation or cleansing exception is established merely by superseding an older universal interpretation.

---

## Remaining Development

### Numerical Balancing

- Final ordinary Vulnerability per stack.
- Ordinary Puncture and Breach base duration.
- Natural decay interval, including application of the universal secondary decay framework.
- Exact additional Breach Stability Barrier DMG.
- Additional Barrier DMG scaling formula.
- Potential limitations on accumulated Vulnerability.
- Final applicable damage source eligibility.
- Evaluation of persistent powerful stored Puncture contributions.
- Evaluation of physical and magical distribution changes through replacement.
- Evaluation of primary/secondary accumulation and subsequent combination frequency under ordinary gameplay conditions.

See [[Status Balancing]].

### Cross-System Development

- Independent Stability Barrier DEF interactions.
- Ordinary Barrier overflow calculation.
- Additional Breach Barrier DMG attribution.
- Cross-party aggregation of additional Breach Barrier modifiers.
- Individual Puncture combination mechanics and synchronization with the revised shared physical combination framework.
- Applicable combination critical calculations.
- Ordinary status application contribution credit.
- Remaining individual stabilization edge cases.
- Exact implementation of independent pool duration and completion records during ownership-context merging.
- Limited-cleansing allocation across primary and secondary according to the applicable cleansing effect.
- Interaction between proportional constituent reconstruction and independently accumulated ordinary primary and secondary records.
- Individual Puncture combination preservation, scaling and routing of completed secondary constituents where not yet explicitly established.
- Exact event ordering for complex same-tick applications, combination chains, natural decay and other individually generated events while preserving the confirmed priority hierarchy.

These are implementation, synchronization and balancing topics. They do not reopen the confirmed secondary accumulation rules, strict stored offensive DMG comparison, primary-first consumption or universal combination priority decisions.

See [[Status Consolidation]], [[Status Cleansing]], [[Status Ownership]], [[Status Combinations]] and [[Status Duration]].

### Visual Development

- Ordinary Puncture icon.
- Breach icon.
- Final grayish and pinkish color values.
- Vulnerability distribution during Breach.
- Puncture application VFX.
- Breach completion VFX.
- Additional Stability Barrier DMG feedback.
- Natural decay feedback.
- Cleansing feedback.
- Secondary pool count, duration and completion representation.
- Subtle retained-value improvement and combination consumption feedback without exposing stored offensive values.

See [[Status Visuals]].

---

## Related Notes

### Core Mechanics

- [[Status]]
- [[Status Application]]
- [[Status Stacking]]
- [[Status Duration]]
- [[Status Damage]]
- [[Status Ownership]]
- [[Status Resistance]]
- [[Status Combinations]]
- [[Status Cleansing]]
- [[Status Spreading]]
- [[World Stabilization]]

### Fundamental Physical Statuses

- [[Slash]]
- [[Impact]]

### Fundamental Elemental Statuses

- [[Fire]]
- [[Ice]]
- [[Lightning]]
- [[Poison]]

### Puncture Combinations

- [[Internal Combustion]]
- [[Frost Penetration]]
- [[Short Circuit]]
- [[Toxic Infiltration]]

### Related Gameplay Systems

- [[Damage Calculation]]
- [[Critical Hits]]
- [[Stability Barrier System]]
- [[Attack Principles]]
- [[Targeting and Aggro]]
- [[Participation and Loot]]
- [[Party]]

### Development

- [[Status Consolidation]]
- [[Status Balancing]]
- [[Status Visuals]]
