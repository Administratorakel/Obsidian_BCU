# Venomous Stasis — Status Combination

**Combination:** [[Ice]] + [[Poison]]  
**Status Family:** Elemental + Elemental  
**Identity:** Sustained offensive damage and prolonged crowd control through repeated attacks  
**Additional Damage Category:** Magical  
**Additional Damage Type:** Poison  
**Activation:** Six Ice stacks and six Poison stacks within the same eligible ownership context  
**Initial Duration:** 5 seconds (provisional)  
**Duration Extension:** Additive with diminishing returns  
**Ownership:** Independent per eligible group  
**Damage Attribution:** 50% original contributors / 50% triggering player (provisional)  
**Combination-Specific Cooldown:** None  
**Combination-Specific World Stabilization:** None for now  
**Availability:** Solo and multiplayer  
**Design Status:** Fundamental mechanics established; numerical balancing and technical implementation pending

---

## 1. Overview

Venomous Stasis combines accumulated Ice and Poison offensive properties into a persistent combination that rewards sustained aggression against an affected enemy.

The combination consumes both contributing completed elemental sets and attempts to establish its own Freeze or Enhanced Slow.

Successful eligible attacks against the affected enemy:

- Generate additional Magical Poison DMG.
    
- Extend the remaining duration of Venomous Stasis.
    
- Extend its associated crowd control while that crowd control remains active.
    
- Progress a shared diminishing duration extension mechanic.
    

Additional Poison DMG is dealt immediately following each eligible hit.

The consumed elemental values are retained throughout the combination's duration and are not depleted by repeated damage applications.

The combination remains offensively functional against enemies resistant or immune to its associated crowd control.

---

## 2. Design Philosophy

Venomous Stasis rewards sustained aggression, attack frequency and cooperation between players.

Unlike [[Shattering Voltage]], which sacrifices accumulated Ice for immediate burst DMG, Venomous Stasis attempts to preserve its associated frozen condition while repeatedly generating additional Poison DMG.

Its primary strategic elements are:

- Sustained offensive pressure.
    
- Frequent successful attacks.
    
- Additional Poison DMG.
    
- Extended crowd-control opportunities.
    
- Cooperation between original status contributors and actively attacking players.
    
- Independent offensive effectiveness against crowd-control-immune enemies.
    

Diminishing duration extensions prevent an individual activation from receiving indefinite duration extensions without requiring an artificial combination cooldown.

Even after the diminishing extension progression becomes exhausted, the remaining combination duration continues providing additional offensive value.

Initial implementation should evaluate the natural limitations of the combination before introducing attack frequency restrictions, internal cooldowns or damage caps.

---

## 3. Activation Requirements

Venomous Stasis requires:

- An eligible completed six-stack Ice set.
    
- An eligible completed six-stack Poison set.
    
- Both contributing sets belonging to the same eligible ownership context.
    

General activation requirements follow [[Status Combinations]].

### Eligible Ice States

The completed Ice requirement follows the established eligibility rules in [[Ice]].

Eligible Ice states may include:

- Ordinary direct Freeze.
    
- Enhanced Slow replacing Freeze against Freeze-immune enemies.
    
- A newly completed Ice set during its immediate combination eligibility check.
    

The enemy does not necessarily need to be visibly frozen.

Accumulated crowd control originating from unrelated ownership contexts does not independently fulfill the constituent requirement.

### Eligible Poison States

The completed Poison requirement follows the established eligibility rules in [[Poison]].

A completed Poison set may remain eligible while an independent ordinary Poison building set accumulates.

The independently accumulated ordinary building set does not automatically become part of Venomous Stasis.

### Activation Through Protection

For now, the following properties do not inherently prevent Venomous Stasis from activating:

- Freeze immunity.
    
- Slow immunity.
    
- Ice DMG Resistance.
    
- Poison DMG Resistance.
    
- Stability Barrier protection.
    
- Ordinary crowd-control protection.
    

These properties affect the applicable individual effects rather than inherently preventing the combination itself.

Explicit combination activation immunity and applicable universal restrictions remain governed by [[Status Resistance]] and [[Status Combinations]].

---

## 4. Activation Priority

Venomous Stasis follows the established universal combination priority rules.

Eligible combinations are evaluated before ordinary sixth-stack payoffs.

When Venomous Stasis successfully activates:

- Consume its contributing completed Ice and Poison sets.
    
- Skip the ordinary sixth-stack payoff of the triggering set.
    
- Establish Venomous Stasis as an independent combination status.
    
- Capture the applicable stored elemental offensive values.
    
- Capture original contributor attribution.
    
- Establish the initial combination duration.
    
- Establish a new diminishing duration extension progression.
    
- Attempt its associated combination-specific Freeze or Enhanced Slow.
    

### Rejected Activation

A combination candidate does not consume its constituents merely because it was evaluated.

If Venomous Stasis cannot activate or fails its replacement requirements:

- Do not consume the contributing elemental sets.
    
- Do not refresh an existing Venomous Stasis.
    
- Do not reset its diminishing returns progression.
    
- Do not apply new combination-specific crowd control.
    
- Evaluate alternative eligible combinations according to established priority rules.
    

If no eligible combination successfully activates, resolve the applicable ordinary constituent payoffs.

The exact universal priority between competing elemental combinations remains subject to the final Core Mechanics audit.

---

## 5. Constituent Consumption

### Ice Consumption

Upon successful activation:

- Consume the entire contributing completed Ice set.
    
- Retain its applicable stored offensive values within Venomous Stasis.
    
- Retain its original contributor information.
    
- Remove ordinary Freeze or Slow effects dependent on the consumed Ice set.
    
- Preserve unrelated crowd-control sources.
    

Venomous Stasis subsequently attempts to establish its own associated Freeze or Enhanced Slow.

The combination's crowd control is independent of the consumed ordinary Ice effect.

If the triggering sixth Ice stack directly activates Venomous Stasis, its ordinary independent sixth-stack payoff is skipped.

### Poison Consumption

Upon successful activation:

- Consume the entire contributing completed Poison set.
    
- Retain its applicable stored offensive values within Venomous Stasis.
    
- Retain its original contributor information.
    
- Remove the ordinary Poisonous Strikes effect associated with that consumed completed set.
    

Do not consume a separate independently accumulated ordinary Poison building set.

Venomous Stasis establishes its own additional Poison DMG rather than preserving the consumed ordinary Poisonous Strikes effect.

If the triggering sixth Poison stack directly activates Venomous Stasis, its ordinary independent sixth-stack payoff is skipped.

### Unrelated Status Effects

- Independently accumulated ordinary statuses remain unaffected.
    
- Unrelated completed sets remain unaffected.
    
- Unrelated active combinations remain unaffected unless an explicitly established interaction exists.
    
- Other groups' status pools remain unaffected.
    

---

## 6. Combination Ownership

Venomous Stasis is independently owned by each eligible ownership context.

See [[Status Ownership]] and [[Status Combinations]].

### Independent Instances

Each eligible group can maintain one active Venomous Stasis instance against the same enemy.

Different groups may simultaneously maintain their own independent instances.

Each instance independently retains:

- Consumed Ice offensive values.
    
- Consumed Poison offensive values.
    
- Original contributor records.
    
- Additional Poison DMG strength.
    
- Remaining combination duration.
    
- Diminishing duration extension progression.
    
- Associated crowd-control state.
    
- Associated crowd-control duration.
    
- Replacement eligibility.
    

Different groups do not merge their Venomous Stasis instances.

### Trigger Eligibility

Only eligible members of the owning group can trigger that group's additional Poison DMG and duration extensions.

Players belonging to another group cannot trigger or extend an independently owned Venomous Stasis.

The enemy's effective crowd-control state may nevertheless reflect multiple independently active crowd-control sources.

---

## 7. Stored Offensive Values

Venomous Stasis retains the applicable stored Ice and Poison offensive values of both consumed completed sets.

### Original Offensive Calculations

Stored offensive values retain their original applicable calculations, including:

- Original offensive attributes.
    
- Original applicable DMG-increasing modifiers.
    
- Original critical results.
    
- Original Critical DMG calculations.
    
- Original individual contributor attribution.
    

Changes to the original contributors' current offensive attributes do not retroactively alter the stored values.

Previously stored values remain unchanged by:

- Equipment changes.
    
- Attribute changes.
    
- Temporary offensive buffs being acquired or expiring.
    
