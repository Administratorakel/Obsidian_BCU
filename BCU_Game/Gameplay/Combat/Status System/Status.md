# Status System

## Design Philosophy

- Reward deliberate status application, weapon specialization, build diversity and cooperation.
- Keep individual statuses useful without combinations and make combinations available to solo players and parties.
- Provide meaningful six-stack progression, enhanced effects and strategic preparation.
- Preserve individual attribution within shared accumulation and enemy-wide effects.
- Connect gradual physical decay and World Stabilization to the world's restoration of disrupted entities.
- Prevent recursive damage generation, excessive scaling and unintended multiplayer exploitation.

This note is the system-level overview. Detailed implementation follows [[Status Application]], [[Status Stacking]], [[Status Duration]], [[Status Damage]], [[Status Ownership]], [[Status Resistance]], [[Status Combinations]], [[Status Cleansing]], [[Status Spreading]], [[World Stabilization]] and the individual status notes. The finalized secondary accumulation, Fracture integration and combination priority review supersedes contradictory older descriptions.

---

## 1. Damage Categories & Damage Types

Damage Category and Damage Type are independent classifications. Physical (PH) DMG ordinarily references physical DEF; magical (MA) DMG references magical DEF. Individual effects can partially or completely penetrate corresponding DEF. Either category can produce physical or elemental Damage Types. Magic is not inherently elemental.

| Physical status | Enhanced state |
|---|---|
| [[Slash]] | Laceration |
| [[Impact]] | Fracture |
| [[Puncture]] | Breach |

| Elemental status | Ordinary sixth-stack payoff |
|---|---|
| [[Fire]] | Combustion |
| [[Ice]] | Freeze |
| [[Lightning]] | Lightning Discharge |
| [[Poison]] | Poisonous Strikes |

Otherworldly statuses: [[Instability]] and [[Coptering]]. They are excluded from ordinary combinations; their compatibility with universal mechanics is individually defined.

Every attack or ability defines its damage composition. For example, physical Fire and magical Slash are valid independent components. See [[Damage Calculation]].

## 2. Individual Status Chances

- Each applicable Damage Type rolls independently per damage instance and enemy.
- Physical and magical components of one Damage Type share its Status Chance roll.
- Multiple different statuses can apply through one hit without a universal limit on the number of types.
- Chance is individually configurable per attack, ability and damage instance.

| Damage Type | PH DMG | MA DMG | Total DMG | Base Status Chance |
|---|---:|---:|---:|---:|
| Impact | 70 | 30 | 100 | 40% |
| Slash | 50 | 0 | 50 | 20% |
| Fire | 10 | 40 | 50 | 10% |
| Total | 130 | 70 | 200 | 70% |

Combined Status Chance is the sum of individual chances, not the probability of at least one successful application.

## 3. Base & Final Status Chance

BC% increases individual base chances proportionally.

**Modified Base Chance = Original Base Chance × (1 + BC Modifier)**

| Type | Original | +50% BC |
|---|---:|---:|
| Impact | 40% | 60% |
| Slash | 20% | 30% |
| Fire | 10% | 15% |
| Total | 70% | 105% |

The proposed FC% implementation adds percentage points to combined chance and distributes them proportionally across types. With +50 percentage points FC applied to the original example, Impact becomes 68.57%, Slash 34.29%, Fire 17.14%, total 120%. Exact FC distribution, BC/FC order, modifier stacking and zero-base interactions remain undecided. Cauterization's established bonus modifies Base Status Chance rather than Final Status Chance or Status Chance Vulnerability. See [[Cauterization]].

## 4. Status Chance Above 100%

Each complete 100% of an individual effective chance guarantees one stack; the remainder is the probability of one additional stack.

| Chance | Guaranteed stacks | Additional chance |
|---|---:|---:|
| 70% | 0 | 70% |
| 100% | 1 | 0% |
| 115% | 1 | 15% |
| 150% | 1 | 50% |
| 200% | 2 | 0% |
| 245% | 2 | 45% |

Combined chance above 100% does not necessarily guarantee an application. Stacks guaranteed by ordinary chance remain subject to ordinary chance resistance, unlike explicitly guaranteed direct applications.

## 5. Physical & Magical Status Applications

Each ordinarily applied stack possesses one Damage Category; ordinary hybrid stacks do not exist. Both categories contribute equally toward shared thresholds. Each successful stack independently determines its category from the relevant Damage Type's pre-mitigation PH/MA distribution. For 70 physical and 30 magical Impact DMG, each Impact stack has a 70% physical and 30% magical probability. Multiple stacks from one hit can differ. Scripted and spread applications may inherit categories according to their originating mechanic. Proportionally attributed reconstructed or spread records require their own representation rules; they do not establish ordinary hybrid applications.

## 6. Party-Shared Status Stack Pools

All seven fundamental statuses use party-shared accumulation against each affected enemy. Independent parties and solo players maintain separate pools. Physical and magical variants share each corresponding pool's capacity. Allied players can collectively complete thresholds, refresh eligible timers and replace retained values under the strength rules. Four Slash stacks from one member and two from another complete Laceration; the same contributions from unrelated players do not.

