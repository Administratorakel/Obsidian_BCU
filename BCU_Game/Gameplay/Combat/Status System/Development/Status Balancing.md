# Status Balancing

## Overview

This document collects numerical balancing considerations, provisional values, unresolved formulas and gameplay testing requirements for the Status System.

It serves as a central development reference rather than the authoritative source of individual status mechanics.

### Core Principles

- Establish functional mechanics before final numerical balancing.
- Preserve the individual identity of every status and combination.
- Evaluate statuses in actual combat scenarios.
- Consider interactions between different weapons, abilities and status application frequencies.
- Consider solo and multiplayer combat.
- Avoid introducing artificial restrictions unless justified by gameplay.
- Evaluate numerical adjustments before fundamentally redesigning established mechanics.

See [[Status]] and [[Status Consolidation]].

---

## 1. Balancing Classifications

### Established Mechanics

Mechanics that have been confirmed and should remain unchanged unless gameplay testing reveals a significant problem.

### Provisional Values

Numerical values established for initial implementation and testing.

These values are not considered final.

### Undetermined Values

Numerical values or formulas that have not yet been established.

### Experimental Mechanics

Mechanics that have been provisionally accepted but require practical evaluation before permanent confirmation.

---

## 2. Balancing Order

Numerical balancing should follow a structured progression.

- [ ] Establish the general DMG calculation.
- [ ] Establish representative player offensive values.
- [ ] Establish representative enemy defensive values.
- [ ] Establish weapon attack frequencies.
- [ ] Establish representative Status Chances.
- [ ] Balance fundamental physical statuses.
- [ ] Balance fundamental elemental statuses.
- [ ] Balance elemental combinations.
- [ ] Balance physical combinations.
- [ ] Balance enemy resistance profiles.
- [ ] Balance Stability Barrier interactions.
- [ ] Balance multiplayer interactions.
- [ ] Balance specialized enemy and boss encounters.

Individual mechanics may be tested earlier where appropriate.

Final values should not be established in isolation from the general combat system.

---

## 3. General Combat Dependencies

### Player Properties

- [ ] Offensive attribute scaling.
- [ ] Physical DMG.
- [ ] Magical DMG.
- [ ] Weapon DMG progression.
- [ ] Critical Chance.
- [ ] Critical DMG.
- [ ] Attack Speed.
- [ ] Animation Speed.
- [ ] Base Status Chance.
- [ ] Final Status Chance.
- [ ] Equipment-based modifiers.
- [ ] Temporary offensive buffs.

### Enemy Properties

- [ ] Maximum HP.
- [ ] Physical DEF.
- [ ] Magical DEF.
- [ ] General Defense.
- [ ] Status Chance Resistance.
- [ ] Status DMG Resistance.
- [ ] Crowd-Control Resistance.
- [ ] Stability Barrier capacity.
- [ ] Stability Barrier regeneration.
- [ ] Enemy recovery after disengagement.

### Related Systems

- [[Damage Calculation]]
- [[Critical Hits]]
- [[Stability Barrier System]]
- [[Participation and Loot]]
- [[Attack Principles]]

---

## 4. General Status Chance Balancing

### Established Mechanics

- Individual Status Chances.
- Independent status application rolls.
- Physical and magical variants sharing corresponding Status Chance.
- Multiple applications through Status Chance exceeding 100%.
- Explicitly guaranteed applications.
- General and individual Status Chance Resistance.
- Status Chance Vulnerability.

### Established Resistance Formula

**Effective Status Chance = max(0, Final Status Chance × (1 − Resistance + Vulnerability))**

### Outstanding Numerical Decisions

- [ ] Representative Base Status Chance values.
- [ ] Final Status Chance modifier scaling.
- [ ] Exact Base and Final Status Chance interactions.
- [ ] Status Chance progression through equipment.
- [ ] Status Chance progression through abilities.
- [ ] Distribution of Status Chance across Damage Types.
- [ ] Innate negative resistance.
- [ ] Player access to Status Chance Resistance.

### Testing Requirements

- [ ] Compare slow and fast weapons.
- [ ] Compare single-hit and multi-hit attacks.
- [ ] Compare single-target and AoE abilities.
- [ ] Evaluate Status Chance above 100%.
- [ ] Evaluate guaranteed applications alongside ordinary chance-based applications.
- [ ] Evaluate temporary Status Chance buffs.
- [ ] Evaluate Status Chance Vulnerability stacking.
- [ ] Evaluate enemies with resistance exceeding 100%.

See [[Status Application]] and [[Status Resistance]].

---

## 5. Status Stack Balancing

### Established Mechanics

