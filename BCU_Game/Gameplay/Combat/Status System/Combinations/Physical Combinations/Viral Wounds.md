# Viral Wounds

**Combination:** [[Poison]] + [[Slash]]  
**Category:** Elemental + Physical  
**Identity:** Progressive DMG vulnerability through repeated combination activations, cooperative progression and strength-based retention.  
**Duration:** 5 seconds  
**Maximum Viral Stacks:** 4 (provisional)  
**DMG Vulnerability per Viral Stack:** 12.5% (provisional)  
**Combination Cooldown:** None

---

## 1. Design Philosophy

- Viral Wounds represents progressive contamination and deterioration of existing wounds.
- It preserves the originating damage effects of Poison and Laceration rather than introducing an independent damage source.
- Coordinated contributions from independent groups and solo players increase the enemy's DMG vulnerability.
- Continued status application allows maintenance and improvement of the incorporated damage effects.
- Viral Stack progression, individual Viral Stack strength, incorporated damage strength and individual damage attribution are separate mechanics.
- The universal combination priority system prioritizes new combinations and genuine progression over maintenance of existing Viral Wounds. World Stabilization is a separate enemy-wide activation restriction.
- Changes in group ownership have irreversible consequences for detached Viral Stacks.

---

## 2. Ownership & Status Structure

Viral Wounds exists as one unified combination status on an affected enemy.

It maintains:

- Up to four individual Viral Stacks, shared across eligible groups and solo players.
- One incorporated set of six Slash stacks.
- One incorporated set of six Poison stacks.
- A shared expiration timer for attached Viral Stacks.
- Independent remaining durations for detached Viral Stacks.

The incorporated sets are shared by the combination and are not separate damage pools for each Viral Stack.

Each group uses its own party-shared fundamental status pools when preparing a contribution. Solo players use their own independent status pools. Different groups and solo players do not combine their incomplete fundamental sets to satisfy the activation requirement.

See [[Status]] and [[Party]].

---

## 3. Initial Activation

The initial activation requires:

- A completed set of six Poison stacks.
- A completed set of six Slash stacks, either primary Laceration or an eligible completed secondary Slash pool. Primary takes consumption priority when both qualify.
- Both sets must belong to the same eligible group or solo player.

Combination eligibility is checked before the applicable ordinary sixth-stack payoff, subject to the universal priority hierarchy, enemy-wide Slash family availability and applicable World Stabilization. See [[Status Combinations]].

Upon successful initial activation:

- The two contributing completed sets are consumed into Viral Wounds.
- Their originating damage effects are preserved within the combination.
- The first attached Viral Stack is created.
- Its originating group or solo player is registered as its owner.
- Its individual strength is stored.
- The five-second shared attached-stack duration begins.

Viral Wounds is independent of subsequently accumulating ordinary status pools. New ordinary Slash and Poison stacks can accumulate according to their respective rules.

---

## 4. Secondary Physical Stack Accumulation

Secondary physical accumulation is universal, not exclusive to Viral Wounds. See [[Status Stacking]], [[Status Duration]] and [[Slash]].

### Primary Slash Pool

- Successful applications fill primary up to six active stacks (Laceration). The sixth application completes primary but does not itself produce a secondary stack.
- Subsequent applications compare incoming stored offensive DMG, including applicable stored critical properties, with the weakest primary record. FIFO selects the oldest among equally weak retained candidates.
- Only strictly stronger incoming values replace a primary record. Route the displaced record to secondary, preserving its original timestamp, category, stored properties and individual attribution.
- Equal or weaker incoming records enter secondary directly without modifying primary.

### Secondary Slash Pool

- Secondary holds up to six stacks and provides no ordinary Slash or Laceration DoT.
- If space remains, retain the routed record. At capacity, replace the weakest secondary record only if the routed value is strictly stronger; use FIFO among equally weak retained candidates. Otherwise discard it.
- No record is duplicated by displacement. Each successful ordinary application supplies at most one new record across the two pools.
- Secondary has an independent shared expiration timer and gradual FIFO decay. Primary has its own shared timer.
- While primary is incomplete, successful applications build and refresh primary only. Subsequent overflow applications to a full primary refresh both eligible timers even when neither retained pool improves.
- Each eligible timer uses **max(Current Remaining Duration, Incoming Duration)**. Failed or prevented applications refresh neither. Fixed-duration combination effects are not automatically extended.
- Natural decay or cleansing that reduces a completed primary pool below six discards the entire secondary pool, including its timer and completion timestamp. Secondary threshold loss alone does not remove Laceration.