Stored records preserve applicable original contributor, ownership context, Damage Category, offensive DMG, critical result/multiplier, intrinsic properties, duration information and application timestamp. Later changes to offensive attributes do not recalculate existing records. Shared accumulation never duplicates DMG or grants equal attribution to uninvolved players. Poison propagation can retain proportional attribution.

Physical statuses have distinct primary and secondary pools within each context (Section 7). Elemental completed sets and independent accumulating pools follow their own rules. Party joining, leaving, merging, disbanding and companion contributions follow [[Status Ownership]]; exceptional two-layer pool merging and reconstruction attribution representation remain audit items. Otherworldly ownership is individual. See [[Party]], [[Multiplayer]], [[Companions]], [[Participation and Loot]].

## 7. Maximum Stacks, Strength Replacement & Secondary Accumulation

All seven fundamental statuses build toward six-stack thresholds per ownership context. Elemental statuses retain their individual completed-set and payoff mechanics.

### Universal individual strength comparison

- Compare stored offensive DMG only, including applicable stored critical properties as defined by each status.
- Intrinsic effect strength (flat DEF reduction, Vulnerability, slow strength, etc.) is not a separate comparison priority.
- Identify the weakest eligible retained record; select the oldest through FIFO among equally weak retained candidates.
- Replace only if the incoming stored offensive DMG is strictly higher. Equal or weaker applications do not replace retained values, but successful applications can refresh eligible timers and enter available overflow storage.
- This comparison does not change individual effect formulas or automatically define whole-combination or completed-set replacement metrics.
- New retained records keep their own timestamp and attribution. Displaced records transferred between pools retain their original properties and timestamp.

### Physical accumulation

| Pool | Capacity | Ordinary effects | Combination eligibility |
|---|---:|---|---|
| Primary | 6 | Active | At six |
| Secondary | 6 | None | At six |

1. Fill primary first. The sixth stack completes the primary enhanced state; it does not also create a secondary stack.
2. A further successful application to full primary compares against its weakest record.
3. If strictly stronger, replace the weakest primary record and route the displaced record to secondary.
4. Otherwise route the incoming record itself to secondary.
5. Retain the routed record if secondary has space. If full, replace its weakest only when strictly stronger; otherwise discard it.

One application introduces at most one new ordinary record across both pools. No duplication occurs during displacement. Fracture enhancement is a separate explicit progression exception. Secondary stacks provide no ordinary DoT, DEF reduction, Vulnerability or enhanced effects before incorporation.

Example: primary values 100, 200, 300, 400, 500, 600; incoming 350 replaces 100 and transfers the original 100 to secondary. Incoming 200 then equals the primary minimum and enters secondary without replacing primary. Incoming 80 also enters secondary if space exists.

### Fracture enhancement

Six primary Impact records establish Fracture (0). Every subsequent successful overflow application independently contributes to enhancement and ordinary primary/secondary routing. Enhancement retains up to six additional records, each providing 2.5% corresponding DEF reduction, not another flat reduction. Fill available enhancement slots; at capacity replace only strictly weaker retained enhancement records using the universal comparator. A category change changes the percentage reduction distribution. Secondary does not wait for Fracture (6).

### Completion timestamps

Primary and secondary track completion independently. Refreshing or replacing a still-complete pool does not reset completion time. Losing and regaining completion establishes a new timestamp. Fracture (0) establishes primary completion; further enhancement does not change it. Individual stack application timestamps remain distinct from completion timestamps.

FIFO governs ordinary natural decay and limited cleansing, not automatic replacement by newer stacks. See [[Status Stacking]] and [[Status Cleansing]].

## 8. Status Duration & Decay

Each eligible shared timer uses **max(Current Remaining Duration, Incoming Duration)** when refreshed. Shorter incoming durations cannot shorten retained timers. The provisional general five-second base duration is not a finalized individual physical duration; individual notes govern. Failed or prevented applications refresh nothing. Successful equal/weaker applications refresh eligible timers even when no stored value improves. Fixed effects are not automatically refreshed.

### Physical timers

- Primary and secondary each have an independent shared timer; Fracture enhancement shares primary's timer, not a third timer.
- While primary is incomplete, applications fill and refresh primary only, including the sixth application. Subsequent overflow refreshes both eligible timers, including discarded overflow.
- Natural decay removes oldest eligible records through FIFO and restarts the applicable decay interval if records remain.
- Fracture loses enhancement records first, then underlying primary records.
- Secondary decays independently and has no ordinary active effect.
- Natural decay or cleansing reducing completed primary below six discards the entire remaining secondary pool and its timer.
- Valid primary combination consumption is an exception: surviving secondary retains its timer, records and completion timestamp, remains eligible if full, and is not replenished or refreshed until primary is full and overflow resumes.
- Secondary consumption does not weaken primary or Fracture enhancement.

### Lifecycles

Slash (1–5) → Laceration → Slash (5–1) → none.

Impact (1–5) → Fracture (0–6) → Fracture (6–0) → Impact (5–1) → none.

Puncture (1–5) → Breach → Puncture (5–1) → none.

Elemental and Otherworldly durations, completed-set timers, independent accumulating timers, damage ticks, buffs and combination timers follow individual mechanics. Lightning and Poison may retain completed and accumulating sets independently. Valid simultaneous activation and expiration follow [[Status Duration]] and individual timing rules. Ordinary physical decay is distinct from explicit World Stabilization.

