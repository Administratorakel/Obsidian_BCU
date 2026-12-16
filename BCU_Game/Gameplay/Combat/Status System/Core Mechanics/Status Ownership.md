# Status Ownership

## Overview

Status Ownership determines how statuses are shared, maintained and attributed between solo players, parties and companions. Ownership context, enemy-wide effect identity, retained contributor records, actual DMG attribution, participation credit and personal benefit eligibility are distinct.

See [[Status]], [[Party]], [[Status Structural Consolidation]] and [[Status Combinations]].

## 1. Ownership Classifications

| Mechanic | Scope |
|---|---|
| Ordinary physical primary and secondary pools | Solo or party context |
| Ordinary elemental pools | Solo or party context |
| Enhanced physical statuses and completed elemental sets | Solo or party context |
| Elemental combinations | Solo or party context |
| Physical combinations | Shared enemy-wide, one per physical family |
| Effective DEF reduction, vulnerability and crowd control | Enemy-wide |
| Enemy Stability Barrier | Enemy-wide |
| Personal status-generated buffs | Individual eligibility |
| World Stabilization | Enemy-wide, independent per physical family |
| Viral Stack registration | Individual group or solo identity within shared Viral Wounds |

Otherworldly statuses are reviewed individually; see [[Instability]] and [[Coptering]].

## 2. Ordinary Status Pools

Members of the same party contribute to the same applicable status pools against an enemy. Solo players maintain independent pools. Party size does not increase ordinary stack limits.

Members can apply, replace and refresh eligible stacks, reach thresholds and prepare combinations collectively. Independent contexts cannot ordinarily replace, refresh, consume or borrow each other's ordinary stacks or completed sets.

Physical statuses have a primary active pool and a secondary effectless accumulation pool. Each has a maximum of six stacks and its own applicable duration and completion record. Fracture enhancement is a distinct progression record. Follow [[Status Stacking]] for overflow, decay, threshold loss and primary-first combination consumption. A surviving completed secondary pool may supply a combination while the primary is incomplete after valid primary consumption. Neither pool is shared across independent ownership contexts.

## 3. Individual Stack Attribution and Retention

Each retained stack preserves its original contributor, originating damage source, Damage Category, stored offensive DMG, applicable stored critical and status-specific properties, and original application timestamp.

PH and MA stacks share the same applicable pool, contribute equally to thresholds and compete without category preference. Sharing does not merge Damage Categories. Ordinary replacement requires a strictly stronger incoming record under [[Status Stacking]]; FIFO selects the oldest among equally weak retained candidates. Equal incoming records do not replace existing records. Physical overflow retains the displaced or routed record's original timestamp and attribution without duplicating it.

Replacement changes future attribution only for the replaced record. Previously dealt DMG, aggro and participation remain credited. Rejected incoming records do not acquire attribution over retained stacks; eligible refreshing and physical overflow remain possible.

## 4. Joining a Party and Ownership Context Merging — Deferred

New applications use the player's current context. New members may contribute to existing ordinary party pools under their applicable rules. Joining does not automatically grant existing personal buffs or change enemy-wide stabilization. Viral Stack detachment and registration follow [[Viral Wounds]].

The following previously documented merge design is retained for later multiplayer implementation and testing, not as a finalized algorithm for the revised physical pool framework:

- Ordinary merged stack count equals the largest original stack count, not the sum. Retain the strongest eligible records up to that count. Legacy selection priority: intrinsic status strength, stored offensive DMG, then newest timestamp. Preserve original contributors, stored values, timestamps and chronological FIFO order. The merged ordinary pool inherits the longest remaining duration without a free refresh. Merging does not itself constitute an application or create a completion threshold.
- Example: pools containing 100/200/300/400 and 150/180/350 retain four records (200/300/350/400) under the earlier proposal.
- Completed sets and same-type elemental combination instances are retained intact rather than reconstructed. Earlier design selects the stronger instance, with newer completion winning equal-instance ties; preserve its own remaining duration, stored values and attribution. No reactivation or refresh occurs merely through merging.
- Reconcile these legacy selection rules with strict individual replacement, independent primary/secondary pools, Fracture enhancement and specialized completed-set metrics before implementing merging. Equal composite-instance selection is distinct from ordinary individual stack replacement.
- Shared physical conditions are never merged, duplicated or transferred as exclusive packages merely because party identities change. Enemy-wide stabilization timers are unchanged.

