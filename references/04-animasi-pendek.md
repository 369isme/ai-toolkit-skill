# 04 — Animasi Pendek

Sumber: Muse-animated-short-film (sonlovinbot-team, MIT)

## Untuk apa?
Bikin film animasi pendek end-to-end, dari ide sampai file MP4 jadi.

## Pipeline 8 langkah
1. Kumpulkan input (ide, referensi, durasi target)
2. Kunci karakter (character sheet)
3. Story bible / naskah
4. Keyframes per adegan
5. Mega prompt per adegan
6. Generate video per klip
7. Voice-over / narasi
8. Rakit film pakai FFmpeg (lihat Tahap 5)

Template mega prompt: `templates/mega-prompt-animasi.md`

## Contoh: "The Last Lantern"
Film sampel di repo aslinya: 8 adegan, gaya 2D Disney/Pixar. Dipakai sebagai contoh alur lengkap — bukan untuk disalin ceritanya, tapi ditiru strukturnya: kunci karakter dulu, keyframe dulu, baru generate.

## Persetujuan user
Minta persetujuan di titik kunci: karakter dikunci, naskah selesai, keyframe selesai. Jangan generate semua klip sebelum 3 titik ini lolos.
