# Toxic Infiltration

## Overview

- **Combination:** [[Poison]] + [[Puncture]]
- **Required enhanced statuses:** Poisonous Strikes + Breach
- **Category:** Elemental + Physical
- **Identity:** Progressive deterioration, Vulnerability and sustained offensive pressure.
- **Duration:** Extendable with diminishing returns.
- **Cleansable:** Yes.

Toxic Infiltration rewards sustained aggression against an affected enemy by progressively increasing its Vulnerability while maintaining the percentage-based maximum HP DMG of Poison.

---

## Activation

- Requires Poisonous Strikes and Breach belonging to the same eligible group.
- Consumes both contributing completed statuses.
- Remembers the six contributing Poison values.
- Remembers the six contributing Puncture values.
- Establishes the initial Vulnerability inherited from Breach.
- Initializes two independent diminishing-return progressions:
    - Vulnerability growth.
    - Duration extension.
- Activates the applicable World Stabilization restrictions.

---

## Stored Values

### Stored Poison DMG

- Determines the scaling of additional maximum HP DMG.
- Additional successful Poison applications follow weakest-value replacement.
- Weaker applications cannot reduce the accumulated stored Poison DMG.
- Stored damage values are shared within the responsible group.

### Stored Puncture DMG

- Determines the base Vulnerability inherited from Breach.
- Additional successful Puncture applications follow weakest-value replacement.
- Base Vulnerability changes dynamically according to the retained Puncture values.

---

## Progressive Vulnerability

- Every successful Poison-applying hit increases the enemy's Vulnerability.
- Additional Vulnerability follows diminishing returns.
- There is no fixed maximum number of progression steps.
- Vulnerability approaches an asymptotic upper limit.
- Each subsequent qualifying application provides less additional Vulnerability.
- Vulnerability progression is shared across eligible group members.
- The accumulated progression is independent of stored stack replacement.
- Weakest-value replacement does not apply to the Vulnerability progression itself.
- Weakest-value replacement continues applying to the underlying stored Puncture and Poison values.

### Conceptual Formula

Total Vulnerability = Base Breach Vulnerability + Progressive Vulnerability Bonus

The progressive bonus follows an asymptotic diminishing-return function.

### Remaining Balancing

- Exact diminishing-return formula.
- Initial progression strength.
- Asymptotic limit.
- Relationship between stored Puncture DMG and the asymptotic limit.

---

## Additional Maximum HP DMG

- Preserves Poison's application-triggered maximum HP DMG mechanics.
- Successful Poison-applying hits trigger additional maximum HP DMG.
- Stored Poison DMG increases the effective HP DMG percentage through diminishing returns.
- Ordinary attacks without successful Poison applications do not automatically trigger additional maximum HP DMG.
- Toxic Infiltration's Vulnerability does not amplify its percentage-based maximum HP DMG.
- Vulnerability growth and maximum HP DMG scaling remain independent.
- Stored Poison DMG is not consumed when additional damage is triggered.

---

## Duration Extension

- Successful normal attacks extend Toxic Infiltration's remaining duration.
- Normal attacks do not need to successfully apply Poison to extend the duration.
- Each subsequent extension provides progressively less additional time.
- All eligible group members share the same duration-extension progression.
- Changing attackers does not reset the diminishing-return progression.
- Duration-extension progression is independent of Vulnerability progression.
- Duration extension does not reset the entire duration timer.
- Duration extensions should eventually become exhausted or approach a finite cumulative extension limit.

### Remaining Balancing

- Initial duration.
- Initial extension value.
- Diminishing-return formula.
- Maximum cumulative duration extension.
- Whether Poison-applying abilities independently extend the duration.
- Multi-hit and multi-projectile extension behavior.

---

## World Stabilization

- Toxic Infiltration cannot reactivate while already active.
- Upon natural expiration:
    - All associated enemy-side effects disappear.
    - Stored Poison values are removed.
    - Stored Puncture values are removed.
    - Accumulated Vulnerability disappears.
    - Duration-extension progression is removed.
- No lingering effect remains.
- A subsequent valid activation starts with fresh progression.

The expiration represents the world stabilizing itself after prolonged deterioration.

---

## Cleansing

- Cleansing immediately removes Toxic Infiltration.
- All accumulated Vulnerability is removed.
- All associated enemy-side effects disappear.
- Cleansing does not initiate a lingering effect.

---

## Multiplayer

- Toxic Infiltration follows party-shared status ownership.
- Stored Poison and Puncture values are shared within the responsible group.
- Vulnerability progression is shared.
- Duration-extension progression is shared.
- Multiple enemies can independently be affected by Toxic Infiltration.
- Each affected enemy maintains its own progression and duration.
- Independent party interactions follow the general status ownership rules.

---

## Boss Interaction

- Bosses are fully affected by Toxic Infiltration for now.
- No boss-exclusive restrictions are established.
- Numerical balancing against high-HP enemies remains necessary.

---

# Temporary General Status System Consolidation Notes

