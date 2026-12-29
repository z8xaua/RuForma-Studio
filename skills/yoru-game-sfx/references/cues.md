# Cue recipes and test cases

Use only the events that exist in the target game. For each one, identify the source, trigger, lifetime and what the listener should learn. Check existing clips for baked-in sounds before adding layers.

## Held energy beam

The caster can stand in loose dirt while aiming into clear air. The beam can also hit a wall while the caster is airborne. Track **firing**, **loose ground near the caster**, **current wall contact** and **first hit already played** separately for each cast.

| Event or state | What to hear | What drives it |
|---|---|---|
| Charge | An inward pull of air, rising energy and nearby grit lifting | Follow charge progress. Fade on cancellation. |
| Discharge | A short outward pressure kick that reverses the pull | Once at actual emission. A tap can still fire. |
| Active stream | A moving beam core, rushing wind and fine airborne particles | Keep independent seamless loops running for the entire sustained shot. Modulate with motion. Listen past several joins. |
| Loose material nearby | Scouring dirt with irregular pebble skips | Crossfade the ground loop with proximity and material. Vary intervals and samples, avoiding immediate repeats. |
| First accepted hit | A sharp energy explosion with a weighty pressure tail at the strike point | Save the first position and arrival time. Align the opening flash and impact there even if aim has moved since acceptance. |
| Continuing wall contact | Chips, fizz or splashes at the moving contact | Use the current surface. Stop new accents on exit. On return, resume without replaying the opening explosion. |
| Release | A falling pitch or pressure drop followed by air and settling debris | Stop scheduling accents, fade active loops and let the last impacts decay. Release once on stop, interruption or timeout. |

Group related particles into textures and occasional accents. Limit simultaneous voices and favor close, informative events. Keep ground noise close to the caster and wall fallout at the target. For distant observers, use real contact information. A range estimate alone cannot establish a hit.

Check the cast is still active before starting a delayed sustain. A quick release can skip the loop while a confirmed strike is still due. Keep that strike separate from the ongoing contact sounds. Cancel any stale loop starts when the player fires again.

### Blind test

| Try | Listen for |
|---|---|
| Cancel during charge | A natural unwind with no discharge or hit |
| Tap that emits and hits | One kick, a short exit, the accepted collision and no stuck loop |
| Airborne miss | Wind and particles through the entire hold, without dirt, chips or blast |
| Grounded miss | The same moving air plus local grit, with no wall sound |
| Late hit, turn away and return | One explosion, chips stop and resume, air continues |
| Flick away before impact | The original accepted hit lands once at its saved point. No lingering wall scrape in open air. |
| Maximum hold and extended loop preview | No empty middle, periodic thump or flat cutoff. Check the final third with and without the beam core. |
| Death, interruption or immediate new cast | No stale callbacks, doubled release or orphaned loops. A fresh cast can hit again. |

Use the game's clock for each phase, including slow motion where supported. An extended audition can expose repeating patterns beyond the gameplay duration. Keep the real duration unchanged.

## Other actions

- **Weapons.** Record the mechanism, report, casing, travel, surface strike and reload parts separately where appropriate. Follow actual rounds and animation contacts. Place bystander reports at the visible muzzle and play a flyby only on a close pass. A second muzzle flash for the same shot adds no report.
- **Explosions.** Separate warning, launch, blast, pressure front and falling debris. A vote for the warning leaves the blast undecided. Time the front to its arrival at the listener when the game simulates one. Never add a second blast for a delayed visual echo.
- **Rubble.** Fracture once, build falling grit while a section moves, then play a crush at landing and scattered settling ticks. Check for an existing crush inside the clip. A stationary update is silent. A pile dropping again can move and land without a second fracture.
- **Movement.** Vary footsteps by planted foot, speed and material. Check for overlapping default steps. Use a scrape loop between slide entry and exit. Trigger crouch, rise, grab, pull, vault and landing on actual transitions. Skip a failed climb's final plant.
- **Ambience.** Crossfade exterior air and room tone with shelter. Vary exposed gusts. Check movement across a threshold for rapid toggling.
- **Interfaces.** Distinguish panel appearance, page change, focus, typing, submit, back, rejection and confirmation. Keep repeated navigation and key sounds quiet. Separate a skin preview or paint stroke from applying the change. Reward once on a confirmed grant. Redrawing a menu stays silent. Check pointer, keyboard, touch and controller for duplicate events.

## Game and footage checks

Check first use and repeats, nearby and remote listeners, overlap under load, reduced graphics and interrupted actions. Capture a clean game mix when possible. Compare the event log with the recorded waveform and visible contact on the same clock. Document any recording latency separately from the gameplay timing. Retain original captures.

For an editor, align alternate stems to the same start sample and duration. Preserve the existing action state when the shot begins mid-effect. Label any additional tail. An example handoff follows.

| File | Editor action | Includes |
|---|---|---|
| `beam-full.wav` | Mute the existing beam effects track. Keep dialogue and unrelated sound. | Core, charge, firing, impact, release and all new details |
| `beam-detail.wav` | Keep the matching original core track. Add only this file. | New air, grit and surface accents absent from that original |

Use one option per shot. Check which impact the original contains before choosing. If the selected impact is already there, keep it once. If the impact is missing, supply an aligned impact stem alongside the detail file or use the full replacement. If a different impact is baked in, replace the isolated effects track. Ask for separate tracks if that would also erase speech or unrelated sounds.
