# Kebutuhan Nonfungsional KantinKita

Kebutuhan nonfungsional menetapkan kualitas sistem dan target yang dapat diuji.

| ID | Aspek | Kebutuhan terukur | Cara verifikasi |
|---|---|---|---|
| KNF-01 | Performa | Pada beban hingga 100 pengguna bersamaan dan koneksi uji minimal 10 Mbps, minimal 95% permintaan halaman katalog harus selesai dalam waktu maksimal 3 detik. | Uji beban dan catat persentil ke-95 waktu respons. |
| KNF-02 | Responsivitas | Halaman utama, katalog, keranjang, dan status pesanan harus dapat digunakan pada lebar layar 360 px sampai 1366 px tanpa gulir horizontal. | Uji tampilan pada viewport 360, 390, 768, 1024, dan 1366 px. |
| KNF-03 | Keamanan akun | Kata sandi tidak boleh disimpan dalam teks biasa; kata sandi harus disimpan menggunakan algoritma hashing khusus kata sandi seperti Argon2id atau bcrypt. | Inspeksi konfigurasi autentikasi dan data penyimpanan akun uji. |
| KNF-04 | Ketersediaan | Target ketersediaan layanan adalah minimal 99% dalam satu bulan kalender, di luar pemeliharaan terjadwal yang diumumkan. | Hitung persentase waktu layanan tersedia dari catatan pemantauan bulanan. |
| KNF-05 | Kemudahan penggunaan | Minimal 8 dari 10 peserta uji yang mewakili pelanggan harus dapat menyelesaikan simulasi pemesanan tanpa bantuan dalam waktu maksimal 3 menit. | Uji kegunaan dengan 10 peserta dan catat keberhasilan serta durasi. |