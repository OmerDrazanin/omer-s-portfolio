<!DOCTYPE html>
<html lang="sr">
<head>
  <title>Omer Drazanin – Portfolio</title>
<meta name="description" content="Portfolio Omera Drazanina – web sajt sa projektima, radovima i kontakt informacijama.">
<meta name="keywords" content="Omer Drazanin, portfolio, web sajt, projekti, kontakt">
<meta name="author" content="Omer Drazanin">
<head>
  <meta charset="UTF-8">
  <title>Omer Drazanin – Portfolio</title>
  <meta name="description" content="Portfolio Omera Drazanina – web sajt sa projektima, radovima i kontakt informacijama.">
  <meta name="keywords" content="Omer Drazanin, portfolio, web sajt, projekti, kontakt">
  <meta name="author" content="Omer Drazanin">

  <!-- Google verifikacija -->
  <meta name="google-site-verification" content="xxxxxxxxxxxxxxxxxxxx" />
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Omer Dražanin — Portfolio</title>
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Mono:wght@300;400;500&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg: #080a0f;
      --bg2: #0d1018;
      --surface: #111520;
      --border: #1e2535;
      --accent: #00e5a0;
      --accent2: #0074ff;
      --accent3: #ff4d6d;
      --text: #e8edf5;
      --muted: #5a6478;
      --card: #141926;
      --glow: rgba(0, 229, 160, 0.15);
    }

    html { scroll-behavior: smooth; }

    body {
      background: var(--bg);
      color: var(--text);
      font-family: 'DM Mono', monospace;
      overflow-x: hidden;
      cursor: none;
    }

    /* CUSTOM CURSOR */
    .cursor {
      width: 12px; height: 12px;
      background: var(--accent);
      border-radius: 50%;
      position: fixed;
      pointer-events: none;
      z-index: 9999;
      transform: translate(-50%, -50%);
      transition: transform 0.08s, width 0.2s, height 0.2s, opacity 0.2s;
      mix-blend-mode: difference;
    }
    .cursor-ring {
      width: 36px; height: 36px;
      border: 1.5px solid var(--accent);
      border-radius: 50%;
      position: fixed;
      pointer-events: none;
      z-index: 9998;
      transform: translate(-50%, -50%);
      transition: left 0.12s ease, top 0.12s ease, width 0.3s, height 0.3s;
      opacity: 0.5;
    }

    /* NOISE TEXTURE OVERLAY */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
      pointer-events: none;
      z-index: 1;
      opacity: 0.6;
    }

    /* NAV */
    nav {
      position: fixed;
      top: 0; left: 0; right: 0;
      z-index: 100;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 1.4rem 4rem;
      background: rgba(8,10,15,0.7);
      backdrop-filter: blur(20px);
      border-bottom: 1px solid var(--border);
    }
    .nav-logo {
      font-family: 'Syne', sans-serif;
      font-weight: 800;
      font-size: 1.1rem;
      letter-spacing: 0.05em;
      color: var(--accent);
    }
    .nav-links { display: flex; gap: 2.5rem; }
    .nav-links a {
      font-size: 0.75rem;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--muted);
      text-decoration: none;
      transition: color 0.2s;
    }
    .nav-links a:hover { color: var(--accent); }

    /* HERO */
    .hero {
      min-height: 100vh;
      display: flex;
      align-items: center;
      padding: 0 4rem;
      position: relative;
      overflow: hidden;
    }
    .hero-bg-grid {
      position: absolute;
      inset: 0;
      background-image:
        linear-gradient(rgba(0,229,160,0.04) 1px, transparent 1px),
        linear-gradient(90deg, rgba(0,229,160,0.04) 1px, transparent 1px);
      background-size: 60px 60px;
      mask-image: radial-gradient(ellipse 70% 70% at 50% 50%, black 40%, transparent 100%);
    }
    .hero-glow {
      position: absolute;
      width: 600px; height: 600px;
      background: radial-gradient(circle, rgba(0,229,160,0.12) 0%, transparent 70%);
      top: 50%; left: 50%;
      transform: translate(-50%, -50%);
      animation: pulse-glow 4s ease-in-out infinite;
    }
    @keyframes pulse-glow {
      0%, 100% { opacity: 0.8; transform: translate(-50%, -50%) scale(1); }
      50% { opacity: 1; transform: translate(-50%, -50%) scale(1.1); }
    }
    .hero-content {
      position: relative;
      z-index: 2;
      max-width: 900px;
    }
    .hero-tag {
      font-size: 0.72rem;
      letter-spacing: 0.25em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 1.5rem;
      opacity: 0;
      animation: fade-up 0.7s 0.2s ease forwards;
    }
    .hero-tag span {
      display: inline-block;
      width: 30px; height: 1px;
      background: var(--accent);
      vertical-align: middle;
      margin-right: 12px;
    }
    .hero-name {
      font-family: 'Syne', sans-serif;
      font-weight: 800;
      font-size: clamp(3.5rem, 8vw, 7rem);
      line-height: 0.95;
      letter-spacing: -0.02em;
      margin-bottom: 1.2rem;
      opacity: 0;
      animation: fade-up 0.7s 0.4s ease forwards;
    }
    .hero-name .line1 { display: block; }
    .hero-name .line2 { display: block; color: var(--accent); }
    .hero-desc {
      font-size: 0.95rem;
      color: var(--muted);
      line-height: 1.8;
      max-width: 520px;
      margin-bottom: 2.5rem;
      opacity: 0;
      animation: fade-up 0.7s 0.6s ease forwards;
    }
    .hero-cta {
      display: flex; gap: 1rem; align-items: center;
      opacity: 0;
      animation: fade-up 0.7s 0.8s ease forwards;
    }
    .btn-primary {
      padding: 0.85rem 2rem;
      background: var(--accent);
      color: var(--bg);
      font-family: 'Syne', sans-serif;
      font-weight: 700;
      font-size: 0.8rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      text-decoration: none;
      border: none;
      cursor: none;
      clip-path: polygon(8px 0%, 100% 0%, calc(100% - 8px) 100%, 0% 100%);
      transition: transform 0.2s, box-shadow 0.2s;
    }
    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 30px rgba(0,229,160,0.3);
    }
    .btn-secondary {
      padding: 0.85rem 2rem;
      background: transparent;
      color: var(--text);
      font-family: 'DM Mono', monospace;
      font-size: 0.8rem;
      letter-spacing: 0.1em;
      text-decoration: none;
      border: 1px solid var(--border);
      cursor: none;
      transition: border-color 0.2s, color 0.2s;
    }
    .btn-secondary:hover { border-color: var(--accent); color: var(--accent); }

    .hero-stats {
      position: absolute;
      right: 4rem; bottom: 4rem;
      display: flex; flex-direction: column; gap: 1.5rem;
      z-index: 2;
      opacity: 0;
      animation: fade-up 0.7s 1s ease forwards;
    }
    .stat {
      text-align: right;
    }
    .stat-num {
      font-family: 'Syne', sans-serif;
      font-weight: 800;
      font-size: 2rem;
      color: var(--accent);
      line-height: 1;
    }
    .stat-label {
      font-size: 0.68rem;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--muted);
      margin-top: 2px;
    }

    @keyframes fade-up {
      from { opacity: 0; transform: translateY(24px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* SECTIONS COMMON */
    section {
      padding: 7rem 4rem;
      position: relative;
    }
    .section-header {
      display: flex;
      align-items: center;
      gap: 1.5rem;
      margin-bottom: 4rem;
    }
    .section-num {
      font-size: 0.7rem;
      letter-spacing: 0.2em;
      color: var(--accent);
    }
    .section-title {
      font-family: 'Syne', sans-serif;
      font-weight: 800;
      font-size: clamp(2rem, 4vw, 3rem);
      letter-spacing: -0.02em;
    }
    .section-line {
      flex: 1;
      height: 1px;
      background: var(--border);
    }

    /* ABOUT */
    #about {
      background: var(--bg2);
    }
    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 5rem;
      align-items: start;
    }
    .about-text p {
      color: var(--muted);
      line-height: 1.9;
      font-size: 0.9rem;
      margin-bottom: 1.2rem;
    }
    .about-text p strong { color: var(--text); }
    .about-info { display: flex; flex-direction: column; gap: 1rem; }
    .info-row {
      display: flex;
      align-items: center;
      gap: 1rem;
      padding: 1rem 1.4rem;
      background: var(--surface);
      border: 1px solid var(--border);
      border-left: 3px solid var(--accent);
      transition: transform 0.2s;
    }
    .info-row:hover { transform: translateX(4px); }
    .info-icon { font-size: 1.1rem; width: 24px; text-align: center; }
    .info-label { font-size: 0.68rem; color: var(--muted); letter-spacing: 0.12em; text-transform: uppercase; }
    .info-value { font-size: 0.88rem; color: var(--text); margin-top: 2px; }
    .info-value a { color: var(--accent); text-decoration: none; }
    .info-value a:hover { text-decoration: underline; }

    /* SKILLS */
    #skills { background: var(--bg); }
    .skills-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 1.5rem;
    }
    .skill-card {
      background: var(--card);
      border: 1px solid var(--border);
      padding: 1.8rem;
      position: relative;
      overflow: hidden;
      transition: transform 0.25s, border-color 0.25s;
      cursor: none;
    }
    .skill-card::before {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(135deg, var(--glow), transparent 60%);
      opacity: 0;
      transition: opacity 0.3s;
    }
    .skill-card:hover { transform: translateY(-6px); border-color: var(--accent); }
    .skill-card:hover::before { opacity: 1; }
    .skill-icon {
      font-size: 2rem;
      margin-bottom: 1rem;
      display: block;
    }
    .skill-name {
      font-family: 'Syne', sans-serif;
      font-weight: 700;
      font-size: 1.1rem;
      margin-bottom: 0.5rem;
    }
    .skill-level {
      font-size: 0.7rem;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 1rem;
    }
    .skill-bar-bg {
      height: 3px;
      background: var(--border);
      border-radius: 2px;
      overflow: hidden;
    }
    .skill-bar {
      height: 100%;
      background: linear-gradient(90deg, var(--accent), var(--accent2));
      border-radius: 2px;
      transform-origin: left;
      transform: scaleX(0);
      transition: transform 1s ease;
    }
    .skill-card.visible .skill-bar { transform: scaleX(1); }

    /* CERTIFICATES */
    #certificates { background: var(--bg2); }
    .certs-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
      gap: 1.5rem;
    }
    .cert-card {
      background: var(--card);
      border: 1px solid var(--border);
      padding: 2rem;
      display: flex;
      gap: 1.5rem;
      align-items: flex-start;
      transition: transform 0.25s, border-color 0.25s;
      cursor: none;
      position: relative;
      overflow: hidden;
    }
    .cert-card::after {
      content: '';
      position: absolute;
      top: 0; right: 0;
      width: 60px; height: 60px;
      background: var(--accent);
      opacity: 0.04;
      clip-path: polygon(100% 0, 0 0, 100% 100%);
      transition: opacity 0.3s;
    }
    .cert-card:hover { transform: translateY(-4px); border-color: var(--accent); }
    .cert-card:hover::after { opacity: 0.1; }
    .cert-badge {
      width: 52px; height: 52px;
      background: linear-gradient(135deg, var(--accent), var(--accent2));
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.4rem;
      flex-shrink: 0;
      clip-path: polygon(12px 0%, 100% 0%, calc(100% - 12px) 100%, 0% 100%);
    }
    .cert-info { flex: 1; }
    .cert-title {
      font-family: 'Syne', sans-serif;
      font-weight: 700;
      font-size: 1rem;
      margin-bottom: 0.4rem;
    }
    .cert-tech {
      font-size: 0.72rem;
      letter-spacing: 0.1em;
      color: var(--accent);
      text-transform: uppercase;
      margin-bottom: 0.6rem;
    }
    .cert-desc {
      font-size: 0.8rem;
      color: var(--muted);
      line-height: 1.6;
    }
    .cert-verified {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      font-size: 0.68rem;
      color: var(--accent);
      letter-spacing: 0.08em;
      margin-top: 0.8rem;
      opacity: 0.8;
    }

    /* PROJECTS */
    #projects { background: var(--bg); }
    .projects-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 2rem;
    }
    .project-card {
      background: var(--card);
      border: 1px solid var(--border);
      padding: 2.5rem;
      position: relative;
      overflow: hidden;
      transition: transform 0.25s, border-color 0.25s;
      cursor: none;
    }
    .project-card.featured {
      grid-column: span 2;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 3rem;
      align-items: center;
    }
    .project-card:hover { transform: translateY(-5px); border-color: var(--accent2); }
    .project-num {
      font-family: 'Syne', sans-serif;
      font-weight: 800;
      font-size: 4rem;
      color: var(--border);
      line-height: 1;
      margin-bottom: 1rem;
      position: absolute;
      top: 1.5rem; right: 2rem;
    }
    .project-title {
      font-family: 'Syne', sans-serif;
      font-weight: 700;
      font-size: 1.4rem;
      margin-bottom: 0.8rem;
    }
    .project-desc {
      font-size: 0.84rem;
      color: var(--muted);
      line-height: 1.7;
      margin-bottom: 1.5rem;
    }
    .project-tags { display: flex; flex-wrap: wrap; gap: 0.5rem; }
    .tag {
      font-size: 0.68rem;
      letter-spacing: 0.1em;
      padding: 4px 12px;
      border: 1px solid var(--border);
      color: var(--muted);
      text-transform: uppercase;
      transition: border-color 0.2s, color 0.2s;
    }
    .project-card:hover .tag { border-color: var(--accent2); color: var(--accent2); }
    .project-visual {
      height: 180px;
      background: linear-gradient(135deg, var(--surface), var(--bg));
      border: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 3rem;
      position: relative;
      overflow: hidden;
    }
    .project-visual::before {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(135deg, rgba(0,229,160,0.07), rgba(0,116,255,0.07));
    }

    /* CONTACT */
    #contact {
      background: var(--bg2);
      text-align: center;
    }
    .contact-inner {
      max-width: 640px;
      margin: 0 auto;
    }
    .contact-title {
      font-family: 'Syne', sans-serif;
      font-weight: 800;
      font-size: clamp(2.5rem, 5vw, 4rem);
      letter-spacing: -0.02em;
      margin-bottom: 1rem;
    }
    .contact-title span { color: var(--accent); }
    .contact-sub {
      color: var(--muted);
      font-size: 0.9rem;
      line-height: 1.8;
      margin-bottom: 3rem;
    }
    .contact-cards {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 1rem;
      margin-bottom: 3rem;
    }
    .contact-card {
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 1.5rem 1rem;
      text-align: center;
      text-decoration: none;
      color: inherit;
      transition: border-color 0.2s, transform 0.2s;
      cursor: none;
    }
    .contact-card:hover { border-color: var(--accent); transform: translateY(-4px); }
    .contact-card-icon { font-size: 1.5rem; margin-bottom: 0.6rem; display: block; }
    .contact-card-label {
      font-size: 0.68rem;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--muted);
      display: block;
      margin-bottom: 4px;
    }
    .contact-card-value {
      font-size: 0.85rem;
      color: var(--accent);
    }

    /* FOOTER */
    footer {
      border-top: 1px solid var(--border);
      padding: 2rem 4rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: var(--bg);
    }
    .footer-copy {
      font-size: 0.72rem;
      color: var(--muted);
      letter-spacing: 0.1em;
    }
    .footer-sig {
      font-family: 'Syne', sans-serif;
      font-size: 0.8rem;
      color: var(--accent);
    }

    /* SCROLL ANIMATIONS */
    .reveal {
      opacity: 0;
      transform: translateY(30px);
      transition: opacity 0.6s ease, transform 0.6s ease;
    }
    .reveal.visible {
      opacity: 1;
      transform: translateY(0);
    }

    /* SCROLLBAR */
    ::-webkit-scrollbar { width: 4px; }
    ::-webkit-scrollbar-track { background: var(--bg); }
    ::-webkit-scrollbar-thumb { background: var(--accent); border-radius: 2px; }

    /* RESPONSIVE */
    @media (max-width: 900px) {
      nav { padding: 1.2rem 2rem; }
      .nav-links { gap: 1.5rem; }
      section { padding: 5rem 2rem; }
      .hero { padding: 0 2rem; }
      .hero-stats { right: 2rem; bottom: 2rem; }
      .about-grid { grid-template-columns: 1fr; gap: 3rem; }
      .projects-grid { grid-template-columns: 1fr; }
      .project-card.featured { grid-column: span 1; grid-template-columns: 1fr; }
      .contact-cards { grid-template-columns: 1fr; }
      footer { flex-direction: column; gap: 0.5rem; text-align: center; padding: 1.5rem 2rem; }
    }
  </style>
