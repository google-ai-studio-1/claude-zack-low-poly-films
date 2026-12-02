# Low-poly model recipes

Models in this skill are low-poly by default. Two sources feed the recipes below: the same upstream repo's separate skills/low-poly skill (PS1 style) and the monopoly-android repo (flat-shaded mini three.js engine, kit-bashed primitives, hand-written triangle soup). The zach engine itself is smooth shaded, so do not copy its segment counts when a low-poly look is wanted.

## PS1 rules (from skills/low-poly)

- Render small, show big: render at 360 by 640, then show 3 times larger with nearest-neighbour scaling. The upscale is part of the look.
- Snap vertices slightly in the shader, so edges wobble the way PS1 hardware did.
- Dither colours instead of smooth gradients.
- Draw textures in code at 16 to 64 px with nearest filtering.
- Keep models to a few boxes, cones, and cylinders.
- Use a wide lens close to the subject.
- Small yellow caption about two thirds down the frame.
- Built-in scene in that skill: a dog on a station platform, a train passes, snow afterwards. Spec is a .lowpoly.json file (lines, sign, prev, next, snow, hold, out). Build via build.py, about 1.5 minutes.

## Flat shading is the whole trick (from monopoly-android)

- All geometry is non-indexed triangle soup with one normal per face, never smoothed. computeVertexNormals computes one face normal per triangle and assigns it to all three vertices (the same normal written 3 times). That is what makes the facets read.
- Use MeshLambertMaterial (lit) for models and MeshBasicMaterial (unlit) for flat surfaces and textures that must not shade.
- A baked light model is enough for the look: key light about 0.62 from above front, rim about 0.22 from behind, hemisphere about 0.34 to 0.70 by height, plus linear fog. Real light objects are optional.
- Cap device pixel ratio at 2. Keep backface culling on. Use a LAYER table of Y heights to avoid z-fighting without polygon offset (table, frame, trim, board, building, token, beacon, owner bar, card stack, card top, dice rest). A beacon ring additionally uses polygonOffsetFactor minus 2.

## Primitives and segment counts

- Box: 6 quads (2 triangles each), one normal per quad face. Register 6 material groups so one box can take 6 different face materials (used for dice).
- CylinderGeometry(radiusTop, radiusBottom, height, segments): the segment count is the faceting control. Use 24 for a round table, 12 for a token base, 8 for wheels and rockets, 4 to 8 for crowns and spikes.
- ConeGeometry(radius, height, segments) is a cylinder with a zero top radius. Use 4 segments for a pointed bow or a crown spike, 8 for a rocket nose.
- OctahedronGeometry(radius) is 8 hard-coded triangular faces, the faceted gem shape for crowns and trophies.
- RingGeometry(inner, outer, segments) is a flat annulus, used for beacon rings.
- PlaneGeometry for flat surfaces, rotated flat with rotation.x equals minus pi over 2.

## Kit-bash every character and prop

- Build every character and prop from 3 to 8 primitives, low segment counts, 3 to 4 shared flat materials, no textures, no external models.
- Shared materials per scene: one accent material in the player colour, one metal (0xE2E8F0), one dark (0x1E293B), one gold (0xF59E0B). Reuse them across all tokens.
- Examples from monopoly-android createTokenMesh (8 archetypes, same pattern for any prop):
  - Top hat: brim cylinder (0.34, 0.36, 0.08, 12 segments) plus band cylinder (0.22, 0.22, 0.10, 12) plus crown cylinder (0.25, 0.21, 0.44, 12).
  - Roadster: chassis box (0.36, 0.18, 0.66) plus cabin box (0.28, 0.16, 0.28) plus spoiler box (0.34, 0.05, 0.06) plus 2 lamp boxes plus 4 wheels (cylinder 0.10, 0.10, 0.08, 8 segments, rotated z by pi over 2).
  - Cruiser: hull box (0.30, 0.19, 0.56) plus bow cone (0.16, 0.24, 4 segments, rotated x by pi over 2) plus bridge box plus 2 stacks (cylinder 0.05, 0.06, 0.22, 8).
  - Crown: ring cylinder (0.28, 0.24, 0.26, 8) plus 5 spikes (cone 0.075, 0.24, 4) placed on a circle plus gem octahedron (0.12).
  - Rocket: fuselage cylinder (0.16, 0.18, 0.48, 8) plus nose cone (0.16, 0.28, 8) plus 3 fins (box 0.055, 0.24, 0.19) at 120 degrees.
  - Terrier: body, head, snout, and tail boxes plus 2 ears (cone 0.06, 0.14, 4).
- A shared cylinder base (0.34, 0.38, 0.14, 12 segments) grounds every token.

## Hand-written triangle soup

- The purest low-poly recipe: write the triangles by hand as a Float32Array of literal vertex triples, set the position attribute, then call computeVertexNormals.
- House example: box walls plus 4 roof triangles meeting at an apex (width 0.36, height 0.30, depth 0.36, roof rise 0.24). Hotel example: width 0.66, height 0.56, depth 0.46, roof rise 0.24.
- Use this when primitives cannot make the shape (roofs, wedges, crystals). Keep the vertex list short and readable, one triangle per line in the source.

## Object pools

