# Docker Deployment - Cules Not Decul

## 1. Konfigurasi Docker

Aplikasi Cules Not Decul dikemas menggunakan Docker dengan image Node.js 22 Alpine.

Konfigurasi Dockerfile meliputi:
- Menggunakan Node.js 22 Alpine sebagai base image.
- Menginstal dependency produksi menggunakan npm ci.
- Menjalankan aplikasi menggunakan user non-root.
- Menggunakan port aplikasi 8090.
- Menambahkan Docker HEALTHCHECK melalui endpoint /health.

File .dockerignore digunakan untuk mengecualikan node_modules, .git, file .env, data-app, dan dokumentasi dari build context.

## 2. Pembuatan Image

Perintah:

docker build -t cules-not-decul:v1 .

Hasil:
Image cules-not-decul:v1 berhasil dibuat tanpa error.

## 3. Menjalankan Container

Container dijalankan menggunakan konfigurasi:
- Nama: cules-not-decul
- Image: cules-not-decul:v1
- Port host: 127.0.0.1:8090
- Port container: 8090
- Restart policy: unless-stopped
- Volume: cules-data:/app/data-app
- Konfigurasi lingkungan dibaca dari file .env lokal.

Perintah:

docker run -d \
  --name cules-not-decul \
  --restart unless-stopped \
  --env-file .env \
  -p 127.0.0.1:8090:8090 \
  -v cules-data:/app/data-app \
  cules-not-decul:v1

## 4. Hasil Pengujian

### 4.1 Status Container

Container berhasil berjalan dengan status running dan health check healthy.

### 4.2 Endpoint Kesehatan

Pengujian:

curl http://127.0.0.1:8090/health

Respons:

{"status":"ok","host":"103c8767f241"}

### 4.3 Halaman Utama

Pengujian:

curl -I http://127.0.0.1:8090/

Respons HTTP 302 Found dengan tujuan /login.

Respons tersebut menunjukkan aplikasi mengarahkan pengguna yang belum login ke halaman login.

### 4.4 Log Container

Perintah:

docker logs --tail 30 cules-not-decul

Hasil:

Cules Not Decul berjalan di http://0.0.0.0:8090

## 5. Kesimpulan

Image Docker berhasil dibuat dan container aplikasi berhasil dijalankan. Pemeriksaan health check menunjukkan status healthy. Endpoint /health memberikan respons berhasil, sedangkan halaman utama mengarahkan pengguna yang belum login ke halaman /login.

Port aplikasi dipublikasikan pada 127.0.0.1 sehingga tidak langsung terbuka ke seluruh jaringan.
