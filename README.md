# Website Bawang Goreng Mas Romo

Website toko online statis untuk GitHub Pages. Dibuat dengan HTML, CSS, dan JavaScript tanpa framework atau proses instalasi.

## Isi folder

- `index.html` — seluruh struktur, desain, dan fungsi keranjang website.
- `assets/mas-romo-bawang.svg` — ilustrasi sementara produk.
- `assets/mas-romo-logo.png` — logo resmi Mas Romo yang digunakan pada header, footer, dan ikon tab browser.
- `assets/mas-romo-produk.jpg` — foto kemasan asli Bawang Goreng Mas Romo 350 gram untuk katalog dan keranjang.

## Coba di komputer

1. Ekstrak ZIP.
2. Buka folder `mas-romo-online`.
3. Klik dua kali `index.html` untuk membukanya di browser.

Untuk checkout WhatsApp agar aktif, ubah nilai `WHATSAPP_NUMBER` di bagian JavaScript pada `index.html` menjadi nomor WhatsApp bisnis dalam format internasional tanpa tanda `+` (contoh format: `6281234567890`). Jangan memakai nomor contoh tersebut; masukkan nomor bisnis yang benar.

## Ganti informasi toko

Di bagian JavaScript pada `index.html`, data produk berada pada objek `PRODUCT`:

- `name` — nama produk.
- `price` — harga dalam angka (contoh `35000`).
- `weight` — berat per kemasan.
- `image` — lokasi foto produk.

Warna utama dapat diubah pada bagian `:root` di awal CSS. Foto produk dapat diganti dengan foto asli milik Mas Romo, kemudian perbarui nilai `image` di objek `PRODUCT` dan atribut `src` pada bagian produk.

## Publikasikan dengan GitHub Pages

1. Buat repository baru di GitHub. Jika ingin alamat `https://USERNAME.github.io`, nama repository harus `USERNAME.github.io`.
2. Pilih repository **Public** jika menggunakan GitHub Free.
3. Upload `index.html` dan seluruh folder `assets` (termasuk `mas-romo-logo.png`) ke direktori utama repository (root). Jangan upload hanya file HTML, karena ilustrasi berada di folder `assets`.
4. Buka **Settings → Pages**.
5. Pada **Build and deployment**, pilih **Deploy from a branch**.
6. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
7. Tunggu proses deployment, lalu buka alamat Pages yang ditampilkan GitHub.

## Catatan sebelum dipakai menerima pesanan

- Harga Rp35.000 dan berat 350 gram memakai informasi yang pernah diberikan pemilik usaha sebelumnya. Pastikan kembali keduanya sebelum dipublikasikan.
- Tugas 1 Lab Pemasaran menulis Rp85.000/150 gram sebagai contoh asumsi tugas, dan secara eksplisit menyebutnya bukan harga jual terverifikasi. Angka itu tidak dipakai dalam template ini.
- Foto produk pada bagian katalog dan keranjang menggunakan foto kemasan asli yang diberikan pemilik. Ilustrasi bawang goreng tetap digunakan sebagai elemen dekoratif pada bagian lain website.
- Lengkapi komposisi, tanggal kedaluwarsa, identitas produsen, informasi perizinan/kehalalan, serta petunjuk penyimpanan dari informasi resmi produsen sebelum menampilkannya sebagai informasi produk.
- Website ini merupakan katalog dan keranjang sederhana. Keranjang disimpan di browser pengunjung dan checkout membuat pesan WhatsApp. Website ini belum memiliki database pesanan, stok otomatis, akun pelanggan, atau pembayaran otomatis.

## Efek tampilan 3D

Tampilan 3D memakai CSS 3D transform dan sedikit JavaScript murni di `index.html`, tanpa library tambahan. Efeknya: hero berlapis yang miring mengikuti kursor atau sentuhan, bola emas melayang, kartu yang miring dengan kilau, tombol timbul yang bisa ditekan, ikon koin berputar, cincin mengorbit pada bagian Tentang, dan bagian yang muncul dengan putaran 3D saat digulir. Efek bergerak otomatis nonaktif jika pengunjung memilih "kurangi gerakan" di perangkatnya.
