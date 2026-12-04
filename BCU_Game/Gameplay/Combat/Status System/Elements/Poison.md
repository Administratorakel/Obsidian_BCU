# Poison & Poisonous Strikes

**Identity:** Progressive infection, offensive pressure and spreading  
**Status Family:** Elemental  
**Damage Type:** Poison  
**Damage Categories:** Physical and Magical  
**Maximum Ordinary Building Stacks:** 6  
**Base Stack Duration:** 5 seconds (provisional)  
**Third-Stack Payoff:** Additional Current HP DMG  
**Sixth-Stack Payoff:** Poisonous Strikes  
**Ordinary HP DMG Reference:** Current HP  
**Combination HP DMG Reference:** Maximum HP  
**Ordinary Damage over Time:** None  
**Spreading Trigger:** Eligible enemy death  
**Ownership:** Independent per eligible ownership context  
**Design Status:** Fundamental mechanics established; numerical balancing and technical implementation pending

---

# I. Fundamental Mechanics

## 1. Overview

Poison represents the progressive infection of an affected entity.

Repeated Poison applications prepare the affected entity for increasingly powerful percentage-based HP DMG.

Unlike [[Fire]] and [[Slash]], ordinary Poison does not independently deal conventional Damage over Time.

Poison specializes in:

- Application-triggered current HP-based DMG.
    
- Progressive offensive pressure.
    
- Stored offensive DMG scaling.
    
- Diminishing returns.
    
- Contributor-specific completed-set benefits.
    
- Death-triggered infection spreading.
    
- Cooperative status accumulation.
    
- Strategic enemy grouping.
    
- Recursive chain infections.
    
- Specialized maximum HP-based combination effects.
    

Ordinary Poison primarily weakens healthy enemies, while successful Poison combinations can overcome its naturally decreasing damage against injured enemies.

---

## 2. Design Philosophy

Poison should:

- Reward continued successful Poison applications.
    
- Remain mechanically distinct from conventional DoT statuses.
    
- Become valuable against enemies possessing substantial current HP.
    
- Reward investment into Poison DMG and Status Chance.
    
- Allow stronger Poison builds to improve percentage-based HP DMG.
    
- Prevent unrestricted percentage-based damage scaling through diminishing returns.
    
- Naturally become less effective as an enemy loses HP.
    
- Encourage successful combination activation to maintain offensive effectiveness.
    
- Encourage strategic enemy grouping and chain infections.
    
- Preserve individual contribution attribution within shared ownership contexts.
    

### Ordinary Poison Identity

Ordinary Poison specializes in weakening enemies rather than finishing them.

Its percentage-based DMG decreases naturally as the affected enemy loses HP.

### Combination Identity

Percentage-based Poison effects incorporated into combinations reference maximum HP instead.

This allows successful Poison combinations to retain their offensive effectiveness against heavily injured enemies.

Individual combinations establish their own additional strategic identities.

See [[Status Balancing]], [[Fire]] and [[Slash]].

---

## 3. Core Mechanics

- Poison supports physical and magical applications.
    
- Physical and magical Poison belong to the same fundamental status.
    
- Both Damage Categories share the same six-stack progression threshold.
    
- Every retained ordinary Poison stack possesses individually stored offensive properties.
    
- Individual Poison applications preserve their Damage Category.
    
- Ordinary Poison does not deal conventional DoT.
    
- The first two stacks prepare the affected entity for subsequent Poison effects.
    
- Beginning at three stacks, eligible successful Poison-applying hits can trigger additional current HP DMG.
    
- Additional HP DMG increases with the applicable stack milestone.
    
- Stored offensive Poison DMG further increases the applicable HP DMG percentage through diminishing returns.
    
- Reaching six ordinary Poison stacks enables Poisonous Strikes or an eligible status combination.
    
- Ordinary Poisonous Strikes and subsequent ordinary Poison accumulation use independent timers.
    
- Ordinary Poisonous Strikes enables death-triggered spreading.
    
- Percentage-based Poison combination effects reference maximum HP.
    
- Players belonging to the same party contribute toward one shared Poison ownership context against each enemy.
    

See [[Status Application]], [[Status Stacking]] and [[Status Combinations]].

---

# II. Application & Stored Offensive Values

## 4. Status Application

Poison follows the universal status application mechanics.

### Application Sources

Poison can originate from:

- Ordinary attacks.
    
- Abilities.
    
- Explicitly guaranteed applications.
    
- Weapon-specific mechanics.
    
- Specialized status effects.
    
- Individually established combinations.
    
- Death-triggered spreading.
    

### Application Properties

- Physical and magical Poison share the corresponding Poison Chance.
    
- Individual Damage Categories follow universal application rules.
    
- Multiple Poison stacks can originate from one damage instance.
    
- Every retained Poison stack receives its own stored offensive properties.
    
- Multiple applications resolve their applicable progression thresholds sequentially.
    

### Application Restrictions

Poison applications remain subject to applicable:

- Status Chance Resistance.
    
- Application Immunity.
    
- Individual application restrictions.
    
- Specialized combination restrictions.
    
- Ownership restrictions.
    

### Application and Damage Distinction

Successfully applying Poison does not necessarily generate immediate additional HP DMG.

Additional ordinary Poison DMG requires an eligible triggering hit.

Guaranteed applications originating from non-damaging sources, such as ordinary spreading, can advance Poison progression without independently generating ordinary HP DMG.

See [[Status Application]], [[Status Resistance]] and [[Status Spreading]].

---

## 5. Stored Poison DMG

Each retained ordinary Poison stack stores an individually calculated offensive Poison DMG value.

### Accumulated Stored DMG

**Accumulated Stored Poison DMG = Sum of all applicable retained Poison stack DMG values**

### Applicable Uses

Stored Poison DMG is used for:

- Additional percentage-based HP DMG scaling.
    
- Poisonous Strikes strength.
    
- Weakest-value replacement.
    
- Completed-set strength comparisons.
    
- Infection spreading strength.
    
- Applicable individual combination calculations.
    
- Proportional contributor attribution.
    

### Stored Offensive Potential

Stored Poison DMG represents offensive potential rather than DMG already inflicted upon the affected entity.

Stored Poison DMG does not itself constitute an additional independent flat damage component.

Individual combinations may convert stored Poison DMG into specialized flat damage effects according to their respective mechanics.

### Remaining Development

The exact individual stored Poison DMG calculation remains undecided.

See [[Status Damage]] and [[Status Balancing]].

---

## 6. Stored Offensive Independence

Stored Poison DMG references applicable offensive properties before target-side mitigation.

### Excluded Target Properties

Stored Poison DMG is not reduced or increased by:

- Physical DEF.
    
- Magical DEF.
    
- Poison DMG Resistance.
    
- Target-side DMG Vulnerability.
    
- Stability Barrier mitigation.
    
- The affected entity's maximum HP.
    
- The affected entity's current HP.
    

These properties are considered when resolving applicable actual DMG.

### Offensive Persistence

Existing stored Poison DMG is not recalculated when:

- The originating player's offensive attributes change.
    
- The originating player's temporary offensive buffs change.
    
- The affected entity's defenses change.
    
- The affected entity's resistances change.
    
- The affected entity's Vulnerability changes.
    
- The affected entity's maximum HP changes.
    
- The affected entity's current HP changes.
    
- The applicable ordinary shared duration refreshes.
    

Applicable stored critical properties remain preserved according to their respective storage rules.

See [[Status Damage]].

---

## 7. Stored Stack Properties

Each ordinary Poison stack remembers its applicable:

- Original contributor.
    
- Ownership context.
    
- Original offensive Poison DMG.
    
- Calculated stored Poison DMG.
    
- Damage Category.
    
- Applicable stored critical properties.
    
- Application timestamp.
    
- Applicable duration properties.
    
- Contributor attribution.
    
- Additional individually established source properties.
    

### Spread Stack Exception

A propagated Poison stack may retain contribution information belonging to multiple original contributors.

Multiple contributor records do not increase its effective stack count.

### Ownership Persistence

Original stored properties and contributor attribution remain preserved through applicable ownership changes.

See [[Status Ownership]] and [[Status Spreading]].

---

## 8. Damage Categories

Poison preserves the physical and magical Damage Categories of its applications.

### Physical Poison

Physical Poison generates applicable physical Poison DMG.

Physical Poison DMG references corresponding physical defensive properties.

### Magical Poison

Magical Poison generates applicable magical Poison DMG.

Magical Poison DMG references corresponding magical defensive properties.

### Shared Progression

Both Damage Categories contribute equally toward ordinary Poison stack progression.

Their respective offensive properties remain individually stored.

### HP DMG Distribution

The exact distribution of accumulated percentage-based HP DMG between physical and magical components remains subject to final implementation.

Applicable damage components follow universal aggregated damage resolution.

### Spread Distribution

The exact representation of physical and magical offensive contributions within propagated Poison stacks remains undecided.

Individual combinations may establish their own fixed resulting Damage Category.

See [[Status Damage]] and [[Status Balancing]].

---

# III. Offensive Progression & Damage Calculation

## 9. Poison Stack Progression

|Ordinary Stacks|Base Current HP DMG|Effect|
|---|---|---|
|0|0%|No ordinary Poison|
|1|0%|Initial infection|
|2|0%|Infection preparation|
|3|0.125%|Additional HP DMG becomes available|
|4|0.250%|Increased additional HP DMG|
|5|0.375%|Further increased additional HP DMG|
|6|0.500%|Poisonous Strikes or eligible combination|

### Base Values

The listed percentages represent unscaled base milestone values.

Stored offensive Poison DMG can further increase these values through diminishing returns.

All numerical percentages remain subject to balancing.

### Initial Infection

Ordinary Poison stacks one and two do not independently enable additional HP DMG.

### Offensive Milestones

Beginning at three stacks, eligible successful Poison-applying hits can generate additional current HP-based DMG.

Increasing the applicable ordinary stack milestone increases the corresponding base percentage.

### Completion

Reaching six ordinary Poison stacks enables Poisonous Strikes unless an eligible status combination takes priority.

Individual combinations establish their own constituent consumption and preserved-effect rules.

---

## 10. Ordinary Stack Retention

Poison follows universal weakest-value replacement wherever an applicable mechanic retains a full ordinary Poison pool.

### Replacement Priority

Eligible contributions are compared according to:

1. Applicable intrinsic status strength.
    
2. Stored offensive Poison DMG, including applicable stored critical properties.
    
3. Application timestamp when preceding values are equal.
    

### Ordinary Completion

Ordinary Poison normally resolves its sixth-stack payoff immediately.

A persistent full ordinary building pool is therefore not part of Poison's ordinary lifecycle.

### Completed Set Distinction

Ordinary Poisonous Strikes follows completed-set replacement rules rather than unrestricted replacement of individual completed constituent stacks.

### Failed Applications

Failed or prevented applications do not:

- Introduce new ordinary Poison stacks.
    
- Advance ordinary Poison progression.
    
- Refresh the ordinary shared duration.
    
- Independently trigger additional ordinary HP DMG.
    

See [[Status Stacking]] and [[Status Application]].

---

## 11. Current HP and Maximum HP Distinction

### Ordinary Poison

All ordinary percentage-based Poison DMG references the affected entity's current HP.

This includes:

- Ordinary third-stack HP DMG.
    
- Ordinary fourth-stack HP DMG.
    
- Ordinary fifth-stack HP DMG.
    
- Ordinary completed Poisonous Strikes.
    
- Independently preserved ordinary Poison effects during status combinations.
    

### Poison Combinations

Percentage-based Poison effects incorporated into status combinations reference the affected entity's maximum HP.

This includes applicable:

- Incorporated Poisonous Strikes effects.
    
- Combination-specific percentage-based Poison DMG.
    
- Combination-specific percentage-based Poison DoT.
    
- Combination-specific percentage-based retaliation.
    

### Preserved Versus Incorporated Effects

An ordinary Poison effect does not become maximum HP-based merely because a combination is active against the same enemy.

Distinguish between:

- Independently preserved ordinary Poison effects.
    
- Poison effects functionally incorporated into a combination.
    
- Newly generated combination-specific Poison effects.
    

Independently preserved ordinary Poison effects retain current HP-based scaling.

Incorporated and newly generated percentage-based Poison combination effects reference maximum HP.

### Dynamic HP Evaluation

Evaluate the applicable HP value dynamically for each individual damage instance.

- Ordinary Poison uses the receiving enemy's current HP.
    
- Percentage-based combination effects use the receiving enemy's current maximum HP.
    

Neither HP reference is permanently captured upon status application or combination activation.

### Unchanged Offensive Mechanics

This distinction does not independently modify:

- Stored offensive values.
    
- Applicable HP DMG percentages.
    
- Diminishing returns.
    
- Existing critical calculations.
    
- Damage Categories.
    
- Damage Types.
    
- DEF calculations.
    
- DMG Resistance calculations.
    
- Stability Barrier interactions.
    
- Existing flat DMG components.
    

---

## 12. Ordinary Poison Damage Formula

Ordinary Poison generates additional DMG based on the affected entity's current HP.

### Percentage Calculation

**Poison HP DMG Percentage = Base Milestone Percentage + Stored DMG Scaling Bonus**

### Potential Damage

**Potential Ordinary Poison DMG = Current Target HP × Poison HP DMG Percentage**

Percentages must be converted into decimal fractions when used in the damage calculation.

### Conceptual Variables

- H = Current target HP.
    
- D = Applicable accumulated stored Poison DMG.
    
- B = Base milestone percentage expressed as a decimal fraction.
    
- F(D) = Diminishing-return percentage bonus expressed as a decimal fraction.
    

**Potential Ordinary Poison DMG = H × (B + F(D))**

### General Properties

- The applicable percentage depends on the relevant Poison progression milestone.
    
- Accumulated stored Poison DMG increases that percentage through diminishing returns.
    
- Stored Poison DMG does not provide an additional independent flat DMG component.
    
- Actual incoming Poison DMG remains subject to applicable defensive calculations.
    
- Changes to current HP alter actual potential damage without changing stored offensive values.
    

See [[Status Damage]] and [[Damage Calculation]].

---

## 13. Poison Combination Damage Formula

