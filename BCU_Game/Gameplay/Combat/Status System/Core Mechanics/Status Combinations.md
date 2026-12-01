# Status Combinations

## Overview

Status combinations occur when compatible statuses fulfill their respective activation requirements.

Combinations introduce specialized combat mechanics beyond the ordinary effects of their constituent statuses.

### Core Principles

- Combination activation occurs automatically.
- Compatible statuses must fulfill their individual activation requirements.
- Parties must independently prepare their required statuses.
- Elemental combinations remain party-specific.
- Physical combinations are enemy-wide.
- Different combinations can coexist according to their respective ownership restrictions.
- Combination ownership, DMG attribution and participation are separate mechanics.
- Individual combination mechanics take priority over universal rules where explicitly established.

See [[Status]], [[Status Application]] and [[Status Ownership]].

---

## 1. Combination Families

Status combinations are divided into two primary families.

### Elemental Combinations

Elemental combinations originate from two compatible elemental statuses.

There are currently six elemental combinations.

### Physical Combinations

Physical combinations originate from one enhanced physical status and one compatible elemental status.

There are currently twelve physical combinations.

### Excluded Combinations

- Physical statuses cannot form combinations with other physical statuses.
- Otherworldly statuses are currently excluded from the ordinary combination system.
- Natural interactions between statuses do not inherently constitute status combinations.

---

## 2. Elemental Combination Overview

| First Element | Second Element | Combination |
|---|---|---|
| Fire | Ice | [[Cool Combustion]] |
| Fire | Lightning | [[Arc Combustion]] |
| Fire | Poison | [[Toxic Combustion]] |
| Ice | Lightning | [[Shattering Voltage]] |
| Ice | Poison | [[Venomous Stasis]] |
| Lightning | Poison | [[Synaptic Overload]] |

The exact activation requirements, consumption rules and resulting effects are determined individually.

---

## 3. Physical Combination Overview

| Physical Status | Fire | Ice | Lightning | Poison |
|---|---|---|---|---|
| Slash | [[Cauterization]] | [[Frozen Wounds]] | [[Conductive Wounds]] | [[Viral Wounds]] |
| Impact | [[Thermal Fracture]] | [[Shatter]] | [[Disruption]] | [[Corrosion]] |
| Puncture | [[Internal Combustion]] | [[Frost Penetration]] | [[Short Circuit]] | [[Toxic Infiltration]] |

Every fundamental physical status possesses one combination with each fundamental elemental status.

---

## 4. Physical Combination Requirements

Physical combinations require the corresponding enhanced physical status.

| Physical Status | Required Enhanced Status |
|---|---|
| [[Slash]] | Laceration |
| [[Impact]] | Fracture |
| [[Puncture]] | Breach |

### General Rules

- Ordinary physical status stacks cannot independently fulfill physical combination requirements.
- Eligibility begins once the corresponding enhanced physical state has been reached.
- Additional Fracture progression is not universally required.
- The compatible elemental status must fulfill the combination's individual activation requirements.
- Both requirements must originate from the same eligible ownership context.

Individual combinations may establish additional activation conditions.

---

## 5. Elemental Combination Requirements

Elemental combinations require compatible elemental status progression according to their individual mechanics.

### General Rules

- Both elemental components must belong to the same eligible ownership context.
- One party cannot use another party's elemental progression to activate a combination.
- Individual combinations determine which completed sets, sixth-stack payoffs or active elemental effects are required.
- The order in which the constituent statuses reach their requirements may influence activation or effect resolution.

Elemental combinations do not universally consume or preserve their constituent elemental effects in the same manner.

See the respective individual combination notes.

---

## 6. Automatic Combination Activation

Combination activation occurs automatically when all applicable requirements are fulfilled.

### General Rules

- Players do not manually select eligible combinations.
- Players do not manually prevent eligible combinations from activating.
- Players influence combination activation through their attacks, abilities and status application choices.
- Combination priority determines which eligible combination activates when multiple combinations compete for the same constituent statuses.

### Design Philosophy

