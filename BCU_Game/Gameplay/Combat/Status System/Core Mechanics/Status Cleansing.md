# Status Cleansing

## Overview

The Status Cleansing system determines how existing statuses, stacks, completed sets and combinations can be deliberately removed before their natural expiration.

### Core Principles

- Cleansing is separate from natural status expiration.
- Limited stack removal follows FIFO by default.
- Partial cleansing preserves existing duration and progression.
- Completed elemental sets are provisionally treated as indivisible effects.
- Active combinations can be cleansed unless explicitly protected.
- Cleansing a physical combination reduces both constituent statuses to three ordinary stacks.
- Complete entity cleansing removes all applicable statuses, including restored constituent stacks.
- Cleansing does not trigger World Stabilization.
- Existing World Stabilization restrictions cannot be cleansed.
- Previously earned combat contributions remain preserved.
- Individual mechanics can override universal cleansing rules.

See [[Status Stacking]], [[Status Duration]] and [[Status Combinations]].

---

## 1. Cleansing Classifications

Cleansing mechanics can be differentiated according to their intended scope.

### Partial Stack Cleansing

Removes a specified number of ordinary or enhanced status stacks.

### Complete Status Cleansing

Removes an entire corresponding status effect or pool.

### Completed-Set Cleansing

Removes an active completed elemental set.

### Combination Cleansing

Removes an active status combination.

Physical combinations additionally follow the constituent status restoration rules.

### Complete Entity Cleansing

Removes all applicable status effects from an entity, including constituent statuses restored through combination cleansing.

### Individual Cleansing Mechanics

Individual abilities and effects determine:

- Eligible statuses.
- Number of removed stacks.
- Eligible completed sets.
- Eligible combinations.
- Targeting restrictions.
- Special removal conditions.

These classifications do not establish specific cleansing abilities.

---

## 2. FIFO Cleansing Priority

Limited stack cleansing follows FIFO by default.

**FIFO = First In, First Out**

### General Rules

- The oldest eligible stack is removed first.
- Stored offensive DMG does not determine cleansing priority.
- Intrinsic stack strength does not determine cleansing priority.
- Critical stacks receive no preferential protection.
- Physical and magical stacks follow the same chronological removal order unless explicitly restricted.

### Example

| FIFO Position | Stored DMG |
|---|---:|
| 1 — Oldest | 500 |
| 2 | 100 |
| 3 | 300 |
| 4 | 200 |
| 5 | 600 |
| 6 — Newest | 400 |

An effect cleanses two stacks.

Removed stacks:

- 500 stored DMG.
- 100 stored DMG.

Remaining stacks:

- 300 stored DMG.
- 200 stored DMG.
- 600 stored DMG.
- 400 stored DMG.

Cleansing removes the oldest eligible stacks rather than the weakest stacks.

See [[Status Stacking]].

---

## 3. Cleansing & Weakest-Value Replacement

Cleansing and ordinary stack replacement use different removal priorities.

| Mechanic | Removal Priority |
|---|---|
| Ordinary stack replacement | Weakest value |
| Equal-value replacement | Oldest equally valued stack |
| Natural individual stack decay | Oldest stack |
| Limited stack cleansing | Oldest eligible stack |
| Physical combination constituent reduction | Oldest remembered stacks |
| Selection between surviving constituent and independent stacks | Strongest-value retention |

### General Rules

- Stronger stored values do not inherently protect stacks from cleansing.
- Indefinitely maintained powerful stacks remain susceptible to cleansing.
- Ordinary cleansing does not create replacement stacks.
- Cleansing does not count as a successful status application.
- Physical combination cleansing follows its specialized constituent restoration rules.

See [[Status Application]] and [[Status Stacking]].

---

## 4. Partial Cleansing & Remaining Duration

When cleansing removes some but not all stacks from an ordinary status pool, the remaining stacks preserve their shared duration.

### General Rules

Partial cleansing does not inherently:

- Refresh the remaining duration.
- Shorten the remaining duration.
- Extend the remaining duration.
- Recalculate surviving stored offensive values.
- Change surviving application timestamps.
- Reassign contributor attribution.

### Tick Schedule & Extension Progression

Partial cleansing preserves:

- Existing DMG tick schedules.
- Existing duration-extension counters.
- Existing diminishing returns progression.

Partial cleansing does not restart DMG tick timers or restore previously exhausted extension potential.

### Example

A Slash pool contains six stacks with four seconds remaining.

An effect cleanses two Slash stacks.

The resulting pool contains four stacks with:

- Four seconds remaining.
- Its original DMG tick schedule.
- Its surviving stored offensive values.