## 9. Status Damage Tick Timer

Damaging DoT pools generally share a tick timer independently of expiration. Each stack retains individual properties; new applications and expiration refreshes do not ordinarily reset tick timing. New stacks participate in the next scheduled tick. Independent pools tick independently; secondary physical records never produce ordinary ticks.

For Slash, the first tick occurs after the first interval; simultaneous tick and expiration resolves damage before removal. Stored base DMG per tick remains constant. A shared tick aggregates damage without duplicating contributor credit. Poison instead has application-triggered HP-based DMG, not ordinary DoT. Instantaneous payoffs and triggered combinations follow individual timing. See [[Slash]], [[Poison]], [[Status Duration]].

## 10. Status Damage Calculation

Stored offensive properties are fixed upon application where applicable. Dynamic target properties include current corresponding DEF, DMG Vulnerability, DMG Resistance and Barrier properties. Converted Damage Types reference final-type resistance without automatically changing Damage Category.

- Slash/Laceration provisionally penetrate corresponding DEF entirely, but not Stability Barriers.
- Poison HP-based DMG references corresponding DEF and applicable resistance and barriers.
- Impact/Fracture percentage reduction applies before flat reduction; percentages reference original positive DEF and do not multiply zero or negative DEF. Flat reduction can produce negative DEF, increasing incoming DMG. Exact negative DEF formula and flat Impact formula remain undecided. No dedicated universal total DEF reduction cap currently exists.
- Puncture/Breach Vulnerability applies after corresponding DEF. Existing DoT dynamically references current Vulnerability. Successful status applications and eligible newly activated effects can affect the triggering hit before final DMG, subject to individual processing rules. Stored offensive values do not recursively increase through their own target-side modifiers.
- Identical debuff sources use strongest applicable aggregation; different sources add within their corresponding reduction/Vulnerability category by default. Physical/magical and percentage/flat categories are evaluated separately. Independent parties may benefit from the same effective debuff without combining ordinary pools.
- HP-based DMG may scale through stored values with diminishing returns and applicable critical multipliers. It does not automatically bypass defense, resistance or barriers.

See [[Status Damage]], [[Damage Calculation]], [[Impact]], [[Puncture]].

## 11. Critical Status Damage

Damaging statuses may critically strike. Store applicable critical properties per record; ordinary DoT ticks do not repeatedly reroll. Refreshing duration preserves critical properties. Do not apply Critical DMG twice. Baseline Critical Chance is intended to remain relatively low.

Slash rolls independently per stack and enemy at application, using non-critical pre-mitigation triggering DMG for base DoT; its stored multiplier persists. Impact's actual flat and percentage DEF reductions are not increased by critical strikes. Puncture's fixed Vulnerability is not increased by critical strikes. Stored offensive comparison values nevertheless include applicable stored critical properties as individually defined. Poison HP-based DMG may provisionally use critical multipliers; exact application-triggered roll behavior remains undecided. Other elemental and newly generated combination critical mechanics follow individual notes. See [[Critical Hits]].

## 12. Status Resistance & Vulnerability

DEF, Status Chance Resistance and Status DMG Resistance are separate. Chance resistance affects probability, not inherently potency, duration, damage or stack capacity. General chance resistance is intended mainly for elites/bosses; individual chance resistance overrides general resistance for that status and is shared by its PH/MA variants. Negative resistance remains a proposed representation of innate vulnerability.

| Illustrative enemy | General | Fire | Ice | Impact |
|---|---:|---:|---:|---:|
| Wolf | 0% | — | — | — |
| Fire Elemental | 0% | 80% | −25% | — |
| Stone Golem | 20% | — | — | 60% |
| Boss | 40% | — | — | — |

**Effective Status Chance = Final Status Chance × (1 − Resistance + Vulnerability)**

For 50% final chance, resistance/vulnerability of 30%/0% gives 35%; 30%/20% gives 45%; 30%/50% gives 60%; 0%/50% gives 75%. Chance Vulnerability is distinct from DMG Vulnerability.

Status DMG Resistance is dynamic and does not inherently prevent applications. 100% Slash DMG Resistance prevents Slash damage but not progression or combinations; excess resistance does not heal. Poison spreading bypasses chance resistance, not DMG resistance, and uses recipient defenses. Application Immunity prevents corresponding applications; Effect Immunity suppresses effects without necessarily removing stored records; DMG Immunity prevents damage. No additional universal elemental resistance layer is established. See [[Status Resistance]].

## 13. Guaranteed Status Applications

Explicitly guaranteed direct applications bypass ordinary chance rolls, BC/FC modifiers, chance resistance and chance Vulnerability. They apply the defined number, do not gain extra stacks through chance bonuses, and may coexist with a separate ordinary chance roll. They remain subject to applicable application immunity and explicit restrictions, ordinary ownership, routing and thresholds. Guaranteed applications are not necessarily attack hits and do not inherently bypass damage resistance or combination restrictions.

