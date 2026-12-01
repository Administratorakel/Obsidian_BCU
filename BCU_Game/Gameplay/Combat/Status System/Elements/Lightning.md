# Lightning, Static Charge & Lightning Discharge

**Identity:** Electrical Charge accumulation, combat interruptions and group empowerment  
**Status Family:** Elemental  
**Damage Type:** Lightning  
**Damage Categories:** Physical and Magical  
**Maximum Ordinary Building Stacks:** 6  
**Base Stack Duration:** 5 seconds (provisional)  
**Third-Stack Payoff:** Stun  
**Fourth- and Fifth-Stack Payoff:** Static Charge  
**Sixth-Stack Payoff:** Lightning Discharge  

---

## Overview

Lightning represents the accumulation of electrical Charge within an affected entity.

Repeated Lightning applications introduce increasingly significant electrical disruptions.

Reaching six Lightning stacks activates Lightning Discharge unless an eligible status combination takes priority.

Lightning specializes in:

- Electrical Charge accumulation.
- Temporary crowd control.
- Animation interruptions.
- Offensive speed buffs.
- Cooperative empowerment.
- Stability Barrier depletion through crowd-control protection.
- Maintaining powerful completed Charge contributions.

---

## 1. Lightning Core Mechanics

- Every retained ordinary Lightning stack stores an individually calculated Charge value.
- Lightning exists in two Damage Categories:
    - Physical Lightning.
    - Magical Lightning.
- Both Damage Categories contribute toward the same ordinary Lightning pool.
- Physical and magical applications share the same six-stack threshold.
- Every retained stack preserves its Damage Category.
- Ordinary Lightning effects remain independent of the physical and magical distribution of accumulated Charge.
- Ordinary Lightning stacks do not provide additional DMG per hit.
- Accumulated Charge determines Lightning Discharge's speed buff strength.
- Ordinary crowd-control durations remain independent of accumulated Charge.
- Stability Barrier protection costs scale with applicable accumulated Charge.
- Players belonging to the same party contribute toward a shared Lightning pool against each enemy.

See [[Status Application]] and [[Status Stacking]].

---

## 2. Status Application

Lightning follows the universal status application mechanics.

### Application Sources

Lightning can originate from:

- Ordinary attacks.
- Abilities.
- Explicitly guaranteed applications.
- Weapon-specific mechanics.
- Individually established secondary status effects.

### Application Properties

- Physical and magical Lightning share the corresponding Lightning Chance.
- Individual Damage Categories follow universal application rules.
- Multiple Lightning stacks can originate from one damage instance.
- Every retained application receives its own stored Charge.
- Multiple applications resolve their applicable progression milestones sequentially.

### Application Restrictions

Lightning applications remain subject to applicable:

- Status Chance Resistance.
- Application Immunity.
- Individual application restrictions.
- Specialized combination restrictions.

See [[Status Application]] and [[Status Resistance]].

---

## 3. Individual Electrical Charge

Each Lightning stack stores an individually calculated amount of electrical Charge.

### Calculation Properties

Stored Charge references:

- Corresponding non-critical originating Lightning DMG.
- Applicable offensive properties.
- Individual Charge scaling.
- The Charge application's independent critical strike result.

### Calculation Order

1. Reference the corresponding non-critical originating Lightning DMG before target-side mitigation.
2. Resolve the Charge application's independent critical strike.
3. Calculate the resulting Charge using applicable offensive properties and Charge scaling.
4. Store the resulting Charge value.

The exact individual Charge scaling formula remains undecided.

### Excluded Target Properties

The following do not influence stored Charge:

- Physical DEF.
- Magical DEF.
- Lightning DMG Resistance.
- Target-side DMG Vulnerability.
- Stability Barrier mitigation.
- Other target-side DMG mitigation.

See [[Status Damage]].

---

## 4. Stored Charge Properties

Each ordinary Lightning stack remembers its applicable:

- Original contributor.
- Ownership context.
- Damage Category.
- Originating offensive DMG.
- Final calculated Charge value.
- Application timestamp.
- Additional individually established source properties.

### Stored Offensive Independence

Stored Charge is not recalculated when:

- The originating player's offensive attributes change.
- The affected enemy's DEF changes.
- The affected enemy's Lightning DMG Resistance changes.
- The affected enemy's Vulnerability changes.
- The shared Lightning duration refreshes.

Previously calculated critical DMG remains incorporated into the stored Charge.

Original contributor attribution remains preserved through applicable ownership changes.

See [[Status Ownership]] and [[Status Damage]].

---

## 5. Damage Categories

Lightning preserves the physical and magical Damage Categories of its individual applications.

### Physical Charge

Physical Lightning applications generate physical Charge.

### Magical Charge

Magical Lightning applications generate magical Charge.

### Ordinary Effect Independence

Physical and magical Charge contribute equally toward ordinary:

- Stack progression.
- Third-stack stun.
- Static Charge interruptions.
- Lightning Discharge.
- Speed buff strength.
- Stability Barrier protection costs.

The Damage Category distribution does not inherently change these ordinary effects.

### Individual Combination Interactions

Individual combinations can reference the retained physical and magical distribution for their respective:

- Offensive DMG calculations.
- Stored Charge calculations.
- Damage Category-dependent effects.
- Contributor attribution.
- Specialized progression.

Preserving Damage Categories does not imply that ordinary Lightning Discharge independently deals status DMG.

---

## 6. Critical Charge

Every ordinary Charge application independently rolls for a critical strike.

### Independent Critical Applications

- Charge does not inherit the critical strike result of the originating attack.
- Multiple Lightning stacks originating from one attack roll independently.
- Lightning applications against different enemies roll independently.
- The triggering attack's critical multiplier is excluded from the initial Charge calculation.

### Stored Critical DMG

The resulting calculated critical DMG is incorporated directly into the stored Charge.

Previously resolved critical multipliers are not reapplied when referencing that Charge.

### Subsequent Critical Calculations

Lightning Discharge can independently critically strike using accumulated Charge that already contains critical contributions.

This creates multiple applicable critical layers without repeatedly applying previously resolved critical multipliers.

See [[Critical Hits]] and [[Status Damage]].

---

## 7. Lightning Stack Progression

| Ordinary Stacks | Effect |
|---|---|
| 0 | No ordinary building stacks |
| 1–2 | Electrical Charge accumulation |
| 3 | Charge accumulation and third-stack stun |
| 4 | Charge accumulation and initial Static Charge interruption |
| 5 | Charge accumulation and stronger Static Charge interruption |
| 6 | Lightning Discharge or eligible status combination |

### Milestone Resolution

- Every retained stack contributes its Charge before resolving its corresponding milestone.
- Third-stack stun does not consume accumulated Charge.
- Static Charge interruptions do not consume accumulated Charge.
- The sixth stack contributes its Charge before Lightning Discharge or combination resolution.

### Multiple Applications

Multiple successful applications originating from one damage instance resolve their applicable milestones sequentially.

### Combination Priority

Eligible combinations take priority over ordinary sixth-stack Lightning Discharge.

See [[Status Combinations]].

---

## 8. Ordinary Stack Retention

Lightning follows universal weakest-value replacement wherever an applicable mechanic retains a full ordinary Lightning pool.

### Replacement Priority

Eligible ordinary Lightning stacks are compared according to:

1. Stored Charge strength.
2. Applicable stored offensive DMG.
3. Application timestamp when preceding values are equal.

Previously resolved critical contributions remain included in stored Charge.

### Ordinary Sixth-Stack Resolution

Ordinary Lightning normally resolves its sixth-stack payoff immediately.

A persistent full ordinary building pool is therefore not part of Lightning's ordinary lifecycle.

### Completed Set Distinction

The completed Lightning set is retained separately from ordinary building stacks.

Ordinary building applications do not directly replace individual constituent records within the completed set.

The completed set follows its own strongest-value retention mechanics.

See [[Status Stacking]].

---

## 9. Third-Stack Stun

Reaching three ordinary Lightning stacks immediately triggers an ordinary stun.

### Base Duration

The provisional unmitigated stun duration is 0.5 seconds.

### Charge Contribution

