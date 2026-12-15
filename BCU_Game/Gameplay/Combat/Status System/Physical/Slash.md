# Slash & Laceration

**Identity:** Accumulating wounds and sustained DEF-independent DMG  
**Status Family:** Physical  
**Damage Type:** Slash  
**Damage Categories:** Physical and Magical  
**Maximum Primary Stacks:** 6  
**Maximum Secondary Stacks:** 6 (effectless until eligible incorporation)  
**Base Stack Duration:** 5 seconds (provisional)  
**Enhanced Status:** Laceration

---

## Overview

Slash represents accumulating physical or magical wounds that continuously damage the affected entity. Six primary Slash stacks transform into Laceration, enabling Slash-related status combinations. Slash specializes in sustained Damage over Time (DoT) and provisionally ignores corresponding DEF.

Further successful applications to a full primary pool accumulate secondary Slash stacks through overflow. Secondary stacks do not independently deal DMG or grant another active Laceration, but a completed secondary set can fulfill a combination requirement. See [[Status Stacking]] and [[Status Duration]].

## 1. Slash Core Mechanics

- Slash deals sustained DoT from active primary stacks.
- Each stack possesses an individual stored offensive value.
- Physical Slash deals physical DoT DMG; Magical Slash deals magical DoT DMG.
- Both categories belong to the same status and share the same six-stack capacity in each accumulation layer within their ownership context.
- Individual stacks possess exactly one Damage Category. Hybrid stacks do not exist.
- Slash can affect unusual entities, including slimes.
- The secondary pool is storage for combination eligibility, not another active source of ordinary Slash DoT.

See [[Status Application]] and [[Status Stacking]].

## 2. Status Application

### Application Sources

Slash can originate from ordinary attacks, abilities, explicitly guaranteed applications, weapon-specific mechanics and individually established secondary status effects.

### Application Properties

- Physical and magical Slash share the corresponding Slash Chance.
- Individual Damage Categories follow universal application rules.
- Multiple Slash stacks can be applied through a single attack.
- Every successful application receives its own stored offensive properties.
- Applications fill an incomplete primary pool first. Applications to an already full primary pool enter the overflow procedure in Section 8.
- Failed or prevented applications neither accumulate nor refresh stacks.

Slash applications remain subject to applicable resistance, immunity and World Stabilization restrictions under the current framework.

See [[Status Application]] and [[Status Resistance]].

## 3. Individual Stack Strength

Base Slash DoT DMG is calculated using the originating attack's non-critical offensive DMG before target-side mitigation. Slash performs its own independent critical calculation; the triggering attack's critical multiplier is excluded to avoid double critical scaling.

- The exact Slash scaling formula remains undecided.
- Every successful stack receives its full calculated base DoT DMG.
- Multiple stacks from one attack do not divide the calculated DMG between those stacks.
- Each stack retains its calculated base DMG per tick throughout its lifetime.
- Subsequent changes to originating offensive attributes do not modify existing stored values.
- Stored offensive DMG, including applicable stored critical properties, is the sole strength metric for individual retention comparisons. Intrinsic effect strength is not an additional comparison criterion.

## 4. Stored Stack Properties

Each Slash stack remembers its applicable original contributor, ownership context, Damage Category, intrinsic status properties where applicable, individual base DoT DMG, critical result, Critical DMG multiplier, application timestamp and explicitly established source properties.

Stored offensive properties remain independent of subsequent target-side changes. Ownership changes do not inherently erase original contributor attribution. Displacement into secondary storage preserves the stack's original application timestamp and all stored properties; it does not recalculate its DMG or transfer attribution.

See [[Status Stacking]], [[Status Damage]] and [[Status Ownership]].

## 5. Critical Strikes

### Critical Application

- Each Slash stack independently rolls its critical strike upon application.
- Slash does not inherit the triggering attack's critical result or multiplier.
- Multiple stacks originating from one attack roll independently.
- Stacks applied to different enemies through AoE attacks roll independently.

### Stored Critical Properties

Critical stacks retain their applicable Critical DMG throughout their lifetime. Every subsequent active damage tick uses stored critical properties; individual ticks do not roll again. Non-critical originating offensive DMG prevents double critical scaling.

### Stack Replacement

Stored critical properties contribute to stored offensive DMG for weakest-value replacement in either pool. A critical stack does not automatically outrank a stronger non-critical stack. Target-side mitigation and vulnerability do not determine retention priority.

See [[Critical Hits]], [[Status Damage]] and [[Status Stacking]].

## 6. Stack Progression

