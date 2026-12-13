# Toxic Combustion

## 1. Overview

- **Combination:** [[Fire]] + [[Poison]].
- **Family:** Elemental + Elemental.
- **Identity:** Immediate Fire explosion followed by persistent Poison infection and death-triggered propagation.
- **Primary explosion:** Ordinary Combustion, with its Burn and Heat propagation replaced by Toxic Blight.
- **Activation:** Six ordinary Fire stacks and an eligible retained completed Poisonous Strikes set within the same ownership context.
- **Availability:** Solo and multiplayer.
- **Damage Types:** Fire for the primary explosion; Poison for Toxic Blight.
- **Damage Categories:** Physical and Magical, independently preserved.
- **Dedicated cooldown:** None.
- **Review:** Individual mechanical consolidation Q211–240 complete. Numerical balancing and universal implementation review remain pending.

See [[Status Combinations]], [[Status Damage]] and [[Status Ownership]].

---

## 2. Design Philosophy

Toxic Combustion combines accumulated Fire Heat with Poison's percentage-based offensive potential. Instead of propagating ordinary Burn and remembered Heat, the explosion establishes an independent infection called **Toxic Blight**.

Ordinary Poisonous Strikes retains its current HP-based damage, while Toxic Blight converts the applicable stored Poison percentage into maximum HP-based damage.

- Rewards distributing Poison stacks across enemies and planning their deaths.
- Preserves Poisonous Strikes and permits repeated use of its retained completed set.
- Produces sustained flat and maximum HP-based Poison DMG over a wider area than the primary explosion.
- Transfers infection through deaths without accumulating offensive strength through successive generations.
- Allows unlimited transfer generations for initial testing, but each dying infected enemy can transfer only one infection per ownership context.

---

## 3. Current Parameter Overview

| Parameter | Current design |
|---|---|
| Fire requirement | 6 ordinary stacks |
| Poison requirement | Eligible retained completed six-stack Poisonous Strikes |
| Primary explosion radius | Ordinary Combustion radius |
| Primary explosion falloff | Ordinary Combustion falloff |
| Initial Toxic Blight radius | 1.5 × ordinary Combustion radius (provisional) |
| Initial infection target limit | None |
| Toxic Blight falloff | None |
| Base duration | 5 seconds (provisional) |
| Tick interval | 0.5 seconds |
| Death transfer radius | Ordinary Poison spreading radius |
| Death transfer target limit | 1 per defeated infected enemy per ownership context |
| Transfer duration bonus | 0.5 seconds per eligible Poison stack (provisional) |
| Maximum contributing stack count | 6 |
| Maximum transferred duration | 8 seconds with current provisional values |
| Transfer generation limit | None for initial testing |
| Transfer DMG reduction or amplification | None |
| Same-context active infections per enemy | 1 |
| Dedicated internal cooldown | None |

---

## 4. Activation Requirements

Toxic Combustion activates automatically when six ordinary Fire stacks and an eligible completed Poisonous Strikes set coexist on the same enemy within the same responsible ownership context.

- Fire may complete against an enemy with existing Poisonous Strikes.
- Fire and Poison may complete through the same damage instance.
- Guaranteed status applications can fulfill the applicable requirements.
- Ordinary Poison spreading can establish an eligible completed Poison set.
- One player may supply both constituents, or different members of one party may supply them.
- Unrelated ownership contexts cannot combine their constituent statuses.
- No separate combination Status Chance roll is required.

See [[Status Application]], [[Status Combinations]], [[Fire]] and [[Poison]].

## 5. Activation Priority

Eligible combinations take priority over ordinary sixth-stack payoffs. Toxic Combustion's primary Fire explosion replaces the ordinary independent Combustion explosion.

Competing combinations follow established universal priority and eligibility rules. Reevaluate the available constituent properties after each activation. A constituent consumed by another combination cannot be reused unless explicitly preserved by that mechanic.

Explicit Toxic Combustion activation immunity prevents this combination from activating; it does not itself consume the constituents. Other eligible combinations or ordinary payoffs remain subject to their own rules.

The exact universal priority between competing elemental combinations remains part of the later system-wide resolution review.

## 6. Simultaneous Fire and Poison Completion

Process successful applications from the same damage instance before combination eligibility evaluation. Resolve the incoming completed Poison set against any existing completed Poisonous Strikes set before selecting the Poison reference for Toxic Combustion.

- A weaker incoming completed Poison set is rejected. Toxic Combustion references the stronger retained set, whose remaining duration and contributor eligibility are unchanged by the rejection.
- An equally strong or stronger completed Poison set replaces the existing set under ordinary Poison rules. Toxic Combustion references the incoming retained set, including its original contributions and applicable fresh completed duration.
- If no previous completed set exists, establish the eligible incoming Poisonous Strikes set normally.
- Toxic Combustion itself does not refresh Poisonous Strikes.

Example: existing completed Poison DMG = 10,000; incoming completion = 8,000. The 10,000 set supplies Toxic Blight's Poison component. If the incoming set instead contains 10,000 or 12,000, it replaces the previous set and supplies that component.

