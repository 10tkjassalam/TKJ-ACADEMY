# pembelajaran TKJ
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="TKJ ACADEMY - Pusat pembelajaran Teknik Komputer dan Jaringan">
<title>TKJ ACADEMY | Belajar Teknik Komputer dan Jaringan</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800&family=Open+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>
:root {
  --blue: #0756a5;
  --dark-blue: #06366c;
  --orange: #f28c28;
  --dark: #202a35;
  --gray: #687586;
  --light: #f4f6f9;
  --white: #ffffff;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: 'Open Sans', sans-serif;
  color: var(--dark);
  background: var(--white);
  line-height: 1.7;
}

a {
  text-decoration: none;
  color: inherit;
}

img {
  max-width: 100%;
  display: block;
}

.container {
  width: min(1180px, 92%);
  margin: auto;
}

/* TOP BAR */

.topbar {
  background: #101820;
  color: white;
  font-size: 12px;
}

.topbar-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  min-height: 38px;
  gap: 15px;
}

.topbar-links {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

.topbar a:hover {
  color: var(--orange);
}

.pmb-button {
  background: var(--orange);
  color: white;
  padding: 7px 16px;
  font-weight: 700;
}

/* HEADER */

.header {
  background: white;
  border-bottom: 1px solid #e8edf2;
}

.header-inner {
  min-height: 112px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 14px;
}

.brand img {
  width: 75px;
  height: 75px;
  object-fit: contain;
}

.brand-name h1 {
  font-family: 'Montserrat', sans-serif;
  font-size: 23px;
  font-weight: 800;
  color: var(--blue);
  line-height: 1.2;
}

.brand-name p {
  color: #788493;
  font-size: 11px;
  letter-spacing: 1.5px;
  font-weight: 700;
}

.header-tools {
  display: flex;
  align-items: center;
  gap: 20px;
}

.search-button,
.menu-button {
  border: none;
  background: none;
  font-size: 25px;
  cursor: pointer;
  color: var(--dark);
}

/* NAVIGATION */

.navbar {
  background: var(--blue);
  color: white;
}

.nav-inner {
  display: flex;
  align-items: center;
  gap: 28px;
  min-height: 52px;
  flex-wrap: wrap;
}

.nav-inner a {
  font-size: 13px;
  font-weight: 700;
  padding: 15px 0;
  transition: .2s;
}

.nav-inner a:hover {
  color: #ffd49f;
}

/* SEARCH */

.search-panel {
  display: none;
  background: #eef3f8;
  padding: 15px 0;
}

.search-panel.active {
  display: block;
}

.search-panel input {
  width: 100%;
  padding: 13px;
  border: 1px solid #d7dfe8;
  border-radius: 4px;
  font-size: 14px;
}

/* HERO */

.hero {
  background: linear-gradient(110deg, #06417f, #0875bd 70%, #f28c28);
  color: white;
  padding: 58px 0;
  position: relative;
  overflow: hidden;
}

.hero-content {
  position: relative;
  z-index: 2;
  max-width: 850px;
}

.hero-label {
  display: inline-block;
  background: rgba(255,255,255,.15);
  border: 1px solid rgba(255,255,255,.35);
  padding: 6px 14px;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 1.5px;
  margin-bottom: 17px;
}

.hero h2 {
  font-family: 'Montserrat', sans-serif;
  font-size: clamp(28px, 5vw, 46px);
  line-height: 1.25;
  margin-bottom: 15px;
}

.hero p {
  max-width: 700px;
  font-size: 15px;
  color: #e6f1ff;
}

.hero-decoration {
  position: absolute;
  right: -50px;
  top: -100px;
  width: 350px;
  height: 350px;
  border: 45px solid rgba(255,255,255,.08);
  border-radius: 50%;
}

/* BREADCRUMB */

.breadcrumb {
  background: #f4f6f8;
  border-bottom: 1px solid #e7ebef;
  padding: 13px 0;
  font-size: 12px;
  color: #788493;
}

.breadcrumb a {
  color: var(--blue);
  font-weight: 700;
}

/* CONTENT */

.page-content {
  padding: 45px 0 65px;
}

.content-layout {
  display: grid;
  grid-template-columns: minmax(0, 2fr) minmax(260px, .9fr);
  gap: 38px;
}

.article-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 17px;
  font-size: 12px;
  color: var(--gray);
  margin-bottom: 20px;
}

.article-title {
  font-family: 'Montserrat', sans-serif;
  font-size: clamp(25px, 4vw, 34px);
  line-height: 1.35;
  margin-bottom: 20px;
  color: #1d2c3d;
}

.article-intro {
  font-size: 15px;
  color: #526171;
  margin-bottom: 25px;
}
  /* ==============================
   BAGIAN 2/5 - STYLE LANJUTAN
================================ */

/* ISI ARTIKEL */
.article-body {
    color: #394655;
    font-size: 15px;
    line-height: 1.9;
}

.article-body p {
    margin-bottom: 18px;
}

.article-body h2 {
    color: var(--dark-blue);
    font-size: 25px;
    margin: 35px 0 15px;
    line-height: 1.4;
    border-left: 5px solid var(--orange);
    padding-left: 14px;
}

.article-body h3 {
    color: var(--blue);
    font-size: 20px;
    margin: 25px 0 12px;
}

.article-body ul,
.article-body ol {
    margin: 15px 0 20px 25px;
}

.article-body li {
    margin-bottom: 9px;
}

.article-body strong {
    color: #183b60;
}

.article-image {
    width: 100%;
    height: auto;
    max-height: 430px;
    object-fit: cover;
    border-radius: 5px;
    margin: 15px 0 22px;
}

.image-caption {
    color: #8993a0;
    font-size: 12px;
    text-align: center;
    margin-top: -15px;
    margin-bottom: 22px;
}

.info-box {
    background: #eef6ff;
    border-left: 4px solid var(--blue);
    padding: 18px 20px;
    margin: 22px 0;
    border-radius: 4px;
}

.warning-box {
    background: #fff5e9;
    border-left: 4px solid var(--orange);
    padding: 18px 20px;
    margin: 22px 0;
    border-radius: 4px;
}

.article-body pre {
    background: #172333;
    color: #e8f1ff;
    padding: 20px;
    border-radius: 6px;
    overflow-x: auto;
    margin: 20px 0;
    font-size: 13px;
    line-height: 1.7;
}

.article-body code {
    font-family: Consolas, monospace;
}

.article-body table {
    width: 100%;
    border-collapse: collapse;
    margin: 22px 0;
    font-size: 14px;
}

.article-body th,
.article-body td {
    border: 1px solid #dce3eb;
    padding: 12px;
    text-align: left;
}

.article-body th {
    background: var(--blue);
    color: white;
}

.article-body tr:nth-child(even) {
    background: #f5f8fb;
}

/* SIDEBAR */
.sidebar {
    min-width: 0;
}

.sidebar-widget {
    background: white;
    border: 1px solid #e8edf2;
    margin-bottom: 25px;
    padding: 20px;
}

.widget-title {
    font-size: 18px;
    color: var(--dark-blue);
    font-weight: 700;
    padding-bottom: 13px;
    margin-bottom: 17px;
    border-bottom: 2px solid var(--orange);
}

.sidebar-post {
    display: flex;
    gap: 13px;
    margin-bottom: 17px;
    align-items: flex-start;
}

.sidebar-post img {
    width: 85px;
    height: 70px;
    object-fit: cover;
    border-radius: 4px;
    flex-shrink: 0;
}

.sidebar-post a {
    color: #26394d;
    text-decoration: none;
    font-size: 13px;
    font-weight: 700;
    line-height: 1.5;
}

.sidebar-post a:hover {
    color: var(--orange);
}

.sidebar-post small {
    display: block;
    color: #929ba6;
    font-size: 11px;
    margin-top: 5px;
}

/* KARTU MATERI */
.related-section {
    margin-top: 55px;
    padding-top: 30px;
    border-top: 1px solid #e6eaf0;
}

.section-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 25px;
    gap: 15px;
}

