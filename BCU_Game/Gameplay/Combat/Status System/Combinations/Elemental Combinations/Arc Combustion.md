# Arc Combustion

**Combination:** [[Fire]] + [[Lightning]]  
**Status Family:** Elemental + Elemental  
**Identity:** Electrical chain reactions, distributed explosions, Charge harvesting and recursive combination activation  
**Primary Damage Type:** Fire  
**Secondary Damage Type:** Lightning  
**Damage Categories:** Physical and Magical  
**Activation:** Six Fire stacks and an eligible completed Lightning set  
**Primary Explosions per Activation:** 1  
**Electrical Arcs per Activation:** 3  
**Journeys per Arc:** 2  
**Secondary Explosions per Activation:** 6  
**Maximum Targeting Range per Journey:** 5 meters (provisional)  
**Wave Interval:** 1 second (provisional)  
**Secondary Explosion Radius:** 50% of ordinary Combustion radius (provisional)  
**Secondary DMG Falloff:** None  
**Combination-Specific Cooldown:** None  
**Maximum Recursion Depth:** Unrestricted for initial testing  
**Availability:** Solo and multiplayer

---

## Overview

Arc Combustion combines accumulated Fire Heat with completed Lightning Charge.

The initial Fire explosion follows ordinary Combustion mechanics, including Burn generation and Heat propagation.

After the primary explosion, three electrical arcs travel between enemies. Each arc completes two journeys and produces a Lightning explosion at the end of each journey.

Direct electrical arc arrivals can:

- Apply guaranteed Lightning stacks.
- Trigger ordinary Lightning milestones.
- Activate eligible status combinations.
- Harvest accumulated Lightning Charge.
- Interrupt enemy animations.
- Generate further Arc Combustions.

Locally harvested Charge strengthens the corresponding Lightning explosion without permanently increasing the originating arc's Charge.

Recursive Arc Combustions can extend the original chain reaction through additional generations.

---

## 1. Design Philosophy

Arc Combustion specializes in selective electrical propagation rather than unrestricted conversion of surrounding Fire properties.

Unlike [[Cold Combustion]], Arc Combustion preserves ordinary Fire propagation while introducing additional electrical explosions.

Its primary strategic elements are:

- Preparing enemies with ordinary Lightning stacks.
- Preparing multiple potential combination targets.
- Distributing electrical explosions throughout enemy groups.
- Harvesting accumulated Charge.
- Generating recursive combination activations.
- Interrupting enemy animations.
- Concentrating multiple explosions against isolated enemies.

Arc Combustion should remain valuable against both scattered enemy groups and isolated targets.

Recursive potential remains unrestricted during initial implementation and testing.

---

## 2. Activation Requirements

Arc Combustion requires:

- Six ordinary Fire stacks.
- An eligible completed Lightning set.
- Both requirements belonging to the same responsible status pool.

Eligible activation scenarios include:

- Completing Fire against an enemy with an existing completed Lightning set.
- Completing Lightning against an enemy with six eligible Fire stacks.
- Completing both sets through the same damage instance.
- Completing Lightning through an electrical arc's guaranteed application.
- Other explicitly established mechanics satisfying both requirements.

Arc Combustion activates automatically when its requirements and applicable combination eligibility rules are satisfied.

See [[Status Combinations]].

---

## 3. Combination Priority

Arc Combustion follows universal combination priority rules.

Eligible combinations take priority over ordinary sixth-stack payoffs.

When Arc Combustion activates:

- Ordinary Combustion does not generate an additional independent explosion.
- The primary Fire explosion of Arc Combustion represents the ordinary Combustion payoff.
- A newly completed Lightning set consumed immediately by Arc Combustion does not independently resolve ordinary Lightning Discharge.
- Previously granted player-side Discharge buffs remain unaffected.

Competing combinations are evaluated according to their established eligibility, completion timing and priority rules.

If another eligible combination consumes the required Charge first, that Charge cannot also activate Arc Combustion.

---

## 4. Simultaneous Status Completion

Fire and Lightning may complete through the same damage instance.

The following principles apply:

1. Resolve applicable status applications.
2. Determine both completed sets.
3. Evaluate combination eligibility.
4. Calculate accumulated Fire Heat.
5. Establish completed Lightning Charge.
6. Determine whether the completing Lightning application permits an additional Discharge critical roll.
7. Preserve applicable stored offensive properties and contributor attribution.
8. Consume the eligible status sets.
9. Resolve the primary Fire explosion.
10. Begin the electrical arc sequence.

When Arc Combustion replaces a newly completed Lightning Discharge:

- No separate ordinary Discharge stun occurs.
- No new ordinary Discharge speed buff is granted.
- The applicable critical eligibility rules still determine completed Charge.
- Previously granted Discharge buffs remain unaffected.

---

## 5. Primary Fire Explosion

The initial explosion follows ordinary [[Fire]] Combustion mechanics.

It preserves:

- Accumulated Fire Heat.
- Eligible remembered propagated Heat.
- Ordinary Combustion DMG coefficients.
- Physical and Magical Damage Categories.
- Ordinary Combustion critical strike mechanics.
- Ordinary Combustion radius.
- Ordinary distance-based DMG falloff.
- Ordinary Burn generation.
- Ordinary Heat propagation.
- Ordinary Fire consumption rules.

Lightning does not directly increase the primary Fire explosion's DMG.

The electrical arcs represent Arc Combustion's additional Lightning component.

---

## 6. Primary Burn Generation

The primary explosion generates Burn according to ordinary Combustion rules.

- Applicable Burn values are compared using established strongest-value retention.
- Stronger or equal Burn values replace the retained Burn.
- Weaker Burn values can refresh the eligible retained duration.
- Replacement and refresh preserve the existing Burn tick schedule.
- If no Burn exists, a fresh tick schedule is established.
- The ordinary Combustion critical result applies to its generated Burn.

Arc Combustion introduces no additional independent primary Burn critical roll.

See [[Fire]] and [[Status Duration]].

---

## 7. Primary Heat Propagation

The primary explosion propagates Heat according to ordinary Combustion mechanics.

- Propagated Heat retains applicable offensive properties.
- Original Damage Category proportions remain preserved.
- Original contributor attribution remains preserved.
- Stronger or equal propagated Heat replaces retained propagated Heat.
- Weaker propagated Heat can refresh its eligible duration.
- Propagated Heat does not independently count as an ordinary Fire stack.

Secondary Lightning explosions do not propagate Fire Heat.

---

## 8. Electrical Arc Structure

Every Arc Combustion activation generates three electrical arcs.

Each arc independently completes two journeys.

|Explosion|Amount|
|---|--:|
|Primary Fire explosion|1|
|First-wave Lightning explosions|3|
|Second-wave Lightning explosions|3|
|Total explosions per activation|7|

Each arc retains:

- Its activation identifier.
- Its chain identifier.
- Its originating Charge.
- Original Damage Category distribution.
- Original contributor attribution.
- Its current position.
- Its selected destination.
- Its remaining journey count.
- Its scheduled arrival time.

Locally harvested Charge does not permanently modify these originating offensive values.

---

## 9. Wave Timing

Arc Combustion uses fixed wave timing rather than fixed electrical travel speed.

|Time after activation|Event|
|---|---|
|0 seconds|Primary Fire explosion|
|1 second|Three first-wave Lightning explosions|
|2 seconds|Three second-wave Lightning explosions|

The one-second interval remains provisional.

General rules:

- All arcs belonging to one activation share the same scheduled wave arrival times.
- Different travel distances do not change arrival timing.
- Arc travel presentation adjusts to the required distance.
- Short journeys retain the same timing as long journeys.
- Remaining on the same enemy does not cause premature detonation.
- Recursively activated Arc Combustions establish their own wave schedules relative to their activation time.

---

## 10. Arc Targeting Range

Each individual journey possesses a provisional maximum targeting range of five meters.

### First Wave

Range is measured from the initial explosion center.

### Second Wave

Range is measured from the arc's previous destination.

An arc can therefore travel up to ten meters across both journeys through its initial target selections.

Movement after target selection may extend the actual traveled distance.

Targeting range:

- Does not scale with stored Heat.
- Does not scale with originating Charge.
- Does not scale with locally harvested Charge.
- Applies when selecting a destination.
- Also applies when returning to the primary target.

---

## 11. Targeting Priority

Electrical arcs prioritize enemies using the following order:

1. Highest ordinary Lightning stack count.
2. Previously untargeted enemies within the same chain.
3. Closest eligible enemy.

Ordinary stack progression is more important than targeting history or proximity.

|Ordinary Lightning Stacks|Priority|
|---|---|
|5|Highest|
|4|High|
|3|Medium-high|
|2|Medium|
|1|Low|
|0|Lowest|

Completed Lightning sets do not automatically receive six-stack targeting priority.

