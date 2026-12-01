# Status Spreading

## Overview

Status Spreading allows existing status contributions or combination-generated effects to propagate from one entity to another.

Spreading rewards positioning, enemy grouping and interactions between compatible status mechanics.

### Core Principles

- Spreading preserves original contributor attribution.
- Stored offensive values are transferred according to the originating mechanic.
- Receiving entities calculate their own applicable defensive properties.
- Guaranteed spread applications bypass Status Chance Resistance.
- Spreading respects Application Immunity.
- Spread statuses follow ordinary stacking and replacement rules unless explicitly established differently.
- Spread statuses can contribute toward subsequent status combinations.
- Individual mechanics determine spreading triggers, target selection and transferred effects.

See [[Status Application]], [[Status Damage]] and [[Status Ownership]].

---

## 1. Spreading Classifications

Status spreading can occur through different mechanics.

### Fundamental Status Spreading

Transfers ordinary fundamental status stacks to another entity.

### Combination-Generated Spreading

An active status combination generates status applications against additional entities.

### Inherited Combination Effects

Transfers specialized effects originating from a combination without necessarily activating the complete combination on the receiving entity.

### Recursive Spreading

Previously spread statuses or effects generate further spreading events.

### Individual Mechanics

Each spreading mechanic determines its applicable classification and behavior.

---

## 2. Spreading Triggers

Spreading requires an explicitly established triggering mechanic.

Potential triggers include:

- Enemy death.
- Successful attacks.
- Successful status applications.
- Status completion.
- Combination activation.
- Specialized combination progression.
- Individually established propagation events.

Ordinary status DMG does not automatically trigger spreading.

The existence of a status on an enemy does not inherently make that status capable of spreading.

---

## 3. Source & Receiving Entities

### Source Entity

The entity from which the status or effect originates.

### Receiving Entity

The entity receiving the propagated status or effect.

### General Rules

- The receiving entity resolves its own applicable status conditions.
- Source entity mitigation is not automatically transferred.
- Source entity status durations are not automatically transferred.
- Source entity crowd-control conditions are not automatically transferred.
- Source entity World Stabilization restrictions are not transferred.

Individual spreading mechanics determine which stored properties and effects are inherited.

---

## 4. Stored Offensive Values

Spread status contributions preserve their applicable original stored offensive values.

### Preserved Properties

Depending on the spreading mechanic:

- Stored offensive DMG.
- Intrinsic stack strength.
- Damage Category.
- Damage Type.
- Critical properties.
- Original contributor attribution.

### Spreading Modifiers

Individual spreading mechanics can modify transferred offensive values.

Examples include:

- Transferring a percentage of stored DMG.
- Distributing stored DMG across multiple spread stacks.
- Transferring only selected stored components.
- Reducing transferred strength during successive spreading events.

No universal spreading DMG multiplier exists.

See [[Status Damage]].

---

## 5. Receiving Entity Mitigation

Spread statuses reference the receiving entity's applicable defensive properties.

### Dynamically Calculated Properties

- Physical DEF.
- Magical DEF.
- Applicable Status DMG Resistance.
- Applicable DMG Vulnerability.
- Applicable immunity.
- Applicable Stability Barrier protection.

### General Rules

- Source entity mitigation does not reduce the original stored offensive values.
- Receiving entity mitigation is evaluated independently.
- Spreading from a highly resistant enemy does not inherently produce weaker stored contributions.
- Spreading to a highly resistant enemy can reduce the resulting actual DMG.

See [[Status Damage]] and [[Status Resistance]].

---

## 6. Spreading & Critical DMG

Transferred status contributions preserve applicable stored critical properties.

### General Rules

- Existing critical results remain associated with their respective contributions.
- Applicable stored Critical DMG multipliers remain preserved.
- Spreading does not inherently perform another Critical Chance roll.
- Stored Critical DMG must not be multiplied a second time solely because spreading occurs.

Newly generated independent DMG components follow their individually established critical mechanics.

See [[Critical Hits]] and [[Status Damage]].

---

## 7. Spreading & Status Chance

Individual spreading mechanics determine whether their applications are guaranteed or chance-based.

### Guaranteed Spread Applications

Explicitly guaranteed spread applications bypass:

- Ordinary Status Chance rolls.
- General Status Chance Resistance.
- Individual Status Chance Resistance.
- Base Status Chance modifiers.
- Final Status Chance modifiers.

### Chance-Based Spreading

Individual mechanics can possess their own propagation chance.