| Primary Stacks | Status | Ordinary Effect |
|---|---|---|
| 0 | None | No ordinary Slash DoT |
| 1–5 | Slash | Accumulated active DoT |
| 6 | Laceration | Accumulated active DoT and combination eligibility |

Reaching six primary stacks immediately establishes Laceration; there is no separate active six-stack ordinary Slash state. Reaching six secondary stacks establishes a completed secondary combination set without creating another active enhanced status. A secondary set surviving primary consumption may remain eligible even while the primary pool is incomplete or empty.

## 7. Laceration

### Core Mechanics

- Represents six accumulated primary Slash stacks.
- Preserves all six individual stacks and stored properties.
- Continues dealing accumulated primary Slash DoT.
- Has no additional enhanced stack progression or additional standalone mechanical effect for now.
- Enables Slash status combinations.
- Is displayed as a single enhanced status icon.

### Additional Applications

Further successful applications to Laceration follow primary replacement and secondary overflow. The primary pool never exceeds six; the independent secondary pool can retain six additional effectless stacks. Eligible successful overflow applications can maintain both timers.

### Weapon-Specific Enhancements

Weapon-specific mechanics may provide additional benefits associated with Laceration or completed Slash accumulation. These are not inherently universal Laceration mechanics; secondary completion does not automatically duplicate them.

## 8. Weakest-Value Replacement & Secondary Accumulation

### Replacement Priority

Use stored offensive DMG including applicable stored critical properties for all individual Slash comparisons. When retained candidates share the lowest value, select the oldest through FIFO. An incoming stack must be strictly stronger than the selected retained stack to replace it. Equal or weaker incoming values do not replace retained values.

Physical and magical stacks compete in the same applicable pool. Primary replacement can change the active Damage Category distribution. Newly retained incoming stacks keep their own properties, attribution and timestamp.

### Primary and Secondary Routing

1. If primary contains fewer than six stacks, add the incoming stack to primary. The sixth application completes primary but does not itself produce a secondary stack.
2. If primary is already full, compare incoming stored offensive DMG with its weakest retained stack.
3. If strictly stronger, retain incoming in primary and route the displaced primary stack to secondary, preserving all its original records.
4. Otherwise, retain primary unchanged and route the incoming stack itself to secondary.
5. If secondary contains fewer than six stacks, retain the routed stack. If full, replace its weakest only when the routed value is strictly stronger; use FIFO among equally weak retained candidates. Otherwise discard the routed stack.

One ordinary successful application introduces at most one new stored Slash stack across these two pools. Secondary stacks do not deal ordinary DoT. No stack is duplicated by displacement.

### Example

Primary stored values: 100, 200, 300, 400, 500, 600. Secondary is empty.

- Incoming 350 replaces primary 100; the original 100 enters secondary with its original timestamp.
- Incoming 200 equals the new primary minimum; primary remains unchanged and 200 enters secondary.
- Incoming 80 is weaker; it enters secondary without changing active DoT.

Once secondary is full, an incoming routed value must strictly exceed its weakest retained value to replace it.

### Duration Refreshing

Successful applications refresh eligible timers even when no retained value improves. Primary-only applications refresh primary; overflow refreshes both eligible timers. Failed or prevented applications refresh neither. See Section 13.

### FIFO Distinction

FIFO determines natural individual decay, ordinary limited cleansing and selection among equally weak retained candidates when a strictly stronger replacement qualifies. It does not allow equal incoming individual stacks to replace retained ones. Combination-specific reconstruction is governed by [[Status Cleansing]] rather than automatically reducing remembered stacks through FIFO.

See [[Status Stacking]], [[Status Duration]] and [[Status Cleansing]].

## 9. DEF Penetration

Slash and Laceration provisionally ignore 100% of corresponding DEF.

### Physical Slash

Ignores physical DEF. Positive physical DEF does not reduce DMG; negative physical DEF does not increase DMG.

### Magical Slash

Ignores magical DEF. Positive magical DEF does not reduce DMG; negative magical DEF does not increase DMG.

### Impact & Fracture

Impact and Fracture do not directly enhance ordinary Slash or Laceration through corresponding DEF reduction while complete penetration applies.

### Limitations

DEF penetration does not inherently bypass Stability Barriers, Slash DMG Resistance, DMG Immunity, applicable DMG Vulnerability or other established target-side modifiers. Complete corresponding DEF penetration remains provisional for numerical balancing.

See [[Status Damage]], [[Damage Calculation]] and [[Status Balancing]].

## 10. Fixed Offensive Properties

