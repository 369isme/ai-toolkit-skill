# Kredit — 8 Sumber Asli

Repo ini adalah versi gabungan yang ditulis bersih, bukan salinan kode mentah dari repo di bawah. Setiap bagian merujuk ke sumbernya. Terima kasih kepada para pembuatnya.

## 1. muse-agent-operations-kit
- Repo: https://github.com/Chisiki1/muse-agent-operations-kit
- Pembuat: Chisiki1
- Lisensi: MIT
- Isi: Kit dokumen panduan operasi Muse pribadi jangka panjang — perbaikan diri, verifikasi hasil, rutinitas, defect discovery, defect fixing & verification loop.
- Dipakai di skill ini: Tahap 1 — Operasi Agen.

## 2. muse-video-prompt-skill
- Repo: https://github.com/masonmosen/muse-video-prompt-skill
- Pembuat: masonmosen
- Lisensi: MIT
- Isi: Workflow prompt engineering untuk Muse Video — template 6 bagian, sambung klip ±10 detik jadi 30 detik+, jaga konsistensi karakter, verifikasi dengan ekstrak frame.
- Dipakai di skill ini: Tahap 3 — Prompt Video.

## 3. muse-video-skill
- Repo: https://github.com/LuoJiangYong/muse-video-skill
- Pembuat: LuoJiangYong
- Lisensi: MIT
- Isi: Skill pra-produksi video — kru film virtual 6 peran (sutradara, penulis, kamera, art, VFX, suara), 38 contoh kasus, ide jadi naskah / storyboard / arahan visual / prompt.
- Dipakai di skill ini: Tahap 2 — Pra-Produksi.

## 4. Muse-animated-short-film
- Repo: https://github.com/sonlovinbot-team/Muse-animated-short-film
- Pembuat: sonlovinbot-team
- Lisensi: MIT
- Isi: Skill film animasi pendek end-to-end di Muse AI — pipeline 8 tahap dari ide sampai MP4, contoh film "The Last Lantern" (8 adegan, gaya 2D Disney/Pixar).
- Dipakai di skill ini: Tahap 4 — Animasi Pendek.

## 5. FFmpeg
- Repo: https://github.com/FFmpeg/FFmpeg
- Pembuat: FFmpeg team
- Lisensi: LGPL / GPL (lihat repo aslinya)
- Isi: Library dan tools open-source untuk memproses audio, video, subtitle, dan metadata. Mirror resmi dari git.ffmpeg.org.
- Dipakai di skill ini: Tahap 5 — Rakit Video. FFmpeg diinstal terpisah, tidak disertakan sebagai kode di repo ini.

## 6. whisperX
- Repo: https://github.com/m-bain/whisperX
- Pembuat: m-bain
- Lisensi: BSD-2-Clause
- Isi: Transkripsi suara-ke-teks berbasis Whisper OpenAI, dengan timestamp per kata dan diarization pembicara, lebih cepat via faster-whisper + wav2vec2 alignment.
- Dipakai di skill ini: Tahap 6 — Subtitle. WhisperX diinstal terpisah, tidak disertakan sebagai kode di repo ini.

## 7. muse4ai
- Repo: https://github.com/andrew-babo/muse4ai
- Pembuat: andrew-babo
- Lisensi: MIT
- Isi: Aplikasi desktop open-source yang mengubah akun Muse jadi "karyawan AI" — punya identitas, memory, dan skill sendiri. Bisa diberi tugas via Claude / ChatGPT / Cursor / agen lain via MCP, REST, atau CLI. Data local-first.
- Dipakai di skill ini: Tahap 7 — Tim AI. Ini aplikasi pihak ketiga, bukan dari Meta.

## 8. muse-video-prompts
- Repo: https://github.com/apimodels/muse-video-prompts
- Pembuat: apimodels
- Lisensi: CC-BY-4.0
- Isi: Kumpulan 204-205 prompt Muse Video asli dari X, lengkap dengan kredit kreator dan link postingan aslinya. Satu file per prompt + data JSON.
- Dipakai di skill ini: Tahap 8 — Bank Prompt. Kalau memakai contoh dari sini, cantumkan kredit kreator aslinya (sesuai CC-BY-4.0).

---

Repo gabungan ini (`ai-toolkit-skill`) berlisensi MIT. Lisensi tiap sumber di atas tetap berlaku untuk karya aslinya masing-masing.
