# Status Duration

## Overview

The Status Duration system determines how statuses accumulate, remain active, refresh, extend, decay and expire.

### Core Principles

- Ordinary status pools generally possess shared durations.
- Independent status pools possess independent durations.
- Successful applications refresh eligible status durations.
- Failed applications do not refresh durations.
- Fixed-duration effects follow their individual duration restrictions.
- Duration refreshing and stored-value replacement are separate mechanics.
- Duration refreshing does not restart scheduled DMG ticks.
- Individual status and combination mechanics can override universal duration rules.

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
- Independently accumulating and completed elemental sets.
- Personal buffs originating from status effects.
- Independently active elemental combinations.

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

Ordinary fundamental status pools generally use a shared expiration timer.

### General Rules

- Individual stacks do not possess independent expiration timers unless explicitly established.
- All retained stacks benefit from the shared duration.
- Replacing an individual stack does not create an independent expiration timer.
- Rejected weaker applications can still refresh the shared duration.
- Independent parties cannot refresh each other's ordinary status pools.
- Successful applications refresh the shared duration only if the incoming duration exceeds the current remaining duration.
- Duration refreshing never shortens an existing duration.
**Resulting Duration = max(Current Remaining Duration, Incoming Duration)**

### Example

A Slash pool contains six stacks with two seconds remaining.

A successful Slash application is too weak to replace any existing stack.

The existing six stacks remain unchanged, but their shared duration is refreshed.

See [[Status Stacking]] and [[Status Ownership]].

---

## 3. Successful & Failed Duration Refreshing

### Successful Applications

Successful applications refresh eligible ordinary durations even when:

- The status pool is already full.
- The incoming stack is weaker than every existing stack.
- No existing stored stack is replaced.
- Effect Immunity suppresses the corresponding status effect.
- DMG Immunity prevents the resulting status DMG.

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
- Weaker successful applications can maintain stronger stored stacks.
- Individual stack age does not inherently impose a maximum lifetime.
- Natural decay and cleansing can still remove retained stacks.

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
- Enhanced physical states follow their individually established decay and transition mechanics.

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

Stronger or equally strong completed sets can replace the existing set where replacement is permitted.

### General Replacement Overview

| Incoming Set | Stored Values | Refreshable Duration | Fixed Duration |
|---|---|---|---|
| Stronger | Replaced | Refreshed | New default duration |
| Equal | Replaced | Refreshed | New default duration |
| Weaker | Preserved | Refreshed | Unchanged |

### Individual Exceptions

Completed-set mechanics may:

- Prohibit replacement.
- Prohibit refreshing.
- Preserve extended durations.
- Use specialized duration inheritance.
- Allow refreshing only through specific events.

See [[Status Stacking]].

---

## 8. Fixed-Duration Effects

Fixed-duration effects cannot ordinarily be maintained through repeated fundamental status applications.

### General Rules

- Ordinary successful applications do not refresh fixed-duration effects.
- Ordinary Duration Resistance does not shorten fixed-duration effects.
- Stronger or equally strong replacement can begin a new duration where permitted.
- Explicit duration-extension mechanics remain possible.
- Individual mechanics may define additional exceptions.

### Examples

- Poisonous Strikes possesses a fixed five-second duration.
- Short Circuit possesses an individually defined fixed duration.

See [[Poison]] and [[Short Circuit]].

### Physical Combination Exception

Enemy-wide physical combinations may receive duration refreshing through eligible independent party contributions despite otherwise possessing a fixed duration.

This exception is accepted for now and remains subject to balancing.

See [[Status Combinations]].

---

## 9. Combination Duration Refreshing

Combination duration refreshing distinguishes between:

- The retained stored combination values.
- The remaining duration.
- Duration-extension progression.
- Combination participation.

### Weaker Activations

When an eligible weaker activation contributes to an existing combination:

- Existing stored values are preserved.
- Existing DMG attribution is preserved.
- Existing diminishing returns progression is preserved.
- The remaining duration is refreshed only if the incoming default duration is longer.
- The contributing party receives its applicable participation registration and credit.

### Stronger or Equal Activations

When an eligible stronger or equally strong activation replaces an existing combination:

- Stored combination values are replaced.
- Future DMG attribution is updated.
- Diminishing returns progression resets.
- The longer duration between the current remaining duration and incoming default duration is retained.

### Universal Combination Refresh Formula

**Resulting Duration = max(Current Remaining Duration, Incoming Default Duration)**

This formula applies where combination refreshing or replacement is permitted.

### Example

Assuming a default combination duration of five seconds:

| Incoming Activation | Current Remaining Duration | Resulting Duration | Diminishing Returns |
|---|---:|---:|---|
| Weaker | 3s | 5s | Preserved |
| Weaker | 7s | 7s | Preserved |
| Equal | 3s | 5s | Reset |
| Equal | 7s | 7s | Reset |
| Stronger | 3s | 5s | Reset |
| Stronger | 7s | 7s | Reset |

### Important Distinction

Replacing a combination does not necessarily remove its previously accumulated duration extensions.

The remaining duration can be inherited while its extension progression resets.

### Specialized Progression

Duration-extension diminishing returns progression is distinct from other specialized combination progression.

