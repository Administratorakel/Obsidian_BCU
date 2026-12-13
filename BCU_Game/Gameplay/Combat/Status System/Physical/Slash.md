# Slash & Laceration

**Identity:** Accumulating wounds and sustained DEF-independent DMG  
**Status Family:** Physical  
**Damage Type:** Slash  
**Damage Categories:** Physical and Magical  
**Maximum Ordinary Stacks:** 6  
**Base Stack Duration:** 5 seconds (provisional)  
**Enhanced Status:** Laceration

---

## Overview

Slash represents accumulating physical or magical wounds that continuously damage the affected entity.

Reaching six Slash stacks transforms the status into Laceration, enabling Slash-related status combinations.

Slash primarily specializes in sustained Damage over Time (DoT) and provisionally ignores corresponding DEF.

---

## 1. Slash Core Mechanics

- Slash deals sustained DoT.
- Each Slash stack possesses an individual stored offensive value.
- Slash exists in two Damage Categories:
    - Physical Slash.
    - Magical Slash.
- Physical Slash deals physical DoT DMG.
- Magical Slash deals magical DoT DMG.
- Both Damage Categories belong to the same status.
- Physical and magical Slash stacks share the same six-stack limit within their ownership context.
- Individual stacks possess exactly one Damage Category.
- Hybrid stacks do not exist.
- Slash can affect unusual entities, including slimes.

See [[Status Application]] and [[Status Stacking]].

---

## 2. Status Application

Slash applications follow the universal status application mechanics.

### Application Sources

Slash can originate from:

- Ordinary attacks.
- Abilities.
- Explicitly guaranteed applications.
- Weapon-specific mechanics.
- Individually established secondary status effects.

### Application Properties

- Physical and magical Slash share the corresponding Slash Chance.
- Individual Damage Categories are determined through the universal application rules.
- Multiple Slash stacks can be applied through a single attack.
- Every successful application receives its own stored offensive properties.

Slash applications remain subject to applicable resistance, immunity and personal World Stabilization restrictions.

See [[Status Application]] and [[Status Resistance]].

---

## 3. Individual Stack Strength

Base Slash DoT DMG is calculated using the originating attack's potential critical offensive DMG before target-side mitigation.

### General Rules

- The exact Slash scaling formula remains undecided.
- Every successfully applied stack receives its full calculated base DoT DMG.
- Applying multiple stacks through one attack does not divide the calculated DMG between those stacks.
- Each stack retains its calculated base DMG per tick throughout its lifetime.
- Subsequent changes to the originating player's offensive attributes do not modify existing stored values.

The originating attack's critical multiplier is excluded because Slash performs its own independent critical calculation.

---

## 4. Stored Stack Properties

Each Slash stack remembers its applicable:

- Original contributor.
- Ownership context.
- Damage Category.
- Intrinsic status strength, where applicable.
- Individual base DoT DMG.
- Critical strike result.
- Critical DMG multiplier.
- Application timestamp.
- Additional explicitly established source properties.

Stored offensive properties remain independent of subsequent changes to the affected entity.

Ownership changes do not inherently erase original contributor attribution.

See [[Status Stacking]], [[Status Damage]] and [[Status Ownership]].

---

## 5. Critical Strikes

Slash possesses independent critical strike calculations.

### Critical Application

- Every Slash stack independently rolls its critical strike upon application.
- Slash does inherit the critical strike result of the triggering attack.
- Multiple stacks originating from the same attack roll independently.
- Stacks applied to different enemies through AoE attacks roll independently.

### Stored Critical Properties

- Critical stacks retain their applicable Critical DMG throughout their lifetime.
- Every subsequent damage tick uses the stored critical properties.
- Individual DoT ticks do not perform additional critical rolls.
- Using non-critical originating offensive DMG prevents double critical scaling.

### Stack Replacement

Stored critical properties contribute to the offensive DMG comparison used during weakest-value replacement.

A critical Slash stack does not automatically receive replacement priority over a stronger non-critical stack.

See [[Critical Hits]], [[Status Damage]] and [[Status Stacking]].

---

## 6. Stack Progression

| Stacks | Status | Effect |
|---|---|---|
| 0 | None | No Slash DoT |
| 1–5 | Slash | Accumulated individual DoT |
| 6 | Laceration | Accumulated individual DoT and combination eligibility |

