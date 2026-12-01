# Puncture & Breach

**Identity:** Increasing vulnerability through structural openings  
**Status Family:** Physical  
**Damage Type:** Puncture  
**Damage Categories:** Physical and Magical  
**Maximum Ordinary Stacks:** 6  
**Base Stack Duration:** Undetermined  
**Enhanced Status:** Breach

---

## Overview

Puncture creates openings within the physical or magical structure of an affected entity, increasing its vulnerability to corresponding incoming DMG.

Reaching six Puncture stacks transforms the status into Breach, introducing additional Stability Barrier DMG and enabling Puncture status combinations.

Unlike Impact, Puncture increases incoming DMG rather than directly reducing DEF.

---

## 1. Puncture Core Mechanics

- Puncture increases incoming DMG of the corresponding Damage Category.
- Puncture exists in two Damage Categories:
    - Physical Puncture.
    - Magical Puncture.
- Physical Puncture increases incoming physical DMG.
- Magical Puncture increases incoming magical DMG.
- Both Damage Categories belong to the same status.
- Physical and magical stacks share a maximum of six ordinary stacks within their ownership context.
- Individual stacks possess exactly one Damage Category.
- Hybrid stacks do not exist.
- Puncture does not directly reduce DEF.

See [[Status Application]] and [[Status Stacking]].

---

## 2. Status Application

Puncture follows the universal status application mechanics.

### Application Sources

Puncture can originate from:

- Ordinary attacks.
- Abilities.
- Explicitly guaranteed applications.
- Weapon-specific mechanics.
- Individually established secondary status effects.

### Application Properties

- Physical and magical Puncture share the corresponding Puncture Chance.
- Individual Damage Categories are determined through the universal application rules.
- Multiple Puncture stacks can be applied through a single attack.
- Each successful application receives its own stored offensive properties.

Puncture applications remain subject to applicable resistance, immunity and personal World Stabilization restrictions.

See [[Status Application]] and [[Status Resistance]].

---

## 3. Individual Stack Strength

Each Puncture stack provides 2.5% DMG Vulnerability corresponding to its Damage Category.

### Physical Puncture

Each physical Puncture stack provides:

- 2.5% physical DMG Vulnerability.

### Magical Puncture

Each magical Puncture stack provides:

- 2.5% magical DMG Vulnerability.

### Fixed Intrinsic Strength

The intrinsic Vulnerability strength of each ordinary Puncture stack is independent of:

- Originating offensive DMG.
- Enemy DEF.
- Critical strikes.
- Stored offensive DMG.

All ordinary Puncture stacks therefore possess equal intrinsic status strength under the current design.

### Additive Accumulation

Vulnerability originating from retained stacks within the same Puncture pool accumulates additively.

The current maximum ordinary Vulnerability within one Damage Category is 15%.

---

## 4. Stored Stack Properties

Each Puncture stack remembers its applicable:

- Original contributor.
- Ownership context.
- Damage Category.
- Intrinsic Vulnerability strength.
- Stored offensive DMG.
- Applicable stored critical properties.
- Application timestamp.
- Additional explicitly established source properties.

### Stored Offensive DMG

Stored offensive DMG does not determine the fundamental 2.5% Vulnerability strength.

It remains relevant for:

- Weakest-value replacement.
- Individual combination scaling.
- Applicable combination strength comparisons.
- Individual contributor attribution where required.

Original stored properties remain preserved through applicable ownership changes.

See [[Status Stacking]], [[Status Damage]] and [[Status Ownership]].

---

## 5. Critical Strike Interaction

Critical strikes do not increase ordinary Puncture Vulnerability.

### Fundamental Vulnerability

- A non-critical Puncture stack provides 2.5% corresponding Vulnerability.
- A Puncture stack possessing applicable stored critical properties also provides 2.5% corresponding Vulnerability.
- Critical properties do not independently increase Breach's accumulated ordinary Vulnerability.

### Stored Critical Properties

Applicable stored critical properties remain relevant to stored offensive DMG comparisons.

They may also contribute to individually established Puncture combination calculations.

Individual combinations determine their applicable critical interactions.

See [[Critical Hits]] and [[Status Damage]].

---

## 6. Ordinary Puncture Progression

| Ordinary Stacks | Status | Effect |
|---|---|---|
| 0 | None | No Puncture Vulnerability |
| 1–5 | Puncture | Accumulated corresponding Vulnerability |
| 6 | Breach | Accumulated Vulnerability, additional Barrier DMG and combination eligibility |

Reaching six Puncture stacks immediately transforms the status into Breach.

The sixth Puncture stack provides its ordinary 2.5% corresponding Vulnerability before transformation.

There is no separate active six-stack ordinary Puncture state.

---

## 7. Breach

Breach is the enhanced form of Puncture.

