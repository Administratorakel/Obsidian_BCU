# Status Visuals

## Overview

This document collects visual requirements, established visual decisions and outstanding visual development tasks for the Status System.

Its purpose is to ensure that statuses and combinations communicate their mechanics clearly through visual effects, animations, interface elements and associated combat feedback.

This document does not independently establish gameplay mechanics.

### Core Principles

- Every status and status combination should possess a recognizable visual identity.
- Visual effects should communicate relevant gameplay information.
- Ordinary statuses should be distinguishable from enhanced statuses.
- Combination effects should be distinguishable from their constituent statuses.
- Visual presentation should remain readable during large battles.
- Visual effects should complement the game's overall visual style.
- Visual presentation must not misrepresent active gameplay mechanics.
- Individual visual requirements take priority where explicitly established.

See [[Status]] and [[Status Consolidation]].

---

## 1. Visual Development Classifications

### Established

Visual decisions that have already been established.

### Visual Requirements

Information that the visual presentation must communicate without necessarily defining its exact appearance.

### Potential Visual Direction

Existing visual suggestions that have not yet been finalized.

### Undetermined

Visual properties that still require individual design.

---

## 2. General Visual Design Principles

### Combat Readability

- Enemy silhouettes should remain recognizable.
- Enemy attack animations should remain readable.
- Important combat information should remain distinguishable from decorative effects.
- Simultaneous statuses should not unnecessarily obscure affected entities.
- Large groups of enemies should remain visually manageable.

### Visual Consistency

- Related statuses should possess recognizable visual relationships.
- Enhanced statuses should communicate their relationship to their fundamental statuses.
- Combinations should communicate the interaction between their constituent statuses.
- Similar mechanical events should use consistent feedback principles.

### BCU Visual Style

Status visuals should complement the game's intended 3D pixelated visual style.

Potential development considerations include:

- Simplified particle shapes.
- Readable effect silhouettes.
- Distinct animation timing.
- Appropriate pixelation.
- Controlled transparency.
- Limited unnecessary visual detail.

These considerations do not establish final rendering techniques.

---

## 3. Status Icons

Every fundamental status, enhanced status and combination should possess a recognizable status indicator.

### Information Requirements

Depending on the corresponding status:

- Status identity.
- Current stack count.
- Remaining duration.
- Enhanced-state progression.
- Completed-set availability.
- Combination-specific progression.
- Relevant ownership restrictions.

### Icon Design

- [ ] Establish fundamental status icons.
- [ ] Establish enhanced physical status icons.
- [ ] Establish completed elemental status icons.
- [ ] Establish elemental combination icons.
- [ ] Establish physical combination icons.
- [ ] Establish Otherworldly status icons.
- [ ] Establish World Stabilization indicators.
- [ ] Establish personal buff indicators.

Exact icon appearance remains undecided.

---

## 4. Physical & Magical Status Representation

Physical and magical contributions can coexist within the same fundamental status pool.

### Established Puncture Representation

- Physical Puncture stacks use a grayish color.
- Magical Puncture stacks use a pinkish color.
- One shared status icon displays the total stack count.
- Color distribution communicates the physical and magical stack distribution.
- Breach is represented as a single enhanced status.

### Remaining Development

- [ ] Determine whether the Puncture representation should become a universal visual convention.
- [ ] Establish physical and magical Slash representation.
- [ ] Establish physical and magical Impact representation.
- [ ] Establish physical and magical elemental contribution representation.
- [ ] Establish enhanced-state contribution representation.
- [ ] Ensure mixed Damage Categories remain understandable.

The established Puncture colors are not automatically assigned to every other status.

See [[Puncture]] and [[Status Stacking]].

---

## 5. Stack Indicators

### Information Requirements

- Current ordinary stack count.
- Maximum ordinary stack count.
- Successful stack accumulation.
- Enhanced physical status completion.
- Completed elemental set activation.
- Additional specialized progression.
- Partial stack removal.
- Natural stack decay.

### Replacement Feedback

Weakest-value replacement does not necessarily change the displayed stack count.

Potential feedback should communicate meaningful improvements without displaying unnecessary information for every individual replacement.

### Remaining Development

- [ ] Establish ordinary stack count presentation.
- [ ] Establish mixed physical and magical stack presentation.
- [ ] Establish enhanced-state progression indicators.
- [ ] Establish completed-set indicators.
- [ ] Establish stack decay feedback.
- [ ] Establish partial cleansing feedback.
- [ ] Determine whether stronger-value replacement requires visible feedback.

See [[Status Stacking]].

---

## 6. Duration Indicators

### Information Requirements

Where appropriate, status indicators should communicate:

- Remaining shared duration.
- Fixed-duration effects.
- Duration refreshing.
- Duration extensions.
- Independent completed-set durations.
- Combination phase durations.
- Lingering effect durations.
- World Stabilization durations.

### Remaining Development

- [ ] Establish consistent duration presentation.
- [ ] Determine numerical versus graphical duration indicators.
- [ ] Establish feedback for meaningful duration extensions.
- [ ] Establish multi-phase combination duration representation.
- [ ] Establish expiration feedback.

Individual status requirements determine whether a duration needs to be displayed.

See [[Status Duration]].

---

## 7. Status Application Feedback

Players should be able to understand the outcomes of their status applications.

### Relevant Outcomes

- Successful status application.
- Multiple successful applications.
- Failed Status Chance application.
- Guaranteed status application.
- Weaker application rejected through strongest-value retention.
- Successful duration refreshing without stack replacement.
- Enhanced physical status completion.
- Elemental status completion.
- Combination activation.

### Visual Considerations

Not every mechanical event necessarily requires an independent visual effect.

