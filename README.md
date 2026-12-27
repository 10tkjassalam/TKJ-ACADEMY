# pembelajaran TKJ
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#07111f">
<title>NETVERSE — TKJ Learning Center</title>
<style>
:root{--bg:#07111f;--panel:#0e1b2d;--panel2:#13243a;--text:#eaf4ff;--muted:#9bb0c8;--cyan:#36d7f5;--blue:#547bff;--line:#203750;--green:#48dfaa;--yellow:#ffd166;--shadow:0 18px 45px #0005}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:radial-gradient(circle at 80% 0%,#122d4b 0,transparent 32%),var(--bg);color:var(--text);font:15px/1.65 system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
button,input,textarea,select{font:inherit}
button{cursor:pointer}
.app{display:grid;grid-template-columns:265px 1fr;min-height:100vh}
.sidebar{height:100vh;position:sticky;top:0;background:#081525eF;border-right:1px solid var(--line);padding:22px 16px;overflow:auto;z-index:5}
.brand{display:flex;align-items:center;gap:11px;padding:5px 8px 24px}
.brand-logo{width:42px;height:42px;border-radius:14px;background:linear-gradient(135deg,var(--cyan),var(--blue));display:grid;place-items:center;color:#06111f;font-weight:900;font-size:20px;box-shadow:0 8px 25px #36d7f544}
.brand b{font-size:19px;letter-spacing:1.5px}
.brand small{display:block;color:var(--muted);font-size:10px;letter-spacing:2px}
.nav-label{color:#6f8aa7;font-size:10px;letter-spacing:1.8px;font-weight:800;padding:16px 10px 7px}
.nav button{width:100%;display:flex;align-items:center;gap:12px;border:0;background:transparent;color:#a9bdd2;padding:11px 12px;border-radius:11px;text-align:left;margin:2px 0;transition:.2s}
.nav button:hover,.nav button.active{background:linear-gradient(90deg,#15334c,#10243a);color:white}
.nav button.active{box-shadow:inset 3px 0 var(--cyan)}
.nav .ico{width:22px;text-align:center;font-size:17px}
.side-bottom{margin-top:24px;padding:14px;background:var(--panel);border:1px solid var(--line);border-radius:14px;color:var(--muted);font-size:12px}
.main{min-width:0;padding:25px clamp(16px,4vw,48px) 60px}
.topbar{display:flex;justify-content:space-between;align-items:center;gap:15px;margin-bottom:26px}
.crumb{color:var(--muted);font-size:13px}
.top-actions{display:flex;gap:9px}
.icon-btn,.menu-btn{border:1px solid var(--line);background:var(--panel);color:var(--text);padding:9px 12px;border-radius:11px}
.menu-btn{display:none}
.hero{position:relative;overflow:hidden;padding:clamp(23px,4vw,42px);border:1px solid #2a5571;border-radius:24px;background:linear-gradient(115deg,#102c47 0%,#142c55 55%,#1a2850 100%);box-shadow:var(--shadow)}
.hero:after{content:"⌘";position:absolute;right:4%;top:-45px;font-size:220px;color:#fff;opacity:.035;font-weight:900}
.eyebrow{color:var(--cyan);font-size:11px;letter-spacing:2px;font-weight:900}
.hero h1{font-size:clamp(30px,5vw,49px);line-height:1.12;margin:12px 0}
.hero p{color:#c0d2e6;max-width:650px;margin:0 0 22px}
.btn{border:0;border-radius:11px;padding:11px 17px;background:linear-gradient(135deg,var(--cyan),#6284ff);color:#071321;font-weight:800;box-shadow:0 8px 22px #36d7f52b}
.btn.secondary{background:var(--panel2);color:var(--text);border:1px solid var(--line);box-shadow:none}
.btn.small{padding:7px 11px;font-size:12px}
.section-head{display:flex;justify-content:space-between;align-items:end;gap:12px;margin:30px 0 14px}
.section-head h2{font-size:21px;margin:0}
.section-head p{color:var(--muted);font-size:12px;margin:3px 0 0}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:13px;margin:18px 0}
.stat,.card{background:linear-gradient(145deg,var(--panel),#0b1929);border:1px solid var(--line);border-radius:17px;padding:17px}
.stat .sico{font-size:21px}
.stat strong{display:block;font-size:25px;margin-top:5px}
.stat span{font-size:12px;color:var(--muted)}
.grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:14px}
.course{position:relative;overflow:hidden;transition:.2s;cursor:pointer}
.course:hover{transform:translateY(-3px);border-color:#3d7897}
.course .course-icon{width:48px;height:48px;display:grid;place-items:center;border-radius:14px;background:#16354d;font-size:24px;margin-bottom:13px}
.course h3{margin:0 0 6px;font-size:16px}
.course p{color:var(--muted);font-size:12px;min-height:39px;margin:0 0 14px}
.progress{height:6px;border-radius:9px;background:#20364b;overflow:hidden}
.progress i{display:block;height:100%;background:linear-gradient(90deg,var(--cyan),var(--blue));border-radius:9px}
.course-foot{display:flex;justify-content:space-between;color:var(--muted);font-size:11px;margin-top:9px}
.two-col{display:grid;grid-template-columns:1.4fr 1fr;gap:14px}
.quick-list{display:grid;gap:9px}
.quick{display:flex;align-items:center;gap:12px;padding:11px;background:#0b1929;border:1px solid var(--line);border-radius:12px;cursor:pointer}
.quick:hover{border-color:var(--cyan)}
.quick .qicon{font-size:21px}
.quick b{display:block;font-size:13px}
.quick small{color:var(--muted)}
.tag{display:inline-block;border:1px solid #31516d;background:#122a40;color:#a8eaff;padding:3px 8px;border-radius:20px;font-size:10px;margin:2px}
.page{display:none}
.page.active{display:block;animation:fade .25s}
@keyframes fade{from{opacity:0;transform:translateY(5px)}to{opacity:1;transform:none}}
.page-title{font-size:30px;margin:0 0 5px}
.sub{color:var(--muted);margin:0 0 22px}
.search{width:100%;background:var(--panel);border:1px solid var(--line);color:var(--text);padding:13px 15px;border-radius:12px;outline:none}
.search:focus,textarea:focus{border-color:var(--cyan)}
.lesson-layout{display:grid;grid-template-columns:260px 1fr;gap:15px}
.lesson-list{max-height:70vh;overflow:auto}
.lesson-item{display:block;width:100%;text-align:left;background:transparent;color:var(--muted);border:0;border-bottom:1px solid var(--line);padding:12px 9px}
.lesson-item.active{color:var(--cyan);background:#112a40;border-radius:9px}
.lesson-content{min-height:400px}
.lesson-content h2{margin-top:0}
.lesson-content h3{color:var(--cyan);margin-top:25px}
.lesson-content p,.lesson-content li{color:#c0d0e0}
.lesson-content code,.code{background:#07111c;color:#8de8fa;padding:2px 6px;border-radius:5px}
.lesson-content pre{white-space:pre-wrap;background:#06101b;border:1px solid var(--line);padding:15px;border-radius:12px;color:#a9e8f6;overflow:auto}
.callout{border-left:3px solid var(--cyan);background:#10283c;padding:12px 15px;border-radius:0 10px 10px 0;margin:15px 0;color:#c8e8f2}
.quiz-question{padding:17px;border:1px solid var(--line);border-radius:14px;margin:13px 0;background:var(--panel)}
.option{display:block;padding:10px;margin:7px 0;background:#102239;border:1px solid var(--line);border-radius:9px;cursor:pointer}
.option:has(input:checked){border-color:var(--cyan);background:#14344b}
.option input{margin-right:9px;accent-color:var(--cyan)}
.result{padding:15px;border-radius:12px;background:#102d2c;border:1px solid #286354;margin-top:14px}
.dictionary-item{padding:14px;border-bottom:1px solid var(--line)}
.dictionary-item b{color:var(--cyan)}
textarea{width:100%;min-height:180px;resize:vertical;background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:14px;color:var(--text);outline:none}
.note-tools{display:flex;gap:9px;flex-wrap:wrap;margin:10px 0}
.empty{padding:35px;text-align:center;color:var(--muted);border:1px dashed var(--line);border-radius:14px}
.footer{text-align:center;color:#67809a;font-size:11px;margin-top:45px}
.toast{position:fixed;bottom:20px;right:20px;background:#153c50;border:1px solid #39718b;color:white;padding:12px 17px;border-radius:12px;box-shadow:var(--shadow);opacity:0;transform:translateY(12px);transition:.25s;pointer-events:none;z-index:10}
.toast.show{opacity:1;transform:none}
.light{--bg:#edf4fa;--panel:#fff;--panel2:#e7eff7;--text:#10243a;--muted:#5d7188;--line:#d5e1ed;--shadow:0 18px 45px #27445b18}
.light .sidebar{background:#f8fbff}
.light .hero{color:white}
.light .lesson-content p,.light .lesson-content li{color:#40566c}
.light .quick{background:#f7fbff}
.light .option{background:#f2f7fc}
.light .lesson-content pre{background:#102033}
@media(max-width:950px){.app{grid-template-columns:1fr}.sidebar{position:fixed;left:-280px;width:265px;transition:.25s;box-shadow:var(--shadow)}.sidebar.open{left:0}.menu-btn{display:block}.grid{grid-template-columns:repeat(2,1fr)}}
@media(max-width:650px){.main{padding:16px 13px 40px}.stats{grid-template-columns:repeat(2,1fr)}.grid,.two-col,.lesson-layout{grid-template-columns:1fr}.lesson-list{max-height:240px}.topbar{margin-bottom:15px}.hero{border-radius:18px}.hero:after{font-size:140px}.section-head{margin-top:23px}.page-title{font-size:25px}}
</style>
</head>
<body>
<div class="app">
<aside class="sidebar" id="sidebar">
  <div class="brand"><div class="brand-logo">N</div><div><b>NETVERSE</b><small>TKJ LEARNING CENTER</small></div></div>
  <div class="nav">
    <div class="nav-label">MENU UTAMA</div>
    <button class="active" data-page="dashboard"><span class="ico">⌂</span> Dashboard</button>
    <button data-page="materi"><span class="ico">▤</span> Pusat Materi</button>
    <button data-page="quiz"><span class="ico">✦</span> Kuis & Tantangan</button>
    <button data-page="kamus"><span class="ico">A↔Z</span> Kamus TKJ</button>
    <div class="nav-label">RUANG BELAJAR</div>
    <button data-page="catatan"><span class="ico">✎</span> Catatan Saya</button>
    <button data-page="favorit"><span class="ico">♡</span> Materi Favorit</button>
    <button data-page="tentang"><span class="ico">ⓘ</span> Tentang NETVERSE</button>
  </div>
  <div class="side-bottom">🚀 <b>Belajar sedikit demi sedikit.</b><br>Bangun skill, bukan cuma hafalan. Progres belajarmu tersimpan di perangkat ini.</div>
</aside>
<main class="main">
  <header class="topbar">
    <div style="display:flex;align-items:center;gap:12px"><button class="menu-btn" id="menuBtn">☰</button><div class="crumb">NETVERSE <span style="color:var(--cyan)">/</span> <span id="crumb">Dashboard</span></div></div>
    <div class="top-actions"><button class="icon-btn" id="themeBtn" title="Ganti tema">☼</button><button class="icon-btn" id="globalSearchBtn" title="Cari materi">⌕</button></div>
  </header>

  <section class="page active" id="page-dashboard">
    <div class="hero"><div class="eyebrow">YOUR DIGITAL SKILL STARTS HERE</div><h1>Jelajahi dunia<br><span style="color:var(--cyan)">Teknik Komputer & Jaringan.</span></h1><p>Tempat belajar jaringan komputer, sistem operasi, server, pemrograman, dan keamanan siber. Mulai dari nol, berkembang sampai mahir.</p><button class="btn" onclick="showPage('materi')">Mulai belajar <span>→</span></button> <button class="btn secondary" onclick="showPage('quiz')">Coba kuis</button></div>
    <div class="stats">
      <div class="stat"><div class="sico">📚</div><strong id="statLessons">0</strong><span>Materi diselesaikan</span></div>
      <div class="stat"><div class="sico">🎯</div><strong id="statPercent">0%</strong><span>Progres belajar</span></div>
      <div class="stat"><div class="sico">⭐</div><strong id="statFav">0</strong><span>Materi favorit</span></div>
      <div class="stat"><div class="sico">🧠</div><strong id="statQuiz">0</strong><span>Kuis dikerjakan</span></div>
    </div>
    <div class="section-head"><div><h2>Jalur pembelajaran</h2><p>Pilih bidang yang ingin kamu kuasai.</p></div><button class="btn secondary small" onclick="showPage('materi')">Lihat semua →</button></div>
    <div class="grid" id="courseGrid"></div>
    <div class="section-head"><div><h2>Lanjutkan perjalananmu</h2><p>Materi pilihan untuk memulai sesi berikutnya.</p></div></div>
    <div class="two-col"><div class="card"><h3 style="margin-top:0">⚡ Rekomendasi belajar</h3><div class="quick-list" id="recommendList"></div></div><div class="card"><h3 style="margin-top:0">💡 Tips belajar TKJ</h3><p style="color:var(--muted);font-size:13px">Jangan hanya menghafal istilah. Coba gambar topologi, hitung subnet, praktikkan perintah di lingkungan sendiri, lalu catat hasilnya.</p><div class="callout">Kunci belajar jaringan: pahami konsep → praktik → uji koneksi → analisis hasil.</div><button class="btn secondary small" onclick="showPage('catatan')">Buka catatan pribadi</button></div></div>
  </section>

  <section class="page" id="page-materi">
    <h1 class="page-title">Pusat Materi</h1><p class="sub">Kumpulan modul TKJ dari fondasi sampai topik lanjutan.</p>
    <input class="search" id="materialSearch" placeholder="⌕  Cari materi: subnetting, Linux, router, HTML..." />
    <div class="section-head"><div><h2>Semua modul</h2><p id="materialCount"></p></div></div>
    <div class="grid" id="allCourseGrid"></div>
    <div id="lessonArea" style="display:none;margin-top:25px">
      <div class="section-head"><div><h2 id="lessonHeading">Modul</h2><p>Pilih submateri di panel kiri.</p></div><button class="btn secondary small" onclick="closeLesson()">Tutup modul ✕</button></div>
      <div class="lesson-layout"><div class="card lesson-list" id="lessonList"></div><article class="card lesson-content" id="lessonContent"></article></div>
    </div>
  </section>

  <section class="page" id="page-quiz">
    <h1 class="page-title">Kuis & Tantangan</h1><p class="sub">Uji pemahamanmu. Pilih jawaban terbaik, lalu periksa hasilnya.</p>
    <div class="card"><div class="eyebrow">TKJ KNOWLEDGE CHECK</div><h2 style="margin:6px 0">Mini Quiz — Dasar TKJ</h2><p style="color:var(--muted)">10 pertanyaan pilihan ganda. Nilai dihitung otomatis setelah dikirim.</p><div id="quizQuestions"></div><button class="btn" onclick="submitQuiz()">Periksa jawaban →</button><div id="quizResult"></div></div>
    <div class="section-head"><div><h2>Tips menghadapi kuis</h2><p>Baca soal sampai selesai dan pahami konsepnya.</p></div></div><div class="callout">Kuis ini untuk latihan mandiri, bukan pengganti praktik langsung di lab jaringan.</div>
  </section>

  <section class="page" id="page-kamus">
    <h1 class="page-title">Kamus TKJ</h1><p class="sub">Cari istilah jaringan, perangkat, sistem operasi, dan keamanan komputer.</p>
    <input class="search" id="dictionarySearch" placeholder="⌕  Cari istilah atau artinya..." />
    <div class="card" id="dictionaryList" style="margin-top:15px;padding:5px 17px"></div>
  </section>

  <section class="page" id="page-catatan">
    <h1 class="page-title">Catatan Saya</h1><p class="sub">Simpan rangkuman, konfigurasi lab, atau pertanyaan yang ingin kamu pelajari.</p>
    <div class="card"><label for="noteTitle">Judul catatan</label><input class="search" id="noteTitle" placeholder="Contoh: Catatan subnetting /24" style="margin:8px 0 13px"><label for="noteText">Isi catatan</label><textarea id="noteText" placeholder="Tulis catatan belajarmu di sini..."></textarea><div class="note-tools"><button class="btn" onclick="saveNote()">Simpan catatan</button><button class="btn secondary" onclick="clearNoteForm()">Bersihkan</button></div></div>
    <div class="section-head"><div><h2>Catatan tersimpan</h2><p>Data tersimpan secara lokal di browser perangkat ini.</p></div></div><div id="notesList" class="grid"></div>
  </section>

  <section class="page" id="page-favorit">
    <h1 class="page-title">Materi Favorit</h1><p class="sub">Kumpulan modul yang kamu tandai untuk dipelajari lagi.</p><div class="grid" id="favoriteGrid"></div>
  </section>

  <section class="page" id="page-tentang">
    <h1 class="page-title">Tentang NETVERSE</h1><p class="sub">Ruang belajar mandiri untuk calon teknisi jaringan dan profesional teknologi.</p>
    <div class="card"><div class="eyebrow">LEARN • PRACTICE • BUILD</div><h2>Belajar teknologi dengan cara yang lebih terarah.</h2><p style="color:var(--muted)">NETVERSE adalah website pembelajaran TKJ sederhana yang dirancang agar materi mudah dijelajahi. Materi disusun bertahap, dilengkapi kuis, kamus, favorit, dan catatan pribadi.</p><h3>Catatan penggunaan</h3><ul style="color:var(--muted)"><li>Website dapat dibuka secara offline setelah file tersimpan di perangkat.</li><li>Progres, favorit, dan catatan disimpan di localStorage browser.</li><li>Gunakan praktik jaringan hanya pada perangkat dan jaringan yang kamu miliki atau telah mendapat izin.</li><li>Materi keamanan siber di sini berfokus pada pembelajaran dan pengujian yang sah.</li></ul><div class="callout">Dibuat untuk menemani proses belajar TKJ. Terus penasaran, tetap etis, dan jangan takut mencoba di lab sendiri.</div></div>
  </section>
  <div class="footer">NETVERSE © 2026 · TKJ LEARNING CENTER · KEEP LEARNING, KEEP BUILDING.</div>
  
  
</main>
</div>
<div class="toast" id="toast"></div>
<script>
const modules = [
{ id:"dasar",icon:"🧩",title:"Dasar-Dasar TKJ",level:"Pemula",desc:"Mengenal komputer, hardware, software, dan dasar jaringan.",lessons:[
["Pengantar TKJ",`<h2>Pengantar Teknik Komputer dan Jaringan</h2><p>TKJ mempelajari cara kerja komputer, perangkat jaringan, sistem operasi, server, dan layanan komunikasi data. Bidang ini menggabungkan perangkat keras, perangkat lunak, dan jaringan.</p><h3>Ruang lingkup TKJ</h3><ul><li>Perakitan dan perawatan komputer.</li><li>Instalasi sistem operasi dan aplikasi.</li><li>Perancangan serta pemeliharaan jaringan.</li><li>Konfigurasi perangkat jaringan dan server.</li><li>Keamanan sistem dan troubleshooting.</li></ul><div class="callout">Contoh pekerjaan: teknisi komputer, teknisi jaringan, helpdesk, administrator jaringan, dan teknisi server.</div>`],
["Komponen komputer",`<h2>Komponen komputer</h2><p>Komputer memproses data melalui kerja sama beberapa komponen utama.</p><h3>Komponen penting</h3><ul><li><b>CPU:</b> mengeksekusi instruksi dan mengolah data.</li><li><b>Motherboard:</b> papan utama penghubung komponen.</li><li><b>RAM:</b> penyimpanan sementara saat program berjalan.</li><li><b>Storage:</b> SSD/HDD untuk menyimpan data jangka panjang.</li><li><b>PSU:</b> memasok daya listrik ke komponen.</li><li><b>GPU:</b> mengolah grafis dan komputasi tertentu.</li><li><b>NIC:</b> antarmuka agar komputer terhubung ke jaringan.</li></ul><h3>Alur sederhana</h3><pre>Input → Processing (CPU/RAM) → Output
                 ↓
              Storage</pre>`],
["Hardware, software, brainware",`<h2>Hardware, software, dan brainware</h2><p>Tiga unsur utama sistem komputer adalah perangkat keras, perangkat lunak, dan manusia/pengguna.</p><ul><li><b>Hardware:</b> bagian fisik seperti monitor, keyboard, CPU, router.</li><li><b>Software:</b> sistem operasi, driver, browser, dan aplikasi.</li><li><b>Brainware:</b> manusia yang menggunakan atau mengelola sistem.</li></ul><p>Ketiganya saling membutuhkan. Hardware tanpa software tidak dapat menjalankan fungsi komputasi secara praktis, sementara brainware mengoperasikan dan merawat sistem.</p>`],
["Sistem bilangan",`<h2>Sistem bilangan komputer</h2><p>Komputer digital menggunakan keadaan biner, yaitu 0 dan 1. Dalam TKJ, sistem bilangan membantu memahami alamat IP, subnet mask, dan representasi data.</p><h3>Jenis sistem bilangan</h3><ul><li>Desimal (basis 10): angka 0–9.</li><li>Biner (basis 2): angka 0 dan 1.</li><li>Oktal (basis 8): angka 0–7.</li><li>Heksadesimal (basis 16): 0–9 dan A–F.</li></ul><h3>Contoh</h3><pre>Desimal 10 = Biner 1010
Biner 1111 = Desimal 15
Heksadesimal FF = Desimal 255</pre><div class="callout">Setiap posisi biner memiliki bobot pangkat dua: 128, 64, 32, 16, 8, 4, 2, 1 untuk satu oktet.</div>`]
]},
{ id:"jaringan",icon:"🌐",title:"Jaringan Komputer",level:"Pemula",desc:"Konsep LAN, WAN, topologi, media, dan model jaringan.",lessons:[
["Pengertian jaringan",`<h2>Pengertian jaringan komputer</h2><p>Jaringan komputer adalah kumpulan dua atau lebih perangkat yang saling terhubung untuk bertukar data dan berbagi sumber daya.</p><h3>Manfaat</h3><ul><li>Berbagi file dan printer.</li><li>Komunikasi melalui email, chat, dan video conference.</li><li>Akses internet bersama.</li><li>Pengelolaan data terpusat.</li></ul><h3>Komponen jaringan</h3><p>End device (PC/HP/server), media transmisi, perangkat perantara (switch/router), dan protokol komunikasi.</p>`],
["Jenis jaringan PAN LAN MAN WAN",`<h2>Jenis jaringan berdasarkan jangkauan</h2><ul><li><b>PAN:</b> jaringan personal jarak dekat, misalnya Bluetooth.</li><li><b>LAN:</b> area terbatas seperti rumah, lab, kantor, atau sekolah.</li><li><b>MAN:</b> mencakup area kota atau kawasan metropolitan.</li><li><b>WAN:</b> menghubungkan wilayah geografis luas; internet merupakan contoh jaringan global.</li></ul><div class="callout">Klasifikasi ini menggambarkan cakupan, bukan kecepatan. LAN tidak otomatis selalu lebih cepat daripada WAN.</div>`],
["Topologi jaringan",`<h2>Topologi jaringan</h2><p>Topologi adalah pola hubungan antarperangkat dalam jaringan.</p><h3>Topologi umum</h3><ul><li><b>Star:</b> perangkat terhubung ke switch pusat. Mudah dikelola, tetapi perangkat pusat menjadi titik penting.</li><li><b>Bus:</b> perangkat berbagi satu jalur utama. Sederhana, tetapi gangguan jalur dapat berdampak luas.</li><li><b>Ring:</b> perangkat membentuk lingkaran. Data mengikuti jalur ring.</li><li><b>Mesh:</b> banyak perangkat memiliki beberapa jalur koneksi. Redundansi tinggi, biaya lebih besar.</li><li><b>Tree:</b> struktur bertingkat/hierarkis.</li><li><b>Hybrid:</b> gabungan beberapa topologi.</li></ul><pre>PC1 ─┐
PC2 ─┼── [ SWITCH ] ── [ ROUTER ] ── Internet
PC3 ─┘</pre>`],
["Media transmisi",`<h2>Media transmisi</h2><p>Media transmisi membawa sinyal/data dari satu perangkat ke perangkat lain.</p><h3>Kabel</h3><ul><li><b>UTP:</b> kabel twisted pair yang umum untuk Ethernet.</li><li><b>STP:</b> twisted pair dengan pelindung tambahan terhadap interferensi.</li><li><b>Fiber optic:</b> menggunakan cahaya, cocok untuk jarak jauh dan kapasitas tinggi.</li><li><b>Coaxial:</b> konduktor inti dengan pelindung, digunakan pada sistem tertentu.</li></ul><h3>Nirkabel</h3><p>Wi-Fi, Bluetooth, radio link, dan jaringan seluler menggunakan gelombang elektromagnetik. Kualitas dipengaruhi jarak, penghalang, interferensi, dan frekuensi.</p>`],
["Client-server dan peer-to-peer",`<h2>Arsitektur jaringan</h2><p><b>Client-server</b> memiliki server yang menyediakan layanan untuk client. Contoh: web server melayani browser.</p><p><b>Peer-to-peer (P2P)</b> memungkinkan perangkat berbagi sumber daya secara langsung tanpa server pusat khusus.</p><h3>Perbandingan</h3><ul><li>Client-server: pengelolaan terpusat, cocok untuk banyak pengguna, membutuhkan pengelolaan server.</li><li>P2P: sederhana untuk kelompok kecil, pengelolaan dan kontrol akses lebih tersebar.</li></ul>`]
]},
{ id:"osi",icon:"🧱",title:"OSI Layer & TCP/IP",level:"Menengah",desc:"Memahami 7 layer OSI, enkapsulasi, protokol, dan port.",lessons:[
["Model OSI 7 layer",`<h2>Model OSI 7 layer</h2><p>Model OSI membantu menjelaskan proses komunikasi jaringan melalui tujuh lapisan.</p><ol><li><b>Physical:</b> mengirim bit melalui media fisik.</li><li><b>Data Link:</b> frame, MAC address, komunikasi satu link.</li><li><b>Network:</b> pengalamatan logis dan routing IP.</li><li><b>Transport:</b> komunikasi end-to-end, TCP/UDP.</li><li><b>Session:</b> pengelolaan sesi komunikasi.</li><li><b>Presentation:</b> format data, encoding, enkripsi.</li><li><b>Application:</b> layanan jaringan yang digunakan aplikasi.</li></ol><div class="callout">Cara mengingat dari bawah: Please Do Not Throw Sausage Pizza Away.</div>`],
["Model TCP/IP",`<h2>Model TCP/IP</h2><p>Model TCP/IP digunakan untuk memahami protokol nyata pada internet.</p><ul><li><b>Link/Network Access:</b> Ethernet, Wi-Fi.</li><li><b>Internet:</b> IP, ICMP.</li><li><b>Transport:</b> TCP, UDP.</li><li><b>Application:</b> HTTP, DNS, DHCP, SMTP, SSH.</li></ul><p>Model TCP/IP sering digambarkan dengan empat lapisan. Pemetaan OSI dan TCP/IP tidak selalu satu banding satu.</p>`],
["TCP dan UDP",`<h2>TCP vs UDP</h2><p><b>TCP</b> berorientasi koneksi, menyediakan pengurutan data, acknowledgement, dan retransmisi untuk keandalan.</p><p><b>UDP</b> tidak membangun koneksi seperti TCP dan memiliki overhead lebih kecil. Aplikasi mengatur sendiri kebutuhan reliabilitasnya.</p><h3>Contoh penggunaan</h3><ul><li>TCP: HTTPS, SSH, transfer file yang memerlukan keandalan.</li><li>UDP: DNS (umumnya), voice/video real-time, game online tertentu.</li></ul>`],
["Port jaringan",`<h2>Port jaringan yang sering ditemui</h2><p>Port mengidentifikasi layanan pada suatu host bersama alamat IP dan protokol transport.</p><ul><li>20/21 TCP: FTP data/control (mode tradisional).</li><li>22 TCP: SSH.</li><li>25 TCP: SMTP relay.</li><li>53 TCP/UDP: DNS.</li><li>67/68 UDP: DHCP server/client.</li><li>80 TCP: HTTP.</li><li>110 TCP: POP3.</li><li>143 TCP: IMAP.</li><li>443 TCP: HTTPS (HTTP/3 menggunakan QUIC di UDP 443).</li><li>3389 TCP/UDP: Remote Desktop Protocol.</li></ul><div class="callout">Port dapat diubah oleh administrator. Daftar ini adalah port standar yang umum, bukan aturan mutlak.</div>`],
["Enkapsulasi data",`<h2>Enkapsulasi dan dekapsulasi</h2><p>Ketika aplikasi mengirim data, setiap lapisan menambahkan informasi kontrol (header, dan kadang trailer). Proses ini disebut enkapsulasi.</p><pre>Data aplikasi
     ↓
Segment (TCP) / Datagram (UDP)
     ↓
Packet (IP)
     ↓
Frame (Ethernet/Wi-Fi)
     ↓
Bits → media</pre><p>Di sisi penerima, informasi dibaca dan dilepas sesuai lapisan. PDU adalah istilah untuk unit data pada tiap lapisan.</p>`]
]},
{ id:"ip",icon:"🔢",title:"IP Address & Subnetting",level:"Menengah",desc:"IPv4, IPv6, subnet mask, CIDR, network dan broadcast.",lessons:[
["IPv4 dan oktet",`<h2>IPv4</h2><p>IPv4 adalah alamat logis 32-bit yang ditulis dalam empat oktet desimal dipisahkan titik.</p><pre>Contoh: 192.168.1.10
Biner : 11000000.10101000.00000001.00001010</pre><p>Setiap oktet bernilai 0 sampai 255. Alamat IP membantu mengidentifikasi interface pada jaringan IP.</p><h3>Alamat privat IPv4</h3><ul><li>10.0.0.0/8</li><li>172.16.0.0/12</li><li>192.168.0.0/16</li></ul><p>Alamat privat biasanya digunakan di jaringan lokal dan tidak dirutekan langsung di internet publik.</p>`],
["Subnet mask dan CIDR",`<h2>Subnet mask dan CIDR</h2><p>Subnet mask memisahkan bagian network dan host. Notasi CIDR menuliskan jumlah bit network setelah garis miring.</p><pre>/24 = 255.255.255.0
/25 = 255.255.255.128
/26 = 255.255.255.192
/27 = 255.255.255.224
/28 = 255.255.255.240
/30 = 255.255.255.252</pre><p>Jumlah alamat dalam satu subnet IPv4 = 2^(32-prefix). Pada subnet biasa, alamat network dan broadcast tidak digunakan host.</p>`],
["Menghitung subnet",`<h2>Dasar menghitung subnet</h2><p>Untuk IPv4 subnet biasa, jumlah alamat = 2 pangkat jumlah bit host. Jumlah host yang dapat dipakai umumnya dikurangi dua untuk network dan broadcast.</p><pre>/24 = 256 alamat, 254 host
/25 = 128 alamat, 126 host
/26 = 64 alamat, 62 host
/27 = 32 alamat, 30 host
/28 = 16 alamat, 14 host
/30 = 4 alamat, 2 host</pre><div class="callout">Contoh 192.168.1.0/24 memiliki rentang host 192.168.1.1 sampai 192.168.1.254 dan broadcast 192.168.1.255.</div>`],
["IPv6",`<h2>Pengenalan IPv6</h2><p>IPv6 menggunakan alamat 128-bit dan ditulis dalam kelompok heksadesimal dipisahkan titik dua.</p><pre>Contoh: 2001:db8:abcd:12::1</pre><p>IPv6 menyediakan ruang alamat yang sangat besar, mendukung autoconfiguration, dan memiliki format header berbeda dari IPv4.</p><p>Alamat loopback IPv6 adalah <code>::1</code>, sedangkan alamat unspecified adalah <code>::</code>.</p>`]
]},
{ id:"perangkat",icon:"🔌",title:"Perangkat Jaringan",level:"Pemula",desc:"Fungsi switch, router, access point, modem, dan kabel.",lessons:[
["Switch dan hub",`<h2>Switch dan hub</h2><p>Hub mengirim sinyal yang diterima ke semua port lain. Switch Ethernet mempelajari MAC address dan meneruskan frame ke port tujuan bila memungkinkan.</p><ul><li>Hub: bekerja pada lapisan fisik.</li><li>Switch: umumnya bekerja pada lapisan data link.</li><li>Managed switch: menyediakan fitur konfigurasi seperti VLAN dan monitoring.</li></ul>`],
["Router dan gateway",`<h2>Router dan gateway</h2><p>Router meneruskan paket antarjaringan berdasarkan tabel routing. Default gateway adalah router yang digunakan host untuk mencapai jaringan di luar subnet lokal.</p><p>Router rumahan sering menggabungkan routing, NAT, firewall, DHCP, dan Wi-Fi dalam satu perangkat.</p>`],
["Access point dan modem",`<h2>Access point dan modem</h2><p>Access point menyediakan koneksi jaringan nirkabel dan menjembatani klien Wi-Fi ke jaringan kabel.</p><p>Modem mengubah sinyal agar sesuai dengan media akses penyedia layanan. ONT pada jaringan fiber melakukan fungsi terminasi optik.</p>`],
["Kabel dan konektor",`<h2>Kabel dan konektor jaringan</h2><p>Ethernet twisted pair umumnya menggunakan konektor 8P8C yang sering disebut RJ45.</p><ul><li>Cat5e: umum untuk Gigabit Ethernet.</li><li>Cat6: mendukung performa lebih tinggi pada instalasi yang sesuai.</li><li>Fiber optic: memakai konektor seperti SC dan LC.</li></ul><p>Perhatikan standar terminasi, kualitas kabel, panjang jalur, dan hasil pengujian.</p>`]
]},
 ];
const dictionary = [
["IP Address","Alamat logis untuk mengidentifikasi perangkat atau interface pada jaringan IP."],
["Subnet Mask","Nilai yang menentukan bagian network dan host pada alamat IPv4."],
["Gateway","Perangkat atau alamat yang menjadi jalur menuju jaringan lain."],
["DNS","Domain Name System, layanan penerjemah nama domain."],
["DHCP","Dynamic Host Configuration Protocol, layanan pembagian konfigurasi IP otomatis."],
["MAC Address","Alamat identitas interface jaringan pada Layer 2."],
["Router","Perangkat yang meneruskan paket antarjaringan."],
["Switch","Perangkat yang meneruskan frame berdasarkan MAC address."],
["Access Point","Perangkat yang menyediakan koneksi jaringan Wi-Fi."],
["Firewall","Sistem yang mengatur lalu lintas jaringan berdasarkan aturan keamanan."],
["Bandwidth","Kapasitas maksimum jalur komunikasi data."],
["Latency","Waktu tunda perjalanan data."],
["Packet","Unit data pada lapisan jaringan."],
["TCP","Protokol transport yang menyediakan komunikasi andal dan berurutan."],
["UDP","Protokol transport tanpa mekanisme koneksi seperti TCP."],
["HTTP","Protokol komunikasi untuk pertukaran resource web."],
["HTTPS","HTTP yang dilindungi enkripsi TLS."],
["SSH","Protokol untuk akses terminal jarak jauh secara aman."],
["Linux","Kernel open-source yang menjadi dasar berbagai distribusi sistem operasi."],
["CLI","Command Line Interface, antarmuka berbasis perintah."],
["GUI","Graphical User Interface, antarmuka grafis."],
["Server","Komputer atau perangkat lunak yang menyediakan layanan."],
["Client","Perangkat atau aplikasi yang meminta layanan."],
["VLAN","Virtual LAN, pemisahan jaringan secara logis."],
["NAT","Network Address Translation, penerjemahan alamat jaringan."],
["VPN","Virtual Private Network, koneksi privat melalui jaringan lain."],
["Malware","Perangkat lunak yang dirancang untuk aktivitas berbahaya."],
["Phishing","Penipuan untuk memperoleh informasi atau membuat korban melakukan tindakan tertentu."],
["Encryption","Proses mengubah data agar tidak mudah dibaca tanpa kunci."],
["Authentication","Proses memverifikasi identitas pengguna atau sistem."]
];

const quiz = [
["Perangkat yang meneruskan paket antarjaringan adalah...",["Hub","Router","Repeater","Monitor"],1],
["Berapa jumlah alamat IP dalam subnet /28?",["8","14","16","32"],2],
["Layer OSI yang berhubungan dengan routing adalah...",["Physical","Data Link","Network","Session"],2],
["Protokol yang umum digunakan untuk akses terminal aman adalah...",["FTP","SSH","HTTP","SMTP"],1],
["Apa fungsi DNS?",["Membagikan IP otomatis","Menerjemahkan nama domain","Mengenkripsi hard disk","Mengatur daya"],1],
["Berapa jumlah host usable umum pada subnet /30?",["2","4","6","14"],0],
["Perangkat yang meneruskan frame berdasarkan MAC address adalah...",["Switch","Modem","Printer","Repeater"],0],
["Kepanjangan RAM adalah...",["Read Access Memory","Random Access Memory","Remote Application Module","Run Active Memory"],1],
["HTML digunakan untuk...",["Menyusun struktur halaman web","Mengatur routing","Mengelola IP","Menghapus virus"],0],
["Prinsip CIA yang berkaitan dengan data tetap akurat adalah...",["Confidentiality","Integrity","Availability","Authentication"],1]
];

let completed = JSON.parse(localStorage.getItem("nv_completed")||"[]");
let favorites = JSON.parse(localStorage.getItem("nv_favorites")||"[]");
let notes = JSON.parse(localStorage.getItem("nv_notes")||"[]");
let quizCount = Number(localStorage.getItem("nv_quizCount")||0);
let currentModule = null, currentLesson = 0;

function saveState(){localStorage.setItem("nv_completed",JSON.stringify(completed));localStorage.setItem("nv_favorites",JSON.stringify(favorites));localStorage.setItem("nv_notes",JSON.stringify(notes));localStorage.setItem("nv_quizCount",quizCount)}
function toast(msg){const t=document.getElementById("toast");t.textContent=msg;t.classList.add("show");setTimeout(()=>t.classList.remove("show"),2200)}
function showPage(name){document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));document.getElementById("page-"+name).classList.add("active");document.querySelectorAll(".nav button").forEach(b=>b.classList.toggle("active",b.dataset.page===name));document.getElementById("crumb").textContent=({dashboard:"Dashboard",materi:"Pusat Materi",quiz:"Kuis",kamus:"Kamus TKJ",catatan:"Catatan Saya",favorit:"Favorit",tentang:"Tentang"})[name];document.getElementById("sidebar").classList.remove("open");if(name==="favorit")renderFavorites();if(name==="catatan")renderNotes();window.scrollTo({top:0,behavior:"smooth"})}
document.querySelectorAll(".nav button").forEach(b=>b.addEventListener("click",()=>showPage(b.dataset.page)));
document.getElementById("menuBtn").onclick=()=>document.getElementById("sidebar").classList.toggle("open");
document.getElementById("themeBtn").onclick=()=>{document.body.classList.toggle("light");localStorage.setItem("nv_theme",document.body.classList.contains("light")?"light":"dark")};
if(localStorage.getItem("nv_theme")==="light")document.body.classList.add("light");
document.getElementById("globalSearchBtn").onclick=()=>{showPage("materi");document.getElementById("materialSearch").focus()};
function moduleProgress(m){return Math.round(m.lessons.filter((l,i)=>completed.includes(m.id+"-"+i)).length/m.lessons.length*100)}
function courseCard(m){const pct=moduleProgress(m);return `<div class="card course" onclick="openModule('${m.id}')"><div class="course-icon">${m.icon}</div><span class="tag">${m.level}</span><h3>${m.title}</h3><p>${m.desc}</p><div class="progress"><i style="width:${pct}%"></i></div><div class="course-foot"><span>${m.lessons.length} submateri</span><span>${pct}% selesai</span></div></div>`}
function renderCourses(){document.getElementById("courseGrid").innerHTML=modules.slice(0,6).map(courseCard).join("");renderAllCourses();updateStats();document.getElementById("recommendList").innerHTML=modules.slice(0,3).map(m=>`<div class="quick" onclick="openModule('${m.id}')"><span class="qicon">${m.icon}</span><div><b>${m.title}</b><small>${m.lessons[0][0]}</small></div></div>`).join("")}
function renderAllCourses(filter=""){const list=modules.filter(m=>(m.title+" "+m.desc+" "+m.level+" "+m.lessons.map(x=>x[0]).join(" ")).toLowerCase().includes(filter.toLowerCase()));document.getElementById("allCourseGrid").innerHTML=list.length?list.map(courseCard).join():'<div class="empty">Materi tidak ditemukan. Coba kata kunci lain.</div>';document.getElementById("materialCount").textContent=`${list.length} modul ditemukan · ${modules.reduce((a,m)=>a+m.lessons.length,0)} submateri tersedia`}
document.getElementById("materialSearch").addEventListener("input",e=>{renderAllCourses(e.target.value);document.getElementById("lessonArea").style.display="none"});
function openModule(id){currentModule=modules.find(m=>m.id===id);currentLesson=0;document.getElementById("lessonArea").style.display="block";document.getElementById("lessonHeading").textContent=currentModule.icon+" "+currentModule.title;renderLessonList();renderLesson();document.getElementById("lessonArea").scrollIntoView({behavior:"smooth",block:"start"})}
function closeLesson(){document.getElementById("lessonArea").style.display="none";currentModule=null}
function renderLessonList(){document.getElementById("lessonList").innerHTML=currentModule.lessons.map((l,i)=>`<button class="lesson-item ${i===currentLesson?"active":""}" onclick="selectLesson(${i})">${String(i+1).padStart(2,"0")} · ${l[0]} ${completed.includes(currentModule.id+"-"+i)?"✓":""}</button>`).join("")}
function selectLesson(i){currentLesson=i;renderLessonList();renderLesson()}
function renderLesson(){const key=currentModule.id+"-"+currentLesson;const done=completed.includes(key);const fav=favorites.includes(currentModule.id);document.getElementById("lessonContent").innerHTML=`<div class="eyebrow">${currentModule.level.toUpperCase()} · SUBMATERI ${currentLesson+1} / ${currentModule.lessons.length}</div>${currentModule.lessons[currentLesson][1]}<div class="note-tools"><button class="btn ${done?"secondary":""}" onclick="toggleComplete('${key}')">${done?"✓ Sudah dipelajari":"Tandai selesai ✓"}</button><button class="btn secondary" onclick="toggleFavorite('${currentModule.id}')">${fav?"♥ Hapus favorit":"♡ Simpan favorit"}</button><button class="btn secondary" onclick="nextLesson()">Materi berikutnya →</button></div>`}
function toggleComplete(key){completed=completed.includes(key)?completed.filter(x=>x!==key):[...completed,key];saveState();renderLessonList();renderLesson();renderCourses();updateStats();toast("Progres belajar diperbarui")}
function toggleFavorite(id){favorites=favorites.includes(id)?favorites.filter(x=>x!==id):[...favorites,id];saveState();renderLesson();updateStats();renderFavorites();toast(favorites.includes(id)?"Ditambahkan ke favorit":"Dihapus dari favorit")}
function nextLesson(){if(currentLesson<currentModule.lessons.length-1)selectLesson(currentLesson+1);else toast("Kamu sudah sampai akhir modul ini!")}
function updateStats(){const total=modules.reduce((a,m)=>a+m.lessons.length,0);document.getElementById("statLessons").textContent=completed.length;document.getElementById("statPercent").textContent=Math.round(completed.length/total*100)+"%";document.getElementById("statFav").textContent=favorites.length;document.getElementById("statQuiz").textContent=quizCount}
function renderFavorites(){const arr=modules.filter(m=>favorites.includes(m.id));document.getElementById("favoriteGrid").innerHTML=arr.length?arr.map(courseCard).join(""):'<div class="empty">Belum ada favorit. Buka materi dan tekan ♡ untuk menyimpannya.</div>'}
function renderDictionary(q=""){const arr=dictionary.filter(x=>(x[0]+" "+x[1]).toLowerCase().includes(q.toLowerCase()));document.getElementById("dictionaryList").innerHTML=arr.length?arr.map(x=>`<div class="dictionary-item"><b>${x[0]}</b><div style="color:var(--muted);font-size:13px">${x[1]}</div></div>`).join(""):'<div class="empty">Istilah tidak ditemukan.</div>'}
document.getElementById("dictionarySearch").addEventListener("input",e=>renderDictionary(e.target.value));
function renderQuiz(){document.getElementById("quizQuestions").innerHTML=quiz.map((q,i)=>`<div class="quiz-question"><b>${i+1}. ${q[0]}</b>${q[1].map((o,j)=>`<label class="option"><input type="radio" name="q${i}" value="${j}">${o}</label>`).join("")}</div>`).join("")}
function submitQuiz(){let score=0,answered=0;quiz.forEach((q,i)=>{const selected=document.querySelector(`input[name="q${i}"]:checked`);if(selected){answered++;if(Number(selected.value)===q[2])score++}});if(!answered){toast("Jawab minimal satu pertanyaan dulu.");return}quizCount++;saveState();updateStats();const percent=Math.round(score/quiz.length*100);document.getElementById("quizResult").innerHTML=`<div class="result"><h2 style="margin:0">Nilai kamu: ${percent}/100</h2><p>Jawaban benar ${score} dari ${quiz.length}. Kamu menjawab ${answered} soal.</p><p>${percent>=80?"Mantap! Pemahaman dasar kamu bagus.":percent>=60?"Bagus, terus ulangi materi yang belum dikuasai.":"Jangan menyerah. Baca kembali materi lalu coba lagi."}</p><button class="btn secondary small" onclick="renderQuiz();document.getElementById('quizResult').innerHTML=''">Ulangi kuis</button></div>`;document.getElementById("quizResult").scrollIntoView({behavior:"smooth",block:"center"})}
function saveNote(){const title=document.getElementById("noteTitle").value.trim(),body=document.getElementById("noteText").value.trim();if(!title||!body){toast("Isi judul dan catatan terlebih dahulu.");return}notes.unshift({id:Date.now(),title,body,date:new Date().toLocaleDateString("id-ID")});saveState();clearNoteForm();renderNotes();toast("Catatan berhasil disimpan")}
function clearNoteForm(){document.getElementById("noteTitle").value="";document.getElementById("noteText").value=""}
function renderNotes(){document.getElementById("notesList").innerHTML=notes.length?notes.map(n=>`<div class="card"><span class="tag">${n.date}</span><h3>${escapeHTML(n.title)}</h3><p style="color:var(--muted);white-space:pre-wrap;font-size:13px">${escapeHTML(n.body)}</p><button class="btn secondary small" onclick="deleteNote(${n.id})">Hapus catatan</button></div>`).join(""):'<div class="empty">Belum ada catatan. Tulis rangkuman pertamamu di atas.</div>'}
function deleteNote(id){if(!confirm("Hapus catatan ini?"))return;notes=notes.filter(n=>n.id!==id);saveState();renderNotes();toast("Catatan dihapus")}
function escapeHTML(s){return s.replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
renderCourses();renderDictionary();renderQuiz();renderNotes();renderFavorites();
</script>
</body>
</html>