.section-heading h2 {
    color: var(--dark-blue);
    font-size: 24px;
}

.section-heading span {
    color: var(--orange);
    font-size: 13px;
    font-weight: 700;
}

.related-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
}

.related-card {
    background: white;
    border: 1px solid #e8edf2;
    border-radius: 5px;
    overflow: hidden;
    transition: .25s;
}

.related-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 22px rgba(0,0,0,.09);
}

.related-card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    display: block;
}

.related-card-content {
    padding: 17px;
}

.related-card-content small {
    color: var(--orange);
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
}

.related-card-content h3 {
    font-size: 16px;
    line-height: 1.5;
    margin: 9px 0;
    color: var(--dark-blue);
}

.related-card-content p {
    color: #758191;
    font-size: 13px;
    line-height: 1.7;
}

.read-more {
    display: inline-block;
    margin-top: 12px;
    color: var(--blue);
    font-size: 13px;
    font-weight: 700;
    text-decoration: none;
}

/* FOOTER */
.site-footer {
    margin-top: 60px;
    background: #102b49;
    color: #d8e3ef;
}

.footer-main {
    display: grid;
    grid-template-columns: 1.5fr 1fr 1fr;
    gap: 35px;
    padding-top: 45px;
    padding-bottom: 40px;
}

.footer-column h3 {
    color: white;
    font-size: 17px;
    margin-bottom: 17px;
}

.footer-column p {
    color: #b8c7d8;
    font-size: 13px;
    line-height: 1.8;
}

.footer-column a {
    display: block;
    color: #b8c7d8;
    font-size: 13px;
    text-decoration: none;
    margin-bottom: 11px;
}

.footer-column a:hover {
    color: var(--orange);
}

.footer-bottom {
    background: #0b2037;
    padding: 17px;
    text-align: center;
    font-size: 12px;
    color: #a9bacd;
}

/* TOMBOL KEMBALI KE ATAS */
.back-top {
    position: fixed;
    right: 20px;
    bottom: 20px;
    width: 42px;
    height: 42px;
    border: none;
    border-radius: 4px;
    background: var(--orange);
    color: white;
    font-size: 20px;
    cursor: pointer;
    z-index: 100;
}

/* RESPONSIVE HP */
@media (max-width: 900px) {
    .content-layout {
        grid-template-columns: 1fr;
    }

    .sidebar {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 15px;
    }

    .related-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .footer-main {
        grid-template-columns: 1fr 1fr;
    }
}

@media (max-width: 600px) {
    .container {
        width: 92%;
    }

    .topbar {
        display: none;
    }

    .header-inner {
        min-height: 75px;
    }

    .logo-area h1 {
        font-size: 20px;
    }

    .logo-area p {
        font-size: 10px;
    }

    .nav-menu {
        display: none;
        flex-direction: column;
        align-items: stretch;
    }

    .nav-menu.active {
        display: flex;
    }

    .nav-menu a {
        padding: 13px 5px;
        border-top: 1px solid #edf0f4;
    }

    .menu-toggle {
        display: block;
    }

    .hero {
        padding: 40px 0;
    }

    .hero h1 {
        font-size: 25px;
    }

    .content-layout {
        display: block;
    }

    .article-title {
        font-size: 25px;
    }

    .article-body h2 {
        font-size: 21px;
    }

    .sidebar {
        display: block;
        margin-top: 35px;
    }

    .related-grid {
        grid-template-columns: 1fr;
    }

    .related-card img {
        height: 200px;
    }

    .footer-main {
        grid-template-columns: 1fr;
        gap: 25px;
    }
}
</style>
</head>
<!-- =================================
     BAGIAN 3/5 - HEADER DAN STRUKTUR
================================== -->

<body>

<!-- TOP BAR -->
<div class="topbar">
    <div class="container topbar-inner">
        <div class="topbar-left">
            <span>TKJ ACADEMY</span>
            <span>•</span>
            <span>Media Pembelajaran Teknik Komputer dan Jaringan</span>
        </div>
        <div class="topbar-right">
            <a href="#materi">Materi</a>
            <a href="#latihan">Latihan</a>
            <a href="#tentang">Tentang</a>
        </div>
    </div>
</div>

<!-- HEADER -->
<header class="site-header">
    <div class="container header-inner">

        <div class="logo-area">
            <div class="logo-mark">TKJ</div>
            <div>
                <h1>TKJ ACADEMY</h1>
                <p>TECHNOLOGY • NETWORK • LEARNING</p>
            </div>
        </div>

        <div class="header-tools">
            <button class="search-toggle" onclick="toggleSearch()" aria-label="Buka pencarian">
                🔍
            </button>

            <button class="menu-toggle" onclick="toggleMenu()" aria-label="Buka menu">
                ☰
            </button>
        </div>
    </div>

    <div class="container search-area" id="searchArea">
        <input
            type="search"
            id="searchInput"
            placeholder="Cari materi TKJ..."
            oninput="searchMaterial()"
        >
        <div id="searchResults"></div>
    </div>
