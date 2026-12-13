# Frozen Wounds

**Combination:** [[Ice]] + [[Slash]]  
**Family:** Elemental + Physical (Slash)  
**Identity:** Enhanced critical damage during Freeze, followed by empowered Slash DoT  
**Activation:** Eligible completed six-stack Ice set and Laceration within the same eligible group  
**Phases:** Associated Freeze → Enhanced Slash DoT  
**Enhanced DoT duration:** 5 seconds (provisional)  
**Ownership:** Shared enemy condition; occupies the single enemy-wide Slash combination slot  
**Combination-specific cooldown:** None  
**World Stabilization:** Enemy-wide Slash Stabilization (5 seconds, provisional) upon natural expiration of the enhanced DoT phase  
**Design status:** Individual mechanical review complete and reconciled (Q16–33, Q57–61 and universal physical combination decisions); numerical balancing and implementation pending.

---

## 1. Overview

Frozen Wounds consumes accumulated Ice and Laceration to establish a two-phase physical combination. During its associated Freeze, critical hits against the enemy benefit from an increased Critical DMG multiplier. Once that Freeze ends, the retained Slash and Ice contributions become an enhanced Slash DoT. Both constituents can be improved by all eligible players during either phase, without resetting progression or duration.

The combination remains offensively useful if Freeze is prevented: it immediately enters the enhanced DoT phase instead.

## 2. Design Philosophy

Unlike [[Cauterization]], which converts accumulated damage into an immediate burst, Frozen Wounds rewards preparation during a limited crowd-control window and sustained damage after thawing.

Its distinctive mechanics are:

- A temporary enemy-side Critical DMG bonus during its own Freeze.
- Dynamic improvement of retained Slash and Ice values during both phases.
- A dynamically improvable Ice contribution distributed proportionally across retained Slash values.
- A subsequent fixed-duration enhanced Slash DoT.

---

## 3. Activation and Eligibility

- Requires an eligible completed six-stack Ice set and six-stack Laceration from the same eligible group, including a solo player. Members of one party may supply either constituent.
- The enemy-wide Slash combination slot must be free and Slash Stabilization must not prevent activation.
- Combination eligibility is checked before the applicable ordinary sixth-stack payoff.
- Activation occurs automatically under [[Status Combinations]], subject to ordinary eligibility and explicit combination immunity.
- Consume both completed constituent sets only upon successful initial activation.
- Preserve unrelated effects and independently accumulated pools except where explicitly incorporated by this combination.
- Failed or ineligible activation does not independently consume constituents. The separate improvement rules below govern subsequent applications.
- Other physical families and group-centered elemental combinations may coexist according to their requirements.

## 4. Constituent Storage

Maintain six individual retained Slash stacks and six individual retained Ice stacks. Each retains its stored offensive value, damage category, critical calculation, individual contributor attribution and applicable group association.

Keep Ice's original stored offensive values, category distribution, critical properties and attribution separately identifiable, even though its offensive contribution is later converted into Slash DMG. This is necessary for attribution, individual improvement and cleansing reconstruction.

The incorporated Laceration stops dealing ordinary DoT. Its suspended ticks do not accumulate into a later burst or additional stored damage.

Both constituent sets are dynamically improvable throughout the combination's lifetime. Neither undergoes independent ordinary stack decay. The total Ice contribution is distributed dynamically under Section 9, not permanently assigned to individual Slash components.

## 5. Frozen Phase — Associated Freeze

Frozen Wounds attempts its own Freeze using ordinary [[Ice]] rules, including applicable duration, resistance, immunity and Stability Barrier protection. The associated Freeze is independent of unrelated Freeze effects.

The Frozen Phase lasts only while this particular associated Freeze remains effective. Another ordinary Freeze or another combination's Freeze cannot maintain Frozen Wounds' Frozen Phase after its own Freeze ends.

During this phase:

- Incorporated Laceration does not tick.
- The associated Freeze provides its ordinary applicable Final Critical Chance vulnerability.
- Frozen Wounds provides the additional Critical DMG bonus defined below.
- Eligible Slash applications and completed Ice sets can improve their respective incorporated components.
- Ordinary Ice accumulation remains independent until completion; neither Ice nor Slash improvement extends, retries or restores this associated Freeze.

## 6. Critical DMG Bonus

