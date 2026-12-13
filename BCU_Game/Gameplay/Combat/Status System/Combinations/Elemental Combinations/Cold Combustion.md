# Cold Combustion

**Combination:** [[Fire]] + [[Ice]]  
**Status Family:** Elemental + Elemental  
**Identity:** Accumulated Fire potential converted into immediate widespread burst DMG  
**Damage Type:** Fire  
**Damage Categories:** Physical and Magical  
**Activation:** Six Fire stacks and an eligible completed Ice set  
**Effect Duration:** Instantaneous  
**Explosion Radius:** 1.5× ordinary Combustion radius (provisional)  
**DMG Falloff:** None  
**Combination-Specific Cooldown:** None  
**Availability:** Solo and multiplayer  

---

## Overview

Cold Combustion converts accumulated Fire potential into immediate widespread burst DMG.

Unlike ordinary Combustion, which propagates Heat and generates Burn to maintain offensive pressure, Cold Combustion consumes applicable accumulated Fire properties throughout its explosion radius.

The primary target's completed Ice set is sacrificed to enable this conversion.

Cold Combustion specializes in:

- Immediate AoE burst DMG.
- Increased explosion radius.
- Complete removal of distance-based DMG falloff.
- Conversion of surrounding stored Heat.
- Conversion of remaining scheduled Burn DMG.
- Conversion of hypothetical Combustion Burn DMG.
- Strategic preparation of enemy groups.
- Sacrificing sustained offensive pressure and crowd control.

---

## 1. Design Philosophy

Cold Combustion should encourage deliberate preparation rather than simply functioning as an improved version of ordinary Combustion.

### Benefits

- Increased explosion radius.
- Full primary explosion strength against every affected enemy.
- Additional DMG from surrounding accumulated Heat.
- Immediate conversion of existing Burn.
- Immediate conversion of hypothetical Combustion Burn.

### Sacrifices

- The primary target's remaining completed Ice duration.
- Accumulated Fire stacks.
- Stored ordinary Heat.
- Remembered propagated Heat.
- Existing Burn.
- Future ordinary Combustion Burn.
- Future Heat propagation.

### Strategic Distinction

Ordinary Combustion maintains and spreads offensive pressure.

Cold Combustion sacrifices that sustained pressure for immediate burst DMG.

Both mechanics should remain strategically valuable.

See [[Fire]], [[Ice]] and [[Status Balancing]].

---

## 2. Activation Requirements

Cold Combustion requires:

- Six ordinary Fire stacks.
- An eligible completed six-stack Ice set.
- Both constituent sets belonging to the same eligible ownership context.

### Eligible Ice States

The completed Ice requirement can be fulfilled through:

- Ordinary direct Freeze.
- Enhanced Slow replacing Freeze against Freeze-immune enemies.
- A newly completed Ice set during its immediate combination eligibility check.

The primary target does not necessarily need to be physically frozen.

### Accumulated Freeze

Accumulated Freeze alone does not fulfill Cold Combustion's Ice constituent requirement.

The responsible ownership context must possess its own eligible completed Ice set.

### Ownership

Independent players and parties cannot combine constituent statuses belonging to unrelated ownership contexts.

See [[Status Combinations]], [[Status Ownership]] and [[Ice]].

---

## 3. Combination Priority

Cold Combustion activates automatically when its requirements and applicable combination restrictions are fulfilled.

### Ordinary Combustion

Eligible combination resolution takes priority over ordinary sixth-stack Combustion.

Ordinary Combustion does not activate separately when its Fire completion is consumed by Cold Combustion.

### Ordinary Freeze

Ordinary Freeze does not need to activate independently when both required constituent sets complete simultaneously.

### Competing Combinations

When multiple combinations are eligible:

- Apply universal combination priority.
- Evaluate applicable ownership and participation restrictions.
- Resolve the eligible combination according to the established priority framework.

### No Eligible Combination

If no eligible combination takes priority, ordinary constituent payoff mechanics remain applicable.

See [[Status Combinations]].

---

## 4. Simultaneous Status Completion

Fire and Ice can reach six stacks through the same originating damage instance.

### Resolution

If both constituent sets become eligible simultaneously:

1. Complete both constituent sets.
2. Evaluate applicable combination eligibility.
3. Resolve the completed Ice set's applicable Final Critical Chance Vulnerability.
4. Calculate Cold Combustion using the applicable offensive properties.
5. Consume the relevant constituent properties.
6. Deliver the calculated Cold Combustion DMG.

### Ordinary Payoff Prevention

Neither ordinary Combustion nor ordinary Freeze needs to resolve independently.

### Critical Vulnerability

The newly completed Ice set provides its applicable Final Critical Chance Vulnerability for Cold Combustion's shared critical roll.

This remains possible even when ordinary Freeze never formally activates.

### Implementation

The exact ordering of multiple successful applications within one damage instance follows the universal status application framework.

See [[Status Application]], [[Status Combinations]] and [[Ice]].

---

## 5. Explosion Radius

Cold Combustion possesses an increased explosion radius relative to ordinary Combustion.

### Formula

**Cold Combustion Radius = Ordinary Combustion Radius × 1.5**

### Properties

- The radius multiplier is provisionally 1.5.
- Accumulated Heat does not independently increase the radius.
- Changes to ordinary Combustion's radius automatically affect Cold Combustion's radius.
- Cold Combustion does not establish a separate Heat-dependent radius scaling formula.

### Remaining Development

The final ordinary Combustion radius and Cold Combustion radius multiplier remain subject to numerical balancing.

See [[Fire]] and [[Status Balancing]].

---

## 6. Explosion Center & Targeting

The primary target serves as the explosion center.

### Center Position

The explosion originates from the primary target's position at activation.

Subsequent movement or death of the primary target does not relocate the already established explosion center.

