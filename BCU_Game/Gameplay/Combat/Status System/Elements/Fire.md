# Fire, Burn & Combustion

**Identity:** Heat accumulation, sustained burning and explosive propagation  
**Status Family:** Elemental  
**Damage Type:** Fire  
**Damage Categories:** Physical and Magical  
**Maximum Ordinary Stacks:** 6  
**Base Stack Duration:** 5 seconds (provisional)  
**Third-Stack Payoff:** Burn  
**Sixth-Stack Payoff:** Combustion

---

## Overview

Fire represents the accumulation of thermal energy within an affected entity.

Every successful Fire stack introduces individually calculated Heat.

Reaching three Fire stacks ignites the accumulated Heat through Burn.

Reaching six Fire stacks releases the accumulated Heat through Combustion unless an eligible status combination takes priority.

Fire specializes in:

- Accumulated offensive potential.
- Sustained DoT.
- Immediate AoE DMG.
- Recursive Heat propagation.
- Maintaining powerful stored contributions.

---

## 1. Fire Core Mechanics

- Fire represents the accumulation of Heat.
- Every successfully retained Fire stack stores an individually calculated amount of potential Heat DMG.
- Fire exists in two Damage Categories:
    - Physical Fire.
    - Magical Fire.
- Physical Fire stores physical Heat.
- Magical Fire stores magical Heat.
- Both Damage Categories belong to the same status.
- Physical and magical Fire share the same six-stack threshold within their ownership context.
- Individual stacks possess exactly one Damage Category.
- Hybrid stacks do not exist.
- Ordinary Fire stacks do not provide additional DMG per hit.
- Accumulated Heat contributes toward Burn and Combustion.
- Heat storage is independent of target-side mitigation and Vulnerability.

See [[Status Application]] and [[Status Stacking]].

---

## 2. Status Application

Fire follows the universal status application mechanics.

### Application Sources

Fire can originate from:

- Ordinary attacks.
- Abilities.
- Explicitly guaranteed applications.
- Weapon-specific mechanics.
- Individually established secondary status effects.

### Application Properties

- Physical and magical Fire share the corresponding Fire Chance.
- Individual Damage Categories are determined through the universal application rules.
- Multiple Fire stacks can be applied through a single damage instance.
- Each successfully applied stack receives its own calculated Heat contribution.
- Multiple applications resolve their progression thresholds sequentially.

### Propagated Heat

Combustion propagation does not constitute an ordinary Fire stack application.

Its specialized Heat propagation follows the individual mechanics established within this note.

See [[Status Application]], [[Status Resistance]] and [[Status Spreading]].

---

## 3. Individual Heat Strength

Each Fire stack stores an individually calculated amount of potential Heat DMG.

### Calculation Properties

Stored Heat references:

- Corresponding non-critical originating Fire DMG.
- Applicable offensive properties.
- Individual Heat scaling.
- The Heat application's independent critical strike result.

### Calculation Order

1. Reference the corresponding non-critical originating Fire DMG before target-side mitigation.
2. Resolve the Heat application's independent critical strike.
3. Calculate the resulting Heat contribution using applicable offensive properties and Heat scaling.
4. Store the resulting Heat value.

The exact Heat scaling formula remains undecided.

### Excluded Target Properties

The following do not influence stored Heat:

- Physical DEF.
- Magical DEF.
- Fire DMG Resistance.
- DMG Vulnerability.
- Stability Barrier mitigation.
- Other target-side DMG mitigation.

These properties are considered when accumulated Heat generates actual incoming DMG.

See [[Status Damage]].

---

## 4. Stored Heat Properties

Each ordinary Fire stack remembers its applicable:

- Original contributor.
- Ownership context.
- Damage Category.
- Originating offensive DMG.
- Final calculated Heat value.
- Application timestamp.
- Additional explicitly established source properties.

### Stored Offensive Independence

Stored Heat is not recalculated when:

- The originating player's offensive attributes change.
- The affected entity's DEF changes.
- The affected entity's Fire DMG Resistance changes.
- The affected entity's Vulnerability changes.
- The shared Fire duration refreshes.

Previously calculated critical DMG remains incorporated into stored Heat.

Original contributor attribution remains preserved through applicable ownership changes.

See [[Status Ownership]] and [[Status Damage]].

---

## 5. Critical Heat

Every Heat application independently rolls for a critical strike.

### Independent Critical Applications

- Heat does not inherit the critical strike result of the originating attack.
- Multiple Fire stacks originating from one attack roll independently.
- Fire applications against different enemies roll independently.
- The originating attack's critical multiplier is excluded from the initial Heat calculation.

### Stored Critical DMG

The resulting critical DMG is stored directly within the calculated Heat value.

Critical multipliers do not need to be reapplied when referencing that stored Heat.

### Subsequent Payoff Critical Strikes

Burn and Combustion can independently critically strike using accumulated Heat that already contains critical contributions.

This creates multiple applicable critical layers without repeatedly applying previously resolved critical multipliers.

See [[Critical Hits]] and [[Status Damage]].

---

## 6. Accumulated Heat

The total available Heat within an ownership context consists of:

- Heat stored within ordinary Fire stacks.
- Remembered Heat originating from surrounding Combustions.

Both sources contribute toward applicable Burn and Combustion calculations.

### Ordinary Heat

Ordinary Heat:

- Belongs to individual Fire stacks.
- Contributes toward Fire stack progression.
- Preserves its individual Damage Category.
- Preserves its original contributor attribution.

### Propagated Heat

Propagated Heat:

- Exists alongside ordinary Fire stacks.
- Does not count toward Fire stack thresholds.
- Can exist without ordinary Fire stacks.
- Preserves its physical and magical distribution.
- Preserves its original contribution distribution.

### Burn Distinction

Active Burn represents an independently calculated damage effect derived from accumulated Heat.

Active Burn DMG is not automatically added back into the available Heat pool.

---

## 7. Fire Stack Progression

| Ordinary Stacks | Effect |
|---|---|
| 0 | No ordinary Fire stacks |
| 1–2 | Heat accumulation |
| 3 | Heat accumulation and ordinary Burn activation |
| 4–5 | Continued Heat accumulation and Burn maintenance |
| 6 | Combustion or eligible status combination |

### Threshold Resolution

- Every retained ordinary stack contributes its Heat.
- The third stack contributes its Heat before ordinary Burn activates.
- The sixth stack contributes its Heat before Combustion or an eligible combination resolves.
- Multiple stacks originating from one damage instance resolve their thresholds sequentially.
- Ordinary Burn and Combustion can activate through the same originating damage instance.

### Combination Priority

Eligible status combinations take priority over ordinary sixth-stack Combustion.

Applicable universal combination priority rules determine which eligible combination activates.

See [[Status Combinations]].

---

## 8. Ordinary Stack Retention

Fire follows universal weakest-value replacement whenever an applicable mechanic retains a full ordinary Fire pool.

### Replacement Priority

Eligible ordinary Fire stacks are compared according to:

1. Stored Heat strength.
2. Applicable stored offensive DMG.
3. Application timestamp when preceding values are equal.

Previously resolved critical DMG remains included in stored Heat.

### Ordinary Sixth-Stack Resolution

Ordinary Fire normally resolves its sixth-stack payoff immediately.

Consequently, a persistent full ordinary Fire pool is not part of Fire's ordinary lifecycle.

Individual combinations or specialized mechanics may establish exceptions.

