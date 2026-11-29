## Overview

- Disruption is the physical-elemental status combination of [[Impact]] and [[Lightning]].
- Requires active Fracture (0–6 stacks) and a completed Lightning set.
- Can activate regardless of which contributing status reaches its completed state first.
- Combines maintained Fracture DEF reductions with periodic Electrical Pulses.
- Electrical Pulses interrupt enemy animations, cancel ongoing actions and interfere with existing crowd-control effects.
- Disruption can be extended through subsequent Lightning Discharges.
- Unlike Shatter and Thermal Fracture, Disruption allows continued ordinary Fracture progression.
- Disruption temporarily interferes with the world's attempt to stabilize the affected entity.
- Upon expiration, the world removes all accumulated Impact/Fracture stacks and their associated DEF reductions.
- Follows the group-exclusive status combination rules established in [[Status]].

## Activation

### Requirements

- Active Fracture (0–6 stacks).
- Completed Lightning set or a newly triggered Lightning Discharge.
- Eligibility under the universal status combination rules.
- Additional enhanced Fracture stacks are not required.
- Both activation orders are valid.

### Activation Effects

- Consumes the contributing completed Lightning set.
- Stores the calculated completed Discharge Charge.
- Preserves all six currently remembered Impact/Fracture stacks.
- Preserves all corresponding flat and percentage-based DEF reductions.
- Suspends ordinary Fracture decay.
- Allows continued ordinary Impact applications and Fracture progression.
- Applies Disruption for five seconds.
- Starts an independent Electrical Pulse timer.
- The first scheduled Electrical Pulse occurs two seconds after activation.
- No immediate Electrical Pulse occurs upon ordinary Disruption activation.

### Fracture First

If Fracture is already active when Lightning reaches six stacks:

- Lightning Discharge resolves its initial stun normally.
- Disruption activates.
- The completed Lightning Charge is consumed and stored by Disruption.
- Eligible players receive the ordinary Lightning Discharge speed buff.
- The initial Discharge stun follows ordinary resistance and Stability Barrier protection rules.
- Electrical Pulses begin two seconds after Disruption activates.

### Lightning Discharge First

If a completed Lightning set already exists when Impact transforms into Fracture:

- Disruption activates immediately.
- The existing completed Lightning set is consumed.
- Its remembered completed Charge is stored by Disruption.
- Any newer incomplete Lightning stacks and their accumulated Charge remain unaffected.
- Previously granted Lightning Discharge buffs remain unaffected.
- If the original Lightning Discharge stun is still active, Disruption interrupts and ends that stun.
- The interrupted stun does not resume.
- This activation interaction does not reset or advance the ordinary Electrical Pulse timer.
- The first scheduled Electrical Pulse occurs two seconds after Disruption activates.

## Fracture Preservation & Progression

### Core Mechanics

- Disruption preserves ordinary Fracture rather than introducing a separate enhanced stack system.
- Ordinary Fracture decay is suspended throughout Disruption.
- The six remembered Impact/Fracture values remain effective.
- Additional Impact applications continue following the ordinary Fracture rules established in [[Impact]].
- Disruption does not introduce additional stored stack capacity.
- A maximum of six remembered flat DEF reduction values remains applicable.
- Enhanced Fracture progression remains limited to six stacks.

### Flat DEF Reduction

- Each remembered Impact/Fracture stack retains its individually calculated flat DEF reduction.
- Physical and magical reductions remain independent.
- Additional Impact applications calculate their ordinary flat DEF reduction values.
- Ordinary FIFO replacement rules remain applicable.
- Replaced values cease contributing to the current DEF reduction.
- Newly calculated values replace the corresponding older values normally.
- Disruption does not independently amplify flat DEF reductions.
- Ordinary negative DEF rules remain applicable.

### Percentage-Based DEF Reduction

