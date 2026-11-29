
## Overview

- Thermal Fracture is the physical-elemental status combination of [[Impact]] and [[Fire]].
- Requires active Fracture (0–6) and six completed Fire stacks.
- Combines sustained Burn DMG with progressively compounding flat DEF reduction.
- Specializes in widespread DEF reduction rather than immediate burst DMG.
- Differentiates between Thermal Fracture on the primary target and Thermal Fracture Burn on surrounding enemies.
- Follows the group-exclusive status combination rules established in [[Status]].

## Activation

- Requires:
    - Active Fracture (0–6 stacks).
    - Six completed Fire stacks.
    - Eligibility under the universal status combination rules.
- Fracture must already be active when the sixth Fire stack is applied.
- Additional enhanced Fracture stacks are not required.
- Upon activation:
    - All six remembered Impact/Fracture stacks are consumed.
    - All six Fire stacks are consumed.
    - Accumulated Heat, including remembered propagated Heat, is consumed.
    - Existing Fracture DEF reduction values are stored.
    - Ordinary Combustion is replaced by Thermal Fracture.
    - Thermal Fracture is applied to the primary target.
    - Thermal Fracture Burn is applied to surrounding enemies.
    - World Stabilization begins on the primary target.
- Thermal Fracture does not deal immediate Combustion DMG.
- Thermal Fracture does not propagate remembered Heat.

## Thermal Fracture & Thermal Fracture Burn

- Thermal Fracture and Thermal Fracture Burn are differentiated effects.
- Thermal Fracture represents the directly activated combination on the primary target.
- Thermal Fracture Burn represents the propagated effect applied to surrounding enemies.
- Both deal sustained Burn DMG and progressively compound flat DEF reductions.
- Only Thermal Fracture preserves the original percentage-based Fracture DEF reductions.
- Only Thermal Fracture introduces World Stabilization.

|Property|Thermal Fracture|Thermal Fracture Burn|
|---|---|---|
|Target|Primary|Secondary|
|Effect strength|100%|80–50%|
|Burn DMG|Yes|Yes|
|Inherited flat DEF reduction|Yes|Yes|
|Compounding flat DEF reduction|Yes|Yes|
|Original percentage-based Fracture reduction|Yes|No|
|World Stabilization|Yes|No|
|New Impact applications|Prevented|Allowed|
|New Fire applications|Allowed|Allowed|
|Ordinary Combustion|Allowed|Allowed|
|Duration|5 seconds|5 seconds|

## Stored Properties

### Impact & Fracture

- Thermal Fracture references the six currently remembered Impact/Fracture stacks.
- Previously replaced stacks do not contribute.
- Fracture continues following ordinary FIFO replacement rules before combination activation.
- All existing flat DEF reductions are stored separately according to their corresponding DMG categories.
- All existing percentage-based Fracture DEF reductions are stored.
- Physical and magical DEF reduction values remain independent.
- Stored flat DEF reductions determine the initial strength of Thermal Fracture and its propagated Burn.
- Stored percentage-based DEF reductions only remain effective on the primary target.

### Fire & Heat

- Thermal Fracture references the accumulated Heat of all six contributing Fire stacks.
- Remembered propagated Heat from previous ordinary Combustions also contributes.
- Heat retains its original physical and magical DMG categories.
- Heat retains its original contributor information.
- Stored Heat follows the pre-mitigation calculation established in [[Fire]].
- Enemy DEF, Fire DMG Resistance and DMG vulnerability do not influence stored Heat.
- Accumulated Heat determines:
    - Initial Thermal Fracture Burn strength.
    - Corresponding flat DEF reduction amplification.
- Heat values used for amplification remain unchanged throughout the combination.
- Subsequent Fire applications do not increase the stored Heat of an existing Thermal Fracture.

## AoE & Falloff

### Area of Effect

- Thermal Fracture has an AoE radius equal to 1.5 times the ordinary Combustion radius.
- The primary target's position upon activation determines the center of the AoE.
- The primary target receives Thermal Fracture at 100% strength.
- Surrounding enemies receive Thermal Fracture Burn at 80–50% strength.
- The maximum secondary-target strength is 80%, even when standing directly at the center.
- The minimum secondary-target strength is 50% at the edge of the radius.