### Exception

Physical combination cleansing restores ordinary constituent statuses with their respective default durations.

See [[Status Duration]].

---

## 5. Cleansing Across Independent Parties

Enemy cleansing applies to all applicable independently owned status pools.

### General Rules

- Limited stack cleansing removes the specified number of stacks from each applicable independent pool.
- Cleansing is not distributed as a shared stack removal budget across independent parties.
- Each affected pool follows its own applicable removal priority.
- Individual cleansing effects may explicitly restrict which ownership contexts they affect.

### Example

An enemy possesses the following independent Slash pools:

| Ownership | Existing Stacks |
|---|---:|
| Party A | 6 |
| Party B | 4 |
| Solo Player C | 2 |

The enemy cleanses three Slash stacks.

| Ownership | Removed Stacks | Remaining Stacks |
|---|---:|---:|
| Party A | 3 | 3 |
| Party B | 3 | 1 |
| Solo Player C | 2 | 0 |

### Design Philosophy

Enemy cleansing should not become less effective simply because multiple independent parties are contributing statuses.

See [[Status Ownership]].

---

## 6. Cleansing Enhanced Physical Statuses

Enhanced physical statuses can lose their enhanced state when cleansing reduces their underlying progression below the required threshold.

### Applicable Statuses

| Fundamental Status | Enhanced Status |
|---|---|
| [[Slash]] | Laceration |
| [[Impact]] | Fracture |
| [[Puncture]] | Breach |

### General Rules

- Cleansing removes the applicable underlying stacks through FIFO.
- Falling below the required enhanced-state threshold removes the corresponding enhanced state.
- Surviving stacks preserve their applicable stored properties.
- Surviving stacks preserve their original contributor attribution.
- Surviving ordinary stacks continue functioning according to their individual mechanics.

### Additional Enhanced Progression

Enhanced statuses possessing additional progression beyond their ordinary completion threshold follow their respective cleansing rules.

Cleansing does not necessarily follow the same transition rules as natural enhanced-state decay.

Individual physical status notes determine these specialized interactions.

---

## 7. Cleansing Completed Elemental Sets

Completed elemental sets are provisionally treated as indivisible effects.

### General Rules

- Ordinary individual stack cleansing does not inherently dismantle a completed elemental set one stack at a time.
- Completed-set removal removes the corresponding completed effect as a whole.
- Independently accumulating ordinary stacks remain separate.
- Removing a completed set does not inherently remove an independently accumulating pool.
- Removing an accumulating pool does not inherently remove an active completed set.

### Individual Mechanics

Each elemental status determines its exact completed-set cleansing behavior.

See:

- [[Fire]]
- [[Ice]]
- [[Lightning]]
- [[Poison]]

### Exception

Elemental statuses incorporated into physical combinations follow the constituent restoration rules when their combination is cleansed.

### Balancing

Indivisible completed-set cleansing is accepted for now and may be reconsidered during individual status development.

---

## 8. Combination Cleansing

Active combinations can be removed through applicable cleansing mechanics unless explicitly protected.

### General Rules

- Elemental combinations can be cleansed.
- Physical combinations can be cleansed.
- Combination-specific progression can end through cleansing.
- Combination-specific stored values can be removed through cleansing.
- Individual cleansing effects determine which combinations they can remove.
- Individual combinations may establish specialized cleansing behavior.

### Constituent Statuses

Physical combinations follow the universal constituent restoration rules established in Section 10.

Elemental combinations determine the fate of their constituent statuses individually.

Complete entity cleansing overrides ordinary constituent restoration.

See [[Status Combinations]].

---

## 9. Cleansing Elemental Combinations

Elemental combinations remain independently owned by their respective parties or solo players.

Applicable cleansing mechanics can remove their active instances.

### General Rules

- Each affected combination instance is removed according to its individual mechanics.
- Removing one instance does not inherently change the stored properties of another independent instance.
- Removing an elemental combination does not trigger World Stabilization.
- Previously earned actual DMG attribution remains preserved.
- Previously earned participation credit remains preserved.

### Constituent Statuses

Elemental combinations individually determine whether their constituent statuses are:

- Completely removed.
- Partially restored.
- Preserved independently.
- Otherwise affected through specialized mechanics.

The universal three-stack restoration rule for physical combinations does not automatically apply to elemental combinations.

See [[Status Ownership]] and the respective elemental combination notes.

---

## 10. Cleansing Physical Combinations

Physical combinations are enemy-wide effects.

Removing an active physical combination ends its retained enemy-wide instance.

### General Rules

