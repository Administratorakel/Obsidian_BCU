# Status Damage

## Overview

The Status Damage system determines how offensive values are stored, how status-generated DMG is calculated and how existing statuses interact with changing target properties.

### Core Principles

- Applicable offensive values are stored upon application.
- Stored offensive values remain unchanged unless explicitly modified.
- Target-side defensive properties are calculated dynamically.
- Status DMG can critically strike.
- Physical and magical Damage Categories remain relevant.
- Shared status pools preserve individual DMG contributions.
- Status-generated DMG does not inherently behave as a direct attack hit.
- Individual status and combination mechanics can override universal DMG rules.

See [[Status Application]], [[Status Stacking]] and [[Damage Calculation]].

---

## 1. Stored Offensive DMG

Applicable status stacks retain offensive properties originating from their respective damage sources.

### Stored Properties

Depending on the individual status, stored properties may include:

- Originating offensive DMG.
- Damage Category.
- Damage Type.
- Critical result.
- Critical DMG multiplier.
- Applicable offensive modifiers.
- Intrinsic status strength.
- Individual contributor attribution.
- Status-specific progression values.

Not every status requires every property.

### Offensive DMG Reference

Stored offensive DMG references the applicable originating offensive values before target-side mitigation.

This prevents target-side properties from being applied multiple times when calculating subsequent status DMG.

### Excluded Target Properties

Stored offensive DMG does not ordinarily incorporate:

- Physical DEF.
- Magical DEF.
- General Defense.
- DMG Vulnerability.
- Status DMG Resistance.
- Stability Barrier mitigation.
- Remaining target HP.

These properties are considered during the corresponding actual DMG calculation.

Individual mechanics may explicitly define alternative stored-value calculations.

---

## 2. Fixed Offensive Properties

Stored offensive values remain unchanged throughout the lifetime of their corresponding stack or completed set unless explicitly modified.

### Contributor Changes

Existing stored offensive values are not recalculated when their contributor:

- Gains offensive attributes.
- Loses offensive attributes.
- Changes equipment.
- Receives an offensive buff.
- Loses an offensive buff.
- Dies.
- Disconnects.
- Leaves the map.
- Changes party membership.

### Duration Refreshing

Refreshing an existing status duration does not modify its stored offensive properties.

Weaker successful applications can maintain stronger existing stored values without replacing them.

### Replacement

Replacing an individual stack or completed set introduces the incoming stored offensive properties.

The replaced properties are no longer used for future DMG originating from that stack or set.

See [[Status Stacking]], [[Status Duration]] and [[Status Ownership]].

---

## 3. Originating DMG & Overkill

Stored offensive DMG is independent of the actual amount of HP lost by the target.

### Example

An attack possesses 1,000 applicable offensive DMG.

The target possesses only 100 remaining HP.

The originating stored offensive DMG reference is not reduced to 100 solely because of the target's remaining HP.

### General Rules

- Overkill does not reduce stored offensive DMG.
- Stability Barrier absorption does not reduce stored offensive DMG.
- Target-side resistance does not reduce stored offensive DMG.
- Target-side immunity does not inherently prevent offensive values from being stored.
- Abilities contribute their applicable offensive DMG to their status applications.

Individual statuses determine how their stored values are derived from the originating offensive DMG.

### Guaranteed Applications Without Direct DMG

Explicitly guaranteed status applications do not inherently create a direct damage instance.

The exact stored DMG behavior of damaging applications without originating offensive DMG remains to be determined individually.

See [[Status Application]].

---

## 4. Dynamic Target Properties

Actual status DMG dynamically references the receiving entity's applicable current properties.

These may include:

- Physical DEF.
- Magical DEF.
- General Defense.
- DMG Vulnerability.
- Status DMG Resistance.
- DMG Immunity.
- Stability Barrier properties.
- Applicable maximum HP.
- Other target-side modifiers.

### General Rules

- Existing DoT stacks dynamically benefit from newly applied offensive debuffs.
- Existing DoT stacks dynamically suffer from newly acquired defensive properties.
- Changes to target properties do not modify the original stored offensive values.
- Changes to target properties do not alter ordinary stack replacement priority.

### Example

A Slash stack possesses a fixed stored offensive DMG value.

The enemy subsequently receives Puncture Vulnerability.

Future applicable Slash ticks benefit from the current Vulnerability without modifying their original stored offensive DMG.

When the Vulnerability expires, subsequent ticks no longer receive its benefit.