- Subsequent Critical Chance changes.
    
- Subsequent Critical DMG changes.
    
- Changes to group composition.
    

### Stored-Value Retention

- Repeated additional Poison DMG applications do not consume stored Ice values.
    
- Repeated additional Poison DMG applications do not consume stored Poison values.
    
- Duration extensions do not consume stored offensive values.
    
- Diminishing duration extensions do not reduce stored offensive values.
    
- Newly accumulated ordinary Ice or Poison stacks do not modify an existing Venomous Stasis's stored offensive values.
    

Stored offensive values remain constant until the combination expires, is cleansed or is successfully replaced.

---

## 8. Additional Poison DMG

### Damage Classification

All additional DMG generated by Venomous Stasis is classified as:

- **Damage Category:** Magical.
    
- **Damage Type:** Poison.
    

The original Damage Categories of the consumed Ice and Poison contributions do not alter this final classification.

### Offensive Scaling

The additional Poison DMG scales with:

- Consumed stored Ice DMG.
    
- Consumed stored Poison DMG.
    

Both elemental sets contribute to the combination's offensive strength.

The exact scaling coefficients remain subject to numerical balancing.

Illustrative structure:

`Additional Base DMG = Ice Contribution + Poison Contribution`

Where:

`Ice Contribution = Stored Ice DMG × Ice Scaling Coefficient`

`Poison Contribution = Stored Poison DMG × Poison Scaling Coefficient`

These expressions establish the intended scaling structure rather than finalized numerical formulas.

### Percentage-Based HP DMG

Venomous Stasis does not introduce an additional current HP-based or maximum HP-based damage component.

Its additional offensive effect scales exclusively with the applicable stored Ice and Poison offensive values.

This distinguishes its offensive identity from:

- Ordinary Poisonous Strikes, which references current HP.
- Percentage-based Poison combination effects, which reference maximum HP.

The current HP versus maximum HP distinction does not modify Venomous Stasis's retained flat offensive scaling.

### Immediate Damage

- Additional Poison DMG resolves immediately following each eligible successful hit.
    
- Damage is not accumulated for a delayed explosion.
    
- Repeated hits do not increase the combination's stored offensive strength.
    
- Diminishing duration extensions do not reduce the additional offensive base DMG.
    

---

## 9. Eligible Attacks

### Direct Attacks

Eligible attacks include:

- Successful direct normal attacks.
    
- Successful direct ability hits.
    
- Eligible individual hits belonging to multi-hit attacks.
    
- Eligible direct hits belonging to multi-target attacks.
    

The attacking player must belong to the owning group and satisfy applicable universal participation restrictions.

### Successful Hits

A successful eligible hit can trigger Venomous Stasis even when it deals zero HP DMG because of:

- Stability Barrier absorption.
    
- Complete DMG Resistance.
    
- Other applicable damage mitigation that does not prevent the hit itself from succeeding.
    

Actual HP DMG from the triggering attack is not required.

Missed, dodged or otherwise unsuccessful hits do not satisfy the successful-hit requirement.

### Ineligible Damage Sources

The following do not independently trigger additional Poison DMG or duration extensions:

- Ordinary Burn ticks.
    
- Ordinary Laceration ticks.
    
- Other indirect status-generated DMG.
    
- Other combination-generated additional DMG.
    
- Venomous Stasis's own additional Poison DMG.
    

Additional Poison DMG cannot recursively trigger another additional Poison DMG instance from Venomous Stasis.

The exact universal classification of additional indirect damage sources remains subject to [[Attack Principles]] and [[Status Damage]].

---

## 10. Activating and Replacing Hits

### Immediate Eligibility

For now, an eligible direct hit that successfully activates Venomous Stasis can immediately benefit from the newly established combination.

The activating hit may:

- Trigger additional Poison DMG.
    
- Grant the full initial duration extension.
    
- Extend the newly established associated crowd control, if applicable.
    

The activating hit does not require another attack before providing these initial additional effects.

### Initial Duration Extension

The activating hit grants the normal, undiminished initial duration extension.

After that initial extension, subsequent eligible extensions enter the diminishing returns progression.

The exact initial extension and subsequent reduction formula remain subject to numerical balancing.

### Replacement Hit

If an eligible hit successfully replaces an existing Venomous Stasis:

- Use the newly established instance.
    
- Apply its newly calculated additional Poison DMG.
    
- Use its reset duration extension progression.
    
- Grant its initial undiminished duration extension, where applicable.
    
- Do not additionally trigger the previous instance's offensive effects.
    

A successful replacement hit cannot benefit from both the previous and replacement instances.

### Subsequent Hits of Multi-Hit Attacks

Subsequent successful hits belonging to the same multi-hit attack qualify as separate follow-up hits.

For now, each eligible individual hit:

- Generates an additional Poison DMG instance.
    
- Extends the combination where applicable.
    
- Advances the shared diminishing returns progression.
    

Attack-specific exceptions may be introduced during balancing.

---

## 11. Independent Damage Instances

Each additional Poison DMG application resolves as an independent damage instance.

It is not incorporated into the triggering attack's original damage instance.

### Resolution Independence

The triggering attack and additional Poison DMG retain their own:

- Damage calculations.
    
- Damage Categories.
    
- Damage Types.
    
- Applicable critical results.
    
- Target-side mitigation calculations.
    
- Contributor attribution.
    
- Death-related resolution.
    

The triggering attack resolves before the corresponding additional Poison DMG.

### Dynamic Target-Side Mitigation

For now, the stored offensive base remains constant throughout Venomous Stasis.

The actual additional DMG received by the enemy is dynamically calculated for every generated damage instance.

Apply the enemy's current applicable:

- Magical DEF.
    
- Magical DMG vulnerability.
    
- Poison DMG Resistance.
    
- Other established defensive modifiers.
    
- Stability Barrier protection.
    

See [[Damage Calculation]], [[Status Damage]] and [[Status Resistance]].

Changes to the enemy's defensive attributes may change actual resolved damage without modifying the combination's stored offensive values.

---

## 12. Critical Strike Mechanics

### Stored Critical Results

Consumed Ice and Poison offensive values retain their original applicable critical calculations.

Previously stored critical results are not removed when the elemental sets become part of Venomous Stasis.

### Independent Critical Rolls

Every generated additional Poison DMG instance performs its own independent Critical Chance roll.

Use the current applicable critical attributes of the player triggering that damage instance.

These include:

- Current Critical Chance.
    
- Current Critical DMG.
    
- Applicable temporary modifiers affecting critical attributes.
    
- Applicable target-side Final Critical Chance vulnerability.
    

Different triggering players may produce different critical results and Critical DMG multipliers while using the same retained combination offensive values.

### Double Critical Scaling

For now, additional critical scaling is intentionally permitted.

An originally critical stored elemental value may benefit from another critical multiplier when Venomous Stasis generates additional Poison DMG.

The original critical calculation belongs to the original status application.

The new critical calculation belongs to the additional damage instance.

Illustrative structure:

`Stored Offensive Value = Original Offensive Value × Original Critical Multiplier`

`Critical Additional DMG = Additional Base DMG × Current Applicable Critical Multiplier`

The potential strength of double critical scaling must be investigated during numerical balancing.

### Freeze-Derived Critical Vulnerability

Applicable Final Critical Chance vulnerability originating from Venomous Stasis's associated Freeze benefits the additional Poison DMG's critical roll.

The vulnerability follows the established rules in [[Ice]] and [[Critical Hits]].

If the associated Freeze expires, is removed or otherwise becomes ineffective, its corresponding critical vulnerability no longer benefits subsequent additional damage instances.

Other independently active applicable critical vulnerability sources remain governed by their own rules.

### General Offensive Buffs

Temporary general DMG-increasing buffs active on the triggering player affect that player's direct attack normally.

They are not independently reapplied to Venomous Stasis's retained offensive base DMG.

Current Critical Chance and Critical DMG remain applicable to the new independent critical roll.

This prevents unintentionally recalculating retained elemental offensive values using unrelated current offensive modifiers.

---

## 13. Initial Combination Duration

Venomous Stasis has a provisional initial duration of five seconds.

Its offensive combination duration is independently managed from its associated Freeze or Enhanced Slow duration.

### Independence

The combination can remain active when:

- Its associated Freeze has expired.
    
- Its associated Enhanced Slow has expired.
    
- Its associated crowd control was prevented.
    
- Its associated crowd control was independently cleansed.
    
