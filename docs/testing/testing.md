
# Testing
1. Fungsional<br>
    | Area | Skenario | Hasil |
    | - | - | - |
    | Registrasi | Mendaftar dengan data valid | Berhasil membuat akun Buyer, otomatis login, dan diarahkan ke katalog |
    | Registrasi | Username sudah terdaftar | Muncul pesan `Username sudah terdaftar. Silakan login.` dan akun tidak dibuat |
    | Registrasi | Nama kurang dari 2 karakter | Muncul pesan `Nama minimal 2 karakter.` |
    | Registrasi | Username kurang dari 3 karakter atau memakai karakter tidak valid | Muncul pesan `Username minimal 3 karakter dan hanya boleh huruf, angka, titik, garis bawah, atau strip.` |
    | Registrasi | Password kurang dari 6 karakter | Muncul pesan `Password minimal 6 karakter.` |
    | Registrasi | Kolom wajib dikosongkan | Form tidak dapat dikirim dan muncul validasi kolom wajib diisi |
    | Login dan Logout | Login dengan data valid (Buyer) | Berhasil masuk, diarahkan ke katalog, dan muncul notifikasi selamat datang |
    | Login dan Logout | Login dengan data valid (Admin) | Berhasil masuk dan diarahkan ke dashboard Admin |
    | Login dan Logout | Username atau password salah | Muncul pesan `Username atau password salah.` |
    | Login dan Logout | Username atau password kosong | Muncul pesan `Username dan password wajib diisi.` |
    | Login dan Logout | Refresh halaman setelah berhasil login | Sesi tetap aktif dan tidak terlogout |
    | Login dan Logout | Logout | Sesi dihapus, diarahkan ke halaman login, dan muncul notifikasi logout |
    | Login dan Logout | Tombol tampilkan/sembunyikan password | Password berubah antara terlihat dan tersembunyi |
    | Login dan Logout | Tombol akun demo Buyer/Admin | Form otomatis terisi username dan password akun demo |
    | Katalog | Membuka halaman katalog | Daftar produk tampil lengkap dengan foto, nama, brand, grade, harga, dan status |
    | Katalog | Mencari produk berdasarkan nama | Produk yang tampil sesuai kata kunci pencarian |
    | Katalog | Memfilter produk berdasarkan kategori | Produk yang tampil hanya dari kategori terpilih |
    | Katalog | Memfilter produk berdasarkan harga minimum dan maksimum | Produk yang tampil sesuai rentang harga |
    | Katalog | Filter tidak menemukan produk | Muncul pesan `Tidak ada produk yang sesuai dengan filter saat ini.` |
    | Katalog | Menekan tombol Reset filter | Semua filter dihapus dan seluruh produk tampil kembali |
    | Katalog | Produk berstatus `sold` | Tombol berubah menjadi `Sudah Terjual` dan tidak bisa diklik |
    | Katalog | Produk sudah ada di keranjang | Tombol berubah menjadi `Di Keranjang` dan tidak bisa diklik |
    | Katalog | Admin melihat katalog | Tombol berubah menjadi `Mode Admin` dan tidak bisa diklik |
    | Katalog | Belum login menekan tombol tambah ke keranjang | Diarahkan ke halaman login dengan pesan untuk login sebagai Buyer |
    | Keranjang | Buyer menambahkan produk `available` ke keranjang | Produk masuk keranjang, jumlah item di navbar bertambah, dan muncul notifikasi berhasil |
    | Keranjang | Buyer menambahkan produk yang sama dua kali | Ditolak dengan pesan `Produk one-of-one ini sudah ada di keranjang Anda.` |
    | Keranjang | Buyer menambahkan produk `sold` | Ditolak dengan pesan `Produk sudah terjual dan tidak dapat ditambahkan ke keranjang.` |
    | Keranjang | Membuka halaman keranjang | Daftar item, status, jumlah item, dan total harga tampil sesuai |
    | Keranjang | Menghapus item dari keranjang | Item hilang, total harga diperbarui, dan muncul notifikasi berhasil |
    | Keranjang | Belum login membuka halaman keranjang | Muncul halaman yang meminta login sebagai Buyer |
    | Keranjang | Admin membuka halaman keranjang | Muncul pesan `Akses Khusus Buyer` |
    | Keranjang | Ada produk di keranjang yang sudah terjual | Muncul peringatan produk sudah terjual dan tombol checkout tidak bisa diklik |
    | Checkout | Buyer melakukan checkout dengan keranjang berisi produk `available` | Order dibuat berstatus `pending`, keranjang dikosongkan, dan diarahkan ke halaman Pesanan Saya |
    | Checkout | Checkout keranjang kosong | Ditolak dengan pesan `Keranjang Anda masih kosong.` |
    | Checkout | Checkout saat ada produk di keranjang yang sudah terjual | Ditolak dengan pesan produk sudah terjual dan diminta menghapus item tersebut |
    | Pesanan Saya | Buyer membuka halaman Pesanan Saya | Menampilkan semua pesanan milik sendiri beserta status `PENDING`/`PAID`, item, dan total harga |
    | Pesanan Saya | Buyer melakukan simulasi bayar pada pesanan `pending` | Pesanan berubah menjadi `PAID` dan produk berubah menjadi `sold` |
    | Pesanan Saya | Buyer melakukan simulasi bayar dua kali | Ditolak dengan pesan `Pesanan ini sudah dibayar.` |
    | Pesanan Saya | Produk pada pesanan sudah terjual ke pembeli lain | Pembayaran gagal dengan pesan produk sudah terjual ke pembeli lain |
    | Pesanan Saya | Belum login membuka halaman Pesanan Saya | Muncul halaman yang meminta login sebagai Buyer |
    | Pesanan Saya | Admin membuka halaman Pesanan Saya | Muncul pesan `Halaman Khusus Buyer` dan tombol menuju pesanan masuk Admin |
    | Admin | Belum login membuka halaman Admin | Muncul halaman login Admin |
    | Admin | Buyer membuka halaman Admin | Muncul pesan `Akses Ditolak (Khusus Admin)` |
    | Admin | CRUD produk (tambah, lihat, ubah, hapus) | Data produk berhasil dibuat, ditampilkan, diubah, dan dihapus |
    | Admin | Menambah produk dengan kategori, brand, grade, harga, dan status | Produk tersimpan dan tampil di katalog |
    | Admin | Mengunggah gambar produk dengan format valid | Gambar tersimpan dan tampil di katalog serta tabel admin |
    | Admin | Mengunggah file yang bukan gambar | Muncul pesan `Format gambar harus JPG, PNG, WEBP, atau GIF.` |
    | Admin | Mengunggah gambar berukuran lebih dari 5 MB | Muncul pesan `Ukuran gambar maksimal 5 MB.` |
    | Admin | Menghapus produk yang sudah ada di riwayat pesanan | Ditolak dengan pesan produk sudah ada dalam riwayat pesanan |
    | Admin | CRUD kategori (tambah, lihat, ubah, hapus) | Data kategori berhasil dibuat, ditampilkan, diubah, dan dihapus |
    | Admin | Menambah kategori dengan nama yang sudah ada | Ditolak dengan pesan `Nama kategori sudah ada.` |
    | Admin | Menghapus kategori yang masih dipakai produk | Ditolak dengan pesan kategori masih digunakan oleh produk |
    | Admin | Melihat Pesanan Masuk | Semua pesanan dari semua pembeli tampil beserta data pembeli, item, total, dan status |
    | Admin | Memfilter pesanan berdasarkan status | Pesanan yang tampil sesuai filter `Semua`, `Pending`, atau `Paid` |
    | Admin | Melihat total pendapatan lunas | Total pendapatan dihitung dari jumlah `total_price` pesanan berstatus `paid` |
    | Hak Akses | Buyer mengakses endpoint khusus Admin | Ditolak dengan status `403` dan pesan akses ditolak |
    | Hak Akses | Admin mengakses endpoint khusus Buyer | Ditolak dengan status `403` dan pesan fitur belanja khusus Buyer |
    | Hak Akses | Belum login mengakses endpoint yang membutuhkan login | Ditolak dengan status `401` dan pesan autentikasi diperlukan |
    | Hak Akses | Buyer mengakses data pesanan milik buyer lain | Data pesanan buyer lain tidak ditampilkan |
    | Sesi | Refresh di halaman katalog, keranjang, pesanan, atau admin | Tetap berada di halaman tersebut dan status login tetap terjaga |
    | Sesi | Mengakses halaman dengan URL yang tidak dikenal | Halaman katalog ditampilkan |
    | Tampilan | Membuka aplikasi di ukuran HP, tablet, dan desktop | Tampilan menyesuaikan layar dan komponen tetap rapi |
    | Tampilan | Mengunggah gambar produk lalu batal memilih file | Preview gambar sebelumnya tetap tampil atau tidak berubah |