See [[Status Stacking]], [[Status Duration]], [[Status Combinations]] and [[World Stabilization]].

## 5. Leaving a Party, Disbanding and Contributor Persistence

When a player leaves, their existing ordinary contributions remain in the original pool, retaining stored values, category, critical properties, timestamps, contributor attribution and applicable remaining duration. New applications belong to the new solo or party context; they do not directly maintain the former pool.

When a party disbands, existing ordinary pools persist until natural expiration or removal, without redistribution. Disbanded pools cannot receive new ordinary applications or ordinary duration refreshing. Former members establish independent contexts for subsequent applications. Shared physical conditions remain governed by their individual lifecycle rules; group dissolution may detach a Viral Stack.

Existing retained status contributions remain functional if their contributor dies, disconnects, leaves the map or combat, changes weapons or leaves the party, until expiration, removal or eligible replacement. Absence does not inherently shorten duration, recalculate stored offensive values, reassign attribution or erase earned participation. Later equipment, attribute and buff changes do not retroactively alter retained offensive records unless explicitly specified. Target-side defensive properties remain dynamic when damage resolves.

Personal buffs and presence-dependent effects follow individual rules. This persistence does not establish new encounter-reset or player-buff behavior. Exceptional party transitions remain deferred.

See [[Status Duration]], [[Status Damage]] and [[Viral Wounds]].

## 6. Companion Contributions

Companions apply statuses to their owner's current solo or party context under ordinary application and replacement rules. Companion-generated status DMG contributes to their owner's attribution, aggro, participation and loot eligibility. Preserve the companion as the original originating source internally. Specialized companion mechanics may explicitly override these rules.

See [[Targeting and Aggro]] and [[Participation and Loot]].

## 7. Shared and Independent Damage Resolution

Within a shared ordinary pool, aggregate applicable offensive contributions sharing the same Damage Category, Damage Type and scheduled damage event according to [[Status Damage]]. Applicable flat DEF is applied once to each such aggregated damage component. Attribute final aggregated DMG proportionally to its individual offensive contributions:

**Individual DMG attribution = Final aggregated DMG × Individual offensive contribution / Total offensive contribution**

Example: contributions of 400 and 200 producing 450 final DMG receive 300 and 150 respectively. Shared ownership does not duplicate DMG.

Independent damaging pools deal their full applicable damage, with independent durations, schedules and contributor records. Strongest-value modifier aggregation does not suppress independent damage ticks. Ordinary and incorporated Laceration have independent schedules even when their originating contributors share a context. Shared incorporated damage is not duplicated per group or Viral Stack.

Direct and immediately generated status or combination damage resolve simultaneously within one event, with independently calculated components retaining their identities, applicable defenses, critical properties and attribution. Follow [[Status Damage]] for collective resolution, equivalent-interaction proportional Barrier absorption, HP overflow and subsequent separate events. Preserve the attribution of absorbed and overflow components. Death-triggered effects use the final retained status state before removal, not consumed or replaced records unless explicitly preserved.

## 8. Enemy-Wide Modifier Aggregation

Enemy-side effects can benefit attackers outside their originating context. Applicable examples include PH/MA DEF reduction, PH/MA vulnerability, status-specific amplification, crowd control and Barrier weaknesses.

Group comparable modifiers by applicable source identity and component:

- Identical ordinary debuff sources use the strongest applicable value, even across independent parties. Weaker suppressed effects retain their duration, progression and other eligible effects. When the strongest ceases to apply, the next strongest takes effect immediately.
- Compatible distinct sources aggregate additively by default. Multiplicative aggregation is reserved for testing.
- PH and MA components are selected independently. Flat and percentage DEF reductions are selected independently within each category. Apply percentage reduction before flat reduction.
- Identical named modifiers from distinct originating abilities may be distinct compatible sources. Repeated instances of the same source use strongest-value aggregation. Ordinary Puncture applied by different players, weapons or abilities remains the same ordinary Puncture source; application identity cannot bypass identical-source aggregation.
- Independent damaging pools are not suppressed or duplicated by modifier selection.

