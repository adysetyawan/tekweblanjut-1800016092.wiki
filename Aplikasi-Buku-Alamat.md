1.Pertama install NodeJS dan Angular terlebih dahulu.

2.Membuat project baru Angular dilakukan menggunakan command line (cmd).ng new 
  buku-alamat Perintah tersebut akan menghasilkan output Would you like to add 
  Angular routing? (y/N). Ketik y untuk membuat 
  Angular Routing yang berfungsi untuk mengatur navigasi halaman.

3.Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. 
  Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.
Tampilan proses pembuatanya sebagai berikut:

![3](https://user-images.githubusercontent.com/62324153/79063711-73bb0e00-7ccd-11ea-9a61-cb8768f463ad.png)


4.Setelah terminal masuk kedalam folder aplikasi Angular tulislah perintah ng serve 
  seperti pada gambar   berikut:

![4](https://user-images.githubusercontent.com/62324153/79063752-baa90380-7ccd-11ea-8272-e3dce522e119.png)


5.Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita pahami 
  Struktur file pada   Angular adalah sebagai berikut:

<img width="196" alt="78863751-87177080-7a64-11ea-9373-abc8919c5484" src="https://user-images.githubusercontent.com/62324153/79063782-f348dd00-7ccd-11ea-8646-0c3138b59470.PNG">

6.Material desain dapat diakses melalui http://material.angular.io. 
  Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:

![5](https://user-images.githubusercontent.com/62324153/79063820-402cb380-7cce-11ea-86df-e92bd520e12d.png)


7.Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:
* Memasukkan modul komponen Material Desain kedalam modul app.module.ts 

![image](https://user-images.githubusercontent.com/62324153/79063860-a6193b00-7cce-11ea-8f43-553f52f7602f.png)

* Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. 
  Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:

![image](https://user-images.githubusercontent.com/62324153/79063899-dbbe2400-7cce-11ea-8e80-5c7c82da43c6.png)

* Tambahkan CSS pada file app.component.css dengan kode berikut ini:

![image](https://user-images.githubusercontent.com/62324153/79063914-fb554c80-7cce-11ea-8f6b-4fb4c95f86f2.png)
* Tambahkan modul komponen Button pada app.module.ts :

![image](https://user-images.githubusercontent.com/62324153/79063937-2e97db80-7ccf-11ea-8a96-ffdb688bd340.png)
* Memasukkan komponen Card, List, dan Icon kedalam app.module.ts

![image](https://user-images.githubusercontent.com/62324153/79063988-5ab35c80-7ccf-11ea-82bf-2df2bab27533.png)

* Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah 
  pada folder   src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png 
  agar gambar tersebut muncul sebagai avatar pada list yang dibuat.

![image](https://user-images.githubusercontent.com/62324153/79064032-9e0dcb00-7ccf-11ea-9740-613ffcd4ebc3.png)
* Menambahkan CSS pada app.component.css.
 
![image](https://user-images.githubusercontent.com/62324153/79064056-c4cc0180-7ccf-11ea-80fd-82e1f0f98012.png)

* Dialog Penambahan Alamat Untuk menambahkan dialog ikuti langkah berikut:

  Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts 

![image](https://user-images.githubusercontent.com/62324153/79064082-065cac80-7cd0-11ea-86ee-1b8c34f4984e.png)

* Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.
 ** ng generate component tambah-alamat**

![IMG_20200411_122636](https://user-images.githubusercontent.com/62324153/79064636-c2b87180-7cd4-11ea-88b8-21dab24589a5.jpg)

* Pada saat komponen baru dibuat, secara otomatis sistem Angular juga 
  menambahkan kode baru pada app.module.ts.

 import { TambahAlamatComponent } from './tambah-alamat/tambah-alamat.component';

  Kode baru tersebut adalah:

![image](https://user-images.githubusercontent.com/62324153/79064667-fe533b80-7cd4-11ea-85d4-b34d1cace68a.png)


* Karena komponen baru tersebut akan ditampilkan sebagai Dialog  
  maka kita perlu menambahkan komponen tersebut pada atribut
  EntryComponents yang ada pada app.module.ts.


![image](https://user-images.githubusercontent.com/62324153/79064690-3b1f3280-7cd5-11ea-81f5-276933f4f227.png)

* Membuat desain HTML untuk menambahkan alamat baru. 
  Pada file tambah-alamat/tambah- alamat.component.html buatlah kode HTML berikut:

![image](https://user-images.githubusercontent.com/62324153/79064707-6bff6780-7cd5-11ea-9f2c-efa2ef19297b.png)

* Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan 
  kode pada file   app.component.ts.

![image](https://user-images.githubusercontent.com/62324153/79064717-8f2a1700-7cd5-11ea-90a1-621968591e45.png)

* Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. 
  Tombol tersebut digunakan untuk  memanggil fungsi buatAlamat() yang sudah dibuat
  pada proses sebelum   ini. 
  Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.

![image](https://user-images.githubusercontent.com/62324153/79064738-bda7f200-7cd5-11ea-9bdc-bb027f28d84f.png)

* Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.

  ng generate component detail-alamat

![IMG_20200411_122636](https://user-images.githubusercontent.com/62324153/79064779-0495e780-7cd6-11ea-8371-add12428c03d.jpg)

* Tambahkan kode HTML berikut ini pada detail-alamat.component.html:

![image](https://user-images.githubusercontent.com/62324153/79064816-3b6bfd80-7cd6-11ea-9c75-88ed671994d2.png)

* Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts
  Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi 
  untuk  membuka dialog.

![image](https://user-images.githubusercontent.com/62324153/79064863-8ab22e00-7cd6-11ea-95f5-62909055c638.png)

*  panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

![image](https://user-images.githubusercontent.com/62324153/79064873-9e5d9480-7cd6-11ea-87e1-d9cd62b27df0.png)


* membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut  untuk membuat komponen baru pada Angular.
 ng g c dialog-konfirmasi


![78865070-250c3a80-7a67-11ea-9e63-8c9b403c99d7](https://user-images.githubusercontent.com/62324153/79064926-01e7c200-7cd7-11ea-9dde-7e65dc1e6d47.PNG)

* Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.
  Import komponen DialogKonfirmasiComponent pada app.component.ts 
  dan tambahkan fungsi untuk menampilkan dialog.

![image](https://user-images.githubusercontent.com/62324153/79064952-33608d80-7cd7-11ea-8ae7-64a234f7e89a.png)

* tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html

![image](https://user-images.githubusercontent.com/62324153/79064968-54c17980-7cd7-11ea-89bc-2018133f8feb.png)

* menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts 
  untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

![image](https://user-images.githubusercontent.com/62324153/79064985-79b5ec80-7cd7-11ea-8405-744779724254.png)

* Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. 
  Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. 
  Ubah nama folder menjadi rest-api.

![image](https://user-images.githubusercontent.com/62324153/79065053-c4376900-7cd7-11ea-84a0-1649b474c325.png)

* Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:


![image](https://user-images.githubusercontent.com/62324153/79065082-e4ffbe80-7cd7-11ea-945c-d75ff7f3659f.png)

* Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal

![IMG_20200411_145102api](https://user-images.githubusercontent.com/62324153/79065113-0791d780-7cd8-11ea-82c8-f288d764bbab.jpg)

* Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts

![image](https://user-images.githubusercontent.com/62324153/79065146-314afe80-7cd8-11ea-98b5-1d520d87248e.png)

* Selanjutnya adalah membuat fungsi pada api.service.ts

![image](https://user-images.githubusercontent.com/62324153/79065159-53dd1780-7cd8-11ea-8a41-77ff750f7cdc.png)


* Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts.
  Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. 
  Kode this.getData() akan mengeksekusi fungsi getData(). 
  Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. 
  fungsi tersebut adalah fungsi status() yang memanggil data dari server 
 ** http://localhost/rest-api/index.php/api/status.**

  Jalankan aplikasi Angular dan periksa halaman console pada browser. 
  Fokus pada bagian Network dan perhatikan gambar berikut:

![image](https://user-images.githubusercontent.com/62324153/79065490-cb13ab00-7cda-11ea-8d8e-bb90ff302bae.png)



* Pertama, Membuat Mysql database.dengan alamat localhost/phpmyadmin. 
  Buatlah database baru dengan nama buku_alamat

![image](https://user-images.githubusercontent.com/62324153/79065520-175eeb00-7cdb-11ea-9bfb-a62d208ba83f.png)

* Buatlah data sample dengan mengeksekusi kode sql berikut ini:
INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');
dalam gambar menyeseuaikan perintah di atas.

![image](https://user-images.githubusercontent.com/62324153/79065557-74f33780-7cdb-11ea-818e-dfc95e1aad46.png)

* Buka file pada application/config/database.php dan isikan buku_alamat 
  pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.

![image](https://user-images.githubusercontent.com/62324153/79065584-b552b580-7cdb-11ea-9238-fc7aff44de54.png)

* Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

![image](https://user-images.githubusercontent.com/62324153/79065596-d7e4ce80-7cdb-11ea-975b-e715b38054ac.png)


* Menampilkan Data pada Aplikasi Angular
  Pertama, update file api.service.ts sehingga menjadi seperti kode berikut:


![image](https://user-images.githubusercontent.com/62324153/79065616-fc40ab00-7cdb-11ea-8fa8-3659c58da88a.png)


* kedua, Update file app.component.ts.

![image](https://user-images.githubusercontent.com/62324153/79065645-37db7500-7cdc-11ea-915c-e09f5fa29bb5.png)

* Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.

![image](https://user-images.githubusercontent.com/62324153/79065687-7709c600-7cdc-11ea-8150-2e9893ffd45e.png)

*  update file app.component.html sehingga seperti pada kode berikut:

![image](https://user-images.githubusercontent.com/62324153/79065707-97398500-7cdc-11ea-8119-8a3270940c99.png)




* Menambahkan Data Baru
  Pertama, buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:

![image](https://user-images.githubusercontent.com/62324153/79065735-c3550600-7cdc-11ea-8229-f457a5223d92.png)

* buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:

![image](https://user-images.githubusercontent.com/62324153/79065763-f0091d80-7cdc-11ea-97ef-1e72eebefcc3.png)

* Ketiga, buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:

![image](https://user-images.githubusercontent.com/62324153/79065774-0c0cbf00-7cdd-11ea-89ae-de3748a00875.png)

* Keempat, tambahkan modul Form pada app.module.ts

![image](https://user-images.githubusercontent.com/62324153/79065787-31013200-7cdd-11ea-9747-e616fe13f799.png)

* Membuat List Daftar Alamat Otomatis Diperbarui

![image](https://user-images.githubusercontent.com/62324153/79065808-4c6c3d00-7cdd-11ea-8add-6778c938c042.png)


* Menampilkan Data
  > `Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data 
     pada file   app.component.html.
  > Kedua, buka file app.component.ts dan sesuaikan kode dengan kode berikut:
  > Ketiga, buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:
  > Keempat, buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:

![image](https://user-images.githubusercontent.com/62324153/79065839-9bb26d80-7cdd-11ea-8806-2dd79f0e9950.png)

![image](https://user-images.githubusercontent.com/62324153/79065845-aa008980-7cdd-11ea-802e-9470f30ab279.png)

![image](https://user-images.githubusercontent.com/62324153/79065859-b7b60f00-7cdd-11ea-96ef-f074383167b5.png)

![image](https://user-images.githubusercontent.com/62324153/79065865-c3a1d100-7cdd-11ea-9a42-f68611f48671.png)

*  Memperbarui Data


> Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)
> Kedua, sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:
> Ketiga, sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:

![image](https://user-images.githubusercontent.com/62324153/79065839-9bb26d80-7cdd-11ea-8806-2dd79f0e9950.png)

![image](https://user-images.githubusercontent.com/62324153/79065923-22674a80-7cde-11ea-8d56-f61576e822e0.png)

![image](https://user-images.githubusercontent.com/62324153/79065928-2f843980-7cde-11ea-976f-32334bfa9c25.png)

![image](https://user-images.githubusercontent.com/62324153/79065952-4dea3500-7cde-11ea-9169-f3804dd482fd.png)


* Menghapus Data
``menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts
``Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.

![image](https://user-images.githubusercontent.com/62324153/79065976-7b36e300-7cde-11ea-9e12-acab037e1a8c.png)

![image](https://user-images.githubusercontent.com/62324153/79065984-8984ff00-7cde-11ea-8988-0827117d8769.png)

* Mendistribusikan Aplikasi ke Website
Jalankan perintah berikut ini:

ng build --base-href ./

Perintah tersebut akan menciptakan folder dist pada proyek Angular.


![image](https://user-images.githubusercontent.com/62324153/79066016-b89b7080-7cde-11ea-86b7-84fa709c693f.png)

* Tambahan



![image](https://user-images.githubusercontent.com/62324153/79066030-d963c600-7cde-11ea-9adf-634ea69d20ed.png)

![image](https://user-images.githubusercontent.com/62324153/79066037-e7b1e200-7cde-11ea-9db2-21764c29c51b.png)

![image](https://user-images.githubusercontent.com/62324153/79066042-f5fffe00-7cde-11ea-9311-29a097c72126.png)

![image](https://user-images.githubusercontent.com/62324153/79066048-031ced00-7cdf-11ea-8aab-daa6a5a090c2.png)

![image](https://user-images.githubusercontent.com/62324153/79066054-0d3eeb80-7cdf-11ea-9060-1b4423a29781.png)



TERIMAKASIH :)






