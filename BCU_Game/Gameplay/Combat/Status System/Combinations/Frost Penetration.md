
## Overview

- Frost Penetration is the physical-elemental status combination of [[Puncture]] and [[Ice]].
    
- Requires active Breach and an eligible completed Ice set.
    
- Can activate regardless of which contributing status reaches its completed state first.
    
- Specializes in progressive internal freezing, increasing an enemy's execution threshold and progressively reducing its movement and attack speed.
    
- Preserves the original Breach DMG vulnerabilities and additional Stability Barrier DMG throughout its active phase.
    
- Preserves ordinary Freeze and its associated Critical Chance vulnerability while the original Freeze remains active.
    
- Successful Ice applications progressively increase the execution threshold and combination-specific Slow.
    
- Successful Ice applications extend the active duration with diminishing returns.
    
- Cold DMG can trigger execution through active Stability Barriers during the active phase.
    
- Upon natural expiration, enters a five-second lingering phase.
    
- The lingering phase preserves only the accumulated execution threshold while the world stabilizes the affected entity.
    
- Follows the group-exclusive status combination rules established in [[Status]].
    

## Activation

### Requirements

- Active Breach, representing six completed Puncture stacks.
    
- An eligible completed six-stack Ice set.
    
- Both contributing status sets belong to the same eligible group.
    
- Eligibility under the universal status combination rules.
    
- Both activation orders are valid.
    
- Actual Freeze is not required for activation.
    
- Freeze immunity does not prevent Frost Penetration from activating.
    
- Stability Barrier protection against Freeze does not inherently prevent Frost Penetration from activating.
    

### Activation Effects

- Preserves the original Breach DMG vulnerabilities.
    
- Preserves the original Breach Stability Barrier DMG bonus.
    
- Stores the accumulated Ice DMG of the contributing completed Ice set.
    
- Establishes the initial execution threshold.
    
- Establishes the initial combination-specific Slow.
    
- Preserves or resolves ordinary Freeze according to its established rules.
    
- Preserves the Critical Chance vulnerability associated with ordinary Freeze.
    
- Establishes an initial active duration of five seconds.
    
- Initializes the diminishing duration extension progression.
    
- Begins World Stabilization restrictions.
    
- Prevents ordinary Puncture and Ice accumulation within the responsible group's status pools.
    
- Enables further combination-specific progression through successful Ice applications.
    
- Immediately evaluates execution eligibility according to the initiating DMG instance and applicable execution requirements.
    

### Breach First

- The enemy already possesses active Breach.
    
- The sixth Ice stack completes an eligible Ice set.
    
- Frost Penetration activates.
    
- All existing Breach modifiers are preserved.
    
- The completed Ice set determines the initial internal freezing progression.
    
- Ordinary Freeze resolves according to established Ice rules.
    
- The initiating Cold DMG can trigger execution if all applicable execution requirements are satisfied.
    
- The initiating sixth Ice stack is included in the initial six-stack Ice calculation.
    
- It does not contribute its stored Ice DMG a second time as a subsequent Frost Penetration application.
    

### Ice First

- The enemy already possesses an eligible completed Ice set.
    
- The sixth Puncture stack completes Breach.
    
- Frost Penetration activates.
    
- The newly completed Breach modifiers are preserved.
    
- The existing completed Ice set determines the initial internal freezing progression.
    
- Existing ordinary Freeze and its remaining duration are preserved where applicable.
    
- Ordinary Freeze does not receive an independent duration refresh through Frost Penetration activation.
    
- The initiating Puncture attack can trigger execution against an unprotected enemy if it satisfies the ordinary execution requirements.
    
- A non-Cold initiating attack cannot execute an enemy through an active Stability Barrier.
    

## Breach Preservation

### DMG Vulnerability

- Frost Penetration preserves the physical and magical DMG vulnerabilities established by the contributing Breach.
    
- Physical DMG vulnerability remains associated with physical DMG.
    
- Magical DMG vulnerability remains associated with magical DMG.
    
- Original vulnerability values remain unchanged throughout the active phase.
    
- Subsequent Ice applications do not increase the preserved Breach vulnerabilities.
    
- Subsequent Puncture applications cannot replace or increase the preserved Breach vulnerabilities.
    
- Preserved vulnerabilities do not naturally decay during the active phase.
    
- All preserved Breach vulnerabilities disappear when the active phase ends.
    

### Stability Barrier DMG

- Frost Penetration preserves the additional Stability Barrier DMG provided by ordinary Breach.
    
- The original Barrier DMG bonus remains unchanged throughout the active phase.
    
- Frost Penetration does not independently increase the preserved Breach Barrier DMG bonus.
    
- Its additional interaction with Stability Barriers originates from its Cold-based execution mechanic.
    
- The preserved Barrier DMG bonus disappears when the active phase ends.
    

### Universal Puncture Combination Principle

- Puncture combinations preserve the original Breach modifiers throughout their respective active phases by default.
    
- Individual combinations may establish explicit exceptions.
    
- Preserved Breach modifiers include:
    
    - Physical DMG vulnerability.
        
    - Magical DMG vulnerability.
        
    - Additional Stability Barrier DMG.
        
- [[x Short Circuit]] is intended to specialize further in Stability Barrier destruction beyond the ordinary preserved Breach bonus.
    
- Frost Penetration instead specializes in internal freezing and execution.
    

## Frost Penetration Phases

Frost Penetration consists of two primary phases.

- Active Phase.
    
- Lingering Phase.
    

The Active Phase can additionally be divided into periods with and without ordinary Freeze.

|Property|Active with ordinary Freeze|Active without ordinary Freeze|Lingering|
|---|---|---|---|
|Execution threshold|Active|Active|Preserved|
|Threshold progression|Yes|Yes|No|
|Breach DMG vulnerability|Yes|Yes|No|
|Breach Barrier DMG bonus|Yes|Yes|No|
|Ordinary Freeze|Yes|No|No|
|Ordinary Critical Chance vulnerability|Yes|No|No|
|Frost Penetration Slow|Yes|Yes|No|
|Duration extension|Yes|Yes|No|
|Cold execution through Barrier|Yes|Yes|No|
|Ordinary Puncture accumulation|Prevented|Prevented|Prevented|
|Ordinary Ice accumulation|Prevented|Prevented|Prevented|

- Ordinary Freeze is not required to maintain the active phase.
    
- The enemy is expected to eventually thaw while Frost Penetration remains active.
    
- Continued Ice applications can maintain and strengthen Frost Penetration after ordinary Freeze expires.
    
- The lingering phase represents the world's ongoing restoration of accumulated internal damage.
    

## Internal Freezing Progression

### Core Mechanics

- Frost Penetration accumulates internal freezing potential.
    
- Internal freezing potential determines:
    
    - The enemy's execution threshold.
        
    - Frost Penetration's combination-specific Slow.
        
- Both properties originate from the same underlying stored Ice DMG.
    
- Initial progression originates from the six consumed Ice stacks.
    
- Subsequent progression originates from successful Ice applications during the active phase.
    
- Ordinary Puncture applications do not increase internal freezing progression.
    
- Ordinary attacks that do not successfully apply Ice do not increase internal freezing progression.
    
- Eligible Cold DMG can trigger execution without necessarily increasing internal freezing progression.
    

### Initial Stored Ice DMG

- References the accumulated stored Ice DMG of all six contributing Ice stacks.
    
- Stored physical and magical Ice DMG both contribute to the accumulated internal freezing potential.
    
- References the original stored offensive Ice DMG before target-side DEF mitigation.
    
- Includes applicable stored critical strike results.
    
- Includes applicable stored Critical DMG multipliers.
    
- Does not use actual HP removed from the enemy.
    
- Does not use Stability Barrier absorption to determine stored Ice DMG.
    
- Ice DMG Resistance is evaluated separately and dynamically against accumulated progression.
    

`Initial Stored Ice DMG = Sum of the Stored Ice DMG of All Six Contributing Ice Stacks`

### Subsequent Ice Applications

- Every successful Ice application during the active phase contributes additional stored Ice DMG.
    
- The contributing Ice application uses its individually calculated stored offensive Ice DMG.
    
- Includes applicable critical strike results.
    
- Includes applicable Critical DMG multipliers.
    
- Does not generate an ordinary Ice stack within the responsible group's ordinary Ice pool.
    
- Instead, the application contributes directly to Frost Penetration.
    
- No FIFO replacement of the original six Ice contributions occurs.
    
- Previously accumulated internal freezing potential remains preserved.
    
- Individual contributions do not naturally decay throughout the active phase.
    

`Accumulated Stored Ice DMG = Previous Stored Ice DMG + New Stored Ice DMG`

### Multiple Applications

- An attack capable of successfully applying multiple Ice stacks generates an individual contribution for each successful application.
    
- Each successful application contributes its own stored Ice DMG.
    
- Each application can independently advance the diminishing duration extension progression.
    
- Multiple successful Ice applications are not treated as a single progression contribution.
    
- Execution eligibility is evaluated after resolving the relevant DMG and associated progression.
    

### Progression Coefficient

- The provisional internal freezing progression coefficient is `0.0005` percentage points per point of stored Ice DMG.
    

`Raw Internal Freezing Progression (pp) = Accumulated Stored Ice DMG × 0.0005`

