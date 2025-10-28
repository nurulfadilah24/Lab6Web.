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
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Portfolio Saya - Nurul Fadilah</title>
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
        <li class="nav-item"><a class="nav-link" href="#tentang">Tentang</a></li>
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
        <img src="images/foto-profil.jpg" alt="Foto Nurul Fadilah" class="img-fluid rounded-3 shadow-lg mb-3">
      </div>

      <!-- Deskripsi -->
      <div class="col-md-8">
        <h2 class="fw-bold">Nurul Fadilah</h2>
        <p class="text-muted">Mahasiswa aktif yang memiliki minat besar dalam pengembangan web, desain antarmuka, dan sistem basis data. Saya suka membangun aplikasi yang bermanfaat, modern, dan mudah digunakan oleh banyak orang.</p>
        <p><strong>Jenis Kelamin:</strong> Perempuan</p>
        <p><strong>Program Studi:</strong> Informatika</p>
        <p><strong>Alamat:</strong> Bandung, Jawa Barat</p>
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
      <div class="col-md-4 mb-4">
        <div class="card h-100 shadow-sm">
          <img src="images/mini-market.jpg" class="card-img-top" alt="Proyek Mini Market">
          <div class="card-body">
            <h5 class="card-title">🛒 Proyek 1 - Sistem Mini Market</h5>
            <p class="card-text">Aplikasi manajemen data mini market menggunakan MariaDB dan PHP dengan fitur laporan transaksi dan stok barang.</p>
          </div>
        </div>
      </div>

      <!-- Proyek 2 -->
      <div class="col-md-4 mb-4">
        <div class="card h-100 shadow-sm">
          <img src="images/rak-buku.jpg" class="card-img-top" alt="Proyek Rak Buku">
          <div class="card-body">
            <h5 class="card-title">📚 Proyek 2 - Sistem Katalog Buku</h5>
            <p class="card-text">Website katalog buku dengan fitur pencarian, rating pembaca, dan sistem rekomendasi berbasis kategori.</p>
          </div>
        </div>
      </div>

      <!-- Proyek 3 -->
      <div class="col-md-4 mb-4">
        <div class="card h-100 shadow-sm">
          <img src="images/hotel.jpg" class="card-img-top" alt="Proyek Hotel Modern">
          <div class="card-body">
            <h5 class="card-title">🏨 Proyek 3 - Reservasi Hotel Modern</h5>
            <p class="card-text">Sistem informasi reservasi hotel berbasis web dengan integrasi pembayaran online dan dashboard admin.</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- Footer -->
<footer class="text-center bg-dark text-white py-3">
  <p class="mb-0">© 2025 Nurul Fadilah. Dibuat dengan 💙 menggunakan Bootstrap 5.</p>
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
