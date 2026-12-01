# Impact & Fracture

**Identity:** Progressive destruction of defensive integrity  
**Status Family:** Physical  
**Damage Type:** Impact  
**Damage Categories:** Physical and Magical  
**Maximum Ordinary Stacks:** 6  
**Base Stack Duration:** Undetermined  
**Enhanced Status:** Fracture  
**Maximum Enhanced Stacks:** 6

---

## Overview

Impact compromises the defensive integrity of an affected entity by reducing its corresponding DEF.

Reaching six Impact stacks transforms the status into Fracture, introducing percentage-based DEF reduction and additional enhanced progression.

Unlike Puncture, Impact directly modifies defensive properties rather than increasing incoming DMG through Vulnerability.

---

## 1. Impact Core Mechanics

- Impact reduces the corresponding DEF of the affected entity.
- Impact exists in two Damage Categories:
    - Physical Impact.
    - Magical Impact.
- Physical Impact reduces physical DEF.
- Magical Impact reduces magical DEF.
- Both Damage Categories belong to the same status.
- Physical and magical stacks share a maximum of six ordinary stacks within their ownership context.
- Individual stacks possess exactly one Damage Category.
- Hybrid stacks do not exist.
- Impact can be applied to entities possessing zero or negative DEF.

See [[Status Application]] and [[Status Stacking]].

---

## 2. Status Application

Impact follows the universal status application mechanics.

### Application Sources

Impact can originate from:

- Ordinary attacks.
- Abilities.
- Explicitly guaranteed applications.
- Weapon-specific mechanics.
- Individually established secondary status effects.

### Application Properties

- Physical and magical Impact share the corresponding Impact Chance.
- Individual Damage Categories are determined through the universal application rules.
- Multiple Impact stacks can be applied through a single attack.
- Each successful application receives its own calculated flat DEF reduction.

Impact applications remain subject to applicable resistance, immunity and personal World Stabilization restrictions.

See [[Status Application]] and [[Status Resistance]].

---

## 3. Individual Stack Strength

Each Impact stack reduces the corresponding DEF by an individually calculated flat amount.

### Calculation Properties

The flat DEF reduction depends on:

- Originating offensive DMG before target-side mitigation.
- Corresponding original DEF of the affected entity.
- The applicable individual Impact scaling formula.

The referenced original DEF is unaffected by existing DEF reductions.

### Scaling Principles

- Higher originating offensive DMG produces stronger flat DEF reduction.
- Higher original DEF produces weaker flat DEF reduction when originating offensive DMG is identical.
- Critical hits do not increase Impact stack strength.
- Physical Impact references original physical DEF.
- Magical Impact references original magical DEF.
- Flat DEF reduction can reduce effective DEF below zero.

The exact flat DEF reduction formula remains undecided.

### Stored Strength

The calculated flat DEF reduction is retained as the individual stack's stored intrinsic status strength.

Subsequent applications do not inherently recalculate previously retained flat DEF reduction values.

See [[Status Damage]] and [[Status Balancing]].

---

## 4. Stored Stack Properties

Each Impact stack remembers its applicable:

- Original contributor.
- Ownership context.
- Damage Category.
- Originating offensive DMG.
- Calculated flat DEF reduction.
- Application timestamp.
- Enhanced or unenhanced classification.
- Applicable additional percentage-based DEF reduction.
- Additional explicitly established source properties.

Original contributor attribution remains preserved through applicable ownership changes.

See [[Status Stacking]] and [[Status Ownership]].

---

## 5. Critical Strike Interaction

Critical strikes do not increase Impact's calculated flat DEF reduction.

### General Rules

- Impact uses the applicable non-critical originating offensive DMG for its flat DEF reduction calculation.
- The triggering attack's critical multiplier does not increase the resulting DEF reduction.
- Impact does not independently roll for critical DEF reduction.
- Fracture's percentage-based DEF reduction is unaffected by critical strikes.

This distinguishes Impact from damage-generating statuses such as Slash.

See [[Critical Hits]] and [[Status Damage]].

---

## 6. Ordinary Impact Progression

| Ordinary Stacks | Status | Effect |
|---|---|---|
| 0 | None | No Impact DEF reduction |
| 1–5 | Impact | Accumulated flat DEF reduction |
| 6 | Fracture (0) | Accumulated flat DEF reduction and initial percentage-based reduction |

The sixth Impact stack calculates its flat DEF reduction normally before transformation.

Reaching six Impact stacks immediately transforms the status into Fracture (0).

There is no separate active six-stack ordinary Impact state.

---

## 7. Fracture

Fracture is the enhanced form of Impact.

### Initial State

Fracture begins at zero enhanced stacks.

Upon transformation, Fracture immediately grants:

- 10% physical DEF reduction.
- 10% magical DEF reduction.

### Remembered Impact Values

Fracture preserves all six original Impact stacks.

Each remembered stack retains its:

- Flat DEF reduction.
- Damage Category.
- Original contributor attribution.
- Application timestamp.
- Applicable stored offensive properties.

Remembered Impact stacks do not initially count as enhanced Fracture stacks.

Their flat DEF reductions remain effective while Fracture exists.

### Enhanced Progression

Fracture supports up to six additional enhanced progression stacks.

Enhanced progression replaces existing remembered values rather than creating additional independent flat DEF reduction stacks.

Fracture therefore always contains six underlying reduction records while its enhanced state remains active.

---

## 8. Enhanced Fracture Applications

Applying Impact to an ownership context containing Fracture instead attempts to progress or replace an enhanced Fracture stack.

### Enhanced Stack Properties

Each successfully retained enhanced Fracture stack provides:

- Its individually calculated flat DEF reduction.
- An additional 2.5% DEF reduction corresponding to its Damage Category.

Physical Fracture stacks provide:

- Their calculated flat physical DEF reduction.
- Additional 2.5% physical DEF reduction.

Magical Fracture stacks provide:

- Their calculated flat magical DEF reduction.
- Additional 2.5% magical DEF reduction.

### Remembered Stack Replacement

While unenhanced remembered Impact stacks remain:

- Incoming applications prioritize eligible unenhanced remembered stacks.
- The weakest eligible unenhanced stack is evaluated for replacement.
- Incoming applications must satisfy the applicable weakest-value replacement requirements.
- Successful replacement increases Fracture's enhanced stack count by one.
- The replaced stack's previous flat reduction is removed.
- The incoming stack introduces its newly calculated flat reduction and additional percentage-based reduction.

Enhanced progression does not automatically override stored-value retention requirements.

---

## 9. Strict Weakest-Value Replacement

Impact and Fracture follow strict weakest-value replacement.

### Replacement Priority

Eligible stacks are compared according to:

1. Stored flat DEF reduction.
2. Applicable stored offensive DMG.
3. Application timestamp when preceding values are equal.

Physical and magical stacks compete within the same applicable pool.

### Unenhanced Replacement

During incomplete Fracture progression:

- The weakest eligible unenhanced remembered stack is evaluated.
- Stronger incoming stacks qualify for replacement.
- Equally strong incoming stacks qualify for replacement according to ordinary replacement priorities.
- Weaker incoming stacks are rejected.

The additional percentage-based reduction associated with an incoming enhanced stack does not automatically grant it replacement priority.

An incoming stack must qualify through its ordinary stored-value comparison before becoming an enhanced Fracture stack.

### Fully Enhanced Fracture

Once all six remembered stacks are enhanced:

- Further applications evaluate the weakest retained enhanced stack.
- Stronger or equally strong qualifying applications replace the corresponding stack.
- Weaker applications are rejected.
- Successful replacement does not increase the enhanced stack count beyond six.

Replacing an enhanced stack removes its previous flat and additional percentage-based DEF reductions before introducing the incoming stack's corresponding reductions.

See [[Status Stacking]].

---

## 10. Rejected Fracture Applications

A successful Impact application can be rejected because its incoming stored value is weaker than the eligible retained stack.

### Preserved Application Benefits

A rejected weaker application:

- Counts as a successful status application.
- Refreshes the shared status duration where permitted.
- Grants the originating player applicable status application contribution credit.
- Counts toward mechanics requiring a successful Impact application.

### Prevented Progression

A rejected weaker application does not:

- Replace an existing remembered stack.
- Increase Fracture's enhanced stack count.
- Increase accumulated flat DEF reduction.
- Grant an additional 2.5% DEF reduction.
- Transfer existing stored-value attribution.
- Change the Damage Category distribution of retained stacks.

### Contribution Distinction

Status application contribution credit is separate from ownership of the retained stored reduction values.

The incoming contributor can receive applicable application contribution credit without acquiring attribution over an existing Impact or Fracture stack.

The exact contribution weighting remains subject to [[Participation and Loot]].

### Failed Applications

An application prevented by Status Chance failure, Application Immunity or another explicit restriction does not receive successful status application benefits.

See [[Status Application]], [[Status Ownership]] and [[Participation and Loot]].

---

## 11. Fracture Progression Example

Fracture (0) contains the following remembered flat DEF reduction values.

For this example, all secondary comparison properties are assumed equal.

| Application Order | Flat DEF Reduction | Classification |
|---|---:|---|
| 1 — Oldest | 50 | Unenhanced |
| 2 | 30 | Unenhanced |
| 3 | 80 | Unenhanced |
| 4 | 20 | Unenhanced |
| 5 | 60 | Unenhanced |
| 6 — Newest | 40 | Unenhanced |

### Weaker Incoming Application

An incoming physical Impact application provides 15 flat DEF reduction.

- The weakest eligible remembered stack provides 20 flat DEF reduction.
- The incoming application is rejected.
- Fracture remains at zero enhanced stacks.
- Existing flat DEF reductions remain unchanged.
- The shared duration refreshes where permitted.
- The incoming contributor receives applicable status application contribution credit.