|Accumulated Stored Ice DMG|Raw Internal Freezing Progression|
|---|---|
|1,000|0.5%|
|5,000|2.5%|
|10,000|5%|
|20,000|10%|
|50,000|25%|
|100,000|50%|
|150,000|75%|
|200,000|100%|

- Values are illustrative.
    
- The coefficient remains subject to future numerical balancing.
    
- Potential future scaling based on enemy maximum HP remains open for review.
    

### Unrestricted Stored Progression

- Raw internal freezing progression can exceed 50%.
    
- No maximum underlying stored Ice DMG is currently established.
    
- No maximum raw internal freezing progression is currently established.
    
- Effective execution thresholds remain restricted by their respective caps.
    
- Effective Frost Penetration Slow remains restricted by its own cap and applicable resistance rules.
    
- Additional stored progression beyond the effective cap can compensate for enemy resistances and scaling reductions.
    
- Additional stored progression does not independently bypass effective caps.
    

## Execution Threshold

### Core Mechanics

- The execution threshold represents a percentage of the enemy's current maximum HP.
    
- If the enemy's remaining HP reaches or falls below the effective execution threshold, an eligible DMG instance can execute the enemy.
    
- Execution directly kills the affected enemy.
    
- Execution is not an independently calculated DMG instance.
    
- Execution does not independently perform a critical strike roll.
    
- Execution does not independently undergo ordinary DEF mitigation.
    
- Execution does not independently undergo ordinary DMG vulnerability calculations.
    
- Execution does not independently undergo additional DMG Resistance calculations.
    
- Ice DMG Resistance influences the threshold itself rather than mitigating execution after it succeeds.
    

### Effective Execution Threshold Formula

`Raw Progression = Accumulated Stored Ice DMG × 0.0005`

`Adjusted Progression = Raw Progression × Enemy-Specific Progression Multiplier × (1 − Effective Ice DMG Resistance)`

`Effective Execution Threshold = min(Execution Threshold Cap, Adjusted Progression)`

- Effective Ice DMG Resistance is expressed as a decimal.
    
- Progression values and execution thresholds are expressed in percentage points.
    
- Enemy-specific progression multipliers default to ordinary effectiveness unless otherwise established.
    
- Negative Ice DMG Resistance can amplify adjusted progression.
    
- Effective execution thresholds cannot exceed the applicable enemy-specific cap.
    
- Execution immunity prevents execution regardless of underlying progression.
    

### Execution Threshold Caps

|Enemy classification|Maximum execution threshold|
|---|---|
|Ordinary Enemy|50%|
|Elite|25%|
|Boss|10%|
|Execution-Immune Enemy|Execution prevented|

- Ordinary enemy cap is currently established at 50%.
    
- Elite and boss caps are provisional.
    
- Individual enemies may possess specific exceptions.
    
- Bosses may additionally possess a reduction to applied internal freezing progression.
    
- Exact boss-specific progression reduction values remain subject to future balancing.
    
- Enemy-specific execution caps do not independently remove accumulated stored progression.
    

### Maximum HP Reference

`Execution HP Threshold = Current Maximum HP × Effective Execution Threshold / 100`

- Uses the enemy's current maximum HP.
    
- Changes to maximum HP dynamically change the corresponding absolute HP threshold.
    
- Changes to maximum HP do not independently change the stored percentage-based progression.
    
- Healing does not remove accumulated internal freezing progression.
    
- Healing above the threshold temporarily prevents execution until the enemy satisfies the HP requirement again.
    
- Changes to maximum HP or healing do not independently trigger execution.
    

### Example

- Enemy maximum HP: 100,000.
    
- Effective execution threshold: 35%.
    

`Execution HP Threshold = 100,000 × 0.35 = 35,000 HP`

- An eligible DMG instance can execute the enemy if it survives ordinary DMG resolution with 35,000 HP or less.
    
- The enemy does not automatically die merely because its HP or threshold changes without an eligible execution trigger.
    

## Execution Conditions

### General Requirements

For execution to occur:

- Frost Penetration must have an active or lingering execution threshold.
    
- The enemy must not possess execution immunity.
    
- The enemy must not be invulnerable.
    
- The enemy must survive ordinary resolution of the triggering DMG.
    
- The enemy's remaining HP must be equal to or below its effective execution threshold.
    
- The triggering DMG must belong to the group responsible for the relevant Frost Penetration.
    
- The triggering DMG must satisfy the applicable DMG source and Stability Barrier requirements.
    
- The effective execution threshold must be greater than zero.
    

### Execution Trigger Frequency

- Execution eligibility is evaluated through eligible DMG instances.
    
- Successful Ice application is not universally required to trigger execution.
    
- Cold DMG without a successful Ice application can trigger execution.
    
- Successful Ice applications can simultaneously increase the threshold and provide an eligible execution trigger.
    
- No independent periodic execution check is introduced.
    
- Threshold increases alone do not automatically execute the enemy without an eligible triggering DMG instance.
    

### Minimum DMG Requirement

- The triggering DMG instance must deal at least 1 resolved DMG to an eligible destination.
    
- Completely mitigated DMG does not trigger execution.
    
- Missed attacks do not trigger execution.
    
- Dodged attacks do not trigger execution.
    
- Successful status applications without sufficient resolved DMG can increase internal freezing progression where applicable.
    
- Such applications cannot independently execute the enemy.
    
- During the active phase, eligible Cold DMG dealt exclusively to a Stability Barrier can satisfy the minimum DMG requirement.
    

### Eligible DMG Sources

- Ordinary direct Cold DMG.
    
- Ordinary direct non-Cold DMG against unprotected enemies.
    
- Eligible Ice-related status combination DMG.
    
- Ice-related combinations can qualify as Cold-related execution triggers even when their individual DMG components possess different DMG types.
    
- [[Shattering Voltage]] is an established example of an Ice-related combination capable of triggering execution.
    
- Non-Ice DoT, such as ordinary Burn or Laceration, does not trigger execution.
    
- Exact classification of additional indirect DMG sources remains subject to future universal DMG source rules.
    

### Execution Source Overview

|DMG source|Active, no Barrier|Active, Barrier|Lingering, no Barrier|Lingering, Barrier|
|---|---|---|---|---|
|Direct Cold DMG|Yes|Yes|Yes|No|
|Eligible Ice-related combination DMG|Yes|Yes|Yes|No|
|Direct non-Cold DMG|Yes|No|Yes|No|
|Non-Ice DoT|No|No|No|No|
|Zero resolved DMG|No|No|No|No|

- The table assumes all other execution requirements are satisfied.
    
- Direct non-Cold DMG that destroys the Barrier and subsequently damages HP can qualify.
    
- During the lingering phase, execution requires the enemy to be unprotected and an eligible DMG instance to satisfy the HP DMG requirement.
    

## Execution Resolution

### Resolution Order

1. Resolve the triggering attack or eligible combination DMG.
    
2. Resolve applicable Stability Barrier and HP DMG.
    
3. Resolve associated successful status applications.
    
4. Activate Frost Penetration if its activation requirements are satisfied.
    
5. Apply eligible internal freezing progression.
    
6. Recalculate the effective execution threshold using current resistance and scaling values.
    
7. Determine whether the enemy survives ordinary DMG resolution.
    
8. Evaluate execution immunity, invulnerability and group ownership.
    
9. Evaluate the applicable DMG source and Stability Barrier requirements.
    
10. Compare remaining HP against the effective execution threshold.
    
11. Execute the enemy if all requirements are satisfied.
    
12. Resolve ordinary enemy death-related effects.
    

- Detailed implementation ordering remains subject to universal DMG and status resolution rules.
    
- The intended result is that both the triggering DMG and its eligible progression contribution are considered before execution.
    
- The triggering DMG is not retroactively amplified by a newly established execution threshold.
    

### Initial Activation

- Frost Penetration immediately evaluates execution eligibility when activating through an eligible triggering DMG instance.
    
- The initial accumulated Ice DMG can establish a threshold above the enemy's current remaining HP.
    
- Immediate execution is permitted if all ordinary execution requirements are satisfied.
    
- Initial activation does not bypass Stability Barrier restrictions.
    
- Initial activation does not bypass the minimum resolved DMG requirement.
    
- Initial activation does not bypass execution immunity or invulnerability.
    

### Example — Threshold Progression

- Enemy remaining HP: 40%.
    
- Current execution threshold: 39%.
    
- Active Frost Penetration.
    
- The enemy possesses a Stability Barrier.
    

A successful Cold attack:

- Deals sufficient DMG to the Stability Barrier.
    
- Successfully applies Ice.
    
- Increases the effective execution threshold to 41%.
    
- Does not deal any HP DMG.
    

Result:

- The enemy remains at 40% HP after ordinary DMG resolution.
    
- The new execution threshold is 41%.
    
- The Cold DMG satisfies the active Barrier execution requirement.
    
- The enemy is executed.
    

### Ordinary Lethal DMG

- Ordinary lethal DMG takes priority over execution.
    
- If the triggering DMG already defeats the enemy, execution does not separately occur.
    
- Execution only resolves when the enemy survives the ordinary DMG instance.
    
- No duplicate enemy death event is generated.
    
- No duplicate death-triggered effect is generated.
    

### Simultaneous Execution Attempts

- Multiple eligible players may attempt to trigger execution during the same resolution period.
    
- Execution can successfully resolve only once.
    
- The first successfully resolved execution determines the triggering player.
    
