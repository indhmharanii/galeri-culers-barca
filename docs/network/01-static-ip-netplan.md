# Konfigurasi IP Statis dengan Netplan

**Tanggal pengerjaan:** 13 Desember 2026  
**Anggota:** Dweky Anggara Prawira  
**Bagian:** Infrastruktur dan Jaringan

## Tujuan
Mengatur alamat IP statis pada interface jaringan host-only Ubuntu Server agar alamat IP tetap sama setelah server di-restart.

## Konfigurasi
File konfigurasi yang digunakan: `/etc/netplan/60-hostonly.yaml`

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.56.10/24
