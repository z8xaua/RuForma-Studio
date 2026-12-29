---
name: yoru-game-sfx
description: Design, generate, compare, integrate and test original game sound effects. Use for realistic weapons, stylized powers, sustained VFX, movement, destruction, ambience, UI feedback and game footage that needs missing sound layers. Excludes music and dialogue.
---

# Yoru Game SFX

**Listen with the picture off.** A player should hear what started, how it moved, what it hit or missed and when it stopped. Judge the full action at gameplay volume. A good isolated sound can disappear once everything plays together.

## Study the action

1. Read the target scene, existing sounds, gameplay triggers and available recordings. Check the requested scope, from an audition to a playable integration or an editor handoff. Keep existing selections and recordings intact.
2. Listen to a relevant game or animation reference and a real physical counterpart. For an energy blast, try a pressure release and grit striking a hard surface. Note the source, timestamp, listener position, attack, motion and decay. Distinguish what you heard from what you inferred. If audio is inaccessible, say so and identify which comparisons remain open.
3. Design original sounds from those observations. Keep references separate from deliverable assets. Realistic weapons need credible mechanisms, shots, travel, impacts and space. For stylized powers, exaggerate the physical source to express scale and direction. Preserve useful high frequencies for review. Avoid a blanket pitch cutoff.
4. Map each audible change to a real event or state. Record its source position, start, stop, material, variations, existing coverage and missing layers. See [cue recipes and test cases](references/cues.md) for a held beam, weapons, movement, debris, ambience and UI.

## Make and compare takes

- Produce one independently timed element per file. Describe the source, action, material, perspective, surroundings, length and ending. Keep an isolated attack, seamless sustain and natural release for variable durations. Save a full sequence for listening alongside its editable parts.
- Respect the chosen generator and workflow. For ElevenLabs, the optional [game-sfx CLI](https://github.com/Latrodect/elevenlabs-game-sfx) supports manifest previews with `game-sfx batch sfx.json --dry-run`. Verify the actual model and settings. Keep credentials in the environment and out of files and logs.
- Before paid generation, count variations and seconds, give the estimated cost and check approval for that scope. Confirm batches above 15 takes or unclear scope unless already covered. Treat paid reruns as separate spend. Keep prior takes and log failures so retries target only missing files.
- Offer a reference where available, level-matched Take 1 and Take 2, and **Reject both**. Let the listener switch at the same point in the action. Preserve exported votes against stable cue, version and take IDs. A vote for an impact selects only that impact. Leave rejected and unreviewed choices out of the approved set.

## Mix and prove it

- Give charge, discharge, sustain, impact and release different timing, tone and positions. Keep the impact distinct over the loudest hold. Briefly reduce the masking beam or carve space in its spectrum, then recover smoothly. Keep air and detail independently audible. Leave headroom and check the combined peak, mono playback and the encoded result.
- Drive continuous layers from the live state. Vary small contacts while the surface or movement supports them. Keep the principal sound on a real action even at reduced visual quality. Deduplicate predictions, confirmations and decorative echoes. Fade out on interruption, let existing tails finish and clean up every voice.
- Shuffle complete hit, miss, tap, turn and long-hold examples. Listen blind, write down the perceived events, then verify against the picture. Repeat with other game sounds active. If two actions sound identical, isolate the missing cue, adjust its timing or level and repeat the blind test. Check loop joins, fatigue and abrupt endings on headphones and a small speaker when available.
- For game work, exercise the actual player controls and inspect the live mix. Compare event times, first visible changes and recorded audio onsets. A request or a positive meter alone cannot establish audible timing. Report which checks used offline previews, real play or target devices and which remain untested.

## Deliver the right layers

Keep separate folders for **full replacement** and **additive detail**. State exactly which original track to mute or keep. Include cue IDs, timings, sample rate, source revision, approval state and known gaps. If another editor owns the cut, send the requested stems and timing notes and leave the video untouched.

Let the owner hear every take before upload. Get separate authorization for uploading or publishing. Use neutral asset names and verify access and moderation for each upload before relying on it in game.