- Subsequent execution attempts cannot execute an already defeated enemy.
    
- Exact simultaneous event ordering follows universal combat resolution rules.
    

### Death-Triggered Effects

- Execution counts as an ordinary enemy death.
    
- Execution triggers applicable ordinary death-related effects.
    
- Can trigger [[Corrosion]] spreading.
    
- Can trigger eligible Toxic Blight transfers from [[Toxic Combustion]].
    
- Can trigger other eligible death-related status effects.
    
- Execution does not independently prevent ordinary loot, participation or reward resolution.
    
- Death-triggered effects follow their respective ownership and eligibility rules.
    

## Stability Barrier Interactions

### Preserved Breach Bonus

- Additional Stability Barrier DMG provided by Breach remains active throughout the active phase.
    
- The preserved bonus disappears when the active phase expires or Frost Penetration is cleansed.
    
- The lingering phase does not provide additional Barrier DMG.
    

### Active Phase Execution

- During active Frost Penetration, Cold DMG can trigger execution through an active Stability Barrier.
    
- Eligible Ice-related combination DMG can also trigger execution through an active Stability Barrier.
    
- At least 1 resolved DMG must be dealt.
    
- DMG dealt exclusively to the Stability Barrier can satisfy this requirement.
    
- Successful Ice application is not required if the execution threshold is already sufficient.
    
- Execution can occur without damaging the enemy's HP.
    
- Execution directly defeats the enemy despite the remaining Stability Barrier.
    
- Non-Cold DMG cannot independently trigger execution through an active Stability Barrier.
    

### Barrier Destruction Through Non-Cold DMG

- A non-Cold DMG instance can become eligible to trigger execution by destroying the remaining Stability Barrier and dealing excess DMG to HP.
    
- At least 1 resolved HP DMG must remain after Barrier destruction.
    
- Dealing exactly enough DMG to destroy the Stability Barrier without damaging HP does not qualify as an execution trigger.
    
- Execution eligibility is evaluated after ordinary DMG resolution.
    

### Example — Non-Cold Barrier Destruction

- Enemy remaining HP: 25%.
    
- Effective execution threshold: 30%.
    
- Remaining Stability Barrier capacity: 1,000.
    

|Resolved non-Cold DMG|Result|
|---|---|
|900|Barrier remains active; no execution|
|1,000|Barrier destroyed without HP DMG; no execution|
|1,001|Barrier destroyed and at least 1 HP DMG dealt; execution possible|

- Assumes the listed DMG resolves into the relevant Barrier and HP values without further mitigation.
    
- All other execution requirements must still be satisfied.
    

### Lingering Phase Execution

- The lingering phase does not allow execution through an active Stability Barrier.
    
- Cold DMG loses its special Barrier execution eligibility.
    
- Eligible Ice-related combination DMG also loses its special Barrier execution eligibility.
    
- An eligible DMG instance must damage the unprotected enemy's HP.
    
- A hit that destroys the remaining Barrier and deals sufficient excess HP DMG can trigger execution.
    
- The lingering threshold remains remembered while the enemy is protected.
    
- The threshold becomes usable again when applicable execution requirements are satisfied.
    

### Slow Protection

- Stability Barriers prevent Frost Penetration's combination-specific Slow from affecting the enemy.
    
- Internal freezing progression continues accumulating while the Barrier remains active.
    
- Effective execution threshold progression remains functional.
    
- Accumulated Slow potential remains remembered.
    
- Once the Stability Barrier breaks, the accumulated Slow immediately becomes effective.
    
- If a Stability Barrier is restored, Frost Penetration's Slow becomes suppressed again.
    
- Suppressing Slow does not remove accumulated internal freezing progression.
    
- Detailed Stability Barrier protection mechanics follow [[Stability Barrier System]].
    

## Combination-Specific Slow

### Core Mechanics

- Frost Penetration progressively slows the affected enemy through internal freezing.
    
- Slow originates from the same accumulated stored Ice DMG as the execution threshold.
    
- Reduces movement speed.
    
- Reduces attack speed.
    
- Maximum Frost Penetration-specific Slow is provisionally 50% before its interaction with other Slow effects.
    
- Slow remains active throughout the active phase.
    
- Slow and execution progression continue after ordinary Freeze expires.
    
- Slow progression can continue after diminishing duration extensions reach zero.
    
- Successful Ice applications maintain and strengthen the accumulated Slow.
    
- Frost Penetration's Slow does not possess a shorter independent expiration timer.
    
- Its duration follows the active Frost Penetration duration.
    
- The combination-specific Slow disappears completely upon entering the lingering phase.
    

### Slow Calculation

- Raw internal freezing progression supplies the underlying Slow potential.
    
- Enemy-specific progression reduction affects both execution and Slow progression.
    
- Ice DMG Resistance affects both execution and Slow progression.
    
- General Slow Resistance affects only Slow.
    
- Execution caps and Slow caps are evaluated according to their respective rules.
    
- Execution immunity does not inherently prevent Slow.
    
- Stability Barrier protection can suppress Slow independently of threshold progression.
    

`Adjusted Internal Freezing Progression = Raw Internal Freezing Progression × Enemy-Specific Progression Multiplier × (1 − Effective Ice DMG Resistance)`

`Frost Penetration Slow Potential = min(50%, Adjusted Internal Freezing Progression)`

`Effective Frost Penetration Slow = Frost Penetration Slow Potential × (1 − Effective Slow Resistance)`

- The above represents the current intended separation of internal freezing progression and general Slow Resistance.
    
- Effective caps and their precise order relative to resistance calculations remain subject to universal numerical balancing.
    
- Forced thawing can subsequently reduce the individual effective Slow contribution.
    
- Additional universal Slow rules apply when Frost Penetration interacts with other Slow sources.
    

### Shared Progression

Against an ordinary enemy without applicable resistances:

|Internal Freezing Progression|Execution Threshold|Frost Penetration Slow|
|---|---|---|
|10%|10%|10%|
|25%|25%|25%|
|40%|40%|40%|
|50%|50%|50%|
|80%|50%|50%|

- Both properties originate from the same underlying progression.
    
- Their effective values can differ due to enemy-specific execution caps, Slow Resistance, Barrier protection and execution immunity.
    

### Slow During Ordinary Freeze

- Internal freezing progression remains functional while the enemy is frozen.
    
- Frost Penetration's Slow can accumulate while ordinary Freeze remains active.
    
- Ordinary Freeze temporarily overrides ordinary movement and attack speed.
    
- Accumulated Slow remains remembered during Freeze.
    
- When ordinary Freeze ends, the applicable accumulated Slow becomes relevant immediately.
    
- Frost Penetration can participate in accumulated Cold Slow causing a subsequent Freeze.
    

### Slow During the Lingering Phase

- Combination-specific Slow is completely removed when the active phase expires.
    
- Stored execution progression remains remembered.
    
- The remembered execution threshold does not generate Slow during the lingering phase.
    
- Changes to resistance can still modify the lingering execution threshold.
    
- Resistance changes cannot restore Frost Penetration's expired Slow.
    
- Unrelated independent Slow effects remain functional according to their own rules.
    

## Ice DMG Resistance

### Core Mechanics

- Ice DMG Resistance dynamically affects Frost Penetration's execution threshold.
    
- Ice DMG Resistance dynamically affects Frost Penetration's Slow progression.
    
- Resistance is applied to accumulated raw internal freezing progression.
    
- Previously accumulated stored Ice DMG is not reduced or removed by resistance.
    
- Resistance is evaluated against the current accumulated progression.
    
- Ice DMG Resistance is not applied twice to the same Frost Penetration Slow calculation.
    
- General Slow Resistance remains a separate multiplier.
    

### Dynamic Resistance

- Increasing Ice DMG Resistance reduces the current effective execution threshold.
    
- Decreasing Ice DMG Resistance increases the current effective execution threshold.
    
- Increasing Ice DMG Resistance reduces the current Frost Penetration Slow potential.
    
- Decreasing Ice DMG Resistance increases the current Frost Penetration Slow potential.
    
- Applicable effective caps remain enforced.
    
- Dynamic resistance changes do not modify accumulated raw internal freezing progression.
    
- Dynamic resistance applies during both active and lingering phases for execution threshold calculations.
    
- Frost Penetration's Slow is only calculated as an active effect during the active phase.
    

### Example

Assume:

- Raw internal freezing progression: 40%.
    
- Enemy-specific progression multiplier: 1.
    
- Ordinary enemy execution cap: 50%.
    
- No additional Slow Resistance.
    

|Ice DMG Resistance|Execution Threshold|Frost Penetration Slow|
|---|---|---|
|−25%|50%|50%|
|0%|40%|40%|
|25%|30%|30%|
|50%|20%|20%|
|75%|10%|10%|
|100%|0%|0%|

### Progression Beyond the Cap

|Raw Progression|Ice DMG Resistance|Effective Execution Threshold|
|---|---|---|
|50%|50%|25%|
|80%|50%|40%|
|100%|50%|50%|
|150%|50%|50%|
|100%|75%|25%|

- Stored progression beyond the ordinary 50% cap remains valuable against resistant enemies.
    
- Resistance reduction can reveal previously ineffective stored progression.
    
- Effective execution thresholds still cannot exceed their corresponding caps.
    

### Complete Ice DMG Resistance

- At 100% effective Ice DMG Resistance, the effective execution threshold becomes zero.
    
