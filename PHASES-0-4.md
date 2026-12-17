# VYNZA / Catatan implementasi fase 0-4

## Audit

Delapan folder Git lokal berada di main dengan tracking origin/main. Backend dan WebApp berisi pekerjaan lokal sebelum implementasi. Android memiliki cache Gradle lokal. HEAD lokal delapan repo cocok dengan main pada pemeriksaan git ls-remote. Perbandingan ini tidak mencakup perubahan yang belum di-commit. Tidak ada push.

Backend mendukung SQLite dan PostgreSQL melalui DATABASE_URL. Jangan menjalankan supabase_schema.sql untuk upgrade karena berisi DROP TABLE. Pastikan kolom songs.lyrics dan tabel listening_history tersedia. Pengujian yang mengubah data memakai SQLite terisolasi. Migrasi 002_playback diterapkan pada Supabase dengan persetujuan pemilik. Jangan gunakan akun demo untuk produksi.

## API

- GET /api/v1/history dengan Bearer JWT mengembalikan maksimal 30 ID lagu berbeda dari pemutaran terbaru. POST ke jalur sama menerima JSON `{"song_id":1}` dan mengembalikan 204. Web mencatat setelah tiga detik dan memuat ulang saat jendela aktif. Riwayat tamu hanya di memori.
- Pencarian songs mencakup judul, artis, genre dan album. Daftar populer web memakai play_count kumulatif. Rekomendasi memakai genre favorit dan riwayat.
- GET /api/v1/songs/{id}/stream menerima Range. Kualitas asli tersedia secara default. Untuk file lokal, letakkan MP3 yang sudah dienkode di uploads/audio/variants/{96|160|320}/{nama_file_lengkap}.mp3, misalnya variants/160/track.wav.mp3. Katalog mengirim qualities. Parameter quality=160 memilih varian dan permintaan varian yang tidak ada mengembalikan 404. Tidak ada transcoding otomatis. Unduhan menyimpan sumber asli.
- Login dan registrasi masing-masing dibatasi 20 permintaan per menit per IP per proses. Tinjau proxy sebelum deployment. Impor, pemindaian folder dan penghapusan lagu membutuhkan admin. Playlist dibatasi ke pemilik.
- Set JWT_SECRET yang stabil di lingkungan server. Jika kosong, token berakhir saat server dimulai ulang. Akun demo SQLite baru memakai VYNZA_SEED_ADMIN_PASSWORD dan VYNZA_SEED_USER_PASSWORD atau nilai acak. Akun lama tidak berubah.

## Pengujian lokal

1. Dari Backend jalankan `go test -count=1 ./...`. Tes router menggunakan SQLite memori dan file sementara.
2. Untuk pengujian manual gunakan database lokal terpisah. Di PowerShell dari Backend jalankan `go build -buildvcs=false -o "$env:TEMP/vynza-local.exe" ./cmd/api`. Jalankan binary dari direktori sementara tanpa .env dengan DATABASE_URL kosong dan DB_PATH diatur ke :memory:. Port default 8085.
3. Dari WebApp jalankan `npm.cmd run build` dan `npm.cmd run dev`. VITE_API_BASE dapat mengganti http://localhost:8085/api/v1.
4. Daftar lewat Setelan. Putar lagu, tunggu tiga detik, buka ulang akun dan cek Baru diputar. Pastikan akun kedua tidak melihat riwayat pertama. Uji favorit, pencarian album, antrean, pengulangan dan timer.
5. Uji crossfade pada dua lagu panjang. Pilih nilai nol sebelum memulai lagu untuk mode tanpa jeda. Jika kedua sumber bisa didekode, AudioBufferSourceNode dijadwalkan pada jam Web Audio yang sama. Jika tidak, pemutar menggunakan dua elemen audio dan event ended. Cek unduhan di tab yang sudah terbuka saat jaringan dimatikan.


## Cakupan dan hasil pemeriksaan