### Primary-First Combination Consumption

- Either completed physical pool can supply six Slash stacks to an eligible Viral activation with six completed Poison stacks from the same ownership context.
- If both qualify, consume primary first. Primary consumption through a valid combination is not natural decay or cleansing and does not discard secondary.
- Surviving secondary retains its independent remaining duration, stored values, attribution and completion timestamp. It remains effectless and decays independently.
- After primary consumption, new applications rebuild primary first. Secondary cannot be replenished or refreshed until primary is complete and another successful application reaches overflow.
- A completed surviving secondary set can activate an eligible combination even if primary is incomplete or empty. Consuming secondary does not consume, weaken or refresh primary merely because secondary was used.
- If Viral Wounds is ineligible and no other combination consumes the prepared set, it remains subject to ordinary retention and duration rules.

### Example

| Event | Primary Slash | Secondary Slash | Poison |
|---|---:|---:|---:|
| Both physical pools completed | 6 | 6 | 0 |
| Poison completes | 6 | 6 | 6 |
| Eligible Viral activation consumes primary | 0 | 6 | 0 |
| Primary partially rebuilt and Poison completed again | 2 | 6 | 6 |
| Eligible Viral progression or maintenance consumes secondary | 2 | 0 | 0 |

This example assumes all events occur before applicable decay and all combination eligibility conditions are satisfied. It does not imply a guaranteed activation or bypass of competing combinations.

### Completion Timestamps

Primary and secondary each receive a completion timestamp when reaching six. Replacement and refreshing do not change a still-complete pool's timestamp. Losing and regaining completion establishes a new timestamp. Consumption removes only the consumed pool's completion record. Individual stack timestamps remain distinct from completion timestamps.

---

## 5. Viral Stack Progression & DMG Vulnerability

Every active Viral Stack grants an additive 12.5% DMG vulnerability.

| Viral Stacks | DMG Vulnerability |
| ---: | ---: |
| 1 | +12.5% |
| 2 | +25% |
| 3 | +37.5% |
| 4 | +50% |

- The maximum of four includes both attached and detached Viral Stacks.
- Each additional Viral Stack requires a successful eligible combination activation using six Slash and six Poison stacks.
- Ordinary Slash or Poison applications alone cannot grant Viral Stacks.
- Successful improvement of incorporated damage values is not required for progression.
- The number of incorporated damage-dealing stacks does not increase with Viral Stack count.
- No separate vulnerability cap is applied beyond the provisional four-stack limit.

### Applicable DMG

Viral vulnerability is a target-side modifier, not a direct increase to a player's offensive attributes.

It applies to applicable incoming HP DMG, including:

- Physical DMG.
- Magical DMG.
- Elemental DMG.
- Normal attacks.
- Abilities.
- Damage over time.
- Eligible status combination DMG.
- The preserved Poison and Laceration damage effects within Viral Wounds.

All eligible attackers benefit from the vulnerability regardless of Viral Stack ownership.

Stability Barriers protect against this amplification. See Section 14.

---

## 6. Contribution Registration & Group Ownership

- Every attached Viral Stack belongs to the group or solo player that successfully generated it.
- Each group or solo player can own at most one attached Viral Stack per enemy.
- Ownership belongs to the group as an entity, not to the individual members who supplied its contributing status stacks.
- Registration occurs only when an attached Viral Stack is actually generated, including successful replacement of a detached stack.
- Maintenance alone does not register a new contribution.
- A registered owner may maintain Viral Wounds without generating additional Viral Stacks.
- Group members can join or leave without detaching an existing group-owned Viral Stack, provided the group continues to exist.
- Individual damage attribution remains separate from group ownership.

### Eligibility Restoration

