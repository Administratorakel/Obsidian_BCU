# World Stabilization

## Overview

World Stabilization represents the world's attempt to stabilize an entity following the disruption caused by physical status combinations.

It temporarily restricts the activation of further physical combinations originating from the corresponding fundamental physical status.

Party-wide World Stabilization does not ordinarily prevent fundamental status accumulation or enhanced physical status progression.

Personal World Stabilization can prevent corresponding physical status applications when a restricted player joins an otherwise unrestricted party.

### Core Principles

- World Stabilization originates from physical combinations.
- World Stabilization is ownership-specific.
- Slash, Impact and Puncture possess independent stabilization restrictions.
- Natural physical combination expiration triggers World Stabilization.
- Cleansing does not trigger World Stabilization.
- Combination replacement does not trigger World Stabilization.
- Existing World Stabilization cannot be cleansed.
- World Stabilization is unaffected by ordinary resistance and duration modifiers.
- Ordinary status accumulation remains possible during party-wide World Stabilization.
- Personal World Stabilization cannot be bypassed through party membership changes.
- Individual combinations determine their applicable stabilization duration and timing.

See [[Status Combinations]], [[Status Ownership]] and [[Status Duration]].

---

## 1. Purpose

World Stabilization serves both a gameplay and narrative purpose.

### Gameplay Purpose

- Prevents uninterrupted activation of physical combinations originating from the same physical status.
- Introduces temporary recovery periods between powerful combination effects.
- Allows players to prepare subsequent combinations during party-wide stabilization.
- Encourages combining different physical and elemental statuses.
- Prevents party membership changes from bypassing combination restrictions.
- Preserves the combat capabilities of unrestricted party members.

### Narrative Purpose

Physical combinations temporarily disrupt the affected entity through the interaction of enhanced physical and elemental statuses.

Following natural combination expiration, the world requires time to stabilize the corresponding disruption.

World Stabilization represents this process rather than an ordinary debuff applied by an attacking player.

---

## 2. World Stabilization Classifications

Each fundamental physical status possesses an independent World Stabilization classification.

| Classification | Restricted Combinations |
|---|---|
| Slash Stabilization | Slash-based combinations |
| Impact Stabilization | Impact-based combinations |
| Puncture Stabilization | Puncture-based combinations |

### General Rules

- Each classification maintains its own duration.
- Different stabilization classifications can coexist.
- One stabilization classification does not inherently restrict another.
- Elemental combinations do not occupy these classifications.
- Each classification is evaluated against the corresponding enemy and ownership context.

---

## 3. Slash Stabilization

Slash Stabilization temporarily prevents the affected ownership context from activating Slash-based combinations against the corresponding enemy.

### Restricted Combinations

- [[Cauterization]]
- [[Frozen Wounds]]
- [[Conductive Wounds]]
- [[Viral Wounds]]

### Permitted Progression

Party-wide Slash Stabilization does not ordinarily prevent:

- Ordinary Slash applications.
- Ordinary Slash DoT.
- Laceration completion.
- Ordinary elemental status applications.
- Eligible Impact combinations.
- Eligible Puncture combinations.
- Eligible elemental combinations.

### Personal Restriction

A player carrying personal Slash Stabilization into an unrestricted party cannot apply Slash stacks against the corresponding enemy until their personal restriction expires.

Direct Slash DMG remains unaffected.

See [[Slash]].

---

## 4. Impact Stabilization

Impact Stabilization temporarily prevents the affected ownership context from activating Impact-based combinations against the corresponding enemy.

### Restricted Combinations

- [[Thermal Fracture]]
- [[Shatter]]
- [[Disruption]]
- [[Corrosion]]

### Permitted Progression

Party-wide Impact Stabilization does not ordinarily prevent:

- Ordinary Impact applications.
- Ordinary Impact DEF reduction.
- Fracture completion.
- Fracture progression.
- Ordinary elemental status applications.
- Eligible Slash combinations.
- Eligible Puncture combinations.
- Eligible elemental combinations.

### Personal Restriction

A player carrying personal Impact Stabilization into an unrestricted party cannot apply Impact stacks against the corresponding enemy until their personal restriction expires.

