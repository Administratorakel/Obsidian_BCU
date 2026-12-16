# Status Cleansing

## Overview

The Status Cleansing system determines how existing statuses, stacks, completed sets and combinations can be deliberately removed before their natural expiration.

### Core Principles

- Cleansing is separate from natural expiration and combination consumption.
- Limited ordinary stack removal follows FIFO by default.
- Ordinary physical cleansing affects both primary and secondary pools.
- Partial cleansing preserves surviving durations, stored properties and progression.
- Completed elemental sets are provisionally indivisible effects.
- Active combinations can be cleansed unless explicitly protected.
- Physical combination cleansing generally uses group-specific proportional constituent reconstruction rather than FIFO restoration.
- Viral Wounds follows its explicitly established alternative cleansing mechanics.
- Complete entity cleansing removes all applicable effects, including reconstructed constituents.
- Cleansing does not trigger World Stabilization and cannot remove existing World Stabilization restrictions.
- Previously earned combat contributions remain preserved.
- Explicit individual mechanics take priority over universal defaults.

See [[Status Stacking]], [[Status Duration]] and [[Status Combinations]].

---

## 1. Cleansing Classifications

### Partial Stack Cleansing

Removes a specified number of ordinary or enhanced status stacks within the applicable scope. Physical statuses possess distinct primary and secondary pools; Fracture additionally possesses enhancement records.

### Complete Status Cleansing

Removes the entire targeted ordinary status, including both physical accumulation pools and any associated ordinary enhanced progression. Incorporated combination constituents are separate unless the effect explicitly targets the combination.

### Completed-Set Cleansing

Removes an active completed elemental set according to the corresponding elemental status rules.

### Combination Cleansing

Removes or reduces an active combination according to its individual mechanics. Where applicable, complete physical combination removal reconstructs ordinary constituents.

### Complete Entity Cleansing

Removes all applicable status effects, including any constituents reconstructed during combination cleansing.

### Individual Cleansing Mechanics

Individual abilities and effects determine eligible statuses, stack quantities, completed sets, combinations, targeting restrictions and special removal conditions. These classifications do not establish specific abilities or a new numerical cleansing allocation formula.

---

## 2. FIFO Cleansing Priority

**FIFO = First In, First Out**

Limited ordinary stack cleansing removes the oldest eligible stack first within the applicable pool.

- Stored offensive DMG and intrinsic strength do not determine ordinary cleansing priority.
- Critical stacks receive no preferential protection.
- Physical and magical stacks follow the same chronological order unless explicitly restricted.
- Displacement from primary into secondary does not reset a stack's original application timestamp.
- Fracture enhancement cleansing follows the specialized layer order in Section 6.
- Viral Stack cleansing uses the individual Viral Stack application timestamps, as described in Section 10A.

### Example

| FIFO Position | Stored DMG |
|---|---:|
| 1 — Oldest | 500 |
| 2 | 100 |
| 3 | 300 |
| 4 | 200 |
| 5 | 600 |
| 6 — Newest | 400 |

A cleanse removing two stacks from this eligible pool removes 500 and 100. The remaining values are 300, 200, 600 and 400. Cleansing removes the oldest rather than the weakest.

See [[Status Stacking]].

---

## 3. Cleansing & Weakest-Value Replacement

| Mechanic | Removal or Retention Priority |
|---|---|
| Ordinary replacement in a full pool | Replace weakest only if incoming stored offensive DMG is strictly higher |
| Equally weak retained replacement candidates | Oldest candidate through FIFO |
| Equal incoming stored offensive DMG | No replacement |
| Natural individual stack decay | Oldest eligible stack |
| Limited ordinary cleansing | Oldest eligible stack |
| Physical combination constituent reconstruction | Group-specific proportional reconstruction where applicable |
| Comparison of reconstructed and independent ordinary stacks | Strongest three where applicable |
| Partial Viral cleansing | Oldest Viral Stack regardless of strength or attachment |

Stored offensive DMG includes applicable stored critical properties. Intrinsic effects do not receive separate comparison priority unless explicitly established as an individual exception. Strong retained values do not protect ordinary stacks from cleansing.