Players should be able to influence combination outcomes through combat decisions and party coordination rather than requiring a separate combination activation interface.

### Solo & Party Activation

All eighteen ordinary status combinations can be activated by solo players and parties.

- Solo players must independently fulfill the applicable activation requirements.
- Party members can collectively fulfill activation requirements through shared status pools.
- A single party member can supply both required constituent statuses.
- Combination activation does not require a minimum number of distinct contributors.
- Group play facilitates combination preparation without making combinations exclusive to multiplayer.

Individual combination requirements continue to apply.

Manual combination selection is not currently planned.

---

## 7. Combination Activation Checks

Combination eligibility is evaluated when relevant changes occur.

These include:

- Successful status applications.
- Enhanced physical status completion.
- Elemental status completion.
- Explicitly generated status applications.
- Status spreading.
- Expiration of applicable World Stabilization.
- Expiration of an active combination that previously prevented another activation.
- Other individually established events.

### Multiple Statuses From One Hit

When one hit applies multiple different statuses:

- All successful status applications belonging to that hit are processed before combination eligibility is evaluated.
- Combination activation must not depend solely on arbitrary internal Damage Type processing order.
- Applicable completion thresholds are resolved according to their individual mechanics.

See [[Status Application]].

---

## 8. Combination Activation Conditions

Before activating a combination, the system evaluates its applicable requirements.

These include:

- Compatible constituent statuses.
- Required status completion or enhanced states.
- Corresponding status ownership.
- Applicable physical combination ownership limits.
- Combination participation restrictions.
- World Stabilization.
- Explicit combination immunity.
- Individual combination restrictions.

A combination cannot activate unless all applicable requirements are fulfilled.

### Failed Activation

If an eligible combination cannot activate because of a restriction:

- Its constituent statuses are not consumed solely because activation was prevented.
- Existing status effects remain governed by their ordinary mechanics.
- Other eligible combinations can be evaluated.

Individual mechanics may explicitly define alternative behavior.

---

## 9. Combination Priority

Combination priority determines which combination activates when multiple eligible combinations compete for the same constituent statuses.

### Competing Physical Statuses

If multiple enhanced physical statuses compete for the same completed elemental set, priority is determined by:

1. Oldest enhanced physical status completion timestamp.
2. Highest applicable stored DMG.
3. Predetermined internal status order.

The enhanced physical status that reached its required state first receives priority.

### Competing Elemental Statuses

If multiple completed elemental sets compete for the same enhanced physical status, priority is determined by:

1. Oldest completed elemental set timestamp.
2. Highest applicable stored DMG.
3. Predetermined internal status order.

### Exact Ties

If both timestamps and applicable stored DMG values are identical, a predetermined internal status order resolves the remaining tie.

The exact internal order remains an implementation detail.

### Restricted Combinations

If the highest-priority combination cannot activate, the system evaluates the next eligible combination.

A restricted combination does not inherently prevent other eligible combinations from activating.

---

## 10. Simultaneous Combination Activation

Multiple combinations can potentially become eligible during the same damage instance or simulation tick.

### General Rules

- Each combination must independently fulfill its applicable requirements.
- Constituent statuses cannot be consumed multiple times unless an individual mechanic explicitly permits their reuse.
- Combination eligibility must be updated after each successful activation.
- Subsequent eligible combinations reference the updated status pools.
- Combination activation follows deterministic processing rather than random priority.

### Individual Activation Priority

Specific elemental combinations may define specialized resolution rules when both constituent statuses complete simultaneously.

These individual rules take priority over the general framework.

---

## 11. Combination Consumption

Each combination individually determines what happens to its constituent statuses during activation.

### Possible Behaviors

- Complete consumption.
- Partial consumption.
- Preservation of existing stacks.
- Preservation of enhanced status effects.
- Preservation of completed elemental sets.
- Conversion of stored values.
- Suspension of ordinary progression.
- Suspension of ordinary decay.
- Replacement with specialized combination progression.

### Ownership Restriction

Only the activating party's applicable constituent statuses can be consumed or modified through its combination activation.

