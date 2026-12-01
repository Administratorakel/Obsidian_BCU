# Status Application

## Overview

The Status Application system determines how attacks, abilities and other mechanics apply status stacks to an entity.

- Each applicable Damage Type possesses its own Status Chance.
- Multiple different statuses can originate from the same hit.
- Status applications can be chance-based or explicitly guaranteed.
- Successful applications interact with the corresponding status pool.
- Individual status mechanics can override universal application rules.

See [[Status]].

---

## 1. Damage Categories & Damage Types

Damage Category and Damage Type are independent classifications.

### Damage Categories

- Physical Damage (PH).
- Magical Damage (MA).

The Damage Category determines which corresponding defensive attribute mitigates incoming DMG.

- Physical DMG uses Physical DEF.
- Magical DMG uses Magical DEF.
- Individual mechanics may partially or completely ignore corresponding DEF.

See [[Damage Calculation]].

### Damage Types

#### Physical

| Damage Type | Enhanced Status |
|---|---|
| [[Slash]] | Laceration |
| [[Impact]] | Fracture |
| [[Puncture]] | Breach |

#### Elemental

| Damage Type | Sixth-Stack Payoff |
|---|---|
| [[Fire]] | Combustion |
| [[Ice]] | Freeze |
| [[Lightning]] | Lightning Discharge |
| [[Poison]] | Poisonous Strikes |

#### Otherworldly

- [[Instability]]
- [[Coptering]]

Otherworldly statuses are reviewed individually to determine their compatibility with universal status mechanics.

### Damage Classification

- Physical statuses can originate from physical or magical DMG.
- Elemental statuses can originate from physical or magical DMG.
- Magical DMG is not inherently elemental.
- Physical DMG is not restricted to physical status types.
- Each attack and ability defines its own damage composition.

| Damage Component | Damage Category | Damage Type |
|---|---|---|
| Physical Slash | Physical | Slash |
| Magical Slash | Magical | Slash |
| Physical Impact | Physical | Impact |
| Magical Impact | Magical | Impact |
| Physical Puncture | Physical | Puncture |
| Magical Puncture | Magical | Puncture |
| Physical Fire | Physical | Fire |
| Magical Fire | Magical | Fire |
| Physical Poison | Physical | Poison |
| Magical Poison | Magical | Poison |

---

## 2. Individual Status Chances

Every applicable Damage Type within a damage instance possesses its own Status Chance.

### Universal Rules

- Each Damage Type rolls independently.
- Physical and magical variants of the same Damage Type share its Status Chance roll.
- Multiple different statuses can be applied simultaneously.
- There is no universal limit on how many different statuses can originate from one hit.
- Status Chances can be individually configured for attacks, abilities and damage instances.

### Example

| Damage Type | PH DMG | MA DMG | Total DMG | Status Chance |
|---|---:|---:|---:|---:|
| Impact | 70 | 30 | 100 | 40% |
| Slash | 50 | 0 | 50 | 20% |
| Fire | 10 | 40 | 50 | 10% |
| Total | 130 | 70 | 200 | 70% |

The attack independently rolls:

- 40% Impact Chance.
- 20% Slash Chance.
- 10% Fire Chance.

The attack can apply all three statuses, two statuses, one status or no status.

Combined Status Chance represents the sum of individual Status Chances rather than the probability of applying at least one status.

---

## 3. Base & Final Status Chance

Status Chance modifiers are differentiated through:

- Base Status Chance % (BC%).
- Final Status Chance % (FC%).

### Base Status Chance

BC% increases individual base Status Chances proportionally.

**Modified Base Chance = Original Base Chance × (1 + BC Modifier)**

### Example — +50% BC

| Damage Type | Original Chance | Modified Chance |
|---|---:|---:|
| Impact | 40% | 60% |
| Slash | 20% | 30% |
| Fire | 10% | 15% |
| Total | 70% | 105% |

### Final Status Chance

The proposed FC% implementation adds percentage points to the combined Status Chance and distributes them proportionally across the applicable Damage Types.

### Proposed Example — +50% FC

| Damage Type | Original Chance | Modified Chance |
|---|---:|---:|
| Impact | 40% | 68.57% |
| Slash | 20% | 34.29% |
| Fire | 10% | 17.14% |
| Total | 70% | 120% |