### Provisional Linear Falloff

|Distance from center|Effect strength|
|---|--:|
|Primary target|100%|
|Secondary target at center|80%|
|25% of radius|72.5%|
|50% of radius|65%|
|75% of radius|57.5%|
|Edge of radius|50%|

### Applicable Effects

- The distance-based falloff applies to:
    - Initial Burn strength.
    - Inherited flat physical DEF reduction.
    - Inherited flat magical DEF reduction.
    - Flat DEF reduction compounding factor.
- The falloff does not affect the duration.
- Percentage-based Fracture DEF reductions are not propagated.
- Outgoing effect strength is calculated before individual target mitigation.
- The primary target's DEF and resistances do not influence outgoing Thermal Fracture Burn strength.

### Falloff Snapshot

- Distance-based falloff is determined when Thermal Fracture activates.
- Each affected enemy retains its initial falloff value throughout the effect.
- Subsequent movement does not increase or decrease effect strength.
- Enemies entering the original AoE after activation do not receive Thermal Fracture Burn.
- Enemies leaving the original AoE retain their existing Thermal Fracture Burn.

## DEF Reduction

### Primary Target

- All original flat Impact/Fracture DEF reductions remain effective through Thermal Fracture.
- All original percentage-based Fracture DEF reductions remain effective.
- Original Fracture reductions are protected from ordinary decay throughout Thermal Fracture.
- The original Fracture no longer exists as an independently active status.
- Only the flat DEF reductions progressively compound.
- Percentage-based DEF reductions remain unchanged throughout the duration.

### Secondary Targets

- Surrounding enemies inherit the primary target's original flat DEF reductions, adjusted by AoE falloff.
- Inherited flat DEF reductions apply immediately upon receiving Thermal Fracture Burn.
- Surrounding enemies do not inherit percentage-based Fracture DEF reductions.
- Thermal Fracture Burn does not apply ordinary Impact or Fracture stacks.
- Inherited reductions exist independently of ordinary Impact and Fracture.
- Existing and subsequently applied ordinary Impact/Fracture reductions remain effective additionally.
- Ordinary Impact and Fracture continue following their normal stacking, replacement and decay mechanics.

### Initial Flat DEF Reduction

**Initial Flat DEF Reduction = Stored Corresponding Flat DEF Reduction × AoE Effect Strength**

- The primary target receives the original stored flat DEF reduction without falloff.
- Surrounding enemies receive the corresponding reduced value.
- Physical and magical flat DEF reductions are calculated independently.
- Initial reductions are effective before the first Burn tick occurs.

### Example Initial DEF Reduction

Assuming the primary target has:

- 100 flat physical DEF reduction.
- 40 flat magical DEF reduction.
- 17.5% physical DEF reduction.
- 12.5% magical DEF reduction.

|Target|Flat PH DEF reduction|Flat MA DEF reduction|PH DEF reduction %|MA DEF reduction %|
|---|--:|--:|--:|--:|
|Primary|100|40|17.5%|12.5%|
|Secondary at 80%|80|32|0%|0%|
|Secondary at 65%|65|26|0%|0%|
|Secondary at 50%|50|20|0%|0%|

- Any ordinary Impact or Fracture already present on secondary targets applies additionally.

## Compounding Flat DEF Reduction

### Core Mechanics

- Every Thermal Fracture Burn tick amplifies the currently accumulated flat DEF reduction.
- Amplification begins with the first Burn tick.
- Amplification is compounding rather than additive.
- Each subsequent tick references the currently accumulated Thermal Fracture-specific flat DEF reduction.
- Ordinary Impact/Fracture reductions on secondary targets are not included in the compounding calculation.
- Physical Heat amplifies physical flat DEF reduction.
- Magical Heat amplifies magical flat DEF reduction.
- Both categories compound independently.
- Without corresponding stored Heat, the flat DEF reduction remains unchanged.
- Without a corresponding inherited flat DEF reduction, Heat cannot generate a new reduction.
- Percentage-based DEF reductions are never amplified by Thermal Fracture.

### Scaling Factor

- Base compounding scaling factor: 0.00005.
- The scaling factor is affected by the same AoE falloff as Burn strength.
- The scaling factor is provisional and subject to numerical balancing.