Build produksi WebApp, AdminDashboard dan LandingPage lulus. Verifikasi Go mencakup go vet, tes router SQLite, pembacaan antrean dengan login kedua, isolasi akun, tes kredensial admin sementara dan pemeriksaan Supabase hanya-baca sesudah migrasi. Build terakhir WebApp memakai konfigurasi API normal. Server tes dihentikan. Pemeriksaan Android terbatas pada kode dan konfigurasi karena Java aktif adalah Java 8 dan SDK Android 34 tidak ditemukan di lokasi standar.

| Fase | Perubahan dan bukti |
| --- | --- |
| 0 | Inventaris delapan repo, branch main, remote GitHub, port, kontrak API, struktur SQL, build awal dan tes regresi |
| 1 | Midnight Violet, Light, AMOLED dan Adaptive, komponen responsif dan preferensi gerak. Kontras Light diperbaiki dan diperiksa ulang pada lebar 360 px |
| 2 | Profil, riwayat, tren, rekomendasi, posisi, antrean, akses playlist, autentikasi, kualitas audio dan Range. Tes integrasi Go memakai SQLite. Pemeriksaan Supabase membaca skema, akses playback_state dan kueri katalog |
| 3 | Beranda, pencarian gabungan, profil, koleksi, playlist, artis, album dan navigasi dua bahasa. Pencarian Neon Horizon mengembalikan dua lagu. Pendaftaran dan edit profil bertahan setelah muat ulang |
| 4 | Lirik, antrean, DSP, timer, crossfade, jadwal audio, unduhan dan cache aplikasi. Browser memutar WAV 14 detik, berpindah otomatis, lalu memulihkan posisi 0:08. Setelah kedua server uji dimatikan, tab baru menampilkan satu lagu tersimpan dan pemutaran berjalan hingga 0:03 sebelum dijeda |

### Sinkronisasi

GET dan PUT /api/v1/playback menggunakan token pengguna. Web menyimpan posisi setiap 10 detik saat aktif, ketika dijeda dan ketika halaman ditinggalkan. Lanjutkan memulihkan antrean hingga 200 ID. Konflik revisi mengembalikan 409 dan menghentikan penimpaan otomatis. Gunakan Muat posisi terbaru lalu Lanjutkan. Ini adalah pemulihan sesi, tanpa kendali jarak jauh secara langsung.

### Batas pengujian

- Uji browser memakai WAV sintetis dan database sementara. Tes tidak mengukur selisih keluaran perangkat audio per sampel. Pemutaran tanpa jeda memerlukan dua sumber yang siap sebelum transisi. Dekoder memori dibatasi pada durasi katalog hingga 360 detik dan ukuran respons hingga 12 MiB dengan Content-Length. Pengacakan dan ulang satu menggunakan dek streaming.
- Pilihan 96, 160, dan 320 kbps memerlukan varian dari operator. Sampul eksternal dan Picture-in-Picture bergantung pada jaringan dan fitur browser.
- Akun uji tidak dibuat di Supabase. Uji lintas perangkat fisik dan seluruh kombinasi browser, tema dan bahasa belum dilakukan. Pesan teknis dari server dapat menggunakan bahasa Inggris.
- AdminDashboard memakai API localhost:8085. Android memakai 10.0.2.2:8085 dan masih pada tahap awal. Gradle Windows memanggil instalasi sistem dan konfigurasi build membutuhkan JDK 17. LandingPage memakai port 5173 dan tautan localhost untuk pengalaman lokal. Skrip dev/integration_test.ps1 mengandalkan akun lama dan membuat playlist sehingga tidak digunakan untuk pengujian produksi.
- Android, panel admin dan situs pemasaran tidak diubah dalam pengerjaan ini. Fase berikutnya terpisah dari rilis WebApp dan API.

### Mengulang tes

Gunakan petunjuk Backend/README.md untuk katalog uji. Di WebApp atur VITE_API_BASE untuk katalog tersebut sebelum build, lalu jalankan npm.cmd run preview. Gunakan satu origin yang sama untuk uji unduhan dan tutup terminal uji setelah selesai. Bangun kembali tanpa variabel uji sebelum distribusi.
