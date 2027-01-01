# Combined Video Skill: Usage Guide

## How to Use This Skill

### Step 1: Provide Topic and Preferences

Masukkan topik video melalui template:

```
Topic: [topik video]
Audio duration: [detik]
Preferred style: "one-take diorama" OR "hybrid blueprint cutaway"
Must-include details: [1-2 fakta/angka/objek spesifik]
Language: Bahasa Indonesia atau English
```

**Contoh:**
```
Topic: Kabel charger putus
Audio duration: 60 detik
Preferred style: one-take diorama
Must-include details: spring 3 cm, 2 tahun tahan, solder di colokan
Language: Bahasa Indonesia
```

### Step 2: Skill Processes Your Input

Skill akan secara otomatis:

1. **Tulis narasi** dengan struktur "tapi/therefore" (but/therefore)
   - Setiap angka dieja huruf (2 → "dua", 24 → "dua puluh empat", 80% → "delapan puluh persen")
   - Waktu target dihitung berdasarkan 13 karakter/detik (Bahasa Indonesia konservatif)
   - Hard cap 90 detik, target 60-85 detik

2. **Outline beat** dengan transisi "tapi" atau "maka"
   - Setiap beat 3-7 detik
   - Total beat sesuai durasi audio

3. **Peta visual ke 9 pillar easy-explainer-3d-style**
   - Background/latar belakang
   - Pencahayaan (harian/emosi/blueprint)
   - Karakter & aktor
   - Sudut kamera (5 pilihan)
   - Gerak objek build-on grammar
   - Transisi (seamless/hard cut)
   - Visual effects (partikel, bloom, DOF)
   - Detail animasi (micro-details)
   - Editing smoothness (problem→solution loop)

4. **Buat timeline schema JSON**
   - Setiap beat memiliki: camera angle, lighting, transition, spawned assets, VFX, caption
   - Ready untuk diimplementasikan ke Three.js atau pipeline lainnya

### Step 3: Dapatkan Output

Output yang Anda dapatkan:

1. **Script Narasi Lengkap** (dengan struktur tapi/therefore, angka dieja huruf)
2. **Timeline JSON** per beat (seperti yang terlihat di `templates/timeline-schema.json`)
3. **Rencana Visual Lengkap** (semua 9 pillar sudah diterapkan per beat)
4. **Checklist Verification** (pastikan semua requirement terpenuhi)

### Step 4: Implementasi

Timeline JSON hasil skill ini bisa langsung digunakan untuk:
- Three.js scene setup
- Manual video editing workflow
- Input ke video production pipeline lainnya
- Referensi untuk animator/editor

### Contoh Output Parsial (untuk topic "kabel charger putus", 60 detik)

**Narasi sample:**
"Kabel charger putus di tangan kamu. Tapi kabel ini baru dua tahun pakai, nggak mungkin putus begitu saja. Makanya kamu butuh replacement, tapi spring tiga sentimeter dari colokan lama masih bisa dipakai. Ternyata solder di colokan rusak lebih cepat dari kabelnya. Jadi, pasang spring baru di colokan dan ganti kabel jika sudah usianya dua tahun."

**Timeline beat 1:**
- index: 1
- narration_text: "Kabel charger putus di tangan kamu."
- duration_seconds: 5
- camera_angle: "establishing_3/4_isometric"
- lighting_state: "daytime warm key"
- transition_type: "none (opening)"
- spawned_assets: ["character with phone"]
- vfx_effects: ["device glow"]
- caption_text: "Kabel charger putus"
- caption_highlight_word: "Kabel"

**Narasi beat 2:**
- narration_text: "Tapi kabel ini baru dua tahun pakai, nggak mungkin putus begitu saja."
- duration_seconds: 6
- camera_angle: "low_angle_closeup"
- lighting_state: "daytime warm key"
- transition_type: "cutaway_dive"
- spawned_assets: ["character examining cable"]
- vfx_effects: ["cable highlight"]
- caption_text: "Tapi kabel baru dua tahun"

... and so on for 12-17 beats totaling ~60 detik

### Tips & Trik

1. **Audio terlebih dahulu**: Karena Anda mengirim audio eksternal, disarankan reken durasi audio terlebih dahulu sebelum meminta skill. Skill akan menyesuaikan narasi dan beat count berdasarkan durasi yang Anda beritahukan.

2. **Fakta spesifik penting**: Kolom "Must-include details" adalah tempat 1-2 fakta/angka/objek HANYA topik ini. Fakta ini akan:
   - Dipakai di narasi (jaga agar tidak generic)
   - Dipetakan ke visual assets (spawned_assets di timeline)
   - Digunakan untuk caption highlighting

3. **Rotate style**: Jika sudah membuat video sebelumnya dengan skill ini, pilih style yang BERBEDA dari skill sebelumnya (one-take vs hybrid blueprint, atau sebaliknya) sesuai anti-template rule.

4. **Caption selalu dicek**: Setiap beat memiliki caption_text. Pastikan kata-highlight(word) sesuai yang sedang dibaca pada saat beat itu.

5. **Waktunya konservatif**: Gunakan 13 karakter/detik untuk perhitungan awal Bahasa Indonesia. Jika audio Anda lebih lambat, skill akan menyesuaikan jumlah beat, bukan mempercepat narasi.