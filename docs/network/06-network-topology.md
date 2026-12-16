# Diagram Topologi Jaringan

**Tanggal:** 14 Desember 2026
**Bagian:** Infrastruktur dan Jaringan

## Topologi Infrastruktur

```mermaid
flowchart TB
    subgraph CLIENT["Perangkat Klien"]
        WIN["Windows Manager<br/>100.115.119.93"]
        IPHONE["iPhone 13 mini<br/>100.108.173.77"]
        LINUX["Linux Member<br/>100.122.254.47"]
    end

    TAILSCALE["Jaringan Privat Tailscale"]

    subgraph SERVER["Ubuntu Server - 60200124072"]
        TS["Tailscale IP<br/>100.107.97.76"]
        UFW["UFW Firewall"]
        APP["Galeri Culers Barca<br/>Port 8090"]
        RUSTFS["RustFS<br/>Object Storage"]
    end

    WIN --> TAILSCALE
    IPHONE --> TAILSCALE
    LINUX --> TAILSCALE
    TAILSCALE --> TS
    TS --> UFW
    UFW --> APP
    APP --> RUSTFS

```

## Keterangan

1. Windows Manager, iPhone, dan Linux Member merupakan perangkat klien yang terhubung melalui jaringan privat Tailscale.
2. Ubuntu Server menggunakan alamat IP Tailscale 100.107.97.76.
3. UFW digunakan untuk mengatur akses jaringan ke layanan server.
4. Aplikasi Galeri Culers Barca berjalan pada port 8090.
5. RustFS digunakan sebagai layanan penyimpanan objek aplikasi.

## Hasil Pengujian Akses

- Akses aplikasi melalui IP Tailscale port 8090 berhasil.
- Akses melalui IP LAN 192.168.1.118 tidak berhasil dari perangkat penguji.
- Setelah Tailscale diputus dan diaktifkan kembali pada perangkat klien, akses aplikasi berhasil dipulihkan.
