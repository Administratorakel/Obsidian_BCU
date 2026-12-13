# Short Circuit

## Overview

- **Combination:** [[Puncture]] + [[Lightning]]
- **Required States:** Breach + Lightning Discharge
- **Category:** Physical + Elemental
- **Identity:** Stability Barrier destruction, additional electrical DMG and progressive group empowerment.
- **Duration:** 5 seconds (provisional).
- **Maximum Personal Attack Speed Stacks:** 10.
- **Personal Buff Duration:** 5 seconds, refreshable.
- **Cleansable:** Yes.

Short Circuit embeds accumulated electrical Charge into the compromised structure of an enemy.

Eligible group members attacking the affected enemy trigger additional electrical DMG, consume additional Stability Barrier capacity and progressively increase their personal Attack Speed.

Short Circuit specializes in destroying Stability Barriers while remaining effective against enemies without them.

---

## Activation

### Requirements

- Active Breach, representing six completed Puncture stacks.
- An eligible completed Lightning Discharge.
- Both contributing statuses belong to the same eligible group.
- General combination eligibility follows [[Status]].

### Activation Effects

- Consumes the contributing Breach.
- Consumes the contributing completed Lightning set.
- Remembers the six contributing Puncture values.
- Remembers the six contributing Lightning Charge values and applicable stored critical calculations.
- Preserves the associated Breach Vulnerability.
- Preserves the ordinary Breach Stability Barrier DMG bonus.
- Establishes a fixed five-second Short Circuit duration.
- Activates the associated World Stabilization restrictions.

### Ordinary Lightning Discharge Buff

- Lightning Discharge retains its ordinary group buff upon activation.
- Previously distributed Lightning Discharge buffs remain unaffected.
- Ordinary Lightning Discharge establishes the base Attack Speed bonus for Short Circuit's personal Attack Speed progression.
- Movement Speed remains exclusive to ordinary Lightning Discharge.
- Short Circuit does not independently increase Movement Speed.

---

## Duration

- Short Circuit lasts five seconds.
- Additional Lightning applications cannot refresh or extend the duration.
- Additional Puncture applications cannot refresh or extend the duration.
- Direct attacks cannot refresh or extend the enemy-side duration.
- Short Circuit cannot be reactivated on the same enemy within the responsible group's restricted status pools while already active.
- Multiple enemies can simultaneously be affected by Short Circuit.
- Personal Attack Speed buffs possess independent durations.

---

## Stored Lightning Charge

### Initial Charge

- Short Circuit inherits the stored electrical Charge of the contributing completed Lightning set.
- Applicable stored critical strike calculations remain included.
- Stored Charge is calculated before target-side mitigation.
- Stored Charge determines additional electrical DMG and additional Stability Barrier destruction.

### Charge Consumption

- Triggering additional electrical DMG does not consume stored Charge.
- Triggering additional Stability Barrier destruction does not consume stored Charge.
- Multiple players can benefit from the same stored Charge without competing over its availability.
- Stored Charge is not divided among attacking players.

### Additional Lightning Applications

- Successful Lightning applications during Short Circuit contribute directly to its remembered Lightning stack pool.
- Additional applications must satisfy the applicable Status Chance rules.
- Ordinary Lightning buildup is prevented within the responsible group's restricted pool.
- Another Lightning Discharge cannot activate during Short Circuit.
- The remembered Lightning pool maintains a maximum of six stacks.
- Additional applications follow the weakest-value replacement system.
- Replacements do not modify Short Circuit's remaining duration.

---

## Weakest-Value Replacement

### Core Principle

Short Circuit uses weakest-value replacement instead of ordinary FIFO replacement for additional Lightning and Puncture applications.

- Identify the weakest currently remembered stack.
- Compare the newly calculated stack value against that stack.
- If the new value is stronger, replace the weakest stack.
- If the new value is equal or weaker, preserve the existing stack.
- The maximum remembered stack count remains unchanged.
- Previously established strength cannot be reduced by weaker applications.
- Replacement does not refresh Short Circuit's duration.

### Illustrative Example

|Event|Remembered values|Total|
|---|---|--:|
|Initial values|100, 200, 300, 400, 500, 600|2,100|
|New application: 50|100, 200, 300, 400, 500, 600|2,100|
|New application: 350|350, 200, 300, 400, 500, 600|2,350|
|New application: 700|350, 700, 300, 400, 500, 600|2,850|

- Values are illustrative.
- The example applies to stored damage-based stack values.

