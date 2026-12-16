# Cules Not Decul

Aplikasi arsip milik fans FC Barcelona untuk mengunggah foto nobar dan laporan pertandingan ke **Cloud Object Storage** S3 (RustFS). Halaman depan juga memuat rekap El Cl&aacute;sico, karena fakta perlu diarsipkan.


## Akses
Aplikasi hanya terbuka lewat IP Tailscale server, port 8090. Perangkat harus ber-tag `tag:manager`. Akun login dibuat admin lewat panel `/admin`. Sandi tidak disimpan di repository.

## Menjalankan dari server kosong

1. Pasang Docker, Docker Compose v2, Git, dan Tailscale, lalu `sudo tailscale up`.
2. Atur IP statis lewat Netplan (lihat `docs/network/01-static-ip-netplan.md`).
3. Atur firewall (lihat `docs/network/02-ufw-firewall.md`):

~~~
sudo ufw default deny incoming
sudo ufw allow in on tailscale0 to any port 22 proto tcp
sudo ufw allow in on tailscale0 to any port 8090 proto tcp
sudo ufw enable
~~~

4. Ambil kode dan buat volume:

~~~
git clone https://github.com/indhmharanii/galeri-culers-barca.git
cd galeri-culers-barca
docker volume create cules-rustfs-data
docker volume create cules-data
~~~

5. Salin `.env.example` menjadi `.env`, lalu isi semua nilainya. `AWS_ACCESS_KEY_ID` harus sama dengan `RUSTFS_ACCESS_KEY`, dan `AWS_SECRET_ACCESS_KEY` sama dengan `RUSTFS_SECRET_KEY`. Jangan commit `.env`.
6. Jalankan: `docker compose up -d --build`
7. Agar port 8090 terbuka setelah reboot, pasang `docs/network/docker-tailscale-override.conf` ke `/etc/systemd/system/docker.service.d/override.conf` dan `docs/network/galeri-compose.service` ke `/etc/systemd/system/`, lalu jalankan `sudo systemctl daemon-reload` dan `sudo systemctl enable galeri-compose.service`.
8. Cek: `curl http://IP-TAILSCALE:8090/health`


## Variabel .env
Lihat `.env.example`. Nilai asli tidak boleh masuk repository.

## Menghentikan dan memulihkan

~~~
docker compose down
docker compose up -d
~~~

Jangan pakai `-v`. Data ada di volume bernama dan tetap aman.

## Backup dan restore

~~~
docker compose cp rustfs:/data/arsip-culers ~/backup-bucket/
docker compose cp "$HOME/backup-bucket/arsip-culers/laga/KODE/NAMA-OBJEK" rustfs:/data/arsip-culers/laga/KODE/
docker compose restart rustfs
~~~

## Pembatasan unggah
Tipe: PDF, JPG, JPEG, PNG, WebP. Ukuran maksimal 60 MB.

## Bukti dan dokumentasi
Bukti uji ada di `bukti/`. Dokumentasi jaringan di `docs/network/`, pengujian di `docs/testing/`.