The third Lightning stack contributes its Charge before the stun resolves.

### Stack Preservation

The third-stack stun does not consume:

- Ordinary Lightning stacks.
- Accumulated building Charge.
- Existing completed Lightning sets.

Players can immediately continue building toward subsequent milestones.

### Stun Behavior

While the stun remains effective:

- Voluntary actions are prevented.
- Ongoing enemy attacks are canceled.
- Canceled attacks do not automatically resume when the stun ends.

### Resistance & Protection

The stun remains subject to:

- Lightning DMG Resistance.
- Applicable crowd-control resistance.
- Stun Immunity.
- Stability Barrier protection.

See [[Status Resistance]] and [[Stability Barrier System]].

---

## 10. Static Charge

Static Charge represents Lightning's fourth- and fifth-stack interruption effects.

### Milestone Effects

- Reaching four ordinary Lightning stacks triggers an initial animation interruption.
- Reaching five ordinary Lightning stacks triggers a longer animation interruption.
- Each milestone triggers its own individual interruption.
- Both milestones preserve accumulated building Charge.

### Duration

- The fourth-stack interruption duration remains undecided.
- The fifth-stack interruption lasts longer than the fourth-stack interruption.
- Static Charge duration does not inherently scale with stored Charge.

### Effect Distinction

Static Charge is a temporary animation interruption rather than an ordinary stun.

It does not establish a continuously recurring interruption effect.

---

## 11. Static Charge Animation Interruption

Static Charge temporarily pauses the affected enemy's applicable animation.

### Preserved Action

Unlike ordinary stuns:

- The underlying attack or action is not canceled.
- The affected animation resumes from its interrupted position.
- Remaining applicable damage windows are preserved.
- The interrupted action does not restart from its beginning.

### Design Intent

Static Charge delays enemy actions without removing their underlying attacks.

It provides meaningful fourth- and fifth-stack utility without introducing additional DMG per hit.

### Overlapping Effects

The exact interaction between Static Charge and other effects that cancel or pause animations remains subject to crowd-control implementation.

---

## 12. Static Charge Resistance & Immunity

Static Charge remains subject to applicable Lightning DMG Resistance.

### Dynamic Resistance

Active Static Charge interruptions dynamically respond to changes in applicable Lightning DMG Resistance.

- Increasing resistance can shorten the remaining interruption.
- Decreasing resistance can increase the remaining interruption.

### Stun Immunity

Stun Immunity does not inherently prevent Static Charge interruptions.

Enemies that cannot ordinarily be stunned may still be affected by Static Charge.

### Effect Immunity

Individually established immunity to animation interruption can prevent Static Charge.

### Stability Barrier Protection

Stability Barriers can prevent Static Charge interruptions at the cost of applicable Barrier capacity.

See [[Status Resistance]] and [[Stability Barrier System]].

---

## 13. Lightning Discharge

Lightning Discharge is Lightning's ordinary sixth-stack payoff.

### Activation

Reaching six ordinary Lightning stacks triggers Lightning Discharge unless an eligible status combination takes priority.

### Contributing Charge

Lightning Discharge references the accumulated Charge of all six contributing ordinary stacks.

The sixth stack contributes its Charge before the payoff resolves.

### Effects

Lightning Discharge generates:

- An ordinary one-second stun before resistance adjustments.
- A speed buff distributed to eligible players.
- A highlighted completed Lightning set.

### Offensive Identity

Ordinary Lightning Discharge does not inherently generate a separate direct damage burst.

Its accumulated Charge primarily determines the resulting speed buff and applicable Stability Barrier protection cost.

Individual combinations may introduce offensive damage effects.

---

## 14. Critical Lightning Discharge

Lightning Discharge performs one independent critical strike roll.

### Critical Calculation

A critical Lightning Discharge multiplies the applicable accumulated Charge.

Previously resolved critical Charge remains included in the calculation.

### Critical Layers

Lightning can benefit from two primary critical layers:

1. Independent critical Charge applications.
2. Lightning Discharge's independent payoff critical strike.

Previously resolved critical multipliers are not reapplied separately.

### Stored Discharge Charge

The resulting calculated Discharge Charge is retained as a completed offensive value.

### Damage Category Preservation

The completed contribution preserves the applicable physical and magical distribution of its contributing Charge.

### Remaining Development

The exact source of critical attributes for a party-generated Discharge roll remains subject to implementation.

See [[Critical Hits]] and [[Status Damage]].

---

## 15. Charge Consumption

Ordinary Lightning Discharge consumes its six ordinary building stacks.

### Consumed Properties

- All six ordinary building stacks.
- Accumulated building Charge contained within those stacks.

### Retained Properties

The resulting completed Lightning set retains its applicable:

- Calculated Discharge Charge.
- Physical and magical Charge distribution.
- Original contribution records.
- Contributor attribution.
- Resolved Discharge critical properties.
- Information required for subsequent combinations and cleansing.

### New Building Set

A new ordinary Lightning buildup can begin immediately afterward.

The completed Lightning set and a new ordinary building set can coexist.

---

## 16. Discharge Stun

Lightning Discharge generates an ordinary sixth-stack stun.

### Base Duration

The provisional unmitigated duration is one second.

### Behavior

- Prevents applicable voluntary actions.
- Immediately cancels ongoing enemy attacks.
- Canceled attacks do not automatically resume.

### Resistance & Protection

The Discharge stun remains subject to:

- Lightning DMG Resistance.
- Applicable crowd-control resistance.
- Stun Immunity.
- Stability Barrier protection.

### Buff Independence

Preventing the Discharge stun does not inherently prevent:

- Completed Lightning set retention.
- Eligible speed buff distribution.
- Subsequent combination eligibility.

---

## 17. Completed Lightning Set

Each independent ownership context can retain one ordinary completed Lightning set against an enemy.

### Core Properties

The completed set retains its calculated Discharge Charge.

This value includes the applicable resolved Discharge critical calculation.

### Combination Availability

The completed Lightning set remains available for eligible combinations while its shared enemy-side duration remains active.

### Parallel Building

A separate ordinary Lightning building set can accumulate while a completed set remains active.

### Completed Set Independence

Ordinary building stacks and the completed Lightning set are mechanically distinct even though they share an expiration timer.

---

## 18. Strongest Completed Charge Retention

When another ordinary Lightning Discharge occurs, its newly calculated Charge is compared against the retained completed Charge.

### Stronger Incoming Discharge

A stronger incoming Discharge:

- Replaces the existing completed set.
- Introduces its newly calculated Discharge Charge.
- Introduces its physical and magical distribution.
- Introduces its underlying contribution records.
- Updates future contributor attribution.
- Receives its applicable new timestamp.
- Refreshes the eligible shared duration.

### Equally Strong Incoming Discharge

An equally strong incoming Discharge:

- Replaces the existing completed set.
- Introduces its own stored properties.
- Updates future contributor attribution.
- Receives its applicable new timestamp.
- Refreshes the eligible shared duration.

### Weaker Incoming Discharge

A weaker incoming Discharge:

- Does not replace the retained completed set.
- Does not reduce retained completed Charge.
- Does not replace retained contributor attribution.
- Refreshes the eligible shared duration.

### Retained Charge Usage

The strongest retained completed Charge determines:

- The strength of newly distributed ordinary Discharge buffs.
- The applicable sixth-stack stun Barrier protection cost.
- Subsequent combination calculations referencing completed Charge.

See [[Status Stacking]], [[Status Duration]] and [[Status Ownership]].

---

## 19. Completed Charge Retention Example

| Discharge | Incoming Charge | Retained Charge | Result |
|---|---:|---:|---|
| First | 4,000 | 4,000 | Initial completed set |
| Second | 2,000 | 4,000 | Existing set refreshed |
| Third | 4,000 | 4,000 | Equal-value replacement |
| Fourth | 6,000 | 6,000 | Stronger replacement |
| Fifth | 3,000 | 6,000 | Existing set refreshed |

### Attribution

The third Discharge replaces the underlying contribution records even though the retained numerical strength remains unchanged.

### Buff Distribution

Newly affected players receive ordinary Discharge buffs calculated from the retained completed Charge.

