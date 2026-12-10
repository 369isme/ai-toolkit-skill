---
name: ai-toolkit-skill
description: 'Toolkit skill universal untuk AI — gabungan 8 sumber jadi 1 alur: operasi agen, pra-produksi video, prompt video, animasi pendek, rakit FFmpeg, subtitle WhisperX, tim AI, dan bank prompt. Bisa dipakai di Muse, Claude, ChatGPT, Gemini, Cursor.'
---

# AI Toolkit Skill

Satu skill, satu alur kerja. Jangan lompat tahap. Minta persetujuan user di titik kunci sebelum generate / render / publish.

## Prinsip

1. **Jujur, tanpa status palsu.** Jangan tulis "Terhubung", "Selesai", atau angka kuota kalau belum diverifikasi nyata.
2. **Bahasa Indonesia** sebagai bahasa kerja, istilah teknis tetap dalam bahasa aslinya (prompt, storyboard, keyframe, dan lain-lain).
3. **Satu alur, delapan tahap.** Setiap tahap punya output yang bisa dicek sebelum lanjut.
4. **Tool pendukung bukan skill.** FFmpeg dan WhisperX adalah program yang diinstal terpisah, bukan kode yang disalin ke repo ini.
5. **Kredit sumber.** Setiap tahap merujuk ke repo aslinya di `CREDITS.md`. Jangan klaim karya orang lain sebagai karya sendiri.

## Alur kerja — 8 tahap

### Tahap 1 — Operasi agen yang rapi
Sumber: muse-agent-operations-kit
Tujuan: Muse / AI bekerja rapi jangka panjang, bukan sekali jadi lalu berantakan.

- Tulis rencana kerja singkat sebelum mulai: tujuan, output, batasan.
- Setelah selesai, verifikasi hasil sendiri: cek file ada, bisa dibuka, sesuai permintaan.
- Kalau ada bug, catat: apa yang salah, penyebabnya, perbaikannya, lalu verifikasi ulang.
- Buang aturan / catatan lama yang sudah tidak dipakai. Jangan menumpuk aturan.
- Output: rencana + hasil verifikasi.

### Tahap 2 — Pra-produksi: ide jadi naskah & storyboard
Sumber: muse-video-skill
Tujuan: ide mentah jadi naskah, storyboard, dan arahan visual sebelum generate.

- Pakai 6 peran: sutradara, penulis, kamera, art, VFX, suara.
- Output wajib: logline 1 kalimat, naskah per adegan, storyboard per adegan (visual + kamera + suara + durasi), dan daftar karakter yang dikunci (penampilan, warna, ciri khas).
- Kunci karakter di awal. Karakter tidak boleh berubah di tengah jalan.
- Quality gate: user setuju naskah + storyboard dulu, baru lanjut ke prompt.
- Template: `templates/naskah-storyboard.md`

### Tahap 3 — Prompt video 6 bagian
Sumber: muse-video-prompt-skill
Tujuan: prompt yang konsisten antar klip, siap generate di Muse Video atau model video lain.

Template 6 bagian, selalu dalam urutan ini:
1. Subjek / karakter
2. Aksi
3. Lingkungan / latar
4. Kamera & gerakan kamera
5. Pencahayaan & gaya visual
6. Suasana / mood & audio

- Satu klip = sekitar 10 detik. Video 30 detik+ dibuat dari beberapa klip yang disambung.
- Tulis prompt dalam bahasa Inggris untuk model video, simpan juga versi Indonesianya sebagai catatan.
- Template: `templates/video-prompt-6-bagian.md`
- Contoh prompt siap pakai: lihat `references/08-bank-prompt.md` — jangan salin mentah, sesuaikan dengan karakter dan cerita user.

### Tahap 4 — Animasi pendek sampai MP4
Sumber: Muse-animated-short-film
Tujuan: film animasi pendek end-to-end, dari ide sampai file MP4.

Pipeline 8 langkah:
1. Kumpulkan input (ide, referensi, durasi target)
2. Kunci karakter (character sheet)
3. Story bible / naskah
4. Keyframes per adegan
5. Mega prompt per adegan (gabungan Tahap 2 + Tahap 3)
6. Generate video per klip
7. Voice-over / narasi
8. Rakit film (lanjut ke Tahap 5)

- Minta persetujuan user di titik kunci: karakter dikunci, naskah selesai, keyframe selesai.
- Contoh alur lengkap: `examples/contoh-alur-30-detik.md` dan referensi "The Last Lantern" (8 adegan, gaya 2D Disney/Pixar) di `references/04-animasi-pendek.md`.

### Tahap 5 — Rakit video dengan FFmpeg
Sumber: FFmpeg (tool, bukan skill)
Tujuan: gabung klip, potong, tambah audio, export MP4 final.

- FFmpeg harus diinstal terpisah di komputer user. Repo ini tidak menyertakan kode FFmpeg.
- Tugas umum: gabung klip berurutan, samakan resolusi (misalnya 720x1280 vertikal 9:16), tambah musik / voice-over, tambah subtitle (dari Tahap 6), export MP4.
- Selalu cek hasil dengan `ffprobe`: durasi, resolusi, ada suara atau tidak.
- Perintah contoh ada di `references/05-rakit-ffmpeg.md`. Sesuaikan nama file dan resolusi dengan proyek user.
- Jangan klaim video selesai kalau file MP4 belum bisa diputar sampai habis.