See [[Poison]] for completed-set retention and fixed-duration behavior.

## 7. Primary Fire Explosion

The primary explosion follows ordinary Combustion unless explicitly overridden:

- Uses the six contributing Fire stacks and eligible remembered propagated Heat on the primary enemy.
- Preserves applicable Physical and Magical contributions and their attribution.
- Uses ordinary Combustion explosion radius, distance falloff, targeting and obstruction rules.
- Uses the shared eligible Combustion critical result.
- Resolves actual DMG separately against each receiving enemy's defenses, resistance and Stability Barrier.
- Poison does not directly amplify the primary Fire explosion.

Toxic Combustion does not generate an additional ordinary Combustion explosion, new ordinary Combustion Burn, remembered Heat propagation, Fire stacks or Poison stacks through its infection.

## 8. Fire Consumption

Consume all six contributing ordinary Fire stacks, their stored Heat and eligible remembered propagated Heat on the primary enemy, within the activating ownership context.

- The combined Heat supplies the primary explosion and the flat Toxic Blight component.
- Existing ordinary Burn is not consumed or converted.
- Other ownership contexts retain their independent Fire properties.
- Existing surrounding Fire stacks, ordinary Heat and remembered propagated Heat remain unaffected.
- Immunity to actual Fire DMG does not itself prevent consumption or conversion of eligible stored Heat.

## 9. Poisonous Strikes Preservation and Reuse

Toxic Combustion does not consume, lock, reserve, refresh or extend the retained completed Poison set or its ordinary Poisonous Strikes effect.

Independently accumulating ordinary Poison stacks remain intact. The retained completed set remains available for repeated Toxic Combustion activations during its remaining lifetime and for other eligible Poison combinations. Any later combination consumes or preserves it according to that combination's individual rules.

No dedicated reuse limit or cooldown is established for initial testing.

## 10. Ordinary Poison DMG on the Triggering Hit

An eligible attack completing Toxic Combustion may still generate ordinary application-triggered current HP-based Poison DMG independently of the combination. Poisonous Strikes retains its ordinary functionality and current HP reference.

- Ordinary successful Poison application and contributor eligibility requirements remain applicable.
- The ordinary once-per-hit restriction remains applicable.
- Toxic Combustion activation does not itself provide an additional ordinary Poison HP DMG event.
- Non-damaging ordinary Poison spreading does not generate such a hit or its ordinary HP DMG.
- A completed Poison set generated through spreading nevertheless contributes its full calculated eligible HP DMG percentage to Toxic Blight, using its actually retained stored values.

See [[Poison]] for unresolved universal threshold-hit selection and ordinary critical calculation details.

## 11. Contributor Eligibility

A party member who contributed no retained Poison stacks may activate Toxic Combustion using the party's eligible completed Poison set. This does not grant that member ordinary Poisonous Strikes contributor-specific benefits.

Example: A supplies all six Poison stacks; B supplies all six Fire stacks. B can complete Toxic Combustion, while ordinary Poisonous Strikes eligibility remains with A under ordinary Poison rules.

---

## 12. Toxic Blight

Toxic Blight is an independent stack-free Poison DoT generated by Toxic Combustion.

- Flat Poison DMG plus maximum HP-based Poison DMG.
- Independent duration and tick schedule.
- Does not count toward Fire or Poison stack thresholds.
- Does not constitute ordinary Poison's application-triggered HP DMG.
- Can coexist with Burn, Poisonous Strikes, ordinary Poison stacks, ordinary Fire stacks and remembered Heat.
- Receiving Toxic Blight does not establish a new complete Toxic Combustion activation.
- Does not itself consume receiving enemy constituent statuses or generate World Stabilization.
- Does not prevent subsequent ordinary accumulation or eligible combinations.

## 13. Initial Infection Radius and Eligibility

**Toxic Blight Radius = Ordinary Combustion Radius × 1.5** (provisional).

Every eligible enemy within the infection radius can receive Toxic Blight, including the primary enemy. No initial target limit exists. Ordinary Combustion targeting and obstruction rules apply.

- Receiving enemies do not require Fire or Poison stacks.
- Stability Barriers do not inherently prevent infection.
- Enemies outside the explosion radius but within the infection radius receive Toxic Blight without immediate explosion DMG.
- Specific Toxic Blight Effect Immunity excludes the receiving enemy.
- Ordinary Poison Application Immunity and complete Poison DMG Resistance do not exclude the receiving enemy.

Illustration: with a 4 m ordinary explosion radius, the provisional infection radius is 6 m. The 4–6 m band receives infection only.

## 14. Conversion of Burn and Heat Propagation

Toxic Combustion replaces the new ordinary Combustion Burn and remembered Heat propagation with Toxic Blight.

The flat component references the hypothetical outgoing ordinary Combustion Burn DMG rate derived from eligible accumulated Heat, including eligible remembered Heat and the applicable shared Combustion critical result.

- Conversion references the incoming calculated Burn strength, not a stronger ordinary Burn already retained on the receiving enemy.
- Existing ordinary Burn is neither consumed nor converted.
- No new remembered Heat is established on surrounding enemies.
- Existing surrounding Heat is not harvested.
- Toxic Blight has no ordinary Combustion distance-based falloff.
- No hypothetical Burn timer is mutated by the conversion.