### Experimental Design

Weaker Discharges can maintain previously established stronger Charge values.

This behavior is intentionally permitted during early testing.

---

## 20. Completed Charge Removal

The completed Lightning set disappears when:

- Its shared enemy-side expiration timer ends.
- It is consumed by an eligible combination.
- It is removed through cleansing.
- An individually established mechanic explicitly removes it.

### Removed Properties

Removing the completed set removes its retained:

- Discharge Charge.
- Underlying completed contribution records.
- Combination availability.

### Player Buff Independence

Removing the completed set does not prematurely remove previously distributed ordinary player-side Discharge buffs.

---

## 21. Lightning Discharge Speed Buff

Lightning Discharge increases the recipient's:

- Attack Speed.
- Animation Speed.
- Movement Speed.

### Shared Strength

All three speed bonuses provisionally use the same calculated strength.

### Offensive Scaling

The bonus references the retained completed Discharge Charge rather than automatically using the newly generated incoming Charge.

### Buff Independence

The resulting player-side buff is mechanically independent of the enemy-side completed Lightning set after distribution.

---

## 22. Discharge Buff Scaling

The provisional speed scaling coefficient is:

**0.005 percentage points of increased speed per point of retained Discharge Charge.**

### Formula

**Speed Bonus (%) = Retained Discharge Charge × 0.005**

### Illustrative Values

| Retained Charge | Speed Bonus |
|---:|---:|
| 100 | 0.5% |
| 500 | 2.5% |
| 1,000 | 5% |
| 2,000 | 10% |
| 5,000 | 25% |
| 10,000 | 50% |
| 20,000 | 100% |

These values remain provisional.

### Experimental Limits

- No guaranteed minimum speed bonus exists.
- Zero retained Charge can produce zero speed bonus.
- No dedicated maximum speed bonus has been established.
- Extremely powerful Discharge buffs remain intentionally possible during early testing.

See [[Status Balancing]].

---

## 23. Multiplicative Speed Calculation

Ordinary Lightning Discharge speed bonuses apply multiplicatively to the corresponding existing speed values.

### Formula

**Resulting Speed = Existing Speed × (1 + Retained Discharge Charge × 0.00005)**

### Applicable Properties

- Attack Speed.
- Animation Speed.
- Movement Speed.

### Animation System Interaction

Attack Speed and Animation Speed must be reconciled with the general animation system to avoid unintended duplicate acceleration.

### Remaining Development

The exact interaction between applicable speed attributes and their final animation playback remains subject to combat-flow and numerical balancing.

---

## 24. Ability & Movement Interactions

Lightning Discharge can accelerate applicable:

- Normal attack animations.
- Ability animations.
- Movement.

### Cooldowns

Ordinary Discharge does not reduce ability cooldown durations.

### Combat Flow

Animation acceleration remains subject to testing involving:

- Damage windows.
- Ability execution.
- Attack loops.
- Animation cancellation.
- Movement transitions.
- Extremely high speed values.

See [[Attack Principles]] and [[Status Balancing]].

---

## 25. Buff Distribution

Lightning Discharge distributes its speed buff around the affected enemy.

### Provisional Radius

The ordinary buff radius is five meters.

### Eligible Recipients

Eligible party members within this radius receive the buff.

Players do not need to have personally contributed Lightning stacks to receive it.

### Triggering Player

The player responsible for triggering ordinary Lightning Discharge receives the buff regardless of distance from the affected enemy.

This prevents ranged weapons from being disadvantaged when triggering Discharge outside the ordinary buff radius.

### Companion Interactions

Applicable companion contribution and ownership follow the universal ownership framework.

Exact companion buff eligibility and triggering-source resolution remain subject to implementation.

See [[Status Ownership]].

---

## 26. Buff Persistence

Once received, an ordinary Discharge buff remains individually active on its recipient.

### Distance Independence

The recipient does not need to remain:

- Within the original Discharge radius.
- Near the affected enemy.
- Near the original contributing players.

### Party Independence

Players retain previously received ordinary Discharge buffs after leaving the responsible party.

### Enemy-Side Independence

Consuming or cleansing the enemy's completed Lightning set does not remove previously distributed player buffs.

### Player Death

Player death removes the deceased player's received ordinary Discharge buff.

Other players' individual buffs remain unaffected.

---

## 27. Resistance-Independent Buff Distribution

Enemy-side resistance does not inherently reduce the ordinary Discharge buff.

### Unaffected Buff Properties

Lightning DMG Resistance does not reduce:

- Retained Discharge Charge.
- Distributed buff strength.
- Distributed buff duration.
- Ordinary buff distribution radius.

### Crowd-Control Independence

Eligible players can still receive ordinary Discharge buffs when:

- The affected enemy resists the Discharge stun.
- The affected enemy possesses Stun Immunity.
- A Stability Barrier prevents the Discharge stun.
- Complete Lightning DMG Resistance renders the stun ineffective.

### Application Restrictions

Preventing Lightning accumulation or the entire Discharge activation through an applicable explicit restriction remains mechanically distinct from preventing its crowd-control component.

---

## 28. Individual Buff Retention

Each player individually maintains one ordinary Discharge speed buff.

Multiple ordinary Discharge buffs do not independently accumulate in strength.

### Stronger Incoming Buff

A stronger incoming ordinary Discharge buff replaces the retained buff.

### Equal Incoming Buff

An equally strong incoming ordinary Discharge buff qualifies for universal equal-value replacement.

Its applicable source properties are updated without changing its numerical strength.

### Weaker Incoming Buff

A weaker incoming ordinary Discharge buff:

- Does not reduce retained buff strength.
- Does not replace the retained stronger value.
- Refreshes the eligible buff duration.

### Individual Independence

Different players can retain different ordinary Discharge buff strengths and durations.

---

## 29. Individual Buff Retention Example

Assume a newly distributed ordinary Discharge buff provides 10% increased speed.

| Player | Existing Buff | Incoming Buff | Result |
|---|---|---|---|
| A | 20% | 10% | 20%, refreshed |
| B | None | 10% | 10%, newly applied |
| C | 5% | 10% | 10%, replaces |
| D | 10% | 10% | 10%, equal-value replacement |

The incoming buff strength references the responsible enemy's retained completed Discharge Charge.

The resulting player-side value follows each recipient's individual strongest-value retention.

---

## 30. Independent Player Buff Duration

The provisional ordinary Discharge buff duration is five seconds.

### Duration Refreshing

Successfully receiving another ordinary Discharge buff refreshes the eligible individual duration.

**Resulting Duration = max(Current Remaining Duration, Incoming Duration)**

This includes receiving a weaker buff that does not replace the retained strength.

### Ordinary Lightning Applications

Ordinary Lightning applications do not directly refresh existing player-side buffs.

### Required Refresh Event

A player must receive another ordinary Discharge buff to refresh their corresponding ordinary buff duration.

### Independent Timer

The player-side buff timer remains independent of:

- Ordinary Lightning building duration.
- Completed Lightning duration.
- Enemy-side crowd-control timers.
- Other players' buff durations.

See [[Status Duration]].

---

## 31. Shared Enemy-Side Lightning Duration

Each independent ownership context maintains one shared Lightning expiration timer against each enemy.

### Shared Effects

The following share this timer:

- Ordinary building stacks.
- Accumulated building Charge.
- Completed Lightning set.
- Retained completed Discharge Charge.

### Successful Applications

Successful ordinary Lightning applications refresh the eligible shared enemy-side duration.

**Resulting Duration = max(Current Remaining Duration, Incoming Duration)**

### Completed Set Maintenance

Building new ordinary Lightning stacks can maintain an existing completed set.

Triggering another Lightning Discharge also refreshes the eligible shared duration.

### Failed Applications

Failed or prevented applications do not refresh the shared duration.

### Base Duration

The provisional ordinary shared enemy-side duration is five seconds.

See [[Status Duration]].

---

## 32. Simultaneous Expiration

Unlike the fundamental physical statuses, Lightning does not follow gradual natural stack decay.

When the shared enemy-side expiration timer ends:

- All ordinary building stacks disappear simultaneously.
- All accumulated building Charge disappears.
- The completed Lightning set disappears.
- Retained completed Discharge Charge disappears.
- Corresponding completed-set combination availability ends.

### Player Buff Independence

Previously granted player-side ordinary Discharge buffs remain active until their respective expiration or removal.

### Crowd-Control Independence

Applicable existing crowd-control effects follow their own duration rules.

---

## 33. Independent Crowd-Control Timers

Lightning's ordinary crowd-control effects possess separate durations.

These include:

- Third-stack stun.
- Fourth-stack Static Charge interruption.
- Fifth-stack Static Charge interruption.
- Sixth-stack Discharge stun.

### Duration Independence

Ordinary Lightning applications do not inherently refresh an already active crowd-control effect.

Refreshing the shared enemy-side Lightning duration does not automatically extend active stuns or animation interruptions.

### Overlapping Effects

Newly generated crowd-control effects resolve according to the applicable enemy-wide crowd-control mechanics.

See [[Status Duration]] and [[Status Resistance]].

---

## 34. Lightning Status Lifecycle

### Initial Accumulation

Lightning (1–2):

- Ordinary electrical Charge accumulation.

### Third-Stack Milestone

Lightning (3):

- Additional Charge accumulation.
- Ordinary stun.

### Fourth- and Fifth-Stack Milestones

Lightning (4–5):

- Additional Charge accumulation.
- Individual Static Charge interruptions.

### Sixth-Stack Payoff

Lightning (6):

- Eligible combination or ordinary Lightning Discharge.

### Following Ordinary Discharge

- Ordinary building stacks are consumed.
- Building Charge is consumed.
- The strongest eligible completed Lightning set remains active.
- Eligible player-side speed buffs are distributed.
- New ordinary Lightning buildup can begin immediately.

### Natural Expiration

The shared enemy-side duration removes all remaining ordinary Lightning buildup and its corresponding completed set.

Individual player-side buffs expire independently.

---

## 35. Status Chance Resistance

Lightning Status Chance Resistance influences the probability of successfully applying ordinary Lightning stacks.

### Unaffected Properties

Status Chance Resistance does not directly reduce:

- Successfully retained Charge.
- Retained completed Discharge Charge.
- Ordinary stun duration.
- Static Charge interruption duration.
- Speed buff strength.

### Guaranteed Applications

Explicitly guaranteed ordinary Lightning applications bypass applicable ordinary Status Chance Resistance.

They remain subject to applicable Application Immunity and individually established restrictions.

See [[Status Application]] and [[Status Resistance]].

---

## 36. Lightning DMG Resistance

Lightning DMG Resistance affects actual incoming Lightning DMG and individually established Lightning crowd-control properties.

### Affected Properties

Lightning DMG Resistance can reduce:

- Actual incoming Lightning DMG.
- Third-stack stun duration.
- Fourth-stack Static Charge interruption duration.
- Fifth-stack Static Charge interruption duration.
- Sixth-stack Discharge stun duration.
- Applicable Stability Barrier protection costs.

### Unaffected Properties

Lightning DMG Resistance does not directly reduce:

- Stored electrical Charge.
- Retained completed Discharge Charge.
- Ordinary speed buff strength.
- Ordinary speed buff duration.
- Maximum ordinary stack count.

### Individual Exception

The effect of Lightning DMG Resistance on its crowd-control properties is an individually established elemental mechanic.

It does not imply that every fundamental Status DMG Resistance reduces all non-damaging utility properties.

See [[Status Resistance]].

---

## 37. Proportional Crowd-Control Resistance

Lightning DMG Resistance provisionally reduces ordinary Lightning stun and interruption durations proportionally.

### Illustrative Stun Durations

| Lightning DMG Resistance | Third-Stack Stun | Discharge Stun |
|---:|---:|---:|
| 0% | 0.5s | 1s |
| 25% | 0.375s | 0.75s |
| 50% | 0.25s | 0.5s |
| 75% | 0.125s | 0.25s |
| 100% | 0s | 0s |

The table isolates ordinary Lightning DMG Resistance.

Other applicable crowd-control modifiers and immunities remain relevant.

### Static Charge

Static Charge interruptions follow the corresponding provisional proportional resistance principle.

### Resistance Above 100%

Lightning DMG Resistance exceeding 100% does not convert Lightning DMG into healing.

Applicable crowd-control durations do not become negative through excessive resistance.

### Remaining Development

Final proportional resistance scaling and negative-resistance interactions remain subject to numerical balancing.

---

## 38. Dynamic Crowd-Control Resistance

Active ordinary Lightning stuns and Static Charge interruptions dynamically respond to changes in applicable Lightning DMG Resistance.

### Increasing Resistance

Gaining resistance can shorten the remaining effective crowd-control duration.

### Decreasing Resistance

Losing resistance can increase the remaining effective duration.

### Preserved Timing

Resistance changes must account for the applicable already elapsed effect duration.

### Implementation

The exact dynamic timer calculation remains subject to the general duration implementation review.

Applicable principles established in [[Ice]] remain relevant.

See [[Status Duration]] and [[Status Resistance]].

---

## 39. Stun Immunity

Stun Immunity prevents ordinary Lightning stun effects.

### Prevented Effects

- Third-stack stun.
- Sixth-stack Discharge stun.

### Unaffected Mechanics

Stun Immunity does not inherently prevent:

- Ordinary Lightning accumulation.
- Stored Charge.
- Static Charge interruptions.
- Ordinary Lightning Discharge activation.
- Completed Lightning set retention.
- Eligible speed buff distribution.
- Eligible status combinations.

### Barrier Protection

An incoming stun already prevented through applicable intrinsic immunity does not consume Stability Barrier capacity for that prevented effect.

See [[Status Resistance]].

---

## 40. Complete Lightning DMG Resistance

Enemies possessing complete Lightning DMG Resistance can still accumulate ordinary Lightning stacks unless another applicable restriction prevents their application.

### Preserved Effects

Such enemies can still:

- Accumulate electrical Charge.
- Reach ordinary Lightning milestones.
- Trigger Lightning Discharge.
- Retain completed Lightning sets.
- Distribute full calculated speed buffs.
- Participate in eligible combinations.

### Prevented Effects

Under the current ordinary resistance design:

- Actual applicable Lightning DMG is prevented.
- Ordinary Lightning stuns have no effective duration.
- Static Charge interruptions have no effective duration.
- Ineffective ordinary Lightning crowd-control effects do not consume Stability Barrier capacity.

### Ice Distinction

Unlike completely Ice-resistant targets, completely Lightning-resistant targets do not immediately lose their ordinary completed Lightning set.

The completed set remains available for its applicable duration and combination eligibility.

---

## 41. Stability Barrier Protection

Stability Barriers can protect against ordinary Lightning crowd-control effects.

### Protected Effects

- Third-stack stun.
- Fourth-stack Static Charge interruption.
- Fifth-stack Static Charge interruption.
- Sixth-stack Discharge stun.

### Protection Cost

Preventing these effects consumes a calculated amount of maximum Stability Barrier capacity.

### Charge Independence

Stability Barrier mitigation does not reduce stored electrical Charge.

### Buff Independence

Stability Barrier protection does not inherently prevent eligible Discharge buff distribution.

### Participation

Applicable Barrier capacity consumed while preventing crowd control contributes toward combat participation.

See [[Stability Barrier System]], [[Status Resistance]] and [[Participation and Loot]].

---

## 42. Barrier Protection Priority

Applicable resistance and immunity are evaluated before Stability Barrier protection.

### Resolution Order

1. Determine whether the enemy possesses applicable immunity to the incoming effect.
2. Determine whether applicable resistance renders the crowd-control effect ineffective.
3. If protection is unnecessary, do not consume Barrier capacity.
4. If protection remains applicable, evaluate the active Stability Barrier.
5. Calculate the applicable protection cost.
6. Resolve capacity consumption and crowd-control protection according to the applicable Barrier rules.

### Individual Exceptions

Individual combinations may establish different protection behavior.

See [[Status Resistance]] and [[Stability Barrier System]].

---

## 43. Insufficient Barrier Capacity

