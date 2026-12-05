# Acceptance Criteria KantinKita

Acceptance criteria berikut digunakan untuk menentukan apakah hasil pengerjaan Issue memenuhi kebutuhan yang disepakati. Kriteria ditulis dalam format Given–When–Then.

## Issue #1 — Menampilkan katalog dan detail menu

1. **Given** pelanggan membuka halaman katalog, **When** data menu tersedia, **Then** sistem menampilkan nama menu, kategori, harga, dan status ketersediaan untuk setiap menu aktif.
2. **Given** terdapat menu yang dinonaktifkan, **When** pelanggan membuka katalog, **Then** menu tersebut tidak ditampilkan sebagai menu yang dapat dipesan.
3. **Given** pelanggan memasukkan kata kunci pencarian, **When** pencarian dijalankan, **Then** sistem hanya menampilkan menu yang namanya cocok dengan kata kunci tersebut tanpa membedakan huruf besar dan kecil.

## Issue #2 — Membuat keranjang dan checkout pesanan

1. **Given** pelanggan memilih menu yang tersedia, **When** pelanggan menambahkannya ke keranjang, **Then** item tampil pada keranjang dengan jumlah awal satu.
2. **Given** item sudah berada di keranjang, **When** pelanggan mengubah jumlah atau menghapus item, **Then** subtotal dan total dihitung ulang sesuai isi keranjang terbaru.
3. **Given** keranjang berisi minimal satu item, **When** pelanggan membuka checkout, **Then** sistem menampilkan nama item, jumlah, harga satuan, dan total sebelum pesanan dikirim.
4. **Given** ringkasan pesanan sudah benar, **When** pelanggan mengonfirmasi pesanan, **Then** sistem menyimpan pesanan dan menampilkan nomor pesanan unik.
5. **Given** keranjang kosong, **When** pelanggan mencoba checkout, **Then** sistem mencegah pengiriman pesanan dan memberi informasi bahwa keranjang masih kosong.

## Issue #3 — Melihat status pesanan

1. **Given** pelanggan memiliki pesanan yang tersimpan, **When** pelanggan membuka riwayat atau detail pesanan, **Then** sistem menampilkan nomor pesanan dan status terkininya.
2. **Given** admin mengubah status pesanan, **When** pelanggan memuat ulang detail pesanan, **Then** status terbaru ditampilkan.
3. **Given** pesanan berstatus Siap Diambil, **When** pelanggan melihat detail pesanan, **Then** sistem menampilkan informasi bahwa pesanan dapat diambil di kantin.

## Issue #4 — Mengelola data menu sebagai admin

1. **Given** admin telah masuk, **When** admin menyimpan menu baru dengan nama, kategori, dan harga yang valid, **Then** menu tersimpan dan dapat muncul di katalog jika diaktifkan.
2. **Given** admin memilih menu yang ada, **When** admin mengubah informasi dan menyimpan perubahan, **Then** katalog menggunakan informasi terbaru.
3. **Given** admin menonaktifkan menu, **When** pelanggan membuka katalog, **Then** menu tidak dapat dipilih untuk pesanan baru.

## Issue #5 — Memproses dan memperbarui status pesanan sebagai admin

1. **Given** terdapat pesanan baru, **When** admin membuka daftar pesanan, **Then** pesanan tampil dengan nomor, waktu, item, jumlah, dan status.
2. **Given** admin memiliki akses yang sah, **When** admin memperbarui status pesanan ke tahap berikutnya, **Then** status baru tersimpan dan dapat dilihat pelanggan.
3. **Given** pengguna bukan admin, **When** pengguna mencoba membuka fungsi pengelolaan pesanan, **Then** sistem menolak akses.