Cleansing is not a successful status application and does not create replacement stacks. Proportional constituent reconstruction is a distinct mechanism, not ordinary stack replacement or FIFO removal of half the remembered records.

See [[Status Application]] and [[Status Stacking]].

---

## 4. Partial Cleansing & Remaining Duration

Partial cleansing preserves the remaining duration of each surviving pool or effect. Primary and secondary physical timers are independent; Fracture enhancement shares the primary Impact timer.

Partial cleansing does not inherently:

- Refresh, shorten or extend surviving timers.
- Recalculate surviving stored offensive values or intrinsic effects.
- Change surviving application timestamps or contributor attribution.
- Restart surviving DMG tick schedules.
- Reset duration-extension counters or diminishing returns progression.
- Restore exhausted extension potential.

### Example

A primary Slash pool contains six stacks with four seconds remaining. A cleanse removes two primary stacks. Four primary stacks remain with four seconds remaining, their original offensive values and existing DoT tick schedule. Laceration ends and any remaining secondary Slash pool is discarded because primary completion was lost through cleansing.

### Exceptions and Boundaries

- A removed pool loses its timer and completion timestamp.
- A pool that falls below completion loses its completion timestamp; a subsequent completion receives a new timestamp.
- Partial cleansing that leaves an applicable completed pool complete does not reset its completion timestamp.
- A surviving secondary pool retains its own remaining duration.
- Reconstructed ordinary constituents receive their applicable default durations rather than inheriting the combination timer.
- Partial Viral cleansing does not refresh attached or detached Viral Stack durations.

See [[Status Duration]].

---

## 5. Cleansing Across Independent Parties

Enemy cleansing applies to all applicable independently owned ordinary status pools unless explicitly restricted.

- Limited cleansing is not distributed as one shared removal budget across independent parties.
- Each eligible ownership context resolves its own applicable removal quantities and priorities.
- Ordinary physical cleansing reaches both primary and secondary accumulation layers within each targeted context.
- The exact allocation of a limited cleanse between physical layers follows its defined scope. This note does not establish a new universal numerical allocation formula between primary, secondary and Fracture enhancements.
- Individual effects may restrict targeted ownership contexts or eligible pools explicitly.

### Example — Independent Contexts

An enemy has ordinary Slash pools belonging to Party A (6), Party B (4) and Solo Player C (2). For an effect specified to remove three primary Slash stacks per context:

| Ownership | Removed Primary | Remaining Primary |
|---|---:|---:|
| Party A | 3 | 3 |
| Party B | 3 | 1 |
| Solo Player C | 2 | 0 |

Party A loses Laceration and any remaining secondary Slash due to loss of primary completion. Applicable secondary cleansing for the other contexts follows the effect's scope.

Enemy cleansing should not become less effective merely because multiple independent parties contribute statuses. Shared enemy-wide combinations are not independent ordinary pools and follow their own cleansing rules.

See [[Status Ownership]].

---

## 6. Cleansing Enhanced Physical Statuses

| Fundamental Status | Enhanced Status |
|---|---|
| [[Slash]] | Laceration |
| [[Impact]] | Fracture |
| [[Puncture]] | Breach |

### 6.1. Universal Primary and Secondary Cleansing

Each ordinary physical status has a primary pool of up to six active stacks and a secondary pool of up to six effectless stacks per ownership context.

- Ordinary physical cleansing affects both pools according to applicable scope.
- Limited removal follows FIFO within each applicable pool.
- Surviving records preserve original stored properties, attribution and timestamps.
- Secondary stacks provide no ordinary DoT, DEF reduction, Vulnerability or enhanced physical effects.
- If cleansing reduces a completed primary pool from six to fewer than six stacks, its ordinary enhanced state ends and its entire remaining secondary pool is discarded immediately, including its timer and completion timestamp.
- Secondary stacks do not refill primary automatically.
- Cleansing secondary alone does not remove a still-complete primary enhanced state.
- Complete ordinary physical cleansing removes both pools and their associated timers.

### 6.2. Combination Consumption Exception

