# Status Ownership

## Overview

The Status Ownership system determines how statuses are owned, shared, maintained and attributed between individual players, parties and companions.

### Core Principles

- Ordinary fundamental status pools are party-specific.
- Independent players possess their own status pools.
- Party members contribute to shared status pools.
- Individual contributor attribution is preserved.
- Elemental combinations are party-specific.
- Physical combinations are enemy-wide.
- Enemy-wide defensive debuffs can benefit independent parties.
- Status ownership, DMG attribution and participation are separate mechanics.
- Individual status and combination mechanics can override universal ownership rules.

See [[Status]], [[Party]] and [[Status Combinations]].

---

## 1. Ownership Classifications

| Mechanic | Ownership |
|---|---|
| Ordinary physical status pools | Party-specific |
| Ordinary elemental status pools | Party-specific |
| Enhanced physical statuses | Party-specific |
| Completed elemental sets | Party-specific |
| Elemental combinations | Party-specific |
| Physical combinations | Enemy-wide |
| Effective DMG Vulnerability | Enemy-wide |
| Effective DEF reduction | Enemy-wide |
| Effective crowd control | Enemy-wide |
| Enemy Stability Barrier | Enemy-wide |
| Personal status-generated buffs | Individual eligibility |
| World Stabilization | Party-specific |

Independent solo players maintain their own ordinary status pools.

Otherworldly ownership mechanics are determined individually.

See [[Instability]] and [[Coptering]].

---

## 2. Ordinary Status Pool Ownership

Every ordinary fundamental status pool belongs to its corresponding party or independent solo player.

### Party-Shared Pools

Members of the same party contribute to the same status pool against the same enemy.

Party members can collectively:

- Apply status stacks.
- Replace existing stacks.
- Refresh eligible shared durations.
- Reach completion thresholds.
- Generate enhanced physical statuses.
- Complete elemental sets.
- Fulfill combination requirements.

The number of party members does not increase the ordinary maximum stack count.

### Independent Pools

Independent parties and non-allied solo players maintain separate status pools.

They cannot ordinarily:

- Replace another party's stacks.
- Refresh another party's ordinary status durations.
- Consume another party's completed sets.
- Use another party's status buildup to fulfill combination requirements.

See [[Status Application]], [[Status Stacking]] and [[Status Duration]].

---

## 3. Individual Stack Attribution

Shared pool ownership does not remove individual stack attribution.

Each stack retains its applicable:

- Original contributor.
- Originating damage source.
- Damage Category.
- Stored offensive DMG.
- Critical properties.
- Application timestamp.
- Status-specific properties.

Different party members can contribute different offensive values and Damage Categories to the same pool.

### Replacement

When a stack is replaced:

- Future DMG attribution transfers to the incoming contributor.
- Previously dealt DMG remains attributed to the original contributor.
- Previously generated aggro remains unchanged.
- Previously earned participation credit remains unchanged.

### Rejected Applications

A weaker application rejected through ordinary stack replacement does not acquire attribution over the retained stack.

Eligible duration refreshing remains possible.

See [[Status Stacking]] and [[Status Damage]].

---

## 4. Physical & Magical Contributions

Physical and magical contributions share the same underlying status pool.

### General Rules

- Both Damage Categories contribute equally toward completion thresholds.
- Neither Damage Category receives preferential retention.
- Stacks compete through ordinary weakest-value replacement.
- Individual Damage Categories remain preserved.
- The effective Damage Category distribution can change through subsequent applications.

Sharing a status pool does not convert its individual damage components into a single Damage Category.

See [[Status Application]] and [[Status Damage]].

---

## 5. Joining a Party

When an independent player joins a party, their applicable existing ordinary status pools merge with the party's corresponding pools.

### General Rules

- Existing stack counts are not added together.
- The strongest eligible stacks are retained.
- Original contributor attribution is preserved.
- Original application timestamps are preserved.
- Original stored offensive values are preserved.
- Merging does not inherently create additional status applications.

