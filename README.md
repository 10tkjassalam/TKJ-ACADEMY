# pembelajaran TKJ
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="TKJ ACADEMY - Portal pembelajaran Teknik Komputer dan Jaringan.">
<title>TKJ ACADEMY | Portal Pembelajaran</title>

<style>
:root {
  --navy:#102b50;
  --blue:#0877bd;
  --orange:#f28b25;
  --ink:#252b33;
  --muted:#6d7784;
  --line:#e7eaf0;
  --bg:#f4f6f9;
}

* {
  box-sizing:border-box;
}

html {
  scroll-behavior:smooth;
}

body {
  margin:0;
  background:var(--bg);
  color:var(--ink);
  font:15px/1.75 Arial,Helvetica,sans-serif;
}

a {
  color:inherit;
  text-decoration:none;
}

button,input {
  font:inherit;
}

.topbar {
  background:#17191d;
  color:#e9edf2;
  font-size:12px;
}

.topinner {
  max-width:1180px;
  margin:auto;
  padding:8px 18px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:12px;
}

.social {
  display:flex;
  gap:15px;
}

.pmb {
  background:var(--orange);
  color:#fff;
  padding:5px 12px;
  border-radius:2px;
  font-weight:bold;
}

.masthead {
  background:#fff;
  border-bottom:1px solid var(--line);
}

.mastinner {
  max-width:1180px;
  margin:auto;
  min-height:108px;
  padding:16px 18px;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:20px;
}

.brand {
  display:flex;
  align-items:center;
  gap:14px;
  margin:auto;
}

.brand img {
  width:66px;
  height:66px;
  object-fit:contain;
}

.brandname strong {
  display:block;
  font-size:25px;
  letter-spacing:1.5px;
  color:var(--navy);
  line-height:1.2;
}

.brandname span {
  font-size:11px;
  letter-spacing:2px;
  color:#758092;
}

.tools {
  display:flex;
  gap:12px;
  align-items:center;
}

.iconbtn {
  border:0;
  background:transparent;
  font-size:25px;
  cursor:pointer;
  color:#283647;
  padding:5px;
}

.navwrap {
  background:#fff;
  border-bottom:3px solid var(--orange);
}

.nav {
  max-width:1180px;
  margin:auto;
  padding:0 18px;
  display:flex;
  align-items:center;
  min-height:48px;
}

.nav a,.nav button {
  padding:13px 14px;
  border:0;
  background:none;
  color:#333;
  font-weight:bold;
  font-size:12px;
  text-transform:uppercase;
  cursor:pointer;
}

.nav a:hover,.nav button:hover,.nav .active {
  background:var(--blue);
  color:#fff;
}

.dropdown {
  position:relative;
}

.dropmenu {
  display:none;
  position:absolute;
  z-index:10;
  top:100%;
  left:0;
  background:#fff;
  min-width:220px;
  box-shadow:0 8px 24px #14253a24;
  border-top:3px solid var(--orange);
}

.dropdown.open .dropmenu {
  display:block;
}

.dropmenu a {
  display:block;
  padding:9px 15px;
  text-transform:none;
  border-bottom:1px solid var(--line);
  font-weight:normal;
}

.mobile-nav {
  display:none;
}

.hero {
  background:linear-gradient(
    112deg,
    #075a9b 0%,
    #087fc0 55%,
    #f28b25 100%
  );
  color:#fff;
}

.hero-inner {
  max-width:1180px;
  margin:auto;
  padding:34px 18px 31px;
}

.eyebrow {
  font-size:11px;
  text-transform:uppercase;
  letter-spacing:2px;
}

.hero h1 {
  font-size:31px;
  line-height:1.25;
  margin:7px 0 8px;
  max-width:780px;
}

.crumb {
  font-size:12px;
}

.page {
  max-width:1180px;
  margin:28px auto;
  padding:0 18px;
}

.layout {
  display:grid;
  grid-template-columns:minmax(0,2fr) minmax(260px,.86fr);
  gap:28px;
}

.article,.sidebox,.card {
  background:#fff;
  border:1px solid var(--line);
}

.article {
  padding:25px 28px;
}

.meta {
  font-size:12px;
  color:#8a929d;
  border-bottom:1px solid var(--line);
  padding-bottom:13px;
  margin-bottom:18px;
}

.article h2 {
  font-size:25px;
  line-height:1.35;
  color:var(--navy);
  margin:23px 0 10px;
}

