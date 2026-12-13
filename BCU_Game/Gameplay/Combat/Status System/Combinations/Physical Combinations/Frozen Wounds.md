# Frozen Wounds

**Combination:** [[Ice]] + [[Slash]]  
**Family:** Elemental + Physical (Slash)  
**Identity:** Enhanced critical damage during Freeze, followed by empowered Slash DoT  
**Activation:** Eligible completed six-stack Ice set and Laceration within the same ownership context  
**Phases:** Associated Freeze → Enhanced Slash DoT  
**Enhanced DoT duration:** 5 seconds (provisional)  
**Ownership:** Enemy-wide; one active Frozen Wounds instance per enemy  
**Combination-specific cooldown:** None  
**World Stabilization:** Slash Stabilization upon natural expiration of the enhanced DoT phase  
**Design status:** Individual mechanical review complete (Q16–33 and follow-up clarifications); numerical balancing and implementation pending.

---

## 1. Overview

Frozen Wounds consumes accumulated Ice and Laceration to establish a two-phase physical combination. During its associated Freeze, eligible Slash applications can improve the stored wounds while critical hits against the enemy benefit from an increased Critical DMG multiplier. Once that Freeze ends, the retained Slash and Ice contributions become an enhanced Slash DoT.

The combination remains offensively useful if Freeze is prevented: it immediately enters the enhanced DoT phase instead.

## 2. Design Philosophy

Unlike [[Cauterization]], which converts accumulated damage into an immediate burst, Frozen Wounds rewards preparation during a limited crowd-control window and sustained damage after thawing.

Its distinctive mechanics are:

- A temporary enemy-side Critical DMG bonus during its own Freeze.
- Improvement of retained Slash values through eligible successful Slash applications.
- A constant total incorporated Ice contribution whose distribution changes dynamically with the retained Slash values.
- A subsequent fixed-duration enhanced Slash DoT.

---

## 3. Activation and Eligibility

- Requires an eligible completed six-stack Ice set and six-stack Laceration from the same eligible ownership context.
- Combination eligibility is checked before the applicable ordinary sixth-stack payoff.
- Activation occurs automatically under [[Status Combinations]].
- Ordinary ownership limits, participation restrictions, World Stabilization and explicit combination immunity apply.
- Consume the contributing completed sets upon successful activation or eligible cross-party contribution, according to the universal physical combination framework.
- Preserve unrelated effects and independently accumulated pools except where explicitly incorporated by this combination.
- Failed or ineligible activation does not independently consume constituents.

## 4. Constituent Storage

Maintain six retained Slash components and the total incorporated Ice offensive contribution. Each Slash component retains its applicable stored offensive value, damage category, critical calculation and original contributor attribution.

Keep Ice's original stored offensive values, category distribution, applicable critical properties and attribution separately identifiable, even though its offensive contribution is later converted into Slash DMG. This is necessary for attribution and cleansing reconstruction.

The incorporated Laceration stops dealing ordinary DoT. Its suspended ticks do not accumulate into a later burst or additional stored damage.

Unlike the superseded fixed assignment of one-sixth of Ice to each Slash component, the incorporated Ice contribution is dynamically distributed under Section 9.

## 5. Frozen Phase — Associated Freeze

Frozen Wounds attempts its own Freeze using ordinary [[Ice]] rules, including applicable duration, resistance, immunity and Stability Barrier protection. The associated Freeze is independent of unrelated Freeze effects.

The Frozen Phase lasts only while this particular associated Freeze remains effective. Another ordinary Freeze or another combination's Freeze cannot maintain Frozen Wounds' Frozen Phase after its own Freeze ends.

During this phase:

- Incorporated Laceration does not tick.
- The associated Freeze provides its ordinary applicable Final Critical Chance vulnerability.
- Frozen Wounds provides the additional Critical DMG bonus defined below.
- Eligible Slash applications can improve the incorporated Slash components.
- Ordinary Ice accumulation remains independent and does not extend this associated Freeze.

## 6. Critical DMG Bonus

During the effective Frozen Phase, add **+1.0** to the applicable Critical DMG multiplier of critical hits against the affected enemy, provisionally.

Examples: 1.5× becomes 2.5×; 2.0× becomes 3.0×; 2.5× becomes 3.5×.

- Applies to eligible critical attacks and applicable Slash application critical calculations.
- Benefits all eligible attacking players, including players outside the owning party and players who did not contribute to the combination.
- Does not increase global player Critical DMG outside attacks against the affected enemy.
- Does not turn non-critical hits into critical hits.
- Ends immediately when Frozen Wounds' associated Freeze ends.
- Previously stored critical offensive values remain preserved after the bonus ends.