## 15. Flat Poison DMG Component

The flat component derives from Fire Heat through the ordinary Combustion Burn DMG rate, converted from Fire to Poison DMG.

It preserves applicable Physical/Magical proportions, stored critical properties and original Heat contributor attribution. Its stored offensive value is pre-mitigation.

## 16. Maximum HP-Based Poison DMG Component

The HP-based component derives from the eligible retained completed Poisonous Strikes set's calculated HP DMG percentage, including its stored offensive scaling and applicable stored critical properties.

The calculated ordinary per-eligible-hit percentage becomes the Toxic Blight HP-based DPS percentage. No ordinary application-triggered HP DMG event is required for conversion.

### HP Reference Conversion

- Ordinary Poisonous Strikes references current HP.
- Toxic Blight references maximum HP.
- The applicable calculated offensive percentage is transferred without inheriting the ordinary current HP reference.
- The independently preserved ordinary Poisonous Strikes remains unchanged.

Example: a completed set provides 2% current HP DMG per eligible hit. Toxic Blight provisionally converts it into 2% maximum HP DPS, or 1% maximum HP per 0.5-second tick.

Any separate conversion coefficient remains a future balancing matter.

The receiving enemy's current maximum HP determines the actual pre-mitigation HP-based component at each tick. The stored percentage remains unchanged.

## 17. Offensive Damage Calculation

Let F be the stored flat Poison DPS, P the stored maximum HP DPS fraction, H the receiving enemy's current maximum HP, and t the tick interval in seconds.

- **Combined pre-mitigation DPS = F + H × P**
- **Flat DMG per tick = F × t**
- **Maximum HP DMG per tick = H × P × t**
- **Total pre-mitigation DMG per tick = (F + H × P) × t**

Example: F = 200, P = 0.014, H = 10,000, t = 0.5. Flat tick = 100, HP-based tick = 70, total tick = 170. Ten ticks over five seconds produce 1,700 pre-mitigation DMG if the target properties remain unchanged.

The increased tick frequency does not independently increase DPS. All illustrative coefficients remain subject to balancing.

## 18. Damage Categories and Damage Type

Both Toxic Blight components are entirely Poison DMG, while retaining independent Physical and Magical distributions from their respective offensive origins.

| Component | Illustrative Physical share | Illustrative Magical share |
|---|---:|---:|
| Flat component from Heat | 60% | 40% |
| HP-based component from Poison | 25% | 75% |

The two origins remain separately recorded for attribution even when their actual DMG is aggregated for mitigation.

## 19. Damage Aggregation

Within a single Toxic Blight tick, aggregate the flat and maximum HP-based portions separately by Damage Category before applying the corresponding DEF.

Example:

| Component | Physical | Magical |
|---|---:|---:|
| Flat Poison | 300 | 200 |
| HP-based Poison | 100 | 400 |
| Aggregated Poison DMG | 400 | 600 |

Physical DEF applies to the aggregated Physical Poison component and Magical DEF to the aggregated Magical Poison component. Preserve individual contribution records and allocate actual mitigated DMG proportionally within each applicable category.

The aggregation and DEF calculation framework remains provisional until gameplay testing.

## 20. Independent Damage Events

Ordinary Burn and Toxic Blight remain separate damage events even if their ticks coincide. Different ownership contexts' infections remain independent. The immediate Fire explosion is also its own damage event.

Coincident timing does not itself justify aggregating independent status effects.

## 21. Critical Eligibility

The application completing the sixth Fire stack determines eligibility for the additional ordinary Combustion critical roll.

- If eligible, resolve the ordinary shared Combustion critical roll; the completing application need not itself have critically struck.
- If ineligible, skip the additional Combustion critical roll.
- Previously incorporated stored critical Heat remains preserved in either case.
- Do not reapply a stored critical multiplier solely because conversion or spreading occurs.

## 22. Critical Multiplier Separation

The eligible primary Combustion critical result affects the primary explosion and the flat Toxic Blight component derived from Heat. It does not independently multiply the HP-based component derived from Poisonous Strikes (accepted for now, Q218).

Toxic Blight performs no additional independent critical roll at application, on ticks, on reapplication comparison, or during death transfers. The HP-based component preserves the applicable stored critical properties of the retained Poison set.

The precise ordinary Poison critical scaling framework remains subject to its fundamental status review; this note does not introduce a new ordinary Poison critical formula.

## 23. Target-Side Mitigation

- Physical Poison DMG uses applicable Physical DEF; Magical Poison DMG uses applicable Magical DEF.
- Maximum HP-based DMG does not automatically bypass DEF or barriers.
- The Fire explosion uses Fire DMG Resistance.
- Both Toxic Blight components use Poison DMG Resistance, not Fire DMG Resistance.
- No mixed Fire–Poison resistance weighting applies to the converted infection.
- Current target DEF, DMG Resistance, vulnerability, maximum HP and barrier properties are evaluated on each applicable tick.
- Target mitigation does not reduce the stored offensive package that can subsequently transfer.