New party members can immediately contribute to existing party-owned ordinary status pools.

They can:

- Apply additional stacks.
- Replace existing stacks.
- Refresh eligible durations.
- Contribute toward completion thresholds.
- Participate in eligible combinations.

### Personal World Stabilization

New party members carrying personal World Stabilization cannot apply the corresponding fundamental physical status against the affected enemy when joining an otherwise unrestricted party.

This restriction does not automatically transfer to their new party.

Unrestricted members can continue applying the corresponding status and activating eligible combinations.

See [[World Stabilization]].

See [[Status Stacking]].

---

## 6. Merging Ordinary Status Pools

### Merged Stack Count

**Merged Stack Count = Largest Original Stack Count**

The strongest available stacks from all merging pools are retained until the resulting stack count is reached.

### Retention Priority

1. Highest intrinsic status strength.
2. Highest stored offensive DMG.
3. Newest application timestamp.

### Example

| Player A | Player B |
|---:|---:|
| 100 | 150 |
| 200 | 180 |
| 300 | 350 |
| 400 | — |

The merged pool retains four stacks.

Retained stored DMG values:

200, 300, 350, 400.

### Duration

The merged ordinary pool inherits the longest remaining duration.

Merging does not provide a free duration refresh.

### Completion Thresholds

Merging cannot artificially trigger a new completion threshold merely by adding existing stack counts together.

### Attribution

Retained stacks preserve:

- Their original contributors.
- Their stored offensive values.
- Their original application timestamps.
- Their chronological FIFO order.

See [[Status Stacking]] and [[Status Duration]].

---

## 7. Merging Completed Sets

Completed sets are retained as complete instances rather than reconstructed through ordinary stack merging.

### Selection Rules

- The stronger completed set survives.
- Equally strong completed sets prioritize the newer completed set.
- The retained set keeps its own remaining duration.
- Original stored values remain unchanged.
- Original contributor attribution remains unchanged.
- Merging does not reactivate the completed set.
- Merging does not refresh its duration.

Individual completed-set mechanics may require specialized handling.

### Merging Elemental Combinations

If merging ownership contexts contain separate active instances of the same elemental combination:

- The stronger instance survives intact.
- Equally strong instances prioritize the newer instance.
- The retained instance preserves its remaining duration.
- Stored values and contributor attribution remain unchanged.
- Merging does not reactivate or refresh the combination.

See [[Status Stacking]] and [[Status Duration]].

---

## 8. Leaving a Party

When a player leaves a party, their previously contributed stacks remain within the original party's status pools.

### Existing Contributions

Existing contributions retain:

- Stored offensive DMG.
- Contributor attribution.
- Damage Category.
- Critical properties.
- Application timestamps.
- Remaining shared duration.

Leaving a party does not inherently remove or redistribute existing contributions.

### Future Contributions

Subsequent applications belong to the player's new ownership context.

This may be:

- Their independent solo status pool.
- Their new party's status pool.

Future applications do not directly maintain or replace their previously contributed stacks within the former party's pool.

### Attribution

Former party members continue receiving applicable DMG attribution from their previously contributed stacks until those stacks expire, are removed or are replaced.

---

## 9. Party Disbanding

When a party disbands entirely, its existing ordinary shared status pools remain active until natural expiration or removal.

### General Rules

- Existing pools are not immediately removed.
- Existing stacks are not redistributed to their original contributors.
- Disbanded pools cannot receive further ordinary applications.
- Disbanded pools cannot receive ordinary duration refreshing.
- Original stored properties remain unchanged.
- Original contributor attribution remains preserved.

Former party members establish independent ownership contexts for subsequent applications.

### Active Physical Combinations

Existing enemy-wide physical combinations remain active after their originating party disbands.

Their stored values and attribution remain preserved until expiration, removal or eligible replacement.

---

## 10. Contributor Absence