</header>

<!-- NAVIGASI -->
<nav class="main-navigation">
    <div class="container">
        <div class="nav-menu" id="navMenu">
            <a href="#beranda">BERANDA</a>
            <a href="#materi">MATERI TKJ</a>
            <a href="#jaringan">JARINGAN</a>
            <a href="#hardware">HARDWARE</a>
            <a href="#software">SOFTWARE</a>
            <a href="#keamanan">CYBER SECURITY</a>
            <a href="#latihan">LATIHAN</a>
        </div>
    </div>
</nav>

<!-- BANNER JUDUL -->
<section class="hero" id="beranda">
    <div class="container">
        <div class="hero-content">
            <span class="hero-label">PUSAT PEMBELAJARAN TKJ</span>
            <h1>Belajar Teknik Komputer dan Jaringan</h1>
            <p>
                Mengenal dunia komputer, jaringan, server, sistem operasi,
                pemrograman web, dan keamanan jaringan melalui materi
                pembelajaran yang terstruktur.
            </p>
        </div>
    </div>
</section>

<!-- BREADCRUMB -->
<div class="container breadcrumb">
    <a href="#beranda">Beranda</a>
    <span>›</span>
    <a href="#materi">Materi Pembelajaran</a>
    <span>›</span>
    <strong>Teknik Komputer dan Jaringan</strong>
</div>

<!-- KONTEN UTAMA -->
<main class="container content-layout">

    <!-- KOLOM ARTIKEL -->
    <article class="main-article">

        <div class="article-meta">
            <span>📚 MATERI PEMBELAJARAN</span>
            <span>•</span>
            <span>TKJ ACADEMY</span>
        </div>

        <h1 class="article-title">
            Panduan Lengkap Teknik Komputer dan Jaringan untuk Siswa SMK
        </h1>

        <div class="article-info">
            <span>📅 Materi Pembelajaran</span>
            <span>👨‍💻 Bidang TKJ</span>
            <span>⏱️ Panduan Belajar</span>
        </div>

        <p class="article-intro">
            Teknik Komputer dan Jaringan merupakan bidang keahlian yang
            mempelajari komputer, perangkat keras, perangkat lunak,
            jaringan komputer, administrasi server, serta teknologi
            informasi yang digunakan dalam kehidupan sehari-hari.
        </p>

        <img
            class="article-image"
            src="https://smkiassalamjambewangi.wordpress.com/wp-content/uploads/2021/02/img20201223065707.jpg"
            alt="Ilustrasi pembelajaran komputer dan jaringan"
            onerror="this.style.display='none'"
        >

        <div class="article-body">

            <div class="info-box">
                <strong>Tujuan pembelajaran:</strong>
                Setelah mempelajari materi ini, siswa diharapkan memahami
                dasar komputer, mampu mengenali perangkat jaringan,
                memahami konsep IP Address, dan melakukan praktik jaringan
                sederhana secara aman.
            </div>

            <!-- PENGANTAR -->
            <h2 id="materi">1. Mengenal Teknik Komputer dan Jaringan</h2>

            <p>
                Teknik Komputer dan Jaringan atau TKJ adalah salah satu
                kompetensi keahlian di Sekolah Menengah Kejuruan (SMK).
                Bidang ini berhubungan dengan teknologi komputer dan
                komunikasi data.
            </p>

            <p>
                Dalam pembelajaran TKJ, siswa tidak hanya mempelajari
                teori. Siswa juga melakukan praktik seperti merakit
                komputer, memasang sistem operasi, membuat kabel jaringan,
                mengatur alamat IP, dan melakukan konfigurasi perangkat
                jaringan.
            </p>

            <h3>Tujuan mempelajari TKJ</h3>

            <ul>
                <li>Memahami komponen dan cara kerja komputer.</li>
                <li>Mengenal perangkat jaringan dan fungsinya.</li>
                <li>Memahami konsep komunikasi data.</li>
                <li>Mempelajari konfigurasi jaringan komputer.</li>
                <li>Mengenal sistem operasi Windows dan Linux.</li>
                <li>Memahami dasar administrasi server.</li>
                <li>Mempelajari dasar pembuatan website.</li>
                <li>Memahami keamanan sistem dan jaringan.</li>
            </ul>

            <h2>2. Pengertian Komputer</h2>

            <p>
                Komputer merupakan perangkat elektronik yang menerima
                data, memproses data berdasarkan instruksi, menyimpan
                informasi, dan menghasilkan keluaran berupa informasi
                yang dapat digunakan oleh manusia.
            </p>

            <h3>Empat proses utama komputer</h3>

            <ol>
                <li><strong>Input:</strong> proses memasukkan data.</li>
                <li><strong>Processing:</strong> proses pengolahan data.</li>
                <li><strong>Output:</strong> proses menampilkan hasil.</li>
                <li><strong>Storage:</strong> proses menyimpan data.</li>
            </ol>

            <h3>Contoh perangkat input</h3>

            <ul>
                <li>Keyboard.</li>
                <li>Mouse.</li>
                <li>Scanner.</li>
                <li>Microphone.</li>
                <li>Webcam.</li>
            </ul>

            <h3>Contoh perangkat output</h3>

            <ul>
                <li>Monitor.</li>
                <li>Printer.</li>
                <li>Speaker.</li>
                <li>Projector.</li>
            </ul>

            <div class="info-box">
                <strong>Catatan TKJ:</strong>
                Input, processing, output, dan storage merupakan konsep
                dasar yang penting untuk memahami bagaimana sebuah
                komputer bekerja.
            </div>

            <h2>3. Komponen Utama Komputer</h2>

            <p>
                Komputer tersusun dari berbagai komponen yang bekerja
                bersama. Setiap komponen memiliki tugas masing-masing
                agar sistem dapat berjalan dengan baik.
            </p>

            <h3>Komponen penting komputer</h3>

            <ul>
                <li><strong>Processor (CPU):</strong> menjalankan instruksi dan mengolah data.</li>
                <li><strong>Motherboard:</strong> papan utama penghubung komponen.</li>
                <li><strong>RAM:</strong> menyimpan data sementara saat komputer bekerja.</li>
                <li><strong>Storage:</strong> menyimpan sistem operasi dan file.</li>
                <li><strong>Power Supply:</strong> menyediakan daya listrik untuk komponen.</li>
                <li><strong>GPU:</strong> membantu pemrosesan grafis.</li>
                <li><strong>Cooling System:</strong> membantu menjaga suhu komponen.</li>
            </ul>

            <h3>Perbedaan RAM dan Storage</h3>

            <table>
                <tr>
                    <th>RAM</th>
                    <th>Storage</th>
                </tr>
                <tr>
                    <td>Penyimpanan sementara</td>
                    <td>Penyimpanan jangka panjang</td>
                </tr>
                <tr>
                    <td>Data hilang saat daya mati</td>
                    <td>Data tetap tersimpan saat daya mati</td>
                </tr>
                <tr>
                    <td>Mendukung proses aplikasi</td>
                    <td>Menyimpan aplikasi dan file</td>
                </tr>
            </table>

            <h2 id="jaringan">4. Dasar Jaringan Komputer</h2>

            <p>
                Jaringan komputer adalah hubungan antara dua atau lebih
                perangkat yang memungkinkan pertukaran data dan
                penggunaan sumber daya secara bersama-sama.
            </p>

            <p>
                Contohnya adalah komputer di laboratorium sekolah yang
                terhubung ke jaringan lokal sehingga dapat saling
                berkomunikasi dan menggunakan printer bersama.
            </p>

            <h3>Manfaat jaringan komputer</h3>

            <ul>
                <li>Mempermudah pertukaran file.</li>
                <li>Berbagi koneksi internet.</li>
                <li>Berbagi perangkat seperti printer.</li>
                <li>Mendukung komunikasi antarperangkat.</li>
                <li>Mempermudah pengelolaan data.</li>
            </ul>

            <h3>Jenis jaringan berdasarkan jangkauan</h3>

            <table>
                <tr>
                    <th>Jenis</th>
                    <th>Pengertian</th>
                    <th>Contoh</th>
                </tr>
                <tr>
                    <td>PAN</td>
                    <td>Jaringan area pribadi.</td>
                    <td>Bluetooth HP.</td>
                </tr>
                <tr>
                    <td>LAN</td>
                    <td>Jaringan area lokal.</td>
                    <td>Jaringan lab sekolah.</td>
                </tr>
                <tr>
                    <td>MAN</td>
                    <td>Jaringan dalam wilayah metropolitan.</td>
                    <td>Jaringan antarkantor dalam kota.</td>
                </tr>
                <tr>
                    <td>WAN</td>
                    <td>Jaringan area luas.</td>
                    <td>Internet.</td>
                </tr>
            </table>

        </div>
        <!-- =================================
     BAGIAN 4/5 - MATERI LANJUTAN
