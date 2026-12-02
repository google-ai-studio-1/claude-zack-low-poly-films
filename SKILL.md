# Claude Zack Low Poly Films

- Make a 3D cartoon "what if" explainer short in the Zack D. Films style, entirely in code with three.js. Procedural low-poly people, props and effects, a blue studio sky, slow-motion impacts, a red force-ripple overlay, quick whip cuts and full-sentence subtitles from edge-tts timed to the voiceover.
- Use this skill ONLY when the user specifically asks for a zack low poly films video, or says "zack low poly films", "video zack", or "Zack D Films style". Never use it for stickman videos (that is directing_stickman_videos) or for a generic 3D cartoon short (that is cartoon-3d-short).
- Voice is always edge-tts. Sound effects are always synthesized audio. Never use stock audio files or recorded SFX.
- In this environment render with Remotion and the headless Chrome shell, check every frame before delivery, and deliver the finished video as a Google Drive link set to anyone with the link, never as a chat attachment.

## What a zack low poly films video is

- A vertical 9:16 explainer short, about 30 seconds, built around one question.
- The format is a question, a misconception, a "But" twist, building examples, then a payoff that answers the hook.
- 8 to 10 shots, one shot every 2 to 4 seconds, cutting on subtitle beats. The mechanism shot is the longest.
- Style: bright blue studio sky, soft daylight, metal that reads as metal. Cartoon people are simple shapes with big expressive faces. Slow motion on the impact, a short camera shake, sparks, bloom on hot things. A red ripple shows force spreading. One dip to black on the "But" turn. Subtitles are full sentences from the edge-tts .srt, white bold text with a dark backing in the lower third.
- The video answers a "could X stop Y" or "what if" question with a small physical mechanism, shown step by step.

## Where each part comes from

Read this before building, because the upstream pieces do not all live in one place.

- The zach engine comes from artemnovitckii/claude-animation-skills, skills/zach-d-films (the skills/zach-3d-films folder is only an alias that points at it). It teaches the format, the procedural people and props, the effects, the stage, the post chain, the caption system, and the 9-shot worked example. Its engine code lives in the source clone at ~/workspace/claude-animation-skills-source/skills/zach-d-films/engine/. Read references/zach-engine.md for the condensed version.
- The zach engine itself is smooth shaded, not low-poly. Its people use 32 to 48 segment spheres and 72 segment lathes with MeshPhysicalMaterial. The low-poly look in this skill comes from two other places: the same repo's separate skills/low-poly skill (PS1 rules) and the monopoly-android repo (flat-shaded mini three.js engine, kit-bashed primitives, hand-written triangle soup). Read references/low-poly-models.md.
- There is no SVG drawing in the zach engine. The SVG technique in this skill comes from monopoly-android: SVG path-data strings rendered with Path2D onto canvas and used as CanvasTexture. Read references/svg-drawing.md.
- There is no synthesis audio in the zach engine. The synth audio in this skill comes from monopoly-android audio-engine.js (Web Audio, playTone primitive, 14 SFX, 16-step sequencer) and from the same repo's sibling skills/stick-figure/engine/template/audio.py (numpy and scipy SFX plus procedural music). Read references/synth-audio.md.
- Voice in the upstream skill is Kokoro TTS or the user's own recording. In this environment voice is always edge-tts, per the user's standing rule. Edge-tts returns word and sentence boundaries with the audio, so use those for timings and generate narration.srt from the sentence boundaries with the library's toSRT. Read references/voice-subtitles.md for the full procedure. Transcription plus hand fix is only a fallback when boundaries are not available.
- Three.js is vendored, not installed from npm. The real three.js 0.187.0 lives at ~/workspace/custom-skills/claude-zack-low-poly-films/vendor/three/, with the 10 core builds from cdnjs and the full addons tree from the npm package. Read references/vendor-three.md.
- The vendored three.js auto-updates. The hourly skill-update hook watches the newest rNNN tag on the three.js repo, and the updater script downloads the new version, verifies it, then flips the current symlink. Old versions stay on disk for rollback.

## The pipeline

Follow these 8 steps in order. Each step feeds the next one.

### 1. Script

- Start from the user's question, or draft one in the format: "If you..." hook, "some people think...", a "But" twist, examples that build, the mechanism, a payoff answering the hook.
- Aim for about 2.5 words per second, so 70 to 90 words for 30 seconds.
- Check the facts in the script before building anything. A wrong mechanism is worse than a plain scene.

### 2. Project

- Build the video as a Remotion composition in the cartoon-shorts environment (~/workspace/cartoon-shorts/), reusing its three.js and post setup. Register one composition per video.
- Use the vendored real three.js, not the npm three. Alias three to vendor/three/current/build/three.module.js in the Remotion config. See references/vendor-three.md.
- Keep the scene code in one folder per video, with a shots file that owns the edit: a CAPTIONS list, a FADES list, a DURATION, one function per shot, and a SHOTS list with start and end times.
- Copy the closest example shot when starting a new shot, then change its props, poses, and camera. Delete example shots that are not used.
- A shot's update function must depend only on its time argument. Never keep state between frames, because a render can start mid-shot.

### 3. Voice

