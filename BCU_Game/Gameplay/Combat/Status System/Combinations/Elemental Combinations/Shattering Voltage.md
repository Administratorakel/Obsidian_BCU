# Shattering Voltage — Status Combination

**Identity:** Instantaneous elemental burst with radial electrical propagation, positional obstruction and crowd control.  
**Combination:** [[Ice]] + [[Lightning]]  
**Category:** Elemental + Elemental  
**Trigger:** 6 Ice stacks + 6 Lightning stacks within the same eligible group pool.  
**Consumption:** Both contributing completed sets on the primary target.  
**Design Status:** Fundamental mechanics established; numerical balancing and technical implementation pending.

## Core Mechanics

- Shattering Voltage occurs when accumulated electrical Charge violently fractures the frozen layer of the primary enemy.
    
- The primary target receives Physical Ice DMG and Magical Lightning DMG as two independently calculated components of a single damage instance.
    
- After damage resolution, a surviving primary target receives a one-second Lightning stun attempt.
    
- An instantaneous horizontal radial electrical discharge deals Magical Lightning DMG to exposed surrounding enemies.
    
- The electrical discharge loses DMG with distance from its origin.
    
- Exposed surviving surrounding enemies receive guaranteed Lightning applications up to three ordinary building stacks or a duration refresh if already at or above three stacks.
    
- No Ice stacks are propagated.
    
- Ice fragments are not separate damaging projectiles.
    
- One shared critical roll determines the critical result of the entire combination.
    
- Shattering Voltage has no combination-specific cooldown.
    
- Shattering Voltage has no combination-specific world stabilization period.
    

---

## 1. Activation & Ownership

- Both contributing elemental sets must reach their six-stack thresholds within the same eligible group-owned pools.
    
- General group-exclusive combination requirements follow [[Status]].
    
- Whenever a compatible status reaches its sixth stack, the game checks for eligible combinations before resolving its ordinary sixth-stack payoff.
    
- If Shattering Voltage is selected, it activates automatically and takes priority over the ordinary Freeze or Lightning Discharge payoff of the triggering set.
    
- Both contributing completed sets are consumed immediately upon activation, before the combination resolves its effects.
    
- Required stored offensive properties, contributor attribution and applicable Critical Chance vulnerability are captured before consumption.
    
- An already completed Lightning set remains eligible while its shared enemy-side timer is active.
    
- An Ice set is eligible according to its established completed-set lifetime and immediate combination eligibility rules.
    
- Resistance, crowd-control immunity, Stability Barrier protection and invulnerability do not inherently prevent combination activation when the required sets are eligible.
    
- Shattering Voltage does not require the primary target to be visibly frozen.
    
- An attack dealing zero HP DMG can trigger Shattering Voltage if its required status application succeeds.
    
- Different groups cannot combine their independent status pools.
    
- General combination priority rules follow [[Status]].
    

---

## 2. Status Consumption

### Ice

- Consume the entire contributing completed Ice set and its stored Ice DMG.
    
- Remove effects dependent on the consumed set, including any associated Freeze or Slow.
    
- Slow effects originating from unrelated sources remain unaffected.
    
- A Stability Barrier prevents applicable Ice crowd control, including Slow and Freeze.
    
- An Ice set can nevertheless satisfy combination eligibility before consumption.
    
- If the sixth Ice stack triggers Shattering Voltage, ordinary Freeze resolution is skipped.
    
- No separate Freeze protection cost is charged for the skipped payoff.
    
- The completed Ice set is consumed even if the primary target has complete Ice DMG Resistance or is invulnerable.
    

### Lightning

- Consume the entire contributing completed Lightning set and all its retained completed Charge.
    
- If the sixth ordinary Lightning stack triggers Shattering Voltage directly, consume the Charge of that contributing six-stack set instead of resolving ordinary Lightning Discharge.
    
- Do not consume a separate incomplete ordinary Lightning building set that coexists with the contributing completed set.
    
- This remains true even if the incomplete building set contains more stored Charge than the completed set.
    
- If an incomplete Lightning building set remains after consumption, its shared Lightning timer remains unchanged.
    
- Consumed Charge is not retained on the primary target.
    
- The primary target cannot receive propagated Lightning stacks from its own Shattering Voltage.
    
- Previously granted Lightning Discharge player buffs remain active for their remaining durations.
    
- Previously granted buffs remain unaffected even if their recipient triggers Shattering Voltage.
    
- Shattering Voltage does not grant a new Lightning Discharge speed buff.
    
- Both contributing sets are consumed even if the primary target is invulnerable or the resulting damage is completely negated.
    

### Unrelated Status Effects

- Unrelated status pools remain unaffected.
    
- Existing unrelated status combinations remain unaffected unless an explicitly established interaction exists.
    
- Shattering Voltage does not introduce additional status consumption rules.
    
- New Ice and Lightning sets can begin building immediately after Shattering Voltage resolves.
    
- No combination-specific world stabilization period prevents new applications.
    

---

## 3. Stored Offensive Values

### Original Status Applications

- Each contributing Ice or Lightning stack stores its offensive value at the moment of its original application.
    
- Stored values retain applicable original offensive calculations, including critical strikes and DMG-increasing buffs.
    
- Subsequent changes to the contributing player's offensive attributes do not retroactively alter previously stored values.
    

Previously stored values remain unchanged by:

- Equipment changes.
    
- Attribute changes.
    
- Temporary offensive buffs being acquired or expiring.
    
- Changes to Critical Chance.
    
- Changes to Critical DMG.
    
- Changes to general offensive DMG modifiers.
    

### Triggering Application

- The final triggering stack uses the offensive attributes applicable to its own application.
    
- Temporary general DMG-increasing buffs active on the triggering player affect the stored offensive value of that triggering stack normally.
    
- These buffs are not retroactively applied to previously stored stacks.
    
- These buffs are not independently reapplied to the resulting combination damage.
    
- Current Critical Chance and Critical DMG remain applicable to the combination's separate shared critical calculation.
    