If an enemy possesses both a completed Lightning set and an independently accumulating ordinary set, targeting priority references only its ordinary accumulating stacks.

Only the responsible pool's Lightning stacks influence targeting priority.

---

## 12. Coordinated Target Selection

Arcs coordinate target selection at the beginning of their respective waves.

- Arcs attempt to select different enemies when equally suitable alternatives exist.
- Previously untargeted enemies receive priority when ordinary stack counts are equal.
- Higher ordinary stack counts remain more important than targeting history.
- Proximity resolves remaining equal-priority alternatives.
- Multiple arcs may select the same enemy.
- Duplicate targeting does not reduce their explosion DMG.

Enemies are registered in the shared targeting history immediately upon selection.

This allows subsequent coordinated selections to recognize already selected targets.

First-wave targeting occurs after the primary Fire explosion.

Second-wave targeting occurs after the applicable first-wave effects have resolved.

Exact tie-breaking between otherwise identical targets remains an implementation detail.

---

## 13. Chain-Wide Targeting History

Every independent Arc Combustion chain maintains shared targeting history.

All descendant activations inherit and contribute to this history.

An enemy becomes previously targeted when:

- It serves as the primary target of an Arc Combustion activation within that chain.
- An electrical arc belonging to that chain selects it as a direct target.

Registration occurs immediately.

It does not require:

- Successful arc arrival.
- Successful Lightning application.
- Successful Charge harvesting.
- Successful interruption.
- Actual DMG dealt.

Enemies merely caught within an explosion's AoE are not automatically registered as directly targeted enemies.

Targeting history influences selection priority but does not prevent repeated targeting.

---

## 14. Enemy Entity Identity

Targeting history references individual enemy entities.

### Death and Respawning

When an enemy dies, its original entity is no longer considered the same entity as a subsequently respawned enemy.

A respawned enemy:

- Is treated as a new entity.
- Does not inherit the previous entity's targeting history.
- Does not inherit its interruption progression.

This remains applicable to special respawn mechanics.

### Transformation Without Death

Enemies transforming without dying generally retain their existing targeting history and entity identity.

Individual transformations may possess explicitly established exceptions.

---

## 15. Moving Targets

Once an arc selects an enemy:

- It retains that enemy as its destination.
- It follows the enemy's movement.
- Moving beyond the original targeting range does not invalidate selection.
- Scheduled arrival timing remains unchanged.
- Travel presentation adjusts to movement.

Changes to the target's status properties during travel do not automatically cause retargeting.

Charge harvesting references the target's actual eligible status properties upon arrival.

---

## 16. Insufficient Targets

Arc Combustion always attempts to resolve its complete six secondary explosions.

When insufficient distinct enemies exist:

- Multiple arcs may target the same enemy.
- Individual explosion strength is not reduced.
- Simultaneous arrivals follow shared chain interaction rules.

### Isolated Primary Target

If no surrounding enemies are available:

- All three arcs can remain on the primary target.
- Three explosions occur during the first wave.
- Three explosions occur during the second wave.
- Each wave applies one combined guaranteed Lightning stack.
- Each wave performs one shared harvesting event.
- Each wave performs one applicable interruption event.

The isolated enemy can therefore receive all seven explosions generated by the activation.

---

## 17. Returning Arcs

Arcs may return to the primary target or another previously targeted enemy.

Returning arcs follow ordinary targeting requirements.

They can:

- Apply guaranteed Lightning.
- Harvest Charge.
- Trigger eligible combinations.
- Interrupt animations.
- Deal secondary explosion DMG.

Previously targeted enemies are not immune to subsequent journeys.

---

## 18. Location-Based Detonation

If no eligible target exists within range and the arc cannot return to another eligible enemy:

- The arc detonates at its current location.
- Its scheduled explosion still occurs.
- Nearby enemies can receive AoE Lightning DMG.
- No guaranteed Lightning stack is applied.
- No target-specific Charge is harvested.
- No direct animation interruption occurs.

The resulting explosion remains part of its original activation and chain.

---

## 19. Target Death During Travel

If an arc's selected enemy dies before arrival:

- The intended destination is retained.
- The explosion occurs at the enemy's last relevant position.
- Scheduled arrival timing remains unchanged.
- Nearby surviving enemies can receive explosion DMG.

However:

- No Lightning stack is applied to the deceased enemy.
- No Charge is harvested from the deceased enemy.
- No direct interruption occurs.
- The arc does not automatically retarget during that journey.

Its subsequent journey, if available, begins from the resulting explosion location.

---

## 20. Secondary Explosion Radius

All secondary Lightning explosions use the same provisional radius.

**Secondary Explosion Radius = Ordinary Combustion Radius × 0.5**

The radius:

- Does not scale with originating Charge.
- Does not scale with harvested Charge.
- Does not increase when multiple arcs target the same enemy.
- Remains identical between first-wave and second-wave explosions.

Every arc generates its own spatial explosion area.

---

## 21. Secondary Explosion DMG Falloff

Secondary Lightning explosions possess no distance-based DMG falloff.

- Directly targeted enemies receive the full applicable explosion DMG before mitigation.
- Other enemies within the explosion radius receive the same full applicable explosion DMG before mitigation.
- Distance from the explosion center does not reduce offensive DMG.
- Individual receiving enemies calculate their own mitigation.

---

## 22. Originating Lightning Charge

Each arc references the full eligible completed Lightning Charge used to activate its Arc Combustion.

Originating Charge is fixed upon activation.

It preserves:

- Stored offensive Charge.
- Previously calculated critical properties.
- Physical and Magical Damage Category distribution.
- Original contributor attribution.

Originating Charge is not divided among the three arcs or six explosions.

### Example

An Arc Combustion activates using 600 completed Charge.

|Arc|Originating Charge|
|---|--:|
|A|600|
|B|600|
|C|600|

Each arc references its full 600 originating Charge during both journeys.

The original completed Lightning set is consumed only once.

Repeated use of originating Charge represents an intentional combination payoff.

---

## 23. Stored Offensive Charge

Stored Charge represents pre-mitigation offensive potential.

Applicable offensive properties and previously calculated critical multipliers are included.

Stored Charge excludes:

- Target DEF.
- Target DMG Resistance.
- Target DMG Vulnerability.
- Stability Barrier absorption.
- Remaining target HP limitations.

The original enemy's defensive properties do not reduce the Charge subsequently used against surrounding enemies.

Each receiving enemy calculates mitigation using its own current properties.

See [[Status Damage]].

---

## 24. Secondary Explosion Formula

**Secondary Explosion DMG = Applicable Explosion Charge × Charge-to-DMG Coefficient**

Applicable Explosion Charge consists of:

- The arc's originating Charge.
- Its allocated share of locally harvested Charge.

Therefore:

**Applicable Explosion Charge = Originating Charge + Allocated Harvested Charge**

The Charge-to-DMG coefficient remains undecided.

The same coefficient initially applies to originating and harvested Charge.

Wave number does not inherently increase or reduce explosion DMG.

---

## 25. Guaranteed Lightning Applications

Every eligible direct arc arrival event applies one guaranteed Lightning stack.

For an individual arc:

**Guaranteed Stack Charge = Originating Arc Charge ÷ 6**

Example:

An arc possesses 600 originating Charge.

Its guaranteed Lightning stack contains 100 Charge.

Application rules:

- No ordinary Status Chance roll occurs.
- Status Chance Resistance does not prevent the application.
- Application Immunity remains applicable.
- Applicable personal World Stabilization restrictions remain governed by their individual rules.
- Original contributor attribution remains preserved.
- Original Damage Category distribution remains preserved.
- No independent critical roll occurs.

The guaranteed application originates from the direct electrical arc arrival, not its explosion DMG.

---

## 26. Simultaneous Guaranteed Applications

Multiple arcs belonging to the same chain and directly arriving at the same enemy simultaneously generate one combined guaranteed Lightning stack.

**Combined Originating Charge = Sum of Originating Charge of Eligible Arriving Arcs**

**Guaranteed Stack Charge = Combined Originating Charge ÷ 6**

Example:

|Arc|Originating Charge|
|---|--:|
|A|600|
|B|600|
|C|600|
|Combined|1,800|

The combined guaranteed stack contains 300 Charge.

Only one stack application occurs.

The number of simultaneous explosions does not multiply the number of guaranteed applications.

Independent chains retain separate applications.

---

## 27. Strongest-Value Lightning Retention

Guaranteed Lightning applications follow ordinary [[Lightning]] stacking and retention rules.

The outdated FIFO replacement rule no longer applies to ordinary replacement.

Applicable stacks compete according to:

- Established intrinsic strength.
- Stored offensive Charge.
- Original application timing as the final applicable tie-breaker.

Stronger or equal incoming records replace the appropriate weakest eligible record.

Weaker incoming records are rejected while preserving applicable duration refresh rules.

