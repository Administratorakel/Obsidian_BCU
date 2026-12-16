# Status Application

## Overview

The Status Application system determines how attacks, abilities and other mechanics apply status stacks to an entity. Each applicable Damage Type possesses its own Status Chance. Multiple statuses may originate from one hit; applications can be chance-based or explicitly guaranteed. Successful applications interact with the corresponding ownership context and status pools. All successful applications of a hit are processed before combination eligibility is evaluated.

See [[Status]], [[Status Structural Consolidation]], [[Status Ownership]] and [[Status Stacking]].

## 1. Damage Categories & Damage Types

Damage Category and Damage Type are independent classifications.

- Physical Damage (PH) uses Physical DEF.
- Magical Damage (MA) uses Magical DEF.
- Individual mechanics may partially or completely ignore corresponding DEF.
- Physical and elemental statuses may originate from either category. Magical DMG is not inherently elemental; physical DMG is not restricted to physical status types. Each attack or ability defines its damage composition.

| Physical Damage Type | Enhanced Status |
|---|---|
| [[Slash]] | Laceration |
| [[Impact]] | Fracture |
| [[Puncture]] | Breach |

| Elemental Damage Type | Sixth-Stack Payoff |
|---|---|
| [[Fire]] | Combustion |
| [[Ice]] | Freeze |
| [[Lightning]] | Lightning Discharge |
| [[Poison]] | Poisonous Strikes |

These payoffs remain subject to combination priority and individual mechanics. Otherworldly statuses ([[Instability]], [[Coptering]]) are reviewed individually for compatibility with universal rules.

For example, Physical Slash and Magical Slash share the Slash Damage Type but retain separate Damage Categories; the same distinction applies to Impact, Puncture, Fire and other applicable types. See [[Damage Calculation]].

## 2. Individual Status Chances

Every applicable Damage Type within a damage instance possesses its own Status Chance.

- Each Damage Type rolls independently.
- Physical and magical variants of the same Damage Type share its Status Chance roll.
- Multiple different statuses can be applied by the same hit.
- No universal limit exists on the number of different statuses originating from one hit.
- Status Chances can be individually configured per attack, ability and damage instance.

| Damage Type | PH DMG | MA DMG | Total DMG | Status Chance |
|---|---:|---:|---:|---:|
| Impact | 70 | 30 | 100 | 40% |
| Slash | 50 | 0 | 50 | 20% |
| Fire | 10 | 40 | 50 | 10% |
| Total | 130 | 70 | 200 | 70% |

The attack independently rolls 40% Impact, 20% Slash and 10% Fire. It can apply all three statuses, two, one or none. Combined Status Chance is the sum of individual chances, not the probability of applying at least one status.

## 3. Base & Final Status Chance

Status Chance modifiers are differentiated through Base Status Chance % (BC%) and Final Status Chance % (FC%).

### Base Status Chance

BC% increases individual base Status Chances proportionally.

**Modified Base Chance = Original Base Chance × (1 + BC Modifier)**

| Damage Type | Original Chance | With +50% BC |
|---|---:|---:|
| Impact | 40% | 60% |
| Slash | 20% | 30% |
| Fire | 10% | 15% |
| Total | 70% | 105% |

### Final Status Chance — Proposed

The proposed FC% implementation adds percentage points to the combined Status Chance and distributes them proportionally across applicable Damage Types.

| Damage Type | Original Chance | With proposed +50% FC |
|---|---:|---:|
| Impact | 40% | 68.57% |
| Slash | 20% | 34.29% |
| Fire | 10% | 17.14% |
| Total | 70% | 120% |

Exact FC distribution, BC/FC calculation order, stacking of multiple BC or FC modifiers and eligibility of types with zero base chance remain unresolved. General source aggregation follows [[Status Ownership]] where applicable; it does not finalize these chance-specific formulas. See [[Status Balancing]].

## 4. Status Chance Above 100%

Each complete 100% of an individual effective Status Chance guarantees one stack; the remainder is the chance of one additional stack. Apply Status Chance Resistance and applicable Vulnerability before determining stack counts. Calculate independently per Damage Type.

| Effective Status Chance | Certain Stacks | Additional Stack Chance |
|---|---:|---:|
| 70% | 0 | 70% |
| 100% | 1 | 0% |
| 115% | 1 | 15% |
| 150% | 1 | 50% |
| 200% | 2 | 0% |
| 245% | 2 | 45% |

