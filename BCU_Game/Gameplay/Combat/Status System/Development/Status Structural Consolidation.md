# Status Structural Consolidation

## Scope

This note records confirmed decisions 27–54 of the status-system review. Decisions 1–26 remain documented in the previously synchronized notes. This is a consolidation and synchronization reference, not a replacement for the individual status notes. Numerical examples are illustrative.

## 1. Viral Wounds and Laceration — Decisions 27–30

- **27:** Natural expiration of the final Viral Stack establishes enemy-wide Slash Stabilization for the provisional five-second duration. Individual stack expiration while other Viral Stacks remain, detachment, replacement, maintenance and cleansing do not independently establish stabilization. Existing stabilization cannot be cleansed.
- **28:** Newly generated Viral vulnerability affects the triggering attack. Enemy-side modifiers established during its status resolution are available to the simultaneous damage event.
- **29:** Viral vulnerability amplifies applicable ordinary damage overflowing a destroyed Stability Barrier into HP, but never amplifies Barrier damage itself. Barrier-exclusive bonus damage cannot overflow into HP. Preserve individual penetration and protection exceptions.
- **30:** Ordinary Laceration and incorporated Laceration maintain independent DoT tick schedules, including when their originating contributors belong to the same ownership context. Ordinary duration refreshing does not reset an independent tick schedule unless explicitly specified.

See [[Viral Wounds]], [[Slash]], [[World Stabilization]], [[Status Damage]], [[Status Duration]], [[Stability Barrier System]].

## 2. Universal Event Resolution — Decisions 31–40

### Offensive snapshot

- **31:** Capture applicable offensive properties before status application for each damage instance. Stored offensive records derived from the event use the appropriate captured properties and individual status formulas.
- **32:** Newly generated personal offensive buffs affect subsequent damage instances only. They do not retroactively modify the triggering event's offensive snapshot. Newly established enemy-side modifiers are a separate mechanic.

### Atomic application and combination preparation

- **36:** Process all successful status applications belonging to one hit before evaluating combination eligibility. Retain independent application rolls, ownership, stack properties and applicable threshold mechanics.
- Resolve eligible combinations using [[Status Combinations]]: new combinations and genuine progression first, maintenance second, ordinary sixth-stack payoffs third. Within the same priority tier, use completion timestamp FIFO for competing partner sets, randomly resolving genuine ties. Apply primary-first physical consumption and recheck eligibility after each successful activation. Do not consume a completed set twice.
- **37:** Establish all applicable enemy-side DEF reductions and vulnerabilities resulting from this status resolution before calculating the simultaneous damage components.

### Simultaneous damage resolution

- **33:** Direct attack DMG and immediately generated status or combination DMG resolve simultaneously within the same event.
- **35:** Calculate components independently using their applicable Damage Categories, Damage Types, defensive modifiers, resistances, critical properties and attribution. Resolve them collectively without merging their identities or imposing an artificial direct-versus-status damage priority.
- **39:** When simultaneous components interact identically with a Stability Barrier, distribute absorption proportionally to their calculated applicable damage. Specialized Barrier penetration, Barrier-exclusive bonus damage and effect-protection mechanics retain their individual rules. The general proportional rule does not establish a new allocation formula for components with different Barrier interactions.
- **29 integration:** Apply Viral vulnerability only to applicable HP damage, including ordinary overflow after Barrier destruction, not to absorbed Barrier damage.

For equivalent Barrier interactions, if calculated components are d1 ... dn and their total D is positive, absorbed amount A = min(remaining Barrier HP, D). Each component receives absorption A × di / D. Its remaining ordinary damage is di − its absorbed amount. Preserve individual attribution. Exact rounding and specialized interactions remain implementation details.

Illustration: 400 direct and 200 status damage encounter a 300 HP Barrier. Absorption is 200 and 100 respectively. The remaining 200 and 100 HP damage receive +25% Viral vulnerability, producing 250 and 125 HP damage (375 total).

### Death and subsequent events

- **34:** Once an enemy is dead, discard pending damage against it that belongs to later events. All components of the current simultaneous event resolve before death processing. Eligible death-triggered effects still resolve.
- **38:** Death-triggered effects reference the final retained status state immediately before removal, including successful applications, combinations and improvements produced by the lethal event. Consumed or replaced records cannot independently trigger death effects unless their resulting mechanic explicitly preserves them.
- **40:** A further damage event explicitly triggered by status-generated damage resolves separately after the current event, with its own resolution sequence. Do not recursively merge it into the original simultaneous damage event. Ordinary status damage does not automatically generate ordinary status applications or on-hit effects.

Example: a lethal hit completing a sixth Poison stack can qualify for death spreading if the final retained effect supports spreading. If Viral maintenance improves incorporated Poison from 6,000 to 8,000 stored DMG before lethal resolution, spreading references 8,000.

### Universal sequence

