# Conductive Wounds

**Combination:** [[Lightning]] + [[Slash]]  
**Family:** Elemental + Physical (Slash)  
**Identity:** Preserved Laceration DoT and attack-triggered electrical propagation through electrically charged wounds  
**Activation:** Six ordinary Lightning stacks + Laceration within the same eligible group  
**Duration:** 5 seconds (provisional)  
**Propagation Radius:** 5 meters per propagation origin (provisional)  
**Ownership:** Shared enemy condition; occupies the single enemy-wide Slash combination slot  
**Combination-specific cooldown:** None  
**World Stabilization:** Enemy-wide Slash Stabilization (5 seconds, provisional) upon natural expiration  
**Design Status:** Individual mechanical review and reconciliation complete (Q34–49, Q62–67 and applicable universal physical combination decisions); numerical balancing and implementation pending.

---

## 1. Overview

Conductive Wounds transforms an enemy into an electrical conductor by combining accumulated Lightning Charge with Laceration. The incorporated Laceration continues dealing Slash DoT, while successful direct attacks against the affected enemy can initiate electrical chains that damage nearby enemies and potentially apply Lightning stacks.

Conductive Wounds is a shared enemy condition. All eligible players can trigger its propagation and improve its retained constituent stacks, regardless of which group initially activated it.

## 2. Design Philosophy

Unlike [[Arc Combustion]], which releases automatically timed electrical waves, Conductive Wounds rewards continued direct aggression against the affected enemy.

Its constituents have distinct offensive roles:

- Slash determines the preserved Laceration DoT and the additional Propagation Chance.
- Lightning determines propagated Lightning DMG and the stored Charge of propagated Lightning stacks.
- Both constituents can improve dynamically throughout the combination's lifetime.
- Electrical redirection searches for suitable Lightning recipients without a fixed bounce limit or repeated visits, except for the explicitly permitted terminal return to the original source.

The combination supports cooperative combat and the preparation of further status combinations across groups of enemies. Its duration is finite and cannot be maintained indefinitely by repeated constituent improvements.

## 3. Activation and Eligibility

- Requires six ordinary Lightning stacks and eligible completed [[Slash|Laceration]], representing six Slash stacks, within the same eligible group (including a solo player).
- Both constituents may originate from one player or different members of the same party.
- The enemy-wide Slash combination slot must be free, and enemy-wide Slash Stabilization must not prevent activation.
- Activation is automatic under [[Status Combinations]], subject to applicable eligibility, priority and explicit combination immunity rules.
- Evaluate eligible combinations before ordinary sixth-stack payoffs.
- Consume both completed constituent sets only upon successful initial activation.
- Failed or ineligible activation does not independently consume constituents. Subsequent constituent improvement has its own consumption rules.
- Other physical families and group-centered elemental combinations may coexist according to their respective requirements.

## 4. Constituent Consumption and Storage

Upon initial activation, consume the six ordinary Lightning stacks and six Laceration stacks, preserving their individual offensive records.

- Retain six individual Lightning stacks, including stored Charge, applicable Damage Category distributions, stored critical properties, contributor attribution and group association.
- Retain six individual Slash stacks, including stored Slash offensive values, Damage Category distributions, stored critical properties, contributor attribution and group association.
- Preserve the consumed Laceration as Conductive Wounds' internal Slash DoT rather than allowing a second copy of the consumed ordinary Laceration to continue independently.
- Suppress the ordinary Lightning sixth-stack payoff of the consumed set, including ordinary Discharge and associated newly generated buffs.
- Previously established independent buffs and unrelated status effects remain unaffected by consumption unless another established rule explicitly applies.
- Both retained constituent sets are individually improvable. Neither undergoes independent ordinary stack decay during Conductive Wounds.

Keep Lightning Charge and Slash storage separately identifiable for scaling, damage attribution, dynamic improvement and cleansing reconstruction.

## 5. Preserved Laceration DoT

The consumed Laceration continues as an incorporated Slash DoT for the entire Conductive Wounds duration.

- Maintain all six incorporated Slash stacks for the lifetime of the combination; ordinary gradual Slash decay does not reduce their number.
- Preserve the applicable stored physical and magical Damage Category distributions, stored critical calculations, Slash Damage Type and contributor attribution.
- Preserve ordinary Slash defensive interactions, including its provisional complete corresponding DEF penetration.
- Use applicable current target-side mitigation and Stability Barrier rules.
- Subsequent successful individual Slash replacements update the stored DoT offensive values. Future ticks use the current retained values.
- Do not reset the DoT tick timer, extend duration, retroactively alter resolved ticks or generate an extra tick solely because a constituent improves.
- The preserved DoT cannot itself trigger electrical propagation.

Precise initial tick scheduling and the interaction with the consumed Laceration's previous tick schedule remain implementation considerations. No independent ordinary Laceration decay occurs inside Conductive Wounds.

## 6. Eligible Propagation Triggers

Each eligible successful direct attack against the affected enemy can independently initiate a Propagation Chance evaluation.