### Failed Applications

Failed or prevented applications do not:

- Introduce ordinary Heat.
- Advance Fire stack progression.
- Refresh the shared Fire duration.
- Trigger ordinary Fire payoffs.

See [[Status Stacking]] and [[Status Application]].

---

## 9. Burn

Burn is Fire's sustained DoT payoff.

### Core Mechanics

- Ordinary Burn activates upon reaching three ordinary Fire stacks.
- Burn calculates its strength from applicable accumulated Heat.
- Burn preserves the physical and magical distribution of its contributing Heat.
- Burn can contain both physical and magical DMG components.
- Burn does not count toward ordinary Fire stack progression.
- Burn can exist without ordinary Fire stacks.
- Each ownership context maintains one active ordinary Burn effect per enemy.

### Burn Sources

Ordinary Fire mechanics can generate Burn through:

- Third-stack ignition.
- Primary-target Combustion.
- Secondary-target Combustion propagation.

Individual combinations may generate additional specialized burning effects.

Their interactions with ordinary Burn are determined individually.

---

## 10. Ordinary Burn Activation

Reaching three ordinary Fire stacks triggers ordinary Burn.

### Contributing Heat

Ordinary Burn references:

- Heat from all three contributing ordinary Fire stacks.
- Applicable remembered propagated Heat.

The third Fire stack contributes its Heat before Burn strength is calculated.

### Critical Strike

Ordinary Burn performs one additional independent critical strike roll upon activation.

Previously resolved critical Heat remains incorporated into the accumulated Heat.

### Stored Burn Strength

The resulting calculated Burn strength is stored.

Ordinary Fire applications beyond the ignition threshold refresh the existing Burn without automatically recalculating its stored DMG.

### Existing Burn

If Burn is already active when another ordinary Burn is generated, the incoming effect follows the strongest Burn retention rules.

---

## 11. Combustion Burn

Combustion generates a stronger version of Burn through its individually established scaling.

### Contributing Heat

Combustion Burn references:

- Heat from all six ordinary Fire stacks.
- Applicable remembered propagated Heat.

### Critical Strike

Combustion's shared critical strike result also affects its resulting Burn.

Combustion Burn does not perform an additional independent Burn critical roll on top of the Combustion critical result.

### Independent Existence

Combustion Burn:

- Does not require remaining ordinary Fire stacks.
- Remains active after Combustion consumes accumulated Heat.
- Can be maintained by subsequent ordinary Fire applications.
- Can remain active while ordinary Fire buildup restarts from zero.

### Relative Strength

Combustion Burn uses its stronger payoff scaling.

However, whether a particular incoming Combustion Burn replaces an existing Burn depends on their actual calculated stored strengths.

The Combustion origin alone does not guarantee replacement.

---

## 12. Strongest Burn Retention

Each ownership context maintains one active ordinary Burn per enemy.

Multiple ordinary Burn effects from the same ownership context do not independently accumulate.

### Strength Comparison

Burn strength comparisons reference calculated stored offensive DMG before target-side mitigation.

Applicable critical contributions remain included.

Physical and magical components are evaluated as part of the complete incoming Burn effect.

### Stronger Incoming Burn

A stronger incoming Burn:

- Replaces the existing Burn.
- Introduces its newly calculated stored DMG.
- Introduces its physical and magical distribution.
- Introduces its contributor attribution.
- Refreshes the eligible shared duration.
- Preserves the existing Burn tick schedule.

### Equally Strong Incoming Burn

An equally strong incoming Burn:

- Replaces the existing Burn.
- Introduces its own stored properties.
- Updates future contributor attribution.
- Refreshes the eligible shared duration.
- Preserves the existing Burn tick schedule.

### Weaker Incoming Burn

A weaker incoming Burn:

- Does not replace the retained Burn.
- Does not reduce retained Burn strength.
- Does not replace retained contributor attribution.
- Refreshes the eligible shared duration.
- Preserves the existing Burn tick schedule.

### Ordinary Fire Applications

Ordinary Fire applications can refresh an existing Burn without generating a new Burn strength calculation.

### Historical Attribution

Replacing Burn does not modify previously earned DMG attribution, aggro or participation credit.

The strongest retained Burn can therefore be maintained throughout multiple Combustion cycles.

See [[Status Stacking]], [[Status Duration]] and [[Status Ownership]].

---

## 13. Burn DMG Calculation

Burn preserves its calculated offensive properties upon creation.

### Stored Properties

An active Burn retains its applicable:

- Physical DMG component.
- Magical DMG component.
- Resolved critical contributions.
- Original contributing Heat records where required.
- Contributor distribution.
- Originating Burn type.
- Relevant cleansing information.

### Dynamic Target Properties

Every Burn tick dynamically references:

- Corresponding physical or magical DEF.
- Fire DMG Resistance.
- Corresponding DMG Vulnerability.
- Applicable DMG Immunity.
- Stability Barrier interactions.
- Other applicable target-side modifiers.

### DEF Interaction

Unlike [[Slash]], Burn does not inherently ignore corresponding DEF.

Applicable DEF calculations follow the universal aggregated damage rules.

See [[Status Damage]] and [[Damage Calculation]].

---

## 14. Burn Critical Scaling

Burn can benefit from two primary critical layers.

### First Layer — Heat

Individual Heat applications can independently critically strike.

Their resulting calculated critical values become part of the accumulated Heat.

### Second Layer — Payoff

Ordinary Burn performs its own independent payoff critical strike.

Combustion Burn instead uses the corresponding Combustion critical result.

### Stored Result

The resulting calculated Burn DMG is stored.

Previously resolved critical multipliers are not reapplied during later ticks.

### Recursive Heat

Propagated Heat may already contain critical contributions from earlier Combustions.

Consequently, recursive propagation can introduce additional inherited critical scaling before subsequent Burn or Combustion payoff critical calculations.

### Tick Critical Strikes

Individual Burn ticks do not roll for critical strikes again.

See [[Critical Hits]] and [[Status Damage]].

---

## 15. Shared Burn Tick Timer

Each independent ownership context maintains its own active Burn tick timer.

### Shared Components

- Physical and magical Burn components share the same tick timer.
- Their actual DMG calculations remain independent.
- Contributor attribution remains individually preserved.

### Initial Activation

When no Burn is currently active:

- A newly generated Burn establishes a new tick timer.
- The first DoT tick occurs after the first applicable tick interval.
- Initial Burn activation does not immediately generate an ordinary DoT tick.

Combustion's immediate burst DMG remains separate from Burn's scheduled damage events.

---

## 16. Burn Tick Timer Preservation

Burn explicitly preserves its existing DoT tick schedule when refreshed or replaced.

This is an individual exception to the universal completed DoT replacement rule.

### Preserved Tick Schedule

The Burn tick timer is not reset by:

- Ordinary Fire applications.
- Duration refreshing.
- Replacement with a stronger ordinary Burn.
- Replacement with an equally strong ordinary Burn.
- Replacement with a stronger Combustion Burn.
- Replacement with an equally strong Combustion Burn.
- Refreshing through a weaker Burn.
- Combustion propagation while Burn is already active.
- Partial cleansing that preserves the active Burn.

### Replacement Resolution

When a stronger or equally strong Burn replaces the active Burn, the next scheduled tick uses the newly retained Burn properties.

### Duration Distinction

The shared Fire expiration timer and the Burn tick timer remain separate.