### Core Mechanics

- Represents six accumulated Puncture stacks.
- Preserves all six individual stacks and their stored properties.
- Preserves the accumulated Vulnerability of all six stacks.
- Exists as a single enhanced status.
- Does not possess additional enhanced stack progression.
- Increases incoming DMG against Stability Barriers.
- Enables Puncture status combinations.

### Vulnerability Preservation

Reaching Breach does not inherently increase ordinary corresponding DMG Vulnerability beyond the six accumulated Puncture stacks.

Breach's standalone enhanced benefit is its additional Stability Barrier DMG.

### Additional Applications

Further successful Puncture applications during Breach follow universal weakest-value replacement.

The total number of remembered underlying Puncture stacks cannot exceed six.

---

## 8. Weakest-Value Replacement

When the corresponding Puncture pool is full, additional incoming Puncture stacks are evaluated through universal weakest-value replacement.

### Replacement Priority

Incoming stacks are compared according to:

1. Intrinsic status strength.
2. Stored offensive DMG, including applicable stored critical properties.
3. Application timestamp when preceding values are equal.

### Fixed Intrinsic Strength

All ordinary Puncture stacks currently possess the same intrinsic strength of 2.5% corresponding Vulnerability.

Stored offensive DMG therefore determines their ordinary replacement priority.

### General Rules

- Stronger incoming stacks replace the weakest retained stack.
- Equally strong incoming stacks replace the oldest corresponding weakest stack.
- Weaker incoming stacks are rejected.
- Physical and magical stacks compete within the same pool.
- Replacement can change the physical and magical Vulnerability distribution.
- Incoming replacement stacks retain their individually calculated stored properties.
- Successful replacement creates a new application timestamp.

### Rejected Weaker Applications

A successful weaker application:

- Counts as a successful status application.
- Refreshes the eligible shared duration.
- Does not replace an existing stack.
- Does not change existing Vulnerability.
- Does not change the physical and magical stack distribution.
- Does not transfer retained stack attribution.

### FIFO Distinction

FIFO does not determine ordinary replacement priority between stacks possessing different stored offensive DMG.

FIFO remains applicable to:

- Equal-value replacement priority.
- Natural stack decay.
- Limited cleansing.
- Physical combination constituent reduction through cleansing.

See [[Status Stacking]].

---

## 9. Replacement Example

Breach contains the following six remembered Puncture stacks:

| Application Order | Damage Category | Stored Offensive DMG |
|---|---|---:|
| 1 — Oldest | Physical | 200 |
| 2 | Magical | 100 |
| 3 | Physical | 400 |
| 4 | Magical | 300 |
| 5 | Physical | 600 |
| 6 — Newest | Physical | 500 |

### Initial Vulnerability

- Physical stacks: 4.
- Magical stacks: 2.
- Physical Vulnerability: 10%.
- Magical Vulnerability: 5%.

### Weaker Incoming Application

An incoming physical Puncture stack possesses 80 stored offensive DMG.

- The weakest retained stack possesses 100 stored offensive DMG.
- The incoming stack is rejected.
- Existing Vulnerability remains unchanged.
- The shared duration refreshes where permitted.

### Stronger Incoming Application

An incoming physical Puncture stack possesses 350 stored offensive DMG.

- The weakest retained stack possesses 100 stored offensive DMG.
- The incoming stack replaces the corresponding magical stack.
- The incoming physical stack becomes the newest retained contribution.

### Resulting Vulnerability

- Physical stacks: 5.
- Magical stacks: 1.
- Physical Vulnerability: 12.5%.
- Magical Vulnerability: 2.5%.

The total intrinsic Vulnerability remains 15 percentage points distributed across the two Damage Categories.

The stored offensive DMG distribution changes independently of total fundamental Vulnerability strength.

---

## 10. DMG Vulnerability

Puncture and Breach increase incoming DMG according to their respective physical and magical stack distribution.

### Formulas

**Physical Vulnerability = Physical Puncture Stacks × 2.5%**

**Magical Vulnerability = Magical Puncture Stacks × 2.5%**

### Breach Vulnerability Distribution

| Physical Stacks | Magical Stacks | Physical Vulnerability | Magical Vulnerability |
|---:|---:|---:|---:|
| 6 | 0 | 15% | 0% |
| 5 | 1 | 12.5% | 2.5% |
| 4 | 2 | 10% | 5% |
| 3 | 3 | 7.5% | 7.5% |
| 2 | 4 | 5% | 10% |
| 1 | 5 | 2.5% | 12.5% |
| 0 | 6 | 0% | 15% |

### Independent Damage Categories

Physical Vulnerability only amplifies applicable physical DMG.

Magical Vulnerability only amplifies applicable magical DMG.

---

## 11. DMG Calculation