The following remain fixed throughout an individual Slash stack's lifetime: base DoT DMG, applicable originating offensive values, critical result, Critical DMG multiplier, Damage Category and original contributor attribution. Refreshing does not recalculate them. Replacing introduces the incoming stack's newly calculated properties. Moving a displaced primary stack to secondary preserves its original properties and timestamp.

## 11. Dynamic Target Properties

Applicable DMG Vulnerability, Slash DMG Resistance, DMG Immunity, Stability Barrier interactions and other target-side modifiers are calculated dynamically during every active damage tick. Changes affect subsequent damage without modifying stored offensive properties or retention ranking. Corresponding DEF is currently ignored through provisional complete penetration.

See [[Status Damage]].

## 12. Natural Status Synergies

### Physical Vulnerability

Physical Puncture and Breach Vulnerability amplify physical Slash DMG.

### Magical Vulnerability

Magical Puncture and Breach Vulnerability amplify magical Slash DMG.

### Independent Status Interactions

These interactions do not require combination activation, shared combination ownership or consumption of either fundamental status. Applicable enemy-wide Vulnerability can benefit Slash contributions from independent ownership contexts.

### DEF Reduction

Impact and Fracture do not directly amplify ordinary Slash DMG through corresponding DEF reduction under complete DEF penetration.

### Physical Combination Restrictions

Slash cannot form a status combination directly with Impact or Puncture.

See [[Puncture]], [[Impact]] and [[Status Damage]].

## 13. Shared Duration & Independent Secondary Timer

Each ownership context has one shared primary timer for all active physical and magical Slash stacks, and a separate shared secondary timer for all stored secondary Slash stacks. Neither pool uses an individual expiration timer per ordinary stack.

### Successful Applications

For each eligible timer: **Resulting Duration = max(Current Remaining Duration, Incoming Duration)**.

- While primary is incomplete, successful applications fill and refresh primary only, including the application that completes it.
- Subsequent successful applications reaching overflow refresh both eligible timers, including equal or weaker applications and those discarded after secondary comparison.
- Secondary refreshing resumes only once primary is full and another successful application reaches overflow.
- If primary is consumed by a combination, secondary retains its independent remaining duration and continues decaying even as primary rebuilds.
- Refreshing and replacement do not change a completed pool's completion timestamp or restart its existing active DoT tick schedule.

### Failed Applications

Failed or prevented applications refresh neither timer.

### Independent Ownership Contexts

Independent players and parties possess independent primary and secondary Slash durations. One context cannot ordinarily refresh another context's pools. Combination-specific duration interactions are separate.

See [[Status Duration]] and [[Status Ownership]].

## 14. Natural Stack Decay

Each pool decays gradually through its own timer and FIFO rather than losing all stacks simultaneously.

### Decay Procedure

When the applicable shared expiration timer ends:

1. Remove the oldest remaining stack in that pool.
2. Preserve remaining individual properties and attribution.
3. Restart the applicable decay timer if stacks remain.
4. End that pool's timer if no stacks remain.

The final decay interval remains subject to numerical balancing.

### Laceration Decay

When ordinary Laceration naturally decays, remove its oldest primary stack. Laceration reverts to Slash (5), preserving the five remaining primary records. Discard its entire secondary pool. Primary eligibility for Slash combinations ends until primary completion is restored. Natural Laceration decay does not itself trigger World Stabilization.

### Secondary Decay

Secondary decay removes its oldest stack using the original application timestamp, including displaced stacks. It does not remove primary stacks or modify primary DoT. Falling below six loses secondary combination eligibility and its completion timestamp. Secondary decay continues independently after intentional primary combination consumption.

### Restoring Laceration

Applying an eligible sixth primary Slash stack immediately restores Laceration and records a new completion timestamp. Evaluate applicable combination eligibility. Rebuilding primary does not replenish or refresh surviving secondary until a later overflow application.

## 15. Status Lifecycle

### Ascending Progression

Primary: Slash (1–5) → Laceration (6). Subsequent overflow can build secondary Slash (1–6).

### Descending Progression

Primary: Laceration → Slash (5–1) → No active ordinary status. Secondary: completed set (6) → stored incomplete set (5–1) → empty, independently, except for discard on primary threshold loss through natural decay or cleansing.

### General Rules

- There is no separate active ordinary six-stack Slash state or additional Laceration enhancement progression.
- Secondary stacks remain effectless before eligible incorporation.
- Intentional primary combination consumption preserves the secondary pool rather than triggering threshold-loss discard.
- An already completed secondary pool remains eligible while primary is incomplete after consumption.
- Each pool retains its own completion timestamp until completion is lost or consumed; replacement and refresh do not reset it.
- Ordinary progression remains subject to applicable restrictions.
- Individual combinations may incorporate or modify existing Laceration effects.

