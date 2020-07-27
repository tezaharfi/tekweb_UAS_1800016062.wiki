Membuat Aplikasi dengan menggunakan angulan dan CI 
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