- Fracture retains its default 10% physical DEF reduction.
- Fracture retains its default 10% magical DEF reduction.
- Each enhanced physical Fracture stack provides an additional 2.5% physical DEF reduction.
- Each enhanced magical Fracture stack provides an additional 2.5% magical DEF reduction.
- Additional percentage-based reductions stack additively.
- Physical and magical enhanced stacks share the ordinary six-stack maximum.
- Disruption does not independently amplify percentage-based DEF reductions.

|Physical Fracture stacks|Magical Fracture stacks|PH DEF reduction|MA DEF reduction|
|--:|--:|--:|--:|
|0|0|10%|10%|
|1|0|12.5%|10%|
|2|1|15%|12.5%|
|3|3|17.5%|17.5%|
|6|0|25%|10%|
|0|6|10%|25%|

- Individual flat DEF reductions remain effective additionally.

### FIFO Replacement

- Additional Impact applications prioritize replacing the oldest unenhanced remembered value.
- Each replacement introduces its newly calculated flat reduction and corresponding enhanced percentage-based reduction.
- Upon reaching six enhanced Fracture stacks, all six remembered values are enhanced.
- Further applications replace the oldest enhanced Fracture stack through FIFO.
- Replacing an enhanced stack removes its previous flat and percentage-based reduction.
- The new stack introduces its own corresponding flat and percentage-based reduction.
- These mechanics remain identical to ordinary Fracture progression.

### DEF Calculation Order

1. Reference the enemy's original corresponding DEF.
2. Apply all applicable percentage-based DEF reductions.
3. Apply all applicable flat DEF reductions.
4. Calculate incoming DMG using the resulting effective DEF.

- Disruption follows the ordinary DEF calculation established in [[Impact]] and [[Damage Calculation]].

## Electrical Charge

### Initial Stored Charge

- Disruption stores the calculated Charge of the contributing completed Lightning set.
- Stored Charge originates from the ordinary Lightning Charge calculation established in [[Lightning]].
- The contributing completed Charge includes applicable individual Charge critical strikes and the Lightning Discharge critical calculation.
- Stored Charge is calculated before target-side mitigation and vulnerability.
- Physical and magical Charge contributions do not need to be separated for Disruption.
- Stored Charge does not directly deal DMG.
- Stored Charge does not increase Fracture DEF reduction.
- Stored Charge does not determine the base duration of Disruption.
- Stored Charge does not determine Electrical Pulse frequency.
- Stored Charge determines the Stability Barrier protection cost of Electrical Pulses.

### Strongest Stored Charge Rule

- Disruption maintains one remembered completed Charge value.
- Subsequent Lightning Discharges consumed by Disruption do not add their Charge to the existing value.
- Instead, the newly calculated completed Charge is compared against the currently remembered Charge.
- A stronger Charge replaces the existing value.
- An equally strong Charge preserves the existing value.
- A weaker Charge preserves the existing stronger value.
- The remembered Charge cannot accumulate indefinitely through repeated duration extensions.
- Charge replacement immediately affects the protection cost of subsequent Electrical Pulses.
- Charge replacement does not reset the Electrical Pulse timer.

### Example Charge Replacement

|Consumed Discharge|New Charge|Retained Charge|
|--:|--:|--:|
|Initial|4,000|4,000|
|Second|2,000|4,000|
|Third|6,000|6,000|
|Fourth|3,000|6,000|
|Fifth|8,000|8,000|

- Every subsequent consumed Discharge extends Disruption's duration regardless of whether its Charge is stronger or weaker.
- Only the strongest completed Charge remains stored.

## Electrical Pulses

### Core Mechanics

- Electrical Pulses occur every two seconds during active Disruption.
- The first scheduled pulse occurs two seconds after activation.
- Electrical Pulses use an independent repeating timer.
- Electrical Pulses do not inherently deal DMG.
- Electrical Pulses do not apply Lightning stacks.
- Electrical Pulses do not apply Impact stacks.
- Electrical Pulses do not directly generate additional status combinations.
- Electrical Pulses affect only the enemy affected by Disruption.