---

## 4. Primary Target Burst

### Physical Ice DMG

- The physical force of the frozen layer shattering deals Physical Ice DMG exclusively to the primary target.
    
- Base ice-shattering DMG scales with the stored Ice DMG of the consumed Ice set.
    
- The exact scaling coefficient remains subject to numerical balancing.
    
- The final Damage Category is Physical, regardless of the original contributing Ice stacks' Damage Categories.
    
- The final Damage Type is Ice.
    
- Apply current Physical DEF, Physical DMG vulnerability, Ice DMG Resistance and other applicable target-side modifiers according to [[Status]] and [[Damage Calculation]].
    

### Magical Lightning DMG

- The internal electrical discharge deals Magical Lightning DMG to the primary target.
    
- Base electrical DMG scales with the entire consumed Lightning Charge.
    
- The exact scaling coefficient remains subject to numerical balancing.
    
- The final Damage Category is Magical, regardless of the original contributing Lightning stacks' Damage Categories.
    
- The final Damage Type is Lightning.
    
- Apply current Magical DEF, Magical DMG vulnerability, Lightning DMG Resistance and other applicable target-side modifiers according to [[Status]] and [[Damage Calculation]].
    
- The primary target receives the full base electrical DMG without distance falloff.
    
- The same base electrical DMG is used for surrounding enemies before distance falloff.
    

### Independent Component Calculations

- Calculate Physical Ice DMG and Magical Lightning DMG independently.
    
- Physical DEF and Physical DMG vulnerability affect the Physical Ice component.
    
- Magical DEF and Magical DMG vulnerability affect the Magical Lightning component.
    
- Ice DMG Resistance affects the Physical Ice component.
    
- Lightning DMG Resistance affects the Magical Lightning component.
    
- Other applicable modifiers affect their corresponding components according to their established rules.
    
- Both components retain their individual Damage Categories, Damage Types and contributor attribution.
    

### Unified Damage Instance

- Both primary damage components belong to one instantaneous damage instance.
    
- After their independent calculations, combine both components before resolving Stability Barrier absorption and HP reduction.
    
- Do not resolve the components as two consecutive damage instances.
    
- Stability Barrier absorption is resolved collectively.
    
- HP reduction is resolved collectively.
    
- Death checks occur once.
    
- HP-based boss phase transitions occur once after the unified damage instance.
    
- Applicable damage-received triggers occur once.
    
- No intermediate invulnerability phase, death check or damage-received trigger occurs between the two components.
    
- Separate component information remains available for Damage Type-specific interactions, including Frost Penetration execution.
    
- The exact technical allocation of Barrier absorption between individual components remains subject to the general damage system's implementation.
    
- Display separate damage numbers for Physical Ice DMG and Magical Lightning DMG.
    
- Separate damage numbers do not represent separate damage instances.
    
- An enhanced visual representation may communicate that both damage numbers belong to the same mixed-DMG combination.
    

### Ordinary On-Hit Effects

- Shattering Voltage does not trigger ordinary weapon-specific on-hit effects.
    
- Combination damage is not treated as an additional normal weapon attack.
    
- The general definition, classification and mechanics of on-hit effects remain deferred until required by further combat development.
    

---

## 5. Shared Critical Strike

### Critical Roll

- Shattering Voltage performs one new shared Critical Chance roll per activation.
    
- Use the triggering player's current applicable Critical Chance and Critical DMG attributes.
    
- Include applicable temporary modifiers affecting those critical attributes.
    
- The triggering player determines the shared critical calculation regardless of their previous contributions to the consumed sets.
    
- A player who only contributes the final required stack can determine the shared critical calculation.
    
- The result applies to both primary damage components and all surrounding electrical DMG from that activation.
    
- Individual damage components and surrounding enemies do not roll independently.
    
- Shattering Voltage is not a guaranteed critical strike.
    
- The shared critical roll still occurs if the primary target has complete Ice and Lightning DMG Resistance.
    
- Surrounding enemies may still receive critical electrical DMG regardless of the primary target's immunity.
    

### Ice-Derived Critical Vulnerability

- The primary target's applicable Final Critical Chance vulnerability from Ice or Freeze benefits the shared roll for the entire burst.
    
- If the sixth Ice stack directly triggers the combination before Freeze resolves, include the Final Critical Chance vulnerability that would ordinarily be available, provided resistance or applicable protection does not prevent that vulnerability.
    
- Capture the applicable vulnerability before consuming the Ice set.
    
- Partial Ice DMG Resistance reduces the applicable vulnerability according to ordinary Ice rules.
    
- Do not grant the Freeze-derived critical vulnerability when the relevant effect is prevented.
    
- Complete Ice DMG Resistance prevents the applicable Freeze-derived vulnerability.
    
- Applicable Stability Barrier protection prevents the relevant Ice-derived vulnerability.
    
- If Shattering Voltage subsequently destroys the Barrier, the previously determined critical roll remains unchanged.
    
- Surrounding enemies do not need to be frozen to benefit from the shared critical result.
    
- The primary target's applicable vulnerability is used for the shared roll.
    
- Surrounding enemies do not make separate target-specific critical rolls.
    

### Additional Critical Scaling

- Existing stored Ice DMG and Lightning Charge retain their established offensive properties, including original stored critical calculations.
    
- The combination does not recalculate these stored values using the triggering player's current offensive attributes.
    
- If the shared roll critically strikes, apply the triggering player's current Critical DMG multiplier to the combination's damage.
    
- The shared Critical DMG multiplier also affects newly propagated Lightning Charge.
    
- An originally critical stored value can receive an additional critical multiplier through Shattering Voltage.
    
- Double critical scaling is intentionally permitted for now.
    
- The original critical strike belongs to the original status application.
    
- The additional critical strike belongs to Shattering Voltage's activation.
    

Illustrative calculation:

`Original Stored Value = Base Offensive Value × Original Critical Multiplier`

`Critical Combination Value = Original Stored Value × Combination Scaling × Combination Critical Multiplier`

