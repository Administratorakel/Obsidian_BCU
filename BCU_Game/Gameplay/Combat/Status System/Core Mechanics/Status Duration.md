# Status Duration

## Overview

The Status Duration system determines how statuses accumulate, remain active, refresh, extend, decay and expire.

### Core Principles

- Ordinary status pools generally possess shared durations.
- Independent status pools possess independent durations.
- Successful applications refresh eligible status durations, including equal-strength and weaker applications that do not replace retained stacks.
- Failed applications do not refresh durations.
- Fixed-duration effects follow their individual duration restrictions.
- Duration refreshing and stored-value replacement are separate mechanics.
- Duration refreshing does not restart scheduled DMG ticks or change a completed pool's completion timestamp.
- Individual status and combination mechanics can override universal duration rules where explicitly established.

See [[Status Application]] and [[Status Stacking]].

---

## 1. Duration Classifications

### Shared Duration

Multiple stacks within the same status pool share one expiration timer.

Successful applications can refresh this timer without replacing existing stacks.

### Independent Duration

Separate status pools or effects possess independent expiration timers.

Examples:

- Status pools belonging to independent parties.
- Primary and secondary physical status pools within the same ownership context.
- Independently accumulating and completed elemental sets.
- Personal buffs originating from status effects.
- Independently active elemental combinations.
- Detached Viral Stacks within [[Viral Wounds]].

### Fixed Duration

An effect possesses an individually defined duration that ordinary status applications cannot refresh.

Explicitly established refreshing, replacement or extension mechanics can override this restriction.

### Extended Duration

An effect possesses mechanics that increase its remaining duration beyond its ordinary default duration.

Extensions may be subject to:

- Diminishing returns.
- Maximum extension counts.
- Individual extension opportunities.
- Resistance interactions.
- Other individually defined restrictions.

---

## 2. Shared Status Duration

Ordinary fundamental status pools generally use a shared expiration timer per pool.

### General Rules

- Individual stacks do not possess independent expiration timers unless explicitly established.
- All retained stacks benefit from their pool's shared duration.
- Replacing an individual stack does not create an independent expiration timer.
- Equal-strength and weaker applications can still refresh an eligible shared duration.
- Independent parties cannot refresh each other's ordinary status pools.
- Successful applications refresh the shared duration only if the incoming duration exceeds the current remaining duration.
- Duration refreshing never shortens an existing duration.

**Resulting Duration = max(Current Remaining Duration, Incoming Duration)**

### Example

A primary Slash pool contains six stacks with two seconds remaining.

A successful Slash application is too weak to replace any existing primary stack.

The existing six primary stacks remain unchanged, but their shared duration is refreshed if the incoming duration is longer. The incoming stack is routed to the secondary pool, which independently receives its eligible refresh under Section 5A.

See [[Status Stacking]] and [[Status Ownership]].

---

## 3. Successful & Failed Duration Refreshing

### Successful Applications

Successful applications refresh eligible ordinary durations even when:

- The status pool is already full.
- The incoming stack is weaker than every existing stack.
- The incoming stack has equal stored offensive DMG to the weakest eligible stack.
- No existing stored stack is replaced.
- Effect Immunity suppresses the corresponding status effect.
- DMG Immunity prevents the resulting status DMG.

For physical statuses, the secondary timer is eligible for refreshing only through overflow applications after the primary pool is full (see Section 5A).

### Failed Applications

Failed applications do not refresh ordinary durations.

Examples:

- Failed Status Chance rolls.
- Applications prevented by Application Immunity.
- Applications prevented by explicit status restrictions.

### Individual Restrictions

Some effects prohibit ordinary duration refreshing.

Successful applications do not override these restrictions unless the individual mechanic explicitly permits it.

See [[Status Application]] and [[Status Resistance]].

---

## 4. Maintaining Existing Stacks

Successful duration refreshing can preserve existing powerful stacks indefinitely where ordinary refreshing is permitted.

### General Rules

- Existing stored offensive values remain unchanged.
- Expiration of originating offensive buffs does not reduce existing stored values.
- Equal-strength and weaker successful applications can maintain stronger stored stacks.
- Individual stack age does not inherently impose a maximum lifetime.
- Natural decay and cleansing can still remove retained stacks.
- Secondary physical stacks can only be maintained through eligible overflow applications while the primary pool is full.

### Balancing

Indefinite retention is accepted for now.