- Fundamental physical and elemental statuses generally use six-stack completion thresholds.
- Ordinary replacement prioritizes strongest values.
- Natural decay and ordinary limited cleansing follow FIFO.
- Physical and magical contributions compete within shared status pools.
- Weaker successful applications can refresh eligible durations.

### Testing Requirements

- [ ] Evaluate six-stack completion frequency.
- [ ] Evaluate indefinite maintenance of powerful stacks.
- [ ] Evaluate stored critical contributions.
- [ ] Evaluate temporary offensive buff exploitation.
- [ ] Evaluate differences between fast and slow applications.
- [ ] Evaluate multiple stacks applied by one attack.
- [ ] Evaluate weakest-value replacement in multiplayer.
- [ ] Evaluate status pool merging.
- [ ] Evaluate cleansing as counterplay against maintained powerful stacks.

See [[Status Stacking]].

---

## 6. Status Duration Balancing

### Existing Starting Values

| Parameter | Current Value | Classification |
|---|---:|---|
| Ordinary Slash duration | 5 seconds | Provisional |
| Ordinary Fire duration | 5 seconds | Provisional |
| Ordinary Ice duration | 5 seconds | Provisional |
| Ordinary Lightning duration | 5 seconds | Provisional |
| Ordinary Poison duration | 5 seconds | Current starting value |
| World Stabilization | 5 seconds | Provisional default |

Individual status notes remain authoritative for their respective duration values.

### Established Refreshing Principle

**Resulting Duration = max(Current Remaining Duration, Incoming Duration)**

This applies where ordinary refreshing is permitted.

### Outstanding Decisions

- [ ] Final ordinary status durations.
- [ ] Individual enhanced-state durations.
- [ ] Natural stack decay intervals.
- [ ] Completed elemental set durations.
- [ ] Individual combination durations.
- [ ] Individual duration-extension formulas.
- [ ] Diminishing returns coefficients.
- [ ] Duration Resistance interactions.

### Testing Requirements

- [ ] Evaluate status maintenance during ordinary combat.
- [ ] Evaluate natural decay during disengagement.
- [ ] Evaluate fixed-duration effects.
- [ ] Evaluate cross-party refreshing of fixed-duration combinations.
- [ ] Evaluate indefinitely extendable effects.
- [ ] Evaluate independent duration-extension progression.

See [[Status Duration]].

---

## 7. Status DMG Balancing

### Outstanding General Formulas

- [ ] Status-specific stored DMG coefficients.
- [ ] General DMG calculation.
- [ ] General Defense interactions.
- [ ] Negative DEF calculation.
- [ ] Minimum DMG.
- [ ] DMG rounding.
- [ ] Guaranteed applications without originating offensive DMG.
- [ ] Damage Type conversion.
- [ ] Status DMG Resistance formulas.
- [ ] Maximum HP-based DMG scaling.
- [ ] Specialized combination DMG calculations.

### Testing Requirements

- [ ] Evaluate stored offensive DMG independently of target mitigation.
- [ ] Evaluate dynamic target-side mitigation.
- [ ] Evaluate aggregated flat DEF resolution.
- [ ] Evaluate mixed physical and magical contributions.
- [ ] Evaluate individual contributor attribution.
- [ ] Evaluate status DMG against low-DEF enemies.
- [ ] Evaluate status DMG against high-DEF enemies.
- [ ] Evaluate status DMG against Stability Barriers.
- [ ] Evaluate direct DMG versus status-generated DMG.

See [[Status Damage]].

---

## 8. Critical DMG Balancing

### General Considerations

Critical status contributions preserve their applicable stored critical properties.

Critical interactions should remain meaningful without allowing critical scaling to dominate the entire Status System.

### Outstanding Decisions

- [ ] Final general Critical Chance progression.
- [ ] Final general Critical DMG progression.
- [ ] Individual elemental critical interactions.
- [ ] Critical behavior of newly generated combination DMG.
- [ ] Critical scaling of maximum HP-based DMG.
- [ ] Additional Critical Chance Vulnerability.
- [ ] Additional Critical DMG Vulnerability.

### Testing Requirements

- [ ] Evaluate persistent critical stacks.
- [ ] Evaluate critical stack replacement.
- [ ] Evaluate multiple critical contributions within shared pools.
- [ ] Evaluate Fire's specialized critical interactions.
- [ ] Evaluate Ice's Critical Chance Vulnerability.
- [ ] Evaluate Frozen Wounds' Critical DMG Vulnerability.
- [ ] Prevent unintended repeated critical multiplication.

See [[Critical Hits]] and [[Status Damage]].

---

## 9. DEF Reduction & Vulnerability

### Established Aggregation

Identical sources use strongest-value aggregation.

