# pembelajaran TKJ
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="TKJ ACADEMY - Portal pembelajaran Teknik Komputer dan Jaringan SMK Islam Assalam.">
<title>TKJ ACADEMY | Portal Pembelajaran TKJ</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --blue: #07539b;
    --dark-blue: #07376a;
    --light-blue: #eaf3fc;
    --text: #252a31;
    --muted: #737d89;
    --border: #e5e9ef;
    --white: #ffffff;
}

body {
    font-family: 'Inter', Arial, sans-serif;
    color: var(--text);
    background: #f6f8fb;
    line-height: 1.7;
}

a {
    color: inherit;
    text-decoration: none;
}

img {
    max-width: 100%;
    display: block;
}

.container {
    width: 92%;
    max-width: 1180px;
    margin: auto;
}

/* TOP BAR */

.top-bar {
    background: #07376a;
    color: white;
    font-size: 12px;
    padding: 8px 0;
}

.top-inner {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
}

/* HEADER */

.site-header {
    background: white;
    border-bottom: 1px solid var(--border);
}

.header-inner {
    min-height: 92px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
}

.brand {
    display: flex;
    align-items: center;
    gap: 13px;
}

.brand-logo {
    width: 62px;
    height: 62px;
    object-fit: contain;
    border-radius: 8px;
    background: #f1f5fa;
    padding: 4px;
}

.logo-fallback {
    width: 62px;
    height: 62px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: var(--blue);
    color: white;
    font-size: 18px;
    font-weight: 800;
    border-radius: 8px;
}

.brand-name {
    font-size: 23px;
    font-weight: 800;
    color: var(--dark-blue);
    letter-spacing: -1px;
}

.brand-description {
    font-size: 11px;
    color: var(--muted);
    margin-top: -2px;
}

.header-right {
    display: flex;
    align-items: center;
    gap: 15px;
}

.header-search {
    border: 1px solid var(--border);
    padding: 10px 14px;
    border-radius: 5px;
    background: white;
    cursor: pointer;
}

/* NAVIGATION */

.navigation {
    background: var(--blue);
    color: white;
}

.nav-inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.nav-menu {
    display: flex;
    list-style: none;
    align-items: center;
}

.nav-menu a {
    display: block;
    padding: 15px 17px;
    font-size: 13px;
    font-weight: 600;
    transition: .2s;
}

.nav-menu a:hover,
.nav-menu a.active {
    background: #063d75;
}

.menu-toggle {
    display: none;
    color: white;
    border: none;
    background: transparent;
    font-size: 25px;
    padding: 10px;
    cursor: pointer;
}

/* SEARCH */

.search-panel {
    display: none;
    background: white;
    padding: 15px 0;
    border-bottom: 1px solid var(--border);
}

.search-panel.show {
    display: block;
}

.search-form {
    display: flex;
    gap: 8px;
}

.search-form input {
    flex: 1;
    min-width: 0;
    padding: 12px;
    border: 1px solid var(--border);
    border-radius: 5px;
    font-size: 14px;
}

.search-form button {
    padding: 0 20px;
    border: none;
    border-radius: 5px;
    background: var(--blue);
    color: white;
    cursor: pointer;
}

/* BREAKING / INFO BAR */

.info-bar {
    background: white;
    border-bottom: 1px solid var(--border);
    padding: 10px 0;
}

.info-inner {
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 12px;
}

.info-label {
    background: #e63b3b;
    color: white;
    padding: 4px 9px;
    border-radius: 3px;
    font-weight: 700;
}

/* HERO */

.hero {
    position: relative;
    min-height: 390px;
    margin-top: 28px;
    border-radius: 8px;
    overflow: hidden;
    background:
      linear-gradient(90deg,rgba(3,29,57,.91),rgba(3,29,57,.30)),
      url("https://images.unsplash.com/photo-1518770660439-4636190af475?w=1600") center/cover;
    display: flex;
    align-items: center;
    color: white;
}

.hero-content {
    padding: 45px;
    max-width: 700px;
}

.hero-label {
    display: inline-block;
    background: #f0a52b;
    color: #182333;
    font-size: 11px;
    font-weight: 800;
    padding: 6px 12px;
    border-radius: 3px;
    margin-bottom: 17px;
}

.hero h1 {
    font-size: clamp(30px,5vw,49px);
    line-height: 1.2;
    margin-bottom: 15px;
    font-weight: 800;
}

.hero p {
    font-size: 15px;
    color: #e4edf8;
    max-width: 590px;
}

.hero-button {
    display: inline-block;
    background: white;
    color: var(--dark-blue);
    font-weight: 700;
    font-size: 13px;
    padding: 12px 20px;
    border-radius: 4px;
    margin-top: 23px;
}

/* BREADCRUMB */

.breadcrumb {
    font-size: 12px;
    color: var(--muted);
    padding: 20px 0;
}

.breadcrumb a {
    color: var(--blue);
}

/* SECTION TITLE */

.section-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    margin-bottom: 20px;
    border-bottom: 2px solid var(--border);
}

.section-heading h2 {
    font-size: 21px;
    color: var(--dark-blue);
    padding-bottom: 10px;
    border-bottom: 3px solid var(--blue);
    margin-bottom: -2px;
}

.section-heading a {
    font-size: 12px;
    color: var(--blue);
    font-weight: 700;
}

/* NEWS CARDS */

.news-grid {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 20px;
}

.news-card {
    background: white;
    border: 1px solid var(--border);
    border-radius: 7px;
    overflow: hidden;
    transition: .25s;
}

.news-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 22px rgba(0,0,0,.08);
}

.news-card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
}

.news-card-content {
    padding: 17px;
}

.category {
    color: var(--blue);
    font-size: 10px;
    font-weight: 800;
    text-transform: uppercase;
}

.news-card h3 {
    font-size: 16px;
    line-height: 1.5;
    margin: 8px 0;
}

.news-card p {
    color: var(--muted);
    font-size: 12px;
}

.news-meta {
    font-size: 11px;
    color: #929ba6;
    margin-top: 12px;
}

/* RESPONSIVE */

@media(max-width:850px) {
    .header-inner {
        min-height: 78px;
    }

    .brand-name {
        font-size: 19px;
    }

    .menu-toggle {
        display: block;
    }

    .nav-inner {
        display: block;
    }

    .nav-menu {
        display: none;
        flex-direction: column;
        align-items: stretch;
        width: 100%;
    }

    .nav-menu.show {
        display: flex;
    }

    .nav-menu a {
        padding: 12px 15px;
        border-top: 1px solid rgba(255,255,255,.1);
    }

    .news-grid {
        grid-template-columns: repeat(2,1fr);
    }

    .hero {
        min-height: 340px;
    }

    .hero-content {
        padding: 28px;
    }
}

