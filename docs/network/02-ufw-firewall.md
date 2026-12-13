# Konfigurasi Firewall UFW

**Tanggal pengerjaan:** 13 Desember 2026  
**Anggota:** Dweky Anggara Prawira  
**Bagian:** Infrastruktur dan Jaringan

## Tujuan

Mengamankan Ubuntu Server menggunakan UFW (Uncomplicated Firewall) agar akses jaringan masuk hanya diizinkan sesuai kebutuhan.

## Konfigurasi Firewall

Kebijakan firewall yang diterapkan:
- Default incoming: deny.
- Default outgoing: allow.
- Default routed: deny.
- SSH port 22 diizinkan melalui interface `enp0s8` dan `tailscale0`.
- Port aplikasi 8090 hanya diizinkan melalui interface `tailscale0`.

## Perintah Konfigurasi

Perintah yang digunakan untuk mengatur firewall:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on enp0s8 to any port 22 proto tcp
sudo ufw allow in on tailscale0 to any port 22 proto tcp
sudo ufw allow in on tailscale0 to any port 8090 proto tcp
sudo ufw enable
```

## Verifikasi

Status firewall diperiksa menggunakan perintah:

```bash
sudo ufw status verbose
```

Hasil konfigurasi yang diperoleh:
- Status firewall aktif.
- Incoming menggunakan kebijakan deny.
- Outgoing menggunakan kebijakan allow.
- Routed menggunakan kebijakan deny.
- Port 8090 hanya diizinkan melalui interface `tailscale0`.
- Port 22 diizinkan melalui interface `enp0s8` dan `tailscale0`.

## Kesimpulan

UFW telah dikonfigurasi untuk membatasi koneksi masuk ke server. Akses aplikasi pada port 8090 hanya diizinkan melalui jaringan Tailscale. Konfigurasi ini membantu menjaga agar layanan aplikasi tidak dapat diakses secara langsung melalui jaringan LAN.
