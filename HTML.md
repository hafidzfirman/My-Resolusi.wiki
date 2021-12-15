## HTML (Hyper Text Markup Language)
Adalah bahasa markup standar untuk halaman Web.Dengan HTML inilah kita dapat membuat struktur Pembuatan Website kita.Dan HTML terdiri dari serangkaian Elemen, yang mana Elemen tersebut dapat memberi tahu Browser cara menampilkan Konten pada Website kita.

Contoh Penulisan HTML:

         <!DOCTYPE html>
         <html>
           <head>
             <title>Page Title</title>
           </head>
           <body>

             <h1>My First Heading</h1>
             <p>My first paragraph.</p>

           </body>
         </html>

##  SEJARAH HTML
1980  -> Tim Berners-Lee Seorang Fisikawan dan seorang kontraktor di CERN (_Conseil européen pour la recherche nucléaire_ /  Organisasi Eropa untuk Riset Nuklir) mengusulkan dan menyusun ENQUIRE, sebuah sistem untuk ilmuwan CERN dalam membagi dokumen.

1989  -> Tim Berners-Lee Menemukan World Wide Web (WWW) yang merupakan kumpulan peladen web dari seluruh dunia yang mempunyai kegunaan untuk menyediakan data dan informasi untuk dapat digunakan bersama.

1990-1991  -> Tim Berners-Lee Menemukan Hypertext Markup Language (HTML) Yang saat itu masih hanya memeliki 18 elemen dan tag saja.

Dan Contoh Tag seperti berikut:
          
          <img /> dan <input />

1993  ->  Seorang specialist komputer berdarah Inggris Dave Ragget telah merevisi HTML+

1995  ->  HTML Working Group Mempublikasikan HTML 2.0

1997  ->  W3c Mempublikasikan HTML 3.3

1999  -> W3C Mempublikasikan HTML 4.0.1

2000-2014  -> W3C Merevisi HTML 5

2016  ->  W3C merevisi HTML 5.1

2017  -> W3C Merevisi HTML 5.2

## Dasar HTML

Semua dokumen HTML harus dimulai dengan deklarasi tipe dokumen: 

             <!DOCTYPE html>, 

Dokumen HTML itu sendiri 

             dimulai dengan <html>dan diakhiri dengan </html>, 

Bagian yang terlihat dari dokumen HTML adalah antara 

             <body> dan </body>

+ **Deklarasi <!DOCTYPE>** mewakili jenis dokumen, dan membantu browser untuk tampilan halaman web dengan benar.
Itu hanya boleh muncul sekali, di bagian atas halaman (sebelum tag HTML apa pun).
 
+ **Judul HTML** didefinisikan dengan tag 
            
          <h1> sampai <h6>
+ **Paragraf HTML** Paragraf HTML didefinisikan dengan tag:

           <p></p>

+ **Tautan HTML** , Tautan HTML didefinisikan dengan tag:

           <a href=""></a>

+ **Gambar HTML** , Gambar HTML didefinisikan dengan tag:

           <img src="" alt="" width="" height="">

+ **Dan Masih Banyak Lagi**


## ELEMEN HTML

Elemen HTML adalah segalanya mulai dari tag awal hingga tag akhir:

Contoh beberapa elemen HTML:
 
    <h1> Judul Pertama Saya </h1>
![HTML](https://creativenauts.files.wordpress.com/2014/02/html-cheat-sheet-v1.png)

## ATRIBUT HTML

Atribut HTML memberikan informasi tambahan tentang elemen HTML.

+ **Atribut href**

< a > tag mendefinisikan hyperlink. The _**href**_ atribut menentukan URL dari halaman link pergi ke:

+ **Atribut src**

< img >tag digunakan untuk menanamkan gambar di halaman HTML. _**src**_ ini menspesifikasikan atribut path ke gambar yang akan ditampilkan:

+ **Atribut width & Heigth**

 < img > tag juga harus berisi _**width**_ dan _**height**_ atribut, yang menentukan lebar dan tinggi gambar (dalam pixel)

+ **Atribut alt**

**_alt_** Atribut yang diperlukan untuk < img > tag menentukan teks alternatif untuk gambar, jika gambar karena alasan tertentu tidak dapat ditampilkan. Hal ini dapat disebabkan oleh koneksi yang lambat, atau kesalahan pada **_src_** atribut, atau jika pengguna menggunakan pembaca layar.

+ **Atribut style**

**_style_** atribut digunakan untuk menambah gaya untuk elemen, seperti warna, font, ukuran, dan banyak lagi.

+ **Atribut lang**

Anda harus selalu menyertakan **_lang_** atribut di dalam < html > tag, untuk mendeklarasikan bahasa halaman Web. Ini dimaksudkan untuk membantu mesin pencari dan browser.

+ **Atribut Title**

_**title**_ atribut mendefinisikan beberapa informasi tambahan tentang elemen.
Nilai atribut title akan ditampilkan sebagai tooltip saat Anda mengarahkan mouse ke elemen


## KELAS HTML (_class_)

 Atribut _**class**_ sering digunakan untuk menunjuk ke nama kelas dalam stylesheet. Itu juga dapat digunakan oleh JavaScript untuk mengakses dan memanipulasi elemen dengan nama kelas tertentu,

 Catatan: 

          - Nama kelas peka huruf besar-kecil!
          - atribut class dapat digunakan pada setiap elemen HTML.

## ID HTML (_id_)

Atribut _id_ HTML digunakan untuk menentukan id unik untuk elemen HTML,dan tidak dapat  memiliki lebih dari satu elemen dengan id yang sama dalam dokumen HTML

Catatan:

        - id atribut digunakan untuk menunjuk ke sebuah deklarasi gaya tertentu dalam style sheet. Ini juga digunakan oleh JavaScript untuk mengakses dan memanipulasi elemen dengan id tertentu.
        - Sintaks Untuk id yaitu dengan Penulisan karakter Hash(#) Kemudian diikuti nama id 
        -  atribut id peka huruf besar-kecil
        -  atribut id juga digunakan untuk membuat bookmark HTML
        -  JavaScript dapat mengakses elemen dengan id tertentu dengan getElementById() metode

### Referensi 
 1. Pengertian HTML https://www.w3schools.com/html/default.asp.
 2. Introduction HTML https://html.spec.whatwg.org/multipage/.
 3. Gambar Referensi Tag HTML https://creativenauts.wordpress.com/2014/02/08/cheat-sheet-web-development-design/
 4. HTML https://id.wikipedia.org/wiki/HTML
 5. Tim Berners-Lee https://id.wikipedia.org/wiki/Tim_Berners-Lee
 6. Dave Raggett https://en.wikipedia.org/wiki/Dave_Raggett