@media(max-width:550px) {
    .top-inner {
        font-size: 10px;
    }

    .brand-logo,
    .logo-fallback {
        width: 48px;
        height: 48px;
    }

    .brand-name {
        font-size: 17px;
    }

    .brand-description {
        font-size: 9px;
    }

    .header-search {
        padding: 8px;
    }

    .news-grid {
        grid-template-columns: 1fr;
    }

    .news-card img {
        height: 210px;
    }

    .hero {
        min-height: 350px;
    }

    .hero-content {
        padding: 23px;
    }

    .hero p {
        font-size: 13px;
    }
}
</style>
</head>
<body>

<!-- TOP BAR -->
<div class="top-bar">
    <div class="container top-inner">
        <span>Selamat Datang di TKJ ACADEMY</span>
        <span>SMK ISLAM ASSALAM | MEDIA PEMBELAJARAN</span>
    </div>
</div>

<!-- HEADER -->
<header class="site-header">
    <div class="container header-inner">

        <a href="#" class="brand">
            <!-- LOGO SEKOLAH -->
            <img
                src="URL_LOGO_SEKOLAH"
                alt="Logo SMK Islam Assalam"
                class="brand-logo"
                onerror="this.style.display='none';document.getElementById('logoFallback').style.display='flex';"
            >

            <div class="logo-fallback" id="logoFallback" style="display:none;">
                TKJ
            </div>

            <div>
                <div class="brand-name">TKJ ACADEMY</div>
                <div class="brand-description">
                    SMK ISLAM ASSALAM
                </div>
            </div>
        </a>

        <div class="header-right">
            <button class="header-search" onclick="toggleSearch()">
                🔍 Cari Materi
            </button>
            <button class="menu-toggle" onclick="toggleMenu()">
                ☰
            </button>
        </div>

    </div>
</header>

<!-- NAVIGATION -->
<nav class="navigation">
    <div class="container nav-inner">
        <ul class="nav-menu" id="navMenu">
            <li><a href="#beranda" class="active">Beranda</a></li>
            <li><a href="#berita">Berita</a></li>
            <li><a href="#materi">Materi TKJ</a></li>
            <li><a href="#galeri">Galeri</a></li>
            <li><a href="#praktik">Praktikum</a></li>
            <li><a href="#tentang">Tentang</a></li>
        </ul>
    </div>
</nav>

<!-- SEARCH PANEL -->
<div class="search-panel" id="searchPanel">
    <div class="container">
        <form class="search-form" onsubmit="searchWebsite(event)">
            <input
                type="search"
                id="searchInput"
                placeholder="Cari materi komputer, jaringan, IP Address..."
            >
            <button type="submit">Cari</button>
        </form>
        <div id="searchResults"></div>
    </div>
</div>

<!-- INFO BAR -->
<div class="info-bar">
    <div class="container info-inner">
        <span class="info-label">INFORMASI</span>
        <span>
            Portal pembelajaran Teknik Komputer dan Jaringan
            SMK Islam Assalam.
        </span>
    </div>
</div>