</head>
<body>

<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>

<!-- NAV -->
<nav>
  <div class="nav-logo">O.D.</div>
  <div class="nav-links">
    <a href="#about">O meni</a>
    <a href="#skills">Vještine</a>
    <a href="#certificates">Sertifikati</a>
    <a href="#projects">Projekti</a>
    <a href="#contact">Kontakt</a>
  </div>
</nav>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-bg-grid"></div>
  <div class="hero-glow"></div>
  <div class="hero-content">
    <div class="hero-tag"><span></span>Full-Stack Developer & Python Engineer</div>
    <h1 class="hero-name">
      <span class="line1">Omer</span>
      <span class="line2">Dražanin</span>
    </h1>
    <p class="hero-desc">
      Gradim moderne web aplikacije, API servise i interaktivne korisničke interfejse.
      Specijalizovan za Python ekosistem, React i FastAPI.
    </p>
    <div class="hero-cta">
      <a href="#contact" class="btn-primary">Kontaktiraj me</a>
      <a href="#projects" class="btn-secondary">Pogledaj projekte →</a>
    </div>
  </div>
  <div class="hero-stats">
    <div class="stat">
      <div class="stat-num">7+</div>
      <div class="stat-label">Tehnologija</div>
    </div>
    <div class="stat">
      <div class="stat-num">6</div>
      <div class="stat-label">Sertifikata</div>
    </div>
    <div class="stat">
      <div class="stat-num">∞</div>
      <div class="stat-label">Motiva</div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="section-header reveal">
    <span class="section-num">01</span>
    <h2 class="section-title">O meni</h2>
    <div class="section-line"></div>
  </div>
  <div class="about-grid">
    <div class="about-text reveal">
      <p>
        Zdravo! Ja sam <strong>Omer Dražanin imam 15 godina i ucenik sam srednje skole "GIMNAZIJA "</strong>, developer iz Novog Pazara sa strašću prema čistom kodu i elegantnim rješenjima. Bavim se full-stack razvojem sa fokusom na Python backend i moderan React frontend.
      </p>
      <p>
        Radim sa <strong>FastAPI</strong> za brze i efikasne REST API-je, koristim <strong>React</strong> za dinamične korisničke interfejse, i volim da rješavam probleme kroz <strong>Python</strong> skripte i Pygame projekte.
      </p>
      <p>
        Uvijek učim nove tehnologije i tražim projekte koji me izazivaju da rastem kao developer.
      </p>
    </div>
    <div class="about-info reveal">
      <div class="info-row">
        <span class="info-icon">📍</span>
        <div>
          <div class="info-label">Lokacija</div>
          <div class="info-value">Novi Pazar, Pristinska br. 005
          </div>
        </div>
      </div>
      <div class="info-row">
        <span class="info-icon">📱</span>
        <div>
          <div class="info-label">Telefon</div>
          <div class="info-value"><a href="tel:0654810856">065 481 0856</a></div>
        </div>
      </div>
      <div class="info-row">
        <span class="info-icon">📸</span>
        <div>
          <div class="info-label">Instagram</div>
          <div class="info-value"><a href="https://instagram.com/_omerdrazanin_" target="_blank">@_omerdrazanin_</a></div>
        </div>
      </div>
      <div class="info-row">
        <span class="info-icon">💻</span>
        <div>
          <div class="info-label">Status</div>
          <div class="info-value">Dostupan za projekte ✅</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SKILLS -->