Puncture and Breach amplify applicable incoming DMG after corresponding DEF calculations.

### Calculation Order

1. Determine incoming offensive DMG.
2. Resolve applicable corresponding DEF calculations.
3. Determine effective corresponding DMG Vulnerability.
4. Apply the corresponding Vulnerability modifiers.
5. Resolve remaining applicable damage mechanics.

The complete damage calculation follows [[Damage Calculation]].

### Vulnerability Aggregation

- Identical Vulnerability sources use strongest-value aggregation.
- Different applicable Vulnerability sources stack additively.
- Physical and magical Vulnerability are calculated independently.
- Individual mechanics may establish specific aggregation exceptions.

See [[Status Damage]].

---

## 12. Affected Damage Sources

Puncture and Breach can amplify applicable corresponding DMG originating from:

- Normal attacks.
- Heavy attacks.
- Abilities.
- Damage over Time.
- Other status-generated DMG.
- Combination-generated DMG.
- Other individually established damage sources.

### Damage Category Requirement

The affected damage component must correspond to the applicable Vulnerability Damage Category.

### Provisional Scope

Application to all corresponding damage sources remains provisional.

Individual status effects and combinations may establish specific Vulnerability exclusions or interactions.

See [[Status Damage]] and [[Status Balancing]].

---

## 13. Dynamic Vulnerability

Puncture and Breach Vulnerability is calculated dynamically.

### General Rules

- Every applicable incoming damage instance references the currently effective Vulnerability values.
- Existing DoT effects dynamically respond to changes in Vulnerability.
- Vulnerability is not permanently recorded within a status's stored offensive DMG when that status is applied.
- Natural decay immediately modifies the applicable Vulnerability distribution.
- Replacement immediately modifies the applicable Vulnerability distribution.
- Cleansing immediately modifies the applicable Vulnerability distribution.

Changes to effective Vulnerability do not inherently modify previously stored offensive properties.

See [[Status Damage]].

---

## 14. Triggering-Hit Vulnerability

Successful Puncture applications are resolved before calculating the triggering hit's final DMG.

### General Rules

- Newly retained Puncture stacks can amplify the attack responsible for applying them.
- Newly retained replacement stacks can affect the triggering hit.
- Transformation into Breach can introduce its applicable additional Stability Barrier DMG before the triggering hit resolves.
- Newly activated Puncture combinations can introduce applicable Vulnerability before the triggering hit resolves.

### Rejected Applications

A weaker rejected application does not introduce additional Vulnerability.

The triggering hit can still benefit from previously retained Puncture or Breach Vulnerability.

### Avoiding Recursive Calculations

The originating offensive DMG stored by an incoming Puncture stack is determined before target-side mitigation and Vulnerability.

The Vulnerability introduced by that stack does not recursively increase its own stored offensive value.

See [[Status Application]] and [[Status Damage]].

---

## 15. Cross-Party Vulnerability

Puncture and Breach affect the enemy universally.

All attackers can benefit from applicable effective Vulnerability regardless of their ownership context.

### Identical Sources

Independent instances of the same Puncture or Breach Vulnerability source do not ordinarily stack additively.

Only the strongest applicable corresponding Vulnerability takes effect.

### Independent Damage Categories

Physical and magical Vulnerability are evaluated independently.

The strongest physical and magical Vulnerability values do not need to originate from the same ownership context.

### Example

| Ownership Context | Physical Vulnerability | Magical Vulnerability |
|---|---:|---:|
| Party A | 15% | 0% |
| Party B | 5% | 10% |
| Effective Vulnerability | 15% | 10% |

The effective physical Vulnerability originates from Party A.

The effective magical Vulnerability originates from Party B.

Both parties retain their independent underlying status pools.

### Expiration

When the strongest applicable Vulnerability expires or becomes ineffective, the next strongest active applicable value becomes effective.

Independent status pools do not refresh each other's ordinary durations.

See [[Status Ownership]] and [[Status Damage]].

---

## 16. Different Vulnerability Sources

Vulnerability originating from different applicable mechanics stacks additively by default.

### General Rules

- Ordinary Puncture and Breach Vulnerability follows its applicable source identity.
- Independent instances of identical sources compete through strongest-value aggregation.
- Different Vulnerability sources can increase total effective Vulnerability.
- Physical and magical Vulnerability remain independently calculated.
- Individual combinations may establish specific source interactions or exclusions.

### Limitations

The 15% maximum within one Damage Category represents ordinary Puncture's six-stack limit within one ownership context.

It does not establish a universal total Vulnerability cap.

Potential limitations on accumulated Vulnerability remain subject to numerical balancing.

See [[Status Damage]] and [[Status Balancing]].

---

## 17. Breach Stability Barrier DMG

Breach increases incoming DMG against Stability Barriers.

