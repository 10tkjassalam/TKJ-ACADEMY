# Pembelajaran TKJ
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="TKJ ACADEMY - Portal Pembelajaran Teknik Komputer dan Jaringan">
<title>TKJ ACADEMY | SMK Islam Assalam</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/lenis@1.3.11/dist/lenis.css">

<style>
:root {
  --blue: #1747e8;
  --dark: #101828;
  --gray: #667085;
  --light: #f5f7fb;
  --white: #ffffff;
  --line: #e8ebf2;
  --radius: 22px;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: auto;
}

body {
  font-family: 'DM Sans', sans-serif;
  color: var(--dark);
  background: var(--white);
  overflow-x: hidden;
}

a {
  text-decoration: none;
  color: inherit;
}

button {
  font: inherit;
  border: none;
  cursor: pointer;
}

.container {
  width: min(1240px, 90%);
  margin: auto;
}

/* PRELOADER */

.preloader {
  position: fixed;
  inset: 0;
  z-index: 9999;
  background: var(--blue);
  display: grid;
  place-items: center;
  color: white;
}

.preloader h1 {
  font-family: 'Manrope', sans-serif;
  font-size: clamp(35px, 8vw, 80px);
  font-weight: 800;
  letter-spacing: -4px;
}

/* NAVIGATION */

.navbar {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 100;
  padding: 25px 0;
  color: white;
  transition: .35s ease;
}

.navbar.scrolled {
  position: fixed;
  background: rgba(255,255,255,.96);
  backdrop-filter: blur(18px);
  color: var(--dark);
  padding: 15px 0;
  box-shadow: 0 5px 30px rgba(0,0,0,.06);
}

.nav-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
}

.brand img {
  width: 48px;
  height: 48px;
  object-fit: contain;
}

.brand-text strong {
  display: block;
  font-size: 17px;
  font-weight: 800;
}

.brand-text span {
  font-size: 10px;
  letter-spacing: 1.5px;
  opacity: .75;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 34px;
}

.nav-links a {
  font-size: 13px;
  font-weight: 600;
  transition: .3s;
}

.nav-links a:hover {
  opacity: .65;
}

.nav-cta {
  background: white;
  color: var(--blue);
  padding: 13px 21px;
  border-radius: 50px;
  font-size: 12px;
  font-weight: 800;
}

.menu-toggle {
  display: none;
  color: inherit;
  background: transparent;
  font-size: 27px;
}

/* HERO */

.hero {
  position: relative;
  min-height: 790px;
  background: #102d77;
  color: white;
  display: flex;
  align-items: center;
  overflow: hidden;
}

.hero::before {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(
    90deg,
    rgba(8,24,65,.95) 0%,
    rgba(8,24,65,.78) 48%,
    rgba(8,24,65,.18) 100%
  );
  z-index: 1;
}

.hero-image {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
}

.hero-content {
  position: relative;
  z-index: 2;
  padding-top: 95px;
  max-width: 850px;
}

.hero-label {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  border: 1px solid rgba(255,255,255,.35);
  padding: 10px 16px;
  border-radius: 50px;
  font-size: 11px;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  margin-bottom: 30px;
}

.hero-label::before {
  content: "";
  width: 7px;
  height: 7px;
  background: #7df2bd;
  border-radius: 50%;
}

.hero h1 {
  font-family: 'Manrope', sans-serif;
  font-size: clamp(48px, 7.5vw, 100px);
  line-height: .99;
  letter-spacing: -5px;
  font-weight: 800;
  max-width: 850px;
}

.hero h1 span {
  color: #8eb1ff;
}

.hero-description {
  max-width: 540px;
  margin-top: 28px;
  font-size: 16px;
  line-height: 1.8;
  color: rgba(255,255,255,.8);
}

.hero-actions {
  display: flex;
  gap: 14px;
  margin-top: 35px;
  flex-wrap: wrap;
}

.btn-primary {
  background: white;
  color: var(--blue);
  padding: 17px 25px;
  border-radius: 50px;
  font-weight: 800;
  font-size: 13px;
  transition: .3s;
}

.btn-primary:hover {
  transform: translateY(-4px);
}

.btn-outline {
  color: white;
  border: 1px solid rgba(255,255,255,.5);
  padding: 17px 25px;
  border-radius: 50px;
  font-size: 13px;
  font-weight: 700;
  transition: .3s;
}