### Action Cancellation

- A successful Electrical Pulse immediately interrupts the enemy's current animation.
- The underlying action is also canceled.
- Canceled attacks and actions do not resume.
- Remaining damage windows belonging to canceled attacks are discarded.
- Previously resolved damage windows are unaffected.
- Unlike ordinary Static Charge, Disruption does not merely pause the animation and preserve the underlying action.

### Interruption Debuff

- A successful Electrical Pulse also applies a brief interruption debuff.
- The interruption prevents the enemy from initiating new actions during its duration.
- Its base duration equals the ordinary fifth-stack Static Charge interruption duration.
- The exact base duration follows [[Lightning]] and remains subject to numerical balancing.
- Once the interruption ends, the enemy can initiate new actions normally.
- The previously canceled action does not automatically resume.
- Each interruption maintains its own independent duration.
- Expiration of Disruption does not prematurely remove an already applied interruption.

### Pulse Timer

- The Electrical Pulse timer begins upon Disruption activation.
- The timer is not reset by:
    - Additional Impact applications.
    - Fracture stack progression.
    - FIFO replacement of Fracture stacks.
    - Lightning Discharge duration extensions.
    - Replacement of remembered Charge.
    - Changes to Lightning DMG Resistance.
    - Successful Stability Barrier protection.
    - An Electrical Pulse failing to affect the enemy.
- The timer continues normally throughout Disruption.
- Electrical Pulses remain scheduled even when the enemy is temporarily immune to their effects.

## Crowd-Control Interactions

### Existing Crowd-Control Effects

- Successful Electrical Pulses interrupt existing crowd-control effects.
- This behavior is intentional.
- Disruption can interrupt:
    - Freeze.
    - Stun.
    - Static Charge interruptions.
    - Other applicable action-restricting crowd-control effects.
- Interrupted crowd-control effects end immediately.
- Their remaining durations are discarded.
- Interrupted crowd-control effects do not resume afterward.
- The Electrical Pulse applies its own independent interruption debuff.
- Ordinary movement speed and attack speed debuffs are not removed solely by an Electrical Pulse.

### Design Intent

- Disruption can interfere with other crowd-control effects instead of continuously extending enemy restriction.
- Applying excessive crowd control without considering Electrical Pulse timing can reduce its overall effectiveness.
- Coordinated groups can deliberately time crowd-control applications between Electrical Pulses.
- This interaction provides a natural balancing characteristic for repeated Electrical Pulses.
- Disruption is not intended to automatically maximize the effectiveness of all simultaneous crowd-control effects.

### Example Crowd-Control Interaction

Assuming an illustrative interruption duration of 0.3 seconds:

|Time|Event|
|--:|---|
|0.0s|Disruption activates.|
|1.5s|Enemy becomes frozen for three seconds.|
|2.0s|Electrical Pulse interrupts Freeze.|
|2.0–2.3s|Disruption interruption prevents new actions.|
|2.3s|Enemy can initiate new actions again.|
|4.0s|Second Electrical Pulse occurs.|
|5.0s|Disruption expires.|

- The remaining Freeze duration is lost.
- The example interruption duration is illustrative and does not establish a final numerical value.

### Other Physical Combinations

- Only one active combination per physical status is permitted within the same party under the current universal combination rules.
- Disruption and [[Shatter]] therefore cannot ordinarily coexist on the same enemy within the same party.
- Shatter also prevents ordinary Impact accumulation through its World Stabilization restriction.
- Potential coexistence through independent parties remains undecided.
- Interactions between Electrical Pulses and crowd-control effects originating from other physical combinations will be reviewed during the universal physical combination review.

## Lightning Applications During Disruption

### Ordinary Stack Progression

- Ordinary Lightning applications remain possible throughout Disruption.
- Lightning stacks accumulate according to the normal six-stack progression.
- Individual Charge storage and critical strike rules remain unchanged.
- Third-, fourth- and fifth-stack effects remain applicable.

