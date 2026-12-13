# Momen Kita — Website Kenangan Berdua

Website kenangan personal bernuansa **Elegant Black & Maroon** dengan tipografi sastra modern dan gaya bahasa puitis kekinian khas Gen Z (tanpa bahasa sastra kuno). Seluruh fitur sudah digabungkan dalam satu file `index.html` yang siap dijalankan maupun di-*deploy* ke **GitHub Pages**.

## Fitur Utama

1. **Kustomisasi Panggilan & Tanggal Jadian (`localStorage`)**
   - Klik tombol **Atur Panggilan** untuk mengatur panggilan kalian berdua serta tanggal mulai jadian/bareng.
   - Seluruh teks pada halaman (judul, *timeline*, surat cinta, dan kapsul waktu) akan otomatis menyesuaikan dan tersimpan di *browser*.
2. **Penghitung Waktu *Real-Time***
   - Menampilkan durasi kebersamaan dalam hari, jam, menit, dan detik yang diperbarui setiap detik.
3. **Animasi Hati Melayang**
   - Animasi hati bernuansa *maroon* dan *blush* yang melayang lembut di latar belakang, lengkap dengan tombol *toggle* aktif/nonaktif.
4. **Album Foto Interaktif + Upload Lokal**
   - Galeri kenangan dengan *lightbox* untuk melihat foto lebih besar serta tombol **＋ Tambah Foto Baru** langsung dari perangkat.
5. **Album Musik & Pemutar Audio**
   - Daftar lagu dengan animasi piringan hitam (*vinyl*) berputar dan *synthesizer* Web Audio bawaan sehingga tetap bisa mengeluarkan nada lembut tanpa perlu menyiapkan file MP3 eksternal terlebih dahulu.
6. **Surat Cinta Bersegel Lilin**
   - Surat cinta dengan segel lilin *maroon* yang bisa dibuka dan ditutup kembali.
7. **Kapsul Waktu *"Buka Pas Lagi..."***
   - Pesan khusus untuk berbagai kondisi *mood* (seperti saat kangen berat, *overthinking*, atau *bad mood*).
8. **Bucket List Berdua**
   - Daftar rencana masa depan yang bisa ditambah, dicentang selesai, atau dihapus langsung.

## Cara Ekstrak & Upload ke GitHub

1. Ekstrak file ZIP ke sebuah folder (misalnya `momen-kita`).
2. Pastikan di dalam folder tersebut terdapat `index.html` dan `README.md`.
3. Buat *repository* baru di GitHub, lalu *upload* isi folder tersebut melalui antarmuka web GitHub atau lewat Git CLI:

```bash
git init
git add index.html README.md
git commit -m "Initial commit: Momen Kita website"
git branch -M main
git remote add origin https://github.com/USERNAME_KAMU/NAMA_REPO.git
git push -u origin main
```

4. Untuk menayangkannya secara *online*, buka **Settings > Pages** pada *repository* GitHub, pilih *branch* `main` dan folder `/(root)`, lalu simpan.