Refreshing Fire's shared duration does not reset Burn's scheduled damage events.

### Complete Removal

If Burn is completely removed or expires:

- Its existing tick schedule ends.
- A subsequent newly activated Burn establishes a new tick timer.

---

## 17. Burn Tick Timing Example

Assume a provisional Burn tick interval of one second for illustration.

### Initial Burn

- Ordinary Burn activates at 0.0 seconds.
- Its first scheduled tick occurs at 1.0 seconds.

### Combustion Replacement

Combustion occurs at 1.5 seconds and generates a stronger Burn.

- Immediate Combustion DMG resolves separately.
- The stronger Combustion Burn replaces the existing Burn.
- The existing Burn tick schedule remains preserved.
- The next Burn tick occurs at 2.0 seconds.
- Subsequent ticks occur at 3.0 seconds, 4.0 seconds and so forth while Burn remains active.

The next tick does not move to 2.5 seconds.

### Design Intent

Frequent Combustion activation should not repeatedly postpone ongoing Burn DMG.

A stronger Burn can therefore contribute to an existing scheduled damage event shortly after replacement.

The one-second interval used in this example is illustrative and does not establish Fire's final tick interval.

---

## 18. Burn Tick Resolution

During each scheduled Burn damage event:

1. Reference the currently retained Burn.
2. Determine its stored physical and magical components.
3. Resolve applicable dynamic target-side modifiers.
4. Resolve applicable Stability Barrier and HP DMG.
5. Distribute actual DMG attribution according to the retained contribution records.

### Aggregated Mitigation

Physical Burn contributions are aggregated separately from magical Burn contributions.

Corresponding flat DEF is not independently applied to every individual contributing Heat record.

### Simultaneous Expiration

If a scheduled Burn tick and shared Fire expiration occur simultaneously, the scheduled tick resolves before expiration.

### Remaining Development

The exact Burn tick interval remains undecided.

See [[Status Duration]] and [[Status Damage]].

---

## 19. Combustion

Combustion is Fire's ordinary sixth-stack payoff.

### Activation

Reaching six ordinary Fire stacks triggers Combustion unless an eligible status combination takes priority.

### Contributing Heat

Combustion references:

- Heat stored within all six ordinary Fire stacks.
- Applicable remembered propagated Heat.

The sixth ordinary Fire stack contributes its calculated Heat before Combustion resolves.

### Effects

Combustion:

- Deals immediate AoE Fire DMG.
- Generates Burn on affected enemies.
- Propagates Heat to eligible secondary enemies.
- Preserves applicable physical and magical Heat distribution.
- Preserves original contributor attribution.

### Consumption

Ordinary Combustion consumes:

- All six ordinary Fire stacks.
- All Heat stored within those stacks.
- The triggering ownership context's remembered propagated Heat.

The resulting retained Burn remains active independently.

New ordinary Fire buildup can begin immediately afterward.

---

## 20. Combustion Center

The primary target's position at the moment of activation determines the explosion's center.

### Primary Target

The primary target receives the full calculated ordinary Combustion effect before its own target-side mitigation.

### Secondary Targets

Eligible surrounding enemies receive reduced Combustion effects according to their distance from the center.

### Outgoing Strength

The primary target's defenses, resistance and Vulnerability do not determine the outgoing explosion strength.

Each affected enemy independently resolves its received damage.

A completely Fire-resistant primary target can therefore serve as an effective Combustion center.

---

## 21. Combustion Critical Strike

Combustion performs one independent critical strike roll for the entire explosion.

### Shared Critical Result

The same critical result applies to:

- Immediate Combustion DMG.
- Resulting Combustion Burn.
- Propagated Heat.

Individual secondary enemies do not roll separate Combustion critical strikes.

### Previously Stored Critical Contributions

Critical DMG previously incorporated into accumulated Heat remains part of the outgoing strength.

Previously resolved critical multipliers are not separately reapplied.

### Future Propagation

The newly resolved Combustion critical result becomes part of the Heat propagated to secondary enemies.

That propagated Heat can subsequently contribute toward additional Combustions.

---

## 22. Combustion Damage Categories

Combustion preserves the physical and magical distribution of its accumulated Heat.

### Physical Heat

Physical Heat contributes toward:

- Physical Combustion DMG.
- Physical Combustion Burn.
- Physical propagated Heat.

### Magical Heat

Magical Heat contributes toward:

- Magical Combustion DMG.
- Magical Combustion Burn.
- Magical propagated Heat.

### Independent Calculations

Actual physical and magical damage components are resolved independently against applicable corresponding target-side properties.

Combustion does not convert accumulated Heat into a single Damage Category.

See [[Status Damage]].

---

## 23. Combustion AoE & Falloff

### Primary Target

The primary target receives:

- 100% of calculated Combustion DMG before mitigation.
- 100% of calculated Combustion Burn strength.

### Secondary Targets

Secondary enemies receive between 80% and 50% of applicable calculated Combustion effects.

- Maximum secondary-target strength: 80%.
- Minimum secondary-target strength: 50%.
- A secondary target standing directly at the explosion center still receives a maximum of 80%.
- A secondary target at the edge of the radius receives 50%.

### Provisional Linear Falloff

| Distance From Center | Effect Strength |
|---|---:|
| Primary target | 100% |
| Secondary target at center | 80% |
| 25% of radius | 72.5% |
| 50% of radius | 65% |
| 75% of radius | 57.5% |
| Edge of radius | 50% |

### Applicable Effects

The same applicable distance-based falloff affects:

- Immediate Combustion DMG.
- Combustion Burn strength.
- Stored propagated Heat.

### Remaining Development

The exact Combustion radius and final falloff curve remain subject to numerical balancing.

See [[Status Balancing]].

---

## 24. Individual Combustion Target Resolution

For each eligible affected enemy:

1. Determine the calculated outgoing Combustion strength.
2. Incorporate the shared Combustion critical result.
3. Determine the applicable distance-based falloff.
4. Calculate the resulting incoming damage components.
5. Calculate the resulting incoming Burn strength.
6. Calculate the applicable propagated Heat contribution.
7. Resolve actual incoming DMG using that enemy's target-side properties.
8. Resolve incoming Burn and propagated Heat retention.

### Target Independence

Each affected enemy independently mitigates its received actual DMG.

The mitigation of one affected enemy does not reduce another enemy's incoming Combustion effects.

### Stored Heat Independence

Target-side mitigation never reduces the stored propagated Heat contribution.

Applicable effect immunity and individually established propagation restrictions remain relevant.

See [[Status Damage]], [[Status Resistance]] and [[Status Spreading]].

---

## 25. Heat Propagation

When an eligible secondary enemy is affected by ordinary Combustion, it receives:

- Immediate Combustion DMG.
- An incoming Combustion Burn.
- An incoming remembered propagated Heat contribution.

### Ordinary Fire Stack Independence

Combustion propagation does not directly apply ordinary Fire stacks.

Existing ordinary Fire stacks remain intact.

Existing eligible shared Fire duration is refreshed.

### Retention

Incoming Burn follows the strongest Burn retention rules.

Incoming propagated Heat follows the strongest propagated Heat retention rules.

These two retention comparisons are resolved separately.

### Future Payoffs

Retained propagated Heat can contribute toward:

- Future ordinary Burn activation.
- Future Combustion.
- Individually established Fire combination mechanics.

---

## 26. Propagated Heat Storage

Propagated Heat exists alongside ordinary Fire stacks.

