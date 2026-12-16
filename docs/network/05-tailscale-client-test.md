# Pengujian Koneksi dan Reconnect Tailscale

**Tanggal pengerjaan:** 13 Desember 2026  
**Anggota:** Dweky Anggara Prawira  
**Bagian:** Infrastruktur dan Jaringan

## Tujuan

Melakukan pengujian koneksi Tailscale untuk memastikan perangkat dapat terhubung kembali ke jaringan setelah koneksi diputus dan diaktifkan ulang.

## Perangkat yang Digunakan

- Ubuntu Server sebagai server.
- Windows sebagai perangkat manager.
- iPhone sebagai perangkat member.

## Tahapan Pengujian

### 1. Memeriksa Status Tailscale

Status perangkat diperiksa menggunakan perintah:

```bash
tailscale status
```

Perintah tersebut digunakan untuk melihat perangkat yang terhubung dalam jaringan Tailscale.

### 2. Memutus Koneksi

Koneksi Tailscale pada perangkat Windows diputus sementara untuk menguji kondisi ketika perangkat tidak terhubung ke jaringan.

### 3. Menghubungkan Kembali

Tailscale pada perangkat Windows diaktifkan kembali. Setelah itu, status koneksi diperiksa menggunakan:

```bash
tailscale status
```

### 4. Pengujian Akses

Setelah koneksi kembali aktif, dilakukan pengujian akses dari perangkat manager menuju layanan server. Hasil pengujian menunjukkan perangkat manager dapat kembali mengakses server sesuai aturan ACL yang telah diterapkan.

## Hasil Pengujian

Setelah proses disconnect dan reconnect, perangkat Windows berhasil terhubung kembali ke jaringan Tailscale. Daftar perangkat dapat diperiksa melalui perintah `tailscale status`, dan akses manager menuju layanan server dapat digunakan kembali.

Pada perangkat iPhone, pengujian akses ke layanan server tidak berhasil. Hal ini sesuai dengan pembatasan akses yang diterapkan, tetapi belum dikonfirmasi melalui pemeriksaan log akses.

## Kendala yang Ditemukan

Saat pengujian, Tailscale menampilkan peringatan:

`Tailscale can't reach the configured DNS servers. Internet connectivity may be affected.`

Peringatan tersebut menunjukkan Tailscale mengalami kendala menjangkau DNS server yang dikonfigurasi. Meskipun demikian, koneksi antarperangkat Tailscale masih dapat diperiksa melalui status perangkat dan pengujian akses.

## Kesimpulan

Pengujian menunjukkan bahwa perangkat Windows dapat terhubung kembali setelah Tailscale diputus dan diaktifkan ulang. Pengujian ini membantu memastikan konektivitas jaringan tetap dapat digunakan setelah koneksi dipulihkan. Peringatan DNS juga dicatat sebagai kendala yang perlu diperhatikan dalam pengelolaan jaringan.

## Pengujian Tambahan pada 14 Desember 2026

Pengujian tambahan dilakukan untuk memastikan aplikasi hanya dapat diakses melalui jaringan Tailscale.

| No. | Pengujian | Hasil |
|---|---|---|
| 1 | Mengakses `http://100.107.97.76:8090` melalui perangkat kedua | Berhasil |
| 2 | Mengakses `http://192.168.1.118:8090` melalui perangkat kedua | Tidak dapat diakses |
| 3 | Memutus dan mengaktifkan kembali Tailscale pada perangkat kedua | Berhasil |
| 4 | Mengakses aplikasi setelah Tailscale tersambung kembali | Berhasil |
| 5 | Memeriksa endpoint `http://100.107.97.76:8090/health` | Berhasil (HTTP 200 OK) |

Respons endpoint health check:

```json
{"status":"ok","host":"6260d872574b"}
## Kesimpulan Pengujian Tambahan

Aplikasi dapat diakses melalui alamat IP Tailscale, sedangkan akses melalui alamat IP LAN tidak berhasil. Setelah koneksi Tailscale pada perangkat kedua diputus dan diaktifkan kembali, aplikasi dapat diakses lagi. Endpoint health check juga menunjukkan bahwa aplikasi berjalan dengan status `ok`.