### Affected Enemies

Eligible enemies within the applicable explosion radius receive Cold Combustion's damage effects.

Ordinary Combustion's applicable targeting rules remain relevant.

### Terrain & Obstructions

Terrain and obstruction interactions follow ordinary Combustion.

Cold Combustion does not inherently establish additional targeting exceptions.

### Target Snapshot

Determining all affected enemies before delivering the explosion remains the intended provisional implementation.

---

## 7. Removal of DMG Falloff

Cold Combustion completely removes ordinary Combustion's distance-based DMG falloff.

### Primary Target

The primary target receives 100% of the applicable calculated primary Combustion DMG before target-side mitigation.

### Surrounding Enemies

Every affected surrounding enemy receives 100% of the applicable calculated primary Combustion DMG before its own target-side mitigation.

### Distance Independence

Distance from the established explosion center does not reduce applicable Cold Combustion DMG.

### Relative Strength

| Position | Primary Combustion DMG |
|---|---:|
| Primary target | 100% |
| Near the center | 100% |
| Halfway to the boundary | 100% |
| At the explosion boundary | 100% |
| Outside the explosion radius | 0% |

### Individual Mitigation

Each affected enemy independently resolves applicable:

- DEF.
- Fire DMG Resistance.
- DMG Vulnerability.
- Stability Barrier mitigation.
- DMG Immunity.
- Invulnerability.

Removing falloff does not remove target-side mitigation.

---

## 8. Damage Components

Cold Combustion consists of up to four applicable pre-mitigation DMG components against each affected enemy.

### Primary Combustion DMG

References the primary target's accumulated ordinary and propagated Heat.

The resulting primary explosion applies at full strength against every affected enemy.

### Individual Heat Conversion

References each surrounding enemy's own applicable accumulated ordinary and propagated Heat.

This component generates additional local DMG against the corresponding surrounding enemy.

### Existing Burn Conversion

References the applicable existing Burn's remaining scheduled damage events.

All remaining potential Burn DMG is converted into immediate DMG.

### Hypothetical Combustion Burn Conversion

References the Burn that ordinary Combustion would generate.

The applicable hypothetical scheduled Burn DMG is converted into immediate DMG.

No actual new Burn is applied.

### Component Independence

Each component preserves its applicable offensive properties and contributor attribution before aggregation.

---

## 9. General Damage Formula

**Total Cold Combustion DMG = Primary Combustion DMG + Individual Heat Conversion DMG + Existing Burn Conversion DMG + Hypothetical Combustion Burn Conversion DMG**

Each component is included only when applicable.

### Primary Target

**Primary Target DMG = Primary Combustion DMG + Existing Burn Conversion DMG + Hypothetical Combustion Burn Conversion DMG**

The primary target does not receive additional individual Heat conversion because its accumulated Heat already determines the primary explosion.

### Surrounding Enemies

**Surrounding Target DMG = Primary Combustion DMG + Individual Heat Conversion DMG + Existing Burn Conversion DMG + Hypothetical Combustion Burn Conversion DMG**

Individual Heat and existing Burn conversion depend on the receiving enemy's own retained Fire properties.

### Damage Category Separation

All applicable components retain their respective physical and magical distributions.

The resulting components are aggregated by Damage Category before applicable mitigation.

See [[Status Damage]].

---

## 10. Primary Combustion DMG

The primary explosion references ordinary Combustion's applicable offensive calculation.

### Contributing Heat

The primary target contributes:

- Heat stored within all six ordinary Fire stacks.
- Eligible remembered propagated Heat.

### Calculation

- Reference applicable ordinary Combustion scaling.
- Include previously resolved critical Heat contributions.
- Resolve the shared Cold Combustion critical roll.
- Calculate the resulting primary explosion strength.

### Full-Strength Distribution

The resulting primary explosion is applied at full strength to every eligible affected enemy.

### Primary Target Independence

The primary target's DEF, resistance, Vulnerability and Stability Barrier do not determine the outgoing explosion strength received by surrounding enemies.

### No Duplicate Heat Conversion

The primary target's ordinary and propagated Heat must not be counted again through the individual surrounding Heat conversion component.

See [[Fire]].

---

## 11. Individual Heat Conversion

Cold Combustion converts applicable accumulated Heat on surrounding enemies into additional immediate DMG.

### Contributing Properties

Every affected surrounding enemy can contribute its own:

- Ordinary Fire stacks.
- Heat contained within those stacks.
- Remembered propagated Heat.

### Minimum Threshold

The surrounding enemy does not need to possess six ordinary Fire stacks.

Even one retained Fire stack can contribute additional local Heat conversion DMG.

Propagated Heat can contribute independently of ordinary Fire stacks.

### Provisional Formula

**Individual Heat Conversion DMG = Total Eligible Stored Heat × Ordinary Combustion DMG Coefficient**

The applicable shared Cold Combustion critical result is incorporated according to the combination's critical rules.

### Local Damage

Individual Heat conversion affects only the surrounding enemy whose Heat is being consumed.

It does not:

- Increase the primary explosion's global strength.
- Generate an independent Combustion.
- Create a secondary explosion.
- Propagate additional Heat.
- Apply additional Fire stacks.

### Original Properties

The converted Heat preserves its applicable:

- Stored offensive strength.
- Previously resolved critical contributions.
- Physical and magical distribution.
- Original contributor attribution.

See [[Fire]] and [[Status Damage]].

---

## 12. Individual Heat Conversion Example

Assume three affected enemies possess the following stored Fire properties.

| Enemy | Ordinary Fire Stacks | Stored Heat |
|---|---:|---:|
| Primary target | 6 | 600 |
| Enemy A | 3 | 300 |
| Enemy B | 1 | 100 |

Assume an illustrative Heat-to-DMG coefficient of 1 and no additional critical multiplier.