Reaching six Slash stacks immediately transforms Slash into Laceration.

There is no separate active six-stack ordinary Slash state.

---

## 7. Laceration

Laceration is the enhanced form of Slash.

### Core Mechanics

- Represents six accumulated Slash stacks.
- Preserves all six individual stacks and their stored properties.
- Continues dealing the accumulated Slash DoT.
- Does not possess additional enhanced stack progression.
- Does not provide an additional standalone mechanical effect for now.
- Enables Slash status combinations.
- Is displayed as a single enhanced status icon.

### Additional Applications

Further successful Slash applications during Laceration follow ordinary weakest-value replacement.

Additional applications do not create seventh or subsequent Slash stacks.

Successful applications can maintain Laceration through eligible duration refreshing.

### Weapon-Specific Enhancements

Weapon-specific mechanics may provide additional benefits associated with Laceration or completed Slash accumulation.

Such benefits are not inherently part of universal Laceration mechanics.

---

## 8. Weakest-Value Replacement

When the corresponding Slash pool is full, additional incoming Slash stacks are evaluated through universal weakest-value replacement.

### Replacement Priority

Incoming stacks are compared according to:

1. Applicable intrinsic status strength.
2. Stored offensive DMG, including stored critical properties.
3. Application timestamp when values are otherwise equal.

### General Rules

- Stronger incoming stacks replace the weakest retained stack.
- Equally strong incoming stacks replace the oldest corresponding weakest stack.
- Weaker incoming stacks are rejected.
- Physical and magical stacks compete within the same pool.
- Replacement can change the distribution of physical and magical Slash stacks.
- Replacement preserves the incoming stack's own calculated properties and contributor attribution.
- Replacement creates a new application timestamp for the incoming stack.

### Duration Refreshing

A successful weaker application can refresh the shared duration even when its incoming stack is rejected.

Failed or prevented applications do not refresh the shared duration.

### FIFO Distinction

FIFO does not determine ordinary replacement priority between differently valued Slash stacks.

FIFO remains applicable to:

- Natural stack decay.
- Limited cleansing.
- Equal-value replacement priority.
- Physical combination constituent reduction through cleansing.

See [[Status Stacking]] and [[Status Cleansing]].

---

## 9. DEF Penetration

Slash and Laceration provisionally ignore 100% of corresponding DEF.

### Physical Slash

- Ignores physical DEF.
- Positive physical DEF does not reduce its DMG.
- Negative physical DEF does not increase its DMG.

### Magical Slash

- Ignores magical DEF.
- Positive magical DEF does not reduce its DMG.
- Negative magical DEF does not increase its DMG.

### Impact & Fracture

Impact and Fracture do not directly enhance ordinary Slash or Laceration DMG through corresponding DEF reduction while complete DEF penetration remains applicable.

### Limitations

Corresponding DEF penetration does not inherently bypass:

- Stability Barriers.
- Slash DMG Resistance.
- DMG Immunity.
- Applicable DMG Vulnerability.
- Other individually established target-side modifiers.

Complete corresponding DEF penetration remains provisional and will be evaluated during numerical balancing.

See [[Status Damage]], [[Damage Calculation]] and [[Status Balancing]].

---

## 10. Fixed Offensive Properties

The following properties remain fixed throughout an individual Slash stack's lifetime:

- Base DoT DMG.
- Applicable originating offensive values.
- Critical strike result.
- Critical DMG multiplier.
- Damage Category.
- Original contributor attribution.

Refreshing a status duration does not recalculate these properties.

Replacing an individual stack introduces the incoming stack's newly calculated properties.

---

## 11. Dynamic Target Properties

Applicable target-side properties are calculated dynamically during every damage tick.

These include:

- Corresponding DMG Vulnerability.
- Slash DMG Resistance.
- Applicable DMG Immunity.
- Stability Barrier interactions.
- Other applicable target-side DMG modifiers.

Changes to the affected entity influence subsequent damage ticks without modifying the stored offensive properties.

Corresponding DEF is currently ignored through Slash's provisional complete DEF penetration.

See [[Status Damage]].

---

## 12. Natural Status Synergies

Slash can benefit from other statuses without forming an actual status combination.

### Physical Vulnerability

Physical Puncture and Breach Vulnerability amplify physical Slash DMG.