- Natural expiration or cleansing of a Viral Stack removes its corresponding contribution registration.
- After a detached stack expires, its original contributor can qualify for progression again, provided the current group or solo identity does not already own an attached Viral Stack.
- A group that performed maintenance at the four-stack cap without receiving a stack remains eligible for progression when an available slot opens.
- Joining a group does not prevent that group from qualifying for its own contribution solely because a member previously contributed as a solo player.

---

## 7. Attached & Detached Viral Stacks

### Attached Viral Stacks

- Attached stacks belong to an existing eligible group or solo identity.
- All attached stacks share a five-second expiration timer.
- Every successful Viral activation refreshes all attached stacks to the full duration, regardless of which group or solo player performed it.
- Attached stacks continue to grant their full vulnerability contribution.

### Detachment

A Viral Stack becomes detached when its owning identity ceases to be eligible to maintain that contribution, including:

- A solo contributor joining a group.
- Dissolution of the group that owns the stack.

Individual members joining or leaving a continuing group do not detach its group-owned stack.

Upon detachment:

- The stack retains its remaining duration at the moment of detachment.
- It begins expiring independently of the attached stacks.
- Its original strength and application order remain stored.
- It continues granting its full 12.5% vulnerability until removed.
- It continues occupying one of the four Viral Stack slots.
- It cannot be refreshed by later activations.
- Detachment is irreversible, even if the original group is reformed or the original owner returns.

Detached stacks expire naturally unless cleansed or successfully replaced under the special replacement rules.

### Example — Solo Player Joins a Group

1. Player A creates one Viral Stack while playing solo.
2. Player A joins Group B; the original solo stack becomes detached.
3. Group B successfully generates its own attached Viral Stack.
4. The enemy temporarily possesses two Viral Stacks.
5. The original detached solo stack expires independently.
6. Group B's attached stack remains eligible for refresh.

### Exclusively Detached Stacks

Viral Wounds continues functioning normally if all its remaining Viral Stacks are detached. Its incorporated damage effects and vulnerability persist until the last stack is removed or expires.

---

## 8. Individual Viral Stack Strength

Every Viral Stack remembers an individual strength value distinct from the shared incorporated damage pools.

**Viral Stack Strength = Sum of stored DMG of the six contributing Slash stacks + Sum of stored DMG of the six contributing Poison stacks**

- The value is determined from the contributing combination before its stacks are merged into the shared incorporated sets.
- The value is used for individual Viral Stack replacement comparisons.
- It does not modify the 12.5% vulnerability provided by that Viral Stack.
- It does not create additional damage effects.
- It is not recalculated from target defenses, vulnerabilities or the current shared incorporated sets.
- Improvements to the shared incorporated sets do not automatically change the individual Viral Stack's remembered strength.
- A successful replacement of an owned attached stack or a detached stack establishes a new remembered strength.
- Equal strength is insufficient for replacement.

---

## 9. Individual Viral Stack Replacement

### Own Attached Stack

A group or solo player may improve its own attached Viral Stack through a successful eligible maintenance activation.

- The incoming combination must have strictly higher strength than its existing attached stack to replace it.
- Successful replacement updates the remembered strength and application timestamp.
- The Viral Stack remains attached to the same owner.
- The total Viral Stack count remains unchanged.
- The owner's registration remains valid.
- This is maintenance, not progression.
- Other groups' attached Viral Stacks cannot be replaced.
- A maintenance activation that does not improve the owner's strength can still refresh the attached stacks and improve the shared incorporated sets.

### Detached Stack Replacement at Maximum Capacity

When four Viral Stacks are active, a group or solo player without an existing attached Viral Stack may qualify for progression through detached stack replacement.

1. Identify the weakest Viral Stack overall, considering both attached and detached stacks.
2. If several stacks share the lowest strength, prioritize detached stacks among them.
3. If several equally weak detached stacks remain, select the oldest through FIFO.
4. The incoming combination must have strictly higher strength than the selected weakest stack.
5. Replacement is permitted only if the selected weakest stack is detached.

If replacement succeeds:

- Exactly one detached Viral Stack is removed permanently.
- A new attached Viral Stack replaces it and receives a new application timestamp.
- The new owner is registered.
- The total Viral Stack count remains four.
- All attached Viral Stacks refresh to five seconds.
- Other detached Viral Stacks continue expiring independently.
- The contributing completed sets are consumed and can improve the shared incorporated damage pools.
- Successful replacement counts as genuine progression in the universal combination priority hierarchy.

