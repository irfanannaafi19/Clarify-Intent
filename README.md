# clarify-intent

Skill untuk Claude yang mendeteksi perintah ambigu dari pengguna (dengan atau tanpa file terlampir) dan menanyakan maksud sebenarnya sebelum eksekusi, agar hasil kerja tidak berdasarkan asumsi atau halusinasi.

## Cara kerja singkat

1. Deteksi apakah perintah pengguna ambigu (terlalu umum/tidak spesifik).
2. Jika ambigu, ajukan 5-7 pertanyaan klarifikasi singkat (tujuan, fokus, output, cakupan, dll).
3. Setelah dijawab, langsung eksekusi tanpa konfirmasi ulang.
4. Jika perintah sudah spesifik dan jelas, skill ini tidak aktif — langsung dikerjakan.

## Instalasi

Salin folder `clarify-intent/` ke direktori skills Claude, atau import file `.skill` melalui Claude.ai / Claude Code.

## Lisensi

MIT