Independent parties retain their own ordinary status pools.

### Individual Preservation

Some combinations intentionally preserve particular effects of their constituent statuses.

These preserved effects remain governed by their individual combination mechanics.

### Remembered Constituent Stacks

Physical combinations must retain sufficient individual constituent stack records to resolve potential cleansing.

This requirement remains applicable when constituent effects are converted into specialized combination effects or immediate burst DMG.

See [[Status Cleansing]].

---

## 12. Combination Damage Classification

Combination DMG retains the applicable Damage Categories of its contributing components unless explicitly converted.

### General Rules

- Physical components remain physical.
- Magical components remain magical.
- No additional ordinary Damage Category roll occurs solely because a combination activates.
- Converted Damage Types reference their resulting applicable DMG Resistance.
- Newly generated DMG must define its applicable Damage Category and Damage Type.
- Applicable critical properties must not be applied twice.

### Stored Offensive Values

Combination calculations can reference applicable stored values from their constituent statuses.

Actual combination DMG dynamically references the receiving enemy's applicable defensive properties.

See [[Status Damage]].

---

## 13. Elemental Combination Ownership

Elemental combinations remain party-specific.

### General Rules

- Independent parties can maintain separate instances of the same elemental combination.
- Each instance retains its applicable stored values.
- Each instance retains its applicable duration.
- Each instance retains its individual contributor attribution.
- Each instance maintains its own specialized progression.
- One party does not ordinarily refresh another party's elemental combination.

### Concurrent Effects

Independent elemental combination instances may generate their corresponding DMG separately.

Enemy-wide debuffs and crowd-control effects continue to follow their applicable universal aggregation rules.

See [[Status Ownership]], [[Status Damage]] and [[Status Resistance]].

---

## 14. Physical Combination Ownership

Physical combinations are enemy-wide effects.

Only one active instance of each individual physical combination can exist against the same enemy.

### Identical Physical Combinations

Independent parties cannot maintain separate simultaneous instances of the same physical combination.

Instead, eligible parties can contribute to the existing enemy-wide instance.

### Different Physical Combinations

Different physical combinations originating from the same physical status can coexist when activated by different eligible parties.

### Example

| Party | Active Slash Combination |
|---|---|
| Party A | [[Frozen Wounds]] |
| Party B | [[Conductive Wounds]] |
| Party C | [[Viral Wounds]] |
| Party D | [[Cauterization]] |

All four Slash combinations can coexist against the same enemy.

### Design Philosophy

Enemy-wide physical combinations encourage cooperation between independent parties against powerful enemies without allowing unlimited duplication of identical combination effects.

---

## 15. Physical Combination Ownership Limits

A party can ordinarily own only one active physical combination per originating physical status against the same enemy.

### Independent Limits

The ownership limit is evaluated separately for:

- Slash combinations.
- Impact combinations.
- Puncture combinations.

A party can therefore ordinarily own:

- One active Slash combination.
- One active Impact combination.
- One active Puncture combination.

### Elemental Combinations

Elemental combinations do not occupy these physical combination ownership limits.

A party can maintain eligible elemental and physical combinations simultaneously.

### Exceptional Ownership Transitions

If party ownership changes result in multiple owned combinations originating from the same physical status:

- Existing combinations remain active.
- Existing combinations are not forcibly removed.
- The party cannot acquire another corresponding physical combination while its ownership limit is reached or exceeded.

### Participation Without Ownership

Physical combination ownership limits restrict the acquisition of additional combination instances rather than participation itself.

A party already owning a physical combination can contribute to another active combination originating from the same physical status, provided:

- Its incoming contribution is weaker than the currently retained combination.
- The contribution does not transfer combination ownership.
- Applicable participation restrictions are fulfilled.
- Applicable World Stabilization restrictions are fulfilled.
- Individual combination requirements are fulfilled.

A stronger or equally strong contribution that would transfer ownership remains restricted by the ordinary ownership limit.

See [[Status Ownership]].

---

## 16. Physical Combination Records