Intentional consumption of primary through a valid combination is not cleansing or natural decay. It does not discard the surviving secondary pool. A completed secondary pool may remain eligible for a later combination while primary is incomplete; subsequent ordinary applications rebuild primary before they can replenish or refresh secondary. When both pools qualify for the same combination, primary is consumed first.

An already incomplete primary pool following valid combination consumption is not by itself a reason to discard secondary. The specific cleansing threshold-loss rule applies when cleansing causes a completed primary pool to lose completion. Complete ordinary physical cleansing still removes both pools, and limited ordinary cleansing still affects secondary according to scope.

### 6.3. Laceration

Removing a primary Slash stack from Laceration ends its enhanced state, removes that stack's ordinary DoT contribution and discards remaining secondary Slash. Surviving primary Slash stacks continue their ordinary effects and retain the existing timer and tick schedule.

Ordinary Slash cleansing does not directly remove incorporated combination records unless an individual mechanic explicitly says otherwise. See [[Slash]] and [[Viral Wounds]].

### 6.4. Fracture

Fracture consists of six active primary Impact records, up to six independent enhancement records, and a separate secondary Impact pool. Enhancement progression provides additional category-specific percentage DEF reduction, not a second set of flat DEF reductions.

Limited Impact cleansing resolves its applicable active-layer removal in this order:

1. Remove Fracture enhancement records through FIFO first.
2. Each removed enhancement removes its corresponding additional 2.5% DEF reduction without removing an underlying primary flat DEF record.
3. Once enhancement reaches zero, further applicable removal removes primary Impact records through FIFO.
4. Losing primary completion removes Fracture, both baseline 10% DEF reductions, and any remaining secondary Impact pool.

Secondary Impact is also subject to ordinary cleansing. Removing enhancements alone does not automatically discard secondary; the relevant secondary removal scope still applies. Primary and enhancement share their remaining timer; surviving secondary retains its independent timer.

Example: a cleanse with an active-layer removal quantity of one against Fracture (4) leaves Fracture (3), six primary flat DEF records and both baseline 10% reductions. The oldest enhancement's additional 2.5% reduction disappears. Any secondary removal is governed by the cleanse's applicable scope. A subsequent active-layer cleanse that removes the final three enhancements and one primary record leaves Impact (5), removes the baseline percentage reductions and discards remaining secondary.

Complete ordinary Impact cleansing removes primary, enhancement and secondary records and timers. It does not remove incorporated Fracture records from an active combination solely by targeting ordinary Impact.

See [[Impact]] and [[Status Stacking]].

### 6.5. Breach

Removing a primary Puncture stack from Breach removes its corresponding 2.5% Vulnerability, ends Breach's additional Stability Barrier DMG and discards remaining secondary Puncture. Surviving primary stacks retain their ordinary Vulnerability and original duration. Secondary-only cleansing does not remove Breach while primary remains complete.

See [[Puncture]].

---

## 7. Cleansing Completed Elemental Sets

Completed elemental sets are provisionally indivisible effects.

- Ordinary individual stack cleansing does not inherently dismantle a completed elemental set one stack at a time.
- Completed-set removal removes the corresponding completed effect as a whole.
- Independently accumulating ordinary stacks remain separate.
- Removing a completed set does not inherently remove an independently accumulating pool, or vice versa.
- Incorporated elemental constituents are governed by the combination's cleansing mechanics, not by ordinary elemental cleansing alone.

Individual rules remain authoritative: [[Fire]], [[Ice]], [[Lightning]] and [[Poison]]. Indivisibility remains provisional and subject to individual status review.

---

## 8. Combination Cleansing

Active elemental and physical combinations can be cleansed unless explicitly protected. An individual combination can define partial cleansing rather than requiring immediate full removal.

- Applicable combination-specific progression, modifiers and stored values are removed according to the individual rules.
- Ordinary constituent cleansing and combination cleansing are distinct.
- Physical combinations generally use the proportional reconstruction framework in Section 10.
- Viral Wounds uses its explicit no-restoration exception in Section 10A.
- Elemental combinations determine the fate of constituent statuses individually.
- Complete entity cleansing overrides constituent survival.