Different applicable sources stack additively.

Percentage-based DEF reduction is resolved before flat DEF reduction.

Physical and magical modifiers are evaluated independently.

### Outstanding Decisions

- [ ] Flat DEF reduction scaling.
- [ ] Percentage-based DEF reduction scaling.
- [ ] Negative DEF formula.
- [ ] General Defense interactions.
- [ ] Potential DEF reduction limitations.
- [ ] Potential Vulnerability limitations.
- [ ] Status-specific DMG amplification coefficients.

### Testing Requirements

- [ ] Evaluate Impact against different enemy DEF values.
- [ ] Evaluate Puncture against different enemy HP values.
- [ ] Evaluate combined DEF reduction and Vulnerability.
- [ ] Evaluate additive modifiers from multiple combinations.
- [ ] Evaluate triggering-hit DEF reduction.
- [ ] Evaluate triggering-hit Vulnerability.
- [ ] Evaluate independent parties benefiting from shared enemy-side modifiers.

See [[Impact]], [[Puncture]] and [[Status Damage]].

---

## 10. Slash Balancing

See [[Slash]].

### Current Starting Values

| Parameter | Value |
|---|---:|
| Maximum ordinary stacks | 6 |
| Base duration | 5 seconds |
| Corresponding DEF penetration | 100% |

Base duration and DEF penetration remain provisional.

### Undetermined Values

- [ ] Slash DMG scaling coefficient.
- [ ] DoT tick interval.
- [ ] Natural stack decay interval.
- [ ] Final corresponding DEF penetration.
- [ ] Laceration-related numerical progression.

### Testing Requirements

- [ ] Evaluate Slash against high-DEF enemies.
- [ ] Evaluate Slash against low-DEF enemies.
- [ ] Evaluate sustained Laceration maintenance.
- [ ] Evaluate critical Slash contributions.
- [ ] Evaluate aggregated Slash DoT.
- [ ] Evaluate partial cleansing.
- [ ] Evaluate direct weapon DMG versus Slash-generated DMG.
- [ ] Evaluate Slash combination consumption.

---

## 11. Impact Balancing

See [[Impact]].

### Outstanding Decisions

- [ ] Individual Impact flat DEF reduction scaling.
- [ ] Ordinary Impact duration.
- [ ] Natural stack decay intervals.
- [ ] Fracture progression.
- [ ] Final Fracture percentage-based DEF reduction.
- [ ] Potential DEF reduction limitations.

### Testing Requirements

- [ ] Evaluate Impact against low and high DEF.
- [ ] Evaluate negative DEF interactions.
- [ ] Evaluate mixed physical and magical stacks.
- [ ] Evaluate enhanced Fracture progression.
- [ ] Evaluate Fracture natural decay.
- [ ] Evaluate Fracture removal through cleansing.
- [ ] Evaluate Impact against Stability Barriers.
- [ ] Evaluate preserved Fracture modifiers within combinations.

---

## 12. Puncture Balancing

See [[Puncture]].

### Current Starting Values

| Parameter | Value |
|---|---:|
| Maximum ordinary stacks | 6 |
| Vulnerability per ordinary stack | 2.5% |

### Outstanding Decisions

- [ ] Final ordinary Vulnerability per stack.
- [ ] Ordinary Puncture duration.
- [ ] Natural stack decay intervals.
- [ ] Additional Breach Stability Barrier DMG.
- [ ] Applicable Barrier DMG scaling.
- [ ] Potential Vulnerability limitations.
- [ ] Applicable Damage Category interactions.

### Testing Requirements

- [ ] Evaluate physical and magical Vulnerability.
- [ ] Evaluate Breach against ordinary enemies.
- [ ] Evaluate Breach against Barrier-protected enemies.
- [ ] Evaluate additive Vulnerability.
- [ ] Evaluate Puncture with maximum HP-based DMG.
- [ ] Evaluate preserved Breach modifiers within combinations.

---

## 13. Fire Balancing

See [[Fire]].

### Current Starting Values

| Parameter | Value |
|---|---:|
| Maximum ordinary stacks | 6 |
| Base shared duration | 5 seconds |

The base duration remains provisional.

### Undetermined Values

- [ ] Heat scaling coefficient.
- [ ] Ordinary Burn scaling coefficient.
- [ ] Combustion Burn scaling coefficient.
- [ ] Combustion burst scaling coefficient.
- [ ] Burn tick interval.
- [ ] Combustion radius.
- [ ] Combustion distance falloff.
- [ ] Completed Fire set duration behavior.

### Testing Requirements