Example using illustrative values:

`100 × 1.50 × 1.00 × 1.75 = 262.5`

These values are illustrative only and do not establish numerical balancing.

### Target-Specific Critical Resistance

- If Critical DMG Resistance is introduced, it affects the damage received by the individual target.
    
- It does not change the shared critical result.
    
- It does not affect damage received by other targets.
    
- It does not reduce the offensive Charge stored by successfully propagated Lightning stacks.
    
- The exact mechanics of Critical DMG Resistance remain subject to future defensive system development.
    

### Successive Generations of Critical Charge

- Propagated Lightning Charge retains the applicable combination critical scaling.
    
- This generated Charge behaves as genuine stored Lightning Charge.
    
- When subsequently consumed by another Shattering Voltage, it can benefit from another shared critical multiplier.
    
- Critical scaling may therefore accumulate across successive generations of propagated Charge.
    
- No generation-specific critical restriction is introduced for now.
    
- Potentially excessive or compounding Charge growth must be specifically investigated during numerical balancing.
    

---

## 6. Radial Electrical Discharge

### Origin & Radius

- The electrical discharge originates from the center of the primary target's hitbox.
    
- The primary target's own hitbox is excluded from wave obstruction calculations.
    
- The discharge is a horizontal radial wave.
    
- Altitude differences are not considered.
    
- The discharge has a fixed radius independent of stored Charge and primary target size.
    
- The exact radius remains subject to numerical balancing.
    
- There is no fixed maximum number of affected enemies.
    
- The effect is an instantaneous radial wave with obstruction.
    
- It is not a collection of separate projectiles.
    
- It is not an unrestricted AoE that passes through enemies.
    
- Only eligible hostile enemies receive its damage and propagated Lightning applications.
    

### Cylindrical Hitboxes

- Initially use standing cylindrical enemy hitboxes, with size and position appropriate to the enemy's body.
    
- Horizontal hitbox coverage determines exposure and obstruction.
    
- Enemies are eligible for the discharge when an exposed portion of their hitbox lies within the discharge radius, even if the hitbox center lies outside it.
    
- Larger enemy hitboxes obstruct a wider portion of the radial wave.
    
- Enemies can shield other enemies from the electrical discharge by standing between them and its origin.
    
- Solid environmental obstacles also obstruct the electrical discharge.
    
- Friendly entities do not obstruct the wave.
    
- Hostile enemies with complete Lightning DMG Resistance still obstruct the wave.
    
- Invulnerable hostile enemies still obstruct the wave.
    
- Hostile enemies obstruct regardless of group ownership or whether the originating group can damage them.
    
- Enemies already dead before activation do not obstruct the wave, even if their corpses remain visible.
    

### Environmental Obstruction

- Solid environmental obstacles obstruct the discharge.
    
- No special exception allows the wave to ignore an obstacle merely because the primary target's hitbox center is clipping into it.
    
- Exact clipping-related behavior remains subject to technical implementation.
    
- Destructible environmental objects, if introduced, also obstruct the discharge.
    
- A destructible object destroyed by the current activation still protects everything behind it during that activation.
    
- The object's destruction is the cost of providing that protection.
    
- Once destroyed, the object no longer obstructs subsequent activations until it respawns or is otherwise restored.
    
- Destructible and respawning environmental objects remain a future system.
    

### Spatial Snapshot

Capture the relevant spatial information before resolving explosion damage:

- Primary explosion origin.
    
- Enemy positions.
    
- Enemy hitbox dimensions.
    
- Environmental obstruction.
    
- Enemy obstruction.
    
- Eligible exposure.
    
- Applicable distances.
    
- The captured spatial information remains fixed throughout the activation.
    
- Movement or displacement caused during damage resolution does not retroactively alter the current explosion.
    
- An enemy killed during the explosion continues to obstruct the wave for that same explosion.
    
- An environmental object destroyed during the explosion continues to obstruct the wave for that same explosion.
    
- Damage processing order must not alter the captured exposure results.
    
- Subsequent Shattering Voltage activations capture their own new spatial information.
    

### Binary Exposure

- An enemy is exposed if any unobstructed portion of its hitbox is reachable by the electrical wave within the discharge radius.
    
- A fully obstructed enemy receives neither electrical AoE DMG nor propagated Lightning applications or duration refreshes.
    
- A partially exposed enemy receives the same distance-adjusted DMG and applicable Lightning effects as a fully exposed enemy at the same distance.
    
- Do not apply an additional exposure-percentage DMG penalty.
    
- Exposure is binary: exposed or protected.
    

### Distance Falloff

- Measure horizontal distance from the origin to the closest exposed point of the receiving enemy's hitbox within the radius.
    
- Greater distance results in lower electrical AoE DMG.
    
- The exact falloff curve and minimum edge DMG remain subject to numerical balancing.
    
- Distance falloff affects only the direct electrical AoE DMG.
    

Distance falloff does not reduce:

- Inherited Charge.
    
- Guaranteed stack count.
    
- Lightning duration.
    
- Applicable Lightning crowd-control duration.
    
- No separate multi-target damage reduction is introduced by this design.
    
- Any additional universal multi-target rules, if applicable, require reconciliation during balancing.
    
- Primary target overkill DMG does not influence electrical AoE DMG or propagated Charge for now.
    

---

## 7. Lightning Propagation

### Guaranteed Applications

- Every exposed surviving eligible surrounding enemy receives guaranteed Lightning applications belonging to the originating group.
    
- Shattering Voltage can only increase the receiving enemy's ordinary Lightning building set up to three stacks.
    
- Only the originating group's ordinary Lightning stack count determines the number of propagated applications.
    
- Ordinary Lightning stacks belonging to other groups are completely ignored.
    
- Do not replace existing stacks through FIFO.
    
- Do not remove or alter the stored Charge of existing stacks.
    
- Do not reduce an existing stack count above three.
    
- Guaranteed propagation bypasses Status Chance Resistance.
    