Existing status contributions persist when their original contributor:

- Dies.
- Disconnects.
- Leaves the map.
- Leaves their party.

Contributor absence does not inherently:

- Remove existing stacks.
- Remove existing stored offensive values.
- Recalculate existing stored values.
- Reassign DMG attribution.
- Remove previously earned participation credit.
- Shorten remaining durations.

Personal buffs and effects requiring the active presence of a contributor follow their individual mechanics.

See [[Status Duration]] and [[Status Damage]].

---

## 11. Companion Contributions

Companions contribute to their owner's corresponding status ownership context.

### Pool Ownership

Companion status applications belong to:

- Their owner's independent status pools when playing solo.
- Their owner's party-shared status pools when playing in a party.

Companion applications follow ordinary status application and replacement rules.

### Attribution

Companion-generated status DMG contributes toward their owner's:

- DMG attribution.
- Aggro.
- Participation.
- Loot eligibility.

The companion remains identifiable internally as the original originating source.

### Individual Mechanics

Specialized companion effects may define individual exceptions.

See [[Targeting and Aggro]] and [[Participation and Loot]].

---

## 12. Shared DMG Resolution

Ordinary damaging status pools resolve their DMG independently from other ownership contexts.

### Party-Shared DMG

Multiple party members can contribute toward the same scheduled damage event.

Applicable damage components are aggregated when they share:

- The same status pool.
- The same Damage Category.
- The same Damage Type.
- The same scheduled damage event.

Applicable flat DEF is applied once to each aggregated damage component.

### Individual Attribution

Actual aggregated DMG is attributed proportionally to its individual contributors.

**Individual DMG Attribution = Final Aggregated DMG × (Individual Offensive Contribution / Total Offensive Contribution)**

### Example

| Contributor | Offensive Contribution | Final Attribution |
|---|---:|---:|
| Player A | 400 | 300 |
| Player B | 200 | 150 |
| Total | 600 | 450 |

The enemy receives 450 actual DMG.

Shared pool ownership does not duplicate this DMG across party members.

See [[Status Damage]].

---

## 13. Independent Party DMG

Different parties and independent solo players can maintain separate damaging status pools against the same enemy.

### General Rules

- Each ordinary pool calculates its own DMG.
- Each ordinary pool maintains its own applicable tick schedule.
- Each ordinary pool maintains its own duration.
- Independent pools retain independent contributor attribution.

Multiple ordinary DoT instances can therefore damage the same enemy simultaneously.

Independent ownership does not prevent players from benefiting from applicable enemy-wide defensive debuffs.

---

## 14. Enemy-Wide Defensive Debuffs

Certain status effects modify the enemy itself rather than only modifying interactions with their originating party.

### Enemy-Wide Effects

Examples:

- Physical DEF reduction.
- Magical DEF reduction.
- Physical DMG Vulnerability.
- Magical DMG Vulnerability.
- Applicable status-specific DMG amplification.
- Applicable crowd-control effects.
- Applicable Stability Barrier weaknesses.

These effects can benefit players outside their originating party.

### Identical Sources

Identical DEF reduction and Vulnerability sources use strongest-value aggregation.

### Different Sources

Different compatible DEF reduction and Vulnerability sources stack additively within their corresponding calculation categories.

### Independent Damage Categories

Physical and magical defensive debuffs are evaluated independently.

### Expiration

When the strongest applicable ordinary debuff expires, the next strongest active applicable debuff takes effect.

The underlying ordinary status pools remain independently owned.

See [[Status Damage]] and [[Status Resistance]].

---

## 15. Enemy-Wide Crowd Control

Crowd control affects the enemy universally regardless of its originating party.

### General Rules

- Overlapping stuns retain the longest remaining applicable duration.
- Normal non-Cold Slow follows strongest-value aggregation.
- Cold applications from independent parties can collectively contribute toward freezing the enemy.
- Freeze extension restrictions cannot ordinarily be bypassed through independent party ownership.
- Crowd-control resistance is enemy-wide unless individually specified differently.