See [[Status Combinations]].

---

## 9. Cleansing Elemental Combinations

Elemental combinations remain independently maintained by their respective parties or solo players.

- Remove each targeted combination instance according to its own rules.
- Removing one instance does not inherently modify another independent instance.
- Cleansing does not trigger World Stabilization.
- Previously earned actual DMG attribution and participation credit remain preserved.

Each elemental combination determines whether constituents are removed, partially restored, preserved independently or otherwise affected. Physical proportional reconstruction does not automatically apply to elemental combinations.

See [[Status Ownership]] and the individual elemental combination notes.

---

## 10. Cleansing Physical Combinations

Physical combinations are shared enemy-wide effects. Full cleansing removes the targeted combination and its dependent effects according to its individual mechanics, without removing unrelated effects or retroactively undoing resolved damage or participation.

### 10.1. Revised Universal Reconstruction Framework

Where constituent reconstruction applies, use the currently retained constituent storage and group-specific proportional reconstruction. This supersedes the older procedure of discarding the three oldest remembered records and restoring only to an exclusive owning group.

1. Remove the combination and its dependent modifiers, incorporated effects and progression as applicable.
2. Reference current retained constituent storage, including successful improvements. Use the appropriate underlying stored values defined by the combination rather than actual dealt damage, projected future damage or derived combination bonuses.
3. Attribute each constituent's current retained values to its respective contributing groups or solo players, preserving individual contributor attribution within each group.
4. Retain 50% of each group's applicable current stored constituent value.
5. Evenly distribute that retained value over three reconstructed ordinary stacks of the corresponding constituent for that group.
6. Proportionally preserve applicable Damage Category distributions, stored critical properties and individual attribution. Do not apply a combination-specific critical multiplier a second time.
7. Compare reconstructed records with independently accumulated ordinary records of the same constituent and group according to strongest-value retention, retaining the strongest three where applicable.
8. Establish the corresponding ordinary default durations.

**Reconstructed value per stack = Current group-specific stored constituent value × 0.5 ÷ 3 = Current group-specific stored constituent value ÷ 6.**

This formula applies to the applicable stored value, not automatically to every intrinsic effect or specialized converted property.

### 10.2. Recipients and Retained Contributions

- A group with currently retained contributions to both constituents receives three reconstructed ordinary stacks of each before comparison.
- A group contributing to only one constituent receives reconstructed stacks of that constituent only.
- Previously replaced, rejected or otherwise no longer retained historical values do not enter reconstruction.
- Restoration is not restricted to the initial activating group or a former exclusive owner.
- Original individual contribution records remain relevant even when party membership changes; exceptional group attribution and merger handling require reconciliation with [[Status Ownership]].
- Independently accumulated records are not simply added above the applicable reconstructed three-stack count.

### 10.3. Reconstruction and Two-Layer Ordinary Physical Pools

Reconstruction produces ordinary constituent records, not an ordinary enhanced physical status or an additional completed set. Independently accumulated primary records are compared where the applicable reconstruction rule calls for strongest-three retention. Ordinary cleansing also affects both physical pools.

- Do not automatically reconstruct an additional secondary pool or transfer incorporated records into secondary.
- Where reconstruction or ordinary cleansing reduces a completed primary pool below six through cleansing, discard its remaining secondary pool.
- Existing secondary records that survived earlier valid combination consumption are not automatically discarded merely because primary was already incomplete.
- The exact eligibility of independently accumulated secondary records for reconstruction comparison, allocation of limited ordinary removal between pools, and exceptional simultaneous reconstruction cases remain open reconciliation details. No extra redistribution or new numerical rule is established here.

### 10.4. Restored Properties and Duration

Reconstructed records preserve applicable proportional stored offensive values, category distribution, critical properties and individual attribution. Independently retained ordinary records preserve their original properties and timestamps. Do not confuse reconstructed records with the original individual six-stack records; exact timestamp representation for newly reconstructed records and mixed-category storage requires implementation reconciliation.