- The enemy is immune to Freeze.
    
- The enemy is immune to Slow.
    
- The enemy possesses complete Ice DMG Resistance.
    

The absence of applicable crowd control does not inherently remove Venomous Stasis's additional offensive effects.

---

## 14. Diminishing Duration Extensions

### Additive Extensions

Every successful eligible hit extends the remaining combination duration by its currently applicable extension value.

Extensions add time to the remaining duration rather than refreshing the duration to a predetermined value.

Illustrative structure:

`Resulting Remaining Duration = Current Remaining Duration + Applicable Extension`

Example:

- Current remaining duration: 3 seconds.
    
- Applicable extension: 0.4 seconds.
    
- Resulting remaining duration: 3.4 seconds.
    

These values are illustrative only.

### Initial Extension

The activating hit grants the full initial duration extension.

Subsequent eligible extensions follow the diminishing returns progression.

### Diminishing Returns

The applicable amount of additional time decreases through successive duration extensions.

Eventually, the applicable extension value reaches zero.

Once the extension value reaches zero:

- Subsequent eligible hits continue generating additional Poison DMG.
    
- Subsequent hits no longer extend the combination duration.
    
- Subsequent hits no longer extend its associated crowd control through this progression.
    
- The retained offensive values remain unchanged.
    
- The combination continues toward natural expiration.
    

### Shared Progression

The diminishing duration extension progression is shared by all eligible attackers belonging to the owning group.

The progression is not separately tracked for each player.

The total frequency of eligible successful hits determines how quickly the owning group's extension progression advances.

### Progression Reset

The diminishing returns progression resets when a new Venomous Stasis successfully activates or replaces an existing instance.

It does not reset through:

- Ordinary Ice applications.
    
- Ordinary Poison applications.
    
- Ordinary Freeze applications.
    
- Ordinary Poisonous Strikes.
    
- Changes to group membership.
    
- Changes to crowd-control immunity.
    
- Changes to resistance.
    
- Forced thawing.
    
- Rejected weaker combination activations.
    

### Multi-Hit Progression

For now, every eligible successful individual hit advances the shared progression independently.

Individual attack-specific exceptions may be introduced if required during gameplay balancing.

---

## 15. Resistance and Duration Extensions

### Combination Duration

The initial offensive combination duration and its applicable duration extensions are not reduced by Ice or Poison DMG Resistance.

Complete Poison DMG Resistance does not prevent eligible hits from extending Venomous Stasis.

Complete Ice DMG Resistance does not prevent eligible hits from extending its offensive duration.

This separates the combination's duration from the effectiveness of its individual elemental effects.

### Crowd-Control Duration

The associated Freeze or Enhanced Slow remains subject to applicable Ice resistance and ordinary crowd-control rules.

The same base diminishing extension value is used for:

- The offensive combination duration.
    
- The associated crowd-control duration.
    

The crowd-control extension is subsequently adjusted according to applicable Ice resistance.

Consequently, the effective duration extensions may differ.

Illustrative structure:

`Combination Extension = Base Applicable Extension`

`Crowd-Control Extension = Base Applicable Extension adjusted by applicable Ice resistance`

The exact resistance calculations follow [[Ice]] and [[Status Resistance]].

---

## 16. Initial Crowd-Control Application

Upon successful activation, Venomous Stasis attempts to establish its own combination-specific Freeze.

### Initial Freeze Duration

The initial Freeze duration follows the established ordinary Freeze duration rules in [[Ice]].

It does not automatically use Venomous Stasis's provisional five-second offensive duration.

Both durations are independently managed.

### Freeze-Immune Enemies

For now, enemies immune to Freeze receive ordinary Enhanced Slow instead, where applicable.

Enhanced Slow follows the established Ice rules.

Venomous Stasis does not introduce an additional unique Slow calculation.

### Complete Crowd-Control Immunity

Enemies immune to both applicable Freeze and Slow remain affected by the offensive combination, provided activation is otherwise eligible.

They can still receive:

- Additional Magical Poison DMG.
    
- Offensive combination duration extensions.
    
- Applicable independent critical strikes.
    

Crowd-control immunity does not inherently disable the combination's offensive mechanics.

---

## 17. Crowd-Control Extensions

Successful eligible hits extend Venomous Stasis's associated Freeze or Enhanced Slow while that effect remains active.

### Extension Requirements

An associated crowd-control effect must still exist to receive further duration extensions.

Duration extensions do not constitute new crowd-control applications.

### Expired Crowd Control

If associated Freeze or Enhanced Slow expires before Venomous Stasis itself:

- Do not restore it through subsequent hits.
    
- Do not attempt a new Freeze.
    
- Do not apply a new Enhanced Slow.
    
- Continue generating eligible additional Poison DMG.
    
- Continue extending the offensive combination duration while extensions remain available.
    

### Prevented Crowd Control

If the initial associated crowd-control application is prevented:

- Subsequent hits do not retry that application.
    
- Subsequent hits cannot establish the previously prevented Freeze.
    
- Subsequent hits cannot establish the previously prevented Enhanced Slow.
    
- Destroying the responsible Stability Barrier does not restore the prevented effect.
    
- Offensive duration extensions remain functional.
    

A successful new activation or combination replacement can perform a new crowd-control attempt.

### Independently Removed Crowd Control

If the associated crowd control is removed without removing Venomous Stasis itself, subsequent extensions cannot restore that removed effect.

The offensive combination remains functional for its remaining duration.

### Maximum Associated Lifetime

Venomous Stasis's associated crowd control cannot outlive its originating combination instance.

When Venomous Stasis expires, its associated crowd control is removed even if that crowd-control effect would otherwise have a longer remaining duration.

---

## 18. Stability Barrier — Crowd-Control Protection

### Initial Protection Check

The initial associated Freeze or Enhanced Slow attempt follows the applicable Stability Barrier protection rules.

See [[Ice]] and [[Stability Barrier System]].

### Protection Cost Scaling

Use the consumed Ice set's applicable stored offensive values when determining the initial crowd-control protection cost.

Consumed Poison offensive values do not contribute to this Ice-based protection calculation.

Previously stored applicable Ice critical calculations remain part of the retained Ice contribution.

The exact protection formula follows the established Ice and Stability Barrier systems.

### Duration Extensions

Extending an existing associated Freeze or Enhanced Slow does not perform an additional Stability Barrier protection check.

An extension prolongs an existing effect rather than establishing a new crowd-control application.

### Newly Acquired Stability Barrier

If an enemy acquires a Stability Barrier while already affected by Venomous Stasis's associated crowd control, apply ordinary Ice and Stability Barrier interaction rules.

Venomous Stasis does not introduce an additional exception for newly acquired Barriers.

### Successful Replacement

A successful replacement removes the previous combination instance's associated crowd control and performs a new crowd-control attempt.

This new attempt follows applicable:

- Resistance calculations.
    
- Crowd-control immunity rules.
    
- Stability Barrier protection checks.
    

Replacement is a new application rather than a duration extension.

---

## 19. Dynamic Crowd-Control Resistance

### Current Resistance

Subsequent associated crowd-control duration extensions use the enemy's current applicable Ice DMG Resistance.

Resistance is not permanently captured at the moment Venomous Stasis activates.

### Complete Ice DMG Resistance

If the enemy reaches 100% Ice DMG Resistance while affected by Venomous Stasis:

- Remove its associated crowd control.
    
- Remove applicable critical vulnerability dependent on that crowd control.
    
- Preserve the offensive combination.
    
- Preserve the retained Ice and Poison offensive values.
    
- Preserve the remaining offensive duration.
    
- Preserve the existing diminishing returns progression.
    
- Continue resolving additional Poison DMG normally.
    

Subsequent eligible hits do not restore the removed crowd control, even if Ice DMG Resistance subsequently decreases.

### Acquired Freeze Immunity

If an enemy becomes immune to Freeze while affected by Venomous Stasis's associated Freeze:

- Convert the remaining Freeze into Enhanced Slow according to ordinary Ice rules.
    
- Preserve the remaining applicable crowd-control relationship with Venomous Stasis.
    
- Preserve the existing diminishing returns progression.
    
- Do not treat the conversion as a new combination activation.
    

If the resulting Enhanced Slow remains active, subsequent eligible hits may extend it.

---

## 20. Forced Thawing

Venomous Stasis's associated Freeze may be prematurely interrupted by applicable mechanics such as [[Disruption]].