Ordinary status buildup remains independently owned even when its resulting crowd-control effects are resolved universally.

Individual Ice and combination mechanics determine their exact Slow and Freeze interactions.

See [[Ice]] and [[Status Resistance]].

---

## 16. Enemy-Wide Stability Barriers

An enemy possesses one universal Stability Barrier that independent parties can collectively weaken.

### General Rules

- Barrier capacity is shared across all attackers.
- Applicable Barrier DMG contributes toward participation.
- Barrier capacity consumed through prevented crowd control contributes toward participation.
- Destroying the Barrier does not inherently grant additional last-hit participation credit.
- Previously earned Barrier participation remains recorded if the Barrier regenerates.

Individual Barrier interactions remain governed by their respective status and combination mechanics.

See [[Stability Barrier System]] and [[Participation and Loot]].

---

## 17. Combination Ownership

Combination ownership differs between elemental and physical combinations.

### Elemental Combinations

Elemental combinations remain party-specific.

Independent parties may maintain separate instances of the same elemental combination against the same enemy.

Their applicable:

- Stored values.
- Durations.
- DMG attribution.
- Progression.
- Contributor-specific benefits.

remain independently managed.

### Physical Combinations

Physical combinations are enemy-wide.

Only one active instance of each individual physical combination can exist against the same enemy.

Different physical combinations originating from the same physical status may coexist when activated by different parties.

### Example

The following combinations may coexist:

| Party | Slash Combination |
|---|---|
| Party A | Frozen Wounds |
| Party B | Conductive Wounds |
| Party C | Viral Wounds |
| Party D | Cauterization |

Each combination remains subject to its individual requirements and ownership restrictions.

See [[Status Combinations]].

---

## 18. Combination Eligibility

Parties must independently fulfill the applicable status requirements for combination activation.

### General Rules

- A party cannot use another party's ordinary status stacks.
- A party cannot consume another party's completed elemental sets.
- A party cannot use another party's enhanced physical statuses.
- Only the activating party's applicable status resources are consumed or preserved according to the combination's mechanics.

### Physical Combination Limit

A party can ordinarily own only one active physical combination per originating physical status against the same enemy.

The restriction is evaluated independently for:

- Slash combinations.
- Impact combinations.
- Puncture combinations.

Different parties can own different combinations originating from the same physical status.

### Exceptional Party Ownership Transitions

If party ownership changes result in a party owning multiple active combinations originating from the same physical status:

- Existing combinations remain active.
- Existing combinations are not forcibly removed.
- The party cannot acquire another combination originating from that physical status while the ordinary ownership limit is reached or exceeded.
- Applicable World Stabilization restrictions continue to apply.

This rule primarily handles exceptional ownership transitions rather than establishing a dedicated party-merging feature.

### Participation Without Ownership

A party already owning a physical combination can submit a weaker contribution to another active physical combination originating from the same fundamental physical status.

The contribution must not transfer ownership.

All applicable participation restrictions, World Stabilization restrictions and individual requirements remain applicable.

Stronger or equally strong contributions that would exceed the ownership limit remain prohibited.

See [[Status Combinations]].

---

## 19. Physical Combination Records

Enemy-wide physical combinations distinguish between three separate records.

| Record | Purpose |
|---|---|
| Ownership | Identifies the party owning the retained combination instance |
| DMG Attribution | Identifies contributors receiving actual generated DMG credit |
| Participation | Records parties and contributors that have contributed to the active combination |

These records do not inherently represent the same entities.

### Example

A party can contribute to an existing stronger physical combination without acquiring ownership or future actual DMG attribution.

Its successful contribution still grants applicable participation credit and contributor-specific benefits.

---

## 20. Initial Physical Combination Activation

When no corresponding physical combination is active, an eligible activation establishes a new enemy-wide instance.

The activation determines:

- Initial owning party.
- Initial stored combination values.
- Initial DMG attribution.
- Initial duration.
- Initial participation records.
- Applicable contributor-specific benefits.

The activating party is registered as a participant in that combination.

---

## 21. Weaker Cross-Party Contributions

An independent eligible party can contribute to an already active physical combination.

If its submitted combination values are weaker than the retained values:

- Its required status resources are consumed according to the individual combination mechanics.
- The existing combination retains its stored values.
- The existing owning party retains ownership.
- Existing actual DMG attribution remains unchanged.
- The duration can be refreshed.
- Existing diminishing returns progression remains unchanged.
- The contributing party is registered as a participant.
- The contributing party receives applicable proportional participation credit.
- Eligible contributor-specific buffs may activate.

### Duration

The refreshed duration cannot shorten the existing remaining duration.

Otherwise fixed-duration physical combinations can receive eligible cross-party refreshing for now.

### Further Combination Opportunities

A party that contributes without acquiring ownership can remain eligible to activate a different combination originating from the same physical status.

However, it cannot contribute to the same active physical combination again.

See [[Status Duration]] and [[Status Combinations]].

---

## 22. Stronger & Equal Cross-Party Contributions

If an eligible independent party contributes stronger or equally strong combination values, the existing physical combination can be replaced.

### Replacement Effects

- Ownership transfers to the incoming party.
- Retained stored combination values are replaced.
- Future actual DMG attribution is updated.
- Applicable diminishing returns progression resets.
- The longer remaining duration is preserved.
- Previous participation credit remains preserved.
- Previous participating parties remain registered.

### Previous Owner

The previous owning party becomes eligible to activate a different combination originating from the same physical status, provided its remaining requirements and restrictions permit it.

It remains unable to contribute to the same active physical combination again.

See [[Status Stacking]], [[Status Duration]] and [[Status Combinations]].

---

## 23. Physical Combination Participation Restrictions

Each participating party can contribute to the same active enemy-wide physical combination only once.

### General Rules

The restriction applies to:

- The initial activating party.
- Parties submitting weaker contributions.
- Parties submitting equally strong contributions.
- Parties submitting stronger contributions.
- Former owning parties.

Replacing the retained combination does not erase its existing participating-party records.

### Party-Wide Restriction

The participation restriction applies to the entire participating party, including members who did not personally contribute.

New members joining a participating party inherit its applicable participation restrictions.
### Leaving a Participating Party

Players leaving a participating party retain its applicable combination participation restrictions.

- Leaving does not restore eligibility to contribute to the same active physical combination.
- Former members receive the corresponding World Stabilization restriction when the combination naturally expires.
- Changing parties cannot bypass existing participation restrictions.

### Merging Participating Parties

When party ownership contexts merge:

- Existing combination participation restrictions are preserved.
- The resulting party inherits the applicable restrictions of both originating parties.
- Merging does not restore previously consumed contribution opportunities.
### Expiration

A participating party cannot ordinarily activate the same combination again until:

1. The corresponding active combination has ended.
2. Its applicable World Stabilization restriction has expired.

Cleansing does not trigger a new World Stabilization duration.

Existing World Stabilization restrictions remain unaffected by cleansing.

See [[World Stabilization]].

---

## 24. Combination Participation Credit

Successful contributions to enemy-wide physical combinations can grant participation credit independently of actual generated DMG.

### Contribution Strength

Participation credit is proportional to the applicable submitted stored DMG.

Weaker contributions can therefore grant participation credit without replacing the stronger retained combination.

### Actual DMG Attribution

Actual combination DMG remains attributed according to its retained stored values and individual attribution mechanics.

Submitting a weaker contribution does not inherently grant a share of the existing stronger combination's future actual DMG.

### Replacement

When a stronger or equally strong contribution replaces the retained combination:

- Previous actual DMG attribution remains recorded.
- Previous participation credit remains recorded.
- Future actual DMG attribution follows the incoming stored values.
- Previous participants retain the credit earned through their earlier contributions.

### Remaining Development

The exact mathematical relationship between submitted stored DMG and participation credit remains undecided.

This must be established during the participation and loot formula revision.

See [[Participation and Loot]].

---

## 25. Combination Contribution Example

### Initial Activation

Party A activates Frozen Wounds with 1,000 applicable stored DMG.

- Party A owns the combination.
- Its applicable contributors receive actual generated DMG attribution.
- Party A is registered as a participant.

### Weaker Contribution

Party B activates Frozen Wounds with 800 applicable stored DMG.

- Party A retains ownership.
- Existing stored DMG remains 1,000.
- The duration is refreshed where applicable.
- Party B receives applicable proportional participation credit.
- Party B is registered as a participant.
- Party B can activate a different eligible Slash combination.

### Stronger Contribution

Party C activates Frozen Wounds with 1,500 applicable stored DMG.

- Party C acquires ownership.
- Stored DMG becomes 1,500.
- Future actual DMG attribution follows Party C's contributing values.
- Applicable diminishing returns progression resets.
- Previous participation credit remains preserved.
- Parties A, B and C remain registered as participants.

### Result

None of the three parties can contribute to the same active Frozen Wounds combination again.

Other eligible independent parties can still contribute.

The example values illustrate ownership behavior rather than finalized combination DMG calculations.

---

## 26. Personal Buff Eligibility

Shared status ownership does not automatically grant personal status-generated buffs to every party member.

### General Rules

- Individual statuses determine their eligible beneficiaries.
- Individual combinations determine their eligible beneficiaries.
- Newly joined members do not automatically qualify for existing contributor-specific buffs.
- Contributors must fulfill the corresponding eligibility requirements.
- Completed-set replacement can update beneficiary eligibility.

### Weaker Combination Contributions

Eligible contributors can receive applicable combination-specific personal buffs even when their submitted combination values do not replace the retained instance.

### Poisonous Strikes

Eligibility follows the individual Poison mechanics.

See [[Poison]].

### Other Personal Benefits

See the respective individual elemental status and combination notes.

---

## 27. World Stabilization Ownership

World Stabilization is party-specific even when its originating physical combination is enemy-wide.

### General Rules

- World Stabilization is tracked independently for Slash, Impact and Puncture.
- Natural expiration of a physical combination applies the corresponding restriction to all its participating parties.
- Participating parties receive the same applicable stabilization duration.
- Parties that did not participate do not inherit that restriction.
- Ordinary status buildup can continue during World Stabilization.
- World Stabilization cannot be cleansed or modified through resistance.

### Party Changes

When parties merge, the longer applicable remaining World Stabilization restriction is retained.

Players retain their applicable remaining restrictions when leaving a party.

Party changes must not provide a means of bypassing World Stabilization.

### Individual Stabilization Timing

Each physical combination determines its applicable stabilization timing relative to any active or lingering phases.

### Personal Application Restrictions

Personal World Stabilization can prevent corresponding physical status applications when a restricted player joins an otherwise unrestricted party.

This does not prevent unrestricted party members from applying the corresponding status or activating eligible combinations.

See [[World Stabilization]].

---

## 28. Status Spreading Ownership

Spread statuses retain their applicable original contributor attribution.

### General Rules

- Original stored offensive values are preserved according to the spreading mechanic.
- Original contributors remain attributable.
- The player triggering spreading does not automatically acquire attribution over all transferred contributions.
- Spread stacks follow their applicable receiving status pool's ownership rules.
- The number of contributors does not inherently multiply the number of spread stacks.

Individual spreading mechanics can preserve proportional contributions from multiple original contributors.

### Spreading After Party Changes

Spread statuses preserve their originating ownership context.

