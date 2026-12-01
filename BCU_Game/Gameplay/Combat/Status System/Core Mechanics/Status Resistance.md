# Status Resistance

## Overview

The Status Resistance system determines how entities resist status applications, status-generated DMG and individual status effects.

### Core Principles

- Status Chance Resistance and Status DMG Resistance are separate mechanics.
- Resistance does not universally prevent status accumulation.
- Immunity can suppress individual effects without preventing status buildup.
- Stored offensive values remain independent of target-side resistance.
- Applicable target-side resistance is calculated dynamically.
- Physical statuses and physical combinations currently ignore resistance-based duration adjustments.
- Individual status and combination mechanics can override universal resistance rules.

See [[Status Application]], [[Status Damage]] and [[Status Duration]].

---

## 1. Resistance Classifications

| Mechanic | Purpose |
|---|---|
| General Status Chance Resistance | Reduces ordinary Status Chance applications |
| Individual Status Chance Resistance | Determines resistance against a specific status application |
| Status Chance Vulnerability | Counteracts applicable Status Chance Resistance |
| Status DMG Resistance | Reduces applicable status-generated DMG |
| Crowd-Control Resistance | Reduces or prevents applicable crowd-control effects |
| Application Immunity | Prevents status applications |
| Effect Immunity | Suppresses individual status effects |
| DMG Immunity | Prevents applicable DMG |

These mechanics operate independently unless an individual mechanic explicitly connects them.

Ordinary DEF remains a separate defensive mechanic.

See [[Damage Calculation]].

---

## 2. Status Chance Resistance

Status Chance Resistance affects ordinary chance-based status applications.

### General Rules

- Reduces the applicable Status Chance before determining successful applications.
- Applies independently to each corresponding Damage Type.
- Physical and magical variants of the same status share its applicable Status Chance Resistance.
- Does not directly reduce stored offensive DMG.
- Does not directly reduce intrinsic stack strength.
- Does not directly reduce existing stack counts.
- Does not directly modify existing status durations.
- Does not directly reduce maximum stack counts.

Status Chance Resistance primarily determines how difficult it is to successfully apply a status.

See [[Status Application]].

---

## 3. General Status Chance Resistance

General Status Chance Resistance provides baseline resistance against ordinary status applications.

### Intended Distribution

- Primarily intended for elites and bosses.
- Most ordinary enemies should possess no General Status Chance Resistance.
- Individual ordinary enemies may possess resistance where appropriate.
- Exact resistance values depend on enemy design and balancing.

### Individual Overrides

An entity can possess Individual Status Chance Resistance that overrides its general resistance for a corresponding status.

General and individual resistance do not automatically accumulate.

---

## 4. Individual Status Chance Resistance

Individual Status Chance Resistance determines resistance against a specific status.

### General Rules

- Overrides General Status Chance Resistance for the corresponding status.
- Allows enemies to possess specialized resistance profiles.
- Can apply to ordinary enemies, elites and bosses.
- Applies equally to physical and magical applications of the same status.

### Illustrative Example

| Enemy | General | Fire | Ice | Impact |
|---|---:|---:|---:|---:|
| Wolf | 0% | — | — | — |
| Fire Elemental | 0% | 80% | -25% | — |
| Stone Golem | 20% | — | — | 60% |
| Boss | 40% | — | — | — |

A dash indicates that General Status Chance Resistance applies.

Negative resistance remains a proposed representation of innate Status Chance Vulnerability.

All values are illustrative.

See [[Status Balancing]].

---

## 5. Status Chance Vulnerability

Status Chance Vulnerability increases the probability of successfully applying a corresponding status.

### General Rules

- Directly counteracts applicable Status Chance Resistance.
- Can increase effective Status Chance beyond its unmodified value.
- Does not inherently increase status-generated DMG.
- Does not inherently increase intrinsic status strength.
- Does not inherently extend status durations.

Status Chance Vulnerability and DMG Vulnerability are separate mechanics.

### Effective Status Chance Calculation

**Effective Status Chance = max(0, Final Status Chance × (1 − Resistance + Vulnerability))**