Weapon mechanics (including intended Shooting Morningstar Impact applications), scripted combination applications, Fire/Burn mechanics and Poison spreading use individually defined properties. Poison spreading applies three guaranteed stacks per eligible receiving enemy, fresh duration and proportional attribution. See [[Status Application]], [[Poison]].

## 14. Independent Status Rolls

Roll separately per damage instance, Damage Type and affected enemy. Multi-hit attacks can assign different chances per hit. AoE recipients independently receive different stacks and Slash critical outcomes. Activation frequency may be per stack, hit, threshold, completed set, tick or scripted event. Three Poison stacks from one hit do not produce three separate application-triggered HP damage events; eligible additional damage occurs once per hit. Blocked, missed and dodged attacks do not apply ordinary contributing stacks; successful unblocked zero-damage hits can apply where otherwise eligible. Resolve same-hit successful applications before competing combination selection, subject to individual event sequences.

## 15. Status Damage Restrictions

Ordinary status damage does not automatically roll further statuses or trigger direct-hit effects such as Life Steal or Stability recovery. Explicit scripted applications and propagation are exceptions, not general recursive rolls. Existing contributions persist after contributor death, disconnect or departure according to ownership/duration rules; individual buffs follow their own rules. Ordinary healing does not cleanse; invulnerability prevents applicable damage without inherently pausing timers. Enemy death ends its active effects and resolves explicit death triggers such as Poison spreading. Transformation without death ordinarily preserves applicable records and timers unless explicitly overridden. See [[Status Application]], [[Status Spreading]], [[Status Duration]].

## 16. Stability Barrier Interactions

- DEF penetration is not Barrier penetration. Barrier protection is required only against effects that would otherwise affect the entity. Barrier costs for damage and interruption follow [[Stability Barrier System]].
- Slash/Laceration damage barriers before HP.
- Breach adds applicable Barrier-specific DMG for all eligible attackers regardless of weapon/category or further Puncture application. Additional Barrier-specific DMG cannot overflow into HP; ordinary components follow general rules. Exact bonus, attribution and independent Barrier DEF interactions remain open.
- Lightning interruption may consume Barrier capacity; an interruption already prevented by resistance requires no Barrier protection. Barrier destruction does not inherently trigger unrelated effects.
- Poison HP-based DMG does not inherently bypass barriers; shielded enemies can still receive spreading stacks.
- Viral vulnerability amplifies applicable HP DMG, not Barrier DMG. Incorporated effects retain individual Barrier interactions; exact HP overflow order is deferred to general damage calculation.

See [[Stability Barrier]], [[Status Damage]], individual combinations.

## 17. Multiplayer Ownership, Contribution & Aggro

Ordinary pools belong to independent parties or solo players. Retained records preserve original contributor, category, offense and critical properties. Status DMG contributes to aggro according to actual damage attribution; non-damaging applications do not inherently generate extra aggro. A shared tick of 80 from A and 20 from B deals 100 total, crediting A 80 and B 20, not 100 each.

Elemental combinations remain context-specific. Physical combinations are shared enemy-wide conditions rather than exclusively owned packages. Distinguish shared condition, retained constituent attribution, participation credit and individual benefit eligibility. Do not divide damage equally by default or duplicate damage per participating group. Previous credit is not undone by replacement, cleansing or expiration. Individual combinations define attribution and eligible buffs; the exact numerical participation weighting remains open.

Poison spreading preserves proportional individual attribution, including multiple contributors in spread records; contributor count does not multiply stack count. Poisonous Strikes benefits every contributor to its completed set, not uninvolved party members; eligibility is recalculated on replacement. Other personal effects follow individual notes. Viral vulnerability-amplified damage is attributed to the attacker dealing it, not to the Viral Stack owner merely for supplying the modifier.

See [[Status Ownership]], [[Participation and Loot]], [[Targeting and Aggro]], [[Party]], [[Multiplayer]].

## 18. Status Combination System

All eighteen ordinary combinations are available to solo players and parties. Required constituents must be independently prepared within the same eligible context; one player can supply both. No minimum number of distinct contributors is required. Physical+physical and Otherworldly combinations are excluded. Elemental combinations follow individual requirements.

### Physical requirements and routing

A complete primary physical set (Laceration, Fracture (0–6), Breach) or a complete effectless secondary set can satisfy a compatible physical combination. Fracture enhancement is not required. Primary takes consumption priority when both sets qualify for the same combination. Consume/incorporate primary and its current Fracture enhancement as applicable; preserve secondary, its timer and completion timestamp. Secondary consumption leaves primary and enhancement unaffected. A completed secondary surviving primary consumption remains independently eligible while primary rebuilds. No set may be consumed twice.

### Universal priority

| Tier | Resolution |
|---:|---|
| 1 | New combinations and genuine combination progression, equal priority |
| 2 | Maintenance, eligible refreshing or retained-value improvement without genuine progression |
| 3 | Ordinary sixth-stack payoffs |

Elemental and physical candidates have equal priority within a tier. When competing for the same completed set, the oldest eligible completed partner set wins by FIFO completion timestamp. Genuinely simultaneous equal-priority, equal-timestamp candidates are selected randomly, not by stored DMG or fixed status order. Apply primary-first selection when both physical pools qualify for the same combination. Across competing Viral progression opportunities, use required-set completion eligibility FIFO, random exact ties.