### Remaining Development

The following mechanics have not been finalized:

- Exact FC% distribution.
- Calculation order between BC% and FC%.
- Stacking of multiple BC% modifiers.
- Stacking of multiple FC% modifiers.
- Whether modifiers can grant Status Chance to Damage Types with zero base Status Chance.

See [[Status Balancing]].

---

## 4. Status Chance Above 100%

Individual Status Chances can exceed 100%.

- Every complete 100% guarantees one stack.
- The remaining percentage represents the chance of applying one additional stack.
- This calculation occurs independently for each Damage Type.
- Status Chance Resistance modifies the total applicable Status Chance before determining the number of stacks.

| Effective Status Chance | Certain Stacks | Additional Stack Chance |
|---|---:|---:|
| 70% | 0 | 70% |
| 100% | 1 | 0% |
| 115% | 1 | 15% |
| 150% | 1 | 50% |
| 200% | 2 | 0% |
| 245% | 2 | 45% |

### Important Distinction

Stacks guaranteed through Status Chance are not explicitly guaranteed direct applications.

They remain affected by:

- Status Chance modifiers.
- Status Chance Resistance.
- Status Chance Vulnerability.

A combined Status Chance exceeding 100% does not necessarily guarantee an application if no individual Status Chance reaches 100%.

See [[Status Resistance]].

---

## 5. Damage Category Determination

Physical and magical variants of the same Damage Type apply the same underlying status.

### Universal Rules

- Each ordinarily applied stack possesses one Damage Category.
- Ordinary stacks are either physical or magical.
- Hybrid PH/MA stacks do not exist under ordinary application rules.
- Both Damage Categories contribute equally toward status thresholds.
- Both Damage Categories compete equally during stack replacement.
- A shared status pool can contain both Damage Categories.

### Category Roll

Each successfully applied stack determines its Damage Category independently.

The probability is proportional to the originating damage instance's PH/MA distribution for the corresponding Damage Type.

- Only DMG belonging to the relevant Damage Type is considered.
- Damage distribution is calculated before target-side mitigation.
- Multiple stacks originating from the same hit can possess different Damage Categories.

### Example

An attack contains:

- 70 Physical Impact DMG.
- 30 Magical Impact DMG.

Each successfully applied Impact stack independently possesses:

- 70% probability of being Physical Impact.
- 30% probability of being Magical Impact.

Different Damage Types determine their Damage Categories independently.

### Scripted Applications

Guaranteed applications, spreading and combination effects may directly determine or inherit Damage Categories instead of performing ordinary category rolls.

Their exact category assignment is determined by the originating mechanic.

See [[Status Stacking]] and [[Status Spreading]].

---

## 6. Guaranteed Status Applications

Certain attacks, abilities, weapon mechanics and status effects can directly apply predefined status stacks.

These applications do not perform ordinary Status Chance rolls.

### Bypassed Mechanics

Explicitly guaranteed applications are unaffected by:

- Base Status Chance modifiers.
- Final Status Chance modifiers.
- General Status Chance Resistance.
- Individual Status Chance Resistance.
- Status Chance Vulnerability.

### Applicable Mechanics

Guaranteed applications continue to respect:

- Application Immunity.
- Status pool ownership.
- Maximum stack counts.
- Stack replacement.
- Duration rules.
- Status completion thresholds.
- Combination activation requirements.
- Combination participation restrictions.
- World Stabilization, where applicable.

Guaranteed applications do not inherently bypass DMG Resistance or Effect Immunity.

### Application Count

- Guaranteed applications apply their explicitly defined number of stacks.
- Status Chance modifiers do not increase this number.
- Guaranteed and chance-based applications can technically coexist within the same damage instance.

### Example

An attack possesses:

- Two explicitly guaranteed Slash applications.
- 150% effective Slash Chance.

The attack applies:

- Two guaranteed Slash stacks.
- One certain chance-based Slash stack.
- A 50% chance of one additional Slash stack.

The resulting applications are processed according to ordinary stacking rules.

### Stored DMG

Attacks and abilities contribute their applicable offensive DMG to the stored values of their status applications.

Guaranteed application does not inherently create an additional damage instance or direct attack hit.