Feedback should prioritize meaningful combat information rather than displaying all internal calculations.

### Remaining Development

- [ ] Determine which successful applications require immediate visual feedback.
- [ ] Determine how multiple simultaneous applications are represented.
- [ ] Establish meaningful completion feedback.
- [ ] Establish feedback for prevented applications.
- [ ] Evaluate visual clutter during rapid attacks.

See [[Status Application]].

---

## 8. Status DMG Presentation

### Information Requirements

Status-generated DMG should be distinguishable where necessary from ordinary direct DMG.

Relevant distinctions include:

- Direct weapon DMG.
- Physical status DMG.
- Magical status DMG.
- Damage over Time.
- Elemental burst DMG.
- Combination-generated DMG.
- Maximum HP-based DMG.
- Critical DMG.
- Stability Barrier DMG.

### Aggregated DMG

Shared status ticks can contain multiple stored contributions.

The visual presentation should not unnecessarily display every internal contributing value as an independent damage number.

Actual DMG attribution remains mechanically independent of damage-number presentation.

### Remaining Development

- [ ] Establish status DMG number presentation.
- [ ] Establish critical status DMG presentation.
- [ ] Establish mixed physical and magical DMG presentation.
- [ ] Establish simultaneous combination burst presentation.
- [ ] Establish DoT tick presentation.
- [ ] Establish Stability Barrier DMG presentation.
- [ ] Evaluate damage-number readability during multiplayer combat.

See [[Status Damage]].

---

## 9. Slash & Laceration

See [[Slash]].

### Established

- Laceration is displayed as a single enhanced status icon.
- Its underlying ordinary Slash stacks are not presented as six separate active status effects.

### Visual Requirements

- Ordinary Slash accumulation.
- Physical and magical Slash distribution where relevant.
- Active Slash DoT.
- Laceration completion.
- Laceration expiration.
- Natural stack decay.
- Partial cleansing.
- Incorporation into physical combinations.

### Undetermined

- [ ] Ordinary Slash icon.
- [ ] Laceration icon.
- [ ] Slash application VFX.
- [ ] Laceration appearance.
- [ ] Physical and magical contribution representation.
- [ ] Slash DoT damage feedback.

---

## 10. Impact & Fracture

See [[Impact]].

### Visual Requirements

- Ordinary Impact accumulation.
- Physical and magical DEF reduction distribution.
- Fracture completion.
- Enhanced Fracture progression.
- Natural enhanced-state decay.
- Loss of Fracture through cleansing.
- Preserved Fracture modifiers within combinations.

### Undetermined

- [ ] Ordinary Impact icon.
- [ ] Fracture icon.
- [ ] Impact application VFX.
- [ ] Transition from Impact to Fracture.
- [ ] Additional Fracture progression indicators.
- [ ] Physical and magical reduction representation.
- [ ] Enhanced-state decay feedback.

---

## 11. Puncture & Breach

See [[Puncture]].

### Established

- Physical Puncture stacks are represented through a grayish color.
- Magical Puncture stacks are represented through a pinkish color.
- A shared status icon displays the total stack count.
- Color distribution communicates the corresponding stack distribution.
- Breach is displayed as a single enhanced status.

### Visual Requirements

- Ordinary Puncture accumulation.
- Physical and magical Vulnerability distribution.
- Breach completion.
- Additional Stability Barrier DMG.
- Preserved Breach modifiers within combinations.
- Loss of Breach through cleansing.

### Undetermined

- [ ] Final Puncture icon.
- [ ] Final Breach icon.
- [ ] Representation of underlying Vulnerability distribution during Breach.
- [ ] Puncture application VFX.
- [ ] Breach completion VFX.
- [ ] Additional Barrier DMG feedback.

---

## 12. Fire

See [[Fire]].

### Visual Requirements

- Ordinary Fire accumulation.
- Accumulated Heat.
- Ordinary Burn.
- Combustion.
- Combustion-related Burn.
- Propagated Heat.
- Stronger completed-set retention.
- Independent party Fire effects.
- Fire effects against resistant enemies.

### Undetermined

- [ ] Fire status icon.
- [ ] Heat representation.
- [ ] Burn icon.
- [ ] Burn VFX.
- [ ] Combustion VFX.
- [ ] Propagated Heat feedback.
- [ ] Stronger Burn replacement feedback.
- [ ] Physical and magical Burn DMG representation.
- [ ] Visual behavior against completely Fire-resistant enemies.

The presence of Fire visuals must not incorrectly imply that actual Fire DMG is being dealt.

---

## 13. Ice

See [[Ice]].

### Established

- The completed Ice icon remains visible during the applicable completed Ice effect.
- The completed Ice icon appears and breaks during the established complete-resistance breakout interaction.

### Visual Requirements

- Ordinary Ice accumulation.
- Progressive Cold Slow.
- Freeze.
- Enhanced Slow.
- Freeze extensions.
- Forced thawing.
- Complete Ice DMG Resistance interactions.
- Critical Chance Vulnerability.
- Independent party Cold contributions.
- Stability Barrier protection.

### Crowd-Control Accuracy

Ice visuals should reflect the actual affected enemy state.

An enemy that resists Freeze should not appear fully frozen solely because an Ice set was completed.

### Undetermined

- [ ] Ordinary Ice icon.
- [ ] Completed Ice icon.
- [ ] Progressive Cold visuals.
- [ ] Freeze VFX.
- [ ] Enhanced Slow VFX.
- [ ] Breakout animation.
- [ ] Freeze extension indicators.
- [ ] Remaining extension opportunity representation.
- [ ] Forced thawing feedback.
- [ ] Critical Chance Vulnerability representation.
- [ ] Cross-party Cold contribution presentation.