- No additional ordinary Status Chance rolls occur from the electrical AoE damage.
    
- No Ice stacks are propagated.
    
- Propagated Lightning stacks follow ordinary Lightning cleansing rules.
    

|Existing ordinary Lightning stacks|New stacks|Resulting ordinary stacks|
|---|---|---|
|0|3|3|
|1|2|3|
|2|1|3|
|3|0|3|
|4|0|4|
|5|0|5|

### Completed Lightning Sets

- A receiving enemy may possess an existing completed Lightning set alongside its ordinary building set.
    
- The completed set does not count toward the three-stack propagation limit.
    
- A receiving enemy with a completed set and zero ordinary building stacks can receive three ordinary stacks.
    
- Propagation does not consume, replace or recalculate the receiving enemy's retained completed Charge.
    
- The ordinary and completed sets retain the shared enemy-side timer behavior established in [[Lightning]].
    

### Duration

- Propagated Lightning uses a five-second base duration.
    
- Applying one, two or three propagated stacks refreshes the receiving group's shared Lightning duration to five seconds.
    
- An exposed surviving enemy with three or more ordinary Lightning stacks receives the same five-second duration refresh even though no new stacks or Charge are applied.
    
- The duration refresh also maintains an eligible coexisting completed Lightning set according to the shared timer rules.
    
- A duration refresh alone does not trigger a stun, Static Charge, Lightning Discharge or a status combination.
    
- No duration refresh is granted to fully obstructed enemies.
    
- The primary target does not receive a duration refresh from its own explosion.
    
- No additional extended-duration preservation rule is required under the currently established Lightning duration mechanics.
    
- If general status duration modifiers are introduced later, their interactions should be addressed globally.
    

### Simultaneous Activations

- Multiple Shattering Voltage activations resolve individually.
    
- Each activation checks the receiving group's current ordinary Lightning stack count at the moment of propagation.
    
- If an earlier activation has already filled the receiving group's ordinary set to three stacks, subsequent activations refresh its duration without adding more stacks.
    
- Multiple simultaneous activations do not bypass the three-stack propagation limit.
    

---

## 8. Propagated Charge Calculation

### Inherited Charge

- Each generated Lightning stack inherits a fixed percentage of the total consumed Lightning Charge.
    
- The exact inherited percentage per stack remains subject to numerical balancing.
    
- Determine inherited Charge from the original consumed Charge before receiving-enemy defensive calculations.
    
- Do not calculate inherited Charge from the electrical DMG actually dealt.
    
- Distance falloff does not reduce inherited Charge.
    
- Every generated stack stores Magical Lightning Charge, irrespective of the original Damage Categories of the consumed Lightning set.
    
- All generated stacks from the same Shattering Voltage inherit the same Charge per stack.
    
- The amount per stack does not increase when fewer than three stacks can be applied.
    
- Unused potential applications do not redistribute their Charge to the stacks that are applied.
    
- The number of receiving enemies does not reduce the Charge inherited by each generated stack.
    
- Inherited Charge is replicated across eligible applications rather than distributed among receiving enemies.
    

### Critical Charge

- The combination's shared critical result is inherited by generated Charge.
    
- On a critical strike, apply the triggering player's Critical DMG multiplier to the inherited Charge.
    
- Do not make separate critical rolls for generated stacks.
    
- Previously stored critical calculations remain part of the consumed Charge.
    
- The additional combination critical multiplier is applied to the generated Charge.
    
- Generated Charge may subsequently receive further critical scaling through future eligible combinations according to their respective rules.
    

### Defensive Independence

Inherited Charge is unaffected by the receiving enemy's:

- Physical DEF.
    
- Magical DEF.
    
- DMG Resistance.
    
- DMG vulnerability.
    
- Stability Barrier mitigation.
    
- Critical DMG Resistance, if introduced.
    
- Invulnerability.
    
- Actual electrical HP DMG received.
    
- Complete Lightning DMG Resistance does not reduce the Charge stored by successfully applied stacks.
    
- Full absorption of electrical DMG does not reduce the stored Charge.
    
- Receiving-enemy defensive modifiers affect damage resolution, not the inherited offensive value.
    

### Illustrative Charge Distribution

Assume a Shattering Voltage generates 100 Charge per stack after applicable offensive and critical calculations.

These are illustrative values only.

|Existing ordinary stacks|New stacks|Charge per new stack|Total new Charge|
|---|---|---|---|
|0|3|100|300|
|1|2|100|200|
|2|1|100|100|
|3–5|0|—|0|

If five eligible enemies each possess zero ordinary Lightning stacks, each enemy receives three stacks containing 100 Charge per stack.

The total generated Charge would therefore be 1,500.

The original 100 Charge per generated stack is not divided among the five receiving enemies.

### Generated Stack Properties

- Generated stacks behave as ordinary Lightning stacks after application.
    
- They retain their generated Charge, Damage Category, attribution and applicable stored critical properties.
    
- Preserve the original Lightning contributors' proportional Charge attribution, including through inherited critical scaling.
    
- Generated stacks can subsequently contribute toward ordinary Lightning milestones, Lightning Discharge or eligible combinations through additional ordinary status applications.
    
- They remain subject to ordinary Lightning stack replacement, cleansing and expiration rules.
    

---

## 9. Crowd Control

### Primary Target Stun

- Shattering Voltage attempts to stun the primary target for one second after resolving the unified primary damage instance and applicable execution checks.
    
- This is an independent Lightning stun originating from Shattering Voltage.
    
- It is not the ordinary sixth-stack Lightning Discharge payoff.
    
- It grants no Lightning Discharge movement speed or attack speed buff.
    
- It belongs to the Lightning crowd-control category.
    
- Ordinary Lightning resistance, immunity and Stability Barrier protection rules apply.
    
- Use the entire original consumed Lightning Charge for the Stability Barrier protection cost calculation.
    
- Previously stored critical calculations remain part of that Charge.
    
- The new Shattering Voltage critical multiplier does not increase the Charge used for this primary stun protection cost.
    