See [[Status Resistance]] and [[Status Stacking]].

---

## 5. Damage Categories & Damage Types

Damage Category and Damage Type are separate classifications.

### Damage Category

Determines the corresponding defensive attributes and category-specific modifiers.

- Physical Damage.
- Magical Damage.

### Damage Type

Determines the corresponding damage-type-specific interactions.

Examples:

- Slash.
- Impact.
- Puncture.
- Fire.
- Ice.
- Lightning.
- Poison.

Physical and elemental statuses can originate from either Damage Category.

### Shared Pools

Physical and magical stacks can coexist within the same status pool.

Their DMG components retain their applicable Damage Categories when calculating actual DMG.

See [[Status Application]].

---

## 6. Damage Type Conversion

Certain status and combination mechanics convert stored offensive DMG into another Damage Type.

### General Rules

- Applicable Damage Type Resistance references the final Damage Type.
- Converted DMG does not inherently retain the resistance interactions of its originating Damage Type.
- Damage Type conversion does not inherently change its Damage Category.
- Physical components remain physical unless explicitly converted.
- Magical components remain magical unless explicitly converted.

### Example

Stored Fire DMG is converted into Poison DMG through an individual combination mechanic.

The resulting DMG references the applicable Poison DMG Resistance rather than automatically retaining Fire DMG Resistance.

Its original Physical or Magical Damage Category remains unless the combination explicitly changes it.

### Individual Exceptions

Combinations may individually determine:

- Damage Type conversion.
- Damage Category conversion.
- Mixed damage components.
- Additional generated DMG.
- Specialized resistance interactions.

See [[Status Combinations]].

---

## 7. Critical Status DMG

Damaging statuses can critically strike.

### General Rules

- Applicable critical properties can be stored within individual stacks.
- Critical and non-critical stacks can coexist within the same pool.
- Different contributors can possess different critical properties.
- Stored critical properties remain unchanged during ordinary duration refreshing.
- Ordinary DoT ticks do not repeatedly roll for critical strikes when their critical result is already stored.
- Critical DMG must not be applied twice.
- Stored Critical DMG contributes toward weakest-value replacement where applicable.

### Design Philosophy

Baseline Critical Chance should remain relatively low.

Critical status applications should provide meaningful stronger contributions without making ordinary non-critical applications irrelevant.

General Critical Chance and Critical DMG attributes are documented in [[Critical Hits]].

---

## 8. Individual Critical Interactions

### Slash & Laceration

- Each Slash stack independently rolls its critical result upon application.
- Base DoT DMG references non-critical, pre-mitigation originating DMG.
- Multiple stacks originating from one hit roll independently.
- Applications to different enemies roll independently.
- Successful critical stacks retain their Critical DMG throughout their lifetime.
- Individual DoT ticks do not reroll their stored critical result.

See [[Slash]].

### Impact & Fracture

Critical strikes do not increase the intrinsic DEF reduction strength of ordinary Impact stacks.

Applicable stored offensive DMG remains relevant for individual status and combination mechanics.

See [[Impact]].

### Puncture & Breach

Critical strikes do not increase the fixed intrinsic Vulnerability strength of ordinary Puncture stacks.

Applicable stored offensive DMG remains relevant for individual status and combination mechanics.

See [[Puncture]].

### Poison

Applicable maximum HP-based Poison DMG can critically strike.

Critical properties must not be applied twice through stored offensive values and resulting maximum HP-based DMG.

Exact critical resolution follows the individual Poison mechanics.

See [[Poison]].

### Other Elemental Statuses

Fire, Ice and Lightning determine their applicable critical mechanics individually.

### Combination DMG

Newly generated combination DMG must explicitly establish how applicable critical properties are:

- Preserved.
- Inherited.
- Calculated.
- Converted.
- Independently rolled.

See [[Status Combinations]].

---

## 9. Critical DMG & Stack Replacement

Stored Critical DMG contributes toward retention priority where applicable.

### Example

| Stack | Base DMG | Critical Multiplier | Stored DMG |
|---|---:|---:|---:|
| A | 100 | 1.2 | 120 |
| B | 110 | 1.0 | 110 |
| Incoming | 115 | 1.0 | 115 |

Assuming identical intrinsic status strength, the incoming stack replaces Stack B.

Stack A remains because its stored Critical DMG is higher.

### General Rules

