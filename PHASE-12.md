# Phase 12 — QA dan persiapan rilis

Kandidat Windows lokal 20261220-015107 menggunakan Backend a6cb6b1 dan WebApp 96363f6. SHA-256 vynza.exe adalah `3E5E214472B3AE29D6B81D501ABDD252F8A0A5C8C8C91EE0AF5424B015762503`. Distribusikan bersama web dan serve.ps1. AdminDashboard serta LandingPage dibangun terpisah.

## Hasil pengujian lokal

| Area | Hasil |
| --- | --- |
| Backend | go test -count=1 ./... dan go vet ./... lulus. Termasuk uji 503 dan penghitung kegagalan saat koneksi DB ditutup. |
| Rilis Windows | Edge memutar WAV sintetis melalui WebApp. HTTP Range mengembalikan header RIFF. JS gzip 106.289 byte dari 346.223 byte. Akses metrik tanpa token mendapat 401. |
| AdminDashboard | Login, unggah WAV, ID tersimpan, pending tersembunyi, aktivasi via API, putar di WebApp 390 px, cabut izin dan verifikasi stream 404 lulus. |
| LandingPage | Build dan tes Edge 390/1280 px lulus untuk tautan internal, penanganan preview gagal dan ketiadaan tautan localhost. Menu mobile dapat dibuka. |
| Android | APK debug API 34, dua unit test lulus. Lint 0 error, 10 peringatan termasuk pemeriksaan dependensi yang dilewati karena API lint tidak kompatibel. |
| Media Android | Pemutaran latar belakang, jeda lewat kontrol sistem dan pemutaran Cybernetic Highway dari Koleksi setelah koneksi API dilepas dan proses aplikasi dimulai ulang lulus. |
| Sinkronisasi | Edge menyimpan Electric Sunset pada 4,935 detik dan antrean 4,2. Android 14 melanjutkan pada 4,934 detik, maju ke Raindrops on Asphalt dan menyimpan 2,801 detik. WebApp melanjutkan dan maju ke Cybernetic Highway. |

## Sebelum publikasi

1. Tentukan host HTTPS, simpan JWT_SECRET di server dan siapkan volume persisten. Cadangkan database serta unggahan. Verifikasi migrasi 002_playback dan uji 003_licenses di staging sebelum persetujuan produksi.
2. Catat izin valid melalui API admin. Verifikasi katalog dan streaming dengan akun uji. Sembilan lagu koleksi pribadi belum memiliki bukti izin streaming publik.
3. Bangun AdminDashboard dengan VITE_API_BASE tujuan dan LandingPage dengan VITE_WEB_URL serta VITE_ADMIN_URL. Periksa tautan publik dan akses admin.
4. Build Android dengan vynzaReleaseApiUrl HTTPS dan signing key rilis. Uji HP fisik sebelum distribusi.
5. Pantau /api/v1/ready dan /api/v1/admin/metrics. Jika verifikasi gagal, hentikan proses dan gunakan versi sebelumnya yang kompatibel dengan skema serta aturan lisensi.