- Lightning DMG Resistance proportionally reduces the applicable stun duration and protection cost.
    
- Stun immunity or complete Lightning DMG Resistance prevents the effective stun without unnecessary Barrier consumption.
    
- A surviving primary target can be stunned even if its burst DMG was fully absorbed, subject to the separate stun protection check.
    
- Skip the stun attempt if the primary target is killed by the combined damage instance.
    
- Skip the stun attempt if the primary target is executed through Frost Penetration.
    

### Lightning Stun Replacement

- A successfully applied Shattering Voltage stun replaces an existing Lightning stun on the primary target.
    
- Replacement occurs regardless of the originating Lightning stun source.
    
- Replacement occurs even if the new resistance-adjusted stun duration is shorter than the remaining existing Lightning stun duration.
    
- Do not use strongest-duration selection between these Lightning stuns.
    
- If the new stun is prevented by a Stability Barrier, immunity or another applicable protection, the existing stun remains unaffected.
    
- A prevented stun cannot replace an existing stun.
    
- Shattering Voltage's Lightning stun remains independent of other crowd-control sources, such as physical stuns, according to general crowd-control rules.
    

### Surrounding Enemy Stun

- Propagated stacks trigger the normal third-stack Lightning stun when an exposed enemy newly reaches three ordinary Lightning stacks.
    
- Base stun duration is 0.5 seconds.
    
- The applicable accumulated Charge includes all three current ordinary stacks, including pre-existing stacks.
    
- Newly propagated Charge contributes its full stored value, including any inherited Shattering Voltage critical scaling.
    
- Ordinary Lightning resistance, immunity and Stability Barrier rules apply.
    
- An enemy already at three or more ordinary stacks receives no new stun from the duration refresh alone.
    
- No additional special AoE stun exists independently of reaching the third-stack threshold.
    
- Propagation cannot directly trigger fourth- or fifth-stack Static Charge interruptions.
    
- Propagation cannot directly trigger sixth-stack Lightning Discharge.
    

---

## 10. Stability Barrier & Resistance Interactions

### Activation

- Stability Barrier protection does not prevent the required elemental stacks from satisfying combination eligibility.
    
- When the sixth stack completes a valid combination, consume the contributing sets immediately instead of first resolving the triggering set's standalone payoff.
    
- Stability Barriers protect against Ice Slow and Freeze.
    
- The absence of visible Freeze does not inherently prevent Shattering Voltage activation.
    

### Damage & Crowd-Control Order

- Resolve the primary target's Physical Ice DMG and Magical Lightning DMG together as one damage instance.
    
- Apply ordinary Stability Barrier damage absorption to the combined damage instance.
    
- Resolve applicable Frost Penetration execution checks before the primary stun attempt.
    
- Resolve a surrounding enemy's electrical AoE DMG before applying propagated stacks and attempting any third-stack stun.
    
- A Barrier that survives the burst can separately protect against the subsequent stun.
    
- A Barrier destroyed by burst DMG cannot protect against the subsequent stun unless another applicable protection exists.
    
- If a Barrier breaks while paying the cost of protecting against a stun, that stun is still prevented, following [[Lightning]].
    
- A prevented stun does not replace an existing stun.
    
- Guaranteed Lightning propagation can occur even if all electrical DMG is absorbed.
    
- Barrier protection does not reduce the stored offensive Charge of propagated stacks.
    

### Primary Stun Protection Formula

Use the existing provisional ordinary Lightning stun formula:

`P_base = min(1, 0.50 + 0.000005 × Q_consumed)`

`P_effective = P_base × (1 − R_lightning)`

Where:

- `P_base` = base proportion of maximum Stability Barrier capacity consumed to prevent the stun.
    
- `Q_consumed` = entire original stored Lightning Charge consumed by Shattering Voltage.
    
- `R_lightning` = applicable Lightning DMG Resistance as a decimal fraction.
    

Additional rules:

- `Q_consumed` includes previously stored critical calculations.
    
- `Q_consumed` excludes the additional critical multiplier from the current Shattering Voltage activation.
    
- Protection costs reference maximum Barrier capacity rather than remaining Barrier capacity.
    
- The formula and numerical values remain provisional and follow future revisions to [[Lightning]] and [[Stability Barrier System]].
    
- Surrounding third-stack stuns use the corresponding ordinary Lightning protection formula and the receiving set's applicable accumulated Charge.
    
- Inherited critical scaling is included when that propagated Charge contributes to the surrounding enemy's third-stack stun protection cost.
    

### Complete Ice DMG Resistance

- Negates the Physical Ice DMG component.
    
- Prevents applicable Ice-derived critical vulnerability.
    
- Does not inherently prevent combination activation.
    
- Does not negate the Magical Lightning DMG component.
    
- Does not prevent the electrical discharge from affecting surrounding enemies.
    
- Prevents Frost Penetration execution through this burst if no qualifying Ice DMG is dealt.
    

### Complete Lightning DMG Resistance

- Negates Magical Lightning DMG.
    
- Prevents effective Lightning crowd control.
    
- Does not inherently prevent combination activation.
    
- Does not prevent guaranteed stack propagation.
    
- Does not prevent Charge storage.
    
- Does not prevent applicable Lightning duration refreshes.
    
- Does not prevent an exposed enemy from counting as hit for applicable non-damage-related effects.
    
- Does not permit ordinary weapon-specific on-hit effects to trigger.
    

### General Resistance Rules

- No protection cost is charged for a crowd-control effect already rendered ineffective by intrinsic immunity or complete resistance.
    
- Resistances do not change physical wave obstruction.
    
- An enemy may physically obstruct the electrical discharge despite receiving no damage from it.
    
- Target-specific defensive modifiers do not change the shared critical result for other enemies.
    

---

## 11. Frost Penetration Interaction

### Execution Eligibility

- The Physical Ice DMG component of Shattering Voltage qualifies for [[Frost Penetration]] execution.
    
- All other established Frost Penetration requirements must still be fulfilled.
    
