# Worked example: "Could ancient armour stop a bullet?"

The shipped example in the zach engine (skills/zach-d-films/engine). 29.49 seconds, 9 shots, 25 captions. Copy this structure for a new video: same shot count, same pacing, same technique per shot, different question and props.

## The edit

- DURATION 29.49. CAPTIONS 25 entries (start, text, end), 1 to 3 words each.
- FADES: one dip to black at 6.02 to 6.46 seconds, on the "But" turn.
- Shot list: one shot every 2 to 4 seconds, cutting on caption beats. The mechanism shot is the longest.

## Shot by shot

- Shot 1 (0 to 2.42): gun fires at a vest man. Muzzle flash sprites plus point light plus recoil plus slow-motion bullet, camera dolly.
- Shot 2 (2.42 to 6.25): slow-motion bullet into the vest. surfaceHit raycast for the impact point, morph flatten of the bullet, sparks, puff, light decay, camera tracking the bullet.
- Shot 3 (6.25 to 8.75): knight swings a sword at a chain-mail man. handsOnHips via ikArm, lunge plus overhead swing keyed with kf.
- Shot 4 (8.75 to 10.68): blade scrapes chain mail. Two spark bursts following the contact point.
- Shot 5 (10.68 to 13.0): mace slams a plate chest. Pivot swing, recoil pose, rippleOverlay firing, shake burst.
- Shot 6 (13.0 to 19.45): ripple spreading across the breastplate. The long mechanism shot. Ripple radius, rings, and blotch animated, slow orbit camera.
- Shot 7 (19.45 to 21.85): archer draws and looses. Dynamic bow draw, IK right hand to nock, arrow flight. Warning: this shot keeps relPos and relDir state between frames and calls update with a reconstructed time. Do not copy that pattern. update(t) must depend only on t.
- Shot 8 (21.85 to 25.4): arrow punches into plate, he screams. Arrow creep plus wobble, mouth opens with setMouth, pain shake from sin(t times 23).
- Shot 9 (25.4 to 30.49): bullet tears through plate, then chain mail stands. Bullet kf path across two standArmor targets, tracer streak, two ripples, three camera phases including a wide reveal, fov 34 to 44.

## What to copy, what to change

- Copy: the shot count and pacing, the caption chunking, the fade on the "But" turn, the mechanism shot as the longest, the slow-motion impact with morph flatten and sparks, the ripple overlay on the surface that takes the force, the camera riding behind a projectile at 9:16.
- Change: the question, the props (build new ones as small factory functions in props.js), the poses (new pose dicts, same setPose and lerpPose helpers), the camera (same cam and place helpers, new positions), and the captions (new script, new word timings).
- Delete example shot functions that are not used. List only the shots the new video needs in SHOTS with start and end times.
