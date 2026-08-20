[Uploading index.html.html…]()
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lewi Development Research and Training Consultancy PLC | Evidence. Innovation. Impact.</title>
<meta name="description" content="Lewi Development Research and Training Consultancy PLC — an Ethiopian firm delivering research, monitoring & evaluation, economic and development consulting, and capacity development services.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,500;9..144,600;9..144,700&family=IBM+Plex+Sans:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#14261F;
    --ink-2:#1C332A;
    --gold:#C79A3D;
    --gold-soft:#DFC077;
    --clay:#A85539;
    --paper:#F2ECDD;
    --paper-2:#E9E0C9;
    --text-dark:#1B2420;
    --text-light:#ECE4D0;
    --text-muted:#7C8A80;
    --rule: rgba(199,154,61,0.35);
    --maxw: 1180px;
  }

  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  @media (prefers-reduced-motion: reduce){
    html{scroll-behavior:auto;}
    *{animation-duration:0.01ms !important; transition-duration:0.01ms !important;}
  }

  body{
    margin:0;
    background:var(--paper);
    color:var(--text-dark);
    font-family:'IBM Plex Sans', sans-serif;
    font-size:16px;
    line-height:1.65;
    -webkit-font-smoothing:antialiased;
  }

  h1,h2,h3,h4{
    font-family:'Fraunces', serif;
    font-weight:600;
    margin:0;
    letter-spacing:-0.01em;
  }

  .eyebrow{
    font-family:'IBM Plex Mono', monospace;
    font-size:0.72rem;
    letter-spacing:0.18em;
    text-transform:uppercase;
    color:var(--gold);
    display:block;
    margin-bottom:14px;
  }

  a{color:inherit;}

  .wrap{max-width:var(--maxw); margin:0 auto; padding:0 32px;}

  /* ---------- Woven trim motif (signature element) ---------- */
  .trim{
    height:14px;
    width:100%;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='28' height='14'%3E%3Cpolygon points='0,14 14,0 28,14' fill='%23C79A3D'/%3E%3C/svg%3E");
    background-repeat:repeat-x;
    background-size:28px 14px;
  }
  .trim.clay{
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='28' height='14'%3E%3Cpolygon points='0,14 14,0 28,14' fill='%23A85539'/%3E%3C/svg%3E");
    opacity:0.85;
  }
  .trim.down{ transform:scaleY(-1); }

  /* ---------- Nav ---------- */
  header.site{
    position:sticky; top:0; z-index:50;
    background:var(--ink);
    border-bottom:1px solid rgba(223,192,119,0.18);
  }
  .navrow{
    display:flex; align-items:center; justify-content:space-between;
    padding:16px 32px; max-width:var(--maxw); margin:0 auto;
  }
  .brand{
    display:flex; align-items:center; gap:12px;
    color:var(--text-light); text-decoration:none;
  }
  .brand-mark{
    width:34px; height:34px; flex:none;
    border:1.5px solid var(--gold);
    display:flex; align-items:center; justify-content:center;
    font-family:'Fraunces', serif; font-weight:600; font-size:1rem;
    color:var(--gold);
    transform:rotate(45deg);
  }
  .brand-mark span{ transform:rotate(-45deg); }
  .brand-name{
    font-family:'Fraunces', serif; font-size:1.02rem; font-weight:600;
    line-height:1.15;
  }
  .brand-name small{
    display:block; font-family:'IBM Plex Mono', monospace; font-weight:400;
    font-size:0.62rem; letter-spacing:0.1em; text-transform:uppercase; color:var(--gold-soft);
    margin-top:3px;
  }
  nav.links{ display:flex; gap:30px; }
  nav.links a{
    color:var(--text-light); text-decoration:none; font-size:0.86rem;
    letter-spacing:0.02em; opacity:0.82; transition:opacity .2s, color .2s;
  }
  nav.links a:hover{ opacity:1; color:var(--gold-soft); }
  .navcta{
    background:var(--gold); color:var(--ink); text-decoration:none;
    padding:9px 18px; font-size:0.82rem; font-weight:600; letter-spacing:0.02em;
  }
  .navcta:hover{ background:var(--gold-soft); }
  #navtoggle{ display:none; }
  .burger{ display:none; }

  @media (max-width:880px){
    nav.links{
      position:absolute; top:100%; left:0; right:0;
      flex-direction:column; background:var(--ink); padding:8px 32px 20px;
      gap:16px; border-bottom:1px solid rgba(223,192,119,0.18);
      display:none;
    }
    #navtoggle:checked ~ nav.links{ display:flex; }
    .burger{
      display:flex; flex-direction:column; gap:5px; background:none; border:none;
      cursor:pointer; padding:6px;
    }
    .burger span{ width:22px; height:2px; background:var(--gold); display:block; }
    .navcta{ display:none; }
  }

  /* ---------- Hero ---------- */
  .hero{
    background:var(--ink);
    color:var(--text-light);
    padding:96px 0 76px;
    position:relative;
    overflow:hidden;
  }
  .hero::after{
    content:"";
    position:absolute; right:-8%; top:-20%;
    width:640px; height:640px;
    border:1px solid rgba(223,192,119,0.14);
    transform:rotate(45deg);
  }
  .hero-inner{ max-width:760px; position:relative; }
  .hero h1{
    font-size:clamp(2.3rem, 5vw, 3.6rem);
    line-height:1.08;
    color:var(--text-light);
  }
  .hero h1 em{
    font-style:normal; color:var(--gold);
  }
  .hero p.lead{
    font-size:1.14rem; color:var(--text-light); opacity:0.86;
    max-width:600px; margin-top:22px;
  }
  .hero-ctas{ margin-top:36px; display:flex; gap:16px; flex-wrap:wrap; }
  .btn{
    display:inline-block; padding:13px 26px; text-decoration:none;
    font-size:0.9rem; font-weight:600; letter-spacing:0.02em;
    border:1.5px solid var(--gold); transition:all .2s;
  }
  .btn.solid{ background:var(--gold); color:var(--ink); }
  .btn.solid:hover{ background:var(--gold-soft); border-color:var(--gold-soft); }
  .btn.ghost{ color:var(--text-light); }
  .btn.ghost:hover{ border-color:var(--text-light); }

  .motto-strip{
    margin-top:56px; padding-top:26px; border-top:1px solid rgba(223,192,119,0.22);
    font-family:'IBM Plex Mono', monospace; font-size:0.82rem; letter-spacing:0.06em;
    color:var(--gold-soft); text-transform:uppercase;
  }

  /* ---------- Stat band ---------- */
  .stats{
    background:var(--paper-2);
    border-bottom:1px solid var(--rule);
  }
  .stats-grid{
    display:grid; grid-template-columns:repeat(4,1fr);
    max-width:var(--maxw); margin:0 auto;
  }
  .stat{
    padding:34px 28px; text-align:left;
    border-left:1px solid var(--rule);
  }
  .stat:first-child{ border-left:none; }
  .stat .num{
    font-family:'Fraunces', serif; font-weight:600; font-size:2.1rem; color:var(--clay);
    display:block;
  }
  .stat .label{
    font-family:'IBM Plex Mono', monospace; font-size:0.72rem; letter-spacing:0.06em;
    text-transform:uppercase; color:var(--text-muted); margin-top:6px; display:block;
  }
  @media (max-width:880px){
    .stats-grid{ grid-template-columns:repeat(2,1fr); }
    .stat{ border-left:none; border-top:1px solid var(--rule); }
    .stat:nth-child(odd){ border-right:1px solid var(--rule); }
  }

  /* ---------- Sections ---------- */
  section{ padding:88px 0; }
  section.tight{ padding:72px 0; }
  section.on-ink{ background:var(--ink); color:var(--text-light); }
  section.on-paper2{ background:var(--paper-2); }

  .section-head{ max-width:640px; margin-bottom:48px; }
  .section-head h2{ font-size:clamp(1.7rem,3vw,2.3rem); }
  .on-ink .section-head h2{ color:var(--text-light); }
  .section-head p{ color:var(--text-muted); margin-top:14px; font-size:1.02rem; }
  .on-ink .section-head p{ color:var(--text-light); opacity:0.72; }

  .reveal{ opacity:0; transform:translateY(18px); transition:opacity .6s ease, transform .6s ease; }
  .reveal.in{ opacity:1; transform:none; }

  /* Overview / vision-mission */
  .overview-grid{
    display:grid; grid-template-columns:1.15fr 0.85fr; gap:56px; align-items:start;
  }
  .overview-grid p{ font-size:1.04rem; color:var(--text-dark); }
  .vm-card{
    background:var(--ink); color:var(--text-light);
    padding:28px 26px; margin-bottom:18px;
  }
  .vm-card:last-child{ margin-bottom:0; }
  .vm-card h3{ font-size:1.05rem; color:var(--gold-soft); font-weight:600; margin-bottom:10px; }
  .vm-card p{ font-size:0.94rem; color:var(--text-light); opacity:0.85; margin:0; }
  @media (max-width:880px){ .overview-grid{ grid-template-columns:1fr; } }

  /* Values grid */
  .values-grid{
    display:grid; grid-template-columns:repeat(3,1fr); gap:1px;
    background:var(--rule);
    border:1px solid var(--rule);
  }
  .value-card{
    background:var(--paper); padding:30px 26px;
  }
  .value-card .vnum{
    font-family:'IBM Plex Mono', monospace; font-size:0.72rem; color:var(--clay); letter-spacing:0.08em;
  }
  .value-card h3{ font-size:1.14rem; margin:10px 0 8px; }
  .value-card p{ font-size:0.9rem; color:var(--text-muted); margin:0; }
  @media (max-width:880px){ .values-grid{ grid-template-columns:1fr 1fr; } }
  @media (max-width:560px){ .values-grid{ grid-template-columns:1fr; } }

  /* Pillars (Expertise / Partnership / Results) */
  .pillars-grid{
    display:grid; grid-template-columns:repeat(3,1fr); gap:1px;
    background:var(--rule); border:1px solid var(--rule);
  }
  .pillar-card{ background:var(--paper); padding:32px 28px; }
  .pillar-card .vnum{
    font-family:'Fraunces', serif; font-size:1.3rem; color:var(--gold); display:block;
  }
  .pillar-card h3{ font-size:1.2rem; margin:10px 0 10px; }
  .pillar-card p{ font-size:0.92rem; color:var(--text-muted); margin:0; }
  @media (max-width:880px){ .pillars-grid{ grid-template-columns:1fr; } }

  /* Leadership / Team */
  .team-grid{
    display:grid; grid-template-columns:repeat(2,1fr); gap:28px;
    margin-bottom:36px;
  }
  .team-card{
    background:var(--paper-2); border-top:2px solid var(--gold); padding:28px 24px;
  }
  .team-photo{
    width:88px; height:88px; border-radius:50%; object-fit:cover;
    border:2px solid var(--gold); margin-bottom:16px; display:block;
  }
  .team-card .role{
    font-family:'IBM Plex Mono', monospace; font-size:0.7rem; letter-spacing:0.06em;
    text-transform:uppercase; color:var(--clay); display:block; margin-bottom:6px;
  }
  .team-card h3{ font-size:1.12rem; margin-bottom:4px; }
  .team-card .creds{
    font-size:0.8rem; color:var(--text-muted); font-style:italic; margin-bottom:12px; display:block;
  }
  .team-card p{ font-size:0.88rem; color:var(--text-dark); margin:0; }
  .team-card .li-link{
    display:inline-flex; align-items:center; gap:6px; margin-top:14px;
    font-family:'IBM Plex Mono', monospace; font-size:0.78rem; letter-spacing:0.02em;
    color:var(--clay); text-decoration:none; border-bottom:1px solid var(--rule);
    padding-bottom:2px; transition:color .2s, border-color .2s;
  }
  .team-card .li-link:hover{ color:var(--gold); border-color:var(--gold); }
  .team-card .li-link svg{ width:14px; height:14px; flex:none; }
  @media (max-width:880px){ .team-grid{ grid-template-columns:1fr; } }
  .network-note{
    background:var(--ink); color:var(--text-light); padding:28px 26px; margin-top:8px;
  }
  .network-note h4{ color:var(--gold-soft); font-size:1rem; margin-bottom:10px; }
  .network-note p{ font-size:0.92rem; opacity:0.85; margin:0 0 14px; }
  .network-tags{ display:flex; flex-wrap:wrap; gap:10px; }
  .network-tags span{
    font-family:'IBM Plex Mono', monospace; font-size:0.76rem; border:1px solid rgba(223,192,119,0.35);
    padding:6px 12px; color:var(--gold-soft);
  }

  /* Services */
  .service-block{
    display:grid; grid-template-columns:280px 1fr; gap:44px;
    padding:36px 0; border-top:1px solid var(--rule);
  }
  .service-block:last-child{ border-bottom:1px solid var(--rule); }
  .service-tag{
    font-family:'IBM Plex Mono', monospace; font-size:0.72rem; letter-spacing:0.1em;
    text-transform:uppercase; color:var(--clay); display:block; margin-bottom:8px;
  }
  .service-block h3{ font-size:1.35rem; }
  .service-list{
    list-style:none; margin:0; padding:0;
    display:grid; grid-template-columns:1fr 1fr; gap:10px 28px;
  }
  .service-list li{
    font-size:0.94rem; padding-left:18px; position:relative; color:var(--text-dark);
  }
  .service-list li::before{
    content:"—"; position:absolute; left:0; color:var(--gold); font-weight:600;
  }
  @media (max-width:880px){
    .service-block{ grid-template-columns:1fr; gap:16px; }
    .service-list{ grid-template-columns:1fr; }
  }

  /* Clients */
  .clients-wrap{ display:flex; flex-wrap:wrap; gap:12px; }
  .client-pill{
    border:1px solid var(--rule); padding:10px 18px; font-size:0.88rem;
    font-family:'IBM Plex Mono', monospace; letter-spacing:0.01em;
    color:var(--text-dark);
  }
  .on-ink .client-pill{ color:var(--text-light); border-color:rgba(223,192,119,0.3); }

  /* Advantage */
  .advantage-grid{
    display:grid; grid-template-columns:repeat(2,1fr); gap:20px 40px;
  }
  .advantage-item{
    display:flex; gap:14px; align-items:flex-start; padding:4px 0;
  }
  .advantage-item .mark{
    flex:none; width:22px; height:22px; border:1.5px solid var(--gold);
    display:flex; align-items:center; justify-content:center; margin-top:2px;
    color:var(--gold); font-size:0.72rem; font-family:'IBM Plex Mono', monospace;
  }
  @media (max-width:880px){ .advantage-grid{ grid-template-columns:1fr; } }

  /* Objectives timeline */
  .timeline{ position:relative; padding-left:28px; border-left:1.5px solid var(--rule); }
  .tl-item{ position:relative; padding-bottom:32px; }
  .tl-item:last-child{ padding-bottom:0; }
  .tl-item::before{
    content:""; position:absolute; left:-33.5px; top:4px;
    width:10px; height:10px; background:var(--gold); border-radius:50%;
  }
  .tl-item .tl-year{
    font-family:'IBM Plex Mono', monospace; font-size:0.72rem; color:var(--gold-soft);
    letter-spacing:0.08em; text-transform:uppercase;
  }
  .tl-item p{ margin:6px 0 0; font-size:1rem; }

  /* Org structure */
  .org-list{ list-style:none; margin:0; padding:0; }
  .org-list li{
    padding:20px 0; border-top:1px solid var(--rule);
    display:grid; grid-template-columns:240px 1fr; gap:20px;
  }
  .org-list li:last-child{ border-bottom:1px solid var(--rule); }
  .org-list h4{ font-size:1.02rem; color:var(--clay); }
  .org-list p{ margin:0; font-size:0.92rem; color:var(--text-muted); }
  @media (max-width:700px){ .org-list li{ grid-template-columns:1fr; gap:6px; } }

  /* Contact / footer */
  footer.site{
    background:var(--ink); color:var(--text-light); padding:72px 0 40px;
  }
  .footer-grid{
    display:grid; grid-template-columns:1.2fr 1fr 1fr; gap:44px;
    padding-bottom:44px; border-bottom:1px solid rgba(223,192,119,0.18);
  }
  .footer-grid h4{
    font-family:'IBM Plex Mono', monospace; font-size:0.72rem; letter-spacing:0.1em;
    text-transform:uppercase; color:var(--gold-soft); margin-bottom:16px; font-weight:500;
  }
  .footer-grid p, .footer-grid a{
    font-size:0.92rem; color:var(--text-light); opacity:0.82; text-decoration:none;
    display:block; margin-bottom:8px;
  }
  .footer-motto{
    font-family:'Fraunces', serif; font-size:1.5rem; color:var(--text-light); margin-bottom:10px;
  }
  .footer-tagline{ opacity:0.65; font-size:0.92rem; max-width:340px; }
  .foot-bottom{
    display:flex; justify-content:space-between; align-items:center; padding-top:26px;
    flex-wrap:wrap; gap:12px; font-size:0.8rem; opacity:0.55;
    font-family:'IBM Plex Mono', monospace;
  }
  @media (max-width:880px){ .footer-grid{ grid-template-columns:1fr; } }

  .note-flag{
    background:var(--gold-soft); color:var(--ink); font-size:0.78rem;
    padding:3px 8px; font-family:'IBM Plex Mono', monospace; margin-left:8px;
  }