- Frost Penetration's Slow potential becomes zero.
    
- Stored internal freezing progression remains remembered.
    
- Successful Ice applications can continue increasing underlying stored Ice DMG if they are otherwise permitted.
    
- Such applications do not increase the current effective execution threshold while complete resistance remains active.
    
- Such applications cannot extend Frost Penetration's duration.
    
- Such applications do not consume diminishing duration extension steps.
    
- If Ice DMG Resistance subsequently decreases, accumulated progression becomes effective again.
    
- Complete resistance does not independently cleanse or expire Frost Penetration.
    

### Negative Ice DMG Resistance

- Negative Ice DMG Resistance amplifies effective internal freezing progression.
    
- Can increase the effective execution threshold.
    
- Can increase Frost Penetration's Slow potential.
    
- Cannot bypass applicable effective caps.
    
- Follows the universal effective resistance rules established in [[Status]].
    

### Resistance Changes and Execution

- Changes to Ice DMG Resistance do not independently execute the enemy.
    
- A resistance reduction can increase the effective threshold above the enemy's remaining HP.
    
- Another eligible DMG instance is still required to trigger execution.
    
- If an eligible attack both changes resistance and provides the appropriate execution trigger, execution evaluates the resulting threshold according to ordinary resolution rules.
    

## Slow Resistance

### General Slow Resistance

- Slow Resistance is an independent enemy-side resistance attribute.
    
- Applies to Cold and non-Cold Slow.
    
- Defaults to 0% unless otherwise established.
    
- Dynamically affects currently active Slow effects.
    
- Can reduce movement speed reduction.
    
- Can reduce attack speed reduction where the originating Slow affects attack speed.
    
- Does not independently reduce Frost Penetration's execution threshold.
    
- Does not independently remove stored internal freezing progression.
    

### Ice DMG Resistance and Slow Resistance

- Ice DMG Resistance and Slow Resistance represent different properties.
    
- Ice DMG Resistance affects Frost Penetration's underlying effective internal freezing progression.
    
- Slow Resistance affects the resulting Slow.
    
- Both multipliers apply independently.
    
- Slow Resistance does not affect the execution threshold.
    

### Example

- Raw internal freezing progression: 50%.
    
- Ice DMG Resistance: 20%.
    
- Slow Resistance: 50%.
    
- Enemy-specific progression multiplier: 1.
    

`Adjusted Internal Freezing Progression = 50% × 0.8 = 40%`

`Effective Execution Threshold = 40%`

`Effective Frost Penetration Slow = 40% × 0.5 = 20%`

- The execution threshold remains 40%.
    
- The Slow is reduced to 20%.
    

## Boss & Elite Interactions

### Elite Execution

- Elite enemies provisionally possess a maximum execution threshold of 25%.
    
- Elite enemies can otherwise be executed according to ordinary Frost Penetration rules.
    
- Individual elites may possess additional scaling reductions, resistances or immunities.
    
- Exact elite-specific progression scaling remains subject to future balancing.
    

### Boss Execution

- Boss enemies provisionally possess a maximum execution threshold of 10%.
    
- Bosses may additionally reduce the amount of applied internal freezing progression.
    
- Boss-specific progression reduction affects both execution and Slow progression.
    
- Boss-specific progression reduction is independent of ordinary Ice DMG Resistance.
    
- Boss-specific progression reduction is independent of general Slow Resistance.
    
- These modifiers apply multiplicatively.
    
- Boss execution does not inherently require a separate execution DMG formula.
    
- Individual bosses may possess execution immunity or other explicit exceptions.
    

### Boss Slow Resistance Progression

- Bosses progressively gain Slow Resistance from Lv. 1 to Lv. 50.
    
- Bosses reach 95% Slow Resistance at Lv. 50.
    
- Bosses above Lv. 50 retain the 95% Slow Resistance value by default.
    
- The precise level-scaling curve remains subject to future numerical balancing.
    
- Individual bosses may possess explicit exceptions.
    
- Bosses above Lv. 50 remain susceptible to Freeze for now.
    
- Boss level does not automatically grant Freeze immunity.
    
- Freeze immunity may still be assigned individually.
    
- Boss susceptibility to Freeze remains subject to future review.
    

### Illustrative Boss Scaling

Assume:

- Raw internal freezing progression: 100%.
    
- Illustrative boss-specific progression multiplier: 0.5.
    
- Ice DMG Resistance: 20%.
    
- Slow Resistance: 95%.
    
- Boss execution threshold cap: 10%.
    

`Adjusted Progression = 100% × 0.5 × 0.8 = 40%`

`Effective Execution Threshold = min(10%, 40%) = 10%`

`Effective Slow = 40% × 0.05 = 2%`

- Boss-specific progression reduction affects both properties.
    
- Ice DMG Resistance affects both properties.
    
- Slow Resistance exclusively affects Slow.
    
- The example progression multiplier is illustrative and not an established boss-specific value.
    

### Freeze Immunity

- Freeze-immune enemies can still accumulate ordinary Ice stacks.
    
- Freeze immunity does not inherently prevent completed Ice sets.
    
- Freeze immunity does not inherently prevent Frost Penetration activation.
    
- Freeze-immune enemies cannot experience ordinary Freeze.
    
- They cannot become frozen through accumulated Cold Slow.
    
- Applicable Slow remains functional according to their resistances.
    
- Maximum effective Slow against Freeze-immune enemies is provisionally capped at 95%.
    

### Execution Immunity

- Individual enemies may possess complete execution immunity.
    
- Execution immunity prevents Frost Penetration from directly executing the enemy.
    
- Internal freezing progression can still accumulate.
    
- Combination-specific Slow remains functional.
    
- Preserved Breach modifiers remain functional.
    
- Duration extension remains functional.
    
- Ordinary Freeze remains functional where permitted.
    
- Execution-immune enemies do not display an achievable execution threshold marker.
    

## Ordinary Freeze

### Preservation

- Frost Penetration preserves ordinary Freeze associated with the contributing completed Ice set.
    
- Ordinary Freeze retains its established remaining duration.
    
- Ordinary Freeze retains its associated Critical Chance vulnerability.
    
- Ordinary Freeze follows ordinary Ice crowd-control protection rules.
    
- Frost Penetration does not require the enemy to remain frozen throughout its active duration.
    
- Ordinary Freeze can expire independently of Frost Penetration.
    
- Upon ordinary thawing, its associated Critical Chance vulnerability disappears immediately.
    
- Frost Penetration continues functioning during the remainder of its active phase.
    

### Duration Extensions

- Successful Ice applications extend Frost Penetration's active duration.
    
- These extensions do not independently extend the original ordinary Freeze duration.
    
- Successful Ice applications instead increase accumulated internal freezing progression and Slow.
    
- Ordinary Freeze remains governed by its own established rules.
    
- Frost Penetration's accumulated Slow may combine with other Cold Slow effects to produce accumulated Freeze.
    

### Forced Thawing

- Ordinary Freeze can be forcibly removed by applicable effects such as [[Disruption]].
    
- Forced removal ends the associated ordinary Critical Chance vulnerability.
    
- Forced removal does not independently remove Frost Penetration.
    
- Stored internal freezing progression remains unaffected.
    
- Preserved Breach modifiers remain active.
    
- Frost Penetration's active duration remains unchanged.
    
- The accumulated execution threshold remains functional.
    
- Applicable combination-specific Slow remains subject to universal forced-thawing rules when accumulated Freeze is also involved.
    

### Active Phase Expiration

- Entering the lingering phase forcibly removes any remaining ordinary Freeze associated with the combination.
    
- Removes its associated Critical Chance vulnerability.
    
- Removes Frost Penetration's combination-specific Slow.
    
- Unrelated independent crowd-control effects remain governed by their own rules.
    
- The lingering execution threshold does not independently generate Freeze.
    

## Universal Slow Mechanics

The following mechanics were established during Frost Penetration's design.

They are universal combat rules rather than Frost Penetration-exclusive effects and should be consolidated into [[Status]] during the final status documentation revision.

### Slow Categories

Slow is divided into two separate categories.

- Cold Slow.
    
- Non-Cold Slow.
    

|Property|Cold Slow|Non-Cold Slow|
|---|---|---|
|Can accumulate across sources|Yes|Yes|
|Can accumulate across groups|Yes|Yes|
|Affected by Slow Resistance|Yes|Yes|
|Can cause Freeze|Yes|No|
|Maximum effective Slow against Freeze-susceptible enemies|100%|95%|
|Maximum effective Slow against Freeze-immune enemies|95%|95%|
|Can be proportionally reduced by forced thawing|Yes|No|

- Ice-based Slow follows applicable Ice DMG Resistance interactions.
    
- Non-Cold Slow does not inherently reference Ice DMG Resistance.
    
- Specific Slow sources may establish additional resistance interactions.
    

### Independent Slow Effects

- Each independent Slow effect retains its own source.
    
- Each independent Slow effect retains its own magnitude.
    
- Each independent Slow effect retains its own duration.
    
- Each independent Slow effect retains applicable group ownership and contributor attribution.
    
- Slow effects accumulate only within their respective Cold or non-Cold category.
    
- Independent groups can contribute to the same enemy-side accumulated Slow.
    
- Group restrictions prevent players from interacting with another group's status progression.
    
