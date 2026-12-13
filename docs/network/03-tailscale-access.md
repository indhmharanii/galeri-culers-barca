# Pembatasan Akses Aplikasi melalui Tailscale

**Tanggal pengerjaan:** 13 Desember 2026  
**Anggota:** Dweky Anggara Prawira  
**Bagian:** Infrastruktur dan Jaringan

## Tujuan
Membatasi akses aplikasi agar hanya perangkat yang terhubung melalui jaringan Tailscale dan memiliki izin yang sesuai yang dapat mengakses layanan pada port 8090.

## Pengujian Akses

Pengujian dilakukan menggunakan server Ubuntu dan perangkat klien.

Hasil pengujian:
1. Akses melalui IP LAN server pada port 8090 mengalami timeout.
2. Akses melalui IP Tailscale server pada port 8090 berhasil menampilkan halaman pengujian.
3. Perangkat yang tidak memiliki izin akses tidak berhasil membuka layanan.

## Hasil Pengujian

Akses melalui jaringan LAN ditolak, sedangkan akses melalui jaringan Tailscale dari perangkat yang diizinkan berhasil.

## Kesimpulan

Pembatasan akses melalui Tailscale membantu menjaga layanan aplikasi agar tidak terbuka secara langsung melalui jaringan LAN. Akses diberikan berdasarkan aturan firewall dan kebijakan akses Tailscale yang telah dikonfigurasi.