**Adjusted Scaling Factor = 0.00005 × AoE Effect Strength**

|Target position|Effect strength|Adjusted scaling factor|
|---|--:|--:|
|Primary target|100%|0.00005|
|Secondary at center|80%|0.00004|
|25% of radius|72.5%|0.00003625|
|50% of radius|65%|0.0000325|
|75% of radius|57.5%|0.00002875|
|Edge of radius|50%|0.000025|

### Compounding Formula

**New Flat DEF Reduction = Current Flat DEF Reduction × (1 + Corresponding Stored Heat × Adjusted Scaling Factor)**

- Corresponding stored Heat references the original accumulated Heat before AoE falloff.
- The adjusted scaling factor already accounts for distance-based falloff.
- Stored Heat must not receive another falloff multiplier when calculating amplification.
- Initial flat DEF reduction and the compounding scaling factor both receive their respective AoE falloff.
- The formula is evaluated independently for physical and magical DEF reduction.
- Actual Burn DMG dealt does not influence the amplification.
- The independent Thermal Fracture activation critical strike does not amplify the Heat used for DEF reduction calculations.
- Critical DMG already contained within stored Heat remains part of that Heat.

### Example Compounding

Assuming:

- 100 initial flat physical DEF reduction.
- 2,000 stored physical Heat.
- No magical Heat.
- No additional ordinary DEF reductions.

|Burn tick|Primary target|Secondary at 80%|Secondary at 50%|
|--:|--:|--:|--:|
|0|100|80|50|
|1|110|86.4|52.5|
|2|121|93.31|55.13|
|3|133.1|100.78|57.88|
|4|146.41|108.84|60.78|
|5|161.05|117.55|63.81|

- Primary target compounds by 10% per tick.
- Secondary target at 80% compounds by 8% per tick.
- Secondary target at 50% compounds by 5% per tick.
- The number of ticks is illustrative and does not establish the final Burn tick interval.

### DEF Calculation Order

1. Reference the enemy's original corresponding DEF.
2. Apply all applicable percentage-based DEF reductions.
3. Apply all applicable flat DEF reductions, including Thermal Fracture.
4. Calculate incoming DMG using the resulting effective DEF.

- Ordinary negative DEF rules remain applicable.
- Thermal Fracture can reduce DEF below zero.
- No dedicated Thermal Fracture DEF reduction cap has been established.
- Compounding strength and potential DEF reduction limitations will be evaluated during numerical balancing.

## Thermal Fracture Burn DMG

### Initial Burn Strength

- Thermal Fracture uses the ordinary Combustion Burn strength calculation established in [[Fire]].
- All accumulated ordinary and propagated Heat contributes.
- Thermal Fracture replaces the ordinary sixth-stack Combustion payoff.
- No immediate explosion DMG occurs.
- Burn strength is calculated before individual target mitigation.
- Surrounding enemies receive Burn strength adjusted by their respective AoE falloff.
- Initial stored Burn strength remains unchanged throughout the duration.

### DMG Categories

- Thermal Fracture preserves the physical and magical distribution of accumulated Heat.
- Physical Heat produces physical Burn DMG.
- Magical Heat produces magical Burn DMG.
- Both DMG components can coexist within the same Thermal Fracture Burn.
- Each component independently references its corresponding DEF and DMG vulnerability.
- Fire DMG Resistance remains applicable.
- No additional DMG category roll occurs.

### Critical Strikes

- Individual Heat applications retain their ordinary independent critical strike results.
- Thermal Fracture performs an additional independent critical strike upon activation, following ordinary Combustion principles.
- The activation critical strike affects the resulting Burn strength.
- The activation critical strike does not affect the flat DEF reduction amplification.
- Previously stored critical Heat remains part of accumulated Heat.
- Individual Thermal Fracture Burn ticks cannot independently critically strike.

### Dynamic DMG Calculation

- Thermal Fracture Burn dynamically references:
    - Corresponding physical or magical DEF.
    - Fire DMG Resistance.
    - Corresponding DMG vulnerability.
    - Other applicable target-side modifiers.