| Enemy | Primary Combustion | Individual Heat | Total Before Burn Conversion |
|---|---:|---:|---:|
| Primary target | 600 | 0 | 600 |
| Enemy A | 600 | 300 | 900 |
| Enemy B | 600 | 100 | 700 |

### Result

- Every affected enemy receives the same primary Combustion strength.
- Surrounding accumulated Heat generates additional local conversion DMG.
- The primary target's Heat is not counted twice.

All values are illustrative.

---

## 13. Existing Burn Conversion

Cold Combustion converts applicable existing ordinary Burn into immediate DMG.

### Conversion Requirements

The existing Burn must belong to the responsible ownership context.

### Remaining Scheduled DMG

Only remaining scheduled Burn damage events are included.

Previously delivered Burn ticks are excluded.

### Conversion Formula

**Existing Burn Conversion DMG = Sum of All Remaining Scheduled Pre-Mitigation Burn DMG**

### Stored Properties

Existing Burn conversion preserves the Burn's original:

- Physical DMG component.
- Magical DMG component.
- Stored offensive strength.
- Resolved critical properties.
- Original contributor distribution.

### Timer Reference

Remaining Burn damage events are determined from:

- The existing Burn tick schedule.
- The remaining shared Fire expiration duration.
- Applicable final-tick resolution.

### Consumption

The existing Burn is completely removed after its applicable remaining damage has been calculated.

Its tick schedule ends when consumed.

### No Additional Critical Roll

Existing Burn conversion does not independently roll for another critical strike.

The shared Cold Combustion critical result does not retroactively multiply its stored strength.

See [[Fire]] and [[Status Duration]].

---

## 14. Existing Burn Conversion Example

Assume an existing Burn possesses:

- 100 pre-mitigation DMG per tick.
- Three remaining scheduled ticks.

### Calculation

**Existing Burn Conversion DMG = 100 × 3 = 300**

The three remaining scheduled damage events are converted into 300 immediate pre-mitigation DMG.

### Previously Delivered Ticks

Any Burn damage events that already resolved before Cold Combustion are excluded.

### Resulting State

- Existing Burn is consumed.
- No remaining ordinary Burn ticks occur.
- Original stored critical properties remain incorporated.
- Actual mitigation references the receiving enemy's current properties.

The values are illustrative.

---

## 15. Hypothetical Combustion Burn

Ordinary Combustion normally generates an incoming Combustion Burn.

Cold Combustion calculates this incoming Burn hypothetically and converts its applicable scheduled DMG into immediate DMG.

### Calculation Basis

The hypothetical Burn references:

- The applicable primary Combustion calculation.
- Ordinary Combustion Burn scaling.
- Full non-falloff outgoing strength.
- The shared Cold Combustion critical result.
- Applicable physical and magical distribution.
- Original contributing Heat records.

### Surrounding Heat Distinction

Individual surrounding Heat conversion is a separate local damage component.

It does not independently generate another hypothetical Combustion Burn.

### No Actual Application

The hypothetical Burn is never applied as an independently active status effect.

It exists only as a calculation reference for immediate conversion DMG.

---

## 16. Hypothetical Burn Tick Schedule

Hypothetical Combustion Burn follows ordinary Burn's established tick timer preservation mechanics.

### Existing Burn Present

If an applicable ordinary Burn already exists on the receiving enemy:

- Inherit its current tick schedule.
- Preserve the remaining time until its next scheduled tick.
- Calculate the applicable refreshed Fire duration according to ordinary Fire duration rules.
- Determine every hypothetical Burn tick that would occur before or at the resulting expiration.
- Convert those applicable hypothetical ticks into immediate DMG.

### No Existing Burn

If no applicable ordinary Burn currently exists:

- Establish a hypothetical fresh Burn tick schedule.
- Use the applicable ordinary Combustion duration and ordinary tick rules.
- Determine all hypothetical scheduled Burn damage events before or at expiration.

### Refreshed Duration

Where an existing Fire duration is relevant, ordinary duration refreshing follows:

**Resulting Duration = max(Current Remaining Duration, Incoming Duration)**

### Final Scheduled Tick

A hypothetical tick occurring exactly at the applicable expiration is included according to the universal final-tick resolution rule.

### No Timer Mutation

The calculation does not actually refresh or replace the existing Burn.

It only determines the scheduled damage events that the incoming hypothetical Combustion Burn would possess.

See [[Fire]] and [[Status Duration]].

---

## 17. Hypothetical Burn Conversion Formula

**Hypothetical Burn Conversion DMG = Sum of All Applicable Hypothetical Scheduled Pre-Mitigation Burn DMG**

If the hypothetical Burn possesses constant stored DMG per tick:

**Hypothetical Burn Conversion DMG = Hypothetical Stored DMG Per Tick × Applicable Hypothetical Tick Count**

### Applicable Tick Count

The hypothetical tick count depends on:

- Whether an existing Burn is active.
- The inherited or newly established tick schedule.
- The applicable hypothetical Fire duration.
- The applicable Burn tick interval.
- Final-tick expiration rules.

### No Fixed Tick Count Assumption

Cold Combustion does not inherently assume that every hypothetical Combustion Burn possesses a fixed predetermined number of ticks.

The count must be determined from the applicable ordinary Burn scheduling mechanics.

### Remaining Development

The exact ordinary Burn tick interval remains undecided.

Cold Combustion automatically references the finalized ordinary Burn scheduling implementation.

---

## 18. Hypothetical Burn Timing Example

Assume the following illustrative properties:

- Ordinary Burn tick interval: one second.
- Existing Burn's next scheduled tick: 0.3 seconds from activation.
- Existing Burn's remaining duration: 2.6 seconds.
- Incoming ordinary Combustion duration: five seconds.
- Existing Burn DMG per tick: 40.
- Hypothetical Combustion Burn DMG per tick: 100.