### Stored Properties

Propagated Heat retains its applicable:

- Original ownership context.
- Original contributors.
- Individual contribution distribution.
- Physical Heat component.
- Magical Heat component.
- Resolved Combustion critical contributions.
- Applied AoE falloff.
- Application timestamp.
- Additional individually established properties.

### Target-Side Independence

Propagated Heat is unaffected by:

- Primary-target DEF.
- Primary-target Fire DMG Resistance.
- Receiving-target DEF.
- Receiving-target Fire DMG Resistance.
- Target-side DMG Vulnerability.
- Stability Barrier mitigation.

### Stored Value

The retained propagated Heat value includes the applicable outgoing Combustion critical result and secondary-target falloff.

Subsequent recursive propagation references the currently retained value.

Earlier pre-falloff values are not restored during later propagation.

See [[Status Spreading]].

---

## 27. Strongest Propagated Heat Retention

Each ownership context maintains one remembered propagated Heat contribution per enemy.

Multiple propagated Heat contributions from the same ownership context do not independently accumulate.

### Stronger Incoming Propagated Heat

A stronger incoming contribution:

- Replaces the existing propagated Heat.
- Introduces its newly calculated stored value.
- Introduces its physical and magical distribution.
- Introduces its original contributor distribution.
- Receives a new application timestamp.
- Refreshes the eligible shared Fire duration.

### Equally Strong Incoming Propagated Heat

An equally strong incoming contribution:

- Replaces the existing propagated Heat.
- Introduces its own stored properties.
- Updates future contributor attribution.
- Receives a new application timestamp.
- Refreshes the eligible shared Fire duration.

### Weaker Incoming Propagated Heat

A weaker incoming contribution:

- Does not replace the retained propagated Heat.
- Does not reduce its stored value.
- Does not replace its contributor attribution.
- Refreshes the eligible shared Fire duration.

### Ordinary Fire Applications

Successful ordinary Fire applications refresh the remembered propagated Heat through the shared Fire duration.

### Comparison Basis

Propagated Heat comparisons reference calculated stored offensive Heat before target-side mitigation.

Applicable previously resolved critical contributions and propagation falloff remain included.

See [[Status Stacking]], [[Status Duration]] and [[Status Spreading]].

---

## 28. Propagated Heat Consumption

When an enemy triggers its own ordinary Combustion:

- Its six ordinary Fire stacks are consumed.
- All ordinary Heat contained within those stacks is consumed.
- Its retained propagated Heat is consumed.
- The combined Heat contributes toward the resulting Combustion and Burn.

### Ownership Restriction

Only the triggering ownership context's applicable accumulated Heat is consumed.

Independent ownership contexts retain their ordinary Fire pools and propagated Heat.

### Existing Burn

Existing Burn is not automatically removed by ordinary Combustion.

The resulting incoming Combustion Burn follows the strongest Burn retention rules.

### Individual Combinations

Individual Fire combinations determine their own applicable Heat consumption and preservation mechanics.

---

## 29. Recursive Heat Propagation

Recursive Heat propagation is intentionally permitted during early testing.

### Recursive Process

1. An enemy triggers Combustion.
2. Surrounding enemies receive propagated Heat.
3. A receiving enemy retains the propagated Heat.
4. Additional ordinary Fire applications accumulate new Heat.
5. The receiving enemy triggers its own Combustion.
6. Its combined accumulated Heat contributes toward further propagation.

### Potential Growth

Repeated Combustions can create increasingly powerful Heat propagation chains.

Each new Combustion may introduce:

- Additional ordinary Heat.
- Newly resolved critical contributions.
- Additional opportunities for recursive propagation.

### Current Limitations

- Secondary-target propagation is limited to 80–50% strength.
- Only the strongest propagated Heat contribution is retained per ownership context.
- Propagated Heat does not apply ordinary Fire stacks.
- Six ordinary Fire stacks remain necessary for ordinary Combustion.
- Propagated Heat expires with the shared Fire duration.
- Combustion consumes the triggering context's accumulated Heat.
- Recursive propagation uses currently retained values.

### Current Design

No dedicated recursive propagation cap is currently established.

Potential excessive growth remains an explicit testing and balancing consideration.

---

## 30. Recursive Propagation Ownership

Recursive Heat propagation retains the original contributor distribution.

### Ownership Context

Propagated Heat belongs to the ownership context responsible for the originating effect.

It does not automatically transfer into another ownership context because an original contributor changes parties.

### Contributor Absence

Existing autonomous propagation can continue according to the universal spreading rules even when an original contributor:

- Dies.
- Disconnects.
- Leaves the affected area.
- Changes parties.

### Disbanded Parties

Existing effects belonging to a disbanded party may continue autonomous propagation where permitted.

The disbanded ownership context cannot receive new ordinary applications from players who no longer belong to it.

### Historical Values

Recursive propagation references the currently retained Heat contributions and their original attribution.

See [[Status Spreading]] and [[Status Ownership]].

---

## 31. Shared Fire Duration

Each independent ownership context maintains one shared Fire expiration timer per enemy.

### Shared Effects

The following share this timer:

- Ordinary Fire stacks.
- Heat contained within ordinary Fire stacks.
- Active ordinary Burn.
- Remembered propagated Heat.

### Successful Ordinary Applications

Successful ordinary Fire applications refresh the eligible shared duration.

### Combustion Propagation

Combustion propagation refreshes the receiving enemy's eligible shared Fire duration for the originating ownership context.

### Duration Formula

**Resulting Duration = max(Current Remaining Duration, Incoming Duration)**

Duration refreshing does not inherently reduce a longer existing remaining duration.

### Independent Existence

Burn and propagated Heat can maintain the shared Fire timer even when no ordinary Fire stacks exist.

### Failed Applications

Failed or prevented ordinary Fire applications do not refresh the shared duration.

See [[Status Duration]].

---

## 32. Simultaneous Expiration

Unlike the fundamental physical statuses, Fire does not naturally decay one ordinary stack at a time.

When the shared Fire expiration timer ends:

- All remaining ordinary Fire stacks disappear simultaneously.
- All Heat contained within those stacks disappears.
- Remembered propagated Heat disappears.
- Active ordinary Burn expires.
- The associated Burn tick schedule ends.

### Final Damage Event

If a scheduled Burn damage event coincides with expiration, the scheduled damage event resolves first.

### Natural Expiration

Ordinary Fire expiration does not itself trigger physical World Stabilization.

Individual combinations determine their own expiration and applicable stabilization behavior.

---

## 33. Fire Status Lifecycle

### Initial Accumulation

Fire (1–2):

- Ordinary Heat accumulation.

### Ignition

Fire (3):

- Ordinary Heat accumulation.
- Ordinary Burn activation.

### Continued Accumulation

Fire (4–5):

- Additional ordinary Heat accumulation.
- Existing Burn maintenance.

### Sixth-Stack Payoff

Fire (6):

- Ordinary Combustion or an eligible status combination.

### Following Ordinary Combustion

- Ordinary Fire stacks are consumed.
- Accumulated Heat is consumed.
- The strongest eligible Burn remains active.
- New ordinary Fire buildup can begin immediately afterward.

### Expiration

Shared Fire expiration removes all remaining ordinary Fire-related effects belonging to that ownership context.

---

## 34. Ordinary Fire Cleansing

Ordinary Fire cleansing follows FIFO.

### Limited Cleansing

