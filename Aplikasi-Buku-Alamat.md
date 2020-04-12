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