1. Capture offensive properties of the current damage instance.
2. Evaluate hit eligibility and applicable successful status applications under the established application rules; process all successful applications belonging to the hit.
3. Resolve eligible combinations, progression, maintenance and ordinary threshold payoffs under the finalized priority hierarchy.
4. Establish resulting applicable enemy-side modifiers.
5. Calculate direct and immediately generated damage components independently.
6. Resolve simultaneous damage collectively, including applicable Barrier interactions and individual attribution.
7. Evaluate death after the simultaneous event.
8. Resolve eligible death-triggered effects using the final retained status state.
9. Remove remaining effects on the dead entity according to their lifecycle rules.
10. Resolve separately generated subsequent damage events under their own sequence; discard pending damage against entities already dead, without suppressing eligible effects on other targets.

This describes mechanical ordering, not a mandatory engine architecture. Exact technical scheduling of unrelated concurrent events remains for implementation.

See [[Status Application]], [[Status Damage]], [[Status Combinations]], [[Status Resistance]], [[Status Spreading]], [[Damage Calculation]], [[Stability Barrier System]], [[Participation and Loot]].

## 3. Effect Aggregation — Decisions 41–48

- **41:** Identical ordinary debuff sources across independent parties use strongest-applicable-value aggregation. Independent status pools are retained.
- **42:** Suppressed weaker modifiers retain their internal progression, duration and other eligible effects. If the strongest disappears, the next strongest immediately takes effect.
- **43:** Different compatible debuff sources stack additively by default. Multiplicative aggregation is a testing alternative for evaluating scaling limits, not the current default.
- **44:** Physical and magical modifier components are aggregated independently.
- **45:** Identical personal buff sources use strongest-value aggregation while weaker instances retain independent durations.
- **46:** Independently owned damaging status pools deal their full applicable damage. Strongest-value modifier aggregation does not suppress independent damage ticks or duplicate shared damage pools.
- **47:** Flat and percentage-based DEF reduction components are selected independently, including within each Damage Category. Preserve the established DEF calculation order: percentage reduction before flat reduction.
- **48:** Identical named modifiers from different originating abilities can stack additively. Repeated instances of the same source use strongest-value aggregation. Effect name alone does not establish source identity.

### Combined interpretation

Group comparable modifiers by applicable source identity and component, retain the strongest applicable value within each identical-source group, then aggregate compatible distinct sources additively. An ordinary Puncture debuff from independent parties remains the same ordinary status source, even if applied using different weapons or attacks. Distinct abilities granting their own modifiers may qualify as distinct sources under decision 48. A different player alone does not make an identical ordinary debuff additive. The precise source identifiers and specialized exceptions are implementation details; do not use ability-of-application identity to bypass decision 41.

Examples:
- Party A Puncture +10%, Party B Puncture +15%: effective +15%, both pools retained.
- Applicable Puncture +15% and Viral Wounds +50%: +65% default. Multiplicative test alternative: 1.15 × 1.50 = 1.725, or +72.5%.
- Party A flat PH/MA reduction 100/40; Party B 60/80: effective 100/80.
- Party A flat PH reduction 100 and percentage PH reduction 10%; Party B 60 and 20%: retain flat 100 and percentage 20%.
- Two distinct abilities granting compatible Attack Speed modifiers may stack; repeated instances of the same ability's modifier retain the strongest applicable value.
- Independent Laceration pools dealing 500 and 300 per tick each deal their own applicable damage on their respective schedules.

Crowd-control state resolution and incompatible effects retain their individually established rules; no universal additive CC duration rule is introduced here.

See [[Status Damage]], [[Status Ownership]], [[Status Resistance]], [[Status Duration]], [[Impact]], [[Puncture]], [[Viral Wounds]].

## 4. Stored and Dynamic Properties — Decisions 49–52

- **49:** Stored offensive properties remain unchanged for the lifetime of a retained record unless explicitly replaced or modified by a specialized mechanic. Later equipment, attribute and buff changes do not retroactively alter the record.
- **50:** Applicable target-side defensive properties are recalculated whenever stored status damage occurs, including DEF, resistance, vulnerability, immunity and Barrier protection, unless an explicit exception applies.
- **51:** Existing stored contributions remain functional if their contributor dies, changes weapons or leaves combat, until natural expiration or removal. Preserve original contributor attribution. This does not establish new rules for party merges, player buffs, entity death or encounter resets.
- **52:** Maximum HP-based damage dynamically references the receiving target's current maximum HP at the damage event, not its maximum HP at application. Stored offensive scaling remains fixed where applicable.

Example: a retained 0.5% maximum-HP damage effect yields 500 before mitigation against 100,000 maximum HP and 750 if the same entity transforms to 150,000 maximum HP while retaining that effect.

See [[Status Stacking]], [[Status Damage]], [[Status Duration]], [[Poison]], [[Damage Calculation]].