</style>
</head>
<body>

<header class="site">
  <div class="navrow">
    <a href="#" class="brand">
      <div class="brand-mark"><span>L</span></div>
      <div class="brand-name">Lewi Development Research<br>and Training Consultancy PLC<small>Evidence · Innovation · Impact</small></div>
    </a>
    <input type="checkbox" id="navtoggle">
    <label for="navtoggle" class="burger"><span></span><span></span><span></span></label>
    <nav class="links">
      <a href="#overview">Overview</a>
      <a href="#services">Services</a>
      <a href="#team">Team</a>
      <a href="#values">Values</a>
      <a href="#clients">Clients</a>
      <a href="#objectives">Objectives</a>
      <a href="#contact">Contact</a>
    </nav>
    <a href="#contact" class="navcta">Get in Touch</a>
  </div>
</header>

<div class="trim"></div>

<section class="hero">
  <div class="wrap hero-inner">
    <span class="eyebrow">Ethiopian Development Consultancy</span>
    <h1>Transforming <em>evidence</em> into sustainable development solutions.</h1>
    <p class="lead">Lewi Development Research and Training Consultancy PLC delivers high-quality, evidence-based research, monitoring &amp; evaluation, economic and development consulting, and capacity development services to institutions building Ethiopia's future.</p>
    <div class="hero-ctas">
      <a href="#services" class="btn solid">Explore Our Services</a>
      <a href="#contact" class="btn ghost">Request Our Company Profile</a>
    </div>
    <div class="motto-strip">Evidence &nbsp;·&nbsp; Innovation &nbsp;·&nbsp; Impact</div>
  </div>
</section>

<div class="stats">
  <div class="stats-grid">
    <div class="stat"><span class="num">04</span><span class="label">Core Service Lines</span></div>
    <div class="stat"><span class="num">05</span><span class="label">Operating Departments</span></div>
    <div class="stat"><span class="num">09</span><span class="label">Client Sectors Served</span></div>
    <div class="stat"><span class="num">26–30</span><span class="label">Strategic Horizon</span></div>
  </div>
</div>

<section class="tight">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">How We Work</span>
      <h2>Expertise. Partnership. Results.</h2>
    </div>
    <div class="pillars-grid reveal">
      <div class="pillar-card">
        <span class="vnum">I.</span>
        <h3>Expertise</h3>
        <p>Led by senior development economists and researchers with deep academic credentials and hands-on advisory experience, we bring advanced analytical tools — from applied econometric analysis to large-scale socioeconomic surveys — to complex development challenges.</p>
      </div>
      <div class="pillar-card">
        <span class="vnum">II.</span>
        <h3>Partnership</h3>
        <p>We work hand-in-hand with government ministries, international development agencies, non-governmental organizations, and academic hubs — fostering participatory research methods so every project reflects contextual realities and regional priorities.</p>
      </div>
      <div class="pillar-card">
        <span class="vnum">III.</span>
        <h3>Results</h3>
        <p>We deliver clear, measurable, and scalable outcomes — from framing micro and small enterprise growth models to evaluating climate change adaptation strategies and financial inclusion interventions — giving decision-makers the evidence needed for transformative impact.</p>
      </div>
    </div>
  </div>
</section>

<section id="overview">
  <div class="wrap">
    <div class="overview-grid reveal">
      <div>
        <span class="eyebrow">Company Overview</span>
        <h2 style="font-size:clamp(1.7rem,3vw,2.3rem); margin-bottom:22px;">Grounded in Ethiopia's development landscape.</h2>
        <p>Lewi Development Research and Training Consultancy PLC is an independent, multidisciplinary consulting firm based in Ethiopia, committed to delivering high-quality, evidence-based solutions that contribute to sustainable development, institutional effectiveness, and socioeconomic transformation.</p>
        <p>We specialize in research, monitoring and evaluation, economic and development consulting, and capacity development services — supporting government institutions, development partners, non-governmental organizations, faith-based organizations, academic institutions, and private sector entities in designing, implementing, monitoring, and evaluating programs and policies that create measurable and lasting impact.</p>
        <p>Our multidisciplinary team combines technical expertise, field experience, analytical rigor, and a deep understanding of Ethiopia's development landscape to provide practical and innovative solutions tailored to client needs.</p>
      </div>
      <div>
        <div class="vm-card">
          <h3>Vision</h3>
          <p>To be a leading development consultancy in Ethiopia and Africa, providing innovative and evidence-based solutions that advance sustainable development and institutional excellence.</p>
        </div>
        <div class="vm-card">
          <h3>Mission</h3>
          <p>To deliver high-quality research, advisory, monitoring and evaluation, and capacity-building services that empower organizations, institutions, and communities to achieve sustainable development outcomes.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="trim clay"></div>

<section id="values" class="on-paper2">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">Core Values</span>
      <h2>What guides every engagement.</h2>
    </div>
    <div class="values-grid reveal">
      <div class="value-card"><span class="vnum">01</span><h3>Excellence</h3><p>We strive for the highest standards of professionalism and quality.</p></div>
      <div class="value-card"><span class="vnum">02</span><h3>Integrity</h3><p>We conduct our work with honesty, transparency, and accountability.</p></div>
      <div class="value-card"><span class="vnum">03</span><h3>Innovation</h3><p>We embrace creative and practical approaches to solving development challenges.</p></div>
      <div class="value-card"><span class="vnum">04</span><h3>Partnership</h3><p>We build strong and lasting relationships with our clients and stakeholders.</p></div>
      <div class="value-card"><span class="vnum">05</span><h3>Impact</h3><p>We focus on delivering measurable and sustainable results.</p></div>
      <div class="value-card"><span class="vnum">06</span><h3>Inclusiveness</h3><p>We promote participation, equity, and social responsibility in all our engagements.</p></div>
    </div>
  </div>
</section>

<section id="services">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">Our Services</span>
      <h2>Four service lines, one evidence-based approach.</h2>
      <p>From generating reliable evidence to strengthening institutional capacity, our services span the full lifecycle of development programs and policies.</p>
    </div>

    <div class="service-block reveal">
      <div><span class="service-tag">Service Line 01</span><h3>Research and Analytics</h3></div>
      <ul class="service-list">
        <li>Baseline, midline, and endline studies</li>
        <li>Socioeconomic surveys and diagnostic studies</li>
        <li>Project feasibility studies, design, and supervision</li>
        <li>Market assessments and value chain analysis</li>
        <li>Policy and institutional research</li>
        <li>Livelihood and poverty assessments</li>
        <li>Gender and social inclusion studies</li>
        <li>Woreda and local development planning</li>
        <li>Environmental and Social Impact Assessment (ESIA)</li>
        <li>Sectoral studies, applied data analysis, and technical reporting</li>
      </ul>
    </div>

    <div class="service-block reveal">
      <div><span class="service-tag">Service Line 02</span><h3>Monitoring, Evaluation, Accountability &amp; Learning</h3></div>
      <ul class="service-list">
        <li>Monitoring system and indicator design</li>
        <li>Results-based management frameworks</li>
        <li>Logical framework development</li>
        <li>Program and project evaluations</li>
        <li>Counterfactual impact assessments</li>
        <li>Theory of Change development</li>
        <li>Performance assessments</li>
        <li>Data quality assessments (DQAs)</li>
        <li>Learning and knowledge management systems</li>
      </ul>
    </div>

    <div class="service-block reveal">
      <div><span class="service-tag">Service Line 03</span><h3>Economic and Development Consulting</h3></div>
      <ul class="service-list">
        <li>Economic analysis</li>
        <li>Development planning</li>
        <li>Investment assessments</li>
        <li>Cost-benefit analysis</li>
        <li>Value chain analysis</li>
        <li>Regional development studies</li>
        <li>Strategic planning</li>
        <li>Project design and appraisal</li>
        <li>Public sector development support</li>
      </ul>
    </div>

    <div class="service-block reveal">
      <div><span class="service-tag">Service Line 04</span><h3>Capacity Development and Training</h3></div>
      <ul class="service-list">
        <li>Research methodology and data analysis training</li>
        <li>Project Cycle Management (PCM) and project management training</li>
        <li>Project monitoring and evaluation (M&amp;E) systems</li>
        <li>Participatory Rapid Appraisal (PRA) and participatory methods</li>
        <li>Gender mainstreaming and analysis</li>
        <li>Entrepreneurship and small business management</li>
        <li>Strategic planning workshops and institutional strengthening</li>
      </ul>
    </div>
  </div>
</section>

<div class="trim"></div>