Potential issues involving temporary offensive buffs and exceptionally powerful stored stacks should be evaluated during balancing.

See [[Status Stacking]] and [[Status Balancing]].

---

## 5. Natural Physical Status Decay

Physical statuses generally use gradual stack decay rather than immediately removing their entire pool when the shared duration expires.

### General Rules

- Natural individual stack decay follows FIFO.
- The oldest applicable stack is removed first.
- Stored DMG does not determine natural decay priority.
- Remaining stacks retain their original stored properties and attribution.
- Each remaining pool restarts its applicable decay timer after a natural removal.
- Enhanced physical states follow their individually established decay and transition mechanics.
- Natural loss of primary completion discards the associated secondary pool, as described in Section 5A.

### Physical Status Lifecycles

- [[Slash]] / Laceration.
- [[Impact]] / Fracture.
- [[Puncture]] / Breach.

Each physical status individually determines:

- Its default duration.
- Its decay interval.
- Enhanced-state decay behavior.
- Transition back into ordinary stacks.
- Whether individual mechanics temporarily prevent decay.

The universal duration system does not replace these individual lifecycles.

---

## 5A. Primary & Secondary Physical Pool Durations

### Independent Timers

Each physical status within an ownership context has a primary pool of up to six active stacks and a secondary pool of up to six effectless stacks.

- The primary and secondary pools have independent shared expiration timers.
- Both pools naturally decay through FIFO, subject to Fracture's separate enhancement transition rules.
- Secondary stacks do not produce ordinary status effects or ordinary DMG ticks.
- A stack displaced from the primary pool into the secondary pool retains its original application timestamp, stored offensive properties, Damage Category and contributor attribution.
- Its retention in the secondary pool is governed by the secondary pool timer, not a separately running individual timer.

### Overflow & Refreshing

The primary pool must fill completely before subsequent applications overflow into the secondary pool.

- While the primary pool is incomplete, successful physical applications build and refresh the primary pool only, where permitted.
- Completing the primary pool makes future overflow possible but does not itself supply a secondary stack.
- Once the primary pool is full, an excess successful application routes either the displaced primary stack or the incoming stack into the secondary pool according to [[Status Stacking]].
- Such an overflow application refreshes both eligible pool timers, even if the secondary pool is full and the incoming value fails to replace any retained stack.
- Each eligible timer independently uses **max(Current Remaining Duration, Incoming Duration)**.
- Shorter incoming durations cannot shorten either timer.
- Equal-strength applications do not replace retained stacks; eligible refreshing and overflow still resolve.
- Fixed-duration effects and explicitly established individual restrictions remain applicable.

### Natural Loss of Primary Completion

If natural primary decay reduces the primary pool from six to fewer than six stacks:

- Its enhanced ordinary state ends according to the individual status rules.
- The entire secondary pool is immediately discarded, including its stored values, completion timestamp and timer.
- Secondary stacks do not automatically refill the primary pool.

Cleansing that reduces the primary pool below six also discards the secondary pool. See [[Status Cleansing]].

### Combination Consumption Exception

Consumption of the completed primary physical pool through a valid combination is not natural decay or cleansing.

- When both physical pools are eligible for the same combination, the primary pool takes consumption priority.
- Consuming the primary pool does not discard the remaining secondary pool.
- The secondary pool retains its remaining duration, stored properties and completion timestamp if still complete.
- Existing secondary stacks remain effectless and decay independently.
- New physical applications must rebuild the primary pool before further overflow can replenish or refresh the secondary pool.
- A completed secondary pool remains eligible for a compatible combination while the primary pool is incomplete following combination consumption.
- If consumed, the secondary pool and its timer end without consuming or weakening the primary pool.
- If no eligible combination consumes a completed secondary pool, its ordinary retention, refresh eligibility and decay rules continue.

### Fracture Exception

[[Impact]] retains its additional Fracture enhancement progression alongside primary and secondary Impact accumulation.

- Primary Impact and Fracture enhancement share one timer.
- Secondary Impact possesses its own independent timer.
- Fracture becomes eligible for combinations at Fracture (0); six enhancement stacks are not required.
- Additional applications after primary Impact completion can simultaneously contribute to enhancement progression and secondary accumulation under the applicable strength and routing rules.
- Fracture enhancement decay removes its oldest applicable enhancement before the primary pool loses completion. It does not remove secondary stacks or reset their timer.
- Fracture (0) naturally reverting to Impact (5) discards the secondary pool.
- Consuming the secondary Impact pool for a combination leaves primary Impact and Fracture enhancement unchanged.
- Consuming primary Fracture incorporates its existing enhancement progression according to the individual combination, while the independent secondary pool survives.