- Group restrictions do not prevent applicable enemy-side Slow effects from accumulating.
    

### Effective Slow Selection

- Accumulated Cold Slow and accumulated non-Cold Slow are evaluated separately.
    
- The stronger effective Slow category determines the applied ordinary Slow.
    
- Cold and non-Cold Slow values are not added together.
    
- Non-Cold Slow does not contribute toward accumulated Freeze.
    
- A weak Cold Slow cannot convert a strong non-Cold Slow into Freeze.
    
- Accumulated non-Cold Slow remains capped at 95%.
    
- Accumulated Cold Slow can cause Freeze upon reaching 100%.
    
- Freeze-immune enemies cannot exceed 95% effective Slow through either category.
    

`Applied Ordinary Slow = max(Effective Cold Slow, Effective Non-Cold Slow)`

### Examples

|Accumulated Cold Slow|Accumulated Non-Cold Slow|Applied Effect|
|---|---|---|
|30%|50%|50% Slow|
|60%|40%|60% Slow|
|60%|60%|60% Slow|
|90%|95%|95% Slow|
|10%|100%|95% Slow|
|100%|0%|Freeze|
|100%|95%|Freeze|
|50%|120%|95% Slow|

- Assumes the enemy is susceptible to Freeze and all listed contributions are already resistance-adjusted.
    

### Accumulated Cold Slow & Freeze

- Independent Cold Slow effects accumulate while their respective durations overlap.
    
- If their combined effective Cold Slow reaches or exceeds 100%, the enemy becomes frozen.
    
- Accumulated Freeze remains active only while the combined effective Cold Slow remains at or above 100%.
    
- No independent Freeze duration is established.
    
- Each contributing Slow retains its own independent duration.
    
- Once the combined effective Cold Slow falls below 100%, the enemy immediately thaws.
    
- Remaining Cold and non-Cold Slow effects continue functioning according to their respective values and durations.
    
- Dynamic resistance changes can influence whether accumulated Cold Slow reaches or maintains the Freeze threshold.
    

### Example — Overlapping Cold Slow

|Time|Cold Slow A|Cold Slow B|Result|
|---|---|---|---|
|0–2s|60%|Inactive|60% Slow|
|2–5s|60%|40%|Freeze|
|5–7s|Expired|40%|40% Slow|
|After 7s|Expired|Expired|No Slow|

- Freeze only exists during the overlapping period in which effective Cold Slow reaches 100%.
    
- Freeze does not extend either contributing Slow's duration.
    

### Direct Freeze vs. Accumulated Freeze

|Property|Direct Freeze|Accumulated Freeze|
|---|---|---|
|Trigger|Completed Ice set|At least 100% effective Cold Slow|
|Independent duration|Yes|No|
|Ordinary Critical Chance vulnerability|Yes|No|
|Affected by Slow Resistance|No|Indirectly through Cold Slow|
|Requires completed Ice set|Yes|No|
|Ends when overlapping Slow falls below 100%|No|Yes|

- Ordinary Freeze generated through six Ice stacks remains independent of Slow Resistance.
    
- Slow Resistance makes accumulating sufficient Cold Slow more difficult.
    
- Slow Resistance does not independently reduce the duration of ordinary Freeze.
    
- Accumulated Freeze does not grant ordinary Ice Critical Chance vulnerability.
    
- Accumulated Freeze does not independently trigger ordinary completed Ice-set effects.
    
- Accumulated Freeze does not independently complete an Ice set.
    

### Overlapping Direct and Accumulated Freeze

- Ordinary Freeze and accumulated Freeze can coexist.
    
- If ordinary Freeze expires while sufficient accumulated Cold Slow remains active, the enemy remains frozen.
    
- The ordinary Critical Chance vulnerability disappears when ordinary Freeze expires.
    
- Accumulated Freeze remains until its own effective Cold Slow requirement is no longer satisfied.
    
- No additional Critical Chance vulnerability is generated through accumulated Freeze.
    

## Universal Forced Thawing

### Core Mechanics

- Effects capable of forcibly removing accumulated Freeze can disrupt the existing Cold Slow distribution.
    
- [[Disruption]] is an established example.
    
- Forced thawing converts the contributing effective Cold Slow distribution to a combined 95% Slow.
    
- Only Cold Slow contributions responsible for accumulated Freeze are proportionally reduced.
    
- Non-Cold Slow contributions remain unaffected.
    
- The proportional reduction is calculated using the combined effective Cold Slow after applicable resistances.
    
- Existing contributing Slow durations remain unchanged.
    
- Reduced individual Slow values remain in effect after the interruption ends.
    
- Freeze does not automatically return merely because the interrupting effect expires.
    

### Proportional Reduction Formula

`Forced Thawing Multiplier = 95% / Combined Effective Cold Slow Before Interruption`

`Reduced Individual Cold Slow = Previous Effective Cold Slow × Forced Thawing Multiplier`

- Applies when the enemy is affected by accumulated Freeze.
    
- All relevant Cold Slow contributions are reduced proportionally.
    
- Their relative contribution distribution remains unchanged.
    
- Their combined effective Cold Slow becomes 95% immediately after the interruption.
    
- The reduction persists on the affected individual Slow contributions.
    

### Example

|Cold Slow Source|Before Interruption|After Interruption|
|---|---|---|
|Cold Slow A|60%|47.5%|
|Cold Slow B|40%|31.67%|
|Cold Slow C|20%|15.83%|
|Total|120%|95%|

Before interruption:

- The enemy is frozen through 120% accumulated effective Cold Slow.
    

After interruption:

- The enemy is no longer frozen.
    
- The enemy instead experiences 95% accumulated Cold Slow.
    
- All three contributing Slow effects retain their independent remaining durations.
    
- Each contribution retains its proportionally reduced strength.
    

### Contribution Expiration After Forced Thawing

Using the previous example:

- Cold Slow B expires.
    
- Cold Slow A retains its reduced 47.5% value.
    
- Cold Slow C retains its reduced 15.83% value.
    

`Remaining Effective Cold Slow = 47.5% + 15.83% = 63.33%`

- Remaining contributions do not recover their previous strengths merely because another contribution expires.
    
- The combined remaining Slow is not redistributed upward to 95%.
    
- Individual reductions persist until the corresponding effect expires or receives an eligible new application.
    

### Renewed Slow Applications

- New successful Cold Slow applications can contribute toward accumulated Freeze again.
    
- A newly applied independent Cold Slow effect contributes its ordinarily calculated strength.
    
- Refreshing or strengthening an existing Cold Slow effect restores that particular effect's ordinarily calculated strength.
    
- Other previously reduced Cold Slow effects remain weakened.
    
- If the resulting combined effective Cold Slow reaches 100%, accumulated Freeze can occur again.
    
- The end of the original interruption does not independently restore reduced contributions.
    

### Frost Penetration Interaction

- Frost Penetration's combination-specific Slow can be proportionally reduced through forced thawing.
    
- Forced thawing does not remove accumulated stored Ice DMG.
    
- Forced thawing does not directly reduce the execution threshold.
    
- Forced thawing does not remove preserved Breach modifiers.
    
- Forced thawing does not independently shorten Frost Penetration's duration.
    
- A subsequent eligible Ice application can restore the ordinarily calculated Frost Penetration Slow contribution.
    
- The same application can also increase internal freezing progression and extend the duration where applicable.
    
- Other weakened Cold Slow sources remain unaffected by the restoration of Frost Penetration's own Slow.
    

### Dynamic Resistance After Forced Thawing

- Slow Resistance continues dynamically affecting active Slow effects.
    
- Ice DMG Resistance continues dynamically affecting applicable Cold Slow effects.
    
- Proportional weakening persists rather than being automatically removed by resistance recalculation.
    
- Detailed implementation of the persistent proportional reduction modifier remains subject to universal Slow calculation rules.
    

## Ice Applications During Frost Penetration

### Ordinary Ice Accumulation

- Ordinary Ice accumulation is prevented within the responsible group's ordinary Ice pool throughout the active phase.
    
- Successful Ice applications instead contribute directly to Frost Penetration.
    
- Contribute individually calculated stored Ice DMG.
    
- Increase underlying internal freezing progression.
    
- Increase effective execution thresholds where applicable.
    
- Increase combination-specific Slow where applicable.
    
- Can extend the active duration.
    
- Can restore Frost Penetration's Slow contribution following forced thawing.
    
- Cannot independently complete an additional ordinary Ice set within the restricted pool.
    
- Cannot independently generate another ordinary Freeze through ordinary six-stack progression within the restricted pool.
    

### Group Contributions

- Eligible allies belonging to the responsible group can contribute through successful Ice applications.
    
- Contribution is not limited to the player who initiated Frost Penetration.
    
- Each successful application uses its own stored Ice DMG calculation.
    
- All eligible same-group applications contribute to the shared internal freezing progression.
    
- All eligible same-group applications share the same diminishing duration extension progression.
    
- Independent groups maintain their own ordinary Ice and Puncture pools.
    
- Independent groups can activate their own Frost Penetration.
    

### Progression During Freeze

- Successful Ice applications remain functional during ordinary Freeze.
    
- Successful Ice applications remain functional during accumulated Freeze.
    
- Internal freezing progression continues normally.
    
- Applicable duration extensions remain functional.
    
- Freeze does not independently prevent further Frost Penetration progression.
    

### Progression at Effective Caps