Enemy-wide physical combinations maintain three distinct records.

### Ownership

Determines which party owns the currently retained combination instance.

### DMG Attribution

Determines which contributors receive credit for actual generated combination DMG.

### Participation

Determines which parties have successfully contributed to the active combination.

### Important Distinction

A party can participate in a combination without owning it or receiving attribution for its retained actual DMG.

See [[Status Ownership]] and [[Participation and Loot]].

---

## 17. Initial Physical Combination Activation

When no corresponding physical combination is currently active, an eligible activation establishes a new enemy-wide instance.

The activation determines:

- Initial owning party.
- Initial stored combination values.
- Initial contributor attribution.
- Initial duration.
- Initial progression.
- Initial participation records.
- Applicable personal buffs and other contributor-specific benefits.

The activating party is registered as a participant.

Its applicable physical combination ownership limit becomes occupied.

---

## 18. Cross-Party Combination Contributions

An independent eligible party can contribute to an existing enemy-wide physical combination by fulfilling its activation requirements.

### Requirements

The contributing party must:

- Independently prepare the required constituent statuses.
- Fulfill applicable ownership restrictions.
- Fulfill combination participation restrictions.
- Fulfill World Stabilization restrictions.
- Fulfill the combination's individual activation requirements.

### Resolution

The incoming combination values are compared against the currently retained combination values.

The incoming contribution may:

- Refresh the existing combination.
- Replace the existing combination.
- Grant applicable participation credit.
- Grant applicable contributor-specific benefits.

A successful contribution does not create an additional independent instance.

---

## 19. Weaker Combination Contributions

When an eligible incoming contribution is weaker than the currently retained physical combination:

- The incoming party's required constituent statuses are consumed or preserved according to the individual combination mechanics.
- The existing stored combination values remain unchanged.
- The existing owning party remains unchanged.
- Existing actual DMG attribution remains unchanged.
- Existing diminishing returns progression remains unchanged.
- Eligible duration refreshing occurs.
- The incoming party is registered as a participant.
- The incoming party receives applicable proportional participation credit.
- Eligible personal buffs can activate.

### Further Combination Opportunities

A party that contributes without acquiring ownership remains eligible to activate a different combination originating from the same physical status, provided its remaining requirements and restrictions permit it.

It cannot contribute to the same active physical combination again.
### Constituent Status Consumption

Weaker successful cross-party contributions follow the same constituent status consumption and preservation rules as ordinary successful activation.

- Consumed constituent statuses remain consumed.
- Preserved constituent statuses remain preserved.
- Weaker contributions do not inherently introduce alternative consumption rules.

This behavior is accepted for now and remains subject to individual combination balancing.

See [[Status Ownership]].

---

## 20. Stronger & Equal Combination Contributions

When an eligible incoming contribution is stronger than or equal to the currently retained physical combination, replacement occurs unless individually prohibited.

### Replacement Effects

- Ownership transfers to the incoming party.
- Retained stored combination values are replaced.
- Future DMG attribution follows the incoming stored values.
- Applicable contributor eligibility is updated.
- Applicable duration-extension diminishing returns progression resets.
- Other specialized progression follows the individual combination's inheritance rules.
- The longer remaining duration is retained.
- Existing participating-party registrations remain preserved.
- Previously earned actual DMG attribution remains preserved.
- Previously earned participation credit remains preserved.

### Previous Owning Party

The previous owning party becomes eligible to acquire a different combination originating from the same physical status, provided its other requirements permit it.

The previous owning party remains registered as a participant of the replaced combination.

It cannot contribute to that same active combination again.

### Specialized Combination Progression

Replacement does not universally determine what happens to previously accumulated specialized combination progression.

Each combination individually determines whether its existing progression is:

- Reset.
- Preserved.
- Partially inherited.
- Recalculated.
- Transferred through another explicitly defined mechanic.

Specialized progression is distinct from duration-extension diminishing returns progression.

Applicable duration-extension diminishing returns counters continue to reset upon successful replacement unless explicitly established differently.

See [[Status Stacking]] and [[Status Duration]].