## 16. Shared DoT Tick Timer

Each independent Slash ownership context possesses its own shared active ordinary DoT tick timer.

### Shared Pool

All active primary physical and magical stacks contribute to the scheduled shared damage event, retaining individual stored DMG. Party members sharing the primary pool share its tick schedule. Independent ownership contexts maintain separate schedules. Secondary stacks contribute no ordinary DMG and have no ordinary damage tick schedule.

### Initial Tick

The first DoT tick occurs after the first applicable tick interval. The initial Slash stack does not immediately deal Slash DoT DMG.

### Additional Applications

Newly retained primary stacks contribute to the next scheduled shared tick regardless of age. Stacks moved to secondary cease contributing to ordinary ticks. Incorporated combination damage follows its individual combination schedule, not the ordinary secondary timer.

## 17. DoT Tick Timing

The shared active tick schedule is not reset by additional ordinary Slash applications, individual stack replacement, duration refreshing, transformation into Laceration, reversion to Slash or partial cleansing.

### Simultaneous Application & Expiration

Applicable same-tick status applications resolve according to universal processing order. If a scheduled damage tick and natural stack decay coincide, the scheduled damage tick resolves before the oldest stack is removed. Eligible refreshing takes priority over natural expiration as established in [[Status Duration]].

### Continuous Damage

Each retained active stack contributes its stored base DMG per tick while active. Slash DMG is not distributed across a predetermined total duration. Extending an active stack's lifetime can increase total DMG. Secondary storage itself contributes no DMG. Exact tick interval remains undecided.

See [[Status Duration]] and [[Status Damage]].

## 18. Aggregated DMG Resolution

### Damage Category Separation

During a scheduled Slash damage event, active primary physical and magical contributions are aggregated separately using applicable stored offensive values, critical properties, Damage Category, target-side Vulnerability, Slash DMG Resistance and other target-side modifiers.

### DEF Resolution

Ordinary Slash currently ignores corresponding DEF. If complete penetration is modified in future, corresponding flat DEF follows universal aggregated DMG calculation rather than applying independently to each stack.

### Ownership Separation

Independent Slash contexts resolve their respective damage events independently. Secondary stacks are excluded from ordinary aggregation. Incorporated combination components follow their own rules.

See [[Status Damage]].

## 19. Individual DMG Attribution

- Each stack retains its original contributor.
- Actual Slash DMG is attributed according to individual offensive contributions; shared mitigation follows universal proportional attribution.
- Replacing an active stack attributes its new contribution to the incoming contributor. A displaced stack stored in secondary keeps its own original attribution for later incorporation.
- Previously earned DMG attribution remains unchanged.

### Aggro

Actual Slash DMG generates aggro for its respective contributors according to general mechanics. Applying a Slash stack does not independently generate additional status application aggro.

### Participation

Applicable Slash DMG contributes to combat participation. Historical participation survives expiration, replacement and cleansing. Successful application credit and stored DMG attribution are distinct; secondary storage does not itself deal damage.

See [[Status Ownership]], [[Status Damage]], [[Targeting and Aggro]] and [[Participation and Loot]].

## 20. Multiplayer Ownership

### Solo Players

Independent solo players ordinarily maintain independent primary and secondary Slash pools.

### Parties

Members of the same party contribute to shared primary and secondary Slash pools against the affected entity. Each layer has a shared six-stack limit; physical and magical contributions compete together within that layer. Eligible applications refresh the appropriate shared timers. Individual properties and attribution remain preserved.

### Independent Parties

Independent parties maintain separate Slash pools and do not ordinarily replace or refresh another party's ordinary stacks.

### Party Changes

Joining, leaving, merging and disbanding follow [[Status Ownership]]. Existing Slash contributions do not automatically disappear or transfer when original contributors change contexts. The detailed integration of secondary pool merging, completion timestamps and tick schedules remains unresolved; do not assume automatic addition of counts, free overflow or timer resets. Viral attachment and detachment follow [[Viral Wounds]] and are not ordinary pool ownership rules.

### Companions

Companion-generated Slash follows applicable owner-based contribution and attribution rules.

## 21. Resistance & Immunity

### Status Chance Resistance

Slash follows ordinary Status Chance Resistance. Explicitly guaranteed applications bypass ordinary Status Chance Resistance but remain subject to application restrictions.