The original ordinary Lightning design establishes the following provisional behavior when remaining Barrier capacity cannot cover the full crowd-control protection cost:

- Consume the remaining Barrier capacity.
- Break the Stability Barrier.
- Prevent the incoming crowd-control effect responsible for consuming that capacity.
- Do not transfer excess protection cost into HP DMG.
- Allow subsequent eligible crowd-control effects to affect the enemy if no Barrier remains.

### Consolidation Requirement

This provisional behavior must be reconciled with the more recently developed Stability Barrier overflow and crowd-control rules.

Individual combination-specific Barrier destruction behavior must not automatically be generalized to ordinary Lightning.

The final universal insufficient-capacity resolution remains subject to the Stability Barrier system review.

See [[Stability Barrier System]] and [[Status Consolidation]].

---

## 44. Ordinary Stun Barrier Protection Cost

The third-stack stun and sixth-stack Discharge stun use the following provisional protection cost formula.

### Formula

`P_stun = min(1, 0.50 + 0.000005 × D_stored)`

Where:

- `P_stun` represents the proportion of maximum Stability Barrier capacity required for protection.
- `D_stored` represents the applicable stored Charge.

### Base Cost

Ordinary Lightning stuns possess a provisional fixed base protection cost of 50% maximum Barrier capacity before resistance adjustments.

### Charge Scaling

Stored Charge increases the applicable protection cost.

### Maximum Cost

The unadjusted protection cost is capped at 100% maximum Barrier capacity.

---

## 45. Static Charge Barrier Protection Cost

Fourth- and fifth-stack Static Charge interruptions use the following provisional formula.

### Formula

`P_interrupt = min(1, 0.000005 × D_stored)`

Where:

- `P_interrupt` represents the proportion of maximum Stability Barrier capacity required for protection.
- `D_stored` represents the applicable accumulated stored Charge.

### No Fixed Base Cost

Unlike ordinary Lightning stuns, Static Charge has no fixed base Barrier protection cost.

### Maximum Cost

The unadjusted protection cost is capped at 100% maximum Barrier capacity.

### Remaining Development

The exact treatment of zero-cost protection and rounding remains subject to Barrier implementation.

---

## 46. Barrier Protection Resistance Adjustment

Lightning DMG Resistance provisionally reduces the applicable crowd-control protection cost proportionally.

### Formula

`P_effective = P_base × (1 − R_lightning)`

Where:

- `P_effective` represents the resistance-adjusted protection cost.
- `P_base` represents the calculated unadjusted protection cost.
- `R_lightning` represents applicable Lightning DMG Resistance expressed as a decimal fraction.

### Complete Resistance

Complete Lightning DMG Resistance prevents Barrier capacity consumption for ineffective ordinary Lightning crowd control.

### Intrinsic Immunity

Applicable intrinsic immunity prevents unnecessary Barrier capacity consumption.

### Remaining Development

Final clamping, resistance exceeding 100%, negative resistance and rounding interactions remain subject to the universal Barrier review.

Excessive resistance must not generate negative capacity consumption or restore Barrier capacity through an incoming crowd-control effect.

---

## 47. Applicable Barrier Protection Charge

Each ordinary Lightning milestone references its corresponding accumulated Charge.

| Milestone | Applicable Stored Charge |
|---|---|
| Third-stack stun | Accumulated Charge of three ordinary stacks |
| Fourth-stack interruption | Accumulated Charge of four ordinary stacks |
| Fifth-stack interruption | Accumulated Charge of five ordinary stacks |
| Sixth-stack stun | Strongest retained completed Discharge Charge |

### Milestone Contribution

The current milestone's incoming Charge is included before calculating its applicable protection cost.

### Critical Contributions

Previously resolved applicable critical contributions remain included in stored Charge.

### Weaker Discharges

A weaker incoming Discharge can generate its ordinary sixth-stack stun using the previously retained stronger completed Charge for the applicable Barrier protection cost.

This follows the established strongest completed Charge framework.

---

## 48. Barrier Protection Cost Examples

Assuming zero Lightning DMG Resistance:

| Stored Charge | Stun Cost | Interruption Cost |
|---:|---:|---:|
| 0 | 50% | 0% |
| 1,000 | 50.5% | 0.5% |
| 5,000 | 52.5% | 2.5% |
| 10,000 | 55% | 5% |
| 50,000 | 75% | 25% |
| 100,000 | 100% | 50% |
| 200,000 | 100% | 100% |

All percentages reference maximum Barrier capacity rather than remaining Barrier capacity.

### Remaining Development

The formulas remain provisional.

Potential future considerations include:

- Different costs for longer crowd-control effects.
- Incorporating crowd-control duration into protection costs.
- General Barrier capacity scaling.
- Resistance adjustment and rounding.
- Insufficient Barrier capacity resolution.

See [[Status Balancing]].

---

## 49. Ordinary Lightning Cleansing

Limited cleansing of ordinary building stacks follows FIFO.

### Removed Contributions

The oldest applicable ordinary Lightning stacks are removed first.

Each removed stack loses its corresponding stored building Charge.

### Surviving Contributions

Remaining building stacks retain their:

- Original contributor.
- Damage Category.
- Stored Charge.
- Resolved critical contributions.
- Application timestamp.
- Remaining applicable shared duration.

### Milestone Independence

Cleansing does not itself trigger:

- Third-stack stun.
- Static Charge.
- Lightning Discharge.
- New ordinary speed buff distribution.

See [[Status Cleansing]].

---

## 50. Completed Lightning Cleansing

The ordinary completed Lightning set possesses a specialized cleansing interaction.

### Completed Set Removal

When the completed Lightning set is cleansed:

- The completed set is removed entirely.
- Retained completed Discharge Charge is removed.
- Associated completed contribution records are removed.
- Completed-set combination availability is removed.

### No Constituent Restoration

Cleansing an ordinary completed Lightning set does not restore its previously consumed ordinary Lightning stacks.

This is distinct from cleansing a physical status combination that incorporated Lightning.

### Player Buff Preservation

Previously distributed ordinary Discharge buffs remain unaffected.

---

## 51. Simultaneous Building & Completed Set Cleansing

When limited Lightning cleansing occurs while both a completed set and ordinary building stacks exist:

- Remove the completed Lightning set entirely.
- Remove its retained Discharge Charge.
- Remove the oldest ordinary building stack through FIFO.
- Preserve the remaining ordinary building stacks and their stored properties.

### Illustrative Progression

| Completed Set | Building Stacks Before Cleansing | Remaining Building Stacks |
|---|---:|---:|
| Active | 0 | 0 |
| Active | 1 | 0 |
| Active | 2 | 1 |
| Active | 3 | 2 |
| Active | 4 | 3 |
| Active | 5 | 4 |

### Remaining Duration

Partial cleansing preserves the applicable remaining shared duration.

If no ordinary building or completed Lightning effects remain, the shared enemy-side Lightning timer ends.

### Player Buff Independence

Previously granted ordinary player-side buffs remain unaffected.

---

## 52. Complete Lightning Cleansing

Complete cleansing of ordinary enemy-side Lightning removes its applicable:

- Ordinary building stacks.
- Accumulated building Charge.
- Completed Lightning set.
- Retained completed Discharge Charge.
- Shared enemy-side expiration timer.

### Independent Crowd Control

Removing ordinary buildup or completed Charge does not automatically establish a rule for removing every independently timed stun or animation interruption.

Applicable crowd-control cleansing follows the corresponding cleansing mechanics.

### Player-Side Buffs

Cleansing enemy-side Lightning does not inherently cleanse ordinary player-side Discharge buffs.

### Historical Attribution

Previously earned applicable participation and contribution credit remain unchanged.

See [[Status Cleansing]].

---

## 53. Physical Combination Constituent Restoration

When a physical Lightning combination is cleansed, Lightning follows the universal physical combination constituent restoration framework.

### Remembered Lightning Records

The corresponding combination must preserve sufficient information about its six original contributing Lightning stacks.

This includes their original:

- Stored Charge values.
- Damage Categories.
- Resolved individual critical contributions.
- Contributor attribution.
- Application timestamps.