Restored statuses receive their applicable ordinary default durations. Remaining combination duration and combination-specific extension progression are not transferred. Ordinary intrinsic effects are governed by their individual status rules: for example, Puncture's fixed 2.5% Vulnerability is not halved merely because its stored offensive value is halved.

Do not invent conversion formulas for Impact flat DEF reduction, remembered Heat, converted Ice storage, Lightning Charge or other specialized records. Preserve the underlying data needed for their individual reconstruction audit. Reconstruction does not itself count as a successful application or automatically trigger an ordinary elemental payoff, burst or propagation event; specialized threshold interactions remain subject to the individual rules.

### 10.5. Personal Benefits and Stabilization

Personal buffs generated by combinations follow their own duration and removal mechanics. Removing an enemy-side combination does not universally remove every associated personal buff.

Cleansing does not trigger new World Stabilization. Existing restrictions remain unaffected. Complete entity cleansing removes reconstructed ordinary constituents as well.

See [[Cauterization]], [[Frozen Wounds]], [[Conductive Wounds]], [[Status Combinations]], [[Status Ownership]] and [[World Stabilization]].

---

## 10A. Viral Wounds — Explicit Cleansing Exception

[[Viral Wounds]] maintains one shared incorporated Slash set and one shared incorporated Poison set, independently of its individual Viral Stacks.

### Partial Viral Cleansing

- Remove the oldest eligible Viral Stack through FIFO regardless of attachment state or stored strength.
- Remove its corresponding 12.5% Vulnerability contribution and contribution registration.
- The original group or solo player may qualify again if otherwise eligible.
- Preserve the shared incorporated Slash and Poison sets while any Viral Stack remains.
- Do not refresh surviving attached or detached timers.
- Apply the same FIFO procedure for multiple removals that do not eliminate the final Viral Stack.

### Viral Stack FIFO Order

Initial stack creation establishes its application timestamp. A successful individual Viral Stack replacement establishes a new timestamp. Ordinary maintenance and duration refreshing do not change timestamps; detachment does not change application order.

### Full Viral Cleansing

Removing all Viral Stacks removes the entire combination, both incorporated sets and all remaining registrations. No incorporated Slash or Poison stacks return to ordinary or secondary pools. Do not apply the proportional reconstruction formula to Viral Wounds.

### Ordinary Constituent Cleansing

Ordinary Slash or Poison cleansing does not directly remove incorporated Viral Wounds sets. Independently accumulated ordinary and secondary pools follow their normal cleansing rules. If ordinary cleansing causes a completed primary Slash pool to fall below six, discard its secondary pool.

Cleansing does not trigger new World Stabilization, and existing restrictions remain unaffected. The complete cleansing event resolves before eligibility is reevaluated.

---

## 11. Physical Combination Cleansing Example

An enemy is affected by [[Conductive Wounds]]. Its current retained constituent values are distributed as follows:

| Group | Stored Slash | Stored Lightning Charge | Reconstructed Slash Total | Reconstructed Lightning Total |
|---|---:|---:|---:|---:|
| A | 6,000 | 2,000 | 3,000 | 1,000 |
| B | 3,000 | 4,000 | 1,500 | 2,000 |
| C | 1,000 | 0 | 500 | None |
| Total | 10,000 | 6,000 | 5,000 | 3,000 |

Remove Conductive Wounds, its incorporated DoT and future electrical chain initiation. Previously resolved chain damage remains unchanged.

Group A receives three reconstructed Slash records of 1,000 each. Group B receives three of 500 each. Group C receives three sharing a total of 500. Only groups A and B receive reconstructed Lightning records, each group dividing its respective retained total evenly over three ordinary records. These numbers illustrate stored values before comparison with independently accumulated ordinary records.

### Independent Stack Comparison Example

Group A already has three independently accumulated ordinary Slash records with stored offensive DMG of 1,200, 700 and 350. Compare them against its three reconstructed values of 1,000 each. The strongest three are 1,200, 1,000 and 1,000. The exact selection among equivalent reconstructed candidates follows applicable retention and representation rules; the surviving independent record preserves its original properties.

