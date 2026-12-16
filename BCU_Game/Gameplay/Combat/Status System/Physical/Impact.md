# Impact & Fracture

**Identity:** Progressive destruction of defensive integrity  
**Status Family:** Physical  
**Damage Type:** Impact  
**Damage Categories:** Physical and Magical  
**Maximum Primary Stacks:** 6  
**Maximum Secondary Stacks:** 6  
**Base Stack Duration:** Undetermined  
**Enhanced Status:** Fracture  
**Maximum Fracture Enhancement Stacks:** 6

---

## Overview

Impact compromises the defensive integrity of an affected entity by reducing its corresponding DEF.

Reaching six primary Impact stacks transforms the status into Fracture (0), introducing percentage-based DEF reduction and enabling additional enhancement progression. Further successful Impact applications independently contribute to Fracture enhancement and the primary/secondary accumulation procedure.

Unlike Puncture, Impact directly modifies defensive properties rather than increasing incoming DMG through Vulnerability. Secondary Impact is stored for future combinations and does not independently reduce DEF.

The finalized universal stacking, duration and combination-priority rules in [[Status Stacking]] and [[Status Duration]] apply. This note replaces the previous model in which Fracture enhancement required replacing an unenhanced remembered Impact record.

## 1. Impact Core Mechanics

- Impact reduces the corresponding DEF of the affected entity.
- Physical Impact reduces physical DEF; magical Impact reduces magical DEF.
- Both Damage Categories belong to the same status and compete within the same applicable pool.
- Each ownership context has a primary pool of up to six active flat-reduction records and a secondary pool of up to six effectless records.
- Fracture adds an independent progression layer of up to six enhancement records. These records grant additional percentage-based DEF reduction, not another six flat DEF reductions.
- Individual stacks possess exactly one Damage Category. Hybrid stacks do not exist.
- Impact can be applied to entities possessing zero or negative DEF.

See [[Status Application]] and [[Status Stacking]].

## 2. Status Application

Impact follows universal status application mechanics.

### Application Sources

Impact can originate from ordinary attacks, abilities, explicitly guaranteed applications, weapon-specific mechanics and individually established secondary status effects.

### Application Properties

- Physical and magical Impact share the corresponding Impact Chance.
- Individual Damage Categories are determined through universal application rules.
- Multiple Impact stacks can be applied through a single attack.
- Each successful application receives its own calculated flat DEF reduction and stored offensive properties.
- Process multiple successful applications sequentially against the current pool state. Complete the applicable originating-hit applications before combination eligibility is evaluated, according to [[Status Application]] and [[Status Combinations]].
- While primary is incomplete, applications fill primary only. The sixth primary application establishes Fracture (0); subsequent successful applications to full primary enter overflow and contribute independently to enhancement progression.

Impact applications remain subject to applicable resistance, immunity and established application restrictions, including any individual World Stabilization application restriction. A failed or prevented application does not contribute to any of the three progression layers.

See [[Status Application]] and [[Status Resistance]].

## 3. Individual Stack Strength

Each active primary Impact stack reduces corresponding DEF by an individually calculated flat amount.

### Calculation Properties

The flat DEF reduction depends on:

- Originating offensive DMG before target-side mitigation.
- Corresponding original DEF of the affected entity.
- The applicable individual Impact scaling formula.

The referenced original DEF is unaffected by existing DEF reductions.

### Scaling Principles

- Higher originating offensive DMG produces stronger flat DEF reduction.
- Higher original DEF produces weaker flat DEF reduction when originating offensive DMG is identical.
- Critical hits do not increase Impact's flat DEF reduction.
- Physical Impact references original physical DEF.
- Magical Impact references original magical DEF.
- Flat DEF reduction can reduce effective DEF below zero.

The exact flat DEF reduction formula remains undecided.

### Stored Strength and Comparison Strength

The calculated flat DEF reduction is retained as an intrinsic property of the stack. Subsequent applications do not inherently recalculate previously retained flat DEF reduction values.

Intrinsic flat DEF reduction is not the replacement comparison criterion. Retention uses stored offensive DMG, including applicable stored critical properties under the established rules, not the calculated reduction, original target DEF, Damage Category or dynamic target mitigation. Impact's own non-critical DEF calculation remains unchanged.

Secondary records preserve their calculated properties but provide no ordinary DEF reduction. Enhancement records provide the fixed corresponding percentage-based reduction independently of their comparison strength.

See [[Status Stacking]], [[Status Damage]] and [[Status Balancing]].

## 4. Stored Stack Properties

Each primary or secondary Impact record remembers its applicable:

- Original contributor and ownership context.
- Damage Category.
- Originating stored offensive DMG and applicable stored critical properties.
- Calculated flat DEF reduction.
- Application timestamp.
- Additional explicitly established source properties.

An enhancement record separately remembers its own stored offensive DMG, applicable stored critical properties, Damage Category, original contributor, ownership context, application timestamp and corresponding additional percentage-based reduction. It is not a classification attached to one of the six primary flat-reduction records.

Original contributor attribution remains preserved through applicable ownership changes. A primary record displaced into secondary preserves its original properties, category, attribution and timestamp. Transferring a record does not create a new application or recalculate its flat reduction.

Individual application timestamps are distinct from each completed pool's completion timestamp and shared expiration timer.

See [[Status Stacking]] and [[Status Ownership]].

## 5. Critical Strike Interaction

Critical strikes do not increase Impact's calculated flat DEF reduction.

### General Rules

- Impact uses the applicable non-critical originating offensive DMG for its flat DEF reduction calculation.
- The triggering attack's critical multiplier does not increase the resulting DEF reduction.
- Impact does not independently roll for critical DEF reduction.
- Fracture's percentage-based DEF reduction is unaffected by critical strikes.

The universal stored-offensive-DMG comparison includes applicable stored critical properties wherever they exist. This comparison rule does not introduce a new critical roll for Impact, a critical multiplier for flat or percentage-based DEF reduction, or a new numerical conversion between originating attack critical damage and the stored Impact comparison value. Preserve applicable source records according to the established status damage rules.

This distinguishes Impact from damage-generating statuses such as Slash.

See [[Critical Hits]], [[Status Damage]] and [[Status Stacking]].

## 6. Ordinary Impact Progression

| Primary Stacks | Status | Ordinary Effect |
|---:|---|---|
| 0 | None | No active ordinary Impact DEF reduction |
| 1–5 | Impact | Accumulated flat DEF reduction |
| 6 | Fracture (0–6) | Accumulated flat DEF reduction, default percentage-based reduction and any retained enhancement reduction |

The sixth primary Impact stack calculates its flat DEF reduction normally before transformation. Reaching six primary Impact stacks immediately transforms the status into Fracture (0). There is no separate active six-stack ordinary Impact state.

The sixth primary application establishes primary completion but does not itself generate a secondary stack or a Fracture enhancement stack. A later successful application while primary is full can contribute to both independent progression procedures.

A completed secondary set is not another active Fracture. It grants no ordinary DEF reduction and may qualify for a combination even if primary is incomplete following intentional combination consumption.

## 7. Fracture

Fracture is the enhanced form of active primary Impact.

### Initial State

Fracture begins at zero enhancement stacks. Upon transformation, Fracture immediately grants:

- 10% physical DEF reduction.
- 10% magical DEF reduction.

Fracture (0) is eligible for ordinary Impact combinations. Six enhancement stacks are not required.

### Primary Impact Values

Fracture preserves six active primary Impact records, each with its flat DEF reduction, Damage Category, original contributor, application timestamp and applicable stored offensive properties.