See [[Status Damage]], [[Status Resistance]] and [[Damage Calculation]].

## 24. Stability Barrier Interaction

Stability Barriers do not inherently prevent initial infection or death transfer. Both Toxic Blight DMG components interact with barriers normally and have no inherent penetration. Overflow follows ordinary barrier rules.

See [[Stability Barrier System]].

## 25. Poison Application Immunity

Ordinary Poison Application Immunity prevents corresponding ordinary Poison stack applications, including guaranteed ordinary spread applications. It does not prevent independent Toxic Blight infection or death transfer because Toxic Blight does not apply ordinary Poison stacks.

Existing ordinary Poison progression legitimately retained under immunity remains available for applicable targeting and duration evaluation.

## 26. Complete Poison DMG Resistance

Complete Poison DMG Resistance prevents actual applicable Toxic Blight DMG without preventing the infection, its stored properties, duration, ticking schedule or death-triggered transfer eligibility.

Such an enemy can carry and spread an infection if it dies while the infection remains eligible.

## 27. Toxic Blight Effect Immunity

Explicit Toxic Blight Effect Immunity prevents new infection through initial application or death transfer. Immune targets are skipped during transfer target selection.

This immunity does not inherently prevent Toxic Combustion activation. An immune primary enemy can still serve as the explosion center; eligible Fire properties are consumed, Poisonous Strikes is preserved, and other eligible enemies can receive Toxic Blight.

Explicit immunity to the entire Toxic Combustion activation is a separate restriction.

## 28. Temporary Effect Immunity

If an already infected enemy gains temporary Toxic Blight Effect Immunity:

- Retain the infection's stored offensive package.
- Continue its duration and tick schedule.
- Suppress actual Toxic Blight DMG and death-spreading eligibility while immune.
- Resume normal functionality if immunity ends before expiration.
- Do not automatically cleanse, refresh or restart the effect.

New infection applications are prevented while the specific immunity is active.

## 29. Invulnerability, Healing and Transformation

Invulnerability does not inherently prevent initial infection or death transfer. It prevents applicable actual DMG without pausing duration or tick scheduling, unless explicitly established otherwise.

Ordinary healing does not remove infection. Enemy transformation without death preserves existing statuses under the universal default and does not trigger death-exclusive spreading. Subsequent ticks use updated target-side properties. Specific enemy mechanics may override these defaults.

---

## 30. Initial Duration

Every initial infection uses the same base duration of five seconds (provisional), regardless of target distance, stored offensive strength, existing Poison stacks or Poisonous Strikes.

Only death-triggered transfers receive the stack-based duration bonus. Ordinary Poison DMG Resistance does not change either initial or transferred duration. Explicit duration resistance could be supported separately if introduced; no such modifier is currently required.

## 31. Independent Tick Schedule

Toxic Blight ticks every 0.5 seconds. A new infection schedules its first tick after one interval.

- Separate from ordinary Burn and independent ownership contexts.
- Successful reapplication preserves the existing tick schedule even when the entire offensive package is replaced. This is an explicit exception to universal completed DoT replacement timing.
- The next scheduled tick uses the retained offensive package after applicable reapplication resolution.
- A stronger or equally strong replacement coinciding with a tick supplies the incoming retained properties to that tick.
- A final scheduled tick at natural expiration resolves before expiration; a lethal final tick qualifies for spreading.
- Successful eligible reapplication at the expiration boundary takes priority over natural expiration under [[Status Duration]].

## 32. Strongest-Effect Retention

Each ownership context maintains at most one active Toxic Blight per enemy.

Compare complete offensive packages using **Comparison DPS = Stored Flat DPS + Current Target Maximum HP × Stored HP DPS Fraction**.

Include applicable stored critical properties. Exclude target DEF, resistance, vulnerability, barriers, remaining duration and remaining total lifetime DMG.

- Stronger incoming package: replace all stored offensive properties, category distributions and future contributor attribution.
- Equally strong incoming package: likewise replace the complete package.
- Weaker incoming package: retain the existing complete offensive package and future attribution.
- Never select the best flat and HP-based components independently from different infections.
- All successful direct reapplications follow the duration refreshing rule and preserve the existing tick schedule.

## 33. Dynamic Strength Comparison

Use the receiving enemy's current maximum HP at the moment of direct replacement, ownership merging or contested transfer comparison.

| Package | Flat DPS | HP DPS | Against 10,000 HP | Against 50,000 HP |
|---|---:|---:|---:|---:|
| A | 300 | 1% | 400 | 800 |
| B | 100 | 2% | 300 | 1,100 |

A is stronger against the first target; B is stronger against the second. Discarded packages are not remembered or restored if target maximum HP subsequently changes.

## 34. Duration Refreshing

**Resulting Duration = max(Current Remaining Duration, Incoming Duration)**

Applies to successful weaker, equal and stronger direct reapplications. A longer existing transferred duration is preserved, even if a new offensive package replaces the old one.

Example: transferred duration was 8 seconds; after 1 second, 7 seconds remain. A weaker incoming 5-second direct application preserves the stronger existing package and the 7-second remaining duration. An equal or stronger incoming application replaces the package but likewise preserves 7 seconds.