- Intrinsic status strength remains the primary replacement criterion.
- Stored offensive DMG, including applicable Critical DMG, is the secondary criterion.
- Application timestamp determines retention between otherwise identical stacks.
- Dynamic target-side modifiers are excluded.

See [[Status Stacking]].

---

## 10. Defense Interactions

Status DMG ordinarily interacts with the corresponding current defensive properties.

### Physical Status DMG

References applicable Physical DEF.

### Magical Status DMG

References applicable Magical DEF.

### DEF Penetration

Individual statuses and combinations may partially or completely ignore corresponding DEF.

Ignoring ordinary DEF does not inherently grant Stability Barrier penetration.

### Established Individual Interactions

- Slash and Laceration currently possess specialized DEF penetration mechanics.
- Maximum HP-based Poison DMG is affected by corresponding DEF.
- Other statuses and combinations follow their individual defensive interactions.

The exact general DEF calculation remains under development.

See [[Damage Calculation]], [[Slash]] and [[Poison]].

---

## 11. DEF Reduction

Impact and Fracture reduce the corresponding defensive properties of affected enemies.

### General Calculation Rules

- Percentage-based DEF reduction is applied before flat DEF reduction.
- Percentage-based reduction references original positive DEF.
- Percentage-based reduction does not reduce original DEF values of zero or below.
- Flat DEF reduction can reduce DEF below zero.
- Negative DEF increases corresponding incoming DMG.
- The exact negative DEF calculation remains undecided.

### Cross-Party DEF Reduction

DEF reduction affects the enemy universally.

Players can benefit from applicable DEF reduction originating from independent parties.

Multiple independent instances of the same DEF reduction mechanic do not stack additively by default.

Only the strongest applicable corresponding DEF reduction takes effect.

### Application Order

Newly applied Impact DEF reduction can affect the triggering hit itself.

DEF reduction generated by an immediately activated combination can also affect the triggering hit.

### Different DEF Reduction Sources

DEF reduction originating from different mechanics stacks additively within its corresponding reduction category.

- Identical DEF reduction sources use strongest-value aggregation.
- Different percentage-based DEF reduction sources stack additively.
- Different flat DEF reduction sources stack additively.
- Percentage-based DEF reduction is resolved before flat DEF reduction.
- Physical and magical DEF reduction are evaluated independently.
- Individual mechanics may explicitly override these interactions.

Potential limitations remain subject to balancing.

### Remaining Balancing

- Exact flat DEF reduction scaling.
- Negative DEF formula.
- Potential DEF reduction limitations.
- Interaction with General Defense.
- Interaction with independent Stability Barrier DEF.

See [[Impact]] and [[Damage Calculation]].

---

## 12. DMG Vulnerability

DMG Vulnerability increases applicable incoming DMG.

Puncture and Breach are the fundamental physical status mechanics associated with category-specific DMG Vulnerability.

### General Rules

- DMG Vulnerability is applied after applicable DEF calculations.
- Physical DMG Vulnerability affects applicable physical DMG.
- Magical DMG Vulnerability affects applicable magical DMG.
- Existing status DMG dynamically references current applicable Vulnerability.
- Vulnerability can affect direct DMG, DoT and other applicable damage instances.
- Individual effects may define restricted Vulnerability behavior.

### Immediate Application

Newly applied Puncture Vulnerability affects the triggering hit itself.

Applicable Vulnerability generated through newly activated combinations also affects the triggering hit.

### Stored Values

DMG Vulnerability does not ordinarily increase the original stored offensive values of the triggering application.

This prevents circular calculations.

See [[Puncture]] and [[Status Application]].

---

## 13. Identical Vulnerability Sources

Independent parties can apply identical Vulnerability mechanics to the same enemy.

Only the strongest applicable value from the same Vulnerability source takes effect.

### Example

| Source | Physical Vulnerability |
|---|---:|
| Party A — Puncture | 15% |
| Party B — Puncture | 10% |
| Effective Puncture Vulnerability | 15% |

Party B's weaker Puncture pool remains active.

Its stored stacks and duration remain independent.

### Independent Damage Categories

Physical and magical Vulnerability are evaluated independently.

| Party | Physical | Magical |
|---|---:|---:|
| Party A | 15% | 5% |
| Party B | 10% | 10% |
| Effective | 15% | 10% |

The strongest applicable Physical Vulnerability and strongest applicable Magical Vulnerability do not need to originate from the same party.

### Expiration

