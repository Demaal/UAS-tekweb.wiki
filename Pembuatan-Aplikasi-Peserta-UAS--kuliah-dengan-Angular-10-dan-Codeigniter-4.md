## Memulai Angular
Untuk pembuatan aplikasi Peserta UAS ini di perlukan framework Angular. Angular tersedia dalam berbagai macam Sistem Operasi (SO) diantaranya Linux, Windows, dan Mac. Untuk instalasi Angular Tulislah perintah berikut:

### npm install -g @angular/cli

Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs jika menggunakan Windows atau aplikasi Terminal jika menggunakan Linux. Tulislah perintah berikut:
![tekweb 1](https://user-images.githubusercontent.com/62334243/88697351-a67afc00-d12e-11ea-821f-39e84ccf6de8.png)

### ng new peserta-UAS

Perintah tersebut akan menghasilkan output Would you like to add Angular routing? (y/N). Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman. Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.

Tampilan proses pembuatan proyek baru adalah seperti gambar berikut ini:
![tekweb 2](https://user-images.githubusercontent.com/62334243/88697418-bbf02600-d12e-11ea-8c8d-86591c8c677c.png)

Gambar diatas adalah aplikasi Angular yang berhasil Anda buat. Sekarang kita akan mulai membangun aplikasi Buku Alamat.

Struktur File Angular Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita pahami struktur file pada Angular. Struktur file pada Angular adalah sebagai berikut:

Perintah ng new peserta-UAS akan menghasilkan folder baru bernama peserta-UAS. Arahkan terminal kedalam folder yang baru saja dibuat. Jika Anda menggunakan linux cukup dengan membuka file explorer kemudian klik kanan dan pilih Terminal. Jika menggunakan Windows dapat dilakukan dengan cara menuliskan perintah cd /path/to/folder.

Setelah terminal masuk kedalam folder aplikasi Angular tulislah perintah ng serve seperti pada gambar berikut:

Tanda proses ini berhasil adalah munculnya informasi Compiled successfully. Buka browser Anda dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.
![tekweb 3](https://user-images.githubusercontent.com/62334243/88697530-e80ba700-d12e-11ea-9292-5057412df38e.png)

## Struktur File Angular
Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita pahami struktur file pada Angular. Struktur file pada Angular adalah sebagai berikut:
![tekweb 4](https://user-images.githubusercontent.com/62334243/88697562-f6f25980-d12e-11ea-96ae-26a4329d7b25.png)

File utama pengembangan ada pada folder app. Folder tersebut berisi beberapa file diantaranya:

* app-routing-module.ts untuk mengatur navigasi.
* app.component.css untuk membuat style desain user interface
* app.component.html untuk membuat desain user interface.
* app.component.spec.ts
* app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
* app.module.ts file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.

## Memasang Template
Pada poject kali ini kita akan menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan framework UI yang dibangun oleh Google untuk memudahkan pengembang membuat desain UI. Pengembang tidak perlu lagi membuat CSS untuk membuat aspek-aspek dasar UI seperti Button, Card, Navbar, Dialog, dll. Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:

### ng add @angular/material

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

## Dialog Penambahan Peserta
Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.

### ng generate component tambah-peserta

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

## Dialog Detail Peserta
Dialog detail peserta digunakan untuk menampilkan data peserta secara detail. Proses untuk membuat dialog detail peserta ini sama seperti saat membuat dialog tambah peserta. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut:

Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.

### ng generate component detail-peserta
![16](https://user-images.githubusercontent.com/62334243/88701448-3a02fb80-d134-11ea-9393-c367444f2b69.png)

ambahkan kode HTML berikut ini pada detail-peserta.component.html:
![17](https://user-images.githubusercontent.com/62334243/88701450-3a02fb80-d134-11ea-987e-52eb0e525d5c.png)

Tambahkan komponen DetailPesertaComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailPesertaComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
![18](https://user-images.githubusercontent.com/62334243/88701453-3a9b9200-d134-11ea-917b-fed4a2a3766e.png)

Kemudian panggil fungsi detailPeserta() melalui tombol DETAIL pada list menu.
![19](https://user-images.githubusercontent.com/62334243/88701457-3b342880-d134-11ea-977e-fec69525b08b.png)

## Membuat Dialog Konfirmasi Hapus Data
Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. Ikuti langkah berikut ini.

Pertama, membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.

### ng g c dialog-konfirmasi
![20](https://user-images.githubusercontent.com/62334243/88701460-3bccbf00-d134-11ea-8f67-6117eff01089.png)

Kedua, Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
![21](https://user-images.githubusercontent.com/62334243/88701461-3c655580-d134-11ea-8a01-a1f627774591.png)

Ketiga, tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
![22](https://user-images.githubusercontent.com/62334243/88701465-3cfdec00-d134-11ea-9155-3ad2a36b88d8.png)

Keempat, menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
![23](https://user-images.githubusercontent.com/62334243/88701468-3d968280-d134-11ea-8174-9e87726677ea.png)

## Mengubah Warna Background (Dark Mode)
dengan menambahkan code pada css, code yang di tambahkan pada file app.component.css adalah sebagai berikut :
![24](https://user-images.githubusercontent.com/62334243/88701472-3e2f1900-d134-11ea-8f63-32ae214f0b5a.png)

Maka Tampilan pada website local 4200 akan seperti di bawah ini :
![25](https://user-images.githubusercontent.com/62334243/88701478-3ec7af80-d134-11ea-8286-c5922fe38284.png)

## Membuat Dialog Edit Data dengan rest API dari Codeigniter
Pada tahap ini saya asumsikan Anda sudah memiliki Apache web service. Jika aplikasi tersebut belum terpasang pada perangkat Anda maka Anda dapat menggunakan aplikasi XAMPP yang dapat membantu Anda membuat web service dengan mudah. Bacalah panduan https://www.niagahoster.co.id/blog/cara-instal-xampp/ jika membutuhkan.

API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim. (Lihat skema aplikasi pada bagian awal)

Instalasi Codeigniter Framework PHP yang akan kita gunakan untuk membuat API adalah Codeigniter. Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Ikuti langkah berikut untuk membuat API menggunakan Codeigniter.

Saya sarankan Anda menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.

## Mengatur Koneksi HTTP Angular
Menambahkan Data Baru, Menampilkan Data, Memperbarui Data, & Menghapus Data
Sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.

Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts untuk kondisi saya sudah terpasang sebelum koneksian CI ini, yaitu seperti berikut:
![26](https://user-images.githubusercontent.com/62334243/88701479-3f604600-d134-11ea-8b98-636d0ba419f5.png)

Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
![27](https://user-images.githubusercontent.com/62334243/88701481-3ff8dc80-d134-11ea-9b82-e34c24c1df7a.png)

Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.
![28](https://user-images.githubusercontent.com/62334243/88701484-40917300-d134-11ea-8030-a45db4aa120f.png)

Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts
![29](https://user-images.githubusercontent.com/62334243/88701487-412a0980-d134-11ea-927c-60f8134a67d4.png)

Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.

## Menyediakan Data pada API
Kita kembali pada aplikasi API Codeigniter. Skenario pada penyediaan data ini adalah sebagai berikut:

Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.

Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
![30](https://user-images.githubusercontent.com/62334243/88701488-41c2a000-d134-11ea-8947-7f1c3a6488fa.png)

erikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
![31](https://user-images.githubusercontent.com/62334243/88701436-37a0a180-d134-11ea-9217-b0be57d02f10.png)

Gambar di atas adalah respon data yang dihasilkan oleh fungsi getData(). Selanjutnya, kita akan tampilkan hasil tersebut pada User Interface daftar alamat yang sudah dibuat sebelumnya.

Update file app.component.html sehingga seperti pada kode berikut:
![32](https://user-images.githubusercontent.com/62334243/88701441-38d1ce80-d134-11ea-8ab7-b0171ea346fe.png)

## Mendistribusikan Aplikasi ke Website
Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:
![33](https://user-images.githubusercontent.com/62334243/88701443-396a6500-d134-11ea-8634-3eb11e37480f.png)

File hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.




