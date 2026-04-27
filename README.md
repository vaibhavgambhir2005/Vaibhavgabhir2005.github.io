# Vaibhavgabhir2005.github.io
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Vaibhav Gambhir – Portfolio</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    :root {
      --bg: #0a0a0f; --surface: #111118; --card: #16161f; --border: #1e1e2e;
      --accent: #7c6af7; --accent2: #5eead4; --text: #e2e2f0; --muted: #6b6b8a;
      --glow: rgba(124,106,247,0.25);
    }
    html { scroll-behavior: smooth; }
    body { font-family:'Inter',sans-serif; background:var(--bg); color:var(--text); line-height:1.6; overflow-x:hidden; }
    ::-webkit-scrollbar { width:5px; }
    ::-webkit-scrollbar-track { background:var(--bg); }
    ::-webkit-scrollbar-thumb { background:linear-gradient(var(--accent),var(--accent2)); border-radius:3px; }

    /* ── PARTICLES CANVAS ── */
    #particles { position:fixed; inset:0; z-index:0; pointer-events:none; }

    /* ── CURSOR GLOW ── */
    .cursor-glow {
      position:fixed; width:400px; height:400px; border-radius:50%;
      background:radial-gradient(circle, rgba(124,106,247,0.07) 0%, transparent 70%);
      pointer-events:none; z-index:1; transform:translate(-50%,-50%);
      transition:left .12s ease, top .12s ease;
    }

    /* ── NAV ── */
    nav.topnav {
      position:fixed; top:0; left:0; right:0; z-index:300;
      display:flex; align-items:center; justify-content:space-between;
      padding:1rem 2.5rem;
      background:rgba(10,10,15,0.8); backdrop-filter:blur(24px);
      border-bottom:1px solid var(--border);
      transition:box-shadow .3s;
    }
    nav.topnav.scrolled { box-shadow:0 4px 40px rgba(124,106,247,0.12); }
    .nav-logo {
      font-size:1.25rem; font-weight:800;
      background:linear-gradient(135deg,var(--accent),var(--accent2));
      -webkit-background-clip:text; -webkit-text-fill-color:transparent;
    }
    .nav-links { display:flex; gap:2rem; list-style:none; }
    .nav-links a { color:var(--muted); text-decoration:none; font-size:.875rem; font-weight:500; transition:color .2s; position:relative; }
    .nav-links a::after { content:''; position:absolute; bottom:-4px; left:0; right:0; height:2px; background:var(--accent); border-radius:2px; transform:scaleX(0); transition:transform .25s; }
    .nav-links a:hover { color:var(--text); }
    .nav-links a:hover::after { transform:scaleX(1); }
    .btn { padding:.75rem 1.75rem; border-radius:10px; font-size:.9rem; font-weight:600; cursor:pointer; text-decoration:none; transition:all .2s; display:inline-flex; align-items:center; gap:.5rem; }
    .btn-primary { background:linear-gradient(135deg,var(--accent),#6354e8); color:#fff; border:none; box-shadow:0 4px 24px rgba(124,106,247,0.4); }
    .btn-primary:hover { transform:translateY(-2px); box-shadow:0 8px 32px rgba(124,106,247,0.55); }
    .btn-outline { background:transparent; color:var(--text); border:1px solid var(--border); }
    .btn-outline:hover { border-color:var(--accent); color:var(--accent); transform:translateY(-2px); }

    /* ── TOC ── */
    .toc {
      position:fixed; left:0; top:50%; transform:translateY(-50%);
      z-index:200; display:flex; flex-direction:column;
      background:rgba(17,17,24,0.92); backdrop-filter:blur(16px);
      border:1px solid var(--border); border-left:none;
      border-radius:0 16px 16px 0;
      padding:1.25rem .75rem 1.25rem .5rem; gap:.25rem;
    }
    .toc-title { font-size:.62rem; font-weight:700; letter-spacing:.12em; text-transform:uppercase; color:var(--muted); padding:0 .5rem .75rem; border-bottom:1px solid var(--border); margin-bottom:.25rem; white-space:nowrap; }
    .toc-link { display:flex; align-items:center; gap:.6rem; padding:.45rem .65rem; border-radius:8px; text-decoration:none; color:var(--muted); font-size:.78rem; font-weight:500; transition:all .2s; white-space:nowrap; position:relative; }
    .toc-link:hover { background:rgba(124,106,247,0.1); color:var(--text); transform:translateX(3px); }
    .toc-link.active { background:rgba(124,106,247,0.15); color:var(--accent); }
    .toc-link.active::before { content:''; position:absolute; left:0; top:50%; transform:translateY(-50%); width:3px; height:60%; background:var(--accent); border-radius:0 3px 3px 0; }
    .toc-dot { font-size:.85rem; flex-shrink:0; }

    /* ── SECTIONS ── */
    section, .stripe { position:relative; z-index:2; }
    section { padding:6rem 2rem; max-width:1100px; margin:0 auto; }
    .stripe { padding:5rem 2rem; }
    .stripe-inner { max-width:1100px; margin:0 auto; }
    .section-label { display:inline-flex; align-items:center; gap:.5rem; color:var(--accent); font-size:.8rem; font-weight:700; letter-spacing:.12em; text-transform:uppercase; margin-bottom:.75rem; }
    .section-label::before { content:''; display:block; width:24px; height:2px; background:var(--accent); }
    h2.section-title { font-size:clamp(1.75rem,4vw,2.75rem); font-weight:800; letter-spacing:-.025em; margin-bottom:1rem; }
    .section-desc { color:var(--muted); max-width:500px; font-size:.95rem; margin-bottom:3rem; }

    /* ════════════════════════════
       SCROLL ANIMATION CLASSES
    ════════════════════════════ */
    /* Base hidden states */
    [data-anim] { opacity:0; }
    [data-anim="fade-up"]      { transform:translateY(40px); }
    [data-anim="fade-left"]    { transform:translateX(-50px); }
    [data-anim="fade-right"]   { transform:translateX(50px); }
    [data-anim="zoom-in"]      { transform:scale(0.85); }
    [data-anim="flip-up"]      { transform:perspective(600px) rotateX(25deg) translateY(30px); }

    /* Visible state — transition injected via JS per element */
    [data-anim].anim-in {
      opacity:1 !important;
      transform:none !important;
    }

    /* Stagger helper — delay set by JS */
    /* ── Shimmer on cards ── */
    .shimmer {
      position:relative; overflow:hidden;
    }
    .shimmer::after {
      content:''; position:absolute; inset:0;
      background:linear-gradient(105deg, transparent 40%, rgba(255,255,255,0.04) 50%, transparent 60%);
      transform:translateX(-100%);
      transition:transform .6s ease;
    }
    .shimmer:hover::after { transform:translateX(100%); }

    /* ── HERO ── */
    .hero {
      min-height:100vh; display:flex; flex-direction:column;
      justify-content:center; align-items:center;
      text-align:center; padding:6rem 2rem 4rem;
      position:relative; z-index:2; overflow:hidden;
    }
    .hero-glow {
      position:absolute; width:700px; height:700px; border-radius:50%;
      background:radial-gradient(circle, rgba(124,106,247,0.15) 0%, transparent 70%);
      top:50%; left:50%; transform:translate(-50%,-55%);
      animation:pulse-glow 4s ease-in-out infinite;
      pointer-events:none;
    }
    @keyframes pulse-glow {
      0%,100% { opacity:.6; transform:translate(-50%,-55%) scale(1); }
      50%      { opacity:1;  transform:translate(-50%,-55%) scale(1.08); }
    }
    .hero-tag {
      display:inline-flex; align-items:center; gap:.5rem;
      background:rgba(124,106,247,0.12); border:1px solid rgba(124,106,247,0.3);
      color:var(--accent); padding:.4rem 1rem; border-radius:999px;
      font-size:.8rem; font-weight:600; letter-spacing:.05em; margin-bottom:1.5rem;
      animation:tag-in .8s cubic-bezier(.22,1,.36,1) both;
    }
    @keyframes tag-in { from { opacity:0; transform:translateY(-12px); } to { opacity:1; transform:none; } }
    .hero h1 {
      font-size:clamp(2.8rem,7vw,5.5rem); font-weight:900;
      line-height:1.05; letter-spacing:-.03em; margin-bottom:1.25rem;
      animation:hero-h1 1s cubic-bezier(.22,1,.36,1) .15s both;
    }
    @keyframes hero-h1 { from { opacity:0; transform:translateY(30px); } to { opacity:1; transform:none; } }
    .hero h1 span {
      background:linear-gradient(135deg,var(--accent) 0%,var(--accent2) 100%);
      -webkit-background-clip:text; -webkit-text-fill-color:transparent;
      position:relative; display:inline-block;
    }
    /* Typewriter underline */
    .hero h1 span::after {
      content:''; position:absolute; bottom:-4px; left:0; right:0; height:3px;
      background:linear-gradient(90deg,var(--accent),var(--accent2));
      border-radius:2px;
      animation:underline-grow 1s cubic-bezier(.22,1,.36,1) 1.1s both;
    }
    @keyframes underline-grow { from { transform:scaleX(0); transform-origin:left; } to { transform:scaleX(1); } }
    .hero-sub { font-size:clamp(1rem,2vw,1.25rem); color:var(--muted); max-width:560px; margin-bottom:2.5rem; font-weight:400; animation:hero-h1 1s cubic-bezier(.22,1,.36,1) .3s both; }
    .hero-btns { display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; animation:hero-h1 1s cubic-bezier(.22,1,.36,1) .45s both; }
    .hero-stats { display:flex; gap:3rem; margin-top:4rem; flex-wrap:wrap; justify-content:center; animation:hero-h1 1s cubic-bezier(.22,1,.36,1) .6s both; }
    .stat { text-align:center; }
    .stat-num { font-size:2rem; font-weight:800; color:var(--accent); display:block; }
    .stat-label { font-size:.8rem; color:var(--muted); font-weight:500; letter-spacing:.05em; text-transform:uppercase; }

    /* Scroll indicator */
    .scroll-hint {
      position:absolute; bottom:2rem; left:50%; transform:translateX(-50%);
      display:flex; flex-direction:column; align-items:center; gap:.4rem;
      color:var(--muted); font-size:.75rem; animation:bounce 2s infinite 2s;
    }
    .scroll-hint svg { width:20px; height:20px; stroke:var(--muted); }
    @keyframes bounce { 0%,100% { transform:translateX(-50%) translateY(0); } 50% { transform:translateX(-50%) translateY(6px); } }

    /* ── ABOUT ── */
    .about-grid { display:grid; grid-template-columns:1fr 1fr; gap:4rem; align-items:center; }
    .about-text p { color:var(--muted); margin-bottom:1rem; font-size:.95rem; }
    .about-highlights { display:flex; flex-direction:column; gap:1rem; margin-top:1.5rem; }
    .highlight-item {
      display:flex; align-items:flex-start; gap:1rem;
      background:var(--card); border:1px solid var(--border);
      padding:1rem 1.25rem; border-radius:12px;
      transition:border-color .25s, transform .25s;
    }
    .highlight-item:hover { border-color:var(--accent); transform:translateX(6px); }
    .highlight-icon { font-size:1.5rem; flex-shrink:0; }
    .highlight-item h4 { font-size:.9rem; font-weight:700; margin-bottom:.2rem; }
    .highlight-item p { font-size:.8rem; color:var(--muted); margin:0; }
    .about-card { background:var(--card); border:1px solid var(--border); border-radius:20px; padding:2rem; display:flex; flex-direction:column; gap:1.25rem; }
    .about-card-header { font-size:1rem; font-weight:700; color:var(--accent); }
    .edu-item { display:flex; flex-direction:column; }
    .edu-item strong { font-size:.95rem; }
    .edu-item span { font-size:.8rem; color:var(--muted); }
    .course-tags { display:flex; flex-wrap:wrap; gap:.5rem; margin-top:.75rem; }
    .tag { background:rgba(124,106,247,0.12); border:1px solid rgba(124,106,247,0.25); color:var(--accent); padding:.3rem .75rem; border-radius:6px; font-size:.75rem; font-weight:600; }
    .tag.teal { background:rgba(94,234,212,0.1); border-color:rgba(94,234,212,0.25); color:var(--accent2); }

    /* ── SKILLS ── */
    .skills-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(260px,1fr)); gap:1.25rem; }
    .skill-card {
      background:var(--card); border:1px solid var(--border); border-radius:16px;
      padding:1.5rem; transition:border-color .25s, transform .25s, box-shadow .25s;
    }
    .skill-card:hover { border-color:var(--accent); transform:translateY(-6px); box-shadow:0 16px 40px rgba(124,106,247,0.15); }
    .skill-card-header { display:flex; align-items:center; gap:.75rem; margin-bottom:1rem; }
    .skill-icon { font-size:1.6rem; }
    .skill-card h3 { font-size:.95rem; font-weight:700; }
    .skill-list { display:flex; flex-wrap:wrap; gap:.5rem; }
    .skill-pill { background:var(--surface); border:1px solid var(--border); color:var(--text); padding:.3rem .75rem; border-radius:6px; font-size:.78rem; font-weight:500; transition:border-color .2s, color .2s; }
    .skill-pill:hover { border-color:var(--accent); color:var(--accent); }

    /* ── PROJECTS ── */
    .projects-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(340px,1fr)); gap:1.5rem; }
    .project-card {
      background:var(--card); border:1px solid var(--border); border-radius:20px;
      overflow:hidden; transition:border-color .3s, transform .3s, box-shadow .3s;
      display:flex; flex-direction:column;
    }
    .project-card:hover { border-color:var(--accent); transform:translateY(-8px); box-shadow:0 20px 50px rgba(124,106,247,0.18); }
    .project-img-placeholder {
      width:100%; height:200px;
      display:flex; align-items:center; justify-content:center;
      font-size:3.5rem; position:relative; overflow:hidden;
    }
    /* Animated gradient bg per project */
    .project-img-placeholder.p1 { background:linear-gradient(135deg,#1a0533,#2d1b69); }
    .project-img-placeholder.p2 { background:linear-gradient(135deg,#0a1f1a,#0d3d30); }
    .project-img-placeholder.p3 { background:linear-gradient(135deg,#1a1a00,#3d3a00); }
    .project-img-placeholder::before {
      content:''; position:absolute; inset:0;
      background:repeating-linear-gradient(45deg, transparent, transparent 20px, rgba(255,255,255,0.015) 20px, rgba(255,255,255,0.015) 21px);
    }
    /* Floating emoji animation */
    .project-img-placeholder span { position:relative; z-index:1; transition:transform .3s; display:block; }
    .project-card:hover .project-img-placeholder span { transform:scale(1.2) rotate(-5deg); }

    .project-body { padding:1.5rem; flex:1; display:flex; flex-direction:column; }
    .project-meta { display:flex; align-items:center; justify-content:space-between; margin-bottom:.75rem; }
    .project-type { font-size:.72rem; font-weight:700; letter-spacing:.08em; text-transform:uppercase; color:var(--accent); background:rgba(124,106,247,0.1); padding:.25rem .65rem; border-radius:5px; }
    .project-type.hw { color:var(--accent2); background:rgba(94,234,212,0.1); }
    .project-date { font-size:.78rem; color:var(--muted); }
    .project-body h3 { font-size:1.1rem; font-weight:700; margin-bottom:.6rem; }
    .project-bullets { margin-bottom:1rem; padding-left:1rem; }
    .project-bullets li { font-size:.82rem; color:var(--muted); margin-bottom:.35rem; }
    .project-bullets li::marker { color:var(--accent); }
    .project-tech { display:flex; flex-wrap:wrap; gap:.45rem; margin-top:auto; }
    .tech-badge { background:var(--surface); border:1px solid var(--border); padding:.25rem .6rem; border-radius:5px; font-size:.75rem; color:var(--muted); transition:border-color .2s; }
    .project-card:hover .tech-badge { border-color:rgba(124,106,247,0.3); }

    /* ── EXPERIENCE ── */
    .timeline { display:flex; flex-direction:column; }
    .timeline-item { display:grid; grid-template-columns:180px 1fr; gap:2rem; position:relative; padding-bottom:2.5rem; }
    .timeline-item:last-child { padding-bottom:0; }
    .timeline-item::before { content:''; position:absolute; left:187px; top:10px; bottom:0; width:1px; background:linear-gradient(to bottom, var(--accent), var(--border)); }
    .timeline-item:last-child::before { display:none; }
    .timeline-dot { position:absolute; left:182px; top:6px; width:12px; height:12px; border-radius:50%; background:var(--accent); border:2px solid var(--bg); box-shadow:0 0 16px var(--glow); }
    /* pulse on dot */
    .timeline-dot::after { content:''; position:absolute; inset:-4px; border-radius:50%; border:2px solid rgba(124,106,247,0.4); animation:dot-pulse 2.5s ease-in-out infinite; }
    @keyframes dot-pulse { 0%,100% { opacity:1; transform:scale(1); } 50% { opacity:0; transform:scale(1.8); } }
    .timeline-date { font-size:.8rem; color:var(--muted); font-weight:600; padding-top:.1rem; text-align:right; }
    .timeline-content { background:var(--card); border:1px solid var(--border); border-radius:14px; padding:1.25rem 1.5rem; transition:border-color .25s; }
    .timeline-content:hover { border-color:var(--accent); }
    .timeline-content h3 { font-size:1rem; font-weight:700; margin-bottom:.15rem; }
    .timeline-content .company { font-size:.85rem; color:var(--accent); font-weight:600; margin-bottom:.75rem; }
    .timeline-content ul { padding-left:1.1rem; }
    .timeline-content li { font-size:.85rem; color:var(--muted); margin-bottom:.4rem; }
    .timeline-content li::marker { color:var(--accent); }

    /* ── RECOMMENDATIONS ── */
    .rec-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(460px,1fr)); gap:1.5rem; }
    .rec-card {
      background:var(--card); border:1px solid var(--border); border-radius:20px;
      padding:2rem 2.25rem; position:relative; overflow:hidden;
      transition:border-color .3s, transform .3s, box-shadow .3s;
    }
    .rec-card:hover { border-color:var(--accent); transform:translateY(-5px); box-shadow:0 16px 48px rgba(124,106,247,0.14); }
    .rec-card::before { content:'\201C'; position:absolute; top:-10px; left:18px; font-size:7rem; font-family:Georgia,serif; line-height:1; color:rgba(124,106,247,0.1); pointer-events:none; user-select:none; }
    .rec-quote { font-size:1rem; line-height:1.8; color:var(--text); font-style:italic; margin-bottom:1.5rem; position:relative; z-index:1; }
    .rec-quote strong { color:var(--accent); font-style:normal; }
    .rec-author { display:flex; align-items:center; gap:1rem; }
    .rec-avatar { width:44px; height:44px; border-radius:50%; background:linear-gradient(135deg,var(--accent),var(--accent2)); display:flex; align-items:center; justify-content:center; font-size:1.1rem; font-weight:800; color:#fff; flex-shrink:0; }
    .rec-info { display:flex; flex-direction:column; }
    .rec-info strong { font-size:.9rem; font-weight:700; }
    .rec-info span { font-size:.78rem; color:var(--muted); }
    .rec-stars { display:flex; gap:2px; margin-left:auto; }
    .rec-stars span { color:#f59e0b; font-size:.9rem; }

    /* ── CONTACT ── */
    .contact-wrapper { background:var(--card); border:1px solid var(--border); border-radius:24px; padding:3rem; display:flex; gap:3rem; flex-wrap:wrap; align-items:center; position:relative; overflow:hidden; }
    .contact-wrapper::before { content:''; position:absolute; width:350px; height:350px; border-radius:50%; background:radial-gradient(circle,rgba(124,106,247,0.12),transparent 70%); top:-100px; right:-80px; pointer-events:none; }
    .contact-left { flex:1; min-width:260px; }
    .contact-left h2 { font-size:1.75rem; font-weight:800; margin-bottom:.75rem; }
    .contact-left p { color:var(--muted); font-size:.95rem; max-width:400px; }
    .contact-links { display:flex; flex-direction:column; gap:.85rem; }
    .contact-link { display:flex; align-items:center; gap:1rem; background:var(--surface); border:1px solid var(--border); padding:.85rem 1.25rem; border-radius:12px; text-decoration:none; color:var(--text); transition:border-color .2s, transform .2s; }
    .contact-link:hover { border-color:var(--accent); transform:translateX(6px); }
    .contact-link-icon { font-size:1.25rem; }
    .contact-link-text { display:flex; flex-direction:column; }
    .contact-link-text strong { font-size:.85rem; }
    .contact-link-text span { font-size:.78rem; color:var(--muted); }

    /* ── FOOTER ── */
    footer { text-align:center; padding:2.5rem; border-top:1px solid var(--border); color:var(--muted); font-size:.85rem; position:relative; z-index:2; }
    footer span { color:var(--accent); }

    /* ── PROGRESS BAR ── */
    .progress-bar { position:fixed; top:0; left:0; height:3px; background:linear-gradient(90deg,var(--accent),var(--accent2)); z-index:400; transition:width .1s; border-radius:0 2px 2px 0; }

    /* ── RESPONSIVE ── */
    @media (max-width:900px) {
      .toc { display:none; }
      .nav-links { display:none; }
      .about-grid { grid-template-columns:1fr; }
      .timeline-item { grid-template-columns:1fr; }
      .timeline-item::before,.timeline-dot { display:none; }
      .timeline-date { text-align:left; }
      section { padding:4rem 1.25rem; }
      .rec-grid { grid-template-columns:1fr; }
    }

    /* ── RESUME ── */
    .resume-section { position:relative; z-index:2; padding:6rem 2rem; max-width:1100px; margin:0 auto; }
    .resume-viewer-wrap {
      background:var(--card); border:1px solid var(--border); border-radius:20px;
      overflow:hidden; position:relative;
      box-shadow:0 20px 60px rgba(0,0,0,0.4);
      transition:border-color .3s;
    }
    .resume-viewer-wrap:hover { border-color:var(--accent); }
    .resume-toolbar {
      display:flex; align-items:center; justify-content:space-between;
      padding:1rem 1.5rem;
      background:var(--surface); border-bottom:1px solid var(--border);
    }
    .resume-toolbar-left { display:flex; align-items:center; gap:.75rem; }
    .resume-toolbar-left span { font-size:.875rem; font-weight:600; }
    .resume-toolbar-left .dot { width:10px; height:10px; border-radius:50%; }
    .resume-toolbar-left .dot.r { background:#ff5f57; }
    .resume-toolbar-left .dot.y { background:#febc2e; }
    .resume-toolbar-left .dot.g { background:#28c840; }
    .resume-toolbar-right { display:flex; gap:.75rem; }
    .resume-btn {
      display:inline-flex; align-items:center; gap:.45rem;
      padding:.45rem 1rem; border-radius:8px; font-size:.8rem; font-weight:600;
      text-decoration:none; cursor:pointer; transition:all .2s; border:none;
    }
    .resume-btn.primary { background:linear-gradient(135deg,var(--accent),#6354e8); color:#fff; }
    .resume-btn.primary:hover { transform:translateY(-2px); box-shadow:0 6px 20px rgba(124,106,247,0.4); }
    .resume-btn.ghost { background:var(--card); color:var(--muted); border:1px solid var(--border); }
    .resume-btn.ghost:hover { border-color:var(--accent); color:var(--accent); }
    .resume-frame { width:100%; height:700px; border:none; display:block; background:#fff; }
    @media (max-width:768px) { .resume-frame { height:500px; } }

  </style>
</head>
<body>

<!-- SCROLL PROGRESS -->
<div class="progress-bar" id="progress"></div>

<!-- PARTICLES -->
<canvas id="particles"></canvas>

<!-- CURSOR GLOW -->
<div class="cursor-glow" id="cursorGlow"></div>

<!-- TOC SIDEBAR -->
<nav class="toc" id="toc">
  <div class="toc-title">On this page</div>
  <a class="toc-link active" href="#hero"            data-section="hero">           <span class="toc-dot">🏠</span> Home</a>
  <a class="toc-link"        href="#about"           data-section="about">          <span class="toc-dot">👤</span> About</a>
  <a class="toc-link"        href="#skills"          data-section="skills">         <span class="toc-dot">🛠️</span> Skills</a>
  <a class="toc-link"        href="#projects"        data-section="projects">       <span class="toc-dot">🚀</span> Projects</a>
  <a class="toc-link"        href="#experience"      data-section="experience">     <span class="toc-dot">💼</span> Experience</a>
  <a class="toc-link"        href="#recommendations" data-section="recommendations"><span class="toc-dot">⭐</span> Rec's</a>
  <a class="toc-link"        href="#contact"         data-section="contact">        <span class="toc-dot">📬</span> Contact</a>
</nav>

<!-- TOP NAV -->
<nav class="topnav" id="topnav">
  <div class="nav-logo">VG</div>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#experience">Experience</a></li>
    <li><a href="#recommendations">Rec's</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#" onclick="openResume();return false;" style="color:var(--accent2) !important;">📄 Resume</a></li>
  </ul>
  <a href="mailto:vaibhavgambhir@hotmail.com" class="btn btn-primary" style="padding:.55rem 1.25rem;font-size:.82rem;">Hire Me</a>
</nav>

<!-- ═══════ HERO ═══════ -->
<section class="hero" id="hero">
  <div class="hero-glow"></div>
  <div class="hero-tag">Electrical &amp; Biomedical Engineering Student</div>
  <h1>Hi, I'm <span>Vaibhav</span><br/>Gambhir 👋</h1>
  <p class="hero-sub">I build hardware systems, write firmware &amp; software that solves real problems — from IoT medical devices to full-stack apps.</p>
  <div class="hero-btns">
    <a href="#projects" class="btn btn-primary">🚀 View Projects</a>
    <a href="#contact" class="btn btn-outline">📬 Contact Me</a>
    <a href="#" onclick="openResume();return false;" class="btn btn-outline" style="border-color:rgba(94,234,212,0.4);color:var(--accent2);">📄 View Resume</a>
  </div>
  <div class="hero-stats">
    <div class="stat"><span class="stat-num" data-count="100" data-suffix="%">0%</span><span class="stat-label">Detection Accuracy</span></div>
    <div class="stat"><span class="stat-num" data-count="80"  data-suffix="%">0%</span><span class="stat-label">Manual Work Reduced</span></div>
    <div class="stat"><span class="stat-num" data-count="3"   data-suffix="+">0+</span><span class="stat-label">Key Projects</span></div>
    <div class="stat"><span class="stat-num" data-count="2028" data-suffix="">0</span><span class="stat-label">Grad Year</span></div>
  </div>
  <div class="scroll-hint">
    <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M5 12l7 7 7-7"/></svg>
    scroll
  </div>
</section>

<!-- ═══════ ABOUT ═══════ -->
<section id="about">
  <div class="section-label">About Me</div>
  <div class="about-grid">
    <div class="about-text" data-anim="fade-left">
      <h2 class="section-title">Engineering student building things that <span style="color:var(--accent)">actually matter</span></h2>
      <p>I'm a 3rd-year Electrical &amp; Biomedical Engineering student at Western University, passionate about the intersection of hardware, firmware, and software.</p>
      <p>From designing PCBs and writing C/Arduino firmware for IoT medical devices, to building full-stack web apps and automation tools — I love solving end-to-end problems.</p>
      <p>Currently seeking co-op / internship opportunities where I can contribute to meaningful engineering challenges.</p>
      <div class="about-highlights">
        <div class="highlight-item" data-anim="fade-left" data-delay="100"><div class="highlight-icon">🔌</div><div><h4>Hardware &amp; Firmware</h4><p>PCB design in EAGLE, AutoCAD, Arduino/C firmware, Tinkercad simulation</p></div></div>
        <div class="highlight-item" data-anim="fade-left" data-delay="200"><div class="highlight-icon">💻</div><div><h4>Software &amp; Full-Stack</h4><p>React, Node.js, Flask, FastAPI, JavaFX — production-ready codebases</p></div></div>
        <div class="highlight-item" data-anim="fade-left" data-delay="300"><div class="highlight-icon">🤖</div><div><h4>Design &amp; Automation</h4><p>AutoCAD, schematic &amp; PCB design, Python automation, CNC G-code translators</p></div></div>
      </div>
    </div>
    <div class="about-card shimmer" data-anim="fade-right">
      <div class="about-card-header">🎓 Education</div>
      <div class="edu-item">
        <strong>Western University</strong>
        <span>B.Sc. Electrical &amp; Biomedical Engineering</span>
        <span style="color:var(--muted);font-size:.8rem;">Sept 2023 – April 2028 · London, ON</span>
      </div>
      <div>
        <div style="font-size:.85rem;font-weight:600;margin-bottom:.6rem;">Relevant Coursework</div>
        <div class="course-tags">
          <span class="tag">Digital Logic Systems</span>
          <span class="tag">Circuits &amp; Systems</span>
          <span class="tag">Control Systems</span>
          <span class="tag">Intro to Electronics</span>
          <span class="tag teal">Biomedical Engineering</span>
          <span class="tag teal">Intro to Computer Science</span>
          <span class="tag teal">Statistics</span>
        </div>
      </div>
      <div style="margin-top:.5rem;">
        <div style="font-size:.85rem;font-weight:600;margin-bottom:.6rem;">📍 Location</div>
        <span style="color:var(--muted);font-size:.875rem;">Mississauga / London, Ontario</span>
      </div>
    </div>
  </div>
</section>

<!-- ═══════ SKILLS ═══════ -->
<div class="stripe" id="skills" style="background:linear-gradient(180deg,transparent,rgba(124,106,247,0.05),transparent);">
  <div class="stripe-inner">
    <div class="section-label">Technical Skills</div>
    <h2 class="section-title" data-anim="fade-up">My Toolkit</h2>
    <p class="section-desc" data-anim="fade-up" data-delay="100">Languages, frameworks, and tools I work with across hardware and software.</p>
    <div class="skills-grid">
      <div class="skill-card shimmer" data-anim="flip-up" data-delay="0">
        <div class="skill-card-header"><div class="skill-icon">🖥️</div><h3>Languages</h3></div>
        <div class="skill-list">
          <span class="skill-pill">Python</span><span class="skill-pill">Java</span>
          <span class="skill-pill">C / C++</span><span class="skill-pill">JavaScript</span>
          <span class="skill-pill">HTML / CSS</span><span class="skill-pill">Arduino (C)</span>
        </div>
      </div>
      <div class="skill-card shimmer" data-anim="flip-up" data-delay="100">
        <div class="skill-card-header"><div class="skill-icon">⚛️</div><h3>Frameworks &amp; Libraries</h3></div>
        <div class="skill-list">
          <span class="skill-pill">React</span><span class="skill-pill">Node.js</span>
          <span class="skill-pill">Flask</span><span class="skill-pill">FastAPI</span>
          <span class="skill-pill">Material-UI</span><span class="skill-pill">JUnit</span>
          <span class="skill-pill">JavaFX</span><span class="skill-pill">WordPress</span>
        </div>
      </div>
      <div class="skill-card shimmer" data-anim="flip-up" data-delay="200">
        <div class="skill-card-header"><div class="skill-icon">🛠️</div><h3>Developer Tools</h3></div>
        <div class="skill-list">
          <span class="skill-pill">Git</span><span class="skill-pill">Docker</span>
          <span class="skill-pill">Google Cloud</span><span class="skill-pill">VS Code</span>
          <span class="skill-pill">IntelliJ</span><span class="skill-pill">Eclipse</span>
        </div>
      </div>
      <div class="skill-card shimmer" data-anim="flip-up" data-delay="300">
        <div class="skill-card-header"><div class="skill-icon">🔧</div><h3>Hardware &amp; EE</h3></div>
        <div class="skill-list">
          <span class="skill-pill">AutoCAD</span><span class="skill-pill">PCB Design (EAGLE)</span><span class="skill-pill">Schematic Design</span><span class="skill-pill">Tinkercad</span>
          <span class="skill-pill">Arduino Uno</span><span class="skill-pill">RTC Modules</span>
          <span class="skill-pill">Force Sensors</span><span class="skill-pill">LCD Displays</span>
          <span class="skill-pill">IoT Systems</span>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ═══════ PROJECTS ═══════ -->
<section id="projects">
  <div class="section-label">Projects</div>
  <h2 class="section-title" data-anim="fade-up">Things I've Built</h2>
  <p class="section-desc" data-anim="fade-up" data-delay="100">A mix of hardware, firmware, and software projects — each tackling a real problem.</p>
  <div class="projects-grid">

    <div class="project-card shimmer" data-anim="zoom-in" data-delay="0">
      <div class="project-img-placeholder p1"><span>💊</span></div>
      <div class="project-body">
        <div class="project-meta"><span class="project-type hw">⚡ Hardware + Firmware</span><span class="project-date">Sep – Dec 2024</span></div>
        <h3>DoseSense — Smart Pill Adherence</h3>
        <ul class="project-bullets">
          <li>Low-cost <strong>$35 IoT</strong> pill tracker using Arduino Uno, RTC, force sensing &amp; LCD</li>
          <li>Designed a <strong>2-layer PCB</strong> and full schematic in Autodesk EAGLE</li>
          <li>Validated circuits via Tinkercad, wrote modular C firmware</li>
          <li>Achieved <strong>100% event detection accuracy</strong></li>
        </ul>
        <div class="project-tech">
          <span class="tech-badge">Arduino C</span><span class="tech-badge">EAGLE PCB</span>
          <span class="tech-badge">Tinkercad</span><span class="tech-badge">RTC Module</span>
          <span class="tech-badge">Force Sensor</span><span class="tech-badge">IoT</span>
        </div>
      </div>
    </div>

    <div class="project-card shimmer" data-anim="zoom-in" data-delay="120">
      <div class="project-img-placeholder p2"><span>⚙️</span></div>
      <div class="project-body">
        <div class="project-meta"><span class="project-type">🐍 Python / Automation</span><span class="project-date">Jan – Apr 2025</span></div>
        <h3>CNC G-code Translator</h3>
        <ul class="project-bullets">
          <li>Python tool automating compatibility for <strong>100+ machining programs</strong></li>
          <li>Parsing engine reformatted <strong>1,000+ feedrate values</strong> with 100% accuracy</li>
          <li>Custom GUI reduced manual operator edits by <strong>80%</strong></li>
          <li><strong>95% reduction</strong> in manual programming time</li>
        </ul>
        <div class="project-tech">
          <span class="tech-badge">Python</span><span class="tech-badge">Tkinter GUI</span>
          <span class="tech-badge">Parsing Engine</span><span class="tech-badge">CNC / G-code</span>
        </div>
      </div>
    </div>

    <div class="project-card shimmer" data-anim="zoom-in" data-delay="240">
      <div class="project-img-placeholder p3"><span>🚦</span></div>
      <div class="project-body">
        <div class="project-meta"><span class="project-type">☕ Java / Game Dev</span><span class="project-date">Oct 2023 – Feb 2024</span></div>
        <h3>Traffic Simulator Game</h3>
        <ul class="project-bullets">
          <li>JavaFX simulation with dynamic signal control &amp; collision detection</li>
          <li>Custom <strong>Java physics engine</strong> for realistic traffic flow</li>
          <li>Interactive Java quiz modules embedded in gameplay</li>
          <li>Quiz accuracy boosted from <strong>55% → 85%</strong>, +40% engagement</li>
        </ul>
        <div class="project-tech">
          <span class="tech-badge">Java</span><span class="tech-badge">JavaFX</span>
          <span class="tech-badge">Physics Engine</span><span class="tech-badge">Event System</span>
        </div>
      </div>
    </div>

  </div>
</section>

<!-- ═══════ EXPERIENCE ═══════ -->
<div class="stripe" id="experience" style="background:linear-gradient(180deg,transparent,rgba(94,234,212,0.04),transparent);">
  <div class="stripe-inner">
    <div class="section-label">Experience</div>
    <h2 class="section-title" data-anim="fade-up">Where I've Worked</h2>
    <p class="section-desc" data-anim="fade-up" data-delay="100">Real-world roles across software engineering, education, and community service.</p>
    <div class="timeline">
      <div class="timeline-item" data-anim="fade-left" data-delay="0">
        <div class="timeline-date">Jan – Apr 2025</div>
        <div class="timeline-dot"></div>
        <div class="timeline-content">
          <h3>Software Engineer</h3>
          <div class="company">Lake Integration Inc. · Mississauga, ON</div>
          <ul>
            <li>Developed Python CNC G-code translator automating 100+ machining programs</li>
            <li>Built intelligent parsing engine; 100% reformatting accuracy on 1,000+ values</li>
            <li>95% reduction in manual programming time; zero formatting defects</li>
          </ul>
        </div>
      </div>
      <div class="timeline-item" data-anim="fade-left" data-delay="150">
        <div class="timeline-date">Sep – Dec 2024</div>
        <div class="timeline-dot"></div>
        <div class="timeline-content">
          <h3>Math &amp; Engineering Tutor</h3>
          <div class="company">Western University · London, ON</div>
          <ul>
            <li>Tutored 15+ first-year students in Calculus and Advanced Functions</li>
            <li>Developed modular problem-solving frameworks</li>
            <li>Improved student course performance by 25–40% on average</li>
          </ul>
        </div>
      </div>
      <div class="timeline-item" data-anim="fade-left" data-delay="300">
        <div class="timeline-date">Jun – Aug 2025</div>
        <div class="timeline-dot"></div>
        <div class="timeline-content">
          <h3>Front Desk &amp; Client Support</h3>
          <div class="company">Seva Food Bank · Mississauga, ON</div>
          <ul>
            <li>Managed client intake and scheduling for 200+ clients</li>
            <li>Improved service delivery speed and accuracy by up to 30%</li>
            <li>Strengthened volunteer coordination and professional communication</li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ═══════ RECOMMENDATIONS ═══════ -->
<section id="recommendations">
  <div class="section-label">Recommendations</div>
  <h2 class="section-title" data-anim="fade-up">What People Say</h2>
  <p class="section-desc" data-anim="fade-up" data-delay="100">Kind words from the people I've had the pleasure of working with.</p>
  <div class="rec-grid">
    <div class="rec-card shimmer" data-anim="fade-left" data-delay="0">
      <p class="rec-quote">"The GUI interface was excellent — his user interface satisfied the requirements in a straight-forward intuitive format. <strong>The design was entirely his creation and was very well received by the end users.</strong> Vaibhav is a <strong>self-starter capable of task completion with minimal supervision.</strong>"</p>
      <div class="rec-author">
        <div class="rec-avatar">LE</div>
        <div class="rec-info"><strong>Louis Eckert</strong><span>Owner · Lake Integration Inc.</span></div>
        <div class="rec-stars"><span>★</span><span>★</span><span>★</span><span>★</span><span>★</span></div>
      </div>
    </div>
    <div class="rec-card shimmer" data-anim="fade-right" data-delay="150" style="background:linear-gradient(135deg,rgba(94,234,212,0.04),var(--card));border-color:rgba(94,234,212,0.2);">
      <p class="rec-quote">"Beyond the technical excellence, <strong>it was a pleasure to work with Vaibhav.</strong> His prompt responses were at all times <strong>friendly, courteous and professional.</strong> We have subsequently re-engaged with Vaibhav to add extra features — I have no doubt he will bring these talents to whatever future endeavour he engages."</p>
      <div class="rec-author">
        <div class="rec-avatar" style="background:linear-gradient(135deg,var(--accent2),#38bdf8);">LE</div>
        <div class="rec-info"><strong>Louis Eckert</strong><span>Owner · Lake Integration Inc. · Jan 2026</span></div>
        <div class="rec-stars"><span>★</span><span>★</span><span>★</span><span>★</span><span>★</span></div>
      </div>
    </div>
  </div>
</section>


<!-- ═══════ CONTACT ═══════ -->
<section id="contact">
  <div class="section-label">Contact</div>
  <div class="contact-wrapper" data-anim="zoom-in">
    <div class="contact-left">
      <h2>Let's build something <span style="color:var(--accent)">great</span> together</h2>
      <p>I'm actively looking for co-op, internship, or part-time opportunities in software, hardware, or biomedical engineering. Feel free to reach out!</p>
    </div>
    <div class="contact-links">
      <a href="mailto:vaibhavgambhir@hotmail.com" class="contact-link" data-anim="fade-right" data-delay="0">
        <div class="contact-link-icon">📧</div>
        <div class="contact-link-text"><strong>Email</strong><span>vaibhavgambhir@hotmail.com</span></div>
      </a>
      <a href="tel:4169096629" class="contact-link" data-anim="fade-right" data-delay="100">
        <div class="contact-link-icon">📞</div>
        <div class="contact-link-text"><strong>Phone</strong><span>416-909-6629</span></div>
      </a>
      <a href="https://linkedin.com/in/vaibhavg11" target="_blank" class="contact-link" data-anim="fade-right" data-delay="200">
        <div class="contact-link-icon">💼</div>
        <div class="contact-link-text"><strong>LinkedIn</strong><span>linkedin.com/in/vaibhavg11</span></div>
      </a>
    </div>
  </div>
</section>

<footer>
  <p>Built with ❤️ by <span>Vaibhav Gambhir</span> · Electrical &amp; Biomedical Engineering @ Western University</p>
</footer>

<script>
/* ══════════════════════════════════════════
   1. SCROLL PROGRESS BAR
══════════════════════════════════════════ */
const progress = document.getElementById('progress');
window.addEventListener('scroll', () => {
  const pct = window.scrollY / (document.body.scrollHeight - window.innerHeight) * 100;
  progress.style.width = pct + '%';
});

/* ══════════════════════════════════════════
   2. NAV SHADOW ON SCROLL
══════════════════════════════════════════ */
const topnav = document.getElementById('topnav');
window.addEventListener('scroll', () => {
  topnav.classList.toggle('scrolled', window.scrollY > 50);
});

/* ══════════════════════════════════════════
   3. CURSOR GLOW
══════════════════════════════════════════ */
const glow = document.getElementById('cursorGlow');
document.addEventListener('mousemove', e => {
  glow.style.left = e.clientX + 'px';
  glow.style.top  = e.clientY + 'px';
});

/* ══════════════════════════════════════════
   4. PARTICLES BACKGROUND
══════════════════════════════════════════ */
(function() {
  const canvas = document.getElementById('particles');
  const ctx = canvas.getContext('2d');
  let W, H, dots = [];
  const COUNT = 55;

  function resize() {
    W = canvas.width  = window.innerWidth;
    H = canvas.height = window.innerHeight;
  }
  resize();
  window.addEventListener('resize', resize);

  for (let i = 0; i < COUNT; i++) {
    dots.push({
      x: Math.random() * window.innerWidth,
      y: Math.random() * window.innerHeight,
      r: Math.random() * 1.5 + .5,
      vx: (Math.random() - .5) * .3,
      vy: (Math.random() - .5) * .3,
      a: Math.random() * .5 + .1
    });
  }

  function draw() {
    ctx.clearRect(0, 0, W, H);
    dots.forEach(d => {
      d.x += d.vx; d.y += d.vy;
      if (d.x < 0) d.x = W; if (d.x > W) d.x = 0;
      if (d.y < 0) d.y = H; if (d.y > H) d.y = 0;
      ctx.beginPath();
      ctx.arc(d.x, d.y, d.r, 0, Math.PI * 2);
      ctx.fillStyle = `rgba(124,106,247,${d.a})`;
      ctx.fill();
    });
    // connect nearby dots
    for (let i = 0; i < dots.length; i++) {
      for (let j = i + 1; j < dots.length; j++) {
        const dx = dots[i].x - dots[j].x, dy = dots[i].y - dots[j].y;
        const dist = Math.sqrt(dx*dx + dy*dy);
        if (dist < 120) {
          ctx.beginPath();
          ctx.moveTo(dots[i].x, dots[i].y);
          ctx.lineTo(dots[j].x, dots[j].y);
          ctx.strokeStyle = `rgba(124,106,247,${(1 - dist/120) * 0.12})`;
          ctx.lineWidth = .8;
          ctx.stroke();
        }
      }
    }
    requestAnimationFrame(draw);
  }
  draw();
})();

/* ══════════════════════════════════════════
   5. SCROLL-TRIGGERED ANIMATIONS
══════════════════════════════════════════ */
const animEls = document.querySelectorAll('[data-anim]');
const animObs = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (!entry.isIntersecting) return;
    const el = entry.target;
    const delay = parseInt(el.dataset.delay || 0);
    const dur = 650;
    el.style.transition = `opacity ${dur}ms cubic-bezier(.22,1,.36,1) ${delay}ms, transform ${dur}ms cubic-bezier(.22,1,.36,1) ${delay}ms`;
    requestAnimationFrame(() => el.classList.add('anim-in'));
    animObs.unobserve(el);
  });
}, { threshold: 0.12 });
animEls.forEach(el => animObs.observe(el));

/* ══════════════════════════════════════════
   6. COUNTER ANIMATION (hero stats)
══════════════════════════════════════════ */
function animateCount(el) {
  const target = parseInt(el.dataset.count);
  const suffix = el.dataset.suffix || '';
  const dur = 1800;
  const start = performance.now();
  function step(now) {
    const p = Math.min((now - start) / dur, 1);
    const ease = 1 - Math.pow(1 - p, 4);
    el.textContent = Math.round(ease * target) + suffix;
    if (p < 1) requestAnimationFrame(step);
  }
  requestAnimationFrame(step);
}
const counterObs = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (e.isIntersecting) { animateCount(e.target); counterObs.unobserve(e.target); }
  });
}, { threshold: .5 });
document.querySelectorAll('[data-count]').forEach(el => counterObs.observe(el));

/* ══════════════════════════════════════════
   7. ACTIVE TOC ON SCROLL
══════════════════════════════════════════ */
const sections = ['hero','about','skills','projects','experience','recommendations','contact'];
const tocLinks = document.querySelectorAll('.toc-link');
const secObs = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      const id = entry.target.id;
      tocLinks.forEach(l => l.classList.toggle('active', l.dataset.section === id));
    }
  });
}, { threshold: .3 });
sections.forEach(id => { const el = document.getElementById(id); if (el) secObs.observe(el); });