|Lightning stacks|Effect|
|---|---|
|1–2|Accumulate Charge.|
|3|Ordinary Lightning stun.|
|4|Ordinary Static Charge interruption.|
|5|Ordinary stronger Static Charge interruption.|
|6|Check eligible combinations and possible Disruption extension.|

- Ordinary Lightning milestones do not reset the Electrical Pulse timer.
- Disruption's Electrical Pulses can interrupt crowd-control effects generated by these ordinary milestones.

### Sixth-Stack Resolution Priority

When six Lightning stacks are reached during Disruption:

1. Calculate the completed Lightning Discharge Charge.
2. Check for other eligible status combinations.
3. Resolve another eligible combination according to the applicable universal combination priority rules.
4. If no other eligible combination exists, Disruption consumes the completed Lightning Discharge.
5. The consumed Discharge extends Disruption by one second.
6. Compare the newly calculated Charge against Disruption's remembered Charge.
7. Replace the remembered Charge only if the new value is stronger.

- Other eligible status combinations take priority over Disruption duration extensions.
- Disruption does not automatically monopolize completed Lightning sets.
- A Discharge consumed by another combination does not also extend Disruption.
- The same completed set cannot be consumed twice.

### Disruption Extension

- Each Lightning Discharge consumed by an already active Disruption adds one second to its remaining duration.
- Extensions do not replace the remaining duration with a fixed value.
- Extensions do not refresh Disruption back to its original five-second duration.
- No maximum extension limit is currently established.
- Disruption can theoretically be maintained indefinitely through sufficiently frequent Lightning Discharges.
- This behavior is intentionally permitted during initial testing.
- Duration extensions do not reset or delay scheduled Electrical Pulses.

### Discharge Stun

- A Lightning Discharge consumed to extend an already active Disruption does not apply its ordinary sixth-stack stun.
- The duration extension replaces this stun payoff.
- Ordinary third-stack stuns and fourth- and fifth-stack Static Charge interruptions remain unaffected.
- The initial Lightning Discharge associated with Fracture-first activation still applies its normal stun.

### Discharge Speed Buff

- Lightning Discharges consumed by Disruption provisionally retain their ordinary group speed buff.
- Buff strength and distribution follow the applicable rules established in [[Lightning]].
- Previously received speed buffs remain unaffected by consumption of completed Lightning sets.
- Removing or cleansing Disruption does not independently remove previously granted Lightning Discharge buffs.
- Disruption's own strongest stored Charge rule is used for Electrical Pulse protection costs and does not independently establish a new speed buff formula.
- Universal Lightning Discharge buff limitations will be reconsidered after designing all status combinations.
- Retaining the speed buff during Disruption extensions remains subject to future balancing.

## Duration & Extensions

### Base Duration

- Initial duration: 5 seconds.
- Electrical Pulse interval: 2 seconds.
- Duration extension per consumed additional Lightning Discharge: 1 second.
- Ordinary Impact applications do not refresh or extend Disruption.
- Ordinary incomplete Lightning applications do not refresh or extend Disruption.
- Fracture's ordinary duration timer does not determine Disruption's duration.
- Only eligible completed Lightning Discharges consumed by Disruption extend its duration.

### Duration Progression

|Additional consumed Discharges|Total duration|Electrical Pulses|
|--:|--:|--:|
|0|5s|2|
|1|6s|3|
|2|7s|3|
|3|8s|4|
|4|9s|4|
|5|10s|5|
|6|11s|5|
|7|12s|6|

- The example assumes each additional Discharge is consumed before Disruption expires.
- Electrical Pulses remain scheduled at two-second intervals from the original activation.
- One additional Discharge is sufficient to reach the third Electrical Pulse.
- Three additional Discharges are required to reach the fourth Electrical Pulse.
- Every further two seconds of maintained duration allows another scheduled pulse.