### General Application

The additional Barrier-specific DMG applies to all applicable attacks against the affected entity, regardless of:

- Weapon type.
- Damage Type.
- Damage Category.
- Whether the attack applies another Puncture stack.
- Which player attacks the affected entity.

The additional effect is not restricted to the contributor responsible for creating Breach.

### Ordinary Vulnerability

Breach's accumulated ordinary Puncture Vulnerability remains applicable according to the general damage and Stability Barrier rules.

The additional Barrier-specific DMG is distinct from ordinary corresponding Vulnerability.

### Non-Overflow Rule

Additional Barrier-specific DMG generated by Breach cannot carry over into HP DMG when the Stability Barrier is destroyed.

Only ordinary damage components follow the applicable general Barrier overflow rules.

### Example

An attack possesses:

- 100 ordinary applicable DMG.
- 50 additional Barrier-specific DMG generated by Breach.

The additional 50 Barrier-specific DMG can contribute toward destroying the Stability Barrier.

Any unused portion of that additional 50 DMG cannot be transferred into HP DMG.

The exact resolution of the ordinary damage component follows the general Stability Barrier system.

The values used in this example are illustrative.

### Remaining Development

- Exact additional Barrier DMG value.
- Exact additional Barrier DMG formula.
- Applicable status-generated damage interactions.
- Independent Barrier DEF interactions.
- Cross-party Breach Barrier modifier aggregation.
- Contribution attribution for additional Barrier-specific DMG.

See [[Stability Barrier System]], [[Status Damage]] and [[Status Balancing]].

---

## 18. Natural Status Synergies

Puncture can amplify applicable DMG generated by other statuses without forming an actual status combination.

### Physical Vulnerability

Physical Puncture and Breach amplify applicable physical status DMG.

### Magical Vulnerability

Magical Puncture and Breach amplify applicable magical status DMG.

### Slash & Laceration

Puncture and Breach can amplify corresponding Slash and Laceration DMG despite Slash's provisional complete corresponding DEF penetration.

### Impact & Fracture

Puncture Vulnerability can coexist with Impact and Fracture DEF reduction.

These mechanics modify different target-side properties.

### Combination Independence

Natural status synergies:

- Do not require Breach.
- Do not inherently consume either status.
- Do not require actual combination activation.
- Can benefit eligible independent ownership contexts.

### Combination Restrictions

Puncture cannot directly form a status combination with Slash or Impact.

See [[Slash]], [[Impact]] and [[Status Damage]].

---

## 19. Shared Duration

Puncture and Breach share the same ordinary base duration.

All applicable stacks within the same ownership context share one expiration timer.

Physical and magical stacks share this timer.

### Successful Applications

Successful applications refresh the shared duration where permitted.

**Resulting Duration = max(Current Remaining Duration, Incoming Duration)**

This includes weaker successful applications whose incoming stored values are rejected.

### Failed Applications

Failed or prevented applications do not refresh the shared duration.

### Independent Ownership Contexts

Independent players and parties possess independent Puncture and Breach durations.

One ownership context cannot ordinarily maintain another context's status through new ordinary applications.

### Base Duration

The exact ordinary Puncture and Breach base duration remains undecided.

See [[Status Duration]].

---

## 20. Breach Natural Decay

Breach follows gradual natural FIFO decay.

### Natural Expiration

When ordinary Breach reaches its expiration point:

- The oldest remembered Puncture stack is removed.
- Breach reverts to ordinary Puncture with five stacks.
- The removed stack's corresponding 2.5% Vulnerability disappears.
- The remaining five stacks retain their stored properties.
- The additional Stability Barrier DMG is removed.
- Eligibility for new Puncture combinations is lost.

### Remaining Vulnerability

The remaining ordinary Puncture Vulnerability is recalculated according to the surviving physical and magical stack distribution.

### World Stabilization

Natural Breach decay does not itself trigger World Stabilization.

---

## 21. Ordinary Puncture Natural Decay

Ordinary Puncture gradually loses its remaining stacks through FIFO.

### Decay Procedure

When the applicable shared expiration timer ends:

1. Remove the oldest remaining ordinary Puncture stack.
2. Remove its corresponding 2.5% Vulnerability.
3. Preserve the remaining individual stack properties.
4. Restart the applicable decay timer if stacks remain.
5. Remove the status completely if no stacks remain.

### Restoring Breach

Applying an eligible sixth Puncture stack immediately transforms ordinary Puncture into Breach.

The additional Stability Barrier DMG becomes active again.

Applicable combination eligibility is then evaluated.

The final natural decay interval remains subject to numerical balancing.

See [[Status Duration]] and [[Status Stacking]].

---

## 22. Status Lifecycle

### Ascending Progression

Puncture (1–5) → Breach