- Progressively increasing flat DEF reduction can increase subsequent Burn DMG.
- Increased actual Burn DMG does not increase the compounding multiplier.
- This prevents actual Burn DMG from directly generating an additional amplification feedback loop.

### Ordinary Burn Coexistence

- Thermal Fracture Burn exists independently of ordinary Burn.
- Ordinary Burn and Thermal Fracture Burn can coexist on the same enemy.
- Both maintain independent durations and tick timers.
- The ordinary strongest Burn rule does not compare ordinary Burn against Thermal Fracture Burn.
- Subsequent ordinary Fire applications can refresh ordinary Burn normally.
- Ordinary Fire applications cannot refresh, replace or strengthen an existing Thermal Fracture effect.
- Subsequent ordinary Combustion can generate ordinary Burn while Thermal Fracture remains active.

### Stability Barriers

- Thermal Fracture Burn has no individually established Stability Barrier penetration or bonus barrier DMG.
- Ordinary applicable Stability Barrier rules remain in effect.
- Future interactions will be reviewed alongside the Stability Barrier system.

## Burn Tick Mechanics

### Tick Interval

- Thermal Fracture inherits the ordinary Burn tick interval.
- The exact interval remains undecided.
- Thermal Fracture maintains a timer independent of ordinary Burn.
- Physical and magical Thermal Fracture Burn components share the same tick timer.
- The first tick occurs after the first tick interval has passed.

### Tick Resolution

1. Calculate the new compounded flat physical DEF reduction.
2. Calculate the new compounded flat magical DEF reduction.
3. Apply the updated reductions.
4. Calculate the corresponding physical and magical Burn DMG using the resulting effective DEF.
5. Apply applicable resistances and vulnerabilities.
6. Resolve actual Burn DMG.

- Both DEF reduction components are updated before Burn DMG resolves.
- Every tick benefits from its own newly compounded DEF reduction.
- A tick does not need to deal actual DMG to compound DEF reduction.
- Fire DMG Resistance does not prevent the scheduled compounding effect.

### Final Tick

- If a Burn tick and expiration occur simultaneously, the tick resolves first.
- The final tick compounds the flat DEF reductions normally.
- The final Burn DMG calculation benefits from the newly compounded reductions.
- All Thermal Fracture-related effects subsequently expire.
- No lingering DEF reduction remains.

## Duration & Expiration

### Duration

- Thermal Fracture and Thermal Fracture Burn have an independent fixed duration.
- Current duration: 5 seconds (provisional).
- All affected enemies receive the same duration regardless of distance-based falloff.
- Subsequent Fire applications cannot extend the duration.
- Subsequent Impact applications cannot extend the duration.
- Ordinary Combustion cannot extend the duration.
- Propagated Thermal Fracture Burn cannot refresh an existing Thermal Fracture effect.

### Primary Target Expiration

- Upon expiration:
    - Thermal Fracture Burn DMG ends.
    - All inherited and compounded flat DEF reductions disappear.
    - All preserved percentage-based Fracture DEF reductions disappear.
    - Stored Impact/Fracture values are discarded.
    - Stored Heat associated with Thermal Fracture is discarded.
    - World Stabilization ends.
    - Ordinary Impact accumulation becomes available again.
- The original consumed Fracture does not return.
- No lingering DEF reduction remains.

### Secondary Target Expiration

- Upon expiration:
    - Thermal Fracture Burn DMG ends.
    - All inherited and compounded flat DEF reductions disappear.
    - Stored Heat associated with Thermal Fracture Burn is discarded.
- Ordinary Impact and Fracture remain unaffected.
- Ordinary Fire, Heat and Burn remain unaffected.
- No World Stabilization restriction needs to be removed.

## World Stabilization

### Primary Target

- The world attempts to stabilize the enemy after its Fracture has been consumed by Thermal Fracture.
- Ordinary Impact stack accumulation is prevented throughout the combination's duration.
- Additional Impact applications do not generate Thermal Fracture stacks.
- Fracture cannot be reached again while the stabilization restriction remains active.
- Prevented Impact applications do not contribute additional flat DEF reduction.
- Fire applications remain possible.
- Ordinary Fire stacks and Heat can accumulate normally.
- Ordinary Burn can be generated normally.
- Reaching six Fire stacks can trigger ordinary Combustion, provided no other eligible combination takes priority.
- Ordinary Combustion does not replace or refresh the existing Thermal Fracture.
- Unrelated statuses remain unaffected by the stabilization restriction.

