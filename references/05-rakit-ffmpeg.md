# 05 — Rakit Video dengan FFmpeg

Sumber: FFmpeg (FFmpeg team, LGPL/GPL)

## Untuk apa?
Gabung klip, potong, samakan resolusi, tambah audio, export MP4 final.

## Penting
FFmpeg adalah tool yang diinstal terpisah di komputermu. Repo ini tidak menyertakan kode FFmpeg.

Cek instalasi:
```
ffmpeg -version
ffprobe -version
```

## Tugas umum
- Gabung klip berurutan jadi satu video.
- Samakan resolusi, misalnya 720x1280 vertikal 9:16.
- Tambah musik / voice-over.
- Tambah subtitle dari Tahap 6.
- Cek hasil dengan ffprobe: durasi, resolusi, ada audio atau tidak.

## Contoh pola perintah (sesuaikan nama file)
```
# Gabung klip (buat daftar dulu di list.txt, satu baris per file: file 'klip1.mp4')
ffmpeg -f concat -safe 0 -i list.txt -c copy gabungan.mp4

# Cek hasil
ffprobe gabungan.mp4

# Tambah subtitle SRT ke video
ffmpeg -i gabungan.mp4 -vf subtitles=subtitle.srt -c:a copy final.mp4
```

## Aturan
Jangan klaim video selesai kalau file MP4 belum bisa diputar sampai habis.