### Stronger Incoming Application

A subsequent physical Impact application provides 35 flat DEF reduction.

- The weakest eligible remembered stack provides 20 flat DEF reduction.
- The incoming application qualifies for replacement.
- The remembered reduction of 20 is removed.
- The incoming reduction of 35 is retained.
- Fracture progresses to one enhanced stack.
- An additional 2.5% physical DEF reduction becomes active.

### Resulting Pool

| Application Order | Flat DEF Reduction | Classification |
|---|---:|---|
| 1 — Oldest | 50 | Unenhanced |
| 2 | 30 | Unenhanced |
| 3 | 80 | Unenhanced |
| 4 | 60 | Unenhanced |
| 5 | 40 | Unenhanced |
| 6 — Newest | 35 | Enhanced |

The resulting Fracture possesses:

- Six underlying reduction records.
- One enhanced Fracture stack.
- 12.5% physical DEF reduction.
- 10% magical DEF reduction.
- Its accumulated flat DEF reductions.

---

## 12. Percentage-Based DEF Reduction

Fracture grants initial percentage-based DEF reduction independently of its enhanced stack distribution.

### Default Reduction

- Physical DEF reduction: 10%.
- Magical DEF reduction: 10%.

### Additional Enhanced Reduction

- Each physical Fracture stack grants an additional 2.5% physical DEF reduction.
- Each magical Fracture stack grants an additional 2.5% magical DEF reduction.
- Additional percentage-based reductions stack additively.

### Formulas

**Physical DEF Reduction = 10% + (Physical Fracture Stacks × 2.5%)**

**Magical DEF Reduction = 10% + (Magical Fracture Stacks × 2.5%)**

### Progression Overview

| Physical Stacks | Magical Stacks | Physical DEF Reduction | Magical DEF Reduction |
|---:|---:|---:|---:|
| 0 | 0 | 10% | 10% |
| 1 | 0 | 12.5% | 10% |
| 2 | 1 | 15% | 12.5% |
| 3 | 3 | 17.5% | 17.5% |
| 6 | 0 | 25% | 10% |
| 0 | 6 | 10% | 25% |

Individual flat DEF reductions apply additionally to these percentage-based reductions.

---

## 13. DEF Calculation

Applicable percentage-based and flat DEF reductions are calculated separately.

### Calculation Order

1. Reference the affected entity's original corresponding DEF.
2. Determine applicable percentage-based DEF reduction.
3. Apply percentage-based DEF reduction.
4. Determine applicable accumulated flat DEF reduction.
5. Apply flat DEF reduction.
6. Calculate incoming DMG using the resulting effective DEF.

### Damage Category Separation

Physical and magical DEF reduction are calculated independently.

Physical Impact and Fracture reductions do not inherently reduce magical DEF beyond Fracture's explicitly established default magical reduction.

Magical Impact and Fracture reductions do not inherently reduce physical DEF beyond Fracture's explicitly established default physical reduction.

See [[Damage Calculation]] and [[Status Damage]].

---

## 14. Negative DEF

Flat DEF reduction can reduce effective DEF below zero.

### General Rules

- Impact can be applied against entities with zero or negative original DEF.
- Flat DEF reduction remains applicable against zero or negative DEF.
- Negative effective DEF increases incoming DMG of the corresponding Damage Category.
- Percentage-based DEF reduction references original positive DEF.
- Percentage-based DEF reduction has no effect on original DEF values of zero or below.
- Percentage-based DEF reduction does not multiply negative DEF.

### Remaining Development

The exact calculation of incoming DMG against negative effective DEF remains undecided.

See [[Damage Calculation]] and [[Status Balancing]].

---

## 15. DEF Reduction Limitations

Impact and Fracture currently possess no dedicated universal total DEF reduction cap.

The previously established 60% DEF reduction cap has been removed.

### Fracture Progression Limit

Ordinary Fracture can individually provide a maximum of 25% percentage-based DEF reduction for one Damage Category through its own enhanced progression.

This is a consequence of its six-stack limit rather than a universal DEF reduction cap.

### Additional Sources

Other applicable DEF reduction sources may increase the affected entity's total DEF reduction.

Potential limitations remain subject to numerical balancing.

See [[Status Damage]] and [[Status Balancing]].

---

## 16. Triggering-Hit DEF Reduction

Successful Impact applications are resolved before calculating the triggering hit's final DMG.

### General Rules

- Newly retained Impact stacks can reduce DEF for the attack responsible for applying them.
- Newly retained Fracture stacks can affect the triggering hit.
- Transformation into Fracture can introduce its initial percentage-based reductions before the triggering hit's final DMG calculation.
- Newly activated Impact combinations can introduce applicable DEF reductions before the triggering hit resolves.

### Rejected Applications