### Future Universal Status Rule

The weakest-value replacement principle should be reviewed and potentially applied universally during the final status system consolidation.

Current intended distinction:

- **Additional applications at maximum capacity:** Weakest-value replacement.
- **Natural stack decay:** FIFO.
- **Ordinary stack cleansing:** FIFO.
- **Complete combination cleansing:** Follows the individual combination's rules.

Existing status and combination documents require reconciliation during the final cleanup.

---

## Puncture & Breach Preservation

### Remembered Puncture Values

- Short Circuit remembers the six contributing Puncture stacks.
- The original Breach is consumed during activation.
- Successful additional Puncture applications can replace remembered values through weakest-value replacement.
- Ordinary Puncture accumulation is prevented during Short Circuit.
- Another Breach cannot activate within the restricted pool.
- Replacement does not require another Breach activation.

### Dynamic Vulnerability

- Physical and magical Vulnerability remain active throughout Short Circuit.
- Vulnerability dynamically references the currently remembered Puncture stacks.
- Replacing remembered Puncture stacks can change the distribution of physical and magical Vulnerability.
- Physical Vulnerability affects corresponding physical DMG.
- Magical Vulnerability affects corresponding magical DMG.
- Short Circuit's additional electrical DMG benefits from its own applicable Vulnerability.
- All associated Vulnerability disappears when Short Circuit ends.

### Preserved Stability Barrier Bonus

- Ordinary Breach Stability Barrier DMG remains preserved.
- Short Circuit introduces additional Barrier destruction beyond the ordinary Breach bonus.
- Additional Barrier-specific DMG cannot carry over into HP DMG.

---

## Additional Electrical DMG

### Core Mechanics

- Eligible direct hits against an enemy affected by Short Circuit trigger additional electrical DMG.
- The triggering attack does not need to contain Lightning DMG.
- The triggering attack does not need to successfully apply Lightning.
- The triggering player does not need to have contributed to Short Circuit's initial activation.
- Only eligible members of the responsible group can trigger the additional electrical DMG.
- Damage-over-Time effects cannot trigger the additional electrical DMG.
- Stored Charge is not depleted when additional electrical DMG occurs.

### Provisional Base Formula

`Base Bonus Lightning DMG = Current Stored Lightning Charge / 6`

- Each eligible ordinary hit receives approximately one Lightning stack's worth of stored Charge as additional DMG.
- The one-sixth coefficient remains provisional.
- Every eligible group member receives the full applicable bonus.
- The bonus is not divided by group size.
- Subsequent improvements to remembered Lightning Charge increase future bonus DMG.

### Damage Calculation

- Additional electrical DMG follows applicable target-side damage calculations.
- Corresponding DEF remains applicable.
- Lightning DMG Resistance remains applicable.
- Corresponding DMG Vulnerability remains applicable.
- Short Circuit benefits from its own maintained Breach Vulnerability.
- Exact damage calculation ordering follows [[Damage Calculation]].

### Critical Strikes

- Additional electrical DMG cannot independently critically strike.
- Previously calculated critical DMG contained within the stored Lightning Charge remains effective.
- No additional Critical Chance roll occurs when triggering bonus electrical DMG.
- Previously applied critical multipliers are not reapplied.

### Recursive Status Applications

- Additional electrical DMG cannot apply Lightning stacks.
- Additional electrical DMG cannot independently reinforce Short Circuit's stored Charge.
- Additional electrical DMG cannot recursively trigger another Short Circuit bonus.
- Ordinary eligible attacks can still successfully apply Lightning through their own Status Chance calculations.

---

## Multi-Hit & Multi-Projectile Attacks

Short Circuit distinguishes between ordinary single-hit attacks, sequential multi-hit attacks and simultaneous multi-projectile attacks.

### Single-Hit Attacks

- Receive 100% of the calculated base bonus electrical DMG.
- Receive 100% of the applicable additional Stability Barrier destruction.

### Sequential Multi-Hit Attacks

- The initial strike receives 100% of the calculated bonus electrical DMG.
- Each subsequent strike belonging to the same attack receives 50%.
- The same scaling applies to additional percentage-based Stability Barrier destruction.

This includes applicable sequential attacks performed with weapons such as Twin Daggers.

|Strike|Bonus multiplier|
|---|--:|
|First|100%|
|Second|50%|
|Third|50%|
|Fourth|50%|

### Simultaneous Multi-Projectile Attacks

