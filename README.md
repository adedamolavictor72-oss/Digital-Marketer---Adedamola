<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Adedamola Victor | Digital Marketer</title>
<meta name="description" content="Digital marketer: content strategy, Meta Ads, SEO, brand design and video editing. Results from YouTube, Instagram and TikTok, and selected design work.">
<meta name="theme-color" content="#0E0E0F">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#0E0E0F; --card:#161617; --line:#272729; --text:#F5F3F0; --muted:#A5A5AB;
    --orange:#FF5B1F; --orange-soft:#FF8A3D; --on-orange:#FFFFFF;
    --radius:24px;
    --h:clamp(250px,62vw,430px);
    color-scheme: dark;
  }
  *{box-sizing:border-box}
  html{-webkit-text-size-adjust:100%; scroll-behavior:smooth}
  body{
    margin:0; background:var(--bg); color:var(--text);
    font-family:"Plus Jakarta Sans",system-ui,-apple-system,"Segoe UI",sans-serif;
    font-size:16.5px; line-height:1.55;
  }
  a{color:inherit}
  .wrap{max-width:1180px; margin:0 auto; padding:0 20px}
  a:focus-visible, button:focus-visible{outline:3px solid var(--orange-soft); outline-offset:3px}

  /* nav */
  .nav{display:flex; align-items:center; justify-content:space-between; gap:16px; padding-top:18px; padding-bottom:18px}
  .logo{font-weight:700; font-size:1.05rem; text-decoration:none}
  .nav nav{display:none}
  @media (min-width:760px){
    .nav nav{display:flex; gap:28px; font-size:.92rem; color:var(--muted)}
    .nav nav a{text-decoration:none}
    .nav nav a:hover{color:var(--text)}
  }
  .pill{
    display:inline-flex; align-items:center; gap:12px; text-decoration:none; font-weight:600; font-size:.92rem;
    background:#fff; color:#111; border-radius:999px; padding:7px 7px 7px 18px;
  }
  .pill .ico{display:grid; place-items:center; width:30px; height:30px; border-radius:50%; background:var(--orange); color:#fff}
  .pill .ico svg{width:14px; height:14px}
  .pill.dark{background:rgba(0,0,0,.28); color:#fff; border:1px solid rgba(255,255,255,.35)}
  .pill.lg{font-size:1rem; padding:9px 9px 9px 22px}
  .pill.lg .ico{width:36px; height:36px}

  /* hero */
  .hero-card{
    position:relative; overflow:hidden; border-radius:30px; color:#fff;
    background:
      radial-gradient(110% 120% at 0% 0%, #FF8A3D 0%, #FF4B1F 28%, #9E2A12 58%, #1A0E0B 88%);
    padding:clamp(28px,5vw,56px); min-height:620px; display:flex; flex-direction:column; justify-content:space-between; gap:36px;
  }
  .hero-card::before{
    content:""; position:absolute; inset:-25%; pointer-events:none;
    background:radial-gradient(38% 38% at 70% 30%, rgba(255,170,90,.45), transparent 70%);
    animation:drift 14s ease-in-out infinite alternate;
  }
  .hero-card > *{position:relative}
  @keyframes drift{from{transform:translate(-8%,-4%) scale(1)} to{transform:translate(10%,8%) scale(1.15)}}
  .hey{margin:0 0 6px; font-size:1.15rem; font-weight:500; opacity:.92}
  h1{margin:0; font-weight:800; font-size:clamp(3.2rem,12.5vw,8.2rem); line-height:.92; letter-spacing:-.035em}
  .line{display:block; overflow:hidden; padding-bottom:.06em}
  .line > span{display:block; transform:translateY(108%); animation:rise 1s cubic-bezier(.2,.8,.2,1) .15s forwards}
  .line:nth-child(2) > span{animation-delay:.3s}
  @keyframes rise{to{transform:translateY(0)}}
  .hero-top{display:grid; gap:28px}
  .hero-side{max-width:360px}
  .tag{margin:0 0 10px; font-weight:700; font-size:1.25rem; line-height:1.25}
  .sub{margin:0; font-size:.95rem; opacity:.82}
  @media (min-width:860px){
    .hero-top{grid-template-columns:minmax(0,1fr) auto; align-items:end}
  }
  .hero-stats{list-style:none; margin:0; padding:0; display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:22px 18px}
  .hero-stats li{border-top:1px solid rgba(255,255,255,.28); padding-top:12px}
  .hero-stats b{display:block; font-size:clamp(1.35rem,3.6vw,2.1rem); font-weight:700; letter-spacing:-.02em; line-height:1.1; font-variant-numeric:tabular-nums}
  .hero-stats span{display:block; font-size:.82rem; opacity:.8; margin-top:4px}
  @media (min-width:860px){ .hero-stats{grid-template-columns:repeat(4,minmax(0,1fr))} }

  /* ticker */
  .ticker{overflow:hidden; margin:28px 0 8px; border-top:1px solid var(--line); border-bottom:1px solid var(--line); padding:16px 0}
  .ticker-track{display:flex; width:max-content; animation:tick 38s linear infinite}
  .ticker-track span{font-weight:600; font-size:1.05rem; white-space:nowrap; padding-right:42px; position:relative}
  .ticker-track span::after{content:""; position:absolute; right:17px; top:50%; width:8px; height:8px; margin-top:-4px; border-radius:50%; background:var(--orange)}
  @keyframes tick{to{transform:translateX(-50%)}}

  /* sections */
  section{padding:72px 0 0}
  .sec-head{margin:0 0 34px; max-width:760px}
  .kicker{margin:0 0 10px; color:var(--orange); font-weight:600; font-size:1.05rem}
  h2{margin:0; font-weight:700; font-size:clamp(1.9rem,5vw,3rem); line-height:1.08; letter-spacing:-.025em}
  h3{margin:0 0 14px; font-weight:600; font-size:1.1rem}

  /* design rolls */
  .roll-block{margin:0 0 44px}
  .roll-block h3{padding:0 20px; max-width:1180px; margin:0 auto 14px}
  .roll{overflow-x:auto; scrollbar-width:none; -webkit-overflow-scrolling:touch}
  .roll::-webkit-scrollbar{display:none}
  .track{display:flex; width:max-content; padding-left:20px}
  .item{flex:none; margin:0; padding-right:18px}
  .item .open{display:block; padding:0; border:0; background:none; cursor:zoom-in; color:inherit}
  .item img{display:block; height:var(--h); width:auto; border-radius:22px}
  .item.round img{border-radius:50%; background:#fff0}
  .item figcaption{width:0; min-width:100%; margin-top:8px; font-size:.88rem; color:var(--muted)}
  .roll.rolling{overflow:hidden; -webkit-mask-image:linear-gradient(90deg,transparent,#000 5%,#000 95%,transparent); mask-image:linear-gradient(90deg,transparent,#000 5%,#000 95%,transparent)}
  .roll.rolling .track{padding-left:0; animation:roll var(--dur,60s) linear infinite}
  .roll.rolling.reverse .track{animation-direction:reverse}
  .roll.rolling:hover .track, .roll.rolling:focus-within .track, .roll.rolling.held .track{animation-play-state:paused}
  @keyframes roll{to{transform:translateX(-50%)}}

  /* result cards */
  .cards{display:grid; gap:18px}
  .card{background:var(--card); border:1px solid var(--line); border-radius:var(--radius); padding:clamp(20px,3vw,30px)}
  .card h3{font-size:1.2rem; margin-bottom:16px}
  .rows{margin:0}
  .rows div{display:grid; grid-template-columns:minmax(0,5fr) minmax(0,7fr); gap:14px; padding:12px 0; border-top:1px solid var(--line)}
  .rows dt{color:var(--muted)}
  .rows dd{margin:0; font-weight:600; font-variant-numeric:tabular-nums}
  .rows dd small{display:block; font-weight:400; color:var(--muted); font-size:.88rem}
  .bignums{display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:14px; margin:0 0 18px}
  .bignums div{background:#1d1d1f; border-radius:18px; padding:16px}
  .bignums small{display:block; color:var(--muted); font-size:.85rem}
  .bignums b{display:block; font-size:clamp(1.3rem,3.4vw,1.8rem); letter-spacing:-.02em; line-height:1.15; margin-top:4px}
  .bignums em{display:block; font-style:normal; color:var(--orange-soft); font-weight:600; font-size:.9rem; margin-top:2px}
  .shots{display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:12px; margin-top:16px}
  .shots figure{margin:0}
  .shots .open{display:block; width:100%; padding:0; border:0; background:none; cursor:zoom-in}
  .shots img{display:block; width:100%; height:auto; border-radius:16px; border:1px solid var(--line)}
  .shots figcaption{font-size:.85rem; color:var(--muted); margin-top:6px}
  .note{color:var(--muted); font-size:.9rem; margin:14px 0 0}
  @media (min-width:900px){
    .cards{grid-template-columns:repeat(2,minmax(0,1fr)); align-items:start}
    .card.span2{grid-column:1 / -1}
    .shots.four{grid-template-columns:repeat(2,minmax(0,300px))}
  }

  /* video */
  .videos{display:grid; gap:18px}
  .vcard{margin:0; background:var(--card); border:1px solid var(--line); border-radius:var(--radius); overflow:hidden}
  .vcard video{display:block; width:100%; height:auto; background:#000}
  .vcard figcaption{padding:14px 18px; font-weight:600}
  @media (min-width:800px){
    .videos{grid-template-columns:repeat(2,minmax(0,1fr))}
    .vcard.wide{grid-column:1 / -1}
    .vcard.wide video{max-height:560px; object-fit:contain}
  }

  /* process */
  .steps{list-style:none; counter-reset:s; margin:0; padding:0; display:grid; gap:14px}
  .steps li{counter-increment:s; background:var(--card); border:1px solid var(--line); border-radius:var(--radius); padding:24px}
  .steps li::before{content:counter(s); display:grid; place-items:center; width:36px; height:36px; border-radius:50%; background:var(--orange); color:#fff; font-weight:700; margin-bottom:14px}
  .steps strong{display:block; font-size:1.1rem; margin-bottom:6px}
  .steps span{color:var(--muted)}
  @media (min-width:900px){ .steps{grid-template-columns:repeat(4,minmax(0,1fr))} }
  .tools{color:var(--muted); margin:18px 0 0}

  /* contact */
  .cta-card{
    position:relative; overflow:hidden; border-radius:30px; color:#fff; padding:clamp(28px,5vw,56px);
    background:radial-gradient(120% 140% at 100% 0%, #FF8A3D 0%, #FF4B1F 30%, #9E2A12 62%, #1A0E0B 95%);
  }
  .cta-card h2{max-width:16ch; margin-bottom:22px}
  .cta-links{display:flex; flex-wrap:wrap; gap:12px}
  footer{padding:36px 0 56px; color:var(--muted); font-size:.9rem}

  /* lightbox */
  dialog{border:0; padding:14px; max-width:94vw; max-height:94vh; background:#161617; color:var(--text); border-radius:20px}
  dialog::backdrop{background:rgba(0,0,0,.85)}
  dialog img{display:block; max-width:100%; max-height:78vh; width:auto; height:auto; margin:0 auto; border-radius:12px}
  dialog p{margin:10px 0 0; font-size:.9rem; color:var(--muted); text-align:center}
  dialog .close{display:block; margin:0 0 10px auto; font:inherit; font-weight:600; cursor:pointer; background:transparent; color:var(--text); border:1.5px solid var(--line); border-radius:999px; padding:8px 16px}

  @media (prefers-reduced-motion: reduce){
    html{scroll-behavior:auto}
    .hero-card::before, .ticker-track{animation:none}
    .line > span{animation:none; transform:none}
    .roll.rolling .track{animation:none}
    .roll.rolling{overflow-x:auto; -webkit-mask-image:none; mask-image:none}
    .ticker{overflow-x:auto}
  }
</style>
</head>
<body>
<header class="nav wrap">
  <a class="logo" href="#top">Adedamola Victor</a>
  <nav aria-label="Main"><a href="#work">Work</a><a href="#results">Results</a><a href="#video">Video</a><a href="#contact">Contact</a></nav>
  <a class="pill" href="https://adedamolavictor72-oss.github.io/WORKWITHME/">Start a project <span class="ico"><svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4"/></svg></span></a>
</header>

<main id="top">
  <div class="wrap">
    <div class="hero-card">
      <div class="hero-top">
        <div>
          <p class="hey">Hey, I'm a</p>
          <h1><span class="line"><span>Digital</span></span><span class="line"><span>Marketer</span></span></h1>
        </div>
        <div class="hero-side">
          <p class="tag">Strategy, design and video, from one person.</p>
          <p class="sub">Content strategy, Meta Ads, SEO, brand design and video editing for companies that want measurable growth.</p>
        </div>
      </div>
      <ul class="hero-stats">
        <li><b class="count" data-to="4544638">4,544,638</b><span>views on a YouTube channel I manage</span></li>
        <li><b>700 to <span class="count" data-to="4772">4,772</span></b><span>subscribers on that channel</span></li>
        <li><b>198 to <span class="count" data-to="3740">3,740</span></b><span>Instagram accounts reached in one month</span></li>
        <li><b class="count" data-to="21958">21,958</b><span>TikTok views, client account</span></li>
      </ul>
    </div>
  </div>

  <div class="ticker" aria-hidden="true"><div class="ticker-track"><span>Content strategy</span><span>Meta Ads</span><span>SEO</span><span>Brand identity</span><span>Graphic design</span><span>Video editing</span><span>UGC</span><span>Community management</span><span>Analytics and reporting</span><span>Content strategy</span><span>Meta Ads</span><span>SEO</span><span>Brand identity</span><span>Graphic design</span><span>Video editing</span><span>UGC</span><span>Community management</span><span>Analytics and reporting</span></div></div>

  <section id="work">
    <div class="wrap">
      <div class="sec-head">
        <p class="kicker">Design work</p>
        <h2>Logos, flyers and thumbnails for businesses, churches and public figures.</h2>
      </div>
    </div>
    <div class="roll-block"><h3>Business designs</h3><div class="roll"><div class="track">
<figure class="item"><button type="button" class="open" aria-label="Enlarge: Mamy's Kitchen flyer"><img src="data:image/webp;base64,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# Digital-Marketer---Adedamola