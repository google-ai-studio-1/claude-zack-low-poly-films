# Synthesis audio

Every sound effect in this skill is synthesized. There is no synthesis audio in the zach engine, so the recipes below come from monopoly-android audio-engine.js (Web Audio) and from the same upstream repo's sibling skills/stick-figure/engine/template/audio.py (numpy and scipy). No audio files, no MIDI, no SoundPool, no MediaPlayer.

## The universal primitive (Web Audio)

One function makes every effect. Teach this function first.

- playTone(freq, type, startOffset, dur, vol, endFreq): one oscillator plus one gain. Envelope is 0.001 to vol (linear, 15 ms attack) to 0.001 (exponential decay over dur). Optional pitch glide with exponentialRampToValueAtTime(endFreq, now plus dur). Oscillator types are sine, triangle, square, sawtooth.
- Every SFX in the game is 1 to 5 playTone calls. Start the oscillator at now plus startOffset, stop it at now plus dur plus 0.02.
- Unlock on gesture: create the AudioContext lazily and resume it on the first touchstart or pointerdown and before every dice roll. When the context is suspended, resume it. setPaused suspends or resumes the whole context.
- Two buses: musicGain 0.14 and sfxGain 0.34, each a GainNode to the destination. setConfig crossfades with gain.setTargetAtTime (music 0.08, SFX 0.05) instead of hard cuts.

## The 14-effect catalog (all via playTone)

Frequencies are equal-tempered note values (A4 440, C4 261.63). Design rules are visible in the table: ascending major arpeggios mean good news, descending pitch means bad news, square and sawtooth mean harsh and percussive, sine means soft and melodic, triangle means neutral and plucky.

- dice: 5 triangle tones at 220 plus i times 55 Hz, 0.07 s apart, 0.055 s each, glide to 120. Triggered on a dice roll.
- step: triangle 320 to 180 Hz, 0.06 s. Triggered per token step.
- cash_in: sine 659.25 then 880.00 (plus 0.09 s).
- cash_out: triangle 310 to 220 then 220 to 165.
- buy: triangle 523.25, 659.25 (plus 0.08), sine 783.99 (plus 0.16).
- auction_bid: sine 480 to 600 Hz, 0.09 s.
- gavel: square 165 to 85 then 145 to 75 (plus 0.14 s).
- build: triangle 392 then 587.33 (plus 0.08).
- card: sine 420 to 740 Hz, 0.10 s.
- jail: sawtooth 240 to 140 then 180 to 110 (plus 0.15).
- doubles: sine 587.33, 783.99, 1174.66 arpeggio.
- trade: sine 440, 554.37, 659.25 arpeggio.
- bankrupt: sawtooth 293.66 to 246.94, then 246.94 to 196, then 196 to 130.81, descending.
- victory: triangle 523.25, 659.25, 783.99, sine 1046.50 fanfare.
- default: sine 520 Hz, 0.05 s blip for any unknown name.
- Known gap: click is sent by the UI for taps but has no case in the engine, so it falls through to the default 520 Hz blip. Add a real click case instead of relying on the default.

## Background music (16-step sequencer)

- startMusicLoop: setInterval every 480 ms (about 125 BPM eighth notes), step equals beatIndex mod 16. Guard: skip when paused, music off, or the context is not running.
- Bass: per step a note from a 16-note line in the C3 to G3 range (130.81, 146.83, 164.81, 196.00, 174.61, 164.81, 146.83, 123.47, 110.00, 130.81, 146.83, 164.81, 146.83, 196.00, 174.61, 146.83).
- Chords: every 4th step a 4-note chord from 4 chords (C E G B is 261.63, 329.63, 392.00, 493.88), notes staggered plus i times 0.025 s.
- Brush: every odd step a brush pulse.
- playBassNote: triangle oscillator, 0.28 peak, 30 ms attack, exponential decay over 0.42 s.
- playRhodesNote: sine oscillator through a lowpass BiquadFilter at 1100 Hz to a gain, 0.11 peak, 1.45 s decay, the electric piano voice.
- playBrushPulse: noise buffer synthesis. 45 ms of white noise (Math.random times 2 minus 1, times 1 minus i over bufferSize) in a 1-channel AudioBuffer, played through a highpass filter at 3200 Hz at gain 0.05 (the hi-hat and brush).

## The numpy and scipy alternative (stick-figure audio.py)

- Synthesis at sample rate 44100, a place(buf, x, at, gain) timeline mixer, optional audio/warp.json time remap.
- SFX synths: whoosh (band-passed noise crossfade), thud (pitch-dropping sine plus lowpassed noise), clang (inharmonic partials 1, 2.76, 5.4, 8.9, 1.5 plus noise plus thud), pluck (Karplus-Strong), chime (harmonic sines), sparkle_sfx (chime arpeggio), tick, pop (rising chirp), boing (vibrato pitch ramp), tweet (FM chirps), scribble (bandpassed noise AM), riser (exponential pitch ramp plus noise), waves (lowpassed noise swell), heartbeat (double thud).
- Procedural music: plucked underscore (pizz, glock, reed, strings, saw_pad), chord progressions (Dm, G, A7, D major), playful, sneak, drone, and jig arrangers, 104 to 132 BPM.
- Mix: voice compressed and normalised, music ducked under the voice (duck equals 1 minus 0.55 times vtrack), SFX gain about 0.38 to 0.7, 0.5 s end fade, peak-normalised to 0.89, written as audio/mix.wav.
- Use this version when the mix must be rendered offline to a file (for example when ffmpeg assembles the final mp4). Use the Web Audio version when the film plays live in a browser or WebView.

## Mix rules

- SFX sit under the voice at about 0.38 gain. Music is a quiet plucked underscore, ducked under the voice, never a loud loop at the start.
- Trigger SFX from the scene (dice roll, step, impact, buy, victory) and from the shot code, never from a fixed timeline. A sound with no visible cause is a defect.
- Level the final mix to about -14 LUFS with loudnorm, AAC 192k.
- Voice in this skill is edge-tts, not Kokoro TTS. Word timings for captions come from kit/words.py (Parakeet) or from transcription plus hand fix.