### Slash DMG Resistance

Slash DMG Resistance is independent of Status Chance Resistance and calculated dynamically during each active damage tick. At 100% resistance no applicable Slash DMG occurs. Resistance exceeding 100% does not convert damage into healing.

### Application Immunity

Slash Application Immunity prevents corresponding applications from succeeding, including accumulation and timer refreshing in either pool.

### DMG Immunity

Slash DMG Immunity prevents applicable DMG without inherently preventing stack accumulation.

### Complete DMG Resistance

An enemy with complete Slash DMG Resistance can still accumulate primary and secondary stacks, reach Laceration, retain stored offensive values and participate in eligible Slash combinations. This remains subject to testing. Individual combinations determine inherited resistance and immunity interactions.

### Duration Resistance

Slash follows the provisional physical status rule of ignoring resistance-based duration adjustments.

See [[Status Resistance]] and [[Status Duration]].

## 22. Cleansing

### Ordinary Slash Cleansing

Ordinary physical cleansing affects both primary and secondary Slash pools according to applicable cleansing scope. Limited ordinary removal follows FIFO within each applicable pool. Surviving stacks preserve stored offensive values, critical properties, Damage Category, original timestamps, attribution, remaining eligible timer and any existing active DoT tick schedule. Cleansing does not refresh timers.

### Laceration Cleansing

Removing any primary Laceration stack reduces primary below completion. Laceration reverts to ordinary Slash, and its remaining secondary pool is discarded. Surviving primary stacks retain their original properties. Secondary-only threshold loss does not by itself remove Laceration. Ordinary Slash cleansing does not remove Slash records already incorporated into Viral Wounds.

### Complete Slash Cleansing

Complete ordinary Slash cleansing removes both ordinary pools and their associated timers. Combination cleansing is a separate mechanic, governed by Section 30 and individual combination notes.

### Ownership Contexts

Enemy-targeted limited cleansing follows universal independent-pool cleansing rules. Exact limited-cleanse count allocation follows the particular cleansing effect and [[Status Cleansing]]; this note establishes no new numerical formula.

## 23. Recursive Status Applications

Ordinary Slash and Laceration DoT ticks do not perform additional ordinary Status Chance rolls. They do not inherently apply more Slash or other fundamental statuses, trigger additional ordinary on-hit effects, generate Stability refunds or generate lifesteal. Explicitly established specialized or experimental mechanics may introduce exceptions.

The existing Experimental Arcade concept follows its individually established rules; see [[Status]] until its experimental information is consolidated.

See [[Status Application]] and [[Status Damage]].

## 24. Healing & Invulnerability

### Healing

Ordinary healing does not remove or modify Slash stacks. Healing abilities with explicit cleansing remove stacks according to their cleansing mechanics.

### Invulnerability

Slash continues its ordinary active tick schedule while applicable DMG is prevented. Stored properties remain preserved; both pools continue ordinary duration and decay. Invulnerability does not inherently suspend timers.

## 25. Contributor Absence & Enemy Transformation

### Contributor Absence

Existing Slash contributions remain active when their originating contributor dies, disconnects, leaves the affected area or changes parties. Stored offensive properties and original attribution remain preserved. Applicable ownership and duration rules govern both pools.

### Enemy Transformation

Transformation without actual death does not inherently remove existing Slash stacks. Individual enemy mechanics may establish exceptions.

See [[Status Ownership]], [[Status Duration]] and [[Status Damage]].

## 26. Stability Barriers

Slash and Laceration do not inherently bypass Stability Barriers.

- Applicable Slash DMG damages Stability Barriers before affecting HP.
- Corresponding DEF penetration does not imply Barrier penetration.
- Applicable Stability Barrier DMG contributes to participation.
- Existing Slash stacks remain active while the enemy possesses a Barrier.
- Secondary stacks independently provide no ordinary Barrier damage.

Detailed Barrier DEF, mitigation and overflow interactions remain subject to the general Stability Barrier system.

See [[Stability Barrier System]] and [[Status Damage]].

## 27. Slash Status Combinations

An incomplete primary or secondary Slash pool cannot independently meet the six-stack combination requirement. A completed primary Laceration or completed secondary Slash set can qualify.

### Existing Combinations

| Elemental Partner | Combination |
|---|---|
| [[Fire]] | [[Cauterization]] |
| [[Ice]] | [[Frozen Wounds]] |
| [[Lightning]] | [[Conductive Wounds]] |
| [[Poison]] | [[Viral Wounds]] |

### General Requirements