<section id="team" class="on-paper2">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">Leadership &amp; Expert Team</span>
      <h2>The people behind the evidence.</h2>
    </div>
    <div class="team-grid reveal">
      <div class="team-card">
        <img class="team-photo" src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/4QAqRXhpZgAASUkqAAgAAAABADEBAgAHAAAAGgAAAAAAAABHb29nbGUAAP/bAIQAAwICCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIBwgICAgICAcICggIBwgJCQkHBwsNCggNBwgJCAEDBAQGBQYKBgYKDQ0KDQ0NDQ0NDQ0NDQ0NDQ0NDQ0NDQ0NCA0ICAgNDQ0NDQ0NDQgICAgICA0ICAgICAgICAgI/8AAEQgBsAGwAwERAAIRAQMRAf/EAB0AAAEEAwEBAAAAAAAAAAAAAAIBAwQFAAYHCAn/xABJEAACAQIEBAUBBQYEBAQDCQABAgADEQQSITEFBkFRBxMiYXEyCEJSgZEUI2JyobEzwdHhFUOC8BYkkvFTY3MJFzRUdIOisuL/xAAbAQEAAgMBAQAAAAAAAAAAAAAAAgMBBAUGB//EAC4RAQACAgICAgIBBAICAgMAAAABAgMRBCESMQVBEyJRFDJhcULwI4EGkRUz0f/aAAwDAQACEQMRAD8A+ZhlrXZU2gMmAQmJCVBMBSIA2gLAcO0Bo7QI1XcSMg8J9UzAkneTj0DmJAVJgNpANoCQEgEogLJQMMBtd4GVZliQWhHsDCAqLAMCQTCN4D67QAO8BGgLTgE8ATAZbeBjQEpQMqwMQQMAgOiAkBHgNLAOpAKltAIQCXaA0sAG3gJAyBkCwKmSGVNoDBgOpMSMqTAIiALJACA6V0gMntAi1d5EFhW9UzAksdZMOgTEgagmAysBwiAN4CqIDqiA25koCFoAD/u0AmMyyzLMGhVcKRuIDSrMggZBgBEBym0AC0BWOkBacBakAM0Btt4GEQEp6QFcQCWBhEBQYGBYGOsBlYBuICppANVgEogNAQG33gZAwGBkCykghEBllgOJMSMqTAMQEYQGTvAf6QI5gRq0iFw24mYEl95OA8sxISoJgMCA7bSAKrAVhAcEBh6d72F5KPQscJwF2W9rQJuG4Ug31gP08BTJN+0yzBunwlb3HSYZSgyH1Ee36QyhYvBqdtBAj1eX76hpFBVVqRU2OsAaSwBIgYdoB04BMIAKsBlxrAWBloCusDFgKYGLANYCPsYDCwHIGQHKcBTAC0Bl4GQEEBVgWKSQUiA2YCwEaNAxGgjRoNERoOq2kaDLxoR6qSuQmHGo+ZmBLdZMOrMSBqTAZEBwGGGI94R2yodoZ2kJhjpCS6w3DkTvc732k40xvvR/F4khbBgBM9J6JQ4gttheY6RmJ+gVCmZR+I2MK6zbfbDUy5tQdbCS1C/cobLYhF2Nyb7+/wCUaNydr2KgA63mNQbPjD2GpmNMxWEargFdfeR0lNYVVfC5Ta+kaUW6QmExKNZLk0hMqCA44gCIDNVesDAkBYGPARYGEQEvANDAx4DFoDiwFywCSBhMBIDL7wFIgCBAICBYUpIKT/eA3eArGAhMAwYCNAaJgOptAZqQGasrkBR3HzMwJlQyYNZiQNQzAZEB0QxJQmukILHA4XXUXhOEwkE2hLQGqsPiQnauY72bBV91Mx2urMfbKKAXMz2tiYQ1rNnDAZtdu3vJRtG0x9JVOhmqJra52k+1WxpVzVSt7kB/6COzaJhxcDXXLm/rHbG0qpxENpI+R5JuFsB3kkvJD4nRDC4EbQso6kixAhtCQVOsB6pAHLAarCBg2gBeArmAIMBxRAErAxYCsYDBMBxDAOAogIYCQGW3gEYCCAsCeu8kHGgMtAKBloGIICOIAkQCX/OAzUgNPK5DFP6h8zMCycaSYRNpiQZEwI7bmAVPaBLwmFLWN9oY0tap0t/aEogDUDYQs0MWtZgfV1+JfWsaZ0is9xcKQF0+ZidK5qOjVJFgP6SmbxDH4rSlYLliqxJWm5uNwDaVTliF+PjWlKXkWqPUVqA/BmPzQ2f6STnD+Sq1RrKrA/y6/rH5oP6SVvj/AAdxii4pX06aROaD+klo3/DMjMjKyVRvfaV1tuWtbHo9YLbU3A1m7VRMaDSq6E3MxKEKh9z8yEJDG0yMoCA40BKYgNYmAg2gIggE4gCogYogGwgCu8AnEBu0BYGQFEBDASAw8AxtAQQFgT03kg68BhhAKBhgYkBHEBICr/nAZqQG2lciOu4+ZmBZNtJwBVo0HC0xoRnbUxoOUhMaFtgbKpuPiCJDTY3vbQbwnEplLiCnc6fEzpOJO+aMo9QuL5V7iLX8YV92nULrk/kmtjny0wQl/W1rAf6znZeTEOrh4l7fT0NyX4JYagB5qiqZzb8qJd/Bwo+3SuG8sUEHopovTUX0mtbPLsV4ddJR4BSO6If+mVxmszPFrAKPLVID0oin+XWZ/LZH+nqj4zhI2Nz8aTMZrbYtxq6cQ8YfCMV1NWjpXGuUaXA951sWWHmM3GmNvPeLYEFWXJUpelx/3vOrTJDi5aTCEaXo066iWz20p6VZI6SvWkjgGkyEoGA60BEgNYiAg2gYggKxgChgYpgGYAjeATGAEDIGQFWAhEBLQGXEA1EBAIGWgWCSQdqQGjAwQMMBUEBam0BqAq/5wGnmQ2ZVIYO8zAseknAbbpMhwTAjPMh/DDUfMwLRsUR6SJFCDXlE3k1kAFUEZRvMwlDoHhHyMldy1W9l+nsZo5rNzBj3Z6e5T5dSjSyooW/W2pnn88vYcemobXgsGT0mlFdy6Nemx4HgpIl/g2vPS7p8taSyuNr2yozcDynabMYmtOY1j+B6XtIThZjM0/mDhNgQbTNI7U5q7h5f8e/DrJbFUR6BpUAG5PWdXFDy/Jo45iCLe2XSdKrh3jSlHT41mJRg7TmEg0t4D9oGFfaA1UG0ABAWAjQApwFMBw7QAG8AhAEwEgZAJIGGBhEBhhrAcowBMDLQJySQdqQGzAQQMaAqiArjpAaywFSA1UEyG7SqRHfeZgWSD0yYaJgOwI7rAewx1HyIFj5lmF9QZFGEtLGoAoJBBzewAk04RcFXUksy5TmKgD+8zCUO0eFOOVQE/i1/PtOZn9uxxXpHh1EEA/dUC3vfvOHljt6zD6bXwrBi28rpCyZ7bTw1OlhtNm8dJxZeYfDk7WmKKbTCTV4X6bzbidNfSBjcHcbTE2WRVrHGuCX6Xt/WV1jtdknpyTn3gdNqVam1gKikW/Ce49xOnj9POcmHh3jeE8tzSufRUZQfxAHczciXnssKll1MltrwxTCTKW8B+ApaA1VO0BsQFgIRAFEgZaA4doDZgKpgYYCCAuWBg0gIWgFAYqQFpNALLAzLAmpJB2pAaJgZAxoBLAUwGz1gZTgN1t4DN5CQxUOsQLKj9MmGf9YDsBl4BUhAskXQagkSKEJNG4BIYKQNz1vJLIN08OMxW9yPUbSUJw6nyJxDPURETRRdjNDNV0eNbU6epeVKoZF6qRb8xOHmh6rDbptvDcQFlFVk27LjucFT8t/ib9K+XSvLk8aj4f4rU72pkMe15tRgaX9Q3Xg/OxrAZly62tFseltcq1xigjSa81btbOf8xY99VpzFYUXyOKc7cp4lyzmobDXKJ0KORmnbyl4pcKNHF2I6Bj+c2ocTLDTKg1PvrJw1ArMjKW8B+ApgNVYDawMvAW8DIAmAZ2gA8BFMDGMDFgHAQwAgHAYqQFpwHBAyBJoyQeMBuoIAdYBtAwbwFgCesDKcBqvMgaQlUq9mMSJmEk3C/TJpwbYawSdhgzVgZRmJFlQoFrW0kIS0OtVynKVveWJbP8Fo2qE23kLbNw7N4U8PzVOw9uvzOdlmXb4sRMbekeFU1VAqaW7TjZZemw1jSdilZlCqSD3G8jj0nkr0Gnw+mgtUIY72JsW/hvOxgj+HIzb+1bx3xCwOBamPKValQ2H7ogk9hpp/NtLbxP01q6bzytzhTxABVDTbbKdx7+4nOyTb+XRw+LfmIFP1HW009237desV16c7xjPUc01ADk2vmFhc7zq4LV+3H5NJj00Hxk8JcYmKo/v2FJwuc030AtrcCdPddORFJmXl3x55cekMOSSxerUTOd/KXYkyFbOfyqahyCoN7bdPcTYcmgVhaxRrAkGBkBqrAECAtoCEQEEATAM7QBtAwCBloAtAxYGNAwCARgMPAJBAMwMgSKRkg/mgN1DAAbwDaBgGsBYAnrAynAbrbwBpSuVUmMVMwkmYT6ZNZBt94JOAwwarCAlKYllYUsTbYyEJSYbEHMWJ+PmWbV+1xwTMzakAjeVWtCcUmXc/CPAlXLE3HbtOTmt27/FrMVh6E4HRB6WJF7d5yrvS4G3cP4JmW43mKNq8dNcr8qOuJSqwFRVYHI30kg9Z08OTUuXnxbhtfiLy/R4k1Gq1NVeiAFXKBmt0On0/1mzOWJaUYJSOG8IK1PMNJUYIFApj0ADa01L2hvYsS1ZjqWOnaaFrw6eOktTxeBCOzKoClx1N7d5nFklnkYuk7iPCPMUFSWvvckm3YXnRjK5MYe3BftA+HZfh9cBSalNhUQ9Qo1YfpL8dtuVzcWoeMMQwJuPpO3tbT+86VZeY8dGxJMkDawJLQMgNVTAbDQDBgI0BBAEwFzQFEDIGQAaBggYYGCARgMPANIBMYCAwJKSQdEBGEARvAM9IGCZCmYDZ6zISmYDdcwEpSqVUmcTMwkmcNGkmsg3W3mSR05hglSA2BMiXQr2BFvzkdG9n+FcF810RT6qrBVP4Dfe0173028WPyl6x5B+zBhMRhamdcT+0U7I1dly0829wZzMmbTvYeH5JmB8Njw+sAr+ZSawDdyND+k07X23ow+E6dF4FV3HUbH2mraXTxxpvvAqnQGRiWxLdsFy5mAJEt8lCxOARdMustrMseMG8TS9J0AUC8zaJW000t8SajlaaFgOvSaFolvVmF9S5ELoS7KCBfebWLG1812rqnlsaasDY9PabUxqGrTtrPiBSD0K6EfVSqf8A9TNjC5fNr0+a2Op5WdfwuwH6zr19PG5I1KONpNUEDWBKO0DIDVQQGQsBxRAxoCCAJgIvWAcDIGQEtvAxdoArAMCArQI9WASQFqQBXrAlJM7DwjYRo2AjYNY2CCzOxjCY2GyN5nYymsbAV0jYbpmQR0axQiDSXw46SW0g1hrMg6YgY6QGrTLEpFE9Jj2hE6ls3hzjVo43DPUsUFVA9/dgB8azSy0dXi5I2+kpx5GBxGUtcOhVVNgLqLMe5/hnDz0mHvOFEWhzvjPDq3kk16gqPoQVTKNdgB3HWV1r0cisVttG4BWsFB3tqe8qtDWpm706Dy7il0IOvaVQ3tbh0fhHGDYCXUjbUtPa7zAi83aQj5KvjuG8xWUGxI36S6Y2srLmXFeCY7y2pYfFDBkn/wDEFM+nXSa1se5bESa4Vw/HYZAHxX7Yjj/F+gg9Tll8Rpq2t5KfguLIqvdgTfLqddetvaZntitoqZ50xdqVS9halU172U/3l+OumhyckWjT5xcSfM7nu7H+pnSp6eR5FdWRgJY1gDeBKtAy0AWEBoCAsASYGCAJEDAIGZoGZoBQEgIIAk2gGhgLeAzUEDFgKxgYBAlCA6ICMYAEwHKZgHeALGAJ6wMpGANcwI6bwBxcB/AGAVaZgFRmQTQGZkOIZiFMwd84201uRb5B0b/pOsqvDawW1L2h9nHxMbiGFqYKtV/f0FFm61rDSr7lR6bTkZabew4nK8YdW47w6vUoUwCtrgHubd5pTGnRvl8+2k4Gt6jf7rsv6SiVNK9tj4Dj8riYiroRbp0HCcaGlpOelEdy2fC8TuBrLqWYtGkfi3Ma0kzPqDoAN7zdr2pizUeI4t6q+uplpnYbNaTim1vmg4biVKmuW71AuxFyv6zb/D01u3MebeN0UqM65lq7qBtbrK/xqclpUfFOaPMwuIYk6Un39xLIo4mfLMPFLtfX+b+82axpx728pCskrNjeBLUwFgA8BoQMJgBeAsDIGGAF4GXgHAyBhgNVIDlKBgMAH3gCIGMYBAwHwYBq0DC0AbwDVoCoxgKYAnrARTrAGsYDKQBxUA8CYEquszAHDzIIwG7TIcWRhjTH6xMEdLrlfmavhHSvhnNOop3U6/7zXtj23aZpq7vyH9pLiFY/srU6ZNiwqMfWWPUzmZcepdrBydxpufK1aqt/PJzFi5t/FNG1XZpZv/C8WCZCE/NtVGqQNJjJ6bONsfCeKErbqIxKstmtcz4XE4moadJigQAlhvOrRz/LtH4NyY9M5sRXepm0AbpNirYq2zhnDKVNDT80IvVbrr+us6HlGluoc85vwWFaoAgDEGxOhFuspmWrl1pyHxZ4olHCYpKdgVABt+FtLSVXnuRDyYQLC3b9PaWS5MgmEQCBIU6QCgCTAbgDU6QEqQMEBYGQEywMywFgZAwwG2EBxRAIrAYcQEAgHl9oC5YBXgEDAwmAloBKYDlMwCJgCesAV3gJWgMpvAHFQCwJ1gTK/SZgN0DMgzAaaZDlEyDJ1l+PeTiEiKB0JEl0hK85Q4iaeKota93CFr9DNLNTfa7Bk1bT1lWW/rB+oAADrbe04+SIevxb8VjwbH5TNXxki/fbe+G8SuB2kLRP26VLRpO/4p5dzfQjfpL8dWrmsouXeeSMaVLAK4A3m9WJaMT26rXwqVbWsQBoehk96b9JjTROZfCik/rL1AeyuZtfs0pz6lrlbhOGwaM172B1Zrm/5zERZrZM8PJXivzSahrBWBWqQpAN7BT1m1SsuJnybcre2tpZMNGJ2bvIshvMB9TpBot5LQEmNBu8aCVOkwEqHaBggLAyBkDIGQEJgZeAJgOCAR2gMPAEQHRAWBmaARMDDAQmAaNAKnAIwMgDASrAaSAmJgJgt4E7EjaZgMUpkOkwAaZYkVOTiivyEwlk1Ti0smtaE/I5Sq5fUDtqfZhtaQtbceK3FT9vJ7G5Nu1DD51KlqSlgfqTTRvh5yMuCY7eqwZomuly/DiNRKKW70zfH9qXHc1vhwc18o7TathiY2qjNNekOp400mW3S1hfvLcWFr5eQ5nifEIU8T5pY33sNrdJ0IwOf/Val0Lhv2mGKIF0sZVPG+10cw9iPtJPqL30mxWPpVbPEuV84+J1auHJayk2tL4xy0L5XLuJ0bKSTctrMTPio8tqOoP7Sry8mNmQJjR5FIjxPNIUaTHizFiZZJkjLAaCwCkAMBYGQMgZAyBkAGgLASA4IDqwI1WAAgOiAsAFgOWgYxgAxgGm0B1YBQMMACYGVRAZUwMxMAcIdYFjW2EzAjIJkOgQG6hjemBL0treY/IlXGccW3mfybT8AlgLX0vt1/8AaO5Vz06Z4K+HYx2JRaqk0ywRLbF2Isx7gdROlxuJ5ztqZeXFOn0a8WPBGotKhjMLSBZcNSo4hEGjCko9SAbGXc3hxWnTY4XN3ZxxKVwNLnqvUD37H2M+c5d0yPoWGa3op+PcIVrgqCGHUf5dDOrXNusNDNg7cp5t8Pgw/drltNnHmhycuGZcq4vyvWpMcy5rdfb/AGnUpmjTlXwypqtCoqgWtY3/ANpb+SJa/haAU8cw3B00brlPQH5mzhxblXe0w3/knwnxONelTWmzGqwsoB0vsxPadqvGiYaNsqn8TPDKvhXdbF/KcpUyg+gr195zeRxUq5nMa7d9PY6H9JxrYppOm7S0SYv/AN2kO4W6grUyNTp/X+0xtnwHSrA7frMxY8NHM8mEYzAbAmQhWQA2gZaBkDIGQMgZAFoGQEgOCAYMBirAAQHRAWAKwHW2gC0ADAcTaA6ICwMMAG3/ACgLV2gMDeGC4mAGHhlZuNJmBFBmQ5TOkyG3jWzY6Yv7ASMYuyMiVh8IXIVFZmY2UAXZj/D0v8zZpg2hfNp1vk3wDrELWxZ8hTrkGtVh/ENp08fE24+bl6d78MOAU8PVw3lUwlOnXQm3zqT8zvYaRjq4l8k5LvpZyfYqATmVhmA30YaTU5NovGnSwbx9tC8Yfsx08QrYrh6LTxQBZ8PsmI7svap7bTxnK4MTPk9fwvktah5Nx/B3pu6VKbCohIqZhYow+4w79raWnEyYpp09hhyRlhR47hakG4ldZmE74oaDzJy4rA5Rf8ptVyS5+TBDU28LvMFzcf8Ae82aZJ20b4Idq+zf9iscTf8AaHQjB4dh5pI/xW7jvaejxZojTgcjHrb3ry74GYHhtNDh6Sl9DnIF1HQTr4eR5Tr6ebz9PD/2j+VhS4jWpUlUo969MkfXUOtRX9u1504rF2nGXTztxbw7wte5NAKzC5YaMp7AbWmjn4e53DcpyvHpoHF/AipYmhVJHarsP0nOvwtN2nLifbn/ABrk/E4c/vaLUx3tcH3HsZp342m7XPEq9V/P50mpbF49r4vsWX2lSQTAbvDJbyDATAwQBMDIGQMgZAFoGQBgOiAcBmtAbEB0QFgCRAcO0BGgAYDibQHFgEYGQBIgLWGkCMsRCE7OVlFpZEweNkajUAjyqlEStqTXGvbbp+cRMSnpEBuCfUNfui4/WRn/AAxOoOoO2g9+slXHaUPyVhP4NytiMS4WlSdrmwKglfzPQTapx7bUZM9Ih2jk77NhID4yp5ag6omqt7FuhnVpx4+3GtyZ+nc+AeGWCw1PNRorqLDP9YI+8OwPedGmCsNS+e0n+I4UuANLDa51/WbUVivppWtM+0vDWoUWNyfv5QNAAe/vHvqUscae+/CjiIrYPD10y5WoUxYnW9hf8xNLPSK+m9W0y67gqV1Gu2x6j4M81lvbbp4KxE7aX4o+B2D4oGaqBRxGWy4pLAp7ldnb3M1MtaRG7PSYeVbHHUvIHiR4I4zhr5alNqlEKT56i9Mjo9Q/dJ3tONlrE/2w7uDm+X9zm45ZDgEPTOa2Ug6t3Fu/bvNSMWXbo2z49J/J/h1V4hxGjwuhdajkNiapXTCYYf8AN7F3+nL0m/ix2j242fkV+n0k5N5TocPwtPC4dAlCiAq2sTWIHqZu+Y6zqRZw8t9o/MlP0abv/wDwJnY4tty8/npEvnr9pDleseIYnFO5OFrolCmg0tUp7sp6X623npaTqOnFvXTj68vZigb6jcG2lwBpLq2mY7a0zpH4fw0gMETLvq2vX3kZjadbzCRiODI11YBmsDdhm06jXvKJxVltVzWhrfFvBXBVyxbDjMFzXU5f6CVTx6T7bEcm9Wl4v7PmGq28mq9H8QteUW4WPXULq8yyj4j9m2sLZK2b+YWBmpbhx9NivLlq2K8C+IIL5KbjX6GufbSak8Ky/wDqYlp/FOVsTRLipSZRTUGo1j6QdjNHNhmrfjJExGlTVUj3vt8d5p03vtittyG83LVjS2d6ZeaUe1dZkUksZMhGgChgKRAW0BswHFMBxTAbrLAZEB1YBQEaAZ2gCxgCYDibQHEgEYGQBEAq20CKsnMxpmLQcrbbjbr/AN7TXmszK3ygvDuG1H+ik7e6oWH6ibFOPazVyZYhtnCuQ8W9gtF8x2VkKg/mdpvV4doakcqIb7wD7OVZ6ebEVxQbpSUZr/JE2qcSVGTlw6Tyj4HYOkFJQO40ZnOZWb2H+U6mLjRDlZOTM+nQuA8Oo02KqigDdaYyEjt/vOjGGsQ59s9lrgcaM5zrlQfRpmQdgw6n3kIx6Q/Ie4kSbnTXZb6/l7e0s0l5bRKXDM4zFctu5tMSy2Lk/hlN8RSpObrWdUyWvlB3ufeV/ZE6e0/DXl0YSiKIUslNmsQdLH6QO9u0rzTuPbfxRt1Ll7iaMuhBsbGx2PY9j7Tz3Ip3t1cfS5xVYKt2IUAXzHZbdTOfGL8nTYm7jfPnO/8AxGkadKk9XCo9yPo88obFSOiE/qJ3OL8dT/lpD+qmrmfFOTDVJNXD06NLLmNKnSysFH0BX7r1PWehx8DBMfTE/IW9K7kTiB4LiicLVpvTxiF6tF1FTEVLa61t0pD5tK8vxWK0Tr6R/qrS9DeFfjLhuK0i9Er+0USUrUbjRQbF6Y++g2LjSeNz8Scdu/S+Ms2j/K750qhaFYrulM5T+ItsR3tLeNuJa2SNw4D4+8rUjwek5HrphXv3dt538N5mZ25eWryzS4Jc0mBW5uNTrtN+s7c6/tX1uDFbo11vfW2g/OZYgxQpUWDC4DAjUm1wu+vvILqnK4XUi9ghJt1B2t3kUrejfL9CkEAFIkm+paxkohrdpiVkAKmlqL6k3A9rS+Kwl5TCPURhcKFYG1gEy79j1l0RRn8kwqOI8KSsVpYiimSuWp1iLE5FHp/Oczk8eJht05U+njrxX5JOBxlWn/y2u1H2pdJ5HNimkvQ8bL56aRea3l9OpeOigyOmpT2KFzIAtAGnAK8AjAabeAamA6sAKsBkQHFgLeA5VgIN4CmAHWA5TgKsA1gIesAVgFUEBmmNj0uQy95VWN2UWjUO8+Evg1Rq0RWxS5vMH7pD/wDDnoeNxfL24+blzV2PlXl7C0lSnTouoU/dtPRYuPWrlX5U2bNWGHBIC1sw3vb+lptTSktS+Sx6k6j/AJZ1/FHhVGLzKywlIHKgpABj6T/H+L9JXaNelsF5jqUxXp+VTCNb952uOh+ZTF52zNY0h1RfMGa2YghF9pdMteKp3B+GZqgcU2Pu3T3EqmycQtuL8HS5LNcls2WZhbA+W+KomJplVsc6yV6artKsbl9AeSeDlsNSYixYZh8naedzZ9WdjDTpH/4a2GrZ6a/ua7ZKij7tfrUPzNa2SL/9+nQ8NNc8auYcQrUMMlGpURmBqGnpmHYn8PtLuBWJyblVadNW4Jzy9KuuCKrmyM1QFbNb7qg7XAnoJ48W/aGpk7arzVzXlqBRiKgpHMRUqEMEqD/lEDUpfQgdJvYuJePUNWaS5Lz54mYfB5cSctZ6lPJUSiLM9RtBTW/00u86lcMxHa6vTe/AnwjxiPheKlGw9WqpopTpXFJMM5zFWXrfqT1nl+bkxbmv3DdxxL1txLgD1LBiChAAy6BABrmHczzEZoidQ3Jx9bc08XeAiphKdI/4arXLf9Ckp/WdTBbdpn/EOTyK6eCUcgqTof8ARrTtYvTjX9rfF8RYllqepbj+0sRhUjgWEcn1NsQAdrnpILqrGryyy0gA6AZbKetohYrxQ9FIL9SHUyczH0xMQmYelmIGUtmN2IIGo2lE3lHUJ1PC50swYMubLqJTN7I+DWOKU/L9bbJa/wAtoLzbjL5V0q8JiduJfac5V8yimIAJqI1n/wDo20nF5eH7drh5NTp5ldeoOm08xaNS9HFtxph7dpOUIjQpFJkMsgZAyBhgB1gGsA1gBVgMiAcDCID1beBmWAjQB6wHacBVEAhASAiiAVSAOAp3en1Y1FWw/DfW8v49P2M1q+L2fy/h75VVTZVC0xsoTLc397z2vGpEQ8Typ8p6bNy3gVFNXzohYtYG+Y2PSW5Jn6aNa69pX7EQ6s3mICTfQWb4mvSLR7X7iVjRIubksDtebNbfydLDgeBzMSWIKi6gbAiSmzOlLxHFlnFRwbvVCt8ja3tbeVahnUtnxHFaClHpUgGS4fPsT3X2mfGZR3Birxx2Yeq3cLsLzH4pNwzmCqMyWufRYn3lkV0bV3AMcM6aHMjak/PSTy2jw0sx27fT3kOrmwmGbvRS3zYTw/JifOXo+P6hY18KCx7MLVAdtNmX3mvW+nQmu0TiSWW7KGKaobXMvi0/8XPyUn6eeftFcErNhxisG6rUom9ZwPUGO2a33B1npvjsttxWZ/01ZiY9uG8nc4pWw5zItbFIzGmN0Df8xvcN0vPdYYm8xEf+1U3hK5L5HTiPFqS1qCEBFqVUT6AgN1zdjftND5O9uNXuWKzuXu/hGBChVX0qqhQANBbQW9rT5Xy8szM6dilPFZYr0hm3uAD/ALTn48d5ne255RMOeeLOGtgHOmhUH4c2/wDeeg4eT99S5HJpuHz45xwwSvWpj7lXQja289VFdQ89kjUqw4i9m+62oB3FtLH3mYqriTQ4dckki1wQOshNdLYscxtfMliHGRrC25B7SqYTmy8o8LYqtqNTLtfTt9X8shqUNSi8P4E5I2GUn6jYyeoTiJW+E5fdGUuabam1ieu15L9U4hrnP/Caf7O92KnzUL32tm0y+01K1mLb+l06mNIfOGEw1akaTLmzoKdSw+7l0y+8sy1840hT9ZeEee+UmweJr0GGgbMh6MnS3wN/eeV5PHmkzL0eDL5ViWvnf8hOfW2+m9aNQW0npV5BLRpKJZmkUhTIyBhgBAJWgOCAFWAyIBrAUiA9V3gK0AWgAd4DtOAQgLAyAMBapgbR4TYBKvEMOj6Kcx/MDSbXHn9mnyJ/WXtDlPl5PSWqWFjcfqBPYYbfq8tljcrutwZkw6UrIz3ZkOmaxOktmdq/FlXAVBcFWzKBmzXtr+GZVaGtE2Fl9RmCFvR4cwoMcjB72J7zKyGs8Tw3pIKtcLcfzQzKRgqeZU62Hq+ZZWVAmptYgrludD3los+IVEbDjKfWuhldpFFhwQDoSQL5vzErv/alSf2fTfwixGbh+F//AE9M/qBPI8qP329RxfTanXWcz7dX6SDTBF7XtJzbUNea7c95o5aRXe6g4XFfuq672LA6idPh5Zt69x3H/wDGnlq8Wcq8iCjjcfhKVSotQvWOEpqlxlp3OrfxCfQeLyvDVrdfz/hzJp26Z9k7GCpiMS1ag9HGJTC1A+gNMNYfnNL53NN6QspHb2Hhaen5D+0+aZ57d36Zi1uJdi9M1al4j8P8zAYkd0zD/o1m5xf/ANtWrnjp8+uP1MO1Ul7io4JLdBbv7z28/TzGf+5rvEMEHRMjCpcFsq76HaIa8IdBSCMwOaxHweg/KYskfxDMgzm1xl+Pea0pNorcWd0UgPYKGJF7ZP8A3mGdqPEY5y+UnfX47XhOLA/bGBtmvaE/IXM2A86g2dwQoQkfJ9P6SqZZiylq1SBYAHKApPdu4/KW17StLkHj9yF+10PPpr+8orewGrJ975N5z+Vi8ob3Gyal5WdLHUWbqPboJ5W+Pwl6GLeUEvK9s+Bs7zO9saYDGjZyEmQMMADAVYDqmAFSA1AJNoBwHay6wEJgCYAneA7TgKpgKIGGAI3t1tcQFrrYA7nrDDfPBjlerXxlN6ZsKJzOf4D0HvN/j4525XIyaiYetMHTu5RW9NwFHX3np8cTEPP2t22fE8Ts1h9SLa56S2JZ+hpzHWAPqBuBuL7dpap9nKfMdW4+j/0wabHxLnCs1KnTOS17Gy2JX57+8G2o06wLeoFiG0F7A+xmGNhTFAMyLo2YF09jsA0zEsLEFgwGRrbL94J7k+8v2LbhnBV8qtmXJ1zk6H4HSU2kUh4klOk1KkugFrtqTc6/7SVo/VXX+59FvBmp/wCQw1+uHpj+k8nzI7ep4jeiJxpnt2fo4w00/P4k5jcK4jtrnO1bJRNTomtulupPvN342u76auaHj9OTq2I4nicSrOgqJ+4em1ivf0ja/U9Z76KxXqfX+XJsr/ATjP8Aw7jVbCVPMb9oQPUrVanmXJOwP3R7Srm4/wAmPpOk9w924d9Bbra3xPnHIr27P0zFPof0/WSx/wBqdFfxqhmoOn/y2X8iDebXGtHnG/5U5o6fN7nXhvlY9qeX0hmSx10v/ee53uHlOTH7NdxIZajZbJlPpyi0nDVg9huKZrK4Fjcsba5hsQZiyRziFGj5DFAxfcZjcXO81pSk7wJdAjFrMuoDW/L49phHSvqqQSLZdSNdyISMYYhbnrCUQssCwcFfLzEo2Xprbr8TWvKVY7UeDpO1JLIEZbpUud7Hf9OsnjsvmOjdV0YjLZumU7e4J6ibGSvlCNLal5I8ePDn9jxBrUwfIrszBd8jfe17dh0nm+Zh7eh4uWJhy0nUdiLica1NOlWwDKdJTBQJfCifYhIJwWGWGABgKsAlJgIxgNmAimA4xgSK51gCDAEwBJ1gOJAJIBdICExpjZBvf2mGYO08MzFaaasxk4rM+kZmIerfCHk79jw1MkfvQc9f3V/pH+09HxcXUPMcq+7S6RwLBDzM42VrfmZ29REOVudrbjKKKrAbsJR9rJno3UpZRY+0t2hT7G9UApMrJSeZGIIsfuBrQhKFhKXqIJvdem/5e8IbS+DY6nTxCipSzrWUgL94ZO5iqxe1OZiqsaKgZrL5bak69DLYFemNNR3U5sxW5Un0r7yuwpKFT1MoOe33gNDqP7S3/i14n9n0r8HR/wCUwwP/AOXp/wBhPKc3p6nhy30rOBM9u99Hgm3sbmXVnUKvto/i3xAU8BXY7N+7Hy2k2/it/l/9tHP1G3GuROSTVFJjVakVUq5Q+qop2X2+Z7flZfGPW3ItPbln2heXlwFalXpqVptZGC613KHNfN/ebODJ+TF3MTP+GKz29aeC3PK8Q4dhcSPvJY66jLp6ux06zwPLxeN5/wDt3otExDb6w0F+pJ/SalfXS/GWqoyk91P9pDDP7a/yrzengnx04H5PFFa3pYlp77FbdXk+VH7OYceAOI02Jm1DShT+aQwH8Vv1MxZIXEU/d2BIJqWuJrSmk0FVWDZzdbDUETCWlzxPhVRiHQBhbfteE4gzg+UsSykhB+ohPRMLwquDqhQi63HUtpeauQxx2f4nystGnTzlioGStrrnOt5VSZ23LRGlHXo0EcKPWlMXIGja9zOhE9NC3UqDnrl/D47CvhygDEM1K41XTW5mjmp5N7Bk08Jcb4ScPVqU2vdGKi4t+nt7zh5sencxX2rGS2nacu0alu76EszCmSiYTgsMsMACYGLANYCNAbMBIDhMCRWEAEEA2EBq0AlgGkBTtMSBEsrPSi0TsgvvYH7tj1/hlNo3LYpOods+z34bHEO2KcDy6H+ETs7Hce+SdzhY/wCXG5mT+HpClwEj1OwUXvrsf06TvRGnDmdr3l3gr5ndlJRho42X3mdsIFOh6xUzXsSNYDn7KTpdtydP84V2hnDqd6lmz6baCTIgXHsePMvqpX03MkTDKNMgWXI2bW99RJKIjtH4mpUipoShCrr+P6piq6VhVGgNgMv0kHe82YUSbUAG4OpOQ/BkLJVFSp5WqAbAAL8neS+lX/J9DvAmuWwdAHRvJQfoJ5fnvR8J1K08tP8Ac9R9FAm5E9Nev90uXfaBxFsGyD7zC35T0Pw9Ym/l/DmclrHhXgWp56zC48pbHfMVGwHedHnW+mhWELxZw9LFYfP5ZWpSBrCmRe+bQnX2lfxWSfOYTtDV/sh8QFGpjMCPMNJ74pQ1xpsVXtr0Ex8xjrqLRHfpbgtO9PT7KT2A0062O36TxuDcWmJdzH6PVKXpPwZmZ/8AJCrK8kfaU4MrVaVxrrlb37T2+Cd1h5jl/wBzzxjeEHPem2awNh/H2m/VzJa/hsC13zKQRc/n1k5YhJwuOytT1Bvf02lMwt+k7ifMlyQ6gjJpYCQRhY/8VZqPp0pj6vmE4UtDj9S9wSLHTUwsg1T5urg3LnNmOkqmEDnEMc1dC2c5gdR0/OR8UtyovJb1+r6pnSJ2s+XKxOgGVvg7y6lepSrvbgP2juQsy/tdIetPrsP+Sfp/Md5xuXR2uNf6l5yaebvXUuzSwWEzE6Z+xATCRYGGAy8AhAeEAWgMtASAYgTawgNjaArQG7QFUQFptAP2kbegNPWV1nTMwkcN4W1aolJQS7OAvsT1m9ip5S1Ml/Hb2hy7y8uCw1HDoMoVQza7Ofq+QxnpePi8Yec5GTyXOHxQzGzMmlyT6xm9gek3dNWJbXwnmWt5Z8wB/LXOtvSGXbUdfiY0ztLTjlAtTz0yqnU5RfUxo2kY7iGDGqmpmU6+m2+3zMHsxg8Zhc4Nnvv7SSdU3EY/h5qMapcqfu5dj8ycFvSPWxGCt6KRDA3Fzb0/99JJrSh1eDU6hW1ghBI9Wt/cTMJSrquGFiAbhDbe+0siVUwxcCWymkGufqzaa+0ywvsfTSkVVdajFSAdve5ieo0jEdvc/gNxA1MNh2IAOXLptoNZ5znend4c9uxrPJ2j9nq6zuossv30piO5cV+0PiR5dBbkZgxt8T1Hwv8AycvknvDfDOGYWJpCjTZQR1bfL3PtLuffctOkLbxDbIlG1NSajFC50CpbTN2+JpfG2/8AJK60dOe0eFPR4lgalFsik2rZVsMh+6SO87HK/wDJjt0qwz29DU6YNm31OU9we/x0nhp/W/bvY56FXNlPsI1uynK8i/at4gUGGdelVtPkdZ7Tid1ea5f9zzHicQUK2OUljVNunsff2nUrDmWlKwXE86+o65/V8NtLJhiJQMVhwK5K2sg6+8pstLVKgkg5iyaA7SliD/Cr1FanfRhnt00hOFCmIubG4FyAfjvCcFo1bFsxsya2I3VtiO8x0nEJHBca371e5swt/aOmfFAZypFwd9f8o6NGn9SsHuApvp1P3R/rLKzDHpX8Swfm0HSoFu4Kt1GTp+k0M9dtvFfTxjzty6cLialKxyhiUPde/wATzufHqXax23G4a67Tmz1Lar2PPJrGBoBGA06wFgOgwEYwGWgIBAcECdXMBkQFYwAEAoA04GVDp+czEIzOhrqx7KJTaNSnWdw7J9m7k7zsScU49FEaX2J7zucOu3F5d9Rp6FxBYkswuGbT4E9FEah5/uZJ5ZCWG7Np8GSGxY6rejY6ZFCtbczOjavxOIWwILaOn6W1jRsIxm+p1Y79pGWNrjgNMHOSdhpCyLKynXzanXXfvrJwxayW+JDONNANfiTa8ymcBy1KwXUDW0lKUTs5wrGU6dSuhW+U3F+sgnoPF+YH0yjKJfVRKRh6gZFcnM5YfkJC5V7Q+yriycBQW9z51X9L6Tgc2OpdriT29FU955PJ7erx91OON7SyrH285/aexuWvw9Qd6dQmev8AhK/3OVytTMabRyXVqvhabBgrKh8sdzbrJfIVitpiP/bVp22DH0r4enRxOvm+qo34WBuJwuFvztMe4bE+nP8AjvA6tJ6jGrpVZTTXqoXQAfInoePfzpZo4p7dx4PVzJTO1kUEdzbUzxXJ/XLp36TuDuNb0v8ABmxjruYUZHjj7WHEAq4YHXO5B/y/rPX8SNVea5c/s8y16JVrtrmNj7N93+k6tYcyT9E3v0G/5rLJhiDJpmzOdm2lF46XbPClex6ZZrswZwjKoXL9TXTe28JQpcbvY/jsfUPu/wCsLIQeJcQC1GJbMCtgBrlAGkom3bYhO5SxZDK/+JnFyO0x5GmwcX4IwCu5Cq93+LdI8mUfE8PooT5jllZRky923vHmhaCUTTBKooOZAgze3WT9oRbTzz9pDlsOgxKpapRfyqwX/wCB+L9Zy+Tj+3W41tzr/wCv9vOFSlsOp9S/yzzuSupdqrAZFMqwDMACIGGAawEaA0YCrAKBLxL6wGg0BSYAgwFUwCRYCVD/AEkZtMdwzFPKdSOlSzNYXs9hpvc6AfN5bip+T2pyz+PqHtLwq5RfBcOVTSLVXAz26Zhdbe9p6fjYYrDzubJ+Se17WwNWllDjQjTS9r95v2aWvEqHKQoBcizD5Gpv7SEXn0TWPax41jmdkC5Rc5yo3ttaXRO1MxpXcQxQVmVbj0liW7yUsI+CxgtuH0udNj7SEp+O2ycKxJYVFKqCEvpEEVUuDN9M1pJiYP8Anm7ai+Ww03k1fituF1yCGUeqmBv773jZHSo47iWFRaoIHruexvuD7TGmdrDEYn94SLMCux2vJxbSExtN5dq5SysuYtsi72O5X4lmt9o609b/AGR+KA0no3s1FyQeignZ/wCKcLmx06vFnt6qQ9Z4/J/c9ZinobHr210konSce+3mD7W9QmtgbWH7qoSeo16T3XwFNxZxuVOpNeFnN7vlU+pwiKiLp6V3a50vadLncaupmZ6aeO87dmw+Ko4qn9ZISpYKCCxYbg+wnjIpbDkmIbm9w1PmjiNGqSiupqI4IFjmCje06nH3SP8AbT/tl0XkPHGphqbEajMD302nnudjiLzLtcefKFxxAemp2yE/naUcfJNpWcikRG3iv7TVE1MRhl9N6aeblPW+mvtPbcf08lyO7PPvEKFiyvmupv8ALnb8hOlVz7QYcWU30FiAepLbyUyRDZV4RQGHo5nI3zE/0lFrbXaVdXDUlIK1AeljtaV6NMo8doo6K1Km4Vrluo+JnxZROM8Xwq1SThhlc5m9vw5fnrJeLO2pcd5xwwqGoKKjTKV+7Ne1IXVvKfg+a6VIrUpIB6LkH6Ax6W7TXmFu5ScXxpsRTJuWYnNlH0g9AP4TEQjNtKp6rBbEEX/Ox627W6TNq6Vecyf+pgSdlAFvbr8mbNIQ+1ZzXwqnXpuKg/dOhV8v1E20X9bTWz16b+G2nirmbgz4etUouCHRjf8AkJ9AX8t55nLTt6GlomNwqbzUlZuSK0lWsSzseaV5P1Z2QGQrO4SKZMEkDDAaaAOeAamBMxW8BoQFgCIBLAcBgC8eO+mYtrt0HwW5ROIxaOwvTpHOR0NT8M6PHx9uZysvT12/EKmXQkMhClRsexPwJ6HFHThb7ScPx2ojX9NQW1zfdl0q7SsOE8XpvUZ6qCwUZFTdh1kIg30A1sNUrFj/AOXQA2DfUy/w/nL4USqsdy+5w9eujL5YDAM3aJIVvDuWq7U6ZGVg6ggpbp3le10Q3PgXKeIJqNl08m3Te0zEoq/AcnVltd6Y30JFxr1k4RDW5eqh7mpTt1tvaS2gs+V8EP3ovmupt+QkhVHg7tZfKLZgSPa0GjOFWyWdSrXt+kB3gtR1ro1M+pjkZztSv0PzLYnpjT1V9mfDJh8TWpB8/m2LDqzD7w9hOVy69OhxnsXDG6ieOy17eswx0NxK4hO3TzT9qXCFq+GIW4RGH6z6B/8AH+qy8/y7dub1eK1qT0Ew9DzCiZ3pjS6gXJZuluneelyxE73LQxz26LyN4hYdqfmiktEVCFOViXL3sQynYe4nm78KfOZjv/bb8278aWld6gppnFPJnHc9Zz8dJV2ntsvhPjwadSnfMUI16DN0nH59e3X4k9Nr409qbDvcTm8On7NjlW6fP/7RfHy3E8ytYpS8i3wdP6z3WGuqvH5bbloA4kCpFVfWou3z0/pNuGtMK7j3CaZNOklW7GzkfOtvyiZYiCU0uWpnUBf7CVTC3bV6jufUtgFMjAHGPoG+okg+noPeSFdzvj3uiEFLgXPz9MmOZ8x1P3lOldru1vnLrNC9+25FOm38DUeoAkstiA22nQ+0p2lpuHBeL3a7KADr6faThVMBxVUKWUAm5zHN0v2kpK1LTRS2h1ttL6SxNUo4YFbH6QPMt3ftF6+Syk6efvtCcj3UYtB6k9NU23B2/ScfPh626uDL3qXnwzzeSNOzGpYoilmdCjL2hPTBIU9JR6LJsipwFgMtAbY6mA6kCTihrAZIgGIAgQFpiAZ/Ef6QHKVNjYAXuRYdSekuwxu2lOSdQ9deE/KK4PCK5T1VFFZu4c6Wnex49PN8jLtvNB81tMpKG+u57zo1adZ2xqZsbdSP6Scs3lc4DCGmvmCwqAHKp2YHQ2ERDG+lDiACSToSMr5tTl39HY37S1UPCY90UqCxQoTlIutxsLSFllXO+FcXfM4D1B6joCVA12A7Sra2XVOAYtyznzHt+zqLZza/e3eZhBTpXqKw9TG/c3k4lA4uNbObm1tZPaDYeX+LOGNnFijfd9pNM9hObK6WyspCjU26H3gRqHEvNqkVSLH1C2kDOJ8aA0UAXGUNawX3buexkontCZde8EOaVp4rC1tQKX7txfVy+gb4E1+RTcNrj27fQHg1XMlr/dH+s8dnrqXrePfcJeX6b9P7zWiF95cT8YeGGrW12VTPafD38ay89ya9tE5kwKjDOxzKhWmuamP3oy7k21yjqO071M0TfUtKsNOflUC1ajkWmo8zzzUs2mufyex2+ZdjvE2mJ+yZ7blwrnP9ooq6vRph2sC9QCpWqroHNP7i+3WcyuDVp/7qGbOl+DXE7vWUAFt6jjaow2yjsO84PyeKKxEupxbN55wxwWkwN728wW/h1b8pyOLT91vLt+r5t888ZOJ4hiqptZqpyHoFGk9pjj9Xk7W3KixZbW7Bh/X9ZKeiO1fga7EVHYr9a5TbWw6AzETs0saGIGaqQL5lmZ9IxPaixeIOQjIN5XC1T4nHNtbKLf1mWFNzGpBY5i2i2ub/AD+n9JKWXEuYeNlseoLGyADQ99P1nAyZP3mHYpX9Yda4cygC1yuUBrbm8spbaq0LzhrBStruT9KrqR8ibEKZhvFXgVSqqkhVK7AmzG/t1ko7PTKfL+Wxd7H8JGX+snE6Rk9W/ZVZCwN9tDdb/wCcsi22FdzHw2lUpVUYKUfTUX0MxevlWVuO2ph4e585SbCYmtRA0BzU79Vb/QTynJw629BTLExuWr5bE/E5lY1LbrO4FL7dwjYshEMx6BUmWRUxAcEBpoGWgZaBLxW8BkiAUAM0MTIkMzMaRi0ejivqOoOi/MhFonpZMTHbqXgR4atjK4qst0otqL2FxsJ0+Lht5bc7lZaxXX29O8XpqgWh6s31FRqFt0vPQRV5nJEyh0fMuGysBsb9O0uhikTHtL4S7llU2uSdL/pJJWja64pxi3otmZAADta+497SXpUrMUqnVmJCmwOxI307yUTEsShY6pcizMFZSQb9R0PaVX6XY+3LuFVP/MVKZJur663+s6TWi8L7UmHTeE1mRwpNs3p3l0NaZWNZcuYn7psJncGt9oVa+jH7x1+JdEK96lsfKr5/NFhZEbX5GkltZtVYOsdAw0OhI6a6TOzyFxGiLXXdTYe8M7M/tIekWI9I1YdWI7fExHtRaN+mx8j8yqrqc2gsQ1rZCuy263ll48o6SxT4z2+j/g7zaMVhaDhrtkAfsp7E955Tl4pr3L0/GzRPTouYfpOH+SInTrTHTlXOXqxVUdguntaen+OyRWsuJyO5V+KwqllptS9NSmwpMDo2nrDD4m9GWYt1P+2pWjmvN3KjB2zNTpqMMtNGC3XLm0Ur+K/WdfiXnymYVXq5O3BHoY9hgsJnFGlmx37U1lqaf42Hc6KB2E61Ziv90+5/XX1/tCY36dw8AOYicWFNlzUnIQHMB2sRpOD8zgn8e/8ALo8f9fboXjVzL+yYGvWOuSkVB/iqiwH9Z5nixu+oY5V4mNQ+c2FoG13bQsc3cMTe3uPeetj9Y7ecmsxIOOuFXKujNt1vKrTtOOjZW+VcjABbubHeI6ZlMwKMA4ym2UHQa2llrRpXEdqWqu3pe3xKItC/wlU4nAM59INg43NtZdFd+kZjSi4hkDjM/oQkMd7ZvbraZt1DNY3LzjzEPK4i4zZg7+n+X7vxPI5L/wDkl6SlJ/HDvXJdSmVU1b5bfvADr7ATdxztpZI03PCcaporJTQOt9HT01F7Xbr8zb21ul5wXmKrWUUdLi/k1D9fvmaTpMI3VWOSoWKlnqEGxYt6Qf8ASJV9geqQhW4dg2mlhb2iIllMwONzXVhdW0J7TZiWNuQ+OHJ37VSOIpKPPoXXKPvU+rX6kDpOXysXlHTewZNTqfTzNVpWIUf10nnL45q7eO2zbC0hva6xbTBUDwkKmYDgMBp4CZoGZoEzFbwGhAKAzaR3qWJjcHVWWTO4VVjUpGCwxdvLAuzkIvsW6yOLHuy7Jk1D2N4bcqnCYVaR9ICqajbEtvPVYKaq8tyL7s25+aEGosTtczbaezmG5xS1mUOew2/OTgXXB8RQcFmpLTI2IOskIQ4TSqs7U3DFb3LGxBO1u9olVHtT4jhtVBf/ABchsXOynvFErQ1XieN12KLYuQfvAb2+ZDNPS3DHbjHKXFnbiNTKCaZLNY7i205lJ3Lo5o/WHdODuBUouQWLEkjsTtOnSOnJtHa34iCM2YMMzbdpVMdr6x0GnSFwPVtoJs1nprXr2m8KquCFXTzA4J+NphhUYusabBS/3dfmSgWOCxgy6te63/OSgRmcIzEuMj2svbvITKdYPUMSUcX+kj0279JdSzFoevfslc+ui1KFRrJoVQ/VUcnXL7ATm8zH5w3OLfxl7Gw7ekAfTYZe9ut/eeNth/bt6qMm66hzDmo2xdf+VZ6Lh0jx25OWO1lw7EUz5a1BspKsN/cSWWZrMzDFI21/i/Jwuaq1MwYk2fYKdhrNzj8qY1CrJVxPnHDPhqmI83LWVqZ8mhU0DuTpSzC11I13no4zRea6n20a9SjeFvFv2fG4eqKZpIyhaiA+kFt1F9bLsJv/ACGH8nH02ovptv2t+cWp4ShSGtPHOyt3UU9QZ4biY/G8tfJd5nrYelUVbWVgm3f3nevO2hedy0CnxNVxNm1KnQdJWg2JuZ1zHPnAyna0CZhOYKfrK57eWNWtYfMwzE6aPxfnh6drEWN+kr8e2zWzWDx92Dvm2BI6azcpOoV37azj+LBVNZz6VBZgepE08+XTZwY9vOnHuMmtiWrdMwK/F55C8/vMvSRGqOzcscbvTSx1ZgLflOnis5eWHQOFX116WH8p3P5Tc20dLvg3FMtgdr5Tbex2IkqMy2fiNVGIA9KEZR3LDf8AWXISjpQUgZj/ACr1HzJwhJ7DKKbLm01Fl/F7STEQg8c4GtmKocjklf5h9SzE1WepeU/Grkr9mqisotTqsTYfdbqJ5/l107fFv9Oc0gAbb32nEjqXSt6AhljEMMJFSA5mgBSFjc7QMxdQFrja0BuBNxS6wGSIBQAt27/0ldoZg6rC9pmk7li8ajbsHgtyGzWxjrmsbU1I0bu3yvSdvj4tuPyMunojjHDKhRRnIFgWUfeB7/E7dY1Dh2nc7QDyoDlsx01kkNrOlw1EBCi5ZgWB2sOt+8mbT+J4umoyJTKlRdjfX2yjreSNqdq9hfL6iNNbfFwOomJRj2bfi1VUyGoWU/UCLWkqwttCg505qVaOaoi+Z9NP/wCnbU/M0+TbUNjj17eb+T+ZWpY4vm+p2Bv1ufSJxsWTVnXyY91d/wCDcyVaLAuoZ2sVU7BQb3E7uK8TDiZKal0s8/LWAYqoNwLDUbTFpSoAcYuWP/SBbv1HvLqz0ru2Lk6tQ85aT52sC2YjX4koayHx7F4TPUYUrtmtZtgOlvmSgVwxdGwPlquu19L/AIfiThldYXEYUpY0EdmYKLna/UfEoutpKpxFCgtaomcsUFwjaAA7ke46TFLM3jpd8qc/1KNek1EXqYbK9NibZkv6iw/EB0l96+UKKW1L6SeFnOFPGYWnVRswdVYN1/iv2sbieX5uKaTt6HjZd9Na52xWXE19BqFA99Jt8Pfizlt2teHrTCUaxBJp6EjW+boR7RnrPlMSzSejmJxNLGU6gBOh8uzekAjsR0lWOs1neumL+nPebeU81MCpT80n90iDVaR3DB9yfedjHmiL1lzprpxfm2g1OtRa5RhVRLdDlNrH57z297RbjoTLWvtHcdbEcRCrVvh6NCllTdVqm2YD5nja49WnbUvZyfj2NKK5vZx26D8I9pcpidtP4XRznzPvE7zLK6p1AQxIBNiN4GYXHAUqt9Lpa3xtEDnONxBd1UMTZcxHY9oXUZxGqEpquuZmuQNviT3qEvtzDxf4wRRRFsBUJvrrYbief5eTTtcWm3H9NbdbW+BPP+W5da0ah0rw/wAZfKLfS1/edLFZzslXXsFi9M35ZR+HqPznSrO2jNVslexS31H6Qdvk/wAvSXwqlteA4ZVqplyu7f8AxAPRT/ivJxKGk7D8n1AUz1AQd6im/wCYEnEozCbXFGlc1XNTIR5bdQe9u8lEsRHZvBc7p6l8supuy5h9BG5H83WbEdlunJfGvCrisDWZaYDoMyqO/U/NpyeXj6b3FvG4eUEA9J7Lp89jPMWp27xEEilBSsyyFTAcBgA8ABAWBPxW8Bh4CgwEp/ePYSWulUz2cw1ItkVR6nIH9ZVir+yd5/V7m8PeUzRoUKRF1ootR/hhdrz1vGr08tyLdrfEVXqO7JTJW/oPTL0m1M9tb/iYw9C97mx7TKnafwrhAZiz5iij1Bf7ycCvx+EBcEsdTYfw/hvJG0XjOg1+safPvIynVTV0LZR1P1fG8nVfMOQeNPMYBTpYED4GhM5XMt03ePHbhNPEEMG6hsx+L6TzEZZizveETDvfK3PNHEUVLkCsoC/lO/x8m4cPkU1K/wCFY0oWsfQBmU+06G9tJtvAeMq4HqFyL/pNiqi8t05axA80PnN7WlkKTHHHAqN1JN29u0lAjGlnXa1hc/zf+0nALhb5crHYG4PcjeZtXpGLdmOeaZqEV0GVtCf4gvT85o+pbM9wa4RxMtlIIViS35W1SdCvcNP1L1b9kXxXOHqjB1W/d1dKXsSfpE53MwedYh1eLbt2rxO4qq48rfQBCf0lvx3H8scW/wBtjLbttHLfFaLEU/UfTe4F1N/9JTy6WjtPHZdY/Ak0Xp01UaXDbXt9789pzK3/AG2stKBTFQogc5TaxVdTYff/AN5K9tZI0rtV5v8AtP1vLUimALVabH8dxsbdjPZcfLP4I3PbUyPP612qM+cklvWfnoJpR3MufaGscexAdW112b5kLRpCDGAwRSmtusiyWvXVVvfrMig5h4zemUXc2/pvMSlWO1VwfgrMQ4F8x0/KQ22oqbxmBqOTU2Qd/wAQNpOZ6Vx7cA8WMVmxTIGzLTAIA9/qnl+bPb0XFjrbTabC9xtOLE9ujZsHJXFDTrqCbBmtc7Cb+KWpkh6C5doq7WHpAF852M6+OXOvDbeF8cw6Ag2NQ3CEi6v+fSbTVbJwPnU3y0l/Z9AHucy1Lb2HvMwxLOI49nrMUvkIzWGgXvp0k4QlU1uEG6kvdWN99omSPadh6CB0UtoQ23WbGK21WZTcY4GL5QCVOhB2ynf+kjyK7hLj27eUPFblL9kxlamv+G5z0fdetvznmMtNS9RjncQ1EGaNoXlMiBWA4IANAbEBYE/FbwGWgEBAaJF+txuOhHvI97Z61t0jwP5cFfHKzi6UVLEHadPBjiXN5GTUah6rTjjLTugKmowU319A/wArTv441HTz2SdyncO47ifVT8xBTG3osSO2btLYjtXWVlw/EqylSFDdXI1/KSW6hcHA0UpWp1yrsPVfY/7TLHjDXzy8VBYVPMO9h1g8YafxwVgxJXKENyfq/W0j4T7V7jbT+K8xsrWBJJ9Vx6bA6bGYvOobeOYmXCvFPjvmYnKNVw65fZi2us87yrTZ3MEREf7aNn2HfW/z0/KcSYmJ7dOJiYbZ4ZIGxlJDaxzA366dZ1uPMw5fIrEw7dheTXUfWSFY6X3Xt8Tt0nbi2XXBOE5yVUhGDem2n5fBlkTKvUL3gvMRpVPLdbMGtm6S+LKvFvPEaKMf4ioOYfe9pbWyqaoeNwL5dAQM19OotLomFMxKFTNgu9tdD93WRmZW1iGx8dwyvSogbAa2G56AyERCUtFqYXyiDbKM3XpLYnSEw2vgOJem4rU2P7sqyspuQ1xtI2n+Uo3Hp3PjXi6MZi6jgEPTpUFKk6H0jM5PU36bzscOla08YXxMzLufJ/MVIpSzMVdQCjIfQ19ww/uJpc3DMz16bVJb9gq2JL3qZXRzoU0VU6CebnHFWxBa/DqhreYHyovq1O6j/l/nMRXvv2zaXmj7QmOWri3RmFgB6u5Ow/Kehw9UiGheXB+ZMLUoLuLN16xbr01JVOF4fhyAKmZmb1XDW/X3mtuUVu/BaOUBAxt3cSUENS5jwdJGWkX662P4t7/EnCzSuwxoU6hyjORoM2ot3/OYt6SiEavzIyFsqhRY5bbD4mKQxMtSr4moxUZjluSQDp+crzTqOluKNz2868zN/wCYqm+uZhf855Tkz29JgjpUATU1GmxPsWe2u9orbUk1ds5T5tapRQBl9K2IJ1PzOjiyOdlo3bgxAw92y2zXN/u+49h1nQidufMaSk5qsCKFI1rG+30n8Y/hboJKNnTYMBj8bVy6fsgJ6qahZezAbScbY6T8UayBvMxVGkBqrtSJCjuV7e0TEnSqHMNZbEvTrsQbEL5Ssh+8ma1riKTNVcxEpVLjruvl1qL0XI/d+sOCvRiR3m/FomO1HqenDftJYGp5tCo4GTysileh7Tg8yP4dviWlxjS+m04nf26xDAwQCMIyR4RMwlHol4WLPE7wiYJgEGgCD/ue0srCq0vRH2cuDMMNWrEXZ6gQd8vf4nZ49XG5Nu+nYcaXZBYBQQU9O620B+TO1WHFtPZr/wAP1cthXqEqoIBtlbvfrpJSV9jp8p40rn8xDSte46D3mGwr65xTD0V6DIul72I9rHWBd8KxFRE10b8d/T8wKXGcxMoe5HqJDMupt+I/PtLrWiKqfDcuTc/cxJTVmNi5BCFvqt3AnC5GfToYsTg+Lx+Zix1JNz7npOPbLt28WOYQsn97/r0/Kat5iZb8RqF5yVjPLxFNr2HmWzfJm3hnTQzw9S06gFxfZAx/Odmk9OJkqrcTQKnMtwyjNb36frNhQPFYktlzuLWux6hj0MRZOYTeB81VKZvU/wAMGwJ+6PxH2MnFlc1265wBVxKDLiaQBTqevaWRdXNFyfDjzEypiKRYnebNZ3CqY0m0vDGsmHdBVp1GBBFjrYb2+JnZpqy8v0jeniUdsxuGBFrd5DaelZhfJ4fUvnPl3zJm119veVXlmIP1uP2K4hSvqJ8xF+6CdH/mE7XDv9Jw9A+G3MlHMiipmp0aYqF2+l2f7t/xXnVy0i9VkS7nwHmxa1B8tQBW9IRTds4+77Tzefj6t6/9rYsm8ycwing89UMrBcoXc+Z0c2+7aaNMcxbr/sLLT08e+KHMa4rGNUAKIoX92b5iw3b4J2nTrOumjeXIeZONPia608/pXpFu1MRtY1KCgrpqBlsdzKNIypOZOP5B6FN9tD1ghWcK4QwzVazEnL6bn8X+kksNUT6SzCw1F/7H85G09JQrcXixkN9xq3sO8UlG0K9Ktix2ABsfylWaemxi9vNfEmu9Qn6vNbTra88nyZ7elwwiE6+56TSmemx9ka423le+1uujmAxTICULElhsZvY9tPJES7nwCiSiiozNopVBfXuG9u87eCNuJyJ06xyxiaRTS1MZgPSLEt1XX7o6e83Yq0/JNxGDJq1DTxGIo5bfTY5j73v/AEk4oeS0bGOyp5gWoFHqzD1P/CfcyUUPJRce5QpspcVDUI1SlX0Rlb6kp5bf4fvKsldJ1lrnDuLUaLilVvQYmwNS+R6Y2WmTsZTFpRmFZ4v4KlicBVNMgmi/mi+t7C2UGaueNujxunllT/379Zwskal24YRK2WCAZhALQxBmE4JaE4WeJhFGgGBALDi5UfxC/vmNpdRr3n29ecn8J/ZKVDD01LEKFY9y4zZvy2nawS4eaZn22IcJrLYstSkuY+vcn8p1ay501O47iBQ6Ien71jZL/wAXYHrJbTiullh+JYx6TBEoNT3qjORcdAP/AJV/vTKShfw1xNZw1XD4fMovmWsVIXoAo0OnWBO4pyCQvlVKj2AFxchfX7+0DW8R4XkZzRxFRXRQqhx+7t89fmVXmZhmt428y+JVev8AtLpWa7UzkuAbH46TgcjHaZdvBqY21JTORekw6dLRBuqLajodZXC6bbS+D4jLUVjsrhj+RvN3HLSyPVPAeLrXR6i2s1IW/KdbFLkZYO1HzXPcD+k349NGfaatJXouLDMCvSNJbVdbBkhlIzDtGmNna3CvQr0S1Nl6XsJntlb8H8Q8VhkC10LIQcrLvf3tLa2Qmu3RuSedkqqU8whmXYtqC28tiyE1PPWVXysxYgZd5OI2rmdI/FuFJWTUXK/0HeT/AB7R8mlhjhWOYF6dTT4kqX8JSizqPKOJpV6IoJifKFNKlTFLb1NlF6Io/iN/r7Tv8fN5Qvjtv/g5zayhERWSq6Z64ffLewq0b6Et1lmXHEwtiHReefEl6GGpXqU89Sr5ZT6yBbrfYHcnvOPbHqS0vKPO/Mzlqj52qec5AbKAAFNrX6W6d5TPTTso+V8C2rMPSdc/aI7Rg5xXiLDRdSDcH2iYYsrKOFsQzepr5ssgxB3iF75Cvl311PeQWKzyNRTzFrm+2mneQtPSdUTF4ZnZiq+m9j8CKM2hS4nCHIX6Nf8AppKs3pfh9vNWNP7yp/8AUb+88nyfb0uGEYHvv0mp9J77YPk3PUakfAllabPN0nwp8NWr1Vq4ijVFJdVOWwadjBh25mfNrqJeneHcrUbplOXNYWdQMoHYzsUx+DkZL+SVxjl21MIihwrksV3t+UuU6OYFLhQBlUjrv+cnBpN8vLcXUi0zPR6RKWL3ZnVgpGXQeruR2yde81bT5LqS1Dn/AIRTxlyyeYE1Vl0K3++PntM1xJy5dxLg1TDUq6NWLUGW4XqPmc/kfq3MEuCVBqb9+nbpPP3ncu1XuCGQTCsA7whITDEGoTgriE4WOJEIo0AhAPBpdlAF2Lpb/wBQl9I2ovH3/t7OfHV3XLRQUSEpgVvqNsgucs7eCjgZraljmvRpq9XE5qjEjzi11t28rvOjrSitdrDl3hDWasSVU/WajZ1q/wAtM7SuLd6TmNQvMPxJmYCk62T0hAlhl/Ce4l+2vNtLOhTuVy3uDrc6juvv7CZV+bYqLU3pAVVzNex1t8X7Fe0ksidmcVygQpzL6NCLmxIGukzFYlrzWYnbUuYeB4WqlWnUoUWRmuxamFqAW2V7Xv7yu/Hizax55q83eJngPkzV8IbrbMKfZR79/brONn4jq4uTv24fisI18trOCLod/wAu85F+PNZ6dTHeNb+kwcv19/Ir5T18tsv62kqY7fwja8a3uHUPBd6t6ys5VEXY7r/DadTFWXOzTDsvCeHiotPIc2hJJFrHt/vOjVzrRC4w/L1QU6p8tQcy/evJqo7RjwYk2K7G9wevaQ2tiE/h/CL0KuYG6HSTiGJRKWANk+qxF7kXFh0kNdsTkiIV68vIG8ykXSpc62NvbSbFax9qJyTPqCf8QxVO+a9Qg3LAf0tI35EUX4+PbId4V4jVmqMBSrMv3rIfSOpmvX5KsTrTc/8Axdtbbfw3idHE5UX1FdSGFj8SX5oyy08nFtjW/JHD2w+MysVCNmU+jOXWroUB+4QNjPQcTVftr1vMe4WfFMLjcPWqUUdUpFQiZTnrrhwcwA6qWOh7CdmbxMOjTuEfiXirWxOIqUv2RadsKaZLG9kH3lPWod824nEyX79KvHftpOI4PiarBrBgbLvYEDQHL0IG56zSteFN8f8ADYMTwiqlMUlAyneRjJENbVo+kTDctX0NbK1rXtcAfMTknfpPUT2Oty6ue61gz2troPmX1iJ9qp3HpHrrQLt512KADfQkTF6RH2nXc+1fQ42BTqhaShLaH735GaUzO9NqKxDV6vEWGYKbDJt3J6y6sahXKj4pmFMAsctjrbTWaWfJpu4a7ebMWoz1Be13c3/PT9ZwMmPzl26X8YRadS5Fhm0tb3lVcW+mbTruXY/Cjw6svn1wuuqIdST006zpYuI5ubk69O98rUv3DiqxHlsAgGlwdgB1nWx08HIyZZuusVxBmVNAmTW1vqHz3mzuLqImapvC64RgRez3bLf6tNZXMaXVnaVVwdKsP3WrWvlJtlN9r9veYiyzSpp4O1Q02UjKRc/iB3B7e3eZtPTGtzpScw8Spi6KhBudO/a3a3XvNWi7x8URLkZdFsL5lP1HsR29pvfk1DG9uZeMvMIw+FNMZfNrNbbXJ+Mf2nB5d/J0cFHnIaThzGnWqW8wmQQFBhGYYYNGyIZYwhLayrmGES8AxAc4bizTqo6/WGW19rXmxjV5PT1n/wAdZFpVKZuzIvxa2s7eCzzeaOx8t8MXEVg9TMQt2yk+m/8ApOhvpCq6xeLqZl0sgJC5T6QPeVa7YtK+4HixayjKSchPsNc/wdryyJUWhd0sXfK2xzBfn47MehkolX4tpwWARVZ3+6QTfb4bu3ZpOJWxCrxvNT5joaiX0vui9ve0nEo2hX1eJUapC2zA/USPp/1mxHbWmey0OE+c2VTTCA+q67t0/wCm2818mPa+mTSuqeG2ESt5n7Nh3tfO7U7kN/CeglePjRb22Z5GjmLwKhfKQDU6DTL/AGlk8WselU8iZarzN4cBQtTDimtQtesoWxb8+spnFpXOWZadU4HiKbOclUXIChTZR8jtKJrpGLzMts5Px7mnWz/csDc9YiJlbM6SuGcTfsPrJ76Sf45R/IteEceJpYjMBa8xPSyJmUjDcwUsyjIT6Oh0/SV2y1q2MfGtdb8BxFKpoKTC5IFz1Pf2nKzc+K+ne43xc29w6Zy54coBmc0hfe5E4GbnzZ6vj/FRGumwYzgmCw6C2RgTY+Xa/wD1d19pz45U7dunx9fTn/MPhRw/EP51M1lqDW1E5Fv/ABd5v4udMOfyfi6z9NK5+xDYCgrurslNgzGn/iXXVAzdu89Rw+fMvH8r46KT1Do/LfHcJxLhbcSVDRxCgK+XWpfY3/hInscOfddvP3rNJc+4pgDVxNFVNOnTal5VI3AYu2vr/PvOPyubWN6dPj4P6npfcE8BMStU+diAGFr2OntaePz/ACUxL0mL/wCP6ja25g8Ha7f4dQ6D9ZZh+T/ky/Ex605hxflavRLJVLgXv6QdfznosHyGO1e5eZ5fxFqW/WOkPg+CObuvufV/rLpyef8Aa5Vsf4/arrUgRWuDcE2+JZWtvtrWy1nqDOGp3pnoNLjvL5mNI1rMztXYiioJv/LEQxedSoebcWPJAW9jTa9hfUbX7TSzU228WTSj8DfCehiKTYquBUOdsqE72Otpr0wL8ud0rGeCnD6wFSpQ8qzWC0/QT89zMfg1LUnky2Dl/k/D4eoqqpKgXUVNSvvfYaTfpTUNack2bJgMNh6jWtlyVB+z32Y9c0laGxSIlH47wlkz5bOmawtqVLfXfsO0rrOjPWOtKTFVCl7a+WLIO4O8TO0KswhZQahYUwozWJ6fxDqt+kRC9bcW4uj0iaTDOAPMJ1YA9+5/D2EsmOkfTQMTX9YdWDaW9WhlMV0x5bQMdxZaCmrW9AFze+hv0lWW2obGOm3mjxH5ybF12c7UhkT3W+889nydu3ix6iP8tVP+k0t7bWhQyS8BVMDCYAHeBkCbWOsBgiAYgJTH1fF19jJRbTFo3Du3hnzWKuFp0mPrpaEncr2nUw5HDzY/2l0TC4001A/w83UdQZ04ybU+Cyw2NyAqFzUj9Q336ye2raNLCgCLGneohNmv0X8PwI2xpuPLqDV6liqeq3e236Se2fEPF+bs3pplzlPqHRg2wPxJbRmFdTrMbhiVX+o9hJwjKbhid7Wt9JH1N8zZrZq2hMw+IZtmyZAc1/vDv/KOvWW72qWLcZdUyOVKkg+nt0v7dpTe/h6SjtW1XpviFNroF1kYyzKfitjw1W1VwR90dVHaXR2lFUXG8Lvq2c9yB0k5xxpmI0g8O5RoNnOXJTOrfx/Mjjxwxeytx/JaE5qR8tL6WO5/ik8kRWEsNJtKuw/JblaqUnZifq/D+U81yuVWkvWcT46b/S+4H4frTCkksbWud/cTx/J+Qny1EvZcX4uIjuG24bgqonpGvtONfk2tL0OHiVoDhmHJbW9u1zMU7bk6q2Ph+GA0CqPm5v8A7zZtXpr2y6bLhaqIt6l1HyoH9bSusTtXOTbnviX4gYEquHLU3atUSnkzKdGNjm12nd4l/GXI5OKLw3Di3HeHcHw//D6K0zi66LZE1XyyL69NN7z2GLmRFNbeUzcHdnnnxL5Yy1abCo6l2DK9zo3cdrbTid5LSnbFPGjdTHGefeNYYKKTJiUUi7k+u0ut8bFo2tw/PzSfG+3ROQvtPBitLFU3p1Nifu3nB5PDnH6ekw8+nI/tdexnH8NXTMWU5h0AOnv7zm0vfH9t2cEWrq0duZcb5Uos5amMp7idvj/KeHUvM834f8vdYc04vwSvSZjlzKSbn2nqOP8AI1ydPGcj4i+KdqTD1Bc3uRsR0v0nVjVo25kxNepTMLynWqglgAL3v1mxSGnklZ4DlZbCiEvvmJGlz0MhkqzSyu5P5KOCqVkezIGJphfu5+3uJnHVDJZvqU/2qmr+kmiSuTZmy9fkdZma9rIr0pKlVmzNqWOluhA/sv8AWYRmNI1HENY/hGp7g/wyuxFphJw3HMg9N8tRgHJ3Ye/Y9przC2LeQuMsBVFW2SmVyhBsxA0/6z1iIThq3E+Y00WtTAvuR0HQGZ9LYRw9Jbim+p3IOpvtf4kJvpZ47hz3nDj37KS9Uhh2vrea988QzjwzMuOc7+I9XGAJcikDovf2M5eXP5Oziw+LT7/6fl2nKyW23KxpiiQr6SKZIFlgYBAQiA2ICwJtbeAyYBCAywubdtb/AOUqt7WxrSw4VxepSbMhIvuJs47ac/JSJdP4H4wZ8qVha1hc7aTp0yw17Yp03zhnMz+pqbBkttuDNmuWs/bn5MNvelrgOcKoBAApra5VtCTfpLonamKzHtt1PiyFFLFwSRYLsV63l2pT3CWlZadyrZ1I9RXX4/MTMqZWmHoMoFSqrZiAUuNMp2Le8thRKw4dhmcM19/q7L8e8lEozCyq1EygkAFty2lyNm//AM7GXRMqpg1Twpf946haY00Oht1Pa/QSzUT7Yj/CPhvqLLYDsdyPaSilYJWD1NPTkVjra+v6SUTEI7lL4VjnLKhOY5gCLaD+bsIm3RuWxcV4nSuKQSzdSPplVJlXade2ucZ4MGzCmbg2zBe38Pv3nP5vI8K9u/8AG4/O3TYMHwjIoVRZcov+K/vPmPyHKtaf1fYvjOLWIjyTRhiDracinlaN2dvJWsT+qRg6djqPSf0mzFYaszKeeHURa28nHXpHUyskajaw3tv2kvOZRtj37aRzR4PUMab1cVXydURio/pL6yr8GvL9mbglA+YlF3q3X11azEqehAJ6TZjJr0ovRpfiDXpYbG4fKSart+zioTmsB1BPS0s/qLw1JxRM9uvcO4Ph69FFrBXyWOu8nXmTVfl4lLVQ+KeGNFrtSOS/S/8AlNyPlba08/l+DpllpeM8B6VR85rMCDe1pRfmzf23eL8X/TdxO298vcqJRUILn5nKy3mZ6h3ony99NhPD1ttaUxjmW3W1YjUmuIcrqwta4O4m5jyTi9S5/JwUyNH5j5ESj+9VQVUgsvX5+BO/wPk7WyRW3p4n5L4uK45tX2rsJTRA1RmzKWGRV6j29p9AxZK2jqXzrNjtX3C54uqMhelplKswG233j0mMnSvHqWpYbE+ZmBtofrXW99rfExjsZI0irihh6yMBdb2cA/Ue57H+8lZCtpS+P01U+ac4Wo30gfUfbt8Sudr6ztBNLzPp3UXsNlHd5Ha+tIknFKvkKfMAZ2Gir0B2cfEjrfpKaxVR4jmMVkyOQGH0DqpH3/5m2ImNxDHv01vjPGECt5rIpbRi5sNO01b5ax9raUtP04zzN4pojFcLfN1Y7aaaTmZM0fUuhjwz7lzLjHHqtd89RyxPQn0zmXyy6dMcQry2pP8ATpNObTLdiIhgMzCi/wDgokka+imExwMgCYAQMgT6+8Bh4CiABkZDlOIALrLINL7l7m+th2BDekHUEXBHUW9+/STrOpV3jcO7coY7B48Ky1PLZR6qDt6ie6t974nSxZXJyUXeO4SUIZa10vopNivsR0nRjK0JpO0zAcWFID1LYsL6yNsq2uNeYvxQpebk8wMLAEE6C3SZjKqtjWeA8RMOQbVVBvdUv6WPvLoyq5xDXnVC1yUfXY2tNiuRTONYca5uvTVQMobcDbSZm20fDSDT4rmKkHYWiJYmF1TYGxa1yLKRvJxKEw2Xleoql23uPUT2G8lJHtX4qvnZnDHsPiXUtqFGaPOTXCGbz8qk2QB2/OeP+Wybe8+B407iW9DiA6b21ngPL9n1iMfjVCxHEjsEJ9+hk5lCttQfp4l8tsp01teVTLM3UuO4xUVszU2X4N5OpF0ilza5F8jFf4Vu1/8ASbERtC99wfw3M1VtEpV3PY0io/8AVJxVTFzfEqPEmW6YNQoBvmqi9+mkuiqNsjhvE+QsXxjEkM3kNhDpkN/3oPtLOtNC1u2+cI4ZxrBH95hBiaQH+KjeoAdcgmlPts1bbwrmCrWUstOsjj7tRClu+h3hs1TcFzA6nLUQj3hswvOGYrKM5cWvsZOJV5I7XlLimYXupHxMbVeJ8VPeQmUfBEx+HVlYMdGBU/nM0yeM7U5cPlXTieNwRo1Wokm1Mkp/IdrT3/xXI8ofM/mON47TeX64zZDmYt90bMTteelyx5Q8Xj6sa47hDTfI+Rra0hS0AJ3zW3yynF+strJHlCrqMTplBVr52PcTZ8+0fHUHOG4lmsly+f6XbXyz3ElvaAeM45qKuiKAWGUsNbX3N/v3/pNe9VtZa9jGdi+ckehQp3IsOh6X7dJXE+Kya+TR+Y8FQFGpUquyFb6g2ZviaObI28ON5r5i5lasSA7mmD6A5JNvecPLfbtUx+Kmc2Heacy2IgIEimW0DIBU4GGAcDIAmAEDIE6qYDDGAQgAxkZBo0QAOsnAMN/2Zi3pGYO4asyEMrFSNiDYj+WZpfSi9Ntgp+IWJAszlh3+838x6mbUZZUTiiQU+YnqaNVK633mZyJRjdA5e4HRqrnJZzY/S1jczdpO4aV47X2A5Hw5CAlwdiL+o/B6Taq17Ns4RyQoKgOct++o+Zt1a0y3qrRSmyIxFRKY0toTfv8AEnPSPs6OGKyk0nUG98p3+I2hMHqKFWphrq5N1zar+uwktoTDbcXUKIqsLOQRdT6Xv0BlkShbqFNUc7owFrAodyT2kMtprDGCvlZM5L40uaqxUk38trHqJ4f5C/k+q/DVisQ2v/xLh8pORlI6bzyU0nb2+TLHiYbmIN6adNsvRtr/AJS6Ky1a22YrYzKb1BUAOlw30/xflITVdEQOlhytmFX9pQ9ZZWpMHa/G1pnMG8sW3Aufi0tmNKif/fWyKQtZ3A6eUf72k6ztRa0Q1LmXxwfJVKBnKoWZcpQiw01NhrL+2rN4c7+zn4uAU8VWcOhfEM5cgsBfZPmRtEwhWYnt6P4P4wKyjVQ3dCJS3IXOM58Wpa9h7ta8Laq/F1EqC7ZfaxELolR1rXvYZB1uDr8SEkzsv/iDIPSBlHcSLBaXNfdSf+oRpPcB/wDFea4Wm9+kqyxqNwnEw0nnviLLVw1Rlv5rmifbTQn2vPR/EZZjW3h/mscTEolCucwUsQwJJK6MCDob/ht0n0jFbyq+V5KeNlhxJRUp02pgjyybON3P3w383SRt02sfasxtLKjeYbEjMtIH1W7E9TNfy7LQ1LiXOLplUIaaMTcfeVbb3/yl0XVeKNwfmxCv72qDlDADqCToR/nE5IXVxtR8QfGAUUy07XIsPYjqfmczk5tN3FiefOYOb6+KOarUY9gpsv5icfJl261McV9QpKjE72/KaM2bVa6NmlIJsEkiWBkAqZgYTAXNAwNAwwAgZAnPAYgEIDbSMhxIgCsnAWZmCWXkPFD2FhJQz4lBEkeKRh+O1aNvKcjuLyUZ9dK5wRPtufCPGBgoWoLn8Xb3m5TkNS/G/h0LljxXo+YPXoRrfvN6mdpXwL6pzMtRmtU2213vNquTya9sfik8N43UVszMQPaTiVMw6Py1zSr5VceajD6Pv/kekntHTZMdWpMRTpuVA1Wk2pU97y2ntXavSr4lVFJarX+mmait0LKLmVczqFnGrqXmTkr7RdbCvXDKai1qzPf8IJnis8eUvd8PP4ah0PgP2g6FU6VAjX2baaM4HYtzNw6twvxCSqFs6FrfUCADNe2PTZxcnpaV+YwRZiCPmUzR0K8hSrzXRpsR5wRui39MsrQvyUjAc8UVbOzo5v8ASCNu5lk49tP+qS+ZvtM4dE8tfJVgNAqKSf0E28XGc/NzHnTxZ8bsTis1FVULUW1lUBvkkW0M6UcNzf63tuH2ecQuCp06FcowrnOaZAOraG59hIX4molvYuVuYh6q4f4c8IexQqvX0E7necC0al6WvonMHhnhFXNTr1Db7pPpt3+RI6TiXOa/L2ViaVZio3DN/aNJ7O4TmenTuEw1aqR9VQfQD2+ZiYNnKPO1DU1Fqk/gA0jxVTYOK8SsHT1bBuD33k4qonLpQcV8bQoIpU1pKfvNoRM/i8ulNuRrtxrxU8YkK07YgGolQNYH31nT4tfCXnubl/JDsfAcSuJoUcSXGWoqkFdywH0n2M9vxcm4fPuVXtacP43ZSqAZ/VdegH4h7zoz2pxTpp2LqE7MWYMTmP3R/B/F3vNeYWT2h4mkr5wCLEepm+kHvf8AH/SU2tpOtduK+I/M2Hw/pwzZ6t7NrpOXlz6dPFiiXJuJcQNR8zk3O46D4nMy5vJvRTxR3a+g6TVmy+sG5iO5WTOmGXxHSrZsStMsDICKYGMYBiAogYYAQMgTnECN1gOCA20wDWZChY2FtM7AlI2xo3UXaY2ycQzOxGxglXjCzyR6JttJR0xPZ+lUI0BsLycXmEJrErbAc0VKZ+om5H6CXVz2hTfBWXVuWuebWLC4YXW86uLJM+3Iy0iJ6dZ5I4olcMykKTqQNx8dpteTVmq+wnFrMVOttj1/XeblJ+2nfav5+5iy8OdVazDOqm2tn+oe95Rnnyjts4fbzPwrlMZXcD001LNf3nDvhq7lMkz3KfyTyAa63IBZm0I00mIwwlbkWhuL+E2IXKaZqZgDfKTbTa0hbiRP0zXmWj7M1eW+LBARVqFb2tY3tIf0Nf4bEfIX/lrWI5S4jUBzGpYNYXFjb5ko4UfwlPPtP2dw3hhiiwzM4BNvrImf6WIVzzJbxy54cLTqqCFa5AIY5ib+5nR4/Hjbl5uZaZ9upcu/Zur16FWpWogKahAI+pUG1jvPVYOJjmO1Nc0ycXw2ODwtcpSWqKWtJ3NnRtjbqfiWZeFi8Z1DZryrRaNK3lpsfWYU6FbyiVGlX0nNPnHO4PhMzWHvOPy5mI3Lp9Hwd4o4HmcSWmbA5VIIPeeZ8LxPbr0zVmGqcz8vNhW/f4sVbdjl/tN2MfXaN+REemrca8VlRfLpuETqQev+cnXFtoX5mvtrlXxaooLGvnv0tr+sl+CVNubH8tR4340uLijTYDXU3b89ZdXB/LQyc3+Jc1xfMmLx3nF6hIXZBp/btNquGGjflW9ba6OXnN21Y9TvaWRjnbRvml6a8COLu+BWkDrQJUX6A76T0HEiYcTkatMy6FhgFKn7pO19bnfXtO19OXMa9IPNvMVGijO5CINxsSew/wBZz8uXTZx1mfbzlzz4v1sRelSPl0NhYat8nvOLlzy7OLDH25wx/wB77/rOdN5s3vHRSdpGYSjsAMjpIlpIBJeSOmZZFIhEDDAQQCKwFgZAUiA3AWBOqGBGvrAcEADvAIQCBgZeBkAGgZeBHxUgkYSGTqwH8LTzOq/iIX9ZmPbFvTs3D+XrBFykeWB07zsYvTjZfaZwzENhXJUm1+kumyjx26JwXja1Rm0v/f2m7ittpZKGuZqJqJkCk3HQXk8iWGHNON4YU6FWmN61kAGrCx6joJoWr261XQOROWRh6KG5JCiTrRr5LOg8J4jVp2sVKFTbqR3vN2tI051rztP4PjSVIdh1Nrfp/wC8l4QxF5RcF5eQllz+vbNvM+EJ+cpNTiVAbUArdGYhr+wH+cx4QTedL3lXheGfEUQ+UvUqpbKtxft8+02cdYhpWmZl7j4D4cZ6C09Bl6gWBHYiXTy4xt3DSZaL4ofZ6DIamGQ1ahBzUb5VNhvM15kW6lfNJjt5v8IvsxV6+MrYriAq01BYUlzEajbTtNTkY65IdLHy9OO+JP8Ax3DYuvQWp+6DHy1IIcKDpc9Bb9Z56/Bjfp0I+Q05fj+UOI4lr4iswBOuplc8KZV3+Q/ytD4HotIO9V2N9tdYpw/HppZOZM9rHh/hzhVUEoD/AFM6WPiRLm5ObZNq8kUA2RVADDQkafF4ycWIhnHybWlw7iHBqmDxlTKL7+kjRgd7d7CaMY9WdOL7q3/lihhnWm+HAJP+Kj6G/WwMnMRCi1278h4anRqVPLBUOfUpFtf4e4nT49oiGpbtd8xcw08NTLsb5Tmt1/Kb18uoa3ht5m8RfEWpj6pY3VAfSg2K9CfeeazZtzLtYsPjH/emnORfS/8AL0HxOda22/SuvYSZCvbNhgyyUahvIpsJgCICwAaAhMDBAMwMvAy8BbwG4CwJtYQGLQDEADvAIQEAgKRrAIQAYQEpiAzi5BJHSGThgXHKGGzYikLXHmKxHwZdjruVGS2nrVMAld3dbLZALfE6+OnTjZLdtYx/A12ItdotHZWejfDOWyM5Q2CHN+k2ManIreeeO4hadDyW8sWfNUHvLr3YxwofD7g/n1C7OXyAEN+I31E1dt/1Ds9OkFAucvsOs28bQy2ScMNWsLenQdz0X4MtlqRqU3gIOZ79Ev8AJ6r8LG5S6VgFxcD6Xzf+rSO09QlYrCEOP4Fv+shaZhLUN5+z5y4a/EcNTv8ASxr290N5d5TpCKRt9RuWOH5aQJGrXJ/Oee5OaduxgpGgY7BgVSvQ0xJYckzG1mSsNS504SlOhVqAaoL/ANZ1MOWbW1Lj2rMPDP2muHkcRNUixxFFGv8AAnV8OmvNphxvKCtrdd5isV2h5yncRwn7tdbhNbSvLWN9LazuFMbBQVUC7Xkq2iFU02StS0pFgcoYnXaRyTEwvx100/xe5YVglUEe1t5zL4/t0vP9dOe8K4K2YGnqR16zTtSdqW7cK4ViTWWsztkp0ypX3PWbuGkqpTMXwDNRqCqc7ureX/Dmmxek6Q328w4zDFHem26MVPyJ5bLE+UvRY5jx2Z/ylOtrfIJko6RmRSUkGXEwkxRAKBkAGgLAAbwCcQEUQMtrAcUQBeADiBPqwGIBiAB3gEIChIGFYCiADQMprAYxkgkjUjDJ0iBufhHSBx1K+wDad5t4Iameenp3gmDC5nJILE2tsLfi+ek7VNOJkrO2VKylbsjG5uLb2/1mZx7Ri+l9wnl1FpOdb1BYD57yUU0jNttZ49yPmp5LZv4ZGazK2vROUuUhhKFigU1GIGm0hGKV05E4YgjQgN7kTbpXTSyfsseHnM1hcXU6n+/yOkuaupha4dgqGp0YZPe4+9+fWZ6TiJVNBz9IA336WjpZESmYnFr5hO5YAH295C0bZncO3fZA5fB4qcRceXSQ02+W2t7TFrxFZj7Zr7e+sZzbTpISWAsMq+56Ae85FuFbJ6dKmaKwoaHNBLF3BU5LZG+sD8R/hM28XDmI0pycmGueI3NZbB1VQXZlt8a7mdLDxPC3lKqcsWh4w8fOZxia9EWuaVIK7D6b22m7fUxqGrdzmlw6p5ZITQW+de05847RO1dVtheVKpoVDmp3YWUE6g+8zG59rZjTXV5fvlSpcEDUrtITWZSiRVuAYbLdazso0ytvm/0iKyTb+AYpaX7NZ0V8h0I1OssmGK2mJaLw7gtEOXUMNduk15x7ld+SG24riwFOwQXK5R89zNzHqqE3amuIBJPtt2tvaX2mswr286eI/D8mKqD/APc+Q3+c8jyMWry7+G8TWGsVDqD0ImjuPTb8ZADeJhEpaQhZo05mQqwFgCXmNs6IWjZpmeNmgZtZlgbGAitAzNAMNAQtAC8CxqQGOsAhAB94BCA4BARhAyADQFQQI+NkEkajDJ4wN78E0U8Rog7ZW/W03eP7amf09Rrhr0tNDUYj4Ca/1nWo495N0cPrcgm/q0/SbcNWVjW9NlXNdbW/P/SYmWYFX42QQq6ud5GFqXjOYigRWVWYG9jJwjKLS5w1P7pP0lkIbPYPmSi7+pWUgWIVfTr2Myo+15Rx+EOGcHP6T+GGYa7SxVBiAgKA9WhfB7FcLpq3+Pa4+4Mzfp2mJnSU121/iv2lcXwSuuGwCpUNezVC/pIK7D85zsmXUtvFh3G0vhf2/uMVsR5lTh9LECgpHlCqVUkffuNyu8vxcjTbnjOsH/7R6klOktfCValSrTH0glQ1/wDDz72EtnkxCi3EmWh+Jf8A9pDUeg1LDYDJVY5SWY6CRyfIdLKcRyrw5+0Vicbi/Ir0UCVVLNrc512tIYuV5Spz8eIh2HE8yubAHKeq/E6vl5Q5GtSaq1KpB1N2GYAdpVrSyZUdSq2octeGDVQjNowsbH9N4FilP90+oIJuPgyMiiqUMt/eRgFmGl5ZA1csA/5tpLfoct8bcEP3FUDViQ3x0vOHyYdbjTDlT9fbScC3UuzE9Apyz6UlYSqFptpJgqwFMwGjIpsgZaAMlCE+xtMjBAQmAYOkAbwEECxqQGICgwBaAqGA8ICNAEwAaAVMQI2MkEoRqQhk8IG6eEdTLj8OR+Kx+DvN7je2jyZ1D1ljblmI9Iva3sO3vOvWHIscwlcZiQTZdxbb2l7X+0ah63ZjfLrb1SO1iHSrgst+5seukzDGycy4oCpa+yBh8mThGZRcPiiQdvpvt1lkIbPBbbEjY2mVa5xClaJX1EVNd+ohKFRUpg2vf6b6d4XQfweFDPT1sepBsdP7j2lV/S+nt5x8S+Oq3FKzK11LqCSNimhyzg57al1sMNl5U5uoUqRWlTLVXZjUqZdCD91R09z1mvTK69KwlYLmGlZxVw7fwfdUHuo7zNsk6SmkNB5oOZyVpkC+bKTY3+Zzb5J2nWkIvJvEvKxdCp9Fqy5h1K311m5xck7c/lUjT17gMUajF7DUmx/gI0/P3nscE7h5TJGpXPCSobc6JYC8tye1UKGpVIqt93XdtRKtpGcq2GgtZgfe8zsS+HY0Gnbt6Tp90bazAr8RXzEaiIDClcy3YXykge8sGvV+Ft5oIBtYnXa5lsDU/Gngw/ZS5+oBfgflOXyq9N7j27h57qm356zzGTqXdrPQKbScMfY2kVkgKwwUCBjTAZJkUyAwCMAGMlCEivMhYAsYBgm0AGa0BRAsqkBiAogCYGJAfEBGgCYAHeAdOBFxcgkjpDJ5YG9+DmELY6mRugLfpOhxI7aHKnp68w6pUHq0bLmt7zrw49jWN4dUpICCv70XA6y1Wo8lvSwbMDcWOn5ytPSlp44k7fSzScK5k/xJs9QFhb0KP6ycISnUqFmYDuBLIRmRU/qqFhoF/tMofa+4pUGTDXNg6t/aE4a55mn/AFWhdA8JSKlqjKWWnc6H6bi2Y+0qv6XVeZ+f+WDSqo/mCoKrVHLD7t2vr8TznJ9urhs2Pgz4amif+eptmH0KhFQHqLzUxupS3SbhuZMMzlatQoifeqi4+dJs+LM3apzrx6gHtRc4kfjAtb/2lOXFCVLtTo4htW6DX+IHpHHrqVHInp7D5B4yKuCoON2pqh+RvPV4OoeWzR2vWJzaGxGl5sX9teDbYN3NlGdpBk3U4FWpgFlyC+977wL7gHKZqtVC1lOVL+WBqbj/ACga4eFinUyv7zMBta9BHSwzE3HxLBW8Z4oxLZQFANpbA594wPfBvr0X+80uVH6tvj/3PO1UzyOX+53K+g05mqUexvMytn0GYYLAFpgNNIpkWARgA0lCEiEyFgC8AxtACpvAUQP/2Q==" alt="Dr. Gemechis Mersha Debela">
        <span class="role">Managing Director &amp; Lead Consultant</span>
        <h3>Dr. Gemechis Mersha Debela</h3>
        <span class="creds">Ph.D. Development Studies · M.Sc. Economics (Policy Analysis) · B.A. Economics</span>
        <p style="font-size:0.88rem; color:var(--clay); font-weight:600; margin:0 0 10px;">Assistant Professor of Development Studies | Development Researcher &amp; Economist</p>
        <p style="font-size:0.85rem; color:var(--text-muted); margin:0 0 10px;">Certified Senior Economic Affairs Analyst Expert and Senior Social Affairs Analyst Expert in Environmental and Social Impact Assessment</p>
        <p>A development economist, policy analyst, and senior academic with over a decade of experience leading postgraduate education, empirical research, and national policy commentary — with technical work spanning climate change adaptation, micro and small enterprise growth, financial inclusion, and poverty reduction.</p>
        <a class="li-link" href="https://www.linkedin.com/in/gemechis-mersha-debela-36a18041" target="_blank" rel="noopener">
          <svg viewBox="0 0 24 24" fill="currentColor"><path d="M20.45 20.45h-3.55v-5.57c0-1.33-.02-3.03-1.85-3.03-1.85 0-2.14 1.45-2.14 2.94v5.66H9.36V9h3.41v1.56h.05c.47-.9 1.63-1.85 3.36-1.85 3.6 0 4.27 2.37 4.27 5.45v6.29zM5.34 7.43a2.06 2.06 0 1 1 0-4.12 2.06 2.06 0 0 1 0 4.12zM7.12 20.45H3.56V9h3.56v11.45z"/></svg>
          LinkedIn Profile
        </a>
      </div>
      <div class="team-card">
        <span class="role">Operations &amp; Property Director / Senior Field Research Coordinator</span>
        <h3>Abdi Mersha Debela</h3>
        <span class="creds">Operations Lead</span>
        <p>Oversees operational logistics, property management, field activity coordination, and administrative operations, ensuring seamless ground deployment for quantitative and qualitative field research teams across regional survey sites.</p>
        <a class="li-link" href="https://www.linkedin.com/in/abdi-mersha-409421122/" target="_blank" rel="noopener">
          <svg viewBox="0 0 24 24" fill="currentColor"><path d="M20.45 20.45h-3.55v-5.57c0-1.33-.02-3.03-1.85-3.03-1.85 0-2.14 1.45-2.14 2.94v5.66H9.36V9h3.41v1.56h.05c.47-.9 1.63-1.85 3.36-1.85 3.6 0 4.27 2.37 4.27 5.45v6.29zM5.34 7.43a2.06 2.06 0 1 1 0-4.12 2.06 2.06 0 0 1 0 4.12zM7.12 20.45H3.56V9h3.56v11.45z"/></svg>
          LinkedIn Profile
        </a>
      </div>
      <div class="team-card">
        <span class="role">Project Assistant &amp; MEAL Coordinator</span>
        <h3>Marta Yohannes</h3>
        <span class="creds">Diplomas in Medical Laboratory Technology &amp; Surveying · MEAL &amp; Project Management</span>
        <p>Brings over ten years of multidisciplinary expertise in administrative coordination, laboratory program support, and MEAL logistics — including procurement coordination, travel and training logistics, event management, and site-level expenditure systems.</p>
      </div>
      <div class="team-card">
        <span class="role">Senior Environmental Expert &amp; Environmental Management Specialist</span>
        <h3>Dr. Keneni Alemu Hailu</h3>
        <span class="creds">Ph.D. Water &amp; Wastewater Treatment Technology</span>
        <p>Brings over 13 years of academic, research, and consultancy experience in environmental management, water and wastewater treatment technologies, and environmental and social impact assessment (ESIA). Currently a Lecturer and Researcher at Adama Science and Technology University (ASTU), coordinating postgraduate programs in Water Supply and Environmental Engineering, alongside extensive work as a Senior Environmental and Social Safeguard Specialist across government institutions, universities, and international projects in Ethiopia.</p>
        <a class="li-link" href="https://www.linkedin.com/in/keneni-alemu-7669a962/" target="_blank" rel="noopener">
          <svg viewBox="0 0 24 24" fill="currentColor"><path d="M20.45 20.45h-3.55v-5.57c0-1.33-.02-3.03-1.85-3.03-1.85 0-2.14 1.45-2.14 2.94v5.66H9.36V9h3.41v1.56h.05c.47-.9 1.63-1.85 3.36-1.85 3.6 0 4.27 2.37 4.27 5.45v6.29zM5.34 7.43a2.06 2.06 0 1 1 0-4.12 2.06 2.06 0 0 1 0 4.12zM7.12 20.45H3.56V9h3.56v11.45z"/></svg>
          LinkedIn Profile
        </a>
      </div>
      <div class="team-card">
        <span class="role">Gender Specialist &amp; Program Researcher</span>
        <h3>Dr. Engdasew Feleke Lemma</h3>
        <span class="creds">Gender &amp; Social Development Specialist</span>
        <p>Brings over 15 years of experience across academia, research organizations, and international NGOs (FHI360, IRC, PSI Ethiopia, KNCV), focusing on women's empowerment, gender equality, and social development. Expertise spans managing and evaluating programs on gender-based violence, harmful traditional practices, adolescent girls' challenges, and the gendered impacts of water insecurity, food security, and climate resilience, with extensive work among female sex workers, refugees, IDPs, and smallholder farmers — combining qualitative and quantitative research with program leadership to influence policy and practice.</p>
        <a class="li-link" href="https://www.linkedin.com/in/engdasew-feleke-31532541/" target="_blank" rel="noopener">
          <svg viewBox="0 0 24 24" fill="currentColor"><path d="M20.45 20.45h-3.55v-5.57c0-1.33-.02-3.03-1.85-3.03-1.85 0-2.14 1.45-2.14 2.94v5.66H9.36V9h3.41v1.56h.05c.47-.9 1.63-1.85 3.36-1.85 3.6 0 4.27 2.37 4.27 5.45v6.29zM5.34 7.43a2.06 2.06 0 1 1 0-4.12 2.06 2.06 0 0 1 0 4.12zM7.12 20.45H3.56V9h3.56v11.45z"/></svg>
          LinkedIn Profile
        </a>
      </div>
      <div class="team-card">
        <span class="role">Economist &amp; Data Scientist</span>
        <h3>Dr. Yonatan Desalegn Enaro</h3>
        <span class="creds">Ph.D. Economics · Impact Evaluation &amp; M&amp;E Specialist</span>
        <p>Brings over 15 years of professional experience in impact evaluation, data science, monitoring and evaluation of development interventions, and economic policy research across various sectors — combining rigorous economic analysis with advanced quantitative methods including data management, statistical analysis, and programming in Stata, R, Python, SQL, GAMS, SPSS, and Power BI. Experienced in survey design and digital data collection (ODK, KoboToolbox, SurveyCTO, Qualtrics, Survey Solutions, REDCap) as well as qualitative and spatial data analysis using NVivo, MAXQDA, ArcGIS, and QGIS.</p>
        <a class="li-link" href="https://yambs4.github.io/" target="_blank" rel="noopener">
          <svg viewBox="0 0 24 24" fill="currentColor"><path d="M18.36 5.64a9 9 0 1 1-12.72 0M12 2v10"/></svg>
          Personal Website
        </a>
      </div>
    </div>
    <div class="network-note">
      <h4>Associate Senior Consultants &amp; Research Network</h4>
      <p>We draw on an extensive network of senior academic researchers, econometricians, environmental specialists, and subject-matter experts across Ethiopia and the Horn of Africa.</p>
      <div class="network-tags">
        <span>Applied Econometrics &amp; Quantitative Analysis</span>
        <span>Environmental &amp; Social Assessment (ESIA)</span>
        <span>Micro-Enterprise &amp; Local Economic Development</span>
        <span>Field Survey Management (CSPro, KoboToolbox, ODK)</span>
      </div>
    </div>
  </div>