<!-- MAIN CONTAINER -->
<div class="container" id="beranda">

    <!-- HERO BANNER -->
    <section class="hero">
        <div class="hero-content">
            <span class="hero-label">PORTAL PEMBELAJARAN TKJ</span>

            <h1>
                Mengenal Dunia Teknologi
                Komputer dan Jaringan
            </h1>

            <p>
                Selamat datang di TKJ ACADEMY.
                Tempat belajar teknologi komputer, jaringan,
                perangkat keras, sistem operasi, server,
                dan perkembangan teknologi informasi.
            </p>

            <a href="#materi" class="hero-button">
                MULAI BELAJAR →
            </a>
        </div>
    </section>

    <!-- BREADCRUMB -->
    <div class="breadcrumb">
        <a href="#beranda">Beranda</a>
        &nbsp; / &nbsp;
        Portal Pembelajaran
        &nbsp; / &nbsp;
        Teknik Komputer dan Jaringan
    </div>

    <!-- BERITA TERBARU -->
    <section id="berita" style="margin-bottom:45px;">

        <div class="section-heading">
            <h2>Artikel dan Informasi TKJ</h2>
            <a href="#materi">LIHAT MATERI →</a>
        </div>

        <div class="news-grid">

            <!-- ARTIKEL 1 -->
            <article class="news-card">
                <img
                    src="https://images.unsplash.com/photo-1518770660439-4636190af475?w=900"
                    alt="Komponen komputer"
                    loading="lazy"
                >

                <div class="news-card-content">
                    <span class="category">HARDWARE</span>

                    <h3>
                        Mengenal Komponen Utama Perangkat Keras Komputer
                    </h3>

                    <p>
                        Pelajari berbagai komponen komputer,
                        mulai dari motherboard, prosesor,
                        RAM, hingga media penyimpanan.
                    </p>

                    <div class="news-meta">
                        Materi Dasar TKJ
                    </div>
                </div>
            </article>

            <!-- ARTIKEL 2 -->
            <article class="news-card">
                <img
                    src="https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=900"
                    alt="Infrastruktur server"
                    loading="lazy"
                >

                <div class="news-card-content">
                    <span class="category">SERVER</span>

                    <h3>
                        Mengenal Server dan Fungsinya dalam Jaringan
                    </h3>

                    <p>
                        Memahami peran server dalam menyediakan
                        layanan dan sumber daya bagi perangkat
                        yang terhubung ke jaringan.
                    </p>

                    <div class="news-meta">
                        Materi Jaringan
                    </div>
                </div>
            </article>

            <!-- ARTIKEL 3 -->
            <article class="news-card">
                <img
                    src="https://images.unsplash.com/photo-1519389950473-47ba0277781c?w=900"
                    alt="Aktivitas teknologi"
                    loading="lazy"
                >

                <div class="news-card-content">
                    <span class="category">TEKNOLOGI</span>

                    <h3>
                        Perkembangan Teknologi Informasi di Era Digital
                    </h3>

                    <p>
                        Mengenal perkembangan teknologi informasi
                        serta pengaruhnya terhadap pendidikan,
                        komunikasi, dan kehidupan sehari-hari.
                    </p>

                    <div class="news-meta">
                        Wawasan Teknologi
                    </div>
                </div>
            </article>

            <!-- ARTIKEL 4 -->
            <article class="news-card">
                <img
                    src="https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?w=900"
                    alt="Kegiatan praktik teknologi"
                    loading="lazy"
                >

                <div class="news-card-content">
                    <span class="category">PRAKTIKUM</span>

                    <h3>
                        Pentingnya Praktik dalam Pembelajaran TKJ
                    </h3>

                    <p>
                        Keterampilan praktik membantu siswa
                        memahami cara kerja perangkat dan
                        teknologi secara langsung.
                    </p>

                    <div class="news-meta">
                        Kegiatan Pembelajaran
                    </div>
                </div>
            </article>

            <!-- ARTIKEL 5 -->
            <article class="news-card">
                <img
                    src="https://images.unsplash.com/photo-1563770660941-10a63607739e?w=900"
                    alt="Perangkat jaringan komputer"
                    loading="lazy"
                >

                <div class="news-card-content">
                    <span class="category">NETWORKING</span>

                    <h3>
                        Mengenal Perangkat Jaringan Komputer
                    </h3>

                    <p>
                        Mengenal fungsi router, switch,
                        access point, modem, dan perangkat
                        pendukung jaringan lainnya.
                    </p>

                    <div class="news-meta">
                        Materi Jaringan
                    </div>
                </div>
            </article>

            <!-- ARTIKEL 6 -->
            <article class="news-card">
                <img
                    src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?w=900"
                    alt="Pembelajaran teknologi"
                    loading="lazy"
                >

                <div class="news-card-content">
                    <span class="category">PEMBELAJARAN</span>

                    <h3>
                        Membangun Kemampuan Dasar sebagai Siswa TKJ
                    </h3>

                    <p>
                        Mengenal keterampilan dasar yang
                        dibutuhkan untuk mempelajari komputer
                        dan jaringan secara bertahap.
                    </p>

                    <div class="news-meta">
                        Panduan Siswa
                    </div>
                </div>
            </article>

        </div>
    </section>

    <!-- PENGANTAR MATERI -->
    <section id="materi" style="margin-bottom:45px;">

        <div class="section-heading">
            <h2>Jelajahi Materi Pembelajaran</h2>
            <a href="#daftar-materi">SEMUA MATERI →</a>
        </div>

        <p style="color:#737d89;font-size:14px;margin-bottom:20px;">
            Pelajari berbagai bidang Teknik Komputer dan Jaringan
            melalui materi yang disusun secara bertahap.
        </p>

        <div class="news-grid">

            <article class="news-card">
                <img
                    src="https://images.unsplash.com/photo-1587202372775-e229f172b9d7?w=900"
                    alt="Perangkat komputer"
                    loading="lazy"
                >
                <div class="news-card-content">
                    <span class="category">DASAR KOMPUTER</span>
                    <h3>Dasar-Dasar Komputer</h3>
                    <p>Pelajari sejarah, komponen, cara kerja, dan fungsi komputer.</p>
                </div>
            </article>

            <article class="news-card">
                <img
                    src="https://images.unsplash.com/photo-1544197150-b99a580bb7a8?w=900"
                    alt="Perangkat jaringan"
                    loading="lazy"
                >
                <div class="news-card-content">
                    <span class="category">JARINGAN</span>
                    <h3>Dasar Jaringan Komputer</h3>
                    <p>Pelajari LAN, MAN, WAN, topologi, dan komunikasi data.</p>
                </div>
            </article>

            <article class="news-card">
                <img
                    src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?w=900"
                    alt="Teknologi informasi"
                    loading="lazy"
                >
                <div class="news-card-content">
                    <span class="category">SISTEM OPERASI</span>
                    <h3>Sistem Operasi Komputer</h3>
                    <p>Mengenal Windows, Linux, fungsi sistem operasi, dan manajemen file.</p>
                </div>
            </article>

        </div>
    </section>
    <!-- ARTIKEL UTAMA -->
<section style="margin-bottom:45px;">

    <div class="section-heading">
        <h2>Artikel Pilihan</h2>
        <a href="#daftar-materi">SELENGKAPNYA →</a>
    </div>

    <div style="display:grid;grid-template-columns:1.4fr 1fr;gap:22px;">

        <article class="news-card">
            <img
                src="https://images.unsplash.com/photo-1550751827-4bd374c3f58b?w=1200"
                alt="Teknologi jaringan dan komputer"
                style="height:300px;"
                loading="lazy"
            >
            <div class="news-card-content">
                <span class="category">ARTIKEL UTAMA</span>
                <h3 style="font-size:22px;">
                    Mengenal Teknik Komputer dan Jaringan sebagai Bidang Keahlian
                </h3>
                <p>
                    Teknik Komputer dan Jaringan merupakan bidang
                    pembelajaran yang berfokus pada komputer,
                    jaringan komunikasi, sistem operasi,
                    perangkat keras, dan teknologi informasi.
                </p>
                <div class="news-meta">TKJ ACADEMY · Materi Pembelajaran</div>
            </div>
        </article>

        <div style="display:flex;flex-direction:column;gap:15px;">

            <article class="news-card">
                <img
                    src="https://images.unsplash.com/photo-1581092921461-eab62e97a780?w=900"
                    alt="Peralatan teknologi"
                    style="height:150px;"
                    loading="lazy"
                >
                <div class="news-card-content">
                    <span class="category">PRAKTIK</span>
                    <h3>Belajar Mengenali Perangkat Komputer</h3>
                </div>
            </article>

            <article class="news-card">
                <img
                    src="https://images.unsplash.com/photo-1520869562399-e772f042f422?w=900"
                    alt="Ruang komputer"
                    style="height:150px;"
                    loading="lazy"
                >
                <div class="news-card-content">
                    <span class="category">TEKNOLOGI</span>
                    <h3>Peran Komputer dalam Kehidupan Modern</h3>
                </div>
            </article>

        </div>
    </div>
</section>