================================== -->

            <!-- PERANGKAT JARINGAN -->
            <h2>5. Perangkat Jaringan Komputer</h2>

            <p>
                Perangkat jaringan merupakan komponen yang digunakan
                untuk menghubungkan komputer dengan perangkat lainnya.
                Setiap perangkat memiliki fungsi yang berbeda.
            </p>

            <h3>Jenis perangkat jaringan</h3>

            <ul>
                <li><strong>Router:</strong> menghubungkan jaringan yang berbeda dan menentukan jalur paket data.</li>
                <li><strong>Switch:</strong> menghubungkan beberapa perangkat dalam jaringan LAN.</li>
                <li><strong>Hub:</strong> mengirimkan data ke seluruh port yang terhubung.</li>
                <li><strong>Access Point:</strong> menyediakan koneksi jaringan nirkabel.</li>
                <li><strong>Modem:</strong> menghubungkan jaringan ke layanan internet melalui media komunikasi tertentu.</li>
                <li><strong>Repeater:</strong> membantu memperluas jangkauan sinyal.</li>
                <li><strong>NIC:</strong> antarmuka jaringan pada komputer.</li>
            </ul>

            <h3>Media transmisi jaringan</h3>

            <p>Media transmisi adalah media yang digunakan untuk mengirimkan data dari satu perangkat ke perangkat lainnya.</p>

            <table>
                <tr>
                    <th>Media</th>
                    <th>Karakteristik</th>
                </tr>
                <tr>
                    <td>UTP</td>
                    <td>Kabel jaringan berbahan tembaga tanpa pelindung tambahan.</td>
                </tr>
                <tr>
                    <td>STP</td>
                    <td>Kabel twisted pair dengan pelindung gangguan elektromagnetik.</td>
                </tr>
                <tr>
                    <td>Fiber Optic</td>
                    <td>Menggunakan cahaya untuk mengirimkan data.</td>
                </tr>
                <tr>
                    <td>Wireless</td>
                    <td>Menggunakan gelombang radio tanpa kabel.</td>
                </tr>
            </table>

            <!-- IP ADDRESS -->
            <h2>6. IP Address dan Subnetting</h2>

            <p>
                IP Address merupakan alamat logis yang digunakan untuk
                mengidentifikasi perangkat dalam jaringan komputer.
                IP Address memungkinkan perangkat berkomunikasi
                menggunakan protokol Internet Protocol.
            </p>

            <h3>Jenis IP Address</h3>

            <ul>
                <li><strong>IPv4:</strong> menggunakan alamat 32-bit.</li>
                <li><strong>IPv6:</strong> menggunakan alamat 128-bit.</li>
                <li><strong>Public IP:</strong> alamat yang digunakan pada jaringan yang terhubung ke internet.</li>
                <li><strong>Private IP:</strong> alamat yang digunakan dalam jaringan privat.</li>
                <li><strong>Static IP:</strong> alamat yang ditentukan secara manual.</li>
                <li><strong>Dynamic IP:</strong> alamat yang diberikan secara otomatis, biasanya melalui DHCP.</li>
            </ul>

            <h3>Contoh alamat IPv4</h3>

            <pre><code>192.168.1.1
