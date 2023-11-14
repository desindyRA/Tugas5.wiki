# Create Database

1. Membuka DBeaver kemudian mengconectkannya ke mariadb dengan cara klik `Database => New Database Connection => pillih Mariadb => Next`

![image](https://github.com/desindyRA/Tugas5/assets/133197588/f86f784d-d952-4ec1-a61f-03372abfb118)

2. Kemudian akan muncul tampilan seperti gambar dibawah ini maka isikan Password yang sudah di buat pada waktu menginstall MariaDB jika sudah klik Finish tetapi jika ingin mencoba apakah Password yang digunakan sudah benar maka klik Test Connection jika muncul notifikasi seperti dibawah ini maka berhasil mengconnectkannya ke MariaDB

![image](https://github.com/desindyRA/Tugas5/assets/133197588/9450ef7b-279e-4387-89d7-d4064f6c6213)



# Syntax Pembuatan Database
1. Membuat Create databsase dengan nama `sampel_university` dalam syntax ini digunakan untuk membuat sebuah databse dengan nama `sampel_university` dalam database ini akan memuat semua table yang akan kita buat nantinya. kemuDian membuat syntax use `sampel_university` yang dimana perintah syntax ini gunakan untukmengubah isi basis data yang aktif menjadi sampel_univerisity



# Create Select
Berikut adalah penjelasan saya mengenai langkah-langkah saya dalam pengerjaan soal praktikum, adapun langkah-langkah yang telah saya lakukan dengan melanjutkan pengerjaan saya menggunakan database yang kemarin, berikut adalah langkah langkahnya.

* Menggabungka ID dan nama dengan menggunakan spasi

> dalam perintah ini yang mana menggunakan perintah `Select Concat_WS` digunakan untuk menggabungkan nilai dari kolom `ID` dan `name` yang diambil dari table `student`. Berikut adalah kolom hasil dari perintah ini

`select concat_ws(' ',ID, name) as PROFIL
from student;`

![Screenshot (99)](https://github.com/desindyRA/Tugas5/assets/133197588/c723cc81-1bc3-4136-9db5-9c3bf18a6244)

![Screenshot (100)](https://github.com/desindyRA/Tugas5/assets/133197588/d4d14c74-4f63-48fe-9b99-914cec86f16c)


* Mengambil kata pertama dari kolom `name`

> dalam perintah ini yang menggunakan perintah `substring_index` yang dimana perintah dari kueri ini berfungsi untuk mengambil kata pertama dari kolom `name`yang diambil dari table `student` dan berfungsi jika ingin memisahkan kata pertama dari nama lengkap. Berikut adalah kolom hasil dari perintah ini

`select substring_index(name, ' ', 1) as result
from student;`

![Screenshot (101)](https://github.com/desindyRA/Tugas5/assets/133197588/a5c09dc1-4606-4e36-86f7-bb289a50ca81)

![Screenshot (103)](https://github.com/desindyRA/Tugas5/assets/133197588/05accd7f-57fe-4316-ad64-08205f491e77)