---

## 14. Lightning

See [[Lightning]].

### Established Animation Behavior

Static Charge temporarily pauses the affected animation.

The animation resumes from its interrupted position according to the established Lightning mechanics.

This differs from effects that completely cancel an enemy action.

### Visual Requirements

- Ordinary Lightning accumulation.
- Stored Charge.
- Third-stack stun.
- Fourth- and fifth-stack animation interruptions.
- Lightning Discharge.
- Completed Lightning set.
- Independently accumulating Lightning stacks.
- Personal speed buffs.
- Stability Barrier protection.
- Independent party Lightning effects.

### Undetermined

- [ ] Ordinary Lightning icon.
- [ ] Completed Lightning icon.
- [ ] Stored Charge representation.
- [ ] Static Charge VFX.
- [ ] Lightning Discharge VFX.
- [ ] Stun feedback.
- [ ] Animation interruption feedback.
- [ ] Movement Speed buff indicator.
- [ ] Attack Speed buff indicator.
- [ ] Animation Speed buff indicator.
- [ ] Buff strength representation.
- [ ] Barrier protection feedback.

---

## 15. Poison

See [[Poison]].

### Visual Requirements

- Ordinary Poison accumulation.
- Completed Poison sets.
- Poisonous Strikes.
- Independently accumulating Poison stacks.
- Eligible Poison-applying hits.
- Maximum HP-based Poison DMG.
- Death-triggered spreading.
- Original spreading source.
- Receiving enemies.
- Independent party Poison effects.

### Undetermined

- [ ] Ordinary Poison icon.
- [ ] Poisonous Strikes icon.
- [ ] Completed-set representation.
- [ ] Poison application VFX.
- [ ] Poisonous Strikes VFX.
- [ ] Eligible hit feedback.
- [ ] Infection spreading animation.
- [ ] Physical and magical Poison representation.
- [ ] Recursive infection feedback.
- [ ] Ownership-specific Poison indicators.

---

## 16. Enhanced Status & Completed-Set Transitions

### Enhanced Physical Statuses

- [[Slash|Laceration]]
- [[Impact|Fracture]]
- [[Puncture|Breach]]

### Completed Elemental Effects

- [[Fire]]
- [[Ice]]
- [[Lightning]]
- [[Poison]]

### Visual Requirements

- Communicate ordinary status completion.
- Distinguish ordinary progression from enhanced effects.
- Communicate consumption into a combination.
- Communicate enhanced-state loss.
- Communicate completed-set replacement where relevant.
- Distinguish independently accumulating stacks from retained completed sets.

### Remaining Development

- [ ] Establish enhanced physical completion feedback.
- [ ] Establish elemental completion feedback.
- [ ] Establish combination consumption feedback.
- [ ] Establish transitions following partial cleansing.
- [ ] Establish consistent enhanced-status icon conventions.

---

## 17. Elemental Combination Visuals

Every elemental combination requires an individually recognizable visual identity.

### General Requirements

- Distinguishable combination activation.
- Recognizable constituent status interaction.
- Relevant active duration.
- Relevant specialized progression.
- Relevant propagation.
- Relevant expiration behavior.
- Accurate resistance and immunity feedback.

---

### Cool Combustion

See [[Cold Combustion]].

#### Visual Requirements

- Distinguish Cool Combustion from ordinary Combustion.
- Communicate the primary explosion center.
- Communicate its increased explosion radius.
- Communicate immediate consumption of surrounding Fire.
- Communicate disappearance of affected Burn effects.
- Communicate consumption of the primary completed Ice set.
- Avoid implying subsequent Fire propagation.

#### Existing Potential Visual Direction

- Brief thermal disturbance before the explosion.
- Fire effects collapsing into a colder-looking burst.
- Rapidly expanding explosion wave.
- Simultaneous disappearance of surrounding flames.
- Short-lived contrast between Fire and Ice.

These suggestions remain unfinalized.

#### Development

- [ ] Final explosion appearance.
- [ ] Fire consumption effects.
- [ ] Ice consumption effects.
- [ ] Combined damage presentation.
- [ ] Audio feedback.
- [ ] Large-group performance.

---

### Arc Combustion

See [[Arc Combustion]].

#### Visual Requirements

- Communicate the primary Combustion event.
- Communicate electrical movement between enemies.
- Communicate scheduled electrical waves.
- Communicate simultaneous arc arrivals.
- Communicate Charge harvesting.
- Communicate recursive Arc Combustion chains.
- Distinguish directly affected enemies from other affected targets.

#### Existing Potential Visual Direction

- Brief electrical buildup.
- Rapid electrical movement.
- Simultaneous detonation at the scheduled wave time.

#### Development

- [ ] Primary explosion appearance.
- [ ] Electrical arc animation.
- [ ] Visual distribution of waiting time and travel time.
- [ ] Wave timing feedback.
- [ ] Combined arrival effects.
- [ ] Charge harvesting effects.
- [ ] Recursive chain readability.
- [ ] Damage-number presentation.
- [ ] Audio feedback.
- [ ] Overlapping chain performance.

---

### Toxic Combustion

See [[Toxic Combustion]].

#### Visual Requirements

- Distinguish Toxic Blight from ordinary Burn.
- Distinguish Toxic Blight from ordinary Poison.
- Communicate its persistent damaging effect.
- Communicate death-triggered infection transfer.
- Communicate transferred infections and their applicable duration.
- Communicate its established damage tick rhythm.

#### Existing Potential Visual Direction

- Poison-colored combustion flames.
- Persistent toxic particles surrounding affected enemies.
- Distinct Toxic Blight indicator.
- Visible infection transfer.

