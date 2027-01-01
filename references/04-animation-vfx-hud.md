# Animation, VFX & HUD

## Object Movement: Build-on Grammar

- Setiap bagian yang baru disebut muncul pada cue dengan animasi drop-in, slide-in, spiral-ring stack, extrude/grow along spline, atau scale overshoot (`backOut`)
- Jangan muncul secara paksa di `scale = 1`
- Mekanis legibel: turbine berputar, cutterhead TBM, konveyor bergelombang, gerbang diverter bergelombang, plane air naik, rak solar tilt, lekaran terowongan soil flap

## Visual Effects (VFX) Recipes

- **Water effects**: Water splashes & concentric ripple rings, diagonal rain streaks + ground impact rings, rising steam wisps
- **Electric effects**: Electric arc sparks (`AdditiveBlending` + white flash), heat color tint shifting ke orange-red (28°C → 50°C)
- **Debris**: Soil/rock debris chunks
- **Rain rinse**: Dust/rock debris rinsed off solar panels

## Bloom & Depth-of-Field

- **Bloom** selektif pada emissives: lava, LEDs, sparks, headlights, night windows
- **Shallow DOF (Bokeh)** saat tight callout/measurement shots

## Diegetic UI via CanvasTexture

- LCD screens, battery bars, analog power needle
- Minimal screen-space glass pills dengan yellow connector lines (`#FFE033`)
- Circular PiP magnifying bubble (`YOUR YARD`) untuk scale jumps

## Word-by-Word Highlighted Captions

- Bold white sans-serif dengan outline tebal hitam
- Kata yang sedang dibacah dinanti kuning (`#FFE033`), tengah dekat batas bawah ketiga
- Tidak ada parenthesis, slash, symbol, atau abbreviation di caption