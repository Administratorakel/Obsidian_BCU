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
- World stabilization prioritizes new combination opportunities over maintenance of existing Viral Wounds.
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
- A completed set of six Slash stacks (Laceration).
- Both sets must belong to the same eligible group or solo player.

Combination eligibility is checked before the applicable ordinary sixth-stack payoff, according to the general combination priority system.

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

Secondary physical accumulation is a universal physical status mechanic, not an exclusive property of Viral Wounds. The following describes its interaction with Slash and Viral Wounds. The universal implementation belongs in [[Status]] and the relevant individual physical status notes.

### Primary Slash Pool

- An ordinary Slash pool accumulates toward six active stacks and Laceration.
- Once the primary pool is full, an incoming successful Slash application is compared against its weakest active stack.
- If the incoming stack is strictly stronger, it replaces the weakest active stack.
- The displaced stack enters the secondary Slash pool.
- If the incoming stack is weaker or equally strong, it enters the secondary pool directly.
- The primary pool therefore retains the six strongest available active stacks while the secondary pool receives excess applications.

### Secondary Slash Pool

- The secondary pool holds up to six stacks.
- Secondary stacks provide no ordinary Slash or Laceration effect while stored in this pool.
- Once full, a stronger incoming secondary stack replaces the weakest stored secondary stack.
- Weaker or equally strong incoming secondary stacks are discarded when the secondary pool is full.
- The secondary pool has its own independent expiration timer and gradual physical-style stack decay.
- Every successful applicable Slash application refreshes the secondary timer, even if neither pool receives a stronger stack.
- The primary timer also refreshes on successful applications, provided its active status or combination permits refreshing.
- Fixed-duration combination effects are not automatically extended through ordinary applications.
- If the primary pool drops below six stacks, the entire secondary pool is immediately discarded.

### Viral Activation from Secondary Slash

- A completed secondary Slash set can serve as the Slash component of a subsequent Viral activation.
- Six completed Poison stacks are still required.
- Successful activation consumes the entire secondary Slash set and the contributing completed Poison set.
- Consuming secondary Slash does not consume, weaken or otherwise remove the primary Slash pool.
- If Viral Wounds is ineligible and no other combination consumes the secondary set, it remains intact and follows its ordinary replacement, refresh and decay rules.

A contributing group or solo player without a full primary Slash pool must first build its own Laceration normally. A completed ordinary Laceration can participate in a combination under the normal eligibility rules; secondary accumulation supplies further completed sets when the primary pool is retained. The final universal routing order between ordinary and secondary sets belongs to the general combination priority review.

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
- Successful replacement counts as progression for world stabilization priority.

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
- Maintenance remains subject to world stabilization priority.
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

World stabilization distinguishes genuine progression from maintenance rather than relying solely on whether Viral Wounds is at maximum capacity.

### Progression

The following count as progression:

- Initial Viral Wounds activation.
- Generating an additional attached Viral Stack below maximum capacity.
- Successfully replacing the weakest detached Viral Stack at maximum capacity under Section 9.

Viral progression has equal priority to other new viable status combinations. The general combination priority system resolves competing progression opportunities.

### Maintenance

The following count as maintenance:

- Refreshing existing attached Viral Stacks without generating a new one.
- Improving the activating owner's existing attached Viral Stack.
- Improving the shared incorporated Slash or Poison sets without generating a new attached Viral Stack.

Other viable new combinations within the activating group's or solo player's status pools take priority over Viral maintenance. If no such combination is available, eligible Viral maintenance may resolve.

### Priority Summary

| Situation | Classification |
| --- | --- |
| No Viral Wounds exists; initial activation is eligible | Progression |
| Below four stacks; contributor can generate an attached stack | Progression |
| Below four stacks; contributor already owns an attached stack | Maintenance |
| Four stacks; valid detached replacement is available | Progression |
| Four stacks; no valid detached replacement, at least one attached stack exists | Maintenance |
| Four detached stacks; no valid replacement | Ineligible |

### Simultaneous Opportunities

- If multiple groups or solo players compete for limited Viral progression opportunities, FIFO is determined by when the required completed sets became eligible.
- Stored DMG strength does not determine the order of competing progression attempts.
- Genuinely simultaneous opportunities without a distinguishable FIFO order are resolved randomly.
- Eligibility must be evaluated against the current stack count and ownership after each resolved activation.

The complete universal priority order between elemental combinations, physical combinations and other competing opportunities remains a separate system-level review.

---

## 12. Shared Incorporated Damage Sets

Viral Wounds retains exactly one incorporated Slash set and one incorporated Poison set, each containing six stacks.

### Strength-Based Retention

- The initial combination supplies both incorporated sets.
- Every subsequent successful activation supplies six Slash and six Poison stacks for comparison against the corresponding incorporated set.
- Stronger incoming stacks replace the weakest incorporated stacks of their respective status type.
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
- If cleansing causes an ordinary primary physical pool to fall below six stacks, its secondary pool is discarded under the universal secondary accumulation rule.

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
- Active Viral Wounds does not inherently prevent ordinary Slash and Poison accumulation or other eligible status combinations.
- Secondary pools and ordinary pools remain subject to general physical combination limitations and world stabilization priority.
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

- Complete universal status combination priority and set-routing order, including ordinary versus secondary completed physical sets and competing elemental combinations.
- Universal documentation of secondary physical accumulation, including consistency with the existing Fracture enhancement mechanic.
- Exact comparison metrics and tie-breaking rules for the individual underlying physical and Poison damage stacks wherever not already defined by their own notes.
- Exact interaction between preserved Poisonous Strikes and independently active ordinary Poisonous Strikes, following the established Poison buff rules.
- Exact interaction of ordinary and incorporated Laceration tick scheduling, following the general status timing rules.
- Exact order of vulnerability calculation alongside [[Puncture]] and other damage modifiers.
- Whether a newly gained Viral Stack amplifies a damage event occurring during the same activation.
- Stability Barrier overflow calculation order under the general damage system.
- Exact interface presentation of detached timers and strength-improvement feedback.

The dedicated Viral progression, maintenance, ownership, detachment, replacement and cleansing rules are established. The outstanding items above are cross-system integration, implementation or balancing details rather than new Viral progression decisions.

---

## Related Notes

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
