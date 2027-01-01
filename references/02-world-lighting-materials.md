# World Lighting & Materials

## Background & Layers

- Bangun diorama kompak readable (suburban yard, resort pool, cabin lawn, alpine mountain)
- Lapisi latar: pohon low-poly/stilais, bukit silhouette hazy, dome langit gradient dengan awan waistik
- Cadang underground/interior cross-sections: lapisan soil strata, tembok tunnel concrete
- Gunakan lantai grid blueprint gelap untuk "how/why" physics moments
- Jangan biarkan dead empty voids di belakang subjek utama

## Daytime Hero Look

- High-contrast warm key `DirectionalLight` (elevated ~45-55°, casting crisp `PCFSoftShadowMap` shadows)
- Cool sky `HemisphereLight`
- Subtle `envMap` reflections pada kaca, air, metal rims, dan solar panels

## Emotional/Climax Lighting Shifts (Diegetic)

- Transisi lighting sepanjang narasi: Sunny Day → Overcast/Storm → Sunset Gradient → Starry Blue-Hour Night
- Emisi payoff (lava glow, house windows, LEDs, sparks, battery bars) pop pada klimaks

## Blueprint Mode

- Soft neutral studio rim + single sharp key shadow ke grid floor
- Warna: #0F273B → #4C6E81 palette