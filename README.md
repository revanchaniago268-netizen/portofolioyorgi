<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Yorgi Syukrizal — Portofolio Pribadi</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #f4f6f9;
      --surface: #ffffff;
      --navy: #0f2557;
      --navy-deep: #091738;
      --gold: #c59b27;
      --gold-soft: rgba(197, 155, 39, 0.14);
      --ink: #131c2e;
      --muted: #5a677d;
      --border: #e2e8f0;
      --shadow: 0 18px 45px rgba(15, 37, 87, 0.08);
    }

    *, *::before, *::after { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: 'Plus Jakarta Sans', sans-serif;
      background: var(--bg);
      color: var(--ink);
      line-height: 1.65;
    }

    h1, h2, .serif {
      font-family: 'Cormorant Garamond', serif;
      letter-spacing: -0.01em;
    }

    /* Header Banner */
    .hero-banner {
      background:
        radial-gradient(circle at 85% 20%, rgba(197, 155, 39, 0.22), transparent 45%),
        linear-gradient(135deg, var(--navy-deep) 0%, var(--navy) 65%, #1b3b7a 100%);
      color: #fff;
      padding: 28px 20px 118px;
      position: relative;
    }

    .topbar {
      max-width: 980px;
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    .brand {
      font-weight: 700;
      font-size: 0.95rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: #f8fafc;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }

    .brand-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--gold);
    }

    .actions {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .btn-ghost, .btn-gold, .btn-navy {
      border: 1px solid rgba(255, 255, 255, 0.28);
      background: rgba(255, 255, 255, 0.08);
      color: #fff;
      padding: 8px 14px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
      transition: 0.2s ease;
      font-family: inherit;
    }

    .btn-ghost:hover { background: rgba(255, 255, 255, 0.18); }

    .btn-gold {
      background: var(--gold);
      border-color: var(--gold);
      color: var(--navy-deep);
    }

    .btn-gold:hover { filter: brightness(1.06); }

    .btn-navy {
      background: var(--navy);
      border-color: var(--navy);
      color: #fff;
      border-radius: 10px;
      padding: 11px 18px;
    }

    .btn-navy:hover { background: var(--navy-deep); }

    /* Container */
    .wrap {
      max-width: 980px;
      margin: 0 auto;
      padding: 0 20px 64px;
    }

    /* Floating Profile Card */
    .profile-card {
      margin-top: -88px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 24px;
      box-shadow: var(--shadow);
      padding: 32px;
      position: relative;
      z-index: 5;
    }

    .profile-top {
      display: flex;
      align-items: center;
      gap: 28px;
      flex-wrap: wrap;
    }

    .avatar-wrap {
      width: 124px;
      height: 124px;
      border-radius: 50%;
      padding: 4px;
      background: linear-gradient(135deg, var(--gold), #f3df9e, var(--navy));
      flex-shrink: 0;
    }

    .avatar-wrap img,
    .avatar-fallback {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      object-fit: cover;
      object-position: center top;
      display: block;
      background: var(--navy-deep);
      color: var(--gold);
      font-family: 'Cormorant Garamond', serif;
      font-size: 2.3rem;
      font-weight: 700;
    }

    .avatar-fallback {
      display: none;
      place-items: center;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 4px 12px;
      border-radius: 999px;
      background: var(--gold-soft);
      color: #8a6910;
      font-size: 0.78rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
    }

    .profile-name {
      margin: 8px 0 4px;
      font-size: clamp(2rem, 4vw, 2.85rem);
      line-height: 1.08;
      color: var(--navy-deep);
    }

    .profile-role {
      margin: 0;
      color: var(--muted);
      font-size: 0.98rem;
      font-weight: 500;
    }

    .gold-rule {
      width: 64px;
      height: 3px;
      background: linear-gradient(90deg, var(--gold), transparent);
      margin: 18px 0 0;
      border-radius: 99px;
    }

    /* Tabs */
    .tabs {
      display: flex;
      gap: 6px;
      margin-top: 26px;
      padding-top: 18px;
      border-top: 1px solid var(--border);
      flex-wrap: wrap;
    }

    .tab-btn {
      background: transparent;
      border: 1px solid transparent;
      color: var(--muted);
      padding: 9px 16px;
      border-radius: 10px;
      font-weight: 600;
      font-size: 0.9rem;
      cursor: pointer;
      font-family: inherit;
      transition: 0.2s ease;
    }

    .tab-btn:hover { color: var(--navy); background: #f1f5f9; }

    .tab-btn.active {
      color: var(--navy-deep);
      background: var(--gold-soft);
      border-color: rgba(197, 155, 39, 0.35);
    }

    /* Sections */
    .section-card {
      margin-top: 22px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 30px;
      box-shadow: 0 10px 30px rgba(15, 37, 87, 0.04);
    }

    .section-card.hidden { display: none; }

    .section-head {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: 12px;
      margin-bottom: 18px;
      padding-bottom: 12px;
      border-bottom: 1px solid var(--border);
    }

    .section-title {
      margin: 0;
      font-size: 1.95rem;
      color: var(--navy-deep);
    }

    .section-num {
      font-size: 0.8rem;
      font-weight: 700;
      color: var(--gold);
      letter-spacing: 0.12em;
    }

    .bio-table {
      width: 100%;
      border-collapse: collapse;
    }

    .bio-table td {
      padding: 10px 6px;
      border-bottom: 1px solid #eef2f7;
      vertical-align: top;
    }

    .bio-table td:first-child {
      width: 210px;
      font-weight: 600;
      color: var(--navy);
    }

    .bio-intro {
      margin: 0 0 16px;
      color: var(--muted);
    }

    .list-clean {
      margin: 0;
      padding-left: 18px;
      color: var(--ink);
    }

    .list-clean li { margin-bottom: 8px; }

    .chips {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 12px;
    }

    .chip {
      padding: 6px 12px;
      border-radius: 999px;
      background: #f1f5f9;
      color: var(--navy-deep);
      font-size: 0.85rem;
      font-weight: 600;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 14px;
    }

    .field label {
      display: block;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 6px;
      color: var(--navy);
    }

    .field input, .field textarea {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid var(--border);
      border-radius: 10px;
      font-family: inherit;
      font-size: 0.95rem;
    }

    .field textarea { min-height: 110px; resize: vertical; }

    @media print {
      .actions, .tabs, #contact { display: none !important; }
      .hero-banner { padding-bottom: 40px; }
      .profile-card { margin-top: -20px; box-shadow: none; }
      .section-card.hidden { display: block !important; }
    }
  </style>
</head>
<body>
  <header class="hero-banner">
    <div class="topbar">
      <a class="brand" href="#top"><span class="brand-dot"></span><span id="brandText">Profil Pribadi</span></a>
      <div class="actions">
        <button class="btn-ghost" type="button" id="langBtn">ID / EN</button>
        <button class="btn-gold" type="button" id="printBtn">Cetak / PDF</button>
      </div>
    </div>
  </header>

  <main class="wrap" id="top">
    <section class="profile-card">
      <div class="profile-top">
        <div class="avatar-wrap">
          <img
            src="./foto.jpeg"
            alt="Foto Profil Yorgi Syukrizal"
            loading="eager"
            onload="this.style.display='block'; this.nextElementSibling.style.display='none';"
            onerror="this.style.display='none'; this.nextElementSibling.style.display='grid';"
          />
          <div class="avatar-fallback">YS</div>
        </div>
        <div>
          <span class="eyebrow" id="eyebrowText">Portofolio &amp; CV</span>
          <h1 class="profile-name">Yorgi Syukrizal</h1>
          <p class="profile-role" id="roleText">Mahasiswa Universitas Syedza Saintika | Teknologi Laboratorium Medik</p>
          <div class="gold-rule"></div>
        </div>
      </div>

      <nav class="tabs" aria-label="Navigasi bagian">
        <button class="tab-btn active" type="button" data-tab="biodata" data-id="Biodata" data-en="Biodata">Biodata</button>
        <button class="tab-btn" type="button" data-tab="education" data-id="Pendidikan" data-en="Education">Pendidikan</button>
        <button class="tab-btn" type="button" data-tab="skills" data-id="Keahlian" data-en="Skills">Keahlian</button>
        <button class="tab-btn" type="button" data-tab="contact" data-id="Kontak" data-en="Contact">Kontak</button>
        <button class="tab-btn" type="button" data-tab="all" data-id="Tampilkan Semua" data-en="Show All">Tampilkan Semua</button>
      </nav>
    </section>

    <section class="section-card" id="biodata">
      <div class="section-head">
        <h2 class="section-title" data-id="Biodata Diri" data-en="Personal Biodata">Biodata Diri</h2>
        <span class="section-num">01</span>
      </div>
      <p class="bio-intro" data-id="Saya adalah mahasiswa aktif di Universitas Syedza Saintika Padang yang memiliki semangat tinggi untuk belajar hal baru, disiplin, dan mampu bekerja sama dengan baik dalam tim maupun secara mandiri." data-en="I am an active student at Universitas Syedza Saintika Padang with high enthusiasm for learning new things, discipline, and the ability to work well both in a team and independently.">Saya adalah mahasiswa aktif di Universitas Syedza Saintika Padang yang memiliki semangat tinggi untuk belajar hal baru, disiplin, dan mampu bekerja sama dengan baik dalam tim maupun secara mandiri.</p>
      <table class="bio-table">
        <tr><td data-id="Nama Lengkap" data-en="Full Name">Nama Lengkap</td><td>Yorgi Syukrizal</td></tr>
        <tr><td data-id="Tempat, Tanggal Lahir" data-en="Place &amp; Date of Birth">Tempat, Tanggal Lahir</td><td>Cilegon, 09-12-2005</td></tr>
        <tr><td data-id="Jenis Kelamin" data-en="Gender">Jenis Kelamin</td><td data-id="Laki-laki" data-en="Male">Laki-laki</td></tr>
        <tr><td data-id="Alamat Domisili" data-en="Residential Address">Alamat Domisili</td><td>Bukit Tandang, Solok, Sumatera Barat</td></tr>
        <tr><td data-id="Status" data-en="Status">Status</td><td data-id="Mahasiswa Aktif — Teknologi Laboratorium Medik" data-en="Active Student — Medical Laboratory Technology">Mahasiswa Aktif — Teknologi Laboratorium Medik</td></tr>
      </table>
    </section>

    <section class="section-card hidden" id="education">
      <div class="section-head">
        <h2 class="section-title" data-id="Pendidikan" data-en="Education">Pendidikan</h2>
        <span class="section-num">02</span>
      </div>
      <ul class="list-clean">
        <li data-id="S1/D4 Teknologi Laboratorium Medik — Universitas Syedza Saintika Padang" data-en="Medical Laboratory Technology — Universitas Syedza Saintika Padang">S1/D4 Teknologi Laboratorium Medik — Universitas Syedza Saintika Padang</li>
        <li data-id="Praktikum &amp; Pembelajaran Klinis — Analisis spesimen, kendali mutu laboratorium, dan keselamatan kerja." data-en="Clinical Practicum &amp; Training — Specimen analysis, laboratory quality control, and biosafety.">Praktikum &amp; Pembelajaran Klinis — Analisis spesimen, kendali mutu laboratorium, dan keselamatan kerja.</li>
      </ul>
    </section>

    <section class="section-card hidden" id="skills">
      <div class="section-head">
        <h2 class="section-title" data-id="Keahlian" data-en="Skills">Keahlian</h2>
        <span class="section-num">03</span>
      </div>
      <p data-id="Kompetensi medis dan laboratorium klinik yang terus dikembangkan:" data-en="Medical and clinical laboratory competencies currently in development:">Kompetensi medis dan laboratorium klinik yang terus dikembangkan:</p>
      <div class="chips">
        <span class="chip" data-id="Flebotomi &amp; Pengambilan Spesimen" data-en="Phlebotomy &amp; Specimen Collection">Flebotomi &amp; Pengambilan Spesimen</span>
        <span class="chip" data-id="Hematologi &amp; Koagulasi" data-en="Hematology &amp; Coagulation">Hematologi &amp; Koagulasi</span>
        <span class="chip" data-id="Kimia Klinik &amp; Urinalisis" data-en="Clinical Chemistry &amp; Urinalysis">Kimia Klinik &amp; Urinalisis</span>
        <span class="chip" data-id="Mikrobiologi &amp; Parasitologi Klinik" data-en="Clinical Microbiology &amp; Parasitology">Mikrobiologi &amp; Parasitologi Klinik</span>
        <span class="chip" data-id="Imunoserologi &amp; Bank Darah" data-en="Immunoserology &amp; Blood Banking">Imunoserologi &amp; Bank Darah</span>
        <span class="chip" data-id="Biosafety, K3 Laboratorium &amp; QC" data-en="Biosafety, Lab OHS &amp; QC">Biosafety, K3 Laboratorium &amp; QC</span>
        <span class="chip" data-id="Ketelitian &amp; Etika Klinis" data-en="Accuracy &amp; Clinical Ethics">Ketelitian &amp; Etika Klinis</span>
      </div>
    </section>

    <section class="section-card hidden" id="contact">
      <div class="section-head">
        <h2 class="section-title" data-id="Kontak" data-en="Contact">Kontak</h2>
        <span class="section-num">04</span>
      </div>
      <form class="form-grid" onsubmit="event.preventDefault(); alert('Pesan siap dikirim (atur endpoint email/form jika ingin aktif).');">
        <div class="field">
          <label for="nama" data-id="Nama" data-en="Name">Nama</label>
          <input id="nama" type="text" required placeholder="Nama kamu" />
        </div>
        <div class="field">
          <label for="email">Email</label>
          <input id="email" type="email" required placeholder="email@contoh.com" />
        </div>
        <div class="field" style="grid-column: 1 / -1;">
          <label for="pesan" data-id="Pesan" data-en="Message">Pesan</label>
          <textarea id="pesan" required placeholder="Tulis pesan..."></textarea>
        </div>
        <div style="grid-column: 1 / -1;">
          <button class="btn-navy" type="submit" data-id="Kirim Pesan" data-en="Send Message">Kirim Pesan</button>
        </div>
      </form>
    </section>
  </main>

  <script>
    const tabs = document.querySelectorAll('.tab-btn');
    const sections = document.querySelectorAll('.section-card');
    tabs.forEach((btn) => {
      btn.addEventListener('click', () => {
        const target = btn.dataset.tab;
        tabs.forEach((b) => b.classList.toggle('active', b === btn));
        sections.forEach((sec) => {
          const show = target === 'all' || sec.id === target;
          sec.classList.toggle('hidden', !show);
        });
      });
    });

    let lang = 'id';
    const langBtn = document.getElementById('langBtn');
    langBtn.addEventListener('click', () => {
      lang = lang === 'id' ? 'en' : 'id';
      document.documentElement.lang = lang;
      document.getElementById('brandText').textContent = lang === 'id' ? 'Profil Pribadi' : 'Personal Profile';
      document.getElementById('eyebrowText').textContent = lang === 'id' ? 'Portofolio & CV' : 'Portfolio & CV';
      document.getElementById('roleText').textContent = lang === 'id'
        ? 'Mahasiswa Universitas Syedza Saintika | Teknologi Laboratorium Medik'
        : 'Student at Universitas Syedza Saintika | Medical Laboratory Technology';
      document.querySelectorAll('[data-id][data-en]').forEach((el) => {
        el.textContent = el.dataset[lang];
      });
    });

    document.getElementById('printBtn').addEventListener('click', () => window.print());
  </script>
</body>
</html>