- The Magical Lightning DMG component does not independently qualify as Ice DMG.
    
- Both components remain identifiable despite being resolved as a single damage instance.
    
- Qualifying Ice DMG must be dealt for Shattering Voltage to trigger the execution.
    

### Execution Timing

- Calculate both primary damage components independently.
    
- Resolve them together as one damage instance.
    
- Resolve Stability Barrier absorption and HP reduction.
    
- If the target survives the damage instance, check applicable Frost Penetration execution requirements using its resulting HP.
    
- The combined damage instance may bring the target below the execution threshold.
    
- Do not perform a separate execution check between the Physical Ice DMG and Magical Lightning DMG components.
    
- A successful execution prevents the subsequent primary stun attempt.
    

### Stability Barrier Interaction

- Shattering Voltage follows the established execution rules of [[Frost Penetration]].
    
- Execution eligibility depends on whether Frost Penetration is in its active or lingering phase.
    
- At least 1 resolved qualifying Ice DMG must be dealt.
    

#### Active Phase

- Qualifying Ice DMG can trigger execution through an active Stability Barrier.
    
- Ice DMG dealt exclusively to the Stability Barrier can satisfy the minimum DMG requirement.
    
- Complete Barrier absorption of the combined damage instance does not inherently prevent execution.
    
- HP DMG is not required.
    
- Execution can directly defeat the enemy despite its remaining Stability Barrier.
    
- All other established Frost Penetration execution requirements must still be fulfilled.
    

#### Lingering Phase

- Shattering Voltage loses its special Barrier execution eligibility.
    
- Qualifying Ice DMG must reach the enemy's HP.
    
- Complete Barrier absorption prevents execution.
    
- Destroying the Stability Barrier without dealing qualifying HP DMG does not trigger execution.
    

#### Mixed-DMG Considerations

- If the target has complete Ice DMG Resistance and only receives Magical Lightning DMG, Frost Penetration execution through Shattering Voltage is prevented.
    
- Magical Lightning DMG cannot substitute for the qualifying Ice DMG requirement.
    
- Both damage components remain identifiable despite being resolved as a single damage instance.
    
- Retain the component-specific damage information necessary to determine execution eligibility.
    
- Exact mixed-component Barrier allocation remains a technical damage-system consideration.

### Attribution

- Frost Penetration execution follows its own established attribution rules.
    
- Shattering Voltage's contributor attribution determines its own damage attribution.
    
- Shattering Voltage does not override the attribution of the execution itself.
    

### Electrical Discharge Independence

- Frost Penetration execution of the primary target does not cancel the surrounding electrical discharge.
    
- The surrounding discharge retains its captured origin, exposure, obstruction, stored Charge and shared critical result.
    
- The primary target's execution does not modify surrounding electrical DMG or propagated Charge.
    

---

## 12. Death & Invulnerability

### Primary Target Death

- The primary target's death does not cancel an already activated Shattering Voltage.
    
- Both primary damage components are resolved collectively as one damage instance.
    
- There is no intermediate death check between the components.
    
- If the combined damage instance kills the primary target, skip the primary stun attempt.
    
- If Frost Penetration executes the primary target, skip the primary stun attempt.
    
- The surrounding electrical discharge still resolves from the captured primary origin.
    
- The surrounding discharge is unaffected by whether the primary target dies through ordinary damage or execution.
    
- Primary target overkill DMG does not influence surrounding electrical DMG or propagated Charge for now.
    

### Surrounding Enemy Death

- Surrounding enemies killed by electrical AoE DMG receive no subsequent Lightning applications or duration refreshes.
    
- Lightning propagation requires the receiving enemy to remain alive at the moment of application.
    
- If an enemy dies from another effect during the same game tick before propagation resolves, do not propagate Lightning to it.
    
- Enemies killed during the wave continue to provide their precomputed obstruction for that explosion.
    
- Enemies already dead before activation do not provide obstruction.
    

### Invulnerability

- Invulnerable enemies can still receive guaranteed Lightning applications and applicable crowd control, following ordinary Lightning rules.
    
- Both contributing completed sets are consumed even if the primary target is invulnerable.
    
- Invulnerable hostile enemies can still physically obstruct the wave.
    
- The shared critical roll and offensive propagation calculations remain valid even if invulnerability prevents damage.
    
- Invulnerability does not reduce the offensive Charge stored by successfully applied propagated stacks.
    

### Non-Damaging Hits

- An exposed enemy may count as hit even if its received electrical DMG is zero because of complete Lightning DMG Resistance.
    
- Applicable non-damage-related effects may still resolve according to their respective requirements.
    
- This does not convert combination damage into an ordinary weapon attack.
    
- Ordinary weapon-specific on-hit effects remain excluded.
    

---

## 13. Multiplayer & Damage Attribution

### Group Ownership

- Shattering Voltage belongs to the group whose eligible Ice and Lightning sets are consumed.
    
- Propagated stacks and duration refreshes affect only the originating group's Lightning pool on each receiving enemy.
    
- Different groups retain independent status pools, completed sets, Charge and timers.
    
- Other groups' Lightning stack counts do not influence propagation.
    
- Hostile physical obstruction remains independent of status pool ownership and group damage eligibility.
    

### Triggering Player

- Use the triggering player's current applicable critical attributes for the shared Critical Chance roll and Critical DMG multiplier.
    
- The triggering player does not need to have contributed to previously stored stacks.
    
- Current general DMG-increasing buffs affect the triggering stack's original offensive calculation normally.
    
- They are not reapplied to previously stored values or to the combination's stored base DMG.
    

### Damage Attribution

- Attribute damage proportionally to the original contributors rather than using a fixed 50/50 combination split.
    
- Attribute the Physical Ice component according to the contributing Ice set's stored damage contributions.
    
- Attribute the Magical Lightning components, including surrounding electrical DMG, according to the contributing Lightning set's stored Charge contributions.
    
- Both primary damage components retain their individual contributor attribution despite being resolved collectively as a single damage instance.
    