Limited cleansing removes the oldest applicable ordinary Fire stacks and their corresponding stored Heat.

### Remaining Properties

Surviving ordinary Fire stacks retain their:

- Stored Heat.
- Damage Category.
- Resolved critical contributions.
- Original contributor attribution.
- Application timestamps.

### Shared Duration

Partial cleansing preserves the remaining shared Fire duration where applicable.

### Critical Strike Preservation

Cleansing does not perform new critical strike rolls.

### Specialized Interactions

Fire possesses additional cleansing behavior involving:

- Ordinary Burn.
- Combustion Burn.
- Remembered propagated Heat.

These interactions follow the specialized cleansing rules established below.

See [[Status Cleansing]].

---

## 35. Ordinary Burn Cleansing

Ordinary Burn can be affected by cleansing of its contributing Heat.

### Contributing Heat Removal

When cleansing removes Heat that contributed toward the retained ordinary Burn:

- The corresponding contribution is removed from the applicable Burn calculation.
- Remaining Heat preserves its stored offensive properties.
- Burn strength is recalculated from the remaining applicable contributing Heat.
- Previously resolved applicable critical properties remain preserved.
- No new critical strike rolls occur.

### Unrelated Heat Removal

Removing ordinary Heat that did not contribute toward the retained Burn does not inherently require recalculation of that Burn's stored strength.

### Ignition Requirement

If cleansing reduces ordinary Fire below the three-stack ignition requirement, the associated ordinary Burn can be removed.

The precise implementation of this interaction remains subject to Fire's specialized cleansing review.

### Tick Schedule

If ordinary Burn remains active after cleansing, its existing tick schedule is preserved.

See [[Status Cleansing]] and [[Status Duration]].

---

## 36. Combustion Burn Cleansing

Combustion Burn possesses a specialized cleansing interaction with subsequently accumulated ordinary Fire.

### Older Combustion Burn

If older Combustion Burn exists alongside newer ordinary Fire stacks, a limited single-stack cleansing effect can remove:

- The oldest ordinary Fire stack.
- Its corresponding stored Heat.
- The older Combustion Burn.
- Associated older propagated Heat, where applicable.

### Example

An enemy possesses:

- Burn originating from an earlier Combustion.
- Remembered propagated Heat.
- Two subsequently applied ordinary Fire stacks.

A single-stack cleansing effect removes:

- The oldest ordinary Fire stack.
- Its corresponding stored Heat.
- The older propagated Heat.
- The associated Combustion Burn.

The newest ordinary Fire stack remains.

### Burn Timer Removal

If this interaction completely removes the active Burn, its existing tick schedule ends.

The remaining ordinary Fire pool preserves its applicable shared duration.

---

## 37. Cleansing Propagated Heat Without Ordinary Stacks

Ordinary Fire stacks are not required for cleansing active Fire-related effects.

If an ownership context possesses only:

- Remembered propagated Heat.
- Associated Burn.

A single-stack cleansing effect removes both.

### Resulting State

If no ordinary Fire-related effects remain:

- The shared Fire expiration timer ends.
- The Burn tick timer ends.

### Independent Ownership Contexts

Cleansing follows the universal rules governing independent status pools.

Other ownership contexts are affected only according to the applicable cleansing event.

See [[Status Cleansing]].

---

## 38. Complete Fire Cleansing

Complete cleansing of ordinary Fire removes the applicable:

- Ordinary Fire stacks.
- Heat contained within ordinary Fire stacks.
- Remembered propagated Heat.
- Ordinary Burn.
- Shared Fire expiration timer.
- Burn tick timer.

### Historical Attribution

Previously earned DMG attribution, aggro and participation credit remain unchanged.

### Combination Distinction

Fire incorporated into an active status combination follows the applicable combination cleansing rules.

See [[Status Cleansing]] and [[Status Combinations]].

---

## 39. Physical Combination Constituent Restoration

When a physical Fire combination is cleansed, Fire follows the universal physical combination constituent restoration framework.

### Remembered Ordinary Fire

The corresponding combination must preserve sufficient information about its six original ordinary Fire stacks.

Upon combination cleansing:

- Discard the three oldest remembered ordinary Fire stacks through FIFO.
- Retain the three surviving remembered Fire stacks as eligible restoration candidates.

### Independently Accumulated Fire

If independently accumulated ordinary Fire stacks exist within the current owning context:

- Compare those stacks with the surviving remembered Fire stacks.
- Retain the three strongest eligible stacks.
- Apply ordinary weakest-value comparison priorities.

### Resulting Ordinary Fire

- Exactly three ordinary Fire stacks remain.
- Their original stored Heat values remain preserved.
- Their Damage Categories remain preserved.
- Their contributor attribution remains preserved.
- Their application timestamps remain preserved.
- The resulting ordinary Fire pool receives its default duration.

### Specialized Fire Properties

Restoration of associated Burn and remembered propagated Heat must follow the corresponding combination's individually established cleansing interactions.

The exact interaction between three-stack restoration and ordinary Burn activation remains to be reconciled during individual combination review.

### Complete Entity Cleansing

Complete entity cleansing also removes restored ordinary Fire stacks.

See [[Status Cleansing]] and [[Status Combinations]].

---

## 40. Potential Heat & Actual DMG

Heat represents accumulated offensive potential.

Actual DMG represents the affected entity's response to that potential.

### Modifier Overview

| Modifier | Stored Heat | Actual Burn and Combustion DMG |
|---|---|---|
| Applicable critical DMG | Yes | Yes |
| Corresponding DEF | No | Yes |
| Fire DMG Resistance | No | Yes |
| Corresponding DMG Vulnerability | No | Yes |
| Combustion AoE falloff | Propagated Heat only | Yes |
| Stability Barrier mitigation | No | Applicable |

### General Principles

- The ability to withstand Heat does not reduce the amount of Heat stored.
- Target-side DEF does not influence ordinary or propagated Heat storage.
- Fire DMG Resistance does not influence ordinary or propagated Heat storage.
- Target-side DMG Vulnerability does not increase stored Heat.
- Applicable target-side modifiers affect actual damage resolution.

The previously established post-mitigation Heat storage and double-mitigation systems have been removed.

See [[Status Damage]].

---

## 41. Natural Status Synergies

Fire can interact with other statuses without forming an actual status combination.

### Impact & Fracture

- Corresponding DEF reduction improves applicable Burn and Combustion DMG.
- DEF reduction does not increase stored Heat.
- Changes to effective DEF dynamically affect subsequent Burn ticks.

### Puncture & Breach

- Corresponding DMG Vulnerability improves applicable Burn and Combustion DMG.
- DMG Vulnerability does not increase stored Heat.
- Breach's specialized Stability Barrier interactions remain independently defined.

### Ice & Freeze

Applicable Final Critical Chance Vulnerability from [[Ice]] can improve:

- Heat application critical rolls.
- Ordinary Burn activation critical rolls.
- Combustion activation critical rolls.

Previously resolved critical Heat and Burn values are not retroactively modified.

The exact ownership restrictions of these critical interactions follow [[Ice]] and its individually established mechanics.

### Combination Independence

These natural synergies do not require actual status combination activation.

See [[Status Damage]].

---

## 42. Multiplayer Ownership

### Solo Players

Independent solo players ordinarily maintain independent Fire pools.

### Parties

Members of the same party contribute toward a shared Fire pool on each enemy.

Shared properties include:

- Ordinary Fire stack progression.
- Accumulated ordinary Heat.
- One active ordinary Burn.
- One remembered propagated Heat contribution.
- Shared Fire expiration timer.
- Shared Burn tick timer.

### Individual Contributions

Every retained contribution preserves its original contributor attribution.

Party members collectively accumulate Heat without losing their individual contribution records.

### Independent Parties

Independent parties maintain separate:

- Ordinary Fire stacks.
- Accumulated Heat.
- Burn effects.
- Propagated Heat.
- Shared expiration timers.
- Burn tick schedules.

Applications from one ownership context do not ordinarily refresh another context's Fire pool.

### Party Changes

Party joining, leaving, merging and disbanding follow [[Status Ownership]].

The interaction between Fire's linked ordinary stacks, Burn, propagated Heat and shared timers during exceptional ownership merges remains an implementation review consideration.

---

## 43. Fire DMG Attribution

Burn and Combustion preserve the original contributing Heat distribution.

### Proportional Attribution

Actual generated DMG is attributed proportionally according to the applicable stored contribution records.

### Illustrative Example

Assuming all contributions possess equivalent applicable mitigation properties:

| Contributor | Stored Heat | Relative Contribution |
|---|---:|---:|
| Player A | 600 | 60% |
| Player B | 300 | 30% |
| Player C | 100 | 10% |
| Total | 1,000 | 100% |

### Damage Category Separation

Physical and magical contribution records are resolved according to their corresponding actual damage components and mitigation.

Actual DMG attribution follows the universal proportional mitigation rules.

### Applicable Effects

Contribution attribution applies to:

- Ordinary Burn DMG.
- Combustion Burn DMG.
- Immediate Combustion DMG.
- Propagated Heat.
- Subsequent effects generated from remembered Heat.
- Applicable aggro generation.
- Applicable combat participation.

### Sixth-Stack Contributor

The player applying the sixth Fire stack does not automatically receive all resulting Combustion DMG credit.

See [[Status Ownership]], [[Status Damage]] and [[Participation and Loot]].

---

## 44. Burn & Heat Replacement Attribution

Replacing retained Burn or propagated Heat updates the attribution of the corresponding future effects.

### Stronger or Equal Replacement

The incoming retained effect introduces its own original contribution distribution.

### Weaker Rejected Effects

A weaker incoming Burn or propagated Heat contribution does not acquire attribution over the retained stronger effect.

### Historical Attribution

Previously earned:

- DMG attribution.
- Aggro.
- Participation credit.

Remain preserved.

### Ordinary Application Contribution

The universal applicability and numerical weighting of ordinary status application contribution credit remain subject to the participation system review.

See [[Impact]] for the established rejected-application contribution interaction during Fracture progression.

---

## 45. Resistance & Immunity

### Status Chance Resistance

Fire Status Chance Resistance affects the probability of successfully applying ordinary Fire stacks.

It does not reduce the calculated Heat strength of a successfully retained stack.

### Guaranteed Applications

Explicitly guaranteed ordinary Fire applications bypass applicable ordinary Status Chance Resistance.

They remain subject to applicable Application Immunity and other established restrictions.

### Application Immunity

Fire Application Immunity prevents corresponding ordinary Fire stack applications from succeeding.

### Fire DMG Resistance

Fire DMG Resistance is independent of Status Chance Resistance.

It mitigates actual applicable:

- Direct Fire DMG.
- Burn DMG.
- Combustion DMG.

It does not reduce stored ordinary or propagated Heat.

### Dynamic Resistance

Burn dynamically references the affected enemy's current Fire DMG Resistance during each tick.

Combustion independently references each affected enemy's resistance during damage resolution.

### Excessive Resistance

Fire DMG Resistance exceeding 100% does not convert Fire DMG into healing.

### Effect Immunity

Applicable Effect Immunity may prevent specific Fire-related effects independently of ordinary stack accumulation.

Individual enemy and combination mechanics determine applicable exceptions.

### Duration Resistance

Applicable duration adjustments follow [[Status Duration]] and [[Status Resistance]].

Fire's shared expiration timer does not inherently establish a unique duration-resistance exception.

---

## 46. Complete Fire DMG Resistance

An enemy with complete Fire DMG Resistance can still:

- Accumulate ordinary Fire stacks.
- Store ordinary Heat.
- Reach ordinary Burn.
- Visibly burn without receiving Burn DMG.
- Reach six ordinary Fire stacks.
- Trigger Combustion.
- Participate in eligible Fire combinations.

Complete Fire DMG Resistance prevents actual applicable Fire DMG rather than preventing Heat from existing.

### Resistance Changes

Previously stored Heat and Burn strength remain preserved when Fire DMG Resistance changes.

Subsequent actual damage resolution references the currently applicable resistance.

### Resistant Combustion Centers

A completely Fire-resistant primary target can generate Combustion effects against surrounding enemies.

Its own resistance does not reduce outgoing Combustion strength.

---

## 47. Resistant Combustion Center Example

Assume calculated outgoing Combustion strength of 1,000.

DEF and Vulnerability are disregarded for illustration.

| Target | Potential DMG | Fire Resistance | Actual DMG |
|---|---:|---:|---:|
| Primary target | 1,000 | 100% | 0 |
| Secondary target at center | 800 | 0% | 800 |
| Secondary target at edge | 500 | 20% | 400 |

### Result

- The primary target receives no actual Combustion DMG.
- The surrounding enemies independently receive their applicable damage.
- Their propagated Heat is calculated independently of actual damage mitigation.
- The primary target's resistance does not protect surrounding enemies.

The numerical values in this example are illustrative.

---

## 48. Recursive Status Applications

Ordinary Fire-generated damage does not inherently perform additional ordinary Status Chance rolls.

### Burn

Ordinary Burn ticks do not inherently apply:

- Additional Fire stacks.
- Other fundamental statuses.
- Additional ordinary on-hit effects.

### Combustion

Ordinary Combustion bursts do not inherently apply ordinary Fire stacks through Status Chance rolls.

### Heat Propagation

Heat propagation is an explicitly defined specialized mechanic.

It is not an ordinary Status Chance application.

### Additional Combat Interactions

Ordinary Fire-generated damage does not inherently generate:

- Stability refunds.
- Lifesteal.
- Other ordinary attack-triggered effects.

Explicitly established specialized and combination mechanics may introduce exceptions.

See [[Status Application]] and [[Status Damage]].

---

## 49. Invulnerability & Healing

### Invulnerability

While the affected enemy is invulnerable:

- Ordinary Fire duration continues.
- Stored ordinary Heat remains governed by its existing duration.
- Remembered propagated Heat remains governed by its existing duration.
- Burn continues its normal tick schedule.
- Applicable actual DMG is prevented.

Invulnerability does not inherently suspend Fire's timers.

### Healing

Ordinary healing does not inherently remove Fire stacks, stored Heat or Burn.

Healing abilities possessing explicitly established cleansing effects may remove applicable Fire-related effects.

See [[Status Cleansing]].

---

## 50. Contributor Absence & Enemy Transformation

### Contributor Absence

Existing Fire contributions remain active when their originating contributor:

- Dies.
- Disconnects.
- Leaves the affected area.
- Changes parties.

Stored values and original attribution remain preserved.

Applicable ownership, expiration and autonomous propagation rules continue governing the retained effects.

### Enemy Transformation

Enemy transformation without actual death does not inherently remove existing Fire-related effects.