- Successful normal attacks and abilities are eligible, including the direct hit that initially activates Conductive Wounds.
- All eligible attacking players may trigger propagation, regardless of party membership, original contribution or whether they currently have a retained constituent stack.
- The triggering attack does not need to deal Lightning DMG or successfully apply an ordinary status.
- Successful direct hits dealing zero actual DMG because of resistance, mitigation, immunity or Barrier absorption remain eligible where the underlying hit is registered as successful.
- Missed or dodged attacks are not eligible.
- DoT ticks, status-generated damage and electrical propagation generated by Conductive Wounds are not eligible direct triggers.
- Propagation cannot recursively trigger another Conductive Wounds merely by striking an enemy carrying it.
- No separate maximum number of propagation attempts per second is established for initial testing.

The treatment of complex multi-hit attacks and precise same-hit event ordering follows the eventual universal attack and simulation framework. The initial activating direct hit is an explicit eligible trigger, not a second duplicate hit.

## 7. Independent Propagation Chance

Conductive Wounds has its own Propagation Chance, separate from ordinary Lightning Status Chance.

**Propagation Chance = 25% + Additional Chance derived exclusively from current retained Slash offensive values**

The 25% base is provisional. The additional scaling should initially be very small; its exact formula and coefficient remain balancing considerations.

- The six current retained Slash offensive values determine the additional chance.
- Lightning Charge does not contribute to Propagation Chance.
- Use stored offensive Slash values, not the actual mitigated Laceration DMG, projected remaining DoT, or the triggering attack's DMG.
- Successful stronger Slash replacements dynamically increase the relevant scaling basis.
- The chance is independent of ordinary Status Chance modifiers, Status Chance Resistance and Status Chance Vulnerability.
- The triggering player's ordinary Lightning Status Chance is used only at the separate Lightning application stage.

This supersedes the earlier design in which both Lightning Charge and Laceration DMG increased propagation probability.

## 8. Propagation Chance Above 100%

Propagation Chance can exceed 100%.

- Each complete 100 percentage points grants one guaranteed independent chain attempt.
- The remaining fractional chance determines whether an additional chain attempt occurs.
- Each initiated chain has its own target selection and visited-enemy record.
- No eligible chain is created against an isolated source when there is no other valid initial target.

Illustrative examples:

| Current Propagation Chance | Guaranteed chain attempts | Additional chance |
|---:|---:|---:|
| 25% | 0 | 25% |
| 100% | 1 | 0% |
| 135% | 1 | 35% |
| 250% | 2 | 50% |

These examples describe probability resolution, not balance targets. Potential diminishing returns or performance limits remain testing considerations, rather than established caps.

## 9. Two Independent Probability Stages

Electrical propagation and ordinary Lightning application are separate events.

1. Evaluate Conductive Wounds' independent Propagation Chance for the eligible direct attack.
2. For each initiated chain, select and damage eligible propagation targets according to its bouncing rules.
3. Where the chain permits a Lightning application attempt, evaluate the triggering player's applicable ordinary Lightning Status Chance against the receiving enemy.

A successful propagation does not guarantee a successful Lightning application. The propagated Lightning DMG is dealt even when the subsequent ordinary Lightning application fails.

The ordinary application stage follows [[Status Application]], [[Status Resistance]] and [[Lightning]], including applicable resistance, vulnerability, immunity and ordinary rules for effective Status Chance exceeding 100%. The propagation probability is not reused as the application roll.

## 10. Chain Initialization and Offensive Snapshot

Each individual electrical chain snapshots its relevant offensive values upon initiation.

Retain for that chain:

- The current applicable retained Lightning Charge used to calculate propagated DMG and propagated stack Charge.
- The retained Lightning contributor distribution relevant to its damage attribution.
- The triggering player's identity and applicable group association for ordinary Lightning pools and redirection checks.
- The triggering hit's critical result and the triggering player's applicable current Critical DMG multiplier at initiation.

Conductive Wounds may continue improving while previously initiated chains are propagating. An already initiated chain does not adopt subsequently improved Charge or changed retained contributor records. Later chains use the latest retained values at their own initiation.

The Propagation Chance evaluation uses the retained Slash values at the applicable trigger evaluation. Ordinary Lightning application eligibility and receiving enemy defensive properties are assessed when relevant; the offensive snapshot does not freeze target resistance, mitigation or ordinary pool state for the chain's entire route.

Exact technical timing of the triggering player's ordinary application attributes and party changes during a chain remains a universal event-ordering/ownership audit consideration. The chain's offensive DMG and Charge remain internally consistent.

## 11. Initial Target Selection

The enemy carrying Conductive Wounds is the original source of the electricity.

- Select one random eligible hostile enemy within the provisional five-meter radius of the source for each initiated chain.
- The original source is never a valid initial target.
- An isolated affected enemy cannot receive an immediate self-propagation hit.
- Separate chains can independently choose the same initial enemy.
- Apply ordinary target eligibility rules. Exact environmental obstruction, line-of-sight and distance measurement details remain implementation considerations.

If no valid initial receiving enemy exists, the chain cannot proceed. Do not redirect immediately to the source as a fallback.

## 12. Propagated Lightning DMG

Electrical propagation deals Magical Lightning DMG to each enemy encountered by the chain, including enemies that redirect it.