### Descending Progression

Breach → Puncture (5–1) → No Status

### General Rules

- There is no separate active ordinary Puncture state containing six stacks.
- Breach preserves six underlying Puncture records.
- There are no additional universal Breach progression stacks.
- Individual combinations can incorporate or modify existing Breach effects.

---

## 23. Multiplayer Ownership

### Solo Players

Independent solo players ordinarily maintain independent Puncture pools.

### Parties

Members of the same party contribute to a shared Puncture or Breach pool against the affected entity.

- The six-stack limit is shared.
- Physical and magical contributions share the same pool.
- Weakest-value replacement evaluates the retained contributions collectively.
- Eligible successful applications refresh the shared duration.
- Individual stored properties and contributor attribution remain preserved.

### Independent Parties

Independent parties maintain separate Puncture and Breach pools.

They do not ordinarily replace or refresh another party's retained stacks.

Their effective Vulnerability follows the universal enemy-wide aggregation framework.

### Party Changes

Party joining, leaving, merging and disbanding follow [[Status Ownership]].

Existing contributions do not automatically disappear or transfer when their original contributors change ownership contexts.

### Companions

Companion-generated Puncture follows the applicable owner-based contribution and attribution rules.

---

## 24. Contribution & Attribution

Puncture primarily generates offensive debuffs rather than independently dealing status DMG.

### Stored Stack Attribution

Each retained Puncture stack preserves its original contributor.

Successful replacement introduces the incoming contributor's stored properties.

Previously earned contribution credit remains preserved.

### Combination Contribution

Stored Puncture values may contribute toward individually established combination calculations and participation credit.

Actual combination DMG attribution remains distinct from ordinary status ownership.

### Ordinary Status Application Contribution

The universal applicability and numerical weighting of ordinary status application contribution credit remain subject to development.

See [[Impact]] for the established rejected-application contribution interaction during Fracture progression.

### Aggro

Ordinary Puncture applications do not inherently generate additional status application aggro.

Any independently generated applicable DMG follows ordinary aggro attribution.

### Remaining Development

- Contribution weighting of non-damaging Vulnerability effects.
- Attribution of additional Breach Barrier DMG.
- Universal status application contribution credit.

See [[Participation and Loot]], [[Status Ownership]] and [[Targeting and Aggro]].

---

## 25. Resistance & Immunity

### Status Chance Resistance

Puncture applications follow ordinary Status Chance Resistance.

Explicitly guaranteed applications bypass ordinary Status Chance Resistance but remain subject to applicable application restrictions.

### Application Immunity

Puncture Application Immunity prevents corresponding Puncture applications from succeeding.

### Effect Immunity

Applicable Effect Immunity may suppress corresponding Vulnerability or other applicable effects without necessarily preventing underlying Puncture accumulation.

Individual enemy mechanics determine applicable exceptions.

### Status DMG Resistance

Ordinary Puncture does not independently generate status DMG.

Status DMG Resistance does not inherently reduce its non-damaging Vulnerability strength.

Individual effects may establish specialized interactions.

### Duration Resistance

Puncture and Breach currently follow the provisional physical status rule of ignoring resistance-based duration adjustments.

See [[Status Resistance]] and [[Status Duration]].

---

## 26. Ordinary Puncture Cleansing

Limited cleansing of ordinary Puncture follows FIFO.

### Removed Stacks

Each removed stack loses its corresponding 2.5% Vulnerability.

### Remaining Stacks

Surviving stacks preserve their:

- Intrinsic Vulnerability strength.
- Damage Category.
- Stored offensive DMG.
- Applicable stored critical properties.
- Application timestamp.
- Contributor attribution.
- Remaining shared duration.

### Complete Cleansing

Removing every underlying ordinary Puncture stack removes the corresponding status and its associated timer.

Independent ownership contexts follow the universal limited-cleansing rules.

See [[Status Cleansing]].

---

## 27. Breach Cleansing

Removing any of Breach's six remembered underlying Puncture stacks reduces the status below its completion threshold.

### Limited Cleansing

When limited cleansing removes one or more underlying stacks:

- Breach is removed.
- Additional Stability Barrier DMG is removed.
- Surviving underlying stacks become ordinary Puncture stacks.
- Surviving ordinary Vulnerability remains preserved.
- Remaining stored offensive properties remain preserved.
- Combination eligibility is lost until Breach is restored.

### Example

Cleansing one underlying stack from Breach:

- Removes the oldest underlying Puncture stack.
- Removes its corresponding 2.5% Vulnerability.
- Removes Breach's additional Stability Barrier DMG.
- Restores ordinary Puncture with five stacks.
- Preserves the remaining shared duration.

### Complete Cleansing

Complete Breach cleansing removes all underlying remembered Puncture stacks and their associated effects.