Stacks guaranteed by chance are distinct from explicitly guaranteed direct applications: they remain subject to chance modifiers, resistance and vulnerability. Combined chance exceeding 100% does not guarantee an application if no individual effective chance reaches 100%. See [[Status Resistance]].

## 5. Damage Category Determination

Ordinarily applied stacks possess one category, PH or MA; hybrid stacks do not exist under ordinary application rules. Both categories share the underlying status pool, contribute equally to thresholds and compete equally for retention.

Each successfully applied stack independently rolls its category in proportion to the originating damage instance's PH/MA distribution for that Damage Type before target-side mitigation. Only damage belonging to the relevant type is considered. Multiple stacks from one hit can have different categories.

Example: 70 PH Impact DMG and 30 MA Impact DMG yield a 70% probability of PH Impact and 30% probability of MA Impact for each successfully applied Impact stack. Different types determine their categories independently.

Guaranteed applications, spreading and combinations may directly determine or inherit categories instead of rolling, according to their originating mechanic. See [[Status Stacking]] and [[Status Spreading]].

## 6. Guaranteed Status Applications

Explicitly guaranteed applications apply their defined number of stacks without ordinary chance rolls. They bypass BC/FC modifiers, general and individual Status Chance Resistance and Status Chance Vulnerability. Chance modifiers do not increase their defined count.

They still respect Application Immunity, ownership, stack limits, replacement, duration, completion thresholds, applicable combination participation and activation requirements. They do not inherently bypass DMG Resistance or Effect Immunity. World Stabilization restricts applicable combination activation, not ordinary fundamental buildup; a guaranteed application does not bypass stabilization or family occupancy when evaluating a combination.

Guaranteed and chance-based applications can coexist within the same damage instance. Two guaranteed Slash applications and 150% effective Slash Chance produce two guaranteed stacks, one certain chance-based stack and a 50% chance of one additional stack, subject to application eligibility. Process all successful applications under ordinary stacking rules.

Attacks and abilities contribute applicable captured offensive DMG to stored values. Guaranteed application does not itself create an additional damage instance or direct hit. Specialized applications may inherit stored DMG or use individually defined values. See [[Status Damage]].

### Weapon-Specific and Scripted Applications

The Shooting Morningstar's guaranteed defense-reduction applications are intended to integrate with Impact; the weapon mechanic determines exact behavior. Scripted Fire applications, combination-generated applications and Poison spreading follow their individual rules. See [[Status Spreading]] and [[Status Combinations]].

## 7. Independent Status Rolls and Hit Eligibility

Ordinary Status Chances are calculated and rolled independently per damage instance, Damage Type and affected enemy.

- Missed, dodged or blocked attacks do not ordinarily apply contributing status stacks; explicit non-hit scripted applications follow their own eligibility.
- Every individual hit of a multi-hit attack performs its own applicable rolls and can have individually configured Status Chances.
- Multiple stacks from one hit do not represent multiple direct hits.
- AoE targets roll independently and may receive different types and counts.
- Category determination and applicable independent status critical rolls remain separate for each eligible application as specified by the individual mechanic.

See [[Attack Principles]] and [[Critical Hits]].

## 8. Successful & Failed Applications

A successful application is a successful ordinary chance application or a permitted explicitly guaranteed application. Success does not guarantee retention.

- Fill available slots under [[Status Stacking]]. A full pool uses strictly stronger replacement; FIFO selects the oldest among equally weak retained candidates. Equal incoming records do not replace retained records.
- Physical primary overflow routes the displaced primary record or rejected incoming record into the secondary pool without duplication. Secondary records are effectless and follow independent retention and duration rules. Fracture enhancement follows [[Impact]].
- Rejected weaker or equal incoming records still count as successful applications. Refresh eligible durations according to [[Status Duration]] and individual mechanics, including the distinction between primary rebuilding and secondary overflow refreshing.
- A failed chance roll, Application Immunity or another explicit application restriction prevents application. Failed applications do not add or replace stacks, refresh ordinary durations or count as successful status-applying hits.
- Effect Immunity and DMG Immunity do not inherently constitute failed applications.

### World Stabilization and Family Occupancy