Evaluate all relevant viable candidates. Resolve sequentially and reevaluate after each activation against the current state; do not consume a completed set twice. Blocked candidates do not consume prepared sets solely because blocked. Resolve eligible combinations before ordinary sixth-stack payoffs. A further application is not required when an applicable stabilization restriction or blocking combination expires. Reevaluate after the complete cleansing event, not during intermediate restoration.

### Enemy-wide physical family limits

One active Slash combination, one Impact combination and one Puncture combination can coexist per enemy, subject to individual restrictions. Different groups cannot bypass this limit by activating different combinations from the same family. Elemental combinations remain independently maintained by their eligible contexts. Shared physical conditions can accept eligible contributions according to individual mechanics, not automatic whole-package replacement, exclusive ownership transfer or once-per-party participation. Individual fixed-duration effects do not automatically refresh on contributions.

### World Stabilization

Independent enemy-wide Slash, Impact and Puncture restrictions block activation of the corresponding family for all groups and solo players. Default five seconds is provisional; individual duration and trigger timing govern. Natural expiration or explicitly established trigger starts stabilization; cleansing and ordinary constituent improvements do not. Ordinary accumulation, overflow, enhanced progression and eligible duration refreshing remain possible. Other families and elemental combinations are not inherently blocked. Existing stabilization cannot be cleansed or modified by ordinary resistance/duration bonuses; party changes do not bypass it. Overlap uses the longest remaining restriction, not additive durations. Inherited effects and lingering phases follow individual rules. See [[World Stabilization]].

### Cleansing

Ordinary limited cleansing uses FIFO and affects both primary and secondary physical pools according to applicable scope. Fracture enhancement is removed first through FIFO, then primary once enhancement reaches zero; secondary is also affected. Loss of primary completion through cleansing discards remaining secondary. Surviving pools retain their remaining timers, properties and applicable tick schedules. Complete ordinary physical cleansing removes both pools and enhancement. Exact limited-cleanse allocation follows [[Status Cleansing]] and individual effects; no new numerical formula is established.

Physical combination cleansing generally uses proportional constituent reconstruction: for each contributing group and each currently retained constituent, retain 50% of its applicable stored value divided evenly over three ordinary reconstructed stacks; preserve proportional category, critical properties and attribution as applicable. Compare eligible reconstructed and independent ordinary stacks, retaining the strongest three where applicable. Apply ordinary default durations. No restoration of enhanced states or completed effects merely through reconstruction. Do not reconstruct from actual damage or historical rejected/replaced contributions. Specialized conversion, mixed-category representation and secondary interaction remain subject to audit. Full Viral cleansing is an explicit no-restoration exception. Complete entity cleansing removes restored records too. Cleansing does not trigger or remove World Stabilization.

### Individual mechanics

Each combination defines damage, scaling, critical behavior, duration, progression, consumption, preservation, conversion, additional applications, expiration, death triggers, spreading, buffs, attribution and Barrier interactions. Physical and magical components preserve categories unless explicitly converted. No extra ordinary category roll or chance roll solely for combination activation. Natural synergies (DEF reduction, Vulnerability, increased application frequency) are not actual combinations. See [[Status Combinations]].

## 19. Physical Status Overview

### Slash / Laceration

Accumulating DoT with independently calculated offensive values and critical rolls; provisionally complete corresponding DEF penetration. Six active primary records establish Laceration without additional standalone enhanced effects or enhancement stacks. Shared tick and individual attribution persist. Secondary is effectless until eligible incorporation. Gradual FIFO decay and ordinary cleansing apply. See [[Slash]].

### Impact / Fracture

Flat corresponding DEF reduction is calculated from non-critical pre-mitigation offensive DMG and original corresponding DEF: greater offense increases reduction, greater original DEF weakens otherwise identical applications. Exact formula remains undecided. Stored flat effects are distinct from the universal offensive-DMG replacement comparator. Six primary records establish Fracture (0), preserving their flat reductions and granting 10% physical and 10% magical DEF reduction. Independent enhancement records add 2.5% corresponding percentage reduction each, up to six total. Maximum derived percentage for one category is 25% (other category retains 10%). Enhancement and secondary overflow progress simultaneously after primary completion; no additional flat reduction from enhancement. Enhancement shares primary timer; enhancement-first FIFO decay/cleansing precedes primary removal. Fracture (0) → Impact (5) through decay removes default percentages and discards remaining secondary. Primary combination consumption incorporates current enhancement according to individual mechanics. No dedicated total DEF reduction cap. See [[Impact]].

### Puncture / Breach

Each active primary stack provides fixed 2.5% corresponding Vulnerability regardless of offense or critical properties; maximum 15% in one category per ordinary pool. Six primary records establish Breach, preserving Vulnerability and adding applicable Barrier-specific DMG that cannot overflow into HP. No additional enhancement progression. Strict offensive-DMG replacement can alter category distribution. Secondary provides no ordinary Vulnerability or Barrier bonus. FIFO decay or cleansing below six removes Breach. See [[Puncture]].

## 20. Elemental Status Overview

Individual notes govern exact formulas, thresholds, timers, completed-set behavior and exceptions. The following preserves the system-level design baseline; more recent individual decisions take precedence over older summaries.

