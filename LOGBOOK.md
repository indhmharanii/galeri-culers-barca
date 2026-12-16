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

## 3. Besse Agustina
**Peran: Testing dan Dokumentasi**

### Pekerjaan yang Diselesaikan
- Menyusun rencana pengujian terstruktur (`docs/testing/01-test-plan.md`) mencakup skenario T01 hingga T14 serta pengukuran waktu unggah.
- Melakukan pengujian fungsional unggah berkas valid (1 MB, 10 MB, 50 MB, foto JPG ≥ 3 MB, dan laporan PDF) serta pengujian penolakan tipe berkas terlarang (`.txt`) dan ukuran berlebih (65 MB / `HTTP 413`).
- Menguji unduhan serta integritas berkas lintas perangkat menggunakan Windows dan iPhone (Tailscale aktif) serta memverifikasi pemblokiran akses tanpa Tailscale (`ERR_CONNECTION_TIMED_OUT`).
- Menguji ketahanan data (*data persistence*) pada siklus `docker compose restart`, `docker compose down` lalu `up -d`, dan pencadangan (*backup*) serta pemulihan (*restore*) objek bucket RustFS.
- Mengumpulkan dan mengunggah seluruh bukti pengujian teks dan tangkapan layar ke direktori `bukti/`.

### Commit
| No. | Hash Commit | Keterangan |
|---|---|---|
| 1 | `04c9d30` | Dokumentasi perbaikan bug dan bukti pengujian awal |
| 2 | `9c6b895` | Penyusunan rencana pengujian terstruktur (`01-test-plan.md`) |
| 3 | `eaf04d3` | Bukti pengujian waktu unggah valid dan penolakan batas 60 MB |
| 4 | `9001c04` | Bukti pengujian peran Tailscale dan pembaruan catatan ACL |
| 5 | `17ec5fe` | Bukti backup bucket dan verifikasi jumlah objek |
| 6 | `b7212e4` | Bukti penghapusan dan pemulihan (`restore`) objek dari backup |
| 7 | `2a148cb` | Unggah seluruh bukti tangkapan layar pengujian ke folder `bukti/` |

### Kendala
- Pengukuran waktu unggah awal sempat tidak valid karena request belum menyertakan cookie sesi (dialihkan ke `/login`), sehingga pengujian diulang setelah login aktif.
- Aplikasi tidak memiliki tombol hapus objek pada antarmuka web maupun panel admin, sehingga simulasi penghapusan objek saat uji *restore* dilakukan langsung pada volume container.
- Perangkat uji Poco mengalami kedaluwarsa kunci Tailscale sehingga pengujian lintas perangkat dilakukan bergantian menggunakan iPhone.

---

## Catatan
Setiap anggota wajib memiliki minimal lima commit bermakna.
Hash commit di atas merupakan commit yang telah tercatat pada repository.
Pekerjaan yang belum dilaksanakan atau belum diverifikasi tidak dicatat sebagai pekerjaan selesai.

---

## Catatan Harian

| Tanggal | Nama | Yang dikerjakan | Kendala | Commit |
|---|---|---|---|---|
| 13-12-2026 | (lihat bagian per anggota di atas) | Netplan, UFW, Tailscale, Dockerfile, perbaikan bug awal | - | `902e83b` s.d. `061df08` |
| 14-12-2026 | Besse Agustina | Dokumentasi bug fix dan bukti pengujian | - | `04c9d30`, `775cef7`, `84b3a86`, `3ddd28b` |
| 15-12-2026 | - | Tidak ada commit | - | - |
| 16-12-2026 | Indah Maharani Husnul | Topologi jaringan dan compose; `.env.example`; batas upload 60 MB; rencana uji | Warning identitas git belum diatur | `f3b8222`, `28ea7b6`, `18cfead`, `721bb9f`, `9c6b895` |
| 16-12-2026 | Indah Maharani Husnul | IP statis di enp0s3 (192.168.1.200/24, gateway 192.168.1.1), bukti setelah reboot | enp0s3 semula DHCP; cloud-init bisa menimpa netplan, jadi dimatikan | `bc578d9` |
| 16-12-2026 | Indah Maharani Husnul | Reboot server: container naik dan healthy, tapi port 8090 tidak terpublikasi. Dibuat override Docker dan unit systemd yang menunggu IP Tailscale lalu membuat ulang app. Terbukti pada reboot ketiga | Bukti `t13-reboot2.txt` justru menunjukkan kegagalan (PORTS kosong); penyebab pasti masih dugaan | `5e8ff57`, `cbfdcfb`, `829d421` |
| 16-12-2026 | Besse Agustina | Uji upload ukuran 1/10/50 MB (berhasil) dan 65 MB (ditolak 413); uji peran Tailscale manager vs member | Uji awal salah karena belum login (redirect ke /login), hasilnya tidak valid dan diberi catatan; Poco kedaluwarsa sehingga iPhone dipakai bergantian | `eaf04d3`, `4c36cf4`, `9001c04` |
| 16-12-2026 | Besse Agustina | Uji restart container, down lalu up (8 objek tetap), backup bucket, hapus satu objek lalu restore | Aplikasi tidak punya fitur hapus objek, jadi penghapusan dilakukan langsung di volume; push sempat gagal karena DNS sesaat | `0300f7c`, `1e19595`, `17ec5fe`, `b7212e4` |
