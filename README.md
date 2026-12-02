# Claude Zack Low Poly Films

A skill for making 3D cartoon "what if" explainer shorts in the Zack D. Films style, entirely in code with real three.js. Procedural low-poly people, props and effects, a blue studio sky, slow-motion impacts, a red force-ripple overlay, quick whip cuts, edge-tts voice, full-sentence subtitles from the edge-tts SRT, and synthesized sound effects, rendered in Remotion.

## What it makes

A vertical 9:16 explainer short of about 30 seconds, built around one question. The format is a question, a misconception, a "But" twist, building examples, then a payoff that answers the hook. Eight to ten shots, one shot every 2 to 4 seconds, cutting on subtitle beats. The mechanism shot is the longest.

The video answers a "could X stop Y" or "what if" question with a small physical mechanism, shown step by step. The shipped worked example is "Could ancient armour stop a bullet?"

## What is inside

- `SKILL.md` — the skill itself: the format, the 8-step pipeline, the model building rules, the SVG drawing rules, the synthesis audio rules, and the quality checks before delivery.
- `skill.yaml` — the skill metadata used for discovery.
- `references/` — the detail behind the skill:
  - `zach-engine.md` — the upstream engine in detail
  - `low-poly-models.md` — low-poly model recipes
  - `vendor-three.md` — the vendored real three.js and its auto-updater
  - `svg-drawing.md` — SVG path drawing and canvas textures
  - `synth-audio.md` — synthesized SFX and music
  - `voice-subtitles.md` — voice and subtitles with edge-tts
  - `worked-example.md` — the 9-shot worked example
- `evals/evals.json` — three test prompts for checking the skill.
- `vendor/three/` — the real three.js library, vendored into the skill (currently 0.187.0), with the full addons tree.

## Requirements

- A Remotion project for rendering, with the headless Chrome shell.
- The Node library `@andresaya/edge-tts` for voice and subtitles.
- Python with numpy and scipy for the synthesized SFX stems (optional, only when regenerating audio).
- A Google Drive account for delivery. Finished videos are delivered as public Drive links, never as chat attachments.

## Installation

This is a Muse custom skill. Copy the whole folder into the custom skills directory, for example `~/workspace/custom-skills/claude-zack-low-poly-films/`, and keep the folder name exactly as it is. The skill is discovered by its `skill.yaml` name.

Three.js is vendored, not installed from npm. The `vendor/three/current` symlink must point at the installed version folder (`0.187.0`). If the symlink is missing after a copy, recreate it with `ln -s 0.187.0 vendor/three/current` from inside the skill folder.

## How it works

The skill follows eight steps in order: script, project, voice, subtitles and captions, shots, stills, render, hand over.

1. **Script** — draft the question, the misconception, the "But" twist, the building examples, and the payoff. Aim for about 2.5 words per second. Check the facts before building anything.
2. **Project** — build the video as a Remotion composition, reusing the three.js and post setup. Keep one folder per video, with a shots file that owns the edit.
3. **Voice** — generate the narration with edge-tts. Save the word and sentence boundaries the generate call returns, and generate `narration.srt` from the sentence boundaries with the library's `toSRT`. Verify the `.srt` before moving on.
4. **Subtitles and captions** — subtitles are the full sentences from `narration.srt`, burned into the video. The upstream engine's 1 to 3 word captions are a style element, not subtitles, and must never be used as the subtitle track.
5. **Shots** — one shot every 2 to 4 seconds, cut on subtitle beats. Build people with poseable figures and props as small factory functions. Slow motion on the impact, a short camera shake, sparks, bloom on hot things, and a red ripple on the surface that takes the force.
6. **Stills** — render one still per shot before any full render. Look at every still. Check proportions against real-world sizes, check that the subtitle band is clear, and check that no prop is culled or floating.
7. **Render** — render with Remotion using the headless Chrome shell, in resume-safe chunks when the video is long. Mix the voice and the synthesized SFX, duck the music under the voice, and level the final mix to about -14 LUFS. Run the full visual-glitch check on every frame before delivery.
8. **Hand over** — upload the finished mp4 to Google Drive, set it to anyone with the link first, verify the permission is present, then send the link twice and read the stored message back to confirm the URL is there.

## Voice and subtitles

Voice is always edge-tts, and subtitles always come from edge-tts too. The generate call returns word and sentence boundaries with the audio. The `.srt` is generated from the sentence boundaries with the library's own `toSRT` function, one cue per sentence, keeping the original punctuation. The `.srt` is read back and verified before any render: the cue count must equal the sentence count, the timings must match the narration, and no sentence may be cut off or missing.

This rule exists because of a real mistake. The first lightning video shipped with only 1 to 3 word captions as the on-screen text, because the `.srt` was never generated even though the library could make it. The fragmented subtitles were rejected, and the video had to be re-rendered with full-sentence subtitles. Generate and verify the `.srt` first, every time. See `references/voice-subtitles.md`.

## Vendored three.js

The skill uses the real three.js, vendored into `vendor/three/`, not the npm package and not a mini-engine. Version 0.187.0 holds the 10 core builds from cdnjs and the full addons tree from the npm package, 524 files in total. The `src/` raw-source tree is deliberately not vendored.

An auto-updater watches the three.js repo for new `rNNN` tags and flips the `current` symlink to the new version after verification. Old version folders are never deleted, so rollback is a symlink flip. The three optional decoder binaries (`basis_transcoder.wasm` and the two `draco_decoder.wasm` files) are not stored in this repo; the updater restores them from the npm tarball when it runs.

## Sources and credits

- The engine format comes from artemnovitckii/claude-animation-skills, `skills/zach-d-films` (the `skills/zach-3d-films` folder is only an alias that points at it). That engine is smooth shaded, not low-poly, and has no SVG drawing and no synthesis audio.
- The low-poly look comes from the same repo's separate `skills/low-poly` skill and from the monopoly-android project (flat-shaded mini three.js engine, SVG path strings with Path2D, Web Audio playTone SFX and a 16-step sequencer).
- The synth audio comes from monopoly-android `audio-engine.js` and from the same repo's `skills/stick-figure` audio template (numpy and scipy SFX plus procedural music).
- Voice in the upstream skill is Kokoro TTS or the user's own recording. In this skill voice is always edge-tts.
- three.js is MIT licensed. See `vendor/three/0.187.0/LICENSE`.

## License

The skill text in this repository is provided as-is for use with Muse. The vendored three.js is MIT licensed. Upstream sources keep their own licenses; see the Sources section above.
