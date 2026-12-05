# KantinKita

KantinKita adalah rancangan sistem pemesanan makanan dan minuman untuk lingkungan kantin kampus. Sistem ditujukan untuk membantu pelanggan menemukan menu, membuat pesanan, dan memantau statusnya, sekaligus membantu pengelola kantin mengelola menu serta pesanan.

> **Status repositori:** dokumentasi perencanaan dan latihan Git/GitHub. Aplikasi KantinKita belum diimplementasikan, sehingga repositori ini belum memiliki server atau executable untuk dijalankan.

## Isi repositori

```text
KantinKita/
├── README.md
└── docs/
    ├── ruang-lingkup.md
    ├── pengguna.md
    ├── kebutuhan-fungsional.md
    ├── kebutuhan-nonfungsional.md
    ├── user-stories.md
    └── acceptance-criteria.md
```

## Cara menggunakan repositori

1. **Clone repositori** dari GitHub:

   ```bash
   git clone https://github.com/USERNAME/KantinKita.git
   cd KantinKita
   ```

   Ganti `USERNAME` dengan nama akun GitHub pemilik repositori.

2. **Baca dokumentasi** sesuai urutan: `docs/ruang-lingkup.md`, `docs/pengguna.md`, `docs/kebutuhan-fungsional.md`, `docs/kebutuhan-nonfungsional.md`, `docs/user-stories.md`, lalu `docs/acceptance-criteria.md`.

3. **Buka dan pratinjau Markdown.** Kamu dapat membuka folder ini dengan Visual Studio Code, lalu membuka file `.md` dan memilih *Open Preview* untuk melihat formatnya.

4. **Gunakan Issue untuk mencatat pekerjaan.** Buat Issue berdasarkan kebutuhan pada dokumen user story, beri label seperti `documentation`, `enhancement`, atau `good first issue`, lalu hubungkan pekerjaan melalui pesan commit.

## Perintah Git untuk latihan

```bash
# Periksa perubahan
 git status

# Tambahkan file yang diubah
 git add docs/nama-file.md

# Simpan perubahan dengan pesan yang menjelaskan tujuan
 git commit -m "docs: jelaskan perubahan"

# Kirim commit ke GitHub
 git push origin main
```

Sebelum push pertama, tambahkan alamat repository GitHub sebagai remote jika belum tersedia:

```bash
git remote add origin https://github.com/USERNAME/KantinKita.git
git branch -M main
git push -u origin main
```

## Issue yang dirujuk

Nomor berikut adalah rancangan urutan Issue yang dirujuk oleh user story. Buat Issue di GitHub dengan urutan ini atau sesuaikan nomor pada `docs/user-stories.md` jika nomor aktual berbeda.

1. Menampilkan katalog dan detail menu.
2. Membuat keranjang dan checkout pesanan.
3. Melihat status pesanan.
4. Mengelola data menu sebagai admin.
5. Memproses dan memperbarui status pesanan sebagai admin.

## Catatan pengembangan

Repositori ini berfokus pada analisis kebutuhan dan dokumentasi. Implementasi aplikasi, pemilihan teknologi, desain basis data, dan integrasi pembayaran belum termasuk dalam hasil latihan ini.
