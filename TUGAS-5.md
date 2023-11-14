# Create Database

1. Membuka DBeaver kemudian mengconectkannya ke mariadb dengan cara klik `Database => New Database Connection => pillih Mariadb => Next`

![image](https://github.com/desindyRA/Tugas5/assets/133197588/f86f784d-d952-4ec1-a61f-03372abfb118)

2. Kemudian akan muncul tampilan seperti gambar dibawah ini maka isikan Password yang sudah di buat pada waktu menginstall MariaDB jika sudah klik Finish tetapi jika ingin mencoba apakah Password yang digunakan sudah benar maka klik Test Connection jika muncul notifikasi seperti dibawah ini maka berhasil mengconnectkannya ke MariaDB

![image](https://github.com/desindyRA/Tugas5/assets/133197588/9450ef7b-279e-4387-89d7-d4064f6c6213)



# Syntax Pembuatan Database
1. Membuat Create databsase dengan nama `sampel_university` dalam syntax ini digunakan untuk membuat sebuah databse dengan nama `sampel_university` dalam database ini akan memuat semua table yang akan kita buat nantinya. kemuDian membuat syntax use `sampel_university` yang dimana perintah syntax ini gunakan untukmengubah isi basis data yang aktif menjadi sampel_univerisity

![Screenshot 2023-11-08 112024](https://github.com/desindyRA/Tugas5/assets/133197588/e36c08e7-b523-4da0-8a47-97c3fd71e20e)


# Create Select
Berikut adalah penjelasan saya mengenai langkah-langkah saya dalam pengerjaan soal praktikum, adapun langkah-langkah yang telah saya lakukan dengan melanjutkan pengerjaan saya menggunakan database yang kemarin, berikut adalah langkah langkahnya.

* Menggabungka ID dan nama dengan menggunakan spasi

> dalam perintah ini yang mana menggunakan perintah `Select Concat_WS` digunakan untuk menggabungkan nilai dari kolom `ID` dan `name` yang diambil dari table `student`. Berikut adalah kolom hasil dari perintah ini

`select concat_ws(' ',ID, name) as PROFIL
from student;`

![Screenshot (99)](https://github.com/desindyRA/Tugas5/assets/133197588/c723cc81-1bc3-4136-9db5-9c3bf18a6244)

***
Execute syntax nya maka akan tampil seperti gambar dibawah ini

![Screenshot (100)](https://github.com/desindyRA/Tugas5/assets/133197588/d4d14c74-4f63-48fe-9b99-914cec86f16c)


* Mengambil kata pertama dari kolom `name`

> dalam perintah ini yang menggunakan perintah `substring_index` yang dimana perintah dari kueri ini berfungsi untuk mengambil kata pertama dari kolom `name`yang diambil dari table `student` dan berfungsi jika ingin memisahkan kata pertama dari nama lengkap. Berikut adalah kolom hasil dari perintah ini

`select substring_index(name, ' ', 1) as result
from student;`

![Screenshot (101)](https://github.com/desindyRA/Tugas5/assets/133197588/a5c09dc1-4606-4e36-86f7-bb289a50ca81)

***
Execute syntax nya maka akan tampil seperti gambar dibawah ini

![Screenshot (103)](https://github.com/desindyRA/Tugas5/assets/133197588/05accd7f-57fe-4316-ad64-08205f491e77)


* Mengambil tiga karakter pertama dari kolom `name`

> dalam perintah ini yang menggunakan perintah `substring` yang dimana perintah dari kueri ini berfungsi untuk mengambil tigas karakter pertama dari suatu kolom `name` yang diambil dari table `student`, yang anntinya outputnya akan berupa sebuah penggalan tigas karakter pertama dari setiap nama. 
Berikut adalah kolom hasil dari perintah ini

`select substring(name, 1, 3) as result
from student;`

![Screenshot (104)](https://github.com/desindyRA/Tugas5/assets/133197588/9cefd434-12ef-41e0-b2a7-a04382b6c90a)

***
Execute syntax nya maka akan tampil seperti gambar dibawah ini

![Screenshot (106)](https://github.com/desindyRA/Tugas5/assets/133197588/6c26b86e-7d33-40e7-a82e-f11f8646bba1)


* Menghitung panjang kolom `name`

> dalam perintah ini yang menggunakan perintah `lenght` yang dimana perintah dari kueri ini berfungsi untuk menghitung panjang dari karakter yang terdapat pada kolom `name` yang diambil dari table `student`, yang nantinyan outputnya akan berupa untuk mengetahui berapa panjang dari setiap nama dalam tabel
Berikut adalah kolom hasil dari perintah ini

`select length(name) as length_of_name
from student;`

![Screenshot (108)](https://github.com/desindyRA/Tugas5/assets/133197588/3220a3b2-cdb1-4275-b526-d4d9a9b3a633)

***
Execute syntax nya maka akan tampil seperti gambar dibawah ini

![Screenshot (109)](https://github.com/desindyRA/Tugas5/assets/133197588/e6eef023-07e9-487f-8c1a-c99a399a7d0f)


* Mengganti `sampel` dengan `contoh` dalam kolom `title`

> dalam perintah ini yang menggunakan perintah `replace` yang dimana perintah dari kueri ini berfungsi untuk menggatikan pada setiap kemunculan dari kata `sampel` dengan `contoh` dalam kolom `title` yang diambil dari table `course`, yang nantinyan outputnya akan berupa hal yang dapat digunakan untuk bisa mengubah atau memperbarui suatu data agar sesuai. 
Berikut adalah kolom hasil dari perintah ini

`select replace(title, 'sampel', 'contoh') as modified_title
from course;`

![Screenshot (110)](https://github.com/desindyRA/Tugas5/assets/133197588/19243a22-c40b-43f6-8238-ca68f87c74d8)

***
Execute syntax nya maka akan tampil seperti gambar dibawah ini

![Screenshot (112)](https://github.com/desindyRA/Tugas5/assets/133197588/72715633-d25a-4939-9158-7b897f4c6e14)


* Menghitung nilai absolut dari `salary` 

> dalam perintah ini yang menggunakan perintah `ABS` yang dimana perintah dari kueri ini berfungsi untuk menghitung nilai absolut dari kolom `salary` yang diambil dari table `instructor`, yang nantinyan outputnya akan berupa jika kita ingin melihat sebuah grafit gaji tanpa memperhatikan apakah nilainya positif ataukah negatif.
Berikut adalah kolom hasil dari perintah ini

`select abs(salary) as absolute_salary
from instructor;`

![Screenshot (113)](https://github.com/desindyRA/Tugas5/assets/133197588/3177d987-1e57-4c1c-9a5e-27e0bd6c664c)

***
Execute syntax nya maka akan tampil seperti gambar dibawah ini

![Screenshot (115)](https://github.com/desindyRA/Tugas5/assets/133197588/5ec93e5c-2b36-4f2d-938d-cd29c6258e47)

* Membulatkan ke atas kolom `budget` 

> dalam perintah ini yang menggunakan perintah `ceiling` yang dimana perintah dari kueri ini berfungsi untuk membulatkan nilai ke atas dari kolom `budget` yang diambil dari table `department`, yang nantinya outputnya akan berupa jika ingin memastikan bahwa anggarannya selalu dibulatkan ke atas
Berikut adalah kolom hasil dari perintah ini

`select ceiling(budget) as rounded_budget
from department;`

![Screenshot (116)](https://github.com/desindyRA/Tugas5/assets/133197588/10f394ca-3cb6-4daa-957a-a0b73b1c6600)

***
Execute syntax nya maka akan tampil seperti gambar dibawah ini

![Screenshot (118)](https://github.com/desindyRA/Tugas5/assets/133197588/ec2fb374-619b-4527-b579-0304c8ac7de0)


* Membulatkan ke bawah kolom `salary` 

> dalam perintah ini yang menggunakan perintah `floor` yang dimana perintah dari kueri ini berfungsi untuk membulatkan nilai ke bawah dari kolom `salary` yang diambil dari table `instructor`, yang nantinya output nya akan berupa untuk menyesuaikan gaji ke nilai bulat terdekat yang lebih rendah. 
Berikut adalah kolom hasil dari perintah ini

`select floor(salary) as rounded_salary
from instructor;`

![Screenshot (119)](https://github.com/desindyRA/Tugas5/assets/133197588/86b0a293-7f39-4e45-8a6b-1b3197dee0cc)

***
Execute syntax nya maka akan tampil seperti gambar dibawah ini

![Screenshot (121)](https://github.com/desindyRA/Tugas5/assets/133197588/24c73191-9821-4952-9fd5-4edd27eccde7)


* Membulatkan kolom `budget` menjadi 2 desimal 

> dalam perintah ini yang menggunakan perintah `round` yang dimana perintah dari kueri ini berfungsi untuk membulatkan nilai pada kolom `budget` yang diambil dari table `department`, yang nantinya output nya akan berupa untuk menampilkan anggaran dengan presisi dua desimal
Berikut adalah kolom hasil dari perintah ini

`select round(budget, 2) as rounded_budget
from department;`

![Screenshot (122)](https://github.com/desindyRA/Tugas5/assets/133197588/8e8e367a-2824-4b93-869a-2c466db799fa)

***
Execute syntax nya maka akan tampil seperti gambar dibawah ini

![Screenshot (124)](https://github.com/desindyRA/Tugas5/assets/133197588/cd5033c2-5ab8-4abd-b8d9-d90e0aad7ce3)


* Menghitung akar kuadrat dari `salary`

> dalam perintah ini yang menggunakan perintah `sqrt` yang dimana perintah dari kueri ini berfungsi untuk menghitung akar kuadrat dari kolom `salary` yang diambil dari table `instructor`, yang nantinya output nya akan berupa untuk memberikan pandangan yang berbeda tentang distribusi dari gaji. 
Berikut adalah kolom hasil dari perintah ini

`select sqrt(salary) as square_root_salary
from instructor;`

![Screenshot (125)](https://github.com/desindyRA/Tugas5/assets/133197588/9316b97f-916a-4d07-92de-38f0406da028)

***
Execute syntax nya maka akan tampil seperti gambar dibawah ini

![Screenshot (127)](https://github.com/desindyRA/Tugas5/assets/133197588/78656afc-5521-4619-8f2e-d2297c2a1c81)

* Mendapatkan tanggal sekarang 

> dalam perintah ini yang menggunakan perintah `curdate` yang dimana perintah dari kueri ini berfungsi untuk mendapatkan tanggal saat ini, yang nantinya output nya akan berupa untuk menampilkan sebuah tanggal saat ini yang terdapat dalam sql. 
Berikut adalah kolom hasil dari perintah ini

`select curdate() as tanggal_sekarang;`

![Screenshot (128)](https://github.com/desindyRA/Tugas5/assets/133197588/7786c519-dc56-4713-a48f-be43d0296f6a)

***
Execute syntax nya maka akan tampil seperti gambar dibawah ini

![Screenshot (130)](https://github.com/desindyRA/Tugas5/assets/133197588/b5798be2-f9d9-4d2e-ad6d-7fcd2a4c72a4)


* Mendapatkan waktu sekarang 

> dalam perintah ini yang menggunakan perintah `curtime` yang dimana perintah dari kueri ini berfungsi untuk mendapatkan waktu saat ini, yang nantinya output nya akan berupa untuk menampilkan sebuah waktu saat ini yang terdapat dalam sql. 
Berikut adalah kolom hasil dari perintah ini

`select curtime() as tanggal_sekarang;`

![Screenshot (131)](https://github.com/desindyRA/Tugas5/assets/133197588/1129ec5b-7d45-49a1-b4c5-4b4623c716db)

***
Execute syntax nya maka akan tampil seperti gambar dibawah ini

![Screenshot (132)](https://github.com/desindyRA/Tugas5/assets/133197588/6f2eeb9d-4760-43b4-a5e5-36a68a35361b)


* Membuat timestamp kustom 

> dalam perintah ini yang menggunakan perintah `timestamp` yang dimana perintah dari kueri ini berfungsi untuk membuat timestamp kustom dengan nlai yang telah ditentukan, yang nantinya output nya dapat digunakan untuk mencatat waktu dan tanggal tertentu dalam sebuah basis data. 
Berikut adalah kolom hasil dari perintah ini

`select timestamp('2023-11-07 12:30:00') as custom_timestamp;`

![Screenshot (133)](https://github.com/desindyRA/Tugas5/assets/133197588/bfd3150e-a0f3-4f23-93ce-2f7f31e18308)

***
Execute syntax nya maka akan tampil seperti gambar dibawah ini

![Screenshot (134)](https://github.com/desindyRA/Tugas5/assets/133197588/664471c1-7c0f-4691-b075-f6f88ef31d46)


* Menghitung total kredit 

> dalam perintah ini yang menggunakan perintah `sum` yang dimana perintah dari kueri ini berfungsi untuk menghitung total kredit  yang diambil dari table `course`, yang nantinya output nya akan berupa untuk membrikan gambaran tentang total kredit yang ditawarkan oleh semua kursus
Berikut adalah kolom hasil dari perintah ini

`select sum(credits) as total_credits
from course;`

![Screenshot (135)](https://github.com/desindyRA/Tugas5/assets/133197588/42ed26f8-072c-4cff-94f2-ef48da47bec1)

***
Execute syntax nya maka akan tampil seperti gambar dibawah ini

![Screenshot (136)](https://github.com/desindyRA/Tugas5/assets/133197588/9626fcbe-f5c9-4adb-b252-f9c686679d69)

* Menghitung rata-rata Gaji

> dalam perintah ini yang menggunakan perintah `avg` yang dimana perintah dari kueri ini berfungsi untuk menghitung rata rata gaji yang diambil dari table `instructor`, yang nantinya output nya akan memberikan indekasi umum tentang tingkat upah yang diberikan diantara instruktur.
Berikut adalah kolom hasil dari perintah ini

`select avg(salary) as average_salary
from instructor;`

![Screenshot (137)](https://github.com/desindyRA/Tugas5/assets/133197588/ad407ee4-2df6-4685-b9d3-331dd98b0eb2)

***
Execute syntax nya maka akan tampil seperti gambar dibawah ini

![Screenshot (138)](https://github.com/desindyRA/Tugas5/assets/133197588/aa800d29-69b1-4311-b383-0567d34e9dd8)


* Menghitung total jumlah Mahasiswa

> dalam perintah ini yang menggunakan perintah `count` yang dimana perintah dari kueri ini berfungsi untuk menghitung total jumlah keseluruhan yang diambil dari table `student`, yang nantinya output nya akan memberikan informasi tentang jumlah total mahasiswa dalam database tersebut
Berikut adalah kolom hasil dari perintah ini

`select count(*) as total_students
from student;`

![Screenshot (139)](https://github.com/desindyRA/Tugas5/assets/133197588/39d8539b-14bb-4a45-867e-2507ee6cc7b9)

***
Execute syntax nya maka akan tampil seperti gambar dibawah ini

![Screenshot (140)](https://github.com/desindyRA/Tugas5/assets/133197588/1dc76b98-0d42-4079-9388-1a247f3be0fe)


* Menghitung total jumlah Mahasiswa per-departemen yang memiliki lebih dari 1 Mahasiswa

> dalam perintah ini yang menggunakan perintah `group by` dengan mengelompokkan dapartemen dan klausa `having` yang dimana perintah dari kueri ini berfungsi untuk mefilter departemen yang memiliki lebih dari 1 mahasiswa, yang diambil dari table `student`, yang nantinya output nya akan memberikan informasi tentang jumlah mahasiswa per-departemenya yang telah memenuhi syarat dan kriteria dalam database tersebut
Berikut adalah kolom hasil dari perintah ini

`select dept_name, count(*) as total_students
from student
group by dept_name 
having count(*) > 1;`

![Screenshot (141)](https://github.com/desindyRA/Tugas5/assets/133197588/39451aa0-22dd-42a4-b3ab-0d4b2692321a)

***
Execute syntax nya maka akan tampil seperti gambar dibawah ini

![Screenshot (142)](https://github.com/desindyRA/Tugas5/assets/133197588/587ab245-87e8-41d6-968f-5226ec970065)