- The total potential bonus electrical DMG increases with the number of projectiles.
- Increasing projectile count provides diminishing returns.
- The resulting total bonus is distributed among the projectiles.
- Missed projectiles do not contribute their corresponding share.
- The same diminishing-return principle applies to additional Stability Barrier destruction.
- The exact scaling formula remains undecided.

### Attack Speed Stack Generation

- Only the initial eligible hit of an attack can generate a personal Attack Speed stack.
- Subsequent sequential hits do not generate additional stacks.
- Multiple simultaneous projectiles do not generate multiple Attack Speed stacks from the same attack.
- Attack Speed progression therefore does not directly multiply with projectile or sequential hit count.

---

## Stability Barrier Destruction

### Core Mechanics

Short Circuit specializes in destroying [[Stability Barrier System|Stability Barriers]].

When an eligible player directly attacks an affected enemy possessing an active Stability Barrier, the attack can apply:

- Ordinary attack DMG.
- Preserved ordinary Breach modifiers.
- Additional electrical DMG.
- Additional percentage-based Stability Barrier destruction.

### Percentage-Based Destruction

- Additional Barrier destruction scales with remembered Lightning Charge.
- References maximum Stability Barrier capacity.
- Uses the established Lightning Barrier protection formula as its provisional foundation.
- Short Circuit possesses its own balancing coefficient.
- Sequential multi-hit and simultaneous multi-projectile scaling rules remain applicable.
- Applicable Lightning resistance adjustments follow the established Barrier formula principles.
- Exact numerical coefficients remain undecided.

### Provisional Formula Structure

`Base Barrier Destruction Proportion = min(1, B + K × Stored Lightning Charge)`

`Effective Barrier Destruction Proportion = Base Proportion × (1 − Effective Lightning DMG Resistance)`

`Additional Barrier Destruction = Maximum Barrier Capacity × Effective Proportion × Applicable Hit Multiplier`

Where:

- B = Short Circuit-specific base value.
- K = Short Circuit-specific Charge scaling coefficient.
- Applicable Hit Multiplier = Single-hit, sequential-hit or multi-projectile scaling.

All values and calculation ordering remain provisional.

### Insufficient Barrier Capacity

- Additional percentage-based Barrier destruction cannot exceed the remaining Barrier capacity.
- If additional destruction exceeds the remaining capacity, the Barrier breaks.
- Excess percentage-based destruction disappears.
- Excess percentage-based destruction does not transfer into HP DMG.

### Enemies Without Stability Barriers

- Additional percentage-based Barrier destruction does not occur.
- Ordinary bonus electrical DMG remains functional.
- Personal Attack Speed progression remains functional.
- Preserved Breach Vulnerability remains functional.

### Barrier Restoration

If an enemy gains or restores a Stability Barrier during Short Circuit:

- Previously resolved HP DMG remains unchanged.
- Stored Lightning Charge remains unchanged.
- Remembered Puncture values remain unchanged.
- Subsequent eligible attacks immediately gain the additional Barrier destruction effect.
- Short Circuit's remaining duration remains unchanged.

---

## Personal Attack Speed Buff

### Core Mechanics

- Eligible players accumulate personal Attack Speed stacks by attacking enemies affected by Short Circuit.
- Each eligible attack can generate one stack.
- Maximum personal stacks: 10.
- Stack count is independent for each player.
- Players do not share their individual stack counts.
- The triggering attack does not need to deal Lightning DMG.
- Players do not need to personally contribute Lightning or Puncture applications.

### Base Buff Strength

- Ordinary Lightning Discharge establishes the base Attack Speed bonus.
- Short Circuit progressively amplifies that base bonus.
- Additional stacks contribute a scaled portion of the base Lightning Discharge bonus.
- Reaching maximum stacks should provide a substantial increase.
- The provisional target is approximately double the ordinary Lightning Discharge Attack Speed bonus at ten stacks.
- Exact per-stack scaling remains undecided.

### Illustrative Scaling

Assuming linear progression and an ordinary Lightning Discharge Attack Speed bonus of 20%:

|Short Circuit stacks|Combined Attack Speed bonus|
|--:|--:|
|0|20%|
|1|22%|
|2|24%|
|3|26%|
|4|28%|
|5|30%|
|6|32%|
|7|34%|
|8|36%|
|9|38%|
|10|40%|

- This table is illustrative.
- Linear progression has not been finalized.
- Doubling refers to the original Attack Speed bonus rather than doubling the player's total Attack Speed.
- Movement Speed does not increase through Short Circuit stacks.