### Existing Burn Schedule

The existing Burn possesses the following remaining scheduled ticks:

- 0.3 seconds.
- 1.3 seconds.
- 2.3 seconds.

Its next scheduled tick at 3.3 seconds would occur after its existing expiration.

### Existing Burn Conversion

**Existing Burn Conversion DMG = 40 × 3 = 120**

### Hypothetical Burn Schedule

The hypothetical Combustion Burn inherits the existing tick schedule.

The hypothetical refreshed duration becomes five seconds.

Its applicable scheduled ticks would occur at:

- 0.3 seconds.
- 1.3 seconds.
- 2.3 seconds.
- 3.3 seconds.
- 4.3 seconds.

### Hypothetical Burn Conversion

**Hypothetical Burn Conversion DMG = 100 × 5 = 500**

### Combined Burn Conversion

**Combined Burn Conversion DMG = 120 + 500 = 620**

All 620 potential Burn DMG is converted into immediate pre-mitigation DMG.

No actual new Burn is applied.

The existing Burn is consumed.

All durations and damage values in this example are illustrative.

---

## 19. Independent Burn Conversion Components

Existing Burn and hypothetical Combustion Burn are calculated separately.

### Existing Burn

References:

- The existing retained Burn strength.
- Its original critical properties.
- Its original contributor attribution.
- Its remaining scheduled ticks under its current duration.

### Hypothetical Combustion Burn

References:

- The newly calculated incoming Combustion Burn strength.
- The shared Cold Combustion critical result.
- Its corresponding contributor attribution.
- The inherited or fresh tick schedule.
- Its applicable hypothetical refreshed duration.

### Ordinary Strongest-Burn Exception

Cold Combustion does not use ordinary strongest-Burn retention to discard either conversion component.

Both applicable damage components contribute independently.

### Weaker Hypothetical Burn

Even if the hypothetical incoming Burn would be weaker than the currently retained Burn under ordinary strongest-value retention, its applicable hypothetical scheduled DMG remains eligible for conversion.

### No Double Critical Scaling

The existing Burn does not receive the new shared critical multiplier.

The hypothetical Burn does not receive an additional independent critical multiplier solely because it is converted.

---

## 20. Burn Conversion Multipliers

Cold Combustion does not inherently grant an additional multiplier to converted Burn DMG.

### Established Conversion Strengths

- Existing Burn conversion: 100% of remaining applicable scheduled DMG.
- Hypothetical Combustion Burn conversion: 100% of applicable hypothetical scheduled DMG.
- Primary Combustion DMG: 100% throughout the explosion radius.
- Individual Heat conversion: ordinary Combustion coefficient, provisionally.

### Removed Proposal

The previously considered additional 20% multiplier for converted Burn DMG has been removed.

### Design Intent

The increased explosion radius, removal of falloff and immediate conversion already provide substantial offensive benefits.

Additional conversion multipliers remain unnecessary for initial testing.

See [[Status Balancing]].

---

## 21. Combined Damage Example

Assume Cold Combustion generates:

- 600 primary Combustion DMG.
- 400 hypothetical Combustion Burn conversion DMG per affected enemy.
- An illustrative individual Heat conversion coefficient of 1.

| Enemy | Primary Combustion | Individual Heat | Existing Burn | Hypothetical Burn | Total |
|---|---:|---:|---:|---:|---:|
| Primary target | 600 | 0 | 200 | 400 | 1,200 |
| Enemy A | 600 | 300 | 150 | 400 | 1,450 |
| Enemy B | 600 | 100 | 0 | 400 | 1,100 |
| Enemy C | 600 | 0 | 0 | 400 | 1,000 |

### Result

- Every affected enemy receives the full primary explosion.
- Prepared surrounding enemies receive additional Heat conversion DMG.
- Existing Burn increases the immediate payoff.
- Enemies without prior Fire applications still receive primary Combustion DMG and applicable hypothetical Burn conversion.
- No actual new Burn is applied.
- No Heat is propagated.

### Timing Distinction

The identical hypothetical Burn conversion values in this example assume equivalent applicable hypothetical tick counts.

Actual hypothetical tick counts follow each affected enemy's relevant Fire duration and Burn scheduling properties.

All values represent illustrative pre-mitigation DMG.

---

## 22. Damage Type

Cold Combustion remains entirely Fire-based.

### Damage Components

| Component | Damage Type |
|---|---|
| Primary Combustion | Fire |
| Individual Heat conversion | Fire |
| Existing Burn conversion | Fire |
| Hypothetical Combustion Burn conversion | Fire |

### Ice Contribution

Ice changes the behavior of accumulated Fire.

Stored offensive Ice DMG does not independently contribute an additional direct Ice DMG component to Cold Combustion.

### Resistance

All ordinary Cold Combustion damage components remain subject to applicable Fire DMG Resistance.

See [[Fire]], [[Ice]] and [[Status Damage]].

---

## 23. Damage Categories

Cold Combustion preserves the applicable original physical and magical distributions of its contributing components.

### Physical Components

Physical Heat and applicable physical Burn contributions generate physical Fire DMG.

### Magical Components

Magical Heat and applicable magical Burn contributions generate magical Fire DMG.

### Category Preservation

No new Damage Category roll occurs solely because Cold Combustion activates.

### Component Distribution

Each applicable conversion component retains its corresponding physical and magical distribution.

These distributions remain available for aggregated damage resolution and proportional contributor attribution.

---

## 24. Aggregated Damage Resolution

Cold Combustion aggregates its applicable damage components by Damage Category before applying corresponding DEF.

This follows the universal aggregated damage framework.

### Physical Fire DMG

Aggregate all applicable physical portions of:

- Primary Combustion DMG.
- Individual Heat conversion.
- Existing Burn conversion.
- Hypothetical Combustion Burn conversion.

