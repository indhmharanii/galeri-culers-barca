# Dokumentasi Perbaikan Bug Member 2 & 3

## 1. Tujuan

Dokumentasi ini berisi perbaikan bug yang dilakukan pada aplikasi **Cules Not Decul**. Perbaikan mencakup keamanan konfigurasi, validasi file, penanganan kesalahan, validasi data pertandingan, keamanan unduhan, dan pengelolaan aktivitas admin.

## 2. Daftar Perbaikan Bug

| No. | Masalah Sebelum Perbaikan | Perbaikan yang Dilakukan | Commit | Bukti Pengujian |
|---|---|---|---|---|
| 1 | File `.env` masuk dalam pelacakan Git sehingga konfigurasi rahasia berisiko tersimpan di repository. | Menghapus `.env` dari pelacakan Git dan menambahkan aturan `.gitignore`. | `623b060` | Perubahan konfigurasi dan `.gitignore` diperiksa melalui commit. |
| 2 | Upload belum memiliki pemeriksaan daftar ekstensi dan MIME type yang diizinkan. | Menambahkan validasi agar hanya PDF, JPG, JPEG, PNG, dan WebP yang dapat diunggah. | `7099f1f` | Upload file `.txt` dicoba dan ditolak dengan pesan tipe file tidak diizinkan. |
| 3 | Penanganan kesalahan upload belum memberikan respons yang jelas untuk setiap jenis kesalahan. | Menambahkan middleware untuk menangani kesalahan Multer dan memberikan pesan kesalahan yang lebih mudah dipahami. | `7099f1f` | Upload file lebih dari 10 MB dicoba dan ditolak dengan pesan maksimal 10 MB. |
| 4 | Kategori pertandingan serta kode dan judul belum divalidasi secara lengkap pada proses upload. | Menambahkan daftar kategori yang diperbolehkan serta pemeriksaan kode dan judul agar tidak kosong. | `7099f1f` | Kategori tidak valid ditolak dengan HTTP 400. Kode laga kosong dan judul kosong juga ditolak dengan pesan validasi. |
| 5 | Parameter kunci file pada proses download belum diperiksa menggunakan pola yang ditentukan. | Menambahkan validasi format kunci file dan penggunaan nama file yang lebih aman. | `7099f1f` | Parameter kunci download tidak valid ditolak dengan HTTP 400 dan pesan `Permintaan unduhan tidak valid`. |
| 6 | Aplikasi masih memiliki nilai rahasia sesi bawaan apabila konfigurasi tidak tersedia. | Mengharuskan `SESSION_SECRET` tersedia dan memiliki panjang minimal 32 karakter. | `061df08` | Perubahan kode sebelum dan sesudah diperiksa. |
| 7 | Kesalahan saat membaca database sebelumnya dapat dianggap sebagai database kosong. | Mengubah penanganan agar hanya kesalahan file tidak ditemukan yang dianggap sebagai database baru. Kesalahan lainnya diteruskan sebagai error. | `061df08` | Perubahan fungsi pembacaan database sudah diperiksa. |
| 8 | Tampilan aktivitas admin menggunakan `innerHTML` untuk memasukkan data aktivitas. | Mengubah proses penampilan aktivitas menggunakan elemen DOM dan `textContent` agar data ditampilkan sebagai teks. | `061df08` | Perubahan kode sebelum dan sesudah sudah diperiksa. |

## 3. Pengujian yang Sudah Dilakukan

| No. | Pengujian | Hasil |
|---|---|---|
| 1 | Upload file PDF yang diizinkan | Berhasil |
| 2 | Download file PDF | Berhasil |
| 3 | Membuka file PDF hasil download | Berhasil |
| 4 | Upload file `.txt` | Ditolak |
| 5 | Upload file berukuran lebih dari 10 MB | Ditolak |
| 6 | Memeriksa file tetap tersimpan setelah container aplikasi direstart | Berhasil |
| 7 | Memeriksa endpoint `/health` | HTTP 200 |
| 8 | Upload menggunakan kategori pertandingan tidak valid | Ditolak dengan HTTP 400 |
| 9 | Upload dengan kode laga kosong | Ditolak dengan pesan validasi |
| 10 | Upload dengan judul kosong | Ditolak dengan pesan validasi |
| 11 | Download menggunakan parameter kunci yang tidak valid | Ditolak dengan HTTP 400 |

## 4. Kesimpulan

Perbaikan yang dilakukan berfokus pada keamanan konfigurasi, validasi file yang diunggah, pemeriksaan data pertandingan, keamanan proses download, dan penanganan kesalahan aplikasi.

Pengujian telah dilakukan pada proses upload dan download, termasuk pengujian file dengan tipe tidak diizinkan, file berukuran terlalu besar, kategori pertandingan tidak valid, kode laga kosong, judul kosong, serta parameter kunci download yang tidak valid.

Hasil pengujian menunjukkan bahwa server dapat menolak permintaan yang tidak sesuai dengan aturan validasi. Selain itu, file yang diunggah tetap tersimpan setelah container aplikasi direstart.

Dengan demikian, perbaikan Member 2 telah dilengkapi dokumentasi perubahan kode dan bukti pengujian yang telah dilakukan.