Completed Lightning sets follow their own strongest completed Charge retention mechanics.

Guaranteed applications do not bypass these retention requirements.

See [[Status Stacking]].

---

## 28. Rejected Lightning Applications

If a guaranteed application is rejected because its Charge is weaker than the retained eligible records:

- The rejected Charge is not added to stored Lightning.
- The rejected Charge cannot be harvested.
- The application can refresh the applicable duration.
- Applicable status application participation credit remains available.
- Existing retained Charge and attribution remain unchanged.

The direct arc can still:

- Harvest existing eligible Charge.
- Perform its independent animation interruption.
- Deal its secondary explosion DMG.

A blocked application due to Application Immunity follows the established immunity rules rather than successful-but-rejected replacement behavior.

---

## 29. Ordinary Lightning Milestones

Guaranteed arc applications can trigger ordinary Lightning milestone effects.

### Third Stack

Can trigger ordinary Lightning stun.

### Fourth Stack

Can trigger fourth-stack Static Charge animation interruption.

### Fifth Stack

Can trigger fifth-stack Static Charge animation interruption.

### Sixth Stack

Performs ordinary combination eligibility evaluation.

If no eligible combination takes priority:

- Ordinary Lightning Discharge can activate.
- Applicable Discharge stun can occur.
- Applicable Discharge buffs can be granted.
- Completed Charge becomes eligible for subsequent harvesting.

A Discharge completed by an arc-generated guaranteed application does not perform an additional Discharge critical roll.

Ordinary milestone effects resolve before applicable Charge harvesting.

Subsequent Charge consumption does not retroactively invalidate completed milestone effects.

---

## 30. Charge Harvesting

Direct arc arrivals can harvest eligible accumulated Lightning Charge from their target.

Resolution principles:

1. Apply the guaranteed Lightning stack where permitted.
2. Resolve ordinary stack progression.
3. Evaluate eligible combinations.
4. Resolve applicable combination effects or ordinary Lightning milestones.
5. Determine remaining eligible accumulated Charge.
6. Consume that Charge.
7. Convert harvested Charge into additional local explosion DMG.

Only retained Charge that remains available after preceding status resolution can be harvested.

---

## 31. Completed and Accumulating Set Harvesting

An enemy may simultaneously possess:

- An existing completed Lightning set.
- An independently accumulating ordinary Lightning set.

Arc Combustion can harvest both sets.

Eligible harvested Charge includes:

- Retained ordinary Lightning stacks.
- Their stored Charge.
- Successfully retained guaranteed Lightning applications.
- Eligible completed Discharge Charge.

Both completed and accumulating sets are consumed where eligible.

Previously granted player-side Discharge buffs remain unaffected.

A rejected incoming completed set contributes no additional harvested Charge beyond whatever Charge remains legitimately retained.

---

## 32. Charge Consumption Priority

Eligible status combinations receive priority over ordinary arc harvesting.

If a guaranteed Lightning application triggers another combination:

- The new combination consumes or preserves its constituent properties according to its individual rules.
- Charge consumed by that combination cannot additionally be harvested.
- Remaining independently available Charge can still be harvested.
- The originating arc retains its full originating Charge.
- The originating arc continues its remaining journey.

Charge incorporated into another active combination is not automatically considered freely available Lightning Charge.

Any specialized harvesting interaction with retained combination properties must be explicitly established.

---

## 33. Locally Harvested Charge

Harvested Charge strengthens only the explosion associated with the enemy from which it was consumed.

It is not carried into the arc's next journey.

### Example

An arc carries 600 originating Charge.

First destination:

- Originating Charge: 600.
- Harvested Charge: 300.
- Applicable explosion Charge: 900.

Second destination:

- Originating Charge: 600.
- Harvested Charge: 200.
- Applicable explosion Charge: 800.

The first destination's harvested Charge does not permanently increase the arc's originating Charge.

---

## 34. Shared Harvesting Events

Simultaneous direct arrivals belonging to the same chain and target perform one shared harvesting event.

They share:

- One guaranteed Lightning application.
- One ordinary milestone progression check.
- One combination eligibility check.
- One Charge harvesting event.
- One direct animation interruption event.

Harvested Charge cannot be duplicated between arriving arcs.

Each arc retains its own explosion area and applicable originating Charge.

---

## 35. Proportional Harvested Charge Distribution

Harvested Charge is distributed proportionally according to the originating Charge of eligible simultaneous arriving arcs.

**Allocated Harvested Charge = Total Harvested Charge × Individual Arc Originating Charge ÷ Combined Originating Charge**

Example:

|Arc|Originating Charge|Relative Share|
|---|--:|--:|
|A|600|40%|
|B|900|60%|
|Total|1,500|100%|

If the shared arrival harvests 500 Charge:

|Arc|Harvested Allocation|Applicable Explosion Charge|
|---|--:|--:|
|A|200|800|
|B|300|1,200|
|Total|500|2,000|

Original contributor attribution and Damage Category proportions remain preserved.

Distribution does not permanently transfer harvested Charge ownership to the originating arc.

---

## 36. Zero Originating Charge

If all eligible arriving arcs possess zero originating Charge, harvested Charge is distributed equally among them.

If at least one arriving arc possesses positive originating Charge:

- Ordinary proportional distribution applies.
- Zero-originating-Charge arcs receive no proportional allocation.

The zero-Charge fallback prevents division by zero.

Handling invalid or otherwise corrupted Charge values remains an implementation concern.

---

## 37. Combined Arrival Example

Three arcs simultaneously target the same enemy.

Each arc possesses 600 originating Charge.

The enemy already possesses 300 eligible stored Charge.

Combined originating Charge:

**600 + 600 + 600 = 1,800**

Guaranteed stack Charge:

**1,800 ÷ 6 = 300**

Assuming the new stack is retained and no combination consumes the Charge:

**Harvested Charge = 300 + 300 = 600**

Each arc receives 200 harvested Charge.

|Arc|Originating Charge|Harvested Charge|Explosion Charge|
|---|--:|--:|--:|
|A|600|200|800|
|B|600|200|800|
|C|600|200|800|
|Total|1,800|600|2,400|

Every arc retains its original 600 originating Charge afterward.

---

## 38. Direct Targeting and AoE DMG

Direct electrical arc interactions and explosion DMG are separate mechanics.

### Directly Targeted Enemies

Can receive:

- Guaranteed Lightning applications.
- Ordinary Lightning milestone effects.
- Eligible combination activation.
- Charge harvesting.
- Direct animation interruptions.
- Secondary explosion DMG.

### Other Enemies Within Explosion Radius

Receive secondary explosion DMG only.

They do not automatically receive:

- Lightning stacks.
- Charge harvesting.
- Direct animation interruptions.
- Ordinary Lightning milestone effects.

Overlapping AoE explosions do not independently count as additional direct targeting events.

---

## 39. Damage Categories

Arc Combustion preserves the original Damage Categories of its contributing offensive records.

### Primary Explosion

- Damage Type: Fire.
- Damage Categories: Physical and Magical.
- References original Heat contributions.

### Secondary Explosions

- Damage Type: Lightning.
- Damage Categories: Physical and Magical.
- References original Charge contributions.

Physical Charge becomes Physical Lightning DMG.

Magical Charge becomes Magical Lightning DMG.

No new Damage Category roll occurs during conversion.

A combined guaranteed stack may represent multiple Damage Categories and contributors through its inherited contribution records.

---

## 40. Simultaneous DMG Aggregation

Simultaneous secondary explosions belonging to the same chain aggregate their applicable DMG separately for each receiving enemy and Damage Category.

Aggregation includes:

- Direct explosion DMG.
- Overlapping AoE explosion DMG.
- Originating Charge conversion.
- Allocated harvested Charge conversion.

Physical Lightning DMG is aggregated before corresponding Physical DEF is applied.

Magical Lightning DMG is aggregated independently before corresponding Magical DEF is applied.

This framework remains provisional until general DMG and DEF calculations are evaluated during playtesting.

Independent chains resolve their mitigation separately.

The primary Fire explosion remains its own applicable damage event.

---

## 41. Aggregation and Status Separation

DMG aggregation does not merge or multiply status interactions.

Every arc retains:

- Its own spatial explosion.
- Its own offensive contribution records.
- Its own originating Charge.
- Its own allocated harvested Charge.

However, simultaneous same-chain secondary DMG against the same enemy is aggregated for mitigation.

Aggregation does not generate additional:

- Lightning stacks.
- Harvesting events.
- Interruption events.
- Milestone effects.
- Combination eligibility checks.

The number of status interactions is determined by direct arrival grouping, not the number of overlapping damage components.

---

## 42. Aggregated DEF Example

Three simultaneous same-chain explosions each deal 800 Physical Lightning DMG to the same enemy.

