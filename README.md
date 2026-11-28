# Portofolio Desain Grafis

Website portofolio satu halaman (HTML dan CSS). Gambar dekorasi sudah tertanam di `index.html`.

## Bagian
Cover, Profil, Pengalaman & Pendidikan, Layanan, Keahlian & Software, Karya, Proses Desain, Kontak.

## Cara Edit
Di GitHub: buka `index.html`, klik ikon pensil, ubah, lalu **Commit changes**.

| Yang diubah | Cara |
|---|---|
| Teks | Ubah langsung di antara tag. Ganti semua teks dalam [kurung] |
| Nama | Ubah di menu atas dan `<title>` |
| Warna utama | `:root` (warna pendukung ada di CSS masing-masing bagian) |
| Font | Link di `GANTI FONT`, lalu `--font-judul` dan `--font-isi` |
| Menu | `PILIHAN MENU` (biarkan `href` sesuai `id` bagian) |
| Ukuran elemen | Cari nama class, misalnya `.el-mahkota`, ubah `width` |
| Ganti elemen | Unggah gambar, lalu pada tag `img` ganti `data-el="..."` dengan `src="namafile.png"` |
| Hapus elemen | Hapus tag `img`-nya |
| Latar kontak | Ubah `var(--gambar-kontak)` menjadi `url("namafile.jpg")` |
| Latar Keahlian | Hitam grid. Cari `Keahlian: hitam grid` untuk mengubah warnanya |
| Hapus bagian | Hapus dari `<section ...>` sampai `</section>`, beserta link menunya jika ada. Jika menghapus Proses Desain, hapus juga blok `SKRIP LINGKARAN WARNA` sampai `</script>` |

- **Aplikasi ilustrasi:** ubah `ibisPaint X` di bagian Keahlian.
- **Masih saya pelajari:** cari `MASIH SAYA PELAJARI`, lalu ubah isi `<li>`. Kalimat tentang software ada di `class="catatan"`. Gayanya ada di `.belajar`.
- **Foto profil:** di dalam `<div class="foto">`, ganti `data-el="profil"` dengan `src="foto.jpg"`. Bingkainya persegi, jadi gunakan foto persegi.
- **Pengalaman & Pendidikan:** ubah isi `<li>` di dalam `class="waktu"`.
- **Instagram:** sudah mengarah ke akun `juneee.lmao`. LinkedIn dan Behance masih bertanda `#`.
- **Karya:** lihat bagian Karya di bawah.
- **Kontak:** ganti email contoh dan tanda `#` pada media sosial.
- **Teks contoh:** sesuaikan layanan, proses, label sifat, dan software dengan kemampuan Anda.

Tulisan di dalam gambar tidak bisa diedit lewat kode. Jangan ubah blok `DATA GAMBAR ELEMEN` (kode panjang di bagian bawah).

Font dimuat dari Google Fonts, jadi butuh koneksi internet.

## Lingkaran Warna untuk Pengunjung
Di bagian Proses Desain, pengunjung bisa klik atau geser lingkaran warna, lalu memilih: Keduanya, Cover, atau Proses. Perubahan hanya tampil di layar mereka dan hilang saat halaman dimuat ulang. Daftar warna: cari `WARNA LINGKARAN`.

"Game Over" otomatis mengikuti warna yang dipilih, apa pun tombol sasarannya, dan kembali merah saat Reset. Garis putihnya diatur di `.el-gameover.diwarnai`. Jika gambarnya diganti dengan gambar lain, hanya bagian merahnya yang cocok untuk diwarnai. Pewarnaan tidak jalan pada gambar pengganti jika `index.html` dibuka langsung dari komputer (di GitHub Pages jalan jika gambarnya diunggah ke repositori yang sama).

## Animasi
Cari `GLITCH & ANIMASI`. Hapus blok itu untuk mematikan gerakan. Animasi otomatis diam jika perangkat memakai pengaturan kurangi gerakan.

## Posisi dan Ukuran Elemen
- Cari `PENEMPATAN ELEMEN` di `index.html`. Pengaturan HP ada di `@media` di dalam blok itu.
- Ubah `width` untuk ukuran. Untuk memindah elemen ke tempat lain, pindahkan tag `img`-nya di HTML.
- Awan cover: `.el-awan`, angka `margin-top` mengatur seberapa tinggi awan naik.
- "Mari berkarya": `#kontak .cap`. Jaraknya dari judul: `column-gap` pada `.isi-kontak`.
- Setelah mengubah, cek di HP agar tidak menutupi tulisan. Di HP, "Mari berkarya" berada di bawah judul karena layarnya sempit.

## Bingkai Miring, Mahkota, dan Glitch Besar
- Kemiringan foto profil dan kartu Proyek 1–6: cari `BINGKAI & KARTU MIRING`, ubah `rotate` (`0deg` = lurus).
- Mahkota di bingkai foto: `.mahkota-bingkai` (`width` untuk ukuran, `top` dan `left` untuk posisi).
- Glitch besar di cover, Profil, Karya, dan Kontak: cari `GLITCH BESAR DI BELAKANG`. Ukuran untuk tablet dan HP ada di `@media` di bawahnya.
- Saat mengganti foto profil, biarkan tag glitch dan mahkota di sekitarnya.

## Pita Sobek "NEW POST"
Ada di tiga tempat: sebelum Layanan, sebelum Karya (pita silang), dan sebelum Kontak. Pita berjalan otomatis. Klik atau ketuk untuk menyobek, lalu pita tersambung lagi.

- Tulisan: ubah `data-teks="NEW POST"`.
- Warna, tinggi, dan kemiringan: cari `PITA SOBEK`. `--pita` warna, `--teks-pita` warna tulisan, `--tinggi` ukuran.
- Jika mengubah `--miring`, ubah juga `--geser` (kira-kira 0.875vw untuk tiap 1deg) supaya garis batas warna tetap tertutup. Pita silang punya angka sendiri di `.zona-pita.silang` dan `.silang .selotip.depan`.
- Kecepatan: tambahkan `--lama:40s` pada `.zona-pita` (angka lebih besar = lebih pelan).
- Lama sebelum tersambung lagi: `LAMA_SOBEK` pada `SKRIP PITA SOBEK`.
- Hapus: hapus blok `<div class="zona-pita ...">` beserta isinya.
- Pita tidak berjalan jika perangkat memakai pengaturan kurangi gerakan.

## Karya
Semua poster dan gambar Coming Soon sudah ada di dalam `index.html`. File `karya.js` tidak dipakai lagi. Jangan ubah kode panjang `DATA GAMBAR KARYA`.

- **Proyek 1:** judul dan deskripsi ada di `info-utama`. Klik poster untuk memperbesar, lalu pakai tombol panah, tombol keyboard, atau geser di HP.
- **Ganti poster:** unggah gambar baru, lalu ubah `data-karya="..."` menjadi `src="namafile.jpg"`. Ubah `alt` karena dipakai sebagai nama poster.
- **Tambah atau hapus poster:** salin atau hapus satu baris `<button class="poster">`. Sesuaikan angka jumlah poster di deskripsi.
- **Proyek 2–6:** jika karyanya sudah ada, ganti gambar, judul, dan deskripsi, lalu hapus kata `segera` pada `class`.
- **Tampilan:** cari `PROYEK 1 & COMING SOON`.

## GitHub Pages
**Settings → Pages → Deploy from a branch → main, / (root) → Save**

## Hak Pakai
Pastikan Anda punya izin memakai setiap gambar. Logo software adalah merek dagang pemiliknya.
