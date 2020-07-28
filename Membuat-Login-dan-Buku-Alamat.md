# UJIAN AKHIR SEMESTER #
# TEKWEB LANJUT #

***
 
## Membuat Login Form dan buku alamat ## 

### A. Membuat buku alamat ### 
Langkah-langkah untuk membuat buku alamat adalah :
1. Membuat project baru dengan menggunakan perintah "ng new uas"
2. Setelah itu memasang template dengan perintah "ng add @angular/material"
3. Memasukan modul komponen material kedalam app.module.ts
((gambar 1, 1a))

4. Memasukan komponan desain pada app.component.html
gambar 2, 2a

5. Menambahkan css pada file app.component.css
gambar 3

6. Membuat component "Tambah-Alamat" dengan perintah "ng g c alamat"
7. Kemudian menambahkan kodingan pada tambah-alamat.component.html seperti dibawah ini : 
gambar 4, 4a

8. Mengimport MatDialog dan kode buatAlamat() pada app.component.ts
gambar 5

9. Memanggil fungsi tambahAlamat() pada file app.component.html menggunakan perintah : 
gambar 6

10. Selanjutnya membuat component "detail alamat" dengan perintah "ng g c detail-alamat"
11. Lalu menambahkan codingan pada detail-alamat.component.html dengan kode sebagai berikut : 
gambar 7, 7a

12. Membuat kode detailAlamat() pada app.component.ts
gambar 7b

13. Memanggil fungsi detailAlamat() pada file app.component.html menggunakan perintah : 
gambar 8

14. Selanjutnya membuat component "dialog-konfirmasi" dengan perintah " ng g c dialog-konfirmasi"
15. Membuat kode konfirmasiHapus() pada app.component.ts
gambar 9

16. Memanggil fungsi konfirmasiHapus() pada file app.component.html menggunakan perintah : 
gambar 10

17. Selanjutnya membuat component "edit-alamat" dengan perintah " ng g c edit-alamat"
18. Membuat kode editalamat() pada app.component.ts
gambar 11

19. Memanggil fungsi konfirmasiHapus() pada file app.component.html menggunakan perintah : 
gambar 12

### B. Membuat Login Form ### 

Setelah membuat program buku alamat, selanjutnya adalah membuat halaman login, namun dikarenakan eror dan login tidak dapat tersambung dengan buku alamat, maka langkah-langkah yang dibuat adalah sebagai berikut :
1. Membuat component "login" dengan perintah "ng g c login"
2. Setelah itu menambahkan desain pada login.component.html dengan codingan seperti di bawah ini : 
gambar 13

Halaman login yang telah dibuat seharusnya menjadi seperti ini : 
gambar login

dan button "masuk" jika username dan password terdaftar maka akan dapat mengakses buku alamat tersebut, namun routing tidak berhasil, dan terjadi eror, sehingga saat localhost:4200 aktif maka akan otomatis masuk ke dalam aplikasi buku alamat". Sehingga saya tidak bisa mengakses login form.

### Membuat Rest-api-CI4 ###
Setelah membuat angular, saya melanjutkan dengan membuat rest api menggunakan codeigniter 4, langkah-langkah yang saya kerjakan adalah sebagai berikut : 
1. Langkah pertama adalah membuat database dan table nya, disini saya membuat database dengan nama "dbrest" dengan tabel "alamat", dan "user".
gambar 14, 15

2. Mengisntall CodeIgniter 4, lalu exstract dan ubah namanya menjadi rest-api-ci4 dan simpan pada file c:/xampp/htdocs/
3. Selanjutnya membuat koneksi ke dalam database dengan cara buke file "Database.php" yang berada dalam folder "app/Config", kemudian mengubah kode menjadi seperti di bawah ini : 
gambar 1

4. Kemudian ubahlah file "env", menjadi ".env", lalu ubahlah production menjadi development : 
gambar 2

5. Lalu membuat file Model dengan nama "ProductModel.php" yang berada pada folder "app/Models" dengan kode sebagai berikut : 
gambar 3

6. Setelah itu membuat file Controllers dengan nama "Products.php" yang berada pada folder "app/Controllers" dengan kode sebagai berikut : 
gambar 4 - 4c

7. Setelah membuat file controllers, selanjutnya membuat konfigurasi router dengan cara buka file "Router.php" yang ada pada folder "app/Config", lalu ubahlah kodingan menjadi seperti di bawah ini : 
gambar 5

### Menghubungkan rest-api ke dalam angular ###
Pada tahap ini, saya tidak berhasil untuk menyambungkan angular terhadap rest api yang telah saya buat, sehingga saya memutuskan untuk memakai rest-api milik pak farid suryanto yang pernah dibagikan untuk di gunakan pada project praktikum tentang buku alamat. Sehingga rest-api-ci4 yang telah saya buat tidak saya gunakan.

### Hasil dari project uas saya ###
1. Tampilan awal 
gambar 1
2. Menambah data

Untuk menambah data klik "Tambah Alamat"
gambar 2
Setelah itu akan muncul dialog Tambah Alamat, Isilah dengan data yang diinginkan

gambar 3

Lalu, akan muncul alert seperti berikut ini saat data berhasil di tambahkan

gambar 4
Dan data baru yang telah di buat akan muncul pada list seperti di bawah ini
gambar 5

3. Melihat detail data
Untuk melihat detail, buka trigger di samping data yang akan di lihat, kemudian klik "detail"
gambar 6

Setelah itu akan muncul dialog Detail Data seperti di bawah ini : 
gambar 7
4. Mengedit data

Untuk mengedit data, buka trigger di samping data yang akan di edit, kemudian klik "edit"

gambar 6
Setelah itu edit data sesuai dengan yang diinginkan, dan klik "simpan", maka secara otomtis data akan muncul pada list daftar alamat dan juga tersimpan pada Mysql database.

gambar 8

Dan data baru yang telah di buat akan muncul pada list seperti di bawah ini
gambar9

5. Menghapus data

Untuk menghapus data, buka trigger di samping data yang akan di hapus, kemudian klik "delete"

gambar 6

Setelah itu, akan muncul dialog konfirmasi hapus, jika yakin untuk menghapus data, maka klik "ya, hapus!"

gambar 10
Setelah itu, secara otomtis data akan terhapus pada list daftar alamat dan juga terhapus pada Mysql database.

gambar 11