<!-- DAFTAR MATERI -->
<section id="daftar-materi" style="margin-bottom:50px;">

    <div class="section-heading">
        <h2>Materi Lengkap Teknik Komputer dan Jaringan</h2>
    </div>

    <p style="font-size:14px;color:#737d89;margin-bottom:25px;">
        Kumpulan materi pembelajaran TKJ dari dasar hingga
        pengenalan teknologi jaringan tingkat lanjut.
    </p>

    <!-- MATERI 1 -->
    <article class="news-card" style="margin-bottom:22px;">
        <div class="news-card-content" style="padding:25px;">
            <span class="category">BAB 01 · DASAR KOMPUTER</span>
            <h3 style="font-size:22px;">1. Pengertian Komputer</h3>

            <p>
                Komputer adalah perangkat elektronik yang menerima
                data, mengolah data berdasarkan instruksi,
                menyimpan informasi, dan menghasilkan keluaran
                yang dapat digunakan oleh manusia.
            </p>

            <h4 style="margin-top:18px;">Komponen utama komputer</h4>
            <ul style="padding-left:22px;">
                <li><b>Input:</b> perangkat untuk memasukkan data.</li>
                <li><b>Process:</b> bagian yang mengolah data.</li>
                <li><b>Output:</b> perangkat yang menampilkan hasil.</li>
                <li><b>Storage:</b> tempat penyimpanan data.</li>
            </ul>

            <h4 style="margin-top:18px;">Contoh perangkat komputer</h4>
            <p>
                Keyboard, mouse, monitor, motherboard,
                prosesor, RAM, SSD, HDD, dan power supply.
            </p>
        </div>
    </article>

    <!-- MATERI 2 -->
    <article class="news-card" style="margin-bottom:22px;">
        <div class="news-card-content" style="padding:25px;">
            <span class="category">BAB 02 · HARDWARE</span>
            <h3 style="font-size:22px;">2. Hardware Komputer</h3>

            <p>
                Hardware merupakan seluruh komponen fisik
                komputer yang dapat dilihat dan disentuh.
                Hardware bekerja sama agar komputer dapat
                menjalankan tugasnya.
            </p>

            <h4 style="margin-top:18px;">Jenis perangkat keras</h4>
            <ul style="padding-left:22px;">
                <li>Motherboard: papan utama penghubung komponen.</li>
                <li>Processor: menjalankan instruksi dan pemrosesan data.</li>
                <li>RAM: menyimpan data sementara saat komputer bekerja.</li>
                <li>SSD: menyimpan data menggunakan memori flash.</li>
                <li>HDD: menyimpan data menggunakan piringan magnetik.</li>
                <li>Power Supply: menyediakan daya listrik untuk komponen.</li>
                <li>GPU: memproses tampilan grafis.</li>
            </ul>
        </div>
    </article>

    <!-- MATERI 3 -->
    <article class="news-card" style="margin-bottom:22px;">
        <div class="news-card-content" style="padding:25px;">
            <span class="category">BAB 03 · SOFTWARE</span>
            <h3 style="font-size:22px;">3. Software Komputer</h3>

            <p>
                Software adalah kumpulan instruksi atau program
                yang digunakan untuk menjalankan fungsi tertentu
                pada komputer.
            </p>

            <h4 style="margin-top:18px;">Jenis software</h4>
            <ul style="padding-left:22px;">
                <li>Sistem operasi: Windows, Linux, dan macOS.</li>
                <li>Aplikasi perkantoran: pengolah kata dan spreadsheet.</li>
                <li>Browser: Chrome, Firefox, dan Edge.</li>
                <li>Software keamanan: aplikasi antivirus dan firewall.</li>
                <li>Software pengembangan: editor kode dan compiler.</li>
            </ul>
        </div>
    </article>

    <!-- MATERI 4 -->
    <article class="news-card" style="margin-bottom:22px;">
        <div class="news-card-content" style="padding:25px;">
            <span class="category">BAB 04 · JARINGAN KOMPUTER</span>
            <h3 style="font-size:22px;">4. Pengertian Jaringan Komputer</h3>

            <p>
                Jaringan komputer merupakan hubungan antara
                dua atau lebih perangkat agar dapat berkomunikasi,
                bertukar data, dan berbagi sumber daya.
            </p>

            <h4 style="margin-top:18px;">Jenis jaringan berdasarkan cakupan</h4>
            <ul style="padding-left:22px;">
                <li>PAN: Personal Area Network.</li>
                <li>LAN: Local Area Network.</li>
                <li>MAN: Metropolitan Area Network.</li>
                <li>WAN: Wide Area Network.</li>
                <li>Internet: jaringan global yang menghubungkan banyak jaringan.</li>
            </ul>

            <h4 style="margin-top:18px;">Manfaat jaringan</h4>
            <p>
                Berbagi file, menggunakan printer bersama,
                berkomunikasi, mengakses internet, dan
                mengelola sumber daya secara terpusat.
            </p>
        </div>
    </article>

    <!-- MATERI 5 -->
    <article class="news-card" style="margin-bottom:22px;">
        <div class="news-card-content" style="padding:25px;">
            <span class="category">BAB 05 · PERANGKAT JARINGAN</span>
            <h3 style="font-size:22px;">5. Perangkat Jaringan</h3>

            <p>
                Perangkat jaringan membantu menghubungkan
                komputer dan mengatur komunikasi data.
            </p>

            <ul style="padding-left:22px;">
                <li>Router: menghubungkan jaringan yang berbeda.</li>
                <li>Switch: menghubungkan perangkat dalam LAN.</li>
                <li>Hub: mengirim data ke semua port yang terhubung.</li>
                <li>Modem: mengubah sinyal sesuai teknologi koneksi.</li>
                <li>Access Point: menyediakan akses jaringan nirkabel.</li>
                <li>Repeater: membantu memperluas jangkauan sinyal.</li>
                <li>NIC: antarmuka jaringan pada perangkat.</li>
            </ul>
        </div>
    </article>

    <!-- MATERI 6 -->
    <article class="news-card" style="margin-bottom:22px;">
        <div class="news-card-content" style="padding:25px;">
            <span class="category">BAB 06 · IP ADDRESS</span>
            <h3 style="font-size:22px;">6. IP Address</h3>

            <p>
                IP Address adalah alamat logis yang digunakan
                untuk mengidentifikasi perangkat dalam jaringan IP.
            </p>

            <h4 style="margin-top:18px;">IPv4</h4>
            <p>
                IPv4 memiliki panjang 32 bit dan biasanya
                ditulis dalam empat bagian angka desimal.
            </p>

            <p><b>Contoh:</b> 192.168.1.10</p>

            <h4 style="margin-top:18px;">Jenis alamat IP</h4>
            <ul style="padding-left:22px;">
                <li>IP Public: alamat yang digunakan pada jaringan publik.</li>
                <li>IP Private: alamat untuk penggunaan jaringan privat.</li>
                <li>Static IP: alamat yang dikonfigurasi tetap.</li>
                <li>Dynamic IP: alamat yang dapat diberikan secara otomatis.</li>
            </ul>
        </div>
    </article>

    <!-- MATERI 7 -->
    <article class="news-card" style="margin-bottom:22px;">
        <div class="news-card-content" style="padding:25px;">
            <span class="category">BAB 07 · SUBNETTING</span>
            <h3 style="font-size:22px;">7. Subnetting</h3>

            <p>
                Subnetting merupakan teknik membagi satu
                jaringan IP menjadi beberapa jaringan yang
                lebih kecil.
            </p>

            <h4 style="margin-top:18px;">Contoh prefix CIDR</h4>

            <div style="overflow-x:auto;">
                <table style="width:100%;border-collapse:collapse;font-size:13px;">
                    <tr style="background:#eaf3fc;">
                        <th style="padding:10px;border:1px solid #ddd;">Prefix</th>
                        <th style="padding:10px;border:1px solid #ddd;">Total IP</th>
                        <th style="padding:10px;border:1px solid #ddd;">Host umum</th>
                    </tr>
                    <tr>
                        <td style="padding:10px;border:1px solid #ddd;">/24</td>
                        <td style="padding:10px;border:1px solid #ddd;">256</td>
                        <td style="padding:10px;border:1px solid #ddd;">254</td>
                    </tr>
                    <tr>
                        <td style="padding:10px;border:1px solid #ddd;">/25</td>
                        <td style="padding:10px;border:1px solid #ddd;">128</td>
                        <td style="padding:10px;border:1px solid #ddd;">126</td>
                    </tr>
                    <tr>
                        <td style="padding:10px;border:1px solid #ddd;">/28</td>
                        <td style="padding:10px;border:1px solid #ddd;">16</td>
                        <td style="padding:10px;border:1px solid #ddd;">14</td>
                    </tr>
                    <tr>
                        <td style="padding:10px;border:1px solid #ddd;">/30</td>
                        <td style="padding:10px;border:1px solid #ddd;">4</td>
                        <td style="padding:10px;border:1px solid #ddd;">2</td>
                    </tr>
                </table>
            </div>

            <p style="margin-top:15px;">
                Pada subnet IPv4 biasa, dua alamat umumnya
                digunakan untuk network address dan broadcast address.
            </p>
        </div>
    </article>

    <!-- MATERI 8 -->
    <article class="news-card" style="margin-bottom:22px;">
        <div class="news-card-content" style="padding:25px;">
            <span class="category">BAB 08 · TOPOLOGI</span>
            <h3 style="font-size:22px;">8. Topologi Jaringan</h3>

            <p>
                Topologi jaringan merupakan bentuk atau pola
                hubungan antarperangkat dalam sebuah jaringan.
            </p>

            <ul style="padding-left:22px;">
                <li>Star: perangkat terhubung ke titik pusat.</li>
                <li>Bus: perangkat menggunakan satu jalur utama.</li>
                <li>Ring: perangkat membentuk hubungan melingkar.</li>
                <li>Mesh: perangkat memiliki beberapa jalur koneksi.</li>
                <li>Tree: jaringan tersusun secara bertingkat.</li>
                <li>Hybrid: gabungan dari beberapa topologi.</li>
            </ul>
        </div>
    </article>

    <!-- MATERI 9 -->
    <article class="news-card" style="margin-bottom:22px;">
        <div class="news-card-content" style="padding:25px;">
            <span class="category">BAB 09 · SISTEM OPERASI JARINGAN</span>
            <h3 style="font-size:22px;">9. Sistem Operasi Jaringan</h3>

            <p>
                Sistem operasi jaringan merupakan sistem
                yang menyediakan layanan untuk mengelola
                perangkat dan sumber daya jaringan.
            </p>

            <ul style="padding-left:22px;">
                <li>Windows Server.</li>
                <li>Linux Server.</li>
                <li>Ubuntu Server.</li>
                <li>Debian.</li>
                <li>RouterOS.</li>
            </ul>
        </div>
    </article>

    <!-- MATERI 10 -->
    <article class="news-card" style="margin-bottom:22px;">
        <div class="news-card-content" style="padding:25px;">
            <span class="category">BAB 10 · KEAMANAN JARINGAN</span>
            <h3 style="font-size:22px;">10. Keamanan Jaringan</h3>

            <p>
                Keamanan jaringan adalah usaha melindungi
                perangkat, sistem, dan data dari akses
                yang tidak diizinkan.
            </p>

            <ul style="padding-left:22px;">
                <li>Firewall untuk menyaring lalu lintas jaringan.</li>
                <li>Enkripsi untuk melindungi informasi.</li>
                <li>Autentikasi untuk memverifikasi pengguna.</li>
                <li>Backup untuk menjaga ketersediaan data.</li>
                <li>Pembaruan sistem untuk memperbaiki keamanan.</li>
            </ul>
        </div>
    </article>