- Successful Ice applications continue contributing stored Ice DMG after reaching the effective execution threshold cap.
    
- Successful Ice applications continue contributing stored Ice DMG after reaching the effective Slow cap.
    
- Additional contributions remain valuable against resistance changes and scaling reductions.
    
- Duration extensions remain possible if their diminishing progression has not reached zero.
    
- Reaching an effective cap does not independently prevent further successful applications.
    

## Duration & Maintenance

### Active Duration

- Initial active duration: 5 seconds.
    
- Active duration is independent of ordinary Freeze duration.
    
- Preserved Breach modifiers remain effective throughout the active duration.
    
- Internal freezing progression remains functional throughout the active duration.
    
- Combination-specific Slow remains associated with the active duration.
    
- Eligible execution remains functional throughout the active duration.
    
- Cold execution through Stability Barriers remains available throughout the active duration.
    

### Diminishing Duration Extensions

- Each eligible successful Ice application adds time to the remaining active duration.
    
- Extensions do not reset the remaining duration to five seconds.
    
- Each successive extension grants progressively less additional time.
    
- Diminishing progression depends on the number of eligible successful Ice applications.
    
- Does not depend on the stored Ice DMG of those applications.
    
- Shared between all eligible players contributing to the same Frost Penetration.
    
- Multiple successful Ice applications within one attack can consume multiple extension steps.
    
- Exact duration extension values and diminishing progression remain subject to future balancing.
    
- Eventually, the additional duration reaches zero.
    

`New Remaining Duration = Previous Remaining Duration + Current Duration Extension`

### Extension Progression

- The diminishing extension progression advances with each qualifying extension application.
    
- Ordinary Ice applications do not establish an independent duration extension progression.
    
- Different contributors do not possess separate extension sequences.
    
- High-DMG applications do not inherently extend the duration more than low-DMG applications.
    
- Successful Ice applications remain useful for threshold progression even when they no longer add duration.
    
- Duration extension progression resets only upon a completely new Frost Penetration activation.
    

### Resistance and Duration Extensions

- Partial Ice DMG Resistance does not proportionally reduce duration extensions.
    
- Eligible successful applications grant their ordinary current extension value.
    
- Complete Ice DMG Resistance prevents duration extensions.
    
- Applications against 100% effective Ice DMG Resistance do not consume extension progression steps.
    
- Such applications can still contribute stored Ice DMG if otherwise successful.
    
- General Slow Resistance does not independently reduce duration extensions.
    
- Execution immunity does not independently prevent duration extensions.
    
- Freeze immunity does not independently prevent duration extensions.
    

### Extension Exhaustion

- Once duration extensions reach zero, further Ice applications cannot add additional time.
    
- Internal freezing progression remains functional.
    
- Execution threshold progression remains functional.
    
- Combination-specific Slow progression remains functional.
    
- Eligible Ice applications can still restore a previously weakened Frost Penetration Slow contribution.
    
- Frost Penetration eventually enters its lingering phase when the remaining active duration expires.
    
- Extension exhaustion cannot independently reset during an existing Frost Penetration.
    

### Design Intent

- Rewards sustained Ice application.
    
- Rewards teamwork between multiple eligible Ice users.
    
- Provides additional time to build execution potential.
    
- Prevents indefinite maintenance through a permanently positive duration extension.
    
- Encourages players to maximize progression before the active phase eventually expires.
    
- Preserves a final opportunity to execute the enemy through the lingering threshold.
    

## Lingering Phase

### Core Mechanics

- Begins when the active Frost Penetration duration naturally expires.
    
- Fixed duration: 5 seconds.
    
- Represents the world gradually stabilizing the affected entity.
    
- Preserves the accumulated execution threshold.
    
- Preserves accumulated stored Ice DMG exclusively for execution threshold calculations.
    
- Does not preserve the active combination's other modifiers.
    
- Does not permit further internal freezing progression.
    
- Cannot be refreshed.
    
- Cannot be extended.
    
- Cannot be converted back into the active phase.
    

### Removed Active Properties

Upon entering the lingering phase:

- Removes preserved physical DMG vulnerability.
    
- Removes preserved magical DMG vulnerability.
    
- Removes preserved Breach Stability Barrier DMG bonus.
    
- Removes Frost Penetration's combination-specific Slow.
    
- Removes remaining ordinary Freeze associated with the combination.
    
- Removes its associated Critical Chance vulnerability.
    
- Disables duration extensions.
    
- Disables additional stored Ice DMG accumulation.
    
- Removes the ability to execute through active Stability Barriers.
    
- Removes active-phase Cold execution privileges.
    

### Preserved Properties

- Accumulated raw internal freezing progression.
    
- Effective execution threshold calculations.
    
- Dynamic Ice DMG Resistance interaction.
    
- Applicable enemy-specific progression scaling.
    
- Applicable execution threshold cap.
    
- Group ownership.
    
- Contributor attribution.
    
- Ordinary eligible execution against unprotected enemies.
    
- World Stabilization restrictions on ordinary Puncture and Ice accumulation.
    

### Resistance During Lingering

- The execution threshold continues dynamically responding to Ice DMG Resistance.
    
- Increasing resistance can lower the effective threshold.
    
- Decreasing resistance can increase the effective threshold.
    
- Complete resistance can temporarily reduce the effective threshold to zero.
    
- Previously stored progression remains remembered until the lingering phase expires or is cleansed.
    
- Resistance changes do not independently execute the enemy.
    
- Resistance changes cannot restore expired Breach modifiers or Slow.
    

### Lingering Applications

- Ice applications cannot increase the stored execution threshold.
    
- Puncture applications cannot increase the stored execution threshold.
    
- Ordinary Puncture accumulation remains prevented within the responsible group's restricted pool.
    
- Ordinary Ice accumulation remains prevented within the responsible group's restricted pool.
    
- Cold DMG can still trigger execution against an unprotected enemy if otherwise eligible.
    
- Non-Cold direct DMG can still trigger execution against an unprotected enemy if otherwise eligible.
    
- Non-Ice DoT cannot trigger execution.
    
- Successful applications cannot refresh the lingering duration.
    

### Reactivation

- Frost Penetration cannot inherit a previous lingering execution threshold.
    
- A completely new Frost Penetration begins with its own contributing completed Ice set.
    
- Previous accumulated stored Ice DMG is not transferred.
    
- Previous duration extension progression is not transferred.
    
- Previous execution threshold progression is not transferred.
    
- Under the current World Stabilization restrictions, the responsible group must wait for the lingering phase to expire or be cleansed before accumulating ordinary Puncture and Ice toward another activation.
    
- These restrictions remain provisional pending the universal physical combination review.
    

## World Stabilization

### Active Phase

- Frost Penetration interferes with the world's ability to stabilize the affected entity.
    
- Preserves the original Breach vulnerabilities.
    
- Preserves the original Breach Barrier DMG bonus.
    
- Prevents ordinary Puncture accumulation within the responsible group's restricted pool.
    
- Prevents ordinary Ice accumulation within the responsible group's restricted pool.
    
- Successful Ice applications are redirected into combination-specific progression.
    
- Successful Puncture applications do not independently increase Frost Penetration.
    
- Internal freezing progression remains preserved throughout the active duration.
    
- The world cannot fully restore the associated internal damage while Frost Penetration remains active.
    

### Lingering Phase

- The world begins stabilizing the affected entity.
    
- The active combination's Breach modifiers and Slow disappear.
    
- Associated ordinary Freeze and Critical Chance vulnerability disappear.
    
- Accumulated internal damage remains temporarily represented by the execution threshold.
    
- The entity has not yet been fully stabilized.
    
- Ordinary Puncture and Ice accumulation remain prevented within the responsible group's restricted pool.
    
- The lingering duration cannot be refreshed or extended.
    
- The world successfully completes stabilization when the lingering threshold expires.
    

### Full Stabilization

- Occurs when the lingering phase expires naturally.
    
- Removes the remaining execution threshold.
    
- Removes stored internal freezing progression.
    
- Removes the associated World Stabilization restrictions.
    
- Ordinary Puncture accumulation becomes possible immediately.
    
- Ordinary Ice accumulation becomes possible immediately.
    
- No additional restriction period follows full stabilization.
    
- No previous progression is carried into a new Frost Penetration.
    

### Independent Groups

- World Stabilization restrictions associated with one group's Frost Penetration do not prevent another independent group from accumulating its own Puncture and Ice stacks.
    
- Independent groups maintain separate combination progression.
    
- Independent groups can activate their own Frost Penetration on the same enemy.
    
- Enemy-side Slow effects can accumulate across groups according to universal Slow rules.
    
- Additional universal World Stabilization interactions remain subject to final review.
    

## Expiration

### Active Phase Expiration

Upon natural active expiration:

- Ends the active Frost Penetration phase.
    
- Removes all preserved Breach modifiers.
    
- Removes the preserved Barrier DMG bonus.
    
- Removes Frost Penetration-specific Slow.
    
- Ends associated ordinary Freeze if it remains active.
    
- Removes associated Critical Chance vulnerability.
    
- Prevents further internal freezing progression.
    
- Prevents further duration extensions.
    
- Removes Cold execution through Stability Barriers.
    
- Preserves the accumulated execution threshold.
    
- Preserves stored Ice DMG exclusively for lingering threshold calculations.
    
- Begins the fixed five-second lingering phase.
    