### Magical Vulnerability

Magical Puncture and Breach Vulnerability amplify magical Slash DMG.

### Independent Status Interactions

These interactions do not require:

- Combination activation.
- Shared combination ownership.
- Consumption of either fundamental status.

Applicable enemy-wide Vulnerability can benefit Slash contributions belonging to independent ownership contexts.

### DEF Reduction

Impact and Fracture do not directly amplify ordinary Slash DMG through corresponding DEF reduction under the current complete DEF penetration rule.

### Physical Combination Restrictions

Slash cannot form a status combination directly with Impact or Puncture.

See [[Puncture]], [[Impact]] and [[Status Damage]].

---

## 13. Shared Duration

All Slash stacks within the same ownership context share one expiration timer.

Physical and magical Slash stacks share this timer.

### Successful Applications

Successful Slash applications refresh the shared duration where permitted.

The resulting duration follows:

**Resulting Duration = max(Current Remaining Duration, Incoming Duration)**

This includes successful applications whose incoming stacks are rejected through weakest-value replacement.

### Failed Applications

Failed or prevented applications do not refresh the shared duration.

### Independent Ownership Contexts

Independent players and parties possess independent Slash durations.

One ownership context cannot ordinarily refresh another context's Slash duration through new ordinary applications.

See [[Status Duration]] and [[Status Ownership]].

---

## 14. Natural Stack Decay

Slash stacks decay gradually rather than disappearing simultaneously.

Natural decay follows FIFO.

### Decay Procedure

When the shared expiration timer ends:

1. Remove the oldest remaining Slash stack.
2. Preserve the remaining individual stack properties.
3. Restart the applicable decay timer if stacks remain.
4. Remove the status completely if no stacks remain.

The final decay interval remains subject to numerical balancing.

### Laceration Decay

When ordinary Laceration naturally reaches its expiration point:

- The oldest remembered Slash stack is removed.
- Laceration reverts to ordinary Slash with five stacks.
- The remaining five stacks retain their individual stored properties.
- Eligibility for new Slash combinations is lost until Laceration is restored.

Natural Laceration decay does not itself trigger World Stabilization.

### Restoring Laceration

Applying an eligible sixth Slash stack immediately restores Laceration.

Applicable combination eligibility is then evaluated.

---

## 15. Status Lifecycle

### Ascending Progression

Slash (1–5) → Laceration

### Descending Progression

Laceration → Slash (5–1) → No Status

### General Rules

- There is no separate active ordinary Slash state containing six stacks.
- There are no additional universal Laceration stacks.
- Ordinary progression remains subject to applicable personal World Stabilization restrictions.
- Individually established combination mechanics may incorporate or modify existing Laceration effects.

---

## 16. Shared DoT Tick Timer

Each independent Slash ownership context possesses its own shared DoT tick timer.

### Shared Pool

- All active physical and magical Slash stacks contribute to the scheduled shared damage event.
- Each stack retains its individual stored DMG.
- Party members contribute to the same shared tick schedule when using the same Slash pool.
- Independent ownership contexts maintain independent tick schedules.

### Initial Tick

- The first DoT tick occurs after the first applicable tick interval.
- Applying the initial Slash stack does not immediately deal Slash DoT DMG.

### Additional Applications

Newly applied or replacement stacks contribute to the next scheduled shared tick, regardless of how recently they were applied.

---

## 17. DoT Tick Timing

The existing shared DoT tick schedule is not reset by:

- Additional ordinary Slash applications.
- Weakest-value stack replacement.
- Duration refreshing.
- Transformation into Laceration.
- Reversion into ordinary Slash.
- Partial cleansing.

### Simultaneous Application & Expiration

Applicable same-tick status applications resolve according to the universal processing order.

If a scheduled damage tick and natural stack decay occur simultaneously, the scheduled damage tick resolves before the oldest stack is removed.

### Continuous Damage

- Each retained stack contributes its stored base DMG per tick for as long as it remains active.
- Slash DMG is not distributed across a predetermined total duration.
- Extending a stack's lifetime can therefore increase its total resulting DMG.

The exact tick interval remains undecided.

See [[Status Duration]] and [[Status Damage]].

---

## 18. Aggregated DMG Resolution

During a scheduled Slash damage event, retained stack contributions are aggregated according to the applicable universal damage rules.