</section>
<!-- GALERI FOTO -->
<section id="galeri" style="margin-bottom:50px;">

    <div class="section-heading">
        <h2>Galeri Dunia TKJ</h2>
        <a href="#praktik">LIHAT PRAKTIKUM →</a>
    </div>

    <p style="font-size:14px;color:#737d89;margin-bottom:22px;">
        Dokumentasi visual perangkat komputer, infrastruktur jaringan,
        teknologi server, dan kegiatan pembelajaran.
    </p>

    <div class="gallery-grid">

        <figure>
            <img src="https://images.unsplash.com/photo-1518770660439-4636190af475?w=900" alt="Komponen elektronik komputer" loading="lazy">
            <figcaption>Komponen Elektronik Komputer</figcaption>
        </figure>

        <figure>
            <img src="https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=900" alt="Infrastruktur server" loading="lazy">
            <figcaption>Infrastruktur Server</figcaption>
        </figure>

        <figure>
            <img src="https://images.unsplash.com/photo-1544197150-b99a580bb7a8?w=900" alt="Perangkat jaringan" loading="lazy">
            <figcaption>Perangkat Jaringan Komputer</figcaption>
        </figure>

        <figure>
            <img src="https://images.unsplash.com/photo-1519389950473-47ba0277781c?w=900" alt="Kegiatan teknologi" loading="lazy">
            <figcaption>Kolaborasi Teknologi</figcaption>
        </figure>

        <figure>
            <img src="https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?w=900" alt="Praktik teknologi" loading="lazy">
            <figcaption>Praktik Teknologi</figcaption>
        </figure>

        <figure>
            <img src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?w=900" alt="Pembelajaran digital" loading="lazy">
            <figcaption>Pembelajaran Digital</figcaption>
        </figure>

        <figure>
            <img src="https://images.unsplash.com/photo-1563770660941-10a63607739e?w=900" alt="Perangkat komputer dan jaringan" loading="lazy">
            <figcaption>Perangkat Komputer</figcaption>
        </figure>

        <figure>
            <img src="https://images.unsplash.com/photo-1587202372775-e229f172b9d7?w=900" alt="Perakitan komputer" loading="lazy">
            <figcaption>Perakitan Komputer</figcaption>
        </figure>

    </div>