- [ ] Evaluate pre-mitigation Heat accumulation.
- [ ] Evaluate stored critical Heat contributions.
- [ ] Evaluate specialized critical interactions.
- [ ] Evaluate Combustion burst effectiveness.
- [ ] Evaluate Burn against durable enemies.
- [ ] Evaluate Fire against grouped enemies.
- [ ] Evaluate Fire Resistance.
- [ ] Evaluate Fire combinations.

---

## 14. Ice Balancing

See [[Ice]].

### Current Starting Values

| Parameter | Value |
|---|---:|
| Maximum ordinary stacks | 6 |
| Ordinary duration | 5 seconds |
| Base Freeze duration | 3 seconds |
| Freeze extension per eligible source | 0.5 seconds |
| Maximum non-freezing effective Slow | 95% |

Ordinary duration, base Freeze duration and extension duration remain provisional.

### Undetermined Values

- [ ] Cold scaling coefficients.
- [ ] Ordinary Cold Slow progression.
- [ ] Final Slow Resistance calculation.
- [ ] Freeze duration resistance.
- [ ] Enhanced Slow strength.
- [ ] Critical Chance Vulnerability.
- [ ] Stability Barrier protection costs.
- [ ] Maximum effective crowd-control availability.

### Testing Requirements

- [ ] Evaluate Cold accumulation.
- [ ] Evaluate independent party Cold contributions.
- [ ] Evaluate ordinary Slow versus Cold Slow.
- [ ] Evaluate proportional Slow distribution.
- [ ] Evaluate forced thawing.
- [ ] Evaluate the 95% non-freezing Slow limit.
- [ ] Evaluate Freeze duration extensions.
- [ ] Evaluate Freeze immunity.
- [ ] Evaluate complete Ice DMG Resistance.
- [ ] Evaluate Ice against Stability Barriers.
- [ ] Evaluate crowd-control frequency against bosses.
- [ ] Evaluate Freeze-related combinations.

Ice mechanics must be reconciled with the latest Frost Penetration decisions before numerical balancing.

---

## 15. Lightning Balancing

See [[Lightning]].

### Current Provisional Values

| Parameter | Value |
|---|---:|
| Maximum ordinary stacks | 6 |
| Base shared duration | 5 seconds |
| Third-stack stun | 0.5 seconds |
| Sixth-stack Discharge stun | 1 second |
| Discharge buff duration | 5 seconds |
| Discharge buff radius | 5 meters |
| Speed scaling coefficient | 0.005% per Charge |
| Third- and sixth-stack base Barrier cost | 50% |
| Stored Charge Barrier coefficient | 0.000005 |

### Undetermined Values

- [ ] Charge scaling coefficient.
- [ ] Fourth-stack animation interruption duration.
- [ ] Fifth-stack animation interruption duration.
- [ ] Final movement speed scaling.
- [ ] Final Attack Speed scaling.
- [ ] Final Animation Speed scaling.
- [ ] Final Barrier protection formula.
- [ ] Potential speed limitations.

### Testing Requirements

- [ ] Evaluate Lightning crowd-control frequency.
- [ ] Evaluate overlapping stuns.
- [ ] Evaluate animation interruption.
- [ ] Evaluate Discharge against groups.
- [ ] Evaluate speed buff maintenance.
- [ ] Evaluate speed scaling with high stored Charge.
- [ ] Evaluate fast-weapon interactions.
- [ ] Evaluate Stability Barrier consumption.
- [ ] Evaluate Lightning Resistance.
- [ ] Evaluate Lightning combinations.

---

## 16. Poison Balancing

See [[Poison]].

### Current Starting Values

| Parameter | Value |
|---|---:|
| Maximum ordinary stacks | 6 |
| Base stack duration | 5 seconds |
| Poisonous Strikes duration | 5 seconds |
| Maximum ordinary death-spread targets | 3 |
| Poison stacks per ordinary spread target | 3 |
| Ordinary spread stored DMG transfer | 50% |

### Undetermined Values

- [ ] Poison stored DMG scaling.
- [ ] Maximum HP-based DMG scaling.
- [ ] Critical maximum HP-based DMG interactions.
- [ ] Ordinary spreading radius.
- [ ] Applicable Barrier DMG interactions.
- [ ] Potential boss-specific scaling considerations.

### Testing Requirements

- [ ] Evaluate Poison against low-HP enemies.
- [ ] Evaluate Poison against high-HP enemies.
- [ ] Evaluate Poison against elites and bosses.
- [ ] Evaluate Poison against Stability Barriers.
- [ ] Evaluate fast-weapon interactions.
- [ ] Evaluate Poisonous Strikes availability.
- [ ] Evaluate death-triggered spreading.
- [ ] Evaluate recursive spreading.
- [ ] Evaluate spreading-generated combinations.
- [ ] Evaluate Poison Resistance.
- [ ] Evaluate preserved Poison effects within combinations.