**Combined Physical Lightning DMG = 2,400**

Against 100 Physical DEF, the provisional flat mitigation framework produces:

**2,400 − 100 = 2,300 DMG**

DEF is not applied separately three times.

Other applicable damage modifiers are excluded from this illustrative example.

The final DEF formula remains subject to future testing.

---

## 43. Primary Explosion Critical Strikes

The primary Fire explosion follows ordinary Combustion critical strike mechanics.

Its applicable shared critical result determines:

- Primary explosion DMG.
- Generated Combustion Burn.
- Generated propagated Heat.

Existing stored critical multipliers are preserved according to ordinary Fire rules.

The primary Fire critical result does not independently multiply Lightning Charge.

---

## 44. Originating Charge Critical Properties

Electrical arcs inherit the critical-inclusive completed Charge used to activate their Arc Combustion.

- Previously calculated critical properties remain included.
- Secondary explosions do not perform additional critical rolls.
- Existing critical multipliers are not reapplied during conversion.
- Arc-generated guaranteed stacks inherit their corresponding fraction of stored Charge.

An arc's offensive value can therefore already contain critical DMG without independently being eligible to critically strike.

---

## 45. Discharge Critical Eligibility

The eligibility of the application completing the sixth Lightning stack determines whether an additional ordinary Discharge critical roll is permitted.

### Eligible Completing Application

If the sixth stack's application is eligible to critically strike:

- Ordinary Discharge critical mechanics apply.
- The resulting completed Charge includes applicable critical properties.
- Subsequent arcs reference the resulting stored Charge.

The sixth application does not need to successfully critically strike itself to permit the ordinary Discharge critical roll.

Its eligibility is the determining factor.

### Ineligible Completing Application

If the sixth stack's application is ineligible to critically strike:

- No additional Discharge critical roll occurs.
- Existing stored Charge values remain included.
- The completed set preserves previously calculated critical properties.

---

## 46. Mixed-Origin Lightning Sets

The origins of the previous five retained Lightning stacks do not independently determine Discharge critical eligibility.

Example A:

- Five ordinary player-generated Lightning stacks.
- Sixth stack generated by an electrical arc.

Result:

- No additional Discharge critical roll.
- Completed Charge retains all applicable stored offensive values.

Example B:

- Five arc-generated Lightning stacks.
- Sixth stack generated by an eligible ordinary player application.

Result:

- Ordinary Discharge critical mechanics apply.
- The presence of previously arc-generated stacks does not prohibit the critical roll.

This rule establishes critical eligibility based on the completing application rather than a blanket restriction on mixed-origin sets.

---

## 47. Harvested Charge Critical Properties

Locally harvested Charge preserves its existing offensive and critical properties.

It does not:

- Perform a new critical roll.
- Inherit an additional multiplier from originating arc Charge.
- Retroactively modify the originating arc's stored critical properties.

The resulting explosion converts originating and harvested Charge into Lightning DMG without an additional critical calculation.

---

## 48. Recursive Critical Scaling

Arc-generated guaranteed Lightning stacks are not independently eligible to critically strike.

Consequently, a Discharge completed by such an application cannot perform an additional Discharge critical roll.

This prevents autonomous recursive Arc Combustion chains from repeatedly generating new critical multipliers simply through their guaranteed applications.

Previously critical Charge can still:

- Be inherited by new guaranteed stacks.
- Be retained within newly completed sets.
- Strengthen subsequent explosions.
- Participate in further combinations.

Eligible external applications may permit new ordinary Discharge critical calculations.

Recursive offensive growth remains a balancing concern even without repeated autonomous critical rolls.

---

## 49. Chain Identifiers

Every independently triggered Arc Combustion establishes a unique chain identifier.

All causally originating descendant activations inherit that identifier.

Each activation additionally retains its own:

- Activation identifier.
- Activation timestamp.
- Primary target.
- Originating Heat.
- Originating Charge.
- Three arcs.
- Wave schedule.
- Interruption progression records.

Chain membership does not erase individual activation identity or contributor attribution.

---

## 50. Recursive Wave Synchronization

Descendant Arc Combustions establish their wave schedules relative to their own activation time.

Example:

|Time|Original Activation A|Descendant Activation B|
|---|---|---|
|0 seconds|Primary Fire explosion|—|
|1 second|First-wave explosions|Triggered; primary Fire explosion|
|2 seconds|Second-wave explosions|First-wave explosions|
|3 seconds|Finished|Second-wave explosions|

At second two, arcs from both activations can arrive simultaneously.

If they directly target the same enemy:

- Their originating Charge is combined for the guaranteed application.
- One harvesting event occurs.
- One applicable interruption event occurs.
- Every arc retains its spatial explosion.
- Applicable same-chain DMG is aggregated for mitigation.

---

## 51. Independent Chains

Separately triggered Arc Combustions retain independent chain identifiers.

This remains applicable even when they:

- Belong to the same player.
- Belong to the same party.
- Target the same enemy.
- Possess identical activation timestamps.
- Arrive during the same simulation tick.

Independent chains do not automatically merge.

They retain independent:

- Guaranteed applications.
- Harvesting events.
- Combination eligibility checks.
- Interruption events.
- Targeting histories.
- Damage aggregation groups.

Independent chains can apply separate Lightning stacks to the same enemy.

Consequently, their applications may accumulate whenever ordinary status retention and intervening consumption permit it.

---

## 52. Independent Chain Resolution Priority

If independent chains arrive at precisely the same simulation time, they resolve sequentially.

Priority:

1. Earliest original chain activation timestamp.
2. Predetermined internal chain identifier when timestamps are identical.

Higher stored Charge does not independently grant resolution priority.

Each later chain references the updated enemy state resulting from previous chain resolution.

No additional synchronization window exists.

Independent arcs do not delay their arrivals to wait for other chains.

---

## 53. Independent Chain Harvesting

Independent chains cannot harvest the same Charge twice.

Example:

Chain A and Chain B arrive simultaneously at the same enemy.

Chain A resolves first:

- Applies its guaranteed Lightning stack.
- Resolves eligible combinations and milestones.
- Harvests remaining eligible Charge.

Chain B then resolves:

- Applies its own guaranteed Lightning stack where eligible.
- References the updated status pool.
- Harvests only Charge that remains or becomes available during its own resolution.

Charge consumed by Chain A is no longer available to Chain B.

---

## 54. Recursive Arc Combustion Activation

A guaranteed electrical arc application can trigger another Arc Combustion.

The newly activated combination:

- Performs its own primary Fire explosion.
- Calculates its own originating Heat.
- Establishes its own completed Lightning Charge.
- Generates three new arcs.
- Grants each new arc two journeys.
- Inherits the triggering chain's identifier.
- Establishes its own wave schedule.

The originating arcs continue their remaining journeys.

The newly triggered primary Fire explosion resolves immediately upon combination activation.

---

## 55. Recursive Activation Between Independent Chains

If several independent chains interact with the same enemy, a newly triggered Arc Combustion inherits the identifier of the chain whose interaction actually caused its activation.

Example:

- Enemy C possesses five ordinary Lightning stacks and six Fire stacks.
- Independent Chain A resolves first.
- Chain A's guaranteed application completes Lightning.
- Arc Combustion activates.
- The new activation inherits Chain A.
- Chain B resolves afterward against the updated enemy state.

Chain B does not become part of Chain A.

Shared party ownership and shared status contributions do not merge chain identifiers.

---

## 56. Other Status Combination Interactions

Guaranteed Lightning applications can trigger other eligible combinations.

Examples include:

- [[Shattering Voltage]]
- [[Synaptic Overload]]
- [[Conductive Wounds]]
- [[Disruption]]
- [[Short Circuit]]

Individual combinations determine their own:

- Eligibility.
- Constituent consumption.
- Preserved properties.
- Damage effects.
- Timing.
- Control effects.
- World Stabilization interactions.

Charge consumed by another combination cannot additionally be harvested.

The originating arc retains its own explosion and continues any remaining journey.

---

## 57. Chain Inheritance Through Other Combinations

Chain membership can persist through intervening non-Arc Combustion combinations.

If:

1. An electrical arc triggers another status combination.
2. That combination causally triggers a subsequent Arc Combustion.
3. The causal connection to the original chain remains established.

Then the subsequent Arc Combustion inherits the original chain identifier.

An unrelated player attack does not automatically inherit an existing chain merely because it interacts with previously affected enemies.

Such an independently triggered Arc Combustion establishes a new chain.

Detailed causal tracking must remain consistent with individual combination mechanics.

---

## 58. Recursion Restrictions

For initial testing, Arc Combustion possesses:

- No maximum recursion depth.
- No maximum number of descendant activations.
- No combination-specific cooldown.
- No recursion-specific enemy immunity.
- No additional DMG reduction per generation.
- No recursion-specific Charge reduction.