### Example

A group has completed Laceration and accumulated six secondary Slash stacks. The primary pool is consumed by a combination.

- The primary pool is empty.
- The secondary pool retains all six stacks and its existing remaining duration.
- Applying two new Slash stacks refreshes only the rebuilding primary pool.
- A compatible completed elemental set can consume the still-complete secondary pool without requiring the primary pool to be full again.
- If the secondary pool is not consumed, it naturally decays unless later eligible overflow refreshes it.

See [[Status Stacking]], [[Status Combinations]], [[Slash]], [[Impact]] and [[Puncture]].

---

## 6. Elemental Status Durations

Elemental statuses can possess multiple independently functioning duration mechanics.

Examples:

- Ordinary accumulating stacks.
- Completed elemental sets.
- Sixth-stack payoffs.
- Personal buffs.
- Specialized damage effects.
- Combination-specific effects.

### General Rules

- Accumulating and completed sets do not inherently share their durations.
- Individual mechanics determine whether their durations interact.
- Ordinary elemental applications do not universally refresh completed elemental effects.
- Completed sets may use fixed or refreshable durations.
- Elemental expiration does not universally follow physical FIFO decay.
- The new strict individual-stack replacement rule does not automatically abolish an explicitly established whole-set or combination replacement exception.

### Individual Elemental Mechanics

See:

- [[Fire]]
- [[Ice]]
- [[Lightning]]
- [[Poison]]

---

## 7. Completed-Set Duration Refreshing

Completed sets follow their individual duration classifications.

### Refreshable Completed Sets

A newly completed set can refresh an existing completed set even when its stored values are weaker.

### Fixed-Duration Completed Sets

A weaker completed set does not ordinarily refresh an existing fixed-duration set.

Stronger or equally strong completed sets can replace the existing set where the applicable whole-set replacement mechanic permits it.

### General Replacement Overview

| Incoming Set | Stored Values | Refreshable Duration | Fixed Duration |
|---|---|---|---|
| Stronger | Replaced where permitted | Refreshed | New default duration where permitted |
| Equal | Replaced only where whole-set rules permit | Refreshed where permitted | New default duration only where replacement is permitted |
| Weaker | Preserved | Refreshed | Unchanged |

### Individual Exceptions

Completed-set mechanics may:

- Prohibit replacement.
- Prohibit refreshing.
- Preserve extended durations.
- Use specialized duration inheritance.
- Allow refreshing only through specific events.

Individual stack comparisons require strictly higher stored offensive DMG for replacement. Whole-set replacement mechanics are distinct and must follow their individually applicable rules; remaining legacy equal-strength whole-set rules require separate reconciliation where necessary.

See [[Status Stacking]].

---

## 8. Fixed-Duration Effects

Fixed-duration effects cannot ordinarily be maintained through repeated fundamental status applications.

### General Rules

- Ordinary successful applications do not refresh fixed-duration effects.
- Ordinary Duration Resistance does not shorten fixed-duration effects.
- Stronger or equally strong whole-set replacement can begin a new duration where explicitly permitted.
- Explicit duration-extension mechanics remain possible.
- Individual mechanics may define additional exceptions.

### Examples

- Poisonous Strikes possesses a fixed five-second duration.
- Short Circuit possesses an individually defined fixed duration.

See [[Poison]] and [[Short Circuit]].

### Physical Combination Exception

An enemy-wide physical combination can receive duration refreshing through eligible contributions only where its individual rules permit it.

A fixed-duration combination is not automatically refreshed by ordinary applications, constituent improvement or cross-party participation. For example, [[Cauterization]] and [[Frozen Wounds]] have individually established non-refreshing constituent improvement mechanics, whereas [[Viral Wounds]] explicitly permits attached-stack refreshing.

See [[Status Combinations]].

---

## 9. Combination Duration Refreshing

Combination duration refreshing distinguishes between:

- The retained stored combination values.
- The remaining duration.
- Duration-extension progression.
- Combination participation.

The following general whole-combination contribution rules apply only where the corresponding combination permits such replacement or refreshing. Individual constituent improvements are not automatically whole-combination replacements.

### Weaker Activations

When an eligible weaker activation contributes to an existing combination under its applicable whole-combination rules:

- Existing stored values are preserved.
- Existing DMG attribution is preserved.
- Existing diminishing returns progression is preserved.
- The remaining duration is refreshed only if refreshing is permitted and the incoming default duration is longer.
- The contributing party receives its applicable participation registration and credit.

### Stronger or Equal Activations

When an eligible stronger or equally strong activation replaces an existing whole combination under an explicitly applicable replacement rule:

- Stored combination values are replaced.
- Future DMG attribution is updated.
- Diminishing returns progression resets unless individually established differently.
- The longer duration between the current remaining duration and incoming default duration is retained where refreshing is permitted.

### Universal Combination Refresh Formula

**Resulting Duration = max(Current Remaining Duration, Incoming Default Duration)**

This formula applies where combination refreshing or replacement is permitted.

### Example

Assuming a default combination duration of five seconds and a mechanic permitting whole-combination replacement for equal-strength contributions:

| Incoming Activation | Current Remaining Duration | Resulting Duration | Diminishing Returns |
|---|---:|---:|---|
| Weaker | 3s | 5s | Preserved |
| Weaker | 7s | 7s | Preserved |
| Equal | 3s | 5s | Reset |
| Equal | 7s | 7s | Reset |
| Stronger | 3s | 5s | Reset |
| Stronger | 7s | 7s | Reset |

This example does not authorize equal-strength individual-stack replacement or refreshing a combination that prohibits refreshing.

### Important Distinction

Replacing a combination does not necessarily remove its previously accumulated duration extensions.

The remaining duration can be inherited while its extension progression resets.

### Specialized Progression

Duration-extension diminishing returns progression is distinct from other specialized combination progression.

Individual combinations determine whether their specialized progression is reset, inherited or recalculated upon replacement.

### Combination Priority

New combinations and genuine combination progression share the highest priority. Maintenance, including eligible duration refreshing and stored-value improvements without genuine progression, has lower priority. Ordinary sixth-stack payoffs resolve afterward.

A duration refresh does not itself grant combination progression or alter a completed constituent pool's FIFO priority.

See [[Status Combinations]], [[Status Ownership]] and [[World Stabilization]].

---

## 9A. Viral Wounds Duration

[[Viral Wounds]] uses one shared timer for attached Viral Stacks and independently expiring detached Viral Stacks.

### Attached Stacks

- All attached Viral Stacks share a five-second duration (current design value).
- Every successful eligible Viral activation refreshes all attached stacks, regardless of which eligible group or solo player performed it.
- Eligible maintenance refreshes duration even if no incorporated stack is improved.
- Attached stacks expire simultaneously when their shared timer reaches zero.
- Ordinary maintenance does not change individual Viral Stack application timestamps or FIFO cleansing order.

### Detached Stacks

- When an owning solo identity joins a group, or an owning group dissolves, its attached Viral Stack detaches irreversibly.
- Joining or leaving a continuing group does not detach that group's stack.
- A detached stack retains its remaining duration at detachment and expires independently.
- Later Viral activations cannot refresh a detached stack or reattach it.
- Detached stacks retain full vulnerability and occupy their slots until natural expiration, cleansing or valid strength-based replacement.
- At maximum capacity, an eligible stronger combination can replace one detached stack only if it is the weakest Viral Stack overall (detached stacks take priority among equally weak retained stacks). The new attached stack has a new application timestamp; other detached durations are unchanged.
- If all four stacks are detached and replacement is unavailable, Viral activation is ineligible; no sets are consumed merely to improve stored values without any refreshable stack.

### Combination Lifetime

- Viral Wounds and its shared incorporated Slash and Poison sets remain functional while any Viral Stack remains, including exclusively detached stacks.
- Expiration or cleansing of an individual Viral Stack does not remove its incorporated damage contributions while the combination remains active.
- The final stack's removal ends the combination and its incorporated sets.
- A valid activation at the exact expiration boundary resolves before expiration; detached stacks still cannot be refreshed.
- Immunity and invulnerability do not suspend Viral durations.

See [[Viral Wounds]] for complete contribution registration, progression, maintenance, replacement, cleansing and priority rules.

---

## 10. Cross-Party Duration Refreshing

### Ordinary Status Pools

Ordinary status pools belonging to independent parties possess independent durations.

- One party's successful applications cannot refresh another party's ordinary status pool.
- Each party must maintain its own status applications.
- Ordinary status DMG and stored values remain independently attributed.
- The same ownership restrictions apply to primary and secondary physical pool timers.