- An eligible completed Slash set and compatible elemental requirement must be available in the same eligible ownership context.
- Solo players and parties can activate combinations. One player or multiple party members may supply constituent statuses.
- Eligibility is evaluated automatically after successful originating applications and other relevant eligibility-changing events.
- Applicable ownership, participation, immunity and World Stabilization restrictions must permit activation.
- Both physical pools qualify independently. If both are eligible for the same combination, use primary first; intentional primary consumption preserves secondary.
- A completed secondary set that survives primary consumption can be used without rebuilding primary to six first. Consuming secondary does not consume or weaken the primary pool.
- Process eligible new combinations and genuine progression first (equal priority), maintenance second, ordinary sixth-stack payoffs last. Elemental and physical combinations have equal priority within a tier. Competing eligible partner sets use oldest completion timestamp; exact ties are random.
- Resolve sequentially and reevaluate after each activation. A completed set cannot be consumed twice. Blocked candidates do not consume their prepared sets merely because activation is blocked.
- Immediately reevaluate prepared combinations when applicable World Stabilization or blocking active combinations expire, if all other requirements still hold.

### Terminology

These remain Slash combinations even when the contributing set comes from secondary storage rather than active Laceration.

See [[Status Combinations]], [[Status Stacking]] and [[World Stabilization]].

## 28. Slash Combination Ownership

Slash combinations follow the revised shared physical combination framework and their explicit individual mechanics. Distinguish ordinary ownership-context-specific accumulation from enemy-wide retained combination state, stored contributor attribution and participation.

### Enemy-Wide Instances and Ownership Limits

Do not treat legacy exclusive ownership transfer, once-per-party contribution, or coexistence of different active Slash combinations as universal defaults. The revised shared physical combination rules and individual notes govern eligibility and concurrent effects. Applicable ownership or active-family restrictions must still be checked before activation. Individual progression and maintenance exceptions remain valid.

### Individual Contribution

Eligible contributions may provide combination progression, maintenance, retained constituent improvement, participation credit and individually established contributor benefits. Refreshing or complete replacement occurs only where the individual combination permits it. Actual DMG attribution remains separate from participation credit.

[[Viral Wounds]] is a unified enemy-wide combination with one attached Viral Stack per eligible solo/group identity, detached stacks and a maximum of four total Viral Stacks. Its explicit maintenance and replacement rules govern repeated eligible activations. Ordinary primary and secondary Slash pools do not themselves become attached or detached Viral Stacks.

See [[Status Combinations]] and [[Status Ownership]].

## 29. Laceration Incorporation Into Combinations

### Individual Combination Properties

Each combination determines whether Slash DoT is preserved, converted or incorporated, how stored Slash values contribute to DMG, duration, replacement or improvement behavior, specialized progression, additional application interactions, expiration, lingering phases and individual exceptions.

### Primary and Secondary Consumption

When both sets qualify for the same combination, consume primary first. Its active Slash effects are incorporated according to the combination; its secondary pool remains effectless with unchanged records and independent timer. If secondary is selected, consume only that contributing set and leave the primary pool and active ordinary DoT unaffected. Secondary does not independently supply ordinary DoT before incorporation.

Example: primary 6, secondary 6, Poison 6. An eligible Viral Wounds activation uses primary 6 and Poison 6. Primary becomes empty, secondary remains 6. After rebuilding primary to 2 and completing Poison again, an eligible further Viral activation may use secondary 6 without consuming primary 2, provided all Viral-specific restrictions and priority rules permit it.

### Remembered Constituent Stacks

Preserve sufficient original constituent records for individual combination damage, improvement, attribution and possible cleansing reconstruction, including combinations converting Slash into immediate burst damage. These are distinct from independently accumulated primary and secondary pools. Do not duplicate stored records as additional ordinary damaging stacks merely because a combination preserves Slash effects.

See [[Status Combinations]], [[Status Cleansing]] and [[Viral Wounds]].

## 30. Slash Combination Cleansing

Use the revised shared physical combination cleansing framework and individual combination rules rather than the older exclusive-owner FIFO restoration procedure.

### Constituent Reconstruction

For combinations using proportional reconstruction, reconstruct ordinary constituent contributions for their respective contributing groups from currently retained values: 50% of each group's applicable retained constituent value divided over three ordinary stacks per contributed constituent, with strongest-three comparison where applicable. Preserve appropriate stored properties, category and attribution according to the individual reconstruction rules. Do not invent conversion formulas for specialized stored values. Individually established exceptions take precedence.

### Independently Accumulated Slash