---

## 17. Elemental Combination Balancing

### General Considerations

- [ ] Individual activation frequency.
- [ ] Stored-value scaling.
- [ ] Constituent status consumption costs.
- [ ] Preserved constituent effects.
- [ ] Duration.
- [ ] Replacement strength comparison.
- [ ] Specialized progression.
- [ ] Critical interactions.
- [ ] Resistance inheritance.
- [ ] Solo availability.
- [ ] Multiplayer availability.
- [ ] Independent party instances.

### [[Cool Combustion]]

- [ ] Heat and Cold conversion scaling.
- [ ] Burst and sustained DMG distribution.
- [ ] Duration and constituent preservation.

### [[Arc Combustion]]

- [ ] Electrical wave scaling.
- [ ] Wave frequency.
- [ ] Stored Heat and Charge contributions.
- [ ] AoE effectiveness.
- [ ] Duration and replacement behavior.

### [[Toxic Combustion]]

- [ ] Toxic Blight DMG.
- [ ] DoT tick frequency.
- [ ] Preserved Poisonous Strikes.
- [ ] Reuse of completed Poison sets.
- [ ] Maximum HP-based DMG interactions.

### [[Shattering Voltage]]

- [ ] Ice and Lightning DMG scaling.
- [ ] Crowd-control interactions.
- [ ] Specialized replacement restrictions.
- [ ] Ice-related execution interactions.

### [[Venomous Stasis]]

- [ ] Duration.
- [ ] Reactivation frequency.
- [ ] Crowd-control effectiveness.
- [ ] Preserved elemental effects.

### [[Synaptic Overload]]

- [ ] Follow-up attack frequency.
- [ ] Lightning and Poison contribution scaling.
- [ ] Maximum HP-based DMG interactions.
- [ ] Fast-weapon effectiveness.

Individual numerical values must be collected during their respective consolidation passes.

---

## 18. Physical Combination Balancing

### General Considerations

- [ ] Combination activation frequency.
- [ ] Combination ownership limits.
- [ ] Non-owning weaker contributions.
- [ ] Cross-party refreshing.
- [ ] Replacement strength comparison.
- [ ] Specialized progression inheritance.
- [ ] Individual duration.
- [ ] Individual World Stabilization duration.
- [ ] Individual lingering phases.
- [ ] Constituent restoration through cleansing.
- [ ] Participation incentives.
- [ ] Contributor-specific benefits.

### Slash Combinations

#### [[Cauterization]]

- [ ] Burst DMG scaling.
- [ ] Remaining Laceration DMG conversion.
- [ ] Status Chance Vulnerability coefficient.
- [ ] Duration.

Existing Status Chance Vulnerability scaling coefficient:

- 0.00005 percentage points per point of combined pre-mitigation burst DMG.

#### [[Frozen Wounds]]

- [ ] Enhanced Slash DoT scaling.
- [ ] Stored Ice contribution.
- [ ] Frozen Phase duration.
- [ ] Enhanced DoT duration.
- [ ] Critical DMG Vulnerability.

Existing starting values:

- Additional Critical DMG multiplier: +1.0.
- Enhanced DoT phase: 5 seconds.

#### [[Conductive Wounds]]

- [ ] Independent propagation chance.
- [ ] Lightning Charge scaling.
- [ ] Laceration contribution scaling.
- [ ] Propagation frequency.
- [ ] Electrical bouncing effectiveness.

Existing starting values:

- Duration: 5 seconds.
- Initial propagation radius: 5 meters.

#### [[Viral Wounds]]

- [ ] Vulnerability per progression step.
- [ ] Maximum progression.
- [ ] Specialized progression inheritance.
- [ ] Preserved Poison and Slash effects.

Existing starting values:

- Vulnerability per Viral stack: 12.5%.
- Maximum Viral stacks: 4.
- Maximum resulting Viral Vulnerability: 50%.
- Duration: 5 seconds.

Older progression requirements must be reconciled with the current cross-party participation framework.

---

## 19. Impact Combination Balancing

### [[Thermal Fracture]]

- [ ] Preserved Fracture reductions.
- [ ] Compounding flat DEF reduction.
- [ ] Thermal Fracture Burn DMG.
- [ ] Initial AoE size.
- [ ] Inherited effect scaling.
- [ ] Direct and inherited duration behavior.

### [[Shatter]]

- [ ] Additional DEF reduction.
- [ ] Freeze duration.
- [ ] Extension scaling.
- [ ] Lingering DEF reductions.
- [ ] World Stabilization timing.

### [[Disruption]]