</section>

<!-- MATERI LANJUTAN -->
<section id="materi-lanjutan" style="margin-bottom:50px;">

    <div class="section-heading">
        <h2>Materi TKJ Lanjutan</h2>
    </div>

    <!-- BAB 11 -->
    <article class="news-card" style="margin-bottom:20px;">
        <div class="news-card-content" style="padding:24px;">
            <span class="category">BAB 11 · ROUTING</span>
            <h3 style="font-size:21px;">11. Routing dan Cara Kerjanya</h3>

            <p>
                Routing adalah proses menentukan jalur yang digunakan
                untuk mengirimkan paket data dari satu jaringan
                menuju jaringan lainnya.
            </p>

            <h4>Jenis routing</h4>
            <ul style="padding-left:22px;">
                <li>Static Routing: rute ditentukan secara manual.</li>
                <li>Dynamic Routing: rute dipelajari melalui protokol routing.</li>
                <li>Default Routing: rute untuk tujuan yang tidak memiliki rute lebih spesifik.</li>
            </ul>

            <h4>Contoh protokol routing</h4>
            <p>RIP, OSPF, dan BGP merupakan contoh protokol routing.</p>
        </div>
    </article>

    <!-- BAB 12 -->
    <article class="news-card" style="margin-bottom:20px;">
        <div class="news-card-content" style="padding:24px;">
            <span class="category">BAB 12 · DNS DAN DHCP</span>
            <h3 style="font-size:21px;">12. DNS dan DHCP</h3>

            <h4>DNS</h4>
            <p>
                Domain Name System menerjemahkan nama domain
                menjadi alamat IP sehingga pengguna lebih mudah
                mengakses layanan internet.
            </p>

            <h4>DHCP</h4>
            <p>
                Dynamic Host Configuration Protocol memberikan
                konfigurasi jaringan secara otomatis kepada
                perangkat yang terhubung.
            </p>

            <h4>Informasi yang dapat diberikan DHCP</h4>
            <ul style="padding-left:22px;">
                <li>IP Address.</li>
                <li>Subnet Mask.</li>
                <li>Default Gateway.</li>
                <li>DNS Server.</li>
            </ul>
        </div>
    </article>

    <!-- BAB 13 -->
    <article class="news-card" style="margin-bottom:20px;">
        <div class="news-card-content" style="padding:24px;">
            <span class="category">BAB 13 · VLAN</span>
            <h3 style="font-size:21px;">13. Virtual LAN</h3>

            <p>
                VLAN merupakan teknologi yang memungkinkan
                satu jaringan fisik dibagi menjadi beberapa
                jaringan logis.
            </p>

            <h4>Manfaat VLAN</h4>
            <ul style="padding-left:22px;">
                <li>Memisahkan kelompok perangkat.</li>
                <li>Membantu pengelolaan jaringan.</li>
                <li>Mengatur segmentasi jaringan.</li>
                <li>Mendukung penerapan kebijakan keamanan.</li>
            </ul>
        </div>
    </article>

    <!-- BAB 14 -->
    <article class="news-card" style="margin-bottom:20px;">
        <div class="news-card-content" style="padding:24px;">
            <span class="category">BAB 14 · WIRELESS</span>
            <h3 style="font-size:21px;">14. Jaringan Wireless</h3>

            <p>
                Jaringan wireless merupakan jaringan yang
                menggunakan media nirkabel untuk menghubungkan
                perangkat.
            </p>

            <h4>Teknologi wireless</h4>
            <ul style="padding-left:22px;">
                <li>Wi-Fi.</li>
                <li>Bluetooth.</li>
                <li>Hotspot.</li>
                <li>Wireless Access Point.</li>
            </ul>

            <p>
                Jaringan wireless mempermudah mobilitas,
                tetapi tetap perlu memperhatikan keamanan
                dan kualitas sinyal.
            </p>
        </div>
    </article>

    <!-- BAB 15 -->
    <article class="news-card" style="margin-bottom:20px;">
        <div class="news-card-content" style="padding:24px;">
            <span class="category">BAB 15 · LINUX</span>
            <h3 style="font-size:21px;">15. Dasar Linux untuk TKJ</h3>

            <p>
                Linux merupakan sistem operasi yang banyak
                digunakan pada server, perangkat jaringan,
                komputer, dan lingkungan pengembangan.
            </p>

            <h4>Contoh perintah dasar</h4>

            <div class="terminal-box">
                <p>$ pwd</p>
                <p>$ ls</p>
                <p>$ cd Documents</p>
                <p>$ mkdir latihan</p>
                <p>$ ip addr</p>
                <p>$ ping 127.0.0.1</p>
            </div>

            <p>
                Perintah tersebut dapat digunakan untuk
                mengenali direktori, file, dan informasi
                jaringan pada sistem Linux.
            </p>
        </div>
    </article>

    <!-- BAB 16 -->
    <article class="news-card" style="margin-bottom:20px;">
        <div class="news-card-content" style="padding:24px;">
            <span class="category">BAB 16 · TROUBLESHOOTING</span>
            <h3 style="font-size:21px;">16. Troubleshooting Jaringan</h3>

            <p>
                Troubleshooting merupakan proses mengidentifikasi,
                menganalisis, dan memperbaiki gangguan pada
                komputer maupun jaringan.
            </p>

            <h4>Contoh masalah jaringan</h4>
            <ul style="padding-left:22px;">
                <li>Komputer tidak mendapatkan alamat IP.</li>
                <li>Koneksi Wi-Fi terhubung tetapi tidak ada internet.</li>
                <li>Kabel jaringan tidak terdeteksi.</li>
                <li>DNS tidak dapat menerjemahkan nama domain.</li>
                <li>Gateway tidak dapat dijangkau.</li>
            </ul>

            <h4>Alur pemeriksaan</h4>
            <ol style="padding-left:22px;">
                <li>Identifikasi gejala masalah.</li>
                <li>Periksa koneksi fisik dan indikator perangkat.</li>
                <li>Periksa konfigurasi IP.</li>
                <li>Uji konektivitas.</li>
                <li>Catat hasil dan lakukan perbaikan sesuai penyebab.</li>
            </ol>
        </div>
    </article>