If the weakest stack is attached, a stronger detached stack cannot be selected instead. If the incoming strength is equal to or lower than the weakest stack, replacement fails.

A group that already owns an attached Viral Stack cannot use this mechanism to acquire a second attached stack.

### Example — Four Detached Stacks

| Existing Stack | Strength | State |
| --- | ---: | --- |
| A | 100 | Detached |
| B | 150 | Detached |
| C | 200 | Detached |
| D | 250 | Detached |

An eligible new group activates with a combination strength of 175.

- Stack A is replaced by a new attached stack of strength 175.
- B, C and D remain detached and retain their independent expiration timers.
- The count remains four immediately after replacement.
- If no other progression occurs, the three detached stacks expire naturally, leaving one attached stack.

---

## 10. Maintenance & Duration

### Successful Activation

Any successful Viral activation consumes its two contributing completed sets and processes the applicable incorporated damage improvements.

- Initial activation creates the first attached stack.
- Eligible progression below maximum capacity generates a new attached stack.
- Eligible detached replacement at maximum capacity generates a new attached stack in place of one detached stack.
- Maintenance refreshes attached stacks without adding a Viral Stack.
- Maintenance can improve the activating owner's own attached stack if the incoming strength is higher.

### Maintenance Eligibility

- Groups and solo players that have already contributed may maintain Viral Wounds at any stack count.
- At maximum capacity, groups and solo players that have not contributed can also perform maintenance if progression is unavailable and at least one attached stack can be refreshed.
- Maintenance without generation of a new attached stack does not register a contribution.
- Maintenance remains subject to the universal combination priority hierarchy and applicable activation restrictions.
- If all four stacks are detached and a valid detached replacement cannot occur, Viral Wounds is ineligible for activation.
- In this case, neither contributing set is consumed by Viral Wounds, and other eligible combinations or ordinary resolution remain possible.

### Duration Resolution

- Every successful Viral activation refreshes all attached Viral Stacks to five seconds.
- Detached durations are never refreshed.
- Attached stacks expire simultaneously when their shared timer reaches zero.
- Detached stacks expire independently.
- Viral Stacks do not undergo ordinary physical gradual stack decay.
- Duration continues during immunity and invulnerability phases.
- A valid activation occurring at exactly the same time as expiration resolves before expiration; detached stacks are still not refreshed.
- Viral Wounds can remain active indefinitely through continued valid maintenance or progression.
- The combination and both shared incorporated sets disappear when the final Viral Stack is removed or expires.

---

## 11. World Stabilization & Combination Priority

Viral progression and maintenance are separate from enemy-wide World Stabilization. See [[Status Combinations]] and [[World Stabilization]].

### Universal Resolution Hierarchy

1. New combinations and genuine combination progression, at equal priority.
2. Combination maintenance, including eligible refreshing and stored-value improvements without genuine progression.
3. Ordinary sixth-stack payoffs, when no eligible combination takes priority.

Elemental and physical combinations have equal standing within the same tier. When competing for the same completed set, select the oldest eligible completed partner set through FIFO completion timestamps. If priority and relevant completion timestamps are genuinely identical, select randomly, not by stored DMG or a fixed internal status order.

### Viral Progression

- Initial Viral Wounds activation.
- Generating an additional attached Viral Stack below maximum capacity.
- Successfully replacing the weakest detached Viral Stack at maximum capacity under Section 9.

### Viral Maintenance

- Refreshing existing attached Viral Stacks without generating a new one.
- Improving the activating owner's existing attached Viral Stack.
- Improving the shared incorporated Slash or Poison sets without generating a new attached Viral Stack.

Eligible new combinations and genuine progression take priority over competing Viral maintenance. If no higher-priority eligible opportunity consumes the required sets, maintenance may resolve.

### Priority Summary

| Situation | Classification |
|---|---|
| No Viral Wounds exists; initial activation eligible | Progression |
| Below four stacks; contributor can generate an attached stack | Progression |
| Below four stacks; contributor already owns an attached stack | Maintenance |
| Four stacks; valid detached replacement available | Progression |
| Four stacks; no valid detached replacement, at least one attached stack exists | Maintenance |
| Four detached stacks; no valid replacement | Ineligible |