Specialized applications may inherit existing stored DMG or use individually defined values.

See [[Status Damage]].

### Weapon-Specific Applications

Weapon mechanics may directly apply statuses.

Example:

- The Shooting Morningstar's guaranteed defense-reduction applications are intended to integrate with Impact.

Exact weapon-specific behavior is determined by the originating weapon mechanic.

### Status-Specific Applications

Statuses and combinations can explicitly apply additional statuses.

Examples:

- Scripted Fire applications.
- Combination-generated status applications.
- Poison spreading.

These follow their respective individual mechanics.

See [[Status Spreading]] and [[Status Combinations]].

---

## 7. Independent Status Rolls

Ordinary Status Chances are calculated and rolled independently:

- Per damage instance.
- Per Damage Type.
- Per affected enemy.

### Multi-Hit Attacks

- Every individual damage instance performs its own applicable Status Chance rolls.
- Different hits of the same attack or ability can possess different Status Chances.
- Multi-hit attacks can be individually balanced through their respective Status Chances.
- Multiple stacks from one hit do not inherently represent multiple direct attack hits.

### Area-of-Effect Attacks

- Every affected enemy independently rolls its applicable Status Chances.
- Different enemies can receive different statuses and stack counts.
- Damage Category determination occurs independently for each successfully applied stack.
- Applicable independent status critical rolls are also resolved separately.

See [[Attack Principles]].

---

## 8. Successful & Failed Applications

### Successful Applications

A successful application occurs when:

- An ordinary Status Chance application succeeds.
- An explicitly guaranteed application is permitted.

A successful application does not necessarily result in an additional or replacement stack.

If the corresponding pool is already full:

- Incoming stacks are evaluated through weakest-value replacement.
- An incoming stack may be rejected because its stored value is insufficient.
- A rejected weaker stack still counts as a successful application.
- Successful applications refresh eligible shared durations even when their incoming stacks are rejected.

Individual mechanics may override this behavior.

### Failed Applications

An application fails when:

- Its ordinary Status Chance roll fails.
- Application Immunity prevents the application.
- An explicit mechanic prevents the application.

Failed applications do not:

- Add stacks.
- Replace stacks.
- Refresh ordinary status durations.
- Count as successful status-applying hits.

Effect Immunity and DMG Immunity do not inherently constitute failed applications.

### Personal World Stabilization

Players carrying personal World Stabilization into otherwise unrestricted parties cannot apply the corresponding fundamental physical status against the affected enemy.

- Prevented applications count as failed applications.
- Ordinary Status Chance cannot bypass the restriction.
- Explicitly guaranteed player applications cannot bypass the restriction.
- Prevented applications cannot replace stacks or refresh durations.
- Corresponding direct DMG remains unaffected.
- Other unrestricted status applications remain possible.

Party-wide World Stabilization does not ordinarily prevent fundamental status applications.

See [[World Stabilization]].

See [[Status Resistance]] and [[Status Stacking]].

---

## 9. Application Processing Order

Successful status applications are resolved before calculating the triggering hit's final DMG.

### General Resolution Order

1. Determine the originating offensive DMG.
2. Determine applicable Status Chances.
3. Apply Status Chance Resistance and Vulnerability.
4. Resolve ordinary and guaranteed status applications.
5. Determine incoming stack Damage Categories and stored values.
6. Apply successful stacks to their corresponding pools.
7. Resolve applicable enhanced statuses and completed sets.
8. Evaluate eligible status combinations.
9. Calculate the triggering hit's final DMG using the updated target properties.
10. Resolve the triggering hit and applicable death-related mechanics.

Individual status and combination mechanics may require specialized resolution steps.

### Immediate Offensive Debuffs

Newly applied offensive debuffs can affect the hit responsible for applying them.

This includes:

- Puncture DMG Vulnerability.
- Impact DEF reduction.
- Offensive debuffs resulting from newly activated combinations.

### Avoiding Circular Calculations

Stored offensive DMG is determined independently of target-side modifiers.

Newly applied DEF reduction and DMG Vulnerability can therefore affect the triggering hit without recursively increasing its originating stored offensive values.

See [[Status Damage]] and [[Damage Calculation]].

---

## 10. Multiple Applications

