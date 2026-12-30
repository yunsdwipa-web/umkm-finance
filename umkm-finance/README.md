# UMKM Finance
PHP 8.1+, PDO SQLite, Bootstrap CDN. Prototipe lokal satu pemilik tanpa login. Jangan publikasikan dengan data asli.

1. Ekstrak ZIP, buka terminal di folder umkm-finance.
2. Cek `php -v` dan `php -m` (harus ada pdo_sqlite).
3. Jalankan `php -S 127.0.0.1:8000 -t public`.
4. Buka http://localhost:8000. Database finance.sqlite dibuat otomatis.
5. Tambahkan produk, transaksi dan pengeluaran. Filter laporan sesuai tanggal.

Online: gunakan workspace PHP yang mendukung PDO SQLite, jalankan `php -S 0.0.0.0:8000 -t public` dan buka preview port 8000. Batasi akses workspace; gunakan data dummy saja. Bootstrap membutuhkan internet.

Uji: Kopi Susu modal 8000 jual 18000, jual 3, pengeluaran 10000. Omzet 54000, HPP 24000, laba 20000. Edit harga produk menjadi 20000; transaksi lama tetap 54000. Produk yang sudah terjual tidak dapat dihapus.

File database.php membuat tabel dan koneksi. public/index.php berisi fungsi, pemrosesan POST, query laporan, HTML dan JavaScript. Database di luar document root. Backup file SQLite saat server berhenti. Tidak mencakup login, stok, retur, pajak, piutang, jurnal akuntansi atau koreksi transaksi.
