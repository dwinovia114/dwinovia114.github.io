# Belajar Makharijul Huruf — Episode 02: Al-Jauf (Rongga Mulut) · versi landscape 16:9

Video edukasi 2D motion graphic **16:9, 1920×1080**, 30 fps untuk @alkindi.islamicschool.
Versi landscape dari `video/makharijul-huruf-ep02/` (voice-over ElevenLabs dan timeline sama). Kepala anatomi di kiri, kartu dan teks di kanan. Tulisan Arab memakai **Traditional Arabic** (`assets/fonts/trado.ttf`, `tradbdo.ttf`, disediakan Dwi dari Windows); bila file itu tidak ada, otomatis kembali ke Noto Naskh Arabic. Kelanjutan Episode 01, dengan gaya, ilustrasi kepala, header, dan subtitle yang sama. Tanpa musik latar, hanya voice-over dan sound effect.

| file | isi |
|---|---|
| `lines.json` | semua kalimat voice-over: id, scene, teks ucapan, teks subtitle |
| `score.js` | timeline: panjang scene menyesuaikan rekaman, event animasi & SFX |
| `film.js` | visual: cover, header, 8 scene, subtitle, username |
| `song.js` | voice-over + SFX |
| `tools-el-split.py` | memotong rekaman per scene (`assets/el/s1..s8.mp3`) menjadi `assets/vo/<id>.wav` |
| `tools-vo.py` | voice-over TTS lokal (Piper), dipakai sebagai pengganti sementara |
| `NASKAH-VOICEOVER.md` | naskah + teks siap tempel untuk ElevenLabs |

Render ulang:

```bash
python3 tools-el-split.py
node song.js && node engine/render.js video && node engine/render.js mux
```