Individual enemy mechanics may establish exceptions.

See [[Status Ownership]], [[Status Duration]] and [[Status Spreading]].

---

## 51. Stability Barriers

Burn and Combustion damage Stability Barriers before affecting HP according to the general damage rules.

### General Rules

- Burn does not inherently bypass Stability Barriers.
- Combustion does not inherently bypass Stability Barriers.
- Stability Barrier mitigation does not reduce stored Heat.
- Applicable actual Barrier DMG contributes toward combat participation.
- Existing Fire-related effects can remain active while the enemy possesses a Barrier.

### Remaining Development

Detailed interactions remain subject to:

- Independent Barrier DEF.
- Barrier mitigation.
- Ordinary damage overflow.
- Specialized combination Barrier interactions.
- Applicable contribution attribution.

See [[Stability Barrier System]] and [[Status Damage]].

---

## 52. Fire Status Combinations

Fire can participate in compatible elemental and physical-elemental combinations.

### Elemental Combinations

| Elemental Partner | Combination |
|---|---|
| [[Ice]] | [[Cold Combustion]] |
| [[Lightning]] | [[Arc Combustion]] |
| [[Poison]] | [[Toxic Combustion]] |

### Physical Combinations

| Physical Partner | Required State | Combination |
|---|---|---|
| [[Slash]] | Laceration | [[Cauterization]] |
| [[Impact]] | Fracture | [[Thermal Fracture]] |
| [[Puncture]] | Breach | [[Internal Combustion]] |

### General Requirements

- Applicable constituent completion requirements must be fulfilled.
- Physical constituents require their enhanced states.
- Solo players and parties can activate combinations.
- One player can supply both constituent statuses.
- Different members of the same party can supply the respective constituent statuses.
- Combination eligibility is evaluated automatically.
- Applicable ownership and participation restrictions must be fulfilled.
- Applicable physical World Stabilization restrictions must permit activation.

See [[Status Combinations]].

---

## 53. Fire Combination Priority

Eligible Fire combinations take priority over ordinary sixth-stack Combustion.

### General Resolution

Upon reaching the applicable Fire completion threshold:

1. Evaluate eligible combinations.
2. Apply universal combination priority.
3. Evaluate ownership, participation and stabilization restrictions.
4. Resolve the eligible combination where permitted.
5. Resolve ordinary Combustion when no eligible combination takes priority.

### Multiple Eligible Combinations

Multiple simultaneously eligible combinations follow the universal priority framework.

Individual combinations may establish specific eligibility and resolution exceptions.

See [[Status Combinations]].

---

## 54. Fire Combination Mechanics

Fire combinations preserve applicable ordinary Combustion mechanics unless explicitly overridden by their individual design.

### Potential Individual Modifications

Individual Fire combinations can determine:

- Ordinary Heat consumption.
- Ordinary Heat preservation.
- Burn consumption or preservation.
- Propagated Heat consumption or preservation.
- Stored Heat conversion.
- Immediate combination DMG.
- Combination-specific DoT.
- Critical strike behavior.
- AoE radius.
- AoE falloff.
- Propagation mechanics.
- Specialized progression.
- Duration.
- Additional Fire application interactions.
- Expiration effects.
- Lingering phases.
- Cleansing behavior.

### Ordinary Burn Distinction

A combination-generated burning effect does not automatically follow ordinary Burn's strongest-value retention and tick preservation mechanics unless its individual design establishes that interaction.

### Individual Review

Existing Fire combinations must be reconciled with:

- Pre-mitigation Heat storage.
- Universal weakest-value replacement.
- Updated combination ownership.
- Updated participation restrictions.
- Updated physical combination cleansing.
- Updated World Stabilization.

See [[Status Consolidation]].

---

## 55. Elemental Combination Ownership

Fire's elemental combinations follow the universal elemental combination ownership framework.

### Independent Ownership Contexts

Independent players and parties can maintain their own eligible instances of the same elemental combination.

### Contribution Preservation

Applicable individual contributor attribution remains preserved.

### Replacement

Replacement and refreshing follow universal completed-effect rules unless the individual combination establishes an exception.

### Ordinary Fire Interaction

Whether ordinary Fire, Burn or propagated Heat can coexist with an active elemental combination is determined by the individual combination.

See [[Status Combinations]] and [[Status Ownership]].

---

## 56. Physical Combination Ownership

Fire's physical combinations follow the universal physical combination ownership framework.

### Enemy-Wide Instances

Only one retained active instance of each individual physical Fire combination can exist against the same enemy.

### Physical Ownership Restriction

An ownership context can ordinarily own only one active combination of the corresponding physical status family.

### Participation

Eligible independent ownership contexts can contribute according to applicable physical combination participation restrictions.

Contribution does not automatically transfer ownership.

### Distinction

Fire itself does not establish a separate physical ownership restriction.

Its physical combinations inherit the corresponding Slash, Impact or Puncture restrictions.

See [[Status Combinations]], [[Status Ownership]] and [[World Stabilization]].

---

## 57. World Stabilization Interactions

Fire does not possess an ordinary physical World Stabilization category.

### Physical Fire Combinations

Applicable World Stabilization belongs to the corresponding physical constituent:

- Cauterization: Slash Stabilization.
- Thermal Fracture: Impact Stabilization.
- Internal Combustion: Puncture Stabilization.

### Ordinary Fire

An applicable physical stabilization restriction does not inherently prevent:

- Ordinary Fire applications.
- Ordinary Heat accumulation.
- Ordinary Burn.
- Ordinary Combustion.
- Eligible Heat propagation.
- Eligible elemental combinations.

### Restricted Physical Combinations

Applicable physical World Stabilization can prevent activation of the corresponding physical Fire combination.

Individual combinations determine their applicable stabilization timing and duration.

### Cleansing

Cleansing a physical Fire combination does not trigger a new World Stabilization restriction.

Existing applicable stabilization restrictions remain unaffected.

See [[World Stabilization]].

---

## 58. Visual Representation

### Ordinary Fire

Visual representation should communicate:

- Current ordinary Fire stack count.
- Remaining shared Fire duration.
- Physical and magical Heat distribution where applicable.
- Continued Heat accumulation.

### Burn

Burn should communicate:

- Active burning.
- Sustained Fire DMG.
- Ordinary Burn activation.
- Stronger Combustion Burn where appropriate.
- Burn persistence without ordinary Fire stacks.

### Combustion

Combustion should communicate:

- Immediate explosive release.
- The primary explosion center.
- Affected surrounding enemies.
- Resulting burning effects.
- Heat propagation.

### Propagated Heat

Visual representation should distinguish remembered propagated Heat from ordinary Fire stacks.

Propagated Heat must not misleadingly appear to advance ordinary Fire stack progression.

### Complete Fire DMG Resistance

Completely Fire-resistant enemies can visibly burn and accumulate Heat despite receiving no applicable Fire DMG.

Visual feedback should communicate the resistance without incorrectly presenting Fire accumulation as prevented.

### Remaining Visual Development

- Ordinary Fire icon.
- Burn icon.
- Heat representation.
- Propagated Heat representation.
- Stronger Burn replacement feedback.
- Combustion VFX.
- Heat propagation VFX.
- Shared expiration representation.
- Ownership-context presentation.
- Physical and magical damage-number presentation.
- Cleansing feedback.

See [[Status Visuals]].

---

## 59. Lore

Fire represents accumulated thermal energy within an entity.