### Damage Category Separation

Physical Slash contributions are aggregated separately from magical Slash contributions.

The respective aggregates use their applicable:

- Stored offensive values.
- Stored critical properties.
- Damage Category.
- Target-side DMG Vulnerability.
- Slash DMG Resistance.
- Other applicable target-side modifiers.

### DEF Resolution

Ordinary Slash currently ignores corresponding DEF.

If its provisional complete DEF penetration is modified in the future, corresponding flat DEF resolution follows the universal aggregated DMG calculation rather than being applied independently to every individual stack.

### Ownership Separation

Independent Slash ownership contexts resolve their respective damage events independently.

See [[Status Damage]].

---

## 19. Individual DMG Attribution

Shared Slash accumulation does not erase individual contributor attribution.

### General Rules

- Each stack retains its original contributor.
- Actual Slash DMG is attributed according to its individual offensive contributions.
- Shared mitigation follows the universal proportional attribution rules.
- Replacing a stack transfers its future DMG attribution to the incoming contributor.
- Previously earned DMG attribution remains unchanged.

### Aggro

Actual Slash DMG generates aggro for its respective contributors according to the general aggro mechanics.

Applying a Slash stack does not independently generate additional status application aggro.

### Participation

Applicable Slash DMG contributes to combat participation.

Historical participation remains preserved when stacks expire, are replaced or are cleansed.

See [[Status Ownership]], [[Status Damage]], [[Targeting and Aggro]] and [[Participation and Loot]].

---

## 20. Multiplayer Ownership

### Solo Players

Independent solo players ordinarily maintain independent Slash pools.

### Parties

Members of the same party contribute to a shared Slash pool against the affected entity.

- The six-stack limit is shared.
- Physical and magical contributions share the same pool.
- Weakest-value replacement evaluates the retained contributions collectively.
- Eligible successful applications refresh the shared duration.
- Individual stored properties and contributor attribution remain preserved.

### Independent Parties

Independent parties maintain separate Slash pools.

They do not ordinarily replace or refresh another party's Slash stacks.

### Party Changes

Party joining, leaving, merging and disbanding follow [[Status Ownership]].

Existing Slash contributions do not automatically disappear or transfer when their original contributors change ownership contexts.

### Companions

Companion-generated Slash follows the applicable owner-based contribution and attribution rules.

---

## 21. Resistance & Immunity

### Status Chance Resistance

Slash applications follow ordinary Status Chance Resistance.

Explicitly guaranteed Slash applications bypass ordinary Status Chance Resistance but remain subject to applicable application restrictions.

### Slash DMG Resistance

- Slash DMG Resistance is independent of Status Chance Resistance.
- Slash DMG Resistance is calculated dynamically during each damage tick.
- An enemy with 100% Slash DMG Resistance receives no applicable Slash DMG.
- Slash DMG Resistance exceeding 100% does not convert DMG into healing.

### Application Immunity

Slash Application Immunity prevents corresponding Slash applications from succeeding.

### DMG Immunity

Slash DMG Immunity prevents applicable Slash DMG without inherently preventing stack accumulation.

### Complete DMG Resistance

An enemy with complete Slash DMG Resistance can still:

- Accumulate Slash stacks.
- Reach Laceration.
- Retain stored offensive values.
- Participate in eligible Slash combinations.

This behavior remains subject to gameplay testing.

Individual Slash combinations determine how constituent resistance and immunity interactions are inherited.

### Duration Resistance

Slash currently follows the provisional physical status rule of ignoring resistance-based duration adjustments.

See [[Status Resistance]] and [[Status Duration]].

---

## 22. Cleansing

### Ordinary Slash Cleansing

Limited Slash cleansing removes the oldest applicable stacks through FIFO.

Remaining stacks retain their:

- Stored offensive values.
- Critical properties.
- Damage Category.
- Application timestamps.
- Contributor attribution.
- Remaining shared duration.
- Existing DoT tick schedule.

### Laceration Cleansing

Removing any of Laceration's six remembered stacks reduces its stack count below the completion threshold.

- Laceration reverts to ordinary Slash.
- Combination eligibility is lost.
- Remaining stacks retain their original stored properties.

### Complete Slash Cleansing

Removing all Slash stacks removes the ordinary Slash or Laceration status and its associated timers.

### Ownership Contexts