<section id="skills">
  <div class="section-header reveal">
    <span class="section-num">02</span>
    <h2 class="section-title">Vještine</h2>
    <div class="section-line"></div>
  </div>
  <div class="skills-grid">
    <div class="skill-card reveal">
      <span class="skill-icon">🐍</span>
      <div class="skill-name">Python</div>
      <div class="skill-level">Napredno</div>
      <div class="skill-bar-bg"><div class="skill-bar" style="width:90%"></div></div>
    </div>
    <div class="skill-card reveal">
      <span class="skill-icon">🎮</span>
      <div class="skill-name">Pygame</div>
      <div class="skill-level">Srednje–Napredno</div>
      <div class="skill-bar-bg"><div class="skill-bar" style="width:80%"></div></div>
    </div>
    <div class="skill-card reveal">
      <span class="skill-icon">⚛️</span>
      <div class="skill-name">React</div>
      <div class="skill-level">Srednje–Napredno</div>
      <div class="skill-bar-bg"><div class="skill-bar" style="width:78%"></div></div>
    </div>
    <div class="skill-card reveal">
      <span class="skill-icon">🌐</span>
      <div class="skill-name">HTML & CSS</div>
      <div class="skill-level">Napredno</div>
      <div class="skill-bar-bg"><div class="skill-bar" style="width:92%"></div></div>
    </div>
    <div class="skill-card reveal">
      <span class="skill-icon">⚡</span>
      <div class="skill-name">JavaScript</div>
      <div class="skill-level">Srednje</div>
      <div class="skill-bar-bg"><div class="skill-bar" style="width:75%"></div></div>
    </div>
    <div class="skill-card reveal">
      <span class="skill-icon">🚀</span>
      <div class="skill-name">FastAPI</div>
      <div class="skill-level">Srednje–Napredno</div>
      <div class="skill-bar-bg"><div class="skill-bar" style="width:82%"></div></div>
    </div>
  </div>