.article h3 {
  font-size:19px;
  color:var(--navy);
  margin:24px 0 7px;
}

.article p {
  margin:0 0 14px;
}

.article ul,.article ol {
  padding-left:23px;
}

.article li {
  margin:5px 0;
}

.cover {
  width:100%;
  max-height:390px;
  object-fit:cover;
  display:block;
  margin:4px 0 20px;
  background:#e9eef4;
}

.callout {
  background:#eef7fc;
  border-left:4px solid var(--blue);
  padding:13px 16px;
  margin:18px 0;
}

.code {
  background:#172333;
  color:#e8f1fa;
  border-radius:4px;
  padding:14px;
  overflow:auto;
  font:13px/1.6 Consolas,monospace;
  white-space:pre-wrap;
}
</style>
</head>

<style>
.sidebox {
  padding:18px;
  margin-bottom:20px;
}

.sidebox h3,.section-title {
  margin:0 0 16px;
  padding-bottom:10px;
  border-bottom:2px solid var(--orange);
  font-size:17px;
  color:var(--navy);
}

.sideitem {
  display:flex;
  gap:11px;
  padding:10px 0;
  border-bottom:1px solid var(--line);
  align-items:center;
}

.thumb {
  width:76px;
  height:58px;
  object-fit:cover;
  background:#e7edf3;
}

.sideitem strong {
  font-size:12px;
  line-height:1.4;
  display:block;
}

.sideitem small {
  color:#929aa4;
  font-size:10px;
}

.section {
  margin-top:32px;
}

.cards {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:18px;
}

.card {
  overflow:hidden;
  transition:.2s;
}

.card:hover {
  transform:translateY(-3px);
  box-shadow:0 8px 22px #12243a12;
}

.card img {
  width:100%;
  height:155px;
  object-fit:cover;
}

.cardbody {
  padding:14px;
}

.cardbody small {
  color:#8b949f;
  font-size:10px;
}

.cardbody h3 {
  font-size:16px;
  line-height:1.35;
  margin:6px 0;
  color:var(--navy);
}

.cardbody p {
  font-size:12px;
  color:var(--muted);
}

.searchpanel {
  display:none;
  max-width:1180px;
  margin:auto;
  padding:12px 18px;
}

.searchpanel.show {
  display:flex;
  gap:8px;
}

.searchpanel input {
  width:100%;
  padding:10px;
  border:1px solid var(--line);
}

.searchpanel button {
  border:0;
  background:var(--blue);
  color:white;
  padding:0 16px;
}

.footer {
  background:#172333;
  color:#d8e0e9;
  margin-top:45px;
}

.footinner {
  max-width:1180px;
  margin:auto;
  padding:35px 18px;
  display:grid;
  grid-template-columns:2fr 1fr 1fr;
  gap:30px;
}

.footer h3 {
  color:white;
  font-size:16px;
}

.footer p,.footer a {
  font-size:12px;
  color:#b9c4d0;
}

.footer a {
  display:block;
  margin:5px 0;
}

.copyright {
  border-top:1px solid #344253;
  text-align:center;
  padding:13px;
  font-size:11px;
}

.notice {
  font-size:12px;
  color:#697586;
  background:#fff;
  padding:12px 15px;
  border:1px solid var(--line);
  margin-top:18px;
}

@media(max-width:800px) {
  .mastinner {
    min-height:84px;
  }

  .brand img {
    width:52px;
    height:52px;
  }

  .brandname strong {
    font-size:20px;
  }

  .navwrap {
    display:none;
  }

  .mobile-nav {
    display:none;
    background:white;
    padding:8px 18px;
  }

  .mobile-nav.show {
    display:grid;
    grid-template-columns:1fr 1fr;
  }

  .hero-inner {
    padding:25px 18px;
  }

  .hero h1 {
    font-size:25px;
  }

  .layout {
    grid-template-columns:1fr;
  }

  .article {
    padding:20px;
  }

  .cards {
    grid-template-columns:repeat(2,1fr);
  }

  .footinner {
    grid-template-columns:1fr 1fr;
  }
}

@media(max-width:480px) {
  .cards {
    grid-template-columns:1fr;
  }

  .article h2 {
    font-size:21px;
  }

  .footinner {
    grid-template-columns:1fr;
  }
}
</style>

<body>

