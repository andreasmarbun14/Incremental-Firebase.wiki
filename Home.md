## Technical Design Document
# [Incremental Game]
## Content version history
Date/Time|Version|Authority|Perubahan/Penambahan Khusus
:-----:|:-----:|:-----:|:-----:
30 - 9 - 2021|V-0.1|Andreas Marbun|Membuat Incremental Game
30 - 9 - 2021|V-0.1|Andreas Marbun|Menambahkan Model Fonts
30 - 9 - 2021|V-0.2|Andreas Marbun|Menambahkan Fitur Animasi Text
1 - 10 - 2021|V-0.3|Andreas Marbun|Mengimplementasikan Fitur Save/Load Local Dan Firebase Cloud
1 - 10 - 2021|V-0.4|Andreas Marbun|Menambahkan Background UI
2 - 10 - 2021|V-0.5|Andreas Marbun|Initial Assets To Github

## Table Of Content
Template Version history <br>
Content Version history <br>
Table Of Content <br>
1. Introduction <br>
2. Technical Overview <br>
2.1 Target System Requirements <br>
2.2 Tools Used <br>
2.3 Engines & Middleware <br>
2.4 File Format <br>
2.5 Technical Code <br>
3. Technical Feature <br>
3.1 Bounchiness pada objek koin dalam game <br>
3.2 Unlock Resources <br>
3.3 tap To collect Gold <br>
3.4 Auto Collect Gold <br>
3.5 Save Data Local <br>
3.6 Save Data Cloud<br>
4. Technical Design <br>
4.1 System Architecture <br>
4.2 Class Diagram <br>
4.3 Database Diagram <br>
5. Administrative Data <br>
5.1 Database <br>
6. Reusable Codes <br>
7. Other Notes <br>

## *1. Introduction*
Incremental Game merupakan sebuah game sederhana dimana player harus melakukan spam klik sebanyak mungkin agar mendapatkan poin tinggi. Player juga bisa upgrade level dengan menggunakan poin yang telah dikumpulkan sebelumnya. Setelah diupgrade jumlah koin yang dikumpulkan akan bertambah sesuai dengan progression level. Game ini juga mengimplementasikan ilmu fisika didalamnya dimana koin akan berubah wujud menjadi mengecil dan kemudian balik seperti semula dengan transform. serta mengimplementasikan konsep inheritance dalam Object Oriented Programming (OOP). Pada game ini juga memiliki penyimpanan progression secara local ataupun menggunakan cloud.

## *1.1 Purpose & Objective*
Incremental Game ditargetkan untuk player yang ingin mengisi waktu luang disaat bosan. Target utama dalam game ini adalah untuk mengumpulkan skor sebanyak mungkin. Player akan mengklik koin yang bergerak kesana kemari untuk mengumpulkan skor.

## *1.2 Project Scope*
Pada game ini akan diimplementasikan fitur fitur berikut:
* Animation Fonts
* Sound Upgrade Tap (Impact)
* Sound Achievement (Impact)
* Tap Coin
* Move Coin
* Upgrade Level
* Unlock Resources
* Save/Load Progression from local
* Save/Load Progression from cloud (firebase)

## *2. Technical Overview*
## *2.1 Target Systems Requirements*
*Platform/OS* : Android 4.1 "Jelly Bean" (API level 16) (Rendah) atau android 7 dan ke-atasnya(Rekomendasi) <br>
*RAM* : 512 MB
## 2.2 Tools Used
Menggunakan|Alat|Use
:-----:|:-----:|:-----:
Prog|Java SDK|JDK & JRE 8
Prog|NDK|android-ndk-r16b
Prog|Unity|Ver 2018.3.3f1

## *2.3 Engines & Middleware*
Game ini akan dibuat dengan menggunakan Unity2D dan UI dalam game engine. Physics dalam game pun akan menggunakan fitur Physics2D Dan UI dari Unity untuk mempermudah pengerjaan. Dan database yang digunakan adalah menggunakan firebase strorage.

## *2.4 File Format*
File Type|Extension|Description
:-----:|:-----:|:-----:
Assets|.png|Image Used In Game
Code Script|.cs|Game Script
Assets|.jpg|Background Images
Assets Animation|.anim .controller|Animation dan Animator controller

## *2.5 Technical Code*
### *2.5.1 Technical Specification*
Type|Description
:-----:|:-----:
Platform|Android Mobile
Programming Languange|C#

## *3. Technical Feature*
## *3.1 Coin Transform*
Pada game objek koin, ketika diklik koin akan mengecil kemudian akan kembali seperti semula

### *3.1.1 Implementation 1 - Physics 2D Unity*
Game object koin akan diberikan komponen rigidbody2d. komponen ini akan mensimulasikan physics 2d pada unity. Tidak lupa untuk menambahkan komponen circile collider 2d. komponen ini akan mensimulasikan penghalang atau simpelnya koin bisa bertabrakan dengan objek lainnya yang mempunyai collider juga. Dalam kasus ini akan terdapat dinding collider di 4 sisi yang mengelilingi koin. Dalam objek koin juga ditambahkan physics material 2d agar bisa diatur gaya pantulan ketika tabrakan.