Direct Impact DMG remains unaffected.

See [[Impact]].

---

## 5. Puncture Stabilization

Puncture Stabilization temporarily prevents the affected ownership context from activating Puncture-based combinations against the corresponding enemy.

### Restricted Combinations

- [[Internal Combustion]]
- [[Frost Penetration]]
- [[Short Circuit]]
- [[Toxic Infiltration]]

### Permitted Progression

Party-wide Puncture Stabilization does not ordinarily prevent:

- Ordinary Puncture applications.
- Ordinary Puncture Vulnerability.
- Breach completion.
- Ordinary Breach effects.
- Ordinary elemental status applications.
- Eligible Slash combinations.
- Eligible Impact combinations.
- Eligible elemental combinations.

### Personal Restriction

A player carrying personal Puncture Stabilization into an unrestricted party cannot apply Puncture stacks against the corresponding enemy until their personal restriction expires.

Direct Puncture DMG remains unaffected.

See [[Puncture]].

---

## 6. Stabilization Activation

World Stabilization ordinarily begins when a physical combination naturally expires.

### Activation Conditions

- A corresponding physical combination was successfully activated.
- The combination reaches natural expiration or its individually established stabilization trigger.
- Its registered participating ownership contexts are determined.
- The combination's applicable stabilization duration is established.
- The corresponding stabilization classification is applied.

### Non-Activating Events

World Stabilization is not inherently triggered by:

- Ordinary physical status expiration.
- Enhanced physical status expiration.
- Elemental status expiration.
- Elemental combination expiration.
- Physical combination cleansing.
- Physical combination replacement.
- Weaker cross-party combination contributions.
- Receiving inherited combination effects.

---

## 7. Stabilization Duration

World Stabilization possesses an individually established duration for each physical combination.

### Default Duration

The provisional default World Stabilization duration is five seconds.

Individual combinations may establish different durations.

### General Rules

- Stabilization duration is independent of the combination's active duration.
- Extending a combination does not inherently extend its subsequent stabilization duration.
- Refreshing a combination does not inherently modify its subsequent stabilization duration.
- Stored offensive DMG does not inherently determine stabilization duration.
- Combination strength does not inherently determine stabilization duration.

### Balancing

Individual stabilization durations and the provisional default duration remain subject to combination balancing.

See [[Status Balancing]].

---

## 8. Ownership-Specific Stabilization

World Stabilization is specific to the corresponding ownership context and affected enemy.

### Applicable Ownership Contexts

- Parties.
- Independent solo players.
- Former party members retaining existing restrictions.

### General Rules

- One party's World Stabilization does not universally restrict independent parties.
- Stabilization against one enemy does not restrict combinations against unrelated enemies.
- Independent ownership contexts maintain their respective stabilization restrictions.
- Different parties can become stabilized at different times against the same enemy.

### Example

Party A is affected by Slash Stabilization against Enemy A.

Party B is not affected by Slash Stabilization against Enemy A.

Party B can still activate eligible Slash combinations against Enemy A.

Party A can still activate eligible Slash combinations against Enemy B.

See [[Status Ownership]].

---

## 9. Participating Parties

World Stabilization applies to all registered participating parties when an enemy-wide physical combination reaches its applicable stabilization trigger.

### Applicable Participants

- The initial activating party.
- Parties submitting weaker successful contributions.
- Parties submitting equally strong successful contributions.
- Parties submitting stronger successful contributions.
- Former owning parties.

### General Rules

- Current ownership is not required to receive World Stabilization.
- Actual combination DMG attribution is not required to receive World Stabilization.
- Weaker successful contributions establish participation.
- Replacement does not erase existing participation records.
- Uninvolved independent parties do not receive the corresponding stabilization restriction.

See [[Status Combinations]].

---

## 10. Equal Stabilization Duration Across Participants

All registered participating ownership contexts receive the same applicable stabilization duration when the corresponding physical combination triggers World Stabilization.

### General Rules

Stabilization duration does not depend on:

- When the party contributed.
- How long the party owned the combination.
- Whether the party ever acquired ownership.
- The strength of its contribution.
- The actual DMG attributed to its contribution.
- The proportion of total participation credit earned.

### Example

A physical combination possesses a five-second World Stabilization duration.

| Party | Contribution |
|---|---|
| Party A | Initial activation |
| Party B | Weaker contribution |
| Party C | Stronger replacement |

When the combination naturally expires, all three parties receive five seconds of the corresponding World Stabilization.

---

## 11. Stabilization & Combination Replacement

Replacing an active physical combination does not trigger World Stabilization.

### General Rules

- Ownership can transfer to another eligible party.
- Existing participation records remain preserved.
- Previously earned combat contributions remain preserved.
- Future DMG attribution follows the retained combination values.
- The previous owner does not immediately receive World Stabilization.

### Subsequent Expiration

When the retained combination reaches its applicable stabilization trigger, all registered participating parties receive its corresponding World Stabilization.

The previous owning party remains included.

See [[Status Combinations]] and [[Status Ownership]].

---

## 12. Stabilization & Combination Ownership Limits

Physical combination ownership restrictions, participation restrictions and World Stabilization are separate mechanics.

### Ownership Restriction

Ordinarily prevents a party from owning multiple active physical combinations originating from the same physical status against the same enemy.

### Participation Restriction

Prevents a participating party from contributing to the same active physical combination more than once.

### World Stabilization

Temporarily prevents activation of physical combinations originating from the corresponding physical status.

### Independent Resolution

All applicable restrictions must be fulfilled before a physical combination can activate.

The expiration of one restriction does not automatically remove another.

---

## 13. Stabilization & Non-Owning Contributions

During ordinary combat, parties can contribute weaker values to an existing physical combination without acquiring ownership.

However, applicable World Stabilization restrictions continue to apply.

### General Rules

- A party affected by Slash Stabilization cannot contribute to Slash-based combinations.
- A party affected by Impact Stabilization cannot contribute to Impact-based combinations.
- A party affected by Puncture Stabilization cannot contribute to Puncture-based combinations.
- Weaker contributions do not bypass World Stabilization.
- Guaranteed combination activation does not bypass World Stabilization.

### Personal Restrictions

An unrestricted party can remain eligible for combination contributions despite containing a personally restricted player.

The personally restricted player follows the personal status application restrictions established in Section 20.

See [[Status Combinations]].

---

## 14. Ordinary Status Accumulation During Stabilization

Party-wide World Stabilization does not ordinarily prevent fundamental status accumulation.

### Permitted Mechanics

- Ordinary chance-based status applications.
- Guaranteed status applications.
- Ordinary stack replacement.
- Ordinary duration refreshing.
- Ordinary status DMG.
- Fundamental status progression.
- Enhanced physical status completion.
- Completed elemental status effects.
- Status spreading.

### Design Philosophy

Players should be able to prepare their subsequent combinations during World Stabilization rather than being prevented from interacting with their fundamental statuses entirely.

Existing ordinary status effects remain functional.

### Personal Stabilization Exception

Players carrying personal World Stabilization into an otherwise unrestricted party cannot apply the corresponding physical status against the affected enemy.

This prevents party changes from bypassing stabilization while preserving ordinary party-wide status progression.

See [[Status Application]], [[Status Stacking]] and [[Status Spreading]].

---

## 15. Combination Preparation During Stabilization

Players can fulfill the ordinary constituent status requirements of a physical combination while its corresponding party-wide World Stabilization remains active.

### General Rules

- Required statuses can accumulate normally.
- Completed statuses retain their ordinary effects.
- Combination activation remains restricted.
- Prepared constituent statuses are not consumed solely because activation is blocked.
- Ordinary duration and decay rules remain applicable.

### Example

A party is affected by Puncture Stabilization.

During stabilization, the party reaches:

- Breach.
- A completed Poison set.

Toxic Infiltration cannot activate while the applicable stabilization restriction remains active.

Both constituent statuses continue following their ordinary mechanics until activation becomes possible or their requirements are no longer fulfilled.

---

## 16. Automatic Activation After Stabilization