Examples: independent ordinary Puncture values of +10% and +15% yield +15%; compatible +15% Puncture and +50% Viral Wounds yield +65% where both apply. PH/MA flat reductions of 100/40 and 60/80 yield 100/80. Flat PH reductions of 100 and 60 with percentage reductions of 10% and 20% yield flat 100 and percentage 20%.

New enemy-side modifiers from the triggering event apply to its simultaneous damage components where applicable. Viral vulnerability applies only to applicable HP damage, including ordinary Barrier overflow, never Barrier damage itself. Specialized interactions remain individually defined.

See [[Status Damage]], [[Status Resistance]], [[Impact]], [[Puncture]] and [[Viral Wounds]].

## 9. Enemy-Wide Crowd Control and Stability Barriers

Crowd control affects the enemy universally. Overlapping stuns retain the longest remaining applicable duration; normal non-Cold Slow uses strongest-value aggregation. Cold from independent parties can collectively contribute toward freezing. Independent party ownership does not bypass Freeze extension restrictions. Crowd-control resistance is enemy-wide unless explicitly specified otherwise. Ice and combination notes govern exact Slow and Freeze interactions; no universal additive CC duration rule is established.

An enemy's Stability Barrier is shared across attackers. Actual Barrier damage and capacity consumed through prevented crowd control contribute toward participation. Destroying the Barrier does not inherently grant additional last-hit credit. Regeneration does not erase earned credit. Individual Barrier penetration, protection and exclusive damage rules remain applicable.

See [[Ice]], [[Status Resistance]], [[Stability Barrier System]] and [[Participation and Loot]].

## 10. Elemental Combination Ownership

Independent solo and party contexts may maintain separate eligible instances of the same elemental combination, each with its own stored values, duration, damage attribution, progression and personal benefit eligibility. One context does not ordinarily refresh another context's instance. Applicable enemy-wide modifiers and crowd control follow universal aggregation. Each context independently prepares both constituents under [[Status Combinations]].

## 11. Shared Physical Combination Framework

Each enemy may have one active Slash-family combination, one Impact-family combination and one Puncture-family combination. Different combinations of the same family cannot coexist even when prepared by different parties. Different physical families and eligible elemental combinations can coexist.

Both required constituents must originate in the same eligible context. Either completed physical pool can qualify; select primary first when both qualify. Independent groups cannot borrow another group's incomplete buildup or completed sets. An occupied family blocks a different combination of that family without automatically consuming its prepared sets. Ordinary buildup remains possible unless explicitly restricted or routed differently.

Initial eligible activation establishes the shared condition, retained constituent records, original individual contributors, applicable group identities, progression, timers and registration where individually defined. It does not grant exclusive ownership of the condition.

Resolve candidates under [[Status Combinations]]: new combinations and genuine progression first, maintenance second, ordinary sixth-stack payoffs third. Reevaluate after each activation and never consume the same completed set twice. Immediately reevaluate when a blocking combination or stabilization ends; no new application is required. After cleansing, reevaluate only after the complete cleansing event.

## 12. Cross-Context Contributions, Retention and Maintenance

Eligible independent contexts can contribute to an existing shared physical condition only under its individual requirements. Contributions may provide direct constituent improvements, completed sets, progression, duration maintenance or participation credit as specified. Do not duplicate exclusively incorporated contributions as ordinary buildup.

Where individual record improvement is permitted, compare stored offensive DMG including applicable stored critical properties. Replace only with strictly stronger eligible records; FIFO selects the oldest among equally weak retained candidates. Preserve the incoming record's own category, timestamp, attribution and stored properties. Individual composite strength metrics and Viral Stack replacement remain separate.