The resulting ordinary pools receive their applicable default durations. No Laceration, completed Lightning set or new Conductive Wounds instance is restored merely by this reconstruction. No new World Stabilization is triggered.

This example does not establish new rounding, mixed-category representation or specialized Lightning conversion rules.

---

## 12. Cleansing & World Stabilization

- Natural physical combination expiration triggers its applicable stabilization restriction according to individual timing and phase rules.
- Cleansing does not create a new World Stabilization duration.
- Existing World Stabilization restrictions remain active and cannot be removed, shortened, refreshed or reset through cleansing.
- Prepared combinations are reevaluated immediately when their applicable blocking restriction expires, without requiring another status application.

World Stabilization is an enemy-side restriction imposed by the world rather than an ordinary removable status. The newer shared enemy-wide physical-family framework supersedes older personal and party-wide stabilization descriptions; exact individual combination timing remains governed by [[World Stabilization]] and the combination notes.

### Lore

Cleansing deliberately interrupts a combination before natural stabilization becomes necessary. It does not remove a restriction already imposed by the world.

---

## 13. Complete Entity Cleansing

Complete entity cleansing removes all applicable statuses across eligible ownership contexts unless explicitly protected:

- Ordinary physical primary and secondary pools and their timers.
- Ordinary enhanced physical effects and Fracture enhancement progression.
- Ordinary elemental stacks and completed elemental sets.
- Active elemental and physical combinations and applicable specialized progression.
- Reconstructed constituent stacks that would otherwise survive combination cleansing.
- All Viral Stacks and shared incorporated Viral Wounds sets when that combination is targeted.

No applicable reconstructed stacks survive. Intermediate reconstruction must not activate another combination during the same cleansing event.

Complete entity cleansing does not inherently remove World Stabilization, previously earned participation credit, previously generated aggro, previously dealt DMG attribution or explicitly protected effects. Otherworldly statuses follow their individual rules. See [[Instability]] and [[Coptering]].

---

## 14. Cleansing Resolution Order

Resolve an entire cleansing event before reevaluating combinations.

1. Determine all applicable targets and the removal scope of the cleansing effect.
2. Resolve ordinary stack removal, enhanced progression loss, pool threshold loss and secondary discard where applicable.
3. Resolve completed-set and combination cleansing, including partial Viral removal and applicable proportional constituent reconstruction.
4. For complete entity cleansing, ensure all applicable reconstructed records and effects are removed as well.
5. Once the cleansing event is complete, reevaluate all currently eligible combinations against the resulting state.

These steps describe the required boundaries of the cleansing event, not an additional universal allocation formula for overlapping limited effects. Where an effect combines ordinary cleansing with reconstruction, exact targeting and overlap resolution must respect the individual cleansing effect; do not allow intermediate activation.

### Combination Reevaluation

Apply the universal priority hierarchy:

1. New combinations and genuine combination progression, at equal priority.
2. Combination maintenance, including permitted refreshing and strength improvement without genuine progression.
3. Ordinary sixth-stack payoffs, when no eligible combination takes priority.

Elemental and physical candidates have equal priority within a tier. When competing for the same completed set, use the oldest eligible completed partner set. Exact simultaneous ties use random selection, not stored DMG or a fixed status order. If both physical pools qualify for the same combination, use primary first. Reevaluate after each successful activation; no completed set may be consumed twice. Blocked candidates do not lose their prepared sets solely because activation is blocked.

Cleansing and reconstruction are not new successful status applications. Ordinary restoration does not by itself generate a fresh sixth-stack payoff. Existing independent prepared sets may become eligible when a blocking combination is removed; all applicable stabilization and individual requirements still apply.

See [[Status Combinations]], [[Status Application]] and [[Status Stacking]].

---

## 15. Cleansing & Immunity

Cleansing and immunity are distinct.

- Application Immunity prevents corresponding new applications; it does not inherently remove existing statuses.
- Effect Immunity suppresses corresponding effects; it does not inherently remove their stored progression.
- DMG Immunity prevents corresponding DMG; it does not inherently remove existing statuses.

Individual abilities may combine cleansing and immunity explicitly. Immunity does not automatically include cleansing.