### Tahap 6 — Subtitle & transkrip dengan WhisperX
Sumber: whisperX (tool, bukan skill)
Tujuan: suara jadi teks dengan timestamp per kata, untuk subtitle dan transkrip.

- WhisperX harus diinstal terpisah (Python). Repo ini tidak menyertakan kode WhisperX.
- Hasil: transkrip + timestamp per kata + pemisahan pembicara (diarization) kalau ada banyak orang.
- Pakai hasil ini untuk subtitle SRT / VTT, lalu gabungkan ke video di Tahap 5.
- Kalau transkrip ragu-ragu di satu kata, tandai, jangan ditebak diam-diam.
- Panduan: `references/06-subtitle-whisperx.md`

### Tahap 7 — Tim AI
Sumber: muse4ai
Tujuan: ubah akun AI jadi "karyawan AI" yang punya identitas, memory, dan skill sendiri.

- Buat peran dulu, misalnya scriptwriter, designer, researcher. Satu peran = satu identitas + satu tugas utama.
- Setiap karyawan punya: nama peran, instruksi kerja, memory / catatan, dan skill yang boleh dipakai.
- Tugas diberikan lewat Claude / ChatGPT / Cursor / agen lain via MCP, REST, atau CLI.
- Data tersimpan lokal di komputer user. Pindah profil ke akun lain harus membawa identitas + memory-nya, bukan mulai dari nol.
- Ini aplikasi pihak ketiga, bukan dari Meta. Jangan klaim sebagai fitur resmi Muse.
- Panduan: `references/07-tim-ai.md`

### Tahap 8 — Bank prompt
Sumber: muse-video-prompts
Tujuan: cari contoh prompt nyata yang sudah terbukti, untuk ditiru cara menulisnya.

- Koleksi 204-205 prompt Muse Video asli dari X, lengkap dengan kredit kreator dan link postingan aslinya.
- Cari per kategori: Boyfriend POV, selfie/vlog, dance, fashion, transisi outfit, fantasi, sinematik, multi-klip panjang.
- Aturan pakai: tiru strukturnya, ganti subjek / karakter / latar dengan proyek user. Jangan klaim prompt orang lain sebagai prompt sendiri, dan cantumkan kredit kalau dipublikasikan.
- Indeks kategori: `references/08-bank-prompt.md`

### Tahap 9 — Auto-clip: video panjang jadi klip pendek (tambahan asli)
Tujuan: 1 video panjang jadi sampai 10 klip vertikal ber-caption, lalu dijadwalkan ke banyak platform.
- Cari momen yang berdiri sendiri, satu klip = satu ide, 30-60 detik.
- Potong vertikal 9:16 dengan FFmpeg, tambah subtitle dari Tahap 6.
- Tulis caption + hashtag beda gayanya per platform.
- Simpan draft dulu, cek satu per satu, baru jadwalkan.
- Batasan jujur: tool auto-clip berbayar bisa terkunci di trial — jalan keluar gratisnya potong manual dengan FFmpeg.
- Panduan: `references/09-auto-clip-auto-post.md`, contoh: `examples/contoh-auto-clip.md`

### Tahap 10 — Diorama miniatur (tambahan asli)
Tujuan: video / gambar gaya diorama miniatur seperti Pasar Pagi.
- Selalu tulis "miniature diorama" di prompt, kunci skala dan pencahayaan.
- Tanpa watermark. Cerita harus maju, bukan loop.
- Panduan: `references/10-diorama-miniatur.md`, contoh: `examples/contoh-pasar-pagi.md`

## Contoh asli dari proyek user
Bukan dari repo sumber — ini yang membuat skill ini beda:
- `examples/contoh-leo-stickman.md` — Leo kurir stickman, 5 adegan, topi hijau + syal merah dikunci
- `examples/contoh-pasar-pagi.md` — Pasar Pagi diorama miniatur, 3 adegan, cerita maju
- `examples/contoh-auto-clip.md` — Video panjang jadi klip pendek ber-caption
- `examples/contoh-alur-30-detik.md` — Contoh alur 30 detik umum

## Checklist verifikasi akhir

Sebelum menyerahkan hasil ke user, cek semua ini:
- [ ] Naskah + storyboard disetujui user
- [ ] Karakter konsisten di semua klip
- [ ] Setiap klip dicek frame-nya (bukan cuma klaim "sudah bagus")
- [ ] Video final bisa diputar sampai habis, durasi dan resolusi sesuai
- [ ] Subtitle sinkron dengan suara
- [ ] Tidak ada status / angka palsu
- [ ] Kredit sumber dicantumkan kalau memakai contoh dari bank prompt

## Cara pakai di AI lain

Skill ini ditulis agar bisa dipakai di luar Muse:
- Di Claude / ChatGPT / Gemini: salin `SKILL.md` + template yang dibutuhkan ke chat, lalu ikuti Tahap 1-8 berurutan.
- Di Claude Code / Cursor: simpan repo ini sebagai referensi proyek, panggil tahap yang dibutuhkan per tugas.
- Bagian yang khusus Muse Video (generate video) bisa diganti model video lain — template prompt 6 bagiannya tetap sama.

## File di repo ini

- `SKILL.md` — skill master ini
- `README.md` — pengenalan repo
- `CREDITS.md` — 8 sumber asli + lisensi
- `templates/` — template naskah, prompt 6 bagian, mega prompt, checklist
- `references/` — penjelasan detail tiap tahap
- `examples/` — contoh alur 30 detik
