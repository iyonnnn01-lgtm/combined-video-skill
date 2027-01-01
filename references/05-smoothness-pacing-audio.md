# Smoothness & Pacing & Audio

## Problem → Solution Beat Loop

- Setiap 4-7 detik: clear flaw ("Tapi...") → visual failure instan (gravity stop you, air leak, battery overheat) → instant mechanical upgrade ("Jadi...")
- **Zero dead static frames**: Ketika bicara over explanation, tetap gerakan kamera tipis/parallax, aliran air, pergerakan awan, atau particle ambience

## Deterministic Render Loop

- Drive semua animasi dari `t = frameIndex / fps` (30 fps standar untuk one-take diorama; 60 fps untuk fisika/hard cut)
- Gunakan `easeInOutCubic`, `easeOutCubic`, dan slight `easeOutBack` modular snap-in

## Audio Leveling

- Target `-17.5 dB` mean volume (`-1.5 dB` max peak)
- Nabasi build/snap foley subtel: whoosh, rock thud, splash, electrical buzz, ding synced ke visual keyframes
- Speech clear, punchy, tidak dipercepat untuk memenuhi waktu