The older newest-application rule that could shorten an extended infection is superseded (Q235).

## 35. Ordinary Fire and Poison Applications

Ordinary Fire and Poison applications do not refresh, extend or increase the stored offensive properties of active Toxic Blight.

Receiving Poison stacks affect future transfer targeting and transferred duration, not the strength or duration of an existing infection. Subsequent Poisonous Strikes replacement or expiration does not retroactively alter Toxic Blight.

## 36. Ordinary Burn and Shared Fire Duration

Existing ordinary Burn remains active, and subsequent Burn can coexist with Toxic Blight. They retain their respective rules and timers.

- Toxic Combustion does not establish a new ordinary Combustion Burn.
- Surrounding enemies' shared Fire duration is not refreshed by Toxic Combustion; it does not propagate Fire status properties.
- On the primary enemy, ordinary Fire applications resolve their applicable shared-duration refresh normally. Toxic Combustion itself grants no additional Fire duration refresh.
- Existing Burn, ordinary Fire stacks and remembered Heat retain their ordinary shared Fire timer where applicable.

See [[Fire]].

---

## 37. Death-Triggered Spreading

A defeated enemy carrying eligible active Toxic Blight can transfer that infection to one eligible living enemy within the ordinary Poison spreading radius.

- Any eligible actual death cause can trigger transfer; Toxic Blight need not deal the killing blow.
- The source does not require ordinary Poison stacks or Poisonous Strikes.
- A lethal final Toxic Blight tick qualifies.
- An enemy killed by the initial Toxic Combustion explosion can qualify through the same activation's infection resolution.
- A cleansed, expired or Effect-Immune suppressed infection cannot spread.
- If no eligible receiver exists, the infection ends.

## 38. Transfer Target Eligibility

A receiving enemy must be alive, within the ordinary Poison spreading radius measured from the defeated enemy, and satisfy ordinary Poison targeting and obstruction rules.

Exclude enemies already carrying Toxic Blight from the originating ownership context, enemies reserved for another simultaneous transfer in that context, and enemies with specific Toxic Blight Effect Immunity.

- Zero Poison stacks remain eligible.
- Poisonous Strikes, ordinary Burn, Fire stacks and Stability Barriers do not disqualify an enemy.
- Ordinary Poison Application Immunity, Poison DMG Immunity and ordinary invulnerability do not inherently disqualify an enemy.
- Another ownership context's infection does not disqualify an enemy.
- An expired or cleansed infection can be reapplied when otherwise eligible.
- Death transfers do not refresh or strengthen an already active same-context infection.

## 39. Transfer Target Priority

Prioritize the highest relevant Poison stack count (six down to zero), then closest proximity to the defeated enemy. Only Poison progression within the originating ownership context counts.

An active retained Poisonous Strikes set counts as six. Independently accumulating Poison stacks are not added on top of it. An enemy with completed Poisonous Strikes and five accumulating stacks has priority six, not eleven.

Exact equal-distance/equal-stack target ties use deterministic internal ordering; the exact internal identifier ordering remains an implementation detail.

## 40. Transferred Duration

**Transferred Duration = Base Duration + Eligible Receiving Poison Stack Count × Bonus per Stack**

Current provisional values: base 5 seconds, bonus 0.5 seconds, maximum contributing count 6.

| Receiving Poison stacks | Fresh transferred duration |
|---:|---:|
| 0 | 5.0s |
| 1 | 5.5s |
| 2 | 6.0s |
| 3 | 6.5s |
| 4 | 7.0s |
| 5 | 7.5s |
| 6 | 8.0s |

Use the receiving target's applicable stack count at transfer, after applicable ordinary Poison spreading. The source infection's original and remaining durations are irrelevant. Subsequent Poison applications or expiration do not change the established duration.

A newly transferred infection establishes its own fresh tick schedule.

## 41. Transferred Offensive Properties

Preserve the complete retained flat DPS, HP DPS percentage, Damage Category distributions, applicable critical properties and original contributor attribution from the defeated infected enemy.

Recalculate actual HP-based DMG and mitigation using the receiving enemy's current properties. Calculate a fresh receiving duration.

No transfer-specific damage reduction, damage falloff, damage amplification or additional critical roll applies. Receiving Poison stacks and Fire Heat do not increase the transferred offensive package. Receiving Poison stack contributors do not automatically acquire its attribution.

Example: an infection with 300 flat DPS and 1% HP DPS transfers unchanged. At 10,000 maximum HP its potential DPS is 400; at 50,000 maximum HP it is 800. The offensive package is identical.

## 42. Repeated Infection Generations

Unlimited successive death transfers are permitted for initial testing. Each transfer independently checks its requirements, determines its target, and establishes fresh duration while preserving the complete offensive package.

A → B → C → D can continue while eligible enemies die before infection expiration. Previously infected enemies can receive infection again after removal or expiration.

One dying source produces at most one transfer per ownership context; death transfer alone does not multiply the number of active infections. No dedicated generation cooldown or maximum generation count currently applies.

## 43. Ordinary Poison Spreading Independence