The six primary flat reductions remain effective while retained in primary. Subsequent strictly stronger primary replacements can change those records through ordinary overflow routing.

### Independent Enhanced Progression

Fracture supports up to six additional enhancement records. Each grants an additional 2.5% DEF reduction corresponding to its Damage Category.

Enhancement progression does not require replacing an unenhanced primary Impact record. The primary pool determines flat DEF reduction; the enhancement layer determines additional category-specific percentage-based reduction. Both use the same primary expiration timer.

### Secondary Progression

The secondary pool supports up to six effectless Impact records, with a separate shared expiration timer. Accumulation begins with the first overflow application after Fracture (0), not after Fracture (6).

Secondary records do not independently provide flat DEF reduction, the initial 10% reductions or enhancement percentage-based DEF reduction. They are available for eligible combination incorporation.

See [[Status Stacking]] and [[Status Duration]].

## 8. Enhanced Fracture Applications

A successful Impact application to an already full primary pool is evaluated for two separate purposes:

1. Fracture enhancement accumulation or replacement.
2. Primary/secondary Impact overflow and retention.

Success or rejection in either procedure does not prevent the other procedure from being evaluated. The same incoming application can therefore supply an enhancement record as well as a new primary or secondary record. This is the explicitly established Fracture exception to the one-new-record rule of ordinary physical pool routing; a displaced primary record itself is not duplicated.

### Enhancement Properties

Each retained enhancement grants 2.5% corresponding DEF reduction, regardless of its stored offensive DMG. Physical enhancements grant 2.5% physical DEF reduction. Magical enhancements grant 2.5% magical DEF reduction. Enhancements do not independently grant flat DEF reduction.

Each record retains its own Damage Category, stored offensive DMG, applicable stored critical properties, original contributor and application timestamp.

### Enhancement Accumulation

- While Fracture has fewer than six enhancements, a subsequent successful Impact application to full primary fills one available enhancement slot.
- Enhancement count increases by one without requiring a primary replacement or comparison against an unenhanced primary record.
- At six enhancements, compare the incoming enhancement contribution against the weakest retained enhancement by stored offensive DMG. Use FIFO among equally weak retained candidates.
- Only strictly higher stored offensive DMG qualifies for replacement. Equal or weaker incoming values leave existing enhancement records unchanged.
- Replacing an enhancement does not increase the count beyond six. A category change removes the old category's 2.5 percentage points and adds 2.5 percentage points to the new category.
- Enhancement replacement never replaces or removes a primary record by itself.
- Failed or prevented applications cannot add, replace or maintain enhancement records.

Eligible duration refreshing and independent primary/secondary overflow continue even when enhancement replacement fails.

See Sections 9, 10 and 19; [[Status Stacking]].

## 9. Strict Weakest-Value Replacement & Secondary Accumulation

### Replacement Priority

All individual Impact comparisons use stored offensive DMG, including applicable stored critical properties, under the universal comparison rules. Select the weakest retained candidate; if multiple retained candidates share the minimum, select the oldest through FIFO. An incoming value must be strictly higher to replace the selected candidate.

Do not compare calculated flat DEF reduction, the fixed 2.5% enhancement effect, Damage Category or intrinsic effect strength before stored offensive DMG. Equal incoming values do not qualify for replacement merely because they are newer.

Physical and magical stacks compete within the same applicable layer.

### Primary and Secondary Routing

1. If primary contains fewer than six stacks, add incoming to primary. Completing primary establishes Fracture (0) but does not itself supply secondary or enhancement progression.
2. If primary is already full, compare incoming stored offensive DMG with the weakest primary record.
3. If strictly stronger, retain incoming in primary and route the displaced primary record to secondary, preserving its original records.
4. Otherwise, retain primary unchanged and route the incoming record itself to secondary.
5. If secondary has fewer than six stacks, retain the routed record. If secondary is full, compare against its weakest record by stored offensive DMG, using FIFO among equally weak retained candidates. Replace only if strictly stronger; otherwise discard the routed record.

One ordinary successful application introduces at most one new stored Impact record across the primary/secondary system. Moving a primary record into secondary does not duplicate it. The separate enhancement procedure in Section 8 may simultaneously retain its own enhancement record.

### Effect and Attribution Changes

Primary replacement removes the displaced record's active flat DEF reduction and introduces the incoming primary record's calculated flat reduction. This can change the physical/magical reduction distribution. A stronger stored offensive DMG value does not guarantee a larger calculated flat reduction across different Damage Categories or original corresponding DEF values; the retention criterion nevertheless remains stored offensive DMG.

Secondary retention and replacement do not independently change active flat DEF reduction. Enhancement retention and replacement affect only the additional percentage-based reduction and can change its category distribution independently of primary.

Each newly retained record preserves its own properties and contributor. A displaced record retains its original age and contributor. FIFO is used for natural decay, ordinary cleansing and selection among equally weak retained candidates, not as permission for equal incoming replacement.

See [[Status Stacking]], [[Status Duration]] and [[Status Cleansing]].

## 10. Non-Replacing Fracture Applications

A successful Impact application can fail to improve one or more full progression layers without becoming a failed status application.

### Preserved Application Benefits

A successful application that does not qualify for replacement:

- Counts as a successful Impact application.
- Refreshes eligible timers according to Section 19, including primary/enhancement and secondary during overflow.
- Grants applicable status application contribution credit.
- Counts toward individually established mechanics requiring successful Impact application.
- Is still evaluated for the independent enhancement procedure and primary/secondary overflow, as applicable.

### Prevented Progression

An equal or weaker incoming enhancement against a full enhancement layer does not replace a retained enhancement, increase the enhancement count, alter its category distribution or transfer its attribution.

An equal or weaker incoming primary application against full primary does not replace a primary record or directly change its flat reduction, but it is routed into secondary. If secondary has room or the routed record qualifies for replacement, it is retained there. Secondary provides no ordinary reduction.

If all relevant layers are full and the incoming value fails their respective comparisons, no retained values improve. Eligible duration refreshing and successful application credit still apply.

### Contribution Distinction

Status application contribution credit is separate from attribution of retained reduction records and actual combination DMG. A contributor can receive applicable application credit without acquiring attribution over an existing record. Numerical contribution weighting remains subject to [[Participation and Loot]].

### Failed Applications

An application prevented by Status Chance failure, Application Immunity or an explicit application restriction receives no successful application benefits and cannot refresh any timer or add any record.

See [[Status Application]], [[Status Ownership]] and [[Participation and Loot]].

## 11. Fracture Progression Example

The following illustrative values are stored offensive DMG used for retention, not actual flat DEF reduction values. The individual flat reduction formula is not finalized.

### Initial State

Fracture (0) possesses six primary Impact records:

| Application Order | Stored Offensive DMG | Damage Category |
|---|---:|---|
| 1 — Oldest | 500 | Physical |
| 2 | 300 | Magical |
| 3 | 800 | Physical |
| 4 | 200 | Magical |
| 5 | 600 | Physical |
| 6 — Newest | 400 | Magical |

- Primary: 6 active flat-reduction records.
- Enhancement: 0 records; 10% physical and 10% magical DEF reduction.
- Secondary: 0 records.

### Weaker Incoming Application

A successful physical Impact application has stored offensive DMG of 150.

- The weakest primary record has value 200. Primary remains unchanged.
- Incoming 150 enters the empty secondary pool.
- The enhancement layer has an available slot. The incoming physical enhancement is retained independently, producing Fracture (1).
- Percentage-based DEF reduction becomes 12.5% physical and 10% magical.
- Both eligible timers refresh.
- The incoming contributor receives applicable successful application credit.

