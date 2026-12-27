# pembelajaran TKJ
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>TKJ Academy</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap');
:root{--bg:#f2f6fc;--card:#fff;--txt:#17243b;--muted:#718096;--blue:#2563eb}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Inter,sans-serif;background:var(--bg);color:var(--txt)}
body.dark{--bg:#101827;--card:#1c2940;--txt:#f1f5ff;--muted:#a9b6ca}
header{background:#101c35;color:white;padding:18px 5%;display:flex;justify-content:space-between;align-items:center}
.logo{font-size:21px;font-weight:800}.logo span{color:#60a5fa}
button{cursor:pointer}
header button{padding:10px 15px;border:0;border-radius:9px;background:#304666;color:white}
.layout{display:flex;min-height:100vh}
aside{width:220px;background:#101c35;padding:22px 12px;flex-shrink:0}
aside button{width:100%;text-align:left;padding:13px 12px;margin:3px 0;border:0;border-radius:8px;background:transparent;color:#cbd5e1}
aside button:hover{background:#304666;color:white}
main{flex:1;padding:30px 4%;min-width:0}
.hero{padding:35px;border-radius:18px;background:linear-gradient(120deg,#1d4ed8,#6366f1);color:white}
.hero h1{font-size:32px;margin:15px 0}
.hero p{font-size:14px;line-height:1.8;color:#e5eaff}
input{padding:14px;border:1px solid #ddd;border-radius:10px;width:100%;margin-top:20px;font-size:14px}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin:20px 0}
.stat,.topic,.lesson{background:var(--card);padding:20px;border-radius:13px;border:1px solid #dce4ef}
.stat strong{font-size:24px;color:var(--blue)}
.stat p,.topic p,.lesson p{font-size:13px;color:var(--muted);margin-top:8px;line-height:1.8}
h2{margin:25px 0 16px;font-size:20px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:14px}
.topic{cursor:pointer;transition:.2s}
.topic:hover{transform:translateY(-4px);border-color:var(--blue)}
.topic .icon{font-size:30px}
.topic h3{margin-top:12px;font-size:15px}
.topic span{display:inline-block;color:var(--blue);font-size:12px;margin-top:12px;font-weight:700}
.lesson{margin-bottom:13px}
.lesson h3{font-size:16px;margin-bottom:10px}
.lesson h4{margin-top:15px;font-size:14px}
.lesson code{display:block;background:#101c35;color:#91e8ff;padding:15px;border-radius:8px;white-space:pre-wrap;overflow-wrap:anywhere;margin-top:10px;font-size:12px;line-height:1.8}
.lesson ul{padding-left:20px;color:var(--muted);font-size:13px;line-height:2}
.back{padding:11px 17px;border:0;background:var(--blue);color:white;border-radius:8px;margin-bottom:15px}
footer{text-align:center;color:var(--muted);font-size:12px;padding:35px}
@media(max-width:650px){
.layout{display:block}
aside{width:100%;display:flex;overflow-x:auto;padding:8px}
aside button{width:auto;white-space:nowrap}
main{padding:18px 12px}
.hero{padding:24px}
.hero h1{font-size:25px}
.stats{gap:7px}
.stat{padding:12px}
.stat strong{font-size:19px}
}
</style>
</head>
<body>
<header>
<div class="logo">TKJ<span>ACADEMY.</span></div>
<button onclick="document.body.classList.toggle('dark')">☾ Mode</button>
</header>

<div class="layout">
<aside>
<button onclick="home()">⌂ Dashboard</button>
<button onclick="all()">▤ Semua Materi</button>
<button onclick="category('network')">🌐 Jaringan</button>
<button onclick="category('hardware')">💻 Hardware</button>
<button onclick="category('linux')">🐧 Linux</button>
<button onclick="category('server')">🖥️ Server</button>
<button onclick="category('web')">🌍 Web</button>
<button onclick="category('security')">🔐 Cyber Security</button>
</aside>

<main>
<div class="hero" id="hero">
<small>WELCOME TO TKJ ACADEMY</small>
<h1>Learn Technology.<br>Build Your Future.</h1>
<p>Belajar Teknik Komputer dan Jaringan dari dasar sampai mahir. Semua materi dalam satu tempat.</p>
<input id="search" placeholder="🔍 Cari materi, misalnya subnetting..." oninput="search()">
</div>

<div class="stats">
<div class="stat"><strong id="count">0</strong><p>Materi tersedia</p></div>
<div class="stat"><strong>7</strong><p>Bidang pembelajaran</p></div>
<div class="stat"><strong>24/7</strong><p>Akses belajar</p></div>
</div>

<h2 id="heading">Jelajahi Materi</h2>
<div class="grid" id="cards"></div>
<div id="content"></div>

<footer>TKJ ACADEMY © 2026<br>Learn • Practice • Secure</footer>
</main>
</div>

<script>
const data=[
{
id:"hardware",icon:"💻",name:"Hardware Komputer",desc:"Komponen dan perangkat komputer.",
lessons:[
["Pengertian Hardware","Hardware adalah seluruh komponen fisik komputer.","Contoh: motherboard, processor, RAM, SSD, HDD, PSU, monitor, keyboard."],
["Processor","CPU merupakan unit pemrosesan utama komputer.","ALU melakukan operasi aritmatika dan logika. Control Unit mengatur instruksi."],
["RAM","RAM menyimpan data sementara saat program berjalan.","RAM bersifat volatile. Contoh DDR3, DDR4 dan DDR5."],
["Storage","Media penyimpanan data komputer.","HDD menggunakan piringan magnetik. SSD menggunakan flash memory."],
["Motherboard","Papan utama penghubung komponen komputer.","Terdapat socket CPU, slot RAM, PCIe, SATA dan M.2."],
["Power Supply","PSU menyediakan daya listrik untuk komponen komputer.","PSU mengubah listrik AC menjadi tegangan DC yang dibutuhkan komputer."]
]},
{
id:"network",icon:"🌐",name:"Jaringan Komputer",desc:"Jaringan dari dasar sampai tingkat lanjut.",
lessons:[
["Pengertian Jaringan","Jaringan komputer adalah hubungan dua perangkat atau lebih untuk bertukar data.","Contoh: LAN sekolah, Wi-Fi rumah dan internet."],
["Jenis Jaringan","PAN, LAN, MAN dan WAN merupakan klasifikasi jaringan berdasarkan cakupan.","LAN digunakan dalam area terbatas. WAN menghubungkan wilayah geografis luas."],
["Topologi Jaringan","Topologi adalah pola hubungan antarperangkat jaringan.","Star, Bus, Ring, Mesh dan Tree."],
["Perangkat Jaringan","Perangkat yang digunakan untuk membangun jaringan.","Router, switch, hub, access point, modem dan firewall."],
["OSI Layer","Model referensi komunikasi jaringan yang terdiri dari tujuh lapisan.","7 Application\n6 Presentation\n5 Session\n4 Transport\n3 Network\n2 Data Link\n1 Physical"],
["TCP/IP","Kumpulan protokol komunikasi yang digunakan internet.","TCP menjamin pengiriman data. UDP tidak menjamin pengiriman."],
["MAC Address","Identitas antarmuka jaringan pada layer Data Link.","Contoh: AA:BB:CC:11:22:33."],
["IP Address","Alamat logis untuk mengidentifikasi perangkat di jaringan.","Contoh IPv4: 192.168.1.10. IPv4 menggunakan 32 bit."],
["Subnet Mask","Digunakan untuk menentukan bagian network dan host pada IP.","Contoh: 255.255.255.0 setara dengan prefix /24."],
["Subnetting","Teknik membagi jaringan menjadi beberapa jaringan kecil.","/24 = 256 alamat total, /25 = 128, /26 = 64, /27 = 32, /28 = 16, /30 = 4."],
["CIDR","Classless Inter-Domain Routing menggunakan prefix jaringan.","Contoh 192.168.1.0/24. Angka 24 menunjukkan panjang prefix."],
["VLSM","Variable Length Subnet Mask memungkinkan subnet dengan ukuran berbeda.","Digunakan untuk mengoptimalkan pembagian alamat IP."],
["Routing","Proses menentukan jalur paket antarjaringan.","Static routing dikonfigurasi manual. Dynamic routing menggunakan protokol seperti OSPF."],
["VLAN","Virtual LAN membagi jaringan switch menjadi segmen logis.","VLAN membantu segmentasi dan pengelolaan jaringan."],
["NAT","Network Address Translation menerjemahkan alamat IP.","Sering digunakan untuk menghubungkan IP privat ke internet."],
["DNS","Domain Name System menerjemahkan nama domain menjadi alamat IP.","Contoh: domain website dicari alamat IP-nya melalui DNS."],
["DHCP","Dynamic Host Configuration Protocol membagikan konfigurasi IP otomatis.","Mencakup IP, subnet mask, gateway dan DNS."],
["Port Jaringan","Port mengidentifikasi layanan komunikasi.","HTTP 80, HTTPS 443, SSH 22, DNS 53, FTP 21."],
["TCP dan UDP","Dua protokol transport pada jaringan.","TCP berorientasi koneksi. UDP tidak memerlukan pembentukan koneksi."],
["IPv6","IPv6 menggunakan alamat sepanjang 128 bit.","Contoh: 2001:db8::1."]
]},
{
id:"linux",icon:"🐧",name:"Linux & Terminal",desc:"Sistem operasi dan command line.",
lessons:[
["Pengertian Linux","Linux adalah sistem operasi berbasis kernel Linux.","Distribusi: Ubuntu, Debian, Fedora, Arch dan Kali Linux."],
["Struktur Direktori","Struktur direktori Linux dimulai dari root (/).","/home = direktori pengguna\n/etc = konfigurasi\n/var = data variabel\n/tmp = file sementara\n/bin = program penting"],
["Perintah Dasar","Terminal digunakan untuk berinteraksi dengan sistem.","pwd\nls\nwhoami\nuname -a\nclear\nman ls"],
["Manajemen File","Mengelola file dan folder melalui terminal.","mkdir folder\ncd folder\ncp file.txt salinan.txt\nmv lama.txt baru.txt\ncat file.txt"],
["Permission","Mengatur hak akses file dan folder.","r = read, w = write, x = execute.\nPerintah: ls -l"],
["Package Manager","Mengelola instalasi perangkat lunak.","sudo apt update\nsudo apt upgrade\nsudo apt install nama-paket"],
["Proses","Melihat dan mengelola proses sistem.","ps aux\ntop\nkill PID"],
["Jaringan Linux","Memeriksa konfigurasi dan konektivitas jaringan.","ip addr\nip route\nping example.com\nss -tuln"],
["SSH","Secure Shell untuk administrasi jarak jauh secara terenkripsi.","ssh user@alamat-server"],
["Bash","Shell untuk menjalankan perintah dan script.","#!/bin/bash\necho \"Hello TKJ\""]
]},
{
id:"server",icon:"🖥️",name:"Server & Administrasi",desc:"Mengelola layanan server.",
lessons:[
["Pengertian Server","Server menyediakan layanan kepada perangkat client.","Contoh web server, database server dan file server."],
["Web Server","Menerima permintaan HTTP dan mengirimkan konten web.","Contoh Apache, Nginx dan Caddy."],
["DNS Server","Mengelola penerjemahan nama domain ke IP.","Record umum: A, AAAA, CNAME, MX dan NS."],
["DHCP Server","Memberikan konfigurasi jaringan secara otomatis.","Konsep: DHCP Discover, Offer, Request, Acknowledgement."],
["Database Server","Menyimpan dan mengelola informasi terstruktur.","Contoh MySQL, PostgreSQL dan MariaDB."],
["Virtualisasi","Menjalankan mesin virtual pada satu perangkat fisik.","Contoh VirtualBox, VMware dan KVM."],
["FTP dan SFTP","Protokol transfer file.","SFTP menggunakan SSH untuk komunikasi terenkripsi."],
["Backup Server","Menyediakan salinan data untuk pemulihan.","Strategi backup harus diuji secara berkala."]
]},
{
id:"web",icon:"🌍",name:"Web Programming",desc:"HTML, CSS dan JavaScript.",
lessons:[
["HTML","HTML menyusun struktur halaman website.","<h1>Halo TKJ</h1>\n<p>Belajar HTML</p>"],
["CSS","CSS mengatur tampilan halaman web.","body {\n background: #eef2ff;\n color: #222;\n}"],
["JavaScript","Membuat website interaktif.","alert('Halo TKJ!');"],
["HTTP dan HTTPS","Protokol komunikasi antara browser dan web server.","HTTPS menggunakan TLS untuk melindungi komunikasi."],
["Hosting","Tempat menyimpan file website agar dapat diakses.","GitHub Pages dapat digunakan untuk website statis."],
["Git dan GitHub","Git mengelola versi kode. GitHub menyediakan hosting repositori.","git init\ngit add .\ngit commit -m \"update\"\ngit push"]
]},
{
id:"security",icon:"🔐",name:"Cyber Security",desc:"Keamanan jaringan dan sistem.",
lessons:[
["Pengertian Cyber Security","Praktik melindungi sistem, jaringan dan informasi.","Tujuan utamanya menjaga kerahasiaan, integritas dan ketersediaan."],
["CIA Triad","Tiga prinsip utama keamanan informasi.","Confidentiality = kerahasiaan\nIntegrity = keutuhan\nAvailability = ketersediaan"],
["Malware","Perangkat lunak yang dibuat untuk melakukan tindakan berbahaya.","Contoh virus, worm, trojan, spyware dan ransomware."],
["Phishing","Penipuan untuk memperoleh informasi sensitif melalui komunikasi palsu.","Periksa alamat situs dan jangan pernah membagikan OTP."],
["Firewall","Mengontrol lalu lintas jaringan berdasarkan aturan.","Dapat memfilter IP, port dan protokol."],
["Enkripsi","Mengubah informasi menjadi bentuk yang tidak mudah dibaca tanpa kunci.","Contoh AES dan RSA."],
["SQL Injection","Kerentanan akibat input pengguna yang tidak ditangani dengan aman dalam query database.","Pencegahan: prepared statements, validasi input dan pembatasan hak akses."],
["XSS","Cross-Site Scripting merupakan kerentanan injeksi script pada aplikasi web.","Pencegahan: output encoding dan sanitasi input."],
["Ethical Hacking","Pengujian keamanan yang dilakukan dengan izin pemilik sistem.","Tahapan: perencanaan, pengujian, analisis dan pelaporan."],
["Incident Response","Proses menangani insiden keamanan.","Persiapan, identifikasi, pembatasan dampak, pemulihan dan evaluasi."],
["MFA","Multi-Factor Authentication menambahkan faktor verifikasi akun.","Contoh password ditambah authenticator."]
]},
{
id:"mikrotik",icon:"📡",name:"Mikrotik",desc:"Administrasi router dan jaringan.",
lessons:[
["Pengertian Mikrotik","Mikrotik adalah perusahaan dan ekosistem perangkat jaringan.","RouterOS merupakan sistem operasi router Mikrotik."],
["Winbox","Aplikasi administrasi RouterOS.","Digunakan untuk mengelola konfigurasi router."],
["IP Address","Mengatur alamat IP interface router.","Menu IP > Addresses."],
["DHCP Server","Membagikan IP otomatis ke client.","Menu IP > DHCP Server."],
["Firewall","Mengatur kebijakan lalu lintas jaringan.","Menu IP > Firewall."],
["NAT","Mengatur translasi alamat jaringan.","Konfigurasi NAT harus disesuaikan dengan topologi dan kebutuhan."]
]}
];

function home(){
 document.getElementById("hero").style.display="block";
 document.getElementById("heading").textContent="Jelajahi Materi";
 document.getElementById("content").innerHTML="";
 document.getElementById("search").value="";
 render(data);
}

function render(items){
 const cards=document.getElementById("cards");
 cards.innerHTML=items.map(x=>`
 <div class="topic" onclick="openTopic('${x.id}')">
 <div class="icon">${x.icon}</div>
 <h3>${x.name}</h3>
 <p>${x.desc}</p>
 <span>${x.lessons.length} materi →</span>
 </div>`).join("");
}

function all(){
 document.getElementById("hero").style.display="none";
 document.getElementById("heading").textContent="Semua Materi";
 document.getElementById("content").innerHTML="";
 render(data);
}

function category(id){
 document.getElementById("hero").style.display="none";
 document.getElementById("content").innerHTML="";
 let item=data.find(x=>x.id===id);
 document.getElementById("heading").textContent=item?item.name:"Materi";
 render(item?[item]:[]);
}

function openTopic(id){
 const item=data.find(x=>x.id===id);
 if(!item)return;
 document.getElementById("hero").style.display="none";
 document.getElementById("heading").textContent=item.icon+" "+item.name;
 document.getElementById("cards").innerHTML="";
 document.getElementById("content").innerHTML=
 `<button class="back" onclick="all()">← Kembali</button>`+
 item.lessons.map((l,i)=>`
 <div class="lesson">
 <h3>${i+1}. ${l[0]}</h3>
 <p>${l[1]}</p>
 <code>${escapeHTML(l[2])}</code>
 </div>`).join("");
}

function escapeHTML(s){
 return s.replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;");
}

function search(){
 let q=document.getElementById("search").value.toLowerCase();
 document.getElementById("hero").style.display="block";
 document.getElementById("heading").textContent="Hasil Pencarian";
 document.getElementById("content").innerHTML="";
 let results=data.map(x=>{
 let lessons=x.lessons.filter(l=>(l[0]+" "+l[1]+" "+l[2]).toLowerCase().includes(q));
 return {...x,lessons};
 }).filter(x=>x.name.toLowerCase().includes(q)||x.lessons.length);
 render(results);
 if(!q)home();
}

document.getElementById("count").textContent=
 data.reduce((n,x)=>n+x.lessons.length,0);

render(data);
</script>
</body>
</html>