Resistance and Vulnerability are expressed as decimal fractions.

### Resistance Limits

- Effective Status Chance cannot fall below 0%.
- Status Chance Resistance can reduce ordinary Status Chance to exactly 0%.
- Status Chance Resistance can exceed 100%.
- Excess resistance must be counteracted by sufficient Status Chance Vulnerability.
- Effective Status Chance can exceed 100%.
- Explicitly guaranteed applications continue to bypass Status Chance Resistance.

### Example — Resistance Above 100%

Assuming 50% Final Status Chance:

| Resistance | Vulnerability | Effective Status Chance |
|---:|---:|---:|
| 120% | 0% | 0% |
| 120% | 10% | 0% |
| 120% | 20% | 0% |
| 120% | 30% | 5% |
| 120% | 50% | 15% |

### Status Chance Vulnerability Aggregation

- Identical Status Chance Vulnerability sources use strongest-value aggregation.
- Different Status Chance Vulnerability sources stack additively.
- Individual mechanics may explicitly override these interactions.
- Independent parties can benefit from applicable enemy-wide Status Chance Vulnerability.

### Illustrative Example

Assuming 50% Final Status Chance:

| Resistance | Vulnerability | Effective Status Chance |
|---:|---:|---:|
| 0% | 0% | 50% |
| 30% | 0% | 35% |
| 30% | 20% | 45% |
| 30% | 50% | 60% |
| 0% | 50% | 75% |

### Remaining Development

- Implementation of innate negative resistance.
- Player access to Status Chance Resistance.

See [[Status Application]] and [[Status Balancing]].

---

## 6. Resistance Above 100% Status Chance

Status Chance Resistance modifies the entire applicable Status Chance before determining the resulting application count.

### Example

An attack possesses:

- 250% Final Slash Chance.
- The target possesses 40% applicable Status Chance Resistance.

The resulting Effective Status Chance is 150%.

The attack therefore possesses:

- One certain chance-based Slash application.
- A 50% chance of one additional Slash application.

### Important Distinction

Applications guaranteed through Status Chance remain subject to Status Chance Resistance.

Explicitly guaranteed direct applications are a separate mechanic.

See [[Status Application]].

---

## 7. Guaranteed Status Applications

Explicitly guaranteed status applications bypass ordinary Status Chance Resistance.

### Bypassed Mechanics

- General Status Chance Resistance.
- Individual Status Chance Resistance.
- Status Chance Vulnerability.
- Base Status Chance modifiers.
- Final Status Chance modifiers.

### Applicable Restrictions

Guaranteed applications continue to respect:

- Application Immunity.
- Applicable stack limits.
- Individual application restrictions.
- Combination participation restrictions.
- World Stabilization, where applicable.

### DMG & Effect Resistance

Guaranteed applications do not inherently bypass:

- Status DMG Resistance.
- DMG Immunity.
- Effect Immunity.
- Crowd-Control Resistance.
- Stability Barrier protection.

Successfully applying a status does not guarantee that all its effects will affect the receiving entity.

### Personal World Stabilization

Explicitly guaranteed player applications cannot bypass applicable personal World Stabilization application restrictions.

These restrictions operate independently of Status Chance Resistance and Application Immunity.

See [[World Stabilization]].

See [[Status Application]].

---

## 8. Resistance Changes During Existing Statuses

Changes to Status Chance Resistance do not retroactively alter existing status contributions.

### General Rules

Increasing or decreasing Status Chance Resistance does not inherently:

- Remove existing stacks.
- Modify existing stored offensive values.
- Change existing intrinsic stack strength.
- Recalculate previous successful applications.
- Modify existing contributor attribution.
- Remove completed sets.
- Remove active combinations.

Subsequent ordinary status applications reference the updated applicable resistance.

### Distinction

Status Chance Resistance affects future application attempts.

Status DMG Resistance affects applicable future damage instances.

---

## 9. Status DMG Resistance

Status DMG Resistance reduces applicable DMG originating from the corresponding status or Damage Type.

### General Rules