192.168.1.10
192.168.1.20
10.0.0.1</code></pre>

            <h3>Subnet Mask</h3>

            <p>
                Subnet mask digunakan untuk membedakan bagian network
                dan host dalam alamat IPv4.
            </p>

            <table>
                <tr>
                    <th>CIDR</th>
                    <th>Jumlah alamat</th>
                    <th>Host umum yang dapat digunakan</th>
                </tr>
                <tr>
                    <td>/24</td>
                    <td>256</td>
                    <td>254</td>
                </tr>
                <tr>
                    <td>/25</td>
                    <td>128</td>
                    <td>126</td>
                </tr>
                <tr>
                    <td>/26</td>
                    <td>64</td>
                    <td>62</td>
                </tr>
                <tr>
                    <td>/27</td>
                    <td>32</td>
                    <td>30</td>
                </tr>
                <tr>
                    <td>/28</td>
                    <td>16</td>
                    <td>14</td>
                </tr>
                <tr>
                    <td>/30</td>
                    <td>4</td>
                    <td>2</td>
                </tr>
            </table>

            <div class="info-box">
                <strong>Rumus subnetting:</strong>
                <p>Jumlah alamat = 2<sup>jumlah bit host</sup></p>
                <p>Jumlah host umum = 2<sup>jumlah bit host</sup> - 2</p>
                <p>Catatan: rumus host umum ini berlaku untuk subnet IPv4 biasa, dengan beberapa pengecualian khusus.</p>
            </div>

            <!-- OSI -->
            <h2>7. Model OSI dan TCP/IP</h2>

            <p>
                Model OSI merupakan model referensi yang menjelaskan
                bagaimana komunikasi data berlangsung melalui tujuh
                lapisan jaringan.
            </p>

            <h3>7 Lapisan OSI</h3>

            <table>
                <tr>
                    <th>Layer</th>
                    <th>Nama</th>
                    <th>Fungsi</th>
                </tr>
                <tr>
                    <td>7</td>
                    <td>Application</td>
                    <td>Layanan jaringan untuk aplikasi pengguna.</td>
                </tr>
                <tr>
                    <td>6</td>
                    <td>Presentation</td>
                    <td>Format, enkripsi, dan kompresi data.</td>
                </tr>
                <tr>
                    <td>5</td>
                    <td>Session</td>
                    <td>Mengelola sesi komunikasi.</td>
                </tr>
                <tr>
                    <td>4</td>
                    <td>Transport</td>
                    <td>Pengiriman data antaraplikasi.</td>
                </tr>
                <tr>
                    <td>3</td>
                    <td>Network</td>
                    <td>Pengalamatan dan routing.</td>
                </tr>
                <tr>
                    <td>2</td>
                    <td>Data Link</td>
                    <td>Komunikasi dalam satu jaringan lokal.</td>
                </tr>
                <tr>
                    <td>1</td>
                    <td>Physical</td>
                    <td>Pengiriman bit melalui media fisik.</td>
                </tr>
            </table>

            <h3>Model TCP/IP</h3>

            <ul>
                <li>Application Layer</li>
                <li>Transport Layer</li>
                <li>Internet Layer</li>
                <li>Network Access Layer</li>
            </ul>

            <!-- HARDWARE -->
            <h2 id="hardware">8. Hardware Komputer</h2>

            <p>
                Hardware adalah seluruh komponen fisik komputer yang
                dapat dilihat dan disentuh secara langsung.
            </p>

            <h3>Contoh hardware</h3>

            <ul>
                <li>Motherboard.</li>
                <li>Processor.</li>
                <li>RAM.</li>
                <li>Hard Disk Drive.</li>
                <li>Solid State Drive.</li>
                <li>Power Supply Unit.</li>
                <li>Monitor.</li>
                <li>Keyboard dan Mouse.</li>
            </ul>

            <h3>Perawatan hardware</h3>

            <ol>
                <li>Menjaga kebersihan perangkat komputer.</li>
                <li>Memastikan ventilasi tidak tertutup.</li>
                <li>Menggunakan sumber listrik yang sesuai.</li>
                <li>Mematikan komputer melalui prosedur yang benar.</li>
                <li>Memeriksa kondisi kabel dan konektor.</li>
            </ol>

            <!-- SOFTWARE -->
            <h2 id="software">9. Software dan Sistem Operasi</h2>

            <p>
                Software adalah sekumpulan instruksi atau program
                yang digunakan untuk menjalankan tugas tertentu
                pada komputer.
            </p>

            <h3>Jenis software</h3>

            <ul>
                <li><strong>System Software:</strong> perangkat lunak sistem.</li>
                <li><strong>Application Software:</strong> aplikasi untuk pengguna.</li>
                <li><strong>Utility Software:</strong> perangkat lunak pemeliharaan.</li>
                <li><strong>Programming Software:</strong> alat untuk membuat program.</li>
            </ul>

            <h3>Contoh sistem operasi</h3>

            <ul>
                <li>Microsoft Windows.</li>
                <li>Linux Ubuntu.</li>
                <li>Debian.</li>
                <li>Linux Mint.</li>
                <li>Android.</li>
                <li>macOS.</li>
            </ul>

            <!-- SERVER -->
            <h2>10. Administrasi Server</h2>

            <p>
                Server merupakan sistem komputer atau perangkat lunak
                yang menyediakan layanan kepada perangkat lain
                melalui jaringan.
            </p>

            <h3>Jenis server</h3>

            <ul>
                <li><strong>Web Server:</strong> menyajikan halaman website.</li>
                <li><strong>File Server:</strong> menyediakan penyimpanan dan berbagi file.</li>
                <li><strong>DNS Server:</strong> menerjemahkan nama domain menjadi alamat IP.</li>
                <li><strong>DHCP Server:</strong> memberikan konfigurasi IP secara otomatis.</li>
                <li><strong>Database Server:</strong> mengelola penyimpanan data.</li>
                <li><strong>Mail Server:</strong> mengelola layanan email.</li>
            </ul>

            <h3>Contoh perangkat lunak server</h3>

            <ul>
                <li>Apache HTTP Server.</li>
                <li>Nginx.</li>
                <li>MariaDB.</li>
                <li>MySQL.</li>
                <li>OpenSSH.</li>
            </ul>

            <!-- WEB -->
            <h2>11. Dasar Pemrograman Web</h2>

            <p>
                Pemrograman web merupakan kegiatan membuat dan
                mengembangkan halaman website yang dapat diakses
                menggunakan browser.
            </p>

            <h3>Teknologi dasar website</h3>

            <ul>
                <li><strong>HTML:</strong> membangun struktur halaman.</li>
                <li><strong>CSS:</strong> mengatur tampilan website.</li>
                <li><strong>JavaScript:</strong> menambahkan interaksi.</li>
                <li><strong>PHP:</strong> bahasa pemrograman sisi server.</li>
                <li><strong>SQL:</strong> digunakan untuk mengelola database.</li>
            </ul>

            <h3>Contoh HTML sederhana</h3>

            <pre><code>&lt;!DOCTYPE html&gt;