Applicable percentage-based Poison combination effects reference maximum HP.

### Potential Combination Damage

**Potential Combination HP DMG = Current Target Maximum HP × Applicable Combination HP DMG Percentage**

Individual combinations determine their own applicable:

- Percentage calculation.
    
- Stored offensive scaling.
    
- Damage Category.
    
- Critical calculations.
    
- Damage activation requirements.
    
- Additional flat damage components.
    
- Defensive interactions.
    

There is no universal offensive scaling formula shared by all Poison combinations.

### Flat Damage Exception

The current HP versus maximum HP distinction only applies to percentage-based HP DMG.

Combination effects deriving flat damage from stored offensive values remain unaffected.

For example, [[Venomous Stasis]] generates additional flat Magical Poison DMG rather than percentage-based HP DMG.

---

## 14. HP Damage Examples

### Ordinary Milestone Damage

Assume an enemy possesses 10,000 current HP.

|Effective HP DMG Percentage|Potential Additional DMG|
|---|---|
|0.125%|12.5|
|0.250%|25|
|0.375%|37.5|
|0.500%|50|
|0.600%|60|
|0.750%|75|
|1.000%|100|

The values represent potential additional Poison DMG before applicable target-side mitigation.

Values above 0.5% are illustrative examples of potential stored DMG scaling.

They do not establish final maximum attainable HP DMG percentages.

### Ordinary Versus Combination Damage

Assume an enemy possesses:

- Maximum HP: 10,000.
    
- Applicable HP DMG percentage: 1%.
    

|Current Enemy HP|Ordinary Poison DMG|Combination HP DMG|
|---|---|---|
|10,000|100|100|
|7,500|75|100|
|5,000|50|100|
|2,500|25|100|
|1,000|10|100|
|100|1|100|

All values are calculated before applicable mitigation.

The example assumes unchanged maximum HP and identical illustrative percentages.

### Design Interpretation

Ordinary Poison naturally loses offensive effectiveness as the enemy loses HP.

Percentage-based combination effects maintain their potential offensive strength unless the enemy's maximum HP, applicable mitigation or individual combination mechanics change.

Minimum damage and rounding behavior remain subject to the universal damage framework and numerical balancing.

---

## 15. Diminishing Returns

Stored offensive Poison DMG increases the applicable HP DMG percentage through diminishing returns.

### Established Principles

- Increasing applicable stored Poison DMG increases the resulting HP DMG percentage.
    
- Additional stored Poison DMG becomes progressively less efficient.
    
- Marginal scaling efficiency approaches zero at sufficiently high stored DMG values.
    
- Increasing stored DMG must not reduce the resulting HP DMG percentage.
    
- The ordinary milestone percentage remains the unscaled foundation of the calculation.
    
- Poison must not provide unrestricted percentage-based HP DMG scaling.
    

### Design Objectives

- Remain relatively modest during early-game progression.
    
- Remain valuable against healthy high-HP enemies.
    
- Reward powerful Poison-focused equipment and builds.
    
- Prevent excessively high stored values from generating disproportionate HP DMG.
    
- Prevent recursive infection spreading from creating exploitable offensive scaling.
    
- Preserve a meaningful distinction between ordinary Poison and its combinations.
    

### Remaining Development

- Exact diminishing-return function.
    
- Initial scaling efficiency.
    
- Rate of efficiency reduction.
    
- Maximum attainable or asymptotic HP DMG percentages.
    
- Individual milestone scaling curves.
    
- Potential milestone-specific limits.
    

The previously discussed fixed stored DMG multipliers of 0.00005 and 0.0001 are superseded.

See [[Status Balancing]].

---

## 16. Poison DMG Activation

Ordinary additional current HP DMG is triggered through eligible successful Poison-applying hits.

### General Requirements

The triggering hit must:

- Successfully apply at least one Poison stack.
    
- Satisfy the applicable Poison progression requirement.
    
- Satisfy applicable Poisonous Strikes eligibility requirements when referencing that completed effect.
    
- Satisfy individually established application and damage restrictions.
    

### Once-Per-Hit Restriction

Additional ordinary Poison HP DMG can trigger only once per individual hit against each affected enemy.

Applying multiple Poison stacks through the same hit does not independently multiply the additional ordinary HP DMG.

### Unsuccessful Applications

A hit that does not successfully apply Poison does not independently trigger ordinary additional Poison HP DMG.

### Internal Cooldown

Ordinary Poison HP DMG possesses no dedicated internal cooldown.

### Damage Instance Independence

Different eligible hits resolve their respective Poison interactions independently.

Different affected enemies resolve their Poison interactions independently.

### Combination Distinction

Individual combinations may establish independently eligible additional Poison damage effects.

The ordinary once-per-hit restriction does not automatically prohibit explicitly established independent combination damage instances.

---

## 17. Threshold-Crossing Hits

Poison applications follow the universal status application and triggering-hit resolution framework.

### Progression

Successful applications are processed before evaluating the applicable resulting status state.

A single hit can cross multiple ordinary Poison milestones.

### Once-Per-Hit Preservation

Crossing multiple milestones through one hit does not inherently produce multiple separate ordinary Poison HP DMG events.

### Completion

A hit reaching six ordinary Poison stacks can activate:

- An eligible status combination.
    
- Ordinary Poisonous Strikes.
    
- Applicable completed-set replacement.
    

### Remaining Implementation

The exact selection of the applicable ordinary HP DMG reference when:

- A hit activates Poisonous Strikes.
    
- A hit replaces an existing Poisonous Strikes effect.
    
- A hit crosses multiple thresholds and begins a new accumulating set.
    
- Both ordinary and completed Poison effects could qualify.
    

Remains subject to final Poison damage resolution.

No additional independent ordinary HP DMG event is automatically established by crossing multiple thresholds.

### Combination Activation and Progression

The proposed universal distinction between combination activation and subsequent attack-driven progression remains subject to the final Core Mechanics audit.

Individual combinations retain their explicitly established activating-hit behavior.

See [[Status Application]], [[Status Damage]] and [[Status Combinations]].

---

## 18. Attack Speed and Multi-Hit Interactions

Poison naturally benefits from frequent successful applications.

### Attack Speed

Higher Attack Speed can increase the frequency of eligible Poison-applying hits.

Attack Speed does not directly:

- Increase the applicable HP DMG percentage.
    
- Recalculate existing stored Poison DMG.
    
- Extend ordinary Poisonous Strikes.
    
- Modify the fixed completed-set duration.
    

### Multi-Hit Weapons

Weapons generating multiple eligible damage instances can trigger Poison more frequently.

Each eligible hit follows the ordinary once-per-hit restriction.

### Multi-Target Attacks

Each affected enemy independently resolves:

- Poison application eligibility.
    
- Existing Poison progression.
    
- Applicable stored values.
    
- Ordinary additional HP DMG eligibility.
    
- Current HP reference.
    
- Applicable defensive calculations.
    

### High Status Chance

Applying several Poison stacks through one hit primarily accelerates:

- Ordinary stack progression.
    
- Poisonous Strikes activation.
    
- Completed-set replacement opportunities.
    
- Eligible combination activation.
    

It does not independently multiply the ordinary HP DMG event count within that hit.

### Design Intent

Fast weapons can naturally synergize with Poison without receiving an additional explicit Attack Speed scaling multiplier.

See [[Status Balancing]].

---

# IV. Poisonous Strikes

## 19. Poisonous Strikes Activation

Poisonous Strikes is Poison's ordinary completed six-stack effect.

### Activation Sequence

Upon reaching six ordinary Poison stacks:

1. Complete the applicable incoming six-stack set.
    
2. Evaluate eligible status combinations.
    
3. Apply universal combination priority and restrictions.
    
4. Resolve an eligible combination where permitted.
    
5. Otherwise, evaluate ordinary Poisonous Strikes activation or replacement.
    
6. Retain the completed set if it qualifies.
    
7. Establish the corresponding eligible contributors.
    
8. Begin its applicable fixed duration.
    

### Effects

Poisonous Strikes provides:

- A provisional base additional current HP DMG percentage of 0.5%.
    
- Stored Poison DMG scaling through diminishing returns.
    
- Contributor-specific HP DMG eligibility.
    
- Completed-set combination availability.
    
- Death-triggered Poison spreading eligibility.
    

### Ordinary Building Independence

A new ordinary accumulating Poison set can begin while Poisonous Strikes remains active.

---

## 20. Completed Poisonous Strikes Properties

The completed Poisonous Strikes set preserves its six underlying Poison contributions.

### Retained Properties

The completed set retains its applicable:

- Original six constituent records.
    
- Accumulated stored Poison DMG.
    
- Physical and magical contribution distribution.
    
- Applicable stored critical properties.
    
- Original contributor distribution.
    
- Eligible contributor identities.
    
- Calculated offensive strength.
    
- Completion timestamp.
    
- Fixed remaining duration.
    

### Stored DMG Reference

Poisonous Strikes references the stored offensive DMG of its own completed six-stack set.

Independently accumulated ordinary Poison stacks do not directly increase the retained completed set's strength.

### Dynamic Target Properties

Applicable actual damage resolution references the affected enemy's current:

- HP.
    
- DEF.
    
- Poison DMG Resistance.
    
- DMG Vulnerability.
    
- Stability Barrier state.
    
- Applicable immunity.
    

The retained completed offensive values remain independent of changes to these receiving-entity properties.

---

## 21. Poisonous Strikes Contributor Eligibility

Ordinary Poisonous Strikes rewards contributors represented within its retained completed six-stack set.

### General Eligibility

- Contributing at least one retained stack is sufficient.
    
- Every eligible contributor benefits from the same completed set's calculated HP DMG percentage.
    
- A contributor does not receive a weaker or stronger percentage solely because their individual contribution is smaller or larger.
    
- Party membership alone does not grant ordinary Poisonous Strikes eligibility.
    
- Players who did not contribute to the retained completed set do not automatically receive its benefit.
    

### Propagated Contributions

Original contributors represented through retained propagated Poison stacks can qualify for Poisonous Strikes.

Directly attacking every infected enemy is not required for contribution eligibility.

### Subsequent Contributions

Players can contribute toward independently accumulating future Poison sets while an existing Poisonous Strikes effect remains active.

Contributing toward a new ordinary set does not automatically modify the existing completed set's eligibility.

### Combination Exceptions

Individual combinations may expand or otherwise modify incorporated Poisonous Strikes eligibility.

For example, [[Synaptic Overload]] allows eligible members of its owning group to trigger its incorporated Poisonous Strikes, even if they did not contribute to the original completed Poison set.

This exception does not modify ordinary Poisonous Strikes contributor eligibility.

---

## 22. Contributor Eligibility Example

A party completes Poisonous Strikes using the following contributions:

|Player|Retained Contributions|Poisonous Strikes Eligibility|
|---|---|---|
|Player A|4 stacks|Eligible|
|Player B|2 stacks|Eligible|
|Player C|0 stacks|Not eligible through party membership alone|

Players A and B benefit from the same applicable completed-set HP DMG percentage.

Player C can contribute toward a subsequent completed set.

### Attribution Distinction

Eligibility to trigger Poisonous Strikes is distinct from the proportional attribution of resulting actual DMG.

Contributing fewer stacks does not inherently reduce the applicable HP DMG percentage available to an eligible player.

The exact attribution of generated ordinary Poisonous Strikes DMG remains subject to the established contribution framework and final participation review.

---

## 23. Completed and Accumulating Poison Sets

Each independent ownership context can maintain:

- One active ordinary completed Poisonous Strikes set.
    
- One separately accumulating ordinary Poison set.
    

### Completed Set

The completed set:

- Contains six retained constituent records.
    
- Determines active Poisonous Strikes strength.
    
- Determines completed contributor eligibility.
    
- Enables death-triggered spreading.
    
- Uses its own fixed duration.
    

### Accumulating Set

The ordinary accumulating set:

- Builds independently toward six stacks.
    
- Uses its own shared ordinary duration.
    
- Stores its own individual offensive values.
    
- Can prepare a future completed set.
    
- Does not automatically increase the active completed set's strength.
    

### Mechanical Independence

The completed and accumulating sets remain distinct even though they belong to the same fundamental Poison status.

### Individual Combination Effects

Independently active combination-owned Poison effects may coexist with ordinary completed and accumulating Poison sets where explicitly established.

These effects do not automatically count as additional ordinary Poisonous Strikes sets.

---

## 24. Strongest Completed Poison Retention

When a new accumulating Poison set reaches six stacks while Poisonous Strikes is already active, the incoming completed set is evaluated against the retained completed set.

### Comparison Basis

Completed Poison set strength references applicable calculated stored offensive Poison DMG.

Applicable stored critical contributions remain included according to their respective storage rules.

The following do not determine ordinary completed-set replacement priority:

- Current target HP.
    
- Current target maximum HP.
    
- Target-side DEF.
    
- DMG Resistance.
    
- DMG Vulnerability.
    
- Stability Barrier mitigation.
    
- Previously resolved actual Poison DMG.
    

The comparison uses retained offensive potential rather than actual damage previously inflicted.

### Stronger Incoming Set

A stronger incoming completed set:

- Replaces the existing Poisonous Strikes set.
    
- Introduces its own six constituent records.
    
- Introduces its own accumulated stored Poison DMG.
    
- Introduces its own contributor attribution.
    
- Recalculates eligible contributors.
    
- Establishes a new completion timestamp.
    
- Begins a fresh five-second completed duration.
    

### Equally Strong Incoming Set

An equally strong incoming completed set also qualifies for replacement.

Its newly retained constituent records and contributor eligibility replace the corresponding previous records.

A fresh five-second completed duration begins.

### Weaker Incoming Set

A weaker incoming completed set:

- Does not replace the retained completed set.
    
- Does not reduce retained Poisonous Strikes strength.
    
- Does not modify retained contributor eligibility.
    
- Does not transfer retained contributor attribution.
    
- Does not refresh the existing completed duration.
    
- Does not extend the existing completed duration.
    

The incoming completed set is rejected rather than being added to the retained set.

### Fixed-Duration Distinction

Unlike refreshable Burn and completed Lightning effects, weaker completed Poison sets cannot maintain the duration of a stronger retained Poisonous Strikes effect.