When the strongest applicable instance expires or becomes ineffective, the next strongest active applicable instance determines the effective Vulnerability.

Independent ordinary pools do not refresh each other's durations.

See [[Status Ownership]].

---

## 14. Different Vulnerability Sources

Vulnerability originating from different mechanics stacks additively by default.

### Illustrative Example

| Vulnerability Source | Physical Vulnerability |
|---|---:|
| Party A — Puncture | 15% |
| Party B — Puncture | 10% |
| Equipment-induced debuff | 10% |
| Effective Physical Vulnerability | 25% |

The two identical Puncture sources compete for effectiveness.

The independent equipment-induced Vulnerability adds to the strongest applicable Puncture Vulnerability.

### General Rules

- Identical Vulnerability sources use strongest-value aggregation.
- Different Vulnerability sources stack additively.
- Physical and magical Vulnerability are calculated independently.
- Individual mechanics may explicitly prohibit particular Vulnerability interactions.
- Potential universal Vulnerability limitations remain a balancing consideration.

See [[Damage Calculation]] and [[Status Balancing]].

---

## 15. Status-Specific DMG Amplification

Certain mechanics increase DMG originating from specific statuses or Damage Types.

### General Rules

- Status-specific DMG amplification can benefit independent parties.
- The amplified damage source must fulfill the corresponding effect requirements.
- Amplification does not inherently alter stored offensive values.
- Individual combinations may restrict amplification to their own DMG or eligible contributors.
- Individual combinations may exclude their own generated DMG from amplification.

### Example

An enemy-wide combination increases applicable Poison DMG.

Poison DMG originating from independent parties can benefit unless the combination explicitly restricts the amplification.

### Individual Exceptions

Some combinations intentionally separate their generated damage from their own Vulnerability mechanics.

These exceptions must remain documented within the respective combination notes.

See [[Status Combinations]].

---

## 16. Status DMG Resistance & Immunity

Status DMG Resistance reduces applicable actual status DMG.

It does not inherently modify stored offensive values.

### General Rules

- Status DMG Resistance is calculated dynamically.
- Changes in resistance affect subsequent applicable damage instances.
- Complete DMG Resistance can prevent DMG without preventing stack accumulation.
- DMG Immunity can prevent DMG without preventing stored-value progression.
- Guaranteed status applications do not inherently bypass DMG Resistance.
- Status Chance Resistance and Status DMG Resistance are independent mechanics.

### Resistance & Combination Eligibility

A status can retain its stored offensive values despite its actual DMG being completely suppressed.

Its stored values can remain eligible for combination calculations.

Individual combinations determine how constituent resistance and immunity interactions are inherited.

### Resistance Above 100%

Status DMG Resistance can exceed 100%.

Applicable actual DMG cannot become negative through resistance.

Resistance exceeding 100% does not convert incoming DMG into healing.

Any mechanic that converts incoming DMG into healing must be explicitly established as a separate effect.

See [[Status Resistance]].

---

## 17. Maximum HP-Based DMG

Certain statuses and combinations deal DMG based on the receiving enemy's maximum HP.

### General Rules

- Individual mechanics determine the applicable maximum HP percentage.
- Stored offensive values may influence the resulting percentage.
- Diminishing returns may limit scaling efficiency.
- Maximum HP-based DMG does not inherently ignore DEF.
- Maximum HP-based DMG does not inherently ignore DMG Resistance.
- Maximum HP-based DMG does not inherently bypass Stability Barriers.
- Applicable critical properties may modify the resulting DMG.
- Individual mechanics may introduce specialized maximum HP limits.

### Poison

Poison is the primary fundamental status associated with maximum HP-based DMG.

Ordinary Poison does not function as a conventional ticking DoT.

Its applicable maximum HP-based DMG follows its individual application-triggered mechanics.

See [[Poison]].

---

## 18. Status DMG Activation Frequency

Status-generated DMG can originate from different types of events.

### Possible Activation Events

- Scheduled DoT ticks.
- Successful status applications.
- Successful status-applying hits.
- Completed status sets.
- Enhanced status progression.
- Combination activation.
- Combination-specific progression.
- Expiration.
- Death-triggered effects.
- Other individually established events.

The number of applied stacks does not universally determine the number of generated damage instances.

### Individual Timing

Each status and combination determines whether its DMG occurs:

- Per stack.
- Per hit.
- Per completed set.
- Per scheduled tick.
- Per other qualifying event.

See [[Status Application]].

