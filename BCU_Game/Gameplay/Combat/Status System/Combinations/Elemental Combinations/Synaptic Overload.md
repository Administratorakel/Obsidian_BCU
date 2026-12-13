# Synaptic Overload — Status Combination

**Combination:** [[Lightning]] + [[Poison]]  
**Status Family:** Elemental + Elemental  
**Identity:** Offensive enhancement, enemy attack suppression and retaliation  
**Retaliation Damage Category:** Magical  
**Retaliation Damage Type:** Poison  
**Retaliation Damage Scaling:** Maximum HP-based  
**Activation:** Six Lightning stacks and six Poison stacks within the same eligible ownership context  
**Initial Duration:** 5 seconds  
**Duration Extensions:** None  
**Ownership:** Independent per eligible group  
**Retaliation Frequency:** Once per attack per owning group  
**Additional Retaliation Critical Roll:** None  
**Damage Attribution:** 50% original contributors / 50% retaliation-triggering player (provisional)  
**Combination-Specific Cooldown:** None  
**Combination-Specific World Stabilization:** None for now  
**Availability:** PvE and PvP  
**Design Status:** Fundamental mechanics established; numerical balancing and technical implementation pending

---

## 1. Overview

Synaptic Overload combines the offensive benefits of accumulated Lightning and Poison with an independent defensive retaliation mechanic.

The combination consumes both contributing completed elemental sets and retains their applicable offensive values throughout its duration.

Synaptic Overload:

- Preserves the functional Poisonous Strikes effect of the consumed Poison set.
    
- Resolves applicable ordinary Lightning Discharge benefits when Lightning directly completes the combination.
    
- Establishes an electrical connection when the affected enemy attacks an appropriately charged player.
    
- Attempts to cancel eligible enemy attacks.
    
- Nullifies applicable incoming attacks when cancellation succeeds.
    
- Generates maximum HP-based Magical Poison DMG against the affected enemy.
    
- Remains offensively functional against enemies protected against attack cancellation.
    

Retaliation is limited to one application per attack per owning group.

Attack cancellation eligibility is tracked independently of retaliation eligibility.

The stored Lightning Charge and Poison offensive values remain unchanged throughout the combination's duration.

---

## 2. Design Philosophy

Synaptic Overload rewards offensive preparation while punishing enemy aggression.

Unlike [[Venomous Stasis]], which rewards repeated attacks against an affected enemy, Synaptic Overload additionally creates offensive opportunities through the affected enemy's own attacks.

Its primary strategic elements are:

- Preserved Poisonous Strikes.
    
- Applicable ordinary Lightning speed benefits.
    
- Temporary enemy attack suppression.
    
- Retaliatory maximum HP-based Poison DMG.
    
- Cooperation between original contributors and targeted players.
    
- Defensive advantages against ordinary enemies.
    
- Continued offensive effectiveness against cancellation-protected enemies and bosses.
    

Against ordinary enemies, Synaptic Overload can temporarily suppress offensive actions.

Against protected enemies, it functions primarily as an offensive retaliation amplifier without necessarily preventing those enemies from attacking.

The combination should initially be balanced through numerical scaling, activation requirements, duration and the once-per-attack retaliation restriction rather than additional artificial cooldowns or damage caps.

---

## 3. Lore — Appropriate Electrical Charge

Synaptic Overload establishes an electrical relationship between the affected enemy and the eligible players belonging to the owning group.

Only those players are appropriately charged to establish the required retaliatory connection.

Players belonging to unrelated ownership contexts cannot independently trigger that group's Synaptic Overload.

This explains why the affected enemy does not automatically retaliate against itself whenever it attacks any arbitrary entity.

Different groups may establish their own independent electrical relationships with the same affected enemy.

Each relationship follows its own combination ownership, retained offensive values and retaliation eligibility.

---

## 4. Activation Requirements

Synaptic Overload requires:

- An eligible completed six-stack Lightning set.
    
- An eligible completed six-stack Poison set.
    
- Both contributing sets belonging to the same eligible ownership context.
    

General combination activation follows [[Status Combinations]].

### Eligible Lightning Sets

The completed Lightning requirement follows the established rules in [[Lightning]].

The completed Lightning set must remain eligible for combination consumption.

Previously distributed ordinary Lightning buffs do not independently determine whether the completed Lightning set remains eligible.

### Eligible Poison Sets

The completed Poison requirement follows the established rules in [[Poison]].

A completed Poison set may remain eligible while an independent ordinary Poison building set accumulates.

An independently accumulated incomplete Poison building set does not automatically become part of Synaptic Overload.

### Activation Against Protected Enemies

The following properties do not inherently prevent Synaptic Overload from activating:

- Ordinary stun immunity.
    
- Attack cancellation immunity.
    
- Lightning DMG Resistance.
    
- Poison DMG Resistance.
    
- Stability Barrier protection.
    
- Ordinary crowd-control protection.
    

These properties affect the effectiveness of applicable individual effects rather than inherently preventing combination activation.

Explicit combination immunity and applicable universal restrictions remain governed by [[Status Resistance]] and [[Status Combinations]].

---

## 5. Activation Priority

Synaptic Overload follows the established universal combination priority rules.

Combination eligibility is evaluated before ordinary sixth-stack payoffs.

Upon successful activation:

- Capture the contributing completed Lightning set's applicable stored values.
    
- Capture the contributing completed Poison set's applicable stored values.
    
- Capture original contributor attribution.
    
- Consume both contributing completed elemental sets.
    
- Resolve explicitly preserved ordinary Lightning benefits where applicable.
    
- Establish the combination's preserved Poisonous Strikes effect.
    
- Establish its retaliation mechanics.
    
- Establish its initial five-second duration.
    
- Establish its independent ownership context.
    

Ordinary sixth-stack payoffs are not independently duplicated when their functionality is incorporated into Synaptic Overload.

### Rejected Activation

A combination candidate does not consume its constituents merely because it was evaluated.

If Synaptic Overload fails its activation or replacement requirements:

- Preserve the contributing elemental sets.
    
- Preserve any existing same-group Synaptic Overload.
    
- Do not refresh its duration.
    
- Do not replace its stored offensive values.
    
- Do not grant combination-specific benefits.
    
- Evaluate alternative eligible combinations according to established priority rules.
    

If no eligible combination successfully activates, resolve the applicable ordinary constituent payoffs.

Exact priority between competing elemental combinations remains subject to the final Core Mechanics audit.

---

## 6. Constituent Consumption

### Lightning Consumption

Upon successful activation:

- Consume the contributing completed Lightning set.
    
- Retain its applicable stored Lightning Charge.
    
- Retain its original applicable offensive and critical calculations.
    
- Retain its original contributor information.
    
- Preserve independently accumulated incomplete Lightning sets.
    
- Preserve unrelated ordinary Lightning effects.
    

Previously distributed player-side Lightning buffs remain unaffected.

The consumed completed Lightning set no longer exists as an independently available completed constituent.

### Poison Consumption

Upon successful activation:

- Consume the contributing completed Poison set.
    
- Retain its applicable stored Poison offensive values.
    
- Retain its applicable percentage-based Poison DMG scaling.
    
- Retain its original applicable critical calculations.
    
- Retain its original contributor information.
    
- Preserve independently accumulated incomplete Poison building sets.
    

Remove the ordinary Poisonous Strikes effect associated with the consumed completed Poison set.

Its functional offensive properties are subsequently incorporated into Synaptic Overload as an independent combination-owned Poisonous Strikes effect.

### Independent Status Preservation

Successful constituent consumption does not inherently remove:

- Unrelated incomplete status sets.
    
- Unrelated completed status sets.
    
- Other independently active combinations.
    
- Other groups' status pools.
    
- Previously distributed independent player-side buffs.
    
- Unrelated crowd-control effects.
    

---

## 7. Combination Ownership

Synaptic Overload is independently owned by each eligible ownership context.

See [[Status Ownership]] and [[Status Combinations]].

### Independent Instances

Each eligible group can maintain one active Synaptic Overload instance against the same enemy.

Different groups may simultaneously maintain their own independent instances.

Each instance independently retains:

- Stored Lightning Charge.
    
- Stored Poison offensive values.
    
- Preserved Poisonous Strikes strength.
    
- Retaliation damage percentage.
    
- Original contributor records.
    
- Remaining combination duration.
    
- Retaliation eligibility records.
    
- Replacement eligibility.
    

Different groups do not automatically merge their active Synaptic Overload instances.

### Appropriate Charge

Only eligible players belonging to the owning group possess the appropriate electrical relationship required to trigger that group's effects.

Original participation in the constituent accumulation is not required for retaliation eligibility.

### Independent Retaliation

An enemy attack involving eligible players from multiple independently owning groups may trigger each group's retaliation separately.

The once-per-attack restriction is independently maintained for each owning group.

---

## 8. Stored Elemental Values

Synaptic Overload retains the applicable offensive values of both consumed completed elemental sets.

### Stored Lightning Charge

Stored Lightning Charge contributes to:

- Retaliation damage scaling.
    
- Attack cancellation protection cost.
    
- Applicable ordinary Lightning Discharge benefits when Lightning directly completes the combination.
    

The exact scaling relationships remain subject to numerical balancing.

### Stored Poison Values

Stored Poison offensive values contribute to:

- Preserved Poisonous Strikes strength.
    
- Retaliation damage scaling.
    

The exact retaliation scaling coefficient remains subject to numerical balancing.

### Original Offensive Calculations

Stored elemental values retain their original applicable:

- Offensive attributes.
    
- DMG-increasing modifiers.
    
- Critical results.
    
- Critical DMG calculations.
    
- Status-specific scaling.
    
- Contributor attribution.
    

Changes to the original contributors' current offensive properties do not retroactively modify retained values.

### Constant Retained Values

Retaliation and preserved Poisonous Strikes do not consume or reduce the combination's retained elemental values.

The retained values remain constant until the combination expires, is cleansed or is successfully replaced.

Newly accumulated ordinary Lightning and Poison stacks do not modify an existing Synaptic Overload's retained values.

---

## 9. Preserved Lightning Discharge Benefits

Synaptic Overload preserves applicable ordinary Lightning Discharge benefits without establishing an additional independent combination-specific speed buff.

### Lightning as the Completing Constituent

If Lightning directly completes Synaptic Overload:

- Resolve the applicable ordinary Lightning Discharge buff distribution.
    
- Resolve the applicable ordinary Lightning Discharge stun.
    
- Apply established Lightning Discharge scaling.
    
- Apply established contributor eligibility rules.
    
- Apply ordinary resistance, immunity and Stability Barrier interactions.
    

These effects resolve as explicitly preserved ordinary Lightning benefits.

They are not additional duplicate Lightning Discharge effects.

### Poison as the Completing Constituent

If Poison completes Synaptic Overload using an already completed Lightning set:

- Do not distribute another ordinary Lightning Discharge buff solely because the completed Lightning set is consumed.
    
- Do not repeat the completed Lightning set's ordinary Lightning Discharge stun.
    
- Preserve previously distributed independent Lightning buffs.
    
- Preserve already-established effects according to their ordinary rules.
    