- Its offensive scaling basis is the total retained Lightning Charge snapshotted for the chain.
- Slash contributes to Propagation Chance, not propagated Lightning DMG.
- The triggering player's ordinary direct attack DMG does not determine the propagated offensive value.
- No additional combination-specific DMG amplification is established for initial testing; the exact Charge-to-DMG coefficient remains undetermined.
- Preserve the applicable stored Lightning offensive and critical properties according to ordinary status rules.
- Apply the additional chain critical behavior described in Section 16.
- Calculate actual damage with the receiving enemy's applicable current Magical DEF, Lightning resistance, Vulnerability and Stability Barrier interactions.
- Deal the propagated DMG independently of the success of any permitted Lightning application roll.

The propagated DMG uses the Magical Damage Category and Lightning Damage Type regardless of the category of the triggering hit. This conversion does not erase the original Lightning contributor records.

## 13. Electrical Redirection

An encountered enemy redirects the chain if it already possesses a completed ordinary Lightning set belonging to the triggering player's applicable group.

- Check only the relevant group-specific ordinary Lightning pool, not another party's pool.
- Lightning incorporated into an active physical or elemental combination is not itself a completed ordinary Lightning set for this check.
- Determine the relevant completed-set state upon encounter, before the chain attempts an ordinary Lightning application at that enemy.
- A redirecting enemy still receives the chain's propagated Magical Lightning DMG.
- Do not attempt an ordinary Lightning application on a redirecting enemy.
- Select another random eligible unvisited hostile enemy within five meters of that redirecting enemy.
- Recalculate the propagation radius from every subsequent bounce origin, rather than keeping it centered on the original source.

An enemy without the relevant completed ordinary Lightning set is a terminal receiving target: it takes propagated damage, receives the permitted ordinary Lightning application evaluation, and the chain ends regardless of the result of that application.

A terminal application that completes a Lightning set or activates another combination does not retroactively convert that encounter into a redirect for the same chain.

## 14. Visited-Enemy Records and Chain Termination

Each chain maintains an independent visited-enemy record. The original source is excluded from ordinary candidate selection and encountered enemies cannot be revisited through ordinary bouncing.

- Mark each encountered receiving or redirecting enemy as visited for that chain.
- Do not repeatedly bounce between previously visited enemies.
- No fixed numerical bounce limit is established.
- Continue bouncing only while redirection is required and a valid next target exists.
- A normal terminal receiving target ends the chain after its permitted application evaluation.
- If no valid unvisited target exists at a redirecting enemy, apply the conditional source-return rule below or terminate.

The visited record prevents infinite bouncing without imposing an artificial maximum route length. Separate chains do not share their visited records.

## 15. Conditional Return to the Original Source

A chain may return to the original Conductive Wounds source only under the established terminal fallback exception (Q45 and Q45a).

All of the following must be true:

- The chain successfully selected another enemy as its initial target.
- The chain has actually encountered an enemy requiring redirection because of its relevant completed ordinary Lightning set.
- At the current redirect origin, no eligible unvisited alternative enemy remains within the applicable propagation radius.
- The original source is a valid receiving target within that origin's applicable propagation radius and ordinary targeting eligibility.

If these conditions are satisfied:

1. Return to the original source.
2. Deal the chain's propagated Magical Lightning DMG to the source.
3. Evaluate the permitted ordinary Lightning application on the source using the triggering player's group context.
4. Terminate the chain unconditionally, with no further bounce.

This return is not available at initial target selection, does not create an immediate self-chain against an isolated enemy, and does not permit the source to restart the chain even if its ordinary Lightning pool is completed.

## 16. Propagated Critical DMG

A chain inherits the critical outcome of the eligible direct hit that triggered it.

- If the triggering hit is critical, the propagated damage is critical and uses the triggering player's applicable current Critical DMG multiplier snapshotted at chain initiation.
- If the triggering hit is non-critical, no additional chain critical multiplier is applied.
- Do not independently roll critical chance for every propagated hit or for the chain itself.
- All damage events within the same chain, including redirect hits and the permitted terminal source return, share this inherited critical outcome and multiplier.
- Previously resolved critical properties in the retained Lightning values remain preserved.
- The inherited critical layer is distinct from stored critical contributions; it does not rewrite the retained Lightning stacks.

The exact numerical interaction of this critical layer with ordinary Lightning stack storage, including the possibility of additional critical scaling on previously critical values, remains a balancing and universal implementation topic. Do not silently add an additional independent critical roll for the chain's damage.

## 17. Propagated Lightning Stack Application

At each permitted terminal application, use the triggering player's applicable ordinary Lightning Status Chance and the receiving enemy's ordinary application resistance, vulnerability and immunity rules.

- The propagated stack's underlying Charge scales exclusively from the chain's snapshotted retained Lightning Charge, not the triggering player's current offensive DMG attributes or the retained Slash values.
- The propagated application belongs to the triggering player's eligible group, including a solo player where applicable.
- Apply ordinary [[Lightning]] rules for stack retention, effective chance above 100%, completion and subsequent eligible combinations.
- Propagated applications may complete ordinary Lightning sets or activate other eligible status combinations.
- A completed set may also enter the universal elemental improvement route when applicable.
- Do not duplicate a consumed stack across a group-centered combination and shared physical combination improvement.
- If the application fails, the propagated DMG remains resolved and the chain still terminates.