- The combination disappears.
- Incorporated physical status effects disappear.
- Incorporated elemental status effects disappear.
- Combination-specific modifiers and progression disappear.
- The owning party loses ownership of the removed combination.
- The corresponding physical combination ownership opportunity becomes available.
- Previously earned actual DMG attribution remains preserved.
- Previously earned participation credit remains preserved.
- Previously registered participation restrictions end with the removed instance, subject to independently active restrictions.

### Constituent Status Restoration

Cleansing a physical combination reduces both contributing fundamental statuses to three ordinary stacks.

- The contributing physical status is set to three ordinary stacks.
- The contributing elemental status is set to three ordinary stacks.
- Neither restored status retains its enhanced or completed state.
- Restored stacks are not added on top of existing stacks.
- Combination-specific modifiers are not transferred into the restored ordinary statuses.

The resulting status pools contain exactly three stacks each.

### FIFO Restoration

The remembered constituent stacks are reduced through FIFO.

- The three oldest remembered physical stacks are discarded.
- The three oldest remembered elemental stacks are discarded.
- The three newest remembered stacks of each status remain eligible for restoration.
- Stored DMG does not determine FIFO removal priority.

The initial reduction from six remembered stacks to three follows FIFO rather than strongest-value retention.

### Independently Accumulated Stacks

If independently accumulated ordinary stacks of the corresponding status already exist within the current owning context:

- FIFO reduction of the remembered combination stacks occurs first.
- Surviving remembered stacks and independently accumulated stacks are compared.
- The three strongest stacks of each respective status are retained.
- Ordinary strongest-value retention priorities apply.
- The resulting stack count is exactly three per constituent status.

Independent stacks do not increase the resulting stack count beyond three.

Status pools belonging to other ownership contexts remain unaffected unless independently targeted by the cleansing effect.

### Restored Stack Properties

Retained stacks preserve their applicable original:

- Stored offensive values.
- Intrinsic status strength.
- Critical properties.
- Damage Category.
- Application timestamps.
- Contributor attribution.

Combination-specific bonuses are removed.

Ordinary status effects are recalculated according to the retained fundamental status stacks.

### Restored Duration

Both resulting status pools receive their ordinary default duration.

The remaining combination duration is not transferred into the restored statuses.

### Restoration Ownership

Only the current owning party or solo player receives the restored constituent statuses.

Previously participating parties do not receive restored stacks.

Original individual contributor attribution remains preserved within the retained stacks.

This ownership rule is accepted provisionally and remains subject to multiplayer balancing.

### Personal Benefits

Personal buffs previously generated by a combination follow their individually established duration and removal mechanics.

Removing an enemy-side combination does not universally determine whether its associated personal buffs are also removed.

### World Stabilization

Cleansing a physical combination does not trigger World Stabilization.

Existing World Stabilization restrictions remain unaffected.

See [[Status Combinations]], [[Status Ownership]] and [[World Stabilization]].

---

## 11. Physical Combination Cleansing Example

An enemy is affected by Conductive Wounds.

The combination remembers six Slash stacks and six Lightning stacks.

### Remembered Slash Stacks

| FIFO Position | Stored DMG |
|---|---:|
| 1 — Oldest | 800 |
| 2 | 600 |
| 3 | 500 |
| 4 | 200 |
| 5 | 400 |
| 6 — Newest | 300 |

### Step 1 — Remove Combination

Conductive Wounds is cleansed.

- Its electrical propagation effect disappears.
- Its incorporated Laceration DoT disappears.
- Its combination-specific stored effects disappear.

### Step 2 — FIFO Reduction

The three oldest remembered Slash stacks are discarded.

Discarded:

- 800 stored DMG.
- 600 stored DMG.
- 500 stored DMG.

Remaining restoration candidates:

- 200 stored DMG.
- 400 stored DMG.
- 300 stored DMG.

### Step 3 — Independent Stack Comparison

The owning party also possesses three independently accumulated ordinary Slash stacks:

- 700 stored DMG.
- 100 stored DMG.
- 350 stored DMG.

The surviving remembered stacks are compared against these independent stacks.

Assuming identical intrinsic stack strength, the three strongest values are retained.

### Resulting Slash Pool

| Retained Stack | Origin | Stored DMG |
|---|---|---:|
| 1 | Independent Slash | 700 |
| 2 | Remembered Slash | 400 |
| 3 | Independent Slash | 350 |

The same procedure is independently applied to the remembered and independently accumulated Lightning stacks.

### Final Result

