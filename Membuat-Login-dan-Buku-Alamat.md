# UJIAN AKHIR SEMESTER #
# TEKWEB LANJUT #

***

## Nama : Anjen Tyas Kumala Dewi ## 
## NIM : 1800016010 ##
## Prodi : Sistem Informasi ## 

***

## Membuat Login Form dan buku alamat ## 

### A. Membuat buku alamat ### 
Langkah-langkah untuk membuat buku alamat adalah :
1. Membuat project baru dengan menggunakan perintah "ng new uas"
2. Setelah itu memasang template dengan perintah "ng add @angular/material"
3. Memasukan modul komponen material kedalam app.module.ts

![1](https://user-images.githubusercontent.com/62319995/88672876-2b0b5180-d112-11ea-929f-5029644628ec.JPG)
![1a](https://user-images.githubusercontent.com/62319995/88672883-2d6dab80-d112-11ea-9a54-783493b1e143.JPG)

4. Memasukan komponan desain pada app.component.html

![2](https://user-images.githubusercontent.com/62319995/88672890-2e9ed880-d112-11ea-9f35-fac600c79978.JPG)
![2a](https://user-images.githubusercontent.com/62319995/88672892-2fd00580-d112-11ea-8b7d-a434db9fd6d9.JPG)

5. Menambahkan css pada file app.component.css

![3](https://user-images.githubusercontent.com/62319995/88672896-31013280-d112-11ea-871a-47dbb0f5e5aa.JPG)

6. Membuat component "Tambah-Alamat" dengan perintah "ng g c alamat"
7. Kemudian menambahkan kodingan pada tambah-alamat.component.html seperti dibawah ini : 

![4](https://user-images.githubusercontent.com/62319995/88672900-32325f80-d112-11ea-91ab-ec00789f673e.JPG)
![4a](https://user-images.githubusercontent.com/62319995/88672906-33638c80-d112-11ea-9ddd-9c3285d74aaa.JPG)

8. Mengimport MatDialog dan kode buatAlamat() pada app.component.ts

![5](https://user-images.githubusercontent.com/62319995/88672911-33fc2300-d112-11ea-8c63-59bfb7b487e4.JPG)

9. Memanggil fungsi tambahAlamat() pada file app.component.html menggunakan perintah : 

![6](https://user-images.githubusercontent.com/62319995/88672917-352d5000-d112-11ea-92e3-bc05934fd8db.JPG)

10. Selanjutnya membuat component "detail alamat" dengan perintah "ng g c detail-alamat"
11. Lalu menambahkan codingan pada detail-alamat.component.html dengan kode sebagai berikut : 

![7](https://user-images.githubusercontent.com/62319995/88672921-365e7d00-d112-11ea-912b-f593e8dd7a48.JPG)
![7a](https://user-images.githubusercontent.com/62319995/88672927-378faa00-d112-11ea-84b6-8f8894ac38a7.JPG)

12. Membuat kode detailAlamat() pada app.component.ts

![7b](https://user-images.githubusercontent.com/62319995/88672929-38c0d700-d112-11ea-867f-1e560fa544d2.JPG)

13. Memanggil fungsi detailAlamat() pada file app.component.html menggunakan perintah : 

![8](https://user-images.githubusercontent.com/62319995/88672934-39f20400-d112-11ea-8830-4d035f94c050.JPG)

14. Selanjutnya membuat component "dialog-konfirmasi" dengan perintah " ng g c dialog-konfirmasi"
15. Membuat kode konfirmasiHapus() pada app.component.ts

![9](https://user-images.githubusercontent.com/62319995/88672831-1f1f8f80-d112-11ea-8d47-1260bdfeec6b.JPG)

16. Memanggil fungsi konfirmasiHapus() pada file app.component.html menggunakan perintah : 

![10](https://user-images.githubusercontent.com/62319995/88672837-221a8000-d112-11ea-8fb0-1ae9897bea13.JPG)

17. Selanjutnya membuat component "edit-alamat" dengan perintah " ng g c edit-alamat"
18. Membuat kode editalamat() pada app.component.ts

![11](https://user-images.githubusercontent.com/62319995/88672840-234bad00-d112-11ea-9100-3874a04843f6.JPG)

19. Memanggil fungsi konfirmasiHapus() pada file app.component.html menggunakan perintah : 

![12](https://user-images.githubusercontent.com/62319995/88672844-23e44380-d112-11ea-9267-0efbc7c903b5.JPG)

### B. Membuat Login Form ### 

Setelah membuat program buku alamat, selanjutnya adalah membuat halaman login, namun dikarenakan eror dan login tidak dapat tersambung dengan buku alamat, maka langkah-langkah yang dibuat adalah sebagai berikut :
1. Membuat component "login" dengan perintah "ng g c login"
2. Setelah itu menambahkan desain pada login.component.html dengan codingan seperti di bawah ini : 

![13](https://user-images.githubusercontent.com/62319995/88672848-25157080-d112-11ea-929f-98761353f7a2.JPG)

Halaman login yang telah dibuat seharusnya menjadi seperti ini : 

![login](https://user-images.githubusercontent.com/62319995/88676472-4d9f6980-d116-11ea-896a-7ad34bf31d27.JPG)

dan button "masuk" jika username dan password terdaftar maka akan dapat mengakses buku alamat tersebut, namun routing tidak berhasil, dan terjadi eror, sehingga saat localhost:4200 aktif maka akan otomatis masuk ke dalam aplikasi buku alamat". Sehingga saya tidak bisa mengakses login form.

### Membuat Rest-api-CI4 ###
Setelah membuat angular, saya melanjutkan dengan membuat rest api menggunakan codeigniter 4, langkah-langkah yang saya kerjakan adalah sebagai berikut : 
1. Langkah pertama adalah membuat database dan table nya, disini saya membuat database dengan nama "dbrest" dengan tabel "alamat", dan "user".

![14](https://user-images.githubusercontent.com/62319995/88672850-26469d80-d112-11ea-8a5e-c3cf70b531d5.JPG)
![15](https://user-images.githubusercontent.com/62319995/88672856-2777ca80-d112-11ea-959e-84dbc794f51d.JPG)

2. Mengisntall CodeIgniter 4, lalu exstract dan ubah namanya menjadi rest-api-ci4 dan simpan pada file c:/xampp/htdocs/
3. Selanjutnya membuat koneksi ke dalam database dengan cara buke file "Database.php" yang berada dalam folder "app/Config", kemudian mengubah kode menjadi seperti di bawah ini : 

![1](https://user-images.githubusercontent.com/62319995/88673680-1aa7a680-d113-11ea-9856-5afd5c745628.JPG)

4. Kemudian ubahlah file "env", menjadi ".env", lalu ubahlah production menjadi development : 

![2](https://user-images.githubusercontent.com/62319995/88673684-1bd8d380-d113-11ea-8c83-fd00d07b800c.JPG)

5. Lalu membuat file Model dengan nama "ProductModel.php" yang berada pada folder "app/Models" dengan kode sebagai berikut : 

![3](https://user-images.githubusercontent.com/62319995/88673692-1da29700-d113-11ea-958d-b96671300ae2.JPG)

6. Setelah itu membuat file Controllers dengan nama "Products.php" yang berada pada folder "app/Controllers" dengan kode sebagai berikut : 

![4](https://user-images.githubusercontent.com/62319995/88673696-1ed3c400-d113-11ea-94dc-1d35a8063386.JPG)
![4a](https://user-images.githubusercontent.com/62319995/88673655-12e80200-d113-11ea-9ce4-d0d20f383b0d.JPG)
![4b](https://user-images.githubusercontent.com/62319995/88673664-15e2f280-d113-11ea-84ea-b655164259bb.JPG)
![4c](https://user-images.githubusercontent.com/62319995/88673667-17141f80-d113-11ea-8958-bd8db9e44470.JPG)
![4d](https://user-images.githubusercontent.com/62319995/88673669-18454c80-d113-11ea-9c56-736dda373422.JPG)

7. Setelah membuat file controllers, selanjutnya membuat konfigurasi router dengan cara buka file "Router.php" yang ada pada folder "app/Config", lalu ubahlah kodingan menjadi seperti di bawah ini : 

![5](https://user-images.githubusercontent.com/62319995/88673674-19767980-d113-11ea-9397-5845b9e84ccb.JPG)

### Menghubungkan rest-api ke dalam angular ###
Pada tahap ini, saya tidak berhasil untuk menyambungkan angular terhadap rest api yang telah saya buat, sehingga saya memutuskan untuk memakai rest-api milik pak farid suryanto yang pernah dibagikan untuk di gunakan pada project praktikum tentang buku alamat. Sehingga rest-api-ci4 yang telah saya buat tidak saya gunakan.

### Hasil dari project uas saya ###
1. Tampilan awal 

![1](https://user-images.githubusercontent.com/62319995/88672261-75400300-d111-11ea-8d60-785ef92b9b27.JPG)

2. Menambah data
Untuk menambah data klik "Tambah Alamat"

![2](https://user-images.githubusercontent.com/62319995/88672270-783af380-d111-11ea-8d9e-5999a36ef420.JPG)

Setelah itu akan muncul dialog Tambah Alamat, Isilah dengan data yang diinginkan

![3](https://user-images.githubusercontent.com/62319995/88672275-796c2080-d111-11ea-859a-f1f57fdb6e1a.JPG)

Lalu, akan muncul alert seperti berikut ini saat data berhasil di tambahkan

![4](https://user-images.githubusercontent.com/62319995/88672281-7b35e400-d111-11ea-81e9-a0ce194b6da5.JPG)

Dan data baru yang telah di buat akan muncul pada list seperti di bawah ini

![5](https://user-images.githubusercontent.com/62319995/88672284-7c671100-d111-11ea-8daa-655242c2d581.JPG)

3. Melihat detail data
Untuk melihat detail, buka trigger di samping data yang akan di lihat, kemudian klik "detail"

![6](https://user-images.githubusercontent.com/62319995/88672294-7e30d480-d111-11ea-957b-75b9d7b509f5.JPG)

Setelah itu akan muncul dialog Detail Data seperti di bawah ini : 

![7](https://user-images.githubusercontent.com/62319995/88672299-7f620180-d111-11ea-94fe-531568293af3.JPG)

4. Mengedit data
Untuk mengedit data, buka trigger di samping data yang akan di edit, kemudian klik "edit"

![6](https://user-images.githubusercontent.com/62319995/88672294-7e30d480-d111-11ea-957b-75b9d7b509f5.JPG)

Setelah itu edit data sesuai dengan yang diinginkan, dan klik "simpan", maka secara otomtis data akan muncul pada list daftar alamat dan juga tersimpan pada Mysql database.

![8](https://user-images.githubusercontent.com/62319995/88672302-812bc500-d111-11ea-9571-e0e977b08dcb.JPG)

Dan data baru yang telah di buat akan muncul pada list seperti di bawah ini

![9](https://user-images.githubusercontent.com/62319995/88674229-c0f3ac00-d113-11ea-8dd4-0c7b00a37bdc.JPG)

5. Menghapus data
Untuk menghapus data, buka trigger di samping data yang akan di hapus, kemudian klik "delete"

![6](https://user-images.githubusercontent.com/62319995/88672294-7e30d480-d111-11ea-957b-75b9d7b509f5.JPG)

Setelah itu, akan muncul dialog konfirmasi hapus, jika yakin untuk menghapus data, maka klik "ya, hapus!"

![10](https://user-images.githubusercontent.com/62319995/88672312-838e1f00-d111-11ea-8b16-fb41ab3d34f9.JPG)

Setelah itu, secara otomtis data akan terhapus pada list daftar alamat dan juga terhapus pada Mysql database.

![11](https://user-images.githubusercontent.com/62319995/88672318-84bf4c00-d111-11ea-911f-2ad6692c9a6c.JPG)