The ordinary Freeze-derived Final Critical Chance vulnerability remains subject to its own established rules. The +1.0 Critical DMG multiplier is an additional Frozen Wounds-specific effect.

## 7. Incorporated Slash Improvement

Only members of the current owning party can improve the retained Slash components during the Frozen Phase, subject to applicable ordinary application eligibility and personal restrictions.

For now, their eligible successful Slash applications exclusively attempt to improve the six incorporated Slash components rather than simultaneously building an independent ordinary Slash pool.

Use strongest-value retention instead of the older FIFO replacement rule:

- Calculate the incoming Slash component using applicable ordinary Slash offensive and critical rules, including the active Frozen Wounds Critical DMG bonus where eligible.
- Compare its stored Slash value with the weakest currently retained Slash component.
- Replace that component if the incoming value is equal or stronger, following the applicable universal equal-value ordering rule.
- Reject a weaker incoming value without changing the retained values.
- Maintain exactly six incorporated Slash components.
- Compare Slash values before the allocated Ice contribution and target-side mitigation.
- Preserve the incoming component's own damage category, stored critical properties and original contributor attribution upon successful replacement.

Attacks that do not successfully apply Slash do not improve the incorporated components. The total stored Ice contribution does not increase through Slash replacement.

Other parties may continue accumulating their own ordinary Slash pools and preparing eligible combinations. They do not gain access to incorporated stack improvement merely by attacking the enemy or registering as a non-owning participant.

## 8. Activating Slash Application — Individual Exception

If a Slash application completes the requirements for Frozen Wounds and the associated Freeze succeeds, that activating Slash application may benefit from the additional +1.0 Critical DMG multiplier.

Recalculate the triggering Slash component's applicable critical damage with the bonus rather than inserting an additional seventh Slash component or counting the same application twice.

- This is an explicit exception to the proposed general subsequent-hit progression principle.
- An Ice-triggered activation does not retroactively grant the bonus to previously stored Laceration components.
- If Freeze is prevented, no Frozen Phase bonus or special triggering-stack improvement applies.

Exact integration of the triggering application, replacement comparison and critical calculation into universal event ordering remains an implementation review topic. No additional independent critical roll for the entire stored set is implied.

## 9. Dynamic Ice Distribution

The total incorporated Ice offensive contribution remains constant throughout the lifetime of the retained combination package. The allocation of this contribution across the six Slash components is dynamic.

Let S_i denote the currently retained offensive value of Slash component i, and I denote the total applicable incorporated Ice contribution after its provisional conversion scaling.

**Allocated Ice contribution_i = I × S_i / sum(S_1 … S_6)**

Recalculate the distribution after every successful Slash component replacement. The incorporated Ice contribution follows the damage category of the Slash component to which it is allocated for the enhanced DoT.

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

The total Ice contribution remains 6,000 even if the Slash values or their physical/magical distribution change. No Ice contribution is duplicated, depleted or independently amplified by replacement. Preserve the original Ice contributors' attribution across redistribution.

The exact Ice conversion coefficient, common scaling basis, rounding and zero-total fallback are implementation or balancing considerations; the proportional distribution principle is established.

## 10. Transition Upon Thawing

When Frozen Wounds' own associated Freeze ends:

- End its Frozen Phase immediately.
- Remove its additional Critical DMG bonus.
- Stop incorporated Slash improvement.
- Use the six currently retained Slash values and the final dynamic Ice distribution to establish the enhanced Slash DoT.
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
- Do not retry the Freeze during the resulting enhanced DoT phase solely because protection later ends.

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
- Its offensive values do not change through ordinary subsequent Slash or Ice applications.
- Resolve periodic damage using applicable current target-side properties and ordinary status damage rules, including its established DEF penetration exception.
- No additional Critical Chance or Critical DMG vulnerability originates from the enhanced DoT phase itself.
- Apply universal duration, tick and expiration principles except where the combination's independent two-phase lifecycle explicitly differs.

Tick interval, exact first/final tick scheduling and rounding remain implementation or balancing considerations.

## 14. Damage Resolution and Representation

Resolve applicable physical and magical enhanced Slash contributions using [[Status Damage]] and [[Damage Calculation]]. Preserve their distinct category properties and original attribution.

The enhanced DoT inherits ordinary Slash resistance and Stability Barrier interactions for its converted damage, not a separate Ice damage resistance calculation for the converted portion. Ordinary Ice resistance remains relevant to the associated Freeze according to [[Ice]].