Enemy-wide World Stabilization is tracked independently for Slash, Impact and Puncture. Ordinary physical buildup, enhanced effects and secondary overflow remain permitted during stabilization unless an explicit individual restriction applies. Applicable physical combination activation is blocked while its restriction is active. Only one active physical combination per family may exist against an enemy; contribution to an existing condition follows its own requirements. A blocked combination does not itself invalidate successful constituent applications or consume their sets. Party membership cannot bypass restrictions. No personal or party-specific stabilization application prohibition exists. See [[World Stabilization]], [[Status Combinations]] and [[Status Resistance]].

## 9. Universal Event Resolution

The following sequence establishes mechanical ordering, not a mandatory engine architecture. See [[Status Structural Consolidation]] and [[Status Damage]].

1. Capture applicable offensive properties before status application for the current damage instance. Derive stored offensive records from the appropriate captured properties and individual status formulas.
2. Evaluate hit eligibility, applicable Status Chances, resistance, vulnerability and explicitly guaranteed applications. Determine successful incoming stacks, their applicable categories, stored properties and ownership. Process all successful applications belonging to the hit, including retention, routing and applicable threshold preparation.
3. Evaluate all eligible combinations using [[Status Combinations]]. New combinations and genuine progression share the highest priority; maintenance is second; ordinary sixth-stack payoffs are third. Elemental and physical candidates have equal standing within a tier. Competing partner sets use completion timestamp FIFO; genuine ties resolve randomly. Select a completed physical primary set first when both primary and secondary are eligible. Recheck eligibility after each successful activation. Do not consume a completed set twice. Resolve applicable outstanding ordinary payoffs after eligible combinations.
4. Establish all applicable enemy-side DEF reductions and vulnerabilities resulting from this status resolution before calculating simultaneous damage components.
5. Independently calculate direct attack DMG and immediately generated status or combination DMG according to their applicable categories, types, defensive modifiers, resistances, critical properties and attribution.
6. Resolve these components collectively as one simultaneous damage event, preserving individual identities and attribution without direct-versus-status priority. Apply applicable Barrier interactions as described in [[Status Damage]] and [[Stability Barrier System]].
7. Evaluate death after all components of the current event resolve.
8. Resolve eligible death-triggered effects using the final retained status state immediately before removal.
9. Remove remaining effects on the dead entity according to their lifecycle rules.
10. Resolve separately generated subsequent damage events under their own sequence. Discard pending damage against already dead entities without suppressing eligible effects on other targets.

### Offensive Snapshot and Immediate Enemy-Side Modifiers

Newly generated personal offensive buffs affect subsequent damage instances only; they do not retroactively alter the triggering snapshot. Stored offensive values remain independent of target-side mitigation and later equipment, attribute or buff changes unless explicitly modified by a specialized mechanic.

New enemy-side modifiers, including Impact DEF reduction, Puncture vulnerability and applicable combination vulnerability, are available to the triggering simultaneous damage event. Apply source aggregation according to [[Status Ownership]]; this does not recursively increase originating stored offensive values. Newly established Viral vulnerability affects applicable HP damage from the triggering event, including eligible ordinary overflow after Barrier destruction, never Barrier damage itself.

For components with identical Barrier interactions, distribute absorption proportionally to their calculated applicable damage. Specialized penetration, protection and Barrier-exclusive damage retain their individual rules; Barrier-exclusive bonus damage cannot overflow into HP. No universal allocation formula for mixed specialized interactions is established here. See [[Status Damage]], [[Damage Calculation]], [[Viral Wounds]] and [[Stability Barrier System]].

## 10. Multiple Applications and Separate Hits

### Multiple Stacks From One Hit

Process each incoming stack individually against the current pool state. Earlier successful applications can affect later retention eligibility. A newly applied record receives its own application timestamp; displaced records routed into secondary retain original timestamps. Prepare applicable completed states and threshold mechanics, but do not prematurely resolve competing ordinary sixth-stack payoffs before the combination priority step.

### Multiple Statuses From One Hit

All successful applications of the hit are processed before evaluating combination eligibility. Independent rolls, individual stored properties, ownership and threshold preparation remain intact. Combination activation must not depend solely on arbitrary internal Damage Type iteration order. Atomic application processing does not merge separate damage components or eliminate individual status rules.

### Multiple Hits Within a Simulation Tick

Distinct hits remain distinct damage events, with independent rolls and offensive snapshots. Each completes its applicable resolution before the next resolved hit uses updated target properties. The exact technical scheduling of unrelated concurrent events remains for implementation. This is distinct from simultaneous direct and immediately generated damage within a single event.