---

## 21. Combination Strength Comparison

Combination replacement follows strongest-value retention by default.

| Incoming Contribution | Result |
|---|---|
| Stronger | Replaces retained combination values |
| Equal | Replaces retained combination values |
| Weaker | Preserves retained combination values |

### Comparison Properties

Applicable comparison properties may include:

- Intrinsic effect strength.
- Total stored offensive DMG.
- Stored Critical DMG.
- Individually defined combination strength values.

### Excluded Properties

Dynamic target-side defensive modifiers do not ordinarily determine replacement priority.

Examples:

- Current DEF.
- Current DMG Vulnerability.
- Current DMG Resistance.
- Current Stability Barrier capacity.

### Individual Exceptions

The exact combination strength metric is determined individually where multiple stored values or specialized progression mechanics exist.

See [[Status Stacking]] and [[Status Damage]].

---

## 22. Combination Duration Refreshing

Duration refreshing is separate from stored-value replacement.

### General Formula

**Resulting Duration = max(Current Remaining Duration, Incoming Default Duration)**

This formula applies where combination refreshing or replacement is permitted.

### Weaker Contributions

- Existing stored values remain unchanged.
- Existing diminishing returns progression remains unchanged.
- Remaining duration increases only when the incoming default duration exceeds it.

### Stronger or Equal Contributions

- Retained stored values are replaced.
- Applicable diminishing returns progression resets.
- The longer remaining duration is preserved.

### Fixed-Duration Physical Combinations

Eligible independent party contributions can refresh otherwise fixed-duration physical combinations for now.

This cross-party exception remains subject to balancing.

See [[Status Duration]].

---

## 23. Combination Duration Extensions

Individual combinations can possess specialized duration-extension mechanics.

### General Rules

- No mandatory universal extension formula exists.
- Each combination determines its qualifying extension events.
- Each combination determines its extension values.
- Extension opportunities may be limited or unlimited.
- Extension mechanics may use diminishing returns.
- Independent extension mechanics maintain independent progression counters where applicable.

### Progression Reset

Applicable diminishing returns progression resets when:

- The corresponding combination ends.
- The corresponding combination is successfully replaced.

Ordinary refreshing and weaker cross-party contributions do not reset existing progression.

See [[Status Duration]].

---

## 24. Combination Participation Restrictions

Each participating party can contribute to the same active enemy-wide physical combination only once.

### Registered Participants

The following parties remain registered:

- The initial activating party.
- Parties submitting weaker contributions.
- Parties submitting equally strong contributions.
- Parties submitting stronger contributions.
- Former owning parties.

Replacing the retained combination does not remove existing participation records.

### Party-Wide Application

The restriction applies to the entire participating party, including members who did not personally contribute.

New members joining a participating party inherit its applicable restrictions.

Players leaving a participating party retain their applicable participation restrictions.

### Expiration

A participating party cannot ordinarily activate the same combination again until:

1. The corresponding active combination has ended.
2. Its applicable World Stabilization restriction has expired.

See [[Status Ownership]] and [[World Stabilization]].

---

## 25. Combination Participation Credit

Successful physical combination contributions grant applicable participation credit independently of actual generated DMG.

### Contribution Strength

Participation credit is proportional to the applicable submitted stored DMG.

A weaker contribution can therefore grant participation credit without acquiring ownership or actual DMG attribution over the retained combination.

### Replacement

When a stronger or equally strong contribution replaces the existing combination:

- Previous actual DMG attribution remains recorded.
- Previous participation credit remains recorded.
- Future actual DMG attribution follows the incoming stored values.
- Previous participants retain their previously earned credit.

### Remaining Development

The exact weighting of submitted combination DMG within the participation and loot formula remains undecided.

See [[Participation and Loot]].

---

## 26. Contributor-Specific Benefits

Enemy-wide combination effects do not automatically grant personal benefits to every attacking player.

### General Rules