- [ ] Electrical Pulse DMG.
- [ ] Pulse frequency.
- [ ] Remembered Charge scaling.
- [ ] Preserved Fracture progression.
- [ ] Duration extensions.
- [ ] Contributor-specific speed buffs.

### [[Corrosion]]

- [ ] Progressive flat DEF reduction.
- [ ] Physical and magical reduction distribution.
- [ ] Poisonous Strikes interactions.
- [ ] Inherited Corrosion scaling.
- [ ] Death-triggered propagation.
- [ ] Multiple inherited contributions.
- [ ] Duration refreshing.

---

## 20. Puncture Combination Balancing

### [[Internal Combustion]]

- [ ] Delayed burst DMG.
- [ ] Missing HP-based scaling.
- [ ] Stored Heat accumulation.
- [ ] Stored Puncture values.
- [ ] Preserved Vulnerability.
- [ ] Stability Barrier interactions.

Existing provisional countdown:

- 5 seconds.

### [[Frost Penetration]]

- [ ] Stored Ice DMG scaling.
- [ ] Execution threshold scaling.
- [ ] Execution through Stability Barriers.
- [ ] Cold progression.
- [ ] Additional Freeze duration.
- [ ] Duration-extension diminishing returns.
- [ ] Lingering execution threshold.
- [ ] Preserved Breach modifiers.

Existing lingering phase duration:

- 5 seconds.

### [[Short Circuit]]

- [ ] Stored electrical Charge scaling.
- [ ] Additional electrical DMG.
- [ ] Percentage-based Barrier destruction.
- [ ] Personal Attack Speed progression.
- [ ] Preserved Breach modifiers.
- [ ] Fixed-duration behavior.

Existing starting duration:

- 5 seconds.

### [[Toxic Infiltration]]

- [ ] Maximum HP-based Poison DMG.
- [ ] Base Breach Vulnerability.
- [ ] Progressive Vulnerability coefficient.
- [ ] Vulnerability asymptote.
- [ ] Independent duration-extension progression.
- [ ] Diminishing returns coefficients.
- [ ] Specialized progression inheritance.

---

## 21. Status Resistance Balancing

### General Status Chance Resistance

Primarily intended for elites and bosses.

Most ordinary enemies should possess no General Status Chance Resistance.

### Outstanding Decisions

- [ ] Representative elite resistance values.
- [ ] Representative boss resistance values.
- [ ] Individual enemy resistance profiles.
- [ ] Innate Status Chance Vulnerability.
- [ ] Negative resistance implementation.
- [ ] Status DMG Resistance values.
- [ ] Crowd-Control Resistance values.
- [ ] Player resistance progression.

### Testing Requirements

- [ ] Evaluate resistance against different weapon attack frequencies.
- [ ] Evaluate resistance against high Status Chance builds.
- [ ] Evaluate resistance exceeding 100%.
- [ ] Evaluate guaranteed status applications.
- [ ] Evaluate complete DMG prevention without preventing buildup.
- [ ] Evaluate combinations against resistant enemies.
- [ ] Evaluate specialized resistance penetration.
- [ ] Evaluate temporary immunity.

See [[Status Resistance]].

---

## 22. Stability Barrier Balancing

### Outstanding Decisions

- [ ] General Stability Barrier capacity scaling.
- [ ] Stability Barrier regeneration.
- [ ] Independent Barrier DEF.
- [ ] Barrier overflow behavior.
- [ ] Crowd-control protection costs.
- [ ] Ice protection formulas.
- [ ] Lightning protection formulas.
- [ ] Breach Barrier DMG bonus.
- [ ] Frost Penetration execution interactions.
- [ ] Short Circuit percentage-based destruction.

### Testing Requirements

- [ ] Evaluate status DMG against active Barriers.
- [ ] Evaluate maximum HP-based DMG against Barriers.
- [ ] Evaluate simultaneous crowd-control protection.
- [ ] Evaluate complete immunity before Barrier protection.
- [ ] Evaluate insufficient Barrier capacity.
- [ ] Evaluate Barrier restoration.
- [ ] Evaluate coordinated Barrier destruction.
- [ ] Evaluate Barrier-focused combinations.

See [[Stability Barrier System]].

---

## 23. Status Cleansing Balancing

### Established Mechanics

- Ordinary limited cleansing follows FIFO.
- Partial cleansing preserves duration and progression.
- Physical combination cleansing reduces both constituent statuses to three ordinary stacks.
- FIFO reduction precedes strongest-value comparison.
- Complete cleansing removes restored constituent stacks.
- Cleansing does not trigger World Stabilization.

### Outstanding Decisions