- Maintains the associated Puncture and Ice accumulation restrictions.
    

### Lingering Phase Expiration

Upon natural lingering expiration:

- Removes the remaining execution threshold.
    
- Removes the accumulated stored Ice DMG.
    
- Removes the associated execution threshold marker.
    
- Removes potential threshold visualization.
    
- Removes the associated World Stabilization restrictions.
    
- Allows ordinary Puncture accumulation immediately.
    
- Allows ordinary Ice accumulation immediately.
    
- Does not independently execute the enemy.
    
- Does not deal expiration DMG.
    
- Does not restore any previously removed Breach modifiers.
    
- Does not restore previously removed Slow.
    
- Does not restore previously removed Freeze.
    
- Does not independently remove unrelated status effects or independent-group effects.
    

## Cleansing

### General Cleansing Principle

- Frost Penetration follows the general cleansing rules established in [[Status]].
    
- The active combination is treated as an independent combined status effect.
    
- The lingering execution threshold is treated as a single-instance debuff.
    
- Stored internal freezing contributions are not treated as individually cleansable stacks.
    
- Successful cleansing represents successful stabilization of the affected entity.
    

### Active Phase Cleansing

When active Frost Penetration is successfully cleansed:

- Removes the complete Frost Penetration combination.
    
- Removes the accumulated execution threshold.
    
- Removes all accumulated stored Ice DMG.
    
- Removes preserved physical DMG vulnerability.
    
- Removes preserved magical DMG vulnerability.
    
- Removes preserved Breach Barrier DMG bonus.
    
- Removes combination-specific Slow.
    
- Removes associated ordinary Freeze.
    
- Removes associated Critical Chance vulnerability.
    
- Removes the associated duration extension progression.
    
- Removes the associated World Stabilization restrictions.
    
- Immediately allows ordinary Puncture accumulation.
    
- Immediately allows ordinary Ice accumulation.
    
- Does not begin the lingering phase.
    
- Does not leave a lingering execution threshold.
    
- Does not independently trigger execution.
    
- Does not deal additional DMG.
    

### Lingering Phase Cleansing

When the lingering execution threshold is successfully cleansed:

- Removes the entire lingering debuff.
    
- Removes the complete accumulated execution threshold.
    
- Removes all remaining stored internal freezing progression.
    
- Does not remove only one individual contribution.
    
- Removes the associated World Stabilization restrictions.
    
- Immediately allows ordinary Puncture accumulation.
    
- Immediately allows ordinary Ice accumulation.
    
- Does not leave a partial execution threshold.
    
- Does not independently trigger execution.
    

### Unrelated Status Effects

- Cleansing Frost Penetration does not independently remove unrelated Slow effects.
    
- Unrelated independent crowd-control effects follow their own cleansing rules.
    
- Independent-group Frost Penetration effects retain their separate ownership.
    
- Exact cleansing priority and multi-group cleansing interactions remain subject to universal cleansing rules.
    

## Multiplayer

### Shared Combination Progression

- Frost Penetration follows group-exclusive status combination rules.
    
- Each responsible group maintains its own combination progression.
    
- Eligible allies can contribute successful Ice applications.
    
- Stored Ice DMG accumulates within the group's shared Frost Penetration.
    
- Diminishing duration extension progression is shared by eligible contributors.
    
- Execution threshold progression is shared by eligible contributors.
    
- Frost Penetration's duration is shared by eligible contributors.
    
- Contribution is not restricted to the player responsible for initial activation.
    

### Execution Eligibility

- Only players belonging to the responsible group can trigger execution through that group's Frost Penetration.
    
- A player belonging to another independent group cannot trigger that group's execution threshold.
    
- A non-owning group can continue damaging the enemy normally.
    
- An independent group may establish and trigger its own Frost Penetration.
    
- Enemy HP is shared normally regardless of group ownership.
    
- DMG from another group can reduce enemy HP below an existing execution threshold.
    
- The responsible group must still provide an eligible execution trigger.
    

### Independent Execution Thresholds

- Each independent group maintains its own stored Ice DMG.
    
- Each independent group maintains its own effective execution threshold.
    
- Each independent group maintains its own duration.
    
- Each independent group maintains its own duration extension progression.
    
- Execution thresholds from independent groups do not accumulate.
    
- Execution thresholds from independent groups do not merge.
    
- One group cannot directly extend another group's Frost Penetration.
    
- One group cannot directly increase another group's stored internal freezing progression.
    

### Independent-Group Slow

- Frost Penetration Slow from independent groups can accumulate on the same enemy.
    
- Each group's Slow retains its independent source, magnitude and duration.
    
- Accumulation follows universal Cold Slow mechanics.
    
- Combined Cold Slow can cause accumulated Freeze.
    
- Execution threshold ownership remains independent of shared enemy-side Slow.
    
- Accumulated Freeze does not merge independent combination pools.
    
- Accumulated Freeze does not grant one group access to another group's progression.
    

### Example — Independent Groups

Group A:

- Effective execution threshold: 40%.
    
- Effective Cold Slow: 40%.
    

Group B:

- Effective execution threshold: 30%.
    
- Effective Cold Slow: 30%.
    

Result:

- Group A maintains its own 40% execution threshold.
    
- Group B maintains its own 30% execution threshold.
    
- Combined Cold Slow on the entity: 70%.
    
- Execution thresholds do not combine into a 70% threshold.
    
- Group B cannot trigger Group A's 40% threshold.
    
- Additional Cold Slow from another applicable source can contribute toward accumulated Freeze.
    

### Execution Attribution

- The eligible player whose DMG successfully triggers execution receives the execution's kill attribution.
    
- Original Puncture contributors remain identifiable.
    
- Original completed Ice-set contributors remain identifiable.
    
- Subsequent internal freezing contributors remain identifiable.
    
- Duration extension contributors remain identifiable where relevant.
    
- Frost Penetration contributors receive appropriate participation credit.
    
- Execution does not erase ordinary DMG attribution accumulated before enemy death.
    
- Exact participation weighting and reward distribution remain subject to universal reward rules.
    

## Visual Representation

### Active Frost Penetration

- Should visually communicate that Ice has penetrated the enemy's internal structures.
    
- Internal crystallization progressively becomes more severe as stored progression increases.
    
- Should remain distinguishable from ordinary external Freeze.
    
- Should remain distinguishable from accumulated Cold Slow generated by unrelated effects.
    
- Visual progression can communicate increasing internal freezing even while Stability Barriers suppress Slow.
    
- Visual progression should not imply that execution is currently possible if the enemy's effective threshold is insufficient.
    

### Effective Execution Threshold Marker

- The enemy's HP bar displays its effective execution threshold to eligible players.
    
- The marker dynamically responds to accumulated internal freezing progression.
    
- The marker dynamically responds to Ice DMG Resistance.
    
- The marker respects the enemy's execution threshold cap.
    
- The marker responds to applicable enemy-specific progression reductions.
    
- The marker references the enemy's current maximum HP.
    
- The marker remains functional throughout the lingering phase.
    
- Execution-immune enemies do not display an achievable execution threshold marker.
    
- Independent-group threshold visibility follows group ownership.
    

### Potential Execution Threshold Marker

- A secondary translucent marker displays the potential execution threshold before Ice DMG Resistance.
    
- Respects the applicable enemy-specific execution cap.
    
- Respects applicable enemy-specific progression scaling.
    
- Communicates accumulated potential that is currently being suppressed by Ice DMG Resistance.
    
- Can remain visible when complete Ice DMG Resistance reduces the effective execution threshold to zero.
    
- Dynamically responds to additional stored Ice DMG.
    
- Helps communicate the value of Ice DMG Resistance reduction.
    
- Does not imply that the displayed potential threshold is currently achievable.
    

### Example

- Raw internal freezing progression: 40%.
    
- Enemy-specific progression multiplier: 1.
    
- Ice DMG Resistance: 50%.
    
- Ordinary enemy execution cap: 50%.
    

Displayed markers:

- Effective execution threshold: 20%.
    
- Potential execution threshold: 40%.
    

If Ice DMG Resistance decreases to 25%:

- Effective execution threshold increases to 30%.
    
- Potential execution threshold remains 40%.
    

### Barrier Protection Indicator

- The execution threshold marker remains visible during the lingering phase even if the enemy possesses an active Stability Barrier.
    
- The marker indicates that execution is currently unavailable through the Barrier.
    
- During the active phase, the interface should distinguish between ordinary execution eligibility and Cold execution eligibility through Barriers.
    
- Exact marker colors, opacity, animations and visual indicators remain subject to future UI design.
    

### Lingering Visuals

- Active internal freezing visuals diminish when the active phase expires.
    
- The enemy no longer displays Frost Penetration-specific Slow as an active property.
    
- The remaining internal damage remains represented by its execution threshold.
    
- The lingering phase should communicate ongoing World Stabilization.
    
- Both threshold markers disappear when the lingering effect expires or is cleansed.
    

## Example Scenario

### Initial Conditions

Enemy A:

- Classification: Ordinary enemy.
    
- Maximum HP: 100,000.
    
- Remaining HP: 65%.
    
- Ice DMG Resistance: 20%.
    
- Slow Resistance: 0%.
    
- Active Stability Barrier.
    
- Active Breach.
    

The contributing completed Ice set contains:

- Accumulated stored Ice DMG: 40,000.
    