- Calculated dynamically whenever applicable status DMG occurs.
- Does not inherently prevent status applications.
- Does not inherently prevent reaching completion thresholds.
- Does not modify original stored offensive values.
- Does not inherently modify intrinsic stack strength.
- Does not alter ordinary weakest-value replacement priority.
- Does not inherently prevent combination eligibility.

### Damage Type Conversion

Applicable resistance references the final Damage Type of a damage component.

Converted DMG does not automatically retain the resistance interactions of its originating Damage Type.

Damage Category remains independent of Damage Type.

### Resistance Above 100%

- Status DMG Resistance can reach or exceed 100%.
- Applicable DMG cannot become negative through resistance.
- Resistance exceeding 100% does not convert incoming DMG into healing.
- Mechanics that convert incoming DMG into healing must be explicitly established as separate effects.
- Stored offensive values remain unaffected.
- Complete DMG prevention does not inherently prevent status accumulation or combination eligibility.

See [[Status Damage]].

---

## 10. Dynamic Status DMG Resistance

Existing status DMG dynamically references the receiving entity's current applicable resistance.

### Example

An enemy is affected by an existing damaging status.

The enemy subsequently gains additional applicable Status DMG Resistance.

- Existing stored offensive values remain unchanged.
- Subsequent applicable DMG is reduced.
- Existing status duration remains governed by its ordinary duration mechanics.
- Losing the additional resistance allows subsequent DMG to increase again.

### Complete Resistance

Complete Status DMG Resistance can reduce applicable DMG to zero while preserving the underlying status.

Stored offensive values remain available for eligible combination calculations.

Individual mechanics may establish additional interactions.

See [[Status Damage]].

---

## 11. Immunity Classifications

Immunity is differentiated into three primary classifications.

### Application Immunity

Prevents corresponding status stacks from being applied.

### Effect Immunity

Allows corresponding status applications but suppresses specific effects.

### DMG Immunity

Allows corresponding status applications but prevents applicable DMG.

### Design Philosophy

Effect Immunity and DMG Immunity are preferred where appropriate because they preserve status buildup and combination opportunities.

Application Immunity remains available for individually established exceptional mechanics.

An entity can possess multiple immunity classifications simultaneously.



---

## 12. Application Immunity

Application Immunity prevents corresponding status applications from succeeding.

### General Rules

- Prevented applications do not add stacks.
- Prevented applications do not replace existing stacks.
- Prevented applications do not refresh ordinary durations.
- Prevented applications do not count as successful status-applying hits.
- Explicitly guaranteed applications do not inherently bypass Application Immunity.

### Existing Statuses

Gaining Application Immunity does not inherently remove existing statuses.

Existing stacks, completed sets and combinations remain active unless the immunity explicitly includes their removal.

### Individual Exceptions

Specialized mechanics may define additional interactions between Application Immunity and existing effects.

See [[Status Application]] and [[Status Cleansing]].

---

## 13. Effect Immunity

Effect Immunity suppresses specific effects without inherently preventing their underlying status applications.

### General Rules

An entity possessing Effect Immunity can ordinarily:

- Accumulate corresponding status stacks.
- Retain stored offensive values.
- Reach completion thresholds.
- Generate completed sets.
- Fulfill eligible combination requirements.

The immune effect itself does not affect the entity.

### Example — Lightning

An entity possesses immunity to Lightning's ordinary stun effects.

The entity can still:

- Accumulate Lightning stacks.
- Retain stored Lightning Charge.
- Reach Lightning Discharge.
- Fulfill eligible Lightning combination requirements.

Applicable stun effects are prevented.

Other Lightning effects remain governed by their individual mechanics.

### Effect-Specific Immunity

Immunity to one effect does not automatically grant immunity to every effect originating from the same status.

See [[Lightning]].

---

## 14. DMG Immunity

DMG Immunity prevents applicable actual DMG without inherently preventing status accumulation.

### General Rules

An entity possessing DMG Immunity can ordinarily:

- Receive applicable status stacks.
- Retain stored offensive values.
- Reach completion thresholds.
- Generate completed sets.
- Fulfill eligible combination requirements.

### Example — Fire

An entity possesses immunity to applicable Fire DMG.