---

## 19. Damage Over Time

Damaging status pools that use DoT generally maintain shared DMG tick timers.

### General Rules

- Active stacks contribute their applicable DMG at scheduled ticks.
- Each stack retains its own offensive properties.
- Each stack retains its original contributor attribution.
- Applicable target-side properties are calculated dynamically.
- Independent status pools maintain independent DMG tick timers.
- Individual statuses determine their respective tick intervals.

### Shared Tick Resolution

A shared tick can contain DMG contributions from multiple stacks and multiple contributors.

Shared timing does not multiply the same DMG by the number of contributors.

### Individual Damage Components

DMG components are aggregated before applying flat DEF when they share:

- The same status pool.
- The same Damage Category.
- The same Damage Type.
- The same scheduled damage event.

Applicable flat DEF is applied once to each aggregated damage component rather than separately to every contributing stack.

Independent status pools resolve their DMG separately.

Individual mechanics may explicitly override this aggregation behavior.

See [[Damage Calculation]].

---

## 20. DMG Tick Timing

DMG tick timers and status expiration timers operate independently.

### Newly Applied Stacks

Newly applied stacks contribute to the next scheduled applicable tick.

Ordinary stack applications do not restart the existing tick schedule.

### Duration Refreshing & Extensions

Refreshing or extending a status does not restart its existing tick schedule.

### Individual Stack Replacement

Replacing an individual damaging stack preserves the existing tick schedule.

Updated stored offensive values are used during the next scheduled tick.

### Completed-Set Replacement

Replacing an entire completed DoT set restarts its applicable tick schedule.

### Final Tick

If a scheduled DoT tick occurs at the exact moment the corresponding status expires:

1. Resolve the final scheduled DMG tick.
2. Resolve natural expiration.

Individual mechanics may establish alternative tick behavior.

See [[Status Duration]].

---

## 21. Stability Barrier Interactions

Stability Barriers provide an additional defensive layer against applicable status DMG and crowd-control effects.

### General Rules

- Ignoring ordinary DEF does not inherently bypass Stability Barriers.
- Applicable status DMG damages Stability Barriers before HP.
- Stability Barriers can interact with both damage and crowd-control effects.
- Individual statuses and combinations determine their specialized barrier interactions.
- Barrier protection is unnecessary when an effect is already prevented by immunity or applicable resistance.
- Barrier-specific bonus DMG does not automatically transfer into HP DMG.

### Universal Enemy Barrier

An enemy's Stability Barrier is shared across all attacking parties.

Every party can contribute toward weakening or destroying the same barrier.

### Individual Interactions

#### Slash & Laceration

- Damage Stability Barriers before HP.
- Do not inherently bypass Stability Barriers.

#### Impact & Fracture

- Reduce applicable enemy DEF.
- Interaction with independent Barrier DEF remains undecided.

#### Puncture & Breach

- Breach increases applicable incoming attack DMG against Stability Barriers.
- This bonus can benefit players outside the originating party.
- Additional barrier-specific bonus DMG cannot carry over into HP DMG.
- Ordinary applicable DMG Vulnerability remains relevant.

#### Fire

- Burn and Combustion damage Stability Barriers before HP.
- Target-side barrier mitigation does not reduce stored Heat.

#### Lightning

- Stability Barriers can protect against applicable Lightning crowd-control effects.
- Protection follows the established interruption-related barrier mechanics.

#### Poison

- Maximum HP-based Poison DMG does not inherently bypass Stability Barriers.
- Barrier protection does not inherently prevent Poison spreading or status accumulation.

### Combination Exceptions

Individual combinations can introduce specialized:

- Barrier DMG.
- Barrier penetration.
- Barrier-specific Vulnerability.
- Execution restrictions.
- Crowd-control protection interactions.
- Damage-overflow behavior.

See [[Stability Barrier System]] and the respective individual status notes.

---

## 22. Multiplayer DMG Ownership

Independent parties possess independently owned ordinary damaging status pools.

### General Rules

- Each party's ordinary status DMG is resolved independently.
- Independent parties do not replace each other's ordinary stacks.
- Independent parties do not refresh each other's ordinary durations.
- Independent ordinary DoT instances can damage the same enemy simultaneously.
- Enemy-wide defensive debuffs can benefit all applicable attackers.

### Elemental Combinations

Elemental combinations remain party-specific.

Independent parties may maintain their own eligible elemental combination instances.

### Physical Combinations