### Magical Fire DMG

Aggregate all applicable magical portions of the same four components.

### DEF Application

Corresponding Physical DEF is applied to the aggregated physical Fire component.

Corresponding Magical DEF is applied independently to the aggregated magical Fire component.

DEF is not independently applied to each originating conversion component.

### Contributor Preservation

Aggregation does not erase the underlying individual contribution records.

Actual mitigated DMG remains attributable proportionally within the corresponding aggregated Damage Category.

### Provisional Status

The current aggregation and DEF resolution framework remains provisional.

The general damage and defense calculations will be revisited during gameplay testing.

See [[Status Damage]], [[Damage Calculation]] and [[Status Balancing]].

---

## 25. Aggregated DEF Example

Assume an affected surrounding enemy receives only physical Fire DMG.

| Component | Pre-Mitigation DMG |
|---|---:|
| Primary Combustion | 600 |
| Individual Heat conversion | 300 |
| Existing Burn conversion | 200 |
| Hypothetical Burn conversion | 400 |
| Total | 1,500 |

Assume the affected enemy possesses 100 effective Physical DEF.

### Current Aggregated Calculation

**1,500 − 100 = 1,400 DMG**

Physical DEF is applied once to the aggregated physical component.

### Excluded Component-Level Calculation

Applying 100 Physical DEF independently to every originating component would instead produce:

**500 + 200 + 100 + 300 = 1,100 DMG**

This is not the current Cold Combustion design.

### Additional Modifiers

The example disregards:

- Fire DMG Resistance.
- DMG Vulnerability.
- Stability Barrier mitigation.
- Other applicable damage modifiers.

### Provisional Calculation

The numerical DEF example illustrates the current aggregation principle rather than establishing a final damage calculation formula.

---

## 26. Shared Critical Strike

Cold Combustion performs one shared independent Combustion critical strike roll.

### Applicable Components

The shared critical result affects:

- Primary Combustion DMG.
- Individual surrounding Heat conversion.
- Hypothetical Combustion Burn conversion.

### Existing Burn Exception

Existing Burn conversion does not receive the shared Cold Combustion critical multiplier.

It retains its previously resolved offensive and critical properties.

### No Independent Conversion Rolls

Individual surrounding Heat conversion does not independently roll for a new critical strike.

Hypothetical Combustion Burn does not independently roll for another critical strike.

### Previously Stored Critical Contributions

Previously resolved critical Heat remains incorporated into its stored values.

Previously resolved critical multipliers are not reapplied separately.

### Shared Explosion Result

The same shared Cold Combustion critical result applies across all affected enemies.

See [[Fire]], [[Critical Hits]] and [[Status Damage]].

---

## 27. Ice Critical Vulnerability

The primary target's applicable ordinary Ice Final Critical Chance Vulnerability can improve Cold Combustion's shared critical strike chance.

### Ownership Restriction

The relevant vulnerability must belong to the responsible ownership context.

Independent Ice effects belonging to unrelated ownership contexts do not automatically provide their critical bonus.

### Simultaneous Completion

When both required constituent sets complete simultaneously:

- Determine the completed Ice set's applicable critical vulnerability.
- Include that vulnerability in the shared critical calculation.
- Consume the completed Ice set before damage delivery.

Ordinary Freeze does not need to formally activate first.

### Surrounding Enemies

The primary target's applicable critical vulnerability can indirectly improve the shared outgoing damage received by surrounding enemies.

Surrounding enemies do not independently reroll the shared critical result.

### Balancing

The effectiveness of primary-target critical vulnerability benefiting the entire explosion remains subject to playtesting.

See [[Ice]] and [[Status Balancing]].

---

## 28. Critical Property Preservation

### Primary Combustion

Preserves previously stored critical Heat and incorporates the shared Cold Combustion critical result.

### Individual Heat Conversion

Preserves the converted Heat's original stored critical contributions and incorporates the same shared critical result.

### Existing Burn Conversion

Preserves its original stored Burn strength and previously resolved critical properties.

No new critical multiplier is applied.

### Hypothetical Burn Conversion

References ordinary Combustion Burn generation rules and the shared critical result.

It receives no additional critical roll solely because its scheduled DMG is converted into immediate DMG.

### Critical Calculation Restriction

When a component already references a value containing the shared critical result, that same result must not be applied again.

The calculation preserves applicable critical layers without duplicating them.

---

## 29. Primary Target Status Consumption

Cold Combustion consumes the responsible ownership context's applicable:

- Six ordinary Fire stacks.
- Heat stored within those stacks.
- Remembered propagated Heat.
- Existing ordinary Burn.
- Completed six-stack Ice set.
- Remaining ordinary Freeze or enhanced Slow duration.
- Completed Ice Final Critical Chance Vulnerability.
- Associated Ice extension-cycle information.

### Fire Timer Removal

The consumed ordinary Fire properties no longer maintain their previous shared Fire expiration timer.

The consumed Burn tick schedule ends.

### Ice Timer Removal

The consumed completed Ice effect and its corresponding duration end.

### Independent Ice Effects

Unrelated Ice pools belonging to independent ownership contexts remain unaffected.

### Accumulated Freeze

Removing the responsible completed Ice effect does not inherently remove independent direct Freeze or accumulated Cold Slow contributions belonging to unrelated effects.

The enemy's resulting crowd-control state follows the applicable Cold and Freeze framework.

See [[Fire]], [[Ice]] and [[Status Ownership]].

---

## 30. Surrounding Enemy Fire Consumption

Cold Combustion consumes all applicable ordinary Fire properties belonging to the responsible ownership context on every affected surrounding enemy.

### Consumed Properties

- Ordinary Fire stacks.
- Stored ordinary Heat.
- Remembered propagated Heat.
- Existing ordinary Burn.