tocLinks.forEach(link => {
  link.addEventListener('click', e => {
    e.preventDefault();
    const t = document.querySelector(link.getAttribute('href'));
    if (t) t.scrollIntoView({ behavior:'smooth', block:'start' });
  });
});

/* ══════════════════════════════════════════
   8. SKILL PILL STAGGER on card hover
══════════════════════════════════════════ */
document.querySelectorAll('.skill-card').forEach(card => {
  const pills = card.querySelectorAll('.skill-pill');
  card.addEventListener('mouseenter', () => {
    pills.forEach((p, i) => {
      p.style.transition = `transform .3s ease ${i * 40}ms, border-color .2s, color .2s`;
      p.style.transform = 'translateY(-2px)';
    });
  });
  card.addEventListener('mouseleave', () => {
    pills.forEach(p => { p.style.transform = ''; });
  });
});

/* ── OPEN RESUME IN NEW TAB ── */
function openResume() {
  const b64 = 
  const byteChars = atob(b64);
  const byteNums = new Array(byteChars.length);
  for (let i = 0; i < byteChars.length; i++) byteNums[i] = byteChars.charCodeAt(i);
  const blob = new Blob([new Uint8Array(byteNums)], { type: 'application/pdf' });
  const url = URL.createObjectURL(blob);
  window.open(url, '_blank');
}