### Resulting Slow

If ordinary Ice rules convert interrupted Freeze into a resulting Slow:

- The resulting Slow remains eligible for Venomous Stasis's associated crowd-control extensions while it remains active.
    
- Do not restore the interrupted Freeze through extensions.
    
- Do not reset the shared diminishing returns progression.
    
- Preserve the retained offensive values.
    
- Preserve the offensive combination duration.
    

The resulting Slow follows the established forced-thawing rules, including its applicable magnitude and distribution.

Venomous Stasis does not independently increase the resulting Slow magnitude merely by extending its duration.

Once the resulting Slow expires or is removed, subsequent extensions cannot restore it.

---

## 21. Overlapping Crowd-Control Effects

### Independent Group Durations

Each group's Venomous Stasis maintains its own associated crowd-control duration.

Multiple associated Freeze or Slow effects do not merge their remaining durations.

### Overlapping Freeze

If multiple effective Freeze effects overlap:

- Each effect retains its independent duration.
    
- The enemy remains frozen while at least one effective Freeze persists.
    
- Removing one Freeze does not inherently remove another group's independently active Freeze.
    
- Each owning group can extend only its own associated crowd-control effect.
    

### Overlapping Slow

Associated Slow and Enhanced Slow follow the established universal Slow aggregation rules.

Venomous Stasis does not introduce unrestricted additive Slow aggregation.

See [[Ice]] and [[Status Resistance]].

### Critical Vulnerability

Overlapping Freeze-derived Final Critical Chance vulnerabilities follow strongest-value selection.

Do not add independent Freeze-derived vulnerabilities together merely because multiple groups maintain active Freeze effects.

### Ordinary Freeze Coexistence

Independently applied ordinary Freeze can coexist with Venomous Stasis's associated Freeze.

Ordinary Freeze:

- Does not reset Venomous Stasis's diminishing returns progression.
    
- Does not extend that progression.
    
- Does not alter the combination's retained offensive values.
    
- Does not automatically become associated with Venomous Stasis.
    

### Independent Removal

Expiration, cleansing or replacement of one group's Venomous Stasis does not inherently remove another group's independent associated crowd control.

---

## 22. Boss and Crowd-Control-Immune Enemy Interactions

Bosses follow their established individual resistance and immunity rules.

Venomous Stasis does not establish universal boss Freeze immunity.

### Freeze-Eligible Bosses

Bosses susceptible to Freeze may receive the associated Freeze according to ordinary applicable rules.

### Freeze-Immune Bosses

Bosses immune to Freeze may receive Enhanced Slow if eligible.

### Fully Crowd-Control-Immune Bosses

Bosses immune to both Freeze and Slow remain eligible for the combination's offensive mechanics.

Eligible attacks continue to:

- Generate additional Poison DMG.
    
- Perform independent critical rolls.
    
- Extend the offensive combination duration.
    
- Advance its diminishing returns progression.
    

### Balancing

Potential boss-specific numerical adjustments remain subject to testing.

No new boss-specific Venomous Stasis limitation is established for now.

---

## 23. Independent Status Accumulation

Ordinary Ice and Poison stacks can accumulate independently while Venomous Stasis remains active.

### Newly Accumulated Statuses

New ordinary applications:

- Follow their established ordinary application rules.
    
- Follow their established stacking rules.
    
- Follow their established replacement rules.
    
- Follow their established duration rules.
    
- Retain their own offensive values.
    
- Retain their own contributor attribution.
    

They do not modify Venomous Stasis's retained elemental values.

### New Combination Eligibility

Players may continue accumulating toward subsequent eligible combinations while Venomous Stasis remains active.

There is no combination-specific restriction preventing ordinary Ice or Poison accumulation.

Other independently established universal restrictions, including personal World Stabilization, remain applicable where relevant.

---

## 24. Combination Strength Comparison

Each ownership context can maintain one active Venomous Stasis instance against a particular enemy.

A new candidate belonging to the same ownership context must satisfy the combination's replacement strength requirement.

### Offensive Comparison

Compare the incoming combination's calculated additional offensive base DMG against the existing instance's retained additional offensive base DMG.

The comparison occurs before:

- Receiving-enemy DEF.
    
- Receiving-enemy DMG vulnerability.
    
- Receiving-enemy DMG Resistance.
    
- Stability Barrier mitigation.
    
- Independent additional damage critical rolls.
    

Previously stored critical calculations remain part of the contributing offensive values.

Do not compare actual damage previously dealt by individual additional damage instances.

### Comparison Outcomes

|Incoming offensive strength|Result|
|---|---|
|Weaker than existing instance|Reject activation|
|Equal to existing instance|Replace existing instance|
|Stronger than existing instance|Replace existing instance|

The exact offensive scaling coefficients used by the comparison remain subject to numerical balancing.

The comparison framework remains independent of those coefficients.

---

## 25. Rejected Weaker Activations

A weaker incoming Venomous Stasis is considered a rejected combination activation.

It is not a successful weaker reapplication.

### Existing Instance

A rejected weaker activation does not:

- Replace retained offensive values.
    
- Replace original contributor records.
    
- Refresh the remaining duration.
    
- Reset the diminishing returns progression.
    
- Apply a new crowd-control effect.
    
- Extend existing crowd control.
    
- Remove the existing instance.
    

### Constituent Preservation

Do not consume the candidate's completed Ice or Poison sets merely because the candidate was rejected.

The constituent sets remain available according to their ordinary eligibility rules.

### Alternative Combination Evaluation

If Venomous Stasis fails its replacement requirement:

1. Reject the candidate without consuming its constituents.
    
2. Preserve the existing Venomous Stasis unchanged.
    
3. Evaluate the next eligible combination according to the established priority rules.
    
4. Successfully activate an alternative combination if its requirements are fulfilled.
    
5. If no eligible combination activates, resolve the applicable ordinary constituent payoff.
    

This allows automatic combat interactions to select alternative outcomes without requiring manual combination selection.

### Illustrative Example

An enemy possesses:

- Existing same-group Venomous Stasis with offensive strength of 1,000.
    
- Incoming Venomous Stasis candidate with offensive strength of 800.
    
- An eligible completed Lightning set.
    

Assuming Venomous Stasis initially has priority:

- Reject the weaker Venomous Stasis candidate.
    
- Preserve its eligible Ice and Poison constituents.
    
- Evaluate the next eligible combination.
    
- Shattering Voltage may activate if its requirements are fulfilled.
    
- The original Venomous Stasis remains active and unchanged.
    

The actual alternative selection depends on the established universal combination priority rules and current eligible constituent sets.

---

## 26. Successful Combination Replacement

An equal or stronger incoming Venomous Stasis from the same ownership context successfully replaces the existing instance.

### Previous Instance Removal

Remove the previous instance's:

- Retained Ice offensive values.
    
- Retained Poison offensive values.
    
- Active combination duration.
    
- Diminishing duration extension progression.
    
- Associated Freeze or Enhanced Slow.
    
- Future offensive contribution records belonging to that removed instance.
    

Previously resolved damage attribution and historical participation records remain governed by [[Participation and Loot]].

### New Instance

The replacement instance establishes:

- Newly consumed Ice offensive values.
    
- Newly consumed Poison offensive values.
    
- Newly captured contributor records.
    
- Newly calculated offensive strength.
    
- Initial five-second duration, provisionally.
    
- Fully reset diminishing duration extension progression.
    
- A new associated crowd-control attempt.
    

### Duration Reset

Successful replacement resets the combination duration to its initial value.

A longer remaining duration belonging to the previous instance is not preserved.

The diminishing returns progression resets completely.

### Independent Status Preservation

Successful replacement does not remove independently accumulated Ice or Poison sets except for the completed sets directly consumed by the new activation.

### No Combination Cooldown

Venomous Stasis has no combination-specific replacement cooldown.

A new eligible equal or stronger combination can replace the existing instance whenever its activation requirements are satisfied.

---

## 27. Resistance and Damage Separation

### Poison DMG Resistance

Poison DMG Resistance affects Venomous Stasis's additional Magical Poison DMG according to ordinary damage rules.

Complete Poison DMG Resistance may negate its additional damage.

It does not inherently prevent:

- Eligible hit recognition.
    
- Offensive duration extensions.
    
- Diminishing returns progression.
    
- Applicable associated crowd-control extensions.
    

### Ice DMG Resistance