Weaker or equal contributions do not universally consume resources, refresh duration, grant personal buffs or register participation. Where refreshing is allowed, use the greater of current remaining duration and incoming default duration unless individually specified otherwise. Fixed durations do not gain universal refreshing. Ordinary improvements do not inherently reset progression, extension counters or critical properties.

There is no universal once-per-party contribution prohibition, exclusive owner transfer, whole-package replacement or ownership-specific physical family limit. Individual registration and repeat eligibility rules govern. Party membership changes do not create extra family slots or automatically impose participation restrictions on joining or departing members.

See [[Status Combinations]], [[Status Stacking]] and [[Status Duration]].

## 13. Viral Wounds Registration Exception

[[Viral Wounds]] is one shared enemy-wide Slash-family condition. Its individual Viral Stack registration is distinct from the identity of the combination and from incorporated damage attribution.

Each eligible group or solo identity can own one attached Viral Stack, within the individually established cap. Eligible maintenance can recur; maintenance alone does not register a new contribution. Group dissolution or a solo owner joining a group irreversibly detaches its stack. Ordinary group membership changes preserve attached group registration. Detached stacks cannot refresh; progression, replacement and registration release follow the individual note.

Attached stacks share their specified timer, detached stacks maintain independent timers. Detachment, replacement, individual stack expiration and partial cleansing do not remove corresponding incorporated damage records merely because their Viral Stack changes. Shared incorporated Slash and Poison records retain their original individual attribution. They are not duplicated by the number of registered groups or stacks.

Final Viral Stack natural expiration establishes enemy-wide Slash Stabilization (provisional five seconds). Individual expiration while other stacks remain, detachment, replacement, maintenance and cleansing do not independently establish stabilization. Existing stabilization cannot be cleansed.

## 14. Participation Records and Personal Benefits

Keep retained constituent records, current group identities, actual generated DMG attribution, historical participation credit and personal benefit eligibility separate.

Eligible contributions may grant proportional participation credit without replacing retained damage values. Submitted stored DMG can inform weighting where established; the exact relationship remains undecided. A weaker contribution does not inherently gain a share of future damage or a personal buff. Previously earned damage and participation credit persist after replacement, cleansing or Barrier regeneration. Future damage credit follows retained records and applicable amplification attribution rules.

Shared ownership does not grant personal buffs to every party member. Individual statuses and combinations determine beneficiaries, including Poisonous Strikes, eligible weaker contributions and completed-set replacement. Joining a party does not automatically grant existing contributor-specific benefits.

Identical personal buff sources use strongest-value aggregation while weaker instances retain independent durations. Compatible distinct sources may stack additively under the source identity framework. Newly generated personal offensive buffs affect subsequent damage instances only, never the triggering offensive snapshot.

See [[Poison]], [[Status Damage]] and [[Participation and Loot]].

## 15. World Stabilization

World Stabilization is tracked against the enemy independently for Slash, Impact and Puncture. It is not personal or party-specific. Every context is subject to the same applicable family restriction, including groups that did not participate in the originating combination.

Ordinary physical buildup, enhanced effects and secondary overflow remain permitted during stabilization unless an explicit individual restriction applies. Applicable physical combination activation is blocked; party changes, guaranteed activation and resistance do not inherently bypass it. Party changes do not transfer, merge, refresh or remove enemy-wide timers.

Natural expiration or individually established lifecycle triggers establish applicable stabilization. Cleansing does not create new stabilization and cannot remove existing stabilization. Individual active and lingering phases determine timing; Viral Wounds follows Section 13. Immediately reevaluate prepared combinations when the restriction ends.

See [[World Stabilization]].

## 16. Cleansing Ownership

For applicable shared physical combinations, reconstruction is based on currently retained constituent records, including improvements, and attributed to their contributing groups rather than an exclusive current owner or all historical participants. Retain 50% of each contributing group's applicable stored value per contributed constituent and distribute evenly across three reconstructed ordinary stacks (group-specific total divided by six per stack). Preserve applicable category distribution, critical properties and original attribution proportionally; do not reapply combination-specific critical multipliers or reconstruct from actual generated DMG. Compare against independently accumulated ordinary records and retain strongest three where applicable; ordinary default duration applies. Reconstruction does not itself restore completed or enhanced states.