</section>

<!-- CERTIFICATES -->
<section id="certificates">
  <div class="section-header reveal">
    <span class="section-num">03</span>
    <h2 class="section-title">Sertifikati</h2>
    <div class="section-line"></div>
  </div>
  <div class="certs-grid">
    <div class="cert-card reveal">
      <div class="cert-badge">🐍</div>
      <div class="cert-info">
        <div class="cert-title">Python Programiranje</div>
        <div class="cert-tech">Python</div>
        <div class="cert-desc">Osnove i napredni koncepti Python programiranja — OOP, strukture podataka, rad sa fajlovima i modulima.</div>
        <span class="cert-verified">✓ Verifikovano</span>
      </div>
    </div>
    <div class="cert-card reveal">
      <div class="cert-badge">🎮</div>
      <div class="cert-info">
        <div class="cert-title">Game Development sa Pygame</div>
        <div class="cert-tech">Pygame</div>
        <div class="cert-desc">Razvoj 2D igrica koristeći Python Pygame biblioteku — fizika, kolizije, animacije i game loop.</div>
        <span class="cert-verified">✓ Verifikovano</span>
      </div>
    </div>
    <div class="cert-card reveal">
      <div class="cert-badge">🌐</div>
      <div class="cert-info">
        <div class="cert-title">HTML & CSS Razvoj</div>
        <div class="cert-tech">HTML5 · CSS3</div>
        <div class="cert-desc">Semantički HTML5, CSS3 Flexbox, Grid, animacije i responzivan dizajn za moderne web stranice.</div>
        <span class="cert-verified">✓ Verifikovano</span>
      </div>
    </div>
    <div class="cert-card reveal">
      <div class="cert-badge">⚡</div>
      <div class="cert-info">
        <div class="cert-title">JavaScript Programiranje</div>
        <div class="cert-tech">JavaScript ES6+</div>
        <div class="cert-desc">Savremeni JavaScript — ES6+, asinhronog kod, DOM manipulacija, fetch API i moduli.</div>
        <span class="cert-verified">✓ Verifikovano</span>
      </div>
    </div>
    <div class="cert-card reveal">
      <div class="cert-badge">⚛️</div>
      <div class="cert-info">
        <div class="cert-title">React Development</div>
        <div class="cert-tech">React · Hooks · JSX</div>
        <div class="cert-desc">Izgradnja modernih SPA aplikacija sa React-om — Hooks, state management, komponente i routing.</div>
        <span class="cert-verified">✓ Verifikovano</span>
      </div>
    </div>
    <div class="cert-card reveal">
      <div class="cert-badge">🚀</div>
      <div class="cert-info">
        <div class="cert-title">FastAPI Backend Development</div>
        <div class="cert-tech">FastAPI · Python</div>
        <div class="cert-desc">Izgradnja brzih REST API-ja sa FastAPI — autentikacija, Pydantic modeli, async endpointi i dokumentacija.</div>
        <span class="cert-verified">✓ Verifikovano</span>
      </div>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <div class="section-header reveal">
    <span class="section-num">04</span>
    <h2 class="section-title">Projekti</h2>
    <div class="section-line"></div>
  </div>
  <div class="projects-grid">
    <div class="project-card featured reveal">
      <div>
        <div class="project-num">01</div>
        <div class="project-title">FastAPI REST Platform</div>
        <div class="project-desc">
          Kompletan backend sistem izgrađen sa FastAPI-jem. Uključuje JWT autentikaciju, async endpointe, Pydantic validaciju i automatsku OpenAPI dokumentaciju.
        </div>
        <div class="project-tags">
          <span class="tag">FastAPI</span>
          <span class="tag">Python</span>
          <span class="tag">SQLite</span>
          <span class="tag">JWT</span>
          <span class="tag">REST</span>
        </div>
      </div>
      <div class="project-visual">🚀</div>
    </div>
    <div class="project-card reveal">
      <div class="project-num">02</div>
      <div class="project-title">Pygame Igrica</div>
      <div class="project-desc">
        2D akciona igrica razvijena u Pythonu koristeći Pygame. Kompletan game loop, kolizije, animacije i sistem bodova.
      </div>
      <div class="project-tags">
        <span class="tag">Python</span>
        <span class="tag">Pygame</span>
        <span class="tag">2D</span>
      </div>
    </div>
    <div class="project-card reveal">
      <div class="project-num">03</div>
      <div class="project-title">React Dashboard</div>
      <div class="project-desc">
        Moderan admin panel izgrađen u React-u sa dinamičkim komponentama, state managementom i responsivnim dizajnom.
      </div>
      <div class="project-tags">
        <span class="tag">React</span>
        <span class="tag">JavaScript</span>
        <span class="tag">CSS</span>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="contact-inner">
    <div class="section-header reveal" style="justify-content:center; margin-bottom:1.5rem;">
      <span class="section-num">05</span>
      <h2 class="section-title">Kontakt</h2>
    </div>
    <div class="contact-title reveal">Hajde da <span>sarađujemo</span></div>
    <p class="contact-sub reveal">
      Dostupan za freelance projekte, saradnju i nove prilike. Pišite mi slobodno!
    </p>
    <div class="contact-cards reveal">
      <a href="tel:0654810856" class="contact-card">
        <span class="contact-card-icon">📱</span>
        <span class="contact-card-label">Telefon</span>
        <span class="contact-card-value">065 481 0856</span>
      </a>
      <a href="https://instagram.com/_omerdrazanin_" target="_blank" class="contact-card">
        <span class="contact-card-icon">📸</span>
        <span class="contact-card-label">Instagram</span>
        <span class="contact-card-value">@_omerdrazanin_</span>
      </a>
      <div class="contact-card">
        <a href="https://www.google.com/maps/place/Hasan+babino+i+Ismail+babino+turbe/@43.1346382,20.5201433,82m/data=!3m1!1e3!4m6!3m5!1s0x4756291abbba5af3:0x17f6fb5e7719a581!8m2!3d43.1344963!4d20.5201447!16s%2Fg%2F11kc80r03p?entry=ttu&g_ep=EgoyMDI2MDIxOC4wIKXMDSoASAFQAw%3D%3D"class="">
        <span class="contact-card-icon">📍</span>
        <span class="contact-card-label">Lokacija</span>
        <span class="contact-card-value">Novi Pazar</span>
      </a>
      </div>
    </div>
    <a href="tel:0654810856" class="btn-primary reveal" style="display:inline-block;">Pozovi me sada</a>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-copy">© 2025 Omer Dražanin. Sva prava zadržana.</div>
  <div class="footer-sig">Made with ♥ in Novi Pazar</div>