The exact Charge scaling coefficient and ordinary critical storage integration remain deferred to balancing and the Core Mechanics audit. Pool association is independent of the damage attribution split in Section 23.

---

## 18. Shared Ownership and Participation

Conductive Wounds follows the revised universal physical combination framework.

- It occupies the single enemy-wide Slash combination slot throughout its active lifetime.
- No other Slash combination can coexist on that enemy while Conductive Wounds is active.
- Initial activation requires both completed constituent sets from one eligible group.
- After activation, every eligible player may trigger propagation and improve either retained constituent, regardless of party membership or original contribution.
- Repeated contributions are permitted. There is no exclusive owning group, ownership transfer, complete combination replacement, once-per-party restriction or cross-party duration refreshing.
- Other physical families and group-centered elemental combinations remain independent.
- Maintain individual contributor and applicable group records for each retained constituent stack.

Precise attribution and group association when party membership changes remain universal audit topics. These must not reintroduce exclusive physical combination ownership or personal World Stabilization.

## 19. Dynamic Slash Improvement

While Conductive Wounds is active, each eligible incoming Slash stack directly attempts to improve its six incorporated Slash stacks rather than accumulating independently.

1. Calculate the incoming stored Slash offensive value under ordinary Slash application and critical rules.
2. Identify the weakest currently retained Slash stack using universal stored-value comparison before target mitigation.
3. Replace that stack if the incoming value is equal or stronger, preserving the incoming offensive properties and contributor records.
4. Discard a weaker incoming stack for retention purposes.
5. Update the preserved Laceration DoT values and Propagation Chance when a replacement succeeds.

Equal-value incoming stacks take priority; ties among equally weak existing stacks follow applicable universal retention rules.

Unsuccessful improvement does not undo ordinary application-related DMG or participation credit, create an independent ordinary Slash stack or refresh Conductive Wounds. Previously existing ordinary Slash pools belonging to independent groups are not automatically consumed upon another group's activation; their ordinary lifecycle follows [[Slash]] and the revised physical-family rules.

Successful replacements do not reset the preserved DoT tick timer. They affect future damage and probability evaluations, not historical events.

## 20. Dynamic Lightning Improvement

Ordinary Lightning stacks accumulate independently in eligible group-specific ordinary pools until six stacks are reached.

When a group completes six ordinary Lightning stacks during Conductive Wounds:

1. Evaluate other eligible combinations first, including group-centered elemental combinations and physical combinations in available physical-family slots.
2. If another eligible combination can activate, resolve it according to applicable universal priority rules. Do not also use the consumed stacks for improvement.
3. If no other combination can activate and eligible active physical combinations incorporating Lightning exist, compare incoming Lightning stacks individually against eligible retained Lightning values.
4. Prioritize the weakest corresponding retained Lightning values across eligible active physical combinations. Replace weaker or equal values with incoming stacks. Each incoming stack can be incorporated at most once.
5. Consume the entire completed incoming Lightning set, including any unused or insufficiently strong stacks.
6. Suppress the ordinary sixth-stack payoff when this improvement route is selected, even if none of the incoming stacks is retained.
7. If Conductive Wounds receives a replacement, update its retained Charge and the offensive scaling basis of future chains and their propagated stacks.

If Conductive Wounds is the only eligible improvement target, retain the six strongest values from its six retained Lightning stacks and the six incoming stacks, prioritizing incoming stacks on equality.

If multiple active physical combinations contain Lightning (for example Conductive Wounds, [[Disruption]] or [[Short Circuit]]), distribute the incoming stacks individually by weakest-value priority rather than duplicating the completed set. Exact processing order and cross-target ties remain implementation details for the Core Mechanics audit.

If neither an alternative combination nor an applicable improvement target exists, ordinary elemental completion follows [[Lightning]].

Lightning improvement does not increase Propagation Chance, refresh duration, generate a new ordinary Discharge or automatically launch a chain.

## 21. Improvement Boundaries and Strength Comparison

The six retained stack positions of each constituent remain dynamically improvable throughout the combination's lifetime.

| Scaling basis | Preserved DoT | Propagation Chance | Propagated Lightning DMG | Propagated stack Charge |
|---|---|---|---|---|
| Retained Slash | Yes | Yes | No | No |
| Retained Lightning | No | No | Yes | Yes |

- Compare individual incoming and retained stacks of the corresponding constituent, not the strength of an entire combination package.
- Retain the applicable ordinary stored critical calculations and contributor records of each successful replacement.
- Equal-value replacement can alter future attribution without increasing numerical strength.
- Do not refresh duration, reset tick timing or create a new combination instance through improvement.
- Do not generate a chain solely because an incorporated stack improves. An eligible direct hit may independently trigger propagation under Section 6.
- Existing in-flight chains preserve their offensive snapshots; later chains use updated retained values.

The old complete-package comparison based on combined stored Charge and Slash is superseded by individual constituent comparison. The old mixed-constituent Propagation Chance scaling is also superseded.

## 22. Duration and Independent Accumulation

Conductive Wounds has a provisional five-second duration beginning at initial activation.

