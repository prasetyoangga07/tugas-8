# TUGAS 8 PERTEMUAN 10 PRAKTIKUM PEMOGRAMAN MOBILE

tugas 8 pertemuan 10 praktikum pemograman web. <br>
Nama : Prasetyo Angga Permana <br>
NIM : H1D023028 <br>
Shift : A/A <br>

# Penjelasan Kode

1. Login.dart

Model untuk membaca response login API, berisi:

code

status

token

userID

userEmail

Terdapat fromJson() dengan pengecekan code == 200 untuk memastikan parsing data hanya dilakukan saat login berhasil.

2. Registrasi.dart

Model response registrasi dengan properti:

code

status

data (pesan atau hasil registrasi)

Parsing dilakukan langsung dari JSON tanpa kondisi khusus.

3. Produk.dart

Model representasi data produk:

id

kodeProduk

namaProduk

hargaProduk

Digunakan untuk menampilkan produk pada list dan detail.

🖥️ UI Pages

1. Login_page.dart

Halaman untuk login pengguna:

Input email & password

Validasi form wajib diisi

Link navigasi ke halaman registrasi

2. Registrasi_page.dart

Halaman pendaftaran akun baru:

Input nama minimal 3 karakter

Validasi email menggunakan regex

Password minimal 6 karakter

Konfirmasi password harus sama

3. Produk_page.dart

Halaman utama aplikasi berisi:

Daftar produk (ListView)

Tombol tambah produk pada AppBar

Drawer menu berisi Logout

Klik item untuk masuk halaman detail

4. Produk_detail.dart

Menampilkan detail produk:

Kode Produk

Nama Produk

Harga Produk

Tersedia tombol:

EDIT → menuju form edit

DELETE → konfirmasi sebelum penghapusan

5. Produk_form.dart

Halaman serbaguna untuk:

Menambah produk baru

Mengedit produk yang sudah ada

Mode form ditentukan otomatis melalui pengecekan data pada initState().

6. warning_dialog.dart

Widget AlertDialog reusable untuk:

Menampilkan pesan peringatan

Menampilkan pesan kesalahan

Memiliki callback opsional saat tombol OK ditekan

🔄 BLoC
produk_bloc.dart

Berisi logika bisnis untuk produk.
Saat ini menyediakan:

deleteProduk() → simulasi penghapusan dengan Future.delayed() selama 1 detik.

Fungsi nantinya bisa diganti dengan request API sungguhan.

🚀 Main Application
main.dart

Entry point Flutter yang menjalankan:

MaterialApp(title: "Toko Pras")

debugShowCheckedModeBanner: false

home: ProdukPage()