</section>

<section id="clients" class="on-ink">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">Target Clients</span>
      <h2>Who we work with.</h2>
    </div>
    <div class="clients-wrap reveal">
      <span class="client-pill">Government Ministries &amp; Agencies</span>
      <span class="client-pill">Regional &amp; Local Government Institutions</span>
      <span class="client-pill">Development Partners</span>
      <span class="client-pill">International &amp; Local NGOs</span>
      <span class="client-pill">Faith-Based Organizations</span>
      <span class="client-pill">United Nations Agencies</span>
      <span class="client-pill">Research &amp; Academic Institutions</span>
      <span class="client-pill">Private Sector Organizations</span>
      <span class="client-pill">Professional Associations</span>
    </div>
  </div>
</section>

<section class="on-paper2 tight">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">Competitive Advantage</span>
      <h2>Why clients choose Lewi.</h2>
    </div>
    <div class="advantage-grid reveal">
      <div class="advantage-item"><span class="mark">✓</span><span>Strong academic and professional expertise</span></div>
      <div class="advantage-item"><span class="mark">✓</span><span>Extensive field research experience</span></div>
      <div class="advantage-item"><span class="mark">✓</span><span>Robust monitoring and evaluation expertise</span></div>
      <div class="advantage-item"><span class="mark">✓</span><span>Evidence-based approaches to development challenges</span></div>
      <div class="advantage-item"><span class="mark">✓</span><span>Deep understanding of Ethiopian socioeconomic contexts</span></div>
      <div class="advantage-item"><span class="mark">✓</span><span>Multidisciplinary professional networks</span></div>
      <div class="advantage-item"><span class="mark">✓</span><span>Commitment to quality and client satisfaction</span></div>
    </div>
  </div>