.btn-outline:hover {
  background: white;
  color: var(--blue);
}

.hero-bottom {
  position: absolute;
  z-index: 2;
  bottom: 35px;
  left: 5%;
  right: 5%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 11px;
  color: rgba(255,255,255,.75);
  letter-spacing: 1px;
}

/* INTRO */

.intro {
  padding: 120px 0;
  background: white;
}

.intro-grid {
  display: grid;
  grid-template-columns: .85fr 1.15fr;
  gap: 90px;
  align-items: start;
}

.section-label {
  font-size: 11px;
  color: var(--blue);
  font-weight: 800;
  letter-spacing: 2px;
  text-transform: uppercase;
  margin-bottom: 24px;
}

.intro h2 {
  font-family: 'Manrope', sans-serif;
  font-size: clamp(35px, 4vw, 56px);
  line-height: 1.12;
  letter-spacing: -2.5px;
}

.intro-right p {
  font-size: 16px;
  color: var(--gray);
  line-height: 1.9;
  margin-bottom: 25px;
}

.text-link {
  display: inline-flex;
  gap: 12px;
  align-items: center;
  color: var(--blue);
  font-weight: 800;
  font-size: 13px;
  border-bottom: 1px solid var(--blue);
  padding-bottom: 8px;
}

/* RESPONSIVE */

@media(max-width: 850px) {
  .nav-links {
    position: absolute;
    top: 85px;
    left: 5%;
    width: 90%;
    background: white;
    color: var(--dark);
    padding: 25px;
    border-radius: 18px;
    display: none;
    flex-direction: column;
    align-items: flex-start;
    gap: 24px;
    box-shadow: 0 15px 40px rgba(0,0,0,.12);
  }

  .nav-links.active {
    display: flex;
  }

  .nav-cta {
    background: var(--blue);
    color: white;
  }

  .menu-toggle {
    display: block;
  }

  .hero {
    min-height: 720px;
  }

  .hero h1 {
    letter-spacing: -2.5px;
  }

  .intro-grid {
    grid-template-columns: 1fr;
    gap: 35px;
  }
}

@media(max-width: 500px) {
  .hero {
    min-height: 680px;
  }

  .hero-description {
    font-size: 14px;
  }

  .hero-bottom {
    font-size: 9px;
  }

  .intro {
    padding: 80px 0;
  }
}
</style>
</head>

<body>

<div class="preloader">
  <h1>TKJ.</h1>
</div>

<header class="navbar">
  <div class="container nav-inner">

    <a href="#" class="brand">
      <img src="logo-smk.png" alt="Logo SMK Islam Assalam">
      <div class="brand-text">
        <strong>TKJ ACADEMY</strong>
        <span>SMK ISLAM ASSALAM</span>
      </div>
    </a>

    <nav class="nav-links" id="navLinks">
      <a href="#home">Beranda</a>
      <a href="#about">Tentang</a>
      <a href="#materi">Pembelajaran</a>
      <a href="#praktikum">Praktikum</a>
      <a href="#galeri">Galeri</a>
      <a href="#kontak">Kontak</a>
    </nav>

    <a href="#materi" class="nav-cta">Mulai Belajar ↗</a>

    <button class="menu-toggle" id="menuToggle">
      ☰
    </button>

  </div>
</header>

<main>

<section class="hero" id="home">

  <img
    src="gedung-sekolah.jpg"
    alt="Gedung asli SMK Islam Assalam"
    class="hero-image"
  >

  <div class="container hero-content">

    <div class="hero-label">
      Technical Education Platform
    </div>

    <h1>
      Explore The<br>
      World Of <span>Technology.</span>
    </h1>

    <p class="hero-description">
      Selamat datang di TKJ ACADEMY.
      Platform pembelajaran Teknik Komputer dan Jaringan
      untuk mengembangkan pengetahuan, keterampilan,
      dan kreativitas di dunia teknologi.
    </p>

    <div class="hero-actions">
      <a href="#materi" class="btn-primary">
        Explore Learning ↗
      </a>

      <a href="#about" class="btn-outline">
        Discover More
      </a>
    </div>

  </div>

  <div class="hero-bottom">
    <span>SMK ISLAM ASSALAM</span>
    <span>LEARN · BUILD · CONNECT</span>
  </div>

</section>

