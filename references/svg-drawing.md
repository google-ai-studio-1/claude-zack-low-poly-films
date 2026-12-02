# Drawing with SVG

There is no SVG drawing in the zach engine. The technique in this skill comes from monopoly-android, where SVG means hand-written SVG path-data strings rendered with Path2D onto a 2D canvas, then used as a CanvasTexture. There are no .svg files anywhere in that repo.

## The core idea

- SVG path strings are the art source. Canvas is the renderer. The texture is the 3D surface.
- One icon is one path string in a normalized 100 by 100 box (corners use a 120 by 120 box). Only M (move), L (line), C (cubic), and Z (close) commands are used.
- The same icon can be drawn twice: once with Path2D onto a canvas texture for the 3D scene, and once natively as a Compose Canvas Path (or any 2D path API) for UI. The 2D icon and the 3D token share the same archetype key.

## Path dictionary (from svg-assets.js)

Hand-written paths in a 100 by 100 box (corners in a 120 box):

- goArrow: M98 88 L30 88 L30 74 L10 94 L30 114 L30 100 L98 100 Z
- goToJailShield: M60 16 L96 42 L84 92 L36 92 L24 42 Z
- goToJailStar: M60 44 L63 51 L70 51 L64 55 L66 62 L60 58 L54 62 L56 55 L50 51 L57 51 Z
- chanceStar: M50 6 L60 26 L82 18 L74 40 L94 50 L74 60 L82 82 L60 74 L50 94 L40 74 L18 82 L26 60 L6 50 L26 40 L18 18 L40 26 Z
- chestLid: M14 40 C14 20 86 20 86 40 Z
- solarBolt: M54 28 L38 54 L50 54 L46 72 L62 46 L50 46 Z
- hydroDrop: M50 12 C50 12 80 48 80 66 C80 82 66 92 50 92 C34 92 20 82 20 66 C20 48 50 12 50 12 Z
- taxDiamond: M50 14 L84 50 L50 86 L16 50 Z
- taxInner: M50 26 L72 50 L50 74 L28 50 Z
- luxuryGem: M50 14 L78 42 L50 86 L22 42 Z
- luxuryFacet: M50 14 L62 42 L50 86 L38 42 Z

## The two primitives

- traceSvgPath: when Path2D exists, return new Path2D(pathData). Otherwise return null.
- fillSvgPath(ctx, pathData, fill, stroke, lineWidth): build the Path2D, fill it when a fill colour is given, stroke it when a stroke colour is given (lineWidth 3 by default).

## Draw helpers

- drawTileIcon(ctx, iconKey, size): normalize any icon to the 100 box and scale it to the requested size (s equals size over 100, save, scale, translate minus 50 minus 50). A switch on the icon key composes fillSvgPath calls plus raw canvas primitives (fillRect, arc, fillText) with a shared ink colour 0x111827 and 3 to 5 px strokes.
- drawCornerArt(ctx, kind, size): the same for corners on a 120 box (s equals size over 120, translate minus 60 minus 60). Jail bars are a loop of vertical lines. Free parking is two concentric arcs plus a fillText P.
- Keep strokes at 3 to 5 px at the normalized size so icons read at any scale.

## The 2048 squared board texture

- buildClassicBoardCanvasSync paints one 2048 by 2048 canvas (corner 266, tile width (2048 minus corner times 2) over 9, tile height corner, the same 266 over 2048 ratio as the 3D board).
- Base colour 0xD7E8D8 plus a double border (lineWidth 8 outer, lineWidth 6 inner).
- Centre banner: translate to centre, rotate minus pi over 4, red fillRect (minus 400, minus 110, 800, 220) plus inner stroke plus fillText MONOPOLY in 900 weight 84 px sans-serif plus a subtitle in 66 px.
- Dashed card boxes: setLineDash 14 and 10, strokeRect for COMMUNITY CHEST (blue, rotated pi times 0.75) and CHANCE (orange, rotated minus pi times 0.25).
- 4 corners via drawCorner with rotation 0 or pi. 36 edge tiles via drawEdgeTile with rotations 0, pi over 2, pi, minus pi over 2: property colour band (band height 0.24 of tile height), word-wrapped label (one word per line, 22 px steps, 800 weight 18 px sans-serif), icon (drawTileIcon at 0.68 of tile width, chosen by tile kind), price (800 weight 22 px) or tax in 0xB91C1C.
- The canvas is handed to three.js as new THREE.CanvasTexture(canvas) and set as the map on the board plane and on dice faces.

## Dice faces with the same technique

- createDiceCanvasTexture(pipCount) draws a 256 squared white face, strokeRect border, and pips from a coordinate table: 1 is centre (0.5, 0.5). 6 is (0.27, 0.25), (0.73, 0.25), (0.27, 0.5), (0.73, 0.5), (0.27, 0.75), (0.73, 0.75). Pip radius 24, red 0xDC2626 for 1, dark 0x0F172A otherwise.
- The same 0.27, 0.50, 0.73 grid is reused by the native Compose DiceFaceVectorIcon, so the 2D and 3D dice always match.

## The same icons, redrawn natively (Compose)

- SvgIcons.kt draws the same 8 token archetypes as Compose Canvas vector icons, all coordinates as fractions of width and height (resolution independent, no assets).
- TokenVectorIcon: one Path of normalized moveTo and lineTo points plus drawPath, drawRoundRect, drawRect, drawCircle, drawLine. Terrier is one 16-point Path. Rocket is nose plus 2 fin paths plus a window circle.
- BuildingVectorIcon: house is a roof triangle path plus body rect plus door. Hotel is stacked rects plus gold windows.
- GavelVectorIcon: diagonal drawLine handle plus rotated head Path plus base drawRoundRect. JailBarsVectorIcon: frame drawRect with Stroke plus 2 vertical drawLines.
- Every icon carries a semantics contentDescription for accessibility.
- Pattern to teach: one icon is one Path of normalized moveTo and lineTo points plus a few primitive draws. The 2D icon and the 3D token share the same archetype key.

## The three.js Shape analogue

- When a flat path must become 3D geometry instead of a texture, use THREE.Shape with moveTo, lineTo, and bezierCurveTo, then ExtrudeGeometry (depth 0.02, bevel). The zach shield does exactly this, then curves the vertices in z by minus x squared times 0.5 and places rivets along shape.getSpacedPoints(26).
- Rule of thumb: texture for flat art on a surface (board, dice, banners), extrude for a physical object (shield, emblem, plaque).

## Not SVG in these repos

- No .svg file anywhere in monopoly-android or in the zach engine. A WebView MIME branch for .svg exists but serves nothing.
- The launcher foreground is a layer-list pointing at a JPG, not a vector. The background is a solid 0x0F172A rectangle. No pathData vector drawables are used.
