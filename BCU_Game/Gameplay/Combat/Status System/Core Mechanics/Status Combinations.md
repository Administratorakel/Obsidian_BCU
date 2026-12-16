# Status Combinations

## Overview

Status combinations occur automatically when compatible statuses fulfill their activation requirements. They introduce specialized combat mechanics beyond ordinary constituent effects.

- Solo players and parties independently prepare their required constituents.
- Elemental combinations remain ownership-context-specific.
- Physical combinations are shared enemy-wide conditions, limited to one active combination per originating physical family.
- Combination eligibility, retained contributions, actual DMG attribution and participation credit are distinct.
- Individual combination mechanics govern explicit exceptions; outdated universal descriptions are not intentional exceptions.

See [[Status]], [[Status Application]], [[Status Ownership]] and [[Status Stacking]].

---

## 1. Combination Families

There are six elemental combinations (two compatible elemental statuses) and twelve physical combinations (one completed physical set and one compatible elemental status). Physical statuses cannot combine directly with other physical statuses. Otherworldly statuses are currently excluded. Natural status synergies are not combinations.

## 2. Elemental Combination Overview

| First Element | Second Element | Combination |
|---|---|---|
| Fire | Ice | [[Cold Combustion]] |
| Fire | Lightning | [[Arc Combustion]] |
| Fire | Poison | [[Toxic Combustion]] |
| Ice | Lightning | [[Shattering Voltage]] |
| Ice | Poison | [[Venomous Stasis]] |
| Lightning | Poison | [[Synaptic Overload]] |

Individual notes establish exact activation, consumption and effects.

## 3. Physical Combination Overview

| Physical Status | Fire | Ice | Lightning | Poison |
|---|---|---|---|---|
| Slash | [[Cauterization]] | [[Frozen Wounds]] | [[Conductive Wounds]] | [[Viral Wounds]] |
| Impact | [[Thermal Fracture]] | [[Shatter]] | [[Disruption]] | [[Corrosion]] |
| Puncture | [[Internal Combustion]] | [[Frost Penetration]] | [[Short Circuit]] | [[Toxic Infiltration]] |

## 4. Physical Combination Requirements

| Physical Status | Completed Primary State | Secondary Requirement |
|---|---|---|
| [[Slash]] | Laceration | Six secondary Slash stacks |
| [[Impact]] | Fracture (0) or higher | Six secondary Impact stacks |
| [[Puncture]] | Breach | Six secondary Puncture stacks |

Either completed physical pool can qualify. Both required constituents must originate in the same eligible solo or party context. Incomplete pools cannot independently supply a completed set. Fracture enhancement is not required for completion. Secondary sets provide no ordinary effects but can supply a combination even while primary is incomplete after valid primary consumption. The individual combination establishes the elemental requirement and additional restrictions.

## 5. Elemental Combination Requirements

Both elemental constituents must belong to the same eligible context. Independent parties cannot borrow each other's preparation. Individual combinations define required completed sets, sixth-stack thresholds or active effects, including any permitted preservation or conversion. Completion order may affect resolution through the universal priority rules. Do not assume all elemental effects are consumed identically.

## 6. Automatic Combination Activation

Players do not manually select or prevent eligible combinations. Attacks, abilities, status choices and party coordination influence preparation. All eighteen combinations are available to solo players and parties; a single player may supply both constituents, and no universal minimum distinct contributor count exists. Individual restrictions still apply.

## 7. Combination Activation Checks

Evaluate all relevant prepared combinations within the affected ownership context upon successful applications, completion of physical or elemental sets, explicitly generated applications, spreading and other defined events. Immediately reevaluate when applicable World Stabilization ends or an active combination expires and removes a restriction; no further application is required. After cleansing, evaluate only after the entire cleansing event resolves.

Process all successful applications belonging to one hit before selecting competing combinations. Arbitrary internal Damage Type iteration must not decide priority. Record completion events, defer competing ordinary sixth-stack payoffs until combination priority is resolved, and apply individual timing rules. Do not replay a previously resolved ordinary payoff merely because a prepared set becomes eligible later.

