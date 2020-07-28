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

Setelah membuat program buku alamat, selanjutnya adalah membuat 