### Stronger Incoming Application

A subsequent successful physical Impact application has stored offensive DMG of 350.

- It replaces the weakest primary record (magical 200).
- The displaced magical 200 enters secondary with its original timestamp, attribution and calculated properties.
- The incoming 350 independently fills the next physical enhancement slot.
- Fracture progresses to (2), granting 15% physical and 10% magical DEF reduction.
- Both eligible timers refresh.

### Resulting Pools

| Layer | Retained Stored Offensive DMG | Count |
|---|---|---:|
| Primary | 500, 300, 800, 600, 400, 350 | 6 |
| Enhancement | 150 PH, 350 PH | 2 |
| Secondary | 200 MA (original older timestamp), 150 PH | 2 |

Only the primary records provide ordinary flat DEF reduction. Only the enhancement records provide the additional 2.5 percentage points each. Secondary records contribute neither effect independently.

### Fully Enhanced Replacement Example

Assume Fracture (6) has a weakest retained physical enhancement with stored offensive DMG 250. An incoming magical application with stored offensive DMG 300 replaces that enhancement, provided ordinary application requirements are fulfilled. Physical percentage-based reduction decreases by 2.5 percentage points and magical percentage-based reduction increases by 2.5 percentage points. The enhancement count stays six.

An incoming magical value of exactly 250 would not replace that enhancement. In either case, independently evaluate primary/secondary overflow and eligible refreshing.

## 12. Percentage-Based DEF Reduction

Fracture grants initial percentage-based DEF reduction independently of its enhancement distribution.

### Default Reduction

- Physical DEF reduction: 10%.
- Magical DEF reduction: 10%.

### Additional Enhanced Reduction

- Each physical enhancement grants an additional 2.5% physical DEF reduction.
- Each magical enhancement grants an additional 2.5% magical DEF reduction.
- Additional percentage-based reductions stack additively.
- The count and category of the enhancement records determine this contribution, not their stored offensive DMG or the categories of primary/secondary records.

### Formulas

**Physical DEF Reduction = 10% + (Physical Enhancement Stacks × 2.5%)**

**Magical DEF Reduction = 10% + (Magical Enhancement Stacks × 2.5%)**

### Progression Overview

| Physical Enhancements | Magical Enhancements | Physical DEF Reduction | Magical DEF Reduction |
|---:|---:|---:|---:|
| 0 | 0 | 10% | 10% |
| 1 | 0 | 12.5% | 10% |
| 2 | 1 | 15% | 12.5% |
| 3 | 3 | 17.5% | 17.5% |
| 6 | 0 | 25% | 10% |
| 0 | 6 | 10% | 25% |

Individual flat DEF reductions from the active primary pool apply additionally to these percentage-based reductions. Secondary Impact contributes no ordinary flat or percentage-based reduction.

## 13. DEF Calculation

Applicable percentage-based and flat DEF reductions are calculated separately.

### Calculation Order

1. Reference the affected entity's original corresponding DEF.
2. Determine applicable percentage-based DEF reduction.
3. Apply percentage-based DEF reduction.
4. Determine applicable accumulated flat DEF reduction from active records.
5. Apply flat DEF reduction.
6. Calculate incoming DMG using the resulting effective DEF.

### Damage Category Separation

Physical and magical DEF reduction are calculated independently.

Physical Impact and Fracture reductions do not inherently reduce magical DEF beyond Fracture's explicitly established default magical reduction. Magical Impact and Fracture reductions do not inherently reduce physical DEF beyond Fracture's explicitly established default physical reduction.

The primary flat-reduction distribution and enhancement percentage-based distribution can differ. Secondary records are excluded from ordinary DEF calculation; incorporated combination effects follow their respective rules.

See [[Damage Calculation]] and [[Status Damage]].

## 14. Negative DEF

Flat DEF reduction can reduce effective DEF below zero.

### General Rules

- Impact can be applied against entities with zero or negative original DEF.
- Flat DEF reduction remains applicable against zero or negative DEF.
- Negative effective DEF increases incoming DMG of the corresponding Damage Category.
- Percentage-based DEF reduction references original positive DEF.
- Percentage-based DEF reduction has no effect on original DEF values of zero or below.
- Percentage-based DEF reduction does not multiply negative DEF.

### Remaining Development

The exact calculation of incoming DMG against negative effective DEF remains undecided.

See [[Damage Calculation]] and [[Status Balancing]].

## 15. DEF Reduction Limitations

Impact and Fracture currently possess no dedicated universal total DEF reduction cap. The previously established 60% DEF reduction cap has been removed.

### Fracture Progression Limit

Ordinary Fracture can individually provide a maximum of 25% percentage-based DEF reduction for one Damage Category through its own six-stack enhancement progression. This is a consequence of its enhancement limit rather than a universal DEF reduction cap.

The primary pool can supply at most six active flat-reduction records. The enhancement layer grants no additional ordinary flat-reduction records; secondary storage grants no additional ordinary reductions of either kind.

### Additional Sources

Other applicable DEF reduction sources may increase the affected entity's total DEF reduction. Potential limitations remain subject to numerical balancing.

See [[Status Damage]] and [[Status Balancing]].

## 16. Triggering-Hit DEF Reduction

Successful Impact applications are resolved before calculating the triggering hit's final DMG.

### General Rules

- Newly retained primary Impact stacks can reduce DEF for the attack responsible for applying them.
- Newly retained or replaced Fracture enhancement records can affect the triggering hit through their corresponding percentage-based reduction.
- Transformation into Fracture can introduce its initial percentage-based reductions before the triggering hit's final DMG calculation.
- Newly activated Impact combinations can introduce applicable DEF reductions before the triggering hit resolves.
- Secondary retention does not independently introduce additional DEF reduction for the triggering hit.

### Non-Replacing Applications

A successful incoming application that fails primary replacement does not directly change primary flat reduction. It can still affect the triggering hit if it independently adds or replaces an enhancement record, or results in an eligible combination.

If no active record or combination effect changes, the triggering hit can still benefit from previously retained Impact or Fracture reductions.

### Avoiding Recursive Calculations

The flat DEF reduction of an incoming stack is calculated from its applicable originating offensive values and original target DEF. The reduction generated by that stack does not recursively increase its own originating offensive value.

See [[Status Application]] and [[Status Damage]].

## 17. Cross-Party DEF Reduction

Impact and Fracture reduce enemy defensive properties universally. All attackers can benefit from applicable effective DEF reductions regardless of their ownership context.

### Identical Sources

Independent instances of the same DEF reduction source do not ordinarily stack additively. Only the strongest applicable corresponding reduction from an identical source takes effect.

### Independent Damage Categories

Physical and magical DEF reductions are evaluated independently. The strongest physical reduction and strongest magical reduction do not necessarily originate from the same ownership context.

### Reduction Categories

Percentage-based and flat DEF reductions are evaluated according to their respective universal aggregation rules. Only active primary and enhancement records supply their respective ordinary reductions. Secondary records are excluded.

### Different Sources

Different applicable DEF reduction sources stack additively within their corresponding reduction categories.

- Different percentage-based sources stack additively.
- Different flat reduction sources stack additively.
- Percentage-based reduction is applied before flat reduction.

### Expiration

When the strongest applicable identical reduction expires or becomes ineffective, the next strongest active applicable reduction becomes effective. Individual Impact combinations may establish specific aggregation exceptions.

Do not confuse the stored offensive DMG criterion used for stack retention with actual effective reduction strength used for target-side aggregation.

See [[Status Damage]] and [[Status Ownership]].

