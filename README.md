# Pak Ade — Smart Ordering System (Pelanggan & Penjual)

Website statis yang dibagi menjadi dua tampilan: halaman pembeli dan dashboard penjual. Pesanan disinkronkan antarperangkat melalui Firebase Realtime Database.

## File
- `index.html` — website utama.
- `qris.png` — opsional, gambar QRIS resmi milik merchant. Letakkan di folder yang sama dengan index.html.

## 1. Konfigurasi Firebase
1. Buat project di https://console.firebase.google.com/.
2. Tambahkan aplikasi Web (`</>`) dan salin konfigurasi.
3. Aktifkan Realtime Database dan salin URL database.
4. Edit `index.html`, cari `const firebaseConfig` lalu ganti nilai placeholder dengan konfigurasi project milikmu.
5. Atur rules database. Untuk demo kuliah sementara, rules terbuka dapat dipakai hanya dengan data uji. Ini tidak aman untuk operasional publik. Sebelum digunakan sungguhan, wajib tambahkan Firebase Authentication, batasi hak baca/tulis dashboard penjual, validasi data di backend, dan jangan mengandalkan URL tersembunyi sebagai pengaman.

## 2. Dua halaman terpisah
- Pembeli: `https://USERNAME.github.io/NAMA-REPO/` atau `...?role=customer`
- Penjual: `https://USERNAME.github.io/NAMA-REPO/?role=seller`

Buat QR Code meja menggunakan URL pembeli. Simpan URL penjual hanya untuk perangkat penjual; catatan: tampilan terpisah ini belum merupakan autentikasi/keamanan admin.

## 3. Pembayaran
Website menyediakan dua metode:
- **QRIS:** pelanggan melihat/memindai QRIS statis milik merchant. Tambahkan file gambar QRIS resmi dengan nama `qris.png`. Penjual harus memeriksa transaksi pada aplikasi/akun merchant, lalu mengubah status pembayaran menjadi **Lunas** di dashboard. Website ini belum memproses pembayaran otomatis dan tidak menerima konfirmasi bank secara otomatis.
- **Bayar di kasir:** penjual menerima pembayaran langsung lalu dapat memperbarui status sesuai kondisi.

Jangan gunakan QRIS contoh atau QRIS milik pihak lain. Jangan menyatakan transaksi lunas hanya berdasarkan tombol pelanggan.

## 4. Upload GitHub Pages
Upload `index.html`, `README.md`, dan `qris.png` (jika tersedia) ke root repository. Buka Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.

## 5. Mengubah menu
Edit array `menuItems` di `index.html`. Ubah `name`, `desc`, dan `price` sesuai menu serta harga sebenarnya.

## Batasan & keamanan
Ini prototipe untuk demonstrasi. Dashboard belum memiliki login admin, sehingga siapa pun yang mengetahui URL admin dapat membuka tampilannya. Jangan gunakan database rules publik atau data pelanggan sungguhan untuk operasional. Untuk pembayaran otomatis, integrasikan payment gateway dengan backend/serverless function dan webhook terverifikasi; jangan pernah menaruh secret key gateway di JavaScript frontend atau repository publik.
