# The zach engine in detail

Source: artemnovitckii/claude-animation-skills, skills/zach-d-films (the skills/zach-3d-films folder is only an alias). Engine code lives in the source clone at ~/workspace/claude-animation-skills-source/skills/zach-d-films/engine/. Shared voice and timing tooling lives in the same clone under kit/.

## File map

- src/main.js: renderer, sky and environment, lights, post chain, window.renderAt(t)
- src/shots.js: the edit. CAPTIONS, FADES, DURATION, one function per shot, SHOTS list
- src/human.js: makeHuman(), torso lathe, head, poses, lerpPose, standArmor
- src/props.js: pistol, gunArm, bullet, sword, shield, mace, arrow, bow, stand, effects
- src/anim.js: kf keyframes, easings, cam, place, shake, 2-bone arm IK
- src/textures.js: canvas-painted steel, chainmail, wood, fabric, skin, glow textures
- src/materials.js: the shared material palette
- render.mjs: Playwright headless-Chrome renderer, stills and video
- index.html: 720 by 1280 stage, import map, caption, fade, and HUD overlays
- captions.py: word timings to CAPTIONS list (1 to 3 words per caption)
- kit/words.py: Parakeet word timings to vo.words.json
- kit/setup.sh: one-time setup (three.js plus Playwright plus voice models, about 1 GB)

## Stage and post chain (src/main.js)

- Canvas 720 by 1280, WebGLRenderer with antialias off, preserveDrawingBuffer on, pixelRatio 1, ACESFilmicToneMapping, exposure 1.0, PCFSoftShadowMap shadows.
- Sky: custom ShaderMaterial gradient (top 0x2b78d6, mid 0x5b9fea, horizon 0x92c3f2, floor 0xa9cdf1) on a backside sphere, kept at the far plane with the gl_Position.z equals gl_Position.w trick.
- Environment for metal reflections: PMREMGenerator.fromScene of a grey gradient sky plus 3 bright softbox planes (key 3.2, rim 1.6, fill 1.0) plus a grey floor, assigned as scene.environment.
- makeStage: sky sphere, ground ShadowMaterial plane (color 0x1a3a66, opacity 0.32), hemisphere light 0.75, key directional light (warm 0xfff3e6, castShadow, 1536 px shadow map, bias -0.0004, normalBias 0.02, radius 4), cool rim light 1.2.
- Post chain (EffectComposer, HalfFloat render target, 4x MSAA): RenderPass, then BokehPass (depth of field, focus and aperture and maxblur per shot), then UnrealBloomPass (strength about 0.25, radius 0.4, threshold 1.6), then OutputPass, then a custom grade ShaderPass (vignette 0.28 plus animated film grain).
- window.renderAt(t): picks the shot containing t, lazily builds and caches it, calls shot.update with the local time, applies the returned dof, bloom, and exposure to the passes, renders, then updates the HTML caption (last caption with start at or before t and t before end) and the fade-to-black opacity from FADES.

## Procedural people (src/human.js)

- Torso profile: a KEYS table of 11 height and radius pairs. torsoR(y) interpolates with smoothstep. torsoShell builds a LatheGeometry from that profile (phiStart pi, length pi, front half only, scaled x 1.13 and z 0.66), optionally adding a centre chest ridge by displacing front vertices with a Gaussian falloff.
- Head (buildHead): skull, cheeks, chin, and jaw spheres (scaled, 32 to 48 segments), nose from 4 small spheres, eyes (white sphere plus iris plus pupil plus skin lid that rotates for blinks, capsule brow), hair (sphere cap plus quiff plus sideburns), goatee and moustache capsules, translucent stubble shell, mouth from flattened spheres (upper lip, lower lip on jaw, teeth visible when open). Helmet variant: steel sphere plus face plate plus visor slit plus crest plus 7 breath holes. Hood variant for the archer.
- Body (makeHuman(outfit)): joint hierarchy root, pelvis (y 0.95), spine, chest, neck, head. Arms are shoulder, elbow, wrist (capsule limbs plus sphere joints plus fist with 4 knuckle spheres and thumb capsule). Legs are hip, knee, ankle (capsule limbs, ankle cylinder, flattened-sphere foot, 5 toe spheres when barefoot).
- Outfits: vest (steel lathe vest plus leather straps, buckles, spiky shoulder trim, centre split), chainmail (chainmail lathe plus sleeve cylinders), plate and knight (ridged steel breastplate plus faulds plus gorget plus 4-layer pauldrons, rerebrace, vambrace, couter, knight adds steel limbs, helmet, knee cops, greaves), archer (cloth tunic plus leather belt plus hood plus bracer). All meshes cast and receive shadows.
- Posing: setPose(p) sets joint rotations in YXZ order from a pose dict (unspecified joints reset to rest). pelvis.position.y equals 0.95 plus p.drop. lerpPose(a, b, t) blends two pose dicts including drop. standArmor(kind) returns standalone plate or chainmail torso meshes (with rivets) for armour-stand shots.
- setMouth(v) from 0 to 1 rotates the jaw, scales and moves the mouth, shows teeth, raises brows, rotates lids.