Every activation must still satisfy its actual combination requirements.

Natural resource consumption, status retention, enemy availability and positioning limit recursive continuation.

Potential performance or balance restrictions remain open for testing.

---

## 59. Direct Animation Interruption

Directly targeted enemies can receive a Static Charge-like animation interruption.

The interruption:

- Temporarily pauses the applicable animation.
- Does not automatically cancel the underlying action.
- Allows the animation to resume from its interrupted position.
- Preserves established attack damage windows.
- Does not restart the action.

This follows ordinary Lightning Static Charge behavior.

---

## 60. Interruption Strength

Interruption strength depends on previous direct arrival events against the enemy from the same individual activation.

|Direct Arrival Event|Interruption Duration|
|---|---|
|First|Fifth-stack Static Charge duration|
|Second|Fourth-stack Static Charge duration|
|Further|Fourth-stack Static Charge duration|

The interruption durations reference ordinary Lightning mechanics.

Wave number does not independently determine strength.

An enemy receiving its first direct arc arrival during the second wave still receives the stronger fifth-stack interruption.

---

## 61. Activation-Specific Interruption Progression

Interruption progression is tracked separately for each Arc Combustion activation.

Unlike targeting history, it is not shared across the entire chain.

Consequently:

- A descendant activation can provide a new first-arrival interruption.
- An enemy previously interrupted by the original activation can receive the stronger interruption again from a descendant.
- Chain-wide targeting history remains preserved independently.

Registering an enemy as a primary explosion target does not advance its interruption progression.

Selecting an enemy as an arc destination does not independently advance interruption progression.

Progression advances upon the applicable direct arrival event.

---

## 62. Simultaneous Interruption Events

Simultaneous direct arrivals belonging to the same chain and targeting the same enemy produce one shared direct interruption event.

- Interruption durations do not add together.
- The number of arriving arcs does not multiply interruption duration.
- Applicable originating Charge values are combined.
- Locally harvested Charge is included once.
- One applicable interruption protection calculation occurs.

Each participating activation advances its corresponding interruption progression once for that shared arrival event.

Multiple arcs from the same activation do not advance that activation's progression several times during one simultaneous event.

---

## 63. Overlapping Interruption Strengths

Different descendant activations can possess different interruption progression states against the same enemy.

If simultaneous eligible arrivals offer different interruption durations:

- Only the strongest applicable interruption resolves.
- Durations are not added.
- Weaker simultaneous interruptions do not generate additional control effects.
- Duplicate interruption protection costs are avoided.

This also applies when an ordinary fourth-stack or fifth-stack Static Charge milestone occurs alongside the direct arc interruption.

---

## 64. Blocked Interruption Progression

A valid direct arrival advances interruption progression even when its interruption is prevented.

Examples:

- Stability Barrier protection.
- Interruption Immunity.
- Complete applicable resistance.
- Existing stun.

A prevented first-arrival interruption does not reserve the stronger interruption for the next arrival.

The next direct arrival from the same activation uses the applicable repeated-arrival progression.

---

## 65. Interruption Independence

Direct arc interruption is independent of successful Lightning stack retention.

It can still occur when:

- The guaranteed Lightning application is weaker and rejected.
- The guaranteed Lightning application is blocked by Application Immunity.
- No Charge is available for harvesting.
- Another combination consumes all available Charge.

Applicable interruption immunity, resistance and Stability Barrier protection remain relevant.

The arc does not require actual HP DMG to produce its direct interruption.

---

## 66. Interruption Charge Basis

The applicable interruption protection cost references:

**Interruption Charge Basis = Combined Originating Charge + Locally Harvested Charge**

Locally harvested Charge is counted only once.

If no Charge remains available for harvesting:

**Interruption Charge Basis = Combined Originating Charge**

Another combination consuming all available local Charge does not remove the originating arc's inherent interruption effect.

Exact protection coefficients reference ordinary Lightning mechanics and the [[Stability Barrier System]].

---

## 67. Existing Stun Interaction

If the enemy is already stunned when a direct arc interruption would resolve:

- The animation interruption is wasted.
- It does not extend the existing stun.
- It does not create an additional queued interruption.
- No additional Barrier capacity is consumed to prevent that ineffective interruption.
- Applicable arrival progression still advances.

If the guaranteed Lightning application triggers an ordinary stun before the direct interruption resolves, the same rule applies.

Ordinary Lightning stun effects retain their individually established behavior.

---

## 68. Stability Barrier — Damage Protection

Arc Combustion follows ordinary damage protection rules.

- Primary Fire explosion follows ordinary Combustion Barrier interactions.
- Secondary Lightning explosions interact with Stability Barriers normally.
- Applicable simultaneous secondary DMG follows the established aggregation framework.
- Arc Combustion does not inherently bypass Stability Barriers.
- No additional Barrier DMG multiplier is granted.

The final damage absorption and overflow formula remains subject to general Barrier system development.

---

## 69. Stability Barrier — Charge Harvesting

Stability Barriers do not prevent Charge harvesting.

This remains applicable even when:

- The Barrier absorbs all explosion DMG.
- No actual HP DMG is dealt.
- The Barrier prevents the applicable animation interruption.

Charge harvesting is a status interaction rather than an effect requiring successful HP damage.

The Barrier does not automatically preserve Charge that would otherwise be consumed.

---

## 70. Stability Barrier — Interruption Protection

Stability Barriers can protect directly targeted enemies against applicable animation interruptions.

Protection follows ordinary Lightning interruption rules.

- Combined originating Charge and harvested Charge determine the applicable protection basis.
- Harvested Charge is counted only once.
- Simultaneous same-chain direct arrivals perform one applicable protection calculation.
- Ordinary Static Charge overlap uses the strongest applicable interruption.
- No duplicate protection costs occur for the same shared interruption.

If immunity, resistance or an existing stun already prevents the interruption, no additional Barrier capacity is consumed.

---

## 71. Stability Barrier Resolution Order

For initial implementation, interruption protection resolves before secondary explosion DMG is applied.

The general sequence is:

1. Resolve guaranteed Lightning application.
2. Resolve eligible combinations and ordinary milestones.
3. Harvest remaining eligible Charge.
4. Determine applicable direct interruption strength.
5. Evaluate immunity, resistance and existing stun.
6. Resolve applicable interruption protection.
7. Resolve aggregated secondary explosion DMG against remaining Barrier capacity.

This ordering remains provisional until the general Barrier system is reviewed.

Immediate effects belonging to newly triggered combinations retain their individually established resolution rules.

---

## 72. Fire DMG Resistance

Fire DMG Resistance mitigates:

- Primary Fire explosion DMG.
- Resulting Burn DMG.
- Other applicable ordinary Fire damage components.

Fire DMG Resistance does not directly mitigate secondary Lightning explosions.

Completely Fire-resistant enemies can still serve as strategically useful primary explosion centers.

Their resistance does not reduce offensive Fire properties used against surrounding enemies.

---

## 73. Lightning DMG Resistance

Lightning DMG Resistance mitigates applicable:

- Secondary Lightning explosion DMG.
- Ordinary Lightning control effects.
- Direct arc interruption duration.

Lightning DMG Resistance does not directly mitigate the primary Fire explosion.

Resistance affects the receiving enemy's actual effects, not the originating stored offensive Charge.

Guaranteed Lightning applications bypass Status Chance Resistance but do not bypass other applicable immunity or effect protection mechanics.

---

## 74. Complete Lightning DMG Resistance

Enemies possessing complete Lightning DMG Resistance can still:

- Accumulate Lightning Charge.
- Receive guaranteed Lightning applications.
- Complete eligible Lightning sets.
- Activate eligible combinations.
- Have their Charge harvested.
- Serve as secondary explosion centers.

They receive no applicable Lightning DMG while fully resistant.

Applicable control effects can also be reduced to zero.

Their accumulated Charge can nevertheless strengthen explosions against surrounding enemies.

The receiving enemies calculate their own mitigation.

An entity can therefore remain electrically charged without practically suffering the corresponding resistant Lightning effects.

---

## 75. Application Immunity

Lightning Application Immunity prevents new Lightning applications.

It does not automatically prevent:

- Electrical arc targeting.
- Secondary explosion DMG.
- Harvesting existing Charge.
- Independent direct interruption effects.

Enemies with Application Immunity remain eligible arc targets unless explicitly established otherwise.

Targeting priority references any ordinary Lightning stacks that legitimately remain.

If an enemy gains Application Immunity after accumulating Charge:

- Its existing Charge remains eligible for harvesting.
- The new guaranteed application is blocked.
- Existing Charge is not automatically removed by Application Immunity.

---

## 76. Interruption Immunity

Interruption Immunity prevents the applicable animation interruption.

It does not automatically prevent:

- Lightning applications.
- Secondary explosion DMG.
- Charge harvesting.
- Combination activation.