<section class="intro" id="about">

  <div class="container intro-grid">

    <div>
      <div class="section-label">
        / ABOUT TKJ ACADEMY
      </div>

      <h2>
        Learning Today.<br>
        Building Tomorrow.
      </h2>
    </div>

    <div class="intro-right">

      <p>
        TKJ ACADEMY merupakan media pembelajaran
        Teknik Komputer dan Jaringan yang dirancang
        untuk membantu siswa memahami teknologi
        informasi dan jaringan komputer secara
        bertahap, mulai dari dasar hingga praktik.
      </p>

      <p>
        Melalui materi, simulasi, praktikum,
        dan evaluasi, siswa dapat mengembangkan
        kemampuan teknis yang dibutuhkan
        di era digital.
      </p>

      <a href="#materi" class="text-link">
        Explore Our Learning Platform ↗
      </a>

    </div>

  </div>

</section>
<!-- PROGRAM UNGGULAN -->

<section class="program-section" id="program">
<style>
.program-section {
  padding: 110px 0;
  background: #f5f7fb;
}

.program-heading {
  display: flex;
  justify-content: space-between;
  align-items: end;
  gap: 30px;
  margin-bottom: 55px;
}

.program-heading h2 {
  font: 800 clamp(35px,5vw,60px)/1.1 'Manrope',sans-serif;
  letter-spacing: -2px;
  max-width: 650px;
}

.program-heading p {
  color: #667085;
  max-width: 330px;
  line-height: 1.8;
  font-size: 14px;
}

.program-grid {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 22px;
}

.program-card {
  background: white;
  padding: 35px;
  border-radius: 20px;
  min-height: 300px;
  transition: .4s;
  border: 1px solid #edf0f5;
}

.program-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 25px 50px rgba(16,24,40,.08);
}

.program-icon {
  width: 60px;
  height: 60px;
  border-radius: 16px;
  background: #edf2ff;
  color: #1747e8;
  display: grid;
  place-items: center;
  font-size: 28px;
  margin-bottom: 45px;
}

.program-card h3 {
  font: 800 21px 'Manrope',sans-serif;
  margin-bottom: 15px;
}

.program-card p {
  color: #667085;
  font-size: 14px;
  line-height: 1.8;
}

.program-number {
  color: #1747e8;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 2px;
  margin-bottom: 15px;
}

@media(max-width:800px) {
  .program-grid {grid-template-columns:1fr;}
  .program-heading {flex-direction:column;align-items:start;}
}
</style>

<div class="container">

  <div class="program-heading">
    <div>
      <div class="section-label">/ OUR PROGRAM</div>
      <h2>Discover Your Technical Potential.</h2>
    </div>
    <p>
      Pelajari berbagai bidang keahlian TKJ
      melalui materi terstruktur dan pengalaman
      pembelajaran yang menarik.
    </p>
  </div>

  <div class="program-grid">

    <article class="program-card">
      <div class="program-number">01 / NETWORKING</div>
      <div class="program-icon">🌐</div>
      <h3>Computer Networking</h3>
      <p>
        Mengenal konsep jaringan komputer,
        topologi, IP Address, subnetting,
        dan konfigurasi jaringan.
      </p>
    </article>

    <article class="program-card">
      <div class="program-number">02 / HARDWARE</div>
      <div class="program-icon">💻</div>
      <h3>Computer Hardware</h3>
      <p>
        Memahami komponen komputer,
        fungsi perangkat keras, perakitan,
        dan pemeliharaan perangkat.
      </p>
    </article>

    <article class="program-card">
      <div class="program-number">03 / SYSTEM</div>
      <div class="program-icon">⚙️</div>
      <h3>Operating System</h3>
      <p>
        Belajar sistem operasi, instalasi,
        konfigurasi, manajemen file,
        dan administrasi sistem.
      </p>
    </article>

    <article class="program-card">
      <div class="program-number">04 / SECURITY</div>
      <div class="program-icon">🔐</div>
      <h3>Cyber Security</h3>
      <p>
        Memahami keamanan digital,
        perlindungan akun, keamanan jaringan,
        dan etika penggunaan teknologi.
      </p>
    </article>

    <article class="program-card">
      <div class="program-number">05 / SERVER</div>
      <div class="program-icon">🖥️</div>
      <h3>Server Administration</h3>
      <p>
        Mengenal server, layanan jaringan,
        Linux, DNS, DHCP, dan web server.
      </p>
    </article>

    <article class="program-card">
      <div class="program-number">06 / DEVELOPMENT</div>
      <div class="program-icon">⌨️</div>
      <h3>Web Development</h3>
      <p>
        Mempelajari HTML, CSS, JavaScript,
        dan pembuatan website interaktif.
      </p>
    </article>

  </div>