### Elemental Combinations

Elemental combinations remain party-specific by default.

Independent parties do not ordinarily refresh each other's elemental combinations.

### Physical Combinations

Physical combinations are enemy-wide effects under the applicable individual ownership framework.

An eligible independent party can contribute to an existing physical combination where its rules permit.

Depending on its contribution and the applicable individual rules:

- The existing combination can be refreshed.
- The existing combination can be replaced where whole-combination replacement is permitted.
- Existing extended duration can be retained.
- Diminishing returns progression can be reset through eligible whole-combination replacement.
- Individual constituent values can be improved without refreshing duration where that is the established mechanic.

The older once-per-party contribution restriction applies only where it remains an established individual mechanic. It is not a universal prohibition against repeated eligible maintenance or constituent improvement. In particular, Viral Wounds permits repeated maintenance independently of the one-attached-stack-per-owner limit.

World Stabilization and individual participation restrictions remain applicable. Shared physical combination ownership and stabilization rules require reconciliation with the latest individual notes in [[Status Combinations]] and [[World Stabilization]].

See [[Status Ownership]], [[Status Combinations]] and [[World Stabilization]].

---

## 11. Duration Extensions

Duration extensions increase an effect's remaining duration through explicitly established mechanics.

### General Rules

- Duration extensions are distinct from ordinary duration refreshing.
- Each combination individually determines its extension mechanics.
- No mandatory universal extension formula exists.
- Extension values may be fixed, proportional or calculated through diminishing returns.
- Extension opportunities may be limited or unlimited.
- Extensions do not inherently replace stored DMG or other stored properties.

### Possible Extension Triggers

Depending on the individual mechanic:

- Successful status applications.
- Successful normal attacks.
- Specific ability hits.
- Completed status sets.
- Contributions from eligible players.
- Other explicitly established events.

The number of incoming stacks does not inherently determine the number of extension events.

See [[Status Application]].

---

## 12. Diminishing Returns

Individual duration-extension mechanics can use diminishing returns.

### Formula Configuration

Each combination individually determines:

- Its initial extension value.
- Its diminishing returns formula.
- Its progression rate.
- Its maximum extension count, if applicable.
- Its maximum additional duration, if applicable.

Multiple combinations may use identical formulas, but this is not mandatory.

### Independent Progression

If a combination possesses multiple independent extension mechanics using diminishing returns, each mechanic possesses its own progression counter.

Using one extension mechanic does not inherently advance another mechanic's diminishing returns progression.

### Progression Reset

Diminishing returns progression resets when:

- The corresponding effect ends.
- The corresponding whole effect is successfully replaced, unless individually established differently.

Diminishing returns progression does not reset through ordinary duration refreshing.

Weaker cross-party contributions also preserve existing progression under the general contribution rules. Individual stack or constituent improvement does not inherently constitute whole-effect replacement.

---

## 13. Limited & Unlimited Extensions

Individual combinations can support limited or unlimited extension opportunities.

### Limited Extensions

An extension mechanic possesses a maximum number of successful extension events.

After reaching this limit, further qualifying events cannot extend the duration.

### Unlimited Extensions

An extension mechanic does not possess a maximum extension count.

Further qualifying events can continue extending the duration.

Diminishing returns may limit the total attainable additional duration despite an unlimited number of extension opportunities.

### Illustrative Example

| Extension | Limited Extensions | Unlimited Extensions |
|---|---:|---:|
| 1st | +1.000s | +1.000s |
| 2nd | +0.500s | +0.500s |
| 3rd | +0.250s | +0.250s |
| 4th | +0.125s | +0.125s |
| 5th | None | +0.0625s |
| Further | None | Progressively smaller |

In this illustrative example:

- Limited extensions provide a maximum additional duration of 1.875 seconds.
- Unlimited extensions approach two seconds of total additional duration.

These values are illustrative and do not establish a universal formula.

See [[Status Balancing]].

---

## 14. Duration & Resistance

### Physical Statuses

Physical statuses currently ignore duration adjustments originating from resistance. This includes primary and secondary physical pool durations.

### Physical Combinations

Physical combinations currently ignore duration adjustments originating from resistance.

This includes applicable duration extensions.

### Elemental Statuses & Combinations

Elemental statuses and elemental combinations follow their individually established resistance and duration mechanics.

Examples:

- Freeze duration.
- Freeze extensions.
- Dynamic resistance interactions.
- Resistance-dependent effect suppression.

### World Stabilization

World Stabilization durations cannot be modified through:

- Status Resistance.
- Duration modifiers.
- Cleansing.
- Immunity.

See [[Status Resistance]], [[Ice]] and [[World Stabilization]].

### Balancing

Physical duration immunity to resistance is accepted for now and may be reconsidered after gameplay testing.

---

## 15. Duration & DMG Tick Timing

Status expiration timers and scheduled DMG ticks are independent mechanics.

### Duration Refreshing

Refreshing a status duration does not restart its existing DMG tick schedule.

### Duration Extensions

Extending a status duration does not restart its existing DMG tick schedule.

### Individual Stack Replacement

Replacing an individual damaging stack preserves the shared DMG tick schedule.

The updated stored values are used during the next scheduled tick.

Secondary physical stacks do not produce ordinary DMG ticks. A displaced primary stack ceases contributing to the primary pool's DMG when removed from it. Its stored properties remain available for subsequent eligible incorporation into a combination.

### Completed-Set Replacement

Replacing an entire completed DoT set restarts its applicable DMG tick schedule unless individually established differently.

### Individual Exceptions

Specialized status effects may define alternative tick behavior. The exact interaction of independently active ordinary Laceration and incorporated Laceration tick schedules remains a cross-system implementation detail.

See [[Status Damage]].

---

## 16. Simultaneous Application & Expiration

If a successful status application occurs on the same simulation tick that the corresponding status would expire, the application receives priority over expiration.

### General Rules

- Eligible refreshing occurs before natural expiration.
- Eligible replacement occurs before natural expiration.
- Failed applications cannot prevent expiration.
- Individual fixed-duration restrictions continue to apply.
- Secondary pool refresh eligibility follows the overflow rule; an application rebuilding an incomplete primary pool does not independently prevent secondary expiration.

This allows players to maintain an eligible status until its expiration boundary.

### Final Scheduled DMG Tick

If a scheduled DoT tick occurs at the exact moment the corresponding status expires:

- The final scheduled tick deals its applicable DMG.
- Natural expiration is resolved afterward.

### Combination Reevaluation

- When applicable World Stabilization restrictions expire, immediately reevaluate prepared combinations.
- When an active combination expires and releases a restriction on another combination, immediately reevaluate eligible prepared combinations, provided applicable World Stabilization and other restrictions permit activation.
- No new application is required solely to trigger reevaluation.
- All relevant required sets must still be complete and eligible.
- Resolve eligible combinations sequentially under the universal priority hierarchy, reevaluating after each activation and preventing double consumption of any completed set.
- Within the same priority tier, elemental and physical combinations have equal priority; competing combinations use the oldest eligible completed partner set first.
- Truly identical priority and completion timestamps are resolved randomly, not by stored DMG or a fixed status order.

See [[Status Application]], [[Status Damage]], [[Status Combinations]] and [[World Stabilization]].

---

## 16A. Completion Timestamps & FIFO Priority

A pool's completion timestamp is distinct from its expiration timer and the application timestamps of individual retained stacks.

- A pool receives a completion timestamp when it reaches its applicable completion threshold.
- Primary and secondary physical pools track their completion independently.
- Successful individual stack replacement does not change a still-complete pool's completion timestamp.
- Duration refreshing does not change a pool's completion timestamp.
- Losing and subsequently regaining completion establishes a new completion timestamp.
- Consumption removes the consumed pool's completion timestamp; a later independently rebuilt completed pool receives a new one.
- Primary consumption does not reset the surviving secondary pool's completion timestamp.
- Secondary consumption does not reset the surviving primary pool's completion timestamp.
- The primary-first consumption rule applies when both physical pools are eligible for the same combination.
- Fracture reaches its primary completion threshold at Fracture (0). Additional enhancement progression does not itself reset primary completion priority.

Individual stack FIFO order remains separate. A newly applied replacement stack retains its own application timestamp; a displaced primary stack retains its original timestamp when routed into the secondary pool.

See [[Status Stacking]] and [[Status Combinations]].

---

## 17. Duration During Cleansing

### Partial Cleansing

When cleansing removes some but not all stacks from an ordinary status pool:

- Remaining stacks retain their current shared duration.
- Cleansing does not refresh the remaining duration.
- Cleansing does not inherently shorten the remaining duration.
- Ordinary physical cleansing affects both primary and secondary pools according to the applicable cleansing rules.
- If the primary pool falls below six stacks due to cleansing, the entire secondary pool and its timer are discarded.
- A surviving secondary pool retains its independent remaining duration.
- Limited Impact cleansing removes Fracture enhancement stacks first through FIFO, then underlying primary stacks once enhancement reaches zero. Secondary Impact is also subject to cleansing.

Exact cleansing quantities and any individual exceptions are governed by [[Status Cleansing]].

### Complete Cleansing

When an entire status effect is removed, its associated duration ends. Complete ordinary physical cleansing removes both primary and secondary pools and their timers.

### Combination Cleansing

Cleansing can remove active combinations unless explicitly prevented.

Removing a combination through cleansing does not trigger World Stabilization under the applicable general cleansing rule.

The world has not reached the point where natural stabilization is required.

Existing World Stabilization durations cannot be cleansed.

### Partial Cleansing Progression

Partial cleansing preserves existing DMG tick schedules, duration-extension counters and diminishing returns progression where the corresponding effect survives.

Partial Viral cleansing does not refresh attached or detached durations and does not remove the shared incorporated sets while any Viral Stack remains.

### Physical Combination Constituent Restoration

Where cleansing a physical combination restores ordinary constituent pools:

- The restored ordinary constituent status pools receive their respective default durations.
- The previous combination duration is not transferred.
- Combination-specific duration-extension progression is removed.

The actual constituent reconstruction method and recipient groups follow the applicable cleansing framework and individual combination rules. [[Viral Wounds]] is an explicit exception: full Viral cleansing removes its incorporated sets without returning them to ordinary or secondary pools.

Complete entity cleansing removes any restored constituent statuses.

See [[Status Cleansing]] and [[World Stabilization]].

---

## 18. Duration During Immunity

Temporary immunity does not inherently suspend an existing status duration.

### Effect Immunity

An existing status may remain active while its corresponding effects are suppressed.

### DMG Immunity

An existing damaging status may remain active while its DMG is prevented.

### Application Immunity

Application Immunity prevents new applications.

Existing statuses remain unless the immunity explicitly includes their removal.

### Immunity Expiration

When temporary immunity expires, remaining active statuses can become effective again according to their respective mechanics.

Immunity does not inherently grant a new duration or refresh an existing timer.

See [[Status Resistance]].

---

## 19. Duration During Party Changes

### Merging Ordinary Status Pools

When ordinary status pools merge under the existing ownership framework:

- The strongest eligible stacks are retained according to stored offensive DMG.
- The merged pool inherits the longest remaining duration.
- Merging does not reset the shared duration.

The precise merging behavior for secondary physical pools, their independent durations and completion timestamps remains a cross-system ownership detail. No free duration reset or additional completion is established here.

### Merging Completed Sets

When completed sets merge:

- The strongest completed set is retained intact.
- Equally strong sets prioritize the newer completed set under the existing whole-set merging rule.
- The retained set keeps its own remaining duration.
- Merging does not refresh or reactivate the completed set.

### Leaving a Party

Previously contributed stacks remain within their original party pool under the existing ownership rules.

Leaving does not inherently alter their duration.

### Party Disbanding

Existing shared pools remain until expiration under the existing ownership rules.

Disbanded pools cannot receive further ordinary applications or duration refreshing.

Existing enemy-wide physical combinations remain active according to their respective mechanics.

### Viral Wounds Detachment

Viral Wounds follows its explicitly established attachment and detachment rules in Section 9A. These rules do not automatically apply to other statuses or ordinary physical pools.

See [[Status Ownership]] and [[Viral Wounds]].

---

## 20. Duration During Contributor Absence

Existing status effects persist when their originating contributor:

- Dies.
- Disconnects.
- Leaves the map.
- Leaves the corresponding party.

Existing stored values, attribution and remaining durations are preserved.

Personal buffs and specialized contributor-dependent effects follow their individual mechanics. Viral Stack detachment remains governed by its owning group or solo identity rather than individual damage attribution.

See [[Status Ownership]].

---

## 21. Duration During Enemy Transformation

When an enemy transforms without dying, its existing statuses remain active by default.

This includes:

- Ordinary status stacks.
- Enhanced physical statuses.
- Secondary physical pools.
- Completed elemental sets.
- Active combinations.
- World Stabilization restrictions.

Existing remaining durations are preserved.

Individual transformations may explicitly remove or modify existing effects.

---