See [[Status Stacking]] and [[Status Duration]].

---

## 25. Completed Set Replacement Example

Assume the retained completed Poison set contains 10,000 stored Poison DMG.

|Incoming Stored DMG|Replacement Result|Duration Result|
|---|---|---|
|8,000|Rejected|Existing remaining duration preserved|
|10,000|Equal-value replacement|Fresh 5-second duration|
|12,000|Stronger replacement|Fresh 5-second duration|

### Attribution

Successful equal or stronger replacement introduces the incoming set's original contribution records.

### Weaker Contributions

A rejected weaker completed set does not modify the existing completed set's eligibility or future retained attribution.

Previously earned applicable contribution credit remains preserved.

### Design Intent

Weaker completed sets cannot indefinitely maintain unusually powerful Poisonous Strikes.

Continued maintenance through sufficiently strong qualifying completed sets remains possible.

---

## 26. Completed Set Restrictions

Each ownership context can retain only one ordinary completed Poisonous Strikes set against the same enemy.

### Prohibited Accumulation

Completed-set replacement does not:

- Combine the stored DMG of two completed sets.
    
- Increase the completed set beyond six constituent stacks.
    
- Independently accumulate multiple ordinary Poisonous Strikes effects.
    
- Automatically combine contributor eligibility from both sets.
    
- Trigger death-spreading behavior.
    

### Subsequent Buildup

Following completed-set resolution, additional ordinary Poison applications can begin accumulating another set.

### Individual Combination Exceptions

Individual Poison combinations may establish specialized interactions with retained Poisonous Strikes.

See [[Status Combinations]].

---

# V. Duration & Status Lifecycle

## 27. Independent Poison Timers

Unlike Fire and Lightning, ordinary Poison uses separate accumulating and completed-set expiration timers.

### Ordinary Accumulating Timer

- Provisional base duration: five seconds.
    
- Shared by the retained ordinary accumulating stacks.
    
- Refreshed through eligible successful ordinary Poison applications.
    

### Completed Poisonous Strikes Timer

- Fixed base duration: five seconds.
    
- Not refreshed through ordinary applications.
    
- Not refreshed through weaker completed sets.
    
- Replaced by a fresh completed duration upon eligible stronger or equal replacement.
    

### Example

- At second 0, Poisonous Strikes activates.
    
- At second 4, a new ordinary Poison stack is applied.
    
- At second 5, Poisonous Strikes expires.
    
- The independently accumulated ordinary stack retains its remaining duration.
    

Natural completed-set expiration does not remove independently accumulated ordinary Poison.

See [[Status Duration]].

---

## 28. Ordinary Shared Poison Duration

Each independent ownership context maintains one shared expiration timer for its ordinary accumulating Poison stacks.

### Base Duration

The provisional ordinary base duration is five seconds.

### Successful Applications

Successful ordinary Poison applications refresh the eligible ordinary accumulating duration.

**Resulting Duration = max(Current Remaining Duration, Incoming Duration)**

### Failed Applications

Failed or prevented ordinary applications do not refresh the ordinary accumulating duration.

### Completed-Set Independence

Refreshing the ordinary accumulating duration does not refresh the active Poisonous Strikes duration.

### Natural Expiration

Ordinary accumulating Poison stacks expire simultaneously.

Poison does not follow gradual physical-style natural stack decay.

See [[Status Duration]].

---

## 29. Fixed Poisonous Strikes Duration

Ordinary Poisonous Strikes possesses a fixed base duration of five seconds.

### Duration Restrictions

Its existing duration cannot ordinarily be refreshed or extended through:

- Ordinary attacks.
    
- Additional successful Poison applications.
    
- High Attack Speed.
    
- Increased Status Chance.
    
- Independently accumulating ordinary Poison stacks.
    
- Weaker completed Poison sets.
    

### Successful Completed Replacement

A stronger or equally strong qualifying completed set can replace the existing Poisonous Strikes effect.

Successful replacement begins a new five-second completed duration.

This is a new retained completed set rather than an extension of the previous set.

### Duration Resistance

Applicable resistance-based duration adjustments follow the universal duration framework and any explicitly established Poison exceptions.

The final interaction between Poisonous Strikes and duration resistance remains subject to implementation review.

### Combination Duration

Individual combination-owned Poison effects follow their respective combination durations.

Ordinary Poisonous Strikes' fixed-duration restriction does not automatically prohibit explicitly established combination-specific duration extensions.

### Superseded Mechanic

The previously proposed ordinary Poisonous Strikes diminishing duration-extension sequence has been removed completely.

See [[Status Duration]].

---

## 30. Natural Poisonous Strikes Expiration

When the retained ordinary Poisonous Strikes effect naturally expires:

- Its completed six-stack set is removed.
    
- Its retained completed offensive values are removed.
    
- Its completed HP DMG effect ends.
    
- Its associated contributor eligibility ends.
    
- Its completed-set combination availability ends.
    
- Its ordinary completed-set death-spreading eligibility ends.
    

### No Constituent Restoration

Natural expiration does not restore previously completed Poison stacks to the ordinary accumulating pool.

### Independent Accumulation

Independently accumulated ordinary Poison remains unaffected.

Its ordinary duration and progression continue normally.

### Spreading Distinction

Natural Poisonous Strikes expiration does not trigger Poison spreading.

### Independent Combinations

Natural ordinary Poisonous Strikes expiration does not inherently remove an independently established Poison combination.

---

## 31. Poison Status Lifecycle

### Initial Accumulation

Poison (1–2):

- Ordinary infection preparation.
    
- Stored offensive Poison accumulation.
    
- No ordinary percentage-based HP DMG payoff.
    

### Offensive Progression

Poison (3–5):

- Application-triggered additional current HP DMG.
    
- Increasing base milestone strength.
    
- Applicable stored DMG scaling.
    

### Completion

Poison (6):

- Eligible combination or ordinary Poisonous Strikes resolution.
    

### Following Completion

Poisonous Strikes may coexist with a new ordinary accumulating set.

### Completed Replacement

- Stronger or equal incoming completed set: Replace and begin a fresh completed duration.
    
- Weaker incoming completed set: Reject without refreshing the retained completed duration.
    

### Natural Expiration

The completed and accumulating sets expire according to their independent timers.

### Cleansing

Limited completed-set cleansing restores exactly three ordinary Poison stacks through the specialized cleansing framework.

### Death

An eligible completed Poison effect can trigger death-exclusive infection spreading.

---

# VI. Cleansing & Constituent Restoration

## 32. Ordinary Poison Cleansing

Limited cleansing of ordinary accumulating Poison follows FIFO.

### Removed Contributions

The oldest applicable ordinary Poison stacks are removed first.

Each removed stack loses its corresponding:

- Stored offensive Poison DMG.
    
- Applicable stored properties.
    
- Future retained contributor attribution.
    

### Surviving Contributions

Remaining ordinary stacks retain their:

- Original contributor.
    
- Damage Category.
    
- Stored offensive Poison DMG.
    
- Applicable stored critical properties.
    
- Application timestamp.
    
- Remaining ordinary shared duration.
    

### Milestone Adjustment

Removing ordinary stacks can reduce the applicable current HP DMG milestone.

Reducing ordinary Poison below three stacks removes its ordinary incomplete-set HP DMG eligibility.

### Damage Independence

Cleansing does not itself generate ordinary HP DMG.

See [[Status Cleansing]].

---

## 33. Completed Poisonous Strikes Cleansing

Limited cleansing of ordinary Poisonous Strikes differs from natural expiration.

### Completed Effect Removal

Cleansing the completed effect:

- Immediately ends Poisonous Strikes.
    
- Removes its completed-set HP DMG benefit.
    
- Removes its completed contributor eligibility.
    
- Removes its completed-set spreading eligibility.
    
- Removes its completed-set combination availability.
    

### Constituent Reduction

The three oldest remembered constituent stacks are discarded through FIFO.

The three surviving remembered stacks become eligible ordinary restoration candidates.

### Preserved Properties

Surviving remembered stacks preserve their original:

- Stored offensive Poison DMG.
    
- Damage Category.
    
- Applicable stored critical properties.
    
- Contributor attribution.
    
- Application timestamp.
    

### No Spreading

Cleansing Poisonous Strikes does not trigger infection spreading.

---

## 34. Cleansing With an Existing Accumulating Set

When Poisonous Strikes is cleansed while an independently accumulating ordinary Poison set exists within the same ownership context:

1. Remove the completed Poisonous Strikes effect.
    
2. Discard its three oldest remembered constituent stacks through FIFO.
    
3. Identify the three surviving remembered constituent stacks.
    
4. Compare those surviving stacks with the independently accumulated ordinary Poison stacks.
    
5. Retain the three strongest eligible stacks.
    
6. Restore one ordinary three-stack Poison pool.
    
7. Restart its ordinary default duration.
    

### Replacement Priority

The comparison follows universal weakest-value retention priorities:

1. Applicable intrinsic status strength.
    
2. Stored offensive Poison DMG.
    
3. Application timestamp when preceding values are equal.
    

### Resulting State

- Exactly three ordinary Poison stacks remain.
    
- The completed Poisonous Strikes state is removed.
    
- The independently accumulated ordinary set is not retained as a second separate pool.
    
- The resulting ordinary timer restarts at its default duration.
    
- Original retained stack properties remain preserved.
    

### Damage Independence

The restored three-stack pool prepares the affected enemy for subsequent eligible Poison-applying hits.

The cleansing event itself does not deal additional ordinary HP DMG.

See [[Status Cleansing]] and [[Status Stacking]].

---

## 35. Completed Cleansing Example

A completed Poisonous Strikes set contains the following stored offensive values:

|Application Order|Stored Poison DMG|
|---|---|
|1 — Oldest|600|
|2|900|
|3|400|
|4|700|
|5|300|
|6 — Newest|500|

An independently accumulating ordinary set contains:

- 800 stored Poison DMG.
    
- 200 stored Poison DMG.
    

Assume all other applicable comparison properties are equal.

### FIFO Reduction

Discard the three oldest completed constituent records:

### Restoration Candidates

Remaining remembered completed records:

Independently accumulated records:

### Strongest-Value Retention

Retain:

### Result

- Three ordinary Poison stacks.
    
- 2,000 total stored Poison DMG.
    
- Ordinary third-stack progression.
    
- Fresh ordinary default duration.
    
- No active Poisonous Strikes.
    
- No immediate additional current HP DMG.
    

All numerical values in this example are illustrative.

---

## 36. Rebuilding Poisonous Strikes After Cleansing

Following limited completed-set cleansing, three ordinary Poison stacks remain.

### Continued Accumulation

Three additional eligible ordinary applications are required to reach ordinary six-stack completion again.

### New Completion

A newly completed set:

- Evaluates applicable combinations.
    
- Establishes its own completed strength.
    
- Establishes its own eligible contributors.
    
- Begins its applicable completed duration.
    

### Contribution Preservation

Restored ordinary stacks retain their original contribution attribution.

Subsequent applications introduce their respective new contribution records.

### Complete Cleansing Distinction

Complete cleansing removes all applicable ordinary and completed Poison effects instead of restoring three ordinary stacks.

See [[Status Cleansing]].

---

## 37. Complete Poison Cleansing

Complete cleansing of ordinary Poison removes its applicable:

- Ordinary accumulating stacks.
    
- Stored accumulating Poison DMG.
    
- Completed Poisonous Strikes set.
    
- Retained completed Poison DMG.
    
- Completed contributor eligibility.
    
- Completed spreading eligibility.
    
- Ordinary accumulating expiration timer.
    
- Completed expiration timer.
    

### No Restoration

Complete ordinary Poison cleansing does not restore ordinary constituent stacks.

### No Damage

Complete cleansing does not independently generate:

- Additional ordinary HP DMG.
    
- Poisonous Strikes.
    
- Infection spreading.
    

### Historical Attribution

Previously earned applicable damage attribution, aggro and participation credit remain unchanged.

### Combination Distinction

Poison incorporated into an active status combination follows the applicable combination cleansing rules.

See [[Status Cleansing]] and [[Status Combinations]].

---

## 38. Physical Combination Constituent Restoration

When a physical Poison combination is cleansed, Poison follows the universal physical combination restoration framework.

### Remembered Poison Records

The corresponding combination must preserve sufficient information about its six original contributing Poison stacks.

### Remembered Stack Reduction

Upon cleansing:

- Discard the three oldest remembered Poison constituent records through FIFO.
    
- Preserve the three surviving remembered records as restoration candidates.
    

### Independently Accumulated Poison

If independently accumulated ordinary Poison exists within the current owning context:

- Compare those ordinary stacks with the surviving remembered constituent records.
    
- Retain the three strongest eligible stacks.
    
- Apply ordinary weakest-value comparison priorities.
    

### Resulting State

- Exactly three ordinary Poison stacks remain.
    
- Original retained offensive properties remain preserved.
    
- Original retained contributor attribution remains preserved.
    
- The resulting ordinary pool receives its default duration.
    
- Combination-specific effects are removed.
    
- Ordinary Poisonous Strikes is not restored from the remembered combination constituents.
    

### Additional Completed Sets

The exact interaction with independently retained or preserved Poisonous Strikes sets remains subject to individual combination cleansing review.

### Damage Independence

Constituent restoration does not itself trigger additional ordinary HP DMG.

### Restoration Ownership

Only the current combination-owning context receives restored constituent statuses, provisionally.

Former participating ownership contexts do not receive additional restored stacks.

### Complete Entity Cleansing

Complete entity cleansing also removes restored ordinary Poison.

See [[Status Cleansing]] and [[Status Combinations]].

---

## 39. Elemental Combination Cleansing

Elemental Poison combinations follow their individually established cleansing rules.

### Consumed Constituents

Consumed Poison constituents are not automatically restored when an elemental combination is cleansed.

This is established for:

- [[Venomous Stasis]].
    
- [[Synaptic Overload]].
    

### Independently Preserved Effects

Ordinary Poison effects that were never consumed remain independent of combination cleansing.

For example, cleansing Toxic Blight does not inherently remove independently preserved ordinary Poisonous Strikes.