### Simultaneous Opportunities

- If independent groups or solo players compete for limited Viral progression opportunities, FIFO is determined by when their required completed sets became eligible.
- Stored strength does not determine the order of competing attempts. Genuinely simultaneous equal-priority opportunities are resolved randomly.
- When both physical pools qualify for the same combination, primary is consumed first, as described in Section 4.
- Resolve eligible combinations sequentially and reevaluate the current state after each activation, including stack count, registrations, detached replacement eligibility and remaining prepared sets.
- No completed set may be consumed twice. Blocked candidates do not consume their sets merely because activation is prohibited.
- Immediately reevaluate prepared combinations when applicable World Stabilization expires or an active combination expires and removes a blocking condition. No new application is required if the prepared sets remain eligible.
- Resolve complete cleansing events before reevaluating combinations.

### Enemy-Wide Slash Family Restriction

Only one active Slash-family physical combination can exist against the same enemy. Viral Wounds is a single shared instance; its attached-stack registration and progression do not create additional combination instances. Other Slash combinations cannot activate while the family slot is occupied. Elemental, Impact and Puncture combinations remain eligible under their own rules.

World Stabilization applies to the enemy and corresponding physical family, not to personal or party identities. While applicable Slash Stabilization is active, ordinary Slash buildup, Laceration and secondary overflow remain permitted, but new Slash combination activation is restricted. Party changes cannot remove the restriction.

The general physical combination expiration framework governs applicable stabilization timing when the final Viral Stack naturally expires. No separate stabilization timer or cooldown is created for each individual Viral Stack, detachment, replacement, maintenance or cleansing. Full Viral cleansing releases the active family slot without triggering new stabilization; existing stabilization is unaffected. The five-second attached duration remains distinct from the provisional default World Stabilization duration.

---

## 12. Shared Incorporated Damage Sets

Viral Wounds retains exactly one incorporated Slash set and one incorporated Poison set, each containing six stacks.

### Strength-Based Retention

- The initial combination supplies both incorporated sets.
- Every subsequent successful activation supplies six Slash and six Poison stacks for comparison against the corresponding incorporated set.
- Strictly stronger incoming stacks replace the weakest incorporated stacks of their respective status type, using stored offensive DMG including applicable stored critical properties. FIFO selects the oldest among equally weak retained candidates; equal incoming values never replace retained records.
- Weaker or equally strong incoming stacks are consumed without improving the incorporated set.
- Slash and Poison are compared independently; an improvement to one set does not require improvement to the other.
- The incorporated sets retain their strongest six Slash and six Poison stacks rather than adding a second damage set or replacing the entire set wholesale.
- All contributing stacks are consumed upon successful activation, whether or not they improve stored DMG.
- No successful damage replacement is required for Viral progression or maintenance.

### Independence from Viral Stack Ownership

- Incorporated stacks preserve their originating damage properties and individual contributor attribution.
- Detachment, expiration, replacement or partial cleansing of an individual Viral Stack does not remove its originating incorporated damage contributions.
- Players leaving their groups do not remove previously incorporated contributions.
- The shared incorporated sets remain active while at least one Viral Stack remains.
- The individual Viral Stack strength values remain separate from the current shared incorporated sets.

### Preserved Laceration

- The incorporated Slash set continues dealing its ordinary Laceration DoT within Viral Wounds.
- Its stored physical and magical damage categories are preserved.
- Its stored critical results and applicable Critical DMG multipliers are preserved.
- Its ordinary DEF penetration and individual damage attribution remain applicable.
- Its effect is preserved through subsequent activations, with stronger incoming Slash stacks replacing weaker incorporated ones.
- Secondary Slash itself does not deal ordinary DoT before incorporation.

See [[Slash]].

### Preserved Poison Effects

- The incorporated completed Poison set preserves its applicable originating damage effects and stored properties.
- Poisonous Strikes follows its established mechanics where applicable.
- Subsequent activations preserve the stronger incorporated Poison values rather than creating duplicate Poison sets within Viral Wounds.
- Independently accumulating ordinary Poison stacks remain possible.
- Poison propagation uses the currently incorporated Poison set as described in Section 15.