Identical physical combinations share one enemy-wide instance.

Stronger or equally strong eligible contributions can replace the existing instance.

Weaker eligible contributions can refresh the existing instance without replacing its stored DMG.

Different physical combinations may coexist according to their respective party ownership restrictions.

See [[Status Ownership]] and [[Status Combinations]].

---

## 23. Individual DMG Attribution

Shared status accumulation does not erase individual offensive contributions.

### Ordinary Status DMG

DMG originating from an individual stack remains attributable to its original contributor.

### Example

A party's shared Slash tick deals the following actual DMG:

| Contributor | DMG Contribution |
|---|---:|
| Player A | 80 |
| Player B | 20 |
| Total | 100 |

The enemy receives 100 DMG.

Player A receives attribution for 80 DMG.

Player B receives attribution for 20 DMG.

Uninvolved party members do not automatically receive part of the damage attribution.

### Replacement

Replacing a stack transfers its future DMG attribution to the incoming contributor.

Previously earned attribution remains unchanged.

### Combination Attribution

Combination DMG attribution follows the corresponding contributing stored values and individual combination mechanics.

Exact allocation within combinations containing multiple contributors must be reviewed individually.

### Attribution After Shared Mitigation

When multiple contributors supply DMG to an aggregated damage component, the resulting actual DMG is attributed proportionally to their respective offensive contributions.

**Individual DMG Attribution = Final Aggregated DMG × (Individual Offensive Contribution / Total Offensive Contribution)**

Example:

- Player A contributes 400 DMG.
- Player B contributes 200 DMG.
- Final aggregated DMG after mitigation is 450.

Resulting attribution:

- Player A: 300 DMG.
- Player B: 150 DMG.

Shared mitigation does not inherently change the proportional contribution distribution.

See [[Status Ownership]] and [[Participation and Loot]].

---

## 24. DMG Attribution & Combination Participation

Actual DMG attribution and combination participation are separate mechanics.

### Actual DMG Attribution

Determines who receives credit for damage actually generated by an active combination.

### Combination Participation

Determines which parties have successfully contributed to an enemy-wide physical combination.

### Weaker Contributions

An eligible weaker activation:

- Does not acquire ownership over the stronger retained stored values.
- Does not acquire a share of the existing combination's actual DMG attribution solely through refreshing.
- Receives proportional combination participation credit based on its submitted stored DMG.
- Can receive individually applicable contributor-specific benefits.

### Stronger or Equal Contributions

An eligible replacement:

- Updates the retained stored combination values.
- Updates future combination DMG attribution.
- Preserves previously earned participation credit.
- Preserves previous participating-party registrations for applicable restrictions.

The final participation formula remains a separate development task.

See [[Status Ownership]], [[Status Combinations]] and [[Participation and Loot]].

---

## 25. Aggro From Status DMG

Status-generated DMG contributes toward aggro through its applicable individual contributor attribution.

### General Rules

- Direct hits generate their ordinary aggro.
- Applying a status does not inherently generate additional aggro.
- Actual status-generated DMG generates its corresponding aggro.
- The same damage instance must not be counted twice.
- Shared pools do not inherently distribute aggro equally across party members.
- Previously generated aggro is not reassigned when stacks are replaced.

Companion contributions follow their corresponding ownership rules.

See [[Targeting and Aggro]] and [[Status Ownership]].

---

## 26. Stability Barrier Participation

Contributions toward weakening an enemy's Stability Barrier count toward participation.

### Eligible Contributions

- Applicable HP DMG.
- Actual Stability Barrier DMG.
- Barrier capacity consumed through prevented crowd control.
- Applicable combination participation.

### General Rules

- Participation can be earned without directly damaging enemy HP.
- Destroying the final remaining Barrier capacity does not inherently grant additional last-hit participation credit.
- Previously earned barrier contribution remains recorded if the barrier regenerates.
- Participation credit does not inherently equal actual HP DMG attribution.

The exact weighting and calculation of these contributions remain undecided.

See [[Participation and Loot]].

---

## 27. Recursive Status Applications

Status-generated DMG does not ordinarily perform additional Status Chance rolls.

### General Rules

- Ordinary status DMG cannot recursively generate ordinary status applications.
- Specialized mechanics may explicitly apply additional statuses.
- Scripted combination applications are distinct from ordinary Status Chance rolls.
- Scripted spreading effects are distinct from ordinary Status Chance rolls.
- Explicitly permitted combination chains remain possible.