- Generate the narration with edge-tts into a WAV file. Pick the voice and speed with the user when they have a preference, otherwise use the default from the last video.
- Save the word and sentence boundaries the generate call returns, next to the narration.
- Generate narration.srt from the sentence boundaries with the library's toSRT, and verify it before moving on. The .srt is the subtitle source. Read references/voice-subtitles.md.
- Measure the real duration of the narration and set DURATION from it. Never guess the duration from the word count.

### 4. Subtitles and captions

- Subtitles are the full sentences from narration.srt, burned into the video in the lower third, white bold text with a dark backing. Time them to the .srt cues. Keep faces and key props out of the subtitle band and away from frame edges. At 9:16 the frame is narrow, so ride behind a projectile to keep it in frame.
- The upstream engine's 1 to 3 word captions are a style element, not subtitles. Chunk words into captions of 1 to 3 words, at most 18 characters, breaking at punctuation, only when the user explicitly asks for that short-caption style. Never leave a small word dangling at the end of a caption (a, an, the, at, to, and similar). Never use the short captions as the subtitle track.
- Read references/voice-subtitles.md for the full voice and subtitle procedure.

### 5. Shots

- One shot every 2 to 4 seconds, 8 to 10 shots for 30 seconds. Cut on subtitle beats. The mechanism shot is the longest.
- Build people with makeHuman-style poseable figures (joint hierarchy, pose dicts, pose blending, setMouth for the face). Build props as small factory functions that return a THREE.Group.
- Use keyframe interpolation (kf) for motion, 2-bone arm IK when a hand must grab something, raycast surfaceHit for impact points, and the red ripple overlay on the surface that takes the force.
- Read references/zach-engine.md for the exact helpers and their rules before writing shot code.

### 6. Stills

- Render one still per shot before any full render. Look at every still.
- Check proportions against real-world sizes, check that the subtitle band is clear, check that no prop is culled or floating, and check that faces read at 9:16.
- Fix what the stills show, then render again. Never skip the stills to save time.

### 7. Render

- Render with Remotion using the headless Chrome shell, concurrency 1, and the timeout the scene needs. On this VM a full render is slow, so render in resume-safe chunks when the video is long.
- Mix the voice and the synthesized SFX and music, duck the music under the voice, and level the final mix to about -14 LUFS with loudnorm.
- Run the full visual-glitch check on every frame before delivery: black frames, frozen frames, pops at cuts, z-fighting, moire on textured ground, and any flicker. Fix what the check finds.

### 8. Hand over

- Upload the finished mp4 to Google Drive, set it to anyone with the link first, verify the permission is present, then send the link twice (plain URL inside a sentence plus a labeled markdown link) and read the stored message back to confirm the URL is there.
- Never send the video as a chat attachment. Never send a private link.
- Tell the user the duration, the frame count, the loudness, and what was checked.

## Model building (low-poly by default)

- Models in this skill are low-poly by default: few primitives, low segment counts, flat shading with one normal per face, and 3 to 4 shared flat materials.
- Build every character and prop from 3 to 8 primitives (box, cylinder, cone, octahedron, plane, ring) or from hand-written triangle soup with computeVertexNormals.
- Read references/low-poly-models.md for the PS1 rules and the monopoly recipes before modeling anything.

## Drawing with SVG

- Draw icons, emblems, and flat art as SVG path-data strings (M, L, C, Z commands) in a normalized 100 by 100 box.
- Render them with Path2D onto a 2D canvas, then use the canvas as a CanvasTexture on a 3D surface, or as a 2D title card or background.
- Read references/svg-drawing.md for the path dictionary, the draw helpers, and the board-texture recipe.

## Synthesis audio

- Every sound effect is synthesized. Start from the playTone primitive (one oscillator plus one gain, 15 ms attack, exponential decay, optional pitch glide) and compose each effect from 1 to 5 playTone calls.
- Background music is a 16-step sequencer (triangle bass line, Rhodes-style sine chords through a lowpass, white-noise brush through a highpass). No audio files, no MIDI.
- Mix with the voice ducked: SFX sit under the voice at about 0.38 gain, music is a quiet plucked underscore ducked under the voice, never a loud loop at the start.
- Read references/synth-audio.md for the full primitive, the 14-effect catalog, the sequencer, and the numpy and scipy alternative.

## Worked example

- The shipped example is "Could ancient armour stop a bullet?", 29.49 seconds, 9 shots. Read references/worked-example.md for the shot-by-shot breakdown and copy its structure for a new video.

## Quality checks before delivery

- Every frame checked, no black frames, no frozen spans, no unplanned pops.
- Subtitles are full sentences from narration.srt and match the voice word for word. The .srt file exists and its cue count matches the sentence count.
- Proportions checked against real measurements before any still goes out.
- The mechanism in the video is the mechanism in the script, with the facts checked.

## References

- references/zach-engine.md: the zach engine in detail
- references/voice-subtitles.md: voice and subtitles with edge-tts
- references/low-poly-models.md: low-poly model recipes
- references/vendor-three.md: the vendored real three.js and its auto-updater
- references/svg-drawing.md: SVG path drawing and canvas textures
- references/synth-audio.md: synthesized SFX and music
- references/worked-example.md: the 9-shot worked example

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