</section>

<!-- PRAKTIKUM -->
<section id="praktik" style="margin-bottom:50px;">

    <div class="section-heading">
        <h2>Praktikum dan Kegiatan Pembelajaran</h2>
    </div>

    <div class="news-grid">

        <article class="news-card">
            <img src="https://images.unsplash.com/photo-1581092921461-eab62e97a780?w=900" alt="Peralatan praktik" loading="lazy">
            <div class="news-card-content">
                <span class="category">PRAKTIKUM 01</span>
                <h3>Mengenal Komponen Komputer</h3>
                <p>Identifikasi fungsi motherboard, RAM, prosesor, penyimpanan, dan perangkat pendukung.</p>
            </div>
        </article>

        <article class="news-card">
            <img src="https://images.unsplash.com/photo-1544197150-b99a580bb7a8?w=900" alt="Perangkat jaringan" loading="lazy">
            <div class="news-card-content">
                <span class="category">PRAKTIKUM 02</span>
                <h3>Pengenalan Perangkat Jaringan</h3>
                <p>Pelajari fungsi router, switch, modem, access point, dan kabel jaringan.</p>
            </div>
        </article>

        <article class="news-card">
            <img src="https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=900" alt="Server jaringan" loading="lazy">
            <div class="news-card-content">
                <span class="category">PRAKTIKUM 03</span>
                <h3>Pengenalan Server</h3>
                <p>Pelajari konsep server, client, dan layanan jaringan melalui simulasi.</p>
            </div>
        </article>

    </div>
</section>

<!-- STYLE TAMBAHAN GALERI -->
<style>
.gallery-grid {
    display: grid;
    grid-template-columns: repeat(4,1fr);
    gap: 16px;
}

.gallery-grid figure {
    margin: 0;
    background: white;
    border: 1px solid #e5e9ef;
    border-radius: 7px;
    overflow: hidden;
}

.gallery-grid img {
    width: 100%;
    height: 165px;
    object-fit: cover;
    transition: transform .3s;
}

.gallery-grid figure:hover img {
    transform: scale(1.05);
}

.gallery-grid figcaption {
    padding: 11px;
    font-size: 12px;
    font-weight: 600;
}

.terminal-box {
    background: #15202d;
    color: #8fe5a5;
    padding: 18px;
    border-radius: 6px;
    margin: 15px 0;
    font-family: monospace;
    overflow-x: auto;
}

.terminal-box p {
    margin: 5px 0;
}

@media(max-width:850px) {
    .gallery-grid {
        grid-template-columns: repeat(2,1fr);
    }
}

@media(max-width:480px) {
    .gallery-grid {
        grid-template-columns: 1fr 1fr;
        gap: 9px;
    }

    .gallery-grid img {
        height: 125px;
    }

    .gallery-grid figcaption {
        font-size: 10px;
    }
}
</style>
<!-- PANEL INFORMASI TAMBAHAN -->
<section class="portal-bottom">
  <div class="portal-box" id="tentang">
    <span class="category">TENTANG KAMI</span>
    <h2>Selamat Datang di TKJ ACADEMY</h2>
    <p>
      TKJ ACADEMY merupakan website pembelajaran Teknik Komputer dan
      Jaringan (TKJ) yang dibuat sebagai media belajar digital bagi
      siswa SMK Islam Assalam.
    </p>
    <p>
      Website ini menyediakan materi komputer, jaringan, perangkat
      keras, sistem operasi, konfigurasi jaringan, keamanan jaringan,
      serta berbagai kegiatan praktik yang dapat dipelajari secara
      bertahap.
    </p>
    <p>
      Kami berharap website ini dapat membantu siswa memahami dunia
      teknologi informasi dan meningkatkan keterampilan di bidang TKJ.
    </p>
  </div>

  <aside class="portal-box">
    <span class="category">MATERI POPULER</span>
    <h2>Jelajahi Pembelajaran</h2>
    <ul class="popular-list">
      <li><a href="#daftar-materi">Dasar-Dasar Komputer</a></li>
      <li><a href="#daftar-materi">Jaringan Komputer</a></li>
      <li><a href="#daftar-materi">IP Address dan Subnetting</a></li>
      <li><a href="#materi-lanjutan">Konfigurasi Routing</a></li>
      <li><a href="#materi-lanjutan">Linux dan Terminal</a></li>
      <li><a href="#praktik">Kegiatan Praktik TKJ</a></li>
    </ul>
  </aside>
</section>

<!-- KUIS TKJ -->
<section class="quiz-section" id="kuis">
  <div class="section-heading">
    <div>
      <span class="category">UJI PEMAHAMAN</span>
      <h2>Latihan Soal TKJ</h2>
      <p>Kerjakan soal berikut untuk menguji pemahamanmu.</p>
    </div>
  </div>

  <div class="quiz-box">
    <div class="quiz-question">
      <h3>1. Apa kepanjangan dari LAN?</h3>
      <label><input type="radio" name="q1" value="a"> Large Area Network</label>
      <label><input type="radio" name="q1" value="b"> Local Area Network</label>
      <label><input type="radio" name="q1" value="c"> Long Access Network</label>
    </div>

    <div class="quiz-question">
      <h3>2. Perangkat yang digunakan untuk menghubungkan beberapa perangkat dalam jaringan LAN adalah?</h3>
      <label><input type="radio" name="q2" value="a"> Switch</label>
      <label><input type="radio" name="q2" value="b"> Printer</label>
      <label><input type="radio" name="q2" value="c"> Scanner</label>
    </div>

    <div class="quiz-question">
      <h3>3. Berapa jumlah alamat IP pada subnet /24?</h3>
      <label><input type="radio" name="q3" value="a"> 128 alamat</label>
      <label><input type="radio" name="q3" value="b"> 64 alamat</label>
      <label><input type="radio" name="q3" value="c"> 256 alamat</label>
    </div>

    <div class="quiz-question">
      <h3>4. Apa fungsi utama DNS?</h3>
      <label><input type="radio" name="q4" value="a"> Menerjemahkan nama domain menjadi alamat IP</label>
      <label><input type="radio" name="q4" value="b"> Membersihkan virus komputer</label>
      <label><input type="radio" name="q4" value="c"> Mengatur kecerahan layar</label>
    </div>

    <div class="quiz-question">
      <h3>5. Apa fungsi firewall dalam jaringan?</h3>
      <label><input type="radio" name="q5" value="a"> Memperbesar kapasitas RAM</label>
      <label><input type="radio" name="q5" value="b"> Membantu mengatur dan menyaring lalu lintas jaringan</label>
      <label><input type="radio" name="q5" value="c"> Mengganti sistem operasi</label>
    </div>

    <button class="quiz-button" onclick="checkQuiz()">Periksa Jawaban</button>
    <div class="quiz-result" id="quizResult"></div>
  </div>