- Conductive Wounds is removed.
- Three ordinary Slash stacks remain.
- Three ordinary Lightning stacks remain.
- Laceration is no longer active.
- No restored completed Lightning set remains.
- Both pools receive their ordinary default duration.
- No World Stabilization is triggered.

The original 800, 600 and 500 DMG Slash stacks cannot survive because FIFO removal occurred before strongest-value comparison.

---

## 12. Cleansing & World Stabilization

Cleansing a physical combination does not trigger World Stabilization.

### General Rules

- Natural combination expiration triggers its applicable World Stabilization restriction.
- Cleansing does not create a new World Stabilization duration.
- Existing World Stabilization restrictions remain active.
- Cleansing cannot remove, shorten, refresh or reset existing World Stabilization restrictions.

### Lore

A naturally expiring physical combination reaches the point where the world must stabilize the affected entity.

Cleansing deliberately interrupts the combination and reduces its constituent statuses before this natural stabilization becomes necessary.

World Stabilization itself is a restriction imposed by the world rather than an ordinary removable status.

See [[World Stabilization]].

---

## 13. Complete Entity Cleansing

A complete entity cleanse removes all applicable active statuses unless explicitly protected.

### Applicable Effects

- Ordinary physical status stacks.
- Ordinary elemental status stacks.
- Enhanced physical statuses.
- Completed elemental sets.
- Active elemental combinations.
- Active physical combinations.
- Applicable status-specific progression.
- Constituent stacks restored through physical combination cleansing.

### Ownership

Complete cleansing applies across all applicable independent ownership contexts.

### Physical Combination Restoration

Complete entity cleansing also removes the constituent stacks that would ordinarily survive physical combination cleansing.

- No restored physical stacks remain.
- No restored elemental stacks remain.
- No enhanced or completed constituent statuses remain.
- No new World Stabilization is triggered.
- Existing World Stabilization remains unaffected.

### Excluded Mechanics

Complete cleansing does not inherently remove:

- World Stabilization restrictions.
- Previously earned participation credit.
- Previously generated aggro.
- Previously dealt DMG attribution.
- Explicitly protected status effects.

Otherworldly statuses follow their individually established cleansing rules.

See [[Instability]] and [[Coptering]].

---

## 14. Cleansing Resolution Order

A cleansing event must resolve completely before combination eligibility is reevaluated.

### General Principles

- All applicable cleansing targets are evaluated.
- Corresponding statuses and combinations are removed or reduced.
- Physical combination constituent restoration is resolved where applicable.
- Complete entity cleansing removes all applicable restored constituent stacks.
- Combination eligibility is reevaluated only after the entire cleansing event has resolved.

### Physical Combination Restoration

The three-stack limit prevents the restored constituent statuses from immediately recreating their original combination solely through restoration.

Cleansing does not count as a new successful status application.

### Complete Entity Cleansing

Intermediate restoration must not allow a combination to activate before the remaining cleansing effects have resolved.

See [[Status Application]] and [[Status Combinations]].

---

## 15. Cleansing & Immunity

Cleansing and immunity are separate mechanics.

### Application Immunity

Prevents corresponding new applications.

Does not inherently remove existing statuses.

### Effect Immunity

Suppresses corresponding effects.

Does not inherently remove existing statuses.

### DMG Immunity

Prevents corresponding DMG.

Does not inherently remove existing statuses.

### Combined Mechanics

An individually defined ability or effect may grant immunity while simultaneously cleansing existing statuses.

Immunity does not automatically include cleansing unless explicitly established.

See [[Status Resistance]].

---

## 16. Cleansing & Healing

Ordinary healing does not inherently cleanse existing statuses.

### General Rules

- Restoring HP does not automatically remove status stacks.
- Restoring HP does not automatically remove completed sets.
- Restoring HP does not automatically remove combinations.
- Healing and cleansing can coexist within the same individually defined ability.

### Invulnerability

Invulnerability prevents applicable DMG but does not inherently cleanse statuses.

Existing duration and decay behavior remain governed by their respective mechanics.

Individual interactions may establish exceptions.

See [[Status Damage]].

---

## 17. Cleansing & Stored Values

Removing a status stack removes its associated active stored contribution.

### Surviving Contributions

Surviving stacks preserve their applicable:

- Stored offensive DMG.
- Critical properties.
- Damage Category.
- Intrinsic status strength.
- Application timestamp.
- Contributor attribution.

### Removed Contributions

Removed stacks no longer contribute toward future applicable:

- Status DMG.
- Status strength.
- Completion thresholds.
- Combination requirements.
- Stored-value calculations.

Individual mechanics may explicitly preserve previously recorded values independently of their originating stacks.