During the effective Frozen Phase, add **+1.0** to the applicable Critical DMG multiplier of critical hits against the affected enemy, provisionally.

Examples: 1.5× becomes 2.5×; 2.0× becomes 3.0×; 2.5× becomes 3.5×.

- Applies to eligible critical attacks and applicable Slash application critical calculations.
- Benefits all eligible attacking players, including players outside the initiating party and players who did not contribute to the combination.
- Does not increase global player Critical DMG outside attacks against the affected enemy.
- Does not turn non-critical hits into critical hits.
- Ends immediately when Frozen Wounds' associated Freeze ends.
- Previously stored critical offensive values remain preserved after the bonus ends.

The ordinary Freeze-derived Final Critical Chance vulnerability remains subject to its own established rules. The +1.0 Critical DMG multiplier is an additional Frozen Wounds-specific effect.

## 7. Incorporated Slash Improvement

During either phase, every eligible player's successful Slash application directly attempts to improve the six incorporated Slash components instead of building an independent ordinary Slash pool.

- Calculate the incoming Slash component using ordinary offensive and critical rules, including the active Frozen Wounds Critical DMG bonus where eligible during the Frozen Phase.
- Compare its stored Slash value with the weakest currently retained Slash component, before allocated Ice and target-side mitigation.
- Replace that component if the incoming value is equal or stronger; incoming values take priority on equality. Selection among equally weak existing stacks follows universal retention rules.
- Discard a weaker incoming stack for retention purposes, without independent accumulation. Ordinary application-related DMG and participation credit remain credited even if replacement fails.
- Maintain exactly six incorporated Slash components.
- Preserve the incoming component's damage category, stored critical properties and contributor records on replacement.
- Recalculate proportional Ice allocation after every successful replacement. During the enhanced DoT phase, update subsequent tick damage without resetting the tick timer.

Attacks that do not successfully apply Slash do not improve the incorporated components. Slash replacement alone does not increase total stored Ice. No improvement extends or restarts either phase.

## 8. Activating Slash Application — Individual Exception

If a Slash application completes the requirements for Frozen Wounds and the associated Freeze succeeds, that activating Slash application may benefit from the additional +1.0 Critical DMG multiplier.

Recalculate the triggering Slash component's applicable critical damage with the bonus rather than inserting an additional seventh Slash component or counting the same application twice.

- This is an explicit exception to the proposed general subsequent-hit progression principle.
- An Ice-triggered activation does not retroactively grant the bonus to previously stored Laceration components.
- If Freeze is prevented, no Frozen Phase bonus or special triggering-stack improvement applies.

Exact integration of the triggering application, replacement comparison and critical calculation into universal event ordering remains an implementation review topic. No additional independent critical roll for the entire stored set is implied.

## 9. Dynamic Ice Distribution

The total incorporated Ice offensive contribution is the current sum of the six retained Ice values after applicable conversion scaling. Both this total and its allocation across the six Slash components can change through constituent improvement.

Let S_i denote the currently retained offensive value of Slash component i, and I denote the total applicable incorporated Ice contribution after its provisional conversion scaling.

**Allocated Ice contribution_i = I × S_i / sum(S_1 … S_6)**

Recalculate the distribution after every successful Slash or Ice component replacement. The incorporated Ice contribution follows the damage category of the Slash component to which it is allocated for the enhanced DoT.

Illustration (values refer to the same comparable offensive scaling basis):

| Slash component | Stored Slash value | Allocated Ice contribution |
|---:|---:|---:|
| 1 | 1,000 | 600 |
| 2 | 1,000 | 600 |
| 3 | 1,000 | 600 |
| 4 | 2,000 | 1,200 |
| 5 | 2,000 | 1,200 |
| 6 | 3,000 | 1,800 |
| Total | 10,000 | 6,000 |

In this illustration, the total Ice contribution remains 6,000 if only Slash values or their category distribution change. Ice improvement can increase that total and update retained attribution. No Ice contribution is duplicated, depleted or independently amplified merely by redistribution. Preserve the currently retained Ice contributors' attribution across redistribution.

The exact Ice conversion coefficient, common scaling basis, rounding and zero-total fallback are implementation or balancing considerations; the proportional distribution principle is established.

## 10. Transition Upon Thawing

When Frozen Wounds' own associated Freeze ends:

- End its Frozen Phase immediately.
- Remove its additional Critical DMG bonus.
- Continue permitting both Slash and Ice improvement.
- Use the six currently retained Slash values and the current dynamic Ice distribution to establish the enhanced Slash DoT.
- Start the provisional five-second enhanced DoT phase.

Unrelated effective Freeze or other crowd-control effects may continue independently. They do not delay this transition or restore the completed Frozen Phase.

If the associated Freeze is interrupted or loses effectiveness through ordinary Ice mechanics, the same transition applies. Any separate resulting Slow follows ordinary Ice rules and does not itself constitute an effective Frozen Phase.

## 11. Prevented Freeze

Frozen Wounds can activate even if its associated Freeze is prevented by resistance, immunity or Stability Barrier protection.

In this case:

- Skip the Frozen Phase.
- Immediately establish the enhanced Slash DoT from the retained constituent values.
- Do not grant the +1.0 Critical DMG bonus.
- Do not grant a special activating Slash improvement or critical enhancement opportunity.
- Do not retry the Freeze during the resulting enhanced DoT phase because protection later ends or a constituent improves. Both constituents remain improvable.

Applicable independent ordinary Ice fallback effects follow their own rules; no fallback Slow grants Frozen Wounds' Frozen Phase benefits.

## 12. Enhanced Slash DoT — Damage Construction

The enhanced DoT incorporates the six retained Slash components and their proportionally allocated Ice contributions.

For now, convert the incorporated Ice contribution entirely into Slash DMG. The resulting enhanced DoT therefore uses Slash as its Damage Type and inherits Slash's provisional complete corresponding DEF penetration, including its converted Ice contribution.

- The physical or magical Damage Category of each resulting contribution follows its corresponding retained Slash component.
- Preserve original stored Slash and Ice critical calculations.
- Do not perform another independent critical roll upon thawing or on each enhanced DoT tick merely because conversion occurred.
- Do not reapply previously resolved critical multipliers to stored values.
- Retain the distinct original offensive records and contributor shares for attribution and cleansing.

Illustrative construction: the applicable enhanced offensive value for each retained component derives from its stored Slash value plus its allocated converted Ice contribution. Exact conversion to DPS or damage per tick remains provisional and subject to balancing.

## 13. Enhanced DoT Duration and Tick Behavior

- The enhanced DoT lasts five seconds, provisionally.
- Retain all six incorporated components throughout this phase; no ordinary gradual Slash stack decay applies to the combination's internal values.
- The effect is a single enhanced Slash DoT rather than six independently expiring ordinary Slash effects.
- Its offensive values dynamically update after successful Slash or Ice constituent replacement. Subsequent ticks use the current retained values and current proportional Ice allocation; previously resolved ticks remain unchanged. Do not reset the existing tick timer, extend duration or restart the phase.
- Resolve periodic damage using applicable current target-side properties and ordinary status damage rules, including its established DEF penetration exception.
- No additional Critical Chance or Critical DMG vulnerability originates from the enhanced DoT phase itself.
- Apply universal duration, tick and expiration principles except where the combination's independent two-phase lifecycle explicitly differs.

Tick interval, exact first/final tick scheduling and rounding remain implementation or balancing considerations.

## 14. Damage Resolution and Representation

Resolve applicable physical and magical enhanced Slash contributions using [[Status Damage]] and [[Damage Calculation]]. Preserve their distinct category properties and original attribution.

The enhanced DoT inherits ordinary Slash resistance and Stability Barrier interactions for its converted damage, not a separate Ice damage resistance calculation for the converted portion. Ordinary Ice resistance remains relevant to the associated Freeze according to [[Ice]].

Use **Composite DMG Representation** where appropriate to present the resolved components of a single coherent enhanced DoT tick as one damage number. This presentation convention does not itself change mitigation, attribution or damage-event grouping. Do not combine unrelated simultaneous damage events merely for presentation.

## 15. Independent Ordinary Accumulation and Elemental Priority

Ordinary Ice accumulates independently in group-specific pools during both phases until six stacks are reached. Evaluate other eligible combinations before routing a completed Ice set to incorporated improvement (Section 18).

During both phases, new successful Slash applications directly attempt incorporated improvement. Previously existing ordinary pools belonging to independent groups are not automatically consumed by activation; their ordinary lifecycle follows [[Slash]] and the revised physical-family rules.