</div>
</section>


<!-- STATISTIK -->

<section class="stats-section">
<style>
.stats-section {
  background: #1747e8;
  color: white;
  padding: 75px 0;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(4,1fr);
  gap: 30px;
}

.stat-item {
  border-left: 1px solid rgba(255,255,255,.3);
  padding-left: 25px;
}

.stat-item h2 {
  font: 800 clamp(30px,4vw,50px) 'Manrope',sans-serif;
  margin-bottom: 8px;
}

.stat-item p {
  color: rgba(255,255,255,.75);
  font-size: 13px;
}

@media(max-width:650px) {
  .stats-grid {grid-template-columns:repeat(2,1fr);}
}
</style>

<div class="container stats-grid">

  <div class="stat-item">
    <h2>01</h2>
    <p>Learning Platform</p>
  </div>

  <div class="stat-item">
    <h2>16+</h2>
    <p>Materi Pembelajaran</p>
  </div>

  <div class="stat-item">
    <h2>06</h2>
    <p>Bidang Keahlian</p>
  </div>

  <div class="stat-item">
    <h2>TKJ</h2>
    <p>Technology Education</p>
  </div>

</div>
</section>
<section class="learning-section" id="materi">

<style>
.learning-section {
  padding: 115px 0;
  background: white;
}

.learning-title {
  margin-bottom: 50px;
}

.learning-title h2 {
  font: 800 clamp(36px,5vw,62px)/1.1 'Manrope',sans-serif;
  letter-spacing: -2px;
  max-width: 700px;
}

.learning-title p {
  color: #667085;
  margin-top: 18px;
  line-height: 1.8;
}

.learning-grid {
  display: grid;
  grid-template-columns: repeat(2,1fr);
  gap: 18px;
}

.lesson-card {
  border: 1px solid #e8ebf2;
  padding: 28px;
  border-radius: 18px;
  display: flex;
  gap: 22px;
  align-items: center;
  transition: .3s;
}

.lesson-card:hover {
  border-color: #1747e8;
  transform: translateY(-5px);
  box-shadow: 0 15px 35px rgba(23,71,232,.08);
}

.lesson-num {
  width: 55px;
  height: 55px;
  flex-shrink: 0;
  border-radius: 15px;
  background: #edf2ff;
  display: grid;
  place-items: center;
  color: #1747e8;
  font-weight: 800;
}

.lesson-info h3 {
  font: 800 17px 'Manrope',sans-serif;
  margin-bottom: 8px;
}

.lesson-info p {
  font-size: 13px;
  color: #667085;
  line-height: 1.7;
}

.lesson-tag {
  display: inline-block;
  color: #1747e8;
  font-size: 10px;
  font-weight: 800;
  margin-top: 10px;
  letter-spacing: 1px;
}

@media(max-width:700px) {
  .learning-grid {grid-template-columns:1fr;}
}
</style>

