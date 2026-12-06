# Prototype LMS UMM — Worksheet 12

Prototype konseptual untuk Worksheet 12 yang memperlihatkan alur mahasiswa menemukan tugas semester berjalan, memeriksa detail dan course tujuan, lalu mencoba alur pengumpulan secara simulasi. Prototype ini berdiri sendiri dan bukan aplikasi TaskFlow.

## Lima layar utama

1. **Beranda** — ringkasan tugas semester berjalan dan tenggat yang perlu diperhatikan.
2. **Daftar Tugas Semester Berjalan** — daftar tugas dan pencarian berdasarkan nama tugas atau mata kuliah.
3. **Detail Tugas** — informasi tugas, course, semester, dan tenggat.
4. **Periksa Course dan Unggah** — pemeriksaan course/semester, pemilihan berkas lokal, dan konfirmasi sebelum mengirim.
5. **Konfirmasi Pengumpulan** — konfirmasi bahwa alur simulasi selesai.

## Menjalankan secara lokal

Buka `index.html` menggunakan browser modern. Prototype memakai HTML, CSS, dan JavaScript biasa; tidak memerlukan instalasi dependency atau proses build. Semua file yang diperlukan berada di folder ini.

## Cara menggunakan

1. Dari Beranda, pilih **Lihat semua tugas** atau menu **Tugas Semester Ini**.
2. Pilih **Detail** pada tugas yang ingin diperiksa.
3. Periksa nama tugas, mata kuliah, semester, dan tenggat.
4. Pilih **Lanjut ke pengumpulan**.
5. Di layar **Periksa Course dan Unggah**, pilih berkas dari perangkat dan centang konfirmasi bahwa course serta semester sudah diperiksa.
6. Tombol **Kirim tugas (simulasi)** baru aktif setelah berkas dipilih dan checkbox dicentang. Tekan tombol itu untuk membuka layar konfirmasi.

Navigasi Beranda dan Tugas Semester Ini tersedia di sidebar desktop dan navigasi mobile. Tombol kembali pada layar detail/pengumpulan membawa pengguna ke langkah sebelumnya.

## Batasan prototype

Data tugas adalah data contoh. Pemilihan berkas hanya interaksi lokal di browser; berkas tidak dikirim atau disimpan ke server. Tombol kirim hanya menjalankan alur simulasi dan layar konfirmasi tidak menjadi catatan pengumpulan resmi. Prototype ini tidak terhubung ke LMS UMM produksi dan tidak menyediakan autentikasi atau integrasi backend.

## Bukti QA sumber

`QA-RESULTS.md` berisi hasil pengujian prototype yang tercatat sebelumnya. Hasil tersebut adalah pemeriksaan lokal pada data contoh, bukan bukti integrasi atau transaksi pada LMS UMM produksi.