These suggestions remain unfinalized.

#### Development

- [ ] Toxic Blight icon.
- [ ] Toxic Blight VFX.
- [ ] Infection transfer animation.
- [ ] Damage tick feedback.
- [ ] Transferred infection duration feedback.
- [ ] Interaction with ordinary Poison visuals.

---

### Shattering Voltage

See [[Shattering Voltage]].

#### Established Visual Direction

- Accumulated electrical energy violently fractures the frozen layer of the affected entity.
- Internal discharge and physical shattering appear simultaneous in perceived gameplay.
- Electrical energy radiates outward from the primary enemy.
- The effect does not launch physical Ice projectiles.
- Electrical discharge communicates distance falloff and obstruction.
- Visuals must not imply active Freeze where none exists.

#### DMG Presentation

- The primary enemy receives two damage numbers.
- An enhanced mixed-DMG presentation may communicate their shared combination origin.
- A shared critical result should communicate one powerful critical combination event.

#### Development

- [ ] Shattering animation.
- [ ] Electrical discharge VFX.
- [ ] Obstruction feedback.
- [ ] Distance falloff representation.
- [ ] Mixed-DMG presentation.
- [ ] Shared critical feedback.
- [ ] Audio feedback.

---

### Venomous Stasis

See [[Venomous Stasis]].

#### Established Requirements

- Distinct status icon.
- Distinct visual identity.
- Remaining duration displayed.
- Recognizable additional Poison effect on applicable successful hits.

#### Development

- [ ] Final status icon.
- [ ] Active combination VFX.
- [ ] Additional Poison DMG feedback.
- [ ] Crowd-control representation.
- [ ] Transition and expiration effects.

---

### Synaptic Overload

See [[Synaptic Overload]].

#### Established Requirements

- Distinct status icon.
- Remaining duration displayed.
- Visual identity communicating the interaction between Lightning and Poison.
- Recognizable retaliation reaction on the affected target.

#### Development

- [ ] Final status icon.
- [ ] Active combination VFX.
- [ ] Retaliation animation.
- [ ] Additional DMG feedback.
- [ ] Lightning and Poison visual interaction.

---

## 18. Slash Combination Visuals

### Cauterization

See [[Cauterization]].

#### Established Requirements

- Distinct status icon.
- Remaining duration displayed.
- Activation communicates the burning of existing wounds.
- Burst communicates both Fire and Slash DMG.

#### Development

- [ ] Final status icon.
- [ ] Wound cauterization VFX.
- [ ] Combined burst animation.
- [ ] Mixed-DMG presentation.
- [ ] Status Chance Vulnerability indicator.

---

### Frozen Wounds

See [[Frozen Wounds]].

#### Established Requirements

- Distinct status icon.
- Frozen Phase visually communicates frozen lacerations.
- Enhanced DoT Phase communicates reopening of empowered wounds.
- Both phases remain visually distinguishable.
- Remaining duration displayed where applicable.

#### Development

- [ ] Final status icon.
- [ ] Frozen laceration VFX.
- [ ] Transition animation.
- [ ] Enhanced Slash DoT appearance.
- [ ] Critical DMG Vulnerability feedback.
- [ ] Forced phase-transition feedback.

---

### Conductive Wounds

See [[Conductive Wounds]].

#### Established Requirements

- Distinct status icon.
- Remaining duration displayed.
- Affected enemy displays electrically charged wounds.
- Successful propagation produces recognizable electrical transmission.
- Redirected electricity communicates its bouncing behavior.

#### Development

- [ ] Final status icon.
- [ ] Electrically charged wound VFX.
- [ ] Propagation animation.
- [ ] Electrical bounce animation.
- [ ] Preserved Laceration DoT presentation.
- [ ] Large-group propagation readability.

---

### Viral Wounds

See [[Viral Wounds]].

#### Established Requirements

- Distinct status icon.
- Current Viral stack count displayed.
- Remaining shared duration displayed.
- Increasing progression communicates contamination and deterioration.

#### Development

- [ ] Final status icon.
- [ ] Progressive contamination VFX.
- [ ] Viral progression indicators.
- [ ] Preserved Slash and Poison effect representation.
- [ ] Maximum progression feedback.
- [ ] Vulnerability representation.

Progression visuals must be reconciled with the final revised Viral Wounds mechanics.

---

## 19. Impact Combination Visuals

### Thermal Fracture

See [[Thermal Fracture]].

#### Established Requirements

- Primary target displays a Thermal Fracture icon.
- Secondary affected targets display a Thermal Fracture Burn icon.
- Both effects display their respective remaining durations.
- Neither effect displays its incorporated values as ordinary Impact or Fire stack progression.
- Direct Thermal Fracture and inherited Thermal Fracture Burn remain distinguishable.

#### Visual Requirements

- Preserved DEF reduction.
- Compounding DEF reduction.
- Primary Burn.
- Inherited Burn.
- Propagation.
- Direct combination activation on an inherited target.

#### Development

- [ ] Thermal Fracture icon.
- [ ] Thermal Fracture Burn icon.
- [ ] Primary activation VFX.
- [ ] Inherited Burn VFX.
- [ ] Propagation animation.
- [ ] Progressive DEF reduction representation.
- [ ] Direct and inherited transition feedback.

---

### Shatter

See [[Shatter]].

#### Visual Requirements

- Combination activation.
- Freeze interaction.
- Preserved Fracture DEF reduction.
- Additional DEF reduction.
- Duration extensions.
- Transition into lingering DEF reduction.
- Lingering effect expiration.
- Applicable World Stabilization.

#### Development