- Neither direct hits, successful propagation, constituent replacement nor rejected improvement refreshes or extends this duration.
- No ordinary decay of the six incorporated Slash or six Lightning stacks occurs during the combination.
- Ordinary Lightning buildup continues in eligible group pools until completion, subject to the established combination-first and improvement-second priority.
- New eligible Slash applications route directly to incorporated improvement while Conductive Wounds occupies the Slash slot.
- Unrelated ordinary and combined effects follow their independent duration rules.
- No separate lingering phase or combination-specific cooldown is introduced.

Natural expiration ends the active condition and initiates enemy-wide Slash Stabilization. Precise treatment of a chain already initiated before expiration or cleansing, including lifetime and death-resolution ordering, remains an implementation audit topic; no additional propagation triggers are permitted from an inactive condition.

## 23. Damage Attribution and Participation Credit

### Preserved Laceration

Attribute actual Slash DoT damage to the currently retained Slash contributors according to their applicable stored offensive contributions, Damage Categories and ordinary actual-damage allocation rules. Successful Slash replacement changes the replaced stack's future attribution only.

### Propagated Lightning DMG

For each propagated damage event, including redirect hits and terminal source returns:

- Allocate 50% of actual propagated Lightning DMG attribution to the retained Lightning contributors proportionally to their snapshotted offensive contributions.
- Allocate the remaining 50% to the triggering player.
- If the triggering player is also a retained Lightning contributor, combine their applicable shares without duplicating damage credit.
- Use the contributor distribution snapshotted for the particular chain, not a subsequently modified distribution.

The propagated ordinary Lightning application belongs to the triggering player's group. Its pool association does not replace the established split of propagated actual DMG attribution. Preserve the relevant contributor records for subsequent stack and damage accounting under the universal rules.

### Participation

Ordinary status application DMG and participation credit remain credited, including when an incoming stack is too weak to be retained. Do not assign fictitious propagated or preserved DoT damage credit to a rejected incoming stack. Previously earned actual DMG and participation credit remain preserved after later constituent replacement.

Exact participation weighting, reward eligibility, propagated stack contributor record integration and post-death or party-transition handling follow [[Participation and Loot]] and the universal audit. Attribution does not change underlying damage resolution.

## 24. Damage Resolution and Representation

Resolve the preserved Laceration DoT and propagated Lightning damage according to their own Damage Types, Damage Categories and applicable mitigation rules.

- Preserved Laceration uses Slash damage rules and its established provisional DEF penetration.
- Propagated damage is Magical Lightning DMG and does not inherit Slash's DEF penetration.
- Apply applicable current target properties, resistance, vulnerability and Stability Barrier interactions separately for each receiving enemy.
- Use [[Damage Calculation]], [[Status Damage]] and [[Stability Barrier System]] for universal resolution.
- Use Composite DMG Representation where appropriate for independently calculated components of a single coherent preserved DoT tick.
- Do not automatically combine a direct triggering hit, a separate propagation hit or unrelated simultaneous damage events merely for presentation.
- Display separate chain hits on their respective receiving enemies; presentation does not merge or duplicate damage attribution.

## 25. Resistance, Immunity and Stability Barriers

Conductive Wounds' independent Propagation Chance is not modified by ordinary Status Chance Resistance or Status Chance Vulnerability.

The actual propagated Magical Lightning DMG remains subject to ordinary target-side mitigation. The subsequent ordinary Lightning application independently follows applicable Status Chance Resistance, Status Chance Vulnerability, immunity and ordinary Lightning rules.

A successful direct hit dealing zero actual damage remains eligible to trigger propagation, where ordinary hit eligibility permits. Explicit combination immunity and target eligibility follow the universal rules.

No new Barrier bypass, guaranteed Lightning application, or additional resistance exception is introduced by this consolidation. The preserved Slash DoT retains ordinary Slash's established defensive interactions.

---

## 26. Cleansing — Proportional Constituent Reconstruction

Cleansing Conductive Wounds removes the active combination, its preserved Laceration DoT and its capacity to initiate future electrical chains. It follows the revised universal physical combination cleansing framework.

1. Reference the current retained Slash and Lightning constituent values, including successful improvements throughout the combination's lifetime.
2. Attribute each constituent's current retained values to its respective contributing groups. Preserve individual contributor attribution within each group.
3. Retain 50% of each contributing group's stored offensive value per contributed constituent.
4. Evenly distribute that value into three reconstructed ordinary stacks of the corresponding constituent for that group.
5. Proportionally preserve applicable Damage Category distributions, stored critical properties and individual contributor attribution.
6. Compare reconstructed stacks with independently accumulated ordinary stacks of the same constituent and group through strongest-value retention, retaining the strongest three where applicable.
7. Establish the applicable ordinary default durations.

**Reconstructed value per stack = Current group-specific stored constituent value × 0.5 ÷ 3.**

Illustrative example, before comparison with existing ordinary stacks:

| Group | Retained Slash | Retained Lightning Charge | Reconstructed Slash total | Reconstructed Lightning total |
|---|---:|---:|---:|---:|
| A | 6,000 | 2,000 | 3,000 | 1,000 |
| B | 3,000 | 4,000 | 1,500 | 2,000 |
| C | 1,000 | 0 | 500 | 0 |
| Total | 10,000 | 6,000 | 5,000 | 3,000 |

