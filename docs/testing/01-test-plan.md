# Rencana dan Hasil Pengujian (Anggota 3)

| No | Skenario | Langkah | Hasil diharapkan | Hasil nyata | Bukti |
|----|----------|---------|------------------|-------------|-------|
| T01 | Health check | curl /health dari IP Tailscale | HTTP 200, status ok | (isi) | bukti/t01.txt |
| T02 | Akses dari LAN ditolak | curl ke IP LAN dari perangkat lain | Timeout/ditolak | (isi) | bukti/t02.png |
| T03 | Login | Login dari browser perangkat 1 | Berhasil masuk | (isi) | bukti/t03.png |
| T04 | Upload kecil (1 MB) | Upload PDF/gambar 1 MB | Berhasil, muncul di galeri | (isi) | bukti/t04.png |
| T05 | Upload sedang (10 MB) | Upload 10 MB | Berhasil | (isi) | bukti/t05.png |
| T06 | Upload besar (50 MB) | Upload 50 MB | Berhasil | (isi) | bukti/t06.png |
| T07 | Tipe terlarang | Upload file .txt | Ditolak, pesan jelas | (isi) | bukti/t07.png |
| T08 | Lebih dari 60 MB | Upload 65 MB | Ditolak, pesan maks 60 MB | (isi) | bukti/t08.png |
| T09 | Download + integritas | Unduh file, bandingkan sha256 | Checksum sama | (isi) | bukti/t09.txt |
| T10 | Perangkat ke-2 | Upload/download dari perangkat lain | Berhasil | (isi) | bukti/t10.png |
| T11 | Restart container | docker compose restart | Data tetap ada | (isi) | bukti/t11.txt |
| T12 | Down lalu up | docker compose down && up -d | Data tetap ada | (isi) | bukti/t12.txt |
| T13 | Reboot server | sudo reboot | Layanan naik, data ada | (isi) | bukti/t13.txt |
| T14 | Backup & restore | Salin bucket, hapus 1 objek, pulihkan | Objek kembali | (isi) | bukti/t14.txt |

## Pengukuran waktu

| Ukuran | Upload (detik) | Download (detik) |
|--------|----------------|------------------|
| 1 MB | (isi) | (isi) |
| 10 MB | (isi) | (isi) |
| 50 MB | (isi) | (isi) |