<div class="topbar">
  <div class="topinner">
    <div class="social">
      <a href="#tentang">Facebook</a>
      <a href="#tentang">Instagram</a>
      <a href="#tentang">YouTube</a>
    </div>
    <a class="pmb" href="#materi">PORTAL PEMBELAJARAN</a>
  </div>
</div>

<header class="masthead">
  <div class="mastinner">
    <div class="brand">
      <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/3f/Placeholder_view_vector.svg/120px-Placeholder_view_vector.svg.png" alt="Logo sekolah">
      <div class="brandname">
        <strong>TKJ ACADEMY</strong>
        <span>TEKNOLOGI KOMPUTER & JARINGAN</span>
      </div>
    </div>

    <div class="tools">
      <button class="iconbtn" onclick="toggleSearch()">⌕</button>
      <button class="iconbtn" onclick="toggleMobile()">☰</button>
    </div>
  </div>

  <div class="searchpanel" id="searchPanel">
    <input id="searchInput" placeholder="Cari materi TKJ...">
    <button onclick="searchMaterial()">Cari</button>
  </div>
</header>

<nav class="navwrap">
  <div class="nav">
    <a class="active" href="#beranda">Beranda</a>

    <div class="dropdown" id="materiDrop">
      <button onclick="toggleDrop()">Materi TKJ ▾</button>

      <div class="dropmenu">
        <a href="#jaringan">Jaringan Komputer</a>
        <a href="#osi">Model OSI & TCP/IP</a>
        <a href="#subnet">Subnetting & CIDR</a>
        <a href="#hardware">Hardware</a>
        <a href="#linux">Linux</a>
        <a href="#mikrotik">MikroTik</a>
        <a href="#keamanan">Keamanan Siber</a>
      </div>
    </div>

    <a href="#praktik">Praktikum</a>
    <a href="#latihan">Latihan Soal</a>
    <a href="#tentang">Tentang</a>
  </div>
</nav>

<nav class="mobile-nav" id="mobileNav">
  <a href="#beranda">Beranda</a>
  <a href="#jaringan">Jaringan Komputer</a>
  <a href="#osi">OSI & TCP/IP</a>
  <a href="#subnet">Subnetting</a>
  <a href="#hardware">Hardware</a>
  <a href="#linux">Linux</a>
  <a href="#mikrotik">MikroTik</a>
  <a href="#keamanan">Keamanan Siber</a>
  <a href="#praktik">Praktikum</a>
  <a href="#latihan">Latihan Soal</a>
</nav>

<section class="hero" id="beranda">
  <div class="hero-inner">
    <div class="eyebrow">Pusat Informasi & Pembelajaran</div>
    <h1>Belajar Teknik Komputer dan Jaringan</h1>
    <div class="crumb">
      Beranda › Materi Pembelajaran › TKJ Academy
    </div>
  </div>
</section>

<main class="page">
<div class="layout">

<article class="article">

<div class="meta">
28 DESEMBER 2026 | REDAKSI TKJ ACADEMY | PEMBELAJARAN
</div>

<img class="cover"
src="https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=1200&q=85"
alt="Komponen komputer">

<h2>Selamat Datang di TKJ ACADEMY</h2>

<p>
TKJ ACADEMY merupakan portal pembelajaran yang disusun
untuk membantu siswa memahami dunia Teknik Komputer
dan Jaringan. Materi disajikan mulai dari konsep dasar,
perangkat jaringan, sistem operasi, administrasi server,
hingga pengenalan keamanan siber.
</p>

<p>
Belajar TKJ bukan hanya menghafal nama perangkat.
Seorang teknisi perlu memahami cara kerja sistem,
mampu melakukan konfigurasi, membaca gejala gangguan,
melakukan pengujian, serta mendokumentasikan hasilnya.
</p>

<div class="callout">
<strong>Catatan belajar:</strong>
Lakukan setiap praktik hanya pada perangkat dan jaringan
milik sendiri atau yang sudah mendapat izin.
</div>

<h2 id="jaringan">1. Dasar-Dasar Jaringan Komputer</h2>

<p>
Jaringan komputer adalah hubungan antara dua atau lebih
perangkat yang memungkinkan pertukaran data dan
penggunaan sumber daya bersama.
</p>

<h3>Manfaat jaringan komputer</h3>
<ul>
<li>Berbagi file dan informasi.</li>
<li>Berbagi printer dan penyimpanan jaringan.</li>
<li>Mempermudah komunikasi.</li>
<li>Mengelola layanan secara terpusat.</li>
<li>Mendukung akses internet.</li>
</ul>