### Secondary Targets

- Thermal Fracture Burn does not introduce World Stabilization.
- Ordinary Impact applications remain possible.
- Ordinary Fracture progression remains possible.
- Ordinary Impact and Fracture DEF reductions coexist with inherited Thermal Fracture Burn reductions.
- Fire applications and ordinary Fire payoffs remain possible.
- Secondary targets can independently become primary targets of a new Thermal Fracture.

### Stabilization Philosophy

- World Stabilization affects the entity whose enhanced physical status was consumed.
- Receiving a propagated combination effect does not inherently require World Stabilization.
- Combination-specific exceptions may exist.
- This distinction will be reviewed when establishing the universal physical combination rules.

## Repeated Applications & Replacement

### Propagated Thermal Fracture Burn

- An enemy can only maintain one Thermal Fracture-related Burn effect within the applicable ownership scope.
- Receiving another propagated Thermal Fracture Burn while already affected does not:
    - Replace the existing effect.
    - Refresh its duration.
    - Increase its Burn strength.
    - Increase its flat DEF reduction.
    - Reset its compounding progression.
    - Create an additional independent Thermal Fracture Burn.
- The existing effect remains unchanged regardless of the incoming propagated effect's strength.
- Enemies affected by directly activated Thermal Fracture also ignore incoming propagated Thermal Fracture Burn.

### Direct Combination Priority

- A secondary target affected by Thermal Fracture Burn can independently activate Thermal Fracture.
- Requires its own active Fracture and six completed Fire stacks.
- Directly activated Thermal Fracture always takes priority over inherited Thermal Fracture Burn.
- Upon direct activation:
    - The inherited Thermal Fracture Burn is removed.
    - All inherited and compounded flat DEF reductions from the previous effect are removed.
    - The enemy's own Fracture and accumulated Heat are consumed.
    - New Thermal Fracture strength is calculated exclusively from the new contributing statuses.
    - A new independent duration begins.
    - World Stabilization begins.
    - Thermal Fracture Burn is propagated to surrounding enemies.
- Replacement occurs regardless of whether the newly calculated Thermal Fracture is stronger or weaker.
- The previous effect does not return when the new Thermal Fracture expires.

### Propagation Chains

- Surrounding enemies can independently trigger Thermal Fracture while affected by inherited Thermal Fracture Burn.
- Each new activation can propagate its own Thermal Fracture Burn to additional enemies.
- Inherited flat DEF reductions do not contribute to the new combination's initial stored Fracture values.
- Inherited Thermal Fracture Burn does not generate remembered propagated Heat.
- Each new combination requires its own qualifying Impact/Fracture and Fire contributions.
- Existing Thermal Fracture effects remain protected from replacement by propagated Burns.
- These interactions allow coordinated propagation chains without directly inheriting the previous combination's compounded strength.

## Resistance Interactions

### Fire DMG Resistance

- Thermal Fracture Burn follows ordinary Fire DMG Resistance rules.
- Fire DMG Resistance does not influence stored Heat.
- Fire DMG Resistance does not influence the compounding multiplier.
- Enemies with 100% effective Fire DMG Resistance receive no Thermal Fracture Burn DMG.
- These enemies can still be affected by Thermal Fracture and Thermal Fracture Burn.
- Scheduled Burn ticks continue compounding flat DEF reductions even when actual Burn DMG equals zero.

### Dynamic Resistance

- Thermal Fracture Burn dynamically references the enemy's current Fire DMG Resistance.
- If an initially Fire-immune enemy loses sufficient resistance during the duration, subsequent Burn ticks can deal DMG.
- Previously accumulated DEF reductions remain effective.
- Resistance changes do not reset compounding progression.

### Universal Resistance Rules

