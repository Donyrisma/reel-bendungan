# Catatan Produksi — Reel "Bendungan: dari Gundukan Tanah ke Bendungan Raksasa"

Channel: Semua Tentang Dunia · Format: 1080×1920 (9:16) · 24 fps · 60,5 detik · MP4 5,38 MB (<10 MB)
Audio: VO edge-tts `id-ID-ArdiNeural` rate +15% · loudness −13,8 LUFS, true peak −1,1 dBTP (target ≈ −13 LUFS, TP ≤ −1,0) · musik & SFX orisinal (dibuat prosedural dengan numpy, tanpa sampel pihak ketiga).

## Alur konten (10 beat)
1. (0:00) Hook: beaver bikin bendungan dari ranting — nahan 3 miliar m³?
2. (0:06) Bendungan tertua tercatat: Ma'rib, gundukan tanah padat, tinggi 4 m, panjang 580 m.
3. (0:13) Masalah: tanah bocor, kayu roboh; Ma'rib jebol berulang kali, terakhir tahun 570 M.
4. (0:21) Gravity dam: beton nahan air pakai bobot sendiri.
5. (0:26) Kartu FOLLOW "Semua Tentang Dunia".
6. (0:30) Arch dam: dorongan air dibuang ke dinding tebing kiri–kanan.
7. (0:36) Spillway: kelebihan air dilepas biar puncak tak terlampaui.
8. (0:42) Turbin: air jatuh dari reservoir → listrik.
9. (0:47) Jatiluhur: nahan 3 miliar m³, reservoir terbesar di Indonesia.
10. (0:53) End card + CTA komentar + 3 bubble contoh komentar.

## Sumber angka (semua diverifikasi 14 Des 2026)
- **Ma'rib** — Wikipedia "Marib Dam": bendungan tanah pertama ±1750–1700 SM; tinggi awal 4 m; panjang 580 m; jebol berulang kali, kejadian terakhir 570 M. → dipakai di VO 2–3.
- **Hoover Dam** — Britannica & Wikipedia: tinggi 221 m; concrete arch-gravity; dibangun 1930–1936. → dipakai di chip visual "KAYAK HOOVER · 221 M".
- **Jatiluhur** — Wikipedia: tinggi 105 m; panjang 1.220 m; reservoir 3.000.000.000 m³ (terbesar di Indonesia); kapasitas 186,5 MW. → dipakai di VO 9 (3 miliar m³, kualitatif).

## Angka yang dibuang (konflik sumber)
- Kapasitas PLTA Jatiluhur: Wikipedia menulis **186,5 MW**, sumber lokal menyebut **187,5 MW**. Karena bertentangan, angka MW TIDAK dimasukkan ke VO — VO hanya menyebut "reservoir terbesar di Indonesia" (disepakati kedua sumber).
- Tahun tepat bendungan kayu pertama tidak ada konsensus → dibuka dengan analogi bendungan beaver (biologi, tanpa tahun) tanpa mengklaim tahun.

## Teknis render
- three.js r128 lokal + Chromium headless (`--use-angle=swiftshader`) screenshot per frame via CDP, ffmpeg concat → libx264 CRF 24, maxrate 1100 kbps, AAC 128k, +faststart.
- Caption karaoke per kata dari `kata.js` (perkiraan timing ±0,15 dtk dari durasi & jeda VO, metode bobot kata — timing tepat ElevenLabs tidak tersedia untuk edge-tts).
- Scene dioptimasi untuk SwiftShader: antialias off, shadowMap off — gaya low-poly flat shading tetap sesuai brand.
- **Kualitas visual: render native 1080×1920 penuh, bukan hasil upscale** — setara kualitas reel sebelumnya (TBM terowongan).
- Catatan sandbox: environment reset 3× saat produksi; pekerjaan dipulihkan penuh dari backup di storage; render dilakukan per-batch resumable agar aman dari batas waktu proses.
