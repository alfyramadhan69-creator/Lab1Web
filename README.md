# Praktikum 1: HTML Dasar

**Nama:** Alfy Ramadhan
**Program Studi:** Teknik Informatika - Universitas Pelita Bangsa
**Mata Kuliah:** Pemrograman Web

## Tujuan
1. Memahami struktur dasar HTML.
2. Memahami tag-tag dasar HTML.
3. Membuat dokumen HTML.

## Langkah-langkah Praktikum

### 1. Struktur Dasar HTML
Membuat file `index.html` dengan struktur dasar HTML5: deklarasi `<!DOCTYPE html>`, elemen `<head>` berisi `<title>`, dan elemen `<body>`.



![Langkah 1](screenshots/1.png)



### 2. Membuat Paragraf
Menambahkan dua paragraf menggunakan tag `<p>`, masing-masing diberi komentar HTML sebagai penanda.



![Langkah 2](screenshots/1.png)



### 3. Menambahkan Judul
Menambahkan heading `<h1>` sebelum paragraf pertama dan `<h2>` sebelum paragraf kedua untuk memberi struktur judul dan subjudul.



![Langkah 3](screenshots/2.png)



### 4. Menyisipkan Gambar
Menyisipkan gambar profil menggunakan tag `<img>` dengan atribut `src`, `width`, `alt`, dan `title`. Gambar disimpan di folder `images/`.



![Langkah 4](screenshots/3.png)



### 5. Mengatur Ukuran Gambar
Mengatur ukuran tampilan gambar dengan mengubah nilai atribut `width` pada tag `<img>`.



![Langkah 5](screenshots/3.1.png)



### 6. Menambahkan Hyperlink
Membuat file `halaman2.html` dan menghubungkannya dengan `index.html` menggunakan tag `<a href="...">` di dalam elemen `<nav>`, termasuk link menuju website eksternal.



![Langkah 6](screenshots/4.png)



### 7. Menambahkan List
Menambahkan `<ul>` untuk daftar keahlian (tanpa urutan) dan `<ol>` untuk daftar target belajar (berurutan).



![Langkah 7](screenshots/5.png)



### 8. Menambahkan Komentar & Menggabungkan Semua Elemen
Menambahkan komentar HTML sebagai penanda tiap bagian kode, lalu menggabungkan seluruh elemen (nav, heading, gambar, paragraf, list) menjadi satu halaman utuh.



![Langkah 8](screenshots/6.png)



---

## Jawaban Pertanyaan

**1. Apa fungsi deklarasi `<!DOCTYPE html>` pada dokumen HTML?**
Untuk memberi tahu browser bahwa dokumen ini menggunakan standar HTML5, sehingga browser bisa merender halaman dengan mode standar (bukan mode "quirks").

**2. Apa perbedaan antara tag, elemen, dan atribut pada HTML?**
Tag adalah penanda pembuka/penutup (`<p>`, `</p>`). Elemen adalah gabungan dari tag pembuka, isi, dan tag penutup (`<p>teks</p>`). Atribut adalah informasi tambahan yang ditulis di dalam tag pembuka (`<img src="foto.jpg">` — `src` adalah atribut).

**3. Apa perbedaan `<p>` dengan `<br>`? Jelaskan penggunaannya.**
`<p>` membuat paragraf baru lengkap dengan jarak/margin di atas dan bawahnya, dipakai untuk memisahkan blok teks. `<br>` hanya memindah ke baris baru tanpa membuat paragraf baru atau margin tambahan, dipakai di dalam satu paragraf yang sama.

**4. Apa fungsi atribut `href` pada tag `<a>`?**
Menentukan URL atau alamat tujuan dari link tersebut, baik ke halaman lain, website eksternal, maupun ke bagian tertentu dalam halaman yang sama (anchor).

**5. Apa perbedaan hyperlink ke halaman internal dengan hyperlink ke website eksternal?**
Hyperlink internal mengarah ke file/halaman dalam proyek yang sama (contoh: `href="halaman2.html"`), sedangkan hyperlink eksternal mengarah ke alamat website di luar proyek menggunakan URL lengkap (contoh: `href="https://www.google.com"`).

**6. Apa fungsi atribut `src` dan `alt` pada tag `<img>`?**
`src` menentukan lokasi/path file gambar yang akan ditampilkan. `alt` menyediakan teks alternatif yang muncul jika gambar gagal dimuat, dan juga membantu aksesibilitas (dibaca oleh screen reader).

**7. Apa perbedaan penggunaan `<ul>` dan `<ol>`?**
`<ul>` (unordered list) menampilkan daftar dengan bullet/tanda titik tanpa urutan tertentu. `<ol>` (ordered list) menampilkan daftar bernomor, dipakai saat urutan item itu penting (misalnya langkah-langkah).

**8. Apa yang terjadi jika path gambar pada atribut `src` salah?**
Gambar tidak akan tampil (broken image), dan browser biasanya menampilkan ikon gambar rusak beserta teks dari atribut `alt` sebagai gantinya.

**9. Mengapa struktur heading `h1` sampai `h6` perlu digunakan secara terstruktur?**
Agar dokumen punya hierarki yang jelas (judul utama → subjudul → sub-subjudul), memudahkan pembaca memahami struktur konten, dan penting untuk SEO serta aksesibilitas (screen reader menavigasi halaman lewat struktur heading).

**10. Apa fungsi komentar `<!-- ... -->` dalam kode HTML?**
Untuk memberi catatan/penjelasan pada kode yang tidak ditampilkan di browser, serta bisa dipakai untuk menonaktifkan sementara bagian kode tanpa menghapusnya (berguna saat debugging).

---

## Struktur Output