<div class="container">

  <div class="learning-title">
    <div class="section-label">/ LEARNING CENTER</div>
    <h2>Explore Our Learning Materials.</h2>
    <p>
      Materi pembelajaran Teknik Komputer dan Jaringan
      yang disusun untuk mendukung proses belajar siswa.
    </p>
  </div>

  <div class="learning-grid">

    <article class="lesson-card">
      <div class="lesson-num">01</div>
      <div class="lesson-info">
        <h3>Pengenalan TKJ</h3>
        <p>Pengertian, ruang lingkup, dan perkembangan teknologi jaringan.</p>
        <span class="lesson-tag">DASAR TKJ</span>
      </div>
    </article>

    <article class="lesson-card">
      <div class="lesson-num">02</div>
      <div class="lesson-info">
        <h3>Dasar Komputer</h3>
        <p>Konsep komputer, sistem input, proses, output, dan penyimpanan.</p>
        <span class="lesson-tag">KOMPUTER</span>
      </div>
    </article>

    <article class="lesson-card">
      <div class="lesson-num">03</div>
      <div class="lesson-info">
        <h3>Hardware Komputer</h3>
        <p>CPU, RAM, motherboard, storage, PSU, dan perangkat lainnya.</p>
        <span class="lesson-tag">HARDWARE</span>
      </div>
    </article>

    <article class="lesson-card">
      <div class="lesson-num">04</div>
      <div class="lesson-info">
        <h3>Software Komputer</h3>
        <p>Jenis perangkat lunak, aplikasi, driver, dan utilitas.</p>
        <span class="lesson-tag">SOFTWARE</span>
      </div>
    </article>

    <article class="lesson-card">
      <div class="lesson-num">05</div>
      <div class="lesson-info">
        <h3>Sistem Operasi</h3>
        <p>Windows, Linux, instalasi, konfigurasi, dan administrasi.</p>
        <span class="lesson-tag">OPERATING SYSTEM</span>
      </div>
    </article>

    <article class="lesson-card">
      <div class="lesson-num">06</div>
      <div class="lesson-info">
        <h3>Dasar Jaringan</h3>
        <p>LAN, MAN, WAN, PAN, dan konsep komunikasi data.</p>
        <span class="lesson-tag">NETWORKING</span>
      </div>
    </article>

    <article class="lesson-card">
      <div class="lesson-num">07</div>
      <div class="lesson-info">
        <h3>Topologi Jaringan</h3>
        <p>Bus, Star, Ring, Mesh, Tree, dan Hybrid.</p>
        <span class="lesson-tag">NETWORK TOPOLOGY</span>
      </div>
    </article>

    <article class="lesson-card">
      <div class="lesson-num">08</div>
      <div class="lesson-info">
        <h3>IP Address</h3>
        <p>IPv4, IPv6, kelas IP, network ID, dan host ID.</p>
        <span class="lesson-tag">IP ADDRESSING</span>
      </div>
    </article>

    <article class="lesson-card">
      <div class="lesson-num">09</div>
      <div class="lesson-info">
        <h3>Subnetting</h3>
        <p>Subnet mask, CIDR, network address, dan broadcast address.</p>
        <span class="lesson-tag">SUBNETTING</span>
      </div>
    </article>

    <article class="lesson-card">
      <div class="lesson-num">10</div>
      <div class="lesson-info">
        <h3>Perangkat Jaringan</h3>
        <p>Router, switch, hub, access point, modem, dan repeater.</p>
        <span class="lesson-tag">NETWORK DEVICES</span>
      </div>
    </article>

    <article class="lesson-card">
      <div class="lesson-num">11</div>
      <div class="lesson-info">
        <h3>Media Transmisi</h3>
        <p>Kabel UTP, fiber optik, dan jaringan wireless.</p>
        <span class="lesson-tag">TRANSMISSION MEDIA</span>
      </div>
    </article>

    <article class="lesson-card">
      <div class="lesson-num">12</div>
      <div class="lesson-info">
        <h3>Protokol Jaringan</h3>
        <p>TCP/IP, HTTP, HTTPS, DNS, DHCP, dan FTP.</p>
        <span class="lesson-tag">NETWORK PROTOCOL</span>
      </div>
    </article>

    <article class="lesson-card">
      <div class="lesson-num">13</div>
      <div class="lesson-info">
        <h3>Administrasi Server</h3>
        <p>Pengelolaan server, layanan, dan konfigurasi dasar.</p>
        <span class="lesson-tag">SERVER</span>
      </div>
    </article>

    <article class="lesson-card">
      <div class="lesson-num">14</div>
      <div class="lesson-info">
        <h3>Cyber Security</h3>
        <p>Keamanan informasi, autentikasi, dan perlindungan jaringan.</p>
        <span class="lesson-tag">SECURITY</span>
      </div>
    </article>

    <article class="lesson-card">
      <div class="lesson-num">15</div>
      <div class="lesson-info">
        <h3>Web Development</h3>
        <p>HTML, CSS, JavaScript, dan pengembangan website.</p>
        <span class="lesson-tag">WEB DEVELOPMENT</span>
      </div>
    </article>

    <article class="lesson-card">
      <div class="lesson-num">16</div>
      <div class="lesson-info">
        <h3>Troubleshooting</h3>
        <p>Analisis masalah komputer dan pemecahan gangguan jaringan.</p>
        <span class="lesson-tag">PRAKTIKUM</span>
      </div>
    </article>

  </div>
</div>
</section>
<section class="practice-section" id="praktikum">