<h3>Jenis jaringan berdasarkan jangkauan</h3>

<p>
<strong>PAN:</strong> jaringan pribadi jarak dekat.
<strong>LAN:</strong> jaringan lokal di rumah, sekolah,
atau kantor.
<strong>MAN:</strong> jaringan dalam wilayah kota.
<strong>WAN:</strong> jaringan dengan jangkauan geografis luas.
</p>

<h3>Perangkat jaringan</h3>
<ul>
<li><strong>Router:</strong> meneruskan paket antarjaringan.</li>
<li><strong>Switch:</strong> menghubungkan perangkat dalam LAN.</li>
<li><strong>Access Point:</strong> menyediakan koneksi nirkabel.</li>
<li><strong>Modem/ONT:</strong> perangkat akses jaringan penyedia layanan.</li>
<li><strong>NIC:</strong> antarmuka jaringan pada komputer.</li>
<li><strong>Repeater:</strong> membantu memperluas jangkauan sinyal.</li>
</ul>

<h2 id="osi">2. Model OSI dan TCP/IP</h2>

<p>
Model OSI membagi proses komunikasi jaringan menjadi
tujuh lapisan agar fungsi jaringan lebih mudah dipelajari.
</p>

<ol>
<li><strong>Physical:</strong> pengiriman bit melalui media fisik.</li>
<li><strong>Data Link:</strong> frame dan alamat MAC.</li>
<li><strong>Network:</strong> pengalamatan IP dan routing.</li>
<li><strong>Transport:</strong> komunikasi TCP dan UDP.</li>
<li><strong>Session:</strong> pengelolaan sesi komunikasi.</li>
<li><strong>Presentation:</strong> format dan enkripsi data.</li>
<li><strong>Application:</strong> layanan jaringan untuk aplikasi.</li>
</ol>

<p>
Model TCP/IP sering dijelaskan dalam empat lapisan:
Network Access, Internet, Transport, dan Application.
</p>

<h2 id="subnet">3. IP Address, Subnetting, dan CIDR</h2>

<p>
IP address adalah alamat logis untuk mengidentifikasi
antarmuka perangkat dalam jaringan IP.
IPv4 memiliki panjang 32 bit.
</p>

<div class="code">
IP Address : 192.168.1.10
Prefix     : /24
Subnet Mask: 255.255.255.0
Network ID : 192.168.1.0
Broadcast  : 192.168.1.255
Host umum  : 192.168.1.1 - 192.168.1.254
</div>

<h3>Contoh jumlah alamat IPv4</h3>
<ul>
<li>/24 = 256 alamat total, umumnya 254 host.</li>
<li>/25 = 128 alamat total, umumnya 126 host.</li>
<li>/28 = 16 alamat total, umumnya 14 host.</li>
<li>/30 = 4 alamat total, umumnya 2 host.</li>
</ul>

<p>
Rumus jumlah alamat adalah 2 pangkat jumlah bit host.
Pada subnet IPv4 konvensional, alamat network dan
broadcast tidak digunakan untuk host biasa.
</p>

<h2 id="hardware">4. Hardware Komputer</h2>

<p>
Hardware adalah komponen fisik komputer. Komponen utama
meliputi motherboard, prosesor, RAM, media penyimpanan,
power supply, kartu grafis, dan sistem pendingin.
</p>

<ul>
<li><strong>CPU:</strong> mengeksekusi instruksi.</li>
<li><strong>RAM:</strong> menyimpan data sementara.</li>
<li><strong>SSD/HDD:</strong> menyimpan sistem dan file.</li>
<li><strong>Motherboard:</strong> menghubungkan komponen.</li>
<li><strong>PSU:</strong> memasok daya listrik.</li>
</ul>

<h2>5. Software dan Sistem Operasi</h2>

<p>
Software adalah kumpulan instruksi yang mengatur kerja
komputer. Sistem operasi mengelola perangkat keras,
proses, memori, file, dan layanan sistem.
Contohnya Windows, GNU/Linux, dan macOS.
</p>

<h2 id="linux">6. Pengenalan Linux</h2>

<p>
Linux merupakan keluarga sistem operasi berbasis kernel
Linux. Linux sering digunakan dalam pembelajaran server
dan jaringan.
</p>