- [ ] Distinct status icon.
- [ ] Combination activation VFX.
- [ ] Frozen structure appearance.
- [ ] Additional DEF reduction representation.
- [ ] Lingering phase VFX.
- [ ] Cleansing feedback.

No detailed visual identity has currently been finalized.

---

### Disruption

See [[Disruption]].

#### Established Requirements

- Independent status icon.
- Remaining duration displayed.
- Additional Lightning Discharges visibly increase the displayed remaining duration.
- Fracture retains its established enhanced progression representation where applicable.
- Electrical Pulses possess recognizable visual feedback.
- Successful action cancellation differs visibly from ordinary Static Charge interruption.
- Barrier-protected Electrical Pulses use applicable Barrier feedback.

#### Development

- [ ] Final status icon.
- [ ] Electrical Pulse VFX.
- [ ] Preserved Fracture representation.
- [ ] Duration extension feedback.
- [ ] Action cancellation animation.
- [ ] Barrier protection feedback.
- [ ] Contributor-specific buff representation.

---

### Corrosion

See [[Corrosion]].

#### Visual Requirements

- Communicate progressive deterioration of enemy defensive structures.
- Communicate the relationship between Fracture and Poison.
- Distinguish direct Corrosion from inherited Corrosion.
- Communicate infection transfer toward receiving enemies.
- Preserve combat readability during extensive propagation.

#### Existing Potential Visual Direction

- Increasingly prominent visual corruption.
- Distinct indication when effective DEF reaches zero.
- Visual intensity corresponding to accumulated inherited DEF reduction.
- Visible infection effects traveling toward selected enemies.

Stored Corrosion progression may continue beyond its effective zero-DEF state.

Visual feedback should not incorrectly imply that stored progression has stopped if the established mechanic permits further accumulation.

#### Development

- [ ] Direct Corrosion icon.
- [ ] Inherited Corrosion icon.
- [ ] Progressive deterioration VFX.
- [ ] Zero-DEF feedback.
- [ ] Inherited reduction strength representation.
- [ ] Infection spreading animation.
- [ ] Large-group readability.

---

## 20. Puncture Combination Visuals

### Internal Combustion

See [[Internal Combustion]].

#### Established Requirements

- Independent status icon.
- Remaining duration displayed.

#### Visual Requirements

- Communicate the active delayed explosion.
- Communicate its eventual detonation.
- Communicate preserved Breach effects where relevant.
- Distinguish detonation from ordinary Combustion.
- Communicate removal through cleansing.

#### Development

- [ ] Final status icon.
- [ ] Internal Heat buildup appearance.
- [ ] Delayed explosion VFX.
- [ ] Missing HP-based burst feedback.
- [ ] Cleansing and cancellation feedback.

---

### Frost Penetration

See [[Frost Penetration]].

Frost Penetration possesses specialized execution threshold visualization requirements.

#### Internal Freezing

- Communicate that Ice has penetrated the enemy's internal structures.
- Communicate increasing internal freezing progression.
- Internal freezing progression may remain visible even while Stability Barriers suppress Slow.
- Visual progression must not incorrectly indicate that execution is currently possible.

#### Effective Execution Threshold Marker

The effective marker communicates the actual achievable execution threshold.

It dynamically responds to applicable:

- Stored Ice DMG.
- Internal freezing progression.
- Ice DMG Resistance.
- Enemy-specific execution threshold caps.
- Enemy-specific progression reductions.
- Maximum HP changes.

The effective marker remains functional throughout the lingering phase.

Execution-immune enemies do not display an achievable execution threshold marker.

#### Potential Execution Threshold Marker

A secondary translucent marker communicates potential execution threshold before Ice DMG Resistance.

The potential marker must remain distinguishable from the effective threshold.

#### Barrier Protection Indicator

- The execution threshold remains visible during the lingering phase even while a Stability Barrier is active.
- The interface communicates that lingering execution is unavailable through an active Barrier.
- During the active phase, ordinary execution eligibility and Cold execution eligibility through Barriers must be distinguishable.
- Visual feedback must accurately reflect applicable Barrier interactions.

#### Lingering Phase

- Active internal freezing visuals diminish when the active phase expires.
- Frost Penetration-specific Slow is no longer represented as active.
- The remaining execution threshold remains visible.
- The lingering effect communicates its applicable stabilization state.
- Both threshold markers disappear when the lingering effect expires or is cleansed.

#### Multiplayer

Execution threshold visualization must reference the applicable retained combination and ownership mechanics.

Group-specific threshold visibility remains subject to consolidation and interface development.

#### Development

- [ ] Effective execution threshold marker.
- [ ] Translucent potential execution threshold marker.
- [ ] Marker positioning.
- [ ] Marker colors.
- [ ] Marker opacity.
- [ ] Marker animations.
- [ ] Execution immunity representation.
- [ ] Active Cold execution eligibility indicator.
- [ ] Barrier-protected lingering threshold indication.
- [ ] Internal freezing VFX.
- [ ] Active phase expiration feedback.
- [ ] Lingering phase VFX.
- [ ] World Stabilization integration.
- [ ] Multiplayer threshold visibility.
- [ ] Combat readability with simultaneous combinations.

---

### Short Circuit

See [[Short Circuit]].

#### Enemy-Side Requirements

- Distinct status icon.
- Remaining duration displayed.
- Electrical energy visibly affects the enemy's compromised internal structure.
- Additional electrical DMG is distinguishable from ordinary Lightning attacks.
- Additional Stability Barrier destruction produces recognizable Barrier feedback.

#### Player-Side Requirements

- Separate personal buff indicator.
- Current personal stack count displayed.
- Current maximum personal stack count: 10.
- Remaining shared personal duration displayed.
- Personal Attack Speed progression remains distinguishable from ordinary Lightning Discharge Movement Speed bonuses.

