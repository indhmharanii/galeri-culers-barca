# LOGBOOK KELOMPOK 5
## Proyek Galeri Culers Barca
Kelas: D
Paket: A
Tanggal Pengerjaan: 13 Desember 2026

---

## 1. Dweky Anggara Prawira
**Peran: Infrastruktur dan Jaringan**

### Pekerjaan yang Diselesaikan
- Mengonfigurasi IP statis menggunakan Netplan.
- Mengatur firewall UFW dengan kebijakan default deny untuk koneksi masuk.
- Mengatur akses SSH dan aplikasi melalui interface Tailscale.
- Mengonfigurasi ACL dan tag perangkat Tailscale untuk membedakan peran pengguna.
- Mendokumentasikan pembatasan akses aplikasi melalui jaringan Tailscale.

### Commit
| No. | Hash Commit | Keterangan |
|---|---|---|
| 1 | `902e83b` | Dokumentasi konfigurasi IP statis Netplan |
| 2 | `6684f9a` | Dokumentasi konfigurasi firewall UFW |
| 3 | `e8b23c6` | Dokumentasi pembatasan akses aplikasi melalui Tailscale |
| 4 | `3ed6e1a` | Dokumentasi ACL dan tag perangkat Tailscale |
| 5 | `57f7dd5` | Dokumentasi pengujian reconnect Tailscale |

### Kendala
- Pengujian dilakukan melalui VM dan perangkat yang tersedia.

---

## 2. Indah Maharani Husnul
**Peran: Container dan Deployment**

### Pekerjaan yang Diselesaikan
- Memperbaiki pengelolaan file environment agar secret tidak dilacak Git.
- Menyiapkan konfigurasi runtime Node.js dan dependency proyek.
- Memperbaiki validasi upload dan keamanan permintaan download.
- Membuat Dockerfile multi-stage dan konfigurasi deployment.
- Mengintegrasikan aplikasi dengan RustFS menggunakan Docker Compose.
- Mengonfigurasi container agar berjalan menggunakan user non-root.
- Menambahkan HEALTHCHECK dan pengaturan restart container.
- Mengatur bucket RustFS serta penyimpanan menggunakan named volume.
- Membatasi jenis dan ukuran file yang dapat diunggah.

### Commit
| No. | Hash Commit | Keterangan |
|---|---|---|
| 1 | `623b060` | Memperbaiki pelacakan file environment |
| 2 | `179bfcc` | Menyiapkan runtime Node.js dan dependency |
| 3 | `7099f1f` | Memperbaiki validasi upload dan keamanan download |
| 4 | `f5591b5` | Menambahkan Dockerfile dan dokumentasi deployment |
| 5 | `061df08` | Memperkuat autentikasi dan konfigurasi deployment RustFS |
| 6 | `775cef7` | Mendokumentasikan perbaikan bug dan bukti pengujian |
| 7 | `84b3a86` | Memperbarui dokumentasi hasil pengujian bug |

### Kendala
- Perlu memastikan konfigurasi penyimpanan dan aplikasi tetap berjalan setelah container direstart.
- Perlu menjaga file secret agar tidak masuk ke repository Git.

---

## 3. Besse Gustina
**Peran: Testing dan Dokumentasi**

### Pekerjaan
Belum dicatat. Pekerjaan dan hasil pengujian akan ditambahkan setelah pelaksanaan dan verifikasi.

### Commit
Belum dicatat.

### Kendala
Belum dicatat.

---

## Catatan
Setiap anggota wajib memiliki minimal lima commit bermakna.
Hash commit di atas merupakan commit yang telah tercatat pada repository.
Pekerjaan yang belum dilaksanakan atau belum diverifikasi tidak dicatat sebagai pekerjaan selesai.