Compare eligible reconstructed records with independently accumulated ordinary records according to the applicable reconstruction rule, not by adding free stacks above the specified reconstructed count. Reconstruction and ordinary two-layer cleansing must be reconciled in [[Status Cleansing]]; the review does not establish an additional secondary reconstruction or redistribution formula. Where cleansing causes primary to fall below six, discard remaining secondary. Resulting reconstructed ordinary stacks do not retain Laceration or combination-specific bonuses and receive their applicable ordinary duration.

### Viral Wounds Exception

Partial Viral cleansing removes Viral Stacks through FIFO, not incorporated Slash or Poison records. Incorporated pools remain until the final Viral Stack is removed. Full Viral cleansing removes the incorporated sets without restoring either constituent to ordinary or secondary pools. Ordinary Slash cleansing does not cleanse the incorporated Viral Slash set. See [[Viral Wounds]].

### Complete Entity Cleansing

Complete entity cleansing also removes reconstructed ordinary constituent stacks and both ordinary Slash pools within its scope.

### World Stabilization

Combination cleansing does not trigger a new Slash Stabilization restriction. Existing stabilization remains unaffected. Individual combination-specific rules remain applicable.

See [[Status Cleansing]] and [[World Stabilization]].

## 31. Slash Stabilization

Slash Stabilization restricts applicable Slash combination activation. Follow the revised enemy-wide/shared physical framework and individual combination exceptions in [[World Stabilization]], rather than treating legacy personal and party-wide restrictions as universal.

### Ordinary Accumulation During Stabilization

Where stabilization restricts combination activation rather than ordinary application, Slash can accumulate primary stacks, reach Laceration, enter secondary overflow and refresh eligible timers. Secondary remains effectless. Existing prepared sets are not consumed solely because activation is blocked and continue ordinary decay. If a particular established restriction prevents application itself, it prevents accumulation, replacement and refreshing of both layers; guaranteed applications do not inherently bypass it.

### Automatic Reevaluation

Immediately reevaluate prepared Slash combinations when applicable stabilization expires or a blocking combination ends. No additional application is required if the prepared sets remain complete and otherwise eligible. Resolve priority through the universal hierarchy, including primary-first selection where both pools qualify for the same combination.

### Unaffected Mechanics

A combination-only restriction does not inherently prevent direct Slash DMG, ordinary attacks, abilities, other status applications or ordinary Slash damage. Any individually established application restriction applies only within its actual scope.

### Individual Stabilization Timing

Each combination determines applicable stabilization duration and timing relative to active and lingering phases. Ordinary Laceration decay does not itself trigger stabilization. See [[World Stabilization]] and the individual combination notes.

## 32. Weapon-Specific Interactions

### Adept Scythe

The Adept Scythe possesses additional mastery-based Slash mechanics at Lv 50 and Lv 100. See [[Adept Scythe - Reaping Mastery]].

### Reaping

Reaping remains a weapon-specific enhancement, not Laceration's universal sixth-stack payoff. Applicable mastery enhancements follow their individual rules. Secondary completion does not automatically duplicate weapon-specific active Laceration benefits.

## 33. Visual Representation

### Ordinary Slash

Represent active stack count, remaining shared primary duration, active Slash DoT and physical/magical distribution where applicable. The exact individual Damage Category representation remains undecided.

### Laceration

Display as a single enhanced status icon distinguishable from ordinary Slash, with recognizable entry and exit transitions.

### Secondary Accumulation

Distinguish prepared effectless secondary stacks from active Slash/Laceration so players are not led to believe that up to twelve stacks deal ordinary DoT. Communicate relevant progression and duration through the later status visual design. Hide internal stored offensive values; successful stack improvement should give subtle feedback, such as a glow. No precise secondary icon or layout is finalized here.

### Additional Visual Requirements

Natural decay, partial and complete cleansing, combination activation, constituent reconstruction where applicable and Slash Stabilization require readable feedback.

See [[Status Visuals]].

## 34. DMG Display

### Default Presentation

Physical and magical ordinary Slash DMG display as one combined DMG number by default.

### Optional Presentation

Players can enable separate physical and magical DMG numbers in general combat display settings. The option is always accessible and introduced when the two Damage Categories are explained during gameplay.

### Critical Contributions

Accumulated Slash DoT does not highlight individual critical stack contributions separately.

### Mechanical Independence

Physical and magical calculations remain independent regardless of display setting. Presentation does not modify stored values, actual calculation, attribution, ownership or critical properties. Secondary storage does not produce ordinary damage numbers. Combination-specific composite display follows [[Status Visuals]] and individual notes.

