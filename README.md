# Arcane Hands

Cast spell circles with your bare hands. A single-file web app that tracks your hands through the webcam with **MediaPipe Hands** and draws spinning, glowing magic circles and sparking portals with **p5.js** and Canvas 2D.

**Live demo:** https://ameer-sys.github.io/arcane-hands/

## Gestures
| Gesture | Effect |
|---|---|
| ✋ Open palm | A layered spell circle forms on your palm, spins, tilts with your hand, and throws off sparks |
| ✌️ + ☝️ Two fingers up on one hand, other hand traces a circle in the air | Opens a portal with a molten, sparking rim and a nebula on the other side |
| ✊ Hold a fist (~0.4 s) | Seals the nearest portal |

Keys: `V` toggles the camera feed (off = dark mode with glowing hand silhouettes), `X` seals all portals, `H` hides the panel.

## How it works
- **Gesture detection:** a finger counts as extended when its tip is farther from the wrist than its middle joint. An open palm, a point and a fist are combinations of that, debounced over a few frames.
- **Spell circle:** four layers (rune ring, tick ring, sacred geometry, core sigil) are drawn **once** into offscreen sprites with the glow baked in. Each frame only rotates and composites them, so the effect stays cheap. The runes are procedurally generated glyphs, not real symbols.
- **Palm tilt:** the circle is drawn in an affine frame built from the palm's knuckle line and wrist-to-knuckle axis, so it foreshortens as you tilt your hand.
- **Portal detection:** tracing only counts while your other hand holds two fingers up (embers swirl around those fingertips to show it's ready). The fingertip trail is then checked for a closed loop: the end returns near an earlier point, the radius stays fairly uniform, and the path sweeps at least ~290° around its centre.
- **Sparks:** additive streaks with drag and gravity, coloured white-hot → gold → orange → red as they age. They use no `shadowBlur`, so thousands of them stay smooth.

## Run locally
Camera access needs `https://` or `localhost`:
```bash
python3 -m http.server 8000
# open http://localhost:8000
```

All processing happens in your browser. No video leaves your device.