### Multiple Stacks From One Hit

When one hit applies multiple stacks of the same status:

- Each incoming stack is processed individually.
- Each stack evaluates the current state of its corresponding pool.
- Earlier applications can affect the replacement eligibility of subsequent applications.
- Incoming replacement stacks receive new application timestamps.

### Multiple Statuses From One Hit

When one hit applies multiple different statuses:

- All successful applications are processed before checking combination eligibility.
- Combination activation must not depend solely on arbitrary internal Damage Type processing order.
- Applicable completed sets and enhanced statuses are evaluated according to their respective mechanics.

See [[Status Combinations]].

### Multiple Simultaneous Hits

Hits occurring during the same simulation tick are processed individually.

- Each hit completes its applicable resolution before the next hit is processed.
- Subsequent hits use the updated target properties.
- Simultaneous hits do not inherently share Status Chance rolls or stored values.

The exact deterministic ordering of genuinely simultaneous hits remains an implementation detail.

---

## 11. Status Effect Activation Frequency

The number of applied stacks does not universally determine how often a status effect activates.

Individual status mechanics may activate:

- Per successful stack.
- Per successful status-applying hit.
- Per completed set.
- Per threshold reached.
- Per scheduled DMG tick.
- Per explicitly defined event.

### Example — Poison

If one hit successfully applies three Poison stacks:

- Three incoming stacks are processed.
- Eligible additional maximum HP DMG associated with a successful Poison-applying hit activates only once.

Separate successful hits can each trigger the additional effect.

See [[Poison]].

---

## 12. Lethal Hits

A lethal hit still resolves its successful status applications before evaluating applicable enemy death mechanics.

### Stored DMG

- Stored offensive DMG is not limited by the target's remaining HP.
- Overkill does not reduce the originating stored offensive value.
- Target-side mitigation and actual HP loss remain separate from stored offensive DMG.

### Death-Triggered Mechanics

Successful status applications from the lethal hit can influence eligible death-triggered mechanics.

Example:

- Poison spreading may account for eligible status contributions originating from the lethal hit.

The exact death-triggered behavior is determined individually.

See [[Status Spreading]].

---

## 13. Secondary Status Applications

Status-generated DMG does not ordinarily perform additional Status Chance rolls.

### Universal Rules

- Ordinary status DMG cannot recursively generate ordinary status applications.
- Explicit scripted status applications remain permitted.
- Status spreading is distinct from ordinary Status Chance rolls.
- Combinations may generate additional status applications through explicitly defined mechanics.
- These applications may trigger further combinations when their requirements are fulfilled and the interaction is permitted.

### On-Hit Effects

Status-generated DMG and direct status applications do not inherently trigger ordinary on-hit effects.

Examples:

- Life Steal.
- Stability refunds.
- Equipment-triggered effects.
- Effects requiring direct attack hits.

Individual mechanics can explicitly override these restrictions.

See [[Status Damage]].

---

## 14. Aggro From Applications

Applying a status does not inherently generate additional aggro.

- The originating direct attack generates its ordinary aggro.
- Status-generated DMG subsequently generates its corresponding aggro.
- Status applications must not duplicate the aggro already generated by the originating hit.
- Status-generated DMG retains its individual contributor attribution.

See [[Targeting and Aggro]] and [[Status Ownership]].

---

## 15. Special Rules & Exceptions

Individual status and combination mechanics take priority over universal application rules when explicitly stated.

Exceptions should:

- Be documented within the respective individual status or combination note.
- Clearly identify the overridden universal mechanic.
- Be communicated to players through appropriate status descriptions, tooltips or combat feedback where applicable.

See [[Status Visuals]].

---

## Remaining Development

- Finalize BC% and FC% interactions.
- Finalize modifier stacking.
- Determine whether modifiers can introduce Status Chance to Damage Types with zero base Status Chance.
- Determine deterministic ordering of genuinely simultaneous damage instances.
- Review threshold resolution for multi-stack applications within individual statuses.
- Review stored DMG and critical behavior for guaranteed damaging applications without originating offensive DMG.
- Review Otherworldly compatibility individually.

See [[Status Balancing]] and [[Status Consolidation]].

---

## Related Notes

- [[Status]]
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