See [[Status Application]], [[Status Duration]] and [[Status Cleansing]].

## 8. Combination Activation Conditions

Check compatible constituents, required completion states, common eligible context, enemy-wide physical family availability, combination-specific progression or maintenance eligibility, applicable stabilization, immunity and explicit restrictions. Check both elemental and physical candidates. Blocked candidates do not consume prepared sets solely because they are blocked. Other eligible candidates remain available. Distinguish application immunity from combination immunity and effect immunity.

## 9. Combination Priority

### Universal hierarchy

1. New combinations and genuine combination progression (equal priority).
2. Combination maintenance, including permitted duration refreshes and retained-value improvements without genuine progression.
3. Ordinary sixth-stack payoffs when no eligible higher-priority combination takes precedence over the same resources.

Elemental and physical combinations have equal standing within a tier. Neither family automatically outranks the other. Progression must genuinely advance the individually defined progression state, not merely increase a stored offensive value. For Viral Wounds, adding a Viral Stack or replacing an eligible detached stack is progression; improving an existing attached stack or refreshing attached durations is maintenance.

### Competing completed sets

When eligible candidates of the same tier compete for a completed set, select the candidate with the oldest eligible completed partner set. This applies to physical-versus-physical, elemental-versus-elemental and elemental-versus-physical competition. When both physical pools can supply the same combination, select primary before secondary; do not use secondary's age to bypass this rule.

Completion timestamps are independent of individual stack application timestamps and duration timers. Replacement and refreshing do not change a still-complete pool's completion timestamp. Losing and regaining completion creates a new timestamp. Fracture (0) establishes primary completion; further enhancement does not change it. Primary and secondary completion records are independent.

### Exact ties

If competing candidates share the same priority and relevant completion timestamps, select randomly among the genuinely tied eligible candidates. Do not compare stored DMG or use fixed internal status order as a universal tie breaker.

## 10. Simultaneous Combination Activation

Resolve eligible combinations sequentially. After each activation, reevaluate available constituents, current progression, restrictions and remaining candidates. Continue until no eligible combination remains, then resolve applicable outstanding ordinary payoffs. No completed set may be consumed twice. Nonconsuming effects explicitly defined in individual notes do not authorize duplicating consumed sets. Disjoint candidates can both resolve if still eligible. Individual mechanics governing simultaneous elemental resolution must be reconciled with this universal hierarchy; do not silently override it with legacy ordering.

## 11. Combination Consumption

Individual combinations determine consumption, preservation, conversion, suspension of ordinary progression or decay, and specialized progression. Consume only eligible constituents of the activating context; other independent pools remain separate.

### Primary and secondary physical sets

- If both qualify for the same combination, consume primary first.
- Primary consumption incorporates or removes active ordinary effects as individually defined. For Fracture, include current enhancement records and their applicable effects.
- Primary consumption does not discard surviving secondary storage, its timer or completion timestamp.
- A secondary set is effectless before consumption. Its use does not weaken or consume existing primary effects or Fracture enhancement.
- After primary consumption, new applications rebuild primary first. They cannot replenish or refresh secondary until primary is full and a later application reaches overflow.
- A completed secondary set remains eligible while primary rebuilds, subject to all combination restrictions.
- Natural decay or cleansing that reduces a completed primary pool below six discards secondary; valid combination consumption is an explicit exception.

### Example

A context has six primary Slash, six secondary Slash and six Poison. An eligible Viral Wounds activation consumes primary Slash and Poison. The surviving secondary retains its duration and completion timestamp. If primary later contains two Slash and Poison completes again before secondary loses completion, an eligible further Viral activation may consume secondary without consuming those two primary Slash stacks.

### Retained records

Maintain sufficient original constituent storage, group and individual attribution, category, applicable critical properties, intrinsic values and timing information for individual effects and cleansing. Preserve separately recorded converted values where required. Do not assume original active status effects remain independently active after incorporation.

See [[Status Stacking]], [[Status Duration]] and [[Status Cleansing]].

## 12. Combination Damage Classification