## Procedural props and effects (src/props.js)

- Helpers: box(w, h, d, mat, p, r) one-liner mesh. shadow(o) sets cast and receive on all meshes.
- Pistol: boxes plus torus trigger guard plus cylinder bore, barrel along plus x, with a muzzle vector. gunArm(): first-person arm and hand gripping the pistol (palm sphere, 4 finger capsules, thumb, forearm capsule).
- Bullet: two LatheGeometry profiles (A intact, B mushroomed) built from SplineCurve control points. B gets a jagged splatter displacement. A gets B as morphAttributes.position, so flattening is a morph-target morph (morphTargetInfluences[0]), copper material with emissive.
- Sword: BoxGeometry with vertices tapered by height (tip narrows, edges thinned), a hand-shaped blade, plus fuller, crossguard, leather grip, pommel. Has a tip vector.
- Shield: THREE.Shape heater outline (moveTo, lineTo, bezierCurveTo) to ExtrudeGeometry (depth 0.02, bevel), vertices curved in z by minus x squared times 0.5. Rivets placed along shape.getSpacedPoints(26). This is the closest thing to SVG-style path drawing in the engine, but it is a three.js Shape, not SVG.
- Mace: cylinder handle plus leather wrap plus sphere head plus 22 spikes placed by a Fibonacci sphere (y equals 1 minus i over N minus 1 times 2, golden angle 2.39996).
- Arrow: cylinder shaft plus 4-sided cone head plus 3 feather planes rotated 120 degrees apart. Bow: limbs rebuilt every frame as a TubeGeometry along a CatmullRomCurve3 of 25 points (bend k equals 0.1 plus 0.16 times draw). Strings are stretched cylinders. g.update(draw) moves the nock.
- Stand: wooden armour stand (post, crossbar, 3 splayed legs).
- Effects: glowSprite(color, size) is an additive Sprite from a radial-gradient canvas texture. sparks(count, options) is deterministic THREE.Points (seeded RNG) with per-particle velocity and lifetime, gravity, fading vertex colours, pts.update(t) integrates from burst time. streak(color) is an additive cylinder stretched between two points.
- rippleOverlay(target): the signature red force ripple. A ShaderMaterial cloned onto the target geometry with a 3D value-noise GLSL function: expanding ring front (smoothstep on radius), high-frequency rings, blotch noise, and a hot core. Uniforms are uCenter, uRadius, uAmp, uTime, uRings, uSpot, uBlot, uSpotAmp. polygonOffset minus 2 so it sits on the surface, renderOrder 5.

## Animation (src/anim.js)

- clamp, lerp, smooth, easeOut, easeIn, easeInOut, range. kf(t, keys, ease) is keyframe interpolation over time and value pairs (scalar or array), the core animation primitive used everywhere in shots.js.
- cam(fov, default 35) is a PerspectiveCamera (fov, 720 over 1280, 0.005, 300). place(c, pos, look, roll) sets position, lookAt, and roll. shake(t, amp, seed) is layered sines at 3 frequencies returning a small xyz offset for handheld drift or impact shake.
- ikArm(h, side, target, pole, hint, a, b) is analytic 2-bone IK: shoulder and elbow solved from target plus elbow pole direction. aimNegY orients a joint so local minus Y points along a direction with a plus Z hint.

