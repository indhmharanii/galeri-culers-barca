# Konfigurasi ACL dan Tag Perangkat Tailscale

**Tanggal pengerjaan:** 13 Desember 2026  
**Anggota:** Dweky Anggara Prawira  
**Bagian:** Infrastruktur dan Jaringan

## Tujuan

Mengatur hak akses perangkat dalam jaringan Tailscale menggunakan Access Control List (ACL) dan tag agar akses ke server dapat dibatasi berdasarkan peran perangkat.

## Pembagian Tag Perangkat

Tag yang digunakan dalam konfigurasi:
- `tag:server` untuk perangkat Ubuntu Server.
- `tag:manager` untuk perangkat Windows sebagai pengelola.
- `tag:member` untuk perangkat anggota.

## Kebijakan Akses

Kebijakan akses yang diterapkan:
- Perangkat dengan tag `tag:manager` dapat mengakses server dengan tag `tag:server` melalui TCP port 22 dan 8090.
- Perangkat dengan peran anggota menggunakan kebijakan SSH sesuai aturan yang ditentukan.
- Pengelolaan tag dilakukan oleh administrator tailnet.

## Konfigurasi ACL

Berikut konfigurasi kebijakan akses yang digunakan:

```json
{
  "tagOwners": {
    "tag:server": ["autogroup:admin"],
    "tag:manager": ["autogroup:admin"],
    "tag:member": ["autogroup:admin"]
  },
  "grants": [
    {
      "src": ["tag:manager"],
      "dst": ["tag:server"],
      "ip": ["tcp:22", "tcp:8090"]
    }
  ],
  "ssh": [
    {
      "action": "check",
      "src": ["autogroup:member"],
      "dst": ["autogroup:self"],
      "users": ["autogroup:nonroot", "root"]
    }
  ]
}
```

## Hasil Konfigurasi

Perangkat yang digunakan:
- Ubuntu Server sebagai `tag:server`.
- Windows sebagai `tag:manager`.
- iPhone sebagai `tag:manager` (diuji bergantian dengan `tag:member`); Poco tidak dipakai karena kunci Tailscale kedaluwarsa.

Pengujian dilakukan untuk memastikan kebijakan akses diterapkan sesuai peran perangkat. Perangkat manager berhasil mengakses layanan server, sedangkan akses perangkat member ke layanan tersebut tidak berhasil.

## Kesimpulan

Konfigurasi ACL dan tag membantu mengatur hak akses perangkat berdasarkan perannya. Dengan demikian, akses ke layanan server dapat dibatasi sesuai kebijakan jaringan Tailscale.
