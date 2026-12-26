# ForgerCast

Dibuat oleh LainForger

Saat pertama membuka **ForgerCast** setelah instalasi, pilih **Kabel USB** atau **Wi-Fi** di layar sambutan. Ikuti empat langkah panduan, lalu konfirmasi dengan **Pakai USB** atau **Pakai Wi-Fi**. Klik **Kembali** di langkah pertama untuk memilih ulang. **Lewati** langsung membuka panel dalam mode USB.

Setelah itu, tombol **?** di panel utama membuka kembali panduan. Membaca panduan lewat tombol ini tidak mengubah sambungan aktif.

## Pasangkan HP lewat QR

1. Sambungkan HP Android 11+ dan laptop ke Wi-Fi pribadi yang sama. Di HP, buka **Opsi pengembang → Debugging nirkabel** dan aktifkan.
2. Di ForgerCast, pilih **Wi-Fi → Atur Wi-Fi → Pasangkan dengan kode QR**. Jika laptop sudah terdaftar di HP, cukup pilih **Pakai Wi-Fi** tanpa memasangkan ulang.
3. Di menu **Debugging nirkabel** HP, ketuk **Pasangkan perangkat dengan kode QR**. Pindai kode di laptop. QR berlaku dua menit. Klik **Kode baru** jika kedaluwarsa. Jangan bagikan kode atau menampilkannya saat LIVE.
4. Setelah alamat HP terisi, klik **Gunakan Wi-Fi** dan konfirmasi jika diminta. Jika penyandingan berhasil tetapi alamat masih kosong, klik **Cari HP** atau isi alamat utama dari halaman Debugging nirkabel.

Jika jaringan menghalangi penemuan HP, gunakan opsi manual. Di HP pilih **Pasangkan perangkat dengan kode**. Masukkan alamat penyandingan dan enam digit dari pop-up HP lalu klik **Pasangkan**. Isi kolom paling atas dengan alamat dan port utama dari halaman Debugging nirkabel, lalu klik **Gunakan Wi-Fi**.

## Mulai menampilkan layar

1. Untuk USB, sambungkan kabel data dan izinkan Debugging USB. Untuk Wi-Fi, ikuti langkah di atas.
2. Klik **Tampilkan layar HP**. Untuk pindah koneksi, klik tombol tujuan lalu konfirmasi dengan **Pakai Wi-Fi** atau **Pakai USB**. Pilih **Batal**, tekan **Esc**, atau tutup dialog untuk mempertahankan koneksi sekarang. Setelah konfirmasi, aplikasi memeriksa sambungan sebelum memulai ulang gambar dan suara sebentar. Tunggu sampai **ANDROID / WI-FI** dan **Layar terhubung** muncul sebelum mencabut kabel. Periksa ulang tangkapan jendela di aplikasi siaran setelah pindah.
3. Di aplikasi siaran, gunakan sumber video **Layar HP** dari `scrcpy.exe`. Pastikan gambar game muncul di pratinjau.
4. Biarkan keluaran utama Windows di headset atau speaker fisik. Di mixer aplikasi siaran, ikuti nama perangkat di bagian **Keluaran audio game**. Pilih **Steam Streaming Speakers** jika tersedia. Jika panel memakai speaker atau headset utama Windows, tangkap perangkat tersebut sebagai audio desktop.
5. Putar efek suara game. Pastikan meter aplikasi dan meter audio di aplikasi siaran sama-sama bergerak. Suara desktop lain bisa ikut terdengar jika kamu menangkap speaker biasa.

## Membuka pengaturan Wi-Fi lagi

Saat memakai USB, klik **Wi-Fi** di bagian atas lalu pilih **Atur Wi-Fi**. Saat memakai Wi-Fi, tombol **Atur Wi-Fi** juga muncul di panel status. Pilih **Panduan Wi-Fi** untuk membaca petunjuk atau **Batal** untuk mempertahankan sambungan yang aktif.

Jika laptop sudah terdaftar di HP, aktifkan Debugging nirkabel dan pilih **Wi-Fi → Pakai Wi-Fi**. ForgerCast memeriksa koneksi HP dan port yang tersedia. Saat muncul **Wi-Fi terhubung**, klik **Tampilkan layar HP** jika preview belum aktif.

ForgerCast menyimpan satu alamat IP dan port utama yang terakhir berhasil digunakan di akun Windows ini. Koneksi baru menggantikan alamat sebelumnya. Aplikasi tidak menyimpan riwayat alamat, QR, atau kode penyandingan.