An already completed Lightning set does not repeat its original ordinary Discharge payoff merely by becoming part of Synaptic Overload.

---

## 10. Lightning Speed Buffs

When Synaptic Overload resolves an eligible ordinary Lightning Discharge buff, preserve both established speed benefits:

- Attack Speed.
    
- Movement Speed.
    

The buffs follow ordinary Lightning Discharge rules in [[Lightning]].

### Ordinary Buff Properties

Use the established ordinary:

- Buff strength calculations.
    
- Contributor eligibility.
    
- Individual buff duration.
    
- Buff replacement requirements.
    
- Strongest applicable buff rules.
    
- Equal-strength replacement behavior.
    
- Individual player-side buff retention.
    

Synaptic Overload does not establish a separate combination-specific speed buff formula.

### Buff Recipient Eligibility

Ordinary Lightning Discharge buff distribution follows the established Lightning contributor eligibility rules.

Do not automatically grant the ordinary Discharge buff to every member of the owning group solely because they can trigger Synaptic Overload retaliation.

Retaliation eligibility and ordinary Lightning buff eligibility are separate mechanics.

### Buff Independence

Once distributed, ordinary Lightning buffs exist independently on their recipients.

They are not removed merely because:

- Synaptic Overload expires.
    
- Synaptic Overload is cleansed.
    
- Synaptic Overload is replaced.
    
- The originating completed Lightning set is consumed.
    
- The affected enemy dies.
    

Apply ordinary Lightning buff removal and expiration rules.

---

## 11. Ordinary Lightning Stun

Synaptic Overload does not introduce an additional combination-specific stun.

When Lightning directly completes the combination, resolve the applicable ordinary Lightning Discharge stun according to [[Lightning]].

The ordinary stun retains its established:

- Duration.
    
- Critical interactions where applicable.
    
- Resistance calculations.
    
- Immunity rules.
    
- Stability Barrier protection.
    
- Replacement rules.
    

If Poison completes the combination using an already completed Lightning set, do not repeat that set's ordinary Discharge stun.

### Distinction from Attack Cancellation

The following mechanics are independent:

- Ordinary Lightning stun.
    
- Ordinary Static Charge interruption.
    
- Synaptic Overload attack cancellation.
    
- Synaptic Overload retaliation.
    

Successful attack cancellation does not automatically apply an ordinary Lightning stun.

Ordinary stun immunity does not automatically establish Synaptic Overload cancellation immunity.

---

## 12. Preserved Poisonous Strikes

Synaptic Overload incorporates the functional offensive properties of the consumed completed Poison set.

The incorporated effect remains active for the combination's entire five-second duration.

Its duration is not limited by the previous remaining duration of the consumed ordinary Poisonous Strikes.

### Offensive Scaling

For now, preserved Poisonous Strikes scale exclusively with the consumed Poison set's applicable stored offensive values.

Stored Lightning Charge does not independently increase the preserved Poisonous Strikes damage.

Lightning Charge instead contributes to Synaptic Overload's retaliation and attack cancellation protection mechanics.

### Ordinary Functionality

Preserved Poisonous Strikes retain applicable ordinary functionality, including:

- Eligible hit requirements.
    
- Stored Poison offensive scaling.
    
- Percentage-based DMG scaling.
    
- Established damage calculation rules.
    
- Established critical interactions.
    
- Established attribution rules.
    

Explicit Synaptic Overload exceptions override ordinary behavior where applicable.

### Combination-Specific HP Reference

Unlike ordinary Poisonous Strikes, the incorporated Poisonous Strikes effect references the receiving enemy's maximum HP.

This follows the established distinction between ordinary Poison and percentage-based Poison effects incorporated into combinations.

---

## 13. Ordinary Poison and Combination HP Scaling

The following distinction applies to ordinary Poison and Poison combinations.

### Ordinary Poison

Ordinary percentage-based Poison DMG references the affected enemy's current HP.

This includes:

- Ordinary incomplete-stack percentage-based Poison payoffs.
    
- Ordinary completed Poisonous Strikes.
    
- Other applicable ordinary percentage-based Poison damage instances.
    

As the enemy loses HP, the actual percentage-based ordinary Poison DMG decreases accordingly.

### Poison Combinations

Percentage-based Poison effects incorporated into combinations reference the affected enemy's maximum HP.

This includes:

- Synaptic Overload's preserved Poisonous Strikes.
    
- Synaptic Overload's retaliation.
    
- Other applicable percentage-based Poison combination effects.
    

The distinction applies even when a combination preserves the functionality of ordinary Poisonous Strikes.

### Dynamic HP Reference

Evaluate the applicable HP value dynamically for each individual damage instance.

Do not permanently capture current HP or maximum HP upon ordinary status application or combination activation.

### Unchanged Mechanics

This distinction does not independently modify:

- Stored offensive values.
    
- Percentage scaling formulas.
    
- Existing diminishing returns.
    
- Existing critical calculations.
    
- Applicable Damage Categories.
    
- Applicable Damage Types.
    
- DEF calculations.
    
- DMG Resistance calculations.
    
- Stability Barrier interactions.
    
- Existing flat DMG components.
    

### Illustrative Example

Assume an enemy possesses:

- Maximum HP: 10,000.
    
- Current HP: 2,000.
    
- Applicable Poison percentage: 5%.
    

Ordinary Poisonous Strikes:

`2,000 × 0.05 = 100`

Synaptic Overload's incorporated Poisonous Strikes:

`10,000 × 0.05 = 500`

Both examples represent damage before applicable mitigation.

The percentages are illustrative only.

### Documentation Reconciliation

This system-wide change must be reconciled with:

- [[Poison]]
    
- [[Toxic Combustion]]
    
- [[Synaptic Overload]]
    
- [[Corrosion]]
    
- [[Toxic Infiltration]]
    
- [[Viral Wounds]], where applicable
    
- Relevant Core Mechanics notes
    

Other combinations containing percentage-based Poison effects must follow the established distinction.

Flat additional Poison DMG, such as the additional offensive damage generated by [[Venomous Stasis]], remains unaffected.

---

## 14. Preserved Poisonous Strikes Eligibility

Synaptic Overload's incorporated Poisonous Strikes are available to eligible members of the owning group.

Eligibility is not limited to the original Poison contributors.

An eligible group member who contributed neither Lightning nor Poison may still trigger the incorporated Poisonous Strikes through an applicable successful attack.

### Established Attack Requirements

Preserved Poisonous Strikes follow the applicable ordinary Poisonous Strikes attack eligibility rules unless explicitly overridden.

The expanded group eligibility does not automatically alter the ordinary classification of eligible attacks.

### Current Group Membership

Newly joined group members may become eligible according to universal ownership and participation rules.

Applicable personal World Stabilization restrictions remain in effect.

Players leaving the owning group lose their ordinary membership-based trigger eligibility, subject to universal ownership transition rules.

---

## 15. Coexistence with Ordinary Poisonous Strikes

Ordinary Poison may accumulate independently while Synaptic Overload remains active.

A newly completed ordinary Poison set may establish new ordinary Poisonous Strikes.

For now, ordinary Poisonous Strikes may coexist with Synaptic Overload's incorporated Poisonous Strikes.

### Independent Effects

Both effects retain their independent:

- Offensive values.
    
- Duration.
    
- Ownership.
    
- Damage calculations.
    
- Attack eligibility.
    
- Critical interactions.
    
- Contributor attribution.
    

### Different HP References

Ordinary Poisonous Strikes reference current HP.

Synaptic Overload's incorporated Poisonous Strikes reference maximum HP.

Do not merge these two damage effects into a single universal percentage calculation.

### Resolution Priority

For now, when both effects are independently eligible:

1. Resolve the triggering direct attack.
    
2. Resolve ordinary Poisonous Strikes.
    
3. Resolve Synaptic Overload's incorporated Poisonous Strikes if the enemy remains eligible.
    

The universal priority between simultaneous additional damage effects remains subject to the final Core Mechanics audit.

### Consumed Ordinary Effect

The original ordinary Poisonous Strikes effect consumed during successful combination activation does not remain independently available solely because it previously existed.

Coexistence requires independently established eligible effects.

---

## 16. Retaliation Damage

Retaliation generates an independent damage instance against the affected enemy.

### Damage Classification

- **Damage Category:** Magical.
    
- **Damage Type:** Poison.
    
- **Damage Scaling:** Maximum HP-based.
    

The original Damage Categories of the contributing Lightning and Poison applications do not alter this final classification.

### Retaliation Percentage

The retaliation percentage scales with:

- Stored Lightning Charge.
    
- Stored Poison offensive values.
    

Both retained elemental sets contribute to the resulting maximum HP-based retaliation percentage.

Illustrative structure:

`Retaliation Percentage = Function(Stored Lightning Charge, Stored Poison Values)`

`Potential Retaliation DMG = Current Enemy Maximum HP × Retaliation Percentage`

These expressions establish the intended structure rather than a finalized numerical formula.

### No Independent Flat Component

Retaliation does not establish a separate additional flat DMG component for now.

Stored Lightning Charge and Poison offensive values determine the applicable maximum HP-based retaliation percentage.

---

## 17. Constant Retaliation Strength

The calculated retaliation percentage remains constant throughout the combination's duration.

Retaliation does not consume:

- Stored Lightning Charge.
    
- Stored Poison offensive values.
    
- Retaliation percentage.
    
- Preserved Poisonous Strikes strength.
    
- Remaining combination duration.
    

Repeated retaliation does not weaken the retained offensive package.

### Dynamic Maximum HP

Evaluate the affected enemy's current maximum HP when each retaliation damage instance resolves.

If the enemy's maximum HP changes, the actual pre-mitigation retaliation damage may change accordingly.

The stored retaliation percentage remains unchanged.

### Separation from Interruption

Dynamic changes to attack cancellation effectiveness do not independently modify the stored retaliation percentage.

Retaliation strength and attack cancellation protection are separately calculated mechanics.

---

## 18. Retaliation Critical Mechanics

### Retained Original Critical Calculations

Consumed Lightning and Poison offensive values retain their originally established applicable critical calculations.

An originally critical contributing status application may therefore influence the retained offensive values.

### No Additional Critical Roll

Retaliation does not perform an additional independent critical roll.

Consequently:

- Retaliation cannot independently critically strike.
    
- Retaliation does not introduce double critical scaling.
    
- The targeted player's current Critical Chance does not determine retaliation damage.
    
- The targeted player's current Critical DMG does not determine retaliation damage.
    
- Target-side Final Critical Chance vulnerability does not establish an additional retaliation critical roll.
    

Original stored critical calculations remain valid.

### Distinction from Other Combinations

Unlike [[Venomous Stasis]], Synaptic Overload's retaliation does not generate a new critical result through its triggering player.

Preserved Poisonous Strikes retain their separately established applicable critical mechanics.

The no-additional-critical-roll restriction applies specifically to retaliation.

---

## 19. Triggering Player Offensive Independence

Retaliation derives its offensive strength from the consumed elemental values.

The targeted player's current offensive attributes and temporary offensive buffs do not independently increase the retained retaliation percentage.