Use **Composite DMG Representation** where appropriate to present the resolved components of a single coherent enhanced DoT tick as one damage number. This presentation convention does not itself change mitigation, attribution or damage-event grouping. Do not combine unrelated simultaneous damage events merely for presentation.

## 15. Independent Ordinary Accumulation

Ordinary Ice accumulation is independent in both phases. New ordinary Ice applications do not extend the combination's associated Freeze or change the incorporated Ice contribution.

During the Frozen Phase, eligible owning-party Slash applications exclusively attempt incorporated improvement for now, as specified in Section 7. Non-owning parties retain their ordinary accumulation opportunities.

During the enhanced DoT phase, ordinary Slash applications accumulate independently. They cannot directly improve the enhanced DoT or refresh it through ordinary stack application alone.

Preparation of further eligible combinations remains subject to ordinary physical combination ownership, participation and World Stabilization restrictions.

---

## 16. Ownership and Participation

Frozen Wounds is an enemy-wide physical combination. Only one active instance can exist on a given enemy. Its owning context ordinarily occupies that context's Slash combination ownership slot.

Independent eligible parties can submit contributions under [[Status Combinations]] and [[Status Ownership]]. A party can participate only once in the same active instance; replacement does not erase existing participant registrations. Non-owning weaker participation does not transfer ownership.

Other Slash combinations may coexist under the established physical combination ownership framework. Ordinary Ice and elemental combination ownership remain independent.

## 17. Strength Comparison

Compare the calculated **pre-mitigation enhanced DoT DPS** of an eligible incoming contribution against that of the currently retained Frozen Wounds package.

Include the retained Slash offensive values, applicable incorporated Ice conversion and stored critical calculations. During the Frozen Phase, use the currently retained improved Slash values and their dynamic Ice distribution for the existing package's prospective enhanced DoT strength.

Do not use remaining lifetime damage, currently applied target DEF, DMG Resistance, Vulnerability or Stability Barrier mitigation as the replacement metric.

- Weaker contribution: preserve the retained package and ownership.
- Equal or stronger contribution: replace the retained package and transfer ownership when otherwise eligible.

Exact numerical DPS scaling is deferred; the comparison metric is established.

## 18. Weaker Cross-Party Contributions

A successful eligible weaker contribution follows ordinary constituent consumption and participation rules. It does not create a new Frozen Wounds instance.

- Preserve the currently retained offensive values and dynamic Ice allocation.
- Preserve the owning context and existing future damage attribution.
- Preserve the current phase.
- Apply eligible duration refreshing under the universal longest-duration rule.
- Do not perform another Freeze attempt or generate another enhanced DoT.
- Register the contributing party and its applicable proportional participation credit.

The phase-preserving refresh must not restart the Frozen Phase after it ends. The precise incoming phase-specific reference duration and associated Freeze timer refresh handling require reconciliation during the Core Mechanics audit; no new crowd-control reapplication is established by this note.

## 19. Equal or Stronger Cross-Party Replacement

An eligible equal or stronger contribution replaces the old Frozen Wounds package, regardless of whether it is currently in the Frozen Phase or the enhanced DoT phase.

- Consume the incoming contributing sets according to ordinary combination rules.
- Replace the retained Slash values, Ice contribution and future attribution with the incoming package.
- Transfer ownership to the incoming eligible context.
- Remove the previous combination's associated Freeze, bonus or enhanced DoT as applicable; preserve unrelated effects.
- Restart the combination with a new associated Freeze attempt under ordinary Ice rules.
- If that attempt is prevented, immediately enter the enhanced DoT phase.
- Preserve historical actual damage attribution, participation credit and registered parties.
- Do not trigger Slash Stabilization through replacement.

No simultaneous Frozen Phase and enhanced DoT belonging to two Frozen Wounds instances are created. The confirmed phase restart takes precedence over any interpretation of ordinary refreshing that would retain the old phase. Reconcile how the universal longer-duration rule maps to replacement across different phases during the Core Mechanics audit rather than inventing additional carryover time.

## 20. Attribution and Contribution Preservation

Retained Slash components preserve the original contributing players' applicable offensive records. Successfully replacing a Slash component updates the attribution associated with that component.

The incorporated Ice contribution retains its original Ice contributors' attribution even as its offensive allocation moves between Slash components or damage categories.

Attribute actual enhanced DoT damage according to the corresponding retained offensive contributions and applicable category-specific mitigation. Dynamic Ice redistribution does not transfer the Ice contributors' credit to Slash contributors.

