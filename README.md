<!DOCTYPE html>
<html lang="es-MX">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Montacargas TJ-Pros | Renta, Venta, Compra y Reparación de Montacargas en Tijuana</title>
<meta name="description" content="Montacargas TJ-Pros: renta, venta, compra y reparación de montacargas en Tijuana. Atención directa por WhatsApp.">
<link rel="icon" href="assets/logo.png">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Saira+Condensed:ital,wght@0,600;0,700;0,800;0,900;1,800;1,900&family=Barlow:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
  :root{
    --bg: #101317;
    --bg-alt: #171b20;
    --bg-alt2: #1c2127;
    --steel-1: #c7cacd;
    --steel-2: #aeb2b6;
    --steel-3: #9a9ea3;
    --charcoal: #3a3d41;
    --charcoal-dark: #23262a;
    --blue-1: #7db1ec;
    --blue-2: #2b62b5;
    --blue-3: #143c7e;
    --gold-1: #f3d98a;
    --gold-2: #d9a63c;
    --gold-3: #a87a1e;
    --text: #eef1f4;
    --text-dim: #9aa4ad;
    --text-dim2: #737d86;
    --line: rgba(238,241,244,0.09);
    --container: 1200px;
    --nav-h: 76px;
  }
  *,*::before,*::after{ box-sizing:border-box; }
  html{ scroll-behavior:smooth; }
  body{
    margin:0;
    background:var(--bg);
    color:var(--text);
    font-family:'Barlow', sans-serif;
    font-size:16px;
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
    overflow-x:hidden;
  }
  img{ max-width:100%; display:block; }
  a{ color:inherit; text-decoration:none; }
  ul{ list-style:none; margin:0; padding:0; }
  h1,h2,h3,h4{ margin:0; font-family:'Saira Condensed', sans-serif; font-weight:900; text-transform:uppercase; letter-spacing:.01em; }
  p{ margin:0; }
  button{ font-family:inherit; cursor:pointer; }
  ::selection{ background:var(--gold-2); color:#1a1a1a; }

  ::-webkit-scrollbar{ width:11px; }
  ::-webkit-scrollbar-track{ background:var(--bg); }
  ::-webkit-scrollbar-thumb{ background:linear-gradient(180deg, var(--blue-2), var(--gold-3)); border-radius:6px; border:2px solid var(--bg); }

  .container{ max-width:var(--container); margin:0 auto; padding:0 28px; }

  .eyebrow{
    display:inline-flex; align-items:center; gap:10px;
    font-family:'Saira Condensed', sans-serif; font-weight:700; text-transform:uppercase;
    letter-spacing:.22em; font-size:13px; color:var(--gold-2);
  }
  .eyebrow::before{ content:''; width:26px; height:2px; background:var(--gold-2); display:block; }

  .section-title{
    font-size:clamp(32px, 4.4vw, 54px);
    line-height:1.02;
    margin:14px 0 18px;
    color:var(--text);
  }
  .section-title .accent{
    background:linear-gradient(180deg, var(--blue-1) 0%, var(--blue-2) 55%, var(--blue-3) 100%);
    -webkit-background-clip:text; background-clip:text; color:transparent;
  }
  .section-lede{
    max-width:640px; color:var(--text-dim); font-size:17px; font-weight:400;
  }
  .section{ position:relative; padding:110px 0; }
  .section--tight{ padding:90px 0; }
  .section--alt{ background:var(--bg-alt); }
  .divider{
    height:10px; width:100%;
    background:repeating-linear-gradient(-45deg, var(--gold-3) 0 14px, transparent 14px 28px);
    opacity:.14;
  }

  /* ---------- BUTTONS ---------- */
  .btn{
    display:inline-flex; align-items:center; gap:10px;
    padding:15px 30px; border-radius:3px; font-family:'Saira Condensed', sans-serif;
    font-weight:800; font-size:16px; text-transform:uppercase; letter-spacing:.06em;
    border:2px solid transparent; transition:transform .25s ease, box-shadow .25s ease, background .25s ease, border-color .25s ease, color .25s ease;
    white-space:nowrap;
  }
  .btn svg{ width:19px; height:19px; flex-shrink:0; }
  .btn--gold{
    background:linear-gradient(135deg, var(--gold-1), var(--gold-2) 55%, var(--gold-3));
    color:#241a06; box-shadow:0 10px 26px -8px rgba(217,166,60,.55);
  }
  .btn--gold:hover{ transform:translateY(-3px); box-shadow:0 16px 30px -8px rgba(217,166,60,.7); }
  .btn--outline{
    background:transparent; border-color:rgba(238,241,244,.35); color:var(--text);
  }
  .btn--outline:hover{ border-color:var(--text); background:rgba(238,241,244,.06); transform:translateY(-3px); }
  .btn--block{ width:100%; justify-content:center; }
  .btn--sm{ padding:11px 20px; font-size:14px; }

  /* ---------- NAV ---------- */
  .nav{
    position:fixed; top:0; left:0; width:100%; height:var(--nav-h); z-index:1000;
    display:flex; align-items:center;
    background:rgba(16,19,23,.72); backdrop-filter:blur(14px); -webkit-backdrop-filter:blur(14px);
    border-bottom:1px solid var(--line);
    transition:background .3s ease, box-shadow .3s ease;
  }
  .nav.is-scrolled{ background:rgba(16,19,23,.94); box-shadow:0 8px 24px rgba(0,0,0,.35); }
  .nav .container{ display:flex; align-items:center; justify-content:space-between; height:100%; }
  .nav-brand{ display:flex; align-items:center; gap:12px; }
  .nav-brand img{ height:40px; width:auto; border-radius:4px; }
  .nav-brand-text{ font-family:'Saira Condensed', sans-serif; font-weight:800; font-size:16px; letter-spacing:.03em; line-height:1.1; text-transform:uppercase; white-space:nowrap; }
  .nav-brand-text span{ display:block; font-size:11px; font-weight:600; letter-spacing:.18em; color:var(--gold-2); }
  .nav-cta{ flex-shrink:0; }
  .nav .container{ max-width:1320px; }
  .nav-links{ display:flex; align-items:center; gap:22px; }
  .nav-links a{
    font-family:'Saira Condensed', sans-serif; font-weight:700; font-size:13.5px; letter-spacing:.02em;
    text-transform:uppercase; color:var(--text-dim); transition:color .2s ease; position:relative; padding:6px 0;
    white-space:nowrap;
  }
  .nav-links a::after{ content:''; position:absolute; left:0; bottom:0; height:2px; width:0; background:var(--gold-2); transition:width .25s ease; }
  .nav-links a:hover{ color:var(--text); }
  .nav-links a:hover::after{ width:100%; }
  .nav-cta{ display:flex; align-items:center; gap:18px; }
  .nav-burger{ display:none; width:26px; height:20px; position:relative; background:none; border:0; }
  .nav-burger span{ position:absolute; left:0; width:100%; height:2px; background:var(--text); transition:all .3s ease; }
  .nav-burger span:nth-child(1){ top:0; }
  .nav-burger span:nth-child(2){ top:9px; }
  .nav-burger span:nth-child(3){ top:18px; }
  .nav-burger.is-open span:nth-child(1){ transform:translateY(9px) rotate(45deg); }
  .nav-burger.is-open span:nth-child(2){ opacity:0; }
  .nav-burger.is-open span:nth-child(3){ transform:translateY(-9px) rotate(-45deg); }

  .mobile-menu{
    position:fixed; inset:var(--nav-h) 0 0 0; background:rgba(12,14,17,.98); z-index:999;
    display:flex; flex-direction:column; align-items:center; justify-content:center; gap:26px;
    transform:translateY(-12px); opacity:0; pointer-events:none; transition:opacity .3s ease, transform .3s ease;
  }
  .mobile-menu.is-open{ opacity:1; transform:translateY(0); pointer-events:auto; }
  .mobile-menu a{ font-family:'Saira Condensed', sans-serif; font-weight:800; font-size:26px; text-transform:uppercase; color:var(--text); }

  /* ---------- ENCABEZADO (brand panel) ---------- */
  .encabezado{
    margin-top:var(--nav-h);
    width:100%; min-height:440px;
    background:linear-gradient(180deg, var(--steel-1) 0%, var(--steel-2) 55%, var(--steel-3) 100%);
    display:flex; align-items:center; justify-content:center;
    padding:56px 24px 60px; overflow:hidden; position:relative;
  }
  .encabezado::before{
    content:''; position:absolute; inset:0; opacity:.5; pointer-events:none;
    background:repeating-linear-gradient(115deg, rgba(58,61,65,.05) 0 2px, transparent 2px 34px);
  }
  .encabezado-inner{ display:flex; flex-direction:column; align-items:center; max-width:720px; width:100%; position:relative; }
  .encabezado-truck{
    position:relative; width:min(420px, 78vw); display:flex; justify-content:center;
    animation:forkliftIn 1.1s .3s cubic-bezier(.22,1,.36,1) both;
  }
  .encabezado-truck img{ width:100%; height:auto; filter:drop-shadow(0 14px 22px rgba(0,0,0,.30)); }
  .encabezado-lines{ position:absolute; right:-6%; bottom:10%; display:flex; flex-direction:column; gap:9px; align-items:flex-end; }
  .encabezado-lines i{ display:block; height:6px; border-radius:4px; background:var(--charcoal); transform-origin:right; animation:lineIn .5s 1.5s ease-out both; }
  .encabezado-lines i:nth-child(1){ width:92px; }
  .encabezado-lines i:nth-child(2){ width:64px; animation-delay:1.65s; }
  .encabezado-word{
    margin-top:-6px; border:3px solid var(--charcoal); padding:14px 36px 20px; display:flex; flex-direction:column;
    align-items:center; background:rgba(255,255,255,.08); animation:boxIn .5s .1s ease-out both;
  }
  .encabezado-word .l1{
    font-size:clamp(40px, 7.4vw, 76px); font-weight:900; line-height:.9; letter-spacing:.01em;
    background:linear-gradient(180deg, var(--blue-1) 0%, var(--blue-2) 50%, var(--blue-3) 100%);
    -webkit-background-clip:text; background-clip:text; color:transparent;
    animation:slideInLeft .8s .2s cubic-bezier(.22,1,.36,1) both;
  }
  .encabezado-word .l2{
    align-self:flex-end; margin-top:2px; font-size:clamp(22px, 3.6vw, 36px); font-weight:800; font-style:italic;
    letter-spacing:.06em; background:linear-gradient(180deg, var(--gold-1) 0%, var(--gold-2) 55%, var(--gold-3) 100%);
    -webkit-background-clip:text; background-clip:text; color:transparent;
    animation:slideInLeft .8s .42s cubic-bezier(.22,1,.36,1) both;
  }
  .encabezado-tag{
    margin-top:22px; font-family:'Saira Condensed',sans-serif; font-weight:700; letter-spacing:.14em; font-size:13.5px;
    text-transform:uppercase; color:var(--charcoal-dark); opacity:0; animation:boxIn .6s 1.9s ease-out both;
  }

  @keyframes slideInLeft{ from{ opacity:0; transform:translateX(-120px);} to{ opacity:1; transform:translateX(0);} }
  @keyframes forkliftIn{ from{ opacity:0; transform:translateX(-70vw);} 12%{ opacity:1;} to{ opacity:1; transform:translateX(0);} }
  @keyframes boxIn{ from{ opacity:0;} to{ opacity:1;} }
  @keyframes lineIn{ from{ opacity:0; transform:scaleX(0);} to{ opacity:1; transform:scaleX(1);} }

  /* ---------- HERO ---------- */
  .hero{
    position:relative; min-height:100vh; display:flex; align-items:center; overflow:hidden;
    background:linear-gradient(135deg, #0b0d10 0%, #12161c 55%, #0b0d10 100%);
  }
  .hero::before{
    content:''; position:absolute; inset:0; opacity:.35; pointer-events:none; z-index:0;
    background:repeating-linear-gradient(115deg, rgba(255,255,255,.025) 0 2px, transparent 2px 46px);
  }
  .hero-glow{
    position:absolute; right:-8%; top:8%; width:58%; height:80%; z-index:0; pointer-events:none;
    background:radial-gradient(ellipse at center, rgba(217,166,60,.16) 0%, rgba(43,98,181,.12) 45%, transparent 72%);
    filter:blur(60px);
  }
  .hero-photo{
    position:absolute; right:-3%; bottom:0; width:52%; max-width:740px; z-index:1; will-change:transform;
    -webkit-mask-image:radial-gradient(ellipse 68% 82% at 52% 48%, black 55%, transparent 90%);
    mask-image:radial-gradient(ellipse 68% 82% at 52% 48%, black 55%, transparent 90%);
  }
  .hero-photo img{ width:100%; height:auto; display:block; filter:drop-shadow(0 25px 35px rgba(0,0,0,.5)) saturate(1.05); }
  .hero-scrim{
    position:absolute; inset:0; z-index:1; pointer-events:none;
    background:linear-gradient(90deg, rgba(9,10,12,.94) 0%, rgba(9,10,12,.7) 38%, rgba(9,10,12,.15) 62%, transparent 78%);
  }
  .hero-content{ position:relative; z-index:2; max-width:800px; padding:120px 28px 90px; }
  .hero-content .eyebrow{ color:var(--gold-1); }
  .hero-title{
    font-size:clamp(38px, 6.6vw, 84px); line-height:.98; margin:18px 0 22px;
    text-shadow:0 6px 30px rgba(0,0,0,.4);
  }
  .hero-title .accent{
    background:linear-gradient(180deg, var(--blue-1) 0%, var(--blue-2) 55%, var(--blue-3) 100%);
    -webkit-background-clip:text; background-clip:text; color:transparent;
  }
  .hero-sub{ font-size:19px; color:#dfe4e9; max-width:560px; margin-bottom:38px; font-weight:400; }
  .hero-ctas{ display:flex; gap:18px; flex-wrap:wrap; }
  .hero-scroll{
    position:absolute; left:50%; bottom:34px; transform:translateX(-50%); z-index:2;
    display:flex; flex-direction:column; align-items:center; gap:8px; color:var(--text-dim);
    font-family:'Saira Condensed', sans-serif; letter-spacing:.2em; font-size:11px; text-transform:uppercase;
  }
  .hero-scroll .mouse{ width:22px; height:36px; border:2px solid rgba(238,241,244,.5); border-radius:14px; position:relative; }
  .hero-scroll .mouse i{ position:absolute; top:6px; left:50%; width:3px; height:7px; background:var(--gold-2); border-radius:2px; transform:translateX(-50%); animation:scrollDot 1.6s ease infinite; }
  @keyframes scrollDot{ 0%{ opacity:1; top:6px;} 70%{ opacity:0; top:20px;} 100%{ opacity:0; top:6px;} }

  /* ---------- REVEAL ---------- */
  .reveal{ opacity:0; transform:translateY(38px); transition:opacity .8s cubic-bezier(.22,1,.36,1), transform .8s cubic-bezier(.22,1,.36,1); }
  .reveal.is-visible{ opacity:1; transform:translateY(0); }
  .reveal-scale{ opacity:0; transform:scale(.92); transition:opacity .7s ease, transform .7s cubic-bezier(.22,1,.36,1); }
  .reveal-scale.is-visible{ opacity:1; transform:scale(1); }
  .stagger .reveal:nth-child(1){ transition-delay:.05s; }
  .stagger .reveal:nth-child(2){ transition-delay:.16s; }
  .stagger .reveal:nth-child(3){ transition-delay:.27s; }
  .stagger .reveal:nth-child(4){ transition-delay:.38s; }
  .stagger .reveal:nth-child(5){ transition-delay:.49s; }
  .stagger .reveal:nth-child(6){ transition-delay:.6s; }

  /* ---------- SOBRE NOSOTROS ---------- */
  .about-grid{ display:grid; grid-template-columns:1fr 1fr; gap:70px; align-items:start; margin-top:50px; }
  .about-text p{ color:var(--text-dim); font-size:17px; margin-bottom:18px; }
  .about-text p:last-child{ margin-bottom:0; }
  .pillars{ display:grid; grid-template-columns:1fr 1fr; gap:18px; }
  .pillar-card{
    background:var(--bg-alt2); border:1px solid var(--line); border-radius:6px; padding:26px 22px;
    transition:transform .3s ease, border-color .3s ease, background .3s ease;
  }
  .pillar-card:hover{ transform:translateY(-6px); border-color:var(--gold-3); background:#20252c; }
  .pillar-icon{
    width:46px; height:46px; border-radius:8px; display:flex; align-items:center; justify-content:center;
    background:linear-gradient(135deg, var(--blue-2), var(--blue-3)); margin-bottom:16px;
  }
  .pillar-icon svg{ width:24px; height:24px; color:var(--gold-1); }
  .pillar-card h4{ font-size:19px; margin-bottom:8px; letter-spacing:.01em; }
  .pillar-card p{ color:var(--text-dim2); font-size:14.5px; margin-bottom:14px; }
  .pillar-card a{ font-family:'Saira Condensed',sans-serif; font-weight:700; font-size:13px; letter-spacing:.08em; text-transform:uppercase; color:var(--gold-2); }
  .pillar-card a:hover{ color:var(--gold-1); }

  /* ---------- SERVICIOS: RENTA Y VENTA ---------- */
  .split{ display:grid; grid-template-columns:1.1fr 1fr; gap:60px; align-items:center; margin-top:56px; }
  .feature-cols{ display:grid; grid-template-columns:1fr 1fr; gap:26px; }
  .feature-col{ background:var(--bg-alt2); border:1px solid var(--line); border-radius:8px; padding:28px 24px; }
  .feature-col h5{
    font-family:'Saira Condensed', sans-serif; text-transform:uppercase; font-weight:800; font-size:20px;
    letter-spacing:.02em; margin-bottom:16px; display:flex; align-items:center; gap:10px;
  }
  .feature-col h5 .dot{ width:8px; height:8px; border-radius:50%; background:var(--gold-2); }
  .feature-col ul li{ position:relative; padding-left:22px; margin-bottom:12px; color:var(--text-dim); font-size:15px; }
  .feature-col ul li::before{ content:'—'; position:absolute; left:0; color:var(--gold-2); }
  .feature-col ul li:last-child{ margin-bottom:0; }
  .side-card{
    position:relative; border-radius:10px; overflow:hidden; border:1px solid var(--line); min-height:420px;
    background:linear-gradient(160deg, var(--bg-alt2), var(--bg-alt));
    display:flex; align-items:flex-end; padding:30px;
  }
  .side-card img{ position:absolute; inset:0; width:100%; height:100%; object-fit:cover; opacity:.5; }
  .side-card::after{ content:''; position:absolute; inset:0; background:linear-gradient(180deg, transparent 20%, rgba(9,11,13,.92) 100%); }
  .side-card-content{ position:relative; z-index:1; }
  .side-card-content .eyebrow{ color:var(--gold-1); }
  .side-card-content h4{ font-size:26px; margin:10px 0 12px; }
  .side-card-content p{ color:#d7dbe0; font-size:14.5px; margin-bottom:16px; }

  /* ---------- COMPRA / REPARACION (form sections) ---------- */
  .form-section{ display:grid; grid-template-columns:.85fr 1.15fr; gap:64px; align-items:start; margin-top:52px; }
  .form-section.is-reversed{ grid-template-columns:1.15fr .85fr; }
  .form-section.is-reversed .form-info{ order:2; }
  .form-info ul{ margin-top:22px; }
  .form-info li{ display:flex; gap:12px; align-items:flex-start; margin-bottom:16px; color:var(--text-dim); font-size:15px; }
  .form-info li svg{ width:20px; height:20px; flex-shrink:0; color:var(--gold-2); margin-top:2px; }
  .form-card{
    background:var(--bg-alt2); border:1px solid var(--line); border-radius:10px; padding:38px;
  }
  .form-row{ display:grid; grid-template-columns:1fr 1fr; gap:16px; }
  .field{ margin-bottom:18px; }
  .field label{ display:block; font-family:'Saira Condensed',sans-serif; font-weight:700; font-size:13px; letter-spacing:.06em; text-transform:uppercase; color:var(--text-dim); margin-bottom:8px; }
  .field input, .field select, .field textarea{
    width:100%; background:#12151a; border:1px solid var(--line); border-radius:5px; padding:12px 14px;
    color:var(--text); font-family:'Barlow', sans-serif; font-size:15px; transition:border-color .2s ease, background .2s ease;
  }
  .field input:focus, .field select:focus, .field textarea:focus{ outline:none; border-color:var(--gold-3); background:#171b21; }
  .field textarea{ resize:vertical; min-height:96px; }
  .field select{ appearance:none; background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 20 20' fill='%239aa4ad'%3E%3Cpath d='M5.23 7.21a.75.75 0 011.06.02L10 11.06l3.71-3.83a.75.75 0 111.08 1.04l-4.25 4.4a.75.75 0 01-1.08 0l-4.25-4.4a.75.75 0 01.02-1.06z'/%3E%3C/svg%3E"); background-repeat:no-repeat; background-position:right 14px center; padding-right:38px; }
  .form-note{ font-size:13px; color:var(--text-dim2); margin-top:14px; text-align:center; }
  .form-note a{ color:var(--gold-2); }
  .form-note a:hover{ color:var(--gold-1); }
  .form-success{
    display:none; margin-top:16px; padding:14px 16px; border-radius:6px; background:rgba(217,166,60,.12);
    border:1px solid var(--gold-3); color:var(--gold-1); font-size:14px;
  }
  .form-success.is-shown{ display:block; }

  /* ---------- MODELOS ---------- */
  .models-grid{ display:grid; grid-template-columns:repeat(3, 1fr); gap:26px; margin-top:56px; }
  .model-card{
    background:var(--bg-alt2); border:1px solid var(--line); border-radius:10px; overflow:hidden;
    transition:transform .35s ease, box-shadow .35s ease, border-color .35s ease;
    display:flex; flex-direction:column;
  }
  .model-card:hover{ transform:translateY(-8px); box-shadow:0 22px 40px -16px rgba(0,0,0,.55); border-color:rgba(217,166,60,.4); }
  .model-gallery{ position:relative; aspect-ratio:4/3; background:#fff; overflow:hidden; }
  .model-gallery-track{ display:flex; height:100%; overflow-x:auto; scroll-snap-type:x mandatory; scrollbar-width:none; -ms-overflow-style:none; }
  .model-gallery-track::-webkit-scrollbar{ display:none; }
  .model-gallery-track img{ flex:0 0 100%; width:100%; height:100%; object-fit:contain; scroll-snap-align:center; background:#fff; }
  .model-gallery-nav{
    position:absolute; top:50%; transform:translateY(-50%); width:32px; height:32px; border-radius:50%;
    background:rgba(16,19,23,.55); border:1px solid rgba(255,255,255,.25); color:#fff; display:flex; align-items:center;
    justify-content:center; opacity:0; transition:opacity .25s ease, background .25s ease; z-index:2;
  }
  .model-gallery:hover .model-gallery-nav{ opacity:1; }
  .model-gallery-nav:hover{ background:rgba(16,19,23,.85); }
  .model-gallery-nav svg{ width:16px; height:16px; }
  .model-gallery-nav.prev{ left:10px; }
  .model-gallery-nav.next{ right:10px; }
  .model-gallery-dots{ position:absolute; bottom:10px; left:0; width:100%; display:flex; justify-content:center; gap:6px; z-index:2; }
  .model-gallery-dots i{ width:6px; height:6px; border-radius:50%; background:rgba(0,0,0,.28); cursor:pointer; transition:background .2s ease, transform .2s ease; }
  .model-gallery-dots i.is-active{ background:var(--gold-3); transform:scale(1.3); }
  .model-body{ padding:22px 22px 26px; display:flex; flex-direction:column; flex:1; }
  .model-eyebrow{ font-family:'Saira Condensed',sans-serif; font-weight:700; letter-spacing:.14em; font-size:11.5px; text-transform:uppercase; color:var(--gold-2); margin-bottom:6px; }
  .model-body h4{ font-size:21px; line-height:1.15; margin-bottom:10px; }
  .model-body p.desc{ color:var(--text-dim); font-size:14px; margin-bottom:14px; flex:1; }
  .model-specs{ display:flex; flex-wrap:wrap; gap:8px; margin-bottom:16px; }
  .model-specs span{
    font-size:12px; font-family:'Saira Condensed',sans-serif; font-weight:700; letter-spacing:.03em;
    background:rgba(238,241,244,.06); border:1px solid var(--line); color:var(--text-dim); padding:5px 10px; border-radius:20px;
  }
  .model-price{ border-top:1px solid var(--line); padding-top:14px; margin-top:auto; }
  .model-price .amount{ font-family:'Saira Condensed',sans-serif; font-weight:800; font-size:20px; color:var(--gold-1); }
  .model-price .label{ font-size:11.5px; color:var(--text-dim2); margin-top:2px; }
  .models-disclaimer{ margin-top:36px; text-align:center; color:var(--text-dim2); font-size:13.5px; max-width:680px; margin-left:auto; margin-right:auto; }

  /* ---------- CONTACTO / FOOTER ---------- */
  .contact-wrap{ display:grid; grid-template-columns:1fr 1fr; gap:60px; margin-top:52px; }
  .contact-list{ display:flex; flex-direction:column; gap:4px; }
  .contact-item{
    display:flex; align-items:center; gap:16px; padding:18px 4px; border-bottom:1px solid var(--line);
    transition:padding-left .25s ease;
  }
  .contact-item:hover{ padding-left:10px; }
  .contact-item:last-child{ border-bottom:none; }
  .contact-icon{
    width:44px; height:44px; border-radius:50%; background:var(--bg-alt2); border:1px solid var(--line);
    display:flex; align-items:center; justify-content:center; flex-shrink:0;
  }
  .contact-icon svg{ width:20px; height:20px; color:var(--gold-2); }
  .contact-item .lbl{ font-size:12px; text-transform:uppercase; letter-spacing:.12em; color:var(--text-dim2); font-family:'Saira Condensed',sans-serif; font-weight:700; }
  .contact-item .val{ font-size:16.5px; font-weight:500; }
  .contact-item a.val:hover{ color:var(--gold-2); }
  .social-row{ display:flex; gap:12px; margin-top:30px; }
  .social-row a{
    width:46px; height:46px; border-radius:50%; border:1px solid var(--line); display:flex; align-items:center;
    justify-content:center; transition:transform .25s ease, background .25s ease, border-color .25s ease;
  }
  .social-row a svg{ width:20px; height:20px; }
  .social-row a:hover{ transform:translateY(-4px); background:linear-gradient(135deg, var(--gold-2), var(--gold-3)); border-color:transparent; color:#241a06; }
  .brand-badge{
    display:block; margin-top:28px; max-width:320px; border:1px solid var(--line); border-radius:8px;
    overflow:hidden; transition:transform .3s ease, border-color .3s ease;
  }
  .brand-badge:hover{ transform:translateY(-4px); border-color:var(--gold-3); }
  .brand-badge img{ width:100%; display:block; }
  .brand-badge-cap{ font-size:12.5px; color:var(--text-dim2); margin-top:10px; letter-spacing:.02em; }
  .cta-panel{
    background:linear-gradient(160deg, var(--blue-3), #0c274f 70%, #081b38); border-radius:12px; padding:44px 38px;
    position:relative; overflow:hidden;
  }
  .cta-panel::before{ content:''; position:absolute; inset:0; opacity:.5; background:repeating-linear-gradient(-45deg, rgba(255,255,255,.03) 0 12px, transparent 12px 24px); }
  .cta-panel-inner{ position:relative; z-index:1; }
  .cta-panel h3{ font-size:30px; margin-bottom:14px; }
  .cta-panel p{ color:#cfe0f5; font-size:15.5px; margin-bottom:26px; }

  footer{ border-top:1px solid var(--line); padding:36px 0; background:var(--bg); }
  .footer-inner{ display:flex; align-items:center; justify-content:space-between; flex-wrap:wrap; gap:16px; }
  .footer-brand{ display:flex; align-items:center; gap:12px; }
  .footer-brand img{ height:32px; }
  .footer-brand span{ font-family:'Saira Condensed',sans-serif; font-weight:700; letter-spacing:.04em; text-transform:uppercase; font-size:14px; color:var(--text-dim); }
  .footer-copy{ font-size:13px; color:var(--text-dim2); }

  /* ---------- RESPONSIVE ---------- */
  @media (max-width: 1180px){
    .nav-links{ display:none; }
    .nav-burger{ display:block; }
    .nav .btn--sm{ display:none; }
  }
  @media (max-width: 980px){
    .about-grid, .split, .form-section, .form-section.is-reversed, .contact-wrap{ grid-template-columns:1fr; gap:40px; }
    .form-section.is-reversed .form-info{ order:0; }
    .models-grid{ grid-template-columns:repeat(2, 1fr); }
  }
  @media (max-width: 680px){
    .section{ padding:76px 0; }
    .feature-cols{ grid-template-columns:1fr; }
    .pillars{ grid-template-columns:1fr; }
    .form-row{ grid-template-columns:1fr; }
    .models-grid{ grid-template-columns:1fr; }
    .form-card{ padding:26px; }
    .encabezado{ min-height:360px; padding:44px 18px 46px; }
    .hero-content{ padding:110px 20px 70px; }
    .hero-photo{ width:92%; right:-22%; opacity:.2; }
    .hero-glow{ opacity:.7; }
    .hero-scrim{ background:linear-gradient(180deg, rgba(9,10,12,.55) 0%, rgba(9,10,12,.88) 75%, rgba(9,10,12,.96) 100%); }
    .contact-item .val{ font-size:15px; }
    .brand-badge{ max-width:100%; }
  }
  @media (min-width:681px) and (max-width:980px){
    .hero-photo{ width:70%; right:-14%; opacity:.35; }
  }
</style>
</head>
<body>

<!-- ============ NAV ============ -->
<nav class="nav" id="nav">
  <div class="container">
    <a href="#inicio" class="nav-brand">
      <img src="assets/logo.png" alt="Montacargas TJ-Pros">
      <span class="nav-brand-text">Montacargas<span>TJ-Pros</span></span>
    </a>
    <div class="nav-links">
      <a href="#nosotros">Nosotros</a>
      <a href="#renta-venta">Renta y Venta</a>
      <a href="#compra">Compra</a>
      <a href="#reparacion">Reparación</a>
      <a href="#modelos">Modelos</a>
      <a href="#contacto">Contacto</a>
    </div>
    <div class="nav-cta">
      <a class="btn btn--gold btn--sm js-wa" data-msg="Hola, quiero información sobre sus servicios de montacargas." href="#">
        <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12.04 2C6.58 2 2.13 6.45 2.13 11.91c0 1.75.46 3.45 1.32 4.95L2.05 22l5.25-1.38a9.9 9.9 0 004.74 1.2h.01c5.46 0 9.91-4.45 9.91-9.91C21.96 6.45 17.5 2 12.04 2zm0 18.13h-.01a8.2 8.2 0 01-4.18-1.15l-.3-.18-3.12.82.83-3.04-.2-.31a8.22 8.22 0 01-1.26-4.4c0-4.55 3.7-8.25 8.26-8.25 2.2 0 4.27.86 5.83 2.42a8.18 8.18 0 012.42 5.83c0 4.56-3.71 8.26-8.27 8.26zm4.53-6.19c-.25-.12-1.47-.72-1.7-.81-.23-.08-.39-.12-.56.13-.17.24-.64.81-.78.97-.14.17-.29.19-.53.06-.25-.12-1.04-.38-1.98-1.22-.73-.65-1.23-1.46-1.37-1.7-.14-.25-.02-.38.11-.5.11-.11.25-.29.37-.43.12-.15.16-.25.25-.42.08-.16.04-.31-.02-.43-.06-.12-.56-1.36-.77-1.86-.2-.48-.41-.42-.56-.43-.14-.01-.31-.01-.48-.01-.16 0-.43.06-.66.31-.22.25-.87.85-.87 2.08 0 1.22.89 2.4 1.02 2.57.12.16 1.75 2.67 4.24 3.74.59.26 1.05.41 1.41.52.59.19 1.13.16 1.56.1.48-.07 1.47-.6 1.67-1.18.21-.58.21-1.07.15-1.18-.07-.1-.23-.17-.48-.29z"/></svg>
        WhatsApp
      </a>
      <button class="nav-burger" id="burger" aria-label="Abrir menú"><span></span><span></span><span></span></button>
    </div>
  </div>
</nav>

<div class="mobile-menu" id="mobileMenu">
  <a href="#nosotros">Nosotros</a>
  <a href="#renta-venta">Renta y Venta</a>
  <a href="#compra">Compra</a>
  <a href="#reparacion">Reparación</a>
  <a href="#modelos">Modelos</a>
  <a href="#contacto">Contacto</a>
</div>

<div id="inicio"></div>

<!-- ============ ENCABEZADO ============ -->
<header class="encabezado">
  <div class="encabezado-inner">
    <div class="encabezado-truck">
      <img src="assets/forklift-cutout.png" alt="Montacargas">
      <div class="encabezado-lines"><i></i><i></i></div>
    </div>
    <div class="encabezado-word">
      <span class="l1">Montacargas</span>
      <span class="l2">TJ-Pros</span>
    </div>
    <span class="encabezado-tag">Renta · Venta · Compra · Reparación</span>
  </div>
</header>

<!-- ============ HERO ============ -->
<section class="hero">
  <div class="hero-glow"></div>
  <div class="hero-photo" id="heroPhoto"><img src="assets/modelos/cat/cat4.jpg" alt="Montacargas disponible en Montacargas TJ-Pros"></div>
  <div class="hero-scrim"></div>
  <div class="hero-content">
    <span class="eyebrow">Tijuana, Baja California</span>
    <h1 class="hero-title">Renta, venta, compra<br>y <span class="accent">reparación</span> de montacargas</h1>
    <p class="hero-sub">Equipo confiable para tu operación. Distintas marcas y capacidades, atención directa y respuesta rápida por WhatsApp.</p>
    <div class="hero-ctas">
      <a href="#" class="btn btn--gold js-wa" data-msg="Hola, quiero información sobre sus servicios de montacargas.">
        <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12.04 2C6.58 2 2.13 6.45 2.13 11.91c0 1.75.46 3.45 1.32 4.95L2.05 22l5.25-1.38a9.9 9.9 0 004.74 1.2h.01c5.46 0 9.91-4.45 9.91-9.91C21.96 6.45 17.5 2 12.04 2zm0 18.13h-.01a8.2 8.2 0 01-4.18-1.15l-.3-.18-3.12.82.83-3.04-.2-.31a8.22 8.22 0 01-1.26-4.4c0-4.55 3.7-8.25 8.26-8.25 2.2 0 4.27.86 5.83 2.42a8.18 8.18 0 012.42 5.83c0 4.56-3.71 8.26-8.27 8.26zm4.53-6.19c-.25-.12-1.47-.72-1.7-.81-.23-.08-.39-.12-.56.13-.17.24-.64.81-.78.97-.14.17-.29.19-.53.06-.25-.12-1.04-.38-1.98-1.22-.73-.65-1.23-1.46-1.37-1.7-.14-.25-.02-.38.11-.5.11-.11.25-.29.37-.43.12-.15.16-.25.25-.42.08-.16.04-.31-.02-.43-.06-.12-.56-1.36-.77-1.86-.2-.48-.41-.42-.56-.43-.14-.01-.31-.01-.48-.01-.16 0-.43.06-.66.31-.22.25-.87.85-.87 2.08 0 1.22.89 2.4 1.02 2.57.12.16 1.75 2.67 4.24 3.74.59.26 1.05.41 1.41.52.59.19 1.13.16 1.56.1.48-.07 1.47-.6 1.67-1.18.21-.58.21-1.07.15-1.18-.07-.1-.23-.17-.48-.29z"/></svg>
        Cotizar por WhatsApp
      </a>
      <a href="tel:+526643481855" class="btn btn--outline">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07 19.5 19.5 0 01-6-6 19.79 19.79 0 01-3.07-8.67A2 2 0 014.11 2h3a2 2 0 012 1.72c.127.96.362 1.903.7 2.81a2 2 0 01-.45 2.11L8.09 9.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0122 16.92z"/></svg>
        Llamar ahora
      </a>
    </div>
  </div>
  <div class="hero-scroll"><span>Descubre más</span><div class="mouse"><i></i></div></div>
</section>

<!-- ============ SOBRE NOSOTROS ============ -->
<section class="section" id="nosotros">
  <div class="container">
    <span class="eyebrow reveal">Sobre nosotros</span>
    <h2 class="section-title reveal">Especialistas en <span class="accent">montacargas</span> en Tijuana</h2>
    <div class="about-grid">
      <div class="about-text reveal">
        <p>En <strong>Montacargas TJ-Pros</strong> ofrecemos soluciones completas para tu operación: renta y venta de montacargas de distintas marcas y capacidades, compra de equipo usado y reparación especializada.</p>
        <p>Trabajamos con montacargas eléctricos, de combustión y equipo de elevación para bodega, patio y centro de distribución. Atención directa por WhatsApp y llamada, con asesoría para ayudarte a elegir el equipo correcto según tu operación.</p>
      </div>
      <div class="pillars stagger">
        <div class="pillar-card reveal">
          <div class="pillar-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="7.5" cy="15.5" r="5.5"/><path d="M21 2l-9.6 9.6M15.5 7.5L18 5l3 3-2.5 2.5M18 5l2 2"/></svg></div>
          <h4>Renta</h4>
          <p>Montacargas eléctricos y de combustión, por día, semana o mes.</p>
          <a href="#renta-venta">Ver más →</a>
        </div>
        <div class="pillar-card reveal">
          <div class="pillar-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 7h18M3 7v13h18V7M3 7l3-4h12l3 4"/><path d="M9 7v13M15 7v13"/></svg></div>
          <h4>Venta</h4>
          <p>Unidades nuevas y seminuevas de distintas marcas y capacidades.</p>
          <a href="#renta-venta">Ver más →</a>
        </div>
        <div class="pillar-card reveal">
          <div class="pillar-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"/><path d="M12 7v10M9.5 9.5c0-1.1 1.12-2 2.5-2s2.5.9 2.5 2-1.12 1.7-2.5 1.7-2.5.6-2.5 1.8 1.12 2 2.5 2 2.5-.9 2.5-2"/></svg></div>
          <h4>Compra tu montacargas</h4>
          <p>¿Ya no lo usas? Te lo compramos, cuéntanos los datos de tu equipo.</p>
          <a href="#compra">Ver más →</a>
        </div>
        <div class="pillar-card reveal">
          <div class="pillar-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14.7 6.3a4 4 0 10-5.4 5.4L3 18l3 3 6.3-6.3a4 4 0 005.4-5.4l-2.5 2.5-2-2 2.5-2.5z"/></svg></div>
          <h4>Reparación</h4>
          <p>Servicio técnico y mantenimiento para todas las marcas.</p>
          <a href="#reparacion">Ver más →</a>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- ============ RENTA Y VENTA ============ -->
<section class="section section--alt" id="renta-venta">
  <div class="container">
    <span class="eyebrow reveal">Servicios</span>
    <h2 class="section-title reveal">Renta y <span class="accent">venta</span> de montacargas</h2>
    <p class="section-lede reveal">Equipo para cada necesidad: desde una renta de unos días para un proyecto puntual, hasta la compra de una unidad para tu operación diaria.</p>

    <div class="split">
      <div class="feature-cols stagger">
        <div class="feature-col reveal">
          <h5><span class="dot"></span>Renta</h5>
          <ul>
            <li>Montacargas eléctricos y de combustión (gas LP / diésel)</li>
            <li>Renta por día, semana o mes</li>
            <li>Distintas capacidades de carga según tu proyecto</li>
            <li>Asesoría para elegir el equipo correcto</li>
            <li>Entrega en Tijuana y alrededores</li>
          </ul>
        </div>
        <div class="feature-col reveal">
          <h5><span class="dot"></span>Venta</h5>
          <ul>
            <li>Unidades nuevas y seminuevas</li>
            <li>Marcas como CAT, Crown, Hyster, Raymond y más</li>
            <li>Equipo eléctrico, de combustión y plataformas de tijera</li>
            <li>Revisión del equipo antes de la entrega</li>
            <li>Opciones para distintos presupuestos</li>
          </ul>
        </div>
      </div>
      <div class="side-card reveal-scale">
        <img src="assets/modelos/cat/cat4.jpg" alt="Montacargas disponible para renta y venta">
        <div class="side-card-content">
          <span class="eyebrow">Cotización directa</span>
          <h4>Dinos qué necesitas</h4>
          <p>Cuéntanos el tipo de operación, la capacidad de carga y el tiempo que necesitas el equipo — te respondemos con opciones el mismo día.</p>
          <a href="#" class="btn btn--gold btn--sm js-wa" data-msg="Hola, me interesa información sobre renta o venta de un montacargas.">Cotizar ahora</a>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ============ COMPRA TU MONTACARGAS ============ -->
<section class="section" id="compra">
  <div class="container">
    <span class="eyebrow reveal">Compra de equipo usado</span>
    <h2 class="section-title reveal">Compramos tu <span class="accent">montacargas</span></h2>
    <p class="section-lede reveal">Si tienes un montacargas que ya no usas, cuéntanos los datos del equipo y te contactamos con una oferta.</p>

    <div class="form-section">
      <div class="form-info reveal">
        <h4 style="font-size:24px;">¿Cómo funciona?</h4>
        <ul>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 20h9M16.5 3.5a2.12 2.12 0 013 3L7 19l-4 1 1-4z"/></svg><span>Llena el formulario con los datos de tu equipo (marca, modelo, año y condición).</span></li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z"/></svg><span>Te contactamos por WhatsApp o llamada para conocer más detalles y, si tienes, fotos del equipo.</span></li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="M12 6v6l4 2"/></svg><span>Te damos una oferta sin compromiso — tú decides si aceptar.</span></li>
        </ul>
      </div>
      <div class="form-card reveal-scale">
        <form id="formCompra">
          <div class="form-row">
            <div class="field"><label>Nombre completo</label><input type="text" name="nombre" required placeholder="Tu nombre"></div>
            <div class="field"><label>Teléfono</label><input type="tel" name="telefono" required placeholder="664 000 0000"></div>
          </div>
          <div class="field"><label>Correo electrónico</label><input type="email" name="correo" placeholder="tucorreo@ejemplo.com"></div>
          <div class="field"><label>Marca y modelo del montacargas</label><input type="text" name="modelo" required placeholder="Ej. Toyota 8FGU25, Hyster H50FT..."></div>
          <div class="form-row">
            <div class="field"><label>Año aproximado</label><input type="text" name="anio" placeholder="Ej. 2015"></div>
            <div class="field"><label>Tipo de energía</label>
              <select name="energia">
                <option value="">Selecciona una opción</option>
                <option>Eléctrico</option>
                <option>Gas LP</option>
                <option>Diésel</option>
                <option>Gasolina</option>
                <option>No estoy seguro</option>
              </select>
            </div>
          </div>
          <div class="form-row">
            <div class="field"><label>Condición general</label>
              <select name="condicion">
                <option value="">Selecciona una opción</option>
                <option>Excelente</option>
                <option>Buena</option>
                <option>Regular</option>
                <option>Requiere reparación</option>
              </select>
            </div>
            <div class="field"><label>Ciudad / ubicación del equipo</label><input type="text" name="ciudad" placeholder="Ej. Tijuana"></div>
          </div>
          <div class="field"><label>Mensaje adicional</label><textarea name="mensaje" placeholder="Detalles del equipo, precio que tienes en mente, disponibilidad para verlo, etc."></textarea></div>
          <button type="submit" class="btn btn--gold btn--block">
            <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12.04 2C6.58 2 2.13 6.45 2.13 11.91c0 1.75.46 3.45 1.32 4.95L2.05 22l5.25-1.38a9.9 9.9 0 004.74 1.2h.01c5.46 0 9.91-4.45 9.91-9.91C21.96 6.45 17.5 2 12.04 2z"/></svg>
            Enviar información por WhatsApp
          </button>
          <div class="form-success" id="successCompra">¡Listo! Se abrió WhatsApp con tu información — solo da clic en enviar.</div>
          <p class="form-note">También puedes escribirnos directo a <a href="mailto:jcsconstruccion0@gmail.com">jcsconstruccion0@gmail.com</a></p>
        </form>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- ============ REPARACION ============ -->
<section class="section section--alt" id="reparacion">
  <div class="container">
    <span class="eyebrow reveal">Servicio técnico</span>
    <h2 class="section-title reveal">Reparación y <span class="accent">mantenimiento</span></h2>
    <p class="section-lede reveal">Diagnóstico, mantenimiento preventivo y correctivo para montacargas de todas las marcas.</p>

    <div class="form-section is-reversed">
      <div class="form-card reveal-scale">
        <form id="formReparacion">
          <div class="form-row">
            <div class="field"><label>Nombre completo</label><input type="text" name="nombre" required placeholder="Tu nombre"></div>
            <div class="field"><label>Teléfono</label><input type="tel" name="telefono" required placeholder="664 000 0000"></div>
          </div>
          <div class="field"><label>Correo electrónico</label><input type="email" name="correo" placeholder="tucorreo@ejemplo.com"></div>
          <div class="field"><label>Marca y modelo del montacargas</label><input type="text" name="modelo" required placeholder="Ej. Crown FC 4500, CAT EP25..."></div>
          <div class="form-row">
            <div class="field"><label>Tipo de falla o servicio</label>
              <select name="falla">
                <option value="">Selecciona una opción</option>
                <option>Falla eléctrica</option>
                <option>Falla de motor / combustión</option>
                <option>Sistema hidráulico</option>
                <option>Llantas / rodamiento</option>
                <option>Mantenimiento preventivo</option>
                <option>Otro</option>
              </select>
            </div>
            <div class="field"><label>Urgencia</label>
              <select name="urgencia">
                <option value="">Selecciona una opción</option>
                <option>Urgente (hoy o mañana)</option>
                <option>Esta semana</option>
                <option>Sin urgencia / solo cotización</option>
              </select>
            </div>
          </div>
          <div class="field"><label>Ciudad / dirección donde está el equipo</label><input type="text" name="ciudad" required placeholder="Ej. Zona Industrial, Tijuana"></div>
          <div class="field"><label>Descripción del problema</label><textarea name="mensaje" required placeholder="Cuéntanos qué le pasa al montacargas..."></textarea></div>
          <button type="submit" class="btn btn--gold btn--block">
            <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12.04 2C6.58 2 2.13 6.45 2.13 11.91c0 1.75.46 3.45 1.32 4.95L2.05 22l5.25-1.38a9.9 9.9 0 004.74 1.2h.01c5.46 0 9.91-4.45 9.91-9.91C21.96 6.45 17.5 2 12.04 2z"/></svg>
            Solicitar servicio por WhatsApp
          </button>
          <div class="form-success" id="successReparacion">¡Listo! Se abrió WhatsApp con tu solicitud — solo da clic en enviar.</div>
          <p class="form-note">También puedes escribirnos directo a <a href="mailto:jcsconstruccion0@gmail.com">jcsconstruccion0@gmail.com</a></p>
        </form>
      </div>
      <div class="form-info reveal">
        <h4 style="font-size:24px;">Servicio para todas las marcas</h4>
        <ul>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14.7 6.3a4 4 0 10-5.4 5.4L3 18l3 3 6.3-6.3a4 4 0 005.4-5.4l-2.5 2.5-2-2 2.5-2.5z"/></svg><span>Diagnóstico de fallas eléctricas, de motor, hidráulicas y de rodamiento.</span></li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 00.33 1.82l.06.06a2 2 0 11-2.83 2.83l-.06-.06a1.65 1.65 0 00-1.82-.33 1.65 1.65 0 00-1 1.51V21a2 2 0 01-4 0v-.09A1.65 1.65 0 009 19.4a1.65 1.65 0 00-1.82.33l-.06.06a2 2 0 11-2.83-2.83l.06-.06A1.65 1.65 0 004.6 15a1.65 1.65 0 00-1.51-1H3a2 2 0 010-4h.09A1.65 1.65 0 004.6 9a1.65 1.65 0 00-.33-1.82l-.06-.06a2 2 0 112.83-2.83l.06.06A1.65 1.65 0 009 4.6a1.65 1.65 0 001-1.51V3a2 2 0 014 0v.09a1.65 1.65 0 001 1.51 1.65 1.65 0 001.82-.33l.06-.06a2 2 0 112.83 2.83l-.06.06A1.65 1.65 0 0019.4 9a1.65 1.65 0 001.51 1H21a2 2 0 010 4h-.09a1.65 1.65 0 00-1.51 1z"/></svg><span>Mantenimiento preventivo para evitar paros no programados.</span></li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 7h18M3 7v13h18V7M3 7l3-4h12l3 4"/></svg><span>Servicio en Tijuana — nos trasladamos a tu ubicación.</span></li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- ============ MODELOS ============ -->
<section class="section" id="modelos">
  <div class="container">
    <span class="eyebrow reveal">Catálogo</span>
    <h2 class="section-title reveal">Modelos <span class="accent">disponibles</span></h2>
    <p class="section-lede reveal">Algunos de los equipos con los que trabajamos. Consulta disponibilidad y condiciones actuales por WhatsApp.</p>

    <div class="models-grid stagger" id="modelsGrid"></div>

    <p class="models-disclaimer reveal">* Precios de referencia para equipo usado / reacondicionado, en pesos mexicanos. La cotización final depende de la condición, disponibilidad y revisión del equipo.</p>
  </div>
</section>

<div class="divider"></div>

<!-- ============ CONTACTO ============ -->
<section class="section section--alt" id="contacto">
  <div class="container">
    <span class="eyebrow reveal">Contacto</span>
    <h2 class="section-title reveal">Hablemos de tu <span class="accent">montacargas</span></h2>

    <div class="contact-wrap">
      <div class="reveal">
        <div class="contact-list">
          <div class="contact-item">
            <div class="contact-icon"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12.04 2C6.58 2 2.13 6.45 2.13 11.91c0 1.75.46 3.45 1.32 4.95L2.05 22l5.25-1.38a9.9 9.9 0 004.74 1.2h.01c5.46 0 9.91-4.45 9.91-9.91C21.96 6.45 17.5 2 12.04 2z"/></svg></div>
            <div><div class="lbl">WhatsApp</div><a class="val" href="https://wa.me/526643481855" target="_blank" rel="noopener">+52 1 664 348 1855</a></div>
          </div>
          <div class="contact-item">
            <div class="contact-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07 19.5 19.5 0 01-6-6 19.79 19.79 0 01-3.07-8.67A2 2 0 014.11 2h3a2 2 0 012 1.72c.127.96.362 1.903.7 2.81a2 2 0 01-.45 2.11L8.09 9.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0122 16.92z"/></svg></div>
            <div><div class="lbl">Teléfono</div><a class="val" href="tel:+526643481855">664 348 1855</a></div>
          </div>
          <div class="contact-item">
            <div class="contact-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4h16v16H4z" opacity="0"/><path d="M22 6l-10 7L2 6"/><rect x="2" y="4" width="20" height="16" rx="2"/></svg></div>
            <div><div class="lbl">Correo electrónico</div><a class="val" href="mailto:jcsconstruccion0@gmail.com">jcsconstruccion0@gmail.com</a></div>
          </div>
          <div class="contact-item">
            <div class="contact-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22s8-4.5 8-11.8A8 8 0 004 10.2C4 17.5 12 22 12 22z"/><circle cx="12" cy="10" r="3"/></svg></div>
            <div><div class="lbl">Ubicación</div><span class="val">Tijuana, Baja California</span></div>
          </div>
        </div>
        <div class="social-row">
          <a href="https://www.facebook.com/montacargas_tj" target="_blank" rel="noopener" aria-label="Facebook" title="Facebook"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M22 12a10 10 0 10-11.56 9.88v-6.99H7.9V12h2.54V9.8c0-2.5 1.49-3.89 3.78-3.89 1.1 0 2.24.2 2.24.2v2.46H15.2c-1.24 0-1.63.77-1.63 1.56V12h2.78l-.44 2.89h-2.34v6.99A10 10 0 0022 12z"/></svg></a>
          <a href="https://instagram.com/tjmontacargas" target="_blank" rel="noopener" aria-label="Instagram" title="Instagram"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none"/></svg></a>
          <a href="https://www.tiktok.com/@tjmontacargas" target="_blank" rel="noopener" aria-label="TikTok" title="TikTok"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M16.6 5.82a4.28 4.28 0 01-1-2.5h-3.16v13.44a2.6 2.6 0 11-2.6-2.6c.23 0 .45.03.66.08V11.1a5.72 5.72 0 00-.66-.04A5.76 5.76 0 108.4 16.8V9.66a7.4 7.4 0 004.04 1.2V7.7a4.28 4.28 0 004.16-1.88z"/></svg></a>
          <a href="https://m.me/montacargas_tj" target="_blank" rel="noopener" aria-label="Messenger" title="Messenger: Montacargas TJ Pros"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.48 2 2 6.13 2 11.7c0 3.17 1.46 6 3.74 7.85V22l3.42-1.88c.91.25 1.87.38 2.84.38 5.52 0 10-4.13 10-9.7S17.52 2 12 2zm1.02 13.07l-2.55-2.72-4.98 2.72 5.48-5.82 2.61 2.72 4.92-2.72-5.48 5.82z"/></svg></a>
        </div>
        <a class="brand-badge" href="https://instagram.com/tjmontacargas" target="_blank" rel="noopener">
          <img src="assets/mctjp.jpg" alt="Montacargas TJ-Pros">
        </a>
        <p class="brand-badge-cap">Síguenos en Instagram, Facebook y TikTok — @tjmontacargas</p>
      </div>

      <div class="cta-panel reveal-scale">
        <div class="cta-panel-inner">
          <span class="eyebrow" style="color:var(--gold-1);">Respuesta rápida</span>
          <h3 style="margin-top:12px;">¿Necesitas un montacargas hoy mismo?</h3>
          <p>Escríbenos por WhatsApp con los detalles de tu proyecto — renta, venta, compra o reparación — y te respondemos a la brevedad.</p>
          <a href="#" class="btn btn--gold js-wa" data-msg="Hola, quiero información sobre sus servicios de montacargas.">
            <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12.04 2C6.58 2 2.13 6.45 2.13 11.91c0 1.75.46 3.45 1.32 4.95L2.05 22l5.25-1.38a9.9 9.9 0 004.74 1.2h.01c5.46 0 9.91-4.45 9.91-9.91C21.96 6.45 17.5 2 12.04 2z"/></svg>
            Escribir por WhatsApp
          </a>
        </div>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="container footer-inner">
    <div class="footer-brand">
      <img src="assets/logo.png" alt="Montacargas TJ-Pros">
      <span>Montacargas TJ-Pros</span>
    </div>
    <p class="footer-copy">© <span id="year"></span> Montacargas TJ-Pros — Tijuana, B.C. Todos los derechos reservados.</p>
  </div>
</footer>

<script>
(function(){
  // ---- Year ----
  document.getElementById('year').textContent = new Date().getFullYear();

  // ---- WhatsApp links ----
  var WA_NUMBER = '526643481855';

  // ---- Nav scroll state ----
  var nav = document.getElementById('nav');
  function onScroll(){
    if (window.scrollY > 40) nav.classList.add('is-scrolled');
    else nav.classList.remove('is-scrolled');
  }
  window.addEventListener('scroll', onScroll, { passive:true });
  onScroll();

  // ---- Mobile menu ----
  var burger = document.getElementById('burger');
  var mobileMenu = document.getElementById('mobileMenu');
  burger.addEventListener('click', function(){
    burger.classList.toggle('is-open');
    mobileMenu.classList.toggle('is-open');
  });
  mobileMenu.querySelectorAll('a').forEach(function(a){
    a.addEventListener('click', function(){
      burger.classList.remove('is-open');
      mobileMenu.classList.remove('is-open');
    });
  });

  // ---- Reveal on scroll ----
  var revealEls = document.querySelectorAll('.reveal, .reveal-scale');
  var io = new IntersectionObserver(function(entries){
    entries.forEach(function(entry){
      if (entry.isIntersecting){
        entry.target.classList.add('is-visible');
        io.unobserve(entry.target);
      }
    });
  }, { threshold:0.15, rootMargin:'0px 0px -60px 0px' });
  revealEls.forEach(function(el){ io.observe(el); });

  // ---- Hero parallax ----
  var heroPhoto = document.getElementById('heroPhoto');
  var heroSection = document.querySelector('.hero');
  var ticking = false;
  function updateParallax(){
    var rect = heroSection.getBoundingClientRect();
    if (rect.bottom > 0 && rect.top < window.innerHeight){
      var progress = -rect.top / (rect.height || 1);
      heroPhoto.style.transform = 'translateY(' + (progress * 40) + 'px)';
    }
    ticking = false;
  }
  window.addEventListener('scroll', function(){
    if (!ticking){ requestAnimationFrame(updateParallax); ticking = true; }
  }, { passive:true });
  updateParallax();

  // ---- Forms -> WhatsApp ----
  function bindForm(formId, successId, title){
    var form = document.getElementById(formId);
    if (!form) return;
    form.addEventListener('submit', function(e){
      e.preventDefault();
      var data = new FormData(form);
      var lines = [title, ''];
      form.querySelectorAll('[name]').forEach(function(el){
        var label = el.closest('.field').querySelector('label').textContent;
        var value = data.get(el.name);
        if (value) lines.push(label + ': ' + value);
      });
      var msg = lines.join('\n');
      window.open('https://wa.me/' + WA_NUMBER + '?text=' + encodeURIComponent(msg), '_blank');
      document.getElementById(successId).classList.add('is-shown');
    });
  }
  bindForm('formCompra', 'successCompra', 'Solicitud de compra de montacargas');
  bindForm('formReparacion', 'successReparacion', 'Solicitud de servicio de reparación');

  // ---- Models catalog ----
  var models = [
    {
      brand:'Genie', name:'Genie GS-1930', eyebrow:'Plataforma de tijera',
      desc:'Plataforma elevadora de tijera eléctrica, ideal para trabajos en altura dentro de bodega: mantenimiento, montaje e instalaciones.',
      specs:['Eléctrica','Altura de trabajo ~7.8 m','Uso interior'],
      price:'$75,000 – $115,000 MXN',
      imgs:['assets/modelos/genie/g1.jpg','assets/modelos/genie/g2.jpg','assets/modelos/genie/g3.jpg','assets/modelos/genie/g4.jpg']
    },
    {
      brand:'CAT', name:'CAT Eléctrico / GLP', eyebrow:'Montacargas',
      desc:'Línea Caterpillar disponible en versión eléctrica y de combustión (GLP/diésel), para trabajo en bodega y patio.',
      specs:['1.6 – 3.5 ton','Eléctrico y combustión','Interior / exterior'],
      price:'$180,000 – $280,000 MXN',
      imgs:['assets/modelos/cat/cat1.jpg','assets/modelos/cat/cat2.jpg','assets/modelos/cat/cat3.jpg','assets/modelos/cat/cat4.jpg']
    },
    {
      brand:'Crown', name:'Crown FC / C-Series', eyebrow:'Montacargas',
      desc:'Montacargas Crown eléctrico compacto y de combustión, con buena maniobrabilidad para pasillos angostos.',
      specs:['1.5 – 3.5 ton','Eléctrico y combustión','Maniobrable'],
      price:'$170,000 – $260,000 MXN',
      imgs:['assets/modelos/crown/C1.jpg','assets/modelos/crown/C2.jpg','assets/modelos/crown/C3.jpg','assets/modelos/crown/C4.jpg']
    },
    {
      brand:'Raymond', name:'Raymond Reach 4460', eyebrow:'Montacargas retráctil',
      desc:'Montacargas retráctil (reach truck) eléctrico de pie, pensado para almacenes con tarimas en altura y pasillos angostos.',
      specs:['~1.36 ton (3,000 lb)','Eléctrico AC','Racks en altura'],
      price:'$160,000 – $240,000 MXN',
      imgs:['assets/modelos/raymond-reach/ray1.jpg','assets/modelos/raymond-reach/ray2.jpg','assets/modelos/raymond-reach/ray3.jpg','assets/modelos/raymond-reach/ray4.jpg','assets/modelos/raymond-reach/ray5.jpg']
    },
    {
      brand:'Hyster', name:'Hyster Serie 40', eyebrow:'Montacargas eléctrico',
      desc:'Montacargas eléctrico de llanta cojín, pensado para uso en interiores con buen desempeño en espacios reducidos.',
      specs:['~1.8 ton (4,000 lb)','Eléctrico','Llanta cojín'],
      price:'$150,000 – $230,000 MXN',
      imgs:['assets/modelos/hyster/h1.jpg','assets/modelos/hyster/h2.jpg','assets/modelos/hyster/h3.jpg','assets/modelos/hyster/h4.jpg','assets/modelos/hyster/h5.jpg']
    },
    {
      brand:'Raymond', name:'Raymond Doble Alcance', eyebrow:'Montacargas retráctil',
      desc:'Reach truck de doble profundidad para racks de alta densidad, ideal para centros de distribución.',
      specs:['Doble profundidad','Eléctrico','Alta densidad de rack'],
      price:'$180,000 – $270,000 MXN',
      imgs:['assets/modelos/raymond-doble/R1.jpg','assets/modelos/raymond-doble/R2.jpg','assets/modelos/raymond-doble/R3.jpg','assets/modelos/raymond-doble/R4.jpg']
    }
  ];

  var grid = document.getElementById('modelsGrid');
  models.forEach(function(m){
    var card = document.createElement('div');
    card.className = 'model-card reveal';

    var imgsHtml = m.imgs.map(function(src, i){ return '<img src="' + src + '" alt="' + m.name + '" loading="lazy">'; }).join('');
    var dotsHtml = m.imgs.map(function(_, i){ return '<i data-i="' + i + '" class="' + (i===0?'is-active':'') + '"></i>'; }).join('');
    var specsHtml = m.specs.map(function(s){ return '<span>' + s + '</span>'; }).join('');

    card.innerHTML =
      '<div class="model-gallery">' +
        '<div class="model-gallery-track">' + imgsHtml + '</div>' +
        (m.imgs.length > 1 ? '<button class="model-gallery-nav prev" aria-label="Anterior"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M15 18l-6-6 6-6"/></svg></button>' +
        '<button class="model-gallery-nav next" aria-label="Siguiente"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M9 18l6-6-6-6"/></svg></button>' +
        '<div class="model-gallery-dots">' + dotsHtml + '</div>' : '') +
      '</div>' +
      '<div class="model-body">' +
        '<div class="model-eyebrow">' + m.eyebrow + '</div>' +
        '<h4>' + m.name + '</h4>' +
        '<p class="desc">' + m.desc + '</p>' +
        '<div class="model-specs">' + specsHtml + '</div>' +
        '<div class="model-price"><div class="amount">' + m.price + '</div><div class="label">Precio de referencia*</div></div>' +
        '<a href="#" class="btn btn--outline btn--sm js-wa" style="margin-top:16px;" data-msg="Hola, me interesa el ' + m.name + '. ¿Me pueden dar más información?">Consultar disponibilidad</a>' +
      '</div>';
    grid.appendChild(card);

    var track = card.querySelector('.model-gallery-track');
    var dots = card.querySelectorAll('.model-gallery-dots i');
    var prevBtn = card.querySelector('.model-gallery-nav.prev');
    var nextBtn = card.querySelector('.model-gallery-nav.next');

    function goTo(i){
      track.scrollTo({ left: track.clientWidth * i, behavior:'smooth' });
    }
    if (prevBtn){
      prevBtn.addEventListener('click', function(){
        var i = Math.round(track.scrollLeft / track.clientWidth);
        goTo(Math.max(0, i - 1));
      });
      nextBtn.addEventListener('click', function(){
        var i = Math.round(track.scrollLeft / track.clientWidth);
        goTo(Math.min(m.imgs.length - 1, i + 1));
      });
      dots.forEach(function(dot){
        dot.addEventListener('click', function(){ goTo(parseInt(dot.getAttribute('data-i'), 10)); });
      });
      track.addEventListener('scroll', function(){
        var i = Math.round(track.scrollLeft / track.clientWidth);
        dots.forEach(function(d, idx){ d.classList.toggle('is-active', idx === i); });
      }, { passive:true });
    }

    io.observe(card);
  });

  document.querySelectorAll('.js-wa').forEach(function(el){
    el.addEventListener('click', function(e){
      e.preventDefault();
      var msg = el.getAttribute('data-msg') || 'Hola, quiero información sobre sus servicios de montacargas.';
      window.open('https://wa.me/' + WA_NUMBER + '?text=' + encodeURIComponent(msg), '_blank');
    });
  });
})();
</script>
</body>
</html>