### Corresponding Timers

When all applicable ordinary Fire properties are consumed:

- Their shared Fire expiration timer ends.
- Their associated ordinary Burn tick schedule ends.

### No Minimum Stack Requirement

Surrounding Fire consumption does not require the affected surrounding enemy to possess six Fire stacks.

Any eligible accumulated Fire properties can be consumed.

### Independent Ownership Contexts

Fire properties belonging to independent players or parties remain unaffected.

### Specialized Fire Effects

The exact interaction with active combinations that retain or generate specialized Fire-related properties remains subject to individual combination review.

Ordinary Fire consumption does not automatically consume every Fire-related combination effect.

---

## 31. Surrounding Ice Preservation

Cold Combustion does not consume surrounding enemies' ordinary Ice properties.

### Preserved Properties

- Ordinary Ice stacks.
- Stored offensive Ice DMG.
- Ordinary Cold Slow.
- Completed Ice sets.
- Direct Freeze.
- Enhanced Slow.
- Applicable Ice critical vulnerability.
- Existing extension opportunities.

### Primary Target Distinction

Only the primary target sacrifices its responsible completed Ice set.

### Existing Crowd Control

Surrounding Ice effects remain governed by their own applicable:

- Duration.
- Resistance.
- Immunity.
- Ownership.
- Cleansing.
- Combination mechanics.

### No Ice Propagation

Preserving surrounding Ice does not generate additional Ice applications.

---

## 32. Unrelated Status Preservation

Cold Combustion does not inherently consume unrelated statuses.

### Preserved Effects

Unrelated applicable:

- Physical statuses.
- Lightning.
- Poison.
- Otherworldly statuses.
- Independent combinations.
- Independent player-side buffs.
- World Stabilization restrictions.

Remain governed by their respective mechanics.

### Specialized Interactions

Any additional consumption or transformation of unrelated effects must be explicitly established.

### Natural Damage Synergies

Preserved statuses may continue to influence applicable current defensive and offensive damage calculations.

See [[Status Combinations]] and [[Status Damage]].

---

## 33. Consumption & Damage Resolution Order

Cold Combustion determines its applicable offensive properties before consuming its required status effects.

### Provisional Resolution Framework

1. Determine the primary target and explosion center.
2. Determine all eligible affected enemies.
3. Identify the responsible ownership context.
4. Read the primary target's applicable accumulated Heat.
5. Determine the primary target's applicable Ice critical vulnerability.
6. Resolve the shared Cold Combustion critical roll.
7. Calculate primary Combustion DMG.
8. Read each surrounding enemy's applicable accumulated Heat.
9. Calculate individual surrounding Heat conversion.
10. Read each affected enemy's existing Burn properties and remaining scheduled ticks.
11. Calculate existing Burn conversion.
12. Determine each affected enemy's hypothetical Combustion Burn and applicable tick schedule.
13. Calculate hypothetical Combustion Burn conversion.
14. Preserve applicable individual contributor records.
15. Aggregate offensive components by Damage Category.
16. Consume applicable ordinary Fire properties and the primary completed Ice set.
17. Resolve actual incoming DMG using applicable target-side properties.
18. Deliver the resulting Cold Combustion DMG.
19. Resolve applicable enemy death and other resulting effects.

### Implementation

The exact simulation ordering of simultaneous events remains provisional.

### Design Objectives

- Prevent duplicate Heat conversion.
- Prevent previously delivered Burn ticks from being counted again.
- Preserve applicable Ice critical vulnerability before consumption.
- Preserve original stored contribution records.
- Prevent enemy deaths from modifying already calculated offensive components.
- Prevent unrelated triggered effects from recursively modifying the same explosion.

See [[Status Application]], [[Status Damage]] and [[Status Combinations]].

---

## 34. Heat Propagation Restrictions

Cold Combustion does not propagate Heat.

### Prevented Ordinary Effects

Cold Combustion does not:

- Apply new ordinary Fire stacks.
- Generate new remembered propagated Heat.
- Apply a new ordinary Burn.
- Generate secondary Combustions.
- Generate secondary Cold Combustions.
- Recursively spread its explosion.

### Surrounding Heat Conversion

Consuming Heat on a surrounding enemy generates only local conversion DMG against that enemy.

It does not create another explosion centered on that enemy.

### Hypothetical Burn

The hypothetical Combustion Burn exists only as a calculation reference.

It does not leave any actual Burn effect or subsequent propagation opportunity.

### Independent Death Effects

Unrelated explicitly established death-triggered spreading mechanics remain applicable.

See [[Status Spreading]].

---

## 35. Ice Propagation Restrictions

Cold Combustion does not:

- Apply new Ice stacks.
- Generate ordinary Cold Slow.
- Generate direct Freeze.
- Generate enhanced Slow.
- Propagate Ice-related Final Critical Chance Vulnerability.

### Existing Ice Effects

Existing surrounding Ice effects remain unaffected by ordinary Cold Combustion consumption.

### Primary Ice Consumption

The primary completed Ice set is sacrificed rather than transferred to surrounding enemies.

---

## 36. Defense & Dynamic Mitigation

Cold Combustion follows applicable ordinary Fire damage mitigation rules.

### Corresponding DEF

Physical and magical Fire components reference their corresponding effective DEF.

Damage components are aggregated by Damage Category before corresponding DEF is applied.

### No Inherent DEF Penetration

Converting Heat or Burn into immediate DMG does not inherently grant additional DEF penetration.

### Current Defensive Properties

Actual incoming Cold Combustion DMG references applicable defensive properties at the time of resolution.

### Converted Burn

Existing and hypothetical Burn conversion do not simulate hypothetical future:

- DEF changes.
- Fire DMG Resistance changes.
- DMG Vulnerability changes.
- Stability Barrier changes.
- Invulnerability changes.