</section>

<!-- PENUTUP CONTAINER UTAMA -->
</div>

<!-- FOOTER -->
<footer class="site-footer">
  <div class="footer-inner">
    <div>
      <h2>TKJ ACADEMY</h2>
      <p>Media pembelajaran Teknik Komputer dan Jaringan.</p>
      <p>SMK Islam Assalam</p>
    </div>

    <div>
      <h3>Navigasi</h3>
      <a href="#beranda">Beranda</a>
      <a href="#berita">Berita</a>
      <a href="#materi">Materi</a>
      <a href="#galeri">Galeri</a>
      <a href="#tentang">Tentang</a>
    </div>

    <div>
      <h3>Informasi</h3>
      <p>Website edukasi TKJ</p>
      <p>Belajar teknologi dari dasar.</p>
    </div>
  </div>

  <div class="footer-bottom">
    © <span id="currentYear"></span> TKJ ACADEMY — SMK Islam Assalam.
    All Rights Reserved.
  </div>
</footer>

<button class="back-top" id="backTop" onclick="goToTop()" title="Kembali ke atas">
  ↑
</button>

<!-- STYLE TAMBAHAN -->
<style>
.portal-bottom {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 25px;
  margin: 45px 0;
}

.portal-box {
  background: #fff;
  border: 1px solid #e7eaf0;
  padding: 28px;
  border-radius: 8px;
}

.portal-box h2 {
  font-size: 23px;
  margin: 12px 0;
  color: #172b4d;
}

.portal-box p {
  color: #5d6878;
  line-height: 1.9;
  margin-bottom: 12px;
}

.popular-list {
  list-style: none;
  padding: 0;
  margin: 15px 0 0;
}

.popular-list li {
  border-bottom: 1px solid #edf0f4;
  padding: 12px 0;
}

.popular-list a {
  color: #263b5b;
  text-decoration: none;
  font-weight: 600;
}

.popular-list a:hover {
  color: #0878d1;
}

.quiz-section {
  margin: 45px 0;
}

.quiz-box {
  background: #fff;
  border: 1px solid #e5e9ef;
  border-radius: 8px;
  padding: 25px;
}

.quiz-question {
  padding: 18px 0;
  border-bottom: 1px solid #edf0f4;
}

.quiz-question h3 {
  font-size: 16px;
  color: #172b4d;
  margin-bottom: 13px;
}

.quiz-question label {
  display: block;
  padding: 8px 0;
  color: #596579;
  cursor: pointer;
}

.quiz-question input {
  margin-right: 8px;
  accent-color: #0878d1;
}

.quiz-button {
  margin-top: 22px;
  background: #0878d1;
  color: white;
  border: none;
  padding: 13px 23px;
  border-radius: 5px;
  font-weight: bold;
  cursor: pointer;
}

.quiz-button:hover {
  background: #075fa7;
}

.quiz-result {
  margin-top: 18px;
  font-weight: bold;
  line-height: 1.7;
}

.site-footer {
  background: #10233f;
  color: #fff;
  margin-top: 55px;
}

.footer-inner {
  max-width: 1200px;
  margin: auto;
  padding: 45px 20px;
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: 35px;
}

.footer-inner h2 {
  font-size: 25px;
  margin-bottom: 12px;
}

.footer-inner h3 {
  margin-bottom: 15px;
}

.footer-inner p,
.footer-inner a {
  display: block;
  color: #c6d0df;
  font-size: 14px;
  line-height: 1.9;
  text-decoration: none;
}

.footer-inner a:hover {
  color: #fff;
}

.footer-bottom {
  border-top: 1px solid #30435d;
  text-align: center;
  padding: 18px;
  color: #c6d0df;
  font-size: 13px;
}

.back-top {
  position: fixed;
  right: 22px;
  bottom: 22px;
  width: 45px;
  height: 45px;
  border: none;
  border-radius: 50%;
  background: #0878d1;
  color: white;
  font-size: 24px;
  cursor: pointer;
  box-shadow: 0 4px 15px #0003;
  z-index: 99;
}

@media (max-width: 768px) {
  .portal-bottom {
    grid-template-columns: 1fr;
  }

  .footer-inner {
    grid-template-columns: 1fr;
    gap: 25px;
  }

  .portal-box {
    padding: 20px;
  }
}
</style>

<!-- JAVASCRIPT -->
<script>
function toggleSearch() {
  const panel = document.getElementById("searchPanel");
  if (panel) {
    panel.classList.toggle("show");
  }
}

function toggleMenu() {
  const menu = document.getElementById("navMenu");
  if (menu) {
    menu.classList.toggle("show");
  }
}

function searchWebsite(event) {
  event.preventDefault();

  const input = document.querySelector("#searchForm input");
  const keyword = input ? input.value.trim().toLowerCase() : "";

  if (!keyword) {
    alert("Masukkan kata kunci pencarian terlebih dahulu.");
    return;
  }

  const cards = document.querySelectorAll(
    ".news-card, .article-card, .gallery-item"
  );

  let found = null;

  cards.forEach(card => {
    card.style.outline = "";
    card.style.outlineOffset = "";
    if (!found && card.innerText.toLowerCase().includes(keyword)) {
      found = card;
    }
  });

  if (found) {
    found.scrollIntoView({
      behavior: "smooth",
      block: "center"
    });

    found.style.outline = "3px solid #0878d1";
    found.style.outlineOffset = "5px";

    setTimeout(() => {
      found.style.outline = "";
      found.style.outlineOffset = "";
    }, 3000);
  } else {
    alert("Materi atau berita tidak ditemukan. Coba kata kunci lain.");
  }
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
    result.innerHTML =
      "Masih ada " + unanswered +
      " soal yang belum dijawab. Lengkapi semua soal dahulu.";
    return;
  }

  result.innerHTML =
    "Nilai kamu: " + score + " dari 5 soal.<br>" +
    (score === 5
      ? "Hebat! Semua jawaban benar."
      : "Tetap semangat belajar TKJ. Coba pelajari kembali materi yang tersedia.");
}

function goToTop() {
  window.scrollTo({
    top: 0,
    behavior: "smooth"
  });
}

document.getElementById("currentYear").textContent =
  new Date().getFullYear();
</script>

</body>
</html>