#### Development

- [ ] Enemy-side status icon.
- [ ] Internal electrical VFX.
- [ ] Additional electrical DMG feedback.
- [ ] Additional Barrier destruction feedback.
- [ ] Personal buff icon.
- [ ] Personal stack indicator.
- [ ] Personal buff duration indicator.
- [ ] Attack Speed progression feedback.

---

### Toxic Infiltration

See [[Toxic Infiltration]].

#### Visual Requirements

- Combination activation.
- Preserved Breach Vulnerability.
- Progressive Vulnerability.
- Maximum HP-based Poison DMG.
- Duration extensions.
- Increasing deterioration.
- Combination expiration.
- Cleansing and constituent restoration.

#### Development

- [ ] Distinct status icon.
- [ ] Active combination VFX.
- [ ] Progressive deterioration representation.
- [ ] Vulnerability growth feedback.
- [ ] Duration extension feedback.
- [ ] Maximum HP-based DMG presentation.
- [ ] Expiration feedback.

No detailed visual identity has currently been finalized.

---

## 21. Otherworldly Status Visuals

Otherworldly statuses should remain visually distinguishable from ordinary physical and elemental statuses.

Their exact visual conventions are established individually.

### Instability

See [[Instability]].

#### Existing Visual Direction

- Instability communicates distortion of reality.
- Applicable enemy progression can produce glitched or distorted behavior.
- One established enemy outcome freezes the enemy in a distorted animation.
- Another established outcome makes the enemy appear Awakened.
- Awakened enemies possess a stronger-looking visual appearance and altered behavior.
- Their associated attack collision explosion requires recognizable feedback.

#### Development

- [ ] Player Instability icon.
- [ ] Enemy Instability progression indicators.
- [ ] Reality distortion VFX.
- [ ] Pseudo-Glitched enemy appearance.
- [ ] Distorted stun animation.
- [ ] Awakened enemy appearance.
- [ ] Awakened attack collision explosion.
- [ ] Instability expiration feedback.
- [ ] Cleansing feedback.

### Coptering

See [[Coptering]].

#### Development

- [ ] Review established Coptering mechanics.
- [ ] Establish a distinct status icon.
- [ ] Establish application feedback.
- [ ] Establish relevant progression indicators.
- [ ] Establish active effect representation.
- [ ] Establish expiration and removal feedback.

Visual development must follow the finalized individual Coptering mechanics.

---

## 22. Crowd-Control Feedback

Crowd-control effects should communicate their actual mechanical behavior.

### Relevant Effects

- Slow.
- Cold Slow.
- Enhanced Slow.
- Freeze.
- Stun.
- Animation interruption.
- Action cancellation.
- Forced thawing.
- Applicable combination-specific control effects.

### Important Distinctions

- Animation interruption does not inherently cancel the interrupted action.
- Action cancellation ends the applicable action.
- Freeze resistance does not necessarily prevent ordinary Ice accumulation.
- Stability Barrier protection can prevent an effect without preventing underlying status accumulation.

### Development

- [ ] Ordinary Slow feedback.
- [ ] Cold Slow feedback.
- [ ] Freeze feedback.
- [ ] Stun feedback.
- [ ] Animation interruption feedback.
- [ ] Action cancellation feedback.
- [ ] Forced thawing feedback.
- [ ] Crowd-control resistance feedback.
- [ ] Barrier-protected crowd-control feedback.

See [[Status Resistance]].

---

## 23. Resistance & Immunity Feedback

Players should be able to distinguish relevant resistance and immunity outcomes.

### Application Immunity

Communicate that the corresponding status application was prevented.

### Effect Immunity

Communicate that the status exists while its corresponding effect is suppressed.

### DMG Immunity

Communicate that applicable DMG was prevented without necessarily removing the underlying status.

### Status Chance Resistance

Ordinary failed applications should not automatically be presented as complete immunity.

### Stability Barrier Protection

Barrier protection should be distinguishable from intrinsic resistance and immunity.

### Development

- [ ] Application Immunity feedback.
- [ ] Effect Immunity feedback.
- [ ] DMG Immunity feedback.
- [ ] Complete resistance feedback.
- [ ] Temporary immunity feedback.
- [ ] Combination-specific immunity feedback.
- [ ] Protected status feedback.
- [ ] Determine when failed Status Chance applications require visible feedback.

Exact feedback frequency remains undecided.

See [[Status Resistance]].

---

## 24. Stability Barrier Feedback

Status interactions with Stability Barriers require recognizable combat feedback.

### Information Requirements

- Active Barrier protection.
- Actual Barrier DMG.
- Barrier capacity consumption through crowd-control protection.
- Additional Breach Barrier DMG.
- Barrier depletion.
- Barrier regeneration.
- Protected crowd-control effects.
- Insufficient Barrier capacity.
- Combination-specific Barrier interactions.

### Specialized Interactions

- Ice protection.
- Lightning protection.
- Disruption Electrical Pulse protection.
- Frost Penetration execution eligibility.
- Short Circuit additional Barrier destruction.

### Development

- [ ] General Barrier appearance.
- [ ] Barrier capacity representation.
- [ ] Barrier protection animation.
- [ ] Barrier DMG feedback.
- [ ] Barrier depletion feedback.
- [ ] Barrier regeneration feedback.
- [ ] Additional percentage-based Barrier destruction feedback.
- [ ] Specialized execution eligibility feedback.

See [[Stability Barrier System]].

---

## 25. Status Spreading Feedback

Status spreading should communicate the relationship between the source entity and receiving entities.