## 18. Natural Status Synergies

Impact can improve applicable incoming DMG without forming an actual status combination.

### Physical Vulnerability and DEF Reduction

Physical Impact and Fracture benefit applicable physical DMG sources through corresponding DEF reduction.

### Magical DEF Reduction

Magical Impact and Fracture benefit applicable magical DMG sources through corresponding DEF reduction.

### Puncture & Breach

Impact DEF reduction can coexist with Puncture and Breach Vulnerability. These mechanics modify different target-side properties and do not require combination activation.

### Slash & Laceration

Impact and Fracture do not directly enhance ordinary Slash or Laceration DMG through corresponding DEF reduction while Slash's provisional complete corresponding DEF penetration remains applicable.

### Combination Restrictions

Impact cannot directly form a status combination with Slash or Puncture. Secondary storage does not create any additional ordinary synergy before incorporation.

See [[Slash]], [[Puncture]] and [[Status Damage]].

## 19. Shared Duration & Independent Secondary Timer

Primary Impact and Fracture enhancement share one expiration timer within each ownership context. Secondary Impact has a separate shared expiration timer. No third ordinary enhancement timer or individual stack expiration timer is introduced.

### Successful Applications

Each eligible timer independently follows:

**Resulting Duration = max(Current Remaining Duration, Incoming Duration)**

- While primary is incomplete, successful Impact applications fill and refresh primary only, including the application that completes primary and establishes Fracture (0).
- Subsequent successful applications reaching overflow refresh both eligible timers, including applications that do not improve any retained record.
- The enhancement layer is maintained through the shared primary timer, including when a full enhancement layer rejects equal or weaker incoming values.
- Shorter incoming durations cannot shorten either timer.
- Primary consumption by a combination ends the consumed primary/enhancement state but does not change the remaining secondary duration.
- While primary is rebuilt after consumption, existing secondary records decay independently and are not replenished or refreshed until primary is full and a later successful application reaches overflow.
- Refreshing and individual replacement preserve completed pool timestamps. Enhancement progression does not reset primary completion priority.

### Failed Applications

Failed or prevented applications refresh neither timer.

### Independent Ownership Contexts

Independent solo players and parties possess independent primary/enhancement and secondary Impact durations. One context cannot ordinarily maintain another's pools through new ordinary applications. Combination-specific duration interactions follow their own rules.

### Base Duration

The exact ordinary Impact and Fracture base duration remains undecided. The applicable secondary base duration and decay interval remain numerical balancing topics; no new duration is established here.

See [[Status Duration]] and [[Status Ownership]].

## 20. Fracture Natural Decay

Fracture gradually loses its enhancement progression through natural FIFO decay before the primary Impact pool begins losing its underlying records.

### Enhancement Decay

When the primary/enhancement timer reaches the applicable decay point and at least one enhancement remains:

- Remove the oldest retained enhancement record through FIFO.
- Remove its additional 2.5% DEF reduction from the corresponding Damage Category.
- Preserve all six primary flat-reduction records and the default percentage-based reductions.
- Preserve the original category, properties, timestamps and attribution of all surviving records.
- Restart the applicable primary decay timer if the state remains active.
- Do not remove any secondary record solely because an enhancement decays; do not reset the independent secondary timer.

Enhancement decay removes a separate enhancement record rather than changing the classification of an underlying primary record.

### Default Percentage-Based Reduction

Fracture's initial reductions remain active while the primary pool remains complete:

- 10% physical DEF reduction.
- 10% magical DEF reduction.

### Fracture (0)

Fracture with zero enhancements still possesses six active primary flat-reduction records, both initial 10% reductions and ordinary Impact combination eligibility. Primary completion timestamp is unchanged by enhancement decay.

### Final Fracture Decay

When Fracture (0) naturally decays:

- Remove the oldest primary Impact record through FIFO and its flat reduction.
- Fracture reverts to ordinary Impact with five active stacks.
- Remove both default 10% DEF reductions.
- Preserve the five remaining primary records.
- Remove the primary completion timestamp.
- Discard the entire remaining secondary pool, including its values, timer and completion timestamp, because primary has fallen below six through natural decay.
- Combination eligibility must be rebuilt from the ordinary accumulation system.

Natural Fracture decay does not itself trigger World Stabilization. Intentional primary consumption through an eligible combination is not natural decay and preserves secondary as specified in Section 34.

## 21. Ordinary Impact & Secondary Natural Decay

### Ordinary Primary Impact

Ordinary Impact gradually loses retained active stacks through FIFO.

When the applicable primary expiration timer ends:

1. Remove the oldest remaining ordinary Impact record.
2. Remove its corresponding flat DEF reduction.
3. Preserve the remaining individual record properties.
4. Restart the applicable decay timer if records remain.
5. Remove the ordinary primary status and its timer completely when no records remain.

### Independent Secondary Decay

When the separate secondary timer reaches its applicable decay point, remove the oldest retained secondary record through FIFO. Preserve the other secondary records and their properties, and restart the applicable secondary decay timer if records remain. Remove its completion timestamp when it loses completion. Empty secondary ends its timer.

Secondary decay does not remove primary records or enhancements, alter active ordinary DEF reduction or automatically refill primary.

A surviving secondary pool can continue decaying after intentional primary consumption, including while primary is empty or incomplete. Natural or cleansing loss of completed primary, in contrast, discards the remaining secondary pool.

### Restoring Fracture

Applying an eligible sixth primary Impact stack transforms ordinary Impact into Fracture (0). The incoming sixth stack calculates its flat reduction normally. A newly completed primary pool receives a new completion timestamp. Applicable combination eligibility is then evaluated. Subsequent overflow applications can restore enhancement progression and secondary accumulation.

The final natural decay intervals remain subject to numerical balancing.

See [[Status Duration]] and [[Status Stacking]].

## 22. Fracture Progression After Decay

When Fracture has partially decayed but primary remains complete:

- Existing primary flat-reduction records and initial percentage-based reductions remain active.
- Existing surviving enhancements remain active.
- A subsequent successful Impact application fills an available enhancement slot independently of the primary retention comparison.
- At maximum enhancement capacity, strictly stronger stored offensive DMG is required for enhancement replacement.
- Evaluate primary/secondary overflow and eligible duration refreshing in parallel with enhancement progression.
- A successful application can restore enhancement progression even if it is too weak to replace a primary record, because filling an available enhancement slot is accumulation, not replacement.
- Enhancement decay alone does not reset the completed primary timestamp.

When Fracture (0) has already reverted to incomplete primary Impact, rebuild primary to six first. The sixth primary application restores Fracture (0), not an additional enhancement. No new secondary or enhancement accumulation occurs before subsequent overflow.

If primary was consumed intentionally for a combination instead of naturally decaying, the surviving secondary pool is preserved and may independently qualify for another combination even during primary rebuilding.

## 23. Status Lifecycle

### Ascending Active Progression

Impact (1–5) → Fracture (0–6)

### Descending Active Progression

Fracture (6–0) → Impact (5–1) → No active ordinary Impact

### Separate Secondary Progression

Secondary Impact (0–6) accumulates through overflow while primary is full and decays independently through FIFO. It can remain stored during primary rebuilding following combination consumption.

### General Rules

- There is no separate active ordinary Impact state containing six stacks.
- Fracture contains six active primary flat-reduction records.
- Fracture supports up to six separate enhancement records, which add percentage-based reductions but no independent flat reductions.
- Up to six secondary Impact records can coexist without producing ordinary effects.
- Enhancement progression and secondary accumulation begin after Fracture (0) and are independent.
- Primary and enhancement share one timer; secondary has its own timer.
- Individual Impact combinations can incorporate or modify existing Fracture effects.
- Ordinary progression remains subject to applicable application restrictions; combination eligibility remains subject to applicable activation restrictions.

