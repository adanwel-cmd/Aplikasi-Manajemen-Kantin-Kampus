# Aplikasi Manajemen Kantin Kampus

Aplikasi web statis dengan tampilan administrasi sederhana untuk Studi Kasus 11 Mini Programming Project UAS Logika Pemrograman.

## Menjalankan di GitHub Pages (tanpa database, backend, atau localhost)

1. Buat repository baru di GitHub.
2. Upload `index.html` ke bagian paling luar/root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses publikasi selesai. GitHub akan memberikan URL website.

Tidak perlu memasang Python, Node.js, database, atau menjalankan localhost.

## Fitur

- Daftar makanan dan minuman, harga, serta stok.
- Pencarian dan filter kategori.
- Keranjang: tambah, kurangi, hapus, dan kosongkan.
- Diskon 5% untuk subtotal minimal Rp50.000.
- Diskon 10% untuk subtotal minimal Rp100.000.
- Validasi stok dan pembayaran.
- Pembaruan stok hanya setelah pembayaran berhasil.
- Restock produk.
- Riwayat transaksi dan ekspor CSV.
- Laporan pendapatan dan produk terlaris.

## Penyimpanan data

Data disimpan menggunakan `localStorage` pada browser. Data akan tetap ada pada browser/perangkat yang sama setelah halaman ditutup dan dibuka kembali, tetapi tidak otomatis tersinkron antarperangkat atau antar pengguna. Menghapus data situs/browser dapat menghapus data aplikasi. Gunakan ekspor CSV untuk membuat salinan riwayat transaksi.

## Reset data demo

Untuk mengembalikan data awal, buka Developer Tools browser → Console, jalankan:
`localStorage.removeItem("kantinKampusData_v1")`
Kemudian muat ulang halaman.