When party-wide World Stabilization expires, the system automatically reevaluates applicable combination eligibility.

### General Rules

- A new successful status application is not required.
- Existing constituent statuses must still fulfill the applicable requirements.
- Physical combination ownership restrictions remain applicable.
- Combination participation restrictions remain applicable.
- Combination immunity remains applicable.
- Individual combination restrictions remain applicable.
- Ordinary combination priority determines activation when multiple combinations are eligible.

### Expired Requirements

If required statuses expire before stabilization ends, the corresponding combination cannot activate.

The necessary statuses must be accumulated again.

### Personal Stabilization Expiration

When personal World Stabilization expires:

- The corresponding personal status application restriction ends.
- The player can resume ordinary applications of the affected physical status.
- Existing party-wide restrictions remain unaffected.

See [[Status Combinations]].

---

## 17. Multiple Stabilization Classifications

Different physical stabilization classifications can coexist against the same enemy.

### Example

| Classification | Remaining Duration |
|---|---:|
| Slash Stabilization | 3 seconds |
| Impact Stabilization | Inactive |
| Puncture Stabilization | 1 second |

The affected party can activate eligible Impact combinations immediately.

Puncture combinations become eligible after one second.

Slash combinations become eligible after three seconds.

Each classification expires independently.

---

## 18. Overlapping Stabilization Restrictions

An ownership context can become subject to multiple applicable stabilization restrictions of the same classification.

### General Principle

The longest applicable remaining restriction determines when the ownership context becomes eligible again.

Stabilization durations do not accumulate additively.

### Formula

**Resulting Stabilization Duration = max(Current Remaining Duration, Incoming Stabilization Duration)**

### Example

A party already possesses two seconds of Slash Stabilization.

Another previously participated Slash combination naturally expires and establishes five seconds of Slash Stabilization.

The party now possesses five seconds of effective Slash Stabilization.

It does not possess seven seconds.

### Independent Classifications

Overlapping stabilization is evaluated independently for:

- Slash Stabilization.
- Impact Stabilization.
- Puncture Stabilization.

---

## 19. Stabilization & Party Membership

World Stabilization restrictions cannot be bypassed through ordinary party membership changes.

### Joining a Party

- Players inherit the applicable stabilization restrictions of their new party.
- Existing personal stabilization restrictions remain preserved.
- Joining a party does not inherently shorten existing restrictions.

### Leaving a Party

- Players retain their applicable existing stabilization restrictions.
- Remaining durations continue normally.
- Leaving does not restart or remove stabilization.

### Future Stabilization

Players leaving a party after participating in an active physical combination remain subject to its applicable participation restrictions.

When the combination reaches its applicable stabilization trigger, these former members receive the corresponding personal World Stabilization restriction.

### Joining an Unrestricted Party

Personal World Stabilization restrictions do not automatically transfer to the entire newly joined party.

- The restricted player retains their personal restrictions.
- Unrestricted party members remain eligible to activate corresponding physical combinations.
- Joining an unrestricted party does not bypass personal World Stabilization.
- Existing party-wide restrictions remain unaffected.
- The personally restricted player cannot apply the corresponding physical status against the affected enemy.

See [[Status Ownership]].

---

## 20. Personal World Stabilization

Personal World Stabilization prevents players from bypassing existing stabilization restrictions by joining otherwise unrestricted parties.

### Activation Context

Personal World Stabilization can originate from:

- Leaving a party with an existing stabilization restriction.
- Disbanding a party with an existing stabilization restriction.
- Receiving stabilization from a previously participated combination after leaving its responsible party.

### Personal Status Application Restriction

When a player's personal stabilization restriction exists independently of an otherwise unrestricted party:

- The player cannot apply the corresponding fundamental physical status against the affected enemy.
- The player cannot contribute new corresponding physical stacks to the unrestricted party's shared status pool.
- The player cannot replace corresponding physical stacks through new applications.
- The player cannot refresh corresponding physical status durations through prevented applications.

### Restricted Statuses

| Personal Restriction | Prevented Status Application |
|---|---|
| Slash Stabilization | Slash |
| Impact Stabilization | Impact |
| Puncture Stabilization | Puncture |