See [[Poison]].

---

## 13. Cleansing

### Partial Viral Cleansing

When a cleanse removes one Viral Stack:

- Remove the oldest Viral Stack through FIFO, regardless of its attachment state or stored strength.
- Remove its corresponding 12.5% vulnerability contribution.
- Remove its contribution registration; the original group or solo player may qualify again if otherwise eligible.
- Do not alter the shared incorporated Slash or Poison sets.

When a cleanse removes multiple but not all Viral Stacks, apply the same FIFO rule for the specified number of stacks.

### FIFO Application Order

- Initial stack generation establishes its application timestamp.
- Successful individual Viral Stack replacement establishes a new timestamp and makes the replacement the newest stack.
- Ordinary maintenance and duration refreshes do not change existing application timestamps.
- Detachment does not change application order.

### Full Viral Cleansing

- Cleansing all Viral Stacks removes the entire combination.
- Both shared incorporated damage sets are removed.
- No incorporated stacks are returned to ordinary or secondary accumulation pools.
- All remaining contribution registrations belonging to that Viral Wounds instance are removed.

### Individual Status Cleansing

- Cleansing ordinary Slash or ordinary Poison does not directly cleanse their incorporated Viral Wounds sets.
- Viral Wounds must itself be cleansed to remove its Viral Stacks.
- Independently active ordinary and secondary pools continue to follow their applicable cleansing rules.
- If cleansing reduces a completed ordinary primary physical pool below six stacks, its remaining secondary pool is discarded. Ordinary cleansing affects both pools according to applicable scope; intentional combination consumption is not cleansing.
- Partial cleansing preserves surviving attached and detached timers. Full cleansing triggers no new World Stabilization and restores no constituent records. Complete entity cleansing removes all applicable independently stored ordinary records as well. See [[Status Cleansing]].

---

## 14. Stability Barrier Interaction

- Stability Barriers protect against the DMG amplification provided by Viral Wounds.
- Viral vulnerability does not increase DMG dealt to Stability Barriers.
- Incorporated Slash and Poison damage retain their individually established barrier interactions.
- Viral Wounds does not inherently grant Stability Barrier penetration.
- Applicable incoming HP DMG benefits from Viral vulnerability once the barrier no longer protects it.
- Exact calculation order for a damage instance that crosses from barrier DMG into HP DMG follows the general Stability Barrier and damage calculation rules; no new overflow formula is established here.

See [[Stability Barrier System]], [[Stability Barrier]] and [[Damage Calculation]].

---

## 15. Poison Propagation on Enemy Death

- When the affected enemy dies, applicable Viral Wounds Poison propagation references the six currently incorporated Poison stacks.
- Propagation strength uses the stored properties of that shared incorporated Poison set.
- Individual Viral Stack strength, ownership and attachment state do not influence propagation strength.
- Viral Stack count does not duplicate the incorporated Poison set or directly multiply the number of propagation events.
- Propagation applies ordinary Poison stacks, not a complete Viral Wounds combination or Viral Stack, according to the established Poison propagation mechanics.
- Applicable stored damage and individual contributor attribution are preserved according to those mechanics.
- Receiving enemies resolve their own ordinary status accumulation and combination eligibility.

See [[Poison]] for the established death-triggered propagation rules, targeting, spread strength and recipient calculations.

---

## 16. Damage Attribution

### Incorporated Damage

- Every incorporated Slash and Poison stack retains its original individual contributor.
- Group membership changes do not transfer individual DMG attribution.
- Expiration, detachment, replacement or cleansing of the originating Viral Stack does not alter attribution of damage stacks still incorporated in Viral Wounds.
- When a stronger damage stack replaces an incorporated stack, attribution follows the retained stack's original contributor.
- Shared incorporated damage is not duplicated for each contributing group or Viral Stack.

### Vulnerability-Amplified Damage

- Additional DMG caused by Viral vulnerability is attributed to the player dealing the amplified DMG.
- It is not attributed to the groups or solo players owning the Viral Stacks merely because they supplied the vulnerability.
- Individual contribution and aggro attribution remain subject to the applicable general systems.

