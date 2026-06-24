<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AutoNex — Intelligent Automation & E-commerce Engineering</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #f8f9fc;
    --bg-white: #ffffff;
    --bg-card: #ffffff;
    --bg-dark: #0a0f1e;
    --bg-dark-card: #111827;
    --teal: #00c4b4;
    --teal-dark: #009e91;
    --teal-light: rgba(0,196,180,0.10);
    --teal-border: rgba(0,196,180,0.25);
    --blue: #2563eb;
    --text: #0d1117;
    --text-2: #4b5563;
    --text-3: #9ca3af;
    --border: #e5e7eb;
    --border-2: #d1d5db;
    --shadow-sm: 0 1px 3px rgba(0,0,0,0.06), 0 1px 2px rgba(0,0,0,0.04);
    --shadow-md: 0 4px 16px rgba(0,0,0,0.08), 0 2px 6px rgba(0,0,0,0.04);
    --shadow-lg: 0 12px 40px rgba(0,0,0,0.10), 0 4px 12px rgba(0,0,0,0.05);
    --font: 'Space Grotesk', sans-serif;
    --mono: 'IBM Plex Mono', monospace;
  }
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    background: var(--bg);
    color: var(--text);
    font-family: var(--font);
    line-height: 1.6;
    overflow-x: hidden;
    -webkit-font-smoothing: antialiased;
  }

  /* ════ NAV ════ */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 200;
    display: flex; align-items: center; justify-content: space-between;
    padding: 14px 60px;
    background: rgba(255,255,255,0.92);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid var(--border);
    box-shadow: var(--shadow-sm);
  }
  .logo-wrap { display: flex; align-items: center; gap: 11px; text-decoration: none; }
  .logo-mark {
    width: 40px; height: 40px;
    perspective: 140px;
    flex-shrink: 0;
  }
  .logo-cube {
    width: 40px; height: 40px;
    transform-style: preserve-3d;
    animation: cubeRotate 8s ease-in-out infinite;
    position: relative;
  }
  @keyframes cubeRotate {
    0%,100% { transform: rotateY(0deg) rotateX(8deg); }
    25%      { transform: rotateY(14deg) rotateX(12deg); }
    75%      { transform: rotateY(-14deg) rotateX(4deg); }
  }
  .logo-face {
    position: absolute; width: 40px; height: 40px;
    display: flex; align-items: center; justify-content: center;
    border-radius: 8px; font-family: var(--mono); font-size: 13px; font-weight: 500;
  }
  .face-front {
    background: linear-gradient(135deg, #0d2535 0%, #091c2b 100%);
    border: 1px solid rgba(0,196,180,0.40);
    box-shadow: 0 0 18px rgba(0,196,180,0.18);
    transform: translateZ(20px); color: var(--teal); letter-spacing: 1px;
    animation: faceGlow 3s ease-in-out infinite;
  }
  @keyframes faceGlow {
    0%,100% { box-shadow: 0 0 16px rgba(0,196,180,0.18); }
    50%      { box-shadow: 0 0 30px rgba(0,196,180,0.35); }
  }
  .face-back  { background: #060e16; border: 1px solid rgba(0,196,180,0.08); transform: rotateY(180deg) translateZ(20px); color: rgba(0,196,180,0.25); font-size: 10px; }
  .face-right { background: linear-gradient(180deg,#0a1e2c,#060e16); border: 1px solid rgba(0,196,180,0.05); transform: rotateY(90deg) translateZ(20px); }
  .face-left  { background: #08151f; border: 1px solid rgba(0,196,180,0.04); transform: rotateY(-90deg) translateZ(20px); }
  .face-top   { background: linear-gradient(135deg,rgba(0,196,180,0.18),rgba(37,99,235,0.08)); border: 1px solid rgba(0,196,180,0.10); transform: rotateX(90deg) translateZ(20px); }
  .face-bottom{ background: #03060a; transform: rotateX(-90deg) translateZ(20px); }

  .logo-text-wrap {}
  .logo-name { font-size: 22px; font-weight: 700; letter-spacing: -0.5px; color: var(--text); line-height: 1; }
  .logo-name span { color: var(--teal); }
  .logo-tagline { font-family: var(--mono); font-size: 9px; letter-spacing: 1.5px; color: var(--text-3); text-transform: uppercase; margin-top: 2px; }

  .nav-links { display: flex; gap: 32px; }
  .nav-links a { font-size: 14px; font-weight: 500; color: var(--text-2); text-decoration: none; transition: color 0.2s; }
  .nav-links a:hover { color: var(--teal); }
  .nav-cta {
    background: var(--teal); color: #fff; border: none;
    padding: 10px 22px; font-family: var(--font); font-size: 13px; font-weight: 600;
    border-radius: 7px; cursor: pointer; transition: all 0.2s;
  }
  .nav-cta:hover { background: var(--teal-dark); transform: translateY(-1px); box-shadow: 0 6px 20px rgba(0,196,180,0.30); }

  /* ════ HERO ════ */
  .hero {
    min-height: 100vh;
    display: grid; grid-template-columns: 1fr 1fr;
    align-items: center; gap: 60px;
    padding: 130px 60px 80px;
    background: var(--bg-white);
    position: relative; overflow: hidden;
  }
  /* subtle teal accent top-left */
  .hero::before {
    content: ''; position: absolute; top: -120px; left: -120px;
    width: 480px; height: 480px;
    background: radial-gradient(circle, rgba(0,196,180,0.07) 0%, transparent 65%);
    pointer-events: none;
  }
  .hero-left { position: relative; z-index: 1; }
  .hero-eyebrow {
    display: inline-flex; align-items: center; gap: 8px;
    font-family: var(--mono); font-size: 10.5px; letter-spacing: 2.5px;
    text-transform: uppercase; color: var(--teal); margin-bottom: 24px;
    background: var(--teal-light); border: 1px solid var(--teal-border);
    padding: 6px 14px; border-radius: 20px;
    animation: fadeUp 0.7s ease both;
  }
  .hero-eyebrow::before { content: '●'; font-size: 7px; animation: blink 1.8s ease-in-out infinite; }
  @keyframes blink { 0%,100%{opacity:1} 50%{opacity:0.2} }
  .hero-headline {
    font-size: clamp(34px, 4.2vw, 58px); font-weight: 700; line-height: 1.08;
    letter-spacing: -2px; color: var(--text); margin-bottom: 22px;
    animation: fadeUp 0.7s 0.1s ease both;
  }
  .hero-headline .hl {
    background: linear-gradient(135deg, var(--teal) 0%, var(--blue) 100%);
    -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
  }
  .hero-sub {
    font-size: 16px; color: var(--text-2); line-height: 1.74;
    max-width: 480px; margin-bottom: 36px;
    animation: fadeUp 0.7s 0.2s ease both;
  }
  .hero-actions { display: flex; gap: 12px; flex-wrap: wrap; animation: fadeUp 0.7s 0.3s ease both; }
  .btn-primary {
    background: var(--teal); color: #fff; border: none;
    padding: 14px 28px; font-family: var(--font); font-size: 14px; font-weight: 600;
    border-radius: 8px; cursor: pointer; transition: all 0.22s;
    text-decoration: none; display: inline-flex; align-items: center; gap: 7px;
  }
  .btn-primary:hover { background: var(--teal-dark); transform: translateY(-2px); box-shadow: 0 10px 32px rgba(0,196,180,0.28); }
  .btn-ghost {
    background: transparent; color: var(--text); border: 1.5px solid var(--border-2);
    padding: 14px 28px; font-family: var(--font); font-size: 14px; font-weight: 500;
    border-radius: 8px; cursor: pointer; transition: all 0.22s;
    text-decoration: none; display: inline-flex; align-items: center; gap: 7px;
  }
  .btn-ghost:hover { border-color: var(--teal); color: var(--teal); background: var(--teal-light); }

  /* ── HERO RIGHT: STATS CARD ── */
  .hero-right {
    position: relative; z-index: 1;
    animation: fadeUp 0.7s 0.2s ease both;
  }
  .hero-card {
    background: var(--bg-dark);
    border-radius: 20px; overflow: hidden;
    box-shadow: var(--shadow-lg);
    border: 1px solid rgba(255,255,255,0.06);
  }
  .hero-card-top {
    padding: 32px 32px 24px;
    border-bottom: 1px solid rgba(255,255,255,0.06);
    display: flex; align-items: center; justify-content: space-between;
  }
  .card-label { font-family: var(--mono); font-size: 10px; letter-spacing: 2px; text-transform: uppercase; color: rgba(255,255,255,0.35); }
  .card-status {
    display: flex; align-items: center; gap: 6px;
    font-family: var(--mono); font-size: 10px; color: var(--teal);
    background: rgba(0,196,180,0.10); border: 1px solid rgba(0,196,180,0.22);
    padding: 4px 10px; border-radius: 20px;
  }
  .status-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--teal); animation: blink 1.5s ease-in-out infinite; }
  .hero-card-metrics { padding: 28px 32px; display: grid; grid-template-columns: 1fr 1fr; gap: 24px; }
  .hc-metric {}
  .hc-val {
    font-size: 32px; font-weight: 700; letter-spacing: -1.5px; line-height: 1;
    margin-bottom: 4px;
    background: linear-gradient(135deg, #ffffff 0%, var(--teal) 100%);
    -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
  }
  .hc-val.full { grid-column: span 2; font-size: 44px; }
  .hc-label { font-family: var(--mono); font-size: 9.5px; letter-spacing: 0.8px; text-transform: uppercase; color: rgba(255,255,255,0.30); }
  .hero-card-bottom {
    padding: 20px 32px; background: rgba(0,196,180,0.06);
    border-top: 1px solid rgba(0,196,180,0.12);
    font-family: var(--mono); font-size: 11px; color: rgba(255,255,255,0.40);
    display: flex; align-items: center; gap: 8px;
  }
  .hero-card-bottom::before { content: '//'; color: var(--teal); }

  /* floating badge */
  .hero-badge {
    position: absolute; bottom: -16px; left: -20px;
    background: var(--bg-white); border: 1px solid var(--border);
    border-radius: 12px; padding: 14px 18px; box-shadow: var(--shadow-md);
    display: flex; align-items: center; gap: 10px;
  }
  .badge-icon { width: 36px; height: 36px; border-radius: 8px; background: var(--teal-light); border: 1px solid var(--teal-border); display: flex; align-items: center; justify-content: center; font-size: 18px; }
  .badge-text { font-size: 13px; font-weight: 600; color: var(--text); line-height: 1.2; }
  .badge-sub { font-family: var(--mono); font-size: 10px; color: var(--text-3); }

  /* ════ SERVICES ════ */
  .services {
    padding: 100px 60px;
    background: var(--bg);
    border-top: 1px solid var(--border);
  }
  .services-top {
    display: flex; justify-content: space-between; align-items: flex-end;
    margin-bottom: 48px; max-width: 1200px; margin-left: auto; margin-right: auto;
  }
  .section-eye { font-family: var(--mono); font-size: 10px; letter-spacing: 3px; text-transform: uppercase; color: var(--teal); margin-bottom: 10px; }
  .section-title { font-size: clamp(24px, 3vw, 40px); font-weight: 700; letter-spacing: -1.2px; color: var(--text); line-height: 1.1; }
  .services-note { font-family: var(--mono); font-size: 11.5px; color: var(--text-3); max-width: 240px; line-height: 1.7; text-align: right; }

  .services-grid {
    display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px;
    max-width: 1200px; margin: 0 auto;
  }
  .svc-card {
    background: var(--bg-card); border: 1px solid var(--border);
    border-radius: 14px; padding: 32px 26px;
    display: flex; flex-direction: column;
    box-shadow: var(--shadow-sm);
    transition: all 0.25s; position: relative; overflow: hidden;
  }
  .svc-card::before {
    content: ''; position: absolute; top: 0; left: 0; right: 0; height: 3px;
    background: linear-gradient(90deg, var(--teal), var(--blue));
    border-radius: 14px 14px 0 0;
    opacity: 0; transition: opacity 0.25s;
  }
  .svc-card:hover { transform: translateY(-4px); box-shadow: var(--shadow-lg); border-color: var(--teal-border); }
  .svc-card:hover::before { opacity: 1; }
  .svc-num { font-family: var(--mono); font-size: 9.5px; letter-spacing: 2px; color: var(--text-3); text-transform: uppercase; margin-bottom: 14px; }
  .svc-icon {
    width: 44px; height: 44px; border-radius: 10px;
    background: var(--teal-light); border: 1px solid var(--teal-border);
    display: flex; align-items: center; justify-content: center;
    font-size: 20px; margin-bottom: 16px;
  }
  .svc-title { font-size: 16px; font-weight: 600; color: var(--text); letter-spacing: -0.2px; margin-bottom: 10px; line-height: 1.3; }
  .svc-desc { font-size: 13px; color: var(--text-2); line-height: 1.72; flex: 1; }
  .svc-tags { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 20px; }
  .tag {
    font-family: var(--mono); font-size: 9px; color: var(--text-3);
    border: 1px solid var(--border-2); padding: 3px 8px; border-radius: 4px;
    letter-spacing: 0.4px; text-transform: uppercase; transition: all 0.2s;
  }
  .svc-card:hover .tag { border-color: var(--teal-border); color: var(--teal); }

  /* ════ CASE STUDY ════ */
  .case-study {
    padding: 100px 60px;
    background: var(--bg-dark);
    position: relative; overflow: hidden;
  }
  .case-study::before {
    content: ''; position: absolute; top: -200px; right: -200px;
    width: 600px; height: 600px;
    background: radial-gradient(circle, rgba(0,196,180,0.06) 0%, transparent 65%);
    pointer-events: none;
  }
  .cs-wrap { max-width: 1200px; margin: 0 auto; position: relative; z-index: 1; }
  .cs-eye { font-family: var(--mono); font-size: 10px; letter-spacing: 3px; text-transform: uppercase; color: var(--teal); margin-bottom: 10px; }
  .cs-title { font-size: clamp(24px, 3vw, 40px); font-weight: 700; letter-spacing: -1.2px; color: #fff; line-height: 1.1; margin-bottom: 48px; }

  .cs-intro { display: grid; grid-template-columns: 1fr 1fr; gap: 56px; align-items: start; margin-bottom: 48px; }
  .cs-context-label { font-family: var(--mono); font-size: 10px; letter-spacing: 2.5px; text-transform: uppercase; color: rgba(255,255,255,0.30); margin-bottom: 16px; }
  .cs-problem { font-size: 15px; color: rgba(255,255,255,0.55); line-height: 1.78; border-left: 2px solid rgba(0,196,180,0.30); padding-left: 20px; }
  .cs-problem strong { color: rgba(255,255,255,0.85); font-weight: 600; }

  .cs-metric-block {
    background: rgba(255,255,255,0.04); border: 1px solid rgba(255,255,255,0.08);
    border-radius: 14px; padding: 32px 28px; position: relative; overflow: hidden;
  }
  .cs-metric-block::before {
    content: ''; position: absolute; top: 0; left: 0; right: 0; height: 2px;
    background: linear-gradient(90deg, var(--teal), var(--blue), #8b5cf6);
  }
  .cs-metric-main {
    font-size: clamp(48px, 7vw, 80px); font-weight: 700; letter-spacing: -3px; line-height: 0.9; margin-bottom: 10px;
    background: linear-gradient(135deg, var(--teal) 0%, #3b82f6 60%, #8b5cf6 100%);
    -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
  }
  .cs-metric-sub { font-size: 13px; color: rgba(255,255,255,0.40); margin-bottom: 20px; }
  .cs-badges { display: flex; flex-wrap: wrap; gap: 7px; }
  .cs-badge { font-family: var(--mono); font-size: 9.5px; letter-spacing: 0.5px; padding: 4px 11px; border-radius: 20px; text-transform: uppercase; }
  .badge-active { background: rgba(0,196,180,0.12); border: 1px solid rgba(0,196,180,0.28); color: var(--teal); }
  .badge-neutral { background: transparent; border: 1px solid rgba(255,255,255,0.10); color: rgba(255,255,255,0.30); }

  .cs-execution { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1px; background: rgba(255,255,255,0.06); border: 1px solid rgba(255,255,255,0.06); border-radius: 14px; overflow: hidden; }
  .cs-ex-block { background: rgba(255,255,255,0.02); padding: 30px 26px; transition: background 0.2s; }
  .cs-ex-block:hover { background: rgba(255,255,255,0.04); }
  .cs-ex-label { font-family: var(--mono); font-size: 9.5px; letter-spacing: 2px; text-transform: uppercase; color: var(--teal); margin-bottom: 10px; }
  .cs-ex-title { font-size: 15px; font-weight: 600; color: rgba(255,255,255,0.85); letter-spacing: -0.2px; margin-bottom: 8px; }
  .cs-ex-body { font-size: 13px; color: rgba(255,255,255,0.40); line-height: 1.7; }

  /* ════ CLOSING CTA ════ */
  .closing-cta { padding: 100px 60px; background: var(--bg-white); text-align: center; border-top: 1px solid var(--border); }
  .cta-inner { max-width: 620px; margin: 0 auto; }
  .cta-eye { font-family: var(--mono); font-size: 10px; letter-spacing: 3px; text-transform: uppercase; color: var(--teal); margin-bottom: 18px; }
  .cta-headline { font-size: clamp(28px, 3.5vw, 46px); font-weight: 700; letter-spacing: -1.8px; color: var(--text); line-height: 1.1; margin-bottom: 16px; }
  .cta-desc { font-size: 15px; color: var(--text-2); line-height: 1.74; margin-bottom: 36px; }
  .cta-note { margin-top: 16px; font-family: var(--mono); font-size: 11px; color: var(--text-3); }

  /* ════ FOOTER ════ */
  footer { padding: 26px 60px; border-top: 1px solid var(--border); background: var(--bg); display: flex; align-items: center; justify-content: space-between; }
  footer p { font-family: var(--mono); font-size: 11px; color: var(--text-3); }

  /* ════ ANIMATIONS ════ */
  @keyframes fadeUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
  .reveal { opacity: 0; transform: translateY(24px); transition: opacity 0.65s ease, transform 0.65s ease; }
  .reveal.visible { opacity: 1; transform: translateY(0); }

  /* ════ RESPONSIVE ════ */
  @media (max-width: 1024px) {
    .hero { grid-template-columns: 1fr; gap: 48px; }
    .hero-right { display: none; }
    .services-grid { grid-template-columns: 1fr 1fr; }
  }
  @media (max-width: 768px) {
    nav { padding: 14px 20px; }
    .nav-links { display: none; }
    .hero { padding: 110px 20px 70px; }
    section, .services, .case-study, .closing-cta { padding: 70px 20px; }
    .services-top { flex-direction: column; gap: 14px; }
    .services-note { text-align: left; }
    .services-grid { grid-template-columns: 1fr; }
    .cs-intro { grid-template-columns: 1fr; gap: 28px; }
    .cs-execution { grid-template-columns: 1fr; }
    footer { flex-direction: column; gap: 10px; text-align: center; padding: 20px; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="logo-wrap">
    <div class="logo-mark">
      <div class="logo-cube">
        <div class="logo-face face-front">AN</div>
        <div class="logo-face face-back">NX</div>
        <div class="logo-face face-right"></div>
        <div class="logo-face face-left"></div>
        <div class="logo-face face-top"></div>
        <div class="logo-face face-bottom"></div>
      </div>
    </div>
    <div class="logo-text-wrap">
      <div class="logo-name">Auto<span>Nex</span></div>
      <div class="logo-tagline">Engineering Agency</div>
    </div>
  </div>
  <div class="nav-links">
    <a href="#services">Services</a>
    <a href="#case-study">Case Study</a>
    <a href="#contact">Contact</a>
  </div>
  <button class="nav-cta">Book Architecture Audit →</button>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-left">
    <div class="hero-eyebrow">Intelligent Automation & E-commerce Engineering</div>
    <h1 class="hero-headline">
      We Engineer Custom<br>
      <span class="hl">AI Agents</span> &<br>
      E-commerce Infrastructure.
    </h1>
    <p class="hero-sub">
      Bespoke software development, automated QA systems, and intelligent workflow pipelines designed to eliminate manual overhead and scale enterprise operations.
    </p>
    <div class="hero-actions">
      <a href="#services" class="btn-primary">Explore Technical Services →</a>
      <a href="#contact" class="btn-ghost">Schedule Architecture Audit</a>
    </div>
  </div>

  <div class="hero-right">
    <div style="position:relative;">
      <div class="hero-card">
        <div class="hero-card-top">
          <div class="card-label">Live Operations Dashboard</div>
          <div class="card-status"><span class="status-dot"></span> System Active</div>
        </div>
        <div class="hero-card-metrics">
          <div class="hc-metric hc-val full">100M+ PKR</div>
          <div class="hc-label" style="grid-column:span 2; margin-top:-16px; padding-bottom:8px; font-family:var(--mono); font-size:9.5px; letter-spacing:0.8px; text-transform:uppercase; color:rgba(255,255,255,0.28);">Monthly Revenue on Our Stack</div>
          <div class="hc-metric">
            <div class="hc-val">80%</div>
            <div class="hc-label">Ticket Reduction</div>
          </div>
          <div class="hc-metric">
            <div class="hc-val">Zero</div>
            <div class="hc-label">Inventory Errors</div>
          </div>
          <div class="hc-metric">
            <div class="hc-val">3</div>
            <div class="hc-label">Brands Unified</div>
          </div>
          <div class="hc-metric">
            <div class="hc-val">24/7</div>
            <div class="hc-label">AI Agent Uptime</div>
          </div>
        </div>
        <div class="hero-card-bottom">Omnichannel RPA pipelines running · Zero manual entry</div>
      </div>
      <div class="hero-badge">
        <div class="badge-icon">⚡</div>
        <div>
          <div class="badge-text">Enterprise Ready</div>
          <div class="badge-sub">Shopify + Power Automate + LLM</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SERVICES -->
<section class="services" id="services">
  <div class="services-top reveal">
    <div>
      <div class="section-eye">Core Engineering Services</div>
      <h2 class="section-title">What We Develop<br>& Deploy</h2>
    </div>
    <p class="services-note">// Four engineering pillars. Custom-built to spec. No templates.</p>
  </div>
  <div class="services-grid">
    <div class="svc-card reveal">
      <div class="svc-num">Capability / 01</div>
      <div class="svc-icon">🤖</div>
      <div class="svc-title">AI Chatbots & Customer Support</div>
      <div class="svc-desc">24/7 custom-trained conversational LLM agents capable of handling complex customer queries, tracking orders real-time via API, and reducing human support tickets by up to 80%.</div>
      <div class="svc-tags"><span class="tag">LLM</span><span class="tag">Order API</span><span class="tag">Multi-Lang</span><span class="tag">24/7</span></div>
    </div>
    <div class="svc-card reveal">
      <div class="svc-num">Capability / 02</div>
      <div class="svc-icon">🛍️</div>
      <div class="svc-title">Conversational AI Shopping Agents</div>
      <div class="svc-desc">Next-gen AI sales assistants integrated directly into your digital storefront. They guide users, suggest personalized product variants based on behavior, and close sales inside the chat window.</div>
      <div class="svc-tags"><span class="tag">Personalization</span><span class="tag">Storefront API</span><span class="tag">Sales AI</span></div>
    </div>
    <div class="svc-card reveal">
      <div class="svc-num">Capability / 03</div>
      <div class="svc-icon">⚙️</div>
      <div class="svc-title">AI-Driven QA & Testing Software</div>
      <div class="svc-desc">Custom automated Quality Assurance systems that continuously test your web infrastructure, checkout funnels, and data pipelines to detect and fix bugs before they impact operations.</div>
      <div class="svc-tags"><span class="tag">CI/CD</span><span class="tag">Funnel QA</span><span class="tag">Pipeline Testing</span></div>
    </div>
    <div class="svc-card reveal">
      <div class="svc-num">Capability / 04</div>
      <div class="svc-icon">🔗</div>
      <div class="svc-title">Omnichannel & RPA Integration</div>
      <div class="svc-desc">Advanced background automation nodes using Microsoft Power Automate, custom webhooks, and API mapping to seamlessly sync physical retail inventory with live digital storefronts.</div>
      <div class="svc-tags"><span class="tag">Power Automate</span><span class="tag">Webhooks</span><span class="tag">ERP Sync</span><span class="tag">RPA</span></div>
    </div>
  </div>
</section>

<!-- CASE STUDY -->
<section class="case-study" id="case-study">
  <div class="cs-wrap">
    <div class="cs-eye reveal">Proven Track Record</div>
    <h2 class="cs-title reveal">Case Study: From Manual Messaging<br>to Omnichannel Enterprise Scale</h2>
    <div class="cs-intro reveal">
      <div>
        <div class="cs-context-label">Context — Pre-Engagement</div>
        <p class="cs-problem">
          A traditional retail footwear brand running <strong>100% manually over WhatsApp</strong> — broken order tracking, zero inventory visibility, and operations that could not survive demand surges. Three verticals (Men's, Women's, International) running completely disconnected.
        </p>
      </div>
      <div class="cs-metric-block">
        <div class="cs-metric-main">100M+</div>
        <div class="cs-metric-sub">PKR / Month — Online Revenue on Our Stack</div>
        <div class="cs-badges">
          <span class="cs-badge badge-active">Production · Active</span>
          <span class="cs-badge badge-neutral">Footwear Retail · PK</span>
          <span class="cs-badge badge-neutral">3 Verticals Unified</span>
        </div>
      </div>
    </div>
    <div class="cs-execution reveal">
      <div class="cs-ex-block">
        <div class="cs-ex-label">What We Deployed</div>
        <div class="cs-ex-title">Unified Multi-Brand Shopify Ecosystem</div>
        <div class="cs-ex-body">Built a synchronized multi-brand Shopify infrastructure across all three verticals — single source of truth replacing three disconnected manual systems.</div>
      </div>
      <div class="cs-ex-block">
        <div class="cs-ex-label">The Automation Layer</div>
        <div class="cs-ex-title">Real-Time Inventory Sync & RPA Pipelines</div>
        <div class="cs-ex-body">Deployed background RPA data pipelines synchronizing brick-and-mortar inventory in real-time across all digital storefronts, eliminating every manual data entry touchpoint.</div>
      </div>
      <div class="cs-ex-block">
        <div class="cs-ex-label">Technical Outcome</div>
        <div class="cs-ex-title">Zero Errors. High-Traffic. 10 Crore Monthly.</div>
        <div class="cs-ex-body">Engineered to handle traffic surges seamlessly — scaling to 100M+ PKR monthly digital revenue with <strong style="color:rgba(255,255,255,0.75);">zero manual inventory errors</strong> in production.</div>
      </div>
    </div>
  </div>
</section>

<!-- CLOSING CTA -->
<section class="closing-cta" id="contact">
  <div class="cta-inner reveal">
    <div class="cta-eye">Ready to Engage</div>
    <h2 class="cta-headline">Stop Wasting Operational Hours.<br>Automate Your Infrastructure.</h2>
    <p class="cta-desc">Talk directly to a Systems Architect. No sales pitch, no templates — just pure technical strategy mapped to your actual operations.</p>
    <a href="mailto:info@autonexpk.com" class="btn-primary" style="font-size:14px; padding:16px 38px;">
      Book a 15-Minute Technical Consultation →
    </a>
    <p class="cta-note">Architect-to-founder only · Response within 2 business hours</p>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <p>© 2025 AutoNex Engineering. All rights reserved.</p>
  <p>AI Automation · Software Engineering · RPA · E-commerce Infrastructure</p>
</footer>

<script>
  const io = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); io.unobserve(e.target); } });
  }, { threshold: 0.10 });
  document.querySelectorAll('.reveal').forEach(el => io.observe(el));
</script>
</body>
</html>