### Final Pulse

- If an Electrical Pulse and Disruption expiration occur simultaneously, the Electrical Pulse resolves first.
- The final pulse follows ordinary resistance and Stability Barrier protection rules.
- Disruption and all associated Fracture DEF reductions subsequently disappear.
- An interruption successfully applied by the final pulse remains active for its own calculated duration.
- Expiration does not cause the final interruption to end prematurely.

## Resistance Interactions

### Lightning DMG Resistance

- Electrical Pulses reference the enemy's current effective Lightning DMG Resistance.
- Partial Lightning DMG Resistance reduces the duration of the interruption debuff.
- Partial Lightning DMG Resistance does not prevent the instantaneous cancellation of an action.
- Partial Lightning DMG Resistance does not prevent the removal of existing crowd-control effects through a successful pulse.
- At 100% effective Lightning DMG Resistance, the entire Electrical Pulse effect is prevented.
- Complete resistance prevents:
    - Animation interruption.
    - Action cancellation.
    - Removal of existing crowd-control effects.
    - Application of the interruption debuff.
    - Unnecessary Stability Barrier consumption.
- Lightning DMG Resistance does not influence stored Charge.
- Lightning DMG Resistance does not independently remove or shorten Disruption.
- Lightning DMG Resistance does not remove preserved Fracture DEF reductions.

### Dynamic Resistance

- Electrical Pulses dynamically reference current resistance when resolving.
- The Electrical Pulse timer continues normally at 100% effective Lightning DMG Resistance.
- Ineffective pulses do not reset the timer.
- If effective resistance subsequently drops below 100%, future pulses become effective again.
- Active interruption durations follow the applicable dynamic resistance principles established in [[Lightning]].
- Underlying resistance can exceed 100%.
- Effective resistance is capped at 100%.
- Negative resistance can amplify applicable interruption duration.
- Resistance reduction mechanics will be designed separately.

### Interruption Resistance

- The Electrical Pulse interruption debuff follows the applicable fifth-stack Static Charge resistance principles.
- Immunity to ordinary stuns does not inherently imply immunity to Electrical Pulse interruptions.
- Complete Lightning DMG Resistance prevents the entire Electrical Pulse effect.
- Additional enemy-specific action protection and interruption rules will be reviewed during enemy and Stability Barrier design.

## Stability Barrier Interactions

### Protection

- Stability Barriers can protect enemies against Electrical Pulses.
- Successful protection prevents the entire Electrical Pulse effect.
- Protected enemies do not have their ongoing actions canceled.
- Protected enemies do not have their existing crowd-control effects removed.
- Protected enemies do not receive the interruption debuff.
- Protection consumes Stability Barrier capacity.
- Disruption itself remains active after successful protection.
- Existing Fracture DEF reductions remain effective.
- The next Electrical Pulse remains scheduled normally.

### Protection Cost

- Electrical Pulses use the ordinary Static Charge Stability Barrier protection formula.
- Protection cost scales with Disruption's currently remembered completed Charge.
- Electrical Pulses have no fixed base Barrier protection cost.

**Base Protection Cost = min(1, 0.000005 × Remembered Charge)**

- The calculated value represents a proportion of maximum Stability Barrier capacity.
- Applicable Lightning DMG Resistance reduces the protection cost according to ordinary Lightning protection rules.
- A stronger remembered Charge immediately increases the protection cost of future Electrical Pulses.
- Subsequent weaker Discharges do not reduce the remembered protection cost.

### Example Protection Costs

|Remembered Charge|Base maximum Barrier capacity consumed|
|--:|--:|
|1,000|0.5%|
|2,000|1%|
|5,000|2.5%|
|10,000|5%|
|20,000|10%|
|100,000|50%|
|200,000|100%|

- Values are calculated before applicable resistance adjustments.
- All numerical values remain provisional.

### Protection Priority