Physical components remain physical and magical components remain magical unless explicitly converted. No new ordinary Damage Category roll occurs solely on activation. Converted Damage Types reference applicable resulting resistance. Newly generated DMG must define category and type. Applicable critical properties must not be applied twice. Calculations may reference stored offensive values while actual DMG dynamically references receiving enemy defenses. See [[Status Damage]].

## 13. Elemental Combination Ownership

Independent solo players and parties can maintain separate eligible instances of an elemental combination. Each retains its own stored values, duration, attribution and progression. One context does not ordinarily refresh another context's instance. Independent damage instances can resolve separately; enemy-wide debuffs and crowd control follow universal aggregation. See [[Status Ownership]], [[Status Damage]] and [[Status Resistance]].

## 14. Physical Combination Ownership

Physical combinations are shared enemy-wide conditions, not exclusive party-owned packages. Each enemy may have one active Slash combination, one active Impact combination and one active Puncture combination, subject to individual restrictions. Different combinations of the same physical family cannot coexist on that enemy. Different families and eligible elemental combinations may coexist. Independent groups may contribute to an existing eligible condition without creating a duplicate or transferring exclusive ownership. Earlier notes describing four simultaneous Slash combinations are superseded; reconcile remaining individual notes during their review.

## 15. Physical Combination Family Limits

The limit is enemy-wide and applies separately to Slash, Impact and Puncture. A different combination from an occupied family cannot activate merely because another party prepared it. Prepared sets may remain available under ordinary retention rules. Contributions to the existing combination must satisfy its own progression or maintenance requirements. Elemental combinations do not occupy physical family slots. Party membership changes do not create an additional physical family slot or duplicate an enemy-wide condition.

## 16. Physical Combination Records

Maintain the enemy-wide instance identity, retained constituent records, original individual contributors, applicable contributing group identities, active progression and timers, and any individual registration records. Separate actual DMG attribution from historical participation credit and personal benefit eligibility. A group can earn participation without having retained offensive values. Viral registration is a distinct individual mechanic, not universal exclusive ownership.

## 17. Initial Physical Combination Activation

When the corresponding physical family is available and all requirements are met, create the enemy-wide condition. Establish initial retained values, attribution, duration, progression, registration where applicable, and personal benefits as individually specified. Occupy the corresponding family slot. Initial activation is a tier-one candidate. Do not treat the activating group as exclusive owner.

## 18. Cross-Party Combination Contributions

Eligible independent contexts can contribute to an existing shared physical condition under its individual rules. Some combinations accept direct constituent improvements, while others require independently completed sets. Route an incoming contribution according to the particular combination; do not duplicate a contribution as ordinary accumulation when the individual mechanic routes it exclusively into incorporated storage. Contribution may advance progression, improve retained values, refresh permitted durations or earn credit; none of these universally implies whole-package replacement or ownership transfer. Fixed-duration effects remain fixed unless explicitly permitted otherwise.

## 19. Weaker Combination Contributions

Weaker or equal incoming individual values cannot replace strictly stronger or equal retained constituent records under universal individual comparison. Individual mechanics determine whether an otherwise successful contribution is consumed, rejected, routed into another eligible pool, or refreshes a permitted duration. Do not universally consume sets, refresh a combination, grant personal buffs or register participation solely because a weaker contribution was offered. Retained values and attribution remain unchanged unless an individually allowed change resolves. Previously earned credit is preserved.

## 20. Stronger & Equal Combination Contributions

Where constituent improvement is allowed, compare eligible individual records by stored offensive DMG including applicable stored critical properties. Replace only when strictly stronger; FIFO selects the oldest among equally weak retained candidates. Equal incoming records do not replace existing individual records. Each replacement retains the incoming record's own category, properties, timestamp and attribution. Do not universally replace the whole combination, transfer ownership, reset duration, reroll critical properties or reset progression. Specialized combination-level comparisons and Viral Stack replacement follow their own documented mechanics; the individual stack criterion does not automatically redefine every composite strength metric.

## 21. Combination Strength Comparison