## 5. Exception Hierarchy — Decisions 53–54

- **53:** For applicable conflicting mechanical rules, priority from highest to lowest is:
  1. Explicit enemy-specific or encounter-specific exceptions.
  2. Individual combination mechanics.
  3. Individual fundamental status mechanics.
  4. Universal status mechanics.
- **54:** Deviations require explicitly documented exceptions. Undocumented interactions inherit applicable universal behavior. Obsolete descriptions that predate a finalized universal decision are not automatically valid exceptions; reconcile them before treating them as intentional.

An exception overrides only its documented scope. All unaffected rules remain inherited.

## 6. Proposed Unified Documentation Structure

This is the recommended organizational template, not an additional mechanical decision. Individual notes should describe their specific behavior and link to universal rules rather than duplicating entire systems.

1. Identity and purpose.
2. Application requirements and restrictions.
3. Stored properties.
4. Accumulation and progression.
5. Retention and replacement.
6. Duration, ticking and expiration.
7. Effects and damage calculation.
8. Combination eligibility, consumption and preservation.
9. Resistance and immunity.
10. Stability Barrier interactions.
11. Ownership and contributor eligibility.
12. Attribution and participation.
13. Cleansing and explicit exceptions.
14. Visual representation.
15. Provisional parameters, balancing and remaining tests.

Use explicit references for inherited behavior and identify specialized exceptions. Do not invent mechanics simply to populate a template section.

## 7. Synchronization Checklist

These are proposed documentation updates; this note alone does not rewrite the referenced files.

| Note | Required synchronization |
|---|---|
| [[Status]] | Universal sequence, aggregation, stored/dynamic properties, exception hierarchy; reconcile Poison completed-set summary with [[Poison]]. |
| [[Viral Wounds]] | Decisions 27–29; remove resolved same-hit and overflow questions; independent incorporated tick timing where relevant. |
| [[Slash]] | Independent ordinary/incorporated Laceration tick schedules; aggregation and persistence references. |
| [[World Stabilization]] | Final Viral Stack natural expiration trigger and no individual-stack stabilization. |
| [[Status Application]] | Offensive snapshot, atomic successful applications, combination and damage sequence; remove obsolete personal stabilization. |
| [[Status Damage]] | Simultaneous components, proportional equivalent Barrier absorption, HP-only Viral overflow, separate generated events, death state, aggregation and dynamic maximum HP. |
| [[Status Duration]] | Independent Laceration schedules, suppressed modifier durations and contributor persistence. |
| [[Status Ownership]] | Shared enemy-wide physical family framework; attribution, independent damaging pools and source aggregation; remove obsolete personal stabilization and exclusive ownership defaults. |
| [[Status Resistance]] | Dynamic defensive evaluation; remove obsolete personal stabilization application restriction. |
| [[Status Combinations]] | Atomic resolution sequence, modifier timing, secondary events, death state and exception hierarchy. |
| [[Status Stacking]] | Stored offensive persistence and explicit exception hierarchy; distinguish stack replacement from modifier aggregation. |
| [[Impact]] / [[Puncture]] | Independent component aggregation, compatible source stacking and triggering-hit behavior. |
| [[Poison]] | Dynamic target maximum HP and final retained death-spreading state. |
| [[Stability Barrier System]] / [[Damage Calculation]] | Equivalent-component proportional absorption, simultaneous damage and HP-only overflow amplification; preserve specialized interactions. |
| [[Status Spreading]] | Final retained state at death and separate generated events. |
| [[Participation and Loot]] | Preserve attribution of independently calculated simultaneous components and absorbed/overflow damage. |
| Individual combination notes | Inherit the universal framework; correct known outdated rules in later synchronization without reopening established unique mechanics. |

## 8. Deferred Work

- Cleansing development and detailed constituent reconstruction allocation: defer until implementing effects that actually cleanse.
- Party merging and exceptional ownership transitions: defer until after initial testing.
- Numerical scaling, caps and multiplicative aggregation comparisons: testing and balancing.
- Specialized mixed Barrier interactions, exact rounding and rare concurrent event scheduling: implementation/testing, preserving the confirmed rules.
- Detailed visual representation, PvP and boss-specific balancing: later testing.

No new design questions are required to record decisions 27–54.

## Related Notes

- [[Status]]
- [[Status Stacking]]
- [[Status Application]]
- [[Status Damage]]
- [[Status Duration]]
- [[Status Ownership]]
- [[Status Resistance]]
- [[Status Combinations]]
- [[Status Cleansing]]
- [[Status Spreading]]
- [[World Stabilization]]
- [[Viral Wounds]]
- [[Slash]]
- [[Impact]]
- [[Puncture]]
- [[Poison]]
- [[Damage Calculation]]
- [[Stability Barrier System]]
- [[Participation and Loot]]
- [[Status Consolidation]]
- [[Status Balancing]]