Do not independently apply the targeted player's current:

- General DMG bonuses.
    
- Offensive attribute scaling.
    
- Critical Chance.
    
- Critical DMG.
    
- Temporary offensive buffs.
    
- Weapon-specific offensive bonuses.
    

The targeted player generates the retaliation opportunity rather than providing a new offensive calculation.

Their role is recognized through the established damage attribution model.

---

## 20. Retaliation Mitigation

Retaliation dynamically uses the affected enemy's current applicable defensive properties.

These include:

- Magical DEF.
    
- Applicable Magical DMG vulnerability.
    
- Poison DMG Resistance.
    
- Stability Barrier protection.
    
- Other established defensive modifiers.
    

See [[Damage Calculation]], [[Status Damage]] and [[Status Resistance]].

Maximum HP-based retaliation does not inherently bypass ordinary DEF, resistance or Stability Barrier absorption.

### Poison DMG Resistance

Poison DMG Resistance affects retaliation damage according to ordinary Magical Poison DMG rules.

Complete Poison DMG Resistance may entirely negate retaliation damage.

This does not inherently prevent:

- Retaliation event recognition.
    
- Eligible attack cancellation.
    
- Incoming attack nullification.
    
- Applicable attack sequence interruption.
    

### Lightning DMG Resistance

For now, Lightning DMG Resistance does not directly reduce retaliation damage.

The retaliation Damage Type is Poison.

Lightning resistance instead affects applicable attack cancellation and cancellation protection mechanics.

---

## 21. Retaliation Eligibility

Retaliation occurs when an affected enemy performs an eligible offensive action involving an appropriately charged target.

Eligible offensive actions may include:

- Normal attacks.
    
- Direct melee attacks.
    
- Direct ranged attacks.
    
- Direct magical attacks.
    
- Offensive abilities.
    
- Eligible multi-hit attacks.
    
- Eligible multi-target attacks.
    
- Eligible ground-targeted attacks.
    

The exact triggering moment depends on the attack classification and applicable cancellation protection.

### Owning Group Requirement

The affected target must belong to the owning group's eligible electrical relationship.

An unrelated player cannot trigger another group's Synaptic Overload solely by being attacked.

### Non-Contributing Group Members

Eligible group members do not need to have contributed to the original Lightning or Poison accumulation.

They may trigger retaliation by becoming the target of an eligible enemy attack.

### Unrelated Entities

Attacks directed exclusively at unrelated entities cannot trigger the owning group's retaliation.

This includes unrelated:

- Players.
    
- Hostile entities.
    
- Companions.
    
- Summoned entities.
    
- Environmental objects.
    

---

## 22. Companions and Summoned Entities

For now, attacks against allied companions and summoned entities belonging to the owning group's eligible ownership context may trigger Synaptic Overload.

Their eligibility follows applicable companion ownership and participation rules.

### Ownership Relationship

A companion or summoned entity must possess an appropriate relationship to an eligible player or owning group.

Unrelated companions and summoned entities cannot trigger another group's Synaptic Overload.

### Deferred Implementation

The following details remain subject to future companion system development:

- Exact companion charge eligibility.
    
- Temporary summon eligibility.
    
- Ownership transitions.
    
- Retaliation-triggering player identification.
    
- Attribution of the triggering-player share.
    
- Simultaneous companion and player hits.
    
- Companion-specific cancellation interactions.
    

Companion eligibility is established provisionally without finalizing all companion system mechanics.

---

## 23. Melee Attack Cancellation

Eligible melee attacks attempt to trigger Synaptic Overload when they would successfully hit an appropriately charged target.

The beginning of a melee attack animation does not independently trigger retaliation or cancellation.

### Successful-Hit Timing

At the applicable successful-hit moment:

- Determine the target's charge and ownership eligibility.
    
- Determine whether the enemy is protected against cancellation.
    
- Attempt cancellation where applicable.
    
- Determine whether retaliation remains available for that attack and owning group.
    
- Resolve the applicable cancellation and retaliation outcomes.
    

### Successful Cancellation

If cancellation succeeds:

- Nullify the incoming attack.
    
- Interrupt the enemy's remaining attack sequence.
    
- Prevent subsequent hits belonging to the cancelled sequence.
    
- Generate retaliation if the owning group has not already generated retaliation for that attack.
    

### Missed Attacks

Missed melee attacks do not trigger retaliation or cancellation.

### Dodged Attacks

Successfully dodged melee attacks do not trigger retaliation or cancellation.

### Successful Zero-DMG Hits

A successful eligible hit may trigger the combination even when the attack would deal zero actual HP DMG because of:

- Damage immunity.
    
- Damage mitigation.
    
- Stability Barrier absorption.
    
- Other applicable defensive calculations.
    

The attack must satisfy successful-hit eligibility rather than necessarily dealing actual HP DMG.

---

## 24. Blocked Attack Interaction

A successfully blocked attack qualifies as an eligible successful hit for Synaptic Overload.

Blocking does not inherently prevent retaliation or attack cancellation.

### Successful Cancellation Before Block Resolution

If Synaptic Overload successfully nullifies the attack:

- Prevent the incoming attack from resolving.
    
- Do not consume the defending player's Stability for the nullified block.
    
- Prevent hit-dependent negative effects.
    
- Resolve retaliation if independently eligible.
    

The defending player is not required to pay the ordinary blocking resource cost for an attack that Synaptic Overload prevented from resolving.

### Protected Enemy Attacks

If the affected enemy is protected against cancellation:

- Resolve the incoming attack normally.
    
- Apply ordinary blocking mechanics.
    
- Consume applicable blocking resources.
    
- Resolve retaliation if the successful blocked hit satisfies retaliation eligibility.
    

### Block-Related Follow-Up Effects

The exact interaction with block mastery progression, successful-block rewards and other block-dependent effects remains subject to the established Shield and combat resolution systems.

Synaptic Overload does not independently establish additional block rewards.

---

## 25. Incoming Attack Nullification

Successful attack cancellation nullifies the applicable incoming attack.

Prevent its ordinary hit-dependent effects, including applicable:

- HP DMG.
    
- Stability Barrier DMG against the defending player.
    
- Blocking resource consumption.
    
- Ordinary status applications.
    
- Knockback.
    
- Hit-dependent negative effects.
    

### Sequence Interruption

Successful cancellation interrupts the enemy's entire remaining attack sequence rather than merely suppressing the damage of the triggering hit.

Subsequent unresolved hits belonging to the cancelled sequence are prevented.

### Previously Resolved Effects

Cancellation does not retroactively undo attacks or effects that already resolved successfully before cancellation occurred.

If earlier hits of a protected attack resolved normally, later cancellation does not reverse their damage or effects.

Independently existing projectiles and persistent effects follow their own established rules.

---

## 26. Ranged and Magical Attack Cancellation

Eligible ranged attacks and magical abilities may trigger Synaptic Overload immediately before release or cast completion.

This differs from ordinary melee cancellation, which requires an impending successful hit.

### Preparation Phase

The affected enemy may complete its ordinary preparation phase.

Synaptic Overload does not automatically interrupt:

- Initial attack preparation.
    
- Ordinary wind-up animation.
    
- Applicable charge-up phases.
    
- Applicable spell preparation.
    

The cancellation attempt occurs at the relevant release point.

### Successful Release Cancellation

If cancellation succeeds:

- Prevent the associated projectile, damaging spell or other attack effect from being generated.
    
- Interrupt the remaining attack sequence.
    
- Generate retaliation if independently eligible.
    

A confirmed successful projectile hit is not required because the attack is prevented before release.

### Directly Targeted Attacks

An eligible ranged or magical attack directed at an appropriately charged target may attempt cancellation immediately before release.

The combination does not need to predict whether the cancelled projectile would subsequently hit or miss.

### Cancellation-Protected Attacks

If the enemy is protected against cancellation:

- Allow the attack to be released normally.
    
- Resolve applicable cancellation protection.
    
- Do not generate retaliation solely because the protected attack was released.
    
- Allow the released attack to trigger retaliation upon a subsequent successful eligible hit.
    

---

## 27. Ground-Targeted Attacks

Ground-targeted ranged attacks and magical abilities are not automatically excluded from pre-release cancellation.

An individually selected player target is not required.

### Intended Damage Area Check

Immediately before the applicable release point, evaluate whether an appropriately charged eligible player occupies the attack's intended damage area.

If at least one eligible charged player is inside that area:

- Establish pre-release cancellation eligibility.
    
- Evaluate applicable cancellation immunity and protection.
    
- Attempt cancellation where applicable.
    
- Generate retaliation if cancellation succeeds and retaliation remains available.
    

### No Eligible Player in Area

If no appropriately charged player occupies the intended damage area at the relevant release moment, that ownership context does not establish pre-release cancellation eligibility through the ground-area check.

### Current Position

The eligibility check uses the relevant current positions and intended damage area at the pre-release moment.

Do not require prediction of future player movement.

### Multiple Groups

If the intended damage area contains eligible charged players belonging to multiple independently owning groups, evaluate their applicable combination eligibility according to the independent group rules.

Exact simultaneous multi-group cancellation resolution remains subject to combat implementation.

---

## 28. Previously Released Projectiles

Already-released projectiles are not retroactively removed by subsequent Synaptic Overload attack cancellation.

### Projectiles Released Before Activation

For now, a projectile released before Synaptic Overload became applicable does not trigger retaliation solely because it successfully hits a charged player while the combination is subsequently active.

### Projectiles Bypassing Cancellation

An explicit exception applies to ranged attacks that were evaluated for pre-release cancellation while Synaptic Overload was active but successfully bypassed cancellation through applicable protection.

Such projectiles:

- Are released normally.
    
- Remain capable of successfully hitting eligible charged targets.
    
- May trigger retaliation upon their first successful eligible hit.
    
- Remain subject to the once-per-attack per-group restriction.
    

### Missed Protected Projectiles

If a protected projectile misses all eligible charged targets, it does not generate hit-triggered retaliation.

### Future Testing

The interaction with previously released projectiles must be revisited after Synaptic Overload has been implemented in the game.

Investigate whether additional projectile-impact retaliation eligibility would improve consistency or gameplay without creating unwanted delayed retaliation behavior.

---

## 29. Persistent Damaging Abilities

Already-established persistent damaging areas do not repeatedly trigger Synaptic Overload retaliation through autonomous damage ticks.

Examples include:

- Lingering damaging ground spells.
    
- Previously established autonomous damaging areas.
    
- Repeated environmental damage generated by an already-completed enemy action.
    

### Initial Offensive Action

The original eligible offensive action that establishes such an effect may follow applicable pre-release cancellation rules.

If release is successfully cancelled, prevent the persistent effect from being established.

### Existing Persistent Effects

An independently established persistent effect is not automatically removed by later cancellation of an unrelated enemy attack.

### Autonomous Damage

Autonomous subsequent damage ticks do not independently constitute new retaliation opportunities.

The exact classification of active channeled attacks, persistent abilities and independently existing damage sources remains subject to [[Attack Principles]] and future combat implementation.

---

## 30. Once-per-Attack Retaliation