Ice DMG Resistance affects the associated Freeze or Enhanced Slow according to ordinary Ice rules.

It does not directly reduce Venomous Stasis's additional Poison DMG merely because retained Ice offensive values contributed to its strength.

The final additional Damage Type is Poison.

### Defensive Separation

The retained contributing Ice and Poison offensive values remain constant.

Apply current receiving-enemy defensive properties to the corresponding resulting effect.

Do not retroactively modify retained offensive values because of changes to the receiving enemy's resistance.

---

## 28. Stability Barrier — Additional Damage

Venomous Stasis's additional DMG interacts with Stability Barriers as ordinary Magical Poison DMG.

See [[Stability Barrier System]] and [[Damage Calculation]].

The combination does not independently provide:

- Additional Barrier penetration.
    
- Special Barrier destruction properties.
    
- Additional maximum Barrier capacity damage.
    
- Special Barrier bypass mechanics.
    

### Separate Resolution

The triggering attack resolves its own applicable Stability Barrier interaction first.

Venomous Stasis's additional Poison DMG subsequently resolves against the enemy's current Barrier state.

The triggering attack and additional Poison DMG are separate damage instances.

### Complete Absorption

If the additional Poison DMG is entirely absorbed by a Stability Barrier:

- Its ordinary Barrier interaction remains valid.
    
- Its eligible triggering hit can still extend the combination.
    
- Associated crowd-control extensions remain subject to their own requirements.
    
- Retained offensive values remain unchanged.
    

---

## 29. Interaction with Ordinary Poisonous Strikes

Venomous Stasis removes the ordinary Poisonous Strikes effect belonging to its consumed completed Poison set.

However, independently accumulated new Poison stacks may subsequently establish a new completed Poison set and new ordinary Poisonous Strikes.

### Coexistence

Newly established ordinary Poisonous Strikes can coexist with Venomous Stasis.

Both retain their independent:

- Offensive values.
    
- Damage calculations.
    
- Eligible attack requirements.
    
- Ownership.
    
- Contributor attribution.
    
- Duration.
    

### Simultaneous Eligibility

An eligible attack can trigger both ordinary Poisonous Strikes and Venomous Stasis's additional Poison DMG if both effects independently satisfy their requirements.

### Resolution Priority

For now, ordinary Poisonous Strikes resolve before Venomous Stasis's additional Poison DMG.

The fundamental Poison effect resolves before the combination-generated additional damage.

If ordinary Poisonous Strikes kills the enemy:

- Skip Venomous Stasis's additional Poison DMG.
    
- Skip subsequent duration extension processing for the defeated enemy.
    

The general priority between simultaneous additional damage effects remains subject to the final Core Mechanics audit.

### Activation Consumption

Ordinary Poisonous Strikes that were consumed by a successful Venomous Stasis activation do not remain independently available solely because they existed before that activation.

Simultaneous additional damage requires independently eligible effects.

---

## 30. Multi-Hit Attacks

For now, each successful eligible individual hit of a multi-hit attack independently triggers Venomous Stasis.

Each applicable hit can:

- Generate additional Poison DMG.
    
- Perform an independent critical roll.
    
- Extend the combination duration.
    
- Advance the diminishing returns progression.
    
- Extend applicable associated crowd control.
    

### Activation During Multi-Hit Attacks

If an individual hit successfully activates Venomous Stasis:

- That activating hit can receive the combination's immediate additional effect for now.
    
- It grants the initial undiminished duration extension.
    
- Subsequent eligible individual hits can trigger additional effects.
    
- Subsequent extensions follow the diminishing returns progression.
    

### Replacement During Multi-Hit Attacks

If an individual hit successfully replaces Venomous Stasis:

- Use the newly established instance for that hit.
    
- Do not additionally trigger the removed instance.
    
- Subsequent eligible hits use whichever instance remains active when they resolve.
    

### Future Attack-Specific Exceptions

Attack-specific restrictions may be introduced if certain attacks interact disproportionately strongly with Venomous Stasis.

No such exceptions are established for now.

---

## 31. Multi-Target Attacks

An eligible direct multi-target attack may trigger Venomous Stasis against multiple affected enemies.

Each enemy independently resolves:

- Its successful-hit eligibility.
    
- Its owning group's combination eligibility.
    
- Its additional Poison DMG.
    
- Its independent critical roll.
    
- Its target-side mitigation.
    
- Its remaining combination duration.
    
- Its diminishing duration extension progression.
    
- Its associated crowd-control extension.
    

The attack does not share one universal Venomous Stasis damage instance across all affected enemies.

An extension applied to one enemy does not extend Venomous Stasis against another enemy.

No combination-specific maximum number of additional damage targets is established for initial testing.

---

## 32. Recursive Damage and Combination Restrictions

Venomous Stasis's additional Poison DMG cannot apply ordinary Poison stacks.

This remains true regardless of the triggering player's ordinary Poison Status Chance.

The additional damage cannot independently:

- Apply ordinary Poison stacks.
    
- Trigger ordinary Poisonous Strikes.
    
- Trigger another Venomous Stasis additional damage instance.
    
- Generate further Venomous Stasis duration extensions.
    
- Directly activate another status combination.
    

This prevents the additional damage from creating a self-sustaining recursive damage or duration loop.

The original direct attack remains eligible to apply its ordinary statuses according to its established rules.

---

## 33. Multiplayer Trigger Eligibility

### Owning Group Membership

Only eligible members of the owning group can trigger Venomous Stasis's additional effects.

Original participation in the constituent status accumulation is not required.

### Non-Contributing Group Members

Group members who contributed neither Ice nor Poison may still:

- Trigger additional Poison DMG.
    
- Provide their current applicable critical attributes.
    
- Extend the combination duration.
    
- Extend its associated crowd control.
    
- Advance the shared diminishing returns progression.
    
- Receive their triggering-player share of additional damage attribution.
    

### Newly Joined Group Members

A player joining the owning group after Venomous Stasis has activated may immediately become eligible to trigger its effects.

Applicable personal World Stabilization restrictions and universal participation requirements remain in effect.

Joining the group does not reset:

- The combination duration.
    
- Retained offensive values.
    
- Existing contributor attribution.
    
- Diminishing returns progression.
    
- Associated crowd-control duration.
    

### Leaving the Group

A player leaving the owning group loses the ordinary membership-based eligibility to trigger that group's future additional effects, subject to universal ownership transition rules.

Their previously stored offensive contributions remain preserved.

See [[Status Ownership]], [[Party]] and [[World Stabilization]].

---

## 34. Additional Damage Attribution

Venomous Stasis uses a shared attribution model that recognizes both the original elemental preparation and the player actively triggering additional damage.

### Provisional Distribution

|Attribution recipient|Share of actual additional DMG|
|---|---|
|Original Ice and Poison contributors|50%|
|Player triggering the additional DMG|50%|
|Total|100%|

The exact percentage distribution remains provisional for balancing.

### Original Contributor Share

Distribute the original contributors' collective 50% proportionally according to their applicable stored offensive contributions.

Do not automatically assign a fixed 25% to Ice contributors and 25% to Poison contributors.

The original contributor share reflects the relative offensive contributions used to establish the combination's additional base DMG.

If the Ice and Poison scaling coefficients differ, the applicable scaled offensive contributions determine their relative participation in this share.

### Triggering Player Share

The triggering player receives 50% of the actual resolved additional Poison DMG.

This recognizes their role in:

- Generating the damage opportunity.
    
- Providing the eligible direct attack.
    
- Providing current applicable critical attributes.
    
- Maintaining offensive activity against the affected enemy.
    

### Combined Attribution

If the triggering player is also an original contributor, they receive both applicable shares.

The original contributor share and triggering-player share are not mutually exclusive.

### Actual Damage

Attribution is based on actual resolved additional DMG according to established damage attribution rules.

Do not duplicate damage credit.

The total attributed additional damage must not exceed the corresponding actual damage being attributed.

Ordinary direct attack DMG remains independently attributed according to its own rules.

---

## 35. Attribution Example

Assume three players participate:

- Player A contributed 60% of the retained combination offensive strength.
    
- Player B contributed 40% of the retained combination offensive strength.
    
- Player C contributed no original Ice or Poison values.
    

Player C triggers an additional Poison DMG instance that resolves for 1,000 attributable DMG.

### Original Contributor Share

`1,000 × 0.50 = 500`

Distribute the 500 original contributor share:

`Player A = 500 × 0.60 = 300`