See [[Toxic Combustion]].

### Consistency Review

Potential inconsistencies between elemental and physical combination constituent restoration remain subject to the final Core Mechanics audit.

Do not introduce additional restoration behavior solely to eliminate a theoretical inconsistency without a meaningful gameplay or implementation requirement.

---

# VII. Poison Spreading

## 40. Fundamental Spreading Mechanics

Poison spreading represents the infection's primary group-combat mechanic.

### Activation Condition

Poison spreads when an enemy dies while carrying an eligible completed Poison effect.

Ordinary Poisonous Strikes enables this behavior.

### Death Source Independence

The affected enemy does not need to die specifically from Poison DMG.

Any eligible death can trigger spreading while the corresponding completed Poison effect remains active.

### Non-Death Events

Ordinary Poison spreading is not triggered by:

- Reaching six Poison stacks alone.
    
- Activating Poisonous Strikes.
    
- Natural expiration.
    
- Cleansing.
    
- Completed-set replacement.
    
- Rejected weaker completed sets.
    
- Enemy transformation without actual death.
    

### Individual Combination Interactions

Poison combinations are intended to retain Poison's infection and spreading identity where applicable.

Individual combinations may modify, preserve or replace ordinary spreading mechanics.

See [[Status Spreading]].

---

## 41. Spread Target Selection

Upon the death of an enemy carrying eligible ordinary Poisonous Strikes:

1. Search for eligible enemies within the spreading radius.
    
2. Prioritize eligible enemies by proximity to the defeated enemy.
    
3. Select up to three eligible receiving enemies.
    
4. Apply three guaranteed Poison stacks to each selected enemy.
    

### Maximum Targets

Ordinary Poison spreading affects a maximum of three eligible receiving enemies per originating ownership context.

### Fewer Eligible Targets

If fewer than three eligible enemies are available, only the available eligible enemies receive the infection.

### Spreading Radius

The ordinary spreading radius remains numerically undecided.

Individual Poison combinations may establish different spreading radii.

---

## 42. Spread Target Eligibility

Eligible receiving enemies must satisfy the applicable ordinary spreading requirements.

### Excluded Targets

- Enemies outside the spreading radius.
    
- Defeated enemies.
    
- Enemies possessing applicable Poison Application Immunity.
    
- Enemies already possessing six relevant Poison stacks for the spreading ownership context.
    
- Enemies prevented from receiving Poison through an individually established restriction.
    

### Eligible Targets

Enemies possessing fewer than six relevant Poison stacks can ordinarily receive spreading Poison.

Enemies protected by Stability Barriers can ordinarily receive spreading Poison.

Poison DMG Resistance does not inherently prevent spread stack accumulation.

### Completed and Accumulating Set Interaction

The exact eligibility of a receiving enemy simultaneously possessing an active Poisonous Strikes set and a separate incomplete accumulating set remains subject to implementation review.

### Ownership Independence

Poison already retained by an unrelated ownership context does not inherently prevent the originating context from spreading to the same enemy.

See [[Status Spreading]] and [[Status Resistance]].

---

## 43. Guaranteed Spread Applications

Ordinary Poison spreading applies three guaranteed Poison stacks to each selected eligible enemy.

### Bypassed Mechanics

Spread applications bypass applicable ordinary:

- General Status Chance Resistance.
    
- Individual Poison Status Chance Resistance.
    
- Status Chance Vulnerability.
    
- Base Status Chance modifiers.
    
- Final Status Chance modifiers.
    
- Ordinary Status Chance rolls.
    

### Retained Restrictions

Guaranteed spreading remains subject to applicable:

- Application Immunity.
    
- Individual application restrictions.
    
- Ordinary stack progression rules.
    
- Completed-set replacement restrictions.
    
- Combination eligibility restrictions.
    
- Ownership restrictions.
    

### DMG Resistance Distinction

Guaranteed spreading does not bypass applicable Poison DMG Resistance when the receiving entity subsequently receives actual Poison DMG.

See [[Status Application]], [[Status Resistance]] and [[Status Spreading]].

---

## 44. Spread Stored DMG Calculation

Ordinary spreading preserves the average stored offensive Poison DMG of the originating completed six-stack set.

### Average Stored Value

**Average Stored DMG Per Spread Stack = Completed Set Stored Poison DMG ÷ 6**

### Total Received Value

Each selected receiving enemy receives three Poison stacks.

**Total Spread Stored DMG Per Receiving Enemy = Completed Set Stored Poison DMG × 0.5**

### Independent Receiving Enemies

The stored offensive value is not divided between selected receiving enemies.

Each eligible receiving enemy receives its own three-stack infection using the calculated spreading strength.

### Stored Critical Contributions

Applicable previously resolved critical contributions remain included in the transferred stored offensive values.

Spreading does not independently reapply previously resolved critical multipliers.

---

## 45. Spread Stored DMG Example

An originating completed Poisonous Strikes set contains 12,000 accumulated stored Poison DMG.

### Calculation

- Average stored DMG per stack: 2,000.
    
- Number of spreading stacks per enemy: 3.
    
- Total stored Poison DMG per receiving enemy: 6,000.
    

### Distribution

|Receiving Enemy|Received Stacks|Received Stored Poison DMG|
|---|---|---|
|Enemy A|3|6,000|
|Enemy B|3|6,000|
|Enemy C|3|6,000|

Every selected enemy receives the same applicable infection strength.

These are stored offensive values, not actual DMG inflicted by the spreading event.

---

## 46. Non-Damaging Poison Spreading

Ordinary Poison spreading does not independently deal DMG.

### Established Rule

The spreading event transfers ordinary Poison stacks and their associated stored offensive potential.

It does not directly generate:

- Flat Poison DMG.
    
- Additional current HP DMG.
    
- Conventional Poison DoT.
    
- An ordinary attack hit.
    
- Ordinary on-hit effects.
    

### Receiving Enemy Preparation

A receiving enemy without existing Poison immediately reaches three ordinary Poison stacks after receiving the complete ordinary spreading application.

This prepares the enemy for additional current HP DMG through subsequent eligible Poison-applying hits.

### Subsequent Damage

The next eligible hit that successfully applies Poison resolves its applicable additional ordinary HP DMG according to the resulting Poison state and damage activation rules.

### Example

An unaffected enemy receives three spread Poison stacks.

- The enemy reaches Poison (3).
    
- The enemy receives no immediate spreading DMG.
    
- Stored Poison DMG becomes available for applicable future calculations.
    
- The enemy can subsequently receive additional current HP DMG through eligible Poison-applying hits.
    

### Combination Distinction

Spreading can still complete an eligible status set and enable ordinary Poisonous Strikes or an applicable combination.

Independently established combination payoff DMG remains governed by its individual combination mechanics.

No ordinary Poison HP DMG is generated solely because spreading reaches a milestone.

---

## 47. Receiving Enemy Damage Scaling

Spreading transfers stored Poison DMG rather than previously calculated actual HP DMG.

### Not Inherited

The receiving enemy does not inherit the defeated enemy's:

- Maximum HP.
    
- Current HP.
    
- Absolute HP-based damage values.
    
- Effective calculated HP DMG percentage.
    
- DEF.
    
- DMG Vulnerability.
    
- DMG Resistance.
    
- Stability Barrier mitigation.
    

### Receiving Enemy Calculation

Subsequent eligible ordinary Poison HP DMG references the receiving enemy's own applicable:

- Current HP.
    
- Retained Poison progression.
    
- Accumulated stored Poison DMG.
    
- DEF.
    
- DMG Resistance.
    
- DMG Vulnerability.
    
- Stability Barrier state.
    

Applicable percentage-based combination effects instead reference the receiving enemy's own maximum HP.

### Design Intent

An enemy possessing exceptionally high HP cannot transfer its absolute HP-based damage values directly to weaker surrounding enemies.

Only the applicable stored offensive infection potential is transferred.

See [[Status Damage]] and [[Status Spreading]].

---

## 48. Spread Duration and Application Timestamps

Spread Poison stacks receive the applicable ordinary default Poison duration.

### Fresh Duration

The remaining duration of the defeated enemy's completed Poisonous Strikes effect does not determine the incoming spread duration.

### Receiving Pool Refresh

Incoming spread applications follow the ordinary receiving-pool duration rules.

**Resulting Duration = max(Current Remaining Duration, Incoming Duration)**

### Application Timestamps

New spread applications receive new application timestamps.

### Original Contributor Preservation

New application timestamps do not erase or replace the original contributor attribution carried by the spread values.

### Stored Offensive Independence

Previously retained receiving-pool contributions are not recalculated solely because spreading refreshes the applicable duration.

See [[Status Duration]] and [[Status Spreading]].

---

## 49. Spread Threshold Resolution

Spread Poison stacks behave as ordinary guaranteed stack applications for progression purposes.

### Sequential Applications

The three incoming spread applications resolve their relevant progression thresholds sequentially.

### Existing Ordinary Poison

A receiving enemy can already possess ordinary Poison belonging to the originating ownership context.

Incoming spread stacks contribute toward that existing eligible ordinary progression.

### Completion

Reaching six ordinary Poison stacks through spreading can activate:

- An eligible status combination.
    
- Ordinary Poisonous Strikes.
    
- Applicable stronger or equal completed-set replacement.
    

### Excess Applications

If additional spread applications remain after completion, they follow the ordinary completed-set and accumulating-set mechanics.

### No Specialized Overflow Pool

Ordinary spreading does not establish a separate exclusive overflow system.

### No Ordinary HP DMG

Crossing ordinary or completed Poison thresholds through spreading does not itself trigger additional ordinary current HP DMG.

---

## 50. Spread Contributor Attribution

Spreading preserves the applicable original contribution distribution of the originating completed Poison set.

### Proportional Attribution

Every original contributor retains their respective applicable stored offensive contribution proportion.

### Multiple Contributors Per Stack

An individual propagated Poison stack may carry attribution information belonging to multiple original contributors.

### Stack Count Independence

Individual contributor records do not create additional effective Poison stacks.

### Damage Duplication Restriction

Stored offensive values must not be duplicated merely because several players contributed to the originating completed set.

### Future Eligibility

Original contributors represented through retained spread stacks can qualify for subsequent Poisonous Strikes.

See [[Status Ownership]] and [[Status Spreading]].

---

## 51. Spread Attribution Example

An originating completed Poison set contains 12,000 stored Poison DMG.

|Contributor|Original Stored Contribution|Contribution Proportion|
|---|---|---|
|Player A|9,600|80%|
|Player B|2,400|20%|
|Total|12,000|100%|

Each eligible receiving enemy receives 6,000 total stored Poison DMG through three propagated stacks.

|Contributor|Received Stored Contribution|
|---|---|
|Player A|4,800|
|Player B|1,200|
|Total|6,000|

The receiving enemy gains three Poison stacks rather than additional stacks for every represented contributor.

Both original players retain their applicable proportional contribution information.

No actual DMG is inflicted by this ordinary spreading event.

---

## 52. Recursive Infection Spreading

Previously propagated Poison contributions can participate in subsequent ordinary Poisonous Strikes completion.

### Recursive Process

1. An enemy dies while carrying eligible Poisonous Strikes.
    
2. Nearby eligible enemies receive propagated Poison.
    
3. Propagated contributions become part of their respective ordinary Poison pools.
    
4. Additional applications can complete new Poison sets.
    
5. A subsequently defeated enemy can spread its own eligible completed Poison infection.
    

### Currently Retained Values

Future spreading references the relevant currently retained completed Poison values.

Earlier stored offensive values are not restored solely because spreading occurs again.

### Additional Contributions

New ordinary Poison applications can introduce:

- Additional stored offensive DMG.
    
- New contributor information.
    
- New Damage Category contributions.
    
- Applicable new stored critical properties.
    

### Contribution Recalculation

Future propagation recalculates contribution proportions from the currently relevant completed set.

### Damage Independence

Recursive spreading remains non-damaging unless an independently established combination mechanic generates its own damage effect.

### Design Intent

Strategic chain infections are intentionally permitted.

Potential excessive propagation efficiency remains subject to balancing.

See [[Status Spreading]] and [[Status Balancing]].

---

## 53. Independent Ownership Spreading

Different independent ownership contexts maintain separate Poison pools.

### Simultaneous Death Resolution

If several independent ownership contexts possess eligible completed Poison effects when an enemy dies:

- Each eligible context resolves its spreading independently.
    
- Each context references its own retained completed values.
    
- Each context performs its own eligible target selection.
    
- Each context preserves its own original contributor attribution.
    
- Each context can spread ordinary Poison to a maximum of three eligible enemies.
    

### Shared Receiving Targets

Independent ownership contexts may spread to the same receiving enemies.

Their respective Poison pools remain mechanically independent.

### No Cross-Party Consumption

One ownership context's spreading does not consume another context's retained completed Poison values.

See [[Status Ownership]] and [[Status Spreading]].

---

## 54. Spreading After Ownership Changes

Spreading preserves the ownership context responsible for the originating Poison effect.

### Contributor Departure

An original contributor changing parties does not automatically transfer existing Poison effects or subsequent propagation into their new ownership context.

### Contributor Absence

Existing eligible autonomous spreading can continue according to universal spreading rules when an original contributor:

- Dies.
    
- Disconnects.
    
- Leaves the affected area.
    
- Changes parties.
    

### Disbanded Parties

Retained effects belonging to a disbanded party may continue applicable autonomous propagation.

Former members cannot continue maintaining the disbanded ownership context through new ordinary player applications.

### Attribution

Original contributor attribution remains preserved according to the retained propagated contribution records.

Post-death participation and reward eligibility remain subject to future advanced gameplay testing.

See [[Status Ownership]] and [[Status Spreading]].

---

# VIII. Critical Strikes & Defensive Interactions

## 55. Critical Poison DMG

Additional ordinary current HP-based Poison DMG can provisionally critically strike.

### Critical Scaling

The applicable Critical DMG multiplier can multiply the calculated current HP-based Poison DMG.

### Conceptual Formula

**Critical Ordinary Poison DMG = Potential Current HP-Based Poison DMG × Applicable Critical DMG Multiplier**

### Example

Assume:

- Target current HP: 10,000.
    