Groups A and B receive three ordinary Slash stacks and three ordinary Lightning stacks each, with their respective totals distributed evenly across the three stacks of each constituent. Group C receives three ordinary Slash stacks only, because it has no currently retained Lightning contribution.

Reconstruct from the actual retained constituent storage, not total propagated damage, projected future chain damage, Propagation Chance, actual DoT damage or hypothetical remaining DoT. Do not reapply a triggering player's chain-specific critical multiplier to reconstructed Lightning storage.

Previously replaced and rejected historical contributions do not enter reconstruction.

## 27. Cleansing Boundaries

- Reconstruction is group-specific, but Conductive Wounds itself is a shared enemy condition.
- Each contributing group receives reconstructed stacks for each constituent it currently contributes to, rather than only the original activating group receiving stacks.
- Restoration produces ordinary stacks, not restored Laceration, a completed Lightning set or another active Conductive Wounds instance.
- Cleansing does not undo previously resolved damage, status applications or participation credit.
- Cleansing does not create new World Stabilization.
- Complete entity cleansing removes the reconstructed stacks as well.
- Resolve the complete cleansing event before reevaluating combination eligibility.
- Ordinary FIFO natural decay and limited ordinary stack cleansing remain unaffected; only physical combination constituent reconstruction uses this revised rule.

Specialized ordinary Lightning restoration interactions, including the treatment of any applicable ordinary threshold effects and mixed-category reconstructed records, remain universal cleansing/stacking audit considerations. Reconstruction itself does not restore consumed sixth-stack payoffs or automatically generate a propagation event.

See [[Status Cleansing]], [[Status Stacking]], [[Status Ownership]], [[Lightning]] and [[Slash]].

## 28. Natural Expiration and World Stabilization

Upon natural expiration:

- Remove Conductive Wounds and its retained constituent storage.
- End future preserved Laceration DoT and new propagation trigger eligibility.
- Release the enemy-wide Slash combination slot.
- Establish enemy-wide Slash Stabilization for five seconds, provisionally, under [[World Stabilization]].
- Prevent all players and groups from activating another Slash combination on that enemy during stabilization.
- Permit ordinary Slash accumulation and Laceration progression during stabilization.
- Do not inherently prevent Impact combinations, Puncture combinations or elemental combinations.
- Automatically reevaluate prepared eligible combinations upon stabilization expiration.

Natural expiration does not reconstruct constituent stacks or create a final automatic electrical chain. No stabilization is triggered by individual improvement or cleansing. Existing World Stabilization cannot be cleansed and is unaffected by ordinary resistance or duration modifiers.

Enemy-wide stabilization supersedes the former personal and party-wide physical stabilization rules.

## 29. Lifecycle Summary

1. An eligible group prepares six ordinary Lightning stacks and Laceration.
2. Evaluate universal activation eligibility, including the enemy-wide Slash slot and applicable stabilization.
3. Consume both completed sets, suppress the consumed Lightning set's ordinary sixth-stack payoff and preserve six individual stacks of each constituent.
4. Establish the five-second Conductive Wounds condition, its preserved Laceration DoT and its independent Slash-scaled Propagation Chance.
5. Evaluate eligible successful direct attacks, including the activating hit, for independent chain initiation.
6. Snapshot each initiated chain's offensive values and select a random nearby enemy other than the original source.
7. Deal Magical Lightning DMG on each encounter. Redirect from enemies with the triggering group's completed ordinary Lightning set; otherwise evaluate ordinary Lightning application and terminate. Permit a terminal return to the source only under the specified fallback rule.
8. Allow immediate individual Slash improvement and completed Lightning-set improvement after alternative combination evaluation. Update relevant future offensive values without refreshing duration or resetting tick timing. Existing chains retain their snapshots.
9. On cleansing, remove the condition and proportionally reconstruct ordinary constituent stacks for contributing groups.
10. On natural expiration, remove the condition, apply enemy-wide Slash Stabilization and automatically reevaluate prepared eligible combinations when it expires.

Precise technical event ordering remains subject to implementation. This summary specifies mechanical dependencies rather than an exhaustive simulation sequence.

## 30. PvE and PvP

Conductive Wounds is intended for both PvE and PvP, using the same fundamental mechanics where eligible.

Ordinary individual enemy, boss and player resistance or immunity rules apply. Hostile target eligibility follows applicable encounter and PvP rules. Any additional encounter-specific or PvP numerical adjustments should be introduced only when testing demonstrates a need.

High attack-frequency interactions, large enemy groups and overlapping group-centered Lightning pools remain important gameplay testing considerations.

## 31. Visual and Audio Requirements

Use a distinct Conductive Wounds status icon and recognizable electrically charged wounds on the affected enemy.

