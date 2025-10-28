# 🧩 Praktikum 6 - Penerapan Bootstrap (Portfolio Website)
### 👩‍💻 Mata Kuliah: Pemrograman Web  
### 🧑‍🏫 Dosen Pengampu: Agung Nugroho, S.KOM., M.KOM  
### 🙋‍♀️ Nama: Nurul Fadilah  
### 🗓️ Tanggal Praktikum: 28 Oktober 2025  

---

## 📘 Tujuan Praktikum
1. Mempelajari penggunaan **Bootstrap Framework** untuk membuat tampilan web yang responsif dan rapi.  
2. Mengimplementasikan **Bootstrap Grid System** untuk mengatur layout halaman.  
3. Menggunakan **komponen Bootstrap** seperti navbar, card, dan form.  
4. Membangun **halaman portfolio sederhana** yang menampilkan data diri dan hasil proyek.

---

## 🧱 Persiapan
1. Buka **Visual Studio Code (VS Code)**.  
2. Buat folder baru bernama **Lab6Web**.  
3. Tambahkan file HTML baru bernama `portfolio.html`.  
4. Hubungkan ke Bootstrap dengan link CDN.  
5. Siapkan folder `images/` untuk menyimpan gambar profil dan gambar proyek.

---

## 💻 Kode Program Lengkap
```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Layout Sederhana</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

<!-- NAVBAR -->
<nav class="navbar navbar-expand-lg navbar-dark bg-primary">
  <div class="container">
    <a class="navbar-brand fw-bold" href="#">Layout Sederhana</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarNav">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item"><a class="nav-link active" href="#">Home</a></li>
        <li class="nav-item"><a class="nav-link" href="#">Artikel</a></li>
        <li class="nav-item"><a class="nav-link" href="#">About</a></li>
        <li class="nav-item"><a class="nav-link" href="#">Kontak</a></li>
      </ul>
    </div>
  </div>
</nav>

<!-- MAIN CONTENT -->
<div class="container my-4">
  <div class="row">
    <!-- Konten Utama -->
    <div class="col-md-8">
      <!-- Hero Section -->
      <div class="mb-4">
        <h1 class="fw-bold">Hello World!</h1>
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum lorem elit, iaculis in nisl volutpat, malesuada tincidunt arcu. Proin in leo fringilla, vestibulum mi porta, faucibus felis.</p>
        <a href="#" class="btn btn-primary">Learn more »</a>
      </div>

      <!-- 3 Kolom Heading -->
      <div class="row text-center mb-4">
        <div class="col-md-4 mb-3">
          <div class="card border-0">
            <div class="mx-auto bg-warning rounded-circle d-flex align-items-center justify-content-center" style="width:120px;height:120px;">
              <span class="text-white fw-bold">120×120</span>
            </div>
            <div class="card-body">
              <h5 class="card-title">Heading</h5>
              <p class="card-text">Donec sed odio dui. Etiam porta sem malesuada magna mollis euismod.</p>
              <a href="#" class="btn btn-outline-secondary btn-sm">View detail</a>
            </div>
          </div>
        </div>

        <div class="col-md-4 mb-3">
          <div class="card border-0">
            <div class="mx-auto bg-primary rounded-circle d-flex align-items-center justify-content-center" style="width:120px;height:120px;">
              <span class="text-white fw-bold">120×120</span>
            </div>
            <div class="card-body">
              <h5 class="card-title">Heading</h5>
              <p class="card-text">Donec sed odio dui. Etiam porta sem malesuada magna mollis euismod.</p>
              <a href="#" class="btn btn-outline-secondary btn-sm">View detail</a>
            </div>
          </div>
        </div>

        <div class="col-md-4 mb-3">
          <div class="card border-0">
            <div class="mx-auto bg-info rounded-circle d-flex align-items-center justify-content-center" style="width:120px;height:120px;">
              <span class="text-white fw-bold">120×120</span>
            </div>
            <div class="card-body">
              <h5 class="card-title">Heading</h5>
              <p class="card-text">Donec sed odio dui. Etiam porta sem malesuada magna mollis euismod.</p>
              <a href="#" class="btn btn-outline-secondary btn-sm">View detail</a>
            </div>
          </div>
        </div>
      </div>

      <!-- Featurette 1 -->
      <div class="row align-items-center mb-4">
        <div class="col-md-3">
          <div class="bg-success text-white d-flex align-items-center justify-content-center" style="width:150px;height:150px;">
            150×150
          </div>
        </div>
        <div class="col-md-9">
          <h4><b>First featurette heading.</b></h4>
          <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum lorem elit, iaculis in nisl volutpat, malesuada tincidunt arcu. Integer pharetra est nunc, nec pretium nunc pretium ac.</p>
        </div>
      </div>

      <!-- Featurette 2 -->
      <div class="row align-items-center mb-4">
        <div class="col-md-9">
          <h4><b>First featurette heading.</b></h4>
          <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum lorem elit, iaculis in nisl volutpat, malesuada tincidunt arcu. Integer pharetra est nunc, nec pretium nunc pretium ac.</p>
        </div>
        <div class="col-md-3">
          <div class="bg-success text-white d-flex align-items-center justify-content-center" style="width:150px;height:150px;">
            150×150
          </div>
        </div>
      </div>
    </div>

    <!-- SIDEBAR -->
    <div class="col-md-4">
      <div class="card mb-4">
        <div class="card-header bg-primary text-white fw-bold">Widget Header</div>
        <ul class="list-group list-group-flush">
          <li class="list-group-item"><a href="#">Widget Link</a></li>
          <li class="list-group-item"><a href="#">Widget Link</a></li>
          <li class="list-group-item"><a href="#">Widget Link</a></li>
          <li class="list-group-item"><a href="#">Widget Link</a></li>
          <li class="list-group-item"><a href="#">Widget Link</a></li>
        </ul>
      </div>

      <div class="card">
        <div class="card-header bg-primary text-white fw-bold">Widget Text</div>
        <div class="card-body">
          <p>Vestibulum lorem elit, iaculis in nisl volutpat, malesuada tincidunt arcu. Proin in leo fringilla, vestibulum mi porta, faucibus felis. Integer pharetra est nunc, nec pretium nunc pretium ac.</p>
        </div>
      </div>
    </div>
  </div>
</div>

<footer class="text-center py-3 bg-light border-top">
  <p class="mb-0 text-muted">© 2025 Layout Sederhana</p>
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

## Hasil
<img width="1364" height="719" alt="index png" src="https://github.com/user-attachments/assets/2d843e34-3f5d-47d5-980b-37d743792200" />

## Penjelasan
Kode di atas membentuk layout web sederhana dan responsif menggunakan komponen dasar Bootstrap:

Navbar di atas

Konten utama (hero, card, featurette)

Sidebar

Footer

Struktur ini umum digunakan untuk blog, portal berita, atau halaman profil yang rapi dan mudah dikembangkan.

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Form Input Data</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

  <!-- Navbar -->
  <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
    <div class="container">
      <a class="navbar-brand fw-bold" href="index.html">My Website</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link" href="index.html">Home</a></li>
          <li class="nav-item"><a class="nav-link active" href="form.html">Form</a></li>
          <li class="nav-item"><a class="nav-link" href="portfolio.html">Portfolio</a></li>
        </ul>
      </div>
    </div>
  </nav>

  <!-- Form Section -->
  <div class="container my-5">
    <div class="card shadow-sm">
      <div class="card-body">
        <h3 class="mb-4 fw-semibold text-center">Form Input Data</h3>

        <form>
          <!-- Nama -->
          <div class="mb-3">
            <label for="nama" class="form-label">Nama Lengkap</label>
            <input type="text" class="form-control" id="nama" placeholder="Masukkan nama Anda">
          </div>

          <!-- Email -->
          <div class="mb-3">
            <label for="email" class="form-label">Email</label>
            <input type="email" class="form-control" id="email" placeholder="Masukkan email Anda">
          </div>

          <!-- Jenis Kelamin -->
          <div class="mb-3">
            <label class="form-label d-block">Jenis Kelamin</label>
            <div class="form-check form-check-inline">
              <input class="form-check-input" type="radio" name="gender" id="laki" value="Laki-laki">
              <label class="form-check-label" for="laki">Laki-laki</label>
            </div>
            <div class="form-check form-check-inline">
              <input class="form-check-input" type="radio" name="gender" id="perempuan" value="Perempuan">
              <label class="form-check-label" for="perempuan">Perempuan</label>
            </div>
          </div>

          <!-- Program Studi -->
          <div class="mb-3">
            <label for="prodi" class="form-label">Program Studi</label>
            <select id="prodi" class="form-select">
              <option selected>Pilih Program Studi...</option>
              <option value="TI">Teknik Informatika</option>
              <option value="SI">Sistem Informasi</option>
              <option value="MI">Manajemen Informatika</option>
              <option value="DKV">Desain Komunikasi Visual</option>
              <option value="RPL">Rekayasa Perangkat Lunak</option>
            </select>
          </div>

          <!-- Alamat -->
          <div class="mb-3">
            <label for="alamat" class="form-label">Alamat</label>
            <textarea class="form-control" id="alamat" rows="3" placeholder="Masukkan alamat lengkap Anda"></textarea>
          </div>

          <!-- Pesan -->
          <div class="mb-3">
            <label for="pesan" class="form-label">Pesan</label>
            <textarea class="form-control" id="pesan" rows="3" placeholder="Masukkan pesan Anda"></textarea>
          </div>

          <!-- Tombol -->
          <div class="text-center">
            <button type="submit" class="btn btn-primary px-4">Kirim</button>
            <button type="reset" class="btn btn-secondary px-4 ms-2">Reset</button>
          </div>
        </form>
      </div>
    </div>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

## Hasil
<img width="1365" height="725" alt="form png" src="https://github.com/user-attachments/assets/d3ab6868-b062-4a2f-b3a8-229d299eeeba" />

## Penjelasan
Form ini berfungsi sebagai halaman pengumpulan data pengguna dengan tampilan profesional.
Semua komponen bekerja otomatis berkat Bootstrap, tanpa perlu CSS tambahan.
 Fungsi utama halaman:

Menyediakan input identitas pengguna.

Mengatur tampilan form secara responsif dan elegan.

Dapat dikembangkan lebih lanjut dengan PHP atau JavaScript untuk menyimpan data.

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Portfolio Saya</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

<!-- Navbar -->
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
  <div class="container">
    <a class="navbar-brand fw-bold" href="#">Portfolio Saya</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navMenu">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navMenu">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item"><a class="nav-link active" href="#tentang">Tentang</a></li>
        <li class="nav-item"><a class="nav-link" href="#portfolio">Proyek</a></li>
      </ul>
    </div>
  </div>
</nav>

<!-- Tentang Saya -->
<section id="tentang" class="py-5">
  <div class="container">
    <div class="row align-items-center">
      
      <!-- Foto Profil -->
      <div class="col-md-4 text-center">
        <!-- Ganti link foto di bawah ini dengan file kamu sendiri -->
        <img src="foto profil.jpg" alt="Foto Profil Nurul Fadilah" class="img-fluid rounded-circle shadow mb-3" width="250" height="250">
        <h4 class="fw-semibold mt-2">Nurul Fadilah</h4>
      </div>

      <!-- Deskripsi -->
      <div class="col-md-8">
        <h2 class="fw-bold mb-3">Tentang Saya</h2>
        <p class="lead">Saya adalah mahasiswa yang tertarik pada pengembangan web dan sistem basis data. 
          Saya suka membangun aplikasi yang bermanfaat dan mudah digunakan, terutama menggunakan 
          <strong>HTML, CSS, Bootstrap, PHP, dan MariaDB</strong>.</p>
        <p>Selain itu, saya senang belajar teknologi baru dan terus mengembangkan kemampuan saya dalam dunia pemrograman modern.</p>
      </div>
    </div>
  </div>
</section>

<!-- Portfolio -->
<section id="portfolio" class="py-5 bg-light">
  <div class="container">
    <h3 class="text-center fw-bold mb-4">Portfolio Saya</h3>
    <div class="row">

      <!-- Proyek 1 -->
      <div class="col-md-4 mb-3">
        <div class="card h-100 shadow-sm">
          <img src="minimarket.png.png" class="card-img-top" alt="Proyek 1">
          <div class="card-body">
            <h5 class="card-title">Proyek 1</h5>
            <p class="card-text">Aplikasi manajemen data mini market menggunakan MariaDB dan PHP.</p>
          </div>
        </div>
      </div>

      <!-- Proyek 2 -->
      <div class="col-md-4 mb-3">
        <div class="card h-100 shadow-sm">
          <img src="rak buku.png.png" class="card-img-top" alt="Proyek 2">
          <div class="card-body">
            <h5 class="card-title">Proyek 2</h5>
            <p class="card-text">Website katalog buku dengan fitur pencarian dan rating pembaca.</p>
          </div>
        </div>
      </div>

      <!-- Proyek 3 -->
      <div class="col-md-4 mb-3">
        <div class="card h-100 shadow-sm">
          <img src="hotel.png.png" class="card-img-top" alt="Proyek 3">
          <div class="card-body">
            <h5 class="card-title">Proyek 3</h5>
            <p class="card-text">Sistem informasi reservasi hotel berbasis web dengan pembayaran online.</p>
          </div>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- Footer -->
<footer class="bg-dark text-white text-center py-3">
  <p class="mb-0">&copy; 2025 Nurul Fadilah | All Rights Reserved</p>
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

## Hasil
<img width="1365" height="718" alt="portofolio png" src="https://github.com/user-attachments/assets/8d3075c6-09c7-46f6-b9e9-6ece3fccdc21"
/>

## Penjelasan
Halaman ini adalah website portofolio pribadi yang dibuat menggunakan HTML dan Bootstrap 5 agar tampil modern dan responsif di berbagai perangkat.

Bagian-bagian utamanya terdiri dari:

Navbar (navigasi atas) – berisi menu menuju bagian Tentang Saya dan Portfolio.

Tentang Saya – menampilkan foto profil, nama lengkap, serta deskripsi singkat tentang diri dan keahlian pembuat (seperti HTML, CSS, PHP, dan MariaDB).

Portfolio – menampilkan tiga contoh proyek dalam bentuk kartu dengan gambar dan keterangan masing-masing proyek (aplikasi mini market, katalog buku, dan sistem reservasi hotel).

Footer – bagian bawah halaman berisi hak cipta dan identitas pembuat web.

Bootstrap – digunakan untuk mengatur tampilan agar rapi tanpa perlu CSS tambahan.

Secara keseluruhan, fungsi halaman ini adalah menampilkan identitas, kemampuan, dan hasil karya pembuat web dalam format yang profesional dan menarik.