<style>
.practice-section {
  background: #f5f7fb;
  padding: 110px 0;
}

.practice-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 55px;
  align-items: center;
}

.practice-image {
  height: 480px;
  border-radius: 24px;
  overflow: hidden;
}

.practice-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.practice-content h2 {
  font: 800 clamp(35px,5vw,58px)/1.1 'Manrope',sans-serif;
  letter-spacing: -2px;
  margin-bottom: 22px;
}

.practice-content p {
  color: #667085;
  line-height: 1.9;
  margin-bottom: 25px;
}

.practice-list {
  display: grid;
  gap: 15px;
}

.practice-list div {
  background: white;
  padding: 18px;
  border-radius: 12px;
  font-size: 14px;
  font-weight: 700;
}

.gallery-section {
  padding: 110px 0;
  background: white;
}

.gallery-grid {
  display: grid;
  grid-template-columns: 1.3fr 1fr 1fr;
  grid-template-rows: 230px 230px;
  gap: 15px;
}

.gallery-item {
  overflow: hidden;
  border-radius: 18px;
  background: #edf2ff;
}

.gallery-item:first-child {
  grid-row: span 2;
}

.gallery-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: .5s;
}

.gallery-item:hover img {
  transform: scale(1.06);
}

@media(max-width:750px) {
  .practice-grid {grid-template-columns:1fr;}
  .practice-image {height:300px;}
  .gallery-grid {
    grid-template-columns:1fr 1fr;
    grid-template-rows:200px 200px 200px;
  }
  .gallery-item:first-child {grid-row:auto;}
}
</style>

<div class="container practice-grid">

  <div class="practice-image">
    <img src="praktikum-tkj.jpg" alt="Kegiatan praktikum TKJ">
  </div>

  <div class="practice-content">
    <div class="section-label">/ PRACTICAL LEARNING</div>
    <h2>Learn By Doing.</h2>
    <p>
      Pembelajaran TKJ tidak hanya tentang teori.
      Siswa juga perlu memahami bagaimana perangkat
      komputer dan jaringan bekerja melalui kegiatan
      praktik yang terarah.
    </p>

    <div class="practice-list">
      <div>01 — Instalasi sistem operasi</div>
      <div>02 — Konfigurasi jaringan LAN</div>
      <div>03 — Praktik subnetting</div>
      <div>04 — Konfigurasi router dan switch</div>
    </div>
  </div>

</div>
</section>

<section class="gallery-section" id="galeri">

<div class="container">

  <div class="section-label">/ SCHOOL & ACTIVITIES</div>

  <div class="learning-title">
    <h2>Explore Our Environment.</h2>
    <p>Dokumentasi lingkungan dan kegiatan pembelajaran.</p>
  </div>

  <div class="gallery-grid">

    <div class="gallery-item">
      <img src="gedung-sekolah.jpg" alt="Gedung sekolah">
    </div>

    <div class="gallery-item">
      <img src="praktikum-tkj.jpg" alt="Praktikum komputer">
    </div>

    <div class="gallery-item">
      <img src="lab-komputer.jpg" alt="Laboratorium komputer">
    </div>

    <div class="gallery-item">
      <img src="kegiatan-sekolah.jpg" alt="Kegiatan sekolah">
    </div>

    <div class="gallery-item">
      <img src="jaringan-komputer.jpg" alt="Pembelajaran jaringan">
    </div>

  </div>

</div>
</section>

<section class="quiz-section" id="evaluasi">

<style>
.quiz-section {
  padding: 100px 0;
  background: #102d77;
  color: white;
}

.quiz-box {
  max-width: 850px;
  margin: auto;
  text-align: center;
}

.quiz-box h2 {
  font: 800 clamp(35px,5vw,60px)/1.1 'Manrope',sans-serif;
  margin-bottom: 20px;
}

.quiz-box p {
  color: rgba(255,255,255,.75);
  line-height: 1.8;
  margin-bottom: 30px;
}

.quiz-button {
  background: white;
  color: #1747e8;
  padding: 16px 27px;
  border-radius: 50px;
  font-weight: 800;
}
</style>

<div class="container quiz-box">
  <div class="section-label" style="color:#a9c1ff">
    / KNOWLEDGE CHECK
  </div>

  <h2>Test Your Knowledge.</h2>

  <p>
    Evaluasi pemahaman melalui latihan soal
    dan kuis seputar Teknik Komputer dan Jaringan.
  </p>

  <button class="quiz-button" onclick="openQuiz()">
    Mulai Evaluasi ↗
  </button>