Distinguish individual constituent replacement from completed-set and combination-level comparisons. Individual stack strength uses stored offensive DMG alone, including applicable stored critical properties, unless explicitly excepted. Combination-level metrics may include explicitly established stored values or specialized effect strengths. Dynamic target DEF, vulnerability, resistance and Barrier capacity do not ordinarily determine stored-strength priority. Do not use any strength metric to break universal exact combination priority ties. See [[Status Stacking]] and [[Status Damage]].

## 22. Combination Duration Refreshing

Where refreshing is allowed: **Resulting Duration = max(Current Remaining Duration, Incoming Default Duration)**, unless an individual formula specifies otherwise. Shorter incoming duration cannot shorten a timer under this rule. Improvement and refreshing are distinct; fixed-duration combinations do not gain universal cross-party refreshing. Ordinary maintenance does not automatically reset extension counters or critical properties. Viral Wounds uses its explicitly shared attached timer and independent detached timers; successful eligible activation refreshes attached stacks only. See [[Status Duration]].

## 23. Combination Duration Extensions

No mandatory universal extension formula exists. Individual combinations determine qualifying events, extension values, limits and diminishing returns. Independent extension mechanics maintain separate counters where relevant. Ending an effect ends its counters; an actual individually defined replacement may reset counters if specified. Ordinary refreshes and constituent improvements do not inherently reset progression.

## 24. Combination Participation Restrictions

There is no universal once-per-party contribution prohibition for active shared physical combinations. Individual conditions define registration, eligibility and repeat contributions. Do not automatically impose personal restrictions on new or departing party members. Viral Wounds expressly allows one attached Viral Stack per group or solo context, repeat eligible maintenance, and irreversible detachment upon group dissolution or solo joining a group. Existing attached registration survives ordinary membership changes. Detached stacks cannot refresh; replacement, expiry or cleansing releases applicable registrations according to [[Viral Wounds]]. Other individual restrictions remain separately documented.

## 25. Combination Participation Credit

Successful contributions may grant applicable participation credit independent of retained actual DMG attribution. Submitted stored DMG can inform proportional participation weighting where established; exact weighting remains undecided. Replacing retained values does not erase previously recorded DMG or credit. Future actual DMG follows retained contributor records; amplification attribution follows the individual damage mechanics. See [[Participation and Loot]] and [[Status Ownership]].

## 26. Contributor-Specific Benefits

Enemy-wide effects do not automatically grant personal benefits to all attackers or every party member. Individual combinations define beneficiaries, contribution conditions, duration and persistence. Joining a party does not automatically grant an existing personal benefit. Weaker contributions grant benefits only if explicitly eligible. Enemy-side effects may benefit independent attackers while personal effects remain restricted.

## 27. Combination Resistance & Immunity

Ordinary combination activation requires no additional universal Status Chance roll. Constituent applications already resolve applicable chance resistance. Actual DMG, effect immunity and crowd-control resistance continue to apply. Explicit combination immunity is supported but not intended as a regular mechanic; prevented activation leaves required sets unconsumed unless specifically excepted. Individual combinations determine resistance inheritance and conversion. See [[Status Resistance]].

## 28. Combination Effects Across Parties

Applicable enemy-side vulnerability, DEF reduction, status amplification and crowd control can benefit independent parties. Identical sources follow strongest-value aggregation and different compatible sources stack additively by default; categories are evaluated separately. Individual exceptions govern specialized effects. Personal buffs remain restricted to eligible beneficiaries. See [[Status Damage]], [[Status Resistance]] and [[Status Ownership]].

## 29. Combination Effects on Triggering Hits

Resolve successful status applications and eligible combination activation before final triggering-hit DMG calculation where applicable. Newly generated DEF reduction or vulnerability may affect that hit. Stored offensive values remain independent of target-side modifiers; avoid recursive self-amplification. Instantaneous combination damage and specialized threshold effects use their individual processing sequences, consistent with the universal priority hierarchy. See [[Status Application]] and [[Status Damage]].

## 30. Combination Chains

Explicitly generated applications can contribute to ordinary buildup, enhanced states, elemental thresholds and further combinations. Ordinary combination DMG does not automatically roll additional status applications. Recursive effects require explicit permission. Reevaluate each resulting event under the same eligibility, priority, consumption and stabilization rules; no consumed set may be reused. See [[Status Spreading]].