See [[Status Resistance]].

---

## 16. Cleansing & Healing

Ordinary healing does not inherently cleanse statuses. Restoring HP does not automatically remove ordinary stacks, completed sets or combinations. Healing and cleansing may coexist in an explicitly defined ability.

Invulnerability prevents applicable DMG but does not inherently remove statuses or suspend ordinary duration and decay. Individual mechanics may establish exceptions.

See [[Status Damage]].

---

## 17. Cleansing & Stored Values

Removing a record removes its associated active or eligible stored contribution unless an individual mechanic explicitly preserves it independently.

Surviving ordinary records retain original stored offensive DMG, applicable critical properties, Damage Category, intrinsic strength, timestamp and attribution. Removed records no longer contribute to future ordinary status strength, DMG, completion or combination eligibility.

### Combination Memory

Physical combinations must preserve enough information for their applicable cleansing behavior even when ordinary effects are converted into specialized effects or immediate DMG. For proportional reconstruction, retain current constituent storage, group-specific contribution values, individual contributor attribution, category distributions, critical properties and relevant original or pre-conversion values. Chronological information remains necessary wherever FIFO or individual mechanics use it.

- Records superseded by improvements are not current retained reconstruction values.
- Rejected historical contributions do not enter reconstruction.
- Previously resolved DMG and calculated combination bonuses are not substitutes for original applicable constituent storage.
- Fracture primary and enhancement records must remain distinguishable when incorporated, as their effects and reconstruction requirements differ.
- Partial Viral cleansing removes an individual registration and Vulnerability contribution without deleting the independent shared incorporated sets.

See [[Status Stacking]], [[Status Damage]] and individual combination notes.

---

## 18. Cleansing & Participation

Cleansing does not retroactively modify previously earned combat contributions, including HP DMG, Stability Barrier DMG, Barrier capacity consumed through crowd control, aggro, combination participation credit and other established contributions.

Removed contributions stop generating future effects and attribution unless an independently functioning mechanic explicitly preserves them. Reconstructed records preserve applicable individual attribution proportionally; surviving independent ordinary records preserve their original attribution. Restoration itself does not grant new participation credit.

Removing a combination or Viral Stack releases applicable current registration or activation restrictions only as defined by that mechanic. It does not erase historical participation or remove existing World Stabilization.

See [[Participation and Loot]] and [[Status Ownership]].

---

## 19. Cleansing Outcome Overview

| Mechanic | Result | New World Stabilization |
|---|---|---|
| Partial ordinary cleansing | Eligible stacks removed through FIFO | No |
| Secondary physical cleansing | Reduced effectless storage; primary unchanged by secondary removal alone | No |
| Primary completion lost through cleansing | Enhanced state ends; remaining secondary discarded | No |
| Fracture enhancement cleansing | Enhancement removed first; primary flat records survive until targeted | No |
| Complete ordinary physical cleansing | Primary, secondary and applicable enhancements removed | No |
| Completed elemental set cleansing | Set removed according to individual rules | No |
| Elemental combination cleansing | Individual behavior | No |
| Physical combination cleansing with reconstruction | Group-specific 50% reconstruction into three ordinary stacks per contributed constituent, followed by applicable strongest-three retention | No |
| Partial Viral cleansing | Oldest Viral Stack removed; shared sets preserved | No |
| Full Viral cleansing | Combination and shared sets removed; no reconstruction | No |
| Complete entity cleansing | All applicable effects and reconstructed records removed | No |
| Natural physical combination expiration | Individual expiration behavior | Applicable individual stabilization |

Existing World Stabilization restrictions remain unaffected by cleansing.

---

## 20. Cleansing Visibility

Players should recognize deliberate cleansing rather than confusing it with natural expiration.

Relevant feedback includes partial stack removal, complete status removal, enhanced-state loss, Fracture enhancement loss, secondary pool loss where represented, completed-set removal, combination removal, Viral Stack reduction, constituent reconstruction and failed cleansing against protected effects.

Stored offensive values need not be displayed merely to communicate cleansing. Exact animations, interface indicators, secondary storage visibility and feedback remain under development. Unusual cleansing exceptions should be communicated where appropriate.