Other elemental combinations and physical combinations in available families remain possible. Ordinary Ice accumulation and constituent improvements do not extend the associated Freeze. During enemy-wide Slash Stabilization after natural expiration, ordinary Slash may accumulate normally.

## 16. Shared Ownership and Participation

Frozen Wounds is a shared enemy condition, occupying the single enemy-wide Slash combination slot. No other Slash combination can coexist on that enemy while it is active.

Initial activation requires both completed constituent sets from the same eligible group. All eligible players can improve either constituent in both phases regardless of party membership or original contribution. Repeated contributions are permitted. There is no exclusive owner, ownership transfer, once-per-party restriction, complete combination replacement or cross-party duration refreshing.

Other physical families and group-centered elemental combinations remain independent. All eligible attackers benefit from the Frozen Phase critical bonus. Preserve individual contributor and applicable group records for each retained stack; treatment of party membership changes remains a universal audit topic.

## 17. Individual Strength Comparison

Compare incoming and retained stacks of the corresponding constituent using the universal stored-value comparison, before target mitigation and before conversion or proportional Ice allocation. Equal or stronger incoming values can replace the weakest eligible retained value. Do not compare entire combination packages, remaining lifetime damage or enhanced DoT DPS to determine replacement.

A successful replacement changes only the relevant constituent records, with subsequent recalculation of the proportional Ice allocation and enhanced DoT values. Equal-value replacement may change attribution without changing numerical strength. No complete combination replacement is permitted.

## 18. Dynamic Ice Improvement

When an eligible group completes six ordinary Ice stacks during either phase:

1. Evaluate other eligible combinations first, including group-centered elemental combinations and physical combinations in available physical-family slots.
2. If another eligible combination can activate, resolve it according to universal priority rules. Do not duplicate its consumed stacks for improvement.
3. Otherwise, if eligible active physical combinations incorporating Ice exist, compare incoming Ice stacks individually against eligible retained Ice values, prioritizing the weakest corresponding retained stacks across those combinations.
4. Replace weaker or equal retained stacks with incoming stacks. Each incoming stack may be incorporated at most once.
5. Consume the entire completed incoming Ice set, including unused or insufficiently strong stacks. Suppress the ordinary sixth-stack payoff even if no replacement succeeds.
6. If Frozen Wounds receives any replacement, recalculate its total converted Ice contribution and proportional distribution. During enhanced DoT, subsequent ticks use the updated values without resetting the tick timer.

If Frozen Wounds is the only eligible improvement target, retain the six strongest Ice values from the six retained and six incoming stacks, prioritizing incoming stacks on equality. If several combinations contain Ice, distribute incoming stacks individually by weakest-value priority rather than duplicating the completed set. Exact processing order and cross-target ties are deferred to the Core Mechanics audit.

If neither an alternative combination nor an applicable improvement target exists, ordinary elemental completion follows [[Ice]].

## 19. Improvement Boundaries and Phase Preservation

- Both constituents are improvable throughout both phases, including when Freeze was prevented.
- Improving either constituent does not refresh or extend the associated Freeze or enhanced DoT duration, retry or restore Freeze, or restart the combination.
- Do not reset enhanced DoT tick timing or retroactively change resolved damage.
- Preserve the original triggering Slash exception under Section 8; later applications follow the ordinary current-phase critical rules.
- Recalculate offensive allocation without a new independent critical roll merely because a constituent changed.
- Preserve unrelated Freeze, Slow and other independently established effects according to their ordinary rules.
- No complete package replacement or second combination instance is generated by improvement.

## 20. Attribution and Contribution Preservation

Retained Slash and Ice components preserve their respective contributing players' applicable offensive records and group associations. Successful individual replacement updates only the replaced stack's future attribution.

The current Ice contributors retain attribution as the converted Ice offensive allocation moves between Slash components or damage categories. Dynamic redistribution does not transfer Ice credit to Slash contributors.

Attribute actual enhanced DoT damage according to the currently retained offensive contributions and applicable category-specific mitigation. Ordinary application damage and participation credit remain credited even for incoming stacks that are not retained. Previously earned actual damage and historical participation remain preserved after later replacements; do not grant fictitious DoT damage credit for a rejected stack.