### Information Requirements

- Propagation origin.
- Receiving targets.
- Propagation direction.
- Successful spread applications.
- Recursive propagation.
- Inherited combination effects.
- Prevented applications where relevant.

### Individual Propagation Mechanics

- Poison infection spreading.
- Conductive Wounds electrical transmission.
- Arc Combustion recursive electrical waves.
- Toxic Combustion infection transfer.
- Thermal Fracture inherited Burn.
- Corrosion inherited DEF reduction.
- Other individually established propagation effects.

### Development

- [ ] Establish propagation visual conventions.
- [ ] Establish infection transfer animations.
- [ ] Establish electrical transmission animations.
- [ ] Establish recursive chain readability.
- [ ] Establish inherited-effect indicators.
- [ ] Evaluate simultaneous propagation effects.
- [ ] Evaluate large-group performance.

See [[Status Spreading]].

---

## 26. Status Cleansing Feedback

Cleansing should be distinguishable from ordinary status expiration.

### Information Requirements

- Partial stack removal.
- Complete status removal.
- Enhanced-state removal.
- Completed-set removal.
- Combination removal.
- Constituent status restoration.
- Complete entity cleansing.
- Failed cleansing against protected effects.

### Physical Combination Cleansing

The visual presentation should communicate that:

- The active combination disappears.
- Its incorporated effects disappear.
- Three ordinary stacks of each constituent status remain.
- The restored statuses no longer possess their enhanced or completed state.
- No new World Stabilization begins.

### Complete Entity Cleansing

Complete cleansing should not visually imply that restored constituent statuses remain active.

### Development

- [ ] Partial cleansing feedback.
- [ ] Complete status cleansing feedback.
- [ ] Combination cleansing animation.
- [ ] Constituent restoration feedback.
- [ ] Complete entity cleansing feedback.
- [ ] Protected-effect feedback.

See [[Status Cleansing]].

---

## 27. World Stabilization Feedback

World Stabilization should communicate its applicable combination restrictions.

### Physical Classifications

- Slash Stabilization.
- Impact Stabilization.
- Puncture Stabilization.

### Information Requirements

- Affected enemy.
- Restricted physical classification.
- Remaining duration.
- Relevant ownership context.
- Prevented combination activation.

### Party-Wide Stabilization

Visual feedback should communicate that ordinary status accumulation remains possible while corresponding combination activation is restricted.

### Personal Stabilization

Personally restricted players in otherwise unrestricted parties must receive appropriate feedback when corresponding physical status applications are prevented.

Personal stabilization should remain distinguishable from:

- Party-wide stabilization.
- Ordinary failed Status Chance applications.
- Intrinsic Application Immunity.

### Development

- [ ] Slash Stabilization indicator.
- [ ] Impact Stabilization indicator.
- [ ] Puncture Stabilization indicator.
- [ ] Remaining duration presentation.
- [ ] Combination restriction feedback.
- [ ] Personal application restriction feedback.
- [ ] Ownership-specific presentation.
- [ ] Lingering phase integration.

See [[World Stabilization]].

---

## 28. Multiplayer Status Visibility

Multiple independent parties can maintain separate status pools against the same enemy.

Displaying every independent status pool simultaneously may create excessive interface clutter.

### Relevant Information

- Own status contributions.
- Own party's status pools.
- Independent party status effects.
- Enemy-wide DEF reduction.
- Enemy-wide Vulnerability.
- Enemy-wide crowd control.
- Enemy-wide physical combinations.
- Party-specific elemental combinations.
- Contributor-specific personal buffs.
- Applicable World Stabilization restrictions.

### Ownership Distinction

Visual presentation should communicate relevant ownership information without requiring players to inspect every individual contribution during combat.

### Development

- [ ] Determine visibility of own party status pools.
- [ ] Determine visibility of independent party status pools.
- [ ] Determine enemy-wide combination presentation.
- [ ] Determine party-specific elemental combination presentation.
- [ ] Determine whether combination ownership requires a visible indicator.
- [ ] Determine participation restriction presentation.
- [ ] Establish personal buff visibility.
- [ ] Establish ownership-specific World Stabilization indicators.
- [ ] Establish Frost Penetration threshold visibility.

No final multiplayer status visibility policy has currently been established.

See [[Status Ownership]].

---

## 29. Status Tooltips & Descriptions

Status descriptions should communicate relevant mechanics outside active combat.

### Potential Information

- Status identity.
- Fundamental effect.
- Maximum stack count.
- Completion threshold.
- Enhanced effect.
- Remaining duration.
- Relevant Damage Category.
- Relevant Damage Type.
- Combination requirements.
- Resistance interactions.
- Individual exceptions.
- Cleansing behavior.
- World Stabilization restrictions.

### Special Interactions

Individual exceptions should be communicated where relevant rather than forcing players to discover unexplained inconsistencies.

### Development

- [ ] Establish general tooltip structure.
- [ ] Establish ordinary status descriptions.
- [ ] Establish enhanced status descriptions.
- [ ] Establish combination descriptions.
- [ ] Establish special interaction descriptions.
- [ ] Establish resistance and immunity explanations.
- [ ] Establish ownership restriction explanations.
- [ ] Establish World Stabilization explanations.
- [ ] Determine whether detailed stored-value information is accessible.

---

## 30. Audio Feedback

Audio can complement visual status feedback.

Exact sound design remains undecided.

### Relevant Events

- Status completion.
- Enhanced status activation.
- Combustion.
- Freeze.
- Ice shattering.
- Lightning Discharge.
- Combination activation.
- Electrical propagation.
- Cleansing.
- Stability Barrier protection.
- Stability Barrier destruction.
- Execution.