A weaker rejected application does not introduce additional DEF reduction.

The triggering hit can still benefit from previously retained Impact or Fracture reductions.

### Avoiding Recursive Calculations

The flat DEF reduction of an incoming stack is calculated from its applicable originating offensive values and original target DEF.

The reduction generated by that stack does not recursively increase its own originating offensive value.

See [[Status Application]] and [[Status Damage]].

---

## 17. Cross-Party DEF Reduction

Impact and Fracture reduce enemy defensive properties universally.

All attackers can benefit from applicable effective DEF reductions regardless of their ownership context.

### Identical Sources

Independent instances of the same DEF reduction source do not ordinarily stack additively.

Only the strongest applicable corresponding reduction from an identical source takes effect.

### Independent Damage Categories

Physical and magical DEF reductions are evaluated independently.

The strongest physical reduction and strongest magical reduction do not necessarily originate from the same ownership context.

### Reduction Categories

Percentage-based and flat DEF reductions are evaluated according to their respective universal aggregation rules.

### Different Sources

Different applicable DEF reduction sources stack additively within their corresponding reduction categories.

- Different percentage-based sources stack additively.
- Different flat reduction sources stack additively.
- Percentage-based reduction is applied before flat reduction.

### Expiration

When the strongest applicable identical reduction expires or becomes ineffective, the next strongest active applicable reduction becomes effective.

Individual Impact combinations may establish specific aggregation exceptions.

See [[Status Damage]] and [[Status Ownership]].

---

## 18. Natural Status Synergies

Impact can improve applicable incoming DMG without forming an actual status combination.

### Physical DEF Reduction

Physical Impact and Fracture benefit applicable physical DMG sources.

### Magical DEF Reduction

Magical Impact and Fracture benefit applicable magical DMG sources.

### Puncture & Breach

Impact DEF reduction can coexist with Puncture and Breach Vulnerability.

These mechanics modify different target-side properties and do not require combination activation.

### Slash & Laceration

Impact and Fracture do not directly enhance ordinary Slash or Laceration DMG through corresponding DEF reduction while Slash's provisional complete corresponding DEF penetration remains applicable.

### Combination Restrictions

Impact cannot directly form a status combination with Slash or Puncture.

See [[Slash]], [[Puncture]] and [[Status Damage]].

---

## 19. Shared Duration

Impact and Fracture share the same ordinary base duration.

All applicable stacks within the same ownership context share one expiration timer.

### Successful Applications

Successful applications refresh the shared duration where permitted.

**Resulting Duration = max(Current Remaining Duration, Incoming Duration)**

This includes weaker successful applications whose incoming stored values are rejected.

### Failed Applications

Failed or prevented applications do not refresh the shared duration.

### Independent Ownership Contexts

Independent players and parties possess independent Impact and Fracture durations.

One ownership context cannot ordinarily maintain another context's status through new ordinary applications.

### Base Duration

The exact ordinary Impact and Fracture base duration remains undecided.

See [[Status Duration]].

---

## 20. Fracture Natural Decay

Fracture gradually loses its enhanced progression through natural FIFO decay.

### Enhanced Decay

When an enhanced Fracture stack naturally decays:

- The oldest applicable enhanced stack loses its enhanced classification.
- Its additional 2.5% DEF reduction is removed.
- Its individual flat DEF reduction remains preserved.
- Its Damage Category remains preserved.
- Its original contributor attribution remains preserved.
- The stack becomes an unenhanced remembered reduction value.

Natural enhanced decay does not immediately remove the underlying flat reduction.

### Default Percentage-Based Reduction

Fracture's initial reductions remain active while the enhanced status exists:

- 10% physical DEF reduction.
- 10% magical DEF reduction.

### Fracture (0)

Fracture with zero enhanced stacks still possesses:

- Six remembered flat DEF reduction values.
- 10% physical DEF reduction.
- 10% magical DEF reduction.
- Eligibility for Impact combinations.

### Final Fracture Decay

When Fracture (0) naturally decays:

- Fracture reverts to ordinary Impact with five stacks.
- Both default 10% DEF reductions are removed.
- The oldest remembered flat DEF reduction value is removed through FIFO.
- The remaining five individual flat reduction values are preserved.
- Eligibility for new Impact combinations is lost.

Natural Fracture decay does not itself trigger World Stabilization.

---

## 21. Ordinary Impact Natural Decay

Ordinary Impact gradually loses its retained stacks through FIFO.

### Decay Procedure

When the applicable shared expiration timer ends:

1. Remove the oldest remaining ordinary Impact stack.
2. Remove its corresponding flat DEF reduction.
3. Preserve the remaining individual stack properties.
4. Restart the applicable decay timer if stacks remain.
5. Remove the status completely if no stacks remain.

### Restoring Fracture

Applying an eligible sixth Impact stack immediately transforms ordinary Impact into Fracture (0).

The incoming sixth stack calculates its flat reduction normally.