- Effective HP DMG percentage: 0.6%.
    
- Applicable Critical DMG multiplier: 1.5.
    

Result:

- Ordinary potential Poison DMG: 60.
    
- Critical potential Poison DMG: 90.
    

The example excludes target-side mitigation.

### Critical Design Intent

Critical scaling should remain compatible with the general combat philosophy and intended Critical Chance values.

Potential interactions between high Critical DMG and percentage-based HP damage require playtesting.

### Combination Critical Mechanics

Individual Poison combinations retain their separately established critical mechanics.

Examples:

- [[Toxic Combustion]] preserves applicable stored Poison critical properties without an additional independent Toxic Blight critical roll.
    
- [[Venomous Stasis]] permits an independent additional damage critical roll and provisional double critical scaling.
    
- [[Synaptic Overload]] preserves original stored critical calculations but does not permit an independent retaliation critical roll.
    

These individual exceptions do not automatically modify ordinary Poison's critical calculation.

See [[Critical Hits]] and [[Status Balancing]].

---

## 56. Stored Critical Properties

Poison preserves applicable stored critical properties according to its offensive storage mechanics.

### General Restrictions

Previously resolved critical multipliers must not be unintentionally applied twice.

Explicitly established individual combination exceptions remain valid.

### Remaining Development

The exact relationship between:

- Originating attack critical strikes.
    
- Individual stored Poison critical properties.
    
- Application-triggered ordinary HP DMG critical rolls.
    
- Completed Poisonous Strikes critical properties.
    
- Propagated stored critical contributions.
    

Remains undecided.

### Spreading

Ordinary spreading does not deal DMG and does not independently perform an additional HP DMG critical strike.

The applicable transferred stored offensive properties remain preserved.

### Completed Set Replacement

Applicable stored critical contributions participate in completed-set strength comparisons.

See [[Critical Hits]] and [[Status Damage]].

---

## 57. Ordinary DEF Interaction

Poison's percentage-based HP DMG does not inherently bypass DEF.

This applies to both ordinary current HP-based damage and applicable maximum HP-based combination damage.

### Physical Poison

Applicable physical Poison DMG references corresponding physical DEF.

### Magical Poison

Applicable magical Poison DMG references corresponding magical DEF.

### Dynamic Mitigation

Applicable DEF is evaluated dynamically when actual Poison DMG occurs.

### Aggregated Resolution

Applicable physical and magical damage components follow universal aggregated damage resolution.

Corresponding flat DEF is not independently applied to every underlying contributing Poison record within the same aggregated damage component.

### Stored DMG Independence

DEF does not inherently reduce stored offensive Poison DMG.

### Individual Exceptions

Individual Poison combinations may establish specialized DEF penetration or defensive interactions.

See [[Status Damage]] and [[Damage Calculation]].

---

## 58. DMG Vulnerability

Applicable corresponding DMG Vulnerability can amplify ordinary Poison HP DMG according to the general damage framework.

### Physical Vulnerability

Applicable physical Vulnerability can amplify physical Poison DMG.

### Magical Vulnerability

Applicable magical Vulnerability can amplify magical Poison DMG.

### Stored Offensive Independence

Target-side Vulnerability does not inherently increase stored Poison DMG.

### HP Reference Distinction

Neither current HP-based nor maximum HP-based damage independently establishes a universal Vulnerability exception.

### Individual Exceptions

Individual Poison effects may explicitly exclude or modify particular Vulnerability interactions.

Their respective mechanics determine the applicable exceptions.

See [[Status Damage]] and [[Puncture]].

---

## 59. Status Chance Resistance

Poison Status Chance Resistance influences the probability of successfully applying ordinary Poison stacks.

### Unaffected Properties

Status Chance Resistance does not directly reduce:

- Retained stored Poison DMG.
    
- Ordinary milestone HP DMG percentages.
    
- Retained completed Poisonous Strikes strength.
    
- Propagated stored offensive values.
    

### Guaranteed Applications

Explicitly guaranteed Poison applications bypass applicable ordinary Status Chance Resistance.

They remain subject to applicable Application Immunity and individual restrictions.

### Spreading

Ordinary death-triggered Poison spreading follows the established guaranteed application mechanics.

See [[Status Application]] and [[Status Resistance]].

---

## 60. Poison DMG Resistance

Poison DMG Resistance affects actual applicable incoming Poison DMG.

### Affected Properties

Poison DMG Resistance can mitigate:

- Direct applicable Poison DMG.
    
- Ordinary additional current HP-based Poison DMG.
    
- Ordinary Poisonous Strikes HP DMG.
    
- Applicable maximum HP-based Poison combination DMG.
    
- Applicable flat Poison combination DMG.
    

### Unaffected Properties

Poison DMG Resistance does not inherently reduce:

- Ordinary Poison stack count.
    
- Stored offensive Poison DMG.
    
- Retained completed offensive values.
    
- Spreading stack count.
    
- Transferred stored Poison DMG.
    
- Poisonous Strikes contributor eligibility.
    

### Dynamic Resolution

Applicable Poison DMG Resistance is evaluated against the entity receiving actual Poison DMG.

### Resistance Above 100%

Poison DMG Resistance exceeding 100% does not convert actual Poison DMG into healing.

See [[Status Resistance]] and [[Status Damage]].

---

## 61. Complete Poison DMG Resistance and Immunity

### Complete DMG Resistance

An enemy possessing complete Poison DMG Resistance can ordinarily:

- Accumulate Poison stacks.
    
- Retain stored offensive Poison DMG.
    
- Reach ordinary Poisonous Strikes.
    
- Retain its eligible completed set.
    
- Participate in eligible Poison combinations.
    
- Enable death-triggered spreading while carrying an eligible completed Poison effect.
    

Actual applicable Poison DMG remains prevented.

### Application Immunity

Poison Application Immunity prevents corresponding Poison applications from succeeding.

This includes applicable guaranteed spread applications.

### Effect Immunity

Individually established Effect Immunity may prevent particular Poison effects without inherently removing ordinary retained stack accumulation.

### Resistance Distinction

Preventing actual Poison DMG does not automatically prevent the presence or transfer of stored infection potential.

Individual combinations may establish exceptions.

See [[Status Resistance]].

---

## 62. Stability Barrier Interaction

Poison's percentage-based HP DMG does not inherently bypass Stability Barriers.

### Actual Damage

- Applicable Stability Barriers protect the affected enemy against Poison HP DMG.
    
- Current HP-based scaling does not grant automatic Barrier penetration.
    
- Maximum HP-based scaling does not grant automatic Barrier penetration.
    
- Applicable actual Barrier DMG contributes toward combat participation.
    
- Ordinary damage overflow follows the general Stability Barrier rules.
    

### Stored Values

Stability Barrier mitigation does not inherently reduce stored offensive Poison DMG.

### HP Reference

Ordinary Poison references the affected enemy's current HP, not its current Stability Barrier capacity.

Percentage-based Poison combination effects reference maximum HP, not maximum Stability Barrier capacity, unless an individually established mechanic explicitly states otherwise.

### Status Application

Stability Barriers do not inherently prevent:

- Ordinary Poison applications.
    
- Poison stack accumulation.
    
- Guaranteed Poison spreading.
    
- Poisonous Strikes completion.
    

### Shielded Enemies

Enemies protected by Stability Barriers remain eligible spreading targets unless another applicable restriction prevents the application.

### Barrier Replacement and Replenishment

Barrier creation, stronger Barrier replacement and weaker Barrier replenishment follow [[Stability Barrier System]].

Changes to the affected entity's Barrier state do not inherently recalculate retained Poison offensive values.

### Individual Combinations

Individual Poison combinations may establish specialized Barrier interactions.

For example, [[Synaptic Overload]] performs an independent Lightning Charge-based cancellation protection calculation before its applicable retaliation damage resolves.

See [[Stability Barrier System]] and [[Status Damage]].

---

## 63. Invulnerability and Healing

### Invulnerability

Invulnerability prevents applicable actual DMG according to its established mechanics.

It does not inherently:

- Remove existing Poison stacks.
    
- Remove stored Poison DMG.
    
- Remove ordinary Poisonous Strikes.
    
- Suspend ordinary Poison expiration timers.
    

Applicable ordinary Poison applications remain subject to individual immunity and application restrictions.

### Healing

Ordinary healing does not inherently remove:

- Poison stacks.
    
- Stored Poison DMG.
    
- Poisonous Strikes.
    
- Completed spreading eligibility.
    

Because ordinary Poison references current HP, healing may increase the actual damage of subsequent ordinary percentage-based Poison damage instances.

Healing does not independently increase the retained offensive Poison percentage.

### Current HP Changes

Ordinary Poison HP DMG dynamically references the affected entity's applicable current HP when calculating each damage instance.

Previously stored offensive Poison DMG remains independent of current HP changes.

### Maximum HP Changes

Applicable percentage-based Poison combination effects dynamically reference the affected entity's current maximum HP.

Changes to maximum HP may therefore change actual combination damage without changing its retained offensive percentage.

### Cleansing Abilities

Healing abilities possessing explicitly established cleansing effects may remove applicable Poison contributions.

See [[Status Damage]], [[Status Resistance]] and [[Status Cleansing]].

---

## 64. Natural Status Synergies

Poison can interact with other statuses without forming an actual status combination.

### Impact and Fracture

Applicable corresponding DEF reduction can improve actual incoming Poison HP DMG.

It does not inherently increase stored offensive Poison DMG.

### Puncture and Breach

Applicable corresponding DMG Vulnerability can improve actual incoming Poison HP DMG.

Breach's specialized Stability Barrier interactions remain independently defined.

### Lightning Discharge

Applicable Attack Speed and Animation Speed buffs can increase the frequency of eligible successful Poison-applying hits.

They do not directly increase ordinary Poisonous Strikes duration.

### Ice and Freeze

Applicable Final Critical Chance Vulnerability may improve eligible Poison-related critical rolls.

Its exact interaction follows the final Poison critical calculation and applicable ownership restrictions.

### Fire and Slash

Poison's application-triggered HP DMG remains distinct from ordinary Burn and Slash DoT.

### Combination Independence

These natural status synergies do not require actual combination activation.

See [[Status Damage]].

---

# IX. Multiplayer Ownership & Attribution

## 65. Multiplayer Ownership

### Solo Players

Independent solo players ordinarily maintain independent Poison pools.

### Parties

Members of the same party contribute toward one shared Poison ownership context against each enemy.

Shared properties include:

- Ordinary accumulating Poison progression.
    
- Retained ordinary stored Poison DMG.
    
- One ordinary accumulating duration.
    
- One retained completed Poisonous Strikes set.
    
- One independent completed-set duration.
    

### Contributor Eligibility

Ordinary Poisonous Strikes contributor eligibility is determined by the retained completed set rather than party membership alone.

### Independent Ownership Contexts

Independent players and parties retain separate:

- Ordinary Poison stacks.
    
- Stored Poison DMG.
    
- Ordinary accumulating durations.
    
- Completed Poisonous Strikes sets.
    
- Completed durations.
    
- Eligible contributors.
    
- Combination availability.
    
- Death-spreading eligibility.
    

Ordinary applications from one ownership context do not automatically modify another context's retained Poison pools.

See [[Status Ownership]].

---

## 66. Ownership Changes

Party joining, leaving, merging and disbanding follow [[Status Ownership]].

### Retained Contributions

Previously contributed Poison stacks do not automatically disappear or transfer when their original contributor changes ownership contexts.

### Completed Set Retention

Applicable completed Poisonous Strikes ownership merges follow universal completed-set retention rules.

### Independent Timers

Ordinary accumulating duration and completed-set duration remain mechanically distinct.

### Eligibility Changes

The exact treatment of retained ordinary Poisonous Strikes eligibility when contributors leave or join parties remains subject to implementation review.

Original stored contributor attribution remains preserved.

### Companion Contributions

Companion-generated Poison follows the applicable owner-based contribution and attribution framework.

Exact companion Poisonous Strikes eligibility remains subject to implementation.

---

## 67. Poison DMG Attribution

Poison preserves individual contribution attribution within its applicable retained offensive records.

### Stored Contributions

Every retained ordinary or completed Poison contribution preserves its original contributor information.

### Proportional Attribution

Applicable actual generated Poison DMG follows the established individual proportional attribution framework.

### Damage Category Separation

Physical and magical contribution records are resolved according to their applicable actual damage components and mitigation.

### Triggering Player Distinction

The player responsible for triggering an eligible Poison HP DMG event does not automatically acquire ownership over every retained contributing stack.

### Remaining Development

The exact division of application-triggered HP DMG attribution between:

- The player triggering the damage event.
    
- Original ordinary Poison contributors.
    
- Completed Poisonous Strikes contributors.
    
- Original propagated contributors.
    

Remains subject to final participation and damage attribution review.

### Combination-Specific Attribution

Individual Poison combinations may establish their own attribution models.

A provisional 50/50 attribution model currently exists for:

- [[Venomous Stasis]] additional Poison DMG.
    
- [[Synaptic Overload]] retaliation.
    

These models distribute actual damage between applicable original contributors and the player generating the additional damage opportunity.

The 50/50 model is not automatically applied to ordinary Poison or ordinary Poisonous Strikes.

Synaptic Overload's incorporated Poisonous Strikes retain ordinary Poisonous Strikes attribution rules rather than automatically adopting its retaliation-specific model.

See [[Status Ownership]], [[Status Damage]] and [[Participation and Loot]].

---

## 68. Replacement Attribution and Participation

### Stronger or Equal Completed Replacement

Successful completed-set replacement introduces its own retained contribution records and future contributor attribution.

### Weaker Completed Rejection

A weaker rejected completed set does not acquire attribution over the retained stronger Poisonous Strikes effect.

### Historical Participation

Previously earned applicable:

- Actual DMG attribution.
    
- Aggro.
    
- Combat participation.
    

Remain preserved through replacement, cleansing and expiration.

### Ordinary Application Contribution

The universal applicability and numerical weighting of successful status application contribution credit remain subject to the participation system review.

### Aggro

Actual Poison-generated DMG contributes toward aggro according to the general aggro mechanics.

Ordinary stack accumulation does not independently establish additional application-based aggro.