Enemy-targeted limited cleansing follows the universal independent-pool cleansing rules.

See [[Status Cleansing]].

---

## 23. Recursive Status Applications

Ordinary Slash and Laceration DoT ticks do not perform additional ordinary Status Chance rolls.

They do not inherently:

- Apply additional Slash stacks.
- Apply other fundamental statuses.
- Trigger additional ordinary on-hit effects.
- Generate Stability refunds.
- Generate lifesteal.

Explicitly established specialized or experimental mechanics may introduce exceptions.

See [[Status Application]] and [[Status Damage]].

The existing Experimental Arcade concept remains subject to its individually established rules.

See [[Status]] until its relevant experimental information has been consolidated.

---

## 24. Healing & Invulnerability

### Healing

Ordinary healing does not remove or otherwise modify Slash stacks.

Healing abilities possessing explicitly established cleansing effects may remove Slash stacks according to their cleansing mechanics.

### Invulnerability

While the affected entity is invulnerable:

- Slash continues following its ordinary tick schedule.
- Applicable DMG is prevented.
- Existing stored stack properties remain preserved.
- Ordinary duration and decay continue.

Invulnerability does not inherently suspend Slash timers.

---

## 25. Contributor Absence & Enemy Transformation

### Contributor Absence

Existing Slash contributions remain active when their originating contributor:

- Dies.
- Disconnects.
- Leaves the affected area.
- Changes parties.

Stored offensive properties and original contributor attribution remain preserved.

Applicable ownership and duration rules continue governing the retained contributions.

### Enemy Transformation

Enemy transformation without actual death does not inherently remove existing Slash stacks.

Individual enemy mechanics may establish exceptions.

See [[Status Ownership]], [[Status Duration]] and [[Status Damage]].

---

## 26. Stability Barriers

Slash and Laceration do not inherently bypass Stability Barriers.

### General Rules

- Applicable Slash DMG damages Stability Barriers before affecting HP.
- Corresponding DEF penetration does not itself imply Barrier penetration.
- Applicable Stability Barrier DMG contributes to combat participation.
- Existing Slash stacks remain active while the enemy possesses a Barrier.

### Remaining Development

Detailed Barrier DEF, mitigation and overflow interactions remain subject to the general Stability Barrier system.

See [[Stability Barrier System]] and [[Status Damage]].

---

## 27. Slash Status Combinations

Ordinary Slash cannot directly participate in status combinations.

Its enhanced form, Laceration, enables Slash combinations.

### Existing Combinations

| Elemental Partner | Combination |
|---|---|
| [[Fire]] | [[Cauterization]] |
| [[Ice]] | [[Frozen Wounds]] |
| [[Lightning]] | [[Conductive Wounds]] |
| [[Poison]] | [[Viral Wounds]] |

### General Requirements

- Laceration must be available within the applicable ownership context.
- The required elemental completion conditions must be fulfilled.
- Solo players and parties can activate combinations.
- One player can supply both constituent statuses.
- Different members of the same party can supply the respective constituent statuses.
- Combination eligibility is evaluated automatically.
- Applicable ownership and participation restrictions must be fulfilled.
- Applicable World Stabilization restrictions must permit activation.

### Terminology

Despite requiring Laceration, these combinations are referred to as Slash combinations.

See [[Status Combinations]].

---

## 28. Slash Combination Ownership

Slash combinations follow the universal physical combination ownership framework.

### Enemy-Wide Instances

Only one retained active instance of each individual Slash combination can exist against the same enemy.

Different Slash combinations may coexist when their respective ownership requirements are fulfilled.

### Ownership Limits

An ownership context can ordinarily own only one active Slash combination against the same enemy.

### Non-Owning Contributions

An ownership context already owning a Slash combination can contribute to another active Slash combination if:

- Its incoming contribution is weaker.
- The contribution does not transfer ownership.
- Applicable participation restrictions are fulfilled.
- Applicable World Stabilization restrictions are fulfilled.
- Individual combination requirements are fulfilled.

### Individual Contribution

Eligible contributions may provide:

- Combination refreshing.
- Combination replacement where permitted.
- Participation credit.
- Individually established contributor-specific benefits.

Actual combination DMG attribution remains distinct from participation credit.

See [[Status Combinations]] and [[Status Ownership]].

---