## Canvas textures and materials (src/textures.js, src/materials.js)

- Deterministic seeded RNG (mulberry32 style) so every render is identical.
- All textures are CanvasTextures painted with the 2D canvas API: steelTextures (1024 squared, grey base plus 260 radial-gradient blotches plus 1400 fine scratches plus 500 pits, returns roughness map plus a screen-blended colour map), chainmailTextures (512 squared tile, rows of interlinked ring ellipses with linear-gradient shading on the colour canvas and white rings on the bump canvas), woodTexture (256 by 1024, brown base plus 90 wavy vertical grain strokes), fabricTexture (256 squared, 2 px checker weave), skinTexture (256 squared, 3000 speckles), glowTexture (128 squared radial gradient sprite).
- Materials (singleton materials()): skin is MeshPhysicalMaterial (sheen, bump, clearcoat 0.08). Steel is physical, metalness 1, roughness 0.42 with canvas maps, clearcoat 0.25. SteelDark, steelBright, gun, and copper (emissive) variants. Chainmail is physical with colour plus bump plus metalness maps, bumpScale 6. Cloth, leather, hair, beard, wood (with wood map), feather, string, rivet, teeth, lip, eyeWhite, iris, mouth.

## The shot system (src/shots.js)

- DURATION, CAPTIONS (start, text, end), FADES (dips to black), one function per shot, SHOTS list (start, end, build). A shot build returns scene, camera, update(t). update gets time inside the shot and may return dof, bloom, exposure.
- Shared helpers: surfaceHit(scene, target, from, to) raycasts for the impact point plus world normal. idle(t) is breathing (sin(t times 1.6) times 0.012). STAND relaxed pose dict. standPose(h, t, extra). handsOnHips(h) puts both arms on hips with IK. plateScene(makeStage) is a plate man plus a precomputed hit point.
- Rules: update(t) must depend only on t. A render can start mid-shot, so never keep state between frames. The shipped shot 7 keeps relPos and relDir between frames and calls update with a reconstructed time to work around it. Do not copy that pattern.
- At 9:16 the frame is narrow (about 19 degrees wide at fov 34). To keep a projectile in frame, ride behind it. Keep faces and key props out of the caption band (y about 950 to 1030 of 1280) and away from frame edges.

## Render pipeline (render.mjs, index.html, captions.py, kit/words.py)

- render.mjs: tiny static server (serves the project dir) plus Playwright Chromium (720 by 1280 viewport, GL equals swiftshader flags when set, ignore-gpu-blocklist). Waits for window.renderAt and window.ready. stills takes a list of times and a directory and writes PNGs. video takes an output mp4, fps, from, and to, then per frame calls window.renderAt(n over fps) and pipes screenshots to ffmpeg (libx264, crf 17, yuv420p, no audio).
- index.html: import map (three plus three/addons from local node_modules), Montserrat 700 woff2 for captions (caption element absolute, top 968 px, 46 px bold white, black text-shadow plus 0.6 px stroke), fade black overlay, HUD debug text. main.js module script.
- captions.py: chunks word timings into 1 to 3 word captions (max 18 chars), breaks at punctuation, avoids dangling small words. Prints CAPTIONS and DURATION (last word end plus 0.5 s) to paste into shots.js.
- kit/words.py: Parakeet (sherpa-onnx) on-device ASR to vo.words.json list of word, start, end. With a script, words are spelled as in the script, timings from audio. Needs kit/setup.sh --voice models.
- Upstream voice: user recording (ffmpeg to mono 44.1 kHz WAV) or free Kokoro TTS (tts_kokoro.py, voices am_michael, af_heart, am_adam, bm_george). In this environment voice is edge-tts instead.
- Final mix upstream: ffmpeg with scale to 1080 by 1920 (lanczos), libx264 crf 17, loudnorm I equals -14 and TP equals -1.5, AAC 192k.
- Render cost upstream: about 0.2 to 0.5 seconds per frame on a Mac with GPU. No usable GPU means GL equals swiftshader, much slower. This VM is SwiftShader only, so budget render time accordingly and render in chunks.