See [[Participation and Loot]], [[Targeting and Aggro]] and [[Status Ownership]].

---

## 69. Recursive Status Application Restrictions

Ordinary Poison-generated HP DMG does not inherently perform additional ordinary Status Chance rolls.

### Ordinary Damage Restrictions

Additional ordinary Poison HP DMG does not inherently:

- Apply additional Poison stacks.
    
- Apply other fundamental statuses.
    
- Trigger ordinary on-hit effects.
    
- Generate Stability refunds.
    
- Generate lifesteal.
    

### Explicit Propagation

Death-triggered Poison spreading is an individually established scripted status application.

It is not an ordinary attack hit.

### Combination Exceptions

Explicitly established specialized combination mechanics may generate additional status applications or other effects.

Individual combination-generated damage does not automatically inherit unrestricted ordinary on-hit eligibility.

See [[Status Application]], [[Status Damage]] and [[Status Spreading]].

---

## 70. Contributor Absence and Enemy Transformation

### Contributor Absence

Existing Poison contributions remain active when their originating contributor:

- Dies.
    
- Disconnects.
    
- Leaves the affected area.
    
- Changes parties.
    

Original stored properties and attribution remain preserved.

Applicable ownership, expiration and autonomous propagation rules continue governing retained contributions.

### Enemy Transformation

Enemy transformation without actual death does not inherently remove:

- Ordinary Poison stacks.
    
- Stored ordinary Poison DMG.
    
- Completed Poisonous Strikes.
    
- Retained completed Poison DMG.
    
- Applicable contributor records.
    

### Transformation and Spreading

Transformation without actual death does not inherently trigger ordinary death-exclusive Poison spreading.

Individual enemy mechanics may establish exceptions.

### Future Post-Death Review

The persistence of stored offensive contributions after contributor death remains established for now.

Advanced gameplay testing must investigate:

- Post-death damage attribution.
    
- Post-death participation credit.
    
- Loot eligibility.
    
- Reward distribution.
    
- Encounter participation requirements.
    
- Potential exploitation of persistent offensive contributions.
    
- Autonomous propagation after contributor death.
    

Preserving original damage attribution does not independently guarantee reward or loot eligibility.

See [[Status Ownership]], [[Status Spreading]] and [[Participation and Loot]].

---

# X. Poison Combinations

## 71. Poison Status Combinations

Poison can participate in compatible elemental and physical-elemental combinations.

### Elemental Combinations

|Elemental Partner|Combination|
|---|---|
|[[Fire]]|[[Toxic Combustion]]|
|[[Ice]]|[[Venomous Stasis]]|
|[[Lightning]]|[[Synaptic Overload]]|

### Physical Combinations

|Physical Partner|Required State|Combination|
|---|---|---|
|[[Slash]]|Laceration|[[Viral Wounds]]|
|[[Impact]]|Fracture|[[Corrosion]]|
|[[Puncture]]|Breach|[[Toxic Infiltration]]|

### General Requirements

- Applicable constituent completion requirements must be fulfilled.
    
- Physical constituents require their enhanced states.
    
- Solo players and parties can activate combinations.
    
- One player can supply both constituent statuses.
    
- Different party members can supply the respective constituent statuses.
    
- Applicable ownership and participation restrictions must be fulfilled.
    
- Applicable physical World Stabilization restrictions must permit activation.
    

See [[Status Combinations]].

---

## 72. Poison Combination Eligibility

Eligible combinations take priority over ordinary Poisonous Strikes resolution when applicable.

### Completed Set Availability

An active eligible completed Poison set can remain available for subsequent compatible combination activation according to its individual mechanics.

### Fixed-Duration Availability

Ordinary Poisonous Strikes combination availability follows its retained completed duration.

Ordinary accumulating Poison applications do not automatically refresh that completed duration.

### Complete DMG Resistance

Complete Poison DMG Resistance does not inherently prevent completed-set combination eligibility.

### Spread Completion

Guaranteed spreading can complete a relevant Poison set and enable eligible combination activation.

### Rejected Combination Candidates

Evaluating an eligible combination does not automatically consume its constituents.

If a candidate is rejected according to its individual activation or replacement requirements:

- Preserve applicable constituent values.
    
- Evaluate alternative eligible combinations according to established priority rules.
    
- Resolve ordinary payoffs if no eligible combination successfully activates.
    

### Individual Requirements

Individual combinations may establish specialized:

- Completion requirements.
    
- Stored Poison DMG requirements.
    
- Eligibility restrictions.
    
- Resistance interactions.
    
- Immunity interactions.
    

See [[Status Combinations]].

---

## 73. Toxic Combustion

[[Toxic Combustion]] possesses established specialized interactions with Poisonous Strikes and Fire's Combustion mechanics.

### Preserved Ordinary Poisonous Strikes

Toxic Combustion preserves ordinary Poisonous Strikes without consuming or refreshing its completed set.

Because the retained Poisonous Strikes remains an ordinary independent Poison effect, its percentage-based DMG references current HP.

Toxic Combustion does not convert this independently preserved ordinary effect into a maximum HP-based combination effect.

### Toxic Blight

Toxic Combustion converts applicable ordinary Combustion Burn and Heat propagation into Toxic Blight.

Toxic Blight:

- Deals applicable flat Poison DMG.
    
- Deals applicable maximum HP-based Poison DMG.
    
- Exists independently of ordinary Poison stack accumulation.
    
- Retains its own established damage scaling.
    
- Retains its own established spreading mechanics.
    
- Retains its own established replacement and ownership rules.
    

### HP Reference Distinction

- Ordinary preserved Poisonous Strikes: Current HP.
    
- Toxic Blight percentage-based component: Maximum HP.
    
- Toxic Blight flat component: Retained applicable offensive values.
    

### Spreading Priority

Applicable ordinary Poison spreading resolves before Toxic Blight spreading.

### Ordinary Poison Independence

Toxic Blight does not establish conventional DoT as part of ordinary Poison.

See [[Toxic Combustion]].

---

## 74. Venomous Stasis

[[Venomous Stasis]] combines completed Poison and Ice sets.

### Constituent Consumption

Venomous Stasis consumes the contributing completed Poison set and its associated ordinary Poisonous Strikes effect.

Independently accumulated incomplete ordinary Poison remains unaffected.

### Additional Damage

Venomous Stasis generates additional Magical Poison DMG through eligible direct hits.

Its additional damage:

- Scales with retained Ice and Poison offensive values.
    
- Does not introduce a percentage-based HP damage component.
    
- Retains constant stored offensive values.
    
- Uses current target-side mitigation.
    
- Performs independent critical rolls.
    
- Provisionally permits double critical scaling.
    

### Duration

Eligible hits extend its remaining duration through a shared diminishing returns progression.

Associated crowd-control extensions follow the separately established Venomous Stasis mechanics.

These extensions do not restore the superseded ordinary Poisonous Strikes duration-extension system.

### Ordinary Poison Independence

New ordinary Poison can accumulate while Venomous Stasis remains active.

Newly established ordinary Poisonous Strikes can coexist with Venomous Stasis.

Such ordinary Poisonous Strikes retain current HP-based damage.

### Attribution

Additional Venomous Stasis damage uses the provisional 50/50 original-contributor and triggering-player attribution model.

### HP Reference

The ordinary current HP versus combination maximum HP distinction does not modify Venomous Stasis's flat additional Poison DMG.

See [[Venomous Stasis]].

---

## 75. Synaptic Overload

[[Synaptic Overload]] combines completed Poison and Lightning sets.

### Constituent Consumption

Synaptic Overload consumes the contributing completed Poison and Lightning sets.

The consumed ordinary Poisonous Strikes effect is functionally incorporated into the combination.

Independently accumulated incomplete ordinary Poison remains unaffected.

### Incorporated Poisonous Strikes

Synaptic Overload's incorporated Poisonous Strikes:

- Reference maximum HP.
    
- Retain the consumed Poison set's applicable stored offensive scaling.
    
- Remain active throughout the combination's five-second duration.
    
- Can be triggered by eligible members of the owning group.
    
- Retain applicable ordinary Poisonous Strikes attribution rules.
    
- Retain separately established applicable critical mechanics.
    

Its expanded group eligibility does not modify ordinary Poisonous Strikes contributor requirements.

### Retaliation

Synaptic Overload generates maximum HP-based Magical Poison retaliation.

Retaliation:

- Scales with stored Lightning Charge and Poison offensive values.
    
- Retains its calculated offensive percentage.
    
- Dynamically references current maximum HP.
    
- Does not perform an independent critical roll.
    
- Does not independently use the targeted player's offensive attributes.
    
- Is restricted to once per attack per owning group.
    

### Attack Cancellation

Attack cancellation follows its independent eligibility and protection framework.

Cancellation protection dynamically references applicable current Lightning resistance and Stability Barrier properties.

These calculations do not independently modify retaliation damage strength.

### Attribution

Retaliation uses a provisional 50/50 attribution model.

The incorporated Poisonous Strikes effect retains its separate ordinary attribution framework.

### Ordinary Poison Coexistence

New ordinary Poisonous Strikes can coexist with Synaptic Overload's incorporated Poisonous Strikes, for now.

When both effects are independently eligible, ordinary Poisonous Strikes resolves before the incorporated combination effect.

### HP Reference

- Ordinary Poisonous Strikes: Current HP.
    
- Incorporated Poisonous Strikes: Maximum HP.
    
- Retaliation: Maximum HP.
    

See [[Synaptic Overload]].

---

## 76. Viral Wounds

[[Viral Wounds]] establishes specialized interactions between Poison and Laceration.

### Fundamental Compatibility

Viral Wounds must remain compatible with:

- Ordinary application-triggered current HP DMG.
    
- Applicable combination-specific maximum HP DMG.
    
- Retained Poison offensive values.
    
- Applicable physical combination ownership.
    
- Constituent restoration rules.
    
- Slash World Stabilization.
    

### Individual Consolidation

Its exact contemporary interactions with ordinary Poisonous Strikes, incorporated Poison effects and specialized spreading must be verified during its individual mechanical review.

Older mechanics relying on the superseded ordinary Poison DoT framework require reconciliation.

Do not introduce an additional maximum HP-based effect solely because Viral Wounds is a Poison combination.

The maximum HP reference applies where the combination actually possesses an established percentage-based HP damage component.

See [[Viral Wounds]].

---

## 77. Corrosion

[[Corrosion]] establishes specialized interactions between Poison and Fracture.

### Fundamental Compatibility

Corrosion must remain compatible with:

- Ordinary current HP-based Poison DMG.
    
- Applicable incorporated maximum HP-based Poisonous Strikes.
    
- Retained Poison offensive values.
    
- Specialized DEF reduction mechanics.
    
- Applicable physical combination ownership.
    
- Constituent restoration rules.
    
- Impact World Stabilization.
    

### HP Reference

Percentage-based Poison effects incorporated into Corrosion reference maximum HP.

Independently accumulated or independently preserved ordinary Poison effects continue referencing current HP.

### Individual Consolidation

The exact distinction between preserved ordinary and incorporated Poisonous Strikes must remain consistent with Corrosion's individually established constituent and damage mechanics.

Remaining interactions must be verified during its individual mechanical review.

See [[Corrosion]].

---

## 78. Toxic Infiltration

[[Toxic Infiltration]] establishes specialized interactions between Poison and Breach.

### Fundamental Compatibility

Toxic Infiltration must remain compatible with:

- Ordinary current HP-based Poison DMG.
    
- Applicable combination-specific maximum HP-based Poison DMG.
    
- Retained Poison offensive values.
    
- Specialized Vulnerability mechanics.
    
- Applicable physical combination ownership.
    
- Constituent restoration rules.
    
- Puncture World Stabilization.
    

### HP Reference

Its established combination-specific percentage-based Poison damage references maximum HP.

Independent ordinary Poison effects continue referencing current HP.

### Individual Consolidation

The exact interactions between its percentage-based damage, Vulnerability progression, Poison application requirements and independent ordinary Poison effects must be verified during its individual mechanical review.

See [[Toxic Infiltration]].

---

## 79. Poison Combination Scaling Overview

|Effect|HP Reference|
|---|---|
|Ordinary Poison (3–5 stacks)|Current HP|
|Ordinary Poisonous Strikes|Current HP|
|Ordinary Poisonous Strikes preserved by Toxic Combustion|Current HP|
|Toxic Blight percentage-based component|Maximum HP|
|Toxic Blight flat component|Retained offensive values|
|Venomous Stasis additional Poison DMG|Retained offensive values|
|Synaptic Overload incorporated Poisonous Strikes|Maximum HP|
|Synaptic Overload retaliation|Maximum HP|
|Corrosion incorporated percentage-based Poison effects|Maximum HP|
|Toxic Infiltration combination-specific HP DMG|Maximum HP|
|Viral Wounds percentage-based component, if applicable|Maximum HP|

### Individual Scaling

Individual Poison combinations can reference applicable:

- Ordinary stored Poison DMG.
    
- Retained completed Poison DMG.
    
- Stored critical properties.
    
- Physical and magical contribution distribution.
    
- Original contributor attribution.
    
- HP DMG percentages.
    
- Diminishing-return scaling.
    
- Specialized progression.
    

No universal scaling formula exists for all Poison combinations.

### Fundamental DoT Distinction

Ordinary Poison does not possess conventional DoT.

An individually established Poison combination may generate its own specialized DoT without restoring the superseded ordinary Poison DoT system.

### Vulnerability Interactions

Individual combinations determine whether their specialized Vulnerability effects amplify:

- Ordinary Poison HP DMG.
    
- Combination-generated Poison DMG.
    
- Other applicable damage sources.
    

See [[Status Damage]] and [[Status Combinations]].

---

## 80. Combination Spreading Philosophy

Poison combinations should preserve the infection and spreading identity of Poison where applicable.

### Potential Individual Modifications

Individual combinations may modify:

- Spreading radius.
    
- Maximum receiving targets.
    
- Spread stack count.
    
- Transferred stored offensive strength.
    
- Spreading eligibility.
    
- HP DMG behavior.
    
- Specialized infection effects.
    
- Duration.
    
- Original contributor attribution.
    