- A contributor changing parties does not transfer previously contributed statuses to their new party.
- Subsequent spreading remains associated with the originating status pool's ownership context.
- Original contributor attribution remains preserved.
- Former party members cannot maintain their previous party's pools through new ordinary applications.
- If the originating party cannot maintain its status pools, those pools naturally expire.

See [[Status Spreading]] and [[Poison]].

---

## 29. Aggro Attribution

Status-generated DMG contributes toward enemy aggro according to its actual individual attribution.

### General Rules

- Ordinary direct hits generate their normal aggro.
- Status application does not inherently generate additional aggro.
- Subsequent status-generated DMG generates applicable aggro.
- Shared status pools do not distribute aggro equally among all party members.
- Previously generated aggro remains unchanged when ownership or stored contributions change.
- Companion-generated aggro follows companion ownership rules.

See [[Targeting and Aggro]].

---

## 30. Participation & Loot

Applicable status-related contributions are considered when determining enemy participation.

### Contribution Sources

- Actual HP DMG.
- Actual Stability Barrier DMG.
- Barrier capacity consumed through prevented crowd control.
- Successful physical combination contributions.
- Other individually established participation sources.

### General Rules

- Shared pool ownership does not automatically grant equal participation credit to all members.
- Individual contributor attribution remains relevant.
- Previously earned participation credit is preserved when stacks are replaced.
- Cleansing does not remove previously earned participation credit.
- Barrier regeneration does not remove previously earned participation credit.
- Combination replacement does not remove previously earned participation credit.

### Remaining Development

The entire participation and loot formula requires revision to account for the expanded contribution system.

Enemy disengagement and recovery-related participation reset conditions remain undecided.

See [[Participation and Loot]].

---

## 31. Otherworldly Ownership

Otherworldly statuses are not automatically assigned ordinary party-shared ownership rules.

Their compatibility with universal ownership mechanics is reviewed individually.

See:

- [[Instability]]
- [[Coptering]]

---

## 32. Special Rules & Exceptions

Individual status and combination mechanics take priority over universal ownership rules when explicitly established.

Potential exceptions include:

- Specialized personal buff eligibility.
- Alternative contributor attribution.
- Contributor-dependent effects.
- Specialized spreading ownership.
- Independent progression records.
- Restricted combination participation.
- Alternative combination ownership.
- Otherworldly ownership mechanics.

Exceptions must be documented within their respective individual notes.

Where applicable, relevant exceptions should also be communicated to players through status descriptions, tooltips or combat feedback.

### Physical Combination Cleansing Ownership

Only the current owning context receives the ordinary constituent statuses restored through physical combination cleansing.

Original individual contributor attribution remains preserved.

Previously participating parties do not receive restored stacks.

This ownership rule remains provisional.

See [[Status Cleansing]].

See [[Status Visuals]].

---

## Remaining Development

### Party Ownership

- Review exceptional ownership transitions during multiplayer implementation.

### Combination Attribution

- Review individual combination DMG attribution formulas.
- Review proportional contribution calculations involving multiple contributors.
- Review contributor-specific personal buff eligibility.

### Participation

- Revise the participation and loot formula.
- Establish combination participation weighting.
- Establish Barrier contribution weighting.
- Establish enemy recovery-related participation reset conditions.

### Individual Consistency

- Review fundamental status ownership rules.
- Review elemental combination ownership rules.
- Review physical combination ownership rules.
- Review Otherworldly ownership mechanics.

See [[Status Consolidation]] and [[Status Balancing]].

---

## Related Notes

- [[Status]]
- [[Status Application]]
- [[Status Stacking]]
- [[Status Duration]]
- [[Status Damage]]
- [[Status Resistance]]
- [[Status Combinations]]
- [[Status Cleansing]]
- [[Status Spreading]]
- [[World Stabilization]]
- [[Status Balancing]]
- [[Status Visuals]]
- [[Multiplayer]]
- [[Party]]
- [[Participation and Loot]]
- [[Targeting and Aggro]]
- [[Stability Barrier System]]