## 24. Multiplayer Ownership

### Solo Players

Independent solo players ordinarily maintain independent primary, enhancement and secondary Impact progression against the affected entity.

### Parties

Members of the same party contribute to a shared Impact/Fracture state against the affected entity.

- The six primary flat-reduction slots, six enhancement slots and six secondary slots are shared within the corresponding ownership context.
- Physical and magical contributions compete within the same applicable layer.
- Weakest-value replacement evaluates the corresponding retained records collectively.
- Eligible successful applications refresh the applicable shared timers.
- Original individual contributor attribution and stored properties remain preserved.

### Independent Parties

Independent parties maintain separate ordinary Impact and Fracture progression. They do not ordinarily replace or refresh another party's retained ordinary records. Their effective DEF reductions follow the universal enemy-wide aggregation framework.

### Party Changes

Party joining, leaving, merging and disbanding follow [[Status Ownership]] and [[Status Stacking]]. Existing contributions do not automatically disappear or transfer merely because the original contributor changes ownership context.

The detailed reconciliation of ordinary pool merge rules with independent enhancement and secondary layers, their completion timestamps, and their timers remains a cross-system implementation topic. Do not assume automatic addition of counts, new enhancement slots, free overflow or duration resets through merging. Existing disbanded ordinary pools follow their applicable persistence and expiration rules without free refreshing.

### Companions

Companion-generated Impact follows the applicable owner-based contribution and attribution rules.

## 25. Contribution & Attribution

Impact primarily generates defensive debuffs rather than independently dealing status DMG.

### Stored Reduction Attribution

Each retained primary and enhancement record preserves its original contributor. Successful replacement introduces the incoming contributor's stored record. Previously earned contribution credit remains preserved.

A displaced primary record routed into secondary retains its original contributor for future eligible incorporation. Secondary retention itself provides no ordinary reduction or independent status DMG. Separate enhancement and primary/secondary records can originate from the same successful application without erasing their distinct attribution purposes.

### Successful Application Contribution

Successful Impact applications grant applicable status application contribution credit. This includes successful applications that do not improve a full progression layer. Independent evaluation of the layers does not convert one original application into multiple ordinary successful-application credit events.

### Combination Participation

Contributing to an Impact combination follows the applicable shared physical combination participation rules and individual combination mechanics. Combination participation is separate from:

- Attribution of retained reduction records.
- Actual generated combination DMG attribution.
- Ordinary status application contribution.
- Combination-specific ownership or registration, where applicable.

### Aggro

Impact applications do not inherently generate additional status application aggro. Any independently generated applicable DMG follows ordinary aggro attribution.

### Remaining Development

The exact numerical participation weighting of defensive status contributions remains undecided.

See [[Participation and Loot]], [[Status Ownership]] and [[Targeting and Aggro]].

## 26. Resistance & Immunity

### Status Chance Resistance

Impact applications follow the ordinary Status Chance Resistance mechanics. Explicitly guaranteed applications bypass ordinary Status Chance Resistance but remain subject to applicable application restrictions.

### Application Immunity

Impact Application Immunity prevents corresponding Impact applications from succeeding. Prevented applications cannot build or replace primary, enhancement or secondary records, and cannot refresh either ordinary timer.

### Effect Immunity

Applicable Effect Immunity may prevent DEF reduction without necessarily preventing underlying Impact accumulation. Individual enemy mechanics determine applicable exceptions. Successful applications can still follow ordinary retention and refreshing when application itself is permitted.

### Status DMG Resistance

Ordinary Impact and Fracture do not independently generate status DMG. Status DMG Resistance does not inherently reduce their non-damaging DEF reduction strength. Explicit individual effects may establish specialized interactions.

### Duration Resistance

Impact and Fracture currently follow the provisional physical status rule of ignoring resistance-based duration adjustments. Apply the established physical duration rules to both ordinary timers; individually established effects may have their own rules.

See [[Status Resistance]] and [[Status Duration]].

## 27. Ordinary Impact Cleansing

Limited ordinary Impact cleansing follows FIFO within its applicable scope and affects both primary and secondary pools. Fracture enhancement has the specialized primary-side removal order in Section 28.

### Removed Stacks

- Removing a primary Impact record removes its corresponding active flat DEF reduction.
- Removing a secondary Impact record removes its stored contribution but no active ordinary DEF reduction.
- Cleansing cannot automatically promote surviving secondary records into primary.

### Remaining Stacks

Surviving records preserve their flat DEF reduction properties, Damage Category, stored offensive properties, application timestamps, contributor attribution and remaining applicable shared duration. Cleansing does not refresh or shorten surviving timers merely because other records are removed.

If cleansing reduces completed primary below six, discard the entire remaining secondary pool, including its stored records and timer. This is distinct from intentional consumption by a combination.

### Complete Cleansing

Complete ordinary Impact cleansing removes primary Impact, all Fracture enhancements, secondary Impact and their timers within its scope, including the associated active reductions and completion records. Ordinary cleansing does not inherently remove incorporated combination effects; use the corresponding combination-specific cleansing rules.

Independent ownership contexts follow universal limited-cleansing rules. The exact numerical count and scope of a cleansing effect, including allocation between independently stored layers when a cleanse specifies a limited count, follow [[Status Cleansing]] and the individual cleansing effect. No additional universal allocation formula is established here.

## 28. Fracture Cleansing

### Enhancement-First Removal

Limited Impact cleansing affects both ordinary physical pools, with the following specialized order for primary-side Fracture removal:

1. Remove retained enhancement records through FIFO while any remain.
2. Each removed enhancement removes its additional 2.5% corresponding DEF reduction without removing a primary flat-reduction record.
3. Once enhancement count reaches zero, further applicable primary-side cleansing removes primary Impact records through FIFO.

Secondary cleansing follows the universal ordinary physical cleansing rules independently. The review does not establish a new numerical rule for allocating a particular limited cleanse between the primary/enhancement side and secondary; use the cleanse's applicable scope and [[Status Cleansing]].

### Preserving Fracture Completion

As long as six primary records survive:

- The default 10% physical and magical DEF reductions remain active.
- Primary flat DEF reductions remain active.
- Fracture remains eligible for ordinary combinations, including at enhancement count zero.
- Surviving enhancement records retain their category, stored strength and attribution.
- Loss of an enhancement alone does not cause the secondary pool to be discarded, although the cleanse can also remove secondary records under its applicable rules.

### Loss of Primary Completion

If further cleansing reduces primary from six to fewer than six records:

- Remove Fracture's initial 10% physical and magical DEF reductions.
- Preserve surviving active primary flat reductions as ordinary Impact.
- Remove primary completion timestamp and discard the remaining secondary pool.
- The enhanced ordinary state and its primary combination eligibility are lost until rebuilt.

### Example

Fracture (4) has six primary records and four enhancements. A limited cleanse that removes one applicable primary-side record removes the oldest enhancement, leaving Fracture (3) and all six primary flat reductions. Both default 10% reductions remain. The corresponding removed enhancement's category loses 2.5 percentage points of DEF reduction. Secondary is also subject to the actual cleansing effect's applicable scope.

If subsequent cleansing removes the remaining three enhancements, Fracture (0) persists. A further primary-side removal takes primary to five, ends Fracture and discards any remaining secondary records.

### Complete Cleansing