</section>

<section id="objectives">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">Strategic Objectives</span>
      <h2>2026 – 2030</h2>
    </div>
    <div class="timeline reveal">
      <div class="tl-item"><span class="tl-year">Objective</span><p>Establish Lewi Development Research and Training Consultancy PLC as a nationally recognized consulting firm.</p></div>
      <div class="tl-item"><span class="tl-year">Objective</span><p>Become a leading provider of research and MEAL services in Ethiopia.</p></div>
      <div class="tl-item"><span class="tl-year">Objective</span><p>Expand service delivery across all regions of Ethiopia.</p></div>
      <div class="tl-item"><span class="tl-year">Objective</span><p>Build long-term partnerships with development partners and government institutions.</p></div>
      <div class="tl-item"><span class="tl-year">Objective</span><p>Develop a strong reputation for quality, professionalism, and innovation.</p></div>
      <div class="tl-item"><span class="tl-year">Objective</span><p>Expand operations to serve clients across East Africa.</p></div>
    </div>
  </div>
</section>

<div class="trim clay"></div>

<section class="on-ink tight">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">Organizational Structure</span>
      <h2>How we are organized.</h2>
    </div>
    <ul class="org-list reveal">
      <li><h4>Board of Directors</h4><p>Provides strategic direction and governance oversight.</p></li>
      <li><h4>Managing Director</h4><p>Provides overall leadership and business management.</p></li>
      <li><h4>Research and Analytics Department</h4><p>Leads research, surveys, studies, and analytical services.</p></li>
      <li><h4>Monitoring, Evaluation and Learning Department</h4><p>Manages monitoring systems, evaluations, and impact assessments.</p></li>
      <li><h4>Training and Capacity Development Department</h4><p>Coordinates training, workshops, and institutional strengthening activities.</p></li>
      <li><h4>Finance and Administration Department</h4><p>Manages finance, procurement, human resources, and administrative functions.</p></li>
    </ul>
  </div>