> This section temporarily contains decisions and remaining questions from the final status combination discussion. Transfer the relevant information into [[Status]] and the individual status documents during the general status system consolidation.

---

## 1. Universal Weakest-Value Replacement

### Confirmed Rules

- Weakest-value replacement replaces ordinary FIFO stack replacement at maximum stack capacity.
- Successful additional applications compare their stored value against the weakest eligible existing stack.
- A stronger incoming stack replaces the weakest existing stack.
- A weaker incoming stack does not replace an existing stack.
- If multiple existing stacks share the weakest value, the oldest of those stacks is selected.
- FIFO therefore remains the secondary selection rule for equally weak existing stacks.
- Individual status-specific exceptions must be documented explicitly.

### Duration Refreshing

- Successful applications refresh ordinary status durations even when their stored values are too weak to replace existing stacks.
- Failed Status Chance rolls do not refresh durations.
- Rejected replacement does not mean the Status Chance application itself failed.
- Fixed-duration statuses and combinations remain exceptions to ordinary refreshing.

### Natural Expiration

- Natural stack decay continues following FIFO where applicable.
- Weakest-value replacement does not determine natural stack removal.

### Cleansing

- Ordinary stack cleansing continues following FIFO.
- Specialized cleansing mechanics remain valid where explicitly established.

### Remaining Questions

- Treatment of incoming stacks with exactly equal values.
- Whether weaker applications can indefinitely preserve unusually powerful critical stacks.
- Comparison of stacks with different physical and magical Damage Categories.
- Comparison of stacks containing multiple stored properties.
- Contributor attribution after replacement.
- Distinction between individual stack replacement and entire completed-set replacement.

---

## 2. Party-Shared Status Ownership

### Confirmed Rules

- All fundamental statuses follow party-shared ownership.
- No fundamental status maintains exclusively personal enemy-side stack pools within a party.
- Party members share:
    - Stack progression.
    - Stored damage values.
    - Stack durations.
    - Applicable replacement mechanics.
    - Applicable enhanced status progression.
- Independent parties and solo players retain independent pools.
- Shared stored values do not automatically remove individual contributor attribution.
- Personal player-side buffs remain distinct from enemy-side status ownership.

### Required Documentation Updates

Remove outdated individual ownership restrictions from older status documents.

In particular, party members must be capable of contributing to, replacing and refreshing shared stacks according to the applicable rules.

### Remaining Questions

- Joining a party.
- Leaving a party.
- Party disbanding.
- Merging previously independent pools.
- Companion ownership.
- Disconnection and map transitions.
- Attribution of contributions belonging to former party members.
- Eligibility of newly joined members for existing completed status effects.

---

## 3. Fixed-Duration Statuses and Combinations

### Confirmed Rules

- Fixed durations remain fixed.
- Ordinary status applications cannot refresh or extend fixed-duration combinations.
- Status Chance Resistance does not shorten fixed combination durations.
- Status DMG Resistance does not shorten fixed combination durations.
- Explicitly established duration-extension mechanics remain valid exceptions.
- Individual player-side buffs may possess independent refreshable durations.

### Existing Duration-Extension Mechanics

|Effect|Extension trigger|
|---|---|
|[[Venomous Stasis]]|Successful eligible hits|
|[[Frost Penetration]]|Successful Ice applications|
|[[Toxic Infiltration]]|Successful normal attacks|

### Poisonous Strikes

- Fixed five-second duration.
- Cannot be refreshed or extended through ordinary attacks or Poison applications.
- The old diminishing duration-extension mechanic is removed completely.
- Replacement through an independently completed Poison set is a separate mechanic that requires review during consolidation.

### Short Circuit

- Fixed five-second enemy-side duration.
- Cannot be extended or refreshed.
- Personal Attack Speed buffs maintain independent refreshable five-second durations.

---

## 4. Universal Diminishing-Return Mechanics

Review whether the status system can use reusable diminishing-return functions with individually configurable parameters.

Potential applications:

- Duration extension.
- Vulnerability progression.
- Poison maximum HP DMG scaling.
- Multi-projectile bonus DMG scaling.
- Additional Stability Barrier destruction scaling.

Diminishing returns must not automatically be treated as a finite cap.

Where indefinite progression would break balancing, establish either:

- An asymptotic upper limit.
- A finite cumulative progression limit.
- A progression sequence that eventually reaches zero.

Exact numerical formulas remain subject to future balancing.

---

## 5. Individual Fundamental Status Revision

|Status|Required review|
|---|---|
|[[Slash]]|Outdated individual ownership and FIFO replacement.|
|[[Impact]]|Weakest-value replacement for Fracture and remembered flat DEF reduction values.|
|[[Puncture]]|Weakest-value replacement during Breach.|
|[[Fire]]|Strongest Burn retention versus individual Heat replacement.|
|[[Ice]]|Stored Ice replacement during Freeze and duration extension.|
|[[Lightning]]|Strongest completed Charge retention versus individual stack replacement.|
|[[Poison]]|Individual stack replacement versus completed-set replacement.|