Universal rules govern departure, death, party transitions and reward eligibility. Preserve advanced post-death contribution testing requirements under [[Participation and Loot]] and [[Status Balancing]].

## 21. Resistance, Immunity and Stability Barriers

The associated Freeze uses ordinary Ice resistance, immunity and Stability Barrier protection rules. Prevention or premature loss of the associated Freeze results in the enhanced DoT transition described above.

The enhanced DoT is Slash damage, including the converted Ice portion for now. Apply ordinary Slash damage resistance and applicable target-side modifiers. Its provisional complete corresponding DEF penetration does not independently bypass Stability Barriers.

No combination-specific additional Barrier penetration, protection cost or damage immunity exception is established here. Explicit combination immunity follows universal rules.

## 22. Cleansing — Proportional Constituent Reconstruction

Cleansing Frozen Wounds during either phase follows the revised universal physical combination reconstruction framework.

1. Remove the active combination and its dependent effects (its associated Freeze and critical bonus or enhanced DoT as applicable). Preserve unrelated effects.
2. Reference current retained Slash and Ice storage, including successful improvements in either phase. Use Ice values before conversion or proportional redistribution; do not reconstruct from enhanced DoT damage or projected future ticks.
3. Attribute each constituent's current retained values to its contributing groups, preserving individual contributor attribution within each group.
4. Retain 50% of each contributing group's stored value per contributed constituent and divide evenly across three reconstructed ordinary stacks of that constituent for that group.
5. Proportionally preserve original damage category distributions, applicable stored critical properties and individual contributor attribution.
6. Compare reconstructed stacks with independently accumulated ordinary stacks of the same constituent and group through strongest-value retention, retaining the strongest three where applicable.
7. Establish the applicable ordinary default durations.

**Reconstructed value per stack = Current group-specific stored constituent value × 0.5 ÷ 3.**

Each group receives three ordinary stacks per constituent to which it has currently retained contributions. A group contributing only Ice receives only reconstructed Ice; replaced or rejected historical contributions do not enter reconstruction.

Do not restore Laceration, the Frozen Wounds-specific Freeze or enhanced DoT merely through reconstruction. Do not create new World Stabilization through cleansing. Complete entity cleansing removes restored stacks as well. Resolve the entire cleansing event before reevaluating combinations. Ordinary FIFO decay and limited ordinary stack cleansing are unaffected.

Specialized ordinary Ice restoration and mixed-category record representation remain subject to the universal cleansing/stacking audit. See [[Status Cleansing]], [[Status Ownership]] and [[Status Stacking]].

## 23. Natural Expiration and Slash Stabilization

The Frozen Phase ending is a transition, not natural expiration of the entire physical combination.

Upon natural expiration of the enhanced DoT phase:

- Remove Frozen Wounds and its retained constituent storage and end future enhanced DoT damage.
- Release the enemy-wide Slash combination slot.
- Establish enemy-wide Slash Stabilization for five seconds, provisionally, under [[World Stabilization]].
- Prevent all players and groups from activating another Slash combination on that enemy during stabilization, while permitting ordinary Slash accumulation and Laceration progression.
- Do not inherently prevent Impact, Puncture or elemental combinations.
- Automatically reevaluate prepared eligible combinations upon stabilization expiration.

No stabilization is triggered by phase transition, cleansing or individual improvement. Existing World Stabilization cannot be cleansed and is unaffected by ordinary resistance or duration modifiers. Personal and party-wide physical stabilization rules are superseded. No separate lingering phase or combination-specific cooldown is introduced.

## 24. Lifecycle Summary

1. Fulfill completed Ice and Laceration requirements in the same eligible group.
2. Check the enemy-wide Slash slot, stabilization and applicable activation eligibility.
3. Consume constituents and establish six individually retained stacks of each constituent.
4. Attempt associated Freeze using ordinary Ice rules.
5. If Freeze succeeds, grant the Frozen Phase bonus, including the activating Slash exception where applicable; otherwise enter enhanced DoT immediately.
6. Throughout both phases, allow eligible individual Slash improvements and completed Ice-set improvements after alternative combination evaluation. Recalculate proportional Ice allocation whenever either constituent changes.
7. When the associated Freeze ends, remove the bonus and begin enhanced DoT for the provisional five-second duration.
8. Resolve enhanced DoT ticks from the current retained values; improvements never restart tick timing, duration or phase.
9. On natural expiration, remove the combination and trigger enemy-wide Slash Stabilization; reevaluate prepared combinations when it expires. On cleansing, apply proportional constituent reconstruction instead.

