# 06 — Subtitle & Transkrip dengan WhisperX

Sumber: whisperX (m-bain, BSD-2-Clause)

## Untuk apa?
Suara rekaman jadi teks, dengan timestamp per kata — untuk subtitle dan transkrip.

## Penting
WhisperX adalah tool Python yang diinstal terpisah. Repo ini tidak menyertakan kode WhisperX.

## Kelebihan dibanding Whisper biasa
- Timestamp akurat per kata (pakai wav2vec2 alignment).
- Pisahkan pembicara (diarization, pakai pyannote) kalau ada banyak orang.
- Lebih cepat (klaim sampai 70x realtime dengan large-v2 via faster-whisper).
- Kurangi halusinasi pakai VAD.

## Alur pakai
1. Siapkan file audio / video.
2. Jalankan WhisperX (CLI atau Python) — pilih model sesuai kebutuhan, mulai dari yang kecil dulu kalau komputer lambat.
3. Hasil: transkrip + timestamp per kata + label pembicara.
4. Export ke SRT / VTT untuk subtitle.
5. Gabungkan subtitle ke video di Tahap 5 (FFmpeg).

## Aturan
Kalau ada kata yang transkripnya ragu-ragu, tandai. Jangan ditebak diam-diam lalu ditulis sebagai subtitle yang pasti.