### Unaffected Mechanics

Personal World Stabilization does not inherently prevent:

- Direct DMG of the corresponding Damage Type.
- Ordinary attacks.
- Abilities.
- Status applications of other Damage Types.
- Elemental status applications.
- Other eligible physical combinations.
- Elemental combinations.
- Ordinary combat participation.

### Party Independence

The restricted player's personal stabilization does not prevent unrestricted party members from:

- Applying the corresponding physical status.
- Building the corresponding enhanced physical status.
- Activating eligible physical combinations.
- Contributing to existing eligible physical combinations.

### Design Philosophy

Preventing corresponding status applications avoids introducing temporary contributor-specific stack eligibility checks within shared status pools.

The restriction targets the personally restricted player rather than penalizing their entire new party.

---

## 21. Personal & Party-Wide Stabilization Comparison

| Mechanic | Party-Wide Stabilization | Personal Stabilization in an Unrestricted Party |
|---|---|---|
| Corresponding physical status applications | Allowed | Prevented for restricted player |
| Corresponding direct DMG | Allowed | Allowed |
| Corresponding enhanced physical status progression | Allowed | Allowed through unrestricted members |
| Corresponding physical combination activation | Prevented for party | Allowed through unrestricted members |
| Other physical status applications | Allowed | Allowed |
| Elemental status applications | Allowed | Allowed |
| Existing status effects | Remain functional | Remain functional |
| Cleansable | No | No |
| Affected by resistance | No | No |

### Illustrative Example

Player A belongs to Party A.

Party A receives five seconds of Slash Stabilization.

Player A leaves Party A with four seconds remaining and joins unrestricted Party B.

During the remaining four seconds:

- Player A cannot apply Slash stacks against the affected enemy.
- Player A can still deal direct Slash DMG.
- Player A can apply Fire, Ice, Lightning and Poison.
- Player A can apply Impact and Puncture.
- Other Party B members can apply Slash normally.
- Party B can activate an eligible Slash combination.

After Player A's personal Slash Stabilization expires, ordinary Slash applications become available again.

---

## 22. Stabilization & Ownership Context Merging

Exceptional ownership transitions can combine previously independent restrictions.

### General Rules

- Existing party-wide stabilization classifications remain preserved.
- Restrictions are evaluated independently for Slash, Impact and Puncture.
- The longest remaining duration of each corresponding classification is retained.
- Existing restrictions are not added together.
- Ownership transitions do not restore previously restricted combination opportunities.

### Example

| Classification | Party A | Party B | Resulting Restriction |
|---|---:|---:|---:|
| Slash | 2s | 4s | 4s |
| Impact | 3s | None | 3s |
| Puncture | None | 1s | 1s |

This framework handles exceptional ownership transitions without requiring a dedicated party-merging gameplay feature.

### Personal Restriction Distinction

An individual restricted player joining an unrestricted party does not constitute a merger of party-wide stabilization restrictions.

Personal World Stabilization follows its own application restrictions.

---

## 23. Stabilization & Party Disbanding

Disbanding a party does not inherently remove existing World Stabilization restrictions.

### General Rules

- Former members retain their applicable remaining restrictions.
- Existing restriction durations continue normally.
- Previously participated active combinations remain capable of establishing subsequent stabilization.
- Disbanding cannot restore previously consumed participation opportunities.

### Existing Combinations

Existing physical combinations remain active according to their ordinary ownership, replacement and duration rules.

### Joining New Parties

Former members carrying personal stabilization into unrestricted parties follow the personal status application restrictions established in Section 20.

See [[Status Ownership]].

---

## 24. Stabilization & Cleansing

World Stabilization and cleansing are separate mechanics.

### Physical Combination Cleansing

When a physical combination is cleansed:

- Its active combination effects are removed.
- Its constituent fundamental statuses are reduced to three ordinary stacks each.
- No new World Stabilization restriction is established.

Constituent restoration follows [[Status Cleansing]].

### Existing World Stabilization

Cleansing cannot:

- Remove existing World Stabilization.
- Shorten existing World Stabilization.
- Reset existing World Stabilization.
- Refresh existing World Stabilization.

These rules apply equally to personal and party-wide stabilization.

### Complete Entity Cleansing

Complete entity cleansing removes all applicable removable statuses.

- Restored constituent stacks are also removed.
- Existing World Stabilization restrictions remain unaffected.
- No new World Stabilization is triggered.

### Narrative Principle

Cleansing deliberately interrupts the combination before natural stabilization becomes necessary.

---

## 25. Stabilization & Resistance

World Stabilization is not an ordinary resistible status.

### Unaffected Mechanics

Its duration is unaffected by:

- General Status Chance Resistance.
- Individual Status Chance Resistance.
- Status Chance Vulnerability.
- Status DMG Resistance.
- Crowd-Control Resistance.
- Application Immunity.
- Effect Immunity.
- DMG Immunity.
- Ordinary status duration modifiers.

### General Rules

- World Stabilization does not require an additional Status Chance roll.
- Ordinary immunity does not prevent World Stabilization from being established.
- Resistance penetration does not bypass World Stabilization.
- Increased Status Chance does not bypass personal stabilization application restrictions.

See [[Status Resistance]].

---

## 26. Stabilization & Duration Modifiers

Once World Stabilization begins, its duration follows its established timer.

### General Rules

- Successful status applications do not refresh stabilization.
- Status DMG does not extend stabilization.
- Ordinary duration bonuses do not extend stabilization.
- Ordinary duration resistance does not shorten stabilization.
- Combination preparation does not consume stabilization duration beyond ordinary time progression.
- Party changes do not restart stabilization timers.

Additional applicable World Stabilization restrictions can establish a longer remaining restriction according to the overlapping restriction rules.

See [[Status Duration]].

---

## 27. Stabilization & Status Spreading

World Stabilization restrictions are not transferred through status spreading.

### Fundamental Status Spreading

During ordinary party-wide stabilization:

- Fundamental statuses can spread onto the affected entity.
- Spread applications follow their ordinary stacking rules.
- Spread applications can complete ordinary status thresholds.
- Spread applications cannot bypass applicable combination activation restrictions.

### Inherited Combination Effects

Receiving inherited combination effects does not inherently establish World Stabilization.

### Complete Combination Activation

If spreading results in a complete eligible physical combination activation, its subsequent stabilization follows ordinary World Stabilization rules.

### Personal Stabilization

Interactions between personal physical status application restrictions and independently triggered spreading mechanics must respect the purpose of preventing stabilization bypass.

Exact interactions involving previously stored contributions and autonomous spreading remain subject to individual mechanic review.

See [[Status Spreading]].

---

## 28. Stabilization & Inherited Combination Effects

Inherited physical combination effects are distinct from complete physical combination activations.

### General Rules

Receiving an inherited effect does not inherently:

- Trigger World Stabilization.
- Establish physical combination ownership.
- Register physical combination participation.
- Prevent ordinary physical status accumulation.

### Direct Combination Activation

If an inherited effect subsequently becomes incorporated into a directly activated physical combination, ordinary physical combination ownership and stabilization rules become applicable.

See [[Thermal Fracture]] and [[Corrosion]].

---

## 29. Stabilization & Combination-Specific Lingering Effects

Some physical combinations possess effects that remain active after their primary offensive phase ends.

### Examples

- Lingering DEF reductions.
- Remaining execution thresholds.
- Specialized post-activation debuffs.

### General Principles

Lingering effects and World Stabilization are conceptually separate mechanics.

Each applicable combination must establish:

- When its primary active phase ends.
- Whether a lingering phase exists.
- When its complete combination lifecycle ends.
- When World Stabilization begins.
- Whether its lingering phase overlaps World Stabilization.
- How cleansing affects its lingering effects.

### Stabilization Timing

Each physical combination individually determines when World Stabilization begins relative to its lingering phase.

World Stabilization can:

- Begin when the primary active phase ends.
- Begin when the lingering phase ends.
- Follow another explicitly established combination-specific timing.

Individual timing is accepted for now and remains subject to balancing.

