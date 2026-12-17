# Rencana dan Hasil Pengujian (Anggota 3)

| No | Skenario | Langkah | Hasil diharapkan | Hasil nyata | Bukti |
|----|----------|---------|------------------|-------------|-------|
| T01 | Health check | curl /health dari IP Tailscale | HTTP 200, status ok | HTTP 200 OK, `{"status":"ok"}` | bukti/t01.txt |
| T02 | Akses dari LAN ditolak | curl ke IP LAN dari perangkat lain | Timeout/ditolak | Ditolak (`Connection refused` via curl ke `192.168.1.200:8090`; timeout di browser) | bukti/t02.png |
| T03 | Login | Login dari browser perangkat 1 | Berhasil masuk | Berhasil masuk sebagai Administrator | bukti/t03.png |
| T04 | Upload kecil (1 MB) | Upload PDF/gambar 1 MB | Berhasil, muncul di galeri | Berhasil (HTTP 302); laporan PDF tampil 1185,5 KB di galeri | bukti/t04.png |
| T05 | Upload sedang (10 MB) | Upload 10 MB | Berhasil | Berhasil (HTTP 302); foto nobar tampil 3411,5 KB di galeri | bukti/t05.png |
| T06 | Upload besar (50 MB) | Upload 50 MB | Berhasil | Berhasil (HTTP 302), selesai dalam 0,835 detik | bukti/t06.png |
| T07 | Tipe terlarang | Upload file .txt | Ditolak, pesan jelas | Ditolak: "Tipe file tidak diizinkan. Gunakan PDF, JPG, JPEG, PNG, atau WebP." | bukti/t07.png |
| T08 | Lebih dari 60 MB | Upload 65 MB | Ditolak, pesan maks 60 MB | Ditolak dengan status HTTP 413 (0,427 detik) | bukti/t08.png |
| T09 | Download + integritas | Unduh file, bandingkan sha256 | Checksum sama | Foto ~3,3 MB berhasil diunduh dan terbuka normal (checksum sha256 belum diperiksa) | bukti/t09.txt |
| T10 | Perangkat ke-2 | Upload/download dari perangkat lain | Berhasil | Unggah (217,4 KB) dan unduh (223 KB) berhasil di iPhone 13 mini saat Tailscale aktif; timeout tanpa Tailscale | bukti/t10.png |
| T11 | Restart container | docker compose restart | Data tetap ada | Berhasil, jumlah objek tetap 8 sebelum dan sesudah restart | bukti/t11.txt |
| T12 | Down lalu up | docker compose down && up -d | Data tetap ada | Berhasil, 8 objek tetap utuh di named volume dan `/health` OK | bukti/t12.txt |
| T13 | Reboot server | sudo reboot | Layanan naik, data ada | IP statis tetap `192.168.1.200`; setelah perbaikan systemd, port 8090 kembali aktif dan `/health` OK | bukti/t13.txt |
| T14 | Backup & restore | Salin bucket, hapus 1 objek, pulihkan | Objek kembali | Berhasil, 8 objek (67 MB) dicadangkan, 1 objek dihapus (`8 → 7`), lalu pulih kembali menjadi 8 objek | bukti/t14.txt |

## Pengukuran waktu

| Ukuran | Upload (detik) | Download (detik) |
|--------|----------------|------------------|
| 1 MB | 0,050 | — |
| 10 MB | 0,215 | — |
| 50 MB | 0,835 | — |

## Tantangan Tambahan (Opsional)

### 1. Pemantauan Sederhana (`/health` tiap menit)
- **Skrip:** `~/galeri-culers-barca/monitor-health.sh` (dijadwalkan via `crontab` setiap menit).
- **Bukti log:** `bukti/health-monitor.log`
- **Hasil:** Tercatat otomatis setiap menit:
  - `[2026-12-17 12:41:50] OK (HTTP 200)` (uji manual)
  - `[2026-12-17 12:42:01] OK (HTTP 200)`
  - `[2026-12-17 12:43:01] OK (HTTP 200)`
  - `[2026-12-17 12:44:01] OK (HTTP 200)`
  - `[2026-12-17 12:45:01] OK (HTTP 200)`

### 2. HTTPS di Tailnet (`tailscale serve`)
- **URL HTTPS privat:** `https://60200124072.taile3e31e.ts.net` (`tailnet only`)
- **Target proxy:** `http://100.107.97.76:8090`
- **Hasil uji:** `HTTP/2 200` dengan respons `{"status":"ok","host":"e145f461d9d7"}`
- **Bukti log:** `bukti/https-tailscale-serve.txt`
- **Manfaat:** Menambahkan enkripsi TLS otomatis di lapisan aplikasi (browser menampilkan koneksi aman tanpa peringatan *Not Secure*), menjaga layanan tetap privat di dalam *tailnet*, serta memudahkan akses menggunakan domain `.ts.net` tanpa menghafal IP/port.