### Remembered Stack Reduction

Upon cleansing:

- Discard the three oldest remembered constituent stacks through FIFO.
- Preserve the three remaining remembered constituent stacks as eligible restoration candidates.

### Independently Accumulated Lightning

If independently accumulated ordinary Lightning building stacks exist within the current owning context:

- Compare eligible building stacks with the surviving remembered constituent stacks.
- Retain the three strongest eligible stacks.
- Apply ordinary weakest-value comparison priorities.

### Resulting State

- Exactly three ordinary Lightning stacks remain.
- The restored ordinary pool receives its default duration.
- Original retained stack properties remain preserved.
- The consumed completed Lightning set is not restored.
- Combination-specific effects are removed.

### Milestone Distinction

Restoration through cleansing does not itself trigger an ordinary third-stack stun.

### Additional Completed Sets

The exact interaction with any independently rebuilt completed Lightning set remains subject to individual combination cleansing review.

### Restoration Ownership

Only the current combination-owning context receives restored constituent statuses, provisionally.

Former participating ownership contexts do not receive additional restored stacks.

### Complete Entity Cleansing

Complete entity cleansing also removes restored ordinary Lightning stacks.

See [[Status Cleansing]] and [[Status Combinations]].

---

## 54. Multiplayer Ownership

### Solo Players

Independent solo players ordinarily maintain independent Lightning pools.

### Parties

Members of the same party contribute toward a shared Lightning pool against each enemy.

Shared properties include:

- Ordinary building stack progression.
- Accumulated building Charge.
- One ordinary completed Lightning set.
- Retained completed Discharge Charge.
- Shared enemy-side expiration timer.

### Individual Contributors

Every retained contribution preserves its original contributor attribution.

Party members collectively accumulate Charge without erasing individual contribution records.

### Independent Ownership Contexts

Independent players and parties retain separate Lightning pools.

They do not ordinarily replace or refresh another context's ordinary building or completed Lightning contributions.

### Player Buff Independence

Individual player-side speed buffs remain separate from the shared enemy-side ownership structure.

See [[Status Ownership]].

---

## 55. Enemy-Wide Crowd Control

Lightning crowd control affects the enemy universally.

### Overlapping Stuns

Independent applicable Lightning stuns overlap rather than adding their durations together.

The enemy remains stunned while at least one effective stun remains active.

### Overlapping Static Charge

Independent Static Charge interruptions do not add their durations together.

The affected animation remains subject to the applicable active interruption effects.

### Mixed Crowd Control

The exact resolution between overlapping:

- Stuns.
- Static Charge interruptions.
- Direct Freeze.
- Accumulated Freeze.
- Other action restrictions.

Remains subject to the general crowd-control implementation.

### Ownership Distinction

Enemy-wide crowd control does not merge independent Lightning pools or transfer their contributor attribution.

### Experimental Testing

Potential extended crowd-control chains involving multiple coordinated ownership contexts remain subject to early gameplay testing.

---

## 56. Ownership Changes

Party joining, leaving, merging and disbanding follow [[Status Ownership]].

### Retained Charge

Previously contributed Charge does not automatically disappear or transfer when its contributor changes parties.

### Previously Distributed Buffs

Players retain previously received ordinary Discharge buffs after changing parties.

### Completed Set Merging

Applicable completed Lightning retention follows universal completed-set ownership merge rules.

### Remaining Implementation

The interaction between:

- Merged ordinary building pools.
- Completed Lightning sets.
- Shared enemy-side timers.
- Individual contributor records.
- Player-side buff source tracking.

Remains subject to implementation review.

---

## 57. Contribution & Attribution

Lightning primarily generates utility rather than independent ordinary status DMG.

### Stored Contributions

Every retained Lightning stack preserves its original contributor.

Completed Discharge Charge retains the applicable original contribution distribution.

### Replacement Attribution

Stronger or equally strong completed Charge replacement updates future attribution associated with the retained completed contribution.

Weaker rejected completed Charge does not acquire attribution over the retained stronger contribution.

### Barrier Participation

Applicable Stability Barrier capacity consumed while preventing Lightning crowd control contributes toward combat participation.

### Utility Attribution

The exact attribution and weighting of:

- Ordinary successful Lightning applications.
- Effective crowd-control contributions.
- Distributed Discharge buffs.
- Barrier protection costs involving multiple contributors.

Remain subject to [[Participation and Loot]].

### Historical Attribution

Previously earned applicable participation credit remains preserved through replacement, cleansing and expiration.

### Aggro

Ordinary Lightning applications do not inherently generate additional status application aggro.

Actual applicable DMG follows ordinary aggro attribution.

See [[Status Ownership]], [[Status Damage]] and [[Targeting and Aggro]].

---

## 58. Contributor Absence & Enemy Transformation

### Contributor Absence

Existing Lightning contributions remain active when their originating contributor:

- Dies.
- Disconnects.
- Leaves the affected area.
- Changes parties.

Original stored Charge and contributor attribution remain preserved.

### Player Death

The deceased player's individual ordinary Discharge buff is removed.

Other players' ordinary Discharge buffs remain unaffected.

### Enemy Transformation

Enemy transformation without actual death does not inherently remove:

- Ordinary Lightning building stacks.
- Stored building Charge.
- Completed Lightning sets.
- Retained completed Discharge Charge.

Individual enemy mechanics may establish exceptions.

See [[Status Ownership]] and [[Status Duration]].

---

## 59. Recursive Status Applications

Ordinary Lightning-generated effects do not inherently perform additional ordinary Status Chance rolls.

### Ordinary Discharge

Ordinary Lightning Discharge does not automatically apply:

- Additional Lightning stacks.
- Other fundamental statuses.
- Additional ordinary on-hit effects.

### Additional Combat Interactions

Ordinary Lightning utility effects do not inherently generate:

- Stability refunds.
- Lifesteal.
- Other ordinary attack-triggered effects.

Explicitly established specialized and combination mechanics may introduce exceptions.

See [[Status Application]] and [[Status Damage]].

---

## 60. Invulnerability & Healing

### Invulnerability

Invulnerability does not inherently prevent ordinary Lightning accumulation.

Invulnerable enemies can still receive applicable Lightning crowd-control effects unless relevant resistance, immunity or individual restrictions prevent them.

Existing Lightning timers continue normally during invulnerability.

Eligible ordinary Discharge buffs remain available.

### Healing

Ordinary healing does not inherently remove ordinary Lightning buildup or completed Lightning effects.

Healing abilities possessing explicitly established cleansing effects may remove applicable Lightning contributions.

See [[Status Resistance]] and [[Status Cleansing]].

---

## 61. Natural Status Synergies

Lightning can interact with other statuses without forming an actual status combination.

### Ice & Freeze

Applicable Final Critical Chance Vulnerability from [[Ice]] can improve:

- Individual Charge application critical rolls.
- Lightning Discharge's independent critical roll.

Previously resolved critical Charge remains unchanged.

Applicable ownership restrictions of ordinary Ice critical Vulnerability remain relevant.

### Fire, Burn & Combustion

Discharge's Attack Speed and Animation Speed buffs can allow players to apply Fire stacks more frequently.

This can accelerate Heat accumulation and Combustion progression.

### Physical Statuses

Discharge's speed buff can accelerate applicable physical status applications.

Faster attacks can help maintain and progress:

- [[Slash]] and Laceration.
- [[Impact]] and Fracture.
- [[Puncture]] and Breach.

### DEF Reduction & Vulnerability

Applicable DEF reduction and DMG Vulnerability can improve actual incoming Lightning DMG.

They do not inherently increase stored electrical Charge.

### Combination Independence

These natural synergies do not require actual status combination activation.

See [[Status Damage]].

---

## 62. Lightning Status Combinations

Lightning can participate in compatible elemental and physical-elemental combinations.

### Elemental Combinations

| Elemental Partner | Combination |
|---|---|
| [[Fire]] | [[Arc Combustion]] |
| [[Ice]] | [[Shattering Voltage]] |
| [[Poison]] | [[Synaptic Overload]] |

### Physical Combinations