If an interruption is already prevented by immunity, Stability Barrier capacity is not consumed to prevent it again.

Individual enemies can possess explicitly established additional restrictions.

---

## 77. Invulnerability

Invulnerable enemies remain eligible arc targets unless explicitly established otherwise.

They can:

- Receive applicable Lightning applications.
- Retain accumulated Charge.
- Have eligible Charge harvested.
- Trigger eligible status combinations.
- Serve as explosion centers.

Invulnerability prevents actual damage according to its established properties.

It does not automatically protect stored Charge from consumption.

Surrounding enemies continue to calculate their own applicable damage and mitigation.

Control effects follow the invulnerability mechanic's individually established protection rules.

---

## 78. Primary Target Status Consumption

The initial Arc Combustion consumes its eligible completed constituent sets.

### Fire Consumption

- Six ordinary Fire stacks.
- Their stored Heat.
- Eligible remembered propagated Heat.

Existing Burn is handled through ordinary Combustion's retention and refresh rules.

### Lightning Consumption

- The eligible completed Lightning set.
- Its remembered completed Charge.

An independently accumulating ordinary Lightning set is not automatically consumed by the initial combination activation.

Such remaining Charge may subsequently be affected by returning arcs or other ordinary mechanics.

---

## 79. Lightning Discharge Buff Preservation

Arc Combustion does not directly grant or refresh ordinary Discharge buffs through its initial combination activation.

Previously granted player-side Discharge buffs:

- Remain active.
- Retain their existing strength.
- Retain their remaining duration.
- Are not canceled when their originating completed Charge is consumed.
- Are not automatically refreshed through harvesting.

Ordinary personal buff replacement and expiration remain governed by [[Lightning]].

---

## 80. Arc-Triggered Ordinary Discharge Buffs

A guaranteed electrical arc application can trigger ordinary Lightning Discharge if no eligible combination takes priority.

Such an ordinary Discharge can grant its normal:

- Discharge stun.
- Attack Speed buff.
- Movement Speed buff.
- Other established ordinary Discharge effects.

The completing application remains ineligible for an additional Discharge critical roll.

Subsequent harvesting of completed Charge does not remove the already granted player-side buffs.

---

## 81. Secondary Fire Status Restrictions

Secondary Lightning explosions do not inherently:

- Consume Fire stacks.
- Consume stored Heat.
- Consume remembered propagated Heat.
- Remove existing Burn.
- Apply new Burn.
- Propagate Heat.
- Activate ordinary Combustion through explosion DMG alone.

A guaranteed Lightning application may nevertheless trigger another eligible Arc Combustion.

That new activation's primary Fire explosion follows its own ordinary Combustion mechanics.

---

## 82. Cleansing Before Activation

Cleansing can prevent Arc Combustion by removing required Fire or Lightning properties before combination activation.

Applicable cleansing behavior follows:

- [[Fire]]
- [[Lightning]]
- [[Status Cleansing]]

Arc Combustion does not override established ordinary or completed-set cleansing rules.

---

## 83. Cleansing During Arc Travel

Cleansing a selected target while an electrical arc is traveling:

- Does not automatically retarget the arc.
- Does not cancel the approaching arc.
- Can reduce or remove available local Charge.
- Can prevent a potential recursive combination.
- Does not reduce the fixed originating Charge.

Charge harvesting references the target's remaining eligible status properties upon arrival.

---

## 84. Cleansing Active Arc Combustion

After activation, Arc Combustion's scheduled arcs exist independently of the original enemy's consumed status sets.

Cleansing the original target does not:

- Cancel active arcs.
- Cancel scheduled waves.
- Remove stored originating Charge.
- Remove the chain identifier.
- Reset targeting history.

No dedicated cleansing mechanic for active electrical arc objects has been established.

---

## 85. Multiplayer and Status Pool Ownership

Arc Combustion follows the ordinary shared status pool system.

- Party members contribute to shared eligible pools.
- Solo players maintain independent pools.
- Independent parties maintain separate pools.

The responsible pool determines:

- Eligible Fire properties.
- Eligible Lightning properties.
- Targeting stack priority.
- Guaranteed application ownership.
- Charge harvesting eligibility.
- Combination eligibility.

Other parties' ordinary stacks and completed Charge cannot be harvested by the responsible chain.

Other parties' player-side Discharge buffs remain unaffected.

---

## 86. Solo and Cooperative Activation

Arc Combustion is available to solo players and parties.

Distinct contributing players are not mandatory.

Party cooperation can improve:

- Fire Heat preparation.
- Completed Lightning preparation.
- Distribution of ordinary Lightning stacks.
- Recursive combination preparation.
- Enemy positioning.
- Sustained offensive pressure.

Companions contribute through their owner's applicable status pool.

Original internal companion source information remains available where required.

See [[Status Ownership]] and [[Party]].

---

## 87. Party Departure

If a contributor leaves the originating party while Arc Combustion remains active:

- Existing arcs retain their original party ownership.
- Existing arcs retain originating Charge.
- Contributor attribution remains preserved.
- Chain identifiers remain unchanged.
- Scheduled waves remain unchanged.

Future player applications follow the player's new applicable status ownership context.

Existing arcs do not follow the departing player into another party or independent pool.

---

## 88. Party Merging

If parties merge while active Arc Combustion chains exist:

- Their previously independent chains remain independent.
- Original chain identifiers remain preserved.
- Original originating Charge remains preserved.
- Original contributor attribution remains preserved.

Subsequent autonomous interactions reference the applicable newly merged status pool.

The ordinary status pool merge rules determine which stored properties remain available.

Party merging does not artificially merge chain identifiers or duplicate Charge.

---

## 89. Party Disbanding

Active Arc Combustion chains persist when their originating party disbands.

Existing arcs may continue autonomously to:

- Travel.
- Resolve scheduled explosions.
- Apply guaranteed Lightning.
- Harvest Charge.
- Trigger eligible combinations.
- Generate recursive Arc Combustions.

Original ownership and contributor attribution remain preserved.

Former party members cannot manually contribute new ordinary applications to the disbanded party's autonomous pool.

This follows established autonomous spreading and ownership principles.

---

## 90. Contributor Death and Absence

The death of an originating contributor does not automatically cancel active Arc Combustion chains.

- Originating Charge remains unchanged.
- Scheduled waves remain active.
- Applicable critical properties remain preserved.
- Damage Category distributions remain preserved.
- Contributor attribution remains preserved.
- Recursive activation remains possible.

Ordinary contributor disconnection or map departure follows the established persistence and entity lifecycle rules.

Personal Discharge buffs follow their own death-related removal behavior.

---

## 91. Primary Fire Damage Attribution

The primary Fire explosion follows ordinary Fire attribution rules.

- Stored Heat contributors retain proportional credit.
- Remembered propagated Heat preserves its original attribution.
- Resulting Burn retains applicable attribution.
- Resulting Heat propagation retains applicable attribution.

The player triggering Arc Combustion does not automatically receive all Fire DMG credit.

---

## 92. Originating Charge Attribution

Originating arc Charge preserves the proportional contributions of the completed Lightning set used to create the activation.

These records remain preserved across:

- All three arcs.
- Both journeys.
- Secondary explosion calculations.
- Arc-generated guaranteed applications.
- Recursive Charge generation where applicable.

Repeated use of originating Charge does not erase its original contribution records.

---

## 93. Guaranteed Stack Attribution

Guaranteed Lightning stacks inherit proportional contributor attribution from their applicable originating Charge.

For simultaneous same-chain arrivals:

- Originating Charge records are combined.
- The guaranteed stack's total Charge is calculated.
- Original contributor and Damage Category proportions remain preserved.

The resulting stack does not automatically belong exclusively to the player who triggered the original combination.

---

## 94. Harvested Charge Attribution

Locally harvested Charge preserves its original contributor attribution.

Its contribution is not reassigned to the originating arc's contributors.

When harvested Charge is distributed between simultaneous arcs:

- Its applicable Damage Category proportions remain preserved.
- Its original contributor proportions remain preserved.
- Allocation determines which explosion receives the corresponding offensive value.

The actual DMG generated by harvested Charge remains attributable to its original contributors.

---

## 95. Attribution Example

An arc possesses 600 originating Charge.

|Contributor|Originating Charge|
|---|--:|
|Player A|400|
|Player B|200|

The arc harvests an additional 300 Charge.

|Contributor|Harvested Charge|
|---|--:|
|Player B|100|
|Player C|200|

Combined offensive contribution:

|Contributor|Applicable Charge|
|---|--:|
|Player A|400|
|Player B|300|
|Player C|200|
|Total|900|

Using an illustrative Charge-to-DMG coefficient of 1, the explosion contains 900 pre-mitigation Lightning DMG.

Actual attribution is calculated after applicable mitigation.

---