&lt;html lang="id"&gt;
&lt;head&gt;
    &lt;title&gt;Website Pertama&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;h1&gt;Selamat Datang di TKJ&lt;/h1&gt;
    &lt;p&gt;Belajar membuat website.&lt;/p&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

            <!-- SECURITY -->
            <h2 id="keamanan">12. Dasar Cyber Security</h2>

            <p>
                Cyber Security adalah bidang yang mempelajari cara
                melindungi perangkat, jaringan, aplikasi, dan informasi
                digital dari akses atau gangguan yang tidak diizinkan.
            </p>

            <h3>Prinsip keamanan informasi</h3>

            <ul>
                <li><strong>Confidentiality:</strong> menjaga kerahasiaan informasi.</li>
                <li><strong>Integrity:</strong> menjaga keutuhan data.</li>
                <li><strong>Availability:</strong> menjaga ketersediaan layanan.</li>
            </ul>

            <h3>Contoh ancaman keamanan</h3>

            <ul>
                <li>Phishing.</li>
                <li>Malware.</li>
                <li>Ransomware.</li>
                <li>Pencurian akun.</li>
                <li>Kebocoran informasi.</li>
                <li>Serangan denial of service.</li>
            </ul>

            <div class="warning-box">
                <strong>Etika praktik keamanan:</strong>
                Pembelajaran keamanan jaringan harus dilakukan pada
                perangkat dan sistem milik sendiri atau yang telah
                memberikan izin pengujian.
            </div>

            <!-- TROUBLESHOOTING -->
            <h2>13. Troubleshooting Jaringan</h2>

            <p>
                Troubleshooting adalah proses mencari penyebab
                permasalahan dan menentukan solusi yang tepat.
            </p>

            <h3>Contoh masalah jaringan</h3>

            <table>
                <tr>
                    <th>Masalah</th>
                    <th>Pemeriksaan awal</th>
                </tr>
                <tr>
                    <td>Tidak bisa terhubung ke Wi-Fi</td>
                    <td>Periksa Wi-Fi dan konfigurasi perangkat.</td>
                </tr>
                <tr>
                    <td>Tidak mendapatkan IP</td>
                    <td>Periksa DHCP dan pengaturan jaringan.</td>
                </tr>
                <tr>
                    <td>Internet lambat</td>
                    <td>Periksa koneksi dan penggunaan bandwidth.</td>
                </tr>
                <tr>
                    <td>Website tidak terbuka</td>
                    <td>Periksa DNS dan konektivitas.</td>
                </tr>
            </table>

            <h3>Perintah dasar jaringan</h3>

            <pre><code>ipconfig