</footer>

<script>
  // CURSOR
  const cursor = document.getElementById('cursor');
  const ring = document.getElementById('cursorRing');
  document.addEventListener('mousemove', e => { 
    cursor.style.left = e.clientX + 'px';
    cursor.style.top = e.clientY + 'px';
    setTimeout(() => {
      ring.style.left = e.clientX + 'px';
      ring.style.top = e.clientY + 'px';
    }, 60);
  });
  document.querySelectorAll('a, button, .skill-card, .cert-card, .project-card, .contact-card').forEach(el => {
    el.addEventListener('mouseenter', () => {
      cursor.style.width = '20px';
      cursor.style.height = '20px';
      ring.style.width = '54px';
      ring.style.height = '54px';
    });
    el.addEventListener('mouseleave', () => {
      cursor.style.width = '12px';
      cursor.style.height = '12px';
      ring.style.width = '36px';
      ring.style.height = '36px';
    });
  });

  // SCROLL REVEAL
  const reveals = document.querySelectorAll('.reveal');
  const skillCards = document.querySelectorAll('.skill-card');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry, i) => {
      if (entry.isIntersecting) {
        setTimeout(() => {
          entry.target.classList.add('visible');
          if (entry.target.classList.contains('skill-card')) {
            const bar = entry.target.querySelector('.skill-bar');
            if (bar) {
              const w = bar.style.width;
              bar.style.width = w;
            }
          }
        }, i * 80);
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.1 });
  reveals.forEach(el => observer.observe(el));
  skillCards.forEach(el => observer.observe(el));

  // NAV active highlight on scroll
  const sections = document.querySelectorAll('section[id]');
  const navLinks = document.querySelectorAll('.nav-links a');
  window.addEventListener('scroll', () => {
    let current = '';
    sections.forEach(s => {
      if (window.scrollY >= s.offsetTop - 200) current = s.id;
    });
    navLinks.forEach(a => {
      a.style.color = a.getAttribute('href') === '#' + current ? 'var(--accent)' : '';
    });
  });
</script>
</body>
</html>