The entity can still accumulate Fire stacks and become affected by Burn.

Applicable Fire DMG is prevented.

Stored values remain relevant for eligible status combination calculations.

### Individual Exceptions

Some statuses connect DMG Resistance or DMG Immunity to additional mechanics.

These interactions follow the respective individual status or combination rules.

See [[Fire]] and [[Ice]].

---

## 15. Temporary Immunity

Temporary immunity does not inherently cleanse existing statuses or suspend their durations.

### While Immune

Depending on the immunity classification:

- New applications may be prevented.
- Existing effects may be suppressed.
- Existing DMG may be prevented.
- Existing duration and decay mechanics can continue normally.

### Immunity Expiration

If immunity expires while a corresponding status remains active:

- Its applicable effects can become effective again.
- Subsequent applicable DMG can resume.
- New applications are not inherently required.
- Existing stored values remain unchanged.

Individual mechanics determine whether particular effects resume immediately or require additional qualifying events.

### Duration

Losing immunity does not inherently refresh an existing status duration.

See [[Status Duration]].

---

## 16. Combination Resistance

Ordinary combination activation does not require an additional Status Chance roll.

### General Rules

- Constituent status applications have already resolved their applicable Status Chance Resistance.
- Compatible completed statuses can fulfill combination requirements normally.
- Combination activation does not ordinarily perform another Status Chance Resistance check.
- Combination participation restrictions remain applicable.
- World Stabilization remains applicable.

### Guaranteed Combination Activation

Directly guaranteed combination activation continues to respect applicable:

- Combination participation restrictions.
- World Stabilization.
- Individual combination restrictions.
- Explicitly established combination immunity.

See [[Status Combinations]].

---

## 17. Combination Immunity Inheritance

Immunity to a constituent status does not universally determine immunity to its resulting combinations.

Each combination individually establishes its immunity and resistance inheritance.

### Possible Interactions

A combination may:

- Preserve constituent Damage Types.
- Convert constituent Damage Types.
- Generate additional Damage Types.
- Preserve individual status effects.
- Replace individual status effects.
- Introduce specialized crowd control.
- Introduce independent Vulnerability mechanics.

### General Principle

The individual combination determines which constituent resistance and immunity interactions remain applicable.

Stored offensive values can remain available even when their originating ordinary status DMG was completely prevented.

See [[Status Damage]] and the respective combination notes.

---

## 18. Combination-Specific Immunity

Combination-specific immunity is technically supported but is not currently intended as a regular enemy mechanic.

### General Rules

An entity may possess immunity to an individual combination without possessing immunity to its constituent statuses.

If an explicitly established combination immunity prevents activation:

- The combination does not activate.
- Required constituent statuses remain unconsumed.
- Existing ordinary status effects remain governed by their respective mechanics.

### Design Preference

Enemies should generally resist particular combination effects rather than prohibit entire combinations.

Combination-specific immunity should only be introduced where justified by individual enemy or combination design.

---

## 19. Crowd-Control Resistance

Crowd-Control Resistance determines how entities resist applicable crowd-control effects.

### General Rules

- Crowd-control effects are enemy-wide.
- Crowd-Control Resistance is enemy-wide unless explicitly established differently.
- Independent parties cannot inherently bypass the same applicable resistance.
- Individual crowd-control effects determine their respective resistance interactions.

### Applicable Effects

Examples include:

- Stun.
- Slow.
- Freeze.
- Animation interruption.
- Other individually established crowd-control effects.

Resistance to one crowd-control effect does not automatically imply resistance to every other crowd-control effect.

---

## 20. Overlapping Crowd Control

### Stun

Overlapping applicable stuns retain the longest remaining duration.

Their durations do not ordinarily accumulate additively.

### Ordinary Slow

Ordinary non-Cold Slow follows strongest-value aggregation.

Independent sources do not ordinarily combine their Slow strengths additively.

### Cold

Cold applications can collectively contribute toward the enemy's effective freezing condition across independent parties.

Ordinary underlying Ice status pools remain independently owned.