Synaptic Overload can generate retaliation only once per attack per owning group.

This restriction applies regardless of whether the affected enemy is susceptible or immune to attack cancellation.

### Individual Attack Identity

Retaliation eligibility must reference the applicable individual attack instance rather than treating every successful hit as an entirely independent attack.

An attack may contain:

- Multiple sequential hits.
    
- Multiple simultaneous hits.
    
- Multiple damage targets.
    
- Multiple associated projectiles.
    
- Multiple eligible charged players.
    

These properties do not independently increase the owning group's maximum retaliation count for that attack.

### First Eligible Event

The first applicable eligible retaliation event consumes that owning group's retaliation opportunity for the corresponding attack.

Subsequent hits belonging to the same attack cannot generate another retaliation for that owning group.

### New Attacks

A separately initiated eligible attack establishes a new retaliation opportunity.

There is no additional universal time-based internal cooldown between different attacks.

### Attack Classification

The exact technical boundaries between individual attacks, multi-hit abilities, projectiles and separate attack sequences remain subject to [[Attack Principles]].

---

## 31. Multi-Hit Attacks

### Cancellation-Susceptible Enemies

If the enemy is susceptible to cancellation:

- Evaluate the first eligible successful hit.
    
- Cancel the incoming attack when applicable.
    
- Interrupt the remaining attack sequence.
    
- Generate retaliation if the owning group's opportunity remains available.
    

Subsequent hits prevented by cancellation do not independently resolve.

### Cancellation-Protected Enemies

If the enemy is protected against cancellation:

- Allow the successful hit to resolve normally.
    
- Generate retaliation if the owning group's opportunity remains available.
    
- Allow subsequent hits to resolve according to their ordinary and applicable cancellation rules.
    
- Do not generate additional retaliation for that owning group from subsequent hits belonging to the same attack.
    

### Illustrative Example

A boss performs an attack containing seven successful hits against eligible members of one owning group.

The boss is immune to cancellation.

- First eligible successful hit: retaliation occurs.
    
- Second eligible successful hit: no additional retaliation.
    
- Third through seventh eligible successful hits: no additional retaliation.
    

The attack can still damage its targets normally.

The owning group generates a maximum of one retaliation instance from the seven-hit attack.

---

## 32. Multi-Target Attacks

Simultaneous hits against multiple eligible players belonging to the same owning group do not generate multiple retaliation instances from one attack.

This applies to both:

- Cancellation-susceptible enemies.
    
- Cancellation-protected enemies.
    

### Simultaneous Same-Group Targets

If an eligible attack simultaneously hits several appropriately charged players from the same group:

- Recognize a single retaliation opportunity for that owning group.
    
- Resolve no more than one retaliation instance.
    
- Apply applicable attack cancellation independently.
    

### Triggering Player Identification

When multiple players qualify simultaneously, the retaliation event must identify one applicable triggering player for attribution.

The exact deterministic selection rule remains a technical implementation consideration.

Do not duplicate the triggering-player attribution share across every simultaneously affected player.

### Multiple Independent Groups

Different groups maintain independent retaliation opportunities.

An attack involving eligible charged players from multiple groups may generate one retaliation per eligible owning group.

---

## 33. Cross-Group Retaliation Example

Assume a boss is affected by two independent Synaptic Overload instances:

- Group A's Synaptic Overload.
    
- Group B's Synaptic Overload.
    

The boss performs one attack consisting of seven hits against eligible players from both groups.

The boss is protected against cancellation.

### Group A

The first eligible successful hit involving an appropriately charged Group A player triggers Group A's retaliation.

Further hits involving Group A players cannot trigger another Group A retaliation from that attack.

### Group B

The first eligible successful hit involving an appropriately charged Group B player independently triggers Group B's retaliation.

Further hits involving Group B players cannot trigger another Group B retaliation from that attack.

### Result

|Ownership context|Maximum retaliations from the attack|
|---|---|
|Group A|1|
|Group B|1|
|Combined total|2|

Each retaliation uses its originating combination instance's independent:

- Retained offensive values.
    
- Retaliation percentage.
    
- Damage calculation.
    
- Contributor attribution.
    

The groups do not share one universal retaliation allowance.

---

## 34. Independent Cancellation Eligibility

Retaliation eligibility and attack cancellation eligibility are tracked independently.

Consuming an attack's retaliation opportunity does not automatically prevent subsequent cancellation attempts against that attack.

### Changing Protection During an Attack

An enemy's cancellation protection may change while a multi-hit attack is resolving.

This may occur when:

- A Stability Barrier is destroyed.
    
- A Stability Barrier is acquired.
    
- Lightning resistance changes.
    
- Applicable cancellation immunity changes.
    
- Other established protection properties change.
    

Subsequent eligible hits use the protection applicable when their cancellation attempt occurs.

### Cancellation After Retaliation

A subsequent hit may be cancelled even if the corresponding owning group has already generated retaliation for that attack.

Successful cancellation does not create another retaliation opportunity.

### Illustrative Example

An enemy begins a multi-hit attack while protected by a Stability Barrier.

First hit:

- The Barrier protects against cancellation.
    
- The incoming attack resolves normally.
    
- Synaptic Overload generates retaliation.
    
- The Barrier is destroyed during the applicable protection or damage resolution.
    

Second hit:

- The enemy no longer possesses applicable cancellation protection.
    
- Synaptic Overload successfully cancels the incoming hit.
    
- The remaining attack sequence is interrupted.
    
- No additional retaliation is generated.
    

The owning group's once-per-attack retaliation restriction remains intact.

---

## 35. Stability Barrier — Cancellation Protection

Stability Barriers protect enemies against Synaptic Overload's attack cancellation and corresponding incoming damage nullification.

This protection is not free.

### Protection Cost

An eligible cancellation attempt may consume Stability Barrier capacity to prevent cancellation.

The protection cost scales exclusively with the applicable original consumed Lightning Charge.

Stored Poison offensive values do not independently contribute to the cancellation protection cost.

### Maximum Stability Barrier Reference

The protection calculation references the enemy's current maximum Stability Barrier capacity rather than only its remaining Barrier capacity.

This follows the applicable ordinary Lightning protection philosophy.

### Retaliation Independence

The protection cost does not use retaliation damage as its offensive reference.

Retaliation remains a separate Magical Poison damage instance.

### Intrinsic Protection

If the affected enemy already possesses applicable intrinsic cancellation immunity, do not additionally consume Stability Barrier capacity merely to provide protection it does not require.

---

## 36. Dynamic Cancellation Protection Calculation

Cancellation protection dynamically references the affected enemy's current applicable defensive properties.

These include:

- Current maximum Stability Barrier capacity.
    
- Current remaining Stability Barrier capacity.
    
- Current Lightning DMG Resistance.
    
- Applicable cancellation immunity.
    
- Other established cancellation protection properties.
    

The original consumed Lightning Charge remains fixed.

Illustrative structure:

`Cancellation Protection Cost = Function(Stored Lightning Charge, Current Maximum Stability Barrier, Current Lightning Resistance)`

The exact formula remains subject to numerical balancing.

### Independence from Damage Strength

Changes to current Lightning resistance or maximum Stability Barrier capacity may alter cancellation protection cost without changing the stored retaliation percentage.

The retained combination does not require replacement merely because its interruption effectiveness changes dynamically.

### Replacement Comparison

Dynamic cancellation protection values do not participate in the combination's replacement strength comparison.

Replacement remains exclusively based on the calculated base maximum HP-based retaliation percentage.

---

## 37. Stability Barrier Breaking During Protection

If a Stability Barrier breaks while providing protection against an eligible cancellation attempt, the corresponding attack remains protected against that cancellation attempt.

The Barrier's destruction does not retroactively invalidate the protection it provided for that event.

### Corresponding Attack Event

Resolve the currently protected attack event normally.

If retaliation remains eligible, resolve its damage according to the established retaliation sequence.

### Subsequent Hits

Subsequent eligible hits may encounter a different protection state.

If no Stability Barrier or intrinsic cancellation immunity remains:

- A subsequent hit may be cancelled.
    
- The remaining attack sequence may be interrupted.
    
- Previously resolved hits remain unaffected.
    
- Retaliation remains subject to its existing once-per-attack restriction.
    

### Additional Protection Costs

A subsequent eligible cancellation attempt may perform its own applicable Stability Barrier protection calculation if the Barrier remains active.

The once-per-attack retaliation restriction does not independently limit cancellation protection checks.

---

## 38. Lightning Resistance and Attack Cancellation

### Partial Lightning DMG Resistance

For now, partial Lightning DMG Resistance proportionally reduces the applicable Stability Barrier cancellation protection cost.

It does not introduce a separate random chance for attack cancellation to fail.

Attack cancellation is a binary event rather than a duration-based crowd-control effect.

An otherwise eligible cancellation remains functional against an enemy with partial Lightning resistance if no applicable cancellation protection prevents it.

### Complete Lightning DMG Resistance

At 100% Lightning DMG Resistance:

- Prevent Synaptic Overload attack cancellation.
    
- Prevent its corresponding incoming attack nullification.
    
- Do not consume Stability Barrier capacity to protect against that prevented cancellation.
    
- Preserve eligible retaliation mechanics.
    
- Preserve the stored retaliation percentage.
    
- Preserve incorporated Poisonous Strikes.
    

Complete Lightning resistance does not inherently prevent Magical Poison retaliation.

### Dynamic Resistance Changes

Use the enemy's current Lightning resistance for each applicable cancellation attempt.

Changes in resistance do not retroactively alter previously resolved attack events.

---

## 39. Stability Barrier — Retaliation Damage

Retaliation interacts with Stability Barriers as ordinary Magical Poison DMG.

See [[Stability Barrier System]] and [[Damage Calculation]].

The combination does not independently establish:

- Special Barrier penetration.
    
- Special Barrier bypass.
    
- Additional maximum Barrier capacity damage.
    
- Special Barrier destruction properties.
    

### Separate Barrier Interactions

A single eligible enemy attack may result in two distinct interactions with its Stability Barrier:

1. Cancellation protection cost.
    
2. Ordinary retaliatory Magical Poison DMG absorption.
    

These interactions use separate calculations.

### Resolution Priority

Resolve applicable cancellation protection before retaliation damage.

Retaliation subsequently resolves against the enemy's resulting current Barrier state.

If the protection cost destroys the Barrier, retaliation uses the resulting defensive state.

### Complete Retaliation Absorption

If retaliation damage is entirely absorbed or otherwise negated:

- The retaliation event remains consumed for that owning group and attack.
    
- Do not generate another retaliation opportunity merely because no HP DMG was dealt.
    
- Preserve the combination's retained offensive values.
    
- Preserve applicable subsequent cancellation eligibility.
    

---

## 40. Intrinsic Cancellation Immunity

Enemies may possess intrinsic immunity to Synaptic Overload attack cancellation.

Intrinsic cancellation immunity prevents:

- Attack cancellation.
    
- Incoming attack nullification caused by that cancellation.
    
- Corresponding attack sequence interruption.
    

### Retaliation Preservation

Intrinsic cancellation immunity does not inherently prevent retaliation.