ping 8.8.8.8
tracert example.com
nslookup example.com</code></pre>

            <p>
                Perintah tersebut dapat digunakan untuk membantu
                memeriksa konfigurasi jaringan, konektivitas,
                jalur komunikasi, dan resolusi DNS.
            </p>

        </div>
                    <!-- MATERI TAMBAHAN -->
            <section class="article-section" id="topologi">
                <h2>14. Topologi Jaringan</h2>
                <p>Topologi jaringan adalah pola atau bentuk hubungan antarperangkat dalam jaringan komputer.</p>

                <h3>Jenis-jenis topologi</h3>
                <ul>
                    <li><strong>Bus:</strong> semua perangkat terhubung melalui satu kabel utama.</li>
                    <li><strong>Star:</strong> semua perangkat terhubung ke perangkat pusat seperti switch.</li>
                    <li><strong>Ring:</strong> perangkat terhubung membentuk lingkaran.</li>
                    <li><strong>Mesh:</strong> perangkat memiliki beberapa jalur koneksi.</li>
                    <li><strong>Tree:</strong> gabungan beberapa topologi yang membentuk struktur bertingkat.</li>
                </ul>

                <h3>Contoh penggunaan</h3>
                <p>Topologi star banyak digunakan di laboratorium komputer sekolah karena mudah dikelola dan apabila satu kabel komputer bermasalah, perangkat lain biasanya tetap dapat terhubung.</p>
            </section>

            <section class="article-section" id="layanan-jaringan">
                <h2>15. Layanan Jaringan Komputer</h2>

                <h3>DNS (Domain Name System)</h3>
                <p>DNS menerjemahkan nama domain menjadi alamat IP. Contohnya, nama domain sebuah situs dapat diterjemahkan menjadi alamat IP servernya.</p>

                <h3>DHCP (Dynamic Host Configuration Protocol)</h3>
                <p>DHCP memberikan konfigurasi jaringan secara otomatis kepada perangkat, seperti alamat IP, subnet mask, gateway, dan DNS.</p>

                <h3>NAT (Network Address Translation)</h3>
                <p>NAT menerjemahkan alamat IP privat menjadi alamat IP publik atau sebaliknya sesuai konfigurasi jaringan.</p>

                <h3>VLAN (Virtual LAN)</h3>
                <p>VLAN membagi satu jaringan fisik menjadi beberapa jaringan logis. Tujuannya antara lain memisahkan kelompok perangkat agar pengelolaan jaringan lebih teratur.</p>
            </section>

            <section class="article-section" id="linux">
                <h2>16. Pengenalan Linux untuk TKJ</h2>
                <p>Linux merupakan sistem operasi yang banyak digunakan pada server, komputer, dan perangkat jaringan.</p>

                <h3>Perintah dasar Linux</h3>
                <div class="code-box">
                    <code>pwd</code>
                    <p>Menampilkan lokasi direktori saat ini.</p>
                    <code>ls</code>
                    <p>Menampilkan daftar file dan folder.</p>
                    <code>cd</code>
                    <p>Berpindah direktori.</p>
                    <code>mkdir belajar</code>
                    <p>Membuat folder bernama belajar.</p>
                    <code>ip addr</code>
                    <p>Melihat informasi alamat IP perangkat.</p>
                    <code>ping alamat-tujuan</code>
                    <p>Menguji konektivitas ke alamat tujuan.</p>
                </div>
            </section>

            <section class="article-section" id="keamanan">
                <h2>17. Keamanan Jaringan</h2>
                <p>Keamanan jaringan merupakan upaya melindungi perangkat, data, dan layanan jaringan dari akses yang tidak diizinkan.</p>

                <h3>Hal yang perlu diperhatikan</h3>
                <ul>
                    <li>Gunakan kata sandi yang kuat dan berbeda untuk setiap akun.</li>
                    <li>Perbarui sistem operasi dan perangkat lunak secara berkala.</li>
                    <li>Gunakan firewall sesuai kebutuhan jaringan.</li>
                    <li>Jangan membagikan informasi login kepada orang lain.</li>
                    <li>Hindari mengunduh file dari sumber yang tidak jelas.</li>
                    <li>Lakukan pencadangan data penting.</li>
                </ul>

                <p>Praktik keamanan siber harus dilakukan secara legal, bertanggung jawab, dan hanya pada perangkat atau jaringan yang memiliki izin untuk diuji.</p>
            </section>

            <section class="article-section" id="praktikum">
                <h2>18. Praktikum Dasar TKJ</h2>

                <h3>Praktikum 1: Mengenali alamat IP</h3>
                <ol>
                    <li>Buka pengaturan jaringan pada komputer.</li>
                    <li>Cari informasi alamat IP perangkat.</li>
                    <li>Catat alamat IP dan subnet mask.</li>
                    <li>Identifikasi gateway dan DNS jika tersedia.</li>
                </ol>

                <h3>Praktikum 2: Menguji koneksi</h3>
                <ol>
                    <li>Buka Command Prompt atau terminal.</li>
                    <li>Jalankan perintah <code>ping 127.0.0.1</code>.</li>
                    <li>Amati hasil pengujian.</li>
                    <li>Catat apakah koneksi berhasil atau mengalami kegagalan.</li>
                </ol>

                <h3>Praktikum 3: Membuat kabel jaringan</h3>
                <p>Pelajari susunan warna kabel straight dan crossover melalui materi serta simulasi terlebih dahulu. Gunakan alat praktik dengan pengawasan guru.</p>
            </section>

            <!-- KUIS -->
            <section class="article-section quiz-section" id="kuis">
                <h2>19. Kuis Pengetahuan TKJ</h2>
                <p>Uji pemahamanmu melalui pertanyaan berikut.</p>

                <div class="quiz-question">
                    <h3>1. Apa kepanjangan dari LAN?</h3>
                    <label><input type="radio" name="q1" value="a"> Large Access Network</label>
                    <label><input type="radio" name="q1" value="b"> Local Area Network</label>
                    <label><input type="radio" name="q1" value="c"> Long Area Node</label>
                </div>

                <div class="quiz-question">
                    <h3>2. Perangkat yang menghubungkan beberapa perangkat dalam LAN adalah?</h3>
                    <label><input type="radio" name="q2" value="a"> Switch</label>
                    <label><input type="radio" name="q2" value="b"> Keyboard</label>
                    <label><input type="radio" name="q2" value="c"> Monitor</label>
                </div>

                <div class="quiz-question">
                    <h3>3. Berapa jumlah alamat IP dalam subnet /24?</h3>
                    <label><input type="radio" name="q3" value="a"> 64</label>
                    <label><input type="radio" name="q3" value="b"> 128</label>
                    <label><input type="radio" name="q3" value="c"> 256</label>
                </div>

                <div class="quiz-question">
                    <h3>4. Apa fungsi DNS?</h3>
                    <label><input type="radio" name="q4" value="a"> Menerjemahkan nama domain menjadi alamat IP</label>
                    <label><input type="radio" name="q4" value="b"> Menyimpan file gambar</label>
                    <label><input type="radio" name="q4" value="c"> Mengatur kecerahan monitor</label>
                </div>

                <div class="quiz-question">
                    <h3>5. Apa fungsi utama firewall?</h3>
                    <label><input type="radio" name="q5" value="a"> Memperbesar kapasitas RAM</label>
                    <label><input type="radio" name="q5" value="b"> Mengatur dan menyaring lalu lintas jaringan</label>
                    <label><input type="radio" name="q5" value="c"> Mengganti sistem operasi</label>
                </div>

                <button class="quiz-button" onclick="checkQuiz()">Periksa Jawaban</button>
                <div id="quizResult" class="quiz-result"></div>
            </section>

        </div>
        <!-- AKHIR ARTICLE BODY -->

        <div class="article-footer">
            <p><strong>TKJ ACADEMY</strong> — Belajar, Berlatih, dan Berkembang di Dunia Teknologi.</p>
        </div>
    </article>

    <!-- SIDEBAR -->
    <aside class="sidebar">
        <div class="sidebar-widget">
            <h3>Tentang TKJ</h3>
            <p>Teknik Komputer dan Jaringan merupakan bidang keahlian yang mempelajari komputer, jaringan, sistem operasi, dan teknologi informasi.</p>
        </div>

        <div class="sidebar-widget">
            <h3>Daftar Materi</h3>
            <ul class="sidebar-links">
                <li><a href="#pengertian-tkj">Pengertian TKJ</a></li>
                <li><a href="#hardware">Hardware Komputer</a></li>
                <li><a href="#software">Software Komputer</a></li>
                <li><a href="#jaringan">Jaringan Komputer</a></li>
                <li><a href="#ip-address">IP Address</a></li>
                <li><a href="#subnetting">Subnetting</a></li>
                <li><a href="#topologi">Topologi Jaringan</a></li>
                <li><a href="#layanan-jaringan">Layanan Jaringan</a></li>
                <li><a href="#linux">Linux</a></li>
                <li><a href="#keamanan">Keamanan Jaringan</a></li>
                <li><a href="#praktikum">Praktikum</a></li>
                <li><a href="#kuis">Kuis TKJ</a></li>
            </ul>
        </div>

        <div class="sidebar-widget">
            <h3>Tujuan Pembelajaran</h3>
            <p>Membantu siswa memahami dasar-dasar komputer dan jaringan, mengembangkan keterampilan praktik, serta mengenal teknologi informasi.</p>
        </div>

        <div class="sidebar-widget">
            <h3>Semangat Belajar!</h3>
            <p>Jangan hanya membaca teori. Cobalah praktik, lakukan pengamatan, dan dokumentasikan hasil belajarmu.</p>
        </div>
    </aside>

</main>

<!-- FOOTER -->
<footer class="site-footer">
    <div class="footer-content">
        <h2>TKJ ACADEMY</h2>
        <p>Media Pembelajaran Teknik Komputer dan Jaringan</p>
        <p>SMK Islam Assalam</p>
        <div class="footer-line"></div>
        <p class="copyright">
            &copy; <span id="year"></span> TKJ ACADEMY. Dibuat untuk media pembelajaran.
        </p>
    </div>
</footer>

<button id="backTop" class="back-top" onclick="window.scrollTo({top:0,behavior:'smooth'})" aria-label="Kembali ke atas">↑</button>

<!-- STYLE TAMBAHAN -->
<style>
.site-header {
    background: #ffffff;
    box-shadow: 0 2px 12px rgba(0,0,0,.07);
}

.logo-area {
    display: flex;
    align-items: center;
    gap: 14px;
    padding: 18px 5%;
}

