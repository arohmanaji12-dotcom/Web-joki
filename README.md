
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Jasa Joki Arduino & Web</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700&family=Poppins:wght@400;600&display=swap');

    * {margin:0;padding:0;box-sizing:border-box}
    body {
      font-family: 'Poppins', sans-serif;
      background: radial-gradient(circle at top, #0a0f1c, #000);
      color: #fff;
      overflow-x: hidden;
    }

    /* Navbar */
    nav {
      display:flex;
      justify-content:space-between;
      align-items:center;
      padding:20px 50px;
      position:sticky;
      top:0;
      z-index:999;
      background:rgba(0,0,0,0.7);
      backdrop-filter: blur(8px);
    }
    nav h1 {
      font-family:'Orbitron',sans-serif;
      color:#00eaff;
      text-shadow:0 0 10px #00eaff;
      font-size:1.5rem;
    }
    nav ul {
      list-style:none;
      display:flex;
      gap:30px;
    }
    nav ul li a {
      text-decoration:none;
      color:#fff;
      position:relative;
      font-weight:600;
      transition:.3s;
    }
    nav ul li a::after {
      content:"";
      position:absolute;
      bottom:-5px;left:0;width:0;height:2px;
      background:#00eaff;
      transition:.3s;
    }
    nav ul li a:hover::after {width:100%}

    /* Hero Section */
    .hero {
      text-align:center;
      padding:120px 20px 100px;
    }
    .hero h2 {
      font-size:2.8rem;
      font-family:'Orbitron',sans-serif;
      color:#00eaff;
      text-shadow:0 0 20px #00eaff;
      margin-bottom:15px;
      animation:glow 3s infinite alternate;
    }
    .hero p {opacity:.9;font-size:1.2rem;margin-bottom:30px}
    .hero button {
      background:linear-gradient(90deg,#00eaff,#0088ff);
      border:none;
      padding:14px 30px;
      border-radius:40px;
      font-weight:bold;
      color:#fff;
      cursor:pointer;
      box-shadow:0 0 15px #00eaff;
      transition:.3s;
    }
    .hero button:hover {
      background:linear-gradient(90deg,#00b3ff,#005eff);
      box-shadow:0 0 25px #00eaff;
    }
    @keyframes glow {from{text-shadow:0 0 5px #00eaff}to{text-shadow:0 0 30px #00eaff}}

    /* Container Services */
    .container {
      padding:80px 50px;
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
      gap:30px;
    }
    .card {
      background:rgba(255,255,255,0.05);
      border-radius:20px;
      padding:30px;
      text-align:center;
      backdrop-filter: blur(15px);
      border:1px solid rgba(255,255,255,0.1);
      transition:.4s;
      box-shadow:0 0 15px rgba(0,234,255,0.2);
    }
    .card:hover {transform:translateY(-10px);box-shadow:0 0 30px rgba(0,234,255,.6)}
    .card h2 {color:#00eaff;margin-bottom:10px;font-size:1.6rem}

    /* Why Us */
    .why {
      text-align:center;
      padding:80px 40px;
    }
    .why h2 {font-family:'Orbitron';color:#00eaff;margin-bottom:40px}
    .why-list {
      display:flex;
      flex-wrap:wrap;
      justify-content:center;
      gap:30px;
    }
    .why-item {
      background:rgba(255,255,255,0.05);
      border-radius:15px;
      padding:25px;
      width:250px;
      box-shadow:0 0 15px rgba(0,234,255,.2);
      transition:.3s;
    }
    .why-item:hover {transform:scale(1.05);box-shadow:0 0 20px rgba(0,234,255,.5)}

    /* Pricing */
    .pricing {padding:80px 40px;text-align:center}
    .pricing h2 {color:#00eaff;margin-bottom:40px;font-family:'Orbitron'}
    .pricing-grid {
      display:flex;flex-wrap:wrap;gap:30px;justify-content:center
    }
    .price-card {
      background:rgba(255,255,255,0.05);
      padding:30px;
      border-radius:15px;
      width:280px;
      box-shadow:0 0 15px rgba(0,234,255,.3);
      transition:.3s;
    }
    .price-card:hover {transform:translateY(-10px)}
    .price-card h3 {margin-bottom:15px;color:#00eaff}
    .price-card ul {list-style:none;text-align:left;margin-bottom:20px}
    .price-card ul li {margin:8px 0}
    .price-card button {width:100%}

    /* Testimonial */
    .testimonial {
      padding:80px 40px;
      background:rgba(255,255,255,0.02);
      text-align:center;
    }
    .testimonial h2 {color:#00eaff;margin-bottom:40px;font-family:'Orbitron'}
    .testimonial-slider {overflow:hidden;position:relative;width:100%;max-width:800px;margin:auto}
    .testimonial-track {
      display:flex;gap:30px;
      animation:slide 15s linear infinite;
    }
    .testimonial-item {
      min-width:300px;
      background:rgba(255,255,255,0.05);
      padding:20px;
      border-radius:15px;
      box-shadow:0 0 15px rgba(0,234,255,.3);
    }
    @keyframes slide {
      0%{transform:translateX(0)}
      100%{transform:translateX(-50%)}
    }

    /* Popup */
    .popup {display:none;position:fixed;top:0;left:0;width:100%;height:100%;
      background:rgba(0,0,0,.8);justify-content:center;align-items:center;z-index:999}
    .popup-content {
      background:rgba(20,30,50,.95);
      padding:40px;border-radius:20px;
      width:90%;max-width:420px;text-align:center;
      box-shadow:0 0 25px rgba(0,234,255,.6);
      animation:fadeIn .3s ease;
    }
    .popup-content input,.popup-content textarea {
      width:100%;margin:12px 0;padding:12px;border:none;border-radius:10px;outline:none
    }
    .close {cursor:pointer;color:#ff4d4d;font-size:22px;float:right}
    @keyframes fadeIn {from{transform:scale(.9);opacity:0}to{transform:scale(1);opacity:1}}

    footer {
      text-align:center;padding:40px;background:rgba(255,255,255,0.05);
      border-top:1px solid rgba(255,255,255,0.1);margin-top:50px;font-size:.9rem;opacity:.8
    }
  </style>
</head>
<body>

<!-- Navbar -->
<nav>
  <h1>⚡ Joki Project</h1>
  <ul>
    <li><a href="#arduino">Arduino</a></li>
    <li><a href="#web">Web</a></li>
    <li><a href="#why">Kenapa Kami</a></li>
    <li><a href="#pricing">Harga</a></li>
    <li><a href="#testimoni">Testimoni</a></li>
    <li><a href="#order">Order</a></li>
  </ul>
</nav>

<!-- Hero -->
<section class="hero">
  <h2>Solusi Cepat & Futuristik untuk Projectmu</h2>
  <p>Kami siap membantu pengerjaan project Arduino & Website dengan hasil profesional dan tepat waktu.</p>
  <button onclick="openPopup('Konsultasi')">Konsultasi Gratis</button>
</section>

<!-- Services -->
<div class="container">
  <div class="card" id="arduino">
    <h2>🔧 Jasa Joki Arduino</h2>
    <p>IoT, sensor, robotik, otomasi, dengan dokumentasi rapi & support revisi.</p>
    <button onclick="openPopup('Arduino')">Pesan Sekarang</button>
  </div>
  <div class="card" id="web">
    <h2>🌐 Jasa Joki Web</h2>
    <p>Website modern: toko online, company profile, sistem custom dengan desain responsif.</p>
    <button onclick="openPopup('Web')">Pesan Sekarang</button>
  </div>
</div>

<!-- Why Us -->
<section class="why" id="why">
  <h2>Kenapa Pilih Kami?</h2>
  <div class="why-list">
    <div class="why-item">⚡ Cepat & Tepat Waktu</div>
    <div class="why-item">🎯 Hasil Profesional</div>
    <div class="why-item">💬 Konsultasi Gratis</div>
    <div class="why-item">🛠️ Garansi Revisi</div>
  </div>
</section>

<!-- Pricing -->
<section class="pricing" id="pricing">
  <h2>Paket Harga</h2>
  <div class="pricing-grid">
    <div class="price-card">
      <h3>Basic</h3>
      <ul>
        <li>1 Project Sederhana</li>
        <li>Dokumentasi Dasar</li>
        <li>Support 7 Hari</li>
      </ul>
      <button onclick="openPopup('Basic Package')">Pesan</button>
    </div>
    <div class="price-card">
      <h3>Pro</h3>
      <ul>
        <li>Fitur Custom</li>
        <li>Dokumentasi Lengkap</li>
        <li>Support 30 Hari</li>
      </ul>
      <button onclick="openPopup('Pro Package')">Pesan</button>
    </div>
    <div class="price-card">
      <h3>Premium</h3>
      <ul>
        <li>All in One</li>
        <li>Free Konsultasi 24/7</li>
        <li>Garansi Revisi Unlimited</li>
      </ul>
      <button onclick="openPopup('Premium Package')">Pesan</button>
    </div>
  </div>
</section>

<!-- Testimoni -->
<section class="testimonial" id="testimoni">
  <h2>Testimoni Client</h2>
  <div class="testimonial-slider">
    <div class="testimonial-track">
      <div class="testimonial-item">“Project Arduino saya selesai tepat waktu, hasilnya keren!” – Budi</div>
      <div class="testimonial-item">“Web toko online saya jadi modern & responsif. Recommended!” – Sinta</div>
      <div class="testimonial-item">“Pelayanan cepat dan ramah, saya puas banget.” – Andi</div>
    </div>
  </div>
</section>

<!-- Footer -->
<footer>
  <p>© 2025 Joki Project | Dibuat dengan teknologi modern 🚀</p>
  <p>Hubungi kami: <a href="https://wa.me/6281234567890" style="color:#00eaff">WhatsApp</a> | <a href="#" style="color:#00eaff">Instagram</a></p>
</footer>

<!-- Popup Form -->
<div class="popup" id="popupForm">
  <div class="popup-content">
    <span class="close" onclick="closePopup()">&times;</span>
    <h2 id="popupTitle">Form Pemesanan</h2>
    <form onsubmit="sendToWhatsApp(event)">
      <input type="text" id="nama" placeholder="Nama Anda" required>
      <input type="text" id="kontak" placeholder="Email / WhatsApp" required>
      <textarea id="project" rows="4" placeholder="Deskripsi project anda..." required></textarea>
      <button type="submit">Kirim via WhatsApp</button>
    </form>
  </div>
</div>

<script>
  let layananDipilih = "";

  function openPopup(service) {
    layananDipilih = service;
    document.getElementById("popupForm").style.display = "flex";
    document.getElementById("popupTitle").innerText = "Pesan Jasa " + service;
  }

  function closePopup() {
    document.getElementById("popupForm").style.display = "none";
  }

  function sendToWhatsApp(event) {
    event.preventDefault();

    let nama = document.getElementById("nama").value;
    let kontak = document.getElementById("kontak").value;
    let project = document.getElementById("project").value;

    // Ganti nomor WA di sini
    let nomor = "6281234567890";

    let pesan = `Halo, saya ingin pesan jasa!\n\nLayanan: ${layananDipilih}\nNama: ${nama}\nKontak: ${kontak}\nProject: ${project}`;

    let url = `https://wa.me/${nomor}?text=${encodeURIComponent(pesan)}`;
    window.open(url, "_blank");
  }
</script>
</body>
</html>