### Remaining Development

Existing combinations possessing lingering phases must be reconciled with the universal World Stabilization framework.

See [[Shatter]] and [[Frost Penetration]].

---

## 30. Stabilization & Entity Transformation

An entity transforming without dying ordinarily retains its applicable World Stabilization restrictions.

### General Rules

- Existing remaining durations remain preserved.
- Transformation does not inherently reset stabilization.
- Transformation does not inherently remove stabilization.
- Ordinary status transformation exceptions remain applicable.

Individual enemy transformation mechanics may establish specialized exceptions.

See [[Status Duration]].

---

## 31. Stabilization Visibility

Players should be able to recognize applicable World Stabilization restrictions.

### Relevant Information

- Restricted physical status classification.
- Remaining stabilization duration.
- Affected enemy.
- Relevant ownership context.
- Combination activation being prevented by stabilization.
- Personal physical status applications being prevented by stabilization.

### Multiplayer Presentation

World Stabilization feedback should prioritize restrictions relevant to the observing player's applicable ownership context.

Independent parties may possess different stabilization conditions against the same enemy.

### Personal Restriction Feedback

Players should be able to distinguish between:

- Party-wide combination restrictions.
- Personal physical status application restrictions.
- Ordinary failed Status Chance applications.
- Application Immunity.

### Presentation

The exact interface, icons and visual effects remain under development.

See [[Status Visuals]].

---

## 32. Special Rules & Exceptions

Individual combination mechanics may establish explicitly documented World Stabilization exceptions.

Potential exceptions include:

- Individual stabilization durations.
- Specialized lingering phases.
- Alternative stabilization timing.
- Specialized inherited effects.
- Individual accumulation restrictions.
- Exceptional enemy interactions.

### Personal Stabilization Exception

The prevention of corresponding physical status applications for personally restricted players in unrestricted parties is an intentional exception to the ordinary status accumulation rules.

It does not replace the ordinary party-wide World Stabilization framework.

### Consolidation Principle

Older combination notes contain World Stabilization rules that predate the universal framework.

These older rules must be reviewed before being retained as intentional individual exceptions.

They must not automatically override the latest universal decisions.

---

## Remaining Development

### Individual Combination Review

- Establish or verify stabilization durations for all twelve physical combinations.
- Reconcile older restrictions against ordinary physical status accumulation.
- Reconcile older restrictions against ordinary elemental status accumulation.
- Review combination-specific lingering phases.
- Review World Stabilization timing for multi-phase combinations.
- Remove superseded cleansing-related stabilization rules.

### Multiplayer

- Review stabilization during exceptional ownership transitions.
- Review former party membership tracking during active physical combinations.
- Review personal stabilization interactions during repeated party changes.
- Review overlapping personal and party-wide stabilization restrictions.
- Review personal stabilization interactions with previously stored contributions.
- Review personal stabilization interactions with autonomous status spreading.

### Balancing

- Evaluate the provisional default five-second stabilization duration.
- Evaluate individual stabilization duration differences.
- Evaluate combination preparation during stabilization.
- Evaluate simultaneous combinations originating from different physical statuses.
- Evaluate cross-party combination rotation.
- Evaluate personal status application restrictions as protection against stabilization bypass.

### Visual Representation

- Establish stabilization indicators.
- Establish remaining-duration visualization.
- Establish feedback for prevented combination activation.
- Establish feedback for prevented personal status applications.
- Establish ownership-specific multiplayer presentation.
- Distinguish personal and party-wide stabilization restrictions.

See [[Status Consolidation]], [[Status Balancing]] and [[Status Visuals]].

---

## Related Notes

- [[Status]]
- [[Status Application]]
- [[Status Stacking]]
- [[Status Duration]]
- [[Status Ownership]]
- [[Status Resistance]]
- [[Status Combinations]]
- [[Status Cleansing]]
- [[Status Spreading]]
- [[Status Balancing]]
- [[Status Visuals]]
- [[Status Consolidation]]

### Fundamental Physical Statuses

- [[Slash]]
- [[Impact]]
- [[Puncture]]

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