See [[Status Application]] and [[Status Spreading]].

---

## 28. Status DMG & On-Hit Effects

Status-generated DMG does not ordinarily trigger effects requiring a direct attack hit.

Examples:

- Life Steal.
- Stability refunds.
- Equipment-triggered effects.
- Ordinary attack-hit effects.
- Other direct-hit resource recovery mechanics.

### Individual Exceptions

Individual statuses, combinations, weapons and abilities may explicitly permit specialized interactions.

These interactions must be established individually.

---

## 29. Contributor Absence

Existing status DMG persists independently of the contributor's current presence.

### General Rules

Contributor death, disconnection or departure does not inherently:

- Remove existing stored offensive values.
- Stop existing status DMG.
- Recalculate existing stored values.
- Reassign original DMG attribution.
- Remove previously earned participation credit.

Specialized effects requiring an active contributor may define individual exceptions.

See [[Status Ownership]].

---

## 30. Healing & Invulnerability

Ordinary healing does not inherently remove existing statuses.

### Established Slash Behavior

- Healing does not remove existing Slash stacks.
- Explicit cleansing can remove Slash stacks.
- Invulnerability prevents applicable DMG.
- Invulnerability does not suspend ordinary ticking or decay.

### General Development

Other statuses and combinations follow their respective established healing and invulnerability interactions.

See [[Status Cleansing]] and [[Status Resistance]].

---

## 31. Enemy Death & Transformation

### Enemy Death

Enemy death ordinarily ends active status effects on the defeated enemy.

Explicit death-triggered mechanics resolve according to their respective rules.

Status-generated DMG does not automatically transfer to another enemy.

### Spreading

Explicit spreading mechanics can transfer applicable stored offensive values and contributor attribution to receiving enemies.

Receiving enemies calculate their own applicable defensive properties.

### Enemy Transformation

An enemy transforming without dying retains its existing statuses and stored offensive values by default.

Subsequent DMG calculations reference its updated defensive properties.

Individual transformations may explicitly override this behavior.

See [[Status Spreading]].

---

## 32. Special Rules & Exceptions

Individual status and combination mechanics take priority over universal status DMG rules where explicitly established.

Potential exceptions include:

- Specialized DEF penetration.
- Stability Barrier penetration.
- Maximum HP-based DMG.
- Damage Type conversion.
- Damage Category conversion.
- Specialized critical behavior.
- Locked stored offensive values.
- Dynamic offensive progression.
- Restricted Vulnerability interactions.
- Specialized contributor attribution.
- Status-specific DMG caps.
- Alternative damage activation frequencies.

Exceptions must be documented within their respective individual notes.

Where applicable, relevant exceptions should also be communicated to players through status descriptions, tooltips or combat feedback.

See [[Status Visuals]].

---

## Remaining Development

### Stored Offensive Values

- Finalize individual status DMG coefficients.
- Review stored DMG behavior of guaranteed applications without originating offensive DMG.
- Review exact stored-value calculations within individual combinations.

### General DMG Calculation

- Finalize the general damage calculation formula.
- Finalize General Defense interactions.
- Finalize negative DEF calculations.
- Review damage rounding and minimum DMG.
- Review potential DEF reduction and Vulnerability limitations.

### Critical DMG

- Review remaining individual elemental critical interactions.
- Review critical behavior of generated combination DMG.
- Prevent double application of Critical DMG.
- Finalize relevant critical scaling during balancing.

### Stability Barriers

- Finalize Barrier mitigation and overflow behavior.
- Determine whether Stability Barriers possess independent DEF.
- Review individual combination Barrier interactions.
- Finalize Breach's additional Barrier DMG.

### Multiplayer

- Review individual combination DMG attribution.
- Revise participation and loot calculations.
- Determine weighting of Barrier and combination contributions.

### Balancing

- Evaluate indefinite retention of powerful stored values.
- Evaluate maximum HP-based DMG scaling.
- Evaluate additive Vulnerability scaling.
- Evaluate interactions involving multiple independent parties.
- Review potential DMG and tick-frequency modifiers.

See [[Status Balancing]] and [[Status Consolidation]].

---

## Related Notes

- [[Status]]
- [[Status Application]]
- [[Status Stacking]]
- [[Status Duration]]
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
- [[Stability Barrier System]]
- [[Targeting and Aggro]]
- [[Participation and Loot]]
- [[Attack Principles]]