</div>

<div id="quizContainer" style="
display:none;
max-width:650px;
margin:40px auto 0;
padding:30px;
background:white;
color:#101828;
border-radius:20px;
width:90%;
">
  <h3 id="questionText"></h3>
  <div id="answerOptions" style="display:grid;gap:12px;margin-top:25px"></div>
  <p id="quizResult" style="margin-top:20px"></p>
  <button onclick="nextQuestion()" style="
  margin-top:20px;
  padding:13px 20px;
  background:#1747e8;
  color:white;
  border-radius:10px;
  ">Selanjutnya</button>
</div>

</section>
<footer id="kontak">

<style>
footer {
  background: #0b1428;
  color: white;
  padding: 85px 0 25px;
}

.footer-grid {
  display: grid;
  grid-template-columns: 1.5fr 1fr 1fr;
  gap: 50px;
  padding-bottom: 65px;
}

.footer-brand {
  font: 800 30px 'Manrope',sans-serif;
  margin-bottom: 18px;
}

.footer-about {
  color: #98a2b3;
  line-height: 1.9;
  max-width: 350px;
  font-size: 13px;
}

.footer-column h3 {
  font-size: 14px;
  margin-bottom: 22px;
}

.footer-column a {
  display: block;
  color: #98a2b3;
  font-size: 13px;
  margin-bottom: 15px;
}

.footer-column a:hover {
  color: white;
}

.footer-bottom {
  border-top: 1px solid rgba(255,255,255,.12);
  padding-top: 25px;
  display: flex;
  justify-content: space-between;
  gap: 15px;
  color: #98a2b3;
  font-size: 11px;
}

@media(max-width:700px) {
  .footer-grid {grid-template-columns:1fr;}
  .footer-bottom {flex-direction:column;}
}
</style>

<div class="container">

  <div class="footer-grid">

    <div>
      <div class="footer-brand">TKJ ACADEMY.</div>
      <p class="footer-about">
        Platform pembelajaran Teknik Komputer dan
        Jaringan SMK Islam Assalam.
        Belajar teknologi, membangun keterampilan,
        dan mempersiapkan masa depan digital.
      </p>
    </div>

    <div class="footer-column">
      <h3>Navigation</h3>
      <a href="#home">Beranda</a>
      <a href="#about">Tentang</a>
      <a href="#materi">Materi</a>
      <a href="#praktikum">Praktikum</a>
      <a href="#galeri">Galeri</a>
    </div>

    <div class="footer-column">
      <h3>Learning</h3>
      <a href="#materi">Computer Networking</a>
      <a href="#materi">Cyber Security</a>
      <a href="#materi">Operating System</a>
      <a href="#materi">Web Development</a>
      <a href="#evaluasi">Evaluasi</a>
    </div>

  </div>

  <div class="footer-bottom">
    <span>© 2026 TKJ ACADEMY. All Rights Reserved.</span>
    <span>SMK ISLAM ASSALAM · LEARN BUILD CONNECT</span>
  </div>

</div>
</footer>


<!-- LIBRARY GSAP -->

<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.14.2/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.14.2/ScrollTrigger.min.js"></script>

<!-- LIBRARY LENIS -->

<script src="https://cdn.jsdelivr.net/npm/lenis@1.3.11/dist/lenis.min.js"></script>

<script>

// NAVBAR

const navbar = document.querySelector('.navbar');

window.addEventListener('scroll', () => {
  navbar.classList.toggle('scrolled', window.scrollY > 60);
});

// MOBILE MENU

document.getElementById('menuToggle').addEventListener('click', () => {
  document.getElementById('navLinks').classList.toggle('active');
});

document.querySelectorAll('.nav-links a').forEach(link => {
  link.addEventListener('click', () => {
    document.getElementById('navLinks').classList.remove('active');
  });
});

// LENIS SMOOTH SCROLL

const lenis = new Lenis({
  duration: 1.15,
  smoothWheel: true,
  wheelMultiplier: 0.9
});

function raf(time) {
  lenis.raf(time);
  requestAnimationFrame(raf);
}

requestAnimationFrame(raf);

// GSAP

gsap.registerPlugin(ScrollTrigger);