All applicable converted damage is resolved using the target-side properties relevant to the immediate Cold Combustion event.

### Provisional Framework

The final DEF, resistance, Vulnerability and Barrier calculation order remains subject to the general damage system review.

See [[Status Damage]], [[Damage Calculation]] and [[Status Balancing]].

---

## 37. Fire DMG Resistance

Fire DMG Resistance affects all ordinary Cold Combustion damage components.

### Affected Components

- Primary Combustion DMG.
- Individual Heat conversion.
- Existing Burn conversion.
- Hypothetical Combustion Burn conversion.

### Stored Offensive Independence

Fire DMG Resistance does not retroactively reduce:

- Stored ordinary Heat.
- Remembered propagated Heat.
- Stored Burn strength.
- Calculated outgoing primary explosion strength.

### Independent Receiving Enemies

Every affected enemy resolves its own applicable Fire DMG Resistance.

One enemy's resistance does not reduce the outgoing primary explosion strength received by other enemies.

### Resistance Above 100%

Fire DMG Resistance exceeding 100% does not convert Cold Combustion DMG into healing.

See [[Fire]], [[Status Resistance]] and [[Status Damage]].

---

## 38. Ice DMG Resistance

Ice DMG Resistance affects the preceding Ice mechanics rather than directly mitigating Cold Combustion's Fire DMG.

### Applicable Ice Properties

Ice DMG Resistance can influence:

- Ordinary Cold Slow strength.
- Enhanced Slow strength.
- Direct Freeze duration.
- Ordinary Freeze extension duration.
- Completed-set combination availability.
- The effective duration of ordinary Ice Final Critical Chance Vulnerability.

### Fire DMG Independence

Ice DMG Resistance does not directly reduce:

- Primary Combustion DMG.
- Individual Heat conversion.
- Existing Burn conversion.
- Hypothetical Combustion Burn conversion.

### Critical Vulnerability Strength

Applicable Ice DMG Resistance follows ordinary Ice's established critical vulnerability rules.

It does not directly reduce the predefined strength of that vulnerability.

See [[Ice]] and [[Status Resistance]].

---

## 39. Freeze Immunity

Freeze-immune enemies can still enable Cold Combustion through their responsible completed Ice set.

### Enhanced Slow Alternative

Ordinary enhanced Slow remains an eligible completed Ice state.

### Activation

Cold Combustion does not require the primary target to be physically frozen.

### Damage Strength

Freeze Immunity does not inherently reduce Cold Combustion's Fire DMG.

### Consumption

The primary target's responsible completed enhanced Slow effect is consumed along with its underlying completed Ice properties.

### Independent Effects

Unrelated Cold Slow contributions remain governed by their own mechanics.

See [[Ice]].

---

## 40. Complete Ice DMG Resistance

Enemies possessing complete Ice DMG Resistance can still enable Cold Combustion during applicable immediate completed-set combination checks.

### Newly Completed Ice

When an eligible Ice set reaches six stacks:

- Perform the applicable immediate combination eligibility check.
- Resolve Cold Combustion if its requirements and applicable priority are fulfilled.
- Otherwise, follow ordinary complete Ice resistance breakout behavior.

### Simultaneous Completion

Completing Fire and Ice through the same originating damage instance can enable Cold Combustion even against a completely Ice-resistant enemy.

### Resistance Gained During Completion

If an active completed Ice effect becomes completely resisted, its applicable final combination eligibility check remains governed by ordinary Ice mechanics.

### Critical Vulnerability

Applicable immediate critical vulnerability interactions follow the established Ice and simultaneous completion rules.

### No Sustained Freeze Requirement

Cold Combustion does not require a sustained ordinary Freeze duration.

See [[Ice]] and [[Status Resistance]].

---

## 41. Complete Fire DMG Resistance

A completely Fire-resistant enemy can serve as a Cold Combustion center.

### Activation

Eligible Fire stacks and stored Heat can exist despite complete Fire DMG Resistance.

Cold Combustion can activate when its required constituent properties are available.

### Primary Target

The completely Fire-resistant primary target receives no applicable actual Fire DMG.

Its eligible Fire and completed Ice properties are nevertheless consumed.

### Surrounding Enemies

Surrounding enemies receive Cold Combustion DMG according to their respective defensive properties.

The primary target's Fire resistance does not reduce the outgoing explosion strength.

### Strategic Application

Completely Fire-resistant enemies can be used as strategically positioned explosion centers against less resistant surrounding enemies.

See [[Fire]].

---

## 42. Immunity & Application Restrictions

Status Chance Resistance, Application Immunity, Effect Immunity and DMG Immunity remain mechanically distinct.

### Application Restrictions

Applicable restrictions can prevent the required constituent statuses from accumulating successfully.

### Damage Immunity

Applicable DMG Immunity can prevent actual incoming Cold Combustion DMG without inherently preventing its status consumption.

### Combination-Specific Immunity

An explicitly established immunity to Cold Combustion itself follows universal combination immunity rules.

Such immunity must not automatically be inferred from ordinary Freeze Immunity or Fire DMG Resistance.

### Consumption Restriction

If applicable combination immunity prevents the combination from activating, constituent consumption follows the corresponding universal blocked-combination rules.

See [[Status Resistance]] and [[Status Combinations]].

---

## 43. Invulnerability

Invulnerability does not inherently preserve ordinary Fire properties that would otherwise be consumed by Cold Combustion.

### Invulnerable Primary Target

An eligible invulnerable primary target can:

- Serve as the explosion center.
- Have its responsible ordinary Fire properties consumed.
- Have its responsible completed Ice set consumed.

Applicable actual DMG is prevented while invulnerability remains relevant.

### Invulnerable Surrounding Enemies

Eligible invulnerable surrounding enemies can have their responsible:

