
<!-- Nama usaha -->
# Usaha Pixelora


**Nama Usaha** yang kami pilih adalah Pixelora.
**Jenis Usaha** kami Studio Foto.

Selamat datang di Pixelora Studio! Kami hadir sebagai tempat untuk mengabadikan berbagai momen berharga dengan pengalaman foto yang seru dan menyenangkan. Dengan menghadirkan berbagai pilihan konsep ruangan, aksesori yang beragam dan mengikuti tren, serta sentuhan warna biru sebagai identitas khas kami, Pixelora Studio siap memberikan pengalaman berfoto yang unik dan berkesan bagi setiap pelanggan.

<!-- Informasi Usaha -->
# Informasi

- Kontak bisa hubungi +62812345678
- Studio Foto Pixelora berada di Jl Sutoyo No. 123, Pontianak
- Studio foto berdiri pada tahun 2026
- Studio foto buka pada jam 09.00 - 20.00 WIB
- Target pelanggan kami seluruh masyarakat

<!-- Tiga warna utama -->
# Warna Utama Pixelora

**-Biru pastel**

**-Putih**

**-Pink pastel**

Kami memilih untuk membawa warna yang cerah, bersih, ceria, dan ramah untuk menghadirkan atmosfer santai dalam berpose. Sehingga, pelanggan bisa lebih lepas, natural, dan penuh tawa sambil mengabadikan momen bersama orang terdekat di ruang yang bersih.

<!-- Tentang Pixelora -->
# Tentang Pixelora
Pendiri Pixelora adalah Hirono

Ciri Khas dari Pixelora adalah Studio Foto menyediakan ruangan dengan berbagai konsep yang berbeda, memiliki aksesoris yang beragam dan mengikuti tren, studio foto kami khas dengan warna biru serta biru dan pink pastel yang nyaman dan santai.

<!--Cara Menjalankan Website-->
# Cara Menjalankan Website
Website kami bisa diakses melalui cara langsung dari browser dan lewat VS Code.
Yang pertama adalah secara langsung dari browser.
1. Unduh atau clone repositori ini
2. Buka folder studio-foto
3. Klik dua kali file index.html sampai terbuka di browser

Yang kedua adalah melalui VS Code.
1. Buka folder studio-foto di VS Code.
2. Pasang ekstensi Live Server
3. Klik kanan index.html lalu pilih Open with Live Server.

Dengan ini, pengguna bisa mengunjungi website Pixelora dan melihat setiap bagian website, mulai dari halaman About, Contact, Gallery, Packages, Products, dan Home Page.

<!--Struktur-->
# Struktur folder
```
│   index.html
│   README.md
│
├───.vscode
│       settings.json
│
└───assets
    ├───images
    │   ├───about
    │   │       .gitkeep
    │   │       photo.png
    │   │
    │   ├───gallery
    │   │       gallery1.png
    │   │       gallery2.png
    │   │       gallery3.png
    │   │       gallery4.png
    │   │       gallery5.png
    │   │       gallery6.png
    │   │
    │   ├───hero
    │   │       .gitkeep
    │   │
    │   ├───index
    │   │       family-index.png
    │   │       graduation-index.png
    │   │       one-index.png
    │   │       products-index.png
    │   │
    │   ├───logo
    │   │       .gitkeep
    │   │       logo-pixelora.png
    │   │
    │   └───products
    │           .gitkeep
    │
    ├───pages
    │       about.html
    │       contact.html
    │       gallery.html
    │       pricing-detail-page.html
    │       pricing-family.html
    │       pricing-graduation.html
    │       pricing-product.html
    │       pricing.html
    │       products.html
    │
    └───styles
            about.css
            contact.css
            gallery.css
            global.css
            index.css
            pricing-all-product.css
            pricing.css
            products.css
```
<!-- Tugas anggota kelompok -->
# Tugas Anggota Kelompok
1. Vellycia Jeslyn (Ketua) : Membuat halaman Home Page dan Contact
2. Fania Ozora : Membuat halaman html pricing-graduation, memmbuat styling di pricing-detail-page.css dan menambahkan logo di setiap halaman website.
3. Vincent Daslim : Membuat halaman pricing dan products
4. Felix Johnson : Membuat halaman khusus


<!-- Sumber Gambar -->
# Sumber Gambar

Foto-foto berikut dicari dari Google dan Pinterest, lalu warnanya diubah dengan AI agar sesuai dengan warna utama Pixelora:

