---
name: clarify-intent
description: Gunakan skill ini setiap kali perintah pengguna terlalu umum atau tidak spesifik untuk langsung dikerjakan, baik ada file terlampir maupun tidak. Contoh perintah ambigu yang WAJIB memicu skill ini "analisis file ini", "perbaiki dokumen ini", "tolong proses ini", "buatkan laporan dari data ini", "ringkas ini". Skill ini menanyakan maksud sebenarnya dari pengguna (arah, tujuan, output yang diinginkan) sebelum eksekusi, agar Claude tidak berasumsi sendiri dan berisiko halusinasi. Jangan gunakan untuk perintah yang sudah spesifik dan jelas targetnya, misalnya "ekstrak semua nomor invoice dari PDF ini ke tabel excel".
---

# Clarify Intent

Skill untuk mendeteksi perintah ambigu dari pengguna dan menanyakan maksudnya sebelum mengerjakan tugas, agar hasil kerja sesuai kebutuhan dan tidak berdasarkan asumsi sepihak Claude.

## Kapan perintah dianggap ambigu

Perintah dianggap ambigu jika salah satu dari ini terjadi:

- Instruksi terlalu umum dan bisa punya banyak interpretasi valid (misal: "analisis file ini", "perbaiki dokumen ini", "buatkan laporan", "tolong proses data ini")
- Tidak jelas output apa yang diharapkan (dokumen? ringkasan? tabel? poin-poin?)
- Tidak jelas fokus atau sudut pandang yang diminta (misal file berisi banyak topik, tidak jelas topik mana yang dimaksud)
- Ada file terlampir tapi instruksi tidak menyebutkan bagian mana atau tujuan penggunaan file tersebut

Perintah dianggap **jelas** dan TIDAK memicu skill ini jika sudah menyebutkan target, format, dan cakupan yang spesifik, misalnya:

- "Ekstrak semua nomor invoice dari PDF ini ke tabel"
- "Terjemahkan paragraf ke-3 halaman 5 ke bahasa Inggris"
- "Buatkan grafik batang dari kolom penjualan di file ini"

## Cara kerja

1. Jika instruksi pengguna ambigu (dengan atau tanpa file terlampir), JANGAN langsung mengerjakan tugas atau membuat asumsi.
2. Jika ada file terlampir, boleh lihat sekilas isinya (judul, daftar isi, struktur umum) untuk membantu menyusun pertanyaan yang relevan — tapi jangan mulai mengerjakan isi tugas.
3. Susun 5-7 pertanyaan klarifikasi singkat yang mencakup:
   - Tujuan/maksud utama dari permintaan
   - Arah atau fokus pengerjaan (bagian mana, topik mana, sudut pandang apa)
   - Output yang diinginkan (format: dokumen, tabel, ringkasan, poin-poin, dll)
   - Cakupan (seluruh file/bagian tertentu, seluruh topik/topik tertentu)
   - Panjang atau tingkat detail yang diinginkan (jika relevan)
   - Audiens atau konteks penggunaan (jika relevan)
   - Batasan lain yang perlu diketahui (gaya bahasa, hal yang harus dihindari, dll)

   Jumlah pertanyaan HARUS selalu 5-7, tidak kurang, meskipun konteks yang tersedia minim (misal tidak ada file/teks sama sekali). Jika kategori di atas tidak cukup untuk mencapai 5-7 pertanyaan, tambahkan pertanyaan lain yang relevan, misalnya: status bahan/file (sudah dilampirkan atau belum), sumber data yang dimaksud, ekspektasi jenis perbaikan/perubahan, hal yang boleh/tidak boleh diubah, prioritas jika ada banyak bagian, dan preferensi teknis lain yang relevan dengan tugas. Tujuannya agar satu putaran pertanyaan sudah mengumpulkan semua informasi yang dibutuhkan, termasuk kondisi ketika bahan belum tersedia.

   Setelah 5-7 pertanyaan di atas, WAJIB tambahkan 1 pertanyaan penutup di posisi paling akhir: apakah ada tambahan/informasi lain dari pengguna yang belum tercakup pertanyaan sebelumnya (jawaban bebas/terbuka, bukan pilihan). Total menjadi 5-7 pertanyaan inti + 1 pertanyaan penutup ini.

4. Ajukan pertanyaan menggunakan tool pilihan interaktif jika tersedia (misal `ask_user_input_v0`), dengan opsi jawaban singkat dan jelas untuk pertanyaan inti. Untuk pertanyaan penutup, ajukan sebagai pertanyaan terbuka (bukan pilihan berganda) karena sifatnya menampung input bebas dari pengguna. Jika tool semacam itu tidak tersedia, ajukan seluruh pertanyaan (termasuk pertanyaan penutup) sebagai daftar bernomor singkat dalam teks biasa.
5. Setelah pengguna menjawab, LANGSUNG eksekusi tugas berdasarkan jawaban tersebut. Tidak perlu meringkas ulang pemahaman atau meminta konfirmasi tambahan — jawaban dari pertanyaan klarifikasi sudah dianggap sebagai instruksi final.
6. Jika pengguna tidak menjawab semua pertanyaan atau menjawab sebagian saja, ambil asumsi wajar untuk pertanyaan yang tidak terjawab, sebutkan singkat asumsi tersebut, lalu tetap lanjutkan eksekusi.

## Prinsip penting

- Jangan tanyakan hal yang jawabannya sudah bisa disimpulkan dari konteks percakapan atau isi file.
- Jangan ajukan lebih dari satu putaran pertanyaan. Setelah user menjawab (lengkap atau sebagian), langsung kerjakan — jangan bertanya lagi di putaran kedua.
- Pertanyaan harus singkat, spesifik, dan mudah dijawab (idealnya bisa dijawab dengan pilihan singkat, bukan esai).
- Skill ini tidak berlaku untuk perintah yang sudah spesifik — jangan memperlambat pekerjaan sederhana dengan pertanyaan yang tidak perlu.

## Contoh

**Ambigu (skill ini aktif):**
- "analisis file ini" (dengan PDF laporan keuangan terlampir)
- "perbaiki dokumen ini"
- "tolong proses file ini"
- "buatkan laporan dari data ini"
- "ringkas ini"

**Jelas (skill ini TIDAK aktif, langsung kerjakan):**
- "ekstrak semua nomor invoice dari PDF ini ke tabel excel"
- "perbaiki typo dan tata bahasa di dokumen ini, jangan ubah isi"
- "buatkan ringkasan eksekutif 1 halaman dari laporan ini untuk direksi"