The exact Cold distribution, Slow Resistance, Freeze thresholds and interruption behavior are documented in the relevant Ice mechanics.

### Freeze

Applicable Freeze extension restrictions are enemy-wide.

Independent party ownership does not inherently bypass them.

See [[Ice]], [[Frost Penetration]] and [[Status Ownership]].

---

## 21. Duration Resistance

### Physical Statuses

Physical statuses currently ignore resistance-based duration adjustments.

### Physical Combinations

Physical combinations currently ignore resistance-based duration adjustments.

This includes applicable duration extensions.

### Elemental Statuses & Combinations

Elemental statuses and elemental combinations determine their duration-related resistance interactions individually.

### Fixed-Duration Effects

Fixed-duration effects are not ordinarily shortened through resistance.

Explicitly established individual mechanics may override universal duration rules.

### World Stabilization

World Stabilization is unaffected by:

- Status Resistance.
- Duration modifiers.
- Cleansing.
- Immunity.

### Balancing

Physical duration immunity to resistance remains provisional and can be reconsidered after gameplay testing.

See [[Status Duration]] and [[World Stabilization]].

---

## 22. Stability Barrier Protection Priority

Intrinsic immunity and applicable resistance are evaluated before Stability Barrier protection is required.

### General Resolution Order

1. Evaluate applicable intrinsic immunity.
2. Evaluate applicable resistance.
3. Determine whether the incoming effect would affect the entity.
4. Determine whether Stability Barrier protection applies.
5. Calculate the applicable protection cost.
6. Resolve Barrier consumption and the incoming effect according to their respective mechanics.

### Immunity

If an effect is already prevented by immunity:

- Stability Barrier protection is unnecessary.
- No Barrier capacity is consumed to prevent that effect.

### Complete Resistance

If applicable resistance completely prevents an effect:

- Stability Barrier protection is unnecessary.
- No Barrier capacity is consumed to prevent that effect.

### Partial Resistance

Partial resistance may affect the required Barrier protection cost according to the corresponding effect's mechanics.

### Individual Exceptions

Individual statuses and combinations can introduce specialized Barrier interactions.

See [[Stability Barrier System]].

---

## 23. Multiplayer Resistance

Ordinary enemy resistance properties are generally independent of the attacking party.

### General Rules

- Independent parties reference the same applicable enemy resistance properties.
- Enemy-wide immunity applies to all parties.
- Independent parties cannot inherently bypass intrinsic immunity.
- Existing status pools remain independently owned.
- Applicable enemy-wide Vulnerability can benefit independent parties.

### Individual Exceptions

Specific mechanics may explicitly introduce:

- Contributor-specific resistance interactions.
- Party-specific resistance penetration.
- Restricted Vulnerability.
- Specialized damage or effect suppression.

These interactions are determined individually.

See [[Status Ownership]] and [[Status Damage]].

---

## 24. Individual Status Resistance Interactions

### Slash & Laceration

- Applicable Slash DMG Resistance is calculated dynamically.
- Complete Slash DMG Resistance prevents Slash DMG without inherently preventing accumulation.
- Resistance exceeding complete DMG prevention does not cause Slash to heal the target.
- Complete DMG Resistance does not inherently prevent Laceration or combination eligibility.

See [[Slash]].

### Impact & Fracture

Applicable DEF reduction and resistance interactions follow their individual mechanics.

Their durations currently ignore resistance-based adjustments.

See [[Impact]].

### Puncture & Breach

Applicable Vulnerability and resistance interactions follow their individual mechanics.

Their durations currently ignore resistance-based adjustments.

See [[Puncture]].

### Fire

Fire accumulation and stored Heat remain distinct from actual Fire DMG.

Applicable resistance and immunity interactions follow Fire's individual mechanics.

See [[Fire]].

### Ice

Ice possesses specialized interactions involving:

- Cold accumulation.
- Slow Resistance.
- Freeze immunity.
- Dynamic Freeze duration.
- Freeze extensions.
- Complete Ice DMG Resistance.
- Enhanced Slow.
- Stability Barrier protection.

See [[Ice]].

### Lightning

Lightning possesses specialized interactions involving:

- Lightning DMG Resistance.
- Stun immunity.
- Animation interruption.
- Stored Charge.
- Lightning Discharge.
- Stability Barrier protection costs.

See [[Lightning]].

### Poison

- Applicable Poison DMG Resistance reduces eligible maximum HP-based Poison DMG.
- Guaranteed Poison spreading bypasses Status Chance Resistance.
- Poison spreading does not bypass applicable Status DMG Resistance.
- Receiving enemies calculate their own applicable resistances.

See [[Poison]].

### Otherworldly

Otherworldly resistance mechanics are determined individually.

See [[Instability]] and [[Coptering]].

---

## 25. Resistance & Status Spreading

Explicitly guaranteed spread applications bypass Status Chance Resistance.

### General Rules

- Spread applications respect Application Immunity.
- Receiving enemies calculate their own applicable resistance properties.
- Original stored offensive values remain preserved according to the spreading mechanic.
- Original target-side mitigation is not automatically inherited.
- Complete DMG Resistance does not inherently prevent receiving spread stacks.
- Stability Barrier protection does not inherently prevent receiving spread stacks.

Individual spreading mechanics may establish additional eligibility restrictions.

See [[Status Spreading]].

---

## 26. Resistance Visibility

Players should receive appropriate feedback when resistance or immunity affects their attempted status interactions.

### Relevant Outcomes

- Failed Status Chance application.
- Application prevented by Application Immunity.
- Successfully applied status with suppressed effects.
- Successfully applied status with prevented DMG.
- Crowd control prevented through resistance.
- Crowd control prevented through Stability Barrier protection.

These outcomes should be distinguishable where relevant.

### Presentation

Resistance feedback should not require unnecessary permanent interface elements.

Exact visual effects, indicators and tooltip behavior remain under development.

See [[Status Visuals]].

---

## 27. Special Rules & Exceptions

Individual status and combination mechanics take priority over universal resistance rules when explicitly established.

Potential exceptions include:

- Specialized resistance penetration.
- Resistance-dependent duration.
- Resistance-dependent effect strength.
- Damage Type conversion.
- Application Immunity.
- Individual combination immunity.
- Crowd-control immunity.
- Specialized Stability Barrier protection.
- Resistance-based progression limitations.

Exceptions must be documented within their respective individual notes.

Where applicable, relevant exceptions should also be communicated to players through status descriptions, tooltips or combat feedback.

---

## Remaining Development

### Status Chance Resistance

- Finalize innate negative resistance.
- Establish player access to Status Chance Resistance.
- Determine appropriate resistance values during numerical balancing.
- Evaluate resistance and Vulnerability scaling during gameplay testing.

### Status DMG Resistance

- Finalize numerical resistance formulas.
- Review individual resistance limits.
- Review resistance interactions with converted combination DMG.
- Determine whether any additional resistance layers become necessary.

No additional universal elemental resistance layer has currently been established.

### Crowd Control

- Reconcile ordinary Ice mechanics with the latest Cold distribution rules.
- Review individual crowd-control resistance interactions.
- Review enemy-wide resistance behavior during independent party contributions.

### Immunity

- Review individual status immunity inheritance.
- Review combination-specific immunity exceptions.
- Review temporary immunity transitions.

### Balancing

- Evaluate physical duration immunity to resistance.
- Determine representative enemy resistance values.
- Review elite and boss resistance profiles.
- Evaluate resistance penetration mechanics where appropriate.

See [[Status Balancing]] and [[Status Consolidation]].

---

## Related Notes

- [[Status]]
- [[Status Application]]
- [[Status Stacking]]
- [[Status Duration]]
- [[Status Damage]]
- [[Status Ownership]]
- [[Status Combinations]]
- [[Status Cleansing]]
- [[Status Spreading]]
- [[World Stabilization]]
- [[Status Balancing]]
- [[Status Visuals]]
- [[Damage Calculation]]
- [[Stability Barrier System]]
- [[Slash]]
- [[Impact]]
- [[Puncture]]
- [[Fire]]
- [[Ice]]
- [[Lightning]]
- [[Poison]]