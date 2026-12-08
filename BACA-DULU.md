# ruangnada - Piano Interaktif

Piano web mandiri dalam satu file HTML. CSS, JavaScript, ikon SVG, dan mesin suara
sudah termasuk. Tidak ada dependensi, CDN, font eksternal, akun, atau server backend.

## Membuka

Buka `index.html` dengan browser, lalu klik sebuah tuts atau tekan Z.
Audio baru aktif setelah interaksi pengguna. Pastikan volume perangkat dan tab
browser tidak dimatikan.

Untuk memasang di website, unggah `index.html` ke layanan hosting statis milik Anda.
Paket ini adalah source code, bukan situs yang sudah dipublikasikan ke internet.

## Fitur

- 25 tuts (dua oktaf plus nada C teratas), dengan rentang awal C4-C6.
- Pergeseran rentang: mulai C2-C4 sampai C6-C8.
- Mouse, sentuhan beberapa jari, glissando, dan keyboard komputer.
- Suara piano hangat, piano elektrik, dan organ lembut.
- Volume, sustain, nama nada, deteksi akor mayor/minor tiga nada,
  dan visualisasi gelombang audio.
- Rekam, putar ulang, dan unduh stereo WAV 44.1 kHz / 16-bit.
- Metronom 40-200 BPM, birama 4/4, serta demo bawaan.
- Tata letak responsif. Di ponsel, gunakan penggeser rentang di bawah tuts.
- Panduan dan navigasi keyboard: Tab ke piano, panah memilih nada,
  lalu tahan Enter atau Spasi untuk membunyikan tuts yang berfokus.

## Tombol keyboard

Oktaf bawah, tuts putih: Z X C V B N M
Oktaf bawah, tuts hitam: S D G H J
Oktaf atas, tuts putih: Q W E R T Y U I
Oktaf atas, tuts hitam: 2 3 5 6 7

Tahan Spasi: sustain ketika area bermain aktif.
[ dan ]: geser satu oktaf ke bawah atau ke atas.
Esc: hentikan nada, rekaman yang aktif, pemutaran, dan metronom.

## Tentang suara dan rekaman

Suara menggunakan sintesis aditif Web Audio, bukan sampel piano akustik.
Rekaman menyimpan kejadian nada secara lokal di memori halaman, bukan mikrofon.
Batas rekaman adalah 3 menit atau 4.000 nada. Tombol WAV merender rekaman ke audio.
Sustain dan karakter suara setiap nada ikut direkam. Metronom tidak ikut diekspor.
Volume WAV mengikuti volume saat ekspor. Volume 0 menghasilkan WAV tanpa suara.

Unduh WAV sebelum menutup atau memuat ulang halaman. Tidak ada penyimpanan awan
atau pemulihan otomatis. Memulai rekaman baru akan meminta konfirmasi sebelum
mengganti rekaman sebelumnya. Pindah tab atau jendela menghentikan permainan dan
rekaman untuk menghindari nada yang tersangkut.

## Isi paket

- index.html: seluruh aplikasi dan source code yang bisa diedit.
- BACA-DULU.md: panduan ini.

## Pengujian

Diuji otomatis pada Chromium dengan viewport 320-1440 piksel, termasuk emulasi
ponsel dan sentuhan tiga jari. Pengujian memeriksa keluaran audio yang tidak nol,
jumlah tuts, akor, sustain, pergeseran oktaf, label tombol, glissando, rekam-putar,
ekspor WAV stereo, metronom, input tempo tidak valid, dan navigasi keyboard.
Tidak ada error JavaScript pada skenario uji tersebut. Browser lain dan perangkat
fisik belum diuji langsung.