// PRELOADER

window.addEventListener('load', () => {

  gsap.to('.preloader', {
    yPercent: -100,
    duration: 1,
    delay: .3,
    ease: 'power4.inOut'
  });

  gsap.from('.hero-label', {
    opacity: 0,
    y: 30,
    duration: 1,
    delay: .7
  });

  gsap.from('.hero h1', {
    opacity: 0,
    y: 70,
    duration: 1.2,
    delay: .8,
    ease: 'power4.out'
  });

  gsap.from('.hero-description, .hero-actions', {
    opacity: 0,
    y: 30,
    duration: 1,
    delay: 1.1,
    stagger: .2
  });

});

// SCROLL REVEAL

gsap.utils.toArray(
  '.program-card, .lesson-card, .stat-item, .practice-content, .gallery-item'
).forEach((element, index) => {

  gsap.from(element, {
    scrollTrigger: {
      trigger: element,
      start: 'top 88%',
      once: true
    },
    opacity: 0,
    y: 45,
    duration: .8,
    delay: (index % 3) * .08,
    ease: 'power3.out'
  });

});

// HERO IMAGE PARALLAX

gsap.to('.hero-image', {
  yPercent: 12,
  ease: 'none',
  scrollTrigger: {
    trigger: '.hero',
    start: 'top top',
    end: 'bottom top',
    scrub: true
  }
});

// QUIZ

const questions = [
  {
    q: 'Apa fungsi utama router?',
    a: [
      'Menghubungkan jaringan yang berbeda',
      'Mencetak dokumen',
      'Menyimpan file',
      'Menampilkan gambar'
    ],
    correct: 0
  },
  {
    q: 'Berapakah jumlah alamat IP pada subnet /28?',
    a: ['8', '16', '32', '64'],
    correct: 1
  },
  {
    q: 'Apa kepanjangan dari LAN?',
    a: [
      'Large Access Network',
      'Local Area Network',
      'Long Area Node',
      'Linked Access Network'
    ],
    correct: 1
  }
];

let currentQuestion = 0;
let score = 0;
let answered = false;

function openQuiz() {
  document.getElementById('quizContainer').style.display = 'block';
  currentQuestion = 0;
  score = 0;
  showQuestion();
  document.getElementById('quizContainer').scrollIntoView({
    behavior: 'smooth',
    block: 'center'
  });
}

function showQuestion() {
  answered = false;

  const q = questions[currentQuestion];

  document.getElementById('questionText').textContent =
    `${currentQuestion + 1}. ${q.q}`;

  document.getElementById('quizResult').textContent = '';

  const container = document.getElementById('answerOptions');
  container.innerHTML = '';

  q.a.forEach((answer, index) => {
    const button = document.createElement('button');

    button.textContent = answer;
    button.style.cssText = `
      padding:15px;
      border:1px solid #e8ebf2;
      background:white;
      border-radius:10px;
      text-align:left;
      cursor:pointer;
    `;

    button.onclick = () => selectAnswer(index, button);

    container.appendChild(button);
  });
}

function selectAnswer(index, button) {
  if (answered) return;

  answered = true;

  if (index === questions[currentQuestion].correct) {
    score++;
    document.getElementById('quizResult').textContent = 'Benar! Jawaban kamu tepat.';
  } else {
    document.getElementById('quizResult').textContent =
      'Belum tepat. Pelajari kembali materi tersebut.';
  }

  button.style.borderColor = '#1747e8';
  button.style.background = '#edf2ff';
}

function nextQuestion() {
  if (!answered) {
    document.getElementById('quizResult').textContent =
      'Pilih jawaban terlebih dahulu.';
    return;
  }

  currentQuestion++;

  if (currentQuestion < questions.length) {
    showQuestion();
  } else {
    document.getElementById('questionText').textContent =
      'Evaluasi selesai!';

    document.getElementById('answerOptions').innerHTML = '';

    document.getElementById('quizResult').textContent =
      `Nilai kamu: ${score} dari ${questions.length}.`;

    document.querySelector('#quizContainer button').textContent =
      'Ulangi Kuis';

    document.querySelector('#quizContainer button').onclick = () => {
      document.querySelector('#quizContainer button').textContent =
        'Selanjutnya';
      document.querySelector('#quizContainer button').onclick =
        nextQuestion;
      openQuiz();
    };
  }
}

</script>

</body>
</html>