See [[Participation and Loot]], [[Multiplayer]] and [[Damage Calculation]].

---

## 17. Status Application & Combination Compatibility

- Successful status applications contribute through the ordinary status application rules.
- Blocked attacks do not apply contributing stacks.
- Missed or dodged attacks do not apply contributing stacks.
- Successful, unblocked attacks that deal zero DMG through mitigation or resistance can still apply statuses where otherwise eligible.
- Complete DMG resistance does not inherently prevent status accumulation.
- Ordinary Status Chance Resistance remains applicable.
- Active Viral Wounds does not inherently prevent ordinary Slash and Poison accumulation or eligible elemental, Impact and Puncture combinations. Other Slash combinations are blocked by the occupied enemy-wide Slash family slot.
- Secondary and primary pools follow the universal activation restrictions, completion timestamps and combination priority hierarchy in Sections 4 and 11.
- No completed set may be consumed twice by competing combinations.
- No combination-specific cooldown is applied.

---

## 18. Boss & PvP Interaction

### Bosses

- Viral Wounds can affect bosses.
- Immunity and invulnerability phases do not pause its duration.
- The combination rewards sustained status application against high-HP enemies.
- Boss-specific vulnerability adjustments may be introduced following testing.

### PvP

- Viral Wounds is available in both PvE and PvP.
- The same fundamental progression, ownership, detachment, cleansing and retention mechanics apply to affected players.
- PvP-specific balancing adjustments may be introduced following testing.

---

## 19. Visual Representation

- Viral Wounds possesses a distinct status icon and visual identity.
- The current Viral Stack count is displayed.
- Remaining duration is communicated, accounting for shared attached duration and independently expiring detached stacks.
- Increasing Viral Stack count visually communicates progressive contamination and deterioration.
- Individual Viral Stack strength values remain hidden from players.
- Stored offensive values are not displayed numerically.
- Successful strength improvements are communicated through a brief visual glow or similar feedback.
- Exact visualization of attached versus detached stacks and their independent timers remains an interface design detail.

---

## 20. Numerical Balancing & Remaining System-Level Details

### Provisional Numerical Values

- Four maximum Viral Stacks.
- 12.5% additive DMG vulnerability per Viral Stack.
- 50% maximum vulnerability from four Viral Stacks.
- Five-second attached-stack duration.
- Six Slash and six Poison stacks per successful activation.
- No combination-specific cooldown.

These values remain subject to playtesting, including potential boss-specific and PvP adjustments.

### Remaining Cross-System Implementation Details

- Implement the finalized universal priority, primary-first routing, secondary duration and completion timestamp rules. See [[Status Combinations]], [[Status Stacking]] and [[Status Duration]].
- Confirm specialized Poison stored offensive value calculations and any explicit individual exceptions; the universal comparison criterion and strict replacement rules are finalized.
- Reconcile any remaining individual combination lifecycle exceptions with the enemy-wide World Stabilization framework without adding a separate Viral Stack cooldown.
- Exact interaction between preserved Poisonous Strikes and independently active ordinary Poisonous Strikes, following the established Poison buff rules.
- Exact interaction of ordinary and incorporated Laceration tick scheduling, following the general status timing rules.
- Exact order of vulnerability calculation alongside [[Puncture]] and other damage modifiers.
- Whether a newly gained Viral Stack amplifies a damage event occurring during the same activation.
- Stability Barrier overflow calculation order under the general damage system.
- Exact interface presentation of detached timers and strength-improvement feedback.

The dedicated Viral progression, maintenance, ownership, detachment, replacement and cleansing rules, together with universal secondary accumulation and combination priority, are established. The outstanding items above are cross-system integration, implementation or balancing details rather than new Viral progression decisions.

---

## Related Notes

- [[Status Stacking]]
- [[Status Duration]]
- [[Status Cleansing]]
- [[Status Combinations]]
- [[World Stabilization]]

- [[Status]]
- [[Slash]]
- [[Poison]]
- [[Puncture]]
- [[Damage Calculation]]
- [[Stability Barrier System]]
- [[Stability Barrier]]
- [[Party]]
- [[Multiplayer]]
- [[Participation and Loot]]
