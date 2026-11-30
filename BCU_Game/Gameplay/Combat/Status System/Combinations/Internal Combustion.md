# Internal Combustion

## Overview

- **Type:** Combined Status Effect
- **Combination:** Combustion + Breach
- **Target:** Single Target
- **Duration:** 5 seconds (provisional)
- **Damage Type:** Burst Damage
- **Purpose:** Missing-HP-based finisher
- **Cleansable:** Yes

Internal Combustion combines the accumulated Heat damage of Combustion with the stored Puncture damage and Vulnerability of Breach to produce a delayed, single-target explosion that becomes increasingly powerful against enemies with missing HP.

## Activation

- Internal Combustion activates when [[Combustion]] would trigger on an enemy affected by at least one [[Breach]] stack.
- Internal Combustion replaces the regular Combustion explosion.
- Upon activation:
    - All existing Fire and Breach stacks involved in the combination are consumed.
    - The original Combustion damage is stored.
    - The relevant Puncture damage and Vulnerability values from Breach are remembered.
    - A fixed five-second countdown begins.
- Internal Combustion has no independent activation threshold.
- Breach is only required for the initial activation.

## Duration

- The provisional duration is 5 seconds.
- The duration cannot be:
    - Extended.
    - Shortened through additional applications.
    - Refreshed.
    - Reset.
- Additional applications modify the stored values without affecting the countdown.
- Internal Combustion detonates even if no additional applications occur during its duration.

## Heat Damage Accumulation

- The original Combustion damage determines the initial stored Heat damage.
- During Internal Combustion, additional successful Fire applications contribute directly to the stored Heat damage.
- Additional Fire applications must pass their regular Status Chance roll.
- Fire applications do not generate independent Fire stacks during Internal Combustion.
- Regular Combustion cannot trigger while Internal Combustion is active.
- There is no requirement to reach another Combustion threshold to contribute additional Heat damage.
- Accumulated Heat damage remains stored until detonation or removal of Internal Combustion.

## Puncture Stack Replacement

- Internal Combustion remembers the Puncture values inherited from Breach.
- Additional successful Puncture applications can replace remembered Puncture stacks through the FIFO (First In, First Out) system.
- The oldest remembered Puncture stack is replaced first.
- Replacing Puncture stacks can increase or decrease:
    - The stored Puncture damage.
    - The missing-HP damage multiplier.
    - The active Vulnerability.
- Additional Breach activations are prohibited during Internal Combustion according to the [[World Stabilization]] rules.
- Puncture replacement does not require another Breach activation.

## Vulnerability

- The Vulnerability inherited from Breach remains active throughout Internal Combustion.
- Vulnerability is not permanently locked to its initial value.
- Replacing remembered Puncture stacks through FIFO dynamically modifies the active Vulnerability.
- Internal Combustion's final explosion benefits from its own active Vulnerability.
- This interaction is subject to future balancing.
- Only eligible members of the Internal Combustion owner's group benefit from this Vulnerability.

## Damage Calculation

### Stored Heat Damage

- Determines the base damage of the final explosion.
- Consists of:
    - The original stored Combustion damage.
    - Additional Heat damage accumulated during the five-second window.

### Stored Puncture Damage

- Determines the strength of the missing-HP damage multiplier.
- Uses the remembered Puncture values currently present at detonation.
- Can be modified through FIFO replacement during Internal Combustion.

### Missing HP

- Missing HP is evaluated relative to the target's maximum HP.
- Missing HP is calculated immediately before detonation.
- The more HP the enemy is missing, the stronger Internal Combustion becomes.
- The strength of this scaling depends on the stored Puncture damage.
- Internal Combustion functions as a damage-based finisher rather than a guaranteed execution.

### Provisional Formula

```
Missing HP Ratio = Missing HP / Maximum HP

Internal Combustion DMG =
    Stored Heat DMG
    × Puncture-based Multiplier
    × Missing HP Factor
```