An enemy dying with both eligible Poisonous Strikes and Toxic Blight can trigger both spreading mechanics.

Ordinary Poison spreading follows [[Poison]]: up to three eligible nearby enemies, three guaranteed ordinary Poison applications per receiver, proximity priority, applicable stored-value and attribution transfer, and threshold resolution. It does not itself deal ordinary current HP DMG.

Toxic Blight transfer instead applies one independent infection, prioritizes relevant Poison stack count then proximity, and preserves its complete stored offensive package without applying ordinary Poison stacks.

Neither spreading mechanic consumes or replaces the other.

## 44. Ordinary Poison Spreading Priority

Resolve applicable ordinary Poison spreading and resulting status thresholds before selecting Toxic Blight transfer targets. Newly spread Poison stacks can affect targeting and transferred duration.

Example: B has 2 stacks, C has 1, D has 0 and already carries Toxic Blight, E has 4. Ordinary spread grants 3 stacks to B, C and D. B now has 5, C has 4, D has 3 but is excluded, E has 4. B receives Toxic Blight for the provisional 7.5 seconds.

Spread-generated completed Poison sets retain normal combination eligibility. Resulting combinations resolve according to applicable rules before infection targeting.

## 45. Lethal Initial Explosion

Determine eligible initial infection targets as part of the complete Toxic Combustion activation. Finish applicable initial infection applications and retention before resolving death-triggered Toxic Blight transfers arising from the primary explosion.

Preserve eligible infection information for enemies killed by the explosion, even though they will not remain living infected entities. This does not permit targeting deceased enemies as transfer recipients.

If a dying enemy already carried same-context Toxic Blight, compare the incoming package against the existing infection using ordinary strongest-effect retention. Its single death transfer references the retained complete package. Equal incoming strength replaces; weaker incoming strength does not replace.

An enemy immune to Toxic Blight cannot acquire spreading eligibility through the lethal initial explosion solely because it was in range.

Example: A dies in the explosion; B and C survive and receive initial Toxic Blight; D lies outside the initial radius but within A's death spreading radius. A skips B and C and can transfer to D.

## 46. Simultaneous Deaths and Coordinated Transfers

Within one originating ownership context, coordinate simultaneous death transfers to avoid selecting an already infected or reserved target.

If multiple dying sources select the same eligible receiver, prioritize the infection with the highest potential pre-mitigation DPS against that contested receiver using its current maximum HP. For an exact strength tie, use deterministic internal source entity order.

Other sources reevaluate eligible receivers while preserving Poison stack count priority and proximity priority. Each successful transfer independently determines duration. Unmatched transfers end. Different ownership contexts coordinate independently and may select the same enemy.

The exact implementation of conflict resolution across complex overlapping candidate sets remains subject to deterministic event-system implementation, preserving these established priorities.

## 47. Simultaneous Ordinary Poison and Toxic Blight Death Events

For enemies defeated during the same AoE damage event:

1. Resolve applicable damage and identify defeated enemies.
2. Preserve their eligible death-triggered properties, including initial infection retention where applicable.
3. Remove naturally expired infections from surviving enemies after applicable final ticks and successful expiration-boundary reapplications.
4. Resolve all applicable ordinary Poison spreading events for the defeated group.
5. Resolve resulting status thresholds and eligible combinations.
6. Determine Toxic Blight receiving targets using the resulting Poison progression.
7. Coordinate and resolve eligible Toxic Blight transfers.

Do not select Toxic Blight recipients before other ordinary Poison spreading events from the same defeated group have resolved. Newly expired infections on surviving enemies can be reinfected. Detailed universal scheduling of recursively generated deaths remains an implementation concern; the ordinary-Poison-before-Blight ordering must be preserved.

## 48. Natural Expiration

Natural expiration removes Toxic Blight, its stored offensive properties and its spreading eligibility. It does not generate damage bursts, new stacks, new infection or constituent removal.

An applicable final tick at expiration resolves first. If lethal, retain the death transfer eligibility. If nonlethal, remove the expired infection unless a successful eligible direct reapplication preserves it.

---

## 49. Poison Cleansing

Toxic Blight is removable through applicable Poison cleansing, not ordinary Fire cleansing. Ordinary Poison cleanse affects the infection and the applicable ordinary Poison progression according to [[Poison]] and [[Status Cleansing]].

- With ordinary accumulating Poison only, remove Toxic Blight and the applicable number of oldest ordinary Poison stacks through FIFO (one for a standard one-stack cleanse), preserving surviving stored values and ordinary duration.
- With Poisonous Strikes, remove Toxic Blight and resolve the ordinary completed Poison cleansing behavior when that cleanse affects the completed effect.
- With no ordinary Poison progression, remove Toxic Blight without inventing constituent restoration.
- Cleansing does not trigger infection transfer or remove infections already established on other enemies.
- Eligible future applications can establish a new infection.

## 50. Completed Poison Cleansing and Ordinary Pool Restoration