1. Determine whether the enemy is immune to the Electrical Pulse.
2. Reference current Lightning DMG Resistance.
3. If the entire pulse is ineffective, do not consume Stability Barrier capacity.
4. If applicable Barrier protection exists, calculate its protection cost.
5. Consume the required Barrier capacity according to the applicable protection rules.
6. Prevent the Electrical Pulse effect if protection succeeds.
7. Otherwise, resolve the Electrical Pulse normally.

- Detailed handling of insufficient remaining Barrier capacity follows the provisional ordinary Lightning protection rules.
- Final Stability Barrier interactions will be reviewed after the status system has been completed.

## World Stabilization

### Active Disruption

- Disruption does not impose the ordinary World Stabilization stack accumulation restriction.
- The combination temporarily interferes with the affected entity's ability to stabilize.
- Fracture's ordinary decay is suspended.
- Additional Impact applications remain possible.
- Ordinary Fracture progression and FIFO replacement remain possible.
- Ordinary Lightning applications remain possible.
- Other unrelated statuses remain unaffected.
- Additional Impact applications do not create a separate Disruption stack system.
- The maximum remembered Impact/Fracture stack count remains six.

### Stabilization Upon Expiration

- When Disruption ends, the world immediately stabilizes the affected entity.
- All remembered Impact/Fracture stacks are removed.
- All associated flat DEF reductions disappear.
- All associated percentage-based DEF reductions disappear.
- Fracture does not return to its ordinary decay cycle.
- Fracture does not revert to Impact (5).
- No Impact stacks remain from the consumed and maintained Fracture.
- No lingering DEF reduction remains.
- No additional post-expiration stabilization duration is established.
- Ordinary Impact accumulation becomes available again immediately.
- A new Fracture must be built from ordinary Impact stacks.

### Design Intent

- Disruption rewards continuously maintaining an electrically unstable entity.
- The affected entity retains and improves its weakened defensive state while Disruption remains active.
- Ending Disruption causes complete restoration of the defensive structure affected by its associated Impact/Fracture pool.
- This differs from the temporary stack accumulation restrictions of [[Shatter]] and [[Thermal Fracture]].
- Disruption represents a combination-specific exception to the provisional universal World Stabilization mechanic.

## Expiration

- Disruption ends when its remaining duration expires or when it is removed through cleansing.
- Upon expiration:
    - Disruption disappears.
    - No further Electrical Pulses occur.
    - Remembered completed Charge is discarded.
    - All associated Impact/Fracture stacks disappear.
    - All associated flat DEF reductions disappear.
    - All associated percentage-based DEF reductions disappear.
- Ordinary incomplete Lightning stacks remain unaffected.
- Unrelated statuses remain unaffected.
- Previously granted Lightning Discharge speed buffs remain unaffected.
- Existing Electrical Pulse interruption debuffs retain their independent durations.
- No lingering Disruption effect remains.

## Cleansing

### General Cleansing Principle

- Unless explicitly specified otherwise, a cleansing effect that removes one stack removes the oldest stack of each affected stack-based status.
- Ordinary stack removal follows FIFO.
- Affected independent single-instance statuses are removed entirely.
- Individual statuses and combinations can introduce specific exceptions.
- Fracture and Disruption possess individual cleansing rules.

### Ordinary Impact Cleansing

- Removes the oldest remembered Impact stack.
- Removes its corresponding flat DEF reduction.
- Remaining stacks retain their stored properties.
- Ordinary FIFO cleansing remains applicable.

### Fracture Cleansing

- Cleansing Fracture differs from ordinary natural Fracture decay.
- A single-stack cleanse affecting Fracture removes its enhanced state entirely.
- The oldest of the six remembered Impact/Fracture values is removed through FIFO.
- All enhanced Fracture percentage-based DEF reductions are removed.
- Both default 10% physical and magical DEF reductions are removed.
- The five remaining flat DEF reduction values are preserved.
- The affected entity returns to Impact (5).
- This behavior occurs regardless of the previous enhanced Fracture stack count.