- assets/images/index/family-index.png
- assets/images/index/graduation-index.png
- assets/images/index/one-index.png
- assets/images/index/products-index.png
- assets/images/gallery/gallery1.png
- assets/images/gallery/gallery2.png
- assets/images/gallery/gallery3.png
- assets/images/gallery/gallery4.png
- assets/images/gallery/gallery5.png
- assets/images/gallery/gallery6.png
- assets/images/about/photo.png

Logo Pixelora dengan latar transparan dibuat oleh anggota kelompok (Fania) menggunakan Adobe Photoshop 2020.

<!-- Catatan Proses -->
# Kendala dan Solusi
1. Awalnya ada terjadi error pada logo yang ditempatkan di halaman index, tidak muncul pada website dan tidak mengarah pada logo yang ada di images. Setelah dieksplorasi ternyata ada kesalahan dalam penggunaan tanda simbol dan peletakannya.

2. Saat menambahkan navbar dan logo ke halaman khusus, posisi navbar sempat berubah dan tidak sesuai dengan halaman lainnya. Logo juga terlihat terlalu kecil dan beberapa menu tidak tersusun dengan rapi. Setelah diperiksa, ternyata terdapat perbedaan penggunaan class antara HTML dan CSS.

3. Selama mengatur tampilan website, beberapa kode CSS ternyata saling memengaruhi sehingga perubahan pada satu bagian bisa membuat bagian lainnya ikut berubah. Hal ini membuat kami harus memeriksa kembali kode CSS dan menyesuaikan pengaturannya agar tampilan setiap halaman tetap konsisten.

<!-- Refleksi setiap anggota -->
# Refleksi Setiap Anggota

- Fania Ozora:
Selama proses pengerjaan tugas membuat website usaha studio foto ini saya pelajari bahwa berkolaborasi dan bekerja sama bisa dilakukan dengan GitHub walaupun bagian yang sulit adalah ketika push yang dilakukan ternyata gagal atau mengalami kesalahan serta mengalami situasi yang bikin bingung seperti link antar halaman rusak setelah nama file diganti, tetapi hal ini diatasi dengan melihat kesalahan mulai dari bagian mana dan memperbaiki nya dengan bantuan teman dan dari bertanya ke internet (Google). Saya belajar bahwa nama file, link, dan class harus selalu konsisten supaya halaman-halaman bisa tampil dengan benar. Saya juga belajar membuat styling kartu paket dengan CSS Grid lagi untuk menyusun elemen dan baris, serta bekerja lewat branch dan pull request supaya pekerjaan kelompok tidak saling menimpa.

- Felix Johnson:
Selama mengerjakan tugas pembuatan website Pixelora Photo Studio, saya mendapatkan pengalaman dan pengetahuan baru dalam menggunakan HTML dan CSS. Saya belajar membuat halaman website, mengatur tampilan, menyusun paket harga fotografi, serta menghubungkan file HTML dengan CSS. Meskipun terdapat beberapa kesulitan, saya berusaha menyelesaikannya secara bertahap. Dari tugas ini, saya menjadi lebih memahami dasar-dasar pembuatan website dan pentingnya kerja sama serta ketelitian dalam menyelesaikan proyek.

- Vellycia Jeslyn :
Selama mengerjakan proyek website ini, saya jadi lebih paham cara membuat website menggunakan HTML dan CSS. Awalnya saya sempat bingung dan beberapa kali mengalami error, terutama saat mengatur tampilan halaman. Tapi dari situ saya belajar bagaimana cara memperbaiki kesalahan dan membuat tampilan website menjadi lebih bagus. Saya juga belajar bekerja sama dengan teman kelompok dan menggunakan GitHub. Menurut saya, proyek ini cukup seru karena saya bisa mencoba hal-hal baru dan mendapatkan pengalaman yang sebelumnya belum saya punya.

- Vincent Daslim :
selama pengerjaan saya mempelajari cara membuat website sederhana menggunakan bahasa pemrogaman HTML dan CSS.Pada awal pembuatan saya sempat bingung bagaimana membuat kode dari hasil ide yang muncul dikepala saya dan juga kadang ada masalah berupa error pada VS code maupun terminal untuk Git, kerja sama tim juga diperlukan untuk proyek ini agar tidak ada salah pemahaman bagi orang yang melanjutkan tugas yang diberikan.Pembelajaran yuang saya dapat adalah cara untuk membuat website umum menggunkan HTML dan CSS dan juga kordinasi yang baik antar rekan akan membawa pekerjaaan menjadi lebih mudah dan tepat.

<!-- Catatan Penggunaan AI -->
# Catatan Penggunaan AI
1. Kami mengggunakan AI untuk merubah warna gambar agar sesuai dengan tema.
2. Saat terjadi error kami bertanya kepada AI apa yang menjadi kendala.