When an applicable cleanse ends Poisonous Strikes, discard its three oldest remembered constituent stacks through FIFO. If an independently accumulating ordinary pool exists, compare the three surviving remembered stacks with its ordinary stacks and retain the three strongest eligible stacks in one restored ordinary pool. Restart the applicable ordinary default duration under [[Poison]].

Toxic Blight does not introduce a second ordinary stack-removal operation after this completed-set restoration, nor restore consumed Fire stacks or Heat.

## 51. Targeted and Complete Cleansing

If explicitly Toxic Blight-specific cleansing is introduced, it can remove only Toxic Blight while preserving ordinary Poison stacks and Poisonous Strikes. Such a cleansing ability is not required by the current design (Q229).

Complete applicable entity cleansing follows [[Status Cleansing]] and overrides constituent restoration where established. Cleansing across independent ownership contexts follows the universal rules unless the cleansing mechanic explicitly limits its scope.

---

## 52. Ownership

Toxic Blight is independently maintained by each party or solo ownership context.

- One retained infection per enemy per context.
- Independent context damage, duration, tick timers, retention comparisons and transfers.
- Only the originating context's Poison progression determines transfer priority and duration.
- Different contexts can infect the same enemy simultaneously.
- No enemy-wide physical combination ownership limit or physical participation restriction applies to Toxic Blight as an elemental combination effect.

## 53. Ownership Merging

If ownership contexts merge while possessing separate Toxic Blight effects on one enemy, retain the stronger complete infection using current receiving maximum HP in the DPS comparison. Equal strength prioritizes the newer instance.

The surviving instance preserves its own remaining duration, tick schedule, complete offensive package and original attribution. Merging does not refresh, reactivate, generate additional infection or combine the offensive components.

Future autonomous interactions reference the applicable merged ownership context under [[Status Ownership]].

## 54. Leaving a Party and Party Disbanding

Leaving a party does not transfer previously established Toxic Blight or its attribution to the player's new context.

Existing infections can continue autonomously after the originating party disbands. Subsequent transfer priority and duration reference only Poison progression remaining within that disbanded ownership context, not the former members' new independent pools. Ordinary autonomous Poison spreading remains governed by its own rules.

Former party members cannot manually maintain the disbanded pool with new ordinary applications. Original contributor attribution remains preserved.

## 55. Contributor Death and Absence

Contributor death does not cancel established Toxic Blight or prevent its autonomous transfer. Durations and ticks continue normally and stored offensive records remain intact.

Contributor disconnection and area departure follow applicable established status persistence and entity lifecycle rules. No originating player needs to remain alive for an eligible transfer.

## 56. Component-Specific Attribution

For now, preserve component-specific original attribution (Q221):

- Primary Fire explosion: original Heat contributors.
- Flat Toxic Blight component: original Heat contributors.
- Maximum HP Toxic Blight component: retained completed Poison set contributors.

Example: A supplies all Poison; B supplies all Heat. B receives applicable actual Fire explosion and flat infection damage attribution; A receives applicable actual HP-based infection damage attribution. With multiple contributors, distribute proportionally according to the applicable stored records and category-specific actual mitigation.

This distinction does not grant ordinary Poisonous Strikes eligibility to noncontributors. The combination-triggering player does not automatically receive all damage credit.

## 57. Replacement and Transfer Attribution

- Stronger or equal direct replacement updates future attribution to the retained incoming package.
- Weaker direct application preserves existing future attribution even if it refreshes duration.
- Death transfers preserve original component attribution; receiving ordinary Poison contributors do not automatically gain infection credit.
- Ownership merging preserves attribution of the retained complete instance.
- Previously earned actual DMG, aggro and participation credit remain unchanged.

Actual HP and barrier damage contribute under applicable universal participation rules. No separate physical combination participation registration is created by infection transfer. Final participation weighting and exact allocation remain subject to [[Participation and Loot]], [[Targeting and Aggro]] and [[Status Damage]] review.

## 58. General Damage and Application Restrictions

Toxic Blight does not automatically generate ordinary Status Chance rolls, additional Fire/Poison stacks, general on-hit effects, Life Steal, Stability recovery, remembered Heat or additional combination activations.

Its explicitly established death transfer is independent of ordinary attack-hit application. Initial infection and transfer require eligible targets, not a new ordinary Poison Status Chance roll.

No dedicated internal cooldown or additional World Stabilization restriction is established for this infection. Any separate restrictions from other active mechanics remain applicable to their respective actions.

---

## 59. Lifecycle Summary

1. Six Fire stacks + eligible retained completed Poison set.
2. Resolve applicable retention and combination eligibility.
3. Establish offensive package and eligible shared Combustion critical result.
4. Consume contributing Fire properties; preserve Poisonous Strikes.
5. Resolve primary Fire explosion and initial Toxic Blight applications, including lethal-target eligibility and retention.
6. Toxic Blight ticks independently using stored offensive properties and current receiving target mitigation.
7. On eligible death, resolve ordinary Poison spreading first, then coordinated Toxic Blight transfer with fresh stack-scaled duration.
8. Natural expiration or applicable cleansing ends the infection without additional spreading.

Direct reapplication uses strongest complete offensive package retention, longest-duration refreshing and the existing tick schedule.

## 60. Comprehensive Example