Successful cross-party contributions and actual damage attribution remain distinct. A weaker contribution can receive applicable participation credit without acquiring attribution over the retained DoT. Prior actual damage and historical participation remain preserved after replacement.

Universal rules govern departure, death, party transitions and reward eligibility. Preserve advanced post-death contribution testing requirements under [[Participation and Loot]] and [[Status Balancing]].

---

## 21. Resistance, Immunity and Stability Barriers

The associated Freeze uses ordinary Ice resistance, immunity and Stability Barrier protection rules. Prevention or premature loss of the associated Freeze results in the enhanced DoT transition described above.

The enhanced DoT is Slash damage, including the converted Ice portion for now. Apply ordinary Slash damage resistance and applicable target-side modifiers. Its provisional complete corresponding DEF penetration does not independently bypass Stability Barriers.

No combination-specific additional Barrier penetration, protection cost or damage immunity exception is established here. Explicit combination immunity follows universal rules.

## 22. Cleansing — Constituent Reconstruction

Cleansing Frozen Wounds during either phase follows the newly established universal physical combination reconstruction framework, superseding the older remembered-stack FIFO reduction rule.

Remove the active combination and its dependent effects, then reconstruct each constituent separately:

- **Slash:** use 50% of the total currently retained Slash offensive value, including any successful improvements during the Frozen Phase.
- **Ice:** use 50% of the original retained Ice constituent offensive value of the current package, before its conversion or dynamic redistribution into Slash DMG.
- Divide each reconstructed total evenly across three ordinary stacks of its corresponding status.
- Proportionally preserve original damage category distribution, applicable stored critical properties and contributor attribution.
- Compare reconstructed ordinary stacks against independently accumulated ordinary stacks under strongest-value retention.
- Retain exactly three ordinary stacks per constituent in the current owning context, with their ordinary default durations.
- Do not restore Laceration, the Frozen Wounds-specific Freeze or enhanced DoT simply through reconstruction.
- Do not create a new World Stabilization restriction through cleansing.

Complete entity cleansing removes restored stacks under [[Status Cleansing]]. Ordinary FIFO natural decay and limited ordinary stack cleansing are unaffected by this new physical combination reconstruction rule.

Specialized restoration of ordinary Ice effects and exact mixed-category record representation remain subject to the universal cleansing/stacking audit; reconstruction itself does not restore the consumed combination-specific effects.

## 23. Natural Expiration and Slash Stabilization

The Frozen Phase ending is a transition, not natural expiration of the entire physical combination.

Upon natural expiration of the enhanced DoT phase:

- Remove Frozen Wounds and its retained offensive package.
- End future enhanced DoT damage from that instance.
- Release the applicable ownership slot.
- Establish ordinary Slash Stabilization for all registered participating parties, provisionally five seconds under [[World Stabilization]].

Do not trigger stabilization when the Frozen Phase transitions into the enhanced DoT phase, on successful replacement, or through cleansing. Existing stabilization and personal restrictions remain governed by their universal rules.

No separate lingering phase or combination-specific cooldown is introduced.

## 24. Lifecycle Summary

1. Fulfill completed Ice and Laceration requirements in the same eligible context.
2. Evaluate activation, ownership, participation and replacement eligibility.
3. Consume applicable constituents and establish the retained package when activation or replacement succeeds.
4. Attempt associated Freeze using ordinary Ice rules.
5. If Freeze succeeds, apply the Frozen Phase bonus and permit eligible owning-party Slash improvement, dynamically redistributing the constant Ice contribution.
6. When the associated Freeze ends, remove the bonus and convert the retained package into the enhanced Slash DoT. If Freeze was prevented, skip directly to this phase.
7. Resolve enhanced DoT ticks for the provisional five-second duration.
8. On natural expiration, remove the combination and trigger Slash Stabilization. On cleansing, apply constituent reconstruction instead.

Eligible independent contributions can refresh the current phase without replacement or replace the retained package and restart its lifecycle as described above.

## 25. PvP and Encounter Interactions

Frozen Wounds is intended for both PvE and PvP, using the same fundamental mechanics. Ordinary individual enemy, boss and player resistance or immunity rules apply.

Encounter-specific limitations, repeated cross-party freezing concerns and numerical adjustments remain deferred to testing. No new boss or PvP restriction is established solely by this consolidation.

---

## 26. Parameter Overview