Precise event ordering remains an implementation consideration.

## 25. PvP and Encounter Interactions

Frozen Wounds is intended for both PvE and PvP, using the same fundamental mechanics. Ordinary individual enemy, boss and player resistance or immunity rules apply.

Encounter-specific limitations, dynamic multiplayer improvement strength and numerical adjustments remain deferred to testing. No new boss or PvP restriction is established solely by this consolidation.

---

## 26. Parameter Overview

| Parameter | Current design |
|---|---|
| Ice requirement | Eligible completed six-stack Ice set |
| Slash requirement | Laceration (six stacks) |
| Initial activation | Both sets from same eligible group |
| Ownership | Shared enemy condition; one Slash combination per enemy |
| Associated Freeze | Ordinary Ice rules |
| Frozen Phase ends | When its own effective Freeze ends |
| Critical DMG bonus | +1.0 multiplier, provisional |
| Bonus beneficiaries | All eligible attacking players |
| Incorporated Slash improvement | All eligible players, both phases, immediate individual replacement |
| Ice improvement | Both phases; completed set, other combinations first, distributed individual replacement |
| Improvement retention | Strongest value; equal incoming replaces weakest |
| Rejected Slash improvement | No independent accumulation; ordinary damage and contribution preserved |
| Ice improvement consumption | Entire completed set; ordinary sixth payoff suppressed even if no improvement |
| Ice contribution total | Dynamic sum of six retained Ice stacks |
| Ice distribution | Proportional to current retained Slash values; updated on either constituent change |
| Activating Slash critical benefit | Yes when Freeze succeeds; no duplicate stack |
| Prevented Freeze | Immediate enhanced DoT; no Frozen Phase bonus |
| Enhanced DoT Damage Type | Slash, including converted Ice, for now |
| DEF penetration | Complete corresponding DEF penetration, for now |
| Additional critical roll on transition or improvement | None |
| Enhanced DoT duration | 5 seconds, provisional |
| Enhanced DoT internal stack decay | None |
| Enhanced DoT strength | Dynamically updated from retained constituents |
| Tick timer reset on improvement | None |
| Freeze or duration extension on improvement | None |
| Complete combination replacement or phase restart | None |
| Cleansing | 50% of each group's current retained value per contributed constituent; three ordinary stacks each |
| Ice reconstruction basis | Current retained Ice values before conversion |
| Slash Stabilization | Enemy-wide on natural enhanced DoT expiration; 5 seconds provisional |
| During stabilization | Ordinary Slash accumulation permitted |
| Stabilization expiration | Automatic combination reevaluation |
| Stored offensive values | Hidden from players |
| Improvement feedback | Subtle glow or similar |

## 27. Superseded Mechanics

- FIFO replacement of the oldest incorporated Slash component regardless of strength.
- Fixed one-sixth Ice allocation permanently attached to every Slash component.
- Constant total incorporated Ice contribution throughout the combination.
- Restricting constituent improvement to the owning party or Frozen Phase.
- Independent Slash accumulation from applications routed to active improvement.
- Maintaining the Frozen Phase through unrelated overlapping Freeze effects.
- Additional triggering Slash critical opportunity when Freeze is prevented.
- Exclusive group ownership, once-per-party participation, weaker contribution refreshes, whole-package DPS comparison, full replacement and repeated Freeze attempts.
- Multiple simultaneous physical combinations of the same physical family on one enemy.
- FIFO reconstruction or reconstruction exclusively for the current owning group.
- Personal and party-wide physical World Stabilization.

## 28. Numerical Balancing and Gameplay Testing

Transfer or reference these considerations in [[Status Balancing]]:

- Final Critical DMG bonus and enhanced DoT duration.
- Ice conversion coefficient and enhanced Slash DPS scaling.
- Enhanced DoT tick interval.
- Effectiveness of proportional Ice distribution with mixed damage categories.
- Strength of successful critical Slash improvements, including the activating application exception. Assess the difference between Frozen Phase and enhanced DoT improvement opportunities.
- Dynamic Slash and Ice improvement rates across both phases and resulting multiplayer DoT strength.
- Interaction with high attack frequency and coordinated groups.
- Cleansing reconstruction of improved offensive values and potential repeated-use exploitation.
- Boss and PvP adjustments, only if justified by testing.

