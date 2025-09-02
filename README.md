<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>AI Apps Blog</title>
<style>
:root {
--brand:#a86b3f; /* 
--brand-2:#d9a066; /* 
--accent:#8bc28b; /*
--ink:#111827; /* 
--muted:#6b7280; /* 
--bg1:#fdf4ff; /* 
--bg2:#ecfeff; /*
--card:#ffffff;
--cream:#f5e6d3; /* 
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
font-family: system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, Noto Sans, "Helvetica Neue", Arial, "Apple Color Emoji", "Segoe UI Emoji";
background:
radial-gradient(1200px 600px at 10% -10%, rgba(111,78,55,.35), transparent),
radial-gradient(1000px 500px at 90% 0%, rgba(210,180,140,.25), transparent),
url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="96" height="96" viewBox="0 0 96 96"><rect width="96" height="96" fill="none"/><g opacity="0.12" stroke="%23ffffff" stroke-width="2" stroke-linecap="round" fill="none"><path d="M8 20c10 10 20-10 30 0s20 10 30 0"/><path d="M0 72c12-8 24 8 36 0s24-8 36 0"/></g><g opacity="0.12" fill="none" stroke="%23ffffff" stroke-width="1.5"><circle cx="20" cy="76" r="4"/><circle cx="76" cy="20" r="4"/></g></svg>'),
linear-gradient(180deg, #3b2416, #1e1109);
background-attachment: fixed, fixed, fixed, fixed;
background-size: cover, cover, 96px 96px, cover;
margin: 0; color: var(--ink);
}

header {
background: linear-gradient(90deg, var(--brand), var(--brand-2));
color: #fff; padding: 56px 18px 40px; text-align: center;
position: relative; overflow: hidden;
box-shadow: 0 10px 30px rgba(168, 107, 63, .25); /* antes morado */
}
/* Títulos en crema */
header h1 { margin: 0; font-size: clamp(2rem, 4.5vw, 3rem); letter-spacing: .4px; color: var(--cream); }
header p { margin: 10px 0 0; opacity: .95; font-weight: 600; }
.sparkle { position: absolute; inset: 0; pointer-events: none; background:
radial-gradient(600px 200px at 20% 20%, rgba(255,255,255,.2), transparent),
radial-gradient(500px 200px at 80% 30%, rgba(255,255,255,.15), transparent); }

nav.quick {
display: flex; flex-wrap: wrap; gap: 10px; justify-content: center;
padding: 12px 16px; background: rgba(255,255,255,.7); backdrop-filter: blur(8px);
position: sticky; top: 0; z-index: 10; border-bottom: 1px solid #e5e7eb;
}
nav.quick a {
text-decoration: none; color: #0b1423; background: var(--brand);
padding: 8px 14px; border-radius: 999px; font-weight: 700; font-size: .92rem;
box-shadow: 0 8px 20px rgba(168,107,63,.25); /* antes morado */
color: #fff;
}
nav.quick a:hover { background: var(--brand-2); }

main { max-width: 1200px; margin: 0 auto; padding: 18px 16px 64px; }

h2.section-title {
text-align: center; margin: 52px 0 10px; color: var(--cream);
text-transform: uppercase; letter-spacing: .8px; font-size: 1.6rem;
}
.section-kicker { text-align:center; color: var(--muted); margin-top: 0; font-size:.95rem; }

.app-container { display: grid; gap: 20px; margin: 22px 8px 8px; }
.app-container.three { grid-template-columns: repeat(2, minmax(280px, 1fr)); }
.app-container.three .app-card:nth-child(3) { grid-column: 1 / -1; place-self: center; max-width: 640px; }
@media (max-width: 700px){
.app-container.three { grid-template-columns: 1fr; }
.app-container.three .app-card:nth-child(3){ max-width: 100%; }
}

.app-card {
background: var(--card); border-radius: 18px; border: 1px solid #ececec;
box-shadow: 0 6px 18px rgba(31,41,55,.06);
padding: 18px; text-align: center; transition: transform .25s, box-shadow .25s, border-color .25s;
}
.app-card:hover { transform: translateY(-4px); box-shadow: 0 14px 28px rgba(31,41,55,.12); border-color: rgba(168,107,63,.25); } /* antes morado */

.logo { width: 84px; height: 84px; object-fit: contain; margin: 4px auto 10px; background: #f3f4f6; border-radius: 14px; display: block; border: 1px solid #e5e7eb; }
.app-card h3 { font-size: 1.15rem; margin: 10px 0 6px; color: var(--brand); } /* mantiene marca cálida en tarjetas blancas */
.app-card p { font-size: .96rem; margin: 0 0 12px; color: #374151; min-height: 44px; }

.btn-row { display:flex; justify-content:center; gap:10px; flex-wrap:wrap; }
a.btn { display:inline-block; text-decoration:none; color:#fff; background: var(--brand); padding: 8px 14px; border-radius: 10px; font-weight: 800; letter-spacing:.2px; box-shadow: 0 8px 20px rgba(168,107,63,.22); }
a.btn:hover { background: var(--brand-2); }

.thumb { width:100%; aspect-ratio:16/9; border-radius:12px; overflow:hidden; border:1px solid #e5e7eb; display:block; }
.thumb img { width:100%; height:100%; object-fit:cover; display:block; }
.thumb + .btn-row { margin-top:10px; }

footer { text-align: center; margin: 58px 0 16px; color: var(--muted); font-size: .9rem; }
.top { position: fixed; right: 14px; bottom: 14px; background: var(--accent); color: #0b1423; border-radius: 999px; padding: 11px 14px; text-decoration: none; box-shadow: 0 10px 20px rgba(34,197,94,.35); font-weight: 900; }
.top:hover { filter: brightness(1.05); }
</style>
</head>
<body>
<header id="top" role="banner">
<div class="sparkle"></div>
<h1>AI Apps Blog</h1>
<p>Created by Farid Abdala & Thaddeus Bethel • Learn, Create, Share</p>
</header>

<nav class="quick" aria-label="Section shortcuts">
<a href="#text">📝 Text</a>
<a href="#logo">🎨 Logo</a>
<a href="#presentations">📊 Presentations</a>
<a href="#music">🎵 Music</a>
<a href="#mindmaps">🗺️ Mind Maps</a>
<a href="#images">🖼️ Images</a>
<a href="#avatars">🧑‍🎤 Avatars</a>
<a href="#videos">🎬 Videos</a>
<a href="#voice">🗣️ Voice</a>
<a href="#sound">🔊 Sound-Audio</a>
<a href="#clone">🧬 Clone Voice</a>
</nav>

<main>
<!-- Helpers -->
<script>
function svgDataURI(svg){ return 'data:image/svg+xml;charset=UTF-8,' + encodeURIComponent(svg); }
function fallbackLogo(el, label){
const svg = `<svg xmlns='http://www.w3.org/2000/svg' width='84' height='84' viewBox='0 0 84 84'>
<defs><linearGradient id='g' x1='0' x2='1'><stop offset='0%' stop-color='%23a86b3f'/><stop offset='100%' stop-color='%23d9a066'/></linearGradient></defs>
<rect rx='14' ry='14' width='84' height='84' fill='url(#g)'/>
<text x='50%' y='54%' font-family='Segoe UI, Roboto, Arial' font-size='26' font-weight='700' fill='white' text-anchor='middle'>${label}</text>
</svg>`;
el.onerror=null; el.src = svgDataURI(svg);
}
function fallbackThumb(img, label){
const svg = `<svg xmlns='http://www.w3.org/2000/svg' width='640' height='360' viewBox='0 0 640 360'>
<defs><linearGradient id='g' x1='0' x2='1'><stop offset='0%' stop-color='%23a86b3f'/><stop offset='100%' stop-color='%23d9a066'/></linearGradient></defs>
<rect width='640' height='360' rx='16' fill='url(#g)'/>
<g transform='translate(0,8)'>
<text x='50%' y='60' font-family='Segoe UI, Roboto, Arial' font-size='26' font-weight='800' fill='white' text-anchor='middle'>${label} – Tutorial</text>
</g>
<circle cx='320' cy='200' r='56' fill='rgba(0,0,0,.25)'/>
<polygon points='305,180 355,200 305,220' fill='white'/>
</svg>`;
img.onerror=null; img.src = svgDataURI(svg);
}

/* === AUTO-LOGOS: intenta dominio -> simpleicons -> fallback === */
document.addEventListener('DOMContentLoaded', () => {
document.querySelectorAll('img.logo[data-domain]').forEach(img => {
const currentAlt = img.getAttribute('alt') || '';
const brand = img.dataset.brand || '';
const domain = img.dataset.domain; // e.g. openai.com
const originalOnError = img.onerror;

let tried = { clearbit:false, simpleicons:false };
img.onerror = () => {
if (!tried.simpleicons && brand){
tried.simpleicons = true;
img.src = `https://cdn.simpleicons.org/${brand}`;
return;
}
if (typeof originalOnError === 'function'){
originalOnError();
} else {
const label = (brand || currentAlt || 'AI').slice(0,3).toUpperCase();
fallbackLogo(img, label);
}
};

tried.clearbit = true;
img.src = `https://logo.clearbit.com/${domain}`;
img.referrerPolicy = 'no-referrer';
});
});
</script>

<!-- 1. Text -->
<section id="text" aria-labelledby="title-text">
<h2 id="title-text" class="section-title">📝 Text AI Apps</h2>
<p class="section-kicker">Write, summarize, and brainstorm faster with these tools.</p>
<div class="app-container three">
<article class="app-card" aria-label="ChatGPT">
<img class="logo" data-domain="openai.com" data-brand="openai" src="" alt="ChatGPT Logo" onerror="fallbackLogo(this,'GPT')"/>
<h3>ChatGPT</h3>
<p>Conversational AI for writing, ideation, and research support.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=D2b-b-gQyzg" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/D2b-b-gQyzg/hqdefault.jpg" alt="ChatGPT tutorial thumbnail" onerror="fallbackThumb(this,'ChatGPT')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://chat.openai.com" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=D2b-b-gQyzg" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Grammarly">
<img class="logo" data-domain="grammarly.com" data-brand="grammarly" src="" alt="Grammarly Logo" onerror="fallbackLogo(this,'GR')"/>
<h3>Grammarly</h3>
<p>Grammar checking and style enhancements as you write.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=W2BpkUJfV4s" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/W2BpkUJfV4s/hqdefault.jpg" alt="Grammarly tutorial thumbnail" onerror="fallbackThumb(this,'Grammarly')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://www.grammarly.com" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=W2BpkUJfV4s" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Jasper AI">
<img class="logo" data-domain="jasper.ai" data-brand="jasper" src="" alt="Jasper AI Logo" onerror="fallbackLogo(this,'JA')"/>
<h3>Jasper AI</h3>
<p>Marketing copy and blog content generation with brand voice.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=W9y2rodf7Zg" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/W9y2rodf7Zg/hqdefault.jpg" alt="Jasper tutorial thumbnail" onerror="fallbackThumb(this,'Jasper AI')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://www.jasper.ai" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=W9y2rodf7Zg" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>
</div>
</section>

<!-- 2. Logo -->
<section id="logo" aria-labelledby="title-logo">
<h2 id="title-logo" class="section-title">🎨 Logo AI Apps</h2>
<p class="section-kicker">Design unique logos with AI assistance.</p>
<div class="app-container three">
<article class="app-card" aria-label="Looka">
<img class="logo" data-domain="looka.com" data-brand="looka" src="" alt="Looka Logo" onerror="fallbackLogo(this,'LK')"/>
<h3>Looka</h3>
<p>Generate professional logos quickly with guided prompts.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=c_ALQg_dAzo" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/c_ALQg_dAzo/hqdefault.jpg" alt="Looka tutorial thumbnail" onerror="fallbackThumb(this,'Looka')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://looka.com/" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=c_ALQg_dAzo" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Brandmark">
<img class="logo" data-domain="brandmark.io" data-brand="brandmark" src="" alt="Brandmark Logo" onerror="fallbackLogo(this,'BM')"/>
<h3>Brandmark</h3>
<p>AI-powered tool to create logos and brand assets.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=x797VSIXctY" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/x797VSIXctY/hqdefault.jpg" alt="Brandmark tutorial thumbnail" onerror="fallbackThumb(this,'Brandmark')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://brandmark.io/" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=x797VSIXctY" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Tailor Brands">
<img class="logo" data-domain="tailorbrands.com" data-brand="tailorbrands" src="" alt="Tailor Brands Logo" onerror="fallbackLogo(this,'TB')"/>
<h3>Tailor Brands</h3>
<p>Logo maker with brand kits, typography, and color systems.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=VNyBQO8cdr4" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/VNyBQO8cdr4/hqdefault.jpg" alt="Tailor Brands tutorial thumbnail" onerror="fallbackThumb(this,'Tailor Brands')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://tailorbrands.com/" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=VNyBQO8cdr4" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>
</div>
</section>

<!-- 3. Presentations -->
<section id="presentations" aria-labelledby="title-presentations">
<h2 id="title-presentations" class="section-title">📊 Presentations AI Apps</h2>
<p class="section-kicker">Design slides quickly with smart templates and AI layout.</p>
<div class="app-container three">
<article class="app-card" aria-label="Beautiful.ai">
<img class="logo" data-domain="beautiful.ai" data-brand="beautifuldotai" src="" alt="Beautiful.ai Logo" onerror="fallbackLogo(this,'BAI')"/>
<h3>Beautiful.ai</h3>
<p>Auto-design slides with smart templates and spacing.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=7hUWLfebzvI" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/7hUWLfebzvI/hqdefault.jpg" alt="Beautiful.ai tutorial thumbnail" onerror="fallbackThumb(this,'Beautiful.ai')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://www.beautiful.ai" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=7hUWLfebzvI" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Canva AI">
<img class="logo" data-domain="canva.com" data-brand="canva" src="" alt="Canva Logo" onerror="fallbackLogo(this,'CA')"/>
<h3>Canva AI</h3>
<p>Generate slides, graphics, and social designs with Magic tools.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=K_h8vVleTC0" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/K_h8vVleTC0/hqdefault.jpg" alt="Canva tutorial thumbnail" onerror="fallbackThumb(this,'Canva')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://www.canva.com" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=K_h8vVleTC0" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Visme">
<img class="logo" data-domain="visme.co" data-brand="visme" src="" alt="Visme Logo" onerror="fallbackLogo(this,'VM')"/>
<h3>Visme</h3>
<p>Infographics and slide decks with AI assist.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=Wl7gFuJHKFI" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/Wl7gFuJHKFI/hqdefault.jpg" alt="Visme tutorial thumbnail" onerror="fallbackThumb(this,'Visme')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://www.visme.co" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=Wl7gFuJHKFI" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>
</div>
</section>

<!-- 4. Music -->
<section id="music" aria-labelledby="title-music">
<h2 id="title-music" class="section-title">🎵 Music AI Apps</h2>
<p class="section-kicker">Compose background tracks and scores with prompts.</p>
<div class="app-container three">
<article class="app-card" aria-label="Mubert">
<img class="logo" data-domain="mubert.com" data-brand="mubert" src="" alt="Mubert Logo" onerror="fallbackLogo(this,'MB')"/>
<h3>Mubert</h3>
<p>Prompt-based royalty-free music for videos and streams.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=r77rq6Ax1w4" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/r77rq6Ax1w4/hqdefault.jpg" alt="Mubert tutorial thumbnail" onerror="fallbackThumb(this,'Mubert')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://mubert.com" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=r77rq6Ax1w4" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="AIVA">
<img class="logo" data-domain="aiva.ai" data-brand="aiva" src="" alt="AIVA Logo" onerror="fallbackLogo(this,'AI')"/>
<h3>AIVA</h3>
<p>AI composer for film, games, and emotional soundtracks.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=cBKpBgmrqeA" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/cBKpBgmrqeA/hqdefault.jpg" alt="AIVA tutorial thumbnail" onerror="fallbackThumb(this,'AIVA')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://www.aiva.ai" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=cBKpBgmrqeA" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Amper Music">
<img class="logo" data-domain="ampermusic.com" data-brand="ampermusic" src="" alt="Amper Music Logo" onerror="fallbackLogo(this,'AM')"/>
<h3>Amper Music</h3>
<p>Generate custom-length tracks for creators.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=GIpI0Fus70A" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/GIpI0Fus70A/hqdefault.jpg" alt="Amper Music tutorial thumbnail" onerror="fallbackThumb(this,'Amper')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://www.ampermusic.com" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=GIpI0Fus70A" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>
</div>
</section>

<!-- 5. Mind Maps -->
<section id="mindmaps" aria-labelledby="title-mindmaps">
<h2 id="title-mindmaps" class="section-title">🗺️ Mind Maps AI Apps</h2>
<p class="section-kicker">Think visually and organize complex ideas.</p>
<div class="app-container three">
<article class="app-card" aria-label="MindMeister">
<img class="logo" data-domain="mindmeister.com" data-brand="mindmeister" src="" alt="MindMeister Logo" onerror="fallbackLogo(this,'MM')"/>
<h3>MindMeister</h3>
<p>Collaborative AI mind mapping in the browser.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=PuhmVJWOL84" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/PuhmVJWOL84/hqdefault.jpg" alt="MindMeister tutorial thumbnail" onerror="fallbackThumb(this,'MindMeister')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://www.mindmeister.com" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=PuhmVJWOL84" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="XMind">
<img class="logo" data-domain="xmind.net" data-brand="xmind" src="" alt="XMind Logo" onerror="fallbackLogo(this,'XM')"/>
<h3>XMind</h3>
<p>Idea mapping and project planning with AI suggestions.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=07-BTkpWJEI" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/07-BTkpWJEI/hqdefault.jpg" alt="XMind tutorial thumbnail" onerror="fallbackThumb(this,'XMind')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://www.xmind.net" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=07-BTkpWJEI" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Coggle">
<img class="logo" data-domain="coggle.it" data-brand="coggle" src="" alt="Coggle Logo" onerror="fallbackLogo(this,'CG')"/>
<h3>Coggle</h3>
<p>Lightweight brainstorming trees and shared maps.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=iL40u0uNYa8" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/iL40u0uNYa8/hqdefault.jpg" alt="Coggle tutorial thumbnail" onerror="fallbackThumb(this,'Coggle')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://coggle.it/" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=iL40u0uNYa8" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>
</div>
</section>

<!-- 6. Images -->
<section id="images" aria-labelledby="title-images">
<h2 id="title-images" class="section-title">🖼️ Images AI Apps</h2>
<p class="section-kicker">Create and edit visuals from simple text prompts.</p>
<div class="app-container three">
<article class="app-card" aria-label="DALL·E">
<img class="logo" data-domain="openai.com" data-brand="openai" src="" alt="DALL·E Logo" onerror="fallbackLogo(this,'DE')"/>
<h3>DALL·E</h3>
<p>High-quality image generation from descriptions.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=I6zuJWWZNYE" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/I6zuJWWZNYE/hqdefault.jpg" alt="DALL·E tutorial thumbnail" onerror="fallbackThumb(this,'DALL·E')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://openai.com/dall-e" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=I6zuJWWZNYE" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Deep Dream Generator">
<img class="logo" data-domain="deepdreamgenerator.com" data-brand="deepdreamgenerator" src="" alt="Deep Dream Generator Logo" onerror="fallbackLogo(this,'DD')"/>
<h3>Deep Dream Generator</h3>
<p>Artistic transformations and surreal styles for images.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=9XyFApj7Kco" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/9XyFApj7Kco/hqdefault.jpg" alt="Deep Dream tutorial thumbnail" onerror="fallbackThumb(this,'Deep Dream')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://deepdreamgenerator.com" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=9XyFApj7Kco" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="RunwayML">
<img class="logo" data-domain="runwayml.com" data-brand="runway" src="" alt="RunwayML Logo" onerror="fallbackLogo(this,'RW')"/>
<h3>RunwayML</h3>
<p>Generate, edit, and upscale images with advanced tools.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=jp2iLYH_dOY" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/jp2iLYH_dOY/hqdefault.jpg" alt="RunwayML Images tutorial thumbnail" onerror="fallbackThumb(this,'RunwayML')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://runwayml.com" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=jp2iLYH_dOY" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>
</div>
</section>

<!-- 7. Avatars -->
<section id="avatars" aria-labelledby="title-avatars">
<h2 id="title-avatars" class="section-title">🧑‍🎤 Avatars AI Apps</h2>
<p class="section-kicker">Create presenters and talking faces for your videos.</p>
<div class="app-container three">
<article class="app-card" aria-label="Synthesia">
<img class="logo" data-domain="synthesia.io" data-brand="synthesia" src="" alt="Synthesia Logo" onerror="fallbackLogo(this,'SY')"/>
<h3>Synthesia</h3>
<p>Studio-quality avatar presenters in minutes.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=7k3N1bUURa4" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/7k3N1bUURa4/hqdefault.jpg" alt="Synthesia tutorial thumbnail" onerror="fallbackThumb(this,'Synthesia')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://www.synthesia.io" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=7k3N1bUURa4" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Replika">
<img class="logo" data-domain="replika.ai" data-brand="replika" src="" alt="Replika Logo" onerror="fallbackLogo(this,'RP')"/>
<h3>Replika</h3>
<p>Personal AI companion with avatar creation.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=Uie2NYghBhM" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/Uie2NYghBhM/hqdefault.jpg" alt="Replika tutorial thumbnail" onerror="fallbackThumb(this,'Replika')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://replika.ai/" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=Uie2NYghBhM" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Avatarify">
<img class="logo" data-domain="github.com" data-brand="github" src="" alt="Avatarify Logo" onerror="fallbackLogo(this,'AV')"/>
<h3>Avatarify</h3>
<p>Animate faces in real time from your webcam.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=RcQdL4Ns5sQ" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/RcQdL4Ns5sQ/hqdefault.jpg" alt="Avatarify tutorial thumbnail" onerror="fallbackThumb(this,'Avatarify')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://github.com/alievk/avatarify" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=RcQdL4Ns5sQ" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>
</div>
</section>

<!-- 8. Videos -->
<section id="videos" aria-labelledby="title-videos">
<h2 id="title-videos" class="section-title">🎬 Videos AI Apps</h2>
<p class="section-kicker">Turn articles and scripts into engaging clips.</p>
<div class="app-container three">
<article class="app-card" aria-label="Pictory">
<img class="logo" data-domain="pictory.ai" data-brand="pictory" src="" alt="Pictory Logo" onerror="fallbackLogo(this,'PC')"/>
<h3>Pictory</h3>
<p>Summarize long text into short shareable videos.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=TsnsB4DtT-M" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/TsnsB4DtT-M/hqdefault.jpg" alt="Pictory tutorial thumbnail" onerror="fallbackThumb(this,'Pictory')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://pictory.ai/" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=TsnsB4DtT-M" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Lumen5">
<img class="logo" data-domain="lumen5.com" data-brand="lumen5" src="" alt="Lumen5 Logo" onerror="fallbackLogo(this,'L5')"/>
<h3>Lumen5</h3>
<p>Auto-build videos from blog posts and URLs.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=F3C-dp0hZ3U" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/P_QN17-l5JE/hqdefault.jpg" alt="Lumen5 tutorial thumbnail" onerror="fallbackThumb(this,'Lumen5')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://lumen5.com/" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=P_QN17-l5JE" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Runway Video">
<img class="logo" data-domain="runwayml.com" data-brand="runway" src="" alt="Runway Logo" onerror="fallbackLogo(this,'RW')"/>
<h3>Runway Video</h3>
<p>Advanced AI video generation and editing suite.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=N4d-6LQiHpY" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/N4d-6LQiHpY/hqdefault.jpg" alt="Runway tutorial thumbnail" onerror="fallbackThumb(this,'Runway')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://runwayml.com/" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=N4d-6LQiHpY" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>
</div>
</section>

<!-- 9. Voice -->
<section id="voice" aria-labelledby="title-voice">
<h2 id="title-voice" class="section-title">🗣️ Voice AI Apps</h2>
<p class="section-kicker">Natural-sounding text-to-speech and smart voice editing.</p>
<div class="app-container three">
<article class="app-card" aria-label="Descript">
<img class="logo" data-domain="descript.com" data-brand="descript" src="" alt="Descript Logo" onerror="fallbackLogo(this,'DS')"/>
<h3>Descript</h3>
<p>Edit audio/video like a doc; clean, clone, and mix with AI.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=Dk1TxDKzb68" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/Dk1TxDKzb68/hqdefault.jpg" alt="Descript tutorial thumbnail" onerror="fallbackThumb(this,'Descript')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://www.descript.com/" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=Dk1TxDKzb68" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="ElevenLabs">
<img class="logo" data-domain="elevenlabs.io" data-brand="elevenlabs" src="" alt="ElevenLabs Logo" onerror="fallbackLogo(this,'EL')"/>
<h3>ElevenLabs</h3>
<p>Ultra-realistic voices with fine control over tone and style.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=Jdsf81ECwBE" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/Jdsf81ECwBE/hqdefault.jpg" alt="ElevenLabs tutorial thumbnail" onerror="fallbackThumb(this,'ElevenLabs')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://elevenlabs.io/" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=Jdsf81ECwBE" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Play.ht">
<img class="logo" data-domain="play.ht" data-brand="playdotht" src="" alt="Play.ht Logo" onerror="fallbackLogo(this,'PH')"/>
<h3>Play.ht</h3>
<p>Multilingual TTS and studio-quality voiceovers in minutes.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=1pQoSsXE5Ak" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/1pQoSsXE5Ak/hqdefault.jpg" alt="Play.ht tutorial thumbnail" onerror="fallbackThumb(this,'Play.ht')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://play.ht/" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=1pQoSsXE5Ak" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>
</div>
</section>

<!-- 10. Sound-Audio -->
<section id="sound" aria-labelledby="title-sound">
<h2 id="title-sound" class="section-title">🔊 Sound-Audio AI Apps</h2>
<p class="section-kicker">Sound effects, ambient soundscapes, and one-click mastering.</p>
<div class="app-container three">
<article class="app-card" aria-label="Soundraw">
<img class="logo" data-domain="soundraw.io" data-brand="soundraw" src="" alt="Soundraw Logo" onerror="fallbackLogo(this,'SR')"/>
<h3>Soundraw</h3>
<p>Generate and edit music tailored to mood and duration.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=fqLcgF8Hf1M" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/fqLcgF8Hf1M/hqdefault.jpg" alt="Soundraw tutorial thumbnail" onerror="fallbackThumb(this,'Soundraw')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://soundraw.io/" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=fqLcgF8Hf1M" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Endel">
<img class="logo" data-domain="endel.io" data-brand="endel" src="" alt="Endel Logo" onerror="fallbackLogo(this,'EN')"/>
<h3>Endel</h3>
<p>Personalized soundscapes for focus, relax and sleep.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=n-79IIdqVVA" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/n-79IIdqVVA/hqdefault.jpg" alt="Endel tutorial thumbnail" onerror="fallbackThumb(this,'Endel')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://endel.io/" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=n-79IIdqVVA" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Audo">
<img class="logo" data-domain="audo.ai" data-brand="audo" src="" alt="Audo Logo" onerror="fallbackLogo(this,'AU')"/>
<h3>Audo</h3>
<p>One-click noise removal and speech enhancement in your browser.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=BVGuu5qUwh4" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/BVGuu5qUwh4/hqdefault.jpg" alt="Audo tutorial thumbnail" onerror="fallbackThumb(this,'Audo')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://audo.ai/" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=BVGuu5qUwh4" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>
</div>
</section>

<!-- 11. Clone Voice -->
<section id="clone" aria-labelledby="title-clone">
<h2 id="title-clone" class="section-title">🧬 Clone Voice AI Apps</h2>
<p class="section-kicker">Train custom voices responsibly and use them ethically.</p>
<div class="app-container three">
<article class="app-card" aria-label="Resemble AI">
<img class="logo" data-domain="resemble.ai" data-brand="resemble" src="" alt="Resemble AI Logo" onerror="fallbackLogo(this,'RE')"/>
<h3>Resemble AI</h3>
<p>Create custom voices and dynamic speech via web & API.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=ipjtDl0R2bw" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/ipjtDl0R2bw/hqdefault.jpg" alt="Resemble AI tutorial thumbnail" onerror="fallbackThumb(this,'Resemble AI')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://www.resemble.ai/" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=ipjtDl0R2bw" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Voicemod">
<img class="logo" data-domain="voicemod.net" data-brand="voicemod" src="" alt="Voicemod Logo" onerror="fallbackLogo(this,'VM')"/>
<h3>Voicemod</h3>
<p>Real-time voice effects and AI cloning for streams and calls.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=i9inJhMTLqg" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/i9inJhMTLqg/hqdefault.jpg" alt="Voicemod tutorial thumbnail" onerror="fallbackThumb(this,'Voicemod')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://www.voicemod.net/" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=i9inJhMTLqg" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>

<article class="app-card" aria-label="Voice.ai">
<img class="logo" data-domain="voice.ai" data-brand="voiceai" src="" alt="Voice.ai Logo" onerror="fallbackLogo(this,'VAI')"/>
<h3>Voice.ai</h3>
<p>Real-time voice changer & cloning with community models.</p>
<a class="thumb" href="https://www.youtube.com/watch?v=tOjFyTlp0HU" target="_blank" rel="noopener noreferrer">
<img src="https://img.youtube.com/vi/tOjFyTlp0HU/hqdefault.jpg" alt="Voice.ai tutorial thumbnail" onerror="fallbackThumb(this,'Voice.ai')"/>
</a>
<div class="btn-row">
<a class="btn" href="https://voice.ai/" target="_blank" rel="noopener noreferrer">Visit Website</a>
<a class="btn" href="https://www.youtube.com/watch?v=tOjFyTlp0HU" target="_blank" rel="noopener noreferrer">Watch Tutorial</a>
</div>
</article>
</div>
</section>
</main>

<footer>©️ 2025 AI Apps Blog • Built with ❤️ by Farid & Thaddeus</footer>
<a class="top" href="#top">↑ Top</a>
</body>
</html>