- Communicate the remaining combination duration.
- Dynamically display the current independent Propagation Chance on or alongside the icon where appropriate, including values above 100% if applicable.
- Clearly distinguish preserved Laceration DoT from the chain's Magical Lightning DMG where necessary.
- Successful propagation produces recognizable electrical transmission between enemies.
- Redirection visually communicates bouncing from the current enemy to the next enemy.
- The permitted terminal return to the original source should be visually understandable without implying unrestricted self-propagation.
- Do not imply that propagated damage necessarily applied an ordinary Lightning stack.
- Successful constituent improvement produces a subtle icon glow or comparable feedback, including equal-value replacement where applicable.
- Hide internal stored offensive values, including retained Slash values and Lightning Charge, from players and tooltips.
- Do not imply that improvements refresh duration or automatically launch another chain.

Follow the layered status indicator template established in [[Cauterization]]: recognizable identity, relevant current mechanical effect and duration; subtle dynamic feedback; and explanatory tooltip without exposing internal stored values.

The displayed Propagation Chance represents the independent chain initiation chance, not the triggering player's ordinary Lightning Status Chance. Tooltip language should make this distinction understandable.

Exact icons, animations, particles, audio, rounding, accessibility and multiplayer visual clutter remain deferred to [[Status Visuals]].

---

## 32. Parameter Overview

| Parameter | Current design |
|---|---|
| Lightning requirement | Six ordinary Lightning stacks |
| Slash requirement | Laceration (six stacks) |
| Initial activation | Both completed sets from same eligible group |
| Constituent consumption | Both completed sets |
| Ordinary Lightning sixth-stack payoff on activation | Suppressed |
| Preserved Laceration | Six incorporated Slash stacks; no internal decay |
| Duration | 5 seconds, provisional |
| Ownership | Shared enemy condition; occupies single Slash slot |
| Eligible propagation triggers | Successful direct normal attacks and abilities from all eligible players |
| Activating direct hit | Eligible to trigger |
| Zero actual DMG direct hit | Eligible if successful |
| DoT and status-generated damage triggers | Not eligible |
| Base Propagation Chance | 25%, provisional |
| Additional Propagation Chance scaling | Current retained Slash values only; coefficient undetermined |
| Ordinary Status Chance modifiers on Propagation Chance | Not applicable |
| Propagation Chance above 100% | Multiple independent chain attempts |
| Propagation radius | 5 meters from each current origin, provisional |
| Initial target | Random eligible nearby hostile enemy, excluding original source |
| Propagated DMG | Magical Lightning |
| Propagated DMG scaling | Snapshotted retained Lightning Charge only |
| Propagated stack Charge scaling | Snapshotted retained Lightning Charge only |
| Lightning application probability | Separate ordinary roll using triggering player's applicable Lightning Status Chance |
| Damage on failed Lightning application | Yes |
| Redirect condition | Encountered enemy has triggering group's completed ordinary Lightning set |
| Redirect hit damage | Yes |
| Ordinary application on redirect | No |
| Visited records | Independent for each chain |
| Fixed bounce limit | None |
| Source return | Terminal fallback only after actual redirection and no eligible unvisited alternative; source must be eligible/in range |
| Critical result | Inherited from triggering direct hit across entire chain |
| Chain critical multiplier | Triggering player's applicable current multiplier at initiation |
| New independent chain critical roll | None |
| Propagated DMG attribution | 50% snapshotted Lightning contributors proportionally; 50% triggering player |
| Propagated application pool | Triggering player's eligible group |
| Preserved DoT attribution | Current retained Slash contributors |
| Offensive chain values | Snapshotted at initiation |
| Slash improvement | Immediate individual weakest-value replacement |
| Lightning improvement | Six-stack completion; other eligible combinations first, then distributed individual replacement |
| Equal-value improvement | Incoming stack takes priority |
| Rejected Slash improvement | No independent accumulation; ordinary application DMG and contribution preserved |
| Lightning improvement consumption | Entire completed set, even if no replacement succeeds |
| Ordinary sixth payoff on improvement route | Suppressed |
| Complete combination replacement | None |
| Duration refresh on improvement | None |
| Preserved DoT tick timer reset on improvement | None |
| Cleansing | 50% of each group's current retained value per contributed constituent; three ordinary stacks each |
| Stabilization | Enemy-wide Slash, 5 seconds provisional, on natural expiration |
| During stabilization | Ordinary Slash accumulation permitted |
| Stabilization expiration | Automatic combination reevaluation |
| Stored offensive value visibility | Hidden from players |
| Improvement feedback | Subtle glow or similar |
| Lingering phase | None established |
| Dedicated cooldown | None |

## 33. Superseded Mechanics

- Restricting propagation triggers or incorporated improvement to the owning party.
- Complete combination replacement based on combined stored Charge and Slash offensive values.
- Exclusive group ownership, ownership transfer, once-per-party participation and weaker cross-party duration refreshing.
- Rebuilding both completed constituent sets to refresh or indefinitely maintain active Conductive Wounds.
- Independent ordinary Slash accumulation from applications routed to active constituent improvement.
- Static retained offensive values throughout the combination's duration.
- Calculating Propagation Chance from both Lightning Charge and Slash DMG; retained Slash alone now provides the additional scaling.
- A single shared probability roll for both chain initiation and ordinary Lightning application.
- Restricting propagation to a maximum of one chain when Propagation Chance exceeds 100%.
- Checking unrelated parties' completed Lightning sets for redirection.
- Preventing damage on redirecting enemies.
- Keeping the five-meter radius centered exclusively on the initial source.
- Unrestricted repeated enemy visits or immediate return to an isolated original source.
- Independently rolling a new chain critical result instead of inheriting the triggering hit.
- Allowing DoT or propagated status damage to recursively trigger chains.
- FIFO reconstruction of incorporated constituents or reconstruction exclusively for the current owning group.
- Personal and party-wide physical World Stabilization.