Propagation chance does not inherently reference the triggering player's ordinary Status Chance.

The corresponding spreading mechanic determines whether propagation and successful status application require separate calculations.

### Application Immunity

Guaranteed spreading does not bypass Application Immunity.

See [[Status Application]] and [[Status Resistance]].

---

## 8. Spreading Ownership

Spread statuses retain their originating ownership context.

### General Rules

- Party-owned contributions spread into the corresponding party-owned status pool.
- Solo-owned contributions spread into the corresponding solo-owned status pool.
- Spreading does not transfer ownership to the player triggering the propagation.
- Independent parties retain separate ordinary status pools.
- Multiple contributors within one party do not inherently multiply the number of spread stacks.

### Combination-Generated Spreading

Combination-generated applications reference their individually established originating ownership context.

See [[Status Ownership]].

---

## 9. Contributor Attribution

Spreading preserves original individual contributor attribution.

### General Rules

- The player triggering spreading does not automatically receive credit for all resulting DMG.
- Transferred contributions retain their original eligible contributors.
- Future actual DMG is attributed according to the transferred values and applicable individual mechanics.
- Previously earned DMG and participation credit remain unchanged.

### Shared Contributions

Spreading mechanics referencing multiple original contributors can preserve their proportional contributions.

The exact distribution of transferred values is determined individually.

See [[Status Damage]] and [[Participation and Loot]].

---

## 10. Spreading After Party Changes

Existing spread-capable statuses preserve their originating ownership context after contributors change parties.

### General Rules

- Leaving a party does not transfer existing contributions to the player's new party.
- Subsequent spreading remains associated with the originating status pool.
- Original individual contributor attribution remains preserved.
- Former members cannot maintain their previous party's pools through new ordinary applications.
- Status pools that cannot be maintained naturally expire.

Spreading does not independently establish a transfer of previously stored contributions between parties.

### Disbanded Parties

Existing statuses belonging to disbanded parties remain capable of spreading.

- Spread contributions retain their original ownership context.
- Original contributor attribution remains preserved.
- Disbanding does not prevent existing spreading mechanics from resolving.
- New ordinary player applications cannot maintain the disbanded party's status pools.
- Existing and subsequently spread statuses naturally expire according to their respective mechanics.

See [[Status Ownership]].

---

## 11. Spreading & Ordinary Status Stacking

Spread fundamental status stacks follow ordinary stacking rules.

### General Rules

- Spread stacks can fill available stack positions.
- Spread stacks can replace existing weaker stacks.
- Equally strong incoming stacks replace the oldest equally valued stacks.
- Weaker rejected applications can refresh eligible ordinary durations.
- Failed or immune applications do not refresh durations.
- Ordinary maximum stack counts remain applicable.

### Comparison

Transferred stored offensive values and intrinsic stack strength determine applicable replacement priority.

Receiving entity mitigation does not determine replacement priority.
### Application Timestamps

Spread fundamental status stacks receive new application timestamps upon successful application.

- Original stored offensive values remain preserved.
- Original contributor attribution remains preserved.
- Original application timestamps are not transferred.
- Newly spread stacks occupy their corresponding new chronological positions.
- Subsequent FIFO removal references the new application timestamps.

See [[Status Stacking]].

---

## 12. Spreading & Duration

Spread fundamental statuses receive their ordinary default duration unless explicitly established differently.

### General Rules

- The source status's remaining duration is not automatically inherited.
- Existing longer receiving durations are not shortened.
- Ordinary shared-duration rules remain applicable.
- Individual spreading mechanics can establish specialized transferred durations.

### Inherited Combination Effects

Inherited combination effects follow their own individually established durations.

They do not automatically inherit every duration mechanic of the original combination.

See [[Status Duration]].

---

## 13. Spreading & Status Completion

Spread fundamental statuses can contribute toward ordinary completion thresholds.

### General Rules

Spread applications can:

- Increase ordinary stack counts.
- Complete elemental status sets.
- Establish enhanced physical statuses.
- Trigger applicable sixth-stack effects.
- Fulfill eligible combination requirements.

Completion follows the receiving entity's corresponding status mechanics.

### Individual Exceptions

Specialized inherited effects do not automatically count as ordinary fundamental status applications.

See [[Status Application]].

---

## 14. Spreading & Combination Activation

Spread status applications can activate eligible combinations on receiving entities.

### General Rules

- The receiving entity must fulfill the applicable combination requirements.
- Required constituent statuses must belong to the same eligible ownership context.
- Combination ownership limits remain applicable.
- Combination participation restrictions remain applicable.
- World Stabilization remains applicable.
- Combination-specific immunity remains applicable.