See [[Status Visuals]].

---

## 21. Special Rules & Exceptions

Explicit individual mechanics take priority over universal cleansing defaults. Potential exceptions include alternative removal priorities, protected stacks or combinations, specialized partial cleansing, independent preserved values, enhanced-state transitions, cleansing-triggered effects, restricted eligibility and Otherworldly mechanics.

### Superseded Rules

The following older descriptions must not be used as current universal defaults:

- Comparing intrinsic effect strength before stored offensive DMG for individual replacement.
- Replacing an equally strong retained individual record merely because the incoming record is newer.
- Treating ordinary physical cleansing as affecting only a single active pool.
- Removing Fracture primary records before its existing enhancement progression through limited active-layer cleansing.
- Discarding secondary solely because primary was intentionally consumed by a valid combination.
- FIFO removal of the three oldest remembered constituents as the universal physical combination reconstruction procedure.
- Reconstruction exclusively for a current or former owning party.
- Applying ordinary proportional reconstruction to full Viral Wounds cleansing.
- Using legacy personal or party-wide stabilization as the universal physical combination restriction.
- Using stored DMG or fixed internal order to resolve exact competing combination priority ties.

Individual notes still containing superseded universal descriptions require synchronization. A contradiction with an older note is not automatically an intentional exception.

---

## Remaining Development

### Cleansing Mechanics

- Design specific player and enemy cleansing abilities, frequency, costs and restrictions.
- Finalize numerical allocation of limited cleansing between primary, secondary and applicable enhancement layers where an effect has not specified its scope.
- Resolve overlapping ordinary and combination cleansing scopes without allowing intermediate activation.

### Individual Status and Combination Review

- Review completed elemental set indivisibility and elemental combination constituent behavior.
- Audit reconstruction for all twelve physical combinations; preserve explicit individual exceptions.
- Resolve remembered propagated Heat, specialized Fire restoration, pre-conversion Ice values, Lightning Charge restoration and applicable ordinary threshold interactions.
- Establish reconstruction treatment for specialized Impact flat DEF values and incorporated Fracture enhancement records without inventing scaling formulas.
- Resolve mixed-category reconstructed record representation, applicable stored critical representation, timestamps and rounding.
- Resolve comparison eligibility of independent secondary records and exceptional reconstruction into two-layer ordinary pools.
- Review combinations that convert original values, lingering phases, personal buffs and Otherworldly cleansing.

### Multiplayer

- Reconcile group-specific current retained contribution attribution through joining, leaving, merging and disbanding.
- Review simultaneous reconstruction involving multiple combinations sharing constituents.
- Review participation and attribution of reconstructed or removed contributions.

### Balancing

- Evaluate FIFO ordinary cleansing, independent-party cleansing and completed-set indivisibility.
- Evaluate proportional 50% reconstruction into three ordinary stacks and strongest-three comparison.
- Evaluate potential repeated burst damage from reconstructed values, cleansing frequency and counterplay against indefinitely maintained powerful stacks.

### Visual Representation

- Establish cleansing and reconstruction feedback, protected-effect indicators and tooltip explanations.

See [[Status Balancing]], [[Status Visuals]] and [[Status Consolidation]].

---

## Related Notes

- [[Status]]
- [[Status Application]]
- [[Status Stacking]]
- [[Status Duration]]
- [[Status Damage]]
- [[Status Ownership]]
- [[Status Resistance]]
- [[Status Combinations]]
- [[Status Spreading]]
- [[World Stabilization]]
- [[Status Balancing]]
- [[Status Visuals]]
- [[Status Consolidation]]
- [[Participation and Loot]]

### Fundamental Statuses

- [[Slash]]
- [[Impact]]
- [[Puncture]]
- [[Fire]]
- [[Ice]]
- [[Lightning]]
- [[Poison]]

### Physical Combination References

- [[Cauterization]]
- [[Frozen Wounds]]
- [[Conductive Wounds]]
- [[Viral Wounds]]

### Otherworldly Statuses

- [[Instability]]
- [[Coptering]]