| Parameter | Current design |
|---|---|
| Ice requirement | Eligible completed six-stack Ice set |
| Slash requirement | Laceration (six stacks) |
| Associated Freeze | Ordinary Ice rules |
| Frozen Phase ends | When its own effective Freeze ends |
| Critical DMG bonus | +1.0 multiplier, provisional |
| Bonus beneficiaries | All eligible attacking players |
| Incorporated Slash improvement | Owning context only |
| Improvement retention | Strongest value; equal or stronger replaces weakest |
| Owning-context ordinary Slash accumulation during Freeze | Replaced by incorporated improvement, for now |
| Ice contribution total | Constant per retained package |
| Ice distribution | Proportional to current retained Slash values |
| Activating Slash critical benefit | Yes when Freeze succeeds; no duplicate stack |
| Prevented Freeze | Immediate enhanced DoT; no Frozen Phase bonus |
| Enhanced DoT Damage Type | Slash, including converted Ice, for now |
| DEF penetration | Complete corresponding DEF penetration, for now |
| Additional critical roll on transition | None |
| Enhanced DoT duration | 5 seconds, provisional |
| Enhanced DoT internal stack decay | None |
| Strength comparison | Pre-mitigation enhanced DoT DPS |
| Weaker contribution | Preserve phase/package; eligible duration refresh |
| Equal/stronger contribution | Replace package; restart with Freeze attempt |
| Cleansing | 50% constituent value, evenly reconstructed into three stacks each |
| Slash reconstruction basis | Currently retained improved Slash values |
| Ice reconstruction basis | Original retained Ice constituent values |
| Slash Stabilization | Upon natural enhanced DoT expiration; provisional universal duration |

## 27. Superseded Mechanics

- FIFO replacement of the oldest incorporated Slash component regardless of strength.
- Fixed one-sixth Ice allocation permanently attached to every Slash component.
- Maintaining the Frozen Phase through unrelated overlapping Freeze effects.
- An additional triggering Slash replacement or enhanced critical opportunity when Freeze is prevented.
- Unrestricted same-party reactivation or simultaneous separate Frozen Wounds phases belonging to independent instances.
- Comparing only already-active enhanced DoTs without accounting for the retained package during the Frozen Phase.
- FIFO reduction of remembered physical combination constituents during cleansing.

## 28. Numerical Balancing and Gameplay Testing

Transfer or reference these considerations in [[Status Balancing]]:

- Final Critical DMG bonus and enhanced DoT duration.
- Ice conversion coefficient and enhanced Slash DPS scaling.
- Enhanced DoT tick interval.
- Effectiveness of proportional Ice distribution with mixed damage categories.
- Strength of successful critical Slash improvements, including the activating application exception.
- Repeated eligible cross-party replacement and Freeze attempts.
- Interaction with high attack frequency and coordinated groups.
- Cleansing reconstruction of improved offensive values and potential repeated-use exploitation.
- Boss and PvP adjustments, only if justified by testing.

## 29. Implementation and Core Mechanics Synchronization

Preserve the following topics for later implementation or universal audit rather than reopening the individual review:

- Deterministic activation, critical recalculation and comparison ordering for a triggering Slash application.
- Phase-specific weaker refresh duration and associated Freeze handling.
- Interaction of phase restart on replacement with universal longer-duration retention.
- Simultaneous thawing, eligible Slash application and tick/expiration ordering.
- Exact common offensive scaling basis, zero-value allocation and rounding for dynamic Ice distribution.
- Per-component attribution and mixed physical/magical reconstructed stack records.
- Ordinary Ice cleansing/fallback effect integration.
- Universal physical combination reconstruction and Composite DMG Representation synchronization.

## 30. Visual and Audio Requirements

Use a distinct Frozen Wounds indicator and communicate its current phase and applicable remaining duration.

- Frozen Phase: recognizable frozen wounds and effective associated Freeze.
- Transition: clearly communicate the reopening of empowered wounds when the associated Freeze ends.
- Enhanced DoT: distinguish the empowered Slash damage from ordinary Laceration.
- Do not imply that Frozen Wounds still grants its Frozen Phase critical bonus when its associated Freeze has ended, even if an unrelated Freeze persists.
- Use Composite DMG Representation for coherent damage components where appropriate.

Exact icons, particles, animation, audio and progression feedback remain deferred to [[Status Visuals]].

## 31. Design Status

The individual mechanical review is complete through Q33, including Q23a (dynamic proportional distribution) and Q24a (activating Slash critical benefit without duplication). Q22 and Q25 remain explicitly provisional; other numerical starting values remain subject to balancing.

Universal mechanics apply unless an individual exception is established in this note. Remaining questions are limited to numerical balancing, implementation, universal consistency and gameplay testing. No further individual fundamental questions are required for now.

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