## 11. Status Effect Activation Frequency

Individual mechanics determine whether an effect activates per successful stack, successful status-applying hit, completed set, threshold, scheduled tick or explicitly defined event. Stack count does not universally determine activation frequency.

Example: a hit successfully applying three Poison stacks processes all three incoming stacks, but eligible additional maximum-HP DMG associated with the successful Poison-applying hit activates only once. Separate successful hits can each trigger it. Applicable maximum-HP-based damage references the receiving target's current maximum HP at the damage event; stored offensive scaling remains fixed where applicable. See [[Poison]] and [[Status Damage]].

## 12. Lethal Hits

Successful applications, eligible combinations, progression and maintenance from a lethal event resolve before death processing. All simultaneous components resolve before death is evaluated.

Stored offensive DMG is not limited by remaining HP; overkill does not reduce its originating stored offensive value. Target mitigation and actual HP loss remain separate from stored values.

Death-triggered effects reference the final retained status state immediately before removal. This includes successful applications, combinations and improvements produced by the lethal event. Consumed or replaced records cannot independently trigger death effects unless their resulting mechanic explicitly preserves them. For example, eligible Poison spreading uses the final retained effect, including an improvement incorporated by lethal Viral maintenance. Follow the individual spreading requirements rather than assuming every Poison application can spread.

Pending damage against the dead target from later events is discarded; eligible death-triggered effects still resolve, including effects on other targets. See [[Status Spreading]] and [[Status Damage]].

## 13. Secondary Status Applications and Subsequent Events

Ordinary status-generated DMG does not automatically perform additional Status Chance rolls or recursively generate ordinary status applications. Explicit scripted applications and spreading remain permitted under their individual rules. They may contribute to ordinary buildup and further eligible combinations, subject to the same eligibility, priority, consumption and stabilization framework.

A further damage event explicitly triggered by status-generated DMG resolves separately after the current event, with its own universal resolution sequence; do not recursively merge it into the original simultaneous event. Immediately generated damage belonging to the current hit remains simultaneous under Section 9.

Status-generated DMG and direct status applications do not inherently trigger ordinary on-hit effects, including Life Steal, Stability refunds, equipment-triggered effects and effects requiring direct attack hits. Explicit individual exceptions remain valid.

See [[Status Damage]], [[Status Combinations]] and [[Status Spreading]].

## 14. Aggro From Applications

Applying a status does not inherently generate additional aggro. The originating direct attack generates ordinary aggro; status-generated DMG generates applicable aggro according to actual individual attribution. Do not duplicate aggro from the originating hit or distribute shared pool damage equally by ownership. Preserve attribution across simultaneous components and applicable absorbed/overflow damage. See [[Targeting and Aggro]], [[Status Ownership]] and [[Participation and Loot]].

## 15. Special Rules & Exceptions

When applicable rules conflict, priority from highest to lowest is:

1. Explicit enemy-specific or encounter-specific exceptions.
2. Individual combination mechanics.
3. Individual fundamental status mechanics.
4. Universal status mechanics.

Document deviations explicitly in the relevant note and identify the overridden scope. All unaffected universal rules remain inherited. Undocumented interactions inherit applicable universal behavior. Obsolete descriptions predating finalized rules are not automatically intentional exceptions. Communicate relevant exceptions through appropriate descriptions, tooltips or feedback where applicable. See [[Status Structural Consolidation]] and [[Status Visuals]].

## Remaining Development

- Finalize BC/FC interactions, their specific modifier stacking and whether modifiers introduce chance to types with zero base chance.
- Test specialized multi-stack threshold interactions without changing established combination priority.
- Review stored DMG and critical behavior for guaranteed damaging applications without originating offensive DMG.
- Review Otherworldly compatibility individually.
- Defer exact scheduling of unrelated concurrent damage events, specialized mixed Barrier interactions and rounding to implementation/testing.
- Defer numerical balancing, scaling limits, party merging and further cleansing development as established in [[Status Structural Consolidation]].

See [[Status Balancing]] and [[Status Consolidation]].

## Related Notes

- [[Status]]
- [[Status Structural Consolidation]]
- [[Status Stacking]]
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
- [[Damage Calculation]]
- [[Critical Hits]]
- [[Attack Principles]]
- [[Stability Barrier System]]
- [[Targeting and Aggro]]
- [[Participation and Loot]]
- [[Viral Wounds]]