See [[Status Cleansing]].

---

## 28. Contributor Absence & Enemy Transformation

### Contributor Absence

Existing Puncture and Breach contributions remain active when their originating contributor:

- Dies.
- Disconnects.
- Leaves the affected area.
- Changes parties.

Original stored properties and contributor attribution remain preserved.

Applicable ownership and duration rules continue governing the retained contributions.

### Enemy Transformation

Enemy transformation without actual death does not inherently remove existing Puncture or Breach.

Individual enemy mechanics may establish exceptions.

See [[Status Ownership]] and [[Status Duration]].

---

## 29. Healing & Invulnerability

### Healing

Ordinary healing does not inherently remove Puncture or Breach.

Healing abilities possessing explicitly established cleansing effects may remove applicable stacks.

### Invulnerability

Invulnerability does not inherently remove existing Puncture or Breach or suspend their ordinary duration and decay.

Applicable incoming DMG remains subject to the corresponding invulnerability rules.

Existing Vulnerability remains governed by its ordinary mechanics.

See [[Status Damage]] and [[Status Cleansing]].

---

## 30. Puncture Status Combinations

Ordinary Puncture cannot directly participate in status combinations.

Its enhanced form, Breach, enables Puncture combinations.

### Existing Combinations

| Elemental Partner | Combination |
|---|---|
| [[Fire]] | [[Internal Combustion]] |
| [[Ice]] | [[Frost Penetration]] |
| [[Lightning]] | [[Short Circuit]] |
| [[Poison]] | [[Toxic Infiltration]] |

### General Requirements

- Breach must be available within the applicable ownership context.
- The required elemental completion conditions must be fulfilled.
- Solo players and parties can activate combinations.
- One player can supply both constituent statuses.
- Different members of the same party can supply the respective constituent statuses.
- Combination eligibility is evaluated automatically.
- Applicable ownership and participation restrictions must be fulfilled.
- Applicable World Stabilization restrictions must permit activation.

### Terminology

Despite requiring Breach, these combinations are referred to as Puncture combinations.

See [[Status Combinations]].

---

## 31. Puncture Combination Scaling

Each Puncture combination possesses individually designed scaling mechanics.

### Potential Scaling Properties

Depending on the combination:

- Stored offensive DMG of remembered Puncture stacks.
- Applicable stored critical properties.
- Physical and magical Vulnerability distribution.
- Preserved Breach Barrier DMG.
- Stored elemental contributions.
- Specialized combination progression.

### Fundamental Vulnerability Distinction

The fixed 2.5% ordinary Vulnerability of each Puncture stack does not imply that every completed Breach possesses identical combination strength.

Stored offensive values remain available for individually established combination calculations.

No universal scaling formula exists for all Puncture combinations.

---

## 32. Puncture Combination Ownership

Puncture combinations follow the universal physical combination ownership framework.

### Enemy-Wide Instances

Only one retained active instance of each individual Puncture combination can exist against the same enemy.

Different Puncture combinations may coexist when their respective ownership requirements are fulfilled.

### Ownership Limits

An ownership context can ordinarily own only one active Puncture combination against the same enemy.

### Non-Owning Contributions

An ownership context already owning a Puncture combination can contribute to another active Puncture combination if:

- Its incoming contribution is weaker.
- The contribution does not transfer ownership.
- Applicable participation restrictions are fulfilled.
- Applicable World Stabilization restrictions are fulfilled.
- Individual combination requirements are fulfilled.

### Contribution Benefits

Eligible contributions may provide:

- Combination refreshing.
- Combination replacement where permitted.
- Participation credit.
- Individually established contributor-specific benefits.

Actual combination DMG attribution remains distinct from participation credit.

See [[Status Ownership]] and [[Status Combinations]].

---

## 33. Breach Incorporation Into Combinations

Puncture combinations incorporate existing Breach effects according to their individual mechanics.

### Preserved Vulnerability

Existing Breach Vulnerability remains effective in an applicable form during Puncture combinations.

Individual combinations determine its exact preservation and modification behavior.

### Stability Barrier DMG

Breach's additional Stability Barrier DMG may be:

- Preserved.
- Enhanced.
- Modified.
- Replaced by a specialized Barrier mechanic.

The corresponding individual combination determines its exact behavior.

### Individual Combination Properties

Each combination determines:

- Preservation of ordinary Vulnerability.
- Additional Vulnerability progression.
- Stability Barrier DMG behavior.
- Stored offensive DMG scaling.
- Applicable duration.
- Applicable replacement behavior.
- Specialized progression.
- Whether incorporated Breach effects decay.
- Behavior of additional Puncture applications.
- Expiration effects.
- Lingering phases.
- Individual exceptions.

### Additional Puncture Applications