## 34. Numerical Balancing and Gameplay Testing

Transfer or reference the following considerations in [[Status Balancing]]:

- Final base Propagation Chance and additional Slash-only scaling coefficient, including possible diminishing returns.
- Propagated Magical Lightning DMG scaling from retained Lightning Charge.
- Propagated ordinary Lightning stack Charge scaling from retained Lightning Charge.
- Interaction of inherited chain critical multipliers with previously critical stored values and ordinary propagated stack storage.
- Final five-meter propagation radius and overall combination duration.
- Preserved Laceration DoT strength, tick interval and comparison with ordinary Laceration.
- Chain frequency with high attack speed, multi-hit abilities and multiple attacking players.
- Propagation Chance above 100%, large enemy groups, unbounded bounce counts within visited-record constraints and potential performance limits.
- Dynamic Slash and Lightning improvement rates and resulting multiplayer offensive strength.
- Frequency of further elemental combination activation caused by propagated stacks.
- Impact of consuming unsuccessful improvement sets on ordinary Lightning payoff frequency.
- Cleansing reconstruction of improved constituent values and repeated-use exploitation.
- Boss and PvP balance, only where testing demonstrates a need.
- Visual and audio readability with simultaneous independent chains and frequent improvement feedback.

These considerations do not establish additional numerical caps, cooldowns or restrictions before testing.

## 35. Implementation and Core Mechanics Synchronization

Preserve the following topics for later implementation or the universal audit rather than treating them as unresolved individual fundamental mechanics:

- Precise ordering of activating and improving hits relative to Propagation Chance evaluation and chain initialization.
- Direct multi-hit trigger granularity, simultaneous chains, deterministic selection and same-event ordinary Lightning completion ordering.
- Initial preserved Laceration tick scheduling, exact final tick timing and simultaneous replacement/expiration boundaries without resetting its established tick schedule.
- Offensive snapshot implementation, target eligibility changes, source death, condition expiration/cleansing during in-flight chains and applicable universal post-death contribution rules.
- Environmental obstruction, distance measurement and line-of-sight for propagation and terminal source return.
- Exact ordinary Lightning application attribute sampling, critical storage integration and attribution records for propagated stacks.
- Deterministic weakest-value elemental distribution across multiple physical combinations and equal-value tie resolution.
- Group association changes, mixed-category reconstructed records, ordinary Lightning cleansing/threshold effects and exact participation weighting.
- Reconcile [[Status Combinations]], [[Status Ownership]], [[Status Application]], [[Status Stacking]], [[Status Duration]], [[Status Damage]], [[Status Resistance]], [[Status Cleansing]], [[Status Spreading]], [[World Stabilization]], [[Lightning]], [[Slash]] and [[Participation and Loot]] with the revised universal rules and this combination's established exceptions.
- Synchronize Composite DMG Representation with [[Damage Calculation]], [[Status Damage]] and [[Status Visuals]].
- Synchronize hidden stored offensive values, subtle successful improvement feedback and dynamic mechanical-effect display with [[Status Visuals]].
- Update [[Status Consolidation]], [[Status Balancing]] and [[Status]] when performing the documentation audit.

The revised universal rules supersede contradictory legacy physical combination rules pending synchronization of linked notes. Do not silently invent numerical formulas or specialized event-ordering restrictions during reconciliation.

## 36. Design Status

The individual mechanical review is complete through Conductive Wounds questions 34–49 and their clarifications, with the revised universal physical combination framework and reconciliation questions 62–67 incorporated. The earlier whole-package replacement question 50 is superseded by the universal revision.

Conductive Wounds retains its preserved six-stack Laceration DoT and attack-triggered electrical propagation identity. The independent Propagation Chance is scaled exclusively by retained Slash values; propagated Magical Lightning DMG and propagated stack Charge scale exclusively with retained Lightning Charge. Propagation and ordinary Lightning application use separate probability stages. Chains snapshot their offensive values, use group-specific completed ordinary Lightning sets for redirection, retain independent visited records and inherit the triggering hit's critical result. Propagated actual DMG uses the established 50/50 attribution split, while ordinary propagated applications belong to the triggering player's group.

All eligible players can trigger and dynamically improve this shared enemy condition. Improvements preserve duration and tick timing, and already initiated chains preserve their snapshots. Proportional cleansing reconstruction, enemy-wide Slash Stabilization and the new status visualization principles apply.

Numerical balancing, technical event ordering, universal documentation synchronization and gameplay testing remain pending. No further individual fundamental questions are required for now.

---

## Related Notes

### Constituents and combinations

- [[Slash]]
- [[Lightning]]
- [[Cauterization]]
- [[Frozen Wounds]]
- [[Viral Wounds]]
- [[Arc Combustion]]
- [[Shattering Voltage]]
- [[Synaptic Overload]]
- [[Disruption]]
- [[Short Circuit]]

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