.logo-mark {
    width: 55px;
    height: 55px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 12px;
    background: #073b75;
    color: white;
    font-weight: 800;
    font-size: 19px;
}

.logo-text h2 {
    margin: 0;
    color: #073b75;
    font-size: 23px;
}

.logo-text p {
    margin: 4px 0 0;
    color: #777;
    font-size: 12px;
}

.main-navigation {
    background: #073b75;
}

.nav-menu {
    display: flex;
    justify-content: center;
    gap: 5px;
    list-style: none;
    margin: 0;
    padding: 0 5%;
}

.nav-menu a {
    display: block;
    padding: 15px 17px;
    color: #fff;
    text-decoration: none;
}

.nav-menu a:hover {
    background: #0b559d;
}

.search-area {
    display: none;
    padding: 12px 5%;
    background: #f3f6fa;
}

.search-area.active {
    display: block;
}

.search-area input {
    width: 100%;
    padding: 12px;
    border: 1px solid #d6dce5;
    border-radius: 6px;
}

.hero {
    background: linear-gradient(120deg,#073b75,#1478bd);
    color: #fff;
    padding: 55px 6%;
}

.hero h1 {
    font-size: clamp(27px,4vw,42px);
    margin: 10px 0;
}

.hero p {
    max-width: 700px;
    line-height: 1.8;
}

.container {
    width: 90%;
    max-width: 1200px;
    margin: 35px auto;
}

.content-layout {
    display: grid;
    grid-template-columns: minmax(0,2fr) minmax(240px,1fr);
    gap: 30px;
    align-items: start;
}

.main-article,
.sidebar-widget {
    background: #fff;
    padding: 24px;
    border-radius: 9px;
    box-shadow: 0 3px 16px rgba(0,0,0,.05);
}

.article-section {
    margin: 35px 0;
    line-height: 1.8;
}

.article-section h2 {
    color: #073b75;
    border-bottom: 2px solid #e7edf5;
    padding-bottom: 10px;
}

.article-section h3 {
    color: #174f83;
    margin-top: 22px;
}

.article-section li {
    margin-bottom: 8px;
}

.article-image {
    width: 100%;
    max-height: 390px;
    object-fit: cover;
    border-radius: 9px;
}

.sidebar {
    display: flex;
    flex-direction: column;
    gap: 20px;
}

.sidebar-widget h3 {
    color: #073b75;
    margin-top: 0;
}

.sidebar-links {
    padding-left: 18px;
    line-height: 2;
}

.sidebar-links a {
    color: #245b91;
    text-decoration: none;
}

.sidebar-links a:hover {
    text-decoration: underline;
}

.code-box {
    background: #f1f4f8;
    padding: 17px;
    border-radius: 8px;
    border-left: 4px solid #1478bd;
}

.code-box code {
    display: inline-block;
    color: #073b75;
    font-weight: bold;
    margin-top: 8px;
}

.quiz-question {
    padding: 15px;
    margin: 18px 0;
    border: 1px solid #e1e6ee;
    border-radius: 8px;
}

.quiz-question label {
    display: block;
    padding: 7px 0;
    cursor: pointer;
}

.quiz-button {
    background: #073b75;
    color: white;
    border: 0;
    border-radius: 6px;
    padding: 12px 22px;
    cursor: pointer;
    font-size: 15px;
}

.quiz-button:hover {
    background: #1265a9;
}

.quiz-result {
    margin-top: 15px;
    font-weight: bold;
    line-height: 1.7;
}

.article-footer {
    border-top: 1px solid #e5e9ef;
    margin-top: 35px;
    padding-top: 20px;
    color: #687486;
}

.site-footer {
    background: #082b50;
    color: white;
    text-align: center;
    padding: 40px 20px;
    margin-top: 50px;
}

.footer-content h2 {
    margin-bottom: 8px;
}

.footer-line {
    height: 1px;
    max-width: 500px;
    margin: 22px auto;
    background: rgba(255,255,255,.25);
}

.copyright {
    font-size: 13px;
    color: #c9d7e7;
}

.back-top {
    position: fixed;
    right: 20px;
    bottom: 20px;
    width: 45px;
    height: 45px;
    border: none;
    border-radius: 50%;
    background: #073b75;
    color: white;
    font-size: 24px;
    cursor: pointer;
    box-shadow: 0 3px 12px rgba(0,0,0,.2);
}

@media(max-width:800px) {
    .content-layout {
        grid-template-columns: 1fr;
    }

    .container {
        width: 94%;
    }

    .main-article {
        padding: 17px;
    }

    .menu-toggle {
        display: block;
    }

    .nav-menu {
        display: none;
        flex-direction: column;
        padding: 0;
    }

    .nav-menu.active {
        display: flex;
    }

    .nav-menu a {
        padding: 12px 20px;
    }

    .hero {
        padding: 38px 6%;
    }
}
</style>

<!-- JAVASCRIPT -->
<script>
document.getElementById("year").textContent = new Date().getFullYear();

function toggleSearch() {
    const search = document.querySelector(".search-area");
    if (search) {
        search.classList.toggle("active");
    }
}

function toggleMenu() {
    const menu = document.querySelector(".nav-menu");
    if (menu) {
        menu.classList.toggle("active");
    }
}

function searchMaterial() {
    const input = document.querySelector(".search-area input");
    if (!input) return;

    const keyword = input.value.trim().toLowerCase();
    const sections = document.querySelectorAll(".article-section");

    sections.forEach(function(section) {
        const text = section.textContent.toLowerCase();
        section.style.display = (!keyword || text.includes(keyword)) ? "" : "none";
    });
}

function checkQuiz() {
    const answers = {
        q1: "b",
        q2: "a",
        q3: "c",
        q4: "a",
        q5: "b"
    };

    let score = 0;
    let unanswered = 0;

    for (const question in answers) {
        const selected = document.querySelector(
            'input[name="' + question + '"]:checked'
        );

        if (!selected) {
            unanswered++;
        } else if (selected.value === answers[question]) {
            score++;
        }
    }

    const result = document.getElementById("quizResult");

    if (unanswered > 0) {
        result.textContent = "Masih ada " + unanswered + " soal yang belum dijawab.";
        return;
    }

    result.textContent = "Nilai kamu: " + score + " dari 5. " +
        (score === 5 ? "Hebat! Semua jawaban benar!" :
        score >= 3 ? "Bagus! Terus tingkatkan pemahamanmu." :
        "Tetap semangat! Pelajari kembali materinya.");
}
</script>

</body>
</html>
        
        