## 22. Duration During Enemy Disengagement

Enemy disengagement does not immediately reset existing status effects.

### General Rules

- Existing statuses continue their normal duration and expiration behavior.
- Existing combinations remain active until their applicable expiration or removal.
- World Stabilization continues normally.
- The enemy gradually regenerates HP.
- Existing effects are not automatically removed solely because combat has ended.

### Lore

Enemy recovery represents the world gradually stabilizing the enemy after combat.

The world does not immediately erase the consequences of combat.

### Remaining Development

- Enemy HP regeneration rate.
- Recovery initiation conditions.
- Participation credit reset conditions.
- Interactions between recovery and ongoing status DMG.
- Enemy-specific disengagement exceptions.

See [[Targeting and Aggro]] and [[Participation and Loot]].

---

## 23. Duration Inheritance Through Spreading

Statuses transferred through spreading receive their ordinary default duration unless explicitly established differently.

### General Rules

- Original remaining duration is not automatically inherited.
- Original contributor attribution is preserved.
- Applicable stored offensive values are preserved.
- Receiving status pools follow ordinary refreshing and replacement rules, including physical overflow routing where applicable.
- Individual spreading mechanics can define alternative duration behavior.

See [[Status Spreading]].

---

## 24. Special Rules & Exceptions

Individual status and combination mechanics take priority over universal duration rules when explicitly established.

Potential exceptions include:

- Locked durations.
- Prohibited refreshing.
- Prohibited extensions.
- Independent extension counters.
- Specialized decay intervals.
- Duration inheritance.
- Resistance-dependent durations.
- Suspended decay.
- Alternative expiration conditions.
- Irreversible detached-stack expiration.

Exceptions must be documented within their respective individual notes.

Where applicable, relevant exceptions should also be communicated to players through status descriptions, tooltips or combat feedback.

See [[Status Visuals]].

---

## 25. Superseded Duration & Priority Rules

The following older interpretations are superseded by the completed secondary accumulation, Fracture and universal combination priority review:

- Treating all ordinary physical stacks within one ownership context as one timer without distinguishing primary and secondary pools.
- Refreshing a secondary pool while the primary pool is incomplete and is being rebuilt after combination consumption.
- Automatically discarding the secondary pool when primary completion is lost specifically through valid combination consumption.
- Giving Fracture enhancement a third independent duration timer.
- Removing secondary Impact stacks solely because a Fracture enhancement decays.
- Resetting completed pool FIFO priority through ordinary stack replacement or refreshing.
- Requiring another application after an applicable stabilization restriction or blocking combination expires before checking already prepared sets.
- Using stored DMG or fixed internal status order to break genuinely simultaneous equal-priority combination ties.
- Automatically refreshing fixed-duration physical combinations through constituent improvement or cross-party contributions without individual permission.

See [[Status Stacking]], [[Status Combinations]], [[World Stabilization]] and the individual status notes.

---

## Remaining Development

- Review individual physical decay intervals and numerical base durations, including secondary pool intervals.
- Review elemental accumulating and completed-set timers.
- Reconcile remaining legacy combination duration restrictions with individually established cross-party refreshing and constituent improvement rules.
- Finalize individual extension formulas and progression limits.
- Evaluate powerful stack retention during balancing.
- Evaluate cross-party refreshing of fixed-duration combinations where explicitly permitted.
- Review potential Duration modifiers.
- Review potential DMG tick-frequency modifiers.
- Establish enemy disengagement and recovery mechanics.
- Review Otherworldly duration mechanics individually.
- Resolve secondary pool merging and completion timestamp inheritance under party ownership changes without inventing new duration rules.
- Resolve ordinary versus incorporated Laceration tick scheduling and other deferred technical event-ordering details.
- Synchronize remaining linked notes with the finalized universal priority, secondary accumulation and Fracture rules.

See [[Status Balancing]] and [[Status Consolidation]].

---

## Related Notes

- [[Status]]
- [[Status Application]]
- [[Status Stacking]]
- [[Status Damage]]
- [[Status Ownership]]
- [[Status Resistance]]
- [[Status Combinations]]
- [[Status Cleansing]]
- [[Status Spreading]]
- [[World Stabilization]]
- [[Status Balancing]]
- [[Status Visuals]]
- [[Targeting and Aggro]]
- [[Participation and Loot]]
- [[Slash]]
- [[Impact]]
- [[Puncture]]
- [[Viral Wounds]]