### *3.1.2 Solution 2*
Membuat script yang akan mensimulasikan gaya pantulan dengan mengimplenetasikan rumus fisika kedalam script. Misalnya arah koin akan berbelok memutar ketika bertabrakan dengan dinding.

### *3.1.3 Selected Implementation*
Physics 2d dari unity akan digunakan untuk mensimulasikan physics pada game objeck maksudnya agar objek seolah olah real karena jika hanya diberikan collider atau pembatas maka ojek tersebut masih seolah olah virtual. Menggunakan physics material 2d untuk pantulan juga lebih baik dibandingkan dengan membuat script baru. Karena bisa saja terjadi bug/error yang tidak diinginkan.

### *3.1.4 Sound Scripts
ketika player melakukan tap koin akan ada suara harimau mengaung, jika menekan tombol upgrade maka akan mengeluarkan sound sing-sing xinn. Lalu jika kita melakukan unlock maka akan mendapatkan achievement dan disusul dengan sound orderan shopeefood.

### *3.1.5 Sound Background
Kalian akan mendengar musik bad style time back (Lagu Pendongeng Handal FB)

## *3.2 Unlock Resource*
Ketika koin yang dimiliki player sudah cukup atau lebih besar daripada harga resource yang belum dibuka, maka player dapat membuka (unlock) resource tersebut.

### *3.2.1 Implementation 1 - Physics 2D Unity*
Setiap resource unlock cost merupakan game object sehingga ketika game object tersebut active maka resource yang mewakili game object resource unlock cost tersebut akan ter-unlock.

### *3.2.2 Selected Implementation*
Fitur unlock resource akan menggunakan implementasi 1 karena lebih mudah dalam pengerjaannya

## *3.3 Tap To Collect Gold*
Player dapat men-tap gambar koin pada layar untuk mendapatkan gold. Banyaknya gold yang didapat setiap tap adalah total output gold setiap resource yang sudah ter-unlock.

### *3.3.1 Implementation 1 - Tap Area*
Membuat game object Tap Area yang mencakup semua area yang dapat di tap oleh player untuk mendapatkan gold.

### *3.3.2 Selected Implementation*
Dengan menggunakan Tap Area maka player dapat tap dimana saja asal didalam Tap Area tersebut.

## *3.4 Auto Collect Gold*
Player akan mendapatkan gold secara otomatis tanpa perlu tap koin setiap detik. Jumlah gold yang didapatkan per detik adalah 10% dari output gold normal (dengan tap koin)

### *3.4.1 Implementation 1 - Game Manger*
Game manager akan mengeksekusi fungsi auto-collect setiap detik. Dalam fungsi tersebut dapat berisi menghitung jumlah gold yang didapat lalu tambahkan ke property total gold pada game manager

### *3.4.2 Selected Implementation*
Selected Implementation 1 yaitu game manager karena belum ada solusi lain

## *3.5 Save Data Local*
Load data dari storage local.

### *3.5.1 Implementation 1 - PlayerPrefs*
Load data menggunakan PlayerPrefs. Data yang akan di load dalam bentuk JSON, maka kita perlu konversi ke class UserProgressData. Jika tidak didapatkan key datanya, maka perlu dibuatkan key baru dan load permainan baru.

### *3.5.2 Selected Implementation*
Selected Implementation 1 yaitu playerPrefs karena lebih cepat pengerjaannya dan sudah didukung oleh Unity.

## *3.6 Save Data Cloud*
Load data dari storage cloud

### *3.6.1 Implementation 1 - FireBase*
Dapatkan cloud storage-nya terlebih dahulu. Kemudian dapatkan datanya dalam bentuk JSON. Lalu konversi data JSON tersebut ke class UserProgressData. Jika berhasil mendapatkan file JSON, maka load scene permainannya. Jika tidak berhasil mendapatkan file JSON, maka load game dari local storage.

### *3.6.2 Selected Implementation*
Selected Implementation 1 yaitu firebase karena belum ada solusi lain

## *4. Technical Document*
### *4.1 Class Diagram*
![](https://github.com/andreasmarbun14/Diagram-Draw-io/blob/b2f064cd4bc69ee2998df6f958dc03170250336d/Diagram%20Class.drawio.png)

### *4.2 Activity Diagram*
![](https://github.com/andreasmarbun14/Diagram-Draw-io/blob/948f8cf243cf3a02aa4434688531cd287c661663/Activity%20Diagram.drawio.png)

## *5. Administrative Data*
### *5.1 Firebase*
*Alat|Nilai|Note*
:-----:|:-----:|:-----:
Google Firebase Account|andreasmarbun0@gmail.com|Akun Gmail
Username|Incremental-Sekiro (Not Real)|Username Firebase
Password|Increnate_SekiroCoin (Not Real)|PasswordFirebase


## *6. Reusable Codes*
* ResourceController.cs : Digunakan untuk mengatur resource config, resource parent, resource prefab, tap text prefab, gold idon, gold info, dan auto collect info.
* TapText.cs : Digunakan untuk menampilkan teks ketika player meng-klik coin dan menambahkan sound ketika diklik.
* GameManager.cs : Digunakan untuk mengatur resource button, image, deskripsi, upgrade cost, dan unlock cost serta menambahkan sound ketika diklik.

## *7. Other Notes*
Modul ini digunakan untuk mengimplementasikan game Incremental Tugas Studi independent Agate chater 9