Complete Fracture/Impact cleansing removes all primary, enhancement and secondary records and their applicable timers, subject to the distinction between ordinary statuses and incorporated combinations.

See [[Status Cleansing]] and [[Status Duration]].

## 29. Contributor Absence & Enemy Transformation

### Contributor Absence

Existing Impact and Fracture contributions remain active or stored, as appropriate, when their originating contributor dies, disconnects, leaves the affected area or changes parties.

Original stored reduction properties, offensive values, categories, attribution and applicable timers remain preserved. Ordinary pool ownership and duration rules continue governing retained contributions. Secondary remains effectless; absence of its contributor does not turn it into an active reduction.

### Enemy Transformation

Enemy transformation without actual death does not inherently remove existing primary Impact, enhancement or secondary Impact records. Individual enemy mechanics may establish exceptions.

See [[Status Ownership]], [[Status Duration]] and [[Status Damage]].

## 30. Healing & Stability Barriers

### Healing

Ordinary healing does not inherently remove Impact or Fracture. Healing abilities possessing explicitly established cleansing effects may remove applicable records according to those effects.

### Stability Barriers

Impact and Fracture modify the affected entity's corresponding DEF. They do not inherently destroy or bypass Stability Barriers.

Their exact interaction with independent Barrier DEF remains subject to the general Stability Barrier system. Individual Impact combinations may introduce specialized Barrier interactions. Secondary Impact grants no ordinary Barrier DEF reduction or Barrier damage.

See [[Stability Barrier System]] and [[Damage Calculation]].

## 31. Impact Status Combinations

An incomplete primary or secondary Impact pool cannot independently fulfill the six-stack combination requirement. A completed primary Fracture or a completed secondary Impact set can qualify.

### Existing Combinations

| Elemental Partner | Combination |
|---|---|
| [[Fire]] | [[Thermal Fracture]] |
| [[Ice]] | [[Shatter]] |
| [[Lightning]] | [[Disruption]] |
| [[Poison]] | [[Corrosion]] |

### General Requirements

- An eligible completed Impact set and the required compatible elemental set must be available within the same eligible ownership context.
- Fracture (0) fulfills the primary Impact completion requirement. Additional enhancement stacks are not universally required.
- A completed secondary Impact set can qualify without providing any active ordinary Fracture effect beforehand.
- Solo players and parties can activate combinations. One player or multiple party members may supply their respective constituents.
- Combination eligibility is evaluated automatically after relevant applications and other eligibility-changing events.
- Applicable ownership, participation, immunity, active-family and World Stabilization restrictions must permit activation.
- Both completed physical pools qualify independently. If both are eligible for the same combination, select primary first.
- Intentional primary consumption preserves the secondary pool. A still-complete secondary pool can qualify while primary is incomplete or empty after consumption.
- Secondary consumption does not consume or weaken the primary pool or its Fracture enhancements.

### Universal Combination Priority

Resolve eligible candidates according to [[Status Combinations]] and [[Status Stacking]]:

1. New combinations and genuine combination progression share the highest priority tier.
2. Combination maintenance, including eligible refreshing and stored-value improvements without genuine progression, follows.
3. Ordinary sixth-stack payoffs resolve last when no eligible combination takes priority.

Physical and elemental combinations have equal priority within the same tier. When they compete for the same completed set, use the oldest eligible completed partner set's completion timestamp. Randomly select between genuinely simultaneous competing candidates with identical tier and completion timestamps. Do not use higher stored DMG or a fixed family order to break such ties.

The primary-first rule applies when both physical pools are eligible for the same combination. Independently track the completion timestamps of primary and secondary. Enhancement progression, ordinary retention improvements and duration refreshing do not reset primary completion priority. Losing and subsequently regaining completion establishes a new timestamp.

Resolve all eligible combinations sequentially, reevaluating requirements after every activation. Do not consume a completed set twice. Exclude blocked candidates without consuming their prepared sets solely because activation is blocked.

Immediately reevaluate prepared combinations when applicable World Stabilization expires or a blocking active combination ends, provided all other requirements still hold. No new status application is required.

### Terminology

These remain Impact combinations even when their contributing physical set originates from secondary storage rather than active Fracture.

See [[Status Combinations]], [[Status Stacking]], [[Status Duration]] and [[World Stabilization]].

## 32. Impact Combination Scaling

Each Impact combination possesses individually designed scaling mechanics.

### Potential Scaling Properties

Depending on the corresponding combination, the applicable retained contribution can include:

- Calculated flat DEF reduction properties of the six consumed Impact records.
- Stored offensive DMG and applicable stored critical properties.
- Physical and magical category distribution.
- Enhancement count and category distribution when primary Fracture is consumed.
- Initial and enhancement-based percentage reductions where incorporated by the individual combination.
- Stored elemental contributions.
- Specialized combination progression.

No universal scaling formula exists for all Impact combinations. Additional Fracture enhancement progression may influence the strength of individually established combinations when primary is consumed. Secondary consumption does not incorporate the still-active primary pool or its enhancement records. The individual combination determines how the consumed secondary records are converted into its effects; do not assume that secondary consumption supplies nonexistent independent enhancement records or duplicates existing Fracture reductions.

Distinguish the universal comparison of individual stored offensive DMG from individual combination scaling, retained constituent strength and actual effective DEF reduction.

See [[Status Damage]], [[Status Combinations]] and the individual Impact combination notes.

## 33. Impact Combination Ownership

Impact combinations follow the revised shared physical combination framework and their explicit individual mechanics. Distinguish ordinary ownership-context-specific accumulation from enemy-wide retained combination state, stored contributor attribution and participation.

### Enemy-Wide Instances and Ownership Limits

Do not treat legacy exclusive ownership transfer, once-per-party contribution, or coexistence of different active Impact combinations as universal defaults. The revised shared physical combination rules and individual notes govern eligibility and concurrent effects. Applicable ownership or active-family restrictions must still be checked before activation. Individual progression and maintenance exceptions remain valid.

### Contributions to Existing Combinations

Eligible contributions may provide genuine progression, maintenance, retained constituent improvement, participation credit and individually established contributor benefits. Refreshing and complete combination replacement occur only when the individual combination permits them. Actual combination DMG attribution remains distinct from participation credit and applicable combination registration.

Where eligible individual constituent replacement applies, use the universal stored-offensive-DMG comparison, requiring strictly stronger values unless an explicit individual exception applies. Do not infer universal whole-combination replacement from this individual-stack rule.

An existing combination can restrict further activation from prepared ordinary pools. Such restrictions do not inherently erase those pools. Immediately reevaluate the remaining eligible candidates when the blocking combination expires or its applicable restriction ends, according to Section 31.

See [[Status Ownership]] and [[Status Combinations]].

## 34. Fracture Incorporation Into Combinations

### Preserved Defensive Modifiers

Existing Fracture flat and percentage-based reductions provisionally remain effective through combinations that incorporate them, subject to the corresponding individual combination's preservation and modification behavior.

### Primary Consumption

When both completed physical pools are eligible for the same Impact combination, select the primary Fracture pool first.

- Incorporate the six contributing primary Impact records and the currently retained Fracture enhancement records according to the individual combination's effects.
- Remove the consumed ordinary primary state and its enhancement layer, including their ordinary active reductions and shared timer. Preserved effects are now governed by the combination and must not also remain as duplicate ordinary reductions.
- The independent secondary pool survives intentional primary consumption. Preserve its records, categories, attribution, individual timestamps, completion timestamp if still complete and remaining timer.
- Secondary remains effectless until an eligible incorporation. New ordinary Impact applications rebuild primary first. They cannot replenish or refresh secondary until primary is complete again and another successful application reaches overflow.