- Individual combinations determine their eligible beneficiaries.
- Personal buffs require the applicable contribution conditions.
- Uninvolved party members do not automatically qualify.
- Newly joined members do not automatically qualify for existing contributor-specific buffs.
- Weaker successful combination contributions can grant eligible personal benefits.

### Enemy-Wide Effects

Applicable enemy-side debuffs can benefit players outside the originating party despite personal benefits remaining contributor-specific.

See [[Status Ownership]].

---

## 27. Combination Resistance & Immunity

Ordinary combination activation does not require an additional Status Chance roll.

### General Rules

- Constituent status applications have already resolved their applicable Status Chance Resistance.
- Combination activation follows its established requirements.
- Applicable DMG Resistance remains relevant to actual combination DMG.
- Applicable Effect Immunity remains relevant to individual combination effects.
- Applicable crowd-control resistance remains relevant to resulting crowd-control effects.

### Combination-Specific Immunity

Combination-specific immunity is technically supported but is not currently intended as a regular mechanic.

If explicit combination immunity prevents activation, its required constituent statuses remain unconsumed.

### Immunity Inheritance

Each combination determines how it inherits or modifies the resistance and immunity interactions of its constituent statuses.

See [[Status Resistance]].

---

## 28. Combination Effects Across Parties

Enemy-wide combination effects can benefit independent parties.

### Vulnerability & DEF Reduction

Applicable combination-generated DMG Vulnerability and DEF reduction affect the enemy universally.

- Identical sources follow strongest-value aggregation.
- Different compatible sources stack additively.
- Physical and magical effects are evaluated independently.

### Status-Specific Amplification

Combination-generated amplification of a specific status or Damage Type can benefit independent parties unless explicitly restricted.

### Crowd Control

Combination-generated crowd control affects the enemy universally and follows the corresponding crowd-control mechanics.

### Personal Benefits

Personal buffs and contributor-specific effects remain restricted to their individually eligible beneficiaries.

See [[Status Damage]], [[Status Resistance]] and [[Status Ownership]].

---

## 29. Combination Effects on Triggering Hits

Newly activated combination debuffs can affect the direct hit responsible for triggering the combination.

### General Rules

- Successful status applications are resolved before calculating the triggering hit's final DMG.
- Eligible combination activation occurs during status resolution.
- Newly generated DEF reduction can affect the triggering hit.
- Newly generated DMG Vulnerability can affect the triggering hit.
- Stored offensive values remain independent of target-side modifiers.

### Individual Resolution

Instantaneous combination DMG and specialized threshold-triggered effects may require individually established processing sequences.

See [[Status Application]] and [[Status Damage]].

---

## 30. Combination Chains

Individual combinations may explicitly generate additional status applications.

These applications can contribute toward:

- Ordinary stack progression.
- Enhanced physical states.
- Elemental completion thresholds.
- Additional eligible combinations.

### General Restrictions

- Ordinary combination DMG does not automatically perform additional Status Chance rolls.
- Recursive status applications require explicitly established mechanics.
- Every subsequent combination must independently fulfill its activation requirements.
- Combination chains cannot inherently bypass ownership, participation or World Stabilization restrictions.

See [[Status Application]] and [[Status Spreading]].

---

## 31. Guaranteed Combination Activation

Specialized mechanics may explicitly guarantee combination activation.

Guaranteed activation does not inherently bypass:

- Combination participation restrictions.
- Physical combination ownership restrictions.
- World Stabilization.
- Explicit combination immunity.
- Individual combination restrictions.

The originating mechanic must define which ordinary constituent status requirements are bypassed or replaced.

Guaranteed combination activation is not currently established as a universal player mechanic.

---

## 32. Preparing Additional Combinations

Ordinary status buildup can continue while another combination is active, unless the corresponding individual combination explicitly prevents it.

### General Rules

- Parties can prepare additional eligible constituent statuses.
- Existing combination ownership limits continue to apply.
- Existing participation restrictions continue to apply.
- World Stabilization continues to restrict applicable activation.
- Prepared statuses retain their ordinary effects where applicable.

### Automatic Reevaluation

When an existing restriction ends, the system reevaluates combination eligibility.