</section>

<section>
  <div class="wrap">
    <div class="overview-grid reveal" style="grid-template-columns:1fr; max-width:760px;">
      <div>
        <span class="eyebrow">Our Commitment</span>
        <h2 style="font-size:clamp(1.5rem,2.6vw,2rem); margin-bottom:18px;">Practical, innovative, evidence-based.</h2>
        <p>At Lewi Development Research and Training Consultancy PLC, we are committed to providing practical, innovative, and evidence-based solutions that help our clients achieve their development goals. We believe that quality research, effective monitoring and evaluation, sound economic analysis, and strong institutional capacity are essential foundations for sustainable development.</p>
      </div>
    </div>
  </div>
</section>

<footer class="site" id="contact">
  <div class="wrap">
    <div class="footer-grid">
      <div>
        <div class="footer-motto">Evidence. Innovation. Impact.</div>
        <p class="footer-tagline">Transforming Evidence into Sustainable Development Solutions.</p>
      </div>
      <div>
        <h4>Contact</h4>
        <p>Addis Ababa, Ethiopia</p>
        <a href="mailto:gamedha@gmail.com">gamedha@gmail.com</a>
        <a href="tel:+251945841684">+251 94 584 1684</a>
      </div>
      <div>
        <h4>Explore</h4>
        <a href="#overview">Company Overview</a>
        <a href="#services">Our Services</a>
        <a href="#objectives">Strategic Objectives</a>
      </div>
    </div>
    <div class="foot-bottom">
      <span>© 2026 Lewi Development Research and Training Consultancy PLC</span>
      <span>Ethiopia · Est. as PLC</span>
    </div>
  </div>
</footer>

<script>
  const els = document.querySelectorAll('.reveal');
  if('IntersectionObserver' in window){
    const io = new IntersectionObserver((entries)=>{
      entries.forEach(e=>{ if(e.isIntersecting){ e.target.classList.add('in'); io.unobserve(e.target); } });
    }, {threshold:0.12});
    els.forEach(el=>io.observe(el));
  } else {
    els.forEach(el=>el.classList.add('in'));
  }
</script>

</body>
</html>
