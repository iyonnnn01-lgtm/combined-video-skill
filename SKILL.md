---
name: combined-video-skill
description: Skill kombinasied narasi cerita + desain video explainer 3D vertikal 9:16. Membuat narasi yang alami (struktur tapi/therefore) dan merencanakan scene video 3D dengan pillar visual (lighting, camera, transitions, VFX, captions). Output: script narasi + rencana scene per beat + timing audio + spesifikasi visual video. Ideal untuk Reels, TikTok, Shorts ≤90 detik. Audio disediakan pengguna secara eksternal.
---
# Combined Video Skill: Narration + 3D Visual Plan

Skill ini menggabungkan dua pendekatan:
1. **Narration script** - cerita yang dibaca suara, alami dengan struktur "tapi/therefore"
2. **Easy Explainer 3D style** - desain visual video vertikal 9:16 di Three.js dengan pillar estetis

Skill ini dipakai ketika pengguna ingin membuat video pendek (Reels/TikTok/Shorts) dengan narasi suara yang akan disediakan sendiri, dan butuh rencana visual lengkapnya.

## Input yang Dibutuhkan

Masukkan topik video melalui template permintaan:

```
Topic: [topik video, misal: "kabel charger putus"]
Audio duration: [durasi audio yang akan dipakai, misal: "60 detik"]
Preferred style: [pilih satu: "one-take diorama" OR "hybrid blueprint cutaway"]
Must-include details: [1-2 fakta/angka/objek spesifik HANYA topik ini]
Language: [Bahasa Indonesia atau English]
```

## Proses Kerja

### Tahap 1: Tulis Narasi dengan Struktur "Tapi/Terhadap"

Ikuti tahap narasi skill narasi:

1. **Keputusan tujuan video**:
   - **Takeaway**: satu kalimat penutup pemikir utama viewer
   - **Pertanyaan pembuka**: apa yang viewer mau tahu? Akhir video menjawab
   - **Audience**: siapa viewer dan apa yang mereka ketahui

2. **Outline beat dengan "tapi" dan "maka"**:
   - List beat, satu ide masing-masing
   - Setiap transisi antara pasangan beat wajib **"tapi"** (komplikasi, kontras) atau **"maka"** (konsekuensi, alasan, hasil)
   - Jangan gunakan "dan then" brut. Tulis ulang beat atau potong

3. **Tulis sebagai satu teks terus**:
   - Tulis narasi sebagai teks satu aliran, sebagaimana Anda membicarakan dengan teman
   - Baru kemudian bagi menjadi scene/scene

4. **Aturan suara lisan**:
   - Kalimat lengkap: simpan subjek, kata kerja, artikel, konjungsi
- **Ide per kalimat**: potong kalimat panjang menjadi dua, jangan potong kata per kata
- **Salah satu ide per kalimat**: maksimum 20 kata per kalimat
- **Bahasa sehari-hari**: gunakan kontraksi dan bentuk santai, bicarakan dengan "you"
- **Kata penekanan di akhir**: kata baru atau kejutan taruh di akhir kalimat
- **Penanda posisi**: ceritakan di mana kita sekarang ("dan satu-satunya yang kuat...", "begitu jadi bagaimana menghangatkan pemie?")

**Angka wajib ditulis huruf**: Semua angka **harus** dieja penuh: "2" → "dua", "24" → "dua puluh empat", "3 cm" → "tiga sentimeter", "80%" → "delapan puluh persen". **Jangan pernah tulis digit** di narasi yang akan dibaca.

5. **Tatami waktu**:
   - Ukur kecepatan suara: karakter per detik. TTS Indonesia rata-rata 14 karakter/detik, gunakan 13 karakter/detik konservatif untuk perhitungan awal.
   - Hard cap: **90 detik** kecuali user minta lain. Target 60–85 detik.
   - Jika terlalu panjang: hapus beat utuh, bukan potong kata per kata per kalimat.

6. **Buka-isi-tutup loop**:
   - **Buka (3 detik pertama)**: namai topik, bangun pertanyaan. Tidak sapaan, tidak "di video ini".
   - **Middle**: sekitar tengah, tjah re-hook.ingatkan viewer yang masih coming ("dan yang terkuat masih akan datang") atau naikkan taruh.
   - **Urutan**: letak poin kedua-baik pertama dan poin terbaik terakhir.
   - **Tutup**: jawab pertanyaan pembuka, lalu satu panggil to action (kecuali gaya bru3D/codebruh yang tutup dengan line cerita spesifik, tidak CTA default).

7. **Baca teriak dan perbaiki**:
   - Baca narasi pada kecepatan nyata. Tandai setiap tempat terelset, habit napas atau harus baca ulang, lalu tulis ulang kalimat tersebut.