- [ ] Player cleansing access.
- [ ] Enemy cleansing access.
- [ ] Cleansing ability frequency.
- [ ] Cleansing resource costs.
- [ ] Cleansing target restrictions.
- [ ] Protected status effects.
- [ ] Individual elemental combination cleansing behavior.

### Testing Requirements

- [ ] Evaluate cleansing against maintained powerful stacks.
- [ ] Evaluate cleansing against multiple independent parties.
- [ ] Evaluate completed elemental set indivisibility.
- [ ] Evaluate three-stack constituent restoration.
- [ ] Evaluate combination reactivation frequency after cleansing.
- [ ] Evaluate restoration ownership.
- [ ] Evaluate complete entity cleansing.

See [[Status Cleansing]].

---

## 24. Status Spreading Balancing

### Outstanding Decisions

- [ ] Individual propagation radii.
- [ ] Individual transferred stack counts.
- [ ] Individual stored DMG transfer coefficients.
- [ ] Individual propagation chances.
- [ ] Recursive propagation restrictions.
- [ ] Inherited combination scaling.
- [ ] Simultaneous spreading resolution.

### Testing Requirements

- [ ] Evaluate spreading against small enemy groups.
- [ ] Evaluate spreading against large enemy groups.
- [ ] Evaluate enemy death chains.
- [ ] Evaluate recursive stored-value reductions.
- [ ] Evaluate spreading-generated combinations.
- [ ] Evaluate inherited effects.
- [ ] Evaluate spreading after party changes.
- [ ] Evaluate spreading from disbanded parties.
- [ ] Evaluate multiplayer participation through propagation.

See [[Status Spreading]].

---

## 25. World Stabilization Balancing

### Current Starting Value

Default World Stabilization duration: 5 seconds.

This value remains provisional.

### Outstanding Decisions

- [ ] Individual stabilization durations for all twelve physical combinations.
- [ ] Individual stabilization timing.
- [ ] Lingering-phase overlap.
- [ ] Personal and party-wide restriction interactions.
- [ ] Autonomous spreading during personal restrictions.

### Testing Requirements

- [ ] Evaluate preparation of combinations during stabilization.
- [ ] Evaluate combination availability immediately after stabilization.
- [ ] Evaluate overlapping stabilization durations.
- [ ] Evaluate multiple physical stabilization classifications.
- [ ] Evaluate cross-party rotation of physical combinations.
- [ ] Evaluate participation without ownership.
- [ ] Evaluate personal application restrictions.
- [ ] Evaluate repeated party membership changes.
- [ ] Evaluate stabilization against bosses.

See [[World Stabilization]].

---

## 26. Multiplayer Balancing

### Shared Status Pools

- [ ] Evaluate status buildup with increasing party size.
- [ ] Evaluate mixed weapon attack frequencies.
- [ ] Evaluate strongest-value retention.
- [ ] Evaluate temporary offensive buffs.
- [ ] Evaluate individual contribution distribution.

### Combination Ownership

- [ ] Evaluate enemy-wide physical combination ownership.
- [ ] Evaluate independent elemental combination instances.
- [ ] Evaluate weaker non-owning contributions.
- [ ] Evaluate stronger contribution replacement.
- [ ] Evaluate ownership transfer.
- [ ] Evaluate participation restrictions.
- [ ] Evaluate simultaneous different physical combinations.

### Party Changes

- [ ] Evaluate shared pool merging.
- [ ] Evaluate contribution persistence after leaving.
- [ ] Evaluate disbanded party contributions.
- [ ] Evaluate personal World Stabilization.
- [ ] Evaluate cleansing restoration ownership.

### Participation

- [ ] Establish combination participation weighting.
- [ ] Establish Barrier DMG weighting.
- [ ] Establish Barrier protection consumption weighting.
- [ ] Establish status-related participation weighting.
- [ ] Review enemy recovery and participation reset conditions.

See [[Status Ownership]] and [[Participation and Loot]].

---

## 27. Weapon-Specific Status Testing

Status effectiveness must be evaluated across different weapon identities.

### Relevant Weapon Properties

- Attack frequency.
- Individual hit frequency.
- Damage per hit.
- Multi-hit attacks.
- AoE coverage.
- Attack range.
- Mobility.
- Ability cooldowns.
- Guaranteed status applications.
- Weapon-specific status interactions.

### Testing Requirements

- [ ] Compare fast and slow weapons.
- [ ] Compare heavy and light weapons.
- [ ] Compare single-target and AoE weapons.
- [ ] Compare melee and ranged weapons.
- [ ] Evaluate weapons with specialized status identities.
- [ ] Evaluate the relationship between direct DMG and status DMG.
- [ ] Evaluate status application during normal attack loops.
- [ ] Evaluate status application through abilities.
- [ ] Evaluate temporary Attack Speed and Animation Speed buffs.