- Create repeated meshes once with visible false (36 houses, 18 hotels, 30 bars in the monopoly example), then only toggle visibility, position, rotation, and colour per frame. Never allocate during play.
- Dim a mortgaged or inactive mesh with material.color.multiplyScalar(0.35) instead of swapping materials.

## Dice as a multi-material box

- One shared BoxGeometry with an array of 6 materials, one CanvasTexture per face. Face order matches the box's 6 groups: 3, 4, 1, 6, 2, 5.
- Face orientation per value: 1 is no rotation, 6 is x pi, 2 is x minus pi over 2, 5 is x pi over 2, 3 is z pi over 2, 4 is z minus pi over 2.
- Dice roll: 0.78 seconds, cubic ease-out (1 minus (1 minus t) cubed), bounce from abs(sin(t times pi times 2.5)) times (1 minus t) times 2.8, spins of pi times 4 on x and y and pi times 2 on z before settling on the face Euler.

## Camera and movement

- Orbit mode circles at radius 23 and height 15, angle advancing 0.16 per second. Follow mode sits 11.2 out and 8.4 up from the active token. Both damp with 1 minus exp(minus 5 times dt).
- Token move: waypoint list, segment duration 0.21 seconds (0.52 seconds for a teleport), hop height from sin(p times pi) times 0.72 (2.4 for a teleport), yaw via lerpAngle that wraps at plus and minus pi.
- Software fallback: when WebGL is unavailable, draw the same scene in 2D canvas (dark background, frame rects, board canvas squashed with scale(1, 0.62), tokens as coloured circles). State, animation, and camera math stay shared.

## The dependency-free mini engine option

- monopoly-android ships a hand-written 824-line, 29 KB THREE-compatible mini-engine (three.min.js) instead of real three.js. No REVISION, no SphereGeometry, no shadows, no loaders. It exposes Color, Vector3, Euler, BufferAttribute, BufferGeometry, Plane, Box, Cylinder, Cone, Octahedron, Ring, CanvasTexture, MeshBasicMaterial, MeshLambertMaterial, Object3D, Group, Scene, Fog, Mesh, Ambient, Hemisphere, and Directional lights, PerspectiveCamera, and WebGLRenderer as global.THREE.
- Use this file nearly verbatim when a film must run dependency-free inside a WebView with zero network and zero build step. It is the fastest way to get a flat-shaded low-poly scene on screen.
- Honest note: the monopoly README calls it vendored Three.js. That is wrong. It is a hand-written shim, and the skill must not claim otherwise.

## Real three.js adaptation

The recipes above were written against the monopoly mini-engine. They do not copy blindly onto real three.js. This section maps each pattern to the real library. The skill vendors the real three.js (see references/vendor-three.md). Read this section before modeling with it.

- Flat shading: set flatShading true on the material (MeshStandardMaterial or MeshLambertMaterial). For hand-written triangle soup, call geometry.computeVertexNormals() on the non-indexed position attribute, which writes one face normal per triangle. For a primitive, call geometry.toNonIndexed() first, because primitives are indexed by default and indexed normals get smoothed.
- Primitives: CylinderGeometry, ConeGeometry, OctahedronGeometry, and RingGeometry take the same arguments and segment counts as in the mini-engine. OctahedronGeometry with detail 0 is 8 hard faces. BoxGeometry keeps its 6 material groups, so the multi-material dice recipe is identical, including the face order 3, 4, 1, 6, 2, 5.
- Lights: real three.js evaluates real lights, so use the zach makeStage values, not the mini-engine baked-shader numbers. Key directional light intensity 2.3 with a 1536 px shadow map, hemisphere light 0.75, rim light 1.2. The mini-engine baked 3-light shader (key 0.62, rim 0.22, hemisphere 0.34 to 0.70) does not exist in real three.js, and its numbers mean nothing there.
- Shadows: turn them on with renderer.shadowMap.enabled true and renderer.shadowMap.type set to THREE.PCFSoftShadowMap. Set key.shadow.bias to -0.0004 and key.shadow.normalBias to 0.02, the same values the zach stage uses. Meshes that cast set castShadow true, meshes that receive set receiveShadow true.
- Textures: a CanvasTexture used as a colour map needs texture.colorSpace set to THREE.SRGBColorSpace in modern three, or colours render washed out. Textures used as data (bump, roughness, displacement) keep the default NoColorSpace.
- Custom shaders: the red force-ripple overlay is a ShaderMaterial with custom GLSL. That is only possible in real three.js. The mini-engine had one fixed shader pair and no custom shaders at all.
- Engine-independent patterns transfer as-is: the LAYER Y-height table, object pools with visible false, kit-bash tokens from 3 to 8 primitives, camera damping with 1 minus exp(minus 5 times dt), dice Euler angles, and token move math with waypoint hops. None of these touch the renderer.
- SVG Path2D to CanvasTexture transfers as-is. It is canvas code, not engine code.
- Version notes: from r152, colour management is on by default, so set colorSpace on colour textures as above. From r155, light intensity uses physical units by default, so the makeStage intensities (key 2.3, hemisphere 0.75, rim 1.2) are the values to use, and older recipes that assumed legacy lights will look wrong.