- The formula represents the provisional relationship between the contributing values.
- Exact coefficients and mathematical scaling will be established during balancing.
- Active Vulnerability and applicable damage mitigation must also be incorporated into the final damage calculation.

## Critical Strikes

- Internal Combustion cannot independently critically strike.
- Stored Heat and Puncture damage can already contain critical strike damage.
- Critical strike damage contained within the stored values contributes normally.
- No additional Critical Strike roll occurs upon detonation.

## Resistances

- Damage resistances are applied only upon detonation.
- Damage resistances are not applied separately to the individual stored damage values for the Internal Combustion calculation.
- Resistances affect the complete calculated explosion damage, including the missing-HP damage multiplier.
- Exact resistance and damage calculation ordering will follow the general damage calculation rules once finalized.

## Boss Interaction

- Internal Combustion can affect bosses.
- Internal Combustion can deal lethal damage to bosses.
- Bosses do not have an inherent protection against being killed by Internal Combustion.
- Missing-HP damage scaling will likely be reduced against bosses.
- Exact boss scaling will be determined during balancing.

## Multiplayer Interaction

### Ownership

- The player whose Combustion triggers Internal Combustion on a Breached target becomes the owner of Internal Combustion.
- Ownership remains unchanged throughout its duration.
- Ownership of the status effect is distinct from attribution of the final damage.

### Group Contributions

- Members of the owner's group can contribute to Internal Combustion.
- Eligible group members can:
    - Contribute additional Heat damage through successful Fire applications.
    - Replace remembered Puncture stacks through FIFO.
    - Benefit from the active Vulnerability.
- Players outside the owner's group:
    - Cannot contribute Heat damage.
    - Cannot replace remembered Puncture stacks.
    - Cannot benefit from the Vulnerability maintained by Internal Combustion.

### Damage Attribution

- The final explosion damage is proportionally attributed to contributing players.
- Both Heat and Puncture contributions grant a share of the final explosion damage.
- The triggering player does not automatically receive all damage attribution.
- The exact formula for distributing damage between Heat and Puncture contributors remains undecided.

## Detonation

- Internal Combustion detonates automatically when its five-second countdown ends.
- The explosion exclusively damages the affected enemy.
- The explosion does not produce:
    - AoE damage.
    - Splash damage.
    - Damage overflow to nearby enemies.
    - A separate regular Combustion explosion.
- The final explosion uses:
    - Total accumulated Heat damage.
    - Current remembered Puncture values.
    - Current active Vulnerability.
    - The target's missing HP immediately before detonation.
    - Applicable damage resistances.
- All stored Internal Combustion values are consumed upon detonation.
- The Vulnerability maintained by Internal Combustion ends with the effect.

## Premature Removal

### Target Death

- If the affected enemy dies before detonation, Internal Combustion disappears.
- No explosion occurs.
- No stored damage is transferred to another enemy.

### Cleansing

- Internal Combustion can be removed through status cleansing.
- The exact handling of its stored values and maintained Vulnerability when cleansed has not yet been explicitly established.

## Visual Representation

- Internal Combustion has its own Status Effect icon.
- The icon displays the remaining duration of Internal Combustion.

## World Stabilization

- Regular Combustion cannot activate while Internal Combustion is active.
- Breach cannot activate while Internal Combustion is active.
- Fire applications instead contribute directly to Internal Combustion.
- Puncture applications can still replace remembered Puncture stacks through FIFO.
- Neither application modifies the remaining duration.

## Future Balancing and Unresolved Details

- Final duration.
- Heat damage contribution coefficient.
- Potential Heat damage accumulation cap.
- Puncture-based missing-HP multiplier.
- Exact missing-HP scaling formula.
- Boss-specific scaling.
- Vulnerability scaling and its interaction with the final explosion.
- Exact multiplayer damage attribution formula.
- Treatment of contributions removed through FIFO for damage attribution.
- Group membership changes during Internal Combustion.
- Detailed cleansing behavior.

## Related Mechanics

- [[Status]]
- [[Combustion]]
- [[Breach]]
- [[Puncture]]
- [[World Stabilization]]