### Secondary Consumption

A complete secondary pool can qualify for an Impact combination, including during primary rebuilding following primary consumption. If selected:

- Consume its contributing completed set according to the combination's requirements.
- Leave the existing primary Impact pool, its active flat reductions, its timer and any Fracture enhancement progression unaffected by that consumption.
- Do not incorporate or duplicate the primary enhancement records merely because both layers belong to the same status.
- End the consumed secondary timer and completion record when the entire secondary set is consumed.

### Example

| Event | Primary Impact | Enhancements | Secondary Impact |
|---|---:|---:|---:|
| Primary completion | 6 | 0 | 0 |
| Six subsequent successful applications | 6 | 6 | 6 |
| Eligible combination consumes primary | 0 | 0 | 6 |
| Two new ordinary Impact applications | 2 | 0 | 6 |
| Eligible further combination consumes secondary | 2 | 0 | 0 |

The example assumes secondary does not decay in the interval and a compatible elemental set plus all relevant restrictions permit each activation. A completed secondary set does not automatically bypass an active-family or World Stabilization restriction.

### Individual Combination Properties

Each combination determines:

- Preservation or modification of incorporated flat DEF reduction.
- Preservation or modification of default percentage-based reduction and incorporated enhancement progression, where applicable.
- Additional DEF reduction and specialized progression.
- Applicable duration, refreshing, improvement and replacement behavior.
- Whether incorporated progression decays.
- Behavior of additional Impact applications, including individual routing into existing combination improvement.
- Expiration effects, lingering phases and individual exceptions.

### Additional Impact Applications

Continued ordinary Impact applications may rebuild primary, enhancement and secondary progression where permitted. Any special routing, interaction or restriction between independent ordinary accumulation and an existing Impact combination is determined by the individual combination and the revised shared physical combination framework.

### Expiration

Transition back into ordinary Impact or Fracture upon combination expiration is not a universal rule. Each individual combination determines its applicable expiration behavior. Expiration can remove an activation restriction and therefore triggers immediate eligibility reevaluation.

### Remembered Constituent Records

Preserve sufficient constituent records for individual combination scaling, improvement, attribution and possible cleansing reconstruction. Distinguish incorporated primary records, incorporated enhancement records where present, and incorporated secondary records from independently retained ordinary records. Do not duplicate retained values as additional ordinary active reductions.

See [[Status Combinations]], [[Status Cleansing]], [[Status Stacking]] and [[Status Duration]].

## 35. Impact Combination Cleansing

Follow the revised shared physical combination cleansing framework and the individual combination's explicit rules rather than the older exclusive-owner FIFO restoration procedure.

### Constituent Reconstruction

For combinations using proportional reconstruction, reconstruct ordinary constituent contributions for their respective contributing groups from currently retained values: 50% of each group's applicable retained constituent value divided over three ordinary stacks per contributed constituent, with strongest-three comparison where applicable.

Preserve appropriate stored properties, category and attribution according to the applicable individual reconstruction rules. Impact's calculated flat reduction and its stored offensive DMG are distinct properties. Do not invent a conversion formula for specialized stored values, or assume that incorporated enhancement percentage points can be converted directly into ordinary flat reduction. Follow the applicable individual combination note and [[Status Cleansing]].

### Independently Accumulated Impact

Compare eligible reconstructed records with independently accumulated ordinary records according to the applicable reconstruction rule, rather than adding free records above its specified count.

Reconstructed ordinary Impact does not itself retain Fracture enhancements, default Fracture percentage-based reductions or combination-specific modifiers. Apply its ordinary status duration according to the relevant reconstruction rules.

The interaction of reconstruction with independently accumulated primary, enhancement and secondary records remains a synchronization topic for [[Status Cleansing]]. No additional secondary reconstruction, redistribution or enhancement-conversion formula is established here. Where cleansing reduces completed primary below six, discard remaining secondary according to the universal threshold-loss rule.

### Complete Entity Cleansing

Complete entity cleansing removes reconstructed ordinary constituent records and all applicable ordinary Impact layers within its scope, in addition to the applicable combination effects.

### World Stabilization

Combination cleansing does not itself trigger a new Impact Stabilization restriction. Existing stabilization remains unaffected. Individual combination-specific rules remain applicable.

See [[Status Cleansing]], [[Status Duration]] and [[World Stabilization]].

## 36. Impact Stabilization

Impact Stabilization restricts applicable Impact combination activation. Follow the revised enemy-wide/shared physical framework and individual combination exceptions in [[World Stabilization]], rather than treating legacy personal and party-wide restrictions as universal.

### Ordinary Accumulation During Stabilization

Where stabilization restricts combination activation rather than ordinary application, the following remain possible:

- Ordinary Impact applications and primary accumulation.
- Reaching Fracture (0) and progressing independent enhancement records.
- Secondary accumulation through ordinary overflow.
- Eligible replacement and duration refreshing.
- Retained ordinary Impact and Fracture effects.

Prepared sets are not consumed solely because activation is blocked. They continue their ordinary timer and decay behavior.

### Application Restrictions

Where an individually established restriction prevents ordinary Impact application itself, it prevents accumulation and replacement of all three ordinary layers, refreshing either timer and associated successful application credit. Guaranteed applications do not inherently bypass such a restriction.

A combination-only restriction does not automatically impose an ordinary application restriction.

### Automatic Reevaluation

Immediately reevaluate prepared Impact combinations when applicable stabilization expires or a blocking active combination ends. No additional application is required if the prepared sets remain complete and otherwise eligible. Resolve priority through the universal hierarchy, including primary-first selection when both pools qualify for the same combination.

### Unaffected Mechanics

A combination-only restriction does not inherently prevent direct Impact DMG, ordinary attacks, abilities, other status applications or ordinary Impact/Fracture effects. Any individually established application restriction applies only within its actual scope.

### Individual Stabilization Timing

Each Impact combination determines its applicable stabilization duration and timing relative to active and lingering phases. Natural Fracture or ordinary Impact decay does not itself trigger stabilization.

See [[World Stabilization]], [[Status Combinations]] and the individual combination notes.

## 37. Visual Representation

### Ordinary Impact

Ordinary Impact requires readable representation of:

- Active primary stack count.
- Remaining shared primary duration.
- Physical and magical reduction distribution where applicable.

### Fracture

Fracture's displayed stack count represents its actual enhancement progression.

- Fracture begins at zero enhancements.
- The six active primary flat-reduction records do not count toward the displayed enhancement stack number.
- Additional enhancement records increase the displayed progression up to six.
- Natural enhancement decay and limited enhancement cleansing decrease the displayed progression.
- Fracture (0) remains distinguishable from ordinary incomplete Impact.

### Secondary Accumulation

Distinguish the effectless secondary progression from primary Impact and enhancement progression. Communicate its independent duration and relevant stack count without implying that secondary provides additional active DEF reduction. Exact representation and layout remain deferred to the general status visual design.

Internal stored offensive values are not displayed. Successful stack improvement should produce subtle visual feedback such as a glow. No precise secondary icon or numeric strength display is established here.

### Additional Visual Requirements

- Transition from Impact into Fracture.
- Enhancement progression and replacement feedback.
- Reversion from Fracture into ordinary Impact.
- Natural enhancement, primary and secondary decay.
- Partial and complete cleansing.
- Combination activation and eligible constituent reconstruction.
- Applicable Impact Stabilization.

Exact physical and magical stack presentation and final visual identity remain undecided.

See [[Status Visuals]].