The first successful eligible hit of an attack may still generate retaliation for each independently eligible owning group.

### Stability Barrier Independence

If intrinsic immunity already prevents cancellation, do not additionally charge Stability Barrier capacity for cancellation protection.

Ordinary retaliation damage may still interact with the Barrier normally.

### Independence from Stun Immunity

Cancellation immunity is independently managed from ordinary Lightning stun immunity.

An enemy may be:

- Immune to cancellation but susceptible to ordinary stun.
    
- Immune to ordinary stun but susceptible to cancellation.
    
- Immune to both.
    
- Susceptible to both.
    

Apply individual enemy and attack rules.

---

## 41. Boss Interaction

Bosses possess Synaptic Overload attack cancellation and corresponding incoming damage nullification immunity by default.

This prevents unrestricted attack suppression from trivializing boss encounters.

### Retaliation Against Bosses

Bosses remain eligible for retaliation.

A boss's first successful eligible hit within an attack may trigger retaliation for each independently owning group.

Further hits from the same attack do not generate additional retaliation for a group that has already consumed its opportunity.

### Boss Attack Resolution

Cancellation-protected boss attacks resolve normally.

Apply ordinary:

- Damage.
    
- Blocking.
    
- Dodging.
    
- Stability Barrier interaction.
    
- Status application.
    
- Knockback.
    
- Other established hit-dependent effects.
    

Retaliation resolves according to its independent eligibility.

### Individual Exceptions

Individual bosses or specific boss attacks may override the default cancellation immunity.

Such exceptions follow their own established encounter rules.

### Invulnerability Phases

Synaptic Overload's duration continues naturally during boss immunity and invulnerability phases.

Do not pause, refresh or extend the combination merely because the boss becomes temporarily invulnerable.

Potential boss-specific numerical adjustments remain subject to encounter testing.

---

## 42. Combination Duration

Synaptic Overload possesses an initial five-second duration.

Its remaining duration decreases naturally.

### Fixed Duration

Synaptic Overload does not extend its duration through:

- Preserved Poisonous Strikes.
    
- Retaliation.
    
- Successful attack cancellation.
    
- Enemy attacks.
    
- Ordinary Lightning applications.
    
- Ordinary Poison applications.
    
- Changes to group membership.
    
- Changes to enemy resistance.
    
- Changes to enemy Stability Barrier capacity.
    

### Retaliation Frequency

Frequent enemy attacks may create additional retaliation opportunities without extending the combination's duration.

Each distinct eligible attack remains subject to the once-per-attack per-group restriction.

### Buff Duration Independence

Ordinary player-side Lightning buffs retain their independently established durations.

They are not necessarily limited to Synaptic Overload's five-second lifetime.

---

## 43. Independent Status Accumulation

Ordinary Lightning and Poison stacks may accumulate independently while Synaptic Overload remains active.

### Newly Accumulated Statuses

New ordinary applications follow their established:

- Status application rules.
    
- Stacking rules.
    
- Duration rules.
    
- Offensive scaling.
    
- Critical interactions.
    
- Ownership.
    
- Completed-set replacement rules.
    

### Retained Values

Newly accumulated ordinary Lightning or Poison values do not modify the active Synaptic Overload's:

- Stored Lightning Charge.
    
- Stored Poison offensive values.
    
- Preserved Poisonous Strikes strength.
    
- Retaliation percentage.
    
- Remaining duration.
    

### New Combination Eligibility

Players may continue accumulating toward subsequent eligible combinations while Synaptic Overload remains active.

No combination-specific restriction prevents ordinary Lightning or Poison accumulation.

Applicable universal restrictions remain in effect.

---

## 44. Combination Strength Comparison

Each ownership context can maintain one active Synaptic Overload instance against a particular enemy.

A new candidate belonging to the same ownership context must satisfy its replacement strength requirement.

### Offensive Comparison

Compare the incoming candidate's calculated base maximum HP-based retaliation percentage against the existing instance's retained retaliation percentage.

Perform this comparison before applicable target-side mitigation.

Do not compare previously resolved actual retaliation damage.

### Excluded Comparison Properties

Do not independently include:

- Current Magical DEF.
    
- Current Poison DMG Resistance.
    
- Current receiving maximum HP.
    
- Current remaining Stability Barrier.
    
- Current maximum Stability Barrier capacity.
    
- Current Lightning DMG Resistance.
    
- Dynamic cancellation protection cost.
    
- Previous retaliation count.
    
- Remaining combination duration.
    
- Previously distributed Lightning buffs.
    
- Preserved Poisonous Strikes strength.
    

For now, retaliation is the defining property used to determine replacement strength.

### Comparison Outcomes

|Incoming retaliation percentage|Result|
|---|---|
|Weaker than existing instance|Reject activation|
|Equal to existing instance|Replace existing instance|
|Stronger than existing instance|Replace existing instance|

The exact retaliation scaling coefficients remain subject to numerical balancing.

---

## 45. Rejected Weaker Activations

A weaker incoming Synaptic Overload is considered a rejected combination activation.

It is not a successful weaker reapplication.

### Existing Instance Preservation

A rejected weaker activation does not:

- Replace stored Lightning Charge.
    
- Replace stored Poison offensive values.
    
- Replace preserved Poisonous Strikes strength.
    
- Replace the retaliation percentage.
    
- Replace original contributor records.
    
- Refresh the remaining duration.
    
- Reset the combination's attack-related retaliation records.
    
- Establish a second same-group instance.
    

### Constituent Preservation

Do not consume the incoming candidate's completed Lightning or Poison sets merely because the candidate was rejected.

The constituent sets remain available according to their established ordinary eligibility rules.

### Alternative Combination Evaluation

If Synaptic Overload fails its replacement requirement:

1. Reject the candidate without consuming its constituents.
    
2. Preserve the existing Synaptic Overload.
    
3. Evaluate the next eligible combination according to established priority rules.
    
4. Activate an alternative combination if its requirements are fulfilled.
    
5. If no eligible combination activates, resolve applicable ordinary constituent payoffs.
    

---

## 46. Successful Combination Replacement

An equal or stronger incoming Synaptic Overload from the same ownership context successfully replaces the existing instance.

### Previous Instance Removal

Remove the previous instance's:

- Stored Lightning Charge.
    
- Stored Poison offensive values.
    
- Preserved Poisonous Strikes effect.
    
- Retaliation percentage.
    
- Remaining combination duration.
    
- Future offensive contribution records belonging to that removed instance.
    

Previously resolved damage attribution remains governed by [[Participation and Loot]].

Previously distributed independent Lightning buffs remain unaffected.

### New Instance

The replacement instance establishes:

- Newly consumed completed Lightning values.
    
- Newly consumed completed Poison values.
    
- Newly captured contributor records.
    
- Newly calculated preserved Poisonous Strikes strength.
    
- Newly calculated retaliation percentage.
    
- New initial five-second duration.
    
- Applicable ordinary Lightning benefits if Lightning directly completes the replacement.
    

### Duration Reset

Successful replacement resets the combination duration to five seconds.

The previous remaining duration is not added to the new duration.

### Attack-Related Records

Successful replacement must not circumvent the established once-per-attack per-group retaliation restriction.

If an attack already generated retaliation for the owning group, replacement during that same attack must not automatically grant another retaliation opportunity for that group.

Exact attack-record persistence across replacement remains a technical implementation consideration.

### Independent Status Preservation

Replacement does not remove independently accumulated ordinary Lightning or Poison sets except for the completed sets directly consumed by the new activation.

---

## 47. Multiplayer Trigger Eligibility

### Owning Group Membership

Only eligible members and appropriately associated entities belonging to the owning group can trigger that group's Synaptic Overload.

Original participation in its constituent accumulation is not required.

### Newly Joined Group Members

A player joining the owning group after Synaptic Overload activates may immediately become eligible to:

- Trigger incorporated Poisonous Strikes.
    
- Establish applicable attack cancellation opportunities.
    
- Generate retaliation by becoming an eligible attack target.
    
- Receive the applicable retaliation-triggering attribution share.
    

Applicable personal World Stabilization restrictions and universal participation requirements remain in effect.

Joining the group does not reset the combination's duration or retained values.

### Leaving the Group

A player leaving the owning group loses ordinary membership-based trigger eligibility, subject to universal ownership transition rules.

Their previously stored offensive contributions remain preserved.

See [[Status Ownership]], [[Party]] and [[World Stabilization]].

---

## 48. Retaliation Damage Attribution

Synaptic Overload's retaliation uses the provisional shared attribution model established for [[Venomous Stasis]].

The model recognizes both the original elemental preparation and the player responsible for creating the retaliation opportunity.

### Provisional Distribution

|Attribution recipient|Share of actual retaliation DMG|
|---|---|
|Original Lightning and Poison contributors|50%|
|Player triggering retaliation by being attacked|50%|
|Total|100%|

The exact distribution remains provisional for numerical balancing.

### Original Contributor Share

Distribute the collective original contributor share proportionally according to the applicable stored offensive contributions.

Do not automatically assign a fixed 25% share to Lightning contributors and a fixed 25% share to Poison contributors.

Their relative participation follows the contributions used to establish the retaliation's offensive strength.

### Triggering Player Share

The applicable targeted player receives the remaining 50% attribution share.

This recognizes their role in establishing the electrical retaliation opportunity.

Their current offensive attributes do not independently determine retaliation strength.

### Combined Attribution

If the triggering player is also an original contributor, they receive both applicable shares.

The original contributor share and the triggering-player share are not mutually exclusive.

### Actual Damage

Attribution follows actual resolved damage and established universal attribution rules.

Do not duplicate damage credit.

---

## 49. Retaliation Attribution Example

Assume three players participate:

- Player A contributed 70% of the applicable original retaliation offensive strength.
    
- Player B contributed 30%.
    
- Player C contributed no original Lightning or Poison values.
    

An enemy attacks Player C and triggers retaliation.

The retaliation resolves for 1,000 attributable DMG.

### Original Contributor Share

`1,000 × 0.50 = 500`

Distribute this share proportionally:

`Player A = 500 × 0.70 = 350`

`Player B = 500 × 0.30 = 150`

### Triggering Player Share

`Player C = 1,000 × 0.50 = 500`

### Result

|Player|Attributed DMG|Percentage|
|---|---|---|
|Player A|350|35%|
|Player B|150|15%|
|Player C|500|50%|
|Total|1,000|100%|

### Original Contributor Being Attacked

If Player A instead triggers the same retaliation:

|Player|Attributed DMG|
|---|---|
|Player A — Original contributor share|350|
|Player A — Retaliation-triggering share|500|
|Player B — Original contributor share|150|
|Total|1,000|

Player A receives 850 attributed DMG.

Player B receives 150 attributed DMG.

These examples use illustrative offensive values and the provisional attribution distribution.

---

## 50. Preserved Poisonous Strikes Attribution

Synaptic Overload's incorporated Poisonous Strikes retain ordinary Poisonous Strikes attribution rules.

Do not automatically apply the retaliation-specific 50/50 attribution model to incorporated Poisonous Strikes.

### Independent Attribution Models

The combination contains two separately attributed offensive effects:

- Preserved Poisonous Strikes.
    
- Retaliation.
    

Each follows its own established attribution requirements.

Ordinary direct attack DMG remains independently attributed.

### Expanded Trigger Eligibility

Allowing additional eligible owning-group members to trigger incorporated Poisonous Strikes does not automatically redefine its established damage attribution model.

The interaction between expanded group eligibility and ordinary Poisonous Strikes attribution remains governed by [[Poison]], [[Status Ownership]] and [[Participation and Loot]].

---

## 51. Contributor Departure and Death

Original stored offensive contributions remain preserved if an original contributor:

- Dies.
    
- Leaves the owning group.
    
- Stops actively attacking the affected enemy.
    
- Is no longer directly participating in retaliation opportunities.
    

Their stored offensive values are not automatically transferred to another player.

Their corresponding attribution remains associated with the original contribution under currently established rules.

### Retaliation Triggered by Lethal Attacks

If a cancellation-protected enemy successfully attacks and kills an eligible charged player, retaliation may still resolve.

The attack fulfilled its retaliation requirement before or through the player's death.

The targeted player's death does not invalidate the already-established retaliation event.

### Attribution Preservation

For now, preserve the applicable retaliation attribution, including the triggering-player share, when the triggering protected attack kills that player.

### Future Testing Requirement

Specifically revisit:

- Original contribution persistence after death.
    
- Retaliation-triggering attribution after death.
    
- Participation credit after death.
    
- Loot eligibility.
    
- Reward distribution.
    
- Encounter participation requirements.
    
- Potential exploitation of persistent contributions.
    

This follows the deferred post-death contribution review established for [[Venomous Stasis]].

Current damage attribution preservation does not independently guarantee reward or loot eligibility.

---

## 52. Party Disbanding and Ownership Transitions

Exceptional ownership transitions follow [[Status Ownership]] and [[Party]].

Synaptic Overload does not introduce a separate automatic ownership transfer rule.

### Existing Instance

Unless an applicable universal ownership rule establishes otherwise:

- Do not automatically redistribute retained offensive values.
    
- Do not automatically reset the duration.
    
- Do not duplicate the combination.
    
- Do not duplicate retaliation opportunities.
    
- Preserve historical damage attribution.
    

Exact eligibility following party disbanding, group merging and other exceptional transitions remains subject to the universal ownership framework.

These interactions must be verified during the final Core Mechanics audit.

---

## 53. Protected Attack Damage Resolution

When an enemy is protected against cancellation, its original successful attack resolves before the corresponding retaliation damage.

### Protected Attack Sequence

Apply the applicable ordinary incoming attack effects, including:

- Damage calculations.
    
- Player defensive calculations.
    
- Blocking.
    
- Stability consumption.
    
- Stability Barrier interaction.
    
- Status applications.
    
- Knockback.
    
- Applicable death resolution.
    

After resolving the protected attack, generate retaliation if its eligible opportunity was established.

### Target Death

The targeted player's death does not inherently prevent the established retaliation from resolving.

### Enemy Death During Retaliation

If retaliation kills the attacking enemy:

- Resolve ordinary enemy death.
    
- Preserve the established retaliation attribution.
    
- Resolve applicable ordinary death-related effects.
    
- End further actions requiring the enemy to remain alive.
    

Previously resolved incoming attack effects are not retroactively reversed.

---

## 54. Successfully Cancelled Attack Damage Resolution

If an eligible attack is successfully cancelled:

- Prevent the applicable incoming attack from resolving.
    
- Interrupt the remaining attack sequence.
    
- Prevent unresolved hit-dependent effects.
    
- Generate retaliation if independently eligible.
    

If retaliation subsequently kills the attacking enemy, the successfully cancelled attack remains nullified.

The enemy's death does not restore the cancelled attack or its prevented effects.

### Cancellation Without Retaliation

If retaliation has already occurred for the owning group and attack:

- Successful cancellation remains possible.
    
- Nullify the applicable incoming attack.
    
- Interrupt the remaining attack sequence.
    
- Do not generate another retaliation instance.
    

### Retaliation Without Damage

If the generated retaliation deals zero actual damage, the successful cancellation remains valid.

Cancellation does not depend on retaliation dealing actual HP DMG.

---

## 55. Enemy Death and Historical Attribution

Lethal retaliation resolves ordinary enemy death and applicable death-related effects.

Preserve the corresponding damage attribution according to the provisional 50/50 model.

Applicable participation and loot calculations follow [[Participation and Loot]].

Synaptic Overload does not introduce a new combination-specific death spreading effect.

Other independently eligible death-related status mechanics continue according to their own established rules.

Previously resolved contribution records are not removed merely because the originating combination subsequently expires or the affected enemy dies.

---

## 56. Cleansing

Cleansing Synaptic Overload removes the affected combination instance entirely.

### Removed Effects

Remove its:

- Stored Lightning Charge.
    
- Stored Poison offensive values.
    
- Preserved Poisonous Strikes effect.
    
- Retaliation percentage.
    
- Attack cancellation eligibility.
    
- Remaining combination duration.
    
- Future offensive contribution records belonging to that removed instance.
    

### Independent Status Preservation

Cleansing Synaptic Overload does not inherently remove:

- Independently accumulated ordinary Lightning stacks.
    
- Independently accumulated ordinary Poison stacks.
    
- Unrelated completed status sets.
    
- Unrelated combinations.
    
- Other groups' independently active Synaptic Overload instances.
    

### Independent Lightning Buffs

Previously distributed player-side Lightning buffs remain unaffected.

They follow their ordinary buff cleansing and expiration rules.

### No Constituent Restoration

Consumed Lightning and Poison constituent stacks are not restored when Synaptic Overload is cleansed.

This combination does not use the currently established constituent restoration mechanics associated with physical combinations.

### Historical Attribution

Previously resolved damage attribution remains governed by ordinary historical contribution rules.

Cleansing does not retroactively remove already-resolved damage.

---

## 57. Natural Expiration

Synaptic Overload naturally expires when its remaining duration reaches zero.

Upon expiration:

- Remove its preserved Poisonous Strikes effect.
    
- Remove its retaliation effect.
    
- Remove its attack cancellation eligibility.
    
- Remove its retained elemental offensive values.
    
- End future offensive damage generation from that instance.
    

### Independent Effects

Natural expiration does not inherently remove:

- Previously distributed player-side Lightning buffs.
    
- Newly accumulated ordinary Lightning stacks.
    
- Newly accumulated ordinary Poison stacks.
    
- Other independently active combinations.
    
- Other groups' Synaptic Overload instances.
    

### Lingering Phase

Synaptic Overload has no lingering phase.

Its combination-owned offensive and defensive effects end with the combination.

Independently existing ordinary effects continue according to their own rules.

---

## 58. World Stabilization

For now, Synaptic Overload does not establish combination-specific World Stabilization upon:

- Activation.
    
- Successful replacement.
    
- Retaliation.
    
- Successful attack cancellation.
    
- Natural expiration.
    
- Cleansing.
    

Ordinary Lightning and Poison accumulation may continue while the combination remains active.

Its own activation requirements, fixed duration, replacement strength comparison and once-per-attack retaliation restriction provide its initial natural limitations.

Applicable personal World Stabilization originating from other established mechanics remains governed by [[World Stabilization]].

---

## 59. PvP Interaction

Synaptic Overload is intended to be available in both PvE and PvP.

Its fundamental mechanics remain applicable against eligible player entities.

### Applicable PvP Mechanics

Potentially applicable effects include:

- Preserved Poisonous Strikes.
    
- Applicable ordinary Lightning Discharge benefits.
    
- Attack cancellation.
    
- Incoming attack nullification.
    
- Maximum HP-based retaliation.
    
- Independent group ownership.
    
- Once-per-attack retaliation.
    

### PvP Balancing

Particular considerations include:

- Repeated interruption of player attacks.
    
- Cancellation of charged abilities.
    
- Cancellation of ranged and magical attacks.
    
- Stability Barrier protection costs.
    
- Interaction with blocking.
    
- High-frequency player attacks.
    
- Maximum HP-based retaliation damage.
    
- Combination refresh and replacement frequency.
    
- Multiple independently charged groups.
    

No finalized PvP-specific restriction is established for now.

Potential PvP adjustments remain subject to gameplay testing.

---

## 60. Initial Retaliation Restrictions

Synaptic Overload establishes one fundamental retaliation frequency restriction:

**A maximum of one retaliation per attack per owning group.**

Beyond that restriction, no additional combination-specific limitations are established for initial testing.

### No Additional Restrictions

For now, do not introduce:

- Time-based internal retaliation cooldowns.
    
- Universal maximum retaliations per second.
    
- Maximum retaliation DMG per second.
    
- Per-hit retaliation damage caps.
    
- Universal maximum total retaliation damage during one activation.
    

### Cancellation Independence

The once-per-attack retaliation restriction does not independently limit cancellation attempts.

Subsequent eligible hits may still encounter applicable cancellation checks.

### Future Selective Restrictions

Individual attacks may require specific exceptions during gameplay balancing.

Do not introduce a universal additional restriction solely because an individual attack behaves disproportionately strongly.

---

## 61. Activation Resolution Order

When an eligible status application creates a potential Synaptic Overload activation:

1. Resolve the triggering status application according to ordinary application rules.
    
2. Determine eligible completed Lightning and Poison sets.
    
3. Evaluate applicable combination priority and activation requirements.
    
4. Capture the information required to calculate the incoming candidate's retaliation percentage.
    
5. If an existing same-group Synaptic Overload exists, compare the incoming percentage against the existing retained percentage.
    
6. If the incoming candidate is weaker:
    
    - Reject its activation.
        
    - Preserve its constituents.
        
    - Preserve the existing combination.
        
    - Evaluate alternative eligible combinations.
        
    - Resolve applicable ordinary payoffs if no combination activates.
        
7. If the candidate is eligible:
    
    - Capture stored Lightning Charge.
        
    - Capture stored Poison offensive values.
        
    - Capture original contributor records.
        
    - Capture applicable original critical calculations.
        
8. Consume both contributing completed elemental sets.
    
9. Remove the consumed ordinary Poisonous Strikes effect.
    
10. If replacing an existing Synaptic Overload, remove the previous combination-owned effects.
    
11. Establish the new combination's retained offensive values.
    
12. Establish its incorporated Poisonous Strikes.
    
13. Establish its retaliation percentage.
    
14. Establish its initial five-second duration.
    
15. If Lightning directly completes the combination, resolve the explicitly preserved ordinary Lightning Discharge buff and stun.
    
16. Preserve unrelated statuses and previously distributed independent buffs.
    
17. Establish its applicable attack cancellation and retaliation eligibility.
    

Exact integration into universal attack and status application resolution remains subject to [[Status Application]], [[Status Combinations]] and [[Attack Principles]].

---

## 62. Melee Retaliation and Cancellation Resolution Order

When an affected enemy would successfully hit a potentially eligible target with a melee attack:

1. Identify the corresponding enemy attack instance.
    
2. Determine successful-hit eligibility.
    
3. Determine whether the target belongs to an eligible charged ownership context.
    