| Physical Partner | Required State | Combination |
|---|---|---|
| [[Slash]] | Laceration | [[Conductive Wounds]] |
| [[Impact]] | Fracture | [[Disruption]] |
| [[Puncture]] | Breach | [[Short Circuit]] |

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

## 63. Lightning Combination Eligibility

Eligible combinations take priority over ordinary sixth-stack Lightning Discharge.

### Completed Set Availability

An ordinary retained completed Lightning set remains available for eligible combinations while its shared enemy-side duration remains active.

### Ordinary Maintenance

Ordinary Lightning building applications can maintain the completed set's duration and corresponding combination availability.

### Complete Lightning DMG Resistance

Complete Lightning DMG Resistance does not inherently prevent completed-set combination eligibility.

### Stun Immunity

Stun Immunity does not inherently prevent eligible Lightning combinations.

### Individual Requirements

Individual combinations may establish additional:

- Completion requirements.
- Charge requirements.
- Resistance interactions.
- Immunity restrictions.
- Application restrictions.

See [[Status Combinations]].

---

## 64. Completed Charge Consumption Through Combinations

When an eligible combination consumes a completed Lightning set:

- The completed set is removed from ordinary Lightning.
- Its retained completed Charge is incorporated or consumed according to the individual combination.
- Ordinary completed-set combination availability ends.
- Previously distributed player-side Discharge buffs remain active for their remaining durations.

### Ordinary Building Stacks

Independently accumulated ordinary Lightning building stacks remain subject to the corresponding individual combination rules.

### Remembered Constituent Records

Physical Lightning combinations must retain sufficient information about their original contributing Lightning stacks to resolve potential cleansing.

### Ordinary Buff Distribution

Whether a combination replacing ordinary sixth-stack Discharge also distributes an ordinary or specialized speed buff is determined individually.

See [[Status Combinations]] and [[Status Cleansing]].

---

## 65. Lightning Combination Scaling

Individual Lightning combinations can reference applicable:

- Stored ordinary Charge.
- Retained completed Discharge Charge.
- Physical and magical Charge distribution.
- Resolved critical contributions.
- Original contributor attribution.
- Specialized progression.

### Fundamental Utility Distinction

Ordinary Lightning crowd-control durations do not inherently scale with stored Charge.

Individual combinations may use Charge to calculate:

- Combination DMG.
- Specialized speed buffs.
- Crowd-control properties.
- Stability Barrier protection costs.
- Other individually established effects.

No universal scaling formula exists for all Lightning combinations.

---

## 66. Elemental Combination Ownership

Lightning's elemental combinations follow the universal elemental combination ownership framework.

### Independent Instances

Independent ownership contexts can maintain their own eligible instances of the same elemental Lightning combination.

### Replacement & Refreshing

Completed-effect retention follows universal replacement and refreshing rules unless the individual combination establishes an exception.

### Ordinary Lightning Interaction

Each individual combination determines whether ordinary Lightning can:

- Accumulate independently.
- Maintain completed Charge.
- Contribute additional stored Charge.
- Extend duration.
- Trigger additional effects.

See [[Status Combinations]] and [[Status Ownership]].

---

## 67. Physical Combination Ownership

Lightning's physical combinations follow the universal physical combination ownership framework.

### Enemy-Wide Instances

Only one retained active instance of each individual physical Lightning combination can exist against the same enemy.

### Physical Ownership Restriction

An ownership context can ordinarily own only one active physical combination of the corresponding physical status family.

### Participation

Eligible independent ownership contexts can contribute according to applicable physical combination participation restrictions.

Participation does not automatically transfer ownership.

### Distinction

Lightning does not establish an additional physical combination ownership category.

Its physical combinations inherit the corresponding Slash, Impact or Puncture restrictions.

See [[Status Combinations]] and [[Status Ownership]].

---

## 68. Individual Combination Rules

Individual Lightning combinations determine their applicable:

- Ordinary Charge consumption or preservation.
- Completed Charge consumption or preservation.
- Ordinary building stack consumption or preservation.
- Physical and magical Charge interactions.
- Ordinary Discharge buff interactions.
- Specialized speed buffs.
- Critical strike behavior.
- Crowd-control effects.
- Stability Barrier protection costs.
- Applicable duration.
- Duration extensions.
- Additional Lightning applications.
- Specialized progression.
- Cleansing behavior.
- Expiration effects.
- Lingering phases.

### Ordinary Lightning Distinction

Individual combinations do not automatically inherit every ordinary Lightning Discharge mechanic.

Explicit individually established mechanics determine the applicable interactions and exceptions.

See [[Status Combinations]].

---

## 69. World Stabilization Interactions

Lightning does not possess an ordinary physical World Stabilization category.

### Physical Lightning Combinations

Applicable World Stabilization belongs to the corresponding physical constituent:

- Conductive Wounds: Slash Stabilization.
- Disruption: Impact Stabilization.
- Short Circuit: Puncture Stabilization.

### Ordinary Lightning

An applicable physical stabilization restriction does not inherently prevent:

- Ordinary Lightning applications.
- Electrical Charge accumulation.
- Third-stack stun.
- Static Charge interruptions.
- Ordinary Lightning Discharge.
- Completed Lightning set retention.
- Eligible ordinary speed buff distribution.
- Eligible elemental combinations.

### Restricted Physical Combinations

Applicable World Stabilization can prevent activation of the corresponding physical Lightning combination.

Individual combinations determine their applicable stabilization timing and duration.

### Cleansing

Cleansing a physical Lightning combination does not trigger a new World Stabilization restriction.

Existing applicable stabilization restrictions remain unaffected.

See [[World Stabilization]].

---

## 70. Visual Representation

### Ordinary Lightning

Visual representation should communicate:

- Current ordinary building stack count.
- Remaining shared enemy-side duration.
- Electrical Charge accumulation.
- Applicable milestone progression.

### Third-Stack Stun

The third-stack stun should communicate its temporary action cancellation and movement restriction.

### Static Charge

Static Charge must remain visually distinguishable from ordinary stuns.

Its representation should communicate that the affected animation is temporarily paused rather than canceled.

### Lightning Discharge

Lightning Discharge should communicate:

- Electrical energy release.
- Sixth-stack stun.
- Eligible player-side buff distribution.
- Completed Lightning set activation.

### Completed Lightning Set

The completed set is represented through a highlighted completed Lightning indicator.

### Parallel Building

The completed Lightning indicator and ordinary building stack indicator must remain distinguishable while both are active.

### Player Buffs

Individual Discharge buff representation should communicate:

- Active buff.
- Applicable buff strength.
- Remaining individual duration.
- Replacement or refreshing where appropriate.

### Stability Barrier Feedback

Applicable visuals should communicate when a Barrier prevents Lightning crowd control and consumes capacity.

### Remaining Visual Development

- Ordinary Lightning icon.
- Completed Lightning icon.
- Electrical Charge representation.
- Physical and magical distribution where relevant.
- Static Charge interruption VFX.
- Lightning Discharge VFX.
- Speed buff VFX.
- Stronger completed Charge replacement feedback.
- Individual buff indicators.
- Shared duration representation.
- Ownership-context indicators.
- Cleansing feedback.

See [[Status Visuals]].

---

## 71. Lore

Lightning represents accumulating electrical energy within an affected entity.

Repeated applications build toward temporary electrical disruption.

The third-stack milestone disrupts the entity sufficiently to cancel its current actions.

Static Charge temporarily interrupts ongoing actions without completely removing their underlying attacks.

Lightning Discharge releases accumulated electrical energy.

The responsible players benefit from the released energy through increased combat and movement speed.

An enemy's ability to resist electricity does not inherently reduce the electrical energy available to the players.

Continued Lightning applications maintain the completed electrical state.

Unlike physical structural damage, accumulated Lightning disappears simultaneously when its shared duration expires.

---

## 72. Current Parameter Overview