Applicable combination eligibility is then evaluated.

The final decay interval remains subject to numerical balancing.

See [[Status Duration]] and [[Status Stacking]].

---

## 22. Fracture Progression After Decay

When Fracture has partially decayed, incoming applications again prioritize eligible unenhanced remembered reduction values.

### General Rules

- Existing enhanced stacks remain active.
- Unenhanced remembered flat reductions remain active.
- Incoming applications evaluate the weakest eligible unenhanced remembered stack.
- Incoming applications must satisfy strict weakest-value replacement.
- Successful replacement restores one enhanced Fracture stack.
- Rejected weaker applications refresh eligible duration without restoring enhanced progression.
- Rejected weaker applications grant applicable status application contribution credit.

Natural decay therefore does not guarantee that subsequent weaker applications can immediately restore lost enhanced progression.

---

## 23. Status Lifecycle

### Ascending Progression

Impact (1–5) → Fracture (0–6)

### Descending Progression

Fracture (6–0) → Impact (5–1) → No Status

### General Rules

- There is no separate active ordinary Impact state containing six stacks.
- Fracture contains six underlying reduction records.
- Fracture supports up to six enhanced progression stacks.
- Enhanced progression does not create additional independent flat reduction records.
- Individual Impact combinations can incorporate or modify existing Fracture effects.

---

## 24. Multiplayer Ownership

### Solo Players

Independent solo players ordinarily maintain independent Impact pools.

### Parties

Members of the same party contribute to a shared Impact or Fracture pool against the affected entity.

- The six underlying reduction records are shared.
- Physical and magical contributions share the same pool.
- Enhanced Fracture progression is shared.
- Weakest-value replacement evaluates the corresponding eligible retained values collectively.
- Eligible successful applications refresh the shared duration.
- Original individual contributor attribution remains preserved.

### Independent Parties

Independent parties maintain separate Impact and Fracture pools.

They do not ordinarily replace or refresh another party's retained values.

Their effective DEF reductions follow the universal enemy-wide aggregation framework.

### Party Changes

Party joining, leaving, merging and disbanding follow [[Status Ownership]].

### Companions

Companion-generated Impact follows the applicable owner-based contribution and attribution rules.

---

## 25. Contribution & Attribution

Impact primarily generates defensive debuffs rather than independently dealing status DMG.

### Stored Reduction Attribution

Each retained reduction record preserves its original contributor.

Successful replacement introduces the incoming contributor's stored reduction record.

Previously earned contribution credit remains preserved.

### Successful Application Contribution

Successful Impact applications grant applicable status application contribution credit.

This includes successful applications rejected through weakest-value replacement.

### Combination Participation

Contributing to an Impact combination follows the applicable physical combination participation rules.

Combination participation is separate from:

- Ownership of retained reduction records.
- Actual generated combination DMG attribution.
- Ordinary status application contribution.

### Aggro

Impact applications do not inherently generate additional status application aggro.

Any independently generated applicable DMG follows ordinary aggro attribution.

### Remaining Development

The exact numerical participation weighting of defensive status contributions remains undecided.

See [[Participation and Loot]], [[Status Ownership]] and [[Targeting and Aggro]].

---

## 26. Resistance & Immunity

### Status Chance Resistance

Impact applications follow the ordinary Status Chance Resistance mechanics.

Explicitly guaranteed applications bypass ordinary Status Chance Resistance but remain subject to applicable application restrictions.

### Application Immunity

Impact Application Immunity prevents corresponding Impact applications from succeeding.

### Effect Immunity

Applicable Effect Immunity may prevent DEF reduction without necessarily preventing underlying Impact accumulation.

Individual enemy mechanics determine applicable exceptions.

### Status DMG Resistance

Ordinary Impact and Fracture do not independently generate status DMG.

Status DMG Resistance does not inherently reduce their non-damaging DEF reduction strength.

Explicit individual effects may establish specialized interactions.

### Duration Resistance

Impact and Fracture currently follow the provisional physical status rule of ignoring resistance-based duration adjustments.

See [[Status Resistance]].

---

## 27. Ordinary Impact Cleansing

Limited cleansing of ordinary Impact follows FIFO.

### Removed Stacks

Each removed stack loses its corresponding flat DEF reduction.

### Remaining Stacks

Surviving stacks preserve their:

- Flat DEF reduction.
- Damage Category.
- Stored offensive properties.
- Application timestamp.
- Contributor attribution.
- Remaining shared duration.

### Complete Cleansing

Removing every underlying ordinary Impact stack removes the corresponding status and its associated timer.

Independent ownership contexts follow the universal limited-cleansing rules.

See [[Status Cleansing]].

---

## 28. Fracture Cleansing

Cleansing differs from natural enhanced Fracture decay.

### Natural Enhanced Decay

Natural enhanced decay removes a stack's additional percentage-based reduction while preserving its underlying flat reduction.

### Limited Cleansing