Enemy A has six Fire stacks, eligible remembered Heat and a retained Poisonous Strikes set providing 1% current HP DMG per eligible hit.

Assume the calculated ordinary outgoing Combustion Burn would provide 300 DPS.

Toxic Combustion consumes contributing Fire properties, deals ordinary Fire explosion DMG, preserves Poisonous Strikes and applies Toxic Blight within the provisional 1.5× infection radius. It generates neither ordinary Combustion Burn nor remembered Heat propagation.

Every eligible initial target receives 300 flat Poison DPS plus 1% maximum HP DPS for the provisional five seconds. Each half-second tick contains 150 flat Poison DMG and 0.5% target maximum HP DMG before mitigation.

Enemy B dies while infected. After applicable ordinary Poison spreading, nearby candidates are:

| Enemy | Relevant Poison stacks | Same-context Toxic Blight |
|---|---:|---|
| C | 6 | Yes — excluded |
| D | 5 | No |
| E | 3 | No |
| F | 0 | No |

D receives the unchanged offensive package for 7.5 seconds. A weaker direct reapplication after one second preserves the existing package and the longer 6.5-second remaining duration. If D dies while eligible, it can transfer the infection again.

All numerical damage values are illustrative and exclude mitigation.

## 61. Superseded Mechanics

The following do not belong to the current design:

- Conventional ordinary Poison DoT inheritance or spreading 50% of a fully stacked Poison DoT.
- Consuming, removing or refreshing Poisonous Strikes through Toxic Combustion.
- Applying three guaranteed Poison stacks through Toxic Blight itself.
- Converting all potential Burn ticks into immediate HP-based explosion damage.
- Generating ordinary Combustion Burn or remembered Heat propagation alongside Toxic Blight.
- Replacing existing ordinary Burn with Toxic Blight or preventing their coexistence.
- Prioritizing the fewest or zero Poison stacks for death transfer.
- Increasing transferred strength through receiving Poison stacks or successive generations.
- Refreshing Toxic Blight through ordinary Fire or Poison applications.
- Mixed Fire–Poison resistance weighting for infection.
- Independent Toxic Blight critical rolls.
- Globally shared infection ownership across unrelated parties.
- Rejecting equal-strength incoming offensive packages solely because their strength is equal.
- Shortening existing extended infection duration through direct reapplication.
- Ordinary FIFO replacement for incoming stack retention; FIFO remains applicable to established cleansing reduction.

## 62. Remaining Balancing Questions

- Ordinary Combustion Burn scaling and Poisonous Strikes HP percentage scaling.
- Potential separate HP percentage conversion coefficient.
- Critical scaling, including provisional separation of component multipliers.
- Maximum HP-based performance against elites, bosses and high-HP enemies.
- General Damage Category aggregation, DEF and barrier mitigation formulas.
- Initial radius multiplier, base duration, transfer duration bonus, spreading radius and tick rounding.
- Independent ownership scaling, repeated use of a retained Poison set and unlimited transfer generations.
- Component-specific contribution attribution and external participation weighting.

No new numerical restriction is established merely to address these balancing concerns.

## 63. Remaining Implementation and Synchronization Questions

- Universal competing elemental combination priority and deterministic internal tie ordering.
- Exact processing of recursively generated death events and complex simultaneous target conflicts while preserving established Toxic Blight priority.
- General Poison threshold-hit and critical resolution details.
- General status persistence, immunity and external entity lifecycle integration.
- Damage rounding, mixed category aggregation, stored contributor records and performance.
- External gameplay system synchronization and central Status navigation update during the later audit.

## 64. Visual Representation

Toxic Blight should be distinguishable from ordinary Burn and ordinary Poison progression.

Possible visual directions: poison-colored combustion flames, persistent toxic particles, distinct status indicator, recognizable death-transfer feedback and duration feedback. The initial wider infection radius and the distinction between immediate Fire explosion and persistent Poison infection should be readable.

Exact visuals, audio and damage number presentation remain undecided. See [[Status Visuals]].

## 65. Design Status

The individual mechanical review is complete through Q240. Current individual decisions supersede contradictory older documentation; universal default rules remain applicable unless an individual exception is explicitly established here.

Q218 and Q221 are accepted for now; Q229 supports targeted cleansing only if introduced. Numerical balancing, universal event ordering, final damage/DEF calculations, implementation, external synchronization and presentation remain open. No repository restructuring is required by this note.

---

## Related Notes

### Fundamental Statuses

- [[Fire]]
- [[Poison]]
- [[Ice]]
- [[Lightning]]

### Core Mechanics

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

### Related Combinations

- [[Cold Combustion]]
- [[Arc Combustion]]
- [[Venomous Stasis]]
- [[Synaptic Overload]]

### External Systems

- [[Damage Calculation]]
- [[Critical Hits]]
- [[Stability Barrier System]]
- [[Normal Attacks]]
- [[Party]]
- [[Multiplayer]]
- [[Participation and Loot]]
- [[Targeting and Aggro]]

### Development

- [[Status]]
- [[Status Consolidation]]
- [[Status Balancing]]
- [[Status Visuals]]