- Defensive interactions.
    

These potential modifications are design possibilities rather than universally established rules.

### Fundamental Spreading Default

Spreading should ordinarily transfer base Poison rather than automatically duplicating an entire active combination.

### Damage Distinction

Ordinary Poison spreading remains non-damaging.

Specialized combination-generated spreading DMG must be explicitly established by the corresponding combination.

### Consumed Completed Sets

Consuming an ordinary completed Poisonous Strikes set does not automatically preserve its ordinary spreading eligibility.

Individual combinations determine whether their incorporated or retained effects possess applicable spreading mechanics.

See [[Status Spreading]].

---

## 81. Elemental Combination Ownership

Poison's elemental combinations follow the universal elemental combination ownership framework.

### Independent Instances

Independent ownership contexts can retain their own eligible instances of the same elemental Poison combination.

### Replacement and Refreshing

Applicable combination replacement and refreshing follow universal completed-effect rules unless the individual combination establishes an exception.

### Ordinary Poison Interaction

Individual combinations determine whether ordinary Poison can:

- Accumulate independently.
    
- Preserve Poisonous Strikes.
    
- Consume Poisonous Strikes.
    
- Contribute stored offensive DMG.
    
- Trigger additional effects.
    
- Generate specialized spreading.
    

See [[Status Combinations]] and [[Status Ownership]].

---

## 82. Physical Combination Ownership

Poison's physical combinations follow the universal physical combination ownership framework.

### Enemy-Wide Instances

Only one retained active instance of each individual physical Poison combination can exist against the same enemy.

### Physical Ownership Restriction

An ownership context can ordinarily own only one active physical combination of the corresponding physical status family.

### Participation

Eligible independent ownership contexts can contribute according to applicable physical combination participation restrictions.

Participation does not automatically transfer ownership.

### Distinction

Poison does not establish an additional physical combination ownership category.

Its physical combinations inherit the corresponding Slash, Impact or Puncture restrictions.

See [[Status Combinations]] and [[Status Ownership]].

---

## 83. Individual Combination Rules

Individual Poison combinations determine their applicable:

- Ordinary Poison consumption or preservation.
    
- Poisonous Strikes consumption or preservation.
    
- Ordinary accumulating stack interactions.
    
- Contributor eligibility.
    
- Stored Poison DMG scaling.
    
- Percentage-based HP DMG behavior.
    
- Critical strike behavior.
    
- Diminishing-return progression.
    
- Additional flat DMG.
    
- Specialized DoT.
    
- DEF interactions.
    
- DMG Vulnerability interactions.
    
- Stability Barrier interactions.
    
- Duration.
    
- Duration extensions.
    
- Additional Poison applications.
    
- Spreading.
    
- Specialized progression.
    
- Cleansing.
    
- Expiration effects.
    
- Lingering phases.
    

### Remembered Constituent Records

Physical Poison combinations must retain sufficient information about their original contributing Poison stacks to resolve potential cleansing.

### Individual Exceptions

An explicitly established individual combination exception does not automatically modify ordinary Poison or unrelated combinations.

See [[Status Combinations]] and [[Status Cleansing]].

---

## 84. World Stabilization Interactions

Poison does not possess an ordinary physical World Stabilization category.

### Physical Poison Combinations

Applicable World Stabilization belongs to the corresponding physical constituent:

- Viral Wounds: Slash Stabilization.
    
- Corrosion: Impact Stabilization.
    
- Toxic Infiltration: Puncture Stabilization.
    

### Ordinary Poison

An applicable physical stabilization restriction does not inherently prevent:

- Ordinary Poison applications.
    
- Ordinary Poison accumulation.
    
- Eligible ordinary current HP DMG.
    
- Ordinary Poisonous Strikes.
    
- Eligible completed-set replacement.
    
- Eligible ordinary spreading.
    
- Eligible elemental combinations.
    

### Restricted Physical Combinations

Applicable physical World Stabilization can prevent activation of the corresponding physical Poison combination.

Individual combinations determine their stabilization timing and duration.

### Cleansing

Cleansing a physical Poison combination does not trigger a new World Stabilization restriction.

Existing applicable stabilization restrictions remain unaffected.

See [[World Stabilization]].

---

# XI. Visual Representation & Lore

## 85. Visual Representation

### Ordinary Poison

Visual representation should communicate:

- Current ordinary accumulating stack count.
    
- Remaining ordinary shared duration.
    
- Initial infection.
    
- Third-stack offensive eligibility.
    
- Increased fourth- and fifth-stack progression.
    

### Poisonous Strikes

Poisonous Strikes should remain visually distinguishable from ordinary accumulating Poison.

Its representation should communicate:

- Active completed Poisonous Strikes.
    
- Remaining completed duration.
    
- Independent existence alongside ordinary Poison accumulation.
    
- Applicable completed infection identity.
    

### Independent Timers

When ordinary accumulating Poison and Poisonous Strikes coexist, their respective remaining durations should remain independently understandable.

### Additional Damage Feedback

Ordinary percentage-based Poison DMG should possess recognizable damage feedback.

Where necessary, distinguish:

- Ordinary current HP-based Poison DMG.
    
- Combination-owned maximum HP-based Poison DMG.
    
- Flat additional Poison combination DMG.
    
- Specialized combination DoT.
    
- Direct ordinary Poison attacks.
    

### Spreading

Ordinary spreading should communicate the transfer of infection between the defeated enemy and eligible receiving enemies.

Its visual representation should not imply immediate damage when only stored offensive infection potential is transferred.

### Combination Representation

Each Poison combination possesses its own visual distinction.

Exact visual effects, status icons, audio and presentation remain subject to [[Status Visuals]].

---

## 86. Lore

Poison represents an accumulating infection within the affected entity.

The first applications establish infection potential.

Further applications increase the infection's offensive effectiveness until Poisonous Strikes becomes available.

Ordinary Poison exploits the affected entity's remaining vitality.

Its offensive effectiveness naturally decreases as that vitality diminishes.

Interactions with other statuses can alter the infection's behavior, allowing specialized combinations to overcome ordinary Poison's natural limitations.

An entity's ability to resist Poison DMG does not inherently determine how much infection potential exists within it.

Unlike physical structural damage, ordinary Poison accumulation dissipates simultaneously when its corresponding duration expires.

An eligible completed infection can propagate to nearby entities upon the affected entity's death.

---

# XII. Development & Balancing

## 87. Superseded Mechanics

The following previously recorded ordinary Poison mechanics are removed:

- Conventional ordinary Poison DoT.
    
- Three-stack DoT totaling 5% maximum HP.
    
- Six-stack DoT totaling 15% maximum HP.
    
- Initiator-exclusive 1% maximum HP DMG through ordinary attacks.
    
- Automatic 0.5% maximum HP DMG bonus for non-contributing party members.
    
- Poisonous Strikes duration extensions through ordinary attacks.
    
- Diminishing duration-extension sequence of +1.0, +0.8, +0.6, +0.4, +0.2, +0.05 and 0 seconds.
    
- Spreading immediately upon reaching six ordinary stacks.
    
- Unlimited spreading targets within an area.
    
- Fixed additive flat DMG scaling from stored Poison DMG.
    
- Fixed stored DMG multipliers of 0.00005 and 0.0001.
    
- Exclusively player-specific Poison accumulation within the same party.
    
- Unconditional newest completed Poisonous Strikes replacement.
    
- Refreshing retained Poisonous Strikes through weaker completed sets.
    
- Immediate ordinary HP DMG generated solely by spreading.
    
- Universal maximum HP-based damage for ordinary Poison.
    
- Maximum HP-based ordinary Poisonous Strikes.
    

These mechanics are superseded by the current ordinary Poison design.

Individual combinations may possess explicitly established exceptions.

### Current HP Scaling Replacement

Ordinary Poison now references current HP.

Percentage-based Poison effects incorporated into combinations reference maximum HP.

This change does not independently modify existing stored offensive scaling, critical calculations or mitigation.

---

## 88. Current Parameter Overview

|Parameter|Current Value|Classification|
|---|---|---|
|Maximum ordinary building stacks|6|Established|
|Initial offensive milestone|3 stacks|Established|
|Third-stack base current HP DMG|0.125%|Provisional|
|Fourth-stack base current HP DMG|0.250%|Provisional|
|Fifth-stack base current HP DMG|0.375%|Provisional|
|Completed base current HP DMG|0.500%|Provisional|
|Ordinary HP DMG reference|Current HP|Established|
|Incorporated combination HP DMG reference|Maximum HP|Established|
|HP reference evaluation|Dynamic per damage instance|Established|
|Ordinary accumulating duration|5 seconds|Provisional|
|Poisonous Strikes base duration|5 seconds|Current design|
|Ordinary completed duration refreshing|Not permitted|Established|
|Ordinary completed duration extensions|Not permitted|Established|
|Stronger completed set|Replace|Established|
|Equal completed set|Replace|Established|
|Weaker completed set|Reject without refreshing|Established|
|Ordinary conventional DoT|None|Established|
|HP DMG activation|Eligible successful Poison-applying hit|Established|
|Maximum ordinary HP DMG events per individual hit|1|Established|
|Dedicated internal cooldown|None|Established|
|Stored DMG scaling|Diminishing returns|Established|
|Exact diminishing-return formula|Undetermined|Balancing|
|Independent flat DMG from ordinary stored Poison|None|Established|
|Completed and accumulating timers|Independent|Established|
|Completed contributor requirement|At least one retained contribution|Established|
|Ordinary non-contributing group eligibility|No|Established|
|Completed Poison sets per ownership context per enemy|1|Established|
|Independently accumulating ordinary sets|1|Established|
|Ordinary spread trigger|Eligible enemy death|Established|
|Maximum ordinary spread targets|3|Established|
|Ordinary spread stacks per target|3|Established|
|Transferred stored DMG per target|50% of completed set|Established|
|Stored spread DMG divided between targets|No|Established|
|Ordinary spreading deals immediate DMG|No|Established|
|Ordinary spreading radius|Undetermined|Balancing|
|Spread applications|Guaranteed|Established|
|Spread application timestamps|New|Established|
|Original spread contributor attribution|Preserved|Established|
|Recursive ordinary spreading|Permitted|Established|
|Natural ordinary stack expiration|Simultaneous|Established|
|Limited ordinary cleansing|FIFO|Established|
|Remaining stacks after limited completed cleansing|Exactly 3|Established|
|Restored ordinary duration after completed cleansing|Default duration|Established|
|Natural completed expiration restores stacks|No|Established|
|Complete ordinary cleansing restores stacks|No|Established|
|HP DMG inherently bypasses DEF|No|Established|
|HP DMG inherently bypasses Barriers|No|Established|
|Critical ordinary current HP DMG|Permitted|Provisional|
|Exact ordinary critical calculation|Undetermined|Implementation|
|Complete Poison DMG Resistance prevents ordinary accumulation|No|Established|
|Application Immunity prevents guaranteed spreading|Yes|Established|

---

## 89. Special Rules and Exceptions

Poison possesses the following established individual mechanics:

- Ordinary Poison does not deal conventional DoT.
    
- Ordinary Poison generates application-triggered current HP DMG.
    
- Ordinary HP DMG becomes available beginning at three Poison stacks.
    
- Additional HP DMG increases with ordinary stack milestones.
    
- Stored offensive Poison DMG increases the applicable HP DMG percentage through diminishing returns.
    
- Stored Poison DMG does not independently provide an additional flat DMG component.
    
- Ordinary additional HP DMG requires an eligible successful Poison-applying hit.
    
- Multiple successful applications originating from one hit do not independently multiply ordinary HP DMG event count.
    
- Ordinary Poison HP DMG possesses no dedicated internal cooldown.
    
- Poisonous Strikes uses a fixed completed duration.
    
- Ordinary accumulating Poison and completed Poisonous Strikes use independent expiration timers.
    
- New ordinary applications do not automatically increase retained Poisonous Strikes strength.
    
- Stronger or equally strong completed Poison sets replace the existing completed set.
    
- Successful completed replacement begins a fresh completed duration.
    
- Weaker completed sets are rejected without refreshing the retained completed duration.
    
- Ordinary Poisonous Strikes eligibility is restricted to contributors represented within its retained completed set.
    
- Party membership alone does not grant ordinary Poisonous Strikes eligibility.
    
- Eligible contributors receive the same applicable completed-set HP DMG percentage.
    
- Natural completed-set expiration does not restore ordinary constituent stacks.
    
- Limited completed-set cleansing removes the three oldest remembered constituent stacks through FIFO.
    
- Surviving completed constituent records compete with independently accumulated ordinary Poison during cleansing restoration.
    
- Limited completed-set restoration leaves exactly three ordinary Poison stacks with a fresh default duration.
    
- Ordinary spreading occurs upon eligible enemy death rather than sixth-stack completion.
    
- Ordinary spreading affects up to three eligible nearby enemies per originating ownership context.
    
- Every selected enemy receives three guaranteed ordinary Poison applications.
    
- Each selected enemy receives 50% of the originating completed set's stored offensive values.
    
- Stored spreading values are not divided between receiving enemies.
    
- Ordinary spreading does not independently generate damage.
    
- Ordinary spreading preserves original contributor attribution.
    
- Recursive infection spreading is permitted.
    
- Propagated contributor records can establish future completed-set eligibility.
    
- Complete Poison DMG Resistance does not inherently prevent Poison accumulation or infection spreading.
    
- Independently preserved ordinary Poison effects retain current HP-based scaling.
    
- Incorporated percentage-based Poison combination effects reference maximum HP.
    
- Individual combinations may establish specialized exceptions without modifying ordinary Poison universally.
    

---

## 90. Numerical Balancing Requirements

The following considerations remain subject to [[Status Balancing]].

### Ordinary Offensive Scaling

- Third-, fourth- and fifth-stack base percentages.
    
- Completed Poisonous Strikes base percentage.
    
- Stored Poison DMG calculation.
    
- Diminishing-return formula.
    
- Maximum attainable HP DMG percentages.
    
- Early-game and late-game Poison effectiveness.
    
- Ordinary Poison effectiveness against healthy enemies.
    
- Ordinary Poison effectiveness against severely injured enemies.
    