Limited cleansing removes underlying remembered reduction records through FIFO.

If Fracture loses any of its six underlying reduction records:

- Its enhanced status is removed.
- Its default 10% physical DEF reduction is removed.
- Its default 10% magical DEF reduction is removed.
- Its additional enhanced percentage-based reductions are removed.
- Surviving underlying reduction records become ordinary Impact stacks.
- Surviving flat DEF reductions remain preserved.
- Combination eligibility is lost until Fracture is restored.

### Example

Cleansing one underlying stack from Fracture (4):

- Removes the oldest underlying reduction record.
- Removes Fracture and its percentage-based reductions.
- Restores ordinary Impact with five stacks.
- Preserves the five surviving flat DEF reduction values.
- Preserves the remaining shared duration.

### Complete Cleansing

Complete Fracture cleansing removes all underlying remembered reduction records and associated DEF reductions.

See [[Status Cleansing]].

---

## 29. Contributor Absence & Enemy Transformation

### Contributor Absence

Existing Impact and Fracture contributions remain active when their originating contributor:

- Dies.
- Disconnects.
- Leaves the affected area.
- Changes parties.

Original stored reduction values and contributor attribution remain preserved.

Applicable ownership and duration rules continue governing the retained contributions.

### Enemy Transformation

Enemy transformation without actual death does not inherently remove existing Impact or Fracture.

Individual enemy mechanics may establish exceptions.

See [[Status Ownership]] and [[Status Duration]].

---

## 30. Healing & Stability Barriers

### Healing

Ordinary healing does not inherently remove Impact or Fracture.

Healing abilities possessing explicitly established cleansing effects may remove applicable stacks.

### Stability Barriers

Impact and Fracture modify the affected entity's corresponding DEF.

They do not inherently destroy or bypass Stability Barriers.

Their exact interaction with independent Barrier DEF remains subject to the general Stability Barrier system.

Individual Impact combinations may introduce specialized Barrier interactions.

See [[Stability Barrier System]] and [[Damage Calculation]].

---

## 31. Impact Status Combinations

Ordinary Impact cannot directly participate in status combinations.

Its enhanced form, Fracture, enables Impact combinations.

### Existing Combinations

| Elemental Partner | Combination |
|---|---|
| [[Fire]] | [[Thermal Fracture]] |
| [[Ice]] | [[Shatter]] |
| [[Lightning]] | [[Disruption]] |
| [[Poison]] | [[Corrosion]] |

### General Requirements

- Fracture must be available within the applicable ownership context.
- Fracture (0) is sufficient for ordinary combination eligibility.
- No additional enhanced Fracture stacks are universally required.
- The required elemental completion conditions must be fulfilled.
- Solo players and parties can activate combinations.
- One player can supply both constituent statuses.
- Different members of the same party can supply the respective constituent statuses.
- Combination eligibility is evaluated automatically.
- Applicable ownership and participation restrictions must be fulfilled.
- Applicable World Stabilization restrictions must permit activation.

### Terminology

Despite requiring Fracture, these combinations are referred to as Impact combinations.

See [[Status Combinations]].

---

## 32. Impact Combination Scaling

Each Impact combination possesses individually designed scaling mechanics.

### Potential Scaling Properties

Depending on the combination:

- Remembered flat DEF reduction.
- Physical and magical reduction distribution.
- Enhanced Fracture stack count.
- Percentage-based DEF reduction.
- Stored elemental contributions.
- Specialized combination progression.

No universal scaling formula exists for all Impact combinations.

Additional enhanced Fracture progression may influence the strength of individually established combinations.

---

## 33. Impact Combination Ownership

Impact combinations follow the universal physical combination ownership framework.

### Enemy-Wide Instances

Only one retained active instance of each individual Impact combination can exist against the same enemy.

Different Impact combinations may coexist when their respective ownership requirements are fulfilled.

### Ownership Limits

An ownership context can ordinarily own only one active Impact combination against the same enemy.

### Non-Owning Contributions

An ownership context already owning an Impact combination can contribute to another active Impact combination if:

- Its incoming contribution is weaker.
- The contribution does not transfer ownership.
- Applicable participation restrictions are fulfilled.
- Applicable World Stabilization restrictions are fulfilled.
- Individual combination requirements are fulfilled.

### Contribution Benefits

Eligible contributions may provide:

- Combination refreshing.
- Combination replacement where permitted.
- Participation credit.
- Individually established contributor-specific benefits.

See [[Status Ownership]] and [[Status Combinations]].

---

## 34. Fracture Incorporation Into Combinations

Impact combinations incorporate existing Fracture effects according to their individual mechanics.

### Preserved Defensive Modifiers

Existing Fracture flat and percentage-based DEF reductions provisionally remain effective while the combination is active.

Individual combinations establish the exact preservation and modification behavior.

### Individual Combination Properties

Each combination determines:

- Preservation of flat DEF reduction.
- Preservation of percentage-based DEF reduction.
- Preservation of enhanced Fracture progression.
- Additional DEF reduction.
- Specialized progression.
- Applicable duration.
- Applicable replacement behavior.
- Whether incorporated Fracture progression decays.
- Behavior of additional Impact applications.
- Expiration effects.
- Lingering phases.
- Individual exceptions.

### Additional Impact Applications

Continued Impact applications may contribute toward independently rebuilding Fracture.

Any special interaction between independently accumulated Impact and incorporated Fracture is determined by the individual combination.

### Expiration

Transition back into ordinary Impact or Fracture upon combination expiration is not a universal rule.

Individual combinations determine their applicable expiration behavior.

### Remembered Constituent Stacks

Physical combinations must retain sufficient information about their original constituent stacks to resolve potential cleansing.

Remembered constituent records are distinct from independently accumulated ordinary Impact stacks.

See [[Status Combinations]] and [[Status Cleansing]].

---

## 35. Impact Combination Cleansing

Cleansing a physical Impact combination follows the universal physical combination restoration framework.

### Remembered Impact Reduction

- The three oldest remembered underlying Impact reduction records are discarded through FIFO.
- The three remaining remembered reduction records remain eligible for restoration.
- Enhanced Fracture classifications are removed.
- Incorporated percentage-based reductions are removed.
- Combination-specific modifiers are removed.

### Independently Accumulated Impact

If independently accumulated ordinary Impact stacks exist within the current owning context:

- Compare those stacks with the surviving remembered Impact records.
- Retain the three strongest eligible stacks.
- Apply ordinary weakest-value comparison priorities.

### Resulting Impact State

- Exactly three ordinary Impact stacks remain.
- Fracture is not retained.
- Original retained flat DEF reduction values remain preserved.
- Original Damage Categories and contributor attribution remain preserved.
- The resulting Impact pool receives its ordinary default duration.

The corresponding elemental constituent is restored through the same general physical combination cleansing framework.

### Restoration Ownership

Only the current combination-owning context receives the restored constituent statuses, provisionally.

Previously participating ownership contexts do not receive additional restored stacks.

### Complete Entity Cleansing

Complete entity cleansing also removes the restored Impact stacks.

### World Stabilization

Cleansing an Impact combination does not trigger a new Impact Stabilization restriction.

Existing Impact Stabilization restrictions remain unaffected.

See [[Status Cleansing]].

---

## 36. Impact Stabilization

Impact Stabilization restricts activation of Impact combinations.

### Party-Wide Impact Stabilization

During applicable party-wide Impact Stabilization:

- Ordinary Impact applications remain possible.
- Ordinary Impact stacks can accumulate.
- Fracture can be reached.
- Enhanced Fracture progression remains possible.
- Eligible durations can be refreshed.
- Impact combinations remain restricted.

Prepared Impact combinations become eligible for reevaluation when the relevant restrictions expire.

### Personal Impact Stabilization

A player carrying personal Impact Stabilization into an otherwise unrestricted party cannot apply Impact against the affected enemy.

Prevented applications cannot:

- Add Impact stacks.
- Replace Impact stacks.
- Increase Fracture progression.
- Replace enhanced Fracture stacks.
- Refresh Impact or Fracture durations.
- Grant successful status application contribution credit.

Guaranteed player Impact applications do not bypass this restriction.

### Unaffected Mechanics

Personal Impact Stabilization does not inherently prevent:

- Direct Impact DMG.
- Ordinary attacks.
- Abilities.
- Other status applications.
- Unrestricted party members from applying Impact.
- Unrestricted party members from progressing Fracture.
- Unrestricted party members from activating eligible Impact combinations.

### Individual Stabilization Timing

Each Impact combination determines its applicable stabilization duration and timing relative to active and lingering phases.

See [[World Stabilization]].

---

## 37. Visual Representation

### Ordinary Impact

Ordinary Impact requires representation of:

- Current stack count.
- Remaining shared duration.
- Physical and magical reduction distribution where applicable.

### Fracture

Fracture's displayed stack count represents its actual enhanced progression.

- Fracture begins with zero enhanced stacks.
- The six remembered underlying Impact records do not count toward the displayed enhanced stack number.
- Additional enhanced stacks increase the displayed progression.
- Natural enhanced decay decreases the displayed progression.

### Additional Visual Requirements

- Transition from Impact into Fracture.
- Enhanced Fracture progression.
- Reversion from Fracture into ordinary Impact.
- Natural stack decay.
- Partial cleansing.
- Combination activation.
- Constituent restoration following combination cleansing.
- Applicable Impact Stabilization.

Exact physical and magical stack presentation and final visual identity remain undecided.

See [[Status Visuals]].

---

## 38. Lore

Impact represents damage to the physical or magical defensive structure of an entity.

Repeated applications increasingly compromise the structural integrity of the affected entity.