### Fire

Three stacks apply Burn with its own internal timer; six trigger Combustion unless a combination takes priority. Ordinary Combustion consumes Fire stacks and can apply Burn to affected enemies. See [[Fire]] for application, duration, cleansing and combination interactions.

### Ice

Three stacks apply Slow; six trigger Freeze unless a combination takes priority. Freeze provides control and applicable critical Vulnerability. Detailed slow distribution, resistance, duration, extension, cleansing and beneficiary rules follow [[Ice]] and individual combinations.

### Lightning

Three stacks trigger interruption; six trigger Lightning Discharge unless a combination takes priority. Discharge provides stronger interruption and applicable Attack Speed/Animation Speed buffs. Completed and independently accumulating sets can coexist; completed-set timers are not ordinarily extended by applications. Newly completed set replacement and buff behavior follow [[Lightning]] and [[Status Stacking]]; repeated buffs do not automatically stack strength. Consumption does not inherently remove independently granted buffs. Completed-set cleansing and independent accumulating losses follow individual rules. Barriers protect against applicable interruption.

### Poison

Progressive infection, application-triggered maximum HP DMG and death spreading; no conventional DoT. One eligible additional HP damage event per successful Poison-applying hit, regardless of stack count; no dedicated internal cooldown.

| Stacks | Base maximum HP DMG |
|---:|---:|
| 1–2 | 0% |
| 3 | 0.125% |
| 4 | 0.250% |
| 5 | 0.375% |
| 6 | 0.500% |

Stored offensive Poison DMG increases the HP percentage through diminishing returns, not an extra flat component. Marginal efficiency approaches zero; exact formula and limits undecided.

**Additional Poison DMG = Target Maximum HP × Effective Poison HP DMG Percentage**

Poisonous Strikes activates at six unless a combination takes priority; fixed five seconds, not extended through ordinary attacks or applications. References the active completed set only. Contributors qualify, uninvolved members do not automatically benefit. Separate accumulating set and timer may coexist. Completed-set replacement follows [[Poison]] and applicable [[Status Stacking]] rules, rather than assuming ordinary individual replacement governs all completed sets. Expiration removes the completed set independently. Poisonous Strikes' individually documented cleansing exception reduces the completed set to three through FIFO; integration with independent accumulation remains unresolved and must be reconciled with provisional indivisible completed-set cleansing.

Death spreading: maximum three closest eligible enemies within a radius still to be determined; three guaranteed stacks per recipient; skip enemies already possessing six relevant stacks under individual eligibility rules. Fresh duration; bypass chance resistance. Each recipient inherits half the completed set's stored Poison DMG, each spread stack one-sixth of total. Preserve proportional attribution; contributors can qualify for Poisonous Strikes. Independent ordinary contexts resolve separately. Use receiving enemy HP, DEF, resistance and barriers. Shielded recipients remain eligible. Viral Wounds instead references its one shared currently incorporated six-stack Poison set, without duplication per Viral Stack. See [[Poison]], [[Status Spreading]], [[Viral Wounds]].

## 21. Status Combination Overview

| Elemental pair | Combination |
|---|---|
| Fire + Ice | [[Cold Combustion]] |
| Fire + Lightning | [[Arc Combustion]] |
| Fire + Poison | [[Toxic Combustion]] |
| Ice + Lightning | [[Shattering Voltage]] |
| Ice + Poison | [[Venomous Stasis]] |
| Lightning + Poison | [[Synaptic Overload]] |

| Physical family | Fire | Ice | Lightning | Poison |
|---|---|---|---|---|
| Slash | [[Cauterization]] | [[Frozen Wounds]] | [[Conductive Wounds]] | [[Viral Wounds]] |
| Impact | [[Thermal Fracture]] | [[Shatter]] | [[Disruption]] | [[Corrosion]] |
| Puncture | [[Internal Combustion]] | [[Frost Penetration]] | [[Short Circuit]] | [[Toxic Infiltration]] |

Slash combinations manipulate wounds and DoT; Impact combinations defensive structures; Puncture combinations openings, Vulnerability and barriers. Poison combinations preserve infection/spreading identity rather than relying on superseded conventional Poison DoT. Individual notes, not older proposed effect summaries, govern actual mechanics.

### Revised Slash combination framework

- Cauterization: shared condition with retained Fire/Slash values, initial burst and Base Status Chance bonus; constituent improvements follow its note, not automatic repeated burst or refresh.
- Frozen Wounds: Frozen Phase and enhanced DoT phase; transition is not natural expiration of the whole condition.
- Conductive Wounds: preserved Laceration and electrical propagation; additional Propagation Chance scaling references Slash, not Lightning Charge; exact chain rules are individual.
- Viral Wounds: one shared six-Slash and six-Poison incorporated set; up to four Viral Stacks provisionally, each +12.5% applicable HP DMG Vulnerability (50% total). Five-second shared attached timer; detached stacks expire independently. One attached stack per eligible group/solo identity; group dissolution or solo joining a party detaches irreversibly. Successful activations consume completed Slash/Poison sets and retain strongest individual incorporated values. Initial activation, new attached stacks and eligible detached replacement are progression; refresh, own attached strength improvement and shared constituent improvement without a new stack are maintenance. Strict strength required for detached replacement; weakest overall must be detached, ties prefer detached then FIFO. All detached with failed replacement is ineligible; no consumption. No combination-specific cooldown. Partial FIFO Viral cleansing removes stack Vulnerability and registration but preserves shared sets; full cleansing removes everything without constituent restoration. See [[Viral Wounds]] for full eligibility, attribution, duration and Barrier rules.

