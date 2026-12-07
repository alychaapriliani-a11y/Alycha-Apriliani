[gemini-code-1796637041071.html](https://github.com/user-attachments/files/35972989/gemini-code-1796637041071.html)
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Alycha Apriliani — Personal Website</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --sky-50: #f0f9ff;
      --sky-100: #e0f2fe;
      --sky-200: #bae6fd;
      --sky-400: #38bdf8;
      --sky-500: #0ea5e9;
      --sky-600: #0284c7;
      --slate-900: #0f172a;
      --slate-600: #475569;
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
      font-family: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
      background: linear-gradient(180deg, var(--sky-50) 0%, var(--white) 45%, var(--sky-50) 100%);
      color: var(--slate-900);
      line-height: 1.65;
    }

    /* Navbar */
    header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(255, 255, 255, 0.8);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--sky-100);
    }

    .nav-container {
      max-width: 1040px;
      margin: 0 auto;
      padding: 1rem 1.5rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      font-weight: 700;
      font-size: 1.15rem;
      color: var(--sky-600);
      text-decoration: none;
      letter-spacing: -0.02em;
    }

    nav ul {
      list-style: none;
      display: flex;
      gap: 1.75rem;
    }

    nav a {
      text-decoration: none;
      color: var(--slate-600);
      font-weight: 500;
      font-size: 0.95rem;
      transition: color 0.2s ease;
    }

    nav a:hover {
      color: var(--sky-600);
    }

    /* Container Umum */
    .container {
      max-width: 1040px;
      margin: 0 auto;
      padding: 0 1.5rem;
    }

    section {
      padding: 4.5rem 0;
    }

    /* Hero Section */
    .hero {
      padding: 5.5rem 0 4.5rem;
      text-align: center;
    }

    .badge {
      display: inline-block;
      background: var(--sky-100);
      color: var(--sky-600);
      padding: 0.4rem 1rem;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 1.25rem;
    }

    .hero h1 {
      font-size: clamp(2.1rem, 5vw, 3.25rem);
      font-weight: 700;
      letter-spacing: -0.03em;
      line-height: 1.15;
      margin-bottom: 1.25rem;
    }

    .hero h1 span {
      color: var(--sky-500);
    }

    .hero p {
      max-width: 600px;
      margin: 0 auto 2rem;
      color: var(--slate-600);
      font-size: 1.05rem;
    }

    .btn-group {
      display: flex;
      gap: 1rem;
      justify-content: center;
      flex-wrap: wrap;
    }

    .btn-primary {
      background: var(--sky-500);
      color: var(--white);
      padding: 0.8rem 1.6rem;
      border-radius: 12px;
      text-decoration: none;
      font-weight: 600;
      box-shadow: 0 8px 20px rgba(14, 165, 233, 0.25);
      transition: transform 0.2s ease, background 0.2s ease;
    }

    .btn-primary:hover {
      background: var(--sky-600);
      transform: translateY(-2px);
    }

    .btn-secondary {
      background: var(--white);
      color: var(--sky-600);
      border: 1.5px solid var(--sky-200);
      padding: 0.8rem 1.6rem;
      border-radius: 12px;
      text-decoration: none;
      font-weight: 600;
      transition: border-color 0.2s ease, background 0.2s ease;
    }

    .btn-secondary:hover {
      background: var(--sky-50);
      border-color: var(--sky-400);
    }

    /* Section Title */
    .section-title {
      font-size: 1.75rem;
      font-weight: 700;
      margin-bottom: 0.75rem;
      letter-spacing: -0.02em;
    }

    .section-subtitle {
      color: var(--slate-600);
      margin-bottom: 2.25rem;
    }

    /* About Card */
    .about-card {
      background: var(--white);
      border: 1px solid var(--sky-100);
      border-radius: 20px;
      padding: 2.25rem;
      box-shadow: 0 10px 30px rgba(14, 165, 233, 0.06);
    }

    .about-card p {
      color: var(--slate-600);
      font-size: 1.02rem;
    }

    /* Grid Proyek & Keahlian */
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.5rem;
    }

    .card {
      background: var(--white);
      border: 1px solid var(--sky-100);
      border-radius: 18px;
      padding: 1.75rem;
      box-shadow: 0 8px 24px rgba(14, 165, 233, 0.05);
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    .card:hover {
      transform: translateY(-4px);
      border-color: var(--sky-400);
    }

    .card-tag {
      display: inline-block;
      font-size: 0.78rem;
      font-weight: 600;
      color: var(--sky-600);
      background: var(--sky-100);
      padding: 0.25rem 0.7rem;
      border-radius: 8px;
      margin-bottom: 0.9rem;
    }

    .card h3 {
      font-size: 1.15rem;
      margin-bottom: 0.5rem;
    }

    .card p {
      color: var(--slate-600);
      font-size: 0.95rem;
    }

    /* Kontak */
    .contact-box {
      background: linear-gradient(135deg, var(--sky-500), var(--sky-400));
      color: var(--white);
      border-radius: 24px;
      padding: 3rem 2rem;
      text-align: center;
      box-shadow: 0 16px 36px rgba(14, 165, 233, 0.25);
    }

    .contact-box h2 {
      font-size: 1.85rem;
      margin-bottom: 0.75rem;
    }

    .contact-box p {
      color: var(--sky-50);
      max-width: 520px;
      margin: 0 auto 1.75rem;
    }

    .btn-white {
      display: inline-block;
      background: var(--white);
      color: var(--sky-600);
      padding: 0.85rem 1.75rem;
      border-radius: 12px;
      text-decoration: none;
      font-weight: 600;
      transition: transform 0.2s ease;
    }

    .btn-white:hover {
      transform: translateY(-2px);
    }

    /* Footer */
    footer {
      text-align: center;
      padding: 2rem 1.5rem;
      color: var(--slate-600);
      font-size: 0.9rem;
      border-top: 1px solid var(--sky-100);
    }

    @media (max-width: 640px) {
      nav ul {
        gap: 1rem;
      }
      section {
        padding: 3.25rem 0;
      }
    }
  </style>
</head>
<body>

  <!-- Navigasi Atas -->
  <header>
    <div class="nav-container">
      <a href="#" class="logo">Alycha.</a>
      <nav>
        <ul>
          <li><a href="#tentang">Tentang</a></li>
          <li><a href="#karya">Karya</a></li>
          <li><a href="#kontak">Kontak</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main class="container">
    <!-- Bagian Pembuka (Hero) -->
    <section class="hero">
      <span class="badge">Selamat datang di ruang digital saya</span>
      <h1>Halo, saya <span>Alycha Apriliani</span></h1>
      <!-- Ganti kalimat di bawah ini sesuai profil atau minat Anda -->
      <p>
        Saya sedang membangun personal website untuk berbagi cerita, catatan belajar,
        serta berbagai karya dan proyek yang saya kerjakan.
      </p>
      <div class="btn-group">
        <a href="#karya" class="btn-primary">Lihat Karya</a>
        <a href="#kontak" class="btn-secondary">Hubungi Saya</a>
      </div>
    </section>

    <!-- Bagian Tentang Saya -->
    <section id="tentang">
      <h2 class="section-title">Tentang Saya</h2>
      <p class="section-subtitle">Perkenalan singkat mengenai latar belakang dan minat saya.</p>
      <div class="about-card">
        <!-- Ganti paragraf ini dengan cerita singkat Anda -->
        <p>
          Saya tertarik pada dunia teknologi, desain web, dan pengembangan diri.
          Melalui website ini, saya mendokumentasikan perjalanan belajar saya serta
          membangun portofolio yang terus berkembang seiring waktu.
        </p>
      </div>
    </section>

    <!-- Bagian Karya / Proyek -->
    <section id="karya">
      <h2 class="section-title">Karya &amp; Fokus</h2>
      <p class="section-subtitle">Beberapa hal yang sedang saya pelajari dan kerjakan.</p>
      <div class="grid">
        <article class="card">
          <span class="card-tag">Web Design</span>
          <h3>Personal Website</h3>
          <p>Membangun laman web pribadi pertama yang bersih, cepat, dan responsif menggunakan HTML, CSS, dan GitHub Pages.</p>
        </article>
        <article class="card">
          <span class="card-tag">Catatan</span>
          <h3>Jurnal Belajar</h3>
          <p>Kumpulan ringkasan materi, tips produktivitas, dan eksperimen kecil yang saya tulis selama belajar hal baru.</p>
        </article>
        <article class="card">
          <span class="card-tag">Kolaborasi</span>
          <h3>Proyek Terbuka</h3>
          <p>Terbuka untuk berdiskusi dan berkolaborasi dalam proyek kreatif maupun pengembangan web pemula.</p>
        </article>
      </div>
    </section>

    <!-- Bagian Kontak -->
    <section id="kontak">
      <div class="contact-box">
        <h2>Mari Terhubung</h2>
        <p>Punya pertanyaan, ide kolaborasi, atau sekadar ingin menyapa? Anda bisa menghubungi saya lewat GitHub atau email.</p>
        <!-- Ganti tautan di bawah dengan email atau media sosial Anda -->
        <a href="https://github.com/alychaapriliani-a11y" target="_blank" rel="noopener" class="btn-white">
          Kunjungi GitHub Saya
        </a>
      </div>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Alycha Apriliani. Dibuat dengan GitHub Pages.</p>
  </footer>

</body>
</html>
