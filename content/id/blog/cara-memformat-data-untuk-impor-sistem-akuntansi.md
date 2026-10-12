---
title: Cara Memformat Data untuk Impor ke Sistem Akuntansi
description: Cara memformat data CSV untuk impor ke sistem akuntansi. Bersihkan baris kosong dan duplikat, rapikan tanggal dan angka, lalu pecah file besar sesuai batas baris.
publishedAt: "2026-11-06"
translationKey: format-data-accounting-import
relatedToolPath: /office-tools/spreadsheet/csv-cleaner
coverImage: /img/blog/format-data-accounting-import.jpg
---

Impor ke software akuntansi berhenti di baris 847 dengan pesan error yang tidak jelas. Atau impor berhasil, dan seminggu kemudian Anda menemukan satu faktur tercatat dua kali. Di pembukuan, satu baris yang salah format berarti saldo yang salah. Memformat data CSV sebelum impor ke sistem akuntansi mencegah koreksi jurnal yang makan waktu jauh lebih lama.

## Kenapa Impor Data Akuntansi Sering Gagal

Tujuh masalah ini muncul paling sering:

- **Header tidak cocok.** Sistem mencari kolom bernama "No Faktur", tapi file Anda memakai "Nomor Invoice".
- **Format tanggal campuran.** "12/10/26", "12 Okt 2026", dan "2026-10-12" muncul di satu kolom.
- **Angka bercampur simbol.** "Rp 1.500.000" tidak terbaca sebagai angka.
- **Spasi tersembunyi.** "PT Maju Jaya " dengan spasi di akhir terbaca sebagai pelanggan baru.
- **Baris kosong.** Sisa ekspor dari sistem lain menghentikan impor di tengah jalan.
- **Transaksi ganda.** Baris yang sama tercatat dua kali dan menggandakan angka di laporan.
- **File melewati batas baris.** Sistem tujuan menolak file yang terlalu panjang.

## Mulai dari Template Impor Sistem Anda

Sebagian besar software akuntansi menyediakan template impor. Unduh template itu dan jadikan acuan untuk nama kolom, urutan kolom, format tanggal, dan format angka. Salin data Anda ke dalam template itu. Dokumentasi sistem Anda juga biasanya menyebut batas jumlah baris per impor.

## Rapikan Format Kolom di Spreadsheet

Perbaikan format dilakukan di Excel atau Google Sheets, sebelum Anda mengekspor CSV. Tabel ini merangkum kolom yang paling sering bermasalah:

| Kolom                         | Hindari                                       | Pakai                                                            |
| ----------------------------- | --------------------------------------------- | ---------------------------------------------------------------- |
| Tanggal                       | Campuran "12/10/26" dan "12 Okt 2026"         | Satu format yang sama dengan template                            |
| Jumlah                        | "Rp 1.500.000"                                | Angka murni seperti 1500000, atau sesuai template                |
| Kode akun, NPWP, nomor faktur | Format angka biasa yang membuang nol di depan | Format teks (Plain text)                                         |
| Nama dengan koma              | Koma tanpa tanda kutip                        | Biarkan spreadsheet membungkusnya dengan tanda kutip saat ekspor |
| Nilai negatif                 | Tanda kurung atau tanda minus di belakang     | Format yang diminta template                                     |

Untuk menyeragamkan tanggal di Excel, fungsi `TEXT` mengubah satu sel jadi format yang Anda pilih:

```
=TEXT(A2,"yyyy-mm-dd")
```

Untuk membuang simbol "Rp", pakai **Find and Replace**, ganti "Rp " dengan kosong, lalu ubah kolomnya ke format angka. Hati-hati dengan pemisah ribuan dan desimal. Sistem tujuan menentukan apakah desimal memakai titik atau koma.

## Bersihkan Data dengan CSV Cleaner

Setelah format kolom benar, ekspor ke CSV dan bersihkan sisanya dengan [CSV Cleaner](/office-tools/spreadsheet/csv-cleaner). Alat ini berjalan di browser, jadi data keuangan Anda tidak terunggah ke server.

1. Buka [CSV Cleaner](/office-tools/spreadsheet/csv-cleaner).
2. Pilih file CSV atau seret ke halaman.
3. Centang opsi yang Anda butuhkan: **Trim spaces in each cell**, **Remove blank rows**, **Remove duplicate rows**, **Remove empty columns**.
4. Klik **Copy result**, atau klik **Download .csv** untuk menyimpan file hasilnya.

Setiap opsi menampilkan efeknya begitu Anda mengaktifkannya. Header tetap menjadi baris pertama, dan opsi pembersihan berlaku untuk baris data di bawahnya.

Contoh data sebelum dibersihkan. Baris pertama dan keempat sama persis, ada satu baris kosong, dan beberapa sel membawa spasi di awal atau akhir:

```
Tanggal,No Faktur,Pelanggan,Jumlah
12/10/2026 ,INV-001, PT Maju Jaya ,Rp 1.500.000
,,,
12/10/2026,INV-002,CV Sinar,Rp 750.000
12/10/2026 ,INV-001, PT Maju Jaya ,Rp 1.500.000
```

Hasil setelah keempat opsi aktif:

```
Tanggal,No Faktur,Pelanggan,Jumlah
12/10/2026,INV-001,PT Maju Jaya,Rp 1.500.000
12/10/2026,INV-002,CV Sinar,Rp 750.000
```

CSV Cleaner tidak mengubah isi sel. Kolom Jumlah di atas masih berisi "Rp 1.500.000", dan format tanggal tetap seperti semula. Alat ini juga tidak mengganti nama header atau menukar urutan kolom. Selesaikan semua itu di spreadsheet sebelum ekspor.

## Hati-hati Menghapus Duplikat pada Data Transaksi

CSV Cleaner menganggap sebuah baris sebagai duplikat kalau semua selnya sama dengan baris sebelumnya. Dalam data akuntansi, dua transaksi sah bisa tampak identik: dua pembelian bensin dengan tanggal dan nominal yang sama, misalnya. Alat ini akan menghapus salah satunya.

Dua langkah mencegah kehilangan transaksi yang sah:

1. **Pastikan setiap transaksi punya kolom pembeda**, seperti nomor faktur, nomor bukti, atau nomor urut. Dengan kolom itu, dua transaksi sah tidak pernah identik sepenuhnya.
2. **Bandingkan jumlah baris sebelum dan sesudah.** Selisihnya harus sama dengan jumlah duplikat yang Anda perkirakan. Cari beberapa nomor faktur yang tadinya ganda di [CSV Viewer](/office-tools/spreadsheet/csv-viewer) dan pastikan masing-masing tinggal satu baris.

## Pecah File Besar dengan CSV Splitter

Banyak sistem akuntansi membatasi jumlah baris atau ukuran file per impor. [CSV Splitter](/office-tools/spreadsheet/csv-splitter) memecah file besar menjadi beberapa bagian di browser.

1. Buka [CSV Splitter](/office-tools/spreadsheet/csv-splitter).
2. Pilih file CSV Anda.
3. Pilih mode pemecahan dan isi angkanya.
4. Aktifkan **Include the header in each file** supaya setiap bagian punya baris header.
5. Unduh bagian-bagiannya satu per satu, atau klik **Download all**.

Dua mode tersedia:

- **By row count** memotong file jadi bagian dengan jumlah baris tetap, misalnya 5.000 baris per file.
- **By file count** membagi data secara merata ke sejumlah file yang Anda tentukan.

Contoh: file berisi 12.000 transaksi, dan sistem tujuan menerima maksimal 5.000 baris per impor. Pilih **By row count** dan isi 5.000. Hasilnya tiga file, masing-masing 5.000, 5.000, dan 2.000 baris. Cek batas baris di dokumentasi sistem Anda, lalu pilih angka di bawah batas itu.

Alat ini belum punya opsi unduh ZIP. Anda mengunduh bagian satu per satu, atau semuanya sekaligus lewat tombol **Download all**.

## Uji dengan Batch Kecil dan Cocokkan Total

Jangan langsung mengimpor seluruh file ke buku besar.

1. **Impor sepuluh baris dulu.** Kalau sistem Anda menyediakan data uji atau mode percobaan, pakai itu. Periksa apakah tanggal, nominal, dan nama pelanggan masuk dengan benar.
2. **Cocokkan total kendali.** Jumlahkan kolom nominal di file asli, lalu bandingkan dengan jumlah nominal yang tercatat di sistem setelah impor. Untuk file hasil pecahan, jumlahkan semua bagian.
3. **Cocokkan jumlah baris.** Total baris data di semua bagian harus sama dengan baris data di file bersih, tidak termasuk baris header.
4. **Simpan file asli.** Taruh file mentah dan file bersih di folder terpisah, lengkap dengan tanggal impor.

## Alur Lengkap dari Data Mentah sampai Impor

1. Unduh template impor dari sistem akuntansi Anda.
2. Samakan nama kolom, urutan, tanggal, dan angka di spreadsheet.
3. Ekspor ke CSV.
4. Bersihkan dengan CSV Cleaner.
5. Pecah dengan CSV Splitter kalau melewati batas baris.
6. Impor sepuluh baris sebagai uji.
7. Impor sisanya, lalu cocokkan total dan jumlah baris.

## Pertanyaan Umum

### Apakah CSV Cleaner mengubah format tanggal atau angka?

Tidak. CSV Cleaner punya empat opsi: potong spasi, hapus baris kosong, hapus baris duplikat, dan hapus kolom kosong. Rapikan format tanggal dan angka di spreadsheet sebelum ekspor.

### Apakah setiap file hasil pecahan punya baris header?

Bisa. Aktifkan **Include the header in each file** di CSV Splitter, dan setiap bagian terbuka sebagai file CSV yang berdiri sendiri.

### Apa bedanya By row count dan By file count?

**By row count** menghasilkan bagian dengan jumlah baris tetap, misalnya 100 baris per file. **By file count** membagi data merata ke jumlah file yang Anda tentukan.

### Apakah data keuangan saya terunggah ke server?

Tidak. CSV Cleaner dan CSV Splitter berjalan di browser Anda, dan tidak ada data yang terkirim ke server.

### Format CSV mana yang benar untuk sistem akuntansi saya?

Format yang sama dengan template impor sistem tujuan. Tiap sistem punya aturan sendiri untuk nama kolom, tanggal, dan angka, jadi template sistem Anda yang menjadi acuan.
