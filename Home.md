1. Memulai Angular
Untuk pembuatan aplikasi Peserta UAS ini di perlukan framework Angular. Angular tersedia dalam berbagai macam Sistem Operasi (SO) diantaranya Linux, Windows, dan Mac. Untuk instalasi Angular Tulislah perintah berikut:

npm install -g @angular/cli

Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs jika menggunakan Windows atau aplikasi Terminal jika menggunakan Linux. Tulislah perintah berikut:
![tekweb 1](https://user-images.githubusercontent.com/62334243/88697351-a67afc00-d12e-11ea-821f-39e84ccf6de8.png)

ng new peserta-UAS

Perintah tersebut akan menghasilkan output Would you like to add Angular routing? (y/N). Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman. Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.

Tampilan proses pembuatan proyek baru adalah seperti gambar berikut ini:
![tekweb 2](https://user-images.githubusercontent.com/62334243/88697418-bbf02600-d12e-11ea-8c8d-86591c8c677c.png)

Gambar diatas adalah aplikasi Angular yang berhasil Anda buat. Sekarang kita akan mulai membangun aplikasi Buku Alamat.

Struktur File Angular Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita pahami struktur file pada Angular. Struktur file pada Angular adalah sebagai berikut:

Perintah ng new peserta-UAS akan menghasilkan folder baru bernama peserta-UAS. Arahkan terminal kedalam folder yang baru saja dibuat. Jika Anda menggunakan linux cukup dengan membuka file explorer kemudian klik kanan dan pilih Terminal. Jika menggunakan Windows dapat dilakukan dengan cara menuliskan perintah cd /path/to/folder.

Setelah terminal masuk kedalam folder aplikasi Angular tulislah perintah ng serve seperti pada gambar berikut:

Tanda proses ini berhasil adalah munculnya informasi Compiled successfully. Buka browser Anda dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.
![tekweb 3](https://user-images.githubusercontent.com/62334243/88697530-e80ba700-d12e-11ea-9292-5057412df38e.png)

Struktur File Angular
Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita pahami struktur file pada Angular. Struktur file pada Angular adalah sebagai berikut:
![tekweb 4](https://user-images.githubusercontent.com/62334243/88697562-f6f25980-d12e-11ea-96ae-26a4329d7b25.png)

File utama pengembangan ada pada folder app. Folder tersebut berisi beberapa file diantaranya:

* app-routing-module.ts untuk mengatur navigasi.
* app.component.css untuk membuat style desain user interface
* app.component.html untuk membuat desain user interface.
* app.component.spec.ts
* app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
* app.module.ts file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.

Memasang Template
Pada poject kali ini kita akan menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan framework UI yang dibangun oleh Google untuk memudahkan pengembang membuat desain UI. Pengembang tidak perlu lagi membuat CSS untuk membuat aspek-aspek dasar UI seperti Button, Card, Navbar, Dialog, dll. Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:

ng add @angular/material

Pastikan terminal Anda sudah mengarah pada folder project Angular yang sebelumnya sudah dibuat. Jika server sebelumnya masih berjalan, tekan Ctrl+C untuk menghentikan server Angular yang berjalan.
![tekweb 5](https://user-images.githubusercontent.com/62334243/88697933-91529d00-d12f-11ea-9d85-aaf09a326dc9.png)

MD memberikan pilihan untuk tema yang akan digunakan. MD memberikan 4 pilihan tema yang dapat kita pilih. Selain pilihan tema, MD juga menyediakan pilihan untuk memasukkan library untuk animasi.

Menerapkan Template dalam Aplikasi, Membuat Toolbar, dan Membuat Card Daftar Peserta
Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:

Memasukkan modul komponen Material Desain kedalam modul app.module.ts, Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:
![tekweb 6](https://user-images.githubusercontent.com/62334243/88697936-931c6080-d12f-11ea-9499-7983d081fe0b.png)

Memasukkan komponen desain pada app.component.html, Modul Toolbar sudah dimasukkan pada tahap pertama. Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:
![tekweb 7](https://user-images.githubusercontent.com/62334243/88699435-88fb6180-d131-11ea-8eb9-4612dca6209c.png)

Modul komponen toolbar sudah dimasukkan pada tahap sebelum ini. Sekarang kita akan tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut:

Tambahkan CSS pada file app.component.css dengan kode berikut ini:
![tekweb 8](https://user-images.githubusercontent.com/62334243/88699439-8ac52500-d131-11ea-9bc1-5e626bfc370e.png)

Setelah selesai mengedit beberapa file tadi,tulislah perintah ng serve maka tanda proses ini berhasil adalah munculnya informasi Compiled successfully. Buka browser Anda dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200. Hasilnya akan seperti ini:
![tekweb 9](https://user-images.githubusercontent.com/62334243/88699443-8b5dbb80-d131-11ea-802a-833e70d52c0c.png)

Dialog Penambahan Peserta
Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.

ng generate component tambah-peserta

Pastikan terminal sudah mengarah pada project Angular. Perintah diatas akan membuat beberapa file secara otomatis seperti tampak pada gambar berikut:
![tekweb 10](https://user-images.githubusercontent.com/62334243/88699887-176fe300-d132-11ea-8721-85c5666bfabd.png)

Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.
![tekweb 11](https://user-images.githubusercontent.com/62334243/88699865-13dc5c00-d132-11ea-8971-8052e2acc5ef.png)

Membuat desain HTML untuk menambahkan Peserta baru. Pada file tambah-peserta/tambah-peserta.component.html buatlah kode HTML berikut:
![tekweb 12](https://user-images.githubusercontent.com/62334243/88699874-150d8900-d132-11ea-84ce-d96af0400c1e.png)

Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts
![tekweb 13](https://user-images.githubusercontent.com/62334243/88699877-15a61f80-d132-11ea-93d3-52ece36e8572.png)

Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.

Menambahkan trigger pada tombol TAMBAH PESERTA yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi tambahPeserta() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahPeserta()" pada file app.component.html
![tekweb 14](https://user-images.githubusercontent.com/62334243/88699880-163eb600-d132-11ea-8eeb-f1f79db519ab.png)

Pada browser yang telah menjalankan Angular dengan alamat domain localhost dengan port 4200. Hasilnya akan seperti ini:
![tekweb 15](https://user-images.githubusercontent.com/62334243/88699884-16d74c80-d132-11ea-9db7-f5cfa6203a51.png)