Viral Wounds explicitly restores no constituents on cleansing. Complete entity cleansing removes reconstructed ordinary records as well. Existing stabilization and earned participation remain unaffected. Detailed constituent allocation, mixed categories, secondary reconstruction and exceptional group transitions remain deferred until cleansing implementation. Follow [[Status Cleansing]] and individual exceptions.

## 17. Status Spreading Ownership

Spread statuses preserve applicable original stored offensive values and contributor attribution under the originating mechanic. The triggering player does not automatically acquire all transferred damage credit. Contributor count does not inherently multiply spread stacks. Individual spreading may preserve proportional contributions from multiple original contributors.

Spreading retains the originating ownership context; changing parties does not transfer previously contributed statuses to the new party. Former members cannot maintain their former ordinary pools through new applications. Pools without eligible maintenance naturally expire. Receiving pools follow applicable ownership and retention rules. Inherited physical combination effects do not automatically occupy a family slot or register participation.

Death spreading references the final retained eligible status state, including improvements from the lethal event. Subsequent damage events resolve separately under [[Status Damage]]. See [[Status Spreading]] and [[Poison]].

## 18. Aggro, Participation and Loot

Ordinary direct attacks generate normal aggro. Applying a status does not inherently generate additional aggro or duplicate the originating hit's aggro. Status damage generates applicable aggro according to actual individual attribution; shared ownership does not distribute aggro equally among members. Companion aggro follows companion ownership rules. Previously generated aggro remains unchanged when retained contributions change.

Applicable participation sources include actual HP damage, actual Barrier damage, Barrier capacity consumed through prevented crowd control, eligible physical combination contributions and other individually established sources. Preserve attribution across independently calculated simultaneous components and absorbed or overflow damage. Shared ownership does not automatically grant equal credit to party members. Previously earned credit persists through replacement, cleansing and Barrier regeneration.

The participation and loot formula, combination and Barrier weighting, amplification attribution details and enemy disengagement/recovery reset conditions require further implementation review.

See [[Targeting and Aggro]] and [[Participation and Loot]].

## 19. Explicit Exceptions

For applicable conflicting mechanical rules, priority is:

1. Explicit enemy-specific or encounter-specific exceptions.
2. Individual combination mechanics.
3. Individual fundamental status mechanics.
4. Universal status mechanics.

An exception overrides only its documented scope. Undocumented interactions inherit universal behavior. Obsolete descriptions are not intentional exceptions merely because they appear in an older note. Document specialized ownership, attribution, spreading, progression, participation, personal benefit, and Otherworldly exceptions in the relevant individual note. Communicate relevant differences through appropriate descriptions or feedback; do not expose hidden stored values.

## 20. Remaining Development

- Defer party merging and exceptional ownership transitions until after initial testing; reconcile legacy merge rules with the current pool framework.
- Defer detailed cleansing reconstruction allocation until implementing cleansing effects.
- Review individual combination attribution, proportional contributor calculations and specialized personal benefit eligibility.
- Revise participation and loot weighting, Barrier credit and encounter recovery reset conditions.
- Test source identifiers, independent modifier components and fallback, additive scaling, independent tick schedules and shared physical family occupancy.
- Defer multiplicative aggregation comparisons, exact rounding, specialized mixed Barrier interactions, PvP, boss-specific balancing and detailed visuals.
- Reconcile older individual notes with the shared physical framework without inventing new specialized mechanics.

## Related Notes

- [[Status]]
- [[Status Application]]
- [[Status Stacking]]
- [[Status Duration]]
- [[Status Damage]]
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
- [[Status Structural Consolidation]]
- [[Status Consolidation]]
- [[Status Balancing]]
- [[Status Visuals]]
- [[Multiplayer]]
- [[Party]]
- [[Participation and Loot]]
- [[Targeting and Aggro]]
- [[Stability Barrier System]]
- [[Damage Calculation]]