Continued Puncture applications may contribute toward independently rebuilding Breach.

Any special interaction between independently accumulated Puncture and incorporated Breach is determined by the individual combination.

### Expiration

Transition back into ordinary Puncture or Breach upon combination expiration is not a universal rule.

Individual combinations determine their applicable expiration behavior.

### Remembered Constituent Stacks

Physical combinations must retain sufficient information about their original constituent stacks to resolve potential cleansing.

Remembered constituent records are distinct from independently accumulated ordinary Puncture stacks.

See [[Status Combinations]] and [[Status Cleansing]].

---

## 34. Puncture Combination Cleansing

Cleansing a physical Puncture combination follows the universal physical combination restoration framework.

### Remembered Puncture Reduction

- The three oldest remembered underlying Puncture stacks are discarded through FIFO.
- The three remaining remembered Puncture stacks remain eligible for restoration.
- Incorporated Breach-specific effects are removed.
- Combination-specific Vulnerability modifiers are removed.
- Combination-specific Barrier modifiers are removed.

### Independently Accumulated Puncture

If independently accumulated ordinary Puncture stacks exist within the current owning context:

- Compare those stacks with the surviving remembered Puncture stacks.
- Retain the three strongest eligible stacks.
- Apply ordinary weakest-value comparison priorities.

Because ordinary Puncture stacks possess equal intrinsic strength, applicable stored offensive DMG determines their relative retention priority.

### Resulting Puncture State

- Exactly three ordinary Puncture stacks remain.
- Breach is not retained.
- Retained ordinary Vulnerability is recalculated according to the surviving stack distribution.
- Original stored offensive properties remain preserved.
- Original Damage Categories and contributor attribution remain preserved.
- The resulting Puncture pool receives its ordinary default duration.

The corresponding elemental constituent is restored through the same general physical combination cleansing framework.

### Restoration Ownership

Only the current combination-owning context receives the restored constituent statuses, provisionally.

Previously participating ownership contexts do not receive additional restored stacks.

### Complete Entity Cleansing

Complete entity cleansing also removes the restored Puncture stacks.

### World Stabilization

Cleansing a Puncture combination does not trigger a new Puncture Stabilization restriction.

Existing Puncture Stabilization restrictions remain unaffected.

See [[Status Cleansing]].

---

## 35. Puncture Stabilization

Puncture Stabilization restricts activation of Puncture combinations.

### Party-Wide Puncture Stabilization

During applicable party-wide Puncture Stabilization:

- Ordinary Puncture applications remain possible.
- Ordinary Puncture stacks can accumulate.
- Breach can be reached.
- Breach's ordinary enhanced effects remain available.
- Eligible durations can be refreshed.
- Puncture combinations remain restricted.

Prepared Puncture combinations become eligible for reevaluation when the relevant restrictions expire.

### Personal Puncture Stabilization

A player carrying personal Puncture Stabilization into an otherwise unrestricted party cannot apply Puncture against the affected enemy.

Prevented applications cannot:

- Add Puncture stacks.
- Replace Puncture stacks.
- Contribute toward Breach completion.
- Refresh Puncture or Breach durations.
- Contribute new Puncture stacks to the unrestricted party's pool.

Guaranteed player Puncture applications do not bypass this restriction.

### Unaffected Mechanics

Personal Puncture Stabilization does not inherently prevent:

- Direct Puncture DMG.
- Ordinary attacks.
- Abilities.
- Other status applications.
- Benefiting from existing applicable Vulnerability.
- Benefiting from existing applicable Breach Barrier modifiers.
- Unrestricted party members from applying Puncture.
- Unrestricted party members from activating eligible Puncture combinations.

### Individual Stabilization Timing

Each Puncture combination determines its applicable stabilization duration and timing relative to active and lingering phases.

See [[World Stabilization]].

---

## 36. Visual Representation

### Established Ordinary Puncture Representation

- Physical Puncture stacks are represented through a grayish color.
- Magical Puncture stacks are represented through a pinkish color.
- One shared status icon displays the total stack count.
- Color distribution indicates the number of physical and magical stacks.

### Established Breach Representation

- Breach is displayed as a single enhanced status.
- Its underlying Puncture stacks are not displayed as six separate active status effects.
- Breach must remain distinguishable from ordinary Puncture.

### Additional Visual Requirements

- Ordinary stack accumulation.
- Remaining shared duration.
- Physical and magical Vulnerability distribution.
- Changes in distribution through stack replacement.
- Transformation into Breach.
- Additional Stability Barrier DMG.
- Reversion into ordinary Puncture.
- Natural stack decay.
- Partial cleansing.
- Combination activation.
- Constituent restoration following combination cleansing.
- Applicable Puncture Stabilization.

### Undetermined Visual Properties