- The triggering player's shared critical multiplier does not transfer ownership of previously stored damage or Charge to that player.
    
- Shared pools and multiple contributors do not duplicate damage.
    

### Propagated Charge Attribution

- Preserve proportional attribution when generating propagated Charge.
    
- Preserve attribution through inherited critical scaling.
    
- Replicating Charge across multiple receiving enemies does not change the relative attribution within each generated stack.
    
- Contributor attribution persists if an original contributor dies.
    
- Contributor attribution persists if an original contributor leaves the party before the propagated stacks expire.
    
- General contributor, aggro and loot rules follow [[Status]], [[Party]] and [[Participation and Loot]].
    

### Execution Attribution

- Frost Penetration executions follow the attribution rules established in [[Frost Penetration]].
    
- The execution does not replace or recalculate Shattering Voltage's own damage attribution.
    

---

## 14. Recursive Combinations & Activation Limits

- Shattering Voltage cannot directly generate another status combination through its guaranteed Lightning propagation.
    
- The three-stack application limit prevents generated stacks from directly completing a six-stack ordinary Lightning set.
    
- Duration refreshes do not count as new threshold activations or combination triggers.
    
- Propagated Lightning stacks remain genuine ordinary stacks.
    
- They can later participate in combinations when further eligible applications complete the required set.
    
- There is no combination-specific cooldown.
    
- There is no combination-specific world stabilization period.
    
- There is no chain-specific damage penalty for now.
    
- There is no special restriction on subsequently activating a legitimately completed combination.
    
- Each later Shattering Voltage is a new activation with its own:
    
    - Consumed sets.
        
    - Stored offensive values.
        
    - Contributor attribution.
        
    - Shared critical roll.
        
    - Primary origin.
        
    - Spatial snapshot.
        
    - Exposure and obstruction calculations.
        
- Successive activations may consume Charge generated by previous Shattering Voltage activations.
    
- Additional critical multipliers may accumulate across successive generations.
    
- Earlier proposals allowing direct recursive Shattering Voltage, Arc Combustion or Neurotoxin activation through propagation are superseded by the three-stack limit.
    

### Balancing Consideration

- Charge replication across multiple receiving enemies increases the total stored Charge present in the encounter.
    
- This can interact with repeated critical scaling across successive generations.
    
- The resulting Charge growth may become disproportionately powerful depending on the inheritance coefficient, critical multipliers, number of receiving enemies and combination frequency.
    
- No preventive restriction is established for now.
    
- Investigate these interactions during numerical balancing.
    

---

## 15. Resolution Order

1. Apply the triggering sixth Ice or Lightning stack using its applicable offensive attributes.
    
2. Check eligible combinations using the general status combination priority rules.
    
3. If Shattering Voltage is selected, capture:
    
    - Contributing stored Ice DMG.
        
    - Consumed Lightning Charge.
        
    - Contributor attribution.
        
    - Applicable Ice-derived Final Critical Chance vulnerability.
        
    - Triggering player's applicable current critical attributes.
        
4. Immediately consume both contributing completed sets.
    
5. Skip the triggering set's ordinary sixth-stack payoff.
    
6. Preserve any unrelated status pools, incomplete Lightning building sets and applicable remaining timers.
    
7. Capture the primary hitbox center, surrounding enemy positions, hitbox dimensions, environmental obstruction, enemy obstruction, exposure and applicable horizontal distances.
    
8. Perform one shared critical roll using the triggering player's current critical attributes and the captured primary Ice-derived vulnerability.
    
9. Independently calculate:
    
    - Primary Physical Ice DMG.
        
    - Primary Magical Lightning DMG.
        
    - Distance-adjusted surrounding Magical Lightning DMG.
        
10. Combine both primary damage components into one damage instance while retaining their individual Damage Type, Damage Category and attribution information.
    
11. Resolve primary Stability Barrier absorption and HP reduction collectively.
    
12. Resolve applicable death checks, damage-received effects and HP-based phase transitions without intermediate component checks.
    
13. If the primary target survives, resolve applicable Frost Penetration execution requirements.
    
14. If the primary target remains alive and eligible, attempt its one-second Lightning stun using its current Barrier state.
    
15. Resolve electrical AoE DMG against the precomputed exposed surrounding enemies.
    
16. For each eligible exposed surrounding enemy that remains alive at the moment of application:
    

- Apply guaranteed Lightning stacks up to three ordinary building stacks.
    
- Alternatively, refresh its shared Lightning duration if no stacks can be added.
    

17. Resolve ordinary third-stack Lightning stun attempts where the threshold is newly reached.
    
18. Complete the activation without imposing a combination-specific cooldown or stabilization period.
    

All steps belong to one instantaneous combination activation, with no intentional inter-component delay.

The exact internal processing order between different surrounding enemies must not alter the precomputed spatial snapshot or wave exposure.

---

## 16. Lore & Visual Representation

- Accumulated electrical energy violently fractures the frozen layer of the affected entity.
    
- The internal discharge and physical shattering damage the primary enemy simultaneously in perceived gameplay.
    
- Electrical energy radiates horizontally outward from the primary enemy rather than launching physical Ice projectiles.
    
- The discharge weakens with distance.
    
- Bodies and solid environmental obstacles visibly obstruct the electrical discharge.
    
- Larger enemy hitboxes can protect more of the surrounding area.
    
- The visual presentation should reflect applicable Ice protection and resistance rather than imply an active Freeze where none exists.
    
- The primary enemy receives two damage numbers representing the individual components of one damage instance.
    
- An enhanced mixed-DMG presentation may communicate their shared origin.
    
- A shared critical strike should communicate one powerful critical combination across the entire burst.
    
- Lightning propagation should be visually distinguishable from ordinary Lightning Discharge.
    
- Exact animation, VFX, audio and damage-number presentation remain subject to visual development.
    

### Future Lethal Stun Presentation

- The current gameplay rule skips the stun attempt when the primary target dies.
    
- A future visual system may allow occasional lethal stun-related death animations.
    
