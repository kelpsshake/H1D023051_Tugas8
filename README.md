# Tugas 8 - Aplikasi TokoKita 

## Identitas

| **Nama** | **Bunga Devina Firdaus** |
| **NIM** | **H1D023051** |
| **Shift Baru** | D |
| **Shift KRS** | A |

## Penjelasan Struktur File & Implementasi UI

Berikut adalah rincian teknis mengenai file-file antarmuka (UI) yang terdapat dalam direktori `lib/ui/`:

### 1. `registrasi_page.dart`
Halaman ini menangani proses pendaftaran pengguna baru ke dalam sistem.
* **Implementasi:** Menggunakan widget `TextFormField` yang dilengkapi dengan validasi input (seperti validasi format email dan panjang password).
* **Alur Proses:** Saat tombol registrasi ditekan, data dikirim ke endpoint API registrasi melalui `RegistrasiBloc`.
* **Respon:** Jika sukses, menampilkan dialog sukses dan mengarahkan pengguna ke halaman Login. Jika gagal, menampilkan pesan error peringatan.

### 2. `login_page.dart`
Berfungsi sebagai gerbang autentikasi utama untuk masuk ke dalam aplikasi.
* **Implementasi:** Meminta input Email dan Password dari pengguna.
* **Logika:** Melakukan verifikasi kredensial ke server. Jika valid, sistem akan menyimpan token sesi atau ID pengguna (menggunakan `UserInfo` class) untuk menjaga sesi tetap aktif.
* **Navigasi:** Pengguna yang berhasil login akan diarahkan secara otomatis (replacement route) menuju halaman dashboard utama (`ProdukPage`).

### 3. `produk_page.dart` (Dashboard Utama)
Halaman ini berfungsi sebagai pusat navigasi dan tampilan data utama setelah login berhasil.
* **Fitur Utama:** Menampilkan daftar seluruh produk yang diambil dari database server dalam bentuk `ListView`.
* **Komponen:**
    * **Drawer Menu:** Sidebar navigasi yang memuat opsi untuk Logout (keluar dari sesi).
    * **Floating Action Button (+):** Tombol pintas untuk menavigasi ke halaman tambah produk.
    * **List Item:** Setiap item produk dapat diklik (onTap) untuk membuka halaman detail spesifik produk tersebut.
* **Mekanisme:** Menggunakan `FutureBuilder` atau mekanisme `Bloc` untuk mengambil (fetch) data JSON dari API dan me-render list produk secara dinamis.

### 4. `produk_detail.dart`
Halaman ini menyajikan informasi mendalam mengenai satu produk spesifik yang dipilih pengguna.
* **Tampilan:** Menampilkan atribut lengkap produk seperti Kode Produk, Nama Barang, dan Harga dalam layout yang rapi.
* **Aksi CRUD:**
    * **Tombol Edit:** Membawa pengguna ke `ProdukForm` dengan menyertakan objek data produk yang sedang dilihat untuk diedit.
    * **Tombol Delete:** Memicu `AlertDialog` konfirmasi. Jika pengguna memilih "Ya", fungsi `deleteProduk` akan dipanggil untuk menghapus data di server, kemudian pengguna dikembalikan ke halaman list produk.

### 5. `produk_form.dart`
Halaman form yang bersifat dinamis (Reusable Widget) untuk menangani dua operasi sekaligus: **Input Data Baru** dan **Update Data Lama**.
* **Logika Deteksi Mode:** Sistem mengecek apakah halaman ini menerima parameter `produk` dari halaman sebelumnya.
    * **Mode Tambah:** Jika parameter kosong (null), form judul menjadi "Tambah Produk" dan tombol aksi akan memanggil API *Create*.
    * **Mode Edit:** Jika parameter ada, form akan terisi otomatis (*pre-filled*) dengan data produk tersebut, judul menjadi "Ubah Produk", dan tombol aksi akan memanggil API *Update*.
* **Validasi:** Memastikan seluruh field (Kode, Nama, Harga) terisi sebelum data dikirim ke server.

---

## Screenshot Aplikasi

| Registrasi | Login | Daftar Produk |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/ae858498-007c-4ff1-a25a-bea604d3895d" width="250" alt="Registrasi"> | <img src="https://github.com/user-attachments/assets/0264cba8-1447-437b-b9e7-b023e1b65fe7" width="250" alt="Login"> | <img src="https://github.com/user-attachments/assets/125b68c7-fbfb-40bc-bbf6-821bfb400b55" width="250" alt="Daftar Produk"> |

| Detail Produk | Form Produk | |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/d5480473-b43f-47fd-a75a-22acb682637f" width="250" alt="Detail Produk"> | <img src="https://github.com/user-attachments/assets/465bdd02-9e1d-4a9d-9fec-ca8c6ff91e72" width="250" alt="Form Produk"> | |