## 22. Frozen Wounds & Freeze Interaction

Frozen Wounds' own applicable critical Vulnerability replaces ordinary Freeze critical bonus rather than stacking Critical Chance or Critical DMG bonuses. Its associated Freeze and phase behavior follow [[Frozen Wounds]] and [[Ice]]; unrelated effects do not automatically maintain its Frozen Phase. Individual values and remaining numerical balancing follow the current notes. Natural expiration of the enhanced DoT phase, not the phase transition, establishes its applicable enemy-wide Slash Stabilization.

## 23. Status Visibility & Combat Display

Solo players see their own ordinary accumulation and relevant effects; party members see shared counts, thresholds and eligible opportunities. Outside parties, show relevant status visuals and payoff effects rather than every independent ordinary stack count. Enemy-wide combinations and stabilization are shared conditions visible as appropriate to all affected combatants. Distinguish primary active progression and secondary preparation without implying secondary stacks deal ordinary effects. Laceration and Breach are single enhanced effects; Fracture displays enhancement count (0–6), not six underlying flat records. Puncture uses grayish PH and pinkish MA stack representation. Stored offensive values remain hidden where established; Viral improvements communicate through a brief glow or similar feedback, with attached/detached timers and total stacks distinguishable as appropriate.

Elemental UI should distinguish accumulating/completed sets, active payoffs, contributor-specific buffs, Poison spread and independent timers. Exact presentation remains open. PH/MA damage components calculate independently; default display combines corresponding simultaneous components into one number, with a persistent settings option to show separate PH/MA numbers, introduced during gameplay. Aggregated Slash DoT does not highlight each individual critical contribution. See [[Status Visuals]], [[Multiplayer]], [[Wave Projection]].

## 24. Experimental Arcade — Recursive Slash

A future experimental test body may explicitly enable recursive Slash applications from its own ticks through a dedicated button, using predetermined damage, chance and initial conditions. Observe recursion, shared tick timing, duration refreshing and stack routing/replacement. Use current universal strength rules unless the experiment explicitly defines a legacy FIFO comparison variant. This is not a default gameplay mechanic.

## 25. Remaining Design & Implementation Questions

### Status Chance and Resistance

- FC distribution, BC/FC order and modifier stacking; zero-base chance behavior.
- Minimum effective chance, maximum resistance, Vulnerability source stacking, negative resistance and player access.
- Individual DMG resistance formulas and limits.

### Damage and Barriers

- Individual coefficients, Impact flat reduction and negative DEF formulas, General Defense interaction, final Slash penetration, elemental critical behavior, guaranteed stack critical properties, rounding/minimum damage.
- Player damage/enemy HP ranges, total DEF reduction and Vulnerability balancing.
- Exact Breach Barrier bonus, attribution and independent Barrier DEF; interruption cost testing; HP-based damage and Viral overflow order.

### Stack, Duration and Cleansing Integration

- Numerical base durations, decay and tick intervals, duration/frequency modifiers and specialized same-hit threshold sequences.
- Exact limited-cleansing allocation across primary/secondary pools and specialized reconstruction/secondary interactions.
- Proportional category, critical and attribution representation in reconstructed records; specialized Fire Heat, Ice and Lightning threshold handling; avoid unintended extra payoffs.
- Exceptional ownership merges, companion attribution, party transition edge cases and simultaneous ordinary application sequencing beyond finalized combination ties.

### Elemental and Poison Audit

- Review Fire/Ice/Lightning shared accumulation, individual cleansing and buff eligibility; numerical balancing.
- Poison stored offense formula, diminishing returns, starting efficiency and maximum percentages, milestone scaling, propagation radius and recipient eligibility with multiple sets.
- Threshold hit pre/post values, triggering stack contribution to its own HP damage, guaranteed non-hit damage, critical roll behavior, spread category representation, damage attribution, new contributors during active Poisonous Strikes, cleansed/accumulating pool integration and remaining duration; elite/boss testing.

### Combinations and Multiplayer

- Review remaining individual combination duration, scaling, retention, critical, spreading, ownership, lingering and stabilization timing under the revised universal framework.
- Reconcile old Impact/Puncture and elemental combination notes with current shared physical rules, preserving intentional individual exceptions.
- Review participation and loot weighting, personal buff eligibility, specialized status interactions, exceptional party transitions and UI.
- Viral: preserved Poisonous Strikes interaction, ordinary/incorporated Laceration tick timing, additive Vulnerability ordering and same-activation amplification; Barrier overflow; PvP/boss balancing.
- Universal priority, primary-first routing, secondary eligibility, exact-tie random selection and independent Fracture enhancement are finalized, not open design questions.

### Otherworldly and Visuals