<div class="code">
pwd       # melihat direktori aktif
ls        # melihat isi direktori
cd        # berpindah direktori
mkdir lab # membuat folder lab
ip addr   # melihat informasi jaringan
ping 8.8.8.8  # menguji konektivitas
</div>

<p>
Pelajari fungsi perintah sebelum menjalankannya.
Perhatikan hak akses administrator dan jangan
menjalankan perintah yang belum dipahami.
</p>

<h2 id="mikrotik">7. Dasar MikroTik dan Routing</h2>

<p>
MikroTik RouterOS menyediakan fitur routing, firewall,
DHCP, NAT, VPN, dan pengelolaan bandwidth.
</p>

<ul>
<li>Alamat IP pada interface.</li>
<li>Default gateway dan tabel routing.</li>
<li>DHCP server.</li>
<li>NAT untuk translasi alamat jaringan.</li>
<li>Firewall untuk mengatur lalu lintas.</li>
</ul>

<h2>8. Administrasi Server</h2>

<p>
Server menyediakan layanan kepada klien.
Contoh layanan yang umum dipelajari adalah web server,
DNS, DHCP, file server, dan database server.
Administrator perlu memperhatikan pembaruan sistem,
hak akses, pencadangan, dan dokumentasi.
</p>

<h2>9. Web Development</h2>

<p>
Website dasar dibangun menggunakan HTML untuk struktur,
CSS untuk tampilan, dan JavaScript untuk interaksi.
</p>

<div class="code">
&lt;!DOCTYPE html&gt;
&lt;html lang="id"&gt;
&lt;head&gt;
  &lt;meta charset="UTF-8"&gt;
  &lt;title&gt;Website Pertamaku&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
  &lt;h1&gt;Halo, dunia!&lt;/h1&gt;
  &lt;p&gt;Saya sedang belajar HTML.&lt;/p&gt;
&lt;/body&gt;
&lt;/html&gt;
</div>

<h2>10. Database dan SQL</h2>

<p>
Database digunakan untuk menyimpan data secara terstruktur.
SQL digunakan untuk membuat, membaca, memperbarui,
dan menghapus data pada basis data relasional.
</p>

<div class="code">
SELECT nama, kelas
FROM siswa
WHERE kelas = 'XI TKJ'
ORDER BY nama;
</div>

<h2 id="keamanan">11. Dasar Keamanan Siber</h2>

<p>
Keamanan siber berfokus pada perlindungan perangkat,
jaringan, aplikasi, dan data dari akses yang tidak sah.
</p>

<ul>
<li><strong>Confidentiality:</strong> informasi hanya dapat diakses pihak berwenang.</li>
<li><strong>Integrity:</strong> informasi tetap akurat.</li>
<li><strong>Availability:</strong> sistem tersedia saat dibutuhkan.</li>
</ul>

<p>
Kebiasaan keamanan dasar meliputi penggunaan kata sandi
unik, autentikasi multifaktor, pembaruan perangkat lunak,
pencadangan data, dan kewaspadaan terhadap phishing.
</p>

<h2 id="praktik">12. Praktikum TKJ</h2>

<ol>
<li>Mengidentifikasi perangkat jaringan.</li>
<li>Membuat diagram jaringan sederhana.</li>
<li>Mengatur IP pada jaringan latihan.</li>
<li>Menguji konektivitas menggunakan ping.</li>
<li>Mengamati informasi jaringan.</li>
<li>Menyusun laporan praktik.</li>
</ol>

<div class="callout">
<strong>Format laporan praktik:</strong>
Judul kegiatan, tujuan, dasar teori, alat dan bahan,
langkah kerja, hasil pengamatan, analisis, kesimpulan,
serta dokumentasi.
</div>

<h2 id="latihan">13. Latihan Soal Mandiri</h2>

<ol>
<li>Apa perbedaan router dan switch?</li>
<li>Sebutkan tujuh lapisan model OSI.</li>
<li>Berapa jumlah alamat total pada prefix /28?</li>
<li>Apa fungsi DHCP dalam jaringan?</li>
<li>Mengapa pencadangan data penting?</li>
</ol>

<p>
Diskusikan jawaban bersama guru atau teman, lalu
praktikkan konsepnya di lingkungan belajar yang aman.
</p>

<div class="notice">
Materi ini merupakan bahan belajar pengantar.
Sesuaikan konfigurasi praktik dengan instruksi guru
dan perangkat laboratorium.
</div>