## 38. Lore

Impact represents damage to the physical or magical defensive structure of an entity.

Repeated active applications increasingly compromise structural integrity. Fracture represents an enhanced state in which the defensive structure has been significantly compromised. Further retained enhancement applications deepen this structural damage.

Gradual status decay represents the world attempting to stabilize the affected entity again. Continued successful Impact applications actively counteract this stabilization. The transition from Fracture back into ordinary Impact represents gradual restoration of structural integrity rather than immediate recovery.

Ordinary status decay is distinct from explicit World Stabilization restrictions associated with physical combinations.

Secondary accumulation represents prepared contributions for subsequent combinations without granting another independent active set of defensive reductions. Its precise narrative and visual representation remains open.

## 39. Current Parameter Overview

| Parameter | Current Value | Classification |
|---|---|---|
| Maximum primary stacks | 6 | Established |
| Maximum secondary stacks | 6 | Established |
| Secondary ordinary DEF reduction | None | Established |
| Enhanced status | Fracture | Established |
| Starting enhancement stacks | 0 | Established |
| Maximum enhancement stacks | 6 | Established |
| Active flat-reduction records during Fracture | 6 primary records | Established |
| Enhancement flat DEF reduction | None independently | Established |
| Default physical DEF reduction | 10% | Current design |
| Default magical DEF reduction | 10% | Current design |
| Additional DEF reduction per enhancement | 2.5% corresponding category | Current design |
| Maximum individual percentage reduction per DEF type | 25% | Derived current value |
| Ordinary Impact base duration | Undetermined | Balancing |
| Natural decay intervals | Undetermined | Balancing |
| Flat DEF reduction formula | Undetermined | Balancing |
| Dedicated total DEF reduction cap | None | Current design |
| Individual stack replacement | Strictly stronger stored offensive DMG; FIFO among equally weak retained candidates | Established |
| Enhancement accumulation | Independent after primary completion | Established |
| Secondary accumulation | Simultaneous with enhancement eligibility after primary completion | Established |
| Shared timer | Primary and enhancement | Established |
| Secondary timer | Independent | Established |
| Refresh formula | Maximum of eligible remaining and incoming duration | Established |
| Secondary refresh | Successful overflow only | Established |
| Natural primary-side decay | FIFO enhancement first, then FIFO primary | Established |
| Natural secondary decay | Independent FIFO | Established |
| Ordinary limited cleansing | Both ordinary pools; enhancement first on primary side | Established |
| Primary threshold loss through natural decay or cleansing | Discard secondary | Established |
| Primary consumption by combination | Incorporate enhancement; preserve secondary | Established |
| Secondary consumption by combination | Preserve primary and enhancement | Established |
| Both physical pools eligible for same combination | Primary first | Established |
| Combination eligibility | Fracture (0) or completed secondary | Established |
| Completed pool timestamp | Preserved during replacement and refresh | Established |
| Rejected weaker application contribution credit | Applicable | Established |

## 40. Special Rules & Exceptions

Impact possesses the following established individual mechanics:

- Stored flat DEF reduction is calculated using originating non-critical offensive DMG and original corresponding DEF. Higher original DEF reduces the strength of otherwise identical Impact applications.
- Critical hits do not increase Impact's flat or percentage-based DEF reduction. No independent critical DEF reduction roll is introduced.
- Flat DEF reduction can reduce effective DEF below zero. No dedicated universal total DEF reduction cap currently exists.
- Fracture begins at zero enhancements when six primary stacks are retained, granting initial 10% physical and 10% magical DEF reduction.
- Six primary flat-reduction records remain distinct from up to six enhancement records. Each enhancement adds 2.5% corresponding percentage-based reduction, not another independent flat reduction.
- Subsequent applications to completed primary progress enhancement and primary/secondary overflow independently. Available enhancement slots can be filled without replacing a primary record.
- Strictly higher stored offensive DMG is required for individual replacement. Intrinsic DEF reduction strength does not determine retention. Equal incoming values do not replace; FIFO selects among equally weak retained candidates.
- Successful non-replacing applications can refresh eligible timers and grant applicable application credit.
- Primary and enhancement share one timer. Secondary is effectless and has an independent timer; only successful overflow replenishes or refreshes it.
- Natural primary-side decay and applicable limited primary-side cleansing remove enhancements through FIFO before primary records. Secondary naturally decays independently and is also subject to ordinary cleansing.
- Natural or cleansing loss of completed primary discards secondary; valid combination consumption of primary preserves secondary.
- Fracture (0) or completed secondary is sufficient to fulfill the ordinary physical completion requirement for Impact combinations. When both qualify for the same combination, primary is consumed first and its enhancements are incorporated according to the individual combination. Secondary consumption leaves primary and enhancements intact.
- Completion timestamps remain stable through ordinary refreshing, enhancement progression and replacement. Universal combination priority and exact-tie random selection apply.
- Explicit individual combination and weapon mechanics may establish further exceptions.

The previous unenhanced-primary replacement model, intrinsic-first comparison, equal incoming individual replacement, immediate primary-record cleansing while enhancements remain, and exclusive-owner FIFO reconstruction as a universal default are superseded by the revised mechanics.

## Remaining Development

### Numerical Balancing

- Exact individual flat DEF reduction formula and negative DEF calculation.
- Ordinary Impact and Fracture base duration, secondary duration configuration and decay intervals.
- Final default and enhancement percentage-based reductions.
- Potential future DEF reduction limitations.
- Evaluate strict stored-offensive-DMG retention, independent Fracture enhancement accumulation and simultaneous secondary accumulation.
- Evaluate persistent powerful primary, enhancement and secondary values.
- Evaluate status application contribution weighting.

See [[Status Balancing]].

### Cross-System Development

- General Defense interactions.
- Independent Stability Barrier DEF and overflow interactions.
- Synchronize individual Impact combination effects, scaling, incorporation of independent enhancement records and secondary consumption with their reviewed individual mechanics.
- Preserve the established non-critical reduction calculation while reconciling applicable stored offensive comparison records; no new critical scaling formula is introduced.
- Reconcile independent enhancement/secondary layers, completion timestamps and ordinary pool ownership-context merges.
- Reconcile limited-cleansing scope and count allocation, reconstruction of specialized stored values and interaction with independently accumulated ordinary pools; no new allocation or reconstruction formula is introduced.
- Reconcile older stabilization and exclusive-ownership descriptions with the revised shared physical combination framework and individual exceptions.
- Remaining individually established application-restriction edge cases.
- Final participation weighting of defensive status applications.

See [[Status Consolidation]].

### Visual Development

- Ordinary Impact icon and Fracture icon.
- Physical and magical stack representation.
- Distinct primary, enhancement and effectless secondary progression representation and appropriate timer information.
- Impact application and Fracture completion VFX.
- Enhancement progression, natural decay and cleansing feedback.
- Subtle successful improvement feedback without revealing stored offensive DMG.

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

- [[Slash]]
- [[Puncture]]

### Fundamental Elemental Statuses

- [[Fire]]
- [[Ice]]
- [[Lightning]]
- [[Poison]]

### Impact Combinations

- [[Thermal Fracture]]
- [[Shatter]]
- [[Disruption]]
- [[Corrosion]]

### Related Gameplay Systems

- [[Damage Calculation]]
- [[Critical Hits]]
- [[Stability Barrier System]]
- [[Attack Principles]]
- [[Targeting and Aggro]]
- [[Participation and Loot]]
- [[Party]]

### Development

- [[Status Consolidation]]
- [[Status Balancing]]
- [[Status Visuals]]