Repeated Fire applications introduce additional Heat.

Reaching the ignition threshold causes the entity to burn.

Continued accumulation eventually exceeds the entity's ability to contain the stored thermal energy.

Combustion violently releases this accumulated Heat.

Surrounding entities absorb part of the released energy, allowing Fire to propagate.

An entity's resistance determines how much accumulated Heat affects it rather than how much Heat exists.

Resistant entities can therefore remain covered in flames and release powerful Combustions without suffering corresponding damage themselves.

Continued Fire applications maintain existing thermal instability.

Unlike physical structural damage, accumulated Heat dissipates simultaneously when its duration expires.

---

## 60. Current Parameter Overview

| Parameter | Current Value | Classification |
|---|---|---|
| Maximum ordinary Fire stacks | 6 | Established |
| Ordinary Burn threshold | 3 stacks | Established |
| Combustion threshold | 6 stacks | Established |
| Base shared duration | 5 seconds | Provisional |
| Primary-target Combustion strength | 100% | Current design |
| Maximum secondary-target strength | 80% | Current design |
| Minimum secondary-target strength | 50% | Current design |
| Secondary-target falloff curve | Linear | Provisional |
| Maximum ordinary Burns per ownership context per enemy | 1 | Established |
| Maximum propagated Heat contributions per ownership context per enemy | 1 | Established |
| Heat scaling coefficient | Undetermined | Balancing |
| Ordinary Burn scaling coefficient | Undetermined | Balancing |
| Combustion Burn scaling coefficient | Undetermined | Balancing |
| Combustion burst scaling coefficient | Undetermined | Balancing |
| Burn tick interval | Undetermined | Balancing |
| Combustion radius | Undetermined | Balancing |
| Recursive propagation cap | None | Current design |
| Heat critical calculation | Independent per application | Established |
| Ordinary Burn critical calculation | Independent payoff roll | Established |
| Combustion critical calculation | One shared explosion roll | Established |
| Stronger Burn replacement | Replace | Established |
| Equal Burn replacement | Replace | Established |
| Weaker Burn replacement | Refresh only | Established |
| Burn tick timer upon replacement | Preserved | Established exception |
| Stronger propagated Heat replacement | Replace | Established |
| Equal propagated Heat replacement | Replace | Established |
| Weaker propagated Heat replacement | Refresh only | Established |
| Natural ordinary Fire expiration | Simultaneous | Established |
| Limited ordinary Fire cleansing | FIFO with specialized interactions | Established |

---

## 61. Special Rules & Exceptions

Fire possesses the following established individual mechanics:

- Ordinary Fire stacks accumulate pre-mitigation Heat.
- Ordinary Fire stacks do not provide additional DMG per hit.
- Every Heat application independently rolls for a critical strike.
- Previously resolved critical DMG is incorporated directly into stored Heat.
- Ordinary Burn activates upon reaching three ordinary Fire stacks.
- Ordinary Burn performs an additional independent critical strike.
- Combustion activates upon reaching six ordinary Fire stacks unless an eligible combination takes priority.
- Combustion performs one shared critical strike for the entire explosion.
- Combustion's critical result affects immediate DMG, resulting Burn and propagated Heat.
- Combustion consumes all applicable ordinary Fire stacks and accumulated Heat.
- Active Burn can exist independently of ordinary Fire stacks.
- Stronger or equally strong Burn replaces the existing Burn.
- Weaker Burn refreshes the existing Burn without replacing its stored values.
- Burn preserves its existing DoT tick timer even when replaced.
- Burn tick preservation is an explicit exception to universal completed DoT replacement timing.
- Ordinary Fire, Burn and propagated Heat share one expiration timer.
- Combustion propagation does not apply ordinary Fire stacks.
- Stronger or equally strong propagated Heat replaces existing propagated Heat.
- Weaker propagated Heat refreshes existing propagated Heat without replacing its stored values.
- Propagated Heat can contribute toward subsequent Burn and Combustion calculations.
- Recursive Heat propagation is intentionally permitted.
- Recursive propagation references currently retained Heat values.
- No dedicated recursive propagation cap currently exists.
- Target-side mitigation and Vulnerability do not modify stored ordinary or propagated Heat.
- Completely Fire-resistant enemies can still accumulate Heat and trigger Combustion.
- Every affected Combustion target independently mitigates its incoming DMG.
- Fire expires simultaneously rather than following gradual natural stack decay.
- Fire possesses specialized cleansing interactions involving Burn and propagated Heat.

Explicit individual combination and weapon mechanics may establish further exceptions.

---

## Remaining Development

### Numerical Balancing

- Exact ordinary Heat scaling formula.
- Exact ordinary Burn scaling formula.
- Exact Combustion Burn scaling formula.
- Exact Combustion burst scaling formula.
- Final shared base duration.
- Exact Burn tick interval.
- Combustion radius.
- Final AoE falloff curve.
- Evaluation of pre-mitigation Heat accumulation.
- Evaluation of multiple critical layers.
- Evaluation of Burn tick preservation during frequent replacement.
- Evaluation of persistent powerful Burn and propagated Heat values.
- Evaluation of interactions with Final Critical Chance Vulnerability.

See [[Status Balancing]].

### Propagation Experiments

- Potential exponential Heat growth.
- Repeated propagation between densely grouped enemies.
- Recursive critical scaling.
- Potential future propagation limitations.
- Maximum practical stored Heat values.
- Combustion strategies using completely Fire-resistant enemies.
- Autonomous propagation from retained ownership contexts.

### Cleansing & Implementation

- Exact ordering of simultaneously applied Heat contributions.
- Exact Burn recalculation after partial cleansing.
- Exact ignition-threshold behavior after partial cleansing.
- Specialized cleansing ordering involving older Burn and propagated Heat.
- Handling multiple ordinary stacks crossing thresholds within one damage instance.
- Fire duration-resistance interactions.
- Exceptional ownership-context merges.
- Retention of linked Burn, Heat and timer properties during ownership changes.

### Cross-System Development

- Stability Barrier DEF and overflow interactions.
- Ordinary status application contribution credit.
- Applicable attribution of non-damaging stored Heat.
- Final damage calculation ordering.
- Final Critical Chance Vulnerability ownership interactions.

### Combination Development

- Reconcile Cool Combustion with updated Heat mechanics.
- Reconcile Arc Combustion with updated Heat mechanics.
- Reconcile Toxic Combustion with updated Heat mechanics.
- Reconcile Cauterization with updated ownership and cleansing.
- Reconcile Thermal Fracture with updated ownership and cleansing.
- Reconcile Internal Combustion with updated ownership and cleansing.
- Determine combination-specific Burn and propagation behavior.
- Determine restoration of associated Burn and propagated Heat after physical combination cleansing.

See [[Status Consolidation]].

### Visual Development

- Ordinary Fire icon.
- Burn icon.
- Ordinary Heat representation.
- Propagated Heat representation.
- Burn application VFX.
- Combustion VFX.
- Heat propagation VFX.
- Stronger Burn replacement feedback.
- Fire resistance feedback.
- Shared expiration feedback.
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

- [[Ice]]
- [[Lightning]]
- [[Poison]]

### Elemental Fire Combinations

- [[Cold Combustion]]
- [[Arc Combustion]]
- [[Toxic Combustion]]

### Physical Fire Combinations

- [[Cauterization]]
- [[Thermal Fracture]]
- [[Internal Combustion]]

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