## 29. Implementation and Core Mechanics Synchronization

Preserve the following topics for later implementation or universal audit rather than reopening the individual review:

- Deterministic activation, critical recalculation and comparison ordering for a triggering Slash application.
- Simultaneous thawing, eligible constituent improvement and tick/expiration ordering without resetting the tick schedule.
- Exact common offensive scaling basis, zero-value allocation and rounding for dynamic Ice distribution.
- Cross-combination elemental distribution order and weakest-value ties.
- Per-component attribution, group membership transitions and mixed physical/magical reconstructed stack records.
- Ordinary Ice cleansing/fallback effect integration.
- Reconcile [[Status Combinations]], [[Status Ownership]], [[Status Application]], [[Status Stacking]], [[Status Duration]], [[Status Damage]], [[Status Cleansing]], [[World Stabilization]], [[Slash]], [[Ice]] and [[Participation and Loot]] with the shared physical combination framework, proportional reconstruction and dynamic improvements.
- Synchronize Composite DMG Representation with [[Damage Calculation]], [[Status Damage]] and [[Status Visuals]].
- Synchronize hidden stored offensive values and subtle improvement feedback with [[Status Visuals]]; update [[Status Consolidation]] and [[Status Balancing]].

The revised universal rules supersede contradictory legacy rules pending synchronization of linked notes.

## 30. Visual and Audio Requirements

Use a distinct Frozen Wounds indicator and communicate its current phase and applicable remaining duration.

- Frozen Phase: recognizable frozen wounds and effective associated Freeze.
- Transition: clearly communicate the reopening of empowered wounds when the associated Freeze ends.
- Enhanced DoT: distinguish the empowered Slash damage from ordinary Laceration.
- Do not imply that Frozen Wounds still grants its Frozen Phase critical bonus when its associated Freeze has ended, even if an unrelated Freeze persists.
- Use Composite DMG Representation for coherent damage components where appropriate.

Successful individual stack improvement in either phase produces a subtle icon glow or comparable feedback, including equal-value replacement where applicable. Do not imply that improvements refresh duration or restore Freeze. Hide internal stored offensive values, including in tooltips. Follow the layered status indicator template established in [[Cauterization]]: identity, current phase and relevant duration/effect where appropriate, subtle improvement feedback and explanatory tooltip.

Exact icons, particles, animation, audio and detailed presentation remain deferred to [[Status Visuals]].

## 31. Design Status

The individual mechanical review is complete through Q16–33 and their clarifications, with the revised universal physical combination framework and reconciliation questions Q57–61 incorporated.

Both retained constituents are individually improvable during both phases by all eligible players. Ice allocation is recalculated whenever either constituent changes. Improvements do not extend or restart Freeze, change phase duration or reset enhanced DoT tick timing. The enhanced DoT uses current retained offensive values. The original activating Slash exception, provisional full Slash DEF penetration and two-phase identity are preserved.

Proportional cleansing reconstruction, enemy-wide Slash Stabilization and the new status visualization principles apply. Numerical balancing, implementation, universal documentation synchronization and gameplay testing remain pending. No further individual fundamental questions are required for now.

---

## Related Notes

### Constituents and combinations

- [[Slash]]
- [[Ice]]
- [[Cauterization]]
- [[Conductive Wounds]]
- [[Viral Wounds]]
- [[Venomous Stasis]]
- [[Shatter]]
- [[Frost Penetration]]

### Core Mechanics

- [[Status Application]]
- [[Status Stacking]]
- [[Status Duration]]
- [[Status Damage]]
- [[Status Ownership]]
- [[Status Resistance]]
- [[Status Combinations]]
- [[Status Cleansing]]
- [[World Stabilization]]

### External systems and development

- [[Damage Calculation]]
- [[Critical Hits]]
- [[Stability Barrier System]]
- [[Participation and Loot]]
- [[Party]]
- [[Attack Principles]]
- [[Targeting and Aggro]]
- [[Animation and Simulation Timing]]
- [[Status]]
- [[Status Consolidation]]
- [[Status Balancing]]
- [[Status Visuals]]