A new status application is not required if all activation requirements are already fulfilled.

See [[World Stabilization]].

---

## 33. Combination Expiration

When a combination naturally expires:

- Its active effects end according to its individual mechanics.
- Applicable stored combination values are removed.
- Its occupied ownership limit becomes available.
- Applicable expiration-triggered effects resolve.
- Eligible prepared combinations are reevaluated.

### Physical Combination Expiration

Natural expiration of a physical combination triggers its applicable World Stabilization restriction for all registered participating parties.

Every registered participating party receives the corresponding stabilization duration.

### Elemental Combination Expiration

Elemental combinations do not ordinarily trigger physical World Stabilization restrictions.

### Multi-Phase Combinations

Individual physical combinations determine when World Stabilization begins relative to their active and lingering phases.

World Stabilization does not necessarily begin only when the complete combination lifecycle ends.

See [[Status Duration]] and [[World Stabilization]].

---

## 34. Combination Cleansing

Active combinations can be removed through applicable cleansing mechanics unless explicitly protected.

### General Rules

- Cleansing ends the corresponding active combination.
- Previously earned actual DMG attribution remains preserved.
- Previously earned participation credit remains preserved.
- Combination ownership limits become available when the combination is removed.

### World Stabilization

Cleansing a combination does not trigger a new World Stabilization duration.

Existing World Stabilization durations cannot be cleansed.

### Lore

A cleansed combination has been removed before the world reaches the point where natural stabilization becomes necessary.

### Physical Combination Constituent Restoration

Cleansing a physical combination reduces both constituent statuses to three ordinary stacks.

- Remembered constituent stacks are initially reduced through FIFO.
- Surviving stacks are compared against independently accumulated stacks through strongest-value retention.
- Exactly three ordinary stacks of each constituent status remain.
- Both resulting pools receive their respective ordinary default durations.
- Only the current owning context receives the restored statuses, provisionally.
- Complete entity cleansing removes the restored statuses.

The complete cleansing event resolves before combination eligibility is reevaluated.

See [[Status Cleansing]] and [[World Stabilization]].

---

## 35. Combination Ownership During Party Changes

Existing combination effects persist through applicable party membership changes.

### Leaving a Party

- Previously contributed values remain attributed to their original contributors.
- Leaving does not restore previously consumed combination participation opportunities.
- Applicable future World Stabilization restrictions remain relevant.

### Party Disbanding

Existing enemy-wide physical combinations remain active until expiration, removal or eligible replacement.

### Merging Ownership Contexts

If separate active elemental combinations of the same type become part of a merged ownership context:

- The stronger combination survives intact.
- Equally strong combinations prioritize the newer instance.
- Original stored values remain preserved.
- The retained remaining duration remains unchanged.
- Merging does not reactivate or refresh the combination.

Exceptional physical combination ownership transitions follow the rules documented in [[Status Ownership]].

---

## 36. Natural Status Synergies

Natural interactions between ordinary statuses do not inherently constitute actual status combinations.

### Examples

- Impact reduces DEF, improving applicable direct DMG.
- Puncture increases applicable incoming DMG.
- Puncture can amplify Slash DoT.
- Attack Speed buffs can increase the frequency of successful Poison-applying hits.
- Independent status effects can collectively pressure a Stability Barrier.

### Distinction

Natural synergies do not inherently require:

- Completed elemental sets.
- Enhanced physical statuses.
- Combination activation.
- Combination participation registration.
- World Stabilization.

These interactions remain important components of ordinary combat.

---

## 37. Individual Combination Mechanics

Individual combination notes remain authoritative for their unique mechanics.

These include:

- Activation requirements.
- Constituent status consumption.
- Constituent status preservation.
- Stored-value calculations.
- Damage formulas.
- Critical interactions.
- Damage Type conversion.
- Duration.
- Duration extensions.
- Additional progression.
- Maximum stack counts.
- Replacement restrictions.
- Crowd-control effects.
- Personal buffs.
- Stability Barrier interactions.
- Resistance inheritance.
- Spreading.
- Expiration effects.
- Death-triggered effects.
- World Stabilization duration.
- Special exceptions.