Individual combinations determine whether their specialized progression is reset, inherited or recalculated upon replacement.

See [[Status Combinations]] and [[Status Ownership]].

---

## 10. Cross-Party Duration Refreshing

### Ordinary Status Pools

Ordinary status pools belonging to independent parties possess independent durations.

- One party's successful applications cannot refresh another party's ordinary status pool.
- Each party must maintain its own status applications.
- Ordinary status DMG and stored values remain independently attributed.

### Elemental Combinations

Elemental combinations remain party-specific.

Independent parties do not ordinarily refresh each other's elemental combinations.

### Physical Combinations

Physical combinations are enemy-wide effects.

An eligible independent party can contribute to an existing physical combination.

Depending on its contribution:

- The existing combination can be refreshed.
- The existing combination can be replaced.
- Existing extended duration can be retained.
- Diminishing returns progression can be reset through replacement.

Each participating party can contribute to the same active physical combination only once.

Further activation becomes possible after the combination ends and the applicable World Stabilization restriction expires.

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
- The corresponding effect is successfully replaced.

Diminishing returns progression does not reset through ordinary duration refreshing.

Weaker cross-party contributions also preserve existing progression.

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

Physical statuses currently ignore duration adjustments originating from resistance.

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

### Completed-Set Replacement

Replacing an entire completed DoT set restarts its applicable DMG tick schedule.

### Individual Exceptions

Specialized status effects may define alternative tick behavior.

See [[Status Damage]].

---

## 16. Simultaneous Application & Expiration

If a successful status application occurs on the same simulation tick that the corresponding status would expire, the application receives priority over expiration.

### General Rules

- Eligible refreshing occurs before natural expiration.
- Eligible replacement occurs before natural expiration.
- Failed applications cannot prevent expiration.
- Individual fixed-duration restrictions continue to apply.

This allows players to maintain an eligible status until its expiration boundary.

### Final Scheduled DMG Tick

If a scheduled DoT tick occurs at the exact moment the corresponding status expires:

- The final scheduled tick deals its applicable DMG.
- Natural expiration is resolved afterward.

See [[Status Application]] and [[Status Damage]].

---

## 17. Duration During Cleansing

### Partial Cleansing

When cleansing removes some but not all stacks from an ordinary status pool:

- Remaining stacks retain their current shared duration.
- Cleansing does not refresh the remaining duration.
- Cleansing does not inherently shorten the remaining duration.

### Complete Cleansing

When an entire status effect is removed, its associated duration ends.

### Combination Cleansing

Cleansing can remove active combinations unless explicitly prevented.

Removing a combination through cleansing does not trigger World Stabilization.

The world has not reached the point where natural stabilization is required.

Existing World Stabilization durations cannot be cleansed.

### Partial Cleansing Progression

Partial cleansing preserves existing DMG tick schedules, duration-extension counters and diminishing returns progression.

### Physical Combination Constituent Restoration

When a physical combination is cleansed:

- Both resulting ordinary constituent status pools receive their respective default durations.
- The previous combination duration is not transferred.
- Combination-specific duration-extension progression is removed.

Complete entity cleansing removes the restored constituent statuses.

See [[Status Cleansing]].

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

When ordinary status pools merge:

- The strongest eligible stacks are retained.
- The merged pool inherits the longest remaining duration.
- Merging does not reset the shared duration.

### Merging Completed Sets

When completed sets merge:

- The strongest completed set is retained intact.
- Equally strong sets prioritize the newer completed set.
- The retained set keeps its own remaining duration.
- Merging does not refresh or reactivate the completed set.

### Leaving a Party

Previously contributed stacks remain within their original party pool.

Leaving does not inherently alter their duration.

### Party Disbanding

Existing shared pools remain until expiration.

Disbanded pools cannot receive further ordinary applications or duration refreshing.

Existing enemy-wide physical combinations remain active according to their respective mechanics.

See [[Status Ownership]].

---

## 20. Duration During Contributor Absence

Existing status effects persist when their originating contributor:

- Dies.
- Disconnects.
- Leaves the map.
- Leaves the corresponding party.

Existing stored values, attribution and remaining durations are preserved.

Personal buffs and specialized contributor-dependent effects follow their individual mechanics.

See [[Status Ownership]].

---

## 21. Duration During Enemy Transformation

When an enemy transforms without dying, its existing statuses remain active by default.

This includes:

- Ordinary status stacks.
- Enhanced physical statuses.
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
- Receiving status pools follow ordinary refreshing and replacement rules.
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

Exceptions must be documented within their respective individual notes.

Where applicable, relevant exceptions should also be communicated to players through status descriptions, tooltips or combat feedback.

See [[Status Visuals]].

---

## Remaining Development

- Review individual physical decay intervals.
- Review elemental accumulating and completed-set timers.
- Reconcile existing combination duration restrictions with cross-party refreshing.
- Finalize individual extension formulas and progression limits.
- Evaluate powerful stack retention during balancing.
- Evaluate cross-party refreshing of fixed-duration combinations.
- Review potential Duration modifiers.
- Review potential DMG tick-frequency modifiers.
- Establish enemy disengagement and recovery mechanics.
- Review Otherworldly duration mechanics individually.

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