|Previous status|After single-stack cleansing|
|---|---|
|Fracture (6)|Impact (5)|
|Fracture (3)|Impact (5)|
|Fracture (0)|Impact (5)|
|Impact (5)|Impact (4)|

- Natural Fracture decay continues following the gradual progression established in [[Impact]].
- Cleansing does not use this gradual enhanced-stack decay progression.
- This updated cleansing rule must eventually be incorporated into [[Impact]] and [[Status]].

### Disruption Cleansing

- Disruption is an independent single-instance status for cleansing purposes.
- Cleansing Disruption removes it entirely.
- Cleansing triggers Disruption's complete stabilization behavior.
- All associated remembered Impact/Fracture stacks are removed.
- All associated flat DEF reductions disappear.
- All associated percentage-based DEF reductions disappear.
- Remembered Disruption Charge is discarded.
- Future Electrical Pulses cease.
- No Impact stacks remain.
- The world has successfully stabilized the affected entity.
- Ordinary Impact accumulation becomes available again immediately.

### Cleansing Priority

- If the same cleansing effect affects both Fracture and Disruption, Disruption's complete stabilization behavior takes priority.
- Ordinary Fracture cleansing must not leave five Impact stacks behind when Disruption is simultaneously removed.
- Associated Impact/Fracture stacks are not removed twice.
- The final result is complete removal of Disruption and its associated Impact/Fracture pool.

|Cleansed status|Result|
|---|---|
|Ordinary Impact|Oldest stack removed.|
|Ordinary Fracture|Reverts to Impact (5).|
|Disruption|Disruption and all associated Impact/Fracture stacks removed.|
|Disruption and Fracture|Disruption cleansing takes priority; zero remaining Impact stacks.|

- Specialized cleansing that exclusively targets Fracture while explicitly excluding Disruption has not been fully established.
- Detailed targeted cleansing mechanics will be reviewed during the universal cleansing system design.

## Multiplayer

### Shared Contributions

- Disruption follows the group-exclusive combination system.
- Allied players contribute through shared Impact/Fracture and Lightning status pools.
- Impact users maintain and improve Fracture's DEF reductions.
- Lightning users accumulate Charge and generate additional Lightning Discharges.
- Eligible Lightning Discharges extend Disruption's duration.
- Stronger Discharges can improve Electrical Pulse Stability Barrier protection costs.
- Other eligible combinations take priority over Disruption extensions.
- Allied players can benefit from preserved DEF reductions and Electrical Pulse interruptions.

### DMG & Support Attribution

- Disruption does not independently generate direct DMG.
- Electrical Pulses do not generate direct DMG attribution.
- Impact contributors retain their applicable DEF reduction support participation.
- Lightning contributors provide duration extension and crowd-control support.
- Exact support participation attribution for periodic Electrical Pulses, maintained DEF reductions and multiple contributors remains subject to the general participation system.
- Previously granted Lightning Discharge buffs retain their ordinary ownership behavior.

### Independent Parties

- Interactions between independently owned Disruption effects remain undecided.
- The following require future review:
    - Whether Electrical Pulses from independent parties can coexist.
    - Whether independent pulse timers can repeatedly interrupt one another's crowd-control effects.
    - Whether independently maintained Fracture DEF reductions stack.
    - How complete stabilization affects independently owned Impact/Fracture pools.
    - Whether stabilization restrictions belonging to other parties affect Disruption progression.
    - Whether Disruption can interrupt crowd-control effects originating from another party's physical combination.
- These interactions will be established during the universal physical combination review.

## Visual Representation

- Disruption displays an independent status icon.
- The status icon displays its remaining duration.
- Additional Lightning Discharges increase the displayed remaining duration.
- Fracture retains its ordinary enhanced stack progression during Disruption.
- Electrical Pulses should have a recognizable visual effect.
- Successful action cancellation should be visually distinguishable from ordinary Static Charge interruptions.
- Electrical Pulse protection through Stability Barriers should follow the applicable Barrier visual feedback.
- Detailed visual effects remain undecided.