`Player B = 500 × 0.40 = 200`

### Triggering Player Share

`Player C = 1,000 × 0.50 = 500`

### Result

|Player|Attributed DMG|Percentage|
|---|---|---|
|Player A|300|30%|
|Player B|200|20%|
|Player C|500|50%|
|Total|1,000|100%|

### Original Contributor Triggering the Effect

If Player A triggers the same additional damage instance:

|Player|Attributed DMG|
|---|---|
|Player A — Original contributor share|300|
|Player A — Triggering player share|500|
|Player B — Original contributor share|200|
|Total|1,000|

Player A receives 800 attributed additional DMG.

Player B receives 200 attributed additional DMG.

These examples illustrate the established attribution structure using provisional percentages.

---

## 36. Contributor Departure and Death

Original stored offensive contributions remain preserved if a contributing player:

- Dies.
    
- Leaves the owning party.
    
- Is no longer actively attacking the affected enemy.
    

The original contributor's recorded offensive value is not transferred to another player.

Their corresponding attribution remains associated with their original contribution under the currently established rules.

### Future Testing Requirement

Post-death contribution behavior must be specifically revisited during advanced gameplay testing.

Review the interaction between persistent offensive contributions and:

- Actual damage attribution after contributor death.
    
- Participation credit after contributor death.
    
- Loot eligibility.
    
- Reward distribution.
    
- Encounter participation requirements.
    
- Persistent contribution without continued active participation.
    
- Potential exploitation of retained offensive effects after death.
    

Do not introduce a new post-death attribution restriction for now.

Current attribution preservation does not independently guarantee reward or loot eligibility outside the established requirements of [[Participation and Loot]].

---

## 37. Party Disbanding

If the owning party disbands while Venomous Stasis remains active:

- Preserve its retained offensive values.
    
- Preserve its remaining duration.
    
- Preserve its original contributor records.
    
- Preserve its current diminishing returns progression.
    
- Do not automatically transfer ownership.
    
- Do not reset the combination.
    
- Do not establish a new instance.
    

The combination continues toward natural expiration.

Eligibility to trigger further additional damage and duration extensions follows the established universal ownership transition rules.

Exact exceptional ownership transition handling remains governed by [[Status Ownership]] and [[Party]].

---

## 38. Death and Damage Resolution

### Triggering Attack Death

The triggering attack resolves before Venomous Stasis's additional Poison DMG.

If that triggering attack kills the enemy:

- Do not generate the additional Poison DMG.
    
- Do not perform its independent critical roll.
    
- Do not extend Venomous Stasis.
    
- Do not extend its associated crowd control.
    

### Earlier Additional Damage Effects

If an independently resolving effect with earlier priority, such as ordinary Poisonous Strikes, kills the enemy:

- Skip Venomous Stasis's additional damage.
    
- Skip subsequent duration extension processing for that defeated enemy.
    

### Venomous Stasis Lethal Damage

If Venomous Stasis's additional Poison DMG kills the enemy:

- Resolve ordinary enemy death.
    
- Resolve applicable ordinary death-related effects.
    
- Preserve the additional damage's established 50/50 attribution.
    
- Resolve applicable participation calculations through [[Participation and Loot]].
    
- Do not continue extending the defeated enemy's active combination.
    

No combination-specific death spreading effect is introduced by Venomous Stasis.

Existing independently eligible death-related mechanics continue following their own established rules.

---

## 39. Cleansing

### Complete Combination Cleansing

Cleansing Venomous Stasis removes the affected combination instance entirely.

Remove its:

- Additional Poison DMG effect.
    
- Retained Ice offensive values.
    
- Retained Poison offensive values.
    
- Remaining offensive duration.
    
- Diminishing duration extension progression.
    
- Associated Freeze or Enhanced Slow.
    
- Remaining future offensive attribution records belonging to that removed instance.
    

Previously resolved damage and historical participation records remain subject to ordinary historical attribution rules.

### Independent Status Preservation

Cleansing Venomous Stasis does not inherently remove independently accumulated ordinary Ice or Poison stacks.

Unrelated ordinary statuses, completed sets and combinations follow their own cleansing rules.

### No Constituent Restoration

Consumed Ice and Poison constituent stacks are not restored when Venomous Stasis is cleansed.

This combination does not use the currently established constituent restoration mechanics associated with physical combinations.

### Independent Crowd-Control Cleansing

If the associated Freeze or Enhanced Slow is independently cleansed without cleansing Venomous Stasis:

- Remove the affected associated crowd control.
    
- Preserve the combination's retained offensive values.
    
- Preserve the remaining combination duration.
    
- Preserve the diminishing returns progression.
    
- Continue resolving eligible additional Poison DMG.
    
- Continue offensive duration extensions where applicable.
    
- Do not restore the removed crowd control through subsequent hits.
    

### Cross-Group Cleansing

Removing one group's Venomous Stasis does not inherently remove another group's independently active instance.

Complete entity cleansing remains subject to its broader established rules in [[Status Cleansing]].

### Future Consistency Review

Potential inconsistencies between elemental and physical combination cleansing should be revisited during the final Core Mechanics audit.

Do not introduce constituent restoration for Venomous Stasis solely to eliminate a theoretical inconsistency without an established gameplay requirement.

---

## 40. Natural Expiration

Venomous Stasis naturally expires when its remaining offensive duration reaches zero.

Upon expiration:

- Remove the additional Poison DMG effect.
    
- Remove retained elemental offensive values.
    
- Remove the associated diminishing returns progression.
    
- Remove its associated Freeze or Enhanced Slow.
    
- End future damage generation from that instance.
    

Associated crowd control cannot outlive the originating combination.

Independently accumulated ordinary statuses remain unaffected.

Other independently active combinations remain unaffected.

Other groups' independent Venomous Stasis instances remain unaffected.

### Lingering Phase

Venomous Stasis has no lingering phase.

Its offensive and associated crowd-control effects end with the combination.

---

## 41. World Stabilization

For now, Venomous Stasis does not establish combination-specific World Stabilization upon:

- Activation.
    
- Successful replacement.
    
- Natural expiration.
    
- Cleansing.
    

Ordinary Ice and Poison accumulation may continue while Venomous Stasis remains active.

Its own activation requirements, replacement strength comparison and diminishing duration extension progression provide its initial natural limitations.

Applicable personal World Stabilization originating from other established mechanics remains governed by [[World Stabilization]].

No universal World Stabilization exception is introduced beyond the individual rules established for Venomous Stasis.

---

## 42. PvP Interaction

Venomous Stasis is intended to be available in both PvE and PvP.

Its fundamental mechanics remain applicable against eligible player entities.

Potential PvP-specific adjustments may be introduced following testing.

Particular considerations include:

- Prolonged Freeze.
    
- Enhanced Slow.
    
- High attack frequency.
    
- Repeated additional Poison DMG.
    
- Diminishing duration extension progression.
    
- Independent critical scaling.
    
- Multiple attackers benefiting from shared offensive preparation.
    

No finalized PvP-specific restriction is established.

---

## 43. Attack Frequency and Initial Testing

For initial testing, Venomous Stasis has no combination-specific:

- Internal additional damage cooldown.
    
- Maximum additional damage applications per second.
    
- Maximum duration extensions per second.
    
- Attack frequency cap.
    
- Maximum additional DMG per second.
    
- Per-hit additional damage cap.
    

Its natural offensive limitations include:

- Combination activation requirements.
    
- Retained elemental offensive strength.
    
- Initial duration.
    
- Diminishing duration extension progression.
    
- Eligible successful-hit frequency.
    
- Target-side defensive calculations.
    
- Group ownership restrictions.
    
- Replacement strength requirements.
    

Selective restrictions may be introduced if individual attacks, abilities or encounter compositions produce disproportionate outcomes.

High attack frequency is intended to remain an important strategic strength of Venomous Stasis.

---

## 44. Activation Resolution Order

When an eligible status application creates a potential Venomous Stasis activation:

1. Resolve the triggering status application according to ordinary application rules.
    
2. Determine eligible completed Ice and Poison constituent sets.
    
3. Evaluate applicable combination priority and activation requirements.
    
4. If a same-context Venomous Stasis already exists, calculate the incoming candidate's offensive base strength.
    
5. Compare the candidate against the existing instance before consuming its constituents.
    