## 29. Laceration Incorporation Into Combinations

Slash combinations incorporate existing Laceration according to their individual mechanics.

### Individual Combination Properties

Each combination determines:

- Whether Laceration DoT is preserved, converted or otherwise incorporated.
- How stored Slash values contribute to combination DMG.
- Applicable duration.
- Applicable replacement behavior.
- Specialized progression.
- Additional Slash application interactions.
- Expiration effects.
- Lingering phases.
- Individual exceptions.

### Remembered Constituent Stacks

Physical combinations must retain sufficient information about their original constituent stacks to resolve potential cleansing.

This includes combinations that convert Laceration into immediate burst DMG.

Remembered constituent stacks are distinct from independently accumulated ordinary Slash stacks.

See [[Status Combinations]] and [[Status Cleansing]].

---

## 30. Slash Combination Cleansing

Cleansing a physical Slash combination follows the universal physical combination restoration framework.

### Remembered Slash Reduction

- The three oldest remembered Slash stacks are discarded through FIFO.
- The three remaining remembered Slash stacks remain eligible for restoration.

### Independently Accumulated Slash

If independently accumulated ordinary Slash stacks exist within the current owning context:

- Compare those stacks with the surviving remembered Slash stacks.
- Retain the three strongest eligible stacks.
- Apply ordinary weakest-value comparison priorities.

### Resulting Slash State

- Exactly three ordinary Slash stacks remain.
- Laceration is not retained.
- Combination-specific bonuses are removed.
- Original retained stack properties remain preserved.
- The resulting Slash pool receives its ordinary default duration.

The corresponding elemental constituent is restored through the same general physical combination cleansing framework.

### Restoration Ownership

Only the current combination-owning context receives the restored constituent statuses, provisionally.

Previously participating ownership contexts do not receive additional restored stacks.

### Complete Entity Cleansing

Complete entity cleansing also removes the restored Slash stacks.

### World Stabilization

Cleansing a Slash combination does not trigger a new Slash Stabilization restriction.

Existing Slash Stabilization restrictions remain unaffected.

See [[Status Cleansing]].

---

## 31. Slash Stabilization

Slash Stabilization restricts activation of Slash combinations.

### Party-Wide Slash Stabilization

During applicable party-wide Slash Stabilization:

- Ordinary Slash applications remain possible.
- Ordinary Slash stacks can accumulate.
- Laceration can be reached.
- Eligible Slash durations can be refreshed.
- Slash combinations remain restricted.

Prepared Slash combinations become eligible for reevaluation when the relevant restrictions expire.

### Personal Slash Stabilization

A player carrying personal Slash Stabilization into an otherwise unrestricted party cannot apply Slash against the affected enemy.

Prevented applications cannot:

- Add Slash stacks.
- Replace Slash stacks.
- Refresh Slash durations.
- Contribute new Slash stacks to the unrestricted party's pool.

Guaranteed player Slash applications do not bypass this restriction.

### Unaffected Mechanics

Personal Slash Stabilization does not inherently prevent:

- Direct Slash DMG.
- Ordinary attacks.
- Abilities.
- Other status applications.
- Unrestricted party members from applying Slash.
- Unrestricted party members from activating eligible Slash combinations.

### Individual Stabilization Timing

Each Slash combination determines its applicable stabilization duration and timing relative to active and lingering phases.

See [[World Stabilization]].

---

## 32. Weapon-Specific Interactions

### Adept Scythe

The Adept Scythe possesses additional mastery-based Slash mechanics at Lv 50 and Lv 100.

See [[Adept Scythe - Reaping Mastery]].

### Reaping

- Reaping remains a weapon-specific enhancement.
- Reaping is not Laceration's universal sixth-stack payoff.
- Applicable mastery enhancements follow their individually established mechanics.

---

## 33. Visual Representation

### Ordinary Slash

Ordinary Slash requires representation of:

- Current stack count.
- Remaining shared duration.
- Active Slash DoT.
- Physical and magical stack distribution where applicable.

The exact representation of individual physical and magical Slash stacks remains undecided.

### Laceration

- Laceration is displayed as a single enhanced status icon.
- Its appearance should be distinguishable from ordinary Slash.
- Its transition into and out of the enhanced state should remain recognizable.

### Additional Visual Requirements