- Immunity results from reaching 100% effective resistance rather than requiring a separate permanent immunity property.
- Underlying resistance values can exceed 100%.
- Effective resistance is capped at 100%.
- Resistance reduction must lower the underlying value below 100% before immunity is lost.
- Resistance can become negative, amplifying the corresponding effect.
- Ongoing status effects dynamically reference applicable resistance values.
- Different resistance categories remain independent.
- DMG resistance does not inherently prevent status applications or combination eligibility.
- These principles apply to elemental and physical statuses where appropriate.
- Resistance reduction mechanics will be designed separately.
- Universal resistance rules must eventually be incorporated into [[Status]].

## Cleansing

### General Cleansing Principle

- Unless explicitly specified otherwise, a cleansing effect that removes one stack removes the oldest stack of each affected stack-based status.
- Cleansing follows FIFO within each affected status.
- Independent single-instance statuses are removed entirely when affected by cleansing.
- Cleansing does not select only one status from the enemy's entire collection of statuses.
- Cleansing abilities can individually define which statuses they affect and how many stacks they remove.
- Remaining ordinary stacks retain their individually stored properties.
- Combination-specific cleansing rules can override the general rules.
- Universal cleansing mechanics remain provisional and will be consolidated later.

### Primary Target Cleansing

- Cleansing Thermal Fracture removes:
    - Thermal Fracture.
    - Its associated Burn.
    - All inherited flat DEF reductions.
    - All accumulated compounding flat DEF reductions.
    - All preserved percentage-based Fracture DEF reductions.
- Consumed Fracture and Fire stacks are not restored.
- World Stabilization remains active until the original Thermal Fracture duration would have expired.
- Cleansing cannot allow premature Impact accumulation.
- Ordinary Fire stacks and ordinary Burn are evaluated independently according to the cleansing effect's applicable targets.

### Secondary Target Cleansing

- Cleansing Thermal Fracture Burn removes:
    - The inherited Burn.
    - All inherited flat DEF reductions.
    - All accumulated compounding flat DEF reductions.
- If the cleansing effect also affects ordinary Impact or Fracture, its oldest stack is removed through FIFO.
- Remaining ordinary Impact/Fracture stacks continue functioning normally.
- If no ordinary Impact/Fracture stacks exist, Thermal Fracture Burn can still be cleansed independently.
- No World Stabilization restriction applies to secondary targets.

### Ordinary Burn Coexistence

- Ordinary Burn and Thermal Fracture Burn are independent statuses for cleansing purposes.
- A cleansing effect affecting both removes both.
- A cleansing effect affecting ordinary Fire additionally removes the oldest Fire stack.
- Associated Heat removal follows the applicable Fire cleansing rules.

### Example Cleansing Scenario

An enemy possesses:

- Four ordinary Fire stacks.
- Ordinary Burn.
- Thermal Fracture Burn.
- Three ordinary Impact stacks.
- Five ordinary Puncture stacks.

A single-stack cleansing effect affecting all listed statuses results in:

- Three remaining Fire stacks.
- Ordinary Burn removed.
- Thermal Fracture Burn removed.
- All inherited and compounded Thermal Fracture Burn DEF reductions removed.
- Two remaining Impact stacks.
- Four remaining Puncture stacks.
- The oldest stored contribution of each affected stack-based status is removed.

## Multiplayer & DMG Attribution

### Shared Contributions

- Thermal Fracture follows the group-exclusive combination system.
- Allied players contribute through shared Impact/Fracture and Fire status pools.
- Impact contributors determine the initial inherited DEF reduction.
- Fire contributors determine Burn strength and the compounding multiplier.
- Matching physical and magical contributions reward deliberate party coordination.
- Ordinary shared status ownership rules remain applicable.

### Burn DMG Attribution

- Thermal Fracture Burn DMG is attributed proportionally to the original Heat contributors.
- Both ordinary and remembered propagated Heat contributions retain their original attribution.
- Physical and magical Heat contributions remain independently attributable.
- Heat contributors receive DMG credit based on their respective contributions to the resulting Burn.
- AoE falloff does not change the relative original contribution distribution within a corresponding Burn component.
- Shared status pools do not duplicate DMG attribution.

### Impact Contribution

- Impact contributors do not automatically receive a portion of Thermal Fracture Burn DMG solely through their DEF reduction contributions.
- Impact contributors receive applicable support participation credit.
- DEF reduction indirectly improves party DMG and Thermal Fracture Burn DMG.
- The effectiveness and fairness of this attribution approach will be evaluated during playtesting.