### Personal Buff Duration

- Each player possesses one shared five-second timer for their personal Short Circuit stacks.
- Gaining another stack refreshes the entire personal buff duration.
- At maximum stacks, further eligible attacks continue refreshing the duration.
- Individual stacks do not possess separate timers.
- All personal stacks disappear simultaneously when their shared timer expires.

### Independent Enemy & Player Durations

- Enemy-side Short Circuit lasts a fixed five seconds.
- Personal Attack Speed stacks remain active for their own remaining duration after enemy-side Short Circuit expires.
- Expiration of enemy-side Short Circuit does not prematurely remove accumulated personal stacks.
- Once no eligible Short Circuit target is attacked, the personal timer runs out normally.

### Multiple Affected Enemies

- Multiple enemies can simultaneously possess Short Circuit.
- Attacking different eligible Short Circuit targets contributes to the same personal buff.
- Players cannot establish separate ten-stack buffs for individual enemies.
- The maximum remains ten total personal Short Circuit stacks.
- This prevents excessive Attack Speed stacking through multiple affected enemies.

---

## World Stabilization

### During Short Circuit

- Ordinary Breach activation is prevented.
- Ordinary Lightning Discharge activation is prevented.
- Ordinary accumulation of the contributing statuses is restricted within the responsible group's pools.
- Successful Lightning applications instead participate in remembered Lightning stack replacement.
- Successful Puncture applications instead participate in remembered Puncture stack replacement.
- Neither application refreshes or extends Short Circuit.
- Short Circuit cannot be reactivated within the same restricted pool before expiration.
- Another combination cannot consume a new Lightning Discharge from the restricted Lightning pool because a new Discharge cannot be established.

### Upon Expiration

The world successfully stabilizes the affected entity.

- Short Circuit disappears.
- All associated remembered Lightning stacks disappear.
- All associated remembered Puncture stacks disappear.
- Stored electrical Charge disappears.
- Preserved physical and magical Vulnerability disappears.
- Preserved Breach Barrier modifiers disappear.
- Additional electrical DMG triggers cease.
- Additional percentage-based Barrier destruction ceases.
- Associated World Stabilization restrictions end.
- Ordinary status accumulation becomes available again.
- No previous combination progression carries into a new activation.
- Previously acquired personal Attack Speed stacks continue for their remaining duration.

---

## Cleansing

- Short Circuit can be removed through status cleansing.
- Cleansing removes the entire enemy-side Short Circuit effect rather than an individual remembered stack.
- Associated stored Charge and Puncture values are removed.
- Associated Vulnerability and additional Barrier modifiers disappear.
- Additional electrical DMG triggers cease.
- Additional Barrier destruction ceases.
- Associated World Stabilization restrictions end.

Player-side Attack Speed buffs remain separate from the enemy-side combination.

---

## Multiplayer

### Group Ownership

- Short Circuit follows group-exclusive status combination rules.
- The responsible group shares one Short Circuit instance per affected enemy.
- Eligible members can contribute successful Lightning and Puncture applications.
- Contribution is not limited to the player responsible for activation.
- Only eligible group members can trigger Short Circuit's additional offensive effects.

### Individual Benefits

Every eligible group member can independently:

- Trigger the full applicable bonus electrical DMG.
- Trigger additional percentage-based Stability Barrier destruction.
- Accumulate personal Attack Speed stacks.
- Refresh their personal Attack Speed buff.

Benefits are not divided by group size or individual contribution percentage.

### Damage Attribution

- Additional electrical DMG is attributed to the player whose attack triggers it.
- Damage is not proportionally redistributed among the original Lightning contributors.
- The triggering player receives attribution even if they did not contribute Lightning or Puncture stacks.
- Original status contributions remain identifiable for applicable support and participation systems.
- Exact support participation calculations remain subject to [[Participation and Loot]].

---

## Boss & Elite Interactions

- Short Circuit remains fully effective against bosses and elites for initial testing.
- No inherent boss-specific reduction is currently established.
- Additional electrical DMG remains functional.
- Additional Stability Barrier destruction remains functional.
- Personal Attack Speed progression remains functional.
- Applicable ordinary resistances remain effective.
- Boss-specific coefficients or limitations may be introduced during balancing if necessary.

---

## Visual Representation

### Enemy-Side Representation