- Natural stack decay.
- Partial cleansing.
- Complete cleansing.
- Combination activation.
- Constituent restoration following combination cleansing.
- Applicable Slash Stabilization.

See [[Status Visuals]].

---

## 34. DMG Display

### Default Presentation

Physical and magical Slash DMG are displayed as one combined DMG number by default.

### Optional Presentation

Players can enable separate physical and magical DMG numbers through the general combat display settings.

- This option is always accessible.
- Players are introduced to the option when physical and magical Damage Categories are explained during gameplay.

### Critical Contributions

Accumulated Slash DoT DMG does not highlight individual critical stack contributions separately.

### Mechanical Independence

Physical and magical Slash DMG calculations remain independent regardless of the selected display setting.

Damage-number presentation does not modify:

- Stored offensive values.
- Actual DMG calculation.
- Individual contributor attribution.
- Ownership.
- Critical properties.

See [[Status Visuals]].

---

## 35. Lore

Slash represents accumulating physical or magical wounds within an entity.

Laceration represents a more severely wounded state after six accumulated applications.

Gradual status decay represents the world attempting to stabilize the affected entity again.

Continued Slash applications actively counteract this stabilization.

The transition from Laceration back into ordinary Slash represents gradual restoration rather than immediate recovery.

Ordinary status decay is distinct from the explicit World Stabilization restrictions associated with physical combinations.

---

## 36. Current Parameter Overview

| Parameter | Current Value | Classification |
|---|---|---|
| Maximum ordinary stacks | 6 | Established |
| Enhanced status | Laceration | Established |
| Additional Laceration stacks | None | Established |
| Additional standalone Laceration effect | None | Current design |
| Base status duration | 5 seconds | Provisional |
| Natural decay interval | Undetermined | Balancing |
| Corresponding DEF penetration | 100% | Provisional |
| Base DoT scaling | Undetermined | Balancing |
| DoT tick interval | Undetermined | Balancing |
| Critical application | Independent per stack | Established |
| Ordinary replacement | Weakest value | Established |
| Natural decay | FIFO | Established |
| Limited cleansing | FIFO | Established |

---

## 37. Special Rules & Exceptions

Slash possesses the following established individual mechanics:

- Independent critical rolls for every applied stack.
- Non-critical originating offensive DMG used for base stack calculations.
- Stored critical properties retained throughout each stack's lifetime.
- Provisional complete corresponding DEF penetration.
- No additional universal Laceration progression.
- No additional standalone Laceration effect for now.
- Gradual natural stack decay.
- Combined physical and magical DMG number presentation by default.
- Optional separate physical and magical DMG number presentation.
- Weapon-specific Reaping enhancements remain separate from universal Laceration.

Explicit individual combination and weapon mechanics may establish further exceptions.

---

## Remaining Development

### Numerical Balancing

- Exact individual Slash DoT scaling formula.
- Exact DoT tick interval.
- Final base duration.
- Final natural stack decay interval.
- Evaluation of complete corresponding DEF penetration.
- Evaluation of persistent powerful Slash stacks.
- Evaluation of critical Slash contributions.
- Evaluation of complete Slash DMG Resistance interactions.

See [[Status Balancing]].

### Cross-System Development

- Final Stability Barrier DEF and overflow interactions.
- Individual Slash combination mechanics.
- Remaining ownership-context transition and tick-schedule implementation details.
- Individual personal stabilization edge cases.

See [[Status Consolidation]].

### Visual Development

- Ordinary Slash icon.
- Laceration icon.
- Physical and magical stack representation.
- Slash application VFX.
- Laceration VFX.
- Natural decay feedback.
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

- [[Impact]]
- [[Puncture]]

### Fundamental Elemental Statuses

- [[Fire]]
- [[Ice]]
- [[Lightning]]
- [[Poison]]

### Slash Combinations

- [[Cauterization]]
- [[Frozen Wounds]]
- [[Conductive Wounds]]
- [[Viral Wounds]]

### Related Gameplay Systems

- [[Damage Calculation]]
- [[Critical Hits]]
- [[Stability Barrier System]]
- [[Attack Principles]]
- [[Targeting and Aggro]]
- [[Participation and Loot]]
- [[Party]]
- [[Adept Scythe - Reaping Mastery]]

### Development

- [[Status Consolidation]]
- [[Status Balancing]]
- [[Status Visuals]]