6. If the candidate is weaker:
    
    - Reject its activation.
        
    - Preserve the existing instance unchanged.
        
    - Preserve the candidate's constituent sets.
        
    - Evaluate alternative eligible combinations.
        
    - Resolve applicable ordinary payoffs if no combination successfully activates.
        
7. If the candidate is eligible and no stronger existing instance prevents replacement:
    
    - Capture its contributing Ice offensive values.
        
    - Capture its contributing Poison offensive values.
        
    - Capture original contributor records.
        
8. Consume both contributing completed elemental sets.
    
9. Skip the triggering constituent's ordinary sixth-stack payoff.
    
10. Remove ordinary effects dependent on the consumed constituent sets.
    
11. If replacing an existing Venomous Stasis, remove that instance and its associated crowd control.
    
12. Establish the new combination with its retained offensive values.
    
13. Establish its initial five-second duration, provisionally.
    
14. Establish its reset diminishing duration extension progression.
    
15. Attempt the new associated Freeze or Enhanced Slow using applicable resistance, immunity and Stability Barrier protection.
    
16. Preserve unrelated ordinary status pools and independently active combinations.
    
17. Make the new combination available to eligible triggering hits according to its established immediate eligibility exception.
    

The exact integration of activation processing into the triggering attack's universal resolution sequence remains subject to [[Status Application]], [[Status Combinations]] and [[Attack Principles]].

---

## 45. Additional Damage and Duration Resolution Order

When a player performs a potentially eligible direct hit:

1. Resolve the triggering attack according to ordinary attack and damage rules.
    
2. Resolve applicable triggering status applications and combination activation or replacement.
    
3. Determine whether the enemy survives the triggering attack.
    
4. Determine whether the player belongs to the eligible owning group.
    
5. Determine whether the hit satisfies Venomous Stasis's successful-hit requirements.
    
6. Determine the currently active applicable Venomous Stasis instance.
    
7. Resolve applicable ordinary Poisonous Strikes first, where independently eligible.
    
8. If an earlier damage effect kills the enemy, skip Venomous Stasis's subsequent effects.
    
9. Retrieve the retained additional offensive base DMG of the applicable Venomous Stasis.
    
10. Retrieve the triggering player's current applicable critical attributes.
    
11. Retrieve applicable Final Critical Chance vulnerability.
    
12. Perform an independent additional damage critical roll.
    
13. Calculate the additional Magical Poison DMG.
    
14. Apply current target-side mitigation and Stability Barrier interaction.
    
15. Resolve the independent additional damage instance.
    
16. Attribute actual resolved additional DMG using the provisional 50/50 attribution model.
    
17. Resolve ordinary death-related effects if the additional damage defeats the enemy.
    
18. If the enemy remains alive, determine the currently applicable duration extension.
    
19. Extend the offensive combination duration.
    
20. If associated crowd control remains eligible and active, extend its duration using applicable current Ice resistance.
    
21. Advance the shared diminishing duration extension progression as applicable.
    
22. Preserve the retained elemental offensive values.
    

For an activating or successfully replacing eligible hit, use the initial undiminished duration extension.

Subsequent eligible hits follow the diminishing returns progression.

No intentional delay is introduced between the triggering attack and its additional damage effect.

The exact implementation of simultaneous damage, status application and progression processing remains subject to the universal combat resolution systems.

---

## 46. Lore and Visual Representation

Venomous Stasis represents the interaction between accumulated Ice and Poison within an affected entity.

Rather than immediately shattering the frozen layer, the combination preserves an opportunity for sustained offensive pressure.

Repeated successful attacks exploit the established elemental condition to generate further Poison DMG while prolonging the remaining combination.

### Status Icon

Venomous Stasis possesses its own distinct status icon.

Display its remaining offensive combination duration.

A separate diminishing returns progression indicator is not required for now.

Whether players need additional progression information should be evaluated during UI and gameplay testing.

### Additional Damage Feedback

Successful additional Poison DMG applications should produce recognizable feedback that distinguishes them from:

- Ordinary direct attack DMG.
    
- Ordinary Poisonous Strikes.
    
- Ordinary Poison damage effects.
    
- Other elemental combination effects.
    

### Crowd-Control Representation

The visual representation should reflect the actual effective crowd-control state.

Do not visually imply that an enemy remains frozen when:

- Its associated Freeze has expired.
    
- Freeze was prevented.
    
- Freeze was converted into Enhanced Slow.
    
- Freeze was independently removed.
    
- The enemy is immune to the relevant crowd control.
    

The offensive combination should remain visually identifiable even without its associated crowd-control effect.

### Deferred Visual Development

Exact visual effects, animations, audio and damage-number representation remain subject to [[Status Visuals]] and future implementation.

---

## 47. Placeholder Values and Balancing

|Parameter|Value / design|
|---|---|
|Required Ice stacks|6|
|Required Poison stacks|6|
|Consumed Ice set|Entire contributing completed set|
|Consumed Poison set|Entire contributing completed set|
|Independent Poison building set|Preserved|
|Additional Damage Category|Magical|
|Additional Damage Type|Poison|
|Stored Ice DMG coefficient|Undetermined|
|Stored Poison DMG coefficient|Undetermined|
|Additional maximum HP-based DMG|None|
|Initial combination duration|5 seconds, provisional|
|Initial duration extension|Undetermined|
|Duration extension behavior|Additive|
|Activating-hit extension|Full initial extension|
|Diminishing returns formula|Undetermined|
|Maximum achievable additional duration|Undetermined|
|Extension progression|Shared per owning instance|
|Additional damage base|Constant retained offensive value|
|Target-side mitigation|Dynamic, for now|
|Additional damage critical rolls|One independent roll per application|
|Critical attributes|Current triggering-player attributes|
|Double critical scaling|Permitted for now|
|Eligible normal attacks|Yes|
|Eligible direct abilities|Yes|
|Eligible individual multi-hit applications|Yes, for now|
|Eligible indirect status DMG|No|
|Successful zero-HP-DMG hits|Eligible|
|Activating-hit additional damage|Yes, for now|
|Replacement-hit additional damage|New instance only|
|Additional damage instance|Independent|
|Initial Freeze duration|Ordinary Freeze rules|
|Freeze-immune fallback|Ordinary Enhanced Slow, for now|
|Crowd-control extension resistance|Current applicable Ice resistance|
|Restore expired crowd control|No|
|Restore prevented crowd control|No|
|Restore independently removed crowd control|No|
|Initial crowd-control Barrier protection scaling|Consumed Ice offensive values|
|Additional Barrier checks for extensions|None|
|Additional damage Barrier interaction|Ordinary Magical Poison DMG|
|Ownership|Independent per eligible group|
|Original contributor attribution|50%, provisional|
|Triggering-player attribution|50%, provisional|
|Replacement requirement|Equal or stronger offensive base|
|Weaker candidate|Rejected without constituent consumption|
|Replacement duration|Reset to initial duration|
|Replacement diminishing returns|Fully reset|
|Ordinary status accumulation|Permitted|
|Cleansing constituent restoration|None|
|Lingering phase|None|
|Combination-specific World Stabilization|None for now|
|Combination-specific cooldown|None|
|Internal additional damage cooldown|None|
|Attack frequency cap|None for initial testing|
|Maximum additional DMG per second|None for initial testing|
|Direct recursive combinations|No|
|Status icon duration display|Yes|
|Separate diminishing returns indicator|Not required for now|

---

## 48. Numerical Balancing Requirements

The following numerical considerations remain unresolved and should be transferred to or referenced within [[Status Balancing]].

### Offensive Scaling

- Stored Ice offensive value coefficient.
    
- Stored Poison offensive value coefficient.
    
- Relative importance of the two elemental contributions.
    
- Additional Poison DMG formula.
    
- Damage output against different enemy DEF values.
    
- Damage output against different Poison resistance values.
    
- Double critical scaling.
    
- Interaction with high Critical Chance and Critical DMG.
    
- Offensive effectiveness against single targets.
    
- Offensive effectiveness against multiple targets.
    

### Duration

- Initial five-second duration.
    
- Initial undiminished extension value.
    
- Diminishing duration extension formula.
    
- Number of meaningful duration extensions.
    
- Maximum achievable additional duration.
    
- Time required to exhaust diminishing returns at different attack frequencies.
    
- Difference between individual and coordinated group extension frequencies.
    

### Crowd Control

- Initial ordinary Freeze duration interaction.
    
- Enhanced Slow fallback effectiveness.
    
- Ice resistance interaction.
    