- Short Circuit should possess its own distinct status icon.
- The icon displays its remaining duration.
- Electrical energy should visibly affect the enemy's compromised internal structure.
- Additional electrical DMG should be visually distinguishable from ordinary Lightning attacks.
- Additional Stability Barrier destruction should provide recognizable Barrier feedback.

### Player-Side Representation

- Personal Short Circuit buffs should possess a separate buff indicator.
- The indicator displays the current personal stack count.
- Maximum stacks: 10.
- The indicator displays the remaining shared personal duration.
- Short Circuit's Attack Speed progression should remain distinguishable from the ordinary Lightning Discharge Movement Speed bonus.

Exact visual effects remain undecided.

---

## Placeholder Values

|Parameter|Current Value|
|---|---|
|Required physical state|Breach|
|Required elemental state|Lightning Discharge|
|Enemy-side duration|5 seconds|
|Enemy-side duration refresh|No|
|Remembered Lightning capacity|6|
|Remembered Puncture capacity|6|
|Stack replacement|Weakest-value replacement|
|Bonus Lightning DMG coefficient|1/6|
|Independent bonus critical strikes|No|
|Bonus DMG generates Lightning stacks|No|
|DoT triggers|No|
|Initial sequential hit multiplier|100%|
|Subsequent sequential hit multiplier|50%|
|Multi-projectile scaling|Diminishing returns|
|Additional Barrier destruction|Charge-based percentage|
|Excess percentage Barrier DMG overflow|No|
|Maximum personal Attack Speed stacks|10|
|Personal buff duration|5 seconds|
|Personal buff refresh|Yes|
|Refresh at maximum stacks|Yes|
|Personal stacks per eligible attack|1|
|Maximum Attack Speed bonus target|Approximately double base buff|
|Additional Movement Speed|None|
|Multiple affected enemies|Yes|
|Separate personal buffs per enemy|No|
|Bonus DMG attribution|Player landing the hit|
|Boss-specific reduction|None for initial testing|
|Cleansable|Yes|

---

## Future Balancing & Unresolved Implementation Details

- Exact Lightning Charge scaling.
- Final one-sixth bonus DMG coefficient.
- Final additional Stability Barrier destruction formula.
- Barrier-specific base value and Charge coefficient.
- Exact multi-projectile diminishing-return curve.
- Exact sequential attack classification across weapons.
- Handling attacks where the initial strike misses.
- Exact personal Attack Speed scaling per stack.
- Interaction between Attack Speed and Animation Speed.
- Exact interaction between the ordinary Lightning Discharge buff and its Short Circuit amplification when their timers expire independently.
- Personal buff strength when attacking multiple Short Circuit targets with different stored Charge values.
- Handling players who did not receive the initial ordinary Lightning Discharge buff.
- Physical versus magical classification of additional electrical DMG.
- Handling the original Discharge critical multiplier after individual Lightning stack replacements.
- Exact weakest-value comparison for Puncture stacks of different Damage Categories.
- Initial Discharge stun behavior when Short Circuit activates.
- Handling unrelated incomplete Lightning stacks present upon activation.
- Group membership changes and independent-group interactions.
- Exact support participation weighting.
- Player death and personal buff cleansing.
- Final universal weakest-value replacement rules.
- Final universal World Stabilization rules.
- Final numerical balancing against bosses and elites.

---

## Design Philosophy

Short Circuit is the dedicated anti-Stability Barrier combination within the Puncture status family.

Unlike [[Internal Combustion]], which concentrates accumulated damage into a delayed single-target explosion, Short Circuit distributes offensive benefits across repeated direct attacks during a short combat window.

Unlike [[Frost Penetration]], which specializes in internal freezing and execution thresholds, Short Circuit rewards sustained group aggression, rapid Barrier destruction and personal Attack Speed progression.

Its effectiveness does not disappear when an enemy loses its Stability Barrier. Instead, the combination continues providing additional electrical DMG and Attack Speed progression.

Weakest-value replacement encourages continued Lightning and Puncture applications without punishing players for contributing weaker attacks.

The fixed enemy-side duration prevents indefinite maintenance, while independent personal buff durations allow players to retain the benefits earned through active combat.

---

## Related

- [[Status]]
- [[Lightning]]
- [[Puncture]]
- [[Internal Combustion]]
- [[Frost Penetration]]
- [[Disruption]]
- [[Conductive Wounds]]
- [[Shattering Voltage]]
- [[Synaptic Overload]]
- [[Stability Barrier System]]
- [[Damage Calculation]]
- [[Participation and Loot]]
- [[Party]]