### Independent Parties

- Interactions between independent parties remain undecided.
- The ownership scope of the non-stacking Thermal Fracture rule remains undecided.
- The ownership scope of World Stabilization remains undecided.
- Potential overlapping DEF reductions from independently owned Thermal Fracture effects will be addressed during the universal physical combination review.

## Visual Representation

- Thermal Fracture displays a status icon on the primary target.
- Thermal Fracture Burn displays a status icon on surrounding affected enemies.
- Both icons display their remaining duration.
- Neither effect displays ordinary Impact or Fire stack progression.
- Thermal Fracture and Thermal Fracture Burn should be distinguishable to communicate their different stabilization properties.
- Detailed visual effects remain undecided.

## Example Scenario

### Activation

- Enemy A has active Fracture (4).
- Its six remembered Impact/Fracture stacks provide:
    - 100 flat physical DEF reduction.
    - 40 flat magical DEF reduction.
- Its percentage-based Fracture reductions provide:
    - 17.5% physical DEF reduction.
    - 12.5% magical DEF reduction.
- Enemy A reaches six Fire stacks.
- Accumulated Heat consists of:
    - 2,000 physical Heat.
    - 1,000 magical Heat.
- Thermal Fracture activates.
- Fracture, Fire stacks and accumulated Heat are consumed.
- Enemy A receives Thermal Fracture.
- Enemy B receives Thermal Fracture Burn at 80% strength.

### Initial DEF Reduction

|Enemy|Flat PH reduction|Flat MA reduction|PH reduction %|MA reduction %|
|---|--:|--:|--:|--:|
|A|100|40|17.5%|12.5%|
|B|80|32|0%|0%|

### Compounding Multipliers

Enemy A:

- Scaling factor: 0.00005.
- Physical amplification: 2,000 × 0.00005 = 10% per tick.
- Magical amplification: 1,000 × 0.00005 = 5% per tick.

Enemy B:

- Scaling factor: 0.00004.
- Physical amplification: 2,000 × 0.00004 = 8% per tick.
- Magical amplification: 1,000 × 0.00004 = 4% per tick.

### DEF Reduction Progression

|Burn tick|A: Flat PH|A: Flat MA|B: Flat PH|B: Flat MA|
|--:|--:|--:|--:|--:|
|0|100|40|80|32|
|1|110|42|86.4|33.28|
|2|121|44.1|93.31|34.61|
|3|133.1|46.31|100.78|35.99|
|4|146.41|48.62|108.84|37.44|
|5|161.05|51.05|117.55|38.93|

- Every tick applies the compounded reductions before resolving its Burn DMG.
- Enemy A retains its original percentage-based Fracture reductions.
- Enemy B can accumulate ordinary Impact and Fracture independently.
- Enemy A cannot accumulate Impact until World Stabilization expires.
- Both enemies can accumulate ordinary Fire stacks.
- All Thermal Fracture-specific reductions disappear upon expiration.
- The number of example ticks is illustrative.

## Balancing & Future Review

- Base compounding scaling factor of 0.00005.
- Fixed five-second duration.
- AoE radius multiplier of 1.5.
- Secondary-target falloff of 80–50%.
- Ordinary Combustion Burn strength calculation.
- Burn tick interval.
- Potential excessive compounding at high stored Heat values.
- Potential maximum flat DEF reduction limitations.
- Coexistence of ordinary Burn and Thermal Fracture Burn.
- Coexistence with ordinary Impact and Fracture on secondary targets.
- Repeated direct Thermal Fracture activations through surrounding enemies.
- Heat contributor DMG attribution and Impact contributor support participation.
- Independent-party ownership and overlapping effects.
- Universal physical combination rules.
- Universal World Stabilization rules.
- Universal cleansing rules.
- Universal resistance rules.
- Future resistance reduction mechanics.
- Visual representation of Thermal Fracture and Thermal Fracture Burn.

## Related

- [[Status]]
- [[Impact]]
- [[Fire]]
- [[Ice]]
- [[Shatter]]
- [[Puncture]]
- [[Damage Calculation]]
- [[Disruption]]
- [[x Corrosion]]