---

## 6. Individual Combination Revision

|Combination|Required review|
|---|---|
|[[Arc Combustion]]|FIFO and strongest completed Charge interaction.|
|[[Cold Combustion]]|Stored Heat and Burn conversion.|
|[[Toxic Combustion]]|Specialized Toxic Blight DoT as an intentional Poison exception.|
|[[Shattering Voltage]]|Intentional prevention of stored stack replacement.|
|[[Venomous Stasis]]|Duration extensions and repeated activation.|
|[[Synaptic Overload]]|Old Poison Strike references and ordinary attack-triggered HP DMG.|
|[[Cauterization]]|Replacement of weaker bonuses upon reactivation.|
|[[Frozen Wounds]]|Weakest-value replacement during the Frozen Phase.|
|[[Conductive Wounds]]|Weaker reactivation behavior.|
|[[Viral Wounds]]|Vulnerability amplification of percentage-based Poison DMG.|
|[[Thermal Fracture]]|World Stabilization and independent party interactions.|
|[[Shatter]]|Stored Ice replacement during Freeze extensions.|
|[[Disruption]]|Fracture replacement and strongest Charge retention.|
|[[Corrosion]]|Completed Poison set retention and remembered Impact values.|
|[[Internal Combustion]]|Puncture replacement and contributor attribution.|
|[[Frost Penetration]]|Locked Ice values and diminishing duration extensions.|
|[[Short Circuit]]|Already uses weakest-value replacement; verify universal consistency.|
|[[Toxic Infiltration]]|Review against finalized universal rules.|

These are review points, not automatic instructions to remove intentional mechanical differences.

---

## 7. World Stabilization — Remaining General Questions

- Is World Stabilization always restricted to the responsible group's relevant pools?
- Can independent parties activate identical combinations on the same enemy?
- Which contributing statuses can continue accumulating independently?
- Which applications directly modify remembered contributions instead?
- Can another combination consume a status already participating in an active combination?
- Which combinations allow reactivation or replacement?
- Which combinations prohibit reactivation until expiration?
- How are simultaneous eligible combinations prioritized?
- How does physical combination FIFO priority interact with the new weakest-value replacement system?

---

## 8. Damage Calculation — Remaining General Questions

- Independent status critical rolls versus inherited critical DMG.
- Prevention of double critical scaling.
- Damage attribution for application-triggered effects.
- Damage attribution for proportional contributor-based effects.
- Aggregation of Vulnerability from multiple sources.
- Aggregation of flat DEF reduction from independent groups.
- Whether percentage-based maximum HP DMG generally benefits from Vulnerability.
- Status-specific exceptions to ordinary damage calculation.
- Ordering of Vulnerability, Defense and Resistances.
- Guaranteed applications without originating damage.
- Pre-application versus post-application damage calculation.
- Multi-hit and multi-projectile status interactions.
- Simultaneous application resolution.

---

## 9. Stability Barriers — Remaining General Questions

- Percentage-based maximum HP DMG against Stability Barriers.
- Whether all percentage-based Barrier destruction discards excess destruction.
- Ordering of ordinary attack DMG, additional status DMG and percentage-based Barrier destruction.
- Applicable status-specific resistances.
- Remaining Breach-specific Barrier interactions.
- Combination-specific exceptions.

---

## 10. Poison Spreading — Remaining General Questions

- Spreading behavior for every Poison combination.
- Whether Toxic Infiltration spreads ordinary Poison or a specialized effect.
- Whether accumulated Vulnerability can influence spreading.
- Contributor eligibility during active combinations.
- Attribution of application-triggered maximum HP DMG.
- Interaction between spread stacks and independently accumulating sets.
- Whether guaranteed spreading applications trigger additional HP DMG.

The redesigned Poison mechanics documented in [[Poison]] take priority over superseded Poison mechanics.

---

## 11. Final Consolidation Workflow

- [ ] Resolve remaining universal mechanical questions.
- [ ] Finalize weakest-value replacement.
- [ ] Finalize completed-set replacement.
- [ ] Unify party-shared ownership.
- [ ] Unify duration and timer terminology.
- [ ] Establish World Stabilization rules.
- [ ] Review all seven fundamental statuses.
- [ ] Review all eighteen status combinations.
- [ ] Review Otherworldly statuses separately.
- [ ] Remove superseded mechanics and contradictions.
- [ ] Update all affected individual status documents.
- [ ] Replace [[Status]] with the consolidated general rules.
- [ ] Remove this temporary consolidation section from Toxic Infiltration.

---

## Related Notes

- [[Status]]
- [[Poison]]
- [[Puncture]]
- [[Internal Combustion]]
- [[Frost Penetration]]
- [[Short Circuit]]
- [[Corrosion]]
- [[Viral Wounds]]
- [[Venomous Stasis]]
- [[Damage Calculation]]
- [[Stability Barrier System]]
- [[Party]]
- [[Multiplayer]]