Universal rules establish default behavior rather than mandatory limitations on individual combination design.

---

## 38. Combination Visibility

Players should be able to recognize active combinations and relevant restrictions.

### Relevant Information

- Active combination type.
- Remaining duration where appropriate.
- Applicable combination progression.
- Enemy-wide or party-specific ownership.
- Relevant contributor-specific benefits.
- Participation restrictions.
- Applicable World Stabilization restrictions.
- Special interactions and exceptions.

### Presentation

Combination feedback should communicate relevant mechanics without unnecessarily cluttering the combat interface.

Exact visual representation remains under development.

See [[Status Visuals]].

---

## 39. Special Rules & Exceptions

Individual combination mechanics take priority over universal combination rules when explicitly established.

Potential exceptions include:

- Specialized activation priority.
- Alternative status consumption.
- Preservation of constituent effects.
- Prohibited replacement.
- Locked stored values.
- Specialized duration refreshing.
- Specialized participation rules.
- Alternative progression mechanics.
- Restricted DMG amplification.
- Resistance inheritance.
- Stability Barrier penetration.
- Execution mechanics.
- Specialized expiration behavior.

Exceptions must be documented within their respective individual combination notes.

Where applicable, relevant exceptions should also be communicated to players through status descriptions, tooltips or combat feedback.

---

## Remaining Development

### Activation

- Review individual combination activation requirements.
- Reconcile simultaneous elemental completion rules.
- Establish deterministic internal status order.
- Review combination eligibility following exceptional ownership transitions.

### Replacement

- Establish the applicable strength comparison metric for each combination.
- Review older strict-strength replacement requirements.
- Reconcile existing prohibited reactivation rules with cross-party participation.
- Review combinations that preserve multiple independent stored values.
- Review specialized progression inheritance individually for all applicable combinations.
- Evaluate constituent status preservation during weaker cross-party contributions.

### Duration

- Review all existing combination duration restrictions.
- Review individual duration-extension formulas.
- Evaluate cross-party refreshing of fixed-duration combinations.
- Evaluate duration inheritance during replacement.

### Ownership & Attribution

- Review individual combination DMG attribution.
- Review contributor-specific benefit eligibility.
- Revise combination participation weighting.
- Review elemental combination ownership consistency.

### Individual Combination Mechanics

- Review all eighteen individual combination notes.
- Preserve established unique mechanics.
- Remove superseded universal rules after confirming information preservation.
- Resolve actual contradictions between individual and universal mechanics.

### Balancing

- Evaluate coexistence of multiple different physical combinations.
- Evaluate additive combination Vulnerability.
- Evaluate cross-party participation incentives.
- Evaluate maximum HP-based DMG combinations.
- Evaluate specialized Stability Barrier interactions.

See [[Status Consolidation]] and [[Status Balancing]].

---

## Related Notes

- [[Status]]
- [[Status Application]]
- [[Status Stacking]]
- [[Status Duration]]
- [[Status Damage]]
- [[Status Ownership]]
- [[Status Resistance]]
- [[Status Cleansing]]
- [[Status Spreading]]
- [[World Stabilization]]
- [[Status Balancing]]
- [[Status Visuals]]
- [[Participation and Loot]]
- [[Stability Barrier System]]

### Elemental Combinations

- [[Cool Combustion]]
- [[Arc Combustion]]
- [[Toxic Combustion]]
- [[Shattering Voltage]]
- [[Venomous Stasis]]
- [[Synaptic Overload]]

### Slash Combinations

- [[Cauterization]]
- [[Frozen Wounds]]
- [[Conductive Wounds]]
- [[Viral Wounds]]

### Impact Combinations

- [[Thermal Fracture]]
- [[Shatter]]
- [[Disruption]]
- [[Corrosion]]

### Puncture Combinations

- [[Internal Combustion]]
- [[Frost Penetration]]
- [[Short Circuit]]
- [[Toxic Infiltration]]