Setelah memilih **Lupakan** di HP, buka **Atur Wi-Fi** dan pindai QR baru. Tunggu sampai alamat terisi lalu klik **Gunakan Wi-Fi**. IP dapat tetap sama jika HP masih di jaringan yang sama. Cocokkan IP dan port dengan halaman utama Debugging nirkabel. Port penyandingan hanya dipakai saat memasangkan. Jika alamat belum muncul, pilih **Cari HP** atau isi alamat utama dari HP yang baru dipasangkan.

## Supaya permainan tetap lancar

- **USB** memakai profil awal **Cepat** dengan 1024 px, maksimal 60 FPS, 5 Mbps.
- **Wi-Fi** memakai profil awal **Main ringan** dengan 960 px, maksimal 30 FPS, 4 Mbps. Kedua profil memakai akselerasi GPU jika tersedia dan tanpa tambahan buffer gambar. Batas FPS berlaku untuk salinan layar. Beban dan kualitas jaringan tetap bisa memengaruhi permainan.
- Hentikan tampilan untuk memilih profil lain. Pilihan masing-masing koneksi diingat selama aplikasi terbuka. Pilih **Cepat** untuk lebih banyak frame atau **Main ringan** jika HP panas. Jika Wi-Fi tidak stabil, coba kembali ke USB.
- Matikan Debugging nirkabel sesudah selesai. Menutup aplikasi tidak mencabut izin perangkat.

## Pilih tempat mendengar

| Saya dengar di | HP | Laptop | Jalur Steam untuk siaran |
|---|---|---|---|
| HP saja | Ya | Tidak | Aktif |
| Laptop saja | Tidak | Ya | Aktif |
| HP dan laptop | Ya | Ya | Aktif |

Tabel berlaku jika jalur Steam aktif dan game mengizinkan penangkapan audio. Dengan jalur Steam atau VB-CABLE, **Volume laptop** hanya mengatur seberapa keras suara game di laptop. Jika hanya mengandalkan tangkapan desktop, volume 0% dan **HP saja** ikut menghilangkan suara game dari tangkapan itu. Peralihan ke atau dari **Laptop saja** menyambungkan ulang audio sebentar. Video tetap berjalan.

## Jika suara bermasalah

**Buffer audio** menunjukkan cadangan suara yang ditargetkan aplikasi. Saat paket terlambat, aplikasi bisa menambah cadangan ini sehingga suara di laptop sedikit lebih lambat. Angka **Terisi ulang** menunjukkan berapa kali jalur yang paling sering kekurangan data sempat mengisi ulang sejak dibuka. Arahkan kursor ke angka itu untuk melihat rincian laptop dan LIVE. Jika hitungannya terus naik saat bermain, coba USB. Peralihan akan menghentikan gambar dan suara sebentar.

- **Meter ForgerCast bergerak, tetapi siaran senyap** — cek perangkat audio di aplikasi siaran dan pastikan sumber itu tidak dibisukan. Gunakan hanya satu sumber audio game untuk menghindari suara ganda. Mikrofon untuk bicara bisa dipakai terpisah.
- **Meter aplikasi diam saat game berbunyi** — coba **Laptop saja**. Beberapa aplikasi Android membatasi penyalinan audio. Mode ini juga dapat meneruskan bunyi notifikasi HP.
- **Suara bergema** — jika mendengar suara HP dan laptop bersamaan, pilih **HP saja** untuk mendengar langsung dari HP dengan jalur Steam tetap aktif. Pilih **Laptop saja** jika ingin mendengar melalui headset di laptop. Pastikan aplikasi siaran menangkap suara game hanya sekali.
- **Perangkat Steam tidak tersedia** — jika panel menampilkan CABLE Output, pilih input tersebut di mixer aplikasi siaran. Tanpa perangkat virtual, pilih **HP dan laptop** pada Android 13 ke atas atau **Laptop saja** pada Android 11 ke atas dan tangkap speaker utama. Mode **HP saja** memerlukan perangkat virtual untuk mengirim suara ke LIVE.
- **Privasi** — semua tampilan HP dapat terlihat di pratinjau dan audio aplikasi lain dapat ikut terdengar. Tutup aplikasi pribadi dan aktifkan Jangan Ganggu sebelum bersiaran.

ForgerCast tidak memulai siaran secara otomatis. Preview biasa tidak menyimpan rekaman. Klik **Hentikan tampilan** untuk menghentikan gambar dan suara.

Jika memilih **Rekam**, aplikasi menyimpan layar penuh dan suara HP yang diizinkan Android ke MP4 di Videos\ForgerCast. Jalur audio khusus LIVE berhenti sementara selama merekam. Jangan berganti ke mode rekam saat sedang siaran.

[Dokumentasi audio scrcpy](https://github.com/Genymobile/scrcpy/blob/master/doc/audio.md) · [Lisensi NAudio](lisensi/NAudio-LICENSE.txt)