</article>

<aside>

<div class="sidebox">
<h3>ARTIKEL TERKAIT</h3>

<a class="sideitem" href="#subnet">
<img class="thumb"
src="https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=240&q=75"
alt="">
<span>
<strong>Memahami IP Address dan Subnetting</strong>
<small>Jaringan Komputer</small>
</span>
</a>

<a class="sideitem" href="#osi">
<img class="thumb"
src="https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=240&q=75"
alt="">
<span>
<strong>Mengenal Model OSI</strong>
<small>Dasar Jaringan</small>
</span>
</a>

<a class="sideitem" href="#linux">
<img class="thumb"
src="https://images.unsplash.com/photo-1629654297299-c8506221ca97?auto=format&fit=crop&w=240&q=75"
alt="">
<span>
<strong>Perintah Dasar Linux</strong>
<small>Sistem Operasi</small>
</span>
</a>

<a class="sideitem" href="#keamanan">
<img class="thumb"
src="https://images.unsplash.com/photo-1550751827-4bd374c3f58b?auto=format&fit=crop&w=240&q=75"
alt="">
<span>
<strong>Pengantar Keamanan Siber</strong>
<small>Cyber Security</small>
</span>
</a>
</div>

<div class="sidebox">
<h3>KATEGORI MATERI</h3>
<a class="sideitem" href="#jaringan"><strong>Jaringan Komputer</strong></a>
<a class="sideitem" href="#hardware"><strong>Hardware & Software</strong></a>
<a class="sideitem" href="#linux"><strong>Sistem Operasi</strong></a>
<a class="sideitem" href="#praktik"><strong>Praktikum TKJ</strong></a>
</div>

</aside>
</div>
</main>
</body>
</html>

<!-- BAGIAN 3: JAVASCRIPT INTERAKTIF -->

<script>

// MEMBUKA DAN MENUTUP PENCARIAN
function toggleSearch() {
  const panel = document.getElementById("searchPanel");

  panel.classList.toggle("show");

  if (panel.classList.contains("show")) {
    document.getElementById("searchInput").focus();
  }
}

// MEMBUKA MENU MOBILE
function toggleMobile() {
  const menu = document.getElementById("mobileNav");

  menu.classList.toggle("show");
}

// MEMBUKA DROPDOWN MATERI
function toggleDrop() {
  const dropdown = document.getElementById("materiDrop");

  dropdown.classList.toggle("open");
}

// FITUR PENCARIAN MATERI
function searchMaterial() {

  const input = document.getElementById("searchInput");

  const keyword = input.value.trim().toLowerCase();

  if (keyword === "") {
    alert("Masukkan kata kunci materi terlebih dahulu!");
    return;
  }

  const headings = document.querySelectorAll(
    "article h2, article h3"
  );

  let found = false;

  headings.forEach(function(heading) {

    const text = heading.textContent.toLowerCase();

    if (!found && text.includes(keyword)) {

      heading.scrollIntoView({
        behavior: "smooth",
        block: "center"
      });

      heading.style.background = "#fff3df";

      setTimeout(function() {
        heading.style.background = "";
      }, 1800);

      found = true;
    }

  });

  if (!found) {
    alert(
      "Materi tidak ditemukan. Coba kata kunci lain."
    );
  }
}

// PENCARIAN DENGAN TOMBOL ENTER
document.getElementById("searchInput")
.addEventListener("keydown", function(event) {

  if (event.key === "Enter") {
    searchMaterial();
  }

});

// MENUTUP DROPDOWN JIKA DI LUAR MENU DIKLIK
document.addEventListener("click", function(event) {

  const dropdown = document.getElementById("materiDrop");

  if (dropdown && !dropdown.contains(event.target)) {
    dropdown.classList.remove("open");
  }

});

// MENUTUP MENU HP SETELAH LINK DIPILIH
document.querySelectorAll('a[href^="#"]')
.forEach(function(link) {

  link.addEventListener("click", function() {

    document
      .getElementById("mobileNav")
      .classList.remove("show");

  });

});

// TAHUN OTOMATIS
const copyright = document.querySelector(".copyright");

if (copyright) {

  copyright.innerHTML =
    "© " +
    new Date().getFullYear() +
    " TKJ ACADEMY. Dibuat untuk pembelajaran.";

}

</script>

</body>
</html>