### Development

- [ ] Establish fundamental status audio identities.
- [ ] Establish completion audio feedback.
- [ ] Establish combination audio identities.
- [ ] Establish propagation audio feedback.
- [ ] Establish Barrier audio feedback.
- [ ] Establish cleansing audio feedback.
- [ ] Evaluate simultaneous effect audio.
- [ ] Evaluate repetitive high-frequency audio events.

Audio should not unnecessarily obscure important combat cues.

---

## 31. Visual Accessibility

Potential accessibility considerations include:

- Recognizable icon shapes.
- Distinct visual patterns.
- Alternatives to color-only communication.
- Readable status indicators.
- Reduced excessive flashing.
- Adjustable visual effect intensity.
- Readable effects against different environments.

### Development

- [ ] Review physical and magical color differentiation.
- [ ] Review elemental effect differentiation.
- [ ] Review status icon readability.
- [ ] Review color vision accessibility.
- [ ] Review rapid Lightning flashes.
- [ ] Review overlapping transparency.
- [ ] Evaluate reduced-effect settings.

These are future development considerations rather than finalized settings.

---

## 32. Visual Performance

The Status System can generate numerous simultaneous effects during large encounters.

### Relevant Performance Considerations

- Persistent status effects.
- Multiple simultaneous combinations.
- Recursive propagation.
- Repeated DoT feedback.
- Frequent status applications.
- Large enemy groups.
- Multiplayer encounters.
- Transparency.
- Particle count.
- Repeated effect creation.

### Potential Implementation Approaches

- Effect pooling.
- Distance-based visual simplification.
- Reduced distant particle detail.
- Prioritized important combat effects.
- Controlled damage-number accumulation.
- Reuse of common visual components.
- Reduced unnecessary effects on distant enemies.

These approaches remain technical development considerations.

### Development

- [ ] Evaluate persistent effect performance.
- [ ] Evaluate recursive propagation performance.
- [ ] Evaluate simultaneous combination performance.
- [ ] Evaluate multiplayer visual performance.
- [ ] Evaluate status indicator rendering.
- [ ] Establish visual effect budgets where necessary.

---

## 33. Visual Testing Scenarios

### Fundamental Status Testing

- [ ] Ordinary status accumulation.
- [ ] Mixed physical and magical stacks.
- [ ] Enhanced physical status completion.
- [ ] Elemental status completion.
- [ ] Completed-set replacement.
- [ ] Natural stack decay.
- [ ] Partial cleansing.

### Combination Testing

- [ ] Each elemental combination.
- [ ] Each physical combination.
- [ ] Multiple simultaneous combinations.
- [ ] Multi-phase combinations.
- [ ] Specialized progression.
- [ ] Lingering effects.
- [ ] Combination cleansing.
- [ ] Constituent restoration.

### Resistance Testing

- [ ] Application Immunity.
- [ ] Effect Immunity.
- [ ] DMG Immunity.
- [ ] Complete resistance.
- [ ] Temporary immunity.
- [ ] Stability Barrier protection.
- [ ] Forced thawing.
- [ ] Execution immunity.

### Multiplayer Testing

- [ ] Own party status pools.
- [ ] Independent party status pools.
- [ ] Enemy-wide physical combinations.
- [ ] Party-specific elemental combinations.
- [ ] Combination ownership transfer.
- [ ] Personal buff visibility.
- [ ] Party-wide World Stabilization.
- [ ] Personal World Stabilization.

### Large Encounter Testing

- [ ] Large enemy groups.
- [ ] Recursive Poison spreading.
- [ ] Recursive electrical propagation.
- [ ] Inherited Thermal Fracture effects.
- [ ] Inherited Corrosion effects.
- [ ] Multiple simultaneous crowd-control effects.
- [ ] High-frequency status DMG.
- [ ] Simultaneous Stability Barrier interactions.

---

## 34. Visual Development Progress

| Category | Status |
|---|---|
| General status visual requirements | Collected |
| Fundamental physical status requirements | Collected |
| Fundamental elemental status requirements | Collected |
| Elemental combination requirements | Collected |
| Physical combination requirements | Collected |
| Otherworldly status requirements | Collected |
| Status icon design | Pending |
| Final color conventions | Pending |
| Final VFX design | Pending |
| Final animation design | Pending |
| Multiplayer visibility policy | Pending |
| Tooltip design | Pending |
| Audio design | Pending |
| Accessibility review | Pending |
| Performance testing | Pending |

Collected requirements remain subject to individual status consolidation.

---

## 35. Documentation Principles

Final individual visual decisions should remain documented within their respective authoritative status or combination notes.

Status Visuals serves as a central development reference for:

- Shared visual conventions.
- Cross-system visual consistency.
- Outstanding visual tasks.
- Interface requirements.
- Combat readability.
- Visual testing.
- Performance considerations.

Potential visual directions must not be presented as finalized designs until explicitly established.

When individual mechanics change, their associated visual requirements must also be reviewed.

---

## Related Notes

- [[Status]]
- [[Status Consolidation]]
- [[Status Balancing]]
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
- [[Stability Barrier System]]

### Fundamental Physical Statuses

- [[Slash]]
- [[Impact]]
- [[Puncture]]

### Fundamental Elemental Statuses

- [[Fire]]
- [[Ice]]
- [[Lightning]]
- [[Poison]]

### Elemental Combinations

- [[Cold Combustion]]
- [[Arc Combustion]]
- [[Toxic Combustion]]
- [[Shattering Voltage]]
- [[Venomous Stasis]]
- [[Synaptic Overload]]

### Physical Combinations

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

### Otherworldly Statuses

- [[Instability]]
- [[Coptering]]