# AI Toolkit Skill

Satu toolkit skill universal — gabungan 8 sumber jadi 1 alur kerja.

Bisa dipakai di **Muse, Claude, ChatGPT, Gemini, Cursor**, bukan cuma Muse.

## Isinya apa?

| # | Bagian | Kegunaan singkat |
|---|--------|-----------------|
| 1 | Operasi Agen | Biar AI kerjanya rapi jangka panjang, bisa cek hasil sendiri, perbaiki bug, buang aturan usang |
| 2 | Pra-Produksi Video | Ide jadi naskah, storyboard, arahan visual — 6 peran kru film |
| 3 | Prompt Video | Template prompt 6 bagian untuk Muse Video, sambung klip 10 detik jadi 30 detik+ |
| 4 | Animasi Pendek | Pipeline 8 langkah dari ide sampai MP4, contoh "The Last Lantern" |
| 5 | Rakit FFmpeg | Gabung klip, potong, tambah audio, export MP4 — FFmpeg diinstal terpisah |
| 6 | Subtitle WhisperX | Suara jadi teks + timestamp per kata + pisah pembicara — WhisperX diinstal terpisah |
| 7 | Tim AI | Ubah akun AI jadi karyawan AI: scriptwriter, designer, researcher |
| 8 | Bank Prompt | 204-205 prompt Muse Video asli dari X, per kategori, siap ditiru |
| 9 | Auto-Clip (tambahan asli) | Video panjang jadi klip vertikal ber-caption, jadwalkan ke banyak platform |
| 10 | Diorama Miniatur (tambahan asli) | Gaya diorama miniatur seperti Pasar Pagi, tanpa watermark, cerita maju |

## Contoh asli dari proyek user

Bukan dari repo sumber — ini yang membuat skill ini beda dari aslinya:
- Leo Kurir Stickman — 5 adegan, topi hijau + syal merah dikunci
- Pasar Pagi Diorama Miniatur — 3 adegan, cerita maju
- Auto-Clip — video panjang jadi klip pendek ber-caption

## Alur kerja

```
Ide
 → Naskah & Storyboard (2)
 → Prompt 6 bagian (3 + contoh dari 8)
 → Generate & Animasi (4)
 → Rakit FFmpeg (5)
 → Subtitle WhisperX (6)
 → Verifikasi frame & defect loop (1)
 → Skala tim (7)
```

## Cara pakai

### Di Muse
Copas link repo ini ke chat Muse, atau salin isi `SKILL.md` ke chat. Ikuti Tahap 1-8 berurutan. Minta persetujuan di titik kunci sebelum generate / render.

### Di AI lain
Salin `SKILL.md` + template yang dibutuhkan. Template prompt 6 bagiannya sama untuk semua model video — ganti model generate-nya saja.

## Yang penting diketahui

- **Ini bukan copasan kode 8 repo.** Ini versi gabungan yang ditulis bersih, dengan fungsi yang sama dan kredit ke sumber aslinya di `CREDITS.md`.
- **FFmpeg dan WhisperX tidak disertakan sebagai kode.** Keduanya adalah tool yang diinstal terpisah di komputermu.
- **muse4ai adalah aplikasi pihak ketiga**, bukan dari Meta.
- **Tidak ada status palsu.** Jangan ada tulisan "Terhubung" atau angka kuota kalau belum diverifikasi nyata.

## Struktur repo

```
ai-toolkit-skill/
├── SKILL.md                  # skill master — baca ini dulu
├── README.md                 # file ini
├── CREDITS.md                # 8 sumber asli + lisensi
├── LICENSE                   # MIT
├── templates/
│   ├── naskah-storyboard.md
│   ├── video-prompt-6-bagian.md
│   ├── mega-prompt-animasi.md
│   └── checklist-verifikasi.md
├── references/
│   ├── 01-operasi-agen.md
│   ├── 02-pra-produksi-video.md
│   ├── 03-prompt-video.md
│   ├── 04-animasi-pendek.md
│   ├── 05-rakit-ffmpeg.md
│   ├── 06-subtitle-whisperx.md
│   ├── 07-tim-ai.md
│   └── 08-bank-prompt.md
└── examples/
    └── contoh-alur-30-detik.md
```

## Kredit

Lihat `CREDITS.md` untuk 8 repo sumber, pembuatnya, dan lisensinya masing-masing.

## Lisensi

MIT — lihat `LICENSE`.
