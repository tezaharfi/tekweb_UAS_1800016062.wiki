Hallo Saya Teza , ini adalah langkah dari membuat aplikasi menggunakan angular dan CodeIgniter. Adapaun yang dibutuhkan adalah Node Js, Angular CLI, Material for desgn , dan xampp
Membuat Aplikasi dengan menggunakan angulan dan CI 
Bagian satu membuat front end (angular)
1. pertama seperti biasa membuat file project didalam cmd, setelah itu membuat component login dan Admin. lakukan langkahya dengan menggunakan perintah ng g c login dan ng g c admni seperti dibawah didalam cmd.Maka akan tercipta dua file yang ada didalam projek

![1](https://user-images.githubusercontent.com/62320683/88565606-0bffb780-d05f-11ea-8257-fbb4042e64e6.PNG)

2. Kemudian instal material design nya dengan perintah ng add @angular/material, setelat instal lalu kita membuat folder material yang berisikan material.ts, beberapa komponen material angular.
![material](https://user-images.githubusercontent.com/62320683/88566173-d60f0300-d05f-11ea-8b35-71955b76a5ae.PNG)
3. Kemudian buka app.module.ts dan tambahkan module material desain yang sudah kita buat.
![appmodule](https://user-images.githubusercontent.com/62320683/88566246-f212a480-d05f-11ea-9cf2-5ddcbc021a97.PNG)
4. Mengatur routing agar mempermudahkan navigasi antar halaman, masukkan kode seperti dibawah ini
![approuting](https://user-images.githubusercontent.com/62320683/88566515-5170b480-d060-11ea-90b9-72eb63aa9026.PNG)
5. Lalu membuat desain halaman utamanya, didalam file app.component.html. masukkan kode seperti dibawah ini
![appcomponenthtml](https://user-images.githubusercontent.com/62320683/88566606-7402cd80-d060-11ea-82d0-fd4e2f836513.PNG)
6. kemdian lanjut ke file login-component.html nya unutk membuat tampilan login form yang sederhana. Masukkan kodenya seperti dibawah ini
![loginhtml](https://user-images.githubusercontent.com/62320683/88566796-bcba8680-d060-11ea-806c-4bf189a008b4.PNG)
dan untuk mengaturnya jangan lupa untuk masukkan kode nya didalam css nya speerti dibawah ini
![logincss](https://user-images.githubusercontent.com/62320683/88566909-ebd0f800-d060-11ea-8496-19b899fffcc3.PNG)
7. Setelah itu sesuaikan lagi kode yang berada di app.module.ts seperti kode dibawah ini
![appmodule](https://user-images.githubusercontent.com/62320683/88566993-0d31e400-d061-11ea-9c9a-af2a9ab88beb.PNG)
8. Selanjutnya buka file login.component.ts untuk menambahkan fungsi agar bisa terhubung ke admin nantinya. Masukkan kodenya seperti dibawah ini
![logints](https://user-images.githubusercontent.com/62320683/88567230-67cb4000-d061-11ea-9025-932b9ec61c6e.PNG)
9. Masuk kedalam file admin.comopnet.html untuk mengatur tampilan halamannya
![adminhtml](https://user-images.githubusercontent.com/62320683/88567339-8e897680-d061-11ea-80d6-f798fbfa3b70.PNG)
10. lalu sesuaikan pada file admin.componen.css nya agar bisa tersusun rapi 
![admincss](https://user-images.githubusercontent.com/62320683/88569021-0a84be00-d064-11ea-88ab-48a9299fa694.PNG)
11. Selanjutnya kita akan membuat dialog untuk menambahkan data / kegiatan. Lakukan dengan perintah ng g c tambah-data, lalu buka file tambah-data.component.html dan tambahkan kode berikut untuk mengatur tampilannya
![tambahdatahtml](https://user-images.githubusercontent.com/62320683/88569718-0b6a1f80-d065-11ea-8233-a466e72eb05d.PNG)
12. lalu update kode yang ada di app.module.ts seperti dibawah ini
![appmodule](https://user-images.githubusercontent.com/62320683/88569811-2ccb0b80-d065-11ea-9d7f-19711f6d04d0.PNG)
Bagian dua Membuat bagian back end (CI)
13. Masukkan File CI Ke htdocs didalam xampp, Mengatur Koneksi HTTP Angular. masukkan kodenya seperti dibawah ini
![appmodule](https://user-images.githubusercontent.com/62320683/88569811-2ccb0b80-d065-11ea-9d7f-19711f6d04d0.PNG)
14. Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
![ng servis api](https://user-images.githubusercontent.com/62320683/88570254-f346d000-d065-11ea-85bd-0fbdf4b00b21.PNG)
15. Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.
![apiservis](https://user-images.githubusercontent.com/62320683/88571192-7157a680-d067-11ea-87ff-9281ebadffb5.PNG)
16. Setelah itu, memanggil data pada server melalui komponen admin.component.ts. Tambahkan kode berikut ini pada file admin.component.ts.
![admints](https://user-images.githubusercontent.com/62320683/88571265-93512900-d067-11ea-9720-ce75ea336d40.PNG)
17. lalu hubungkan database kedalam file database yang sudah kita buat didalam file config database
![database](https://user-images.githubusercontent.com/62320683/88571504-f642c000-d067-11ea-9cf1-528db8289549.PNG)
18. Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
![api](https://user-images.githubusercontent.com/62320683/88571578-0fe40780-d068-11ea-9899-1fa2af42985e.PNG)
19. update file api.service.ts sehingga menjadi seperti kode berikut:
![apiservis](https://user-images.githubusercontent.com/62320683/88571637-2e4a0300-d068-11ea-9a70-c4918aa144f4.PNG)
20. update file admin.component.html sehingga seperti pada kode berikut:
![adminhtml](https://user-images.githubusercontent.com/62320683/88571746-520d4900-d068-11ea-9058-24206032b3f0.PNG)
21. Lalu buat fungsi edit, tambah, tampil, dan hapus  data kedalam file tersebut 
- untuk tambah data sesuaikan pada kode dibawah 
![tambahdatats](https://user-images.githubusercontent.com/62320683/88571986-a57f9700-d068-11ea-8875-bf5c5e51112d.PNG)
-tambah data.html nya seperti dibawah ini
![tambahdatahtml](https://user-images.githubusercontent.com/62320683/88572303-23dc3900-d069-11ea-9101-6a220abe86d1.PNG)
- untuk edit data sesuaiakan pada kode dibawah
![editadmin](https://user-images.githubusercontent.com/62320683/88571992-a7e1f100-d068-11ea-8006-e8a8eb6bb976.PNG)
- untuk konirmasi hapus , kita harus melakukan perintah ng g c dialog-konfirmasi. buka file yang sudah dibuat dan update kode seperti dibawah ini
![konfirmasihapus](https://user-images.githubusercontent.com/62320683/88571996-a9131e00-d068-11ea-84f2-9bbdf1d8f173.PNG)
22. setelah itu kembali update dibagian html dari admin agar fungsi bisa digunakan dan diakses 
![adminhtml](https://user-images.githubusercontent.com/62320683/88572204-fabba880-d068-11ea-823e-478ec5f5e4bd.PNG)
23. hasil 
- untuk tampilan awal 
![login awal](https://user-images.githubusercontent.com/62320683/88572409-49694280-d069-11ea-8e3f-1b1515278fdc.PNG)
- kemudian masukkan user dan password lalu akan masuk kedalam halaman yagn dituju
![user](https://user-images.githubusercontent.com/62320683/88572511-77e71d80-d069-11ea-982c-d5e78f3731e5.PNG)
-Setelah masuk akan seperti ini tampilan nya
![login sukses](https://user-images.githubusercontent.com/62320683/88572481-6a319800-d069-11ea-93bc-61cc3a8bf0ce.PNG)
- coba untuk hapus data yang ingin dihapus
![pra hapus](https://user-images.githubusercontent.com/62320683/88572643-b11f8d80-d069-11ea-85f5-ef8a800d4f97.PNG)
- lalu klik hapus, dan data akan terupdate sendirinya seperti dibawah
![pasca hapus](https://user-images.githubusercontent.com/62320683/88572688-c7c5e480-d069-11ea-9962-11cc2c9f974c.PNG)
- kita coba untuk edit data yang ingin diupdate
![pasca hapus](https://user-images.githubusercontent.com/62320683/88572688-c7c5e480-d069-11ea-9962-11cc2c9f974c.PNG)
- lalu klik save, dan data akan sudah mengalami edit
![edit sukses](https://user-images.githubusercontent.com/62320683/88572739-e4621c80-d069-11ea-92bf-42c1ea98e73a.PNG)
- untuk tambah data , kita bisa klik tambah data pelanggan 
![daftar pelanggan](https://user-images.githubusercontent.com/62320683/88572864-14a9bb00-d06a-11ea-8a0d-04dcc9bbb719.PNG)
-Masukkan data yang akan ditamabhakan
![tambah baru](https://user-images.githubusercontent.com/62320683/88572970-3c991e80-d06a-11ea-8545-5a09f1b18df6.PNG)
- Kemudian klik save dan data akan sudah ditambahkan dan sudah terupdate sendiri
![update](https://user-images.githubusercontent.com/62320683/88573049-55a1cf80-d06a-11ea-88c3-8a1085db67b8.PNG)

Terimakasih