### Combination Memory

Physical combinations must retain sufficient information about their remembered constituent stacks to resolve potential cleansing.

The required information includes:

- Individual stored offensive values.
- Intrinsic stack strength.
- Critical properties.
- Damage Category.
- Chronological stack order.
- Original contributor attribution.

This information must remain available even when the ordinary effects of the constituent statuses have been converted into combination-specific effects.

See [[Status Stacking]] and [[Status Damage]].

---

## 18. Cleansing & Participation

Cleansing does not retroactively modify previously earned combat contributions.

### Preserved Records

- Previously dealt HP DMG.
- Previously dealt Stability Barrier DMG.
- Previously consumed Barrier capacity through crowd control.
- Previously generated aggro.
- Previously earned combination participation credit.
- Other established participation contributions.

### Future Attribution

Removed status contributions stop generating future DMG and associated attribution unless an individual mechanic explicitly preserves another independently functioning effect.

Restored constituent stacks continue attributing their future applicable effects to their original contributors.

Restoring a stack does not independently grant new participation credit.

See [[Participation and Loot]] and [[Status Ownership]].

---

## 19. Cleansing Outcome Overview

| Mechanic | Resulting Status | World Stabilization Triggered |
|---|---|---|
| Partial ordinary cleansing | Reduced stack count | No |
| Complete ordinary status cleansing | Status removed | No |
| Enhanced physical status cleansing | Reduced progression according to individual mechanics | No |
| Completed elemental set cleansing | Completed set removed | No |
| Elemental combination cleansing | Individual combination behavior | No |
| Physical combination cleansing | Three ordinary stacks of each constituent status | No |
| Complete entity cleansing | All applicable statuses removed | No |
| Natural physical combination expiration | Individual expiration behavior | Yes |

Existing World Stabilization restrictions remain unaffected by all cleansing classifications.

---

## 20. Cleansing Visibility

Players should be able to recognize when statuses are deliberately cleansed rather than naturally expiring.

### Relevant Feedback

- Partial stack removal.
- Complete status removal.
- Enhanced status removal.
- Completed elemental set removal.
- Combination removal.
- Restoration of constituent statuses.
- Failed cleansing against protected effects.

### Special Interactions

If an effect cannot be cleansed or follows unusual cleansing rules, the relevant exception should be communicated where appropriate.

Exact animations, visual effects and interface indicators remain under development.

See [[Status Visuals]].

---

## 21. Special Rules & Exceptions

Individual status and combination mechanics take priority over universal cleansing rules where explicitly established.

Potential exceptions include:

- Alternative stack removal priorities.
- Protected stacks.
- Protected completed sets.
- Protected combinations.
- Specialized partial cleansing.
- Preserved stored values.
- Specialized enhanced-state transitions.
- Cleansing-triggered effects.
- Individually restricted cleansing eligibility.
- Otherworldly cleansing mechanics.

Exceptions must be documented within their respective individual notes.

Previously documented cleansing behavior must be reconciled with the latest universal rules before being treated as an intentional individual exception.

---

## Remaining Development

### Cleansing Mechanics

- Design individual cleansing abilities and effects.
- Establish player access to cleansing.
- Establish enemy access to cleansing.
- Establish cleansing frequency and resource costs.
- Determine individually applicable cleansing restrictions.

### Individual Status Review

- Review enhanced physical status cleansing.
- Review completed elemental set cleansing.
- Review elemental combination constituent behavior.
- Review constituent restoration for all twelve physical combinations.
- Ensure physical combinations retain the necessary constituent stack records for cleansing.
- Review remembered stack behavior for combinations that modify or convert their original stored values.
- Review combination-specific lingering phases and cleansing interactions.
- Review personal buffs associated with cleansed enemy-side effects.
- Review Otherworldly cleansing mechanics individually.

### Multiplayer

- Review restoration ownership during exceptional party transitions.
- Evaluate restoration being restricted to the current owning party.
- Review cleansing interactions involving multiple combinations sharing the same constituent status.

### Balancing

- Evaluate FIFO cleansing effectiveness.
- Evaluate cleansing across multiple independent parties.
- Evaluate completed-set indivisibility.
- Evaluate three-stack constituent restoration.
- Evaluate combination cleansing frequency.
- Evaluate cleansing as counterplay against indefinitely maintained powerful stacks.

### Visual Representation

- Establish cleansing feedback.
- Establish constituent restoration feedback.
- Establish protected-status indicators where appropriate.
- Establish relevant tooltip explanations.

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

### Otherworldly Statuses

- [[Instability]]
- [[Coptering]]