### Tahap 2: Pencahayaan Rencana Visual 3D

Setiap beat narasi dipetakan ke scene visual sesuai pillar easy-explainer-3d-style:

**Pillar 1: Background (Latar Belakang)**
- Bangun diorama kompak readable (rumah tangga, kolam, kandang unggas, kebun, gunung alpine)
- Lapisi latap latar: pohon low-poly/stilais, bukit silhouette hazy, dome langit gradient dengan awan waistik
- Jangan biarkan ruang kosong di belakang subjek utama

**Pillar 2: Lighting (Pencahayaan)**
- **Hari**: Lighting key panas kontras `DirectionalLight` (angkat 45-55°), HemisphereLight cold, `envMap` refleksi pada kaca, air, logam
- **Emosi/klimaks**: Transisi lighting diegetis sepanjang cerita (Hari → Kabut/Hujan → Senja Gradient → Bintang Biru Malam) sehingga bayangan emisi (lapis lava, jendela rumah, LED, firedar, bar baterai) pop pada klimaks
- **Mode blueprint**: Studio netral lembut single key shadow ke lantai grid hitam-biru (#0F273B → #4C6E81)

**Pillar 3: Characters (Karakter)**
- Karakter semi-chunky mid/low-poly (pakaian tereny cantik: baju biru laut + jeans atau baju renang biran)
- Karakter **fungsi, tidak mengganggu**: nampak 3-6 detik pertama, mundur/memperkecil durung timelapse mesin/geometri kembali, kembali untuk reaksi akhir
- Kendaraan/mesin (TBM, truk buangbau, kereta metro) bisa jadi "hero character" kalau manusia tidak dibutuhkan

**Pillar 4: Camera Angles (Sudut Kamera)**
- **Komposisi 9:16 vertikal**: Tahan subjek di banding vertikal safe tengah (y = 25%-70%) sehingga langit/context atas bernapas dan caption di y = 72%-82% tidak obscuring aksi krusial
- **5 sudut pilihan** yang diutarot:
  1. Establishing high 3/4 isometric-ish view (subjek + tujuan terlihat bersamaan)
  2. Low-angle hero close-up (stakes, height comparison, LCD, guage)
  3. Overhead top-down plan view (loop, twin tunnel, perimeter barrier)
  4. Side orthographic-feeling cross-section (dermah dalam atau tunnel bor)
  5. Follow-cam chase / front-3/4 riding view (dinamis: slide/kereta)

**Pillar 5: Object Movement (Gerak Objek)**
- **Build-on grammar**: Bagian yang baru disebut muncul pada cues drop-in, slide-in, spiral-ring stack, extrude/grow along spline, atau scale overshoot (`backOut`). Jangan muncul secara paksa di `scale = 1`.
- **Gerak mekanis fisik legibel**: turbine berputar, cutterhead TBM, konveyor bergelombang, gerbang diverter bergelombang, plane air naik, rak solar tilt, lekaran terowongan soil flap.

**Pillar 6: Transitions (Transisi)**
- Default ke **transisi dalam-langung seamless**:
  - Push-in/pull-back/spline orbit kontinuer
  - **Cutaway terrain/wall dive** (dinding depan fade atau slab face revealing soil layers di bawah lip grass)
  - **Cloud fly-through/sky zoom-out** (for macro scale jump seperti backyard → Earth/Sun → backyard)
- **Hard cut** hanya ketika berpindah antara *Real World* dan *Blueprint Explainer Studio* (atau beat reaksi cepat)

**Pillar 7: Visual Effects (EFX)**
- Partikel stylized, klaritas tinggi over realism: air splashes & ripple rings diagonal, rain streaks + impact ground rings, steam wisps, electric sparks (`AdditiveBlending` + white flash), soil/rock debris chunks, heat color tint shifting ke orange-red (28°C → 50°C)
- **Bloom** selektif pada emissives (lapis lava, LED, firedar, night windows) dan **Depth-of-Field (Bokeh)** saat shot callout/measurement ketat
- **Diegetic UI** melalui `CanvasTexture` (LCD screen, battery bar, analog power needle) + minimal **screen-space glass pills** dengan yellow connector lines (`#FFE033`) + circular PiP magnifying bubble (`YOUR YARD`) untuk scale jump

**Pillar 8: Animation Detail (Detail Animasi)**
- **Micro-details jual kualitas**: Phillips-head screw pada panel, chrome pipe clamp, cooling vent, glass ref on doors, water caustics, rock crack sebelum collapse, dirt film rins off solar panels, meniscus bubble di dalam cross-section tube
- **Word-by-word highlighted captions**: Bold white sans-serif dengan outline tebal hitam; kata yang sedang dibacah dinanti kuning (`#FFE033`), tengah dekat batas bawah ketiga

**Pillar 9: Editing Smoothness (Kehalusan Editing)**
- **Problem → Solution Beat Loop**: Setiap 4-7 detik temukan kelemahan yang jelas ("Tapi...") → visual failure instan (gravity stop you, air leak, battery overheat) → upgrade mekanis instan ("Jadi...")
- **Frame statis mati 0**: Ketika bicara over explanation, tetap gerakan kamera tipis/parallax, aliran air, pergerakan awan, atau particle ambience
- **Render loop deterministik**: Drive animasi dari `t = frameIndex / fps` (30 fps standar untuk one-take diorama; 60 fps untuk fisika/ Hard cut) menggunakan `easeInOutCubic`, `easeOutCubic`, dan slight `easeOutBack` modular snap-in
- **Audio leveling**: Target `-17.5 dB` mean volume (`-1.5 dB` max peak) dengan narasi berbunik, build/snap foley subtel (whoosh, rock thud, splash, electrical buzz, ding) synced ke visual keyframes

### Tahap 3: Membuat Timeline Schema (Rencana Scene per Beat)

Setelah narasi selesai dan beat outline, setiap beat (3-7 detik) diisi schema timeline:

```json
{
  "beat_index": 1,
  "narration_text": "Kabel charger putus di tangan kamu...",
  "duration_seconds": 5,
  "camera_angle": "establishing high 3/4 isometric",
  "lighting_state": "daytime warm key",
  "transition_type": "none (opening)",
  "spawned_assets": ["character charging phone"],
  "vfx": ["device glow"],
  "caption": "Kabel charger putus",
  "audio_sync": "word highlighting"
}
```

**Rule of thumb**: Setiap beat 3-7 detik, total video ≤90 detik. Minimal 12-17 kalimat (170-220 kata, 900-1100 karakter untuk Bahasa Indonesia target aman).

### Tahap 4: Verifikasi Checklist

Sebelum final:
- [ ] 1080×1920 vertical framing; safe zone respected untuk caption
- [ ] `0` hard cut (kecuali blueprint studio cutaway intentional)
- [ ] Gerakan subtil (kamera/partikel/air) di setiap detik
- [ ] Minimal satu dramatic lighting shift atau cross-section/scale reveal
- [ ] Setiap komponen yang narrasi memiliki entrace animasi eksplisit dan cue diegetic/HUD yang readable
- [ ] Deterministic `frameIndex / fps` playback ready untuk lossless PNG/WebM capture + FFmpeg MP4 mux
- [ ] Angka dalam narasi dieja huruf (tidak ada digit 0-9)
- [ ] Setiap transisi beat pakai "tapi" atau "maka", tidak "dan then"
- [ ] Story shape berbeda dari script sebelumnya (anti-template rule)
- [ ] Buka-tutup loop terpenuhi (pertanyaan dibuka,jawab di tutup)

### Template Permintaan

Masukkan topik dengan format:

```
Topic: [topik video]
Audio duration: [detik]
Preferred style: "one-take diorama" OR "hybrid blueprint cutaway"
Must-include details: [1-2 fakta/angka/objek spesifik]
Language: Bahasa Indonesia atau English
```

Contoh:

```
Topic: Kabel charger putus
Audio duration: 60 detik
Preferred style: one-take diorama
Must-include details: spring 3 cm, 2 tahun tahan, solder di colokan
Language: Bahasa Indonesia
```

Output yang dihasilkan:
1. **Script narasi** yang sudah diformat (struktur tapi/therefore, angka dieja huruf, waktu_target)
2. **Rencana scene per beat** dengan timestamp, camera angle, lighting, transition, VFX, caption timing
3. **Spesifikasi visual** lengkap (9 pillars applied)
4. **Timeline JSON** siap untuk diimplementasikan ke Three.js/render pipeline

---
*Skill ini menggabungkan antialgorithm principles dari mankidev/antialgorithm dengan 9 pillar easy-explainer-3d-style untuk menghasilkan video narasi yang tidak hanya cerita yang bagus tetapi juga visual yang konsisten dan profesional.*### Aturan Penulisan Angka
Semua angka dalam narasi wajib ditulis sebagai kata dalam Bahasa Indonesia (misal: 300.000 → tiga ratus ribu, 2.500 → dua ribu lima ratus). Aturan ini berlaku untuk semua narasi random fact dan narasi lainnya untuk menghindari kebingungan pembaca suara AI Indonesia.