## 31. Guaranteed Combination Activation

Specialized mechanics may guarantee activation only where individually defined. Guaranteed activation does not inherently bypass family occupancy, individual participation requirements, stabilization or immunity. The originating mechanic must specify which ordinary constituent requirements it bypasses or replaces. No universal guaranteed player activation mechanic is established.

## 32. Preparing Additional Combinations

Ordinary buildup can continue while another combination is active unless an individual routing or restriction prevents it. Prepared sets retain ordinary effects only where applicable; secondary pools remain effectless. Occupied physical family slots and stabilization can block activation without automatically consuming prepared sets. Immediately reevaluate on restriction expiry or removal of a blocking combination, including when no new application occurs. Reevaluate after the complete cleansing event rather than between its substeps. See [[World Stabilization]] and [[Status Duration]].

## 33. Combination Expiration

Natural expiration ends or transitions active effects according to individual mechanics, removes applicable retained records, and releases the family slot when the blocking condition actually ends. Resolve expiration-triggered effects and applicable enemy-wide physical family World Stabilization before evaluating newly eligible candidates. Individual combinations define the timing relative to active and lingering phases; stabilization need not begin only after every phase ends. Elemental combinations do not ordinarily trigger physical stabilization. Do not assume ordinary constituent restoration on expiration. See [[World Stabilization]] and [[Status Duration]].

## 34. Combination Cleansing

Resolve cleansing in full before reevaluating combinations. Cleansing does not create new World Stabilization and cannot remove existing restrictions. Preserve past actual DMG and participation credit. Full removal releases the occupied family slot when no blocking effect remains.

### Proportional constituent reconstruction

For physical combinations using the revised general framework, reference current retained constituent storage (including improvements), attribute to each currently contributing group, retain 50% of each group's applicable stored value per contributed constituent, and distribute evenly over three ordinary reconstructed stacks. Each reconstructed stack receives the applicable group-specific total divided by six. Preserve applicable category distribution, critical properties and attribution proportionally; do not reapply combination-specific critical multipliers or reconstruct from actual generated DMG. Compare with independently accumulated ordinary records and retain strongest three where applicable. Restored pools receive ordinary default durations; no enhanced or completed state is restored merely by reconstruction. Exact mixed-category representation, specialized intrinsic effect conversion and secondary reconstruction allocation remain subject to the cleansing audit. Complete entity cleansing removes restored records as well.

### Viral Wounds exception

Partial Viral cleansing removes oldest Viral Stacks through FIFO irrespective of attachment or strength, removing their vulnerability and registration without changing shared incorporated Slash and Poison sets. Full cleansing removes all Viral Stacks and incorporated sets without restoration. Ordinary constituent cleansing does not directly remove incorporated Viral records. See [[Viral Wounds]] and [[Status Cleansing]].

## 35. Combination Ownership During Party Changes

Original individual contribution attribution persists through applicable membership changes. Shared physical conditions are not transferred as exclusive packages; party changes do not forcibly end or duplicate them. Viral attached/detached registration follows its own rules. For merged same-type elemental instances, retain the stronger intact instance under applicable elemental ownership rules; legacy equal-instance newer priority is distinct from individual stack replacement and remains subject to ownership reconciliation. Preserve retained values and remaining duration; merging does not reactivate or refresh an instance. Exceptional pool merges and attribution of reconstructed group values during membership transitions require further ownership review.

## 36. Natural Status Synergies

Impact DEF reduction, Puncture vulnerability, applicable Slash DoT amplification, attack-speed buffs supporting Poison application, and combined Barrier pressure can interact without actual combination activation. Such synergies do not inherently require completed sets, registration, consumption or World Stabilization.

## 37. Individual Combination Mechanics

Individual notes govern activation, consumption, preservation, stored-value formulas, damage, critical interactions, conversion, duration and extensions, progression, caps, replacement, crowd control, personal benefits, Barrier interactions, resistance, spreading, expiration, death effects and stabilization duration. Explicit individual exceptions take precedence; contradictory legacy universal text must be reconciled rather than treated as an intentional exception. Unreviewed combinations must retain their unique established effects without inventing numerical formulas.