### Automatic Activation

Spread applications participate in ordinary automatic combination eligibility checks.

Spreading does not grant special combination activation priority unless explicitly established.

See [[Status Combinations]].

---

## 15. Recursive Spreading

Previously spread statuses can generate further spreading events when their applicable mechanics permit it.

### General Rules

- Spread origin does not inherently prohibit subsequent spreading.
- Each subsequent spreading event must fulfill its applicable trigger conditions.
- Each receiving entity resolves its own applicable restrictions.
- Stored-value transfer follows the respective spreading mechanic.

### Individual Restrictions

Spreading mechanics may define:

- Maximum propagation targets.
- Maximum propagation distance.
- Maximum bounce counts.
- Restrictions against revisiting previous targets.
- DMG reductions during subsequent propagation.
- Conditions preventing particular inherited effects from spreading again.

### Recursive Stored-Value Calculation

Each spreading event references the currently retained stored offensive values of its source status.

- Previously applied spreading reductions remain reflected in the stored values.
- Recursive spreading does not recover original pre-spreading values.
- Applicable transfer modifiers are calculated independently for each spreading event.
- Individual mechanics may explicitly establish exceptions.

### Illustrative Example

Assuming a 50% stored DMG transfer multiplier:

| Generation | Total Stored DMG |
|---|---:|
| Original | 1,000 |
| First spread | 500 |
| Second spread | 250 |
| Third spread | 125 |
| Fourth spread | 62.5 |

The 50% multiplier is illustrative and does not establish a universal spreading coefficient.

No universal recursive spreading limit has currently been established.

---

## 16. Inherited Combination Effects

Inherited combination effects are specialized propagated effects originating from an active combination.

They are distinct from complete combination activations.

### General Rules

Receiving an inherited combination effect does not inherently:

- Consume ordinary constituent statuses.
- Establish a complete combination.
- Occupy a physical combination ownership limit.
- Register a new physical combination participant.
- Trigger World Stabilization.
- Prevent ordinary status accumulation.

### Individual Mechanics

The originating combination determines:

- Which effects are transferred.
- Which stored values are inherited.
- Applicable ownership and attribution.
- Applicable duration.
- Eligible progression.
- Replacement and refreshing behavior.
- Whether further spreading is permitted.

See [[Thermal Fracture]] and [[Corrosion]].

---

## 17. Inherited Effects & Direct Combination Activation

Receiving an inherited combination effect does not inherently prevent the corresponding complete combination from being activated later.

### General Rules

- Ordinary status accumulation remains governed by applicable restrictions.
- Direct combination activation requires its ordinary constituent statuses.
- Existing inherited effects do not automatically satisfy combination requirements.
- Direct activation can incorporate, replace or remove inherited effects according to the individual combination mechanics.

No universal inheritance formula exists for converting propagated effects into complete combinations.

See [[Status Combinations]].

---

## 18. Spreading & World Stabilization

World Stabilization restrictions are not transferred through spreading.

### Fundamental Status Spreading

Spread fundamental statuses can accumulate normally during World Stabilization unless an explicitly established individual restriction prevents them.

### Combination Activation

Spread applications cannot bypass applicable World Stabilization restrictions when attempting combination activation.

### Inherited Combination Effects

Receiving an inherited combination effect does not inherently trigger World Stabilization.

### Direct Activation

If spreading results in a complete physical combination activation, its subsequent stabilization follows the ordinary physical combination rules.

### Personal World Stabilization

Personal World Stabilization can prevent corresponding physical status applications when a restricted player joins an otherwise unrestricted party.

Interactions involving autonomous spreading and previously stored contributions remain subject to individual mechanic review.

See [[World Stabilization]].

---

## 19. Spreading & Cleansing

Cleansing and spreading remain separate mechanics.

### General Rules

- Cleansing a spread fundamental status follows ordinary cleansing rules.
- Cleansing an inherited combination effect follows its individual cleansing mechanics.
- Cleansing does not retroactively remove effects already propagated to other entities.
- Cleansing does not inherently trigger spreading.
- Cleansing does not inherently transfer removed status contributions elsewhere.

### Individual Exceptions

Specialized mechanics may explicitly establish cleansing-triggered spreading.

See [[Status Cleansing]].

---

## 20. Spreading & Participation

Spread status DMG contributes toward applicable combat participation.

### General Rules