## 96. Aggregated Actual DMG Attribution

Simultaneous DMG aggregation does not erase individual contribution records.

For each receiving enemy and applicable aggregated Damage Category:

1. Determine contributing offensive records.
2. Aggregate applicable DMG.
3. Apply current mitigation.
4. Determine actual generated DMG.
5. Distribute actual DMG proportionally among applicable contributors.

Original participation, damage attribution, aggro and loot records remain governed by their respective systems.

Exact participation weighting remains subject to [[Participation and Loot]].

---

## 97. Status Damage Restrictions

Arc Combustion damage does not automatically perform ordinary Status Chance rolls.

The primary Fire explosion follows its explicitly established ordinary Combustion Burn and Heat propagation mechanics.

Secondary explosions do not independently apply:

- Lightning through ordinary Status Chance.
- Fire through ordinary Status Chance.
- Unrelated statuses through ordinary Status Chance.

The guaranteed Lightning application originates exclusively from the direct arrival interaction.

Arc Combustion DMG does not inherently trigger:

- Life Steal.
- Stability recovery.
- Effects requiring ordinary direct attack hits.

Explicitly established exceptions remain possible.

---

## 98. Enemy Death and Resulting Effects

Enemy deaths caused by Arc Combustion can trigger unrelated eligible death-based mechanics.

Examples include:

- Ordinary [[Poison]] spreading.
- Other explicitly established death-triggered combinations.
- Applicable kill-related effects.

Consumed Charge cannot be recovered or harvested again through the same resolution.

Enemy deaths can influence later targeting decisions.

Detailed ordering of simultaneous AoE damage, deaths and resulting effects remains an implementation concern.

---

## 99. Initial Activation Resolution Order

1. Determine eligible Fire and Lightning sets.
2. Determine the responsible pool.
3. Evaluate combination priority.
4. Determine applicable chain inheritance.
5. Establish activation and chain identifiers.
6. Calculate accumulated Fire Heat.
7. Establish eligible completed Lightning Charge.
8. Resolve applicable Discharge critical eligibility.
9. Preserve offensive properties and attribution.
10. Consume required constituent sets.
11. Register the primary enemy in chain-wide targeting history.
12. Resolve the primary Fire explosion.
13. Resolve ordinary Burn and Heat propagation.
14. Coordinate first-wave target selection.
15. Register selected enemies in targeting history.
16. Establish applicable scheduled arc arrivals.

The primary explosion does not advance direct arc interruption progression.

---

## 100. Wave Resolution Order

At the scheduled wave time:

1. Determine arriving arcs and their destinations.
2. Identify valid direct target arrivals.
3. Group simultaneous direct arrivals by chain and target.
4. Determine independent chain resolution priority.
5. Calculate combined originating Charge for each direct arrival group.
6. Apply one guaranteed Lightning stack per eligible group.
7. Resolve ordinary stack retention and progression.
8. Evaluate eligible combinations.
9. Resolve applicable combination effects or ordinary Lightning milestones.
10. Determine remaining eligible Charge.
11. Harvest and consume eligible completed and accumulating Charge.
12. Distribute harvested Charge among the applicable arcs.
13. Determine the strongest applicable direct interruption.
14. Evaluate immunity, resistance and existing stun.
15. Resolve applicable interruption protection.
16. Advance applicable activation-specific interruption progression.
17. Determine applicable secondary explosion areas and receiving enemies.
18. Aggregate simultaneous secondary DMG by chain, receiving enemy and Damage Category.
19. Resolve applicable damage mitigation.
20. Attribute actual generated DMG.
21. Resolve applicable enemy deaths and resulting effects.
22. Coordinate subsequent target selection where journeys remain.

Recursively triggered primary Fire explosions resolve immediately according to their own activation rules.

Exact implementation must preserve established consumption priority, same-chain grouping and independent chain sequencing.

---

## 101. Reapplication and Cooldown

Arc Combustion possesses no dedicated internal cooldown.

After activation:

- Ordinary Fire stacks can be rebuilt.
- Ordinary Lightning stacks can be rebuilt.
- New independent combinations can activate.
- Existing arcs continue their schedules.
- Recursive combinations can activate whenever their requirements are satisfied.

Previously targeted enemies do not receive combination-specific temporary immunity.

Applicable ordinary status resistance, application restrictions and other established combination restrictions remain relevant.

---

## 102. Comparison With Ordinary Combustion

|Property|Ordinary Combustion|Arc Combustion|
|---|---|---|
|Required Fire stacks|6|6|
|Completed Lightning required|No|Yes|
|Primary Fire explosion|Yes|Yes|
|Primary Fire falloff|Ordinary|Ordinary|
|Burn generation|Yes|Yes|
|Heat propagation|Yes|Yes|
|Electrical arcs|None|3|
|Secondary Lightning explosions|None|6|
|Secondary falloff|Not applicable|None|
|Charge harvesting|No|Yes|
|Guaranteed Lightning applications|No|Direct arc arrivals|
|Direct interruptions|No|Yes|
|Recursive Arc Combustion|No|Eligible|

Arc Combustion preserves ordinary Combustion's Fire identity while adding electrical propagation.

---

## 103. Comparison With Cold Combustion

|Property|Cold Combustion|Arc Combustion|
|---|---|---|
|Elemental combination|Fire + Ice|Fire + Lightning|
|Primary Fire radius|1.5× ordinary|Ordinary|
|Primary Fire falloff|None|Ordinary|
|Surrounding Fire consumption|Yes|No|
|Immediate Burn conversion|Yes|No|
|New Burn generation|No|Yes|
|Heat propagation|No|Yes|
|Electrical arcs|No|Yes|
|Charge harvesting|No|Yes|
|Recursive activation structure|None inherent|Yes|

Cold Combustion converts accumulated surrounding Fire potential into immediate burst DMG.

Arc Combustion preserves continued Fire pressure while distributing additional electrical explosions.

---

## 104. Strategic Applications

### Prepared Lightning Targets

Players can distribute ordinary Lightning stacks among enemies.

Enemies with five ordinary stacks are particularly valuable because a guaranteed electrical application can immediately complete Lightning.

### Recursive Preparation

Players can prepare several enemies with compatible Fire and Lightning requirements.

An initial Arc Combustion can then trigger further activations through its direct electrical arrivals.

### Scattered Enemy Groups

Independent electrical journeys allow Arc Combustion to reach beyond the original Fire explosion radius.

### Isolated Bosses

All six secondary explosions can concentrate their DMG against one isolated enemy.

The two scheduled waves retain their individual guaranteed application, harvesting and interruption interactions.

### Barrier Pressure

High Charge can contribute toward:

- Secondary Lightning DMG.
- Interruption protection costs.
- Ordinary Lightning milestones.

### Multiplayer Specialization

Parties can distribute responsibilities between:

- Fire accumulation.
- Lightning accumulation.
- Recursive combination preparation.
- Enemy positioning.
- Offensive pressure between waves.

---

## 105. Balance Considerations

Arc Combustion intentionally contains several potentially powerful interactions.

### Originating Charge Reuse

Every secondary explosion references the full originating Charge.

The original Charge is not divided across six explosions.

### Guaranteed Charge Generation

Combined direct arrivals can generate particularly strong individual Lightning stacks.

### Charge Harvesting

Prepared enemies can substantially strengthen local explosions.

Harvested Charge does not permanently carry into subsequent journeys.

### Recursive Activation

Recursive Arc Combustions can generate further full activations.

No initial recursion limit is established.

### Critical Scaling

Autonomous arc-generated completions cannot perform additional Discharge critical rolls.

However, inherited critical-inclusive Charge and eligible external completions can still contribute toward substantial offensive scaling.

### Potential Risks

- Excessive single-target DMG.
- Excessive overlapping AoE DMG.
- Recursive growth in active arc count.
- Large guaranteed stack Charge values.
- Repeated completed-set harvesting.
- Excessive Stability Barrier consumption.
- Extended animation interruption chains.
- Excessive offensive scaling through external critical-eligible applications.
- Combat readability problems.
- Performance issues in densely grouped encounters.

These concerns should be evaluated through implementation and playtesting before introducing additional restrictions.

See [[Status Balancing]].

---

## 106. Lore

Arc Combustion represents the release of accumulated Heat through a completed electrical Charge state.

The initial Fire explosion releases stored thermal energy.

The electrical Charge continues moving through surrounding entities, searching for compatible concentrations of Lightning.

Prepared enemies can amplify the resulting electrical explosions or initiate further elemental interactions.

The chain reaction can continue through multiple generations when surrounding conditions support it.

Unlike ordinary Fire propagation, Arc Combustion introduces selective electrical paths in addition to the initial distribution of Heat and Burn.

Exact narrative terminology remains open.

---

## 107. Visual Representation

Arc Combustion should communicate its timed and recursive structure.

### Primary Explosion