4. Retrieve the applicable Synaptic Overload instance.
    
5. Determine whether retaliation has already occurred for that owning group and attack.
    
6. Independently determine cancellation eligibility.
    
7. Evaluate intrinsic cancellation immunity.
    
8. Evaluate current Lightning DMG Resistance.
    
9. Evaluate applicable Stability Barrier cancellation protection.
    
10. If necessary, calculate and resolve cancellation protection cost.
    
11. Determine whether cancellation succeeds.
    

### If Cancellation Succeeds

12. Nullify the applicable incoming attack.
    
13. Prevent its unresolved hit-dependent effects.
    
14. Interrupt the remaining attack sequence.
    
15. If retaliation remains available:
    

- Establish the retaliation event.
    
- Consume the owning group's retaliation opportunity for that attack.
    
- Calculate maximum HP-based retaliation damage.
    
- Apply current target-side mitigation.
    
- Resolve damage and attribution.
    

16. Resolve applicable ordinary enemy death if retaliation is lethal.
    

### If Cancellation Is Prevented

12. Resolve the original successful attack normally.
    
13. Preserve established retaliation eligibility even if the incoming attack kills its target.
    
14. If retaliation remains available:
    

- Establish the retaliation event.
    
- Consume the owning group's retaliation opportunity.
    
- Calculate maximum HP-based retaliation damage.
    
- Apply current target-side mitigation.
    
- Resolve damage and attribution.
    

15. Resolve applicable ordinary enemy death if retaliation is lethal.
    
16. Allow subsequent attack hits to follow their applicable cancellation and ordinary resolution rules.
    

Do not independently generate another retaliation from subsequent hits belonging to the same attack and owning group.

---

## 63. Ranged and Magical Cancellation Resolution Order

Immediately before the relevant release or cast-completion point:

1. Identify the corresponding enemy attack instance.
    
2. Determine whether the attack directly targets an eligible charged entity.
    
3. For applicable ground-targeted attacks, evaluate whether an eligible charged player occupies the intended damage area.
    
4. Determine the applicable owning group's Synaptic Overload.
    
5. Determine existing retaliation eligibility for that group and attack.
    
6. Independently evaluate cancellation eligibility.
    
7. Evaluate intrinsic cancellation immunity.
    
8. Evaluate current Lightning DMG Resistance.
    
9. Evaluate applicable Stability Barrier protection.
    
10. Resolve any applicable cancellation protection cost.
    
11. Determine whether cancellation succeeds.
    

### If Cancellation Succeeds

12. Prevent projectile, spell or attack-effect generation.
    
13. Interrupt the remaining attack sequence.
    
14. If retaliation remains available:
    

- Consume the corresponding retaliation opportunity.
    
- Calculate and resolve retaliation damage.
    
- Resolve applicable attribution.
    

15. Resolve applicable ordinary enemy death.
    

### If Cancellation Is Prevented

12. Allow the attack to release normally.
    
13. Preserve the applicable attack identity.
    
14. Record the attack's eligibility for protected-projectile or protected-effect retaliation.
    
15. Do not generate retaliation solely because release occurred.
    
16. If the attack subsequently successfully hits an eligible charged target:
    

- Resolve the protected incoming attack.
    
- Generate retaliation if the owning group's opportunity remains available.
    

17. If the attack misses all eligible targets, generate no hit-triggered retaliation.
    

The exact handling of simultaneous group eligibility, multiple projectiles and release-associated attack records remains subject to combat implementation.

---

## 64. Retaliation Damage Calculation Order

When an eligible retaliation event is established:

1. Retrieve the originating Synaptic Overload instance.
    
2. Retrieve its retained retaliation percentage.
    
3. Retrieve the enemy's current maximum HP.
    
4. Calculate the pre-mitigation maximum HP-based retaliation damage.
    
5. Do not perform an additional critical roll.
    
6. Do not independently apply the triggering player's current offensive attributes.
    
7. Apply the enemy's current applicable Magical DEF.
    
8. Apply applicable Magical DMG vulnerability.
    
9. Apply current Poison DMG Resistance.
    
10. Apply other established defensive calculations.
    
11. Apply ordinary Stability Barrier damage absorption.
    
12. Resolve actual retaliation damage.
    
13. Attribute actual damage through the provisional 50/50 model.
    
14. Resolve applicable ordinary enemy death.
    
15. Preserve the combination's retained elemental values.
    

The exact universal ordering of DEF, vulnerability, resistance and Stability Barrier calculations follows [[Damage Calculation]] and is not independently redefined by this sequence.

---

## 65. Retaliation Event Examples

### Ordinary Melee Enemy

An affected enemy attempts a successful melee hit against an eligible charged player.

The enemy possesses no applicable cancellation protection.

Result:

- Cancel the incoming hit.
    
- Prevent its damage and hit-dependent effects.
    
- Interrupt the remaining attack sequence.
    
- Generate one retaliation for the owning group.
    

### Protected Archer

An affected archer possesses applicable cancellation protection.

The archer prepares and releases an arrow.

Result at release:

- Resolve cancellation protection.
    
- Allow the arrow to release.
    
- Generate no retaliation solely from the release.
    

If the arrow successfully hits an eligible charged player:

- Resolve the incoming attack normally.
    
- Generate retaliation if the group's opportunity remains available.
    

If the arrow misses:

- Generate no hit-triggered retaliation.
    

### Ground-Targeted Spell

An affected enemy prepares a ground-targeted spell.

Immediately before release, an eligible charged player occupies its intended damage area.

If the enemy is susceptible to cancellation:

- Cancel the spell.
    
- Prevent the damaging effect from being established.
    
- Generate retaliation if eligible.
    

### Protected Multi-Hit Attack

An affected enemy performs an attack containing five hits.

The first successful hit occurs while the enemy is protected by a Stability Barrier.

- First hit: protected; ordinary incoming damage and retaliation resolve.
    
- Second hit: Barrier still active; evaluate applicable cancellation protection.
    
- Third hit: Barrier no longer active; successful cancellation may occur.
    
- Fourth and fifth hits: prevented if the third hit cancelled the remaining sequence.
    

Only one retaliation occurs for the owning group throughout the attack.

---

## 66. Lore and Visual Representation

Synaptic Overload represents an unstable electrical relationship established through accumulated Lightning and Poison.

Appropriately charged players create a retaliatory connection when the affected enemy attempts to attack them.

Lightning establishes the connection and disrupts the enemy's offensive action.

Poison generates internal maximum HP-based damage through that connection.

### Status Icon

Synaptic Overload possesses its own distinct status icon.

Display its remaining combination duration.

### Electrical Connection

Retaliation should possess a recognizable visual indication of the electrical relationship between the affected enemy and the appropriate triggering target.

The visual connection should distinguish Synaptic Overload from ordinary Lightning Discharge.

### Cancellation Feedback

Successful attack cancellation should produce recognizable feedback indicating that the enemy's offensive action was disrupted.

### Protected Retaliation Feedback

Retaliation against a cancellation-protected enemy should remain visually distinguishable from successful attack cancellation.

The presentation should not incorrectly imply that a protected attack was nullified when it resolved normally.

### Deferred Visual Development

Exact visual effects, animations, audio and damage-number presentation remain subject to [[Status Visuals]] and future implementation.

---

## 67. Placeholder Values and Balancing

|Parameter|Value / design|
|---|---|
|Required Lightning stacks|6|
|Required Poison stacks|6|
|Consumed Lightning set|Entire contributing completed set|
|Consumed Poison set|Entire contributing completed set|
|Incomplete constituent sets|Preserved|
|Initial combination duration|5 seconds|
|Duration extensions|None|
|Ownership|Independent per eligible group|
|Preserved Poisonous Strikes|Yes|
|Preserved Poisonous Strikes duration|Entire combination duration|
|Preserved Poisonous Strikes HP reference|Current maximum HP|
|Ordinary Poisonous Strikes HP reference|Current HP|
|Preserved Poisonous Strikes scaling|Stored Poison values only, for now|
|Ordinary Lightning Attack Speed buff|Preserved where eligible|
|Ordinary Lightning Movement Speed buff|Preserved where eligible|
|New Lightning buff distribution|Only when Lightning directly completes combination|
|Ordinary Lightning Discharge stun|Only when Lightning directly completes combination|
|Additional combination-specific stun|None|
|Retaliation Damage Category|Magical|
|Retaliation Damage Type|Poison|
|Retaliation damage reference|Current maximum HP|
|Retaliation Lightning scaling|Undetermined|
|Retaliation Poison scaling|Undetermined|
|Stored retaliation percentage|Constant|
|Additional retaliation critical roll|None|
|Original critical calculations|Preserved|
|Current targeted-player offensive scaling|None|
|Target-side mitigation|Dynamic|
|Retaliation frequency|Once per attack per owning group|
|Additional time-based retaliation cooldown|None|
|Cancellation frequency|Independent of retaliation|
|Melee cancellation timing|Impending successful eligible hit|
|Ranged cancellation timing|Immediately before release|
|Ground-targeted cancellation|Eligible occupied damage area at release|
|Successful blocked hits|Eligible|
|Successful zero-DMG hits|Eligible|
|Missed melee hits|Ineligible|
|Dodged melee hits|Ineligible|
|Nullified block Stability cost|None|
|Remaining attack sequence|Cancelled on successful interruption|
|Previously released projectiles|Not retroactively removed|
|Pre-activation projectile retaliation|No, for now|
|Projectiles bypassing cancellation|Eligible upon successful hit|
|Autonomous persistent damage ticks|Ineligible|
|Companion eligibility|Yes, provisionally|
|Cancellation protection cost|Stored Lightning Charge-based|
|Protection Barrier reference|Current maximum Stability Barrier|
|Partial Lightning resistance|Reduces protection cost|
|Complete Lightning resistance|Prevents cancellation|
|Complete Poison resistance|May negate retaliation damage|
|Intrinsic cancellation immunity|Prevents protection cost|
|Barrier breaking during protection|Corresponding event remains protected|
|Boss cancellation immunity|Default|
|Boss retaliation eligibility|First eligible event per attack per group|
|Retaliation attribution — original contributors|50%, provisional|
|Retaliation attribution — triggering player|50%, provisional|
|Protected lethal attack retaliation|Preserved|
|Replacement requirement|Equal or stronger retaliation percentage|
|Weaker activation|Rejected without constituent consumption|
|Replacement duration|Reset to five seconds|
|Ordinary status accumulation|Permitted|
|Cleansing constituent restoration|None|
|Previously granted Lightning buffs after removal|Preserved|
|Lingering phase|None|
|Combination-specific World Stabilization|None for now|
|Combination-specific cooldown|None|
|Additional retaliation damage caps|None for initial testing|
|Status icon duration display|Yes|

---

## 68. Numerical Balancing Requirements

The following numerical considerations remain unresolved and should be transferred to or referenced within [[Status Balancing]].

### Retaliation Damage

- Stored Lightning Charge scaling.
    
- Stored Poison offensive value scaling.
    
- Retaliation percentage formula.
    
- Relative importance of both contributing elemental sets.
    