- Ordinary Fire stacks.
- Stored ordinary Heat.
- Remembered propagated Heat.
- Existing Burn.

Consumed despite receiving no applicable actual DMG.

### Independent Targets

Invulnerability affecting one enemy does not inherently prevent other affected enemies from receiving Cold Combustion DMG.

See [[Status Resistance]].

---

## 44. Stability Barrier Interactions

Cold Combustion follows applicable ordinary Fire damage and Stability Barrier interactions.

### General Properties

Cold Combustion does not inherently:

- Bypass Stability Barriers.
- Grant additional Barrier penetration.
- Apply an additional Barrier DMG multiplier.
- Convert unused crowd-control protection costs into HP DMG.

### Aggregated Damage

Applicable physical and magical damage components follow the current aggregated damage framework.

### Status Consumption

Stability Barrier mitigation does not inherently preserve consumed ordinary Fire properties or the primary completed Ice set.

### Participation

Actual applicable Barrier DMG contributes toward combat participation.

### Remaining Development

The exact interaction between aggregated immediate conversion DMG and:

- Independent Barrier DEF.
- Damage Category resolution.
- Barrier destruction.
- Ordinary damage overflow.
- Simultaneous physical and magical damage components.

Remains subject to the general Stability Barrier system review.

See [[Stability Barrier System]], [[Status Damage]] and [[Participation and Loot]].

---

## 45. Multiplayer Ownership

Cold Combustion follows the universal elemental combination ownership framework.

### Shared Party Pools

Members of the same party contribute toward shared Fire and Ice pools against each enemy.

### Independent Solo Pools

Independent solo players maintain their own applicable Fire and Ice pools.

### Responsible Ownership Context

Cold Combustion references only the eligible constituent properties belonging to its responsible ownership context.

### Fire Consumption

The combination consumes only applicable ordinary Fire properties belonging to that context throughout the explosion radius.

### Ice Consumption

Only the responsible context's completed Ice set on the primary target is consumed.

### Independent Activations

Different independent ownership contexts can activate their own eligible Cold Combustion events against the same enemy.

They cannot consume or convert each other's ordinary Fire properties.

See [[Status Ownership]] and [[Status Combinations]].

---

## 46. Solo & Cooperative Activation

Cold Combustion does not require two distinct contributing players.

### Solo Players

A solo player can supply both required constituent sets independently.

Applicable weapon and ability mechanics determine how efficiently the player can prepare the combination.

### Parties

Party members can collectively supply:

- Required Fire stacks.
- Required Ice stacks.
- Surrounding accumulated Heat.
- Existing Burn.

### Cooperative Specialization

Different players can specialize in different constituent statuses.

Cooperation can accelerate preparation without being a mandatory activation requirement.

### Companions

Companion-generated constituent applications follow the universal owner-based status ownership framework.

Applicable companion contributions preserve their corresponding owner attribution and internal source information.

Exact companion combat mechanics remain subject to their individual development.

See [[Status Ownership]] and [[Companions]].

---

## 47. Ownership Changes

Previously contributed Fire and Ice properties follow universal status ownership transition rules.

### Retained Contributions

Existing contributions are not automatically removed or recalculated when their original contributor:

- Changes parties.
- Dies.
- Disconnects.
- Leaves the affected area.

### Responsible Context

Cold Combustion uses the applicable ownership context containing its eligible constituent properties at resolution.

### Original Attribution

Original contributor attribution remains preserved through conversion.

### Simultaneous Ownership Changes

The exact handling of ownership transitions occurring during the same simulation event as Cold Combustion remains subject to implementation.

See [[Status Ownership]].

---

## 48. Primary Combustion Attribution

Primary Combustion DMG preserves the proportional contributions of the primary target's applicable accumulated Heat.

### Contributing Records

Applicable records include:

- Ordinary Heat contributors.
- Original propagated Heat contributors.
- Stored physical and magical distribution.
- Previously resolved critical contributions.

### Shared Critical Result

The shared Cold Combustion critical result affects the calculated offensive component without transferring ownership to the player responsible for the critical roll.

### Triggering Player

The player triggering Cold Combustion does not automatically receive all resulting explosion DMG attribution.

---

## 49. Individual Heat Conversion Attribution

Individual surrounding Heat conversion preserves the original contributors responsible for the receiving enemy's converted Heat.

### Ordinary Heat

Applicable ordinary Heat contribution records remain individually attributable.

### Propagated Heat

Remembered propagated Heat retains its original proportional contributor distribution.

### Local Attribution

Additional local Heat conversion DMG is attributed according to that receiving enemy's consumed Heat records.

It is not automatically attributed to the primary target's Fire contributors.

---

## 50. Burn Conversion Attribution

### Existing Burn

Existing Burn conversion follows the retained Burn's original contributor distribution.

Only its remaining applicable scheduled DMG contributes.

### Hypothetical Combustion Burn

Hypothetical Burn conversion follows the original contributing Heat distribution used to calculate the corresponding incoming Combustion Burn.

### Original Contribution Independence

Existing and hypothetical Burn conversion can possess different contributor distributions.

These records remain distinct until applicable damage aggregation.

### No Attribution Duplication

A contributor does not receive duplicate DMG credit merely because the same original Heat participates in multiple explicitly calculated payoff components.

Each actual damage component is attributed once according to its corresponding retained contribution records.

---

## 51. Aggregated Actual DMG Attribution

Cold Combustion preserves individual contribution records through damage aggregation.

### Resolution

1. Calculate each applicable offensive component.
2. Preserve each component's contributor distribution.
3. Separate physical and magical contributions.
4. Aggregate the corresponding Damage Categories.
5. Resolve applicable actual mitigation.
6. Distribute actual generated DMG proportionally within each applicable aggregated component.

### Historical Attribution

Previously earned DMG credit from earlier Burn ticks remains