### Activation

`Raw Internal Freezing Progression = 40,000 × 0.0005 = 20%`

`Adjusted Progression = 20% × 0.8 = 16%`

Result:

- Initial effective execution threshold: 16%.
    
- Initial Frost Penetration Slow potential: 16%.
    
- Effective applied Frost Penetration Slow: 0% due to Barrier protection.
    
- Active duration: 5 seconds.
    
- Preserved Breach modifiers remain active.
    
- Ordinary Puncture and Ice accumulation become restricted.
    

### Subsequent Ice Applications

Eligible players successfully apply further Ice.

|Event|Additional Stored Ice DMG|Total Stored Ice DMG|Raw Progression|Effective Execution Threshold|
|---|---|---|---|---|
|Activation|40,000|40,000|20%|16%|
|Application 1|10,000|50,000|25%|20%|
|Application 2|20,000|70,000|35%|28%|
|Application 3|30,000|100,000|50%|40%|
|Application 4|20,000|120,000|60%|48%|
|Application 5|10,000|130,000|65%|50%|

- Each eligible application contributes stored Ice DMG.
    
- Each eligible application grants its current diminishing duration extension.
    
- Stored progression continues beyond the effective threshold cap.
    
- The execution threshold cannot exceed 50%.
    
- The Stability Barrier continues suppressing Frost Penetration's Slow.
    

### Barrier Destruction

The Stability Barrier is subsequently destroyed.

- Stored internal freezing progression remains unchanged.
    
- Effective execution threshold remains 50%.
    
- Frost Penetration's accumulated Slow becomes effective according to applicable resistance and Slow caps.
    
- The enemy continues experiencing preserved Breach modifiers.
    
- Other eligible Cold Slow sources can combine with Frost Penetration's Slow.
    

### Dynamic Resistance Change

Enemy A gains additional Ice DMG Resistance.

- Previous Ice DMG Resistance: 20%.
    
- New Ice DMG Resistance: 60%.
    
- Raw internal freezing progression: 65%.
    

`Adjusted Progression = 65% × 0.4 = 26%`

Result:

- Effective execution threshold decreases to 26%.
    
- Frost Penetration's Slow potential decreases accordingly.
    
- Stored Ice DMG remains 130,000.
    
- No stored progression is lost.
    

### Further Progression

Eligible players continue applying Ice.

- Additional stored Ice DMG: 70,000.
    
- Total accumulated stored Ice DMG: 200,000.
    

`Raw Progression = 200,000 × 0.0005 = 100%`

`Adjusted Progression = 100% × 0.4 = 40%`

Result:

- Effective execution threshold: 40%.
    
- Frost Penetration Slow potential: 40%, before further applicable Slow modifiers.
    
- The additional progression compensates for increased Ice DMG Resistance.
    

### Active Phase Expiration

Eventually, diminishing duration extensions become exhausted.

Frost Penetration naturally expires.

- Effective execution threshold remains calculated from the stored 200,000 Ice DMG.
    
- Preserved Breach vulnerabilities disappear.
    
- Preserved Breach Barrier DMG bonus disappears.
    
- Combination-specific Slow disappears.
    
- Associated ordinary Freeze and Critical Chance vulnerability disappear if still present.
    
- The fixed five-second lingering phase begins.
    
- The ability to execute through an active Stability Barrier disappears.
    
- Further stored Ice DMG accumulation becomes impossible.
    

### Lingering Execution

Enemy A has:

- Remaining HP: 42%.
    
- Effective execution threshold: 40%.
    
- No active Stability Barrier.
    

An eligible direct attack deals 3% of maximum HP as ordinary DMG.

- Enemy remaining HP becomes 39%.
    
- The enemy survives ordinary DMG resolution.
    
- Remaining HP is below the effective execution threshold.
    
- All other execution requirements are satisfied.
    
- Enemy A is executed.
    
- Ordinary death-related effects resolve.
    

### Alternative — Successful Stabilization

If the responsible group fails to execute Enemy A before the lingering duration expires:

- The accumulated execution threshold disappears.
    
- All remaining stored internal freezing progression disappears.
    
- The world successfully stabilizes Enemy A.
    
- Ordinary Puncture and Ice accumulation become available again.
    
- Any future Frost Penetration must establish its progression independently.
    

## Balancing & Future Review

### Numerical Balancing

- Provisional internal freezing progression coefficient of `0.0005`.
    
- Initial progression from the six contributing Ice stacks.
    
- Additional stored Ice DMG contribution per successful application.
    
- Stored critical strike contribution.
    
- Potential future maximum HP-dependent progression scaling.
    
- Unlimited stored progression beyond effective caps.
    
- Effective execution threshold cap of 50% for ordinary enemies.
    
- Provisional elite execution threshold cap of 25%.
    
- Provisional boss execution threshold cap of 10%.
    
- Boss-specific progression scaling reductions.
    
- Individual enemy-specific progression exceptions.
    
- Execution immunity.
    
- Frost Penetration-specific Slow cap.
    
- Effective cap and resistance calculation ordering.
    
- Fractional percentage precision and rounding.
    
- Execution minimum DMG requirement.
    
- Exact classification of eligible Ice-related combination DMG.
    
- Classification of additional indirect non-DoT DMG sources.
    

### Duration Balancing

- Five-second initial active duration.
    
- Diminishing duration extension progression.
    
- Exact initial duration extension value.
    
- Exact diminishing extension formula.
    
- Number of applications before extensions reach zero.
    
- Shared duration extension progression between eligible players.
    
- Multiple Ice applications per attack.
    
- No duration extension against complete Ice DMG Resistance.
    
- Preservation of extension progression during complete resistance.
    
- Fixed five-second lingering duration.
    
- No lingering refresh or extension.
    

### Resistance & Crowd-Control Balancing

- Dynamic Ice DMG Resistance interactions.
    
- Independent universal Slow Resistance.
    
- Dynamic Slow Resistance interactions.
    
- Negative resistance interactions.
    
- Effective Cold Slow accumulation across sources and groups.
    
- Effective non-Cold Slow accumulation across sources and groups.
    
- Strongest applicable Slow category.
    
- Non-Cold Slow cap of 95%.
    
- Freeze-immune enemy Slow cap of 95%.
    
- Accumulated Cold Slow reaching 100% causing Freeze.
    
- Ordinary Freeze remaining independent of Slow Resistance.
    
- Accumulated Freeze without Critical Chance vulnerability.
    
- Boss Slow Resistance progression from Lv. 1 to Lv. 50.
    
- Boss Slow Resistance reaching 95% at Lv. 50.
    
- Bosses above Lv. 50 remaining susceptible to Freeze.
    
- Individual boss Freeze immunity exceptions.
    
- Persistent proportional Slow reduction through forced thawing.
    
- Restoration of individual Slow sources through new applications.
    
- Dynamic resistance interactions with previously weakened Slow contributions.
    

### Stability Barrier Balancing

- Preservation of ordinary Breach Barrier DMG.
    
- Cold execution through active Stability Barriers.
    
- Eligible Ice-related combination execution through active Stability Barriers.
    
- Minimum 1 resolved Cold DMG against Barriers.
    
- Non-Cold execution requiring excess HP DMG after Barrier destruction.
    
- Complete removal of Barrier execution privileges during lingering.
    
- Suppression of Frost Penetration Slow through Stability Barrier protection.
    
- Immediate Slow effectiveness after Barrier destruction.
    
- Suppression of Slow upon Barrier restoration.
    
- Interaction with [[x Short Circuit]].
    
- Final Stability Barrier DMG and protection calculations.
    

### Universal Systems

- Universal Puncture combination preservation rules.
    
- Universal physical status combination rules.
    
- Universal status combination activation priority.
    
- Group-exclusive combination progression.
    
- Enemy-side effects accumulating across independent groups.
    
- Universal World Stabilization rules.
    
- Ordinary Puncture and Ice restrictions throughout active and lingering phases.
    
- Universal cleansing rules.
    
- Targeted cleansing behavior.
    
- Universal DMG source classification.
    
- Universal execution resolution order.
    
- Simultaneous execution attempts.
    
- Independent-group execution attribution.
    
- Support contribution weighting.
    
- Reward distribution.
    
- Universal Slow mechanics.
    
- Universal forced-thawing mechanics.
    
- Universal resistance reduction mechanics.
    
- Final status documentation consolidation and compacting.
    

### Visual & UI Review

- Effective execution threshold marker.
    
- Translucent potential execution threshold marker.
    
- Group-specific threshold visibility.
    
- Execution-immune enemy visualization.
    
- Barrier-protected lingering threshold indication.
    
- Active Cold execution eligibility indication.
    
- Internal freezing visual progression.
    
- Lingering World Stabilization visuals.
    
- Combat readability against multiple simultaneous status combinations.
    

## Related

- [[Status]]
    
- [[Puncture]]
    
- [[Ice]]
    
- [[Frozen Wounds]]
    
- [[Shatter]]
    
- [[Shattering Voltage]]
    
- [[Venomous Stasis]]
    
- [[Cool Combustion]]
    
- [[Disruption]]
    
- [[Corrosion]]
    
- [[Toxic Combustion]]
    
- [[x Internal Combustion]]
    
- [[x Short Circuit]]
    
- [[x Toxic Infiltration]]
    
- [[Damage Calculation]]
    
- [[Stability Barrier System]]