- Establish individual Instability/Coptering compatibility and ownership.
- Final category and pool indicators, completed/accumulating effects, critical feedback, contributor eligibility, simultaneous damage display, resistance/chance visibility, propagation and enemy-wide condition feedback.

## 26. Superseded System Mechanics

The following previous descriptions no longer govern the system:

- Exclusively player-specific fundamental pools inside parties; combinations requiring multiplayer or distinct contributors.
- Automatic FIFO ordinary replacement; intrinsic effect strength before offensive DMG; equal-strength incoming replacement of individual retained stacks.
- One active physical pool without overflow; secondary granting ordinary effects; secondary-first consumption; unconditional secondary discard on primary combination consumption; refreshing secondary while rebuilding incomplete primary.
- Fracture enhancement replacing unenhanced primary records, requiring stronger primary replacement to progress, or delaying secondary until Fracture (6).
- Shorter applications shortening timers; resetting completion timestamps through refresh/replacement.
- Deterministic stored-DMG/internal-order combination ties; physical priority over elemental by family alone; ordinary payoff taking precedence over eligible higher-tier combinations.
- Multiple active physical combinations of the same family per enemy; exclusive package ownership transfer and blanket once-per-party participation; automatic cross-party refreshing of fixed-duration combinations.
- Personal/party-wide World Stabilization and physical application restrictions based on party transitions.
- FIFO constituent reconstruction and restoration exclusively to the current owning group; universal restoration of Viral Wounds constituents.
- Equal division of all combination damage regardless of retained contributor values; triggering-hit Puncture universally affecting only later damage.

### Previous Poison mechanics removed

Conventional Poison DoT; three-stack DoT totaling 5% max HP; six-stack DoT totaling 15%; initiator-only 1% max HP attack bonus; automatic 0.5% bonus for non-contributors; attack-based Poisonous Strikes extension and diminishing extension sequence; spreading immediately at six stacks; unlimited spread targets; additive flat stored Poison damage; fixed stored multipliers 0.00005 and 0.0001. Current Poison uses application-triggered HP damage, diminishing scaling, fixed completed-set duration, independent accumulation, contributor-specific buffs and death-exclusive proportional spreading.

Older conflicting text in other notes is not an intentional exception unless explicitly confirmed. See [[Status Consolidation]].

## 27. Design Status

### Mechanically established — Universal system

- Damage Categories/Types, independent chance rolls and above-100% progression.
- Party-shared fundamental pools and independent solo/party contexts, fixed individual offensive records and attribution.
- Six-stack thresholds, strict stored offensive-DMG individual comparison, FIFO natural decay/limited cleansing.
- Primary/secondary accumulation, independent timers, overflow, completion timestamps, primary consumption exception and independent Fracture enhancement.
- Solo/party combination eligibility, three-tier priority, FIFO partner completion and random exact ties, sequential reevaluation.
- Enemy-wide physical family limits and World Stabilization; proportional reconstruction and Viral exceptions.
- Guaranteed applications, separate resistance and Vulnerability mechanics, general combat damage display.

The 26-question secondary accumulation, Fracture compatibility and universal priority review is finalized. Detailed numerical balancing and cross-system implementation remain separate.

| Status | Design status |
|---|---|
| [[Slash]] | Core established; balancing and integration remain |
| [[Impact]] | Core and separate enhancement progression established |
| [[Puncture]] | Core established; Barrier bonus balancing remains |
| [[Fire]] | Individual design documented; consistency audit remains |
| [[Ice]] | Individual design documented; consistency audit remains |
| [[Lightning]] | Individual design documented; consistency audit remains |
| [[Poison]] | Redesign established; numerical and edge-case audit remains |

Individual combinations continue to be reviewed and reconciled; do not infer that every combination is fully implemented or balanced. Stability Barriers, ownership transitions, weapon integrations, visual design and multiplayer implementation/testing remain development tasks.

---

## Related Notes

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
- [[Status Consolidation]]
- [[Status Balancing]]
- [[Status Visuals]]

### Combat Systems

- [[Combat]]
- [[Damage Calculation]]
- [[Critical Hits]]
- [[Normal Attacks]]
- [[Attack Principles]]
- [[Ability Principles]]
- [[Status Infusion]]
- [[Stability Barrier System]]
- [[Stability Barrier]]
- [[Targeting and Aggro]]

### Fundamental and Otherworldly Statuses

- [[Slash]]
- [[Impact]]
- [[Puncture]]
- [[Fire]]
- [[Ice]]
- [[Lightning]]
- [[Poison]]
- [[Instability]]
- [[Coptering]]

### Multiplayer

- [[Multiplayer]]
- [[Party]]
- [[Participation and Loot]]
- [[Companions]]

### Status Combinations

- [[Cold Combustion]]
- [[Arc Combustion]]
- [[Toxic Combustion]]
- [[Shattering Voltage]]
- [[Venomous Stasis]]
- [[Synaptic Overload]]
- [[Cauterization]]
- [[Frozen Wounds]]
- [[Conductive Wounds]]
- [[Viral Wounds]]
- [[Thermal Fracture]]
- [[Shatter]]
- [[Disruption]]
- [[Corrosion]]
- [[Internal Combustion]]
- [[Frost Penetration]]
- [[Short Circuit]]
- [[Toxic Infiltration]]