- Associated crowd-control duration extensions.
    
- Potential extended crowd-control strength against susceptible bosses.
    
- Interaction with overlapping independent Freeze effects.
    

### Multiplayer Attribution

- Provisional 50/50 attribution distribution.
    
- Relative contribution of original elemental preparation.
    
- Relative contribution of triggering players.
    
- Potential participation incentives.
    
- Potential differences between sustained and instantaneous combinations.
    

### Attack Frequency

- High attack speed builds.
    
- Dual-hit weapons.
    
- Multi-hit abilities.
    
- Multi-target abilities.
    
- Coordinated group attacks.
    
- Potential selective attack-specific restrictions.
    
- Whether internal cooldowns or damage caps become necessary after testing.
    

No finalized numerical balancing decisions are introduced by this section.

---

## 49. Technical Implementation Requirements

The following implementation considerations remain relevant:

- Independent combination instances per eligible ownership context.
    
- Independent associated crowd-control records.
    
- Independent ordinary status accumulation.
    
- Completed constituent consumption.
    
- Preservation of incomplete Poison building sets.
    
- Retained offensive value snapshots.
    
- Original contributor record preservation.
    
- Dynamic target-side mitigation.
    
- Independent additional damage instances.
    
- Independent critical rolls.
    
- Combined original contributor and triggering-player attribution.
    
- Shared diminishing returns progression.
    
- Per-instance duration extensions.
    
- Current-resistance crowd-control extension calculations.
    
- Identification of associated versus unrelated crowd-control effects.
    
- Prevention of expired crowd-control restoration.
    
- Prevention of previously blocked crowd-control restoration.
    
- Independent crowd-control cleansing.
    
- Forced thawing interaction.
    
- Dynamic Freeze immunity conversion.
    
- Cross-group overlapping Freeze handling.
    
- Strongest-value critical vulnerability selection.
    
- Successful replacement strength comparison.
    
- Rejected activation constituent preservation.
    
- Automatic alternative combination evaluation.
    
- Resetting duration and progression upon replacement.
    
- Immediate eligibility of activating and replacing hits.
    
- Subsequent individual multi-hit eligibility.
    
- Independent multi-target additional damage processing.
    
- Simultaneous additional damage effect priority.
    
- Ordinary Poisonous Strikes coexistence.
    
- Death checks between independently resolving damage effects.
    
- Prevention of recursive additional damage.
    
- Ownership transition handling.
    
- Party disbanding behavior.
    
- Historical damage attribution preservation.
    

The exact integration of these mechanics remains subject to the broader combat implementation.

---

## 50. Future Core Mechanics Review

### Universal Subsequent-Hit Progression

Consider establishing a universal principle distinguishing combination activation from subsequent combination progression.

Proposed framework:

- A combination activates immediately when its requirements are fulfilled.
    
- Immediate effects belonging to its activation resolve normally.
    
- Subsequent attack-driven accumulation, additional damage generation or duration progression ordinarily requires another eligible hit.
    
- Explicit individual combination exceptions may override this default.
    

This is a proposed universal principle rather than an established universal rule.

It must be evaluated during the final Core Mechanics audit.

Venomous Stasis currently possesses an explicitly established exception for now:

- Its activating eligible hit can trigger additional Poison DMG.
    
- Its activating hit grants the initial undiminished duration extension.
    
- Subsequent eligible hits advance the diminishing returns progression.
    

Do not retroactively change other established combinations before their individual mechanics and universal progression requirements have been reconciled.

### Simultaneous Additional Damage Priority

Review the universal resolution priority between independently eligible additional damage effects.

For now, Venomous Stasis resolves after ordinary Poisonous Strikes when both are independently eligible.

### Elemental Combination Priority

Verify deterministic priority between competing elemental combinations.

Preserve the established behavior that rejected activation candidates do not inherently consume constituents or prevent alternative eligible combinations from activating.

### Elemental and Physical Cleansing

Review potential inconsistencies between elemental combination cleansing and physical combination constituent restoration.

Only introduce further rules where meaningful gameplay or implementation requirements justify them.

### Shared Attribution Models

Consider whether the provisional 50/50 attribution model should also apply to other combinations requiring active follow-up attacks.

Do not automatically apply this model universally.

Individual combination identities and the relative importance of offensive preparation and triggering actions must remain relevant.

---

## 51. Advanced Gameplay Testing Requirements

### Post-Death Contribution

Specifically revisit the preservation of original offensive contribution after contributor death.

Investigate:

- Whether post-death damage attribution should continue unchanged.
    
- Whether post-death participation credit should follow different requirements.
    
- Whether retained damage attribution should affect loot eligibility.
    
- Potential contribution exploitation after death.
    
- Interaction with persistent statuses and independently active combinations.
    
- Consistency across elemental and physical combinations.
    

This is an explicitly deferred testing topic.

Current mechanics preserve the original stored contribution and corresponding damage attribution.

### Sustained Offensive Strength

Test Venomous Stasis under:

- Solo attacks.
    
- Coordinated party attacks.
    
- High attack frequency.
    
- Multi-hit attacks.
    
- Multiple simultaneous affected enemies.
    
- Different group compositions.
    
- Repeated equal-strength replacements.
    
- Repeated stronger replacements.
    
- Enemies with substantial Poison resistance.
    
- Enemies with substantial Ice resistance.
    
- Crowd-control-immune enemies.
    
- Boss encounters.
    
- PvP encounters.
    

### Duration Progression

Determine whether diminishing returns sufficiently limit sustained duration without additional restrictions.

Investigate whether individual attacks require selective exceptions rather than universal frequency restrictions.

### Player Feedback

Determine whether the remaining combination duration provides sufficient information.

Evaluate whether players need a separate indication of:

- Remaining meaningful duration extensions.
    
- Exhausted diminishing returns.
    
- Associated crowd-control availability.
    
- Successful replacement.
    
- Rejected weaker activation.
    

No additional indicator is required until testing demonstrates a meaningful need.

---

## 52. Related Notes

### Fundamental Statuses

- [[Ice]]
    
- [[Poison]]
    
- [[Lightning]]
    
- [[Fire]]
    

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
    

### Related Combinations

- [[Shattering Voltage]]
    
- [[Synaptic Overload]]
    
- [[Toxic Combustion]]
    
- [[Cold Combustion]]
    
- [[Disruption]]
    
- [[Frost Penetration]]
    
- [[Toxic Infiltration]]
    
- [[Viral Wounds]]
    
- [[Corrosion]]
    
- [[Short Circuit]]
    

### External Gameplay Systems

- [[Damage Calculation]]
    
- [[Critical Hits]]
    
- [[Stability Barrier System]]
    
- [[Attack Principles]]
    
- [[Participation and Loot]]
    
- [[Party]]
    
- [[Multiplayer]]
    
- [[Targeting and Aggro]]
    

### Development

- [[Status]]
    
- [[Status Consolidation]]
    
- [[Status Balancing]]
    
- [[Status Visuals]]
    

---

## 53. Design Status

Venomous Stasis's fundamental mechanical review is complete.

The combination incorporates the established universal status framework and the individual decisions made during questions 289–366, including their follow-up clarifications.

Established mechanics include:

- Independent elemental combination ownership.
    
- Completed Ice and Poison constituent consumption.
    
- Constant retained offensive values.
    
- Additional Magical Poison DMG.
    
- Independent additional damage instances.
    
- Independent critical rolls.
    
- Provisional double critical scaling.
    
- Additive diminishing duration extensions.
    
- Immediate activating-hit eligibility for now.
    
- Independent associated crowd-control duration.
    
- Resistance-dependent crowd-control extensions.
    
- Equal or stronger replacement requirements.
    
- Rejected weaker activation handling.
    
- Automatic alternative combination evaluation.
    
- Independent ordinary status accumulation.
    
- Provisional 50/50 additional damage attribution.
    
- Contributor preservation after death or departure.
    
- Independent elemental combination cleansing.
    
- No combination-specific cooldown.
    
- No combination-specific World Stabilization for now.
    
- No lingering phase.
    

Remaining uncertainties primarily concern:

- Numerical balancing.
    
- Detailed technical implementation.
    
- Universal damage resolution.
    
- Universal combination priority.
    
- External system synchronization.
    
- Advanced contribution and reward testing.
    
- Attack-specific balancing.
    
- Visual and audio representation.
    

No further combination-specific mechanical questions are currently required.