## 35. Lore

Slash represents accumulating physical or magical wounds. Laceration represents a more severely wounded state after six accumulated active applications. Gradual decay represents the world attempting to stabilize the affected entity; continued Slash applications counteract this stabilization. Reversion to ordinary Slash represents gradual restoration rather than immediate recovery. Ordinary status decay is distinct from explicit World Stabilization restrictions associated with physical combinations. Secondary accumulation represents prepared contributions for subsequent combinations without granting another independent active set of wounds; its precise narrative visualization remains open.

## 36. Current Parameter Overview

| Parameter | Current Value | Classification |
|---|---|---|
| Maximum primary stacks | 6 | Established |
| Maximum secondary stacks | 6 | Established |
| Secondary ordinary DoT | None | Established |
| Enhanced status | Laceration | Established |
| Additional Laceration enhancement stacks | None | Established |
| Additional standalone Laceration effect | None | Current design |
| Base status duration | 5 seconds | Provisional |
| Pool timers | Independent primary and secondary | Established |
| Refresh | Max of eligible remaining and incoming duration | Established |
| Secondary refresh | Successful overflow only | Established |
| Natural decay interval | Undetermined | Balancing |
| Corresponding DEF penetration | 100% | Provisional |
| Base DoT scaling | Undetermined | Balancing |
| DoT tick interval | Undetermined | Balancing |
| Critical application | Independent per stack | Established |
| Individual replacement | Strictly stronger stored offensive DMG, FIFO among equally weak candidates | Established |
| Natural decay | FIFO per pool | Established |
| Limited ordinary cleansing | Both pools; FIFO where applicable | Established |
| Primary threshold loss through decay or cleansing | Discard secondary | Established |
| Primary consumption by combination | Preserve secondary | Established |
| Both physical pools eligible for same combination | Primary first | Established |
| Completed pool timestamp | Preserved during refresh/replacement | Established |

## 37. Special Rules & Exceptions

- Independent critical rolls per applied stack; non-critical originating offensive DMG for base calculation; stored critical properties retained.
- Provisional complete corresponding DEF penetration.
- No additional universal Laceration enhancement or standalone effect for now.
- Gradual primary and secondary FIFO decay with independent timers.
- Secondary contributes no ordinary damage and is replenished/refreshed only through overflow to full primary.
- Primary consumed before secondary when both qualify for the same combination; secondary survives intentional primary consumption but not primary threshold loss through decay or cleansing.
- Combined physical/magical DMG display by default, optional separate numbers.
- Weapon-specific Reaping remains distinct from Laceration.
- Explicit individual combination and weapon exceptions remain authoritative, including Viral Wounds' specialized progression, maintenance, detachment and no-restoration cleansing.

## Remaining Development

### Numerical Balancing

- Exact individual Slash DoT scaling formula, tick interval, final base duration and decay intervals (including secondary).
- Evaluate complete corresponding DEF penetration, persistent powerful stacks, critical contributions and complete Slash DMG Resistance interactions.

See [[Status Balancing]].

### Cross-System Development

- Final Stability Barrier DEF and overflow interactions.
- Individual Slash combination mechanics and reconciliation with revised priority and secondary consumption.
- Remaining ownership-context transition, secondary pool merge, completion timestamp and tick-schedule implementation details.
- Reconcile legacy stabilization descriptions with current individual exceptions; exact restricted-application edge cases.
- Limited-cleansing scope/count allocation and reconstruction interaction with independently accumulated secondary pools, without introducing unapproved formulas.

See [[Status Consolidation]].

### Visual Development

- Ordinary Slash and Laceration icons.
- Physical and magical stack representation; effectless secondary progression and duration.
- Slash and Laceration VFX; natural decay and cleansing feedback.
- Subtle successful improvement feedback without revealing stored offensive DMG.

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

- [[Impact]]
- [[Puncture]]

### Fundamental Elemental Statuses

- [[Fire]]
- [[Ice]]
- [[Lightning]]
- [[Poison]]

### Slash Combinations

- [[Cauterization]]
- [[Frozen Wounds]]
- [[Conductive Wounds]]
- [[Viral Wounds]]

### Related Gameplay Systems

- [[Damage Calculation]]
- [[Critical Hits]]
- [[Stability Barrier System]]
- [[Attack Principles]]
- [[Targeting and Aggro]]
- [[Participation and Loot]]
- [[Party]]
- [[Adept Scythe - Reaping Mastery]]

### Development

- [[Status Consolidation]]
- [[Status Balancing]]
- [[Status Visuals]]