| Parameter | Current Value | Classification |
|---|---|---|
| Maximum ordinary building stacks | 6 | Established |
| First stun threshold | 3 stacks | Established |
| Static Charge thresholds | 4 and 5 stacks | Established |
| Lightning Discharge threshold | 6 stacks | Established |
| Shared enemy-side duration | 5 seconds | Provisional |
| Third-stack stun duration | 0.5 seconds | Provisional |
| Fourth-stack interruption duration | Undetermined | Balancing |
| Fifth-stack interruption duration | Longer than fourth-stack interruption | Established relationship |
| Discharge stun duration | 1 second | Provisional |
| Discharge buff duration | 5 seconds | Provisional |
| Discharge buff radius | 5 meters | Provisional |
| Speed scaling coefficient | 0.005% per Charge | Provisional |
| Speed bonus calculation | Multiplicative | Established |
| Minimum guaranteed speed bonus | None | Current design |
| Maximum speed bonus | Undetermined | Balancing |
| Maximum ordinary completed sets per ownership context per enemy | 1 | Established |
| Maximum ordinary Discharge buffs per player | 1 | Established |
| Stored Damage Category per stack | Retained | Established |
| Ordinary utility strength influenced by Charge distribution | No | Established |
| Independent Charge critical rolls | Yes | Established |
| Independent Discharge critical roll | Yes | Established |
| Stronger completed Charge | Replace | Established |
| Equal completed Charge | Replace | Established |
| Weaker completed Charge | Refresh only | Established |
| Strongest individual buff retention | Yes | Established |
| Ordinary stun base Barrier cost | 50% | Provisional |
| Static Charge base Barrier cost | 0% | Provisional |
| Stored Charge Barrier coefficient | 0.000005 | Provisional |
| Maximum unadjusted Barrier protection cost | 100% | Provisional |
| Natural Lightning expiration | Simultaneous | Established |
| Limited ordinary building cleansing | FIFO | Established |
| Ordinary completed-set cleansing | Complete removal | Established |

---

## 73. Special Rules & Exceptions

Lightning possesses the following established individual mechanics:

- Ordinary Lightning stacks accumulate pre-mitigation electrical Charge.
- Ordinary Lightning stacks do not provide additional DMG per hit.
- Individual Charge applications independently roll for critical strikes.
- Resolved critical DMG is incorporated directly into stored Charge.
- Every retained Lightning stack preserves its physical or magical Damage Category.
- Ordinary Lightning utility remains independent of the physical and magical Charge distribution.
- Reaching three ordinary stacks triggers an ordinary stun.
- Reaching four and five ordinary stacks triggers individual Static Charge interruptions.
- Static Charge pauses applicable animations without canceling their underlying actions.
- The fifth-stack interruption lasts longer than the fourth-stack interruption.
- Ordinary six-stack completion triggers Lightning Discharge unless an eligible combination takes priority.
- Lightning Discharge independently rolls for a critical strike.
- Lightning Discharge consumes its ordinary building stacks and retains a completed Charge contribution.
- A completed set and new ordinary building stacks can coexist.
- Stronger or equally strong completed Charge replaces the existing contribution.
- Weaker completed Charge refreshes duration without replacing stored values.
- The strongest retained completed Charge determines newly distributed ordinary speed buff strength.
- Individual players retain their strongest ordinary Discharge buff.
- Ordinary Discharge speed buffs apply multiplicatively.
- The triggering player receives the ordinary buff regardless of distance from the affected enemy.
- Other eligible party members receive the buff within its applicable radius.
- Ordinary Discharge buffs do not reduce ability cooldown durations.
- Player-side buff timers are independent of enemy-side Lightning timers.
- Ordinary Lightning applications can maintain completed Charge without maintaining player-side buffs.
- Removing completed Lightning does not prematurely remove previously distributed player buffs.
- Player death removes the deceased player's ordinary Discharge buff.
- Lightning DMG Resistance reduces applicable crowd-control durations without reducing stored Charge.
- Stun Immunity does not inherently prevent Static Charge interruptions.
- Preventing Lightning crowd control does not inherently prevent eligible speed buff distribution.
- Completely Lightning-resistant enemies can retain ordinary completed Lightning sets.
- Stability Barrier protection costs reference applicable accumulated Charge.
- Ordinary stuns possess a provisional fixed base Barrier protection cost.
- Static Charge possesses no fixed base Barrier protection cost.
- Ordinary Lightning building stacks and completed Charge share an enemy-side expiration timer.
- Ordinary Lightning expires simultaneously rather than following gradual natural decay.
- Cleansing an ordinary completed Lightning set removes it entirely without restoring its consumed stacks.
- Cleansing a completed set alongside ordinary building stacks also removes the oldest ordinary building stack.

Explicit individual combination and weapon mechanics may establish further exceptions.

---

## Remaining Development

### Numerical Balancing

- Exact individual Charge scaling formula.
- Final ordinary shared enemy-side duration.
- Final ordinary Discharge buff duration.
- Final Discharge buff radius.
- Final speed scaling coefficient.
- Potential maximum speed bonus.
- Final Attack Speed and Animation Speed interaction.
- Final Movement Speed scaling.
- Exact fourth-stack Static Charge interruption duration.
- Exact fifth-stack Static Charge interruption duration.
- Final ordinary stun durations.
- Final proportional resistance scaling.
- Negative Lightning DMG Resistance interactions.

See [[Status Balancing]].

### Experimental Mechanics

- Maintaining exceptionally powerful completed Discharge Charge through weaker applications.
- Maintaining exceptionally powerful individual speed buffs.
- High-DMG Lightning builds.
- Multiple layers of critical scaling.
- Interactions with accelerated ability animations.
- Potential duplicate animation acceleration.
- Crowd-control chains involving independent parties.
- Interactions with Ice's Final Critical Chance Vulnerability.
- Extremely high speed values and combat readability.

### Stability Barrier Development

- Final ordinary Lightning protection formulas.
- Incorporating crowd-control duration into protection costs.
- Resistance adjustment and rounding.
- Zero-cost Static Charge protection.
- Final maximum effective protection cost.
- Insufficient Barrier capacity resolution.
- Simultaneous Barrier destruction and crowd-control resolution.
- Contribution attribution for Barrier capacity consumption.
- General Barrier capacity and generation mechanics.

### Crowd-Control Implementation

- Multiple Lightning applications crossing several milestones within one damage instance.
- Exact simultaneous milestone resolution.
- Exact overlapping stun and Static Charge behavior.
- Static Charge interaction with direct and accumulated Freeze.
- Dynamic crowd-control timer calculation.
- Applicable crowd-control cleansing behavior.

### Ownership & Contributions

- Completed Lightning merge behavior.
- Shared timer behavior during exceptional ownership transitions.
- Individual contributor attribution for non-damaging utility.
- Universal successful status application contribution credit.
- Buff distribution contribution weighting.
- Companion buff eligibility.
- Companion triggering-source resolution.
- Critical attribute source for party-generated Discharge rolls.

### Combination Development

- Reconcile Arc Combustion with updated Charge retention.
- Reconcile Shattering Voltage with updated Damage Category storage.
- Reconcile Synaptic Overload with updated ownership and resistance.
- Reconcile Conductive Wounds with updated contribution and cleansing mechanics.
- Reconcile Disruption with updated physical combination ownership.
- Reconcile Short Circuit with updated Charge retention and Barrier mechanics.
- Establish combination-specific Charge and buff interactions.
- Establish combination-specific crowd-control and Barrier protection costs.
- Resolve cleansing interactions involving independently rebuilt completed Lightning sets.

See [[Status Consolidation]].

### Visual Development

- Ordinary Lightning stack indicators.
- Stored Charge representation.
- Highlighted completed Lightning indicator.
- Separate ordinary building indicator.
- Static Charge interruption VFX.
- Lightning Discharge VFX.
- Individual speed buff indicators.
- Buff strength representation.
- Stability Barrier protection feedback.
- Ownership-context indicators.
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
- [[Impact]]
- [[Puncture]]

### Other Fundamental Elemental Statuses

- [[Fire]]
- [[Ice]]
- [[Poison]]

### Elemental Lightning Combinations

- [[Arc Combustion]]
- [[Shattering Voltage]]
- [[Synaptic Overload]]

### Physical Lightning Combinations

- [[Conductive Wounds]]
- [[Disruption]]
- [[Short Circuit]]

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