- Minimum damage and rounding behavior.
    

### Current HP Versus Maximum HP

- Relative strength of ordinary and incorporated Poisonous Strikes.
    
- Ordinary Poison's declining damage against injured enemies.
    
- Maximum HP-based combination effectiveness against bosses.
    
- Relative importance of successful combination activation.
    
- Interaction with enemy healing.
    
- Interaction with changing maximum HP.
    
- Interaction with high attack frequency.
    

### Critical Scaling

- Ordinary HP DMG critical eligibility.
    
- Applicable critical attributes.
    
- Stored critical properties.
    
- Interaction between attack critical strikes and Poison HP DMG critical rolls.
    
- Prevention of unintended double critical scaling.
    
- Explicit combination-specific critical exceptions.
    

### Damage Categories

- Distribution between physical and magical HP DMG components.
    
- Aggregated DEF application.
    
- Mixed Damage Category spreading.
    
- Contribution attribution across independently mitigated damage components.
    

### Duration

- Ordinary five-second base duration.
    
- Completed five-second duration.
    
- Resistance-related duration interactions.
    
- Completed-set replacement frequency.
    

### Spreading

- Ordinary spreading radius.
    
- Infection propagation efficiency.
    
- Recursive spreading strength.
    
- Effective enemy grouping.
    
- Relative efficiency of newly generated and propagated offensive contributions.
    
- Potential excessive propagation or participation exploits.
    

### Multiplayer

- Relative offensive value of individual and shared accumulation.
    
- Contributor-specific eligibility.
    
- Proportional damage attribution.
    
- Ordinary triggering-player attribution.
    
- Participation credit for successful applications.
    
- Original contributor persistence after death.
    
- Companion contribution behavior.
    

No finalized numerical balancing decisions are introduced by this section.

---

## 91. Technical Implementation Requirements

The following implementation considerations remain relevant:

### Status Storage

- Independent ordinary and completed Poison pools.
    
- Individual ordinary stack records.
    
- Retained completed six-stack records.
    
- Stored offensive snapshots.
    
- Stored Damage Category records.
    
- Stored critical properties.
    
- Original contributor records.
    
- Ownership context identification.
    
- Application timestamps.
    
- Multi-contributor propagated stack records.
    

### Damage Resolution

- Dynamic current HP references for ordinary Poison.
    
- Dynamic maximum HP references for incorporated percentage-based combination effects.
    
- Independent ordinary and combination damage calculations.
    
- Ordinary once-per-hit damage restriction.
    
- Sequential threshold progression.
    
- Deterministic completion resolution.
    
- Completed-set replacement comparisons.
    
- Applicable aggregated physical and magical damage calculations.
    
- Dynamic target-side mitigation.
    
- Applicable critical calculations.
    
- Prevention of unintended recursive status applications.
    

### Duration

- Independent ordinary accumulating and completed timers.
    
- Ordinary duration refreshing.
    
- Fixed completed duration.
    
- Equal-or-stronger completed replacement.
    
- Simultaneous ordinary natural expiration.
    
- Independent combination-owned durations.
    

### Cleansing

- FIFO ordinary cleansing.
    
- Remembered completed constituent records.
    
- Three-oldest completed record removal.
    
- Strongest-three restoration comparisons.
    
- Fresh ordinary restoration duration.
    
- Complete cleansing without restoration.
    
- Physical combination constituent restoration.
    
- Individual elemental combination cleansing rules.
    

### Spreading

- Eligible enemy death recognition.
    
- Per-ownership-context spreading.
    
- Proximity-based receiving-target selection.
    
- Three-target restriction.
    
- Guaranteed three-stack applications.
    
- Stored-value transfer.
    
- Original contributor preservation.
    
- Sequential spread threshold processing.
    
- Recursive propagation.
    
- Disbanded ownership context propagation.
    
- Prevention of duplicated stored offensive contributions.
    

### Timing

Poison durations and gameplay-relevant damage processing must remain independent of client rendering FPS.

Use the applicable authoritative simulation timing framework for:

- Poison application events.
    
- Status expiration.
    
- Completed-set replacement.
    
- Damage resolution.
    
- Cleansing.
    
- Death recognition.
    
- Spreading.
    
- Individual attack and hit identification.
    

See [[Animation and Simulation Timing]].

### Multiplayer

- Independent ownership pools.
    
- Contributor-specific completed eligibility.
    
- Group membership transitions.
    
- Completed-set ownership merging.
    
- Companion contribution ownership.
    
- Historical damage attribution.
    
- Persistent contribution records.
    

Exact integration remains subject to the broader combat implementation.

---

## 92. Future Core Mechanics Review

### Universal HP Damage Framework

Reconcile relevant Core Mechanics notes with the established distinction:

- Ordinary percentage-based Poison DMG references current HP.
    
- Incorporated percentage-based Poison combination DMG references maximum HP.
    
- Flat Poison DMG remains independent of this distinction.
    

Affected notes include:

- [[Status Application]]
    
- [[Status Damage]]
    
- [[Status Resistance]]
    
- [[Status Balancing]]
    
- [[Status]]
    

### Ordinary Critical Calculations

Finalize the exact relationship between originating attack critical strikes, stored Poison offensive values and ordinary additional HP DMG critical rolls.

Preserve explicitly established individual combination critical exceptions.

### Universal Subsequent-Hit Progression

Review the proposed universal distinction between combination activation and subsequent attack-driven progression.

Verify its interaction with:

- Ordinary sixth-stack Poison payoffs.
    
- Newly established Poisonous Strikes.
    
- Incorporated Poisonous Strikes.
    
- Replacing completed Poison sets.
    
- Immediate combination damage.
    

### Simultaneous Additional Damage Priority

Establish the universal resolution priority between independently eligible:

- Direct attack damage.
    
- Ordinary incomplete-set Poison damage.
    
- Ordinary Poisonous Strikes.
    
- Incorporated combination Poisonous Strikes.
    
- Combination-generated additional damage.
    

Preserve explicitly established individual combination priorities until the universal framework is reconciled.

### Completed-Set Triggering Reference

Finalize ordinary damage selection when multiple incomplete and completed Poison effects could qualify during the same successful hit.

Preserve the ordinary once-per-hit restriction.

### Combination Priority

Verify deterministic priority between competing combinations.

Rejected activation candidates must follow their established constituent preservation rules.

### Cleansing Consistency

Review potential inconsistencies between:

- Ordinary completed Poisonous Strikes cleansing.
    
- Elemental combination cleansing.
    
- Physical combination constituent restoration.
    
- Independently preserved completed Poison effects.
    
- Complete entity cleansing.
    

### Spreading Eligibility

Finalize the eligibility of receiving enemies simultaneously possessing:

- An ordinary completed Poisonous Strikes set.
    
- An independent incomplete ordinary accumulating set.
    
- Relevant active Poison combinations.
    

### Ownership Transitions

Review exact completed contributor eligibility following:

- Party joining.
    
- Party departure.
    
- Party merging.
    
- Party disbanding.
    
- Contributor death.
    
- Companion ownership changes.
    

### Universal Attribution

Determine the exact ordinary Poison damage attribution framework.

Evaluate whether specialized shared attribution models should apply to additional eligible combinations.

Do not automatically apply the provisional Venomous Stasis or Synaptic Overload 50/50 models universally.

---

## 93. Advanced Gameplay Testing Requirements

### Current HP-Based Ordinary Poison

Test ordinary Poison against:

- Healthy ordinary enemies.
    
- Injured ordinary enemies.
    
- Enemies approaching death.
    
- High-HP elites.
    
- High-HP bosses.
    
- Healing enemies.
    
- Enemies with changing maximum HP.
    
- Enemies protected by Stability Barriers.
    

Determine whether the declining ordinary damage creates the intended distinction between weakening and finishing enemies.

### Combination Incentives

Evaluate whether successful Poison combinations meaningfully reward players for overcoming ordinary Poison's declining damage.

Compare:

- Ordinary Poisonous Strikes.
    
- Independently preserved ordinary Poisonous Strikes.
    
- Incorporated maximum HP-based Poisonous Strikes.
    
- Specialized flat combination damage.
    
- Specialized percentage-based combination damage.
    

### Infection Propagation

Test:

- Small enemy groups.
    
- Large enemy groups.
    
- Recursive infections.
    
- Multiple independently spreading ownership contexts.
    
- Propagation through previously infected enemies.
    
- Contributor absence.
    
- Newly generated offensive contributions.
    
- Combination activation through spreading.
    

### Cleansing

Test:

- Limited ordinary cleansing.
    
- Limited completed cleansing.
    
- Completed cleansing with an existing accumulating set.
    
- Physical combination restoration.
    
- Complete entity cleansing.
    
- Retained contributor attribution after restoration.
    

### Post-Death Contribution

Specifically investigate:

- Damage attribution after original contributor death.
    
- Participation credit after death.
    
- Reward and loot eligibility.
    
- Autonomous spreading after death.
    
- Potential exploitation of persistent infection contributions.
    
- Consistency with other elemental and physical combinations.
    

### Attack Frequency

Evaluate:

- Fast normal attacks.
    
- Multi-hit attacks.
    
- High Status Chance builds.
    
- Multi-target attacks.
    
- Cooperative Poison applications.
    
- Completed-set replacement frequency.
    
- Simultaneous ordinary and combination damage effects.
    

### Player Feedback

Determine whether players can clearly distinguish:

- Ordinary accumulating Poison.
    
- Ordinary Poisonous Strikes.
    
- Independently active combination Poison effects.
    
- Current HP-based damage.
    
- Maximum HP-based damage.
    
- Non-damaging infection spreading.
    

No additional universal visual indicator is required until testing demonstrates a meaningful need.

---

## 94. Documentation Reconciliation

The current HP versus maximum HP distinction has been incorporated into this fundamental Poison note.

The following related documentation must remain synchronized.

### Core Mechanics

- [[Status Application]] — ordinary Poison damage references.
    
- [[Status Damage]] — current HP and maximum HP distinction.
    
- [[Status Resistance]] — ordinary percentage-based Poison mitigation terminology.
    

### Elemental Combinations

- [[Toxic Combustion]] — ordinary preserved Poisonous Strikes uses current HP; Toxic Blight uses maximum HP for its percentage-based component.
    
- [[Venomous Stasis]] — flat additional Poison DMG remains unchanged; ordinary Poisonous Strikes descriptions must reference current HP.
    
- [[Synaptic Overload]] — incorporated Poisonous Strikes and retaliation use maximum HP; ordinary independent Poisonous Strikes uses current HP.
    

### Physical Combinations

- [[Viral Wounds]] — verify applicable percentage-based effects during individual review.
    
- [[Corrosion]] — distinguish ordinary current HP-based Poison from incorporated maximum HP-based effects.
    
- [[Toxic Infiltration]] — preserve combination-specific maximum HP-based DMG and distinguish independently active ordinary Poison.
    

### General Documentation

- [[Status]] — reconcile during final status hub consolidation.
    
- [[Status Balancing]] — incorporate the new ordinary and combination HP scaling distinction.
    
- [[Status Consolidation]] — track completed reconciliation.
    

Do not reinterpret independently preserved ordinary Poison effects as combination-owned effects without an established individual mechanic.

---

## 95. Related Notes

### Fundamental Statuses

- [[Fire]]
    
- [[Ice]]
    
- [[Lightning]]
    
- [[Slash]]
    
- [[Impact]]
    
- [[Puncture]]
    

### Core Mechanics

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
    

### Elemental Combinations

- [[Toxic Combustion]]
    
- [[Venomous Stasis]]
    
- [[Synaptic Overload]]
    

### Physical Combinations

- [[Viral Wounds]]
    
- [[Corrosion]]
    
- [[Toxic Infiltration]]
    

### External Gameplay Systems

- [[Damage Calculation]]
    
- [[Critical Hits]]
    
- [[Stability Barrier System]]
    
- [[Attack Principles]]
    
- [[Participation and Loot]]
    
- [[Party]]
    
- [[Multiplayer]]
    
- [[Targeting and Aggro]]
    
- [[Animation and Simulation Timing]]
    

### Development

- [[Status]]
    
- [[Status Consolidation]]
    
- [[Status Balancing]]
    
- [[Status Visuals]]
    

---

## 96. Design Status

Poison's fundamental mechanical framework is established.

Its ordinary percentage-based damage has been reconciled with the newly established current HP versus maximum HP distinction.

Established mechanics include:

- Shared physical and magical Poison progression.
    
- Individually stored offensive stack values.
    
- Ordinary current HP-based damage.
    
- Incorporated maximum HP-based combination damage.
    
- Dynamic HP reference evaluation.
    
- Third-stack offensive progression.
    
- Sixth-stack Poisonous Strikes completion.
    
- Diminishing stored DMG scaling.
    
- Ordinary once-per-hit damage restriction.
    
- Independent accumulating and completed Poison sets.
    
- Fixed ordinary completed duration.
    
- Equal-or-stronger completed-set replacement.
    
- Contributor-specific ordinary Poisonous Strikes eligibility.
    
- FIFO ordinary cleansing.
    
- Specialized three-stack completed cleansing restoration.
    
- Death-triggered infection spreading.
    
- Guaranteed three-stack spread applications.
    
- Maximum three receiving enemies per ownership context.
    
- Original contribution preservation.
    
- Recursive infection spreading.
    
- Independent multiplayer ownership.
    
- Ordinary damage resistance and application immunity distinction.
    
- Independently established elemental combination mechanics.
    

Remaining uncertainties primarily concern:

- Numerical balancing.
    
- Detailed technical implementation.
    
- Ordinary critical calculation.
    
- Ordinary damage selection when several effects qualify.
    
- Mixed Damage Category distribution.
    
- Exact completed-set contributor eligibility through ownership transitions.
    
- Universal damage attribution.
    
- Advanced post-death contribution testing.
    
- Companion interactions.
    
- Individual physical Poison combination reconciliation.
    
- Final Core Mechanics synchronization.
    
- Visual and audio representation.
    

The fundamental Poison framework does not require another complete mechanical review at this stage.

Individual physical combination questions and universal Core Mechanics reconciliation remain part of the subsequent status consolidation process.