Fracture represents an enhanced state in which the defensive structure has been significantly compromised.

Further successful enhanced applications deepen this structural damage.

Gradual status decay represents the world attempting to stabilize the affected entity again.

Continued Impact applications actively counteract this stabilization.

The transition from Fracture back into ordinary Impact represents gradual restoration of structural integrity rather than immediate recovery.

Ordinary status decay is distinct from explicit World Stabilization restrictions associated with physical combinations.

---

## 39. Current Parameter Overview

| Parameter | Current Value | Classification |
|---|---|---|
| Maximum ordinary stacks | 6 | Established |
| Enhanced status | Fracture | Established |
| Starting enhanced stacks | 0 | Established |
| Maximum enhanced stacks | 6 | Established |
| Underlying reduction records during Fracture | 6 | Established |
| Default physical DEF reduction | 10% | Current design |
| Default magical DEF reduction | 10% | Current design |
| Additional DEF reduction per enhanced stack | 2.5% | Current design |
| Maximum individual percentage-based reduction per DEF type | 25% | Derived current value |
| Base status duration | Undetermined | Balancing |
| Natural decay interval | Undetermined | Balancing |
| Flat DEF reduction formula | Undetermined | Balancing |
| Dedicated total DEF reduction cap | None | Current design |
| Ordinary replacement | Weakest value | Established |
| Enhanced replacement | Strict weakest value | Established |
| Rejected weaker application progression | None | Established |
| Rejected weaker application contribution credit | Applicable | Established |
| Natural decay | FIFO | Established |
| Limited cleansing | FIFO | Established |

---

## 40. Special Rules & Exceptions

Impact possesses the following established individual mechanics:

- Stored flat DEF reduction calculated using originating non-critical offensive DMG and original corresponding DEF.
- Higher original DEF reduces the strength of otherwise identical Impact applications.
- Critical hits do not increase Impact stack strength.
- Flat DEF reduction can reduce effective DEF below zero.
- Fracture begins at zero enhanced stacks.
- Fracture initially grants 10% physical and magical DEF reduction.
- Fracture preserves six underlying flat reduction records.
- Enhanced progression provides additional category-specific percentage-based DEF reduction.
- Unenhanced remembered values receive replacement priority during incomplete Fracture progression.
- Enhanced progression requires successful strict weakest-value replacement.
- Weaker rejected applications do not increase enhanced progression.
- Weaker rejected applications grant applicable status application contribution credit.
- Natural enhanced decay preserves underlying flat reduction values.
- Cleansing removes underlying records rather than merely removing their enhanced classification.
- Fracture (0) is sufficient for ordinary Impact combination eligibility.
- No dedicated universal total DEF reduction cap currently exists.

Explicit individual combination and weapon mechanics may establish further exceptions.

---

## Remaining Development

### Numerical Balancing

- Exact individual flat DEF reduction formula.
- Exact negative DEF calculation.
- Ordinary Impact and Fracture base duration.
- Natural decay interval.
- Final default percentage-based reductions.
- Final enhanced percentage-based reductions.
- Potential future DEF reduction limitations.
- Evaluation of strict weakest-value enhanced progression.
- Evaluation of persistent powerful Fracture values.
- Evaluation of status application contribution weighting.

See [[Status Balancing]].

### Cross-System Development

- General Defense interactions.
- Independent Stability Barrier DEF interactions.
- Individual Impact combination mechanics.
- Enhanced progression behavior during exceptional ownership-context merges.
- Remaining personal stabilization edge cases.
- Final participation weighting of defensive status applications.

See [[Status Consolidation]].

### Visual Development

- Ordinary Impact icon.
- Fracture icon.
- Physical and magical stack representation.
- Impact application VFX.
- Fracture completion VFX.
- Enhanced progression representation.
- Natural enhanced decay feedback.
- Cleansing feedback.

See [[Status Visuals]].

---

## Related Notes

### Core Mechanics

- [[Status]]
- [[Status Application]]
- [[Status Stacking]]
- [[Status Duration]]
- [[Status Damage]]
- [[Status Ownership]]
- [[Status Resistance]]
- [[Status Combinations]]
- [[Status Cleansing]]
- [[Status Spreading]]
- [[World Stabilization]]

### Fundamental Physical Statuses

- [[Slash]]
- [[Puncture]]

### Fundamental Elemental Statuses

- [[Fire]]
- [[Ice]]
- [[Lightning]]
- [[Poison]]

### Impact Combinations

- [[Thermal Fracture]]
- [[Shatter]]
- [[Disruption]]
- [[Corrosion]]

### Related Gameplay Systems

- [[Damage Calculation]]
- [[Critical Hits]]
- [[Stability Barrier System]]
- [[Attack Principles]]
- [[Targeting and Aggro]]
- [[Participation and Loot]]
- [[Party]]

### Development

- [[Status Consolidation]]
- [[Status Balancing]]
- [[Status Visuals]]