- Visually follows ordinary Combustion.
- Introduces a recognizable electrical transition.
- Establishes the original chain reaction center.

### Electrical Arcs

- Three distinguishable electrical paths originate from each activation.
- Arcs visually travel toward selected enemies.
- Travel presentation adapts to distance and movement.
- Scheduled arrivals remain synchronized within each wave.
- Second journeys originate from the previous destinations.

### Simultaneous Arrivals

Multiple arcs targeting the same enemy should remain visually distinguishable while communicating their shared Charge interaction.

### Charge Harvesting

Visual feedback should communicate the consumption of accumulated Lightning Charge.

### Recursive Activation

New activations should communicate:

- Their own primary Fire explosion.
- Their newly generated arcs.
- Their continuing relationship to the original chain.

### Stationary Arcs

Arcs remaining on an isolated enemy should communicate electrical buildup and scheduled detonation without requiring visible movement.

Exact visuals, colors, sound effects and performance requirements remain undecided.

See [[Status Visuals]].

---

## 108. Combat DMG Display

The primary Fire explosion remains distinguishable from secondary Lightning explosions.

Every arc retains its own spatial explosion and contribution records.

However, simultaneous same-chain secondary DMG follows the established per-target and per-category aggregation rules.

Potential display requirements:

- Distinguish Fire and Lightning DMG.
- Communicate multiple overlapping explosions.
- Communicate significant harvested Charge.
- Avoid excessive damage-number clutter.
- Preserve readability during recursive chains.

Exact damage-number presentation remains undecided.

---

## 109. Provisional Values

|Property|Current Value|
|---|---|
|Required Fire stacks|6|
|Required Lightning set|Eligible completed set|
|Primary Fire explosions|1|
|Electrical arcs|3|
|Journeys per arc|2|
|Secondary Lightning explosions|6|
|Total explosions per activation|7|
|Targeting range per journey|5 meters|
|First-wave arrival|1 second|
|Second-wave arrival|2 seconds|
|Secondary explosion radius|0.5× ordinary Combustion radius|
|Primary explosion falloff|Ordinary Combustion|
|Secondary explosion falloff|None|
|Originating Charge per arc|Full completed Charge|
|Guaranteed stack Charge|Combined originating Charge ÷ 6|
|Charge-to-DMG coefficient|Undetermined|
|Harvested Charge coefficient|Same as originating Charge|
|Harvested Charge carryover|None|
|Same-chain simultaneous applications|1 per direct target|
|Same-chain simultaneous harvesting|1 per direct target|
|Same-chain simultaneous interruptions|1 per direct target|
|First interruption|Fifth-stack Static Charge duration|
|Repeated interruption|Fourth-stack Static Charge duration|
|Secondary Burn generation|None|
|Secondary Heat propagation|None|
|Recursive activation|Enabled|
|Other eligible combination activation|Enabled|
|Maximum recursion depth|Unrestricted for testing|
|Dedicated cooldown|None|
|Combination-specific temporary immunity|None|
|Minimum distinct contributors|1|

---

## 110. Remaining Numerical Balancing

- Final Charge-to-DMG coefficient.
- Final secondary explosion radius.
- Final arc targeting range.
- Final wave interval.
- Final Static Charge interruption durations.
- Final damage aggregation and DEF formulas.
- Final Stability Barrier damage and protection formulas.
- Effectiveness against isolated bosses.
- Effectiveness against large enemy groups.
- Recursive Charge growth.
- Potential need for recursion restrictions.
- Potential need for interruption diminishing returns.

No additional restrictions are established solely through these balancing considerations.

---

## 111. Remaining Implementation Questions

### Targeting

- Exact equal-priority target tie-breaking.
- Terrain and obstruction interactions.
- Handling targets that become invalid without dying.
- Moving target travel presentation.

### Charge

- Numerical rounding during proportional allocation.
- Preservation of mixed Damage Category records.
- Preservation of complex contributor records through recursive propagation.
- Handling invalid numerical Charge values.

### Resolution

- Exact implementation of simultaneous per-target damage aggregation.
- Interaction between immediate recursive primary explosions and pending secondary explosions.
- Detailed ordering of overlapping deaths and resulting effects.
- Barrier protection and damage interactions.
- Causal chain inheritance through other combinations.

### Ownership

- Internal tracking of autonomous disbanded status pools.
- Long-term contributor participation records.
- Companion source tracking.

### Presentation

- Arc visuals.
- Charge harvesting feedback.
- Recursive chain readability.
- Damage number presentation.
- Audio feedback.
- Performance during large chain reactions.

Established gameplay rules remain authoritative when implementing these systems.

---

## 112. Superseded Mechanics

The following previous mechanics or proposals no longer apply.

### FIFO Ordinary Replacement

Replaced by established strongest-value retention.

### Separate Guaranteed Application per Simultaneous Arc

Replaced by one combined guaranteed application per same-chain simultaneous direct arrival group.

Independent chains retain separate applications.

### Separate Harvesting per Simultaneous Arc

Replaced by one shared harvesting event with proportional allocation.

### Completed Set Targeting Priority

Completed sets do not automatically receive six-stack targeting priority.

Ordinary accumulating stacks determine targeting priority.

### Permanent Harvested Charge Carryover

Harvested Charge strengthens only the corresponding local explosion.

### Independent DEF Application per Same-Chain Explosion

Replaced provisionally by aggregation per receiving enemy and Damage Category for simultaneous secondary explosions.

### Autonomous Recursive Discharge Critical Rolls

Arc-generated guaranteed applications cannot permit additional Discharge critical rolls.

Critical eligibility references the application completing the sixth stack.

### Undefined Independent Chain Ordering

Replaced by earliest original chain activation timestamp, followed by a predetermined internal identifier.

### Undefined Interruption Strength Selection

Simultaneous eligible interruptions resolve only the strongest applicable interruption.

### Undefined Zero-Charge Allocation

If all arriving arcs possess zero originating Charge, harvested Charge is allocated equally.

---

## 113. Special Rules and Exceptions

- Originating Charge is intentionally reused in all six secondary explosions.
- Harvested Charge is never permanently carried into subsequent journeys.
- Both eligible completed and accumulating Lightning sets can be harvested.
- Rejected incoming Charge cannot contribute to harvesting.
- Guaranteed applications bypass ordinary Status Chance Resistance but not Application Immunity.
- Complete Lightning DMG Resistance does not prevent Charge storage or harvesting.
- Stability Barriers do not prevent Charge harvesting.
- Invulnerability does not automatically prevent Charge harvesting.
- Secondary explosions do not perform additional critical rolls.
- Arc-generated guaranteed stacks are ineligible to critically strike independently.
- Discharge critical eligibility references the completing sixth application.
- Same-chain simultaneous direct arrivals apply only one guaranteed stack.
- Independent chains retain separate applications and resolve sequentially.
- Same-chain simultaneous secondary DMG is aggregated provisionally by enemy and Damage Category.
- Recursive activations inherit the causal originating chain.
- Targeting history is chain-wide.
- Interruption progression is activation-specific.
- Primary explosion targets enter targeting history without advancing interruption progression.
- Selected enemies enter targeting history immediately.
- Blocked interruptions still advance applicable progression.
- Existing stuns prevent additional direct interruption effects.
- Simultaneous interruption durations do not stack.
- Harvested Charge contributes toward interruption protection costs.
- Interruption protection resolves before secondary explosion damage for initial testing.
- Previously granted Discharge buffs survive Charge consumption.
- Active chains persist autonomously after party disbanding.
- Party merging does not merge independent chain identifiers.
- Contributor departure does not transfer existing arc ownership.
- No initial recursion limit is established.

---

## 114. Design Status

Arc Combustion's core mechanical review is complete.

The combination incorporates the established universal status system and the individual decisions made during consolidation.

The remaining uncertainties concern:

- Numerical balancing.
- Detailed implementation.
- General damage and DEF calculations.
- Stability Barrier calculations.
- External system synchronization.
- Visual and audio representation.

Arc Combustion remains intended for unrestricted initial recursive testing.

---

## Related Notes

### Fundamental Statuses

- [[Fire]]
- [[Lightning]]
- [[Ice]]
- [[Poison]]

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

### Status Combinations

- [[Cold Combustion]]
- [[Toxic Combustion]]
- [[Shattering Voltage]]
- [[Synaptic Overload]]
- [[Conductive Wounds]]
- [[Disruption]]
- [[Short Circuit]]

### External Systems

- [[Damage Calculation]]
- [[Critical Hits]]
- [[Stability Barrier System]]
- [[Participation and Loot]]
- [[Party]]
- [[Multiplayer]]
- [[Companions]]
- [[Targeting and Aggro]]

### Development

- [[Status]]
- [[Status Consolidation]]
- [[Status Balancing]]
- [[Status Visuals]]