## Example Scenario

### Initial Activation

- Enemy A has active Fracture (2).
- Its six remembered Impact/Fracture values remain effective.
- The enemy reaches six Lightning stacks.
- Lightning Discharge produces 4,000 calculated Charge.
- The initial Lightning Discharge stun occurs normally.
- Eligible players receive the ordinary speed buff.
- Disruption activates at second 0.
- Disruption stores 4,000 Charge.
- Initial expiration is scheduled for second 5.
- Ordinary Fracture decay is suspended.
- Electrical Pulses are scheduled every two seconds.

### Duration & Charge Progression

|Time|Event|Scheduled expiration|Remembered Charge|
|--:|---|--:|--:|
|0.0s|Disruption activates.|5s|4,000|
|1.0s|Additional Impact improves Fracture.|5s|4,000|
|2.0s|First Electrical Pulse.|5s|4,000|
|3.0s|Discharge with 2,000 Charge consumed.|6s|4,000|
|4.0s|Second Electrical Pulse.|6s|4,000|
|4.5s|Discharge with 6,000 Charge consumed.|7s|6,000|
|5.5s|Discharge with 3,000 Charge consumed.|8s|6,000|
|6.0s|Third Electrical Pulse.|8s|6,000|
|8.0s|Fourth Electrical Pulse resolves.|8s|6,000|
|8.0s|Disruption expires.|—|Removed|

- Each consumed additional Discharge extends the duration by one second.
- Only the stronger Discharge at 4.5 seconds replaces the remembered Charge.
- Additional Impact applications continue ordinary Fracture progression.
- Electrical Pulse frequency remains unchanged.
- Subsequent Discharges consumed by Disruption do not apply their ordinary stun.
- Eligible players provisionally receive their ordinary Discharge speed buffs.
- Other eligible combinations are assumed to be unavailable during this example.

### Stabilization

- The fourth Electrical Pulse resolves before expiration.
- Any successfully applied final interruption retains its independent duration.
- Disruption disappears.
- All six associated remembered Impact/Fracture stacks disappear.
- All associated flat and percentage-based DEF reductions disappear.
- The enemy is stabilized.
- Ordinary Impact accumulation becomes available again immediately.
- No lingering DEF reduction remains.

## Balancing & Future Review

- Initial Disruption duration of five seconds.
- Electrical Pulse interval of two seconds.
- One-second extension per consumed Lightning Discharge.
- Unlimited duration extensions.
- Electrical Pulse interruption duration inherited from fifth-stack Static Charge.
- Complete cancellation of enemy actions.
- Interruption of existing crowd-control effects.
- Interaction with ordinary Lightning milestone crowd control.
- Initial Discharge stun and activation-order differences.
- Retention of ordinary Lightning Discharge speed buffs.
- Universal Lightning Discharge buff limitations.
- Strongest remembered Charge replacement.
- Stability Barrier protection coefficient of 0.000005.
- Final Stability Barrier protection mechanics.
- Resistance interactions and future resistance reduction mechanics.
- Continued ordinary Fracture progression.
- Suspended Fracture decay.
- Complete removal of Fracture upon Disruption expiration.
- Fracture-specific cleansing behavior.
- Universal cleansing rules and targeted cleansing.
- Support participation attribution.
- Independent-party interactions.
- Universal physical combination rules.
- World Stabilization exceptions.
- Visual representation and combat readability.

## Related

- [[Status]]
- [[Impact]]
- [[Lightning]]
- [[Ice]]
- [[Shatter]]
- [[Thermal Fracture]]
- [[x Corrosion]]
- [[Conductive Wounds]]
- [[Shattering Voltage]]
- [[Damage Calculation]]
- [[Stability Barrier System]]