Different weapons do not need to possess identical status effectiveness.

Their effectiveness should remain consistent with their established weapon identities.

---

## 28. Otherworldly Status Balancing

### [[Instability]]

- [ ] Status application conditions.
- [ ] Stability cost inefficiency.
- [ ] DoT scaling.
- [ ] Duration.
- [ ] Enemy-specific progression.
- [ ] Glitched enemy behavior.
- [ ] Cleansing interactions.

### [[Coptering]]

- [ ] Review existing numerical values.
- [ ] Review outstanding individual balancing decisions.
- [ ] Evaluate application conditions.
- [ ] Evaluate progression.
- [ ] Evaluate duration.
- [ ] Evaluate specialized combat interactions.

Otherworldly statuses must be balanced individually rather than automatically inheriting all ordinary status assumptions.

---

## 29. Representative Testing Scenarios

The following testing scenarios should be prepared during implementation.

### Ordinary Combat

- [ ] Single ordinary enemy.
- [ ] Small enemy group.
- [ ] Large enemy group.
- [ ] Fast-moving enemy.
- [ ] Slow durable enemy.
- [ ] Low-DEF enemy.
- [ ] High-DEF enemy.

### Elite & Boss Combat

- [ ] Enemy with Status Chance Resistance.
- [ ] Enemy with Status DMG Resistance.
- [ ] Enemy with crowd-control immunity.
- [ ] Enemy with temporary immunity.
- [ ] Enemy with Stability Barrier.
- [ ] Boss with high maximum HP.
- [ ] Boss with specialized resistance transitions.

### Multiplayer Combat

- [ ] Solo player.
- [ ] Small party.
- [ ] Multiple independent solo players.
- [ ] Multiple independent parties.
- [ ] Parties with different Damage Categories.
- [ ] Parties with different status specializations.
- [ ] Parties competing for physical combination ownership.
- [ ] Party membership changes during combat.

### Extended Combat

- [ ] Indefinite status maintenance.
- [ ] Repeated combination activation.
- [ ] Repeated duration extensions.
- [ ] Recursive spreading.
- [ ] Repeated cleansing.
- [ ] Enemy disengagement and recovery.

---

## 30. Balancing Measurements

Potential measurements for future gameplay testing include:

- Average status applications per second.
- Average time required to reach six stacks.
- Average enhanced-status availability.
- Average completed elemental set availability.
- Average combination activation frequency.
- Average status duration.
- Average status DMG contribution.
- Average combination DMG contribution.
- Average crowd-control availability.
- Average Stability Barrier consumption.
- Average spreading targets.
- Average World Stabilization downtime.
- Average enemy time to defeat.
- Relative solo and multiplayer effectiveness.

These measurements are intended to identify balancing problems rather than establish mandatory universal performance targets.

---

## 31. Balancing Risks

The following interactions deserve particular attention.

### Persistent Stored Values

Weakest-value replacement and duration refreshing can allow powerful temporary contributions to remain active for extended periods.

### High Attack Frequency

Fast weapons may possess significant advantages in status application, progression and follow-up triggers.

### Additive Defensive Modifiers

Multiple DEF reduction and Vulnerability sources may substantially increase incoming DMG.

### Maximum HP-Based DMG

Poison-related effects may scale disproportionately against high-HP enemies.

### Crowd-Control Availability

Repeated Cold, Lightning and combination effects may reduce enemy combat opportunities excessively.

### Recursive Spreading

Large enemy groups may generate extensive propagation chains and subsequent combinations.

### Cross-Party Combination Rotation

Independent parties may collectively maintain powerful physical combinations more consistently than intended.

### Duration Extensions

Repeated qualifying events may maintain specialized combinations for excessive durations.

### Cleansing Restoration

Restoring constituent stacks may significantly reduce the investment required for subsequent combination activation.

These are potential balancing concerns, not confirmed gameplay problems.

---

## 32. Recording Balancing Changes

Future numerical changes should be documented within their authoritative individual notes.

Where appropriate, record:

- Previous value.
- New value.
- Reason for adjustment.
- Relevant testing conditions.
- Observed gameplay result.
- Remaining concerns.

Avoid permanently maintaining duplicate authoritative numerical values across multiple notes.

This document may retain representative starting values and references for convenient comparison.

---

## Related Notes

- [[Status]]
- [[Status Consolidation]]
- [[Status Visuals]]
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
- [[Damage Calculation]]
- [[Critical Hits]]
- [[Stability Barrier System]]
- [[Participation and Loot]]
- [[Attack Principles]]