- Actual HP DMG remains attributable to its eligible contributors.
- Actual Stability Barrier DMG remains attributable to its eligible contributors.
- Applicable Barrier capacity consumption through crowd control follows ordinary participation rules.
- The triggering player does not automatically acquire attribution over transferred contributions.
- Spreading does not inherently grant additional participation credit independently of its resulting effects.

### Combination Participation

If spreading results in an eligible physical combination activation, ordinary combination participation rules apply.

Inherited combination effects do not inherently register a new physical combination participation event.

See [[Participation and Loot]].

---

## 21. Spreading & Aggro

Actual DMG originating from spread statuses generates aggro according to ordinary combat rules.

### General Rules

- Aggro follows applicable original contributor attribution.
- Receiving a spread status does not inherently generate additional aggro solely because a stack was applied.
- Spread DMG does not generate duplicate aggro for both the original contributor and the propagation trigger.

Individual enemy behavior and targeting rules remain applicable.

See [[Targeting and Aggro]].

---

## 22. Individual Spreading Mechanics

### Poison

Poison possesses death-triggered spreading mechanics.

Its individual mechanics determine:

- Eligible death conditions.
- Number of receiving enemies.
- Target selection.
- Number of transferred Poison stacks.
- Transferred stored Poison DMG.
- Contributor attribution.

See [[Poison]].

### Conductive Wounds

Conductive Wounds possesses attack-triggered electrical propagation.

Its individual mechanics determine:

- Independent propagation chance.
- Initial target selection.
- Electrical bouncing.
- Previously visited target restrictions.
- Resulting Lightning applications.

See [[Conductive Wounds]].

### Thermal Fracture

Thermal Fracture can propagate specialized Burn and inherited DEF reduction effects.

Receiving these effects does not inherently activate complete Thermal Fracture.

See [[Thermal Fracture]].

### Corrosion

Corrosion can propagate specialized inherited DEF reduction effects.

Inherited Corrosion remains distinct from directly activated Corrosion.

See [[Corrosion]].

### Additional Mechanics

Additional statuses and combinations can introduce specialized spreading behavior.

Their individual notes remain authoritative.

---

## 23. Spreading Visibility

Players should be able to recognize propagated effects and their origins where relevant.

### Relevant Feedback

- Initial propagation trigger.
- Propagation direction.
- Receiving entities.
- Successful spread applications.
- Failed applications due to immunity.
- Recursive propagation.
- Inherited combination effects.

Visual feedback should communicate spreading behavior without unnecessarily cluttering combat.

See [[Status Visuals]].

---

## 24. Special Rules & Exceptions

Individual spreading mechanics take priority over universal rules where explicitly established.

Potential exceptions include:

- Specialized propagation triggers.
- Alternative ownership behavior.
- Restricted contributor eligibility.
- Independent propagation chance.
- Specialized target selection.
- Stored-value reduction.
- Restricted recursive spreading.
- Specialized duration inheritance.
- Unique combination interactions.
- Specialized resistance interactions.

Exceptions must be documented within their respective individual notes.

---

## Remaining Development

### Stored Values & Attribution

- Review proportional contribution distribution for individual spreading mechanics.
- Review spreading from combinations containing multiple stored-value components.
- Review spreading after exceptional ownership transitions.

### Propagation

- Review individual target selection rules.
- Review propagation eligibility.
- Review recursive spreading restrictions.
- Review simultaneous spreading events.
- Review deterministic application ordering.

### Individual Mechanics

- Review Poison death spreading.
- Review Conductive Wounds electrical propagation.
- Review Thermal Fracture inherited effects.
- Review Corrosion inherited effects.
- Review interactions between inherited and directly activated combinations.

### Balancing

- Evaluate spreading effectiveness against large enemy groups.
- Evaluate recursive spreading chains.
- Evaluate transferred stored-value scaling.
- Evaluate spreading-generated combination frequency.
- Evaluate multiplayer participation through spreading.

### Visual Representation

- Establish propagation visual effects.
- Establish inherited-effect indicators.
- Establish feedback for prevented spread applications.

See [[Status Consolidation]], [[Status Balancing]] and [[Status Visuals]].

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
- [[Status Cleansing]]
- [[World Stabilization]]
- [[Status Balancing]]
- [[Status Visuals]]
- [[Participation and Loot]]
- [[Targeting and Aggro]]

### Individual Spreading Mechanics

- [[Poison]]
- [[Conductive Wounds]]
- [[Thermal Fracture]]
- [[Corrosion]]