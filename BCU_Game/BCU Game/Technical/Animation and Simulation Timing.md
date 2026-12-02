# Animation and Simulation Timing

## Core Principle

All gameplay-relevant animation events must be independent of the client's rendered frame rate.

- Animation frames serve as visual authoring references.
- Gameplay events are calculated using elapsed time or normalized animation progress.
- Higher or lower client FPS must not affect gameplay speed.
- Players must not gain combat advantages through higher or lower FPS.
- Animation sample rate, client FPS and server tick rate do not need to match.

## Animation Authoring

- Animations are created in Blender and imported into Unity.
- Recommended animation sample rate: 60 FPS.
- Animations are played according to elapsed time rather than rendered frames.
- Client FPS determines visual smoothness, not animation duration.
- Animation sample rate can be changed without affecting gameplay timing, provided the event timing is preserved.

## Combat Timing

Gameplay-relevant events must be defined through time or normalized attack progress.

These include:

- Damage window start and end.
- Hitbox activation and deactivation.
- Animation cancellation windows.
- Recovery periods.
- Ability completion.
- Dash and Vector Break timing.

### Example

An attack animation has a duration of 1 second.

- Damage window starts at 21% progress.
- Damage window ends at 35% progress.
- Recovery begins at 65% progress.
- Attack finishes at 100% progress.

These timings remain consistent regardless of whether the player renders the game at 30, 60, 100 or 240 FPS.

## Attack Speed

- Attack speed modifiers must affect the gameplay timeline and visual animation consistently.
- Gameplay events must remain synchronized with their corresponding animation progress.
- The client and server must use consistent calculations for modified attack durations.
- Animation cancellation rules must be evaluated using gameplay progress rather than rendered frames.

## Server Authority

The server does not necessarily need to play character animations.

Instead, the server maintains and validates gameplay-relevant information, including:

- Attack initiation.
- Attack progress.
- Damage windows.
- Hit detection and validation.
- Animation cancellation.
- Attack completion.
- Applicable attack speed modifiers.

The client is responsible for visually representing these actions.

The server remains authoritative over gameplay outcomes.

## Server Tick Rate

The server tick rate determines how frequently the server processes the game simulation.

|Tick Rate|Tick Interval|
|---|---|
|20 Hz|50 ms|
|30 Hz|33.33 ms|
|60 Hz|16.67 ms|
|100 Hz|10 ms|

Higher tick rates provide greater temporal precision but increase server processing requirements.

The server tick rate does not limit the client's rendering FPS.

Gameplay windows must be processed reliably even when their boundaries fall between server ticks.

## Preliminary Technical Targets

|Setting|Target|
|---|---|
|Animation sample rate|60 FPS|
|Client FPS|Player-configurable|
|Server simulation tick rate|30–60 Hz|
|Preferred combat simulation tick rate|60 Hz|
|Combat timing|Time-based|
|Gameplay validation|Server-authoritative|
|Visual animation playback|Client-side|
|Local responsiveness|Client-side prediction|
|Remote character representation|Interpolation|

These targets are preliminary and subject to performance testing.

## Future Considerations

- Networking architecture.
- Server CPU performance.
- Concurrent player count.
- Enemy simulation performance.
- Network latency.
- Lag compensation.
- Client prediction and server reconciliation.
- Synchronization of attack speed changes during ongoing actions.
- Reliable processing of short damage and cancellation windows.

## Development Rule

Animation development can proceed independently of the final networking architecture, provided that gameplay logic remains independent of rendered frames.



Connections:
- [[Attack Speed]]
- [[Animation Cancelling]]
- [[Combat System]]
- [[Dash]]
- [[Vector Break]]
- [[Networking Architecture]]