## 38. Combination Visibility

Communicate active combination type, relevant duration and progression, shared versus ownership-specific effects, applicable personal benefits and restrictions, and stabilization. Avoid exposing hidden stored offensive values. Use suitable visual feedback for retained-value improvements where established, such as a subtle glow for Viral Wounds. Exact presentation remains under development. See [[Status Visuals]].

## 39. Special Rules & Exceptions

- New combinations and genuine progression share the highest priority; maintenance is second; ordinary sixth-stack payoffs are third.
- Elemental and physical combinations have equal priority within a tier; FIFO partner completion timestamps and random exact ties resolve contention.
- Primary-first consumption applies when both physical pools qualify for the same combination.
- Resolve sequentially, reevaluate after every activation, and never consume a set twice.
- Immediately reevaluate prepared candidates when applicable stabilization or blocking active combinations end.
- Individual combination mechanics define explicit exceptions for consumption, preservation, replacement, duration, progression, amplification, resistance, Barrier penetration, execution and expiration.
- No universal exclusive physical ownership, once-per-party contribution cap, whole-package transfer or fixed-duration refresh is implied.

## 40. Superseded Mechanics & Synchronization

The finalized review supersedes fixed internal tie order, stored DMG tie breakers for combination priority, blanket physical-over-elemental priority, secondary-first consumption, mandatory primary completion for using surviving secondary sets, and automatic loss of secondary upon primary combination consumption. Revised shared physical notes supersede per-party family limits, exclusive ownership transfers, universal once-per-party participation, automatic weaker-contribution refreshing, and FIFO/exclusive-owner constituent restoration. Viral Wounds has its own explicit registration and no-restoration exception. Enemy-wide stabilization replaces personal and party-wide physical stabilization. Older individual notes awaiting review must be synchronized without inventing new specialized mechanics.

## Remaining Development

### Activation and implementation
- Audit individual activation conditions and simultaneous elemental completion sequences against the finalized hierarchy.
- Implement atomic hit-event processing, independent completion timestamps, random exact ties and sequential candidate reevaluation.
- Review exceptional ownership transitions and explicitly generated applications.

### Replacement, duration and attribution
- Confirm individual composite strength metrics, specialized progression, prohibited reactivation and duration extension rules.
- Review elemental instance merging and group attribution during party transitions.
- Establish participation weighting and contributor-specific benefit eligibility.
- Review mixed-category reconstruction, specialized Heat/Ice/Lightning storage conversion and secondary cleansing allocation without assuming additional ordinary payoffs.

### Individual review and balancing
- Audit all eighteen combinations; preserve unique mechanics and remove superseded universal text.
- Evaluate shared family occupancy, additive vulnerability, participation incentives, maximum-HP-based DMG, fixed-duration effects, and specialized Barrier interactions.
- Test preparation and automatic activation after stabilization or blocking combination expiry.

See [[Status Consolidation]], [[Status Balancing]] and [[Status Visuals]].

## Related Notes

- [[Status]]
- [[Status Application]]
- [[Status Stacking]]
- [[Status Duration]]
- [[Status Damage]]
- [[Status Ownership]]
- [[Status Resistance]]
- [[Status Cleansing]]
- [[Status Spreading]]
- [[World Stabilization]]
- [[Status Balancing]]
- [[Status Visuals]]
- [[Participation and Loot]]
- [[Stability Barrier System]]

### Elemental Combinations
- [[Cold Combustion]]
- [[Arc Combustion]]
- [[Toxic Combustion]]
- [[Shattering Voltage]]
- [[Venomous Stasis]]
- [[Synaptic Overload]]

### Slash Combinations
- [[Cauterization]]
- [[Frozen Wounds]]
- [[Conductive Wounds]]
- [[Viral Wounds]]

### Impact Combinations
- [[Thermal Fracture]]
- [[Shatter]]
- [[Disruption]]
- [[Corrosion]]

### Puncture Combinations
- [[Internal Combustion]]
- [[Frost Penetration]]
- [[Short Circuit]]
- [[Toxic Infiltration]]