- Explore whether an enemy could visually react to the stun immediately before or during its death animation.
    
- This may provide additional visual variety or comedic situations.
    
- No actual post-death crowd-control mechanic is established.
    
- No change to the current damage, execution or stun resolution order is established.
    

---

## 17. Placeholder Values & Balancing

|Parameter|Value / design|
|---|---|
|Required Ice stacks|6|
|Required Lightning stacks|6|
|Consumed Ice set|Entire contributing completed set|
|Consumed Lightning Charge|Entire contributing completed set|
|Primary Ice DMG category/type|Physical Ice|
|Primary electrical DMG category/type|Magical Lightning|
|Surrounding electrical DMG category/type|Magical Lightning|
|Primary damage instances|1|
|Primary damage components|2|
|Ice-shattering DMG coefficient|Undetermined|
|Electrical discharge DMG coefficient|Undetermined|
|Primary electrical DMG|Full base electrical DMG|
|Shared critical rolls|1 per activation|
|Critical attributes|Triggering player's current attributes|
|Double critical scaling|Permitted for now|
|Successive-generation critical scaling|Permitted for now|
|Primary stun|1 second, provisional|
|Primary Lightning stun replacement|Always replaces upon successful application|
|Surrounding third-stack stun|0.5 seconds, ordinary Lightning|
|Primary stun protection Charge|Original consumed Charge|
|Propagation limit|3 ordinary building stacks per group|
|Propagated Charge percentage per stack|Undetermined|
|Propagated Charge distribution|Replicated|
|Propagated Lightning duration|5 seconds, provisional|
|Electrical discharge shape|Horizontal radial wave|
|Electrical discharge radius|Fixed; exact radius undetermined|
|Altitude differences|Not considered|
|Distance falloff curve / edge DMG|Undetermined|
|Distance falloff affects propagated Charge|No|
|Additional partial-exposure penalty|No|
|Exposure calculation|Binary|
|Spatial snapshot|Fixed throughout activation|
|Enemy obstruction|Yes|
|Environmental obstruction|Yes|
|Already dead enemy obstruction|No|
|Obstruction by enemies killed during activation|Yes, for current activation|
|Maximum AoE target count|No fixed cap|
|Additional Status Chance rolls|None|
|Direct recursive combinations|No|
|New Lightning Discharge buff|No|
|Ordinary weapon-specific on-hit effects|No|
|Frost Penetration execution eligibility|Yes, through qualifying Ice DMG|
|Overkill affects discharge or Charge|No, for now|
|Combination-specific cooldown|None|
|Combination-specific stabilization|None|

---

## 18. Deferred Development & Implementation

### Numerical Balancing

- Ice-shattering DMG coefficient.
    
- Electrical discharge DMG coefficient.
    
- Electrical discharge radius.
    
- Distance falloff curve.
    
- Minimum electrical DMG at the discharge edge.
    
- Inherited Charge percentage per propagated stack.
    
- Double critical scaling.
    
- Successive-generation critical Charge scaling.
    
- Charge replication across multiple receiving enemies.
    
- Potential excessive Charge growth through repeated combinations.
    
- Primary stun duration.
    
- Propagated Lightning duration.
    
- Existing Lightning stun protection formula.
    

### Technical Implementation

- Horizontal cylindrical hitbox exposure detection.
    
- Binary exposure calculations.
    
- Closest exposed hitbox point calculations.
    
- Efficient obstruction calculations across multiple enemies.
    
- Spatial snapshots that remain consistent throughout damage resolution.
    
- Environmental clipping and explosion origins located inside obstacles.
    
- Unified mixed-DMG damage instances.
    
- Preservation of component-specific Damage Types and attribution.
    
- Collective Stability Barrier absorption.
    
- Technical allocation of Barrier absorption between damage components where required by Damage Type-specific interactions.
    
- Frost Penetration execution eligibility following mixed-DMG resolution, including component-specific Barrier and HP DMG tracking and the distinction between active and lingering execution requirements.
    
- Consistent death, damage-received and boss phase-transition handling.
    
- Simultaneous combination activation processing.
    
- Practical circumstances involving an existing stun and a newly prevented stun.
    

### Future Systems

- Destructible environmental objects.
    
- Respawning environmental objects.
    
- General definition and mechanics of ordinary on-hit effects.
    
- Critical DMG Resistance, if introduced.
    
- General status duration modifiers, if introduced.
    
- Reconciliation with any future universal multi-target damage rules.
    

### Visual Development

- Mixed-DMG damage number presentation.
    
- Shared critical strike presentation.
    
- Horizontal radial electrical discharge VFX.
    
- Visual representation of electrical obstruction.
    
- Lightning propagation VFX.
    
- Primary Ice-shattering animation.
    
- Audio presentation.
    
- Optional lethal stun-related death animations.
    

---

## 19. Related Notes

### Contributing Statuses

- [[Ice]]
    
- [[Lightning]]
    

### Related Combinations

- [[Frost Penetration]]
    
- [[Shatter]]
    
- [[Cold Combustion]]
    
- [[Arc Combustion]]
    
- [[Short Circuit]]
    
- [[Disruption]]
    

### Core Systems

- [[Status]]
    
- [[Damage Calculation]]
    
- [[Stability Barrier System]]
    
- [[Party]]
    
- [[Participation and Loot]]
    

---

## Design Status

- Fundamental mechanics are established.
    
- Mechanical review completed through questions 241–288, including follow-up questions.
    
- Primary mixed-DMG resolution is established as one damage instance.
    
- Horizontal radial propagation and spatial obstruction rules are established.
    
- Shared critical scaling and inherited Charge mechanics are established.
    
- Lightning stun replacement rules are established.
    
- Frost Penetration execution interactions are established.
    
- Group ownership and contributor attribution rules are established.
    
- Numerical coefficients remain open for balancing.
    
- Deferred systems and technical implementation considerations do not establish additional gameplay mechanics.
    
- No further combination-specific mechanical questions are currently required.