- Final ordinary Puncture icon.
- Final Breach icon.
- Exact grayish and pinkish color values.
- Underlying Vulnerability distribution during Breach.
- Additional Stability Barrier DMG feedback.
- Application and completion VFX.

See [[Status Visuals]].

---

## 37. Lore

Puncture represents openings created within the physical or magical structure of an entity.

These openings increase the entity's vulnerability to corresponding incoming DMG.

Repeated applications increasingly compromise the entity's structural integrity.

Breach represents a sufficiently compromised structure that Stability Barriers become more vulnerable to incoming attacks.

Gradual status decay represents the world attempting to stabilize the affected entity again.

Continued Puncture applications actively counteract this stabilization.

The transition from Breach back into ordinary Puncture represents gradual structural restoration rather than immediate recovery.

Ordinary status decay is distinct from explicit World Stabilization restrictions associated with physical combinations.

---

## 38. Current Parameter Overview

| Parameter | Current Value | Classification |
|---|---|---|
| Maximum ordinary stacks | 6 | Established |
| Enhanced status | Breach | Established |
| Additional Breach progression stacks | None | Established |
| Underlying stacks during Breach | 6 | Established |
| Vulnerability per physical stack | 2.5% | Current design |
| Vulnerability per magical stack | 2.5% | Current design |
| Maximum ordinary Vulnerability per Damage Category | 15% | Derived current value |
| Intrinsic strength influenced by offensive DMG | No | Established |
| Intrinsic strength influenced by critical strikes | No | Established |
| Stored offensive DMG used for replacement | Yes | Established |
| Applicable stored critical properties used for replacement | Yes | Established |
| Additional Breach Barrier DMG | Undetermined | Balancing |
| Additional Barrier-specific DMG overflow into HP | Not permitted | Established |
| Base status duration | Undetermined | Balancing |
| Natural decay interval | Undetermined | Balancing |
| Ordinary replacement | Weakest value | Established |
| Natural decay | FIFO | Established |
| Limited cleansing | FIFO | Established |
| Physical stack color | Grayish | Established |
| Magical stack color | Pinkish | Established |

---

## 39. Special Rules & Exceptions

Puncture possesses the following established individual mechanics:

- Fixed ordinary Vulnerability strength of 2.5% per stack.
- Intrinsic Vulnerability strength is independent of originating offensive DMG.
- Intrinsic Vulnerability strength is independent of enemy DEF.
- Intrinsic Vulnerability strength is independent of critical strikes.
- Stored offensive DMG remains relevant for weakest-value replacement.
- Applicable stored critical properties contribute to stored offensive DMG comparisons.
- Physical and magical Vulnerability are independently calculated.
- Breach preserves six underlying Puncture stacks.
- Breach does not possess additional enhanced stack progression.
- Breach introduces additional Stability Barrier DMG.
- Additional Barrier-specific DMG generated by Breach cannot overflow into HP DMG.
- Puncture Vulnerability dynamically affects applicable incoming DMG.
- Newly retained Vulnerability can affect the triggering hit.
- Physical Puncture stacks use a grayish visual representation.
- Magical Puncture stacks use a pinkish visual representation.
- Breach is represented as a single enhanced status.

Explicit individual combination and weapon mechanics may establish further exceptions.

---

## Remaining Development

### Numerical Balancing

- Final ordinary Vulnerability per stack.
- Ordinary Puncture and Breach base duration.
- Natural decay interval.
- Exact additional Breach Stability Barrier DMG.
- Additional Barrier DMG scaling formula.
- Potential limitations on accumulated Vulnerability.
- Final applicable damage source eligibility.
- Evaluation of persistent powerful stored Puncture contributions.
- Evaluation of physical and magical distribution changes through replacement.

See [[Status Balancing]].

### Cross-System Development

- Independent Stability Barrier DEF interactions.
- Ordinary Barrier overflow calculation.
- Additional Breach Barrier DMG attribution.
- Cross-party aggregation of additional Breach Barrier modifiers.
- Individual Puncture combination mechanics.
- Applicable combination critical calculations.
- Ordinary status application contribution credit.
- Remaining personal stabilization edge cases.

See [[Status Consolidation]].

### Visual Development

- Ordinary Puncture icon.
- Breach icon.
- Final grayish and pinkish color values.
- Vulnerability distribution during Breach.
- Puncture application VFX.
- Breach completion VFX.
- Additional Stability Barrier DMG feedback.
- Natural decay feedback.
- Cleansing feedback.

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
- [[Impact]]

### Fundamental Elemental Statuses

- [[Fire]]
- [[Ice]]
- [[Lightning]]
- [[Poison]]

### Puncture Combinations

- [[Internal Combustion]]
- [[Frost Penetration]]
- [[Short Circuit]]
- [[Toxic Infiltration]]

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