- Maximum HP-based retaliation damage against ordinary enemies.
    
- Retaliation damage against elites and bosses.
    
- Retaliation against high maximum HP enemies.
    
- Retaliation against different Magical DEF values.
    
- Retaliation against different Poison resistance values.
    

### Preserved Poisonous Strikes

- Maximum HP-based incorporated Poisonous Strikes scaling.
    
- Relative strength compared with ordinary current HP-based Poisonous Strikes.
    
- Simultaneous ordinary and incorporated Poisonous Strikes.
    
- Offensive effectiveness when multiple group members trigger the incorporated effect.
    
- Overall damage contribution relative to retaliation.
    

### Cancellation Protection

- Stored Lightning Charge protection scaling.
    
- Maximum Stability Barrier scaling.
    
- Partial Lightning resistance adjustment.
    
- Repeated protection checks within multi-hit attacks.
    
- Effective cancellation suppression against protected ordinary enemies.
    
- Interaction between protection cost and retaliation damage absorption.
    

### Combination Duration

- Initial five-second duration.
    
- Effective retaliation opportunities at different enemy attack frequencies.
    
- Replacement frequency.
    
- Offensive effectiveness across different encounter lengths.
    

### Attribution

- Provisional 50/50 distribution.
    
- Relative value of original offensive preparation.
    
- Relative value of receiving an enemy attack.
    
- Potential participation incentives and exploitation.
    

No finalized numerical coefficients are introduced by this section.

---

## 69. Technical Implementation Requirements

The following implementation considerations remain relevant:

- Independent combination instances per eligible ownership context.
    
- Completed constituent consumption.
    
- Preservation of incomplete constituent sets.
    
- Retained Lightning Charge snapshots.
    
- Retained Poison offensive value snapshots.
    
- Original critical calculation retention.
    
- Original contributor record preservation.
    
- Dynamic maximum HP-based retaliation calculations.
    
- Independent incorporated Poisonous Strikes effects.
    
- Ordinary current HP versus combination maximum HP distinction.
    
- Ordinary Lightning buff distribution conditions.
    
- Ordinary Lightning Discharge stun conditions.
    
- Independent player-side buff persistence.
    
- Appropriately charged player eligibility.
    
- Companion ownership eligibility.
    
- Successful-hit recognition.
    
- Pre-release attack cancellation.
    
- Ground-targeted intended-area checks.
    
- Preservation of already-released projectiles.
    
- Protected-projectile retaliation eligibility.
    
- Persistent autonomous damage exclusion.
    
- Individual attack identification.
    
- Once-per-attack per-group retaliation records.
    
- Independent cancellation eligibility.
    
- Multiple eligible group resolution.
    
- Dynamic cancellation protection calculations.
    
- Repeated protection checks during multi-hit attacks.
    
- Current maximum Stability Barrier references.
    
- Current Lightning resistance references.
    
- Intrinsic cancellation immunity.
    
- Cancellation-protected damage resolution.
    
- Blocking resource preservation upon nullification.
    
- Retaliation following lethal incoming attacks.
    
- No independent retaliation critical roll.
    
- Shared retaliation attribution.
    
- Deterministic simultaneous-target attribution.
    
- Equal-or-stronger replacement comparison.
    
- Rejected activation constituent preservation.
    
- Automatic alternative combination evaluation.
    
- Attack-record preservation across replacement where applicable.
    
- Independent cleansing and expiration.
    
- Historical damage attribution preservation.
    

Exact integration remains subject to the universal combat implementation.

---

## 70. Future Core Mechanics Review

### Ordinary Poison HP Reference Reconciliation

Update the ordinary Poison framework to use current HP for ordinary percentage-based Poison damage.

Preserve maximum HP references for applicable percentage-based Poison combination effects.

Review affected notes for:

- Damage formulas.
    
- Damage examples.
    
- Current HP evaluation timing.
    
- Maximum HP evaluation timing.
    
- Stored percentage scaling.
    
- Completed-set replacement comparisons.
    
- Status spreading.
    
- Combination inheritance.
    
- Attribution.
    
- Numerical balancing descriptions.
    

Do not alter established flat damage components merely because the percentage-based HP reference changes.

### Universal Subsequent-Hit Progression

Review the proposed universal distinction between combination activation and subsequent attack-driven progression established during the development of [[Venomous Stasis]].

Verify its interaction with Synaptic Overload's incorporated Poisonous Strikes and ordinary sixth-stack payoffs.

Do not establish an additional activating-hit progression rule here without reconciling the universal framework.

### Simultaneous Additional Damage Priority

Review the universal resolution priority between:

- Direct attack damage.
    
- Ordinary Poisonous Strikes.
    
- Incorporated combination Poisonous Strikes.
    
- Other independent additional damage effects.
    

For now, ordinary Poisonous Strikes resolve before Synaptic Overload's incorporated Poisonous Strikes when both are independently eligible.

### Attack Identity

Establish a reliable universal definition of individual attacks and attack sequences.

This is particularly important for:

- Multi-hit attacks.
    
- Multi-projectile attacks.
    
- Multi-target attacks.
    
- Channeled abilities.
    
- Persistent effects.
    
- Repeated ability phases.
    
- Attack cancellation.
    
- Once-per-attack retaliation.
    

### Cross-Group Cancellation Resolution

Review deterministic handling when a single enemy attack establishes simultaneous eligibility against multiple independently charged groups.

Preserve:

- Independent group retaliation opportunities.
    
- A consistent attack cancellation outcome.
    
- Prevention of duplicate same-group retaliation.
    
- Valid attribution for each independently resolved retaliation.
    

### Ownership Transitions

Verify interaction with:

- Party disbanding.
    
- Party merging.
    
- Player departure.
    
- Newly joined players.
    
- Persistent original contributions.
    
- Existing attack-related retaliation records.
    

### Elemental Combination Priority

Verify deterministic priority between competing elemental combinations.

Preserve the established behavior that rejected activation candidates do not consume constituents or prevent alternative eligible combinations from being evaluated.

---

## 71. Advanced Gameplay Testing Requirements

### Previously Released Projectiles

Revisit whether projectiles released before Synaptic Overload became applicable should be capable of triggering retaliation on a subsequent successful hit.

For now, they are excluded.

Projectiles released through applicable cancellation protection while Synaptic Overload was active remain eligible upon a subsequent successful hit.

### Attack Cancellation Effectiveness

Test cancellation against:

- Ordinary melee enemies.
    
- Ranged enemies.
    
- Magical enemies.
    
- Ground-targeted abilities.
    
- Multi-hit attacks.
    
- Multi-target attacks.
    
- Stability Barrier-protected enemies.
    
- Enemies gaining or losing protection during an attack.
    
- Enemies with partial Lightning resistance.
    
- Enemies with complete Lightning resistance.
    
- Cancellation-immune enemies.
    
- Bosses.
    

### Retaliation Frequency

Evaluate whether the once-per-attack per-group restriction sufficiently limits retaliation damage across:

- Slow enemy attacks.
    
- Rapid individual enemy attacks.
    
- Long multi-hit abilities.
    
- Simultaneous multi-target attacks.
    
- Multiple independently charged groups.
    

Introduce additional restrictions only if gameplay testing demonstrates meaningful need.

### Post-Death Contribution

Specifically investigate:

- Retaliation after the triggering player dies.
    
- Damage attribution after original contributor death.
    
- Participation credit.
    
- Loot eligibility.
    
- Reward distribution.
    
- Potential exploitation of persistent effects.
    
- Consistency with other elemental and physical combinations.
    

### Companion Interactions

Evaluate:

- Companion retaliation eligibility.
    
- Summoned entity retaliation eligibility.
    
- Companion ownership attribution.
    
- Simultaneous player and companion hits.
    
- Temporary summon exploitation.
    
- Appropriate charge inheritance.
    

### Preserved Offensive Effects

Test the combined strength of:

- Incorporated maximum HP-based Poisonous Strikes.
    
- Ordinary current HP-based Poisonous Strikes.
    
- Ordinary Lightning speed buffs.
    
- Retaliation damage.
    
- Successful enemy attack suppression.
    

### PvP

Evaluate whether Synaptic Overload's cancellation and retaliation mechanics require PvP-specific adjustments.

Particular attention should be given to player control, ability interruption frequency and maximum HP-based retaliation.

---

## 72. Related Notes

### Fundamental Statuses

- [[Lightning]]
    
- [[Poison]]
    
- [[Ice]]
    
- [[Fire]]
    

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
    

### Related Combinations

- [[Arc Combustion]]
    
- [[Shattering Voltage]]
    
- [[Venomous Stasis]]
    
- [[Toxic Combustion]]
    
- [[Conductive Wounds]]
    
- [[Viral Wounds]]
    
- [[Disruption]]
    
- [[Corrosion]]
    
- [[Short Circuit]]
    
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
    

### Development

- [[Status]]
    
- [[Status Consolidation]]
    
- [[Status Balancing]]
    
- [[Status Visuals]]
    

---

## 73. Design Status

Synaptic Overload's fundamental mechanical review is complete.

The combination incorporates the established universal status framework and the individual decisions made during questions 367–456, including their follow-up clarifications.

Established mechanics include:

- Independent ownership per eligible group.
    
- Completed Lightning and Poison constituent consumption.
    
- Preservation of incomplete constituent sets.
    
- Constant retained elemental offensive values.
    
- Conditional ordinary Lightning Discharge benefits.
    
- Preserved maximum HP-based Poisonous Strikes.
    
- Ordinary current HP-based Poison damage distinction.
    
- Maximum HP-based Magical Poison retaliation.
    
- Original critical calculation retention.
    
- No additional retaliation critical roll.
    
- Independence from the targeted player's offensive attributes.
    
- Appropriate electrical charge eligibility.
    
- Melee successful-hit cancellation.
    
- Ranged pre-release cancellation.
    
- Ground-targeted pre-release eligibility.
    
- Protected projectile retaliation.
    
- Once-per-attack retaliation per owning group.
    
- Independent cancellation eligibility.
    
- Stored Lightning Charge-based Barrier protection cost.
    
- Dynamic cancellation protection calculations.
    
- Default boss cancellation immunity.
    
- Retaliation after lethal protected attacks.
    
- Provisional 50/50 retaliation attribution.
    
- Equal-or-stronger replacement based on retaliation percentage.
    
- Rejected weaker activation handling.
    
- Independent ordinary status accumulation.
    
- Independent cleansing and expiration.
    
- Fixed five-second duration.
    
- No lingering phase.
    
- No combination-specific World Stabilization for now.
    
- No additional combination-specific cooldowns.
    

Remaining uncertainties primarily concern:

- Numerical balancing.
    
- Detailed technical implementation.
    
- Universal attack identification.
    
- Cross-group simultaneous cancellation resolution.
    
- Universal additional damage resolution.
    
- Ordinary Poison documentation reconciliation.
    
- Exceptional ownership transitions.
    
- Advanced contribution and reward testing.
    
- Companion system integration.
    
- Projectile gameplay testing.
    
- Boss and PvP balancing.
    
- Visual and audio representation.
    

No further combination-specific mechanical questions are currently required.