# animevault
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AnimeVault — Stream Anime Legally</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Nunito:wght@300;400;600;700;800&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{
  --bg:#0a0a0f;--surface:#111118;--card:#16161f;--card2:#1e1e2a;
  --red:#e63946;--red2:#ff6b6b;--blue:#4361ee;--purple:#7b2d8b;
  --gold:#ffd166;--cyan:#06d6a0;--text:#f0f0f5;--muted:#8888a0;
  --border:rgba(255,255,255,0.07);--radius:8px;--radius-lg:14px;
}
html{scroll-behavior:smooth}
body{font-family:'Nunito',sans-serif;background:var(--bg);color:var(--text);overflow-x:hidden;cursor:default}
::-webkit-scrollbar{width:5px}::-webkit-scrollbar-track{background:var(--bg)}::-webkit-scrollbar-thumb{background:var(--red);border-radius:3px}

/* ── NAV ── */
nav{position:fixed;top:0;left:0;right:0;z-index:200;height:64px;display:flex;align-items:center;justify-content:space-between;padding:0 4%;transition:background .3s}
nav.scrolled{background:rgba(10,10,15,.97);backdrop-filter:blur(16px);border-bottom:1px solid var(--border)}
.nav-logo{font-family:'Bebas Neue',sans-serif;font-size:32px;letter-spacing:2px;background:linear-gradient(135deg,var(--red),var(--red2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;cursor:pointer}
.nav-logo span{-webkit-text-fill-color:rgba(240,240,245,.5)}
.nav-links{display:flex;gap:28px;align-items:center}
.nav-links a{font-size:14px;font-weight:600;color:var(--muted);text-decoration:none;transition:color .2s;cursor:pointer}
.nav-links a:hover,.nav-links a.active{color:var(--text)}
.nav-right{display:flex;align-items:center;gap:14px}
.nav-search-btn{background:none;border:none;color:var(--muted);font-size:18px;cursor:pointer;padding:6px;transition:color .2s}
.nav-search-btn:hover{color:var(--text)}
.nav-avatar{width:34px;height:34px;border-radius:6px;background:linear-gradient(135deg,var(--red),var(--purple));display:flex;align-items:center;justify-content:center;font-size:16px;cursor:pointer;border:2px solid transparent;transition:border .2s}
.nav-avatar:hover{border-color:var(--red)}
.hamburger{display:none;background:none;border:none;color:var(--text);font-size:22px;cursor:pointer}

/* ── SEARCH OVERLAY ── */
.search-overlay{position:fixed;inset:0;background:rgba(10,10,15,.95);backdrop-filter:blur(20px);z-index:300;display:flex;flex-direction:column;align-items:center;padding:100px 5% 40px;opacity:0;pointer-events:none;transition:opacity .3s}
.search-overlay.open{opacity:1;pointer-events:all}
.search-box{display:flex;width:100%;max-width:700px;border-bottom:2px solid var(--red);margin-bottom:40px}
.search-box input{flex:1;background:transparent;border:none;font-family:'Nunito';font-size:28px;color:var(--text);outline:none;padding:14px 0}
.search-box input::placeholder{color:var(--muted)}
.search-close{background:none;border:none;color:var(--muted);font-size:28px;cursor:pointer;padding:0 0 0 20px;transition:color .2s}
.search-close:hover{color:var(--text)}
.search-tags{display:flex;gap:10px;flex-wrap:wrap;justify-content:center;max-width:700px}
.search-tag{padding:8px 20px;border-radius:30px;border:1px solid var(--border);background:var(--card);color:var(--muted);font-size:13px;font-weight:600;cursor:pointer;transition:all .2s}
.search-tag:hover{border-color:var(--red);color:var(--red)}
.search-results{width:100%;max-width:900px;display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:16px;margin-top:20px;max-height:400px;overflow-y:auto}

/* ── HERO ── */
.hero{height:100vh;min-height:600px;position:relative;overflow:hidden;display:flex;align-items:flex-end;padding:0 5% 80px}
.hero-bg{position:absolute;inset:0;z-index:0}
.hero-bg img{width:100%;height:100%;object-fit:cover;object-position:top}
.hero-bg::after{content:'';position:absolute;inset:0;background:linear-gradient(to right,rgba(10,10,15,.98) 35%,rgba(10,10,15,.4) 70%,transparent),linear-gradient(to top,rgba(10,10,15,1) 0%,transparent 50%)}
.hero-content{position:relative;z-index:1;max-width:580px}
.hero-badge{display:inline-flex;align-items:center;gap:8px;background:rgba(230,57,70,.15);border:1px solid rgba(230,57,70,.3);padding:5px 14px;border-radius:30px;font-size:12px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;color:var(--red);margin-bottom:20px}
.hero-badge::before{content:'';width:7px;height:7px;border-radius:50%;background:var(--red);animation:blink 1.5s infinite}
@keyframes blink{0%,100%{opacity:1}50%{opacity:.3}}
.hero-title{font-family:'Bebas Neue',sans-serif;font-size:clamp(52px,8vw,96px);line-height:.95;letter-spacing:2px;margin-bottom:16px}
.hero-title .accent{background:linear-gradient(135deg,var(--red),var(--red2));-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.hero-meta{display:flex;align-items:center;gap:16px;margin-bottom:16px;flex-wrap:wrap}
.hero-score{font-size:15px;font-weight:800;color:var(--gold)}
.hero-year,.hero-eps{font-size:13px;color:var(--muted);font-weight:600}
.hero-genres{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:20px}
.hero-genre-tag{padding:4px 12px;border-radius:4px;background:rgba(255,255,255,.07);font-size:12px;font-weight:700;letter-spacing:.5px;color:var(--muted)}
.hero-desc{font-size:15px;line-height:1.7;color:rgba(240,240,245,.75);margin-bottom:32px;font-weight:400;max-width:480px}
.hero-actions{display:flex;gap:12px;flex-wrap:wrap}
.btn-watch{display:flex;align-items:center;gap:10px;padding:13px 28px;background:var(--red);color:white;font-family:'Nunito';font-size:15px;font-weight:800;border:none;border-radius:var(--radius);cursor:pointer;transition:all .25s}
.btn-watch:hover{background:var(--red2);transform:scale(1.03)}
.btn-watch-icon{font-size:18px}
.btn-more{display:flex;align-items:center;gap:10px;padding:13px 24px;background:rgba(255,255,255,.1);color:var(--text);font-family:'Nunito';font-size:15px;font-weight:700;border:none;border-radius:var(--radius);cursor:pointer;transition:all .25s;backdrop-filter:blur(8px)}
.btn-more:hover{background:rgba(255,255,255,.18)}
.btn-add{width:48px;height:48px;background:rgba(255,255,255,.1);color:var(--text);font-size:20px;border:none;border-radius:var(--radius);cursor:pointer;transition:all .25s;backdrop-filter:blur(8px)}
.btn-add:hover{background:rgba(255,255,255,.18)}

/* ── ROWS ── */
.rows{padding:0 4% 80px}
.row{margin-bottom:48px}
.row-header{display:flex;align-items:center;justify-content:space-between;margin-bottom:18px}
.row-title{font-family:'Bebas Neue',sans-serif;font-size:24px;letter-spacing:1.5px;color:var(--text)}
.row-title .tag{font-family:'Nunito';font-size:11px;font-weight:800;letter-spacing:2px;text-transform:uppercase;padding:3px 10px;border-radius:4px;margin-left:10px;vertical-align:middle}
.tag-new{background:rgba(230,57,70,.2);color:var(--red)}
.tag-top{background:rgba(255,209,102,.15);color:var(--gold)}
.tag-free{background:rgba(6,214,160,.15);color:var(--cyan)}
.row-see-all{font-size:13px;font-weight:700;color:var(--red);cursor:pointer;transition:color .2s;white-space:nowrap}
.row-see-all:hover{color:var(--red2)}
.cards-track{display:flex;gap:14px;overflow-x:auto;padding-bottom:8px;scrollbar-width:none;scroll-snap-type:x mandatory}
.cards-track::-webkit-scrollbar{display:none}

/* ── ANIME CARD ── */
.anime-card{flex-shrink:0;width:180px;scroll-snap-align:start;cursor:pointer;position:relative;border-radius:var(--radius);overflow:hidden;transition:transform .3s,z-index 0s .3s;z-index:1}
.anime-card:hover{transform:scale(1.08);z-index:10;transition:transform .3s,z-index 0s}
.anime-card.wide{width:280px}
.anime-card.tall{width:160px}
.anime-poster{width:100%;aspect-ratio:3/4;object-fit:cover;display:block;background:var(--card2)}
.anime-card.wide .anime-poster{aspect-ratio:16/9}
.anime-hover{position:absolute;inset:0;background:linear-gradient(to top,rgba(10,10,15,.98) 0%,rgba(10,10,15,.6) 50%,transparent 75%);opacity:0;transition:opacity .3s;display:flex;flex-direction:column;justify-content:flex-end;padding:14px}
.anime-card:hover .anime-hover{opacity:1}
.ah-title{font-size:13px;font-weight:800;line-height:1.3;margin-bottom:5px}
.ah-meta{font-size:11px;color:var(--muted);margin-bottom:8px;display:flex;gap:8px}
.ah-score{color:var(--gold);font-weight:700}
.ah-btns{display:flex;gap:6px}
.ah-btn{flex:1;padding:7px 0;border:none;border-radius:5px;font-family:'Nunito';font-size:11px;font-weight:800;cursor:pointer;transition:all .2s}
.ah-btn.play{background:var(--red);color:white}
.ah-btn.play:hover{background:var(--red2)}
.ah-btn.add{background:rgba(255,255,255,.1);color:var(--text)}
.ah-btn.add:hover{background:rgba(255,255,255,.2)}
.anime-rank{position:absolute;top:8px;left:8px;background:var(--red);color:white;font-family:'Bebas Neue';font-size:18px;letter-spacing:1px;padding:2px 8px;border-radius:4px;line-height:1.4}
.anime-badge{position:absolute;top:8px;right:8px;padding:3px 8px;border-radius:4px;font-size:10px;font-weight:800;letter-spacing:.5px}
.badge-new{background:var(--red);color:white}
.badge-free{background:var(--cyan);color:#0a0a0f}
.badge-dub{background:var(--blue);color:white}

/* ── GENRE STRIP ── */
.genre-strip{padding:0 4% 40px}
.genre-strip-title{font-family:'Bebas Neue',sans-serif;font-size:24px;letter-spacing:1.5px;margin-bottom:16px}
.genre-pills{display:flex;gap:10px;overflow-x:auto;padding-bottom:8px;scrollbar-width:none}
.genre-pills::-webkit-scrollbar{display:none}
.genre-pill{flex-shrink:0;padding:9px 22px;border-radius:30px;border:1px solid var(--border);background:var(--card);color:var(--muted);font-size:13px;font-weight:700;cursor:pointer;transition:all .2s;white-space:nowrap}
.genre-pill:hover,.genre-pill.active{background:var(--red);border-color:var(--red);color:white}

/* ── SOURCES SECTION ── */
.sources{padding:60px 4%;background:var(--surface);border-top:1px solid var(--border);border-bottom:1px solid var(--border);margin-bottom:48px}
.sources-title{font-family:'Bebas Neue',sans-serif;font-size:28px;letter-spacing:1.5px;text-align:center;margin-bottom:8px}
.sources-sub{text-align:center;font-size:14px;color:var(--muted);margin-bottom:40px}
.sources-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:16px;max-width:900px;margin:0 auto}
.source-card{background:var(--card);border-radius:var(--radius-lg);padding:24px 20px;text-align:center;border:1px solid var(--border);cursor:pointer;transition:all .25s;text-decoration:none;display:block}
.source-card:hover{border-color:var(--red);transform:translateY(-4px);background:var(--card2)}
.source-icon{font-size:36px;margin-bottom:10px}
.source-name{font-size:15px;font-weight:800;color:var(--text);margin-bottom:4px}
.source-type{font-size:11px;color:var(--muted);letter-spacing:1px;text-transform:uppercase}
.source-tag{display:inline-block;margin-top:8px;padding:3px 10px;border-radius:20px;font-size:10px;font-weight:800;letter-spacing:.5px}
.st-free{background:rgba(6,214,160,.15);color:var(--cyan)}
.st-sub{background:rgba(230,57,70,.12);color:var(--red)}
.st-youtube{background:rgba(255,0,0,.12);color:#ff4444}

/* ── DETAIL MODAL ── */
.modal-overlay{position:fixed;inset:0;background:rgba(10,10,15,.85);backdrop-filter:blur(12px);z-index:400;display:flex;align-items:center;justify-content:center;padding:20px;opacity:0;pointer-events:none;transition:opacity .3s}
.modal-overlay.open{opacity:1;pointer-events:all}
.modal{background:var(--card);border-radius:var(--radius-lg);width:100%;max-width:860px;max-height:90vh;overflow-y:auto;position:relative;animation:slideUp .3s ease}
@keyframes slideUp{from{transform:translateY(30px);opacity:0}to{transform:none;opacity:1}}
.modal-hero{width:100%;aspect-ratio:16/9;position:relative;overflow:hidden;border-radius:var(--radius-lg) var(--radius-lg) 0 0}
.modal-hero img{width:100%;height:100%;object-fit:cover}
.modal-hero-overlay{position:absolute;inset:0;background:linear-gradient(to top,var(--card) 0%,transparent 60%)}
.modal-close{position:absolute;top:16px;right:16px;width:38px;height:38px;border-radius:50%;background:rgba(10,10,15,.7);border:1px solid var(--border);color:var(--text);font-size:18px;cursor:pointer;display:flex;align-items:center;justify-content:center;z-index:10;transition:background .2s}
.modal-close:hover{background:var(--red)}
.modal-body{padding:24px 32px 36px}
.modal-title{font-family:'Bebas Neue',sans-serif;font-size:42px;letter-spacing:2px;line-height:1;margin-bottom:10px}
.modal-meta{display:flex;gap:16px;align-items:center;flex-wrap:wrap;margin-bottom:14px}
.modal-score{color:var(--gold);font-weight:800;font-size:16px}
.modal-info{font-size:13px;color:var(--muted);font-weight:600}
.modal-genres{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:18px}
.modal-genre{padding:5px 14px;border-radius:4px;background:rgba(255,255,255,.06);font-size:12px;font-weight:700;color:var(--muted)}
.modal-desc{font-size:14px;line-height:1.75;color:rgba(240,240,245,.75);margin-bottom:28px}
.modal-actions{display:flex;gap:12px;flex-wrap:wrap;margin-bottom:28px}
.modal-sources-title{font-size:13px;font-weight:800;letter-spacing:1.5px;text-transform:uppercase;color:var(--muted);margin-bottom:14px}
.modal-sources-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(140px,1fr));gap:10px}
.modal-source-btn{display:flex;align-items:center;gap:10px;padding:12px 16px;background:var(--card2);border:1px solid var(--border);border-radius:var(--radius);cursor:pointer;transition:all .2s;text-decoration:none;color:var(--text)}
.modal-source-btn:hover{border-color:var(--red);background:rgba(230,57,70,.08)}
.msb-icon{font-size:20px}
.msb-info{}
.msb-name{font-size:13px;font-weight:700}
.msb-type{font-size:10px;color:var(--muted)}
.ep-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(60px,1fr));gap:8px;max-height:200px;overflow-y:auto}
.ep-btn{padding:10px;background:var(--card2);border:1px solid var(--border);border-radius:6px;font-family:'Nunito';font-size:13px;font-weight:700;color:var(--muted);cursor:pointer;text-align:center;transition:all .2s}
.ep-btn:hover{background:var(--red);border-color:var(--red);color:white}
.ep-btn.watched{background:rgba(6,214,160,.1);border-color:rgba(6,214,160,.3);color:var(--cyan)}

/* ── TRAILER MODAL ── */
.trailer-overlay{position:fixed;inset:0;background:rgba(0,0,0,.92);z-index:500;display:flex;align-items:center;justify-content:center;opacity:0;pointer-events:none;transition:opacity .3s}
.trailer-overlay.open{opacity:1;pointer-events:all}
.trailer-wrap{width:100%;max-width:900px;aspect-ratio:16/9;position:relative;padding:0 20px}
.trailer-wrap iframe{width:100%;height:100%;border:none;border-radius:var(--radius-lg)}
.trailer-close{position:absolute;top:-44px;right:20px;background:none;border:none;color:white;font-size:28px;cursor:pointer;opacity:.7;transition:opacity .2s}
.trailer-close:hover{opacity:1}

/* ── WATCHLIST ── */
.watchlist-panel{position:fixed;right:0;top:0;bottom:0;width:320px;background:var(--surface);border-left:1px solid var(--border);z-index:150;transform:translateX(100%);transition:transform .3s;padding:80px 24px 24px;overflow-y:auto}
.watchlist-panel.open{transform:none}
.wl-title{font-family:'Bebas Neue',sans-serif;font-size:26px;letter-spacing:1.5px;margin-bottom:20px;display:flex;justify-content:space-between;align-items:center}
.wl-close{background:none;border:none;color:var(--muted);font-size:20px;cursor:pointer}
.wl-item{display:flex;gap:12px;padding:12px 0;border-bottom:1px solid var(--border);align-items:center}
.wl-thumb{width:54px;height:72px;object-fit:cover;border-radius:5px;flex-shrink:0}
.wl-info{flex:1;min-width:0}
.wl-name{font-size:13px;font-weight:700;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;margin-bottom:4px}
.wl-ep{font-size:11px;color:var(--muted)}
.wl-remove{background:none;border:none;color:var(--muted);font-size:16px;cursor:pointer;flex-shrink:0;transition:color .2s}
.wl-remove:hover{color:var(--red)}
.wl-empty{text-align:center;padding:40px 20px;color:var(--muted);font-size:14px;line-height:1.7}
.wl-count-badge{position:absolute;top:-4px;right:-4px;width:18px;height:18px;border-radius:50%;background:var(--red);color:white;font-size:10px;font-weight:800;display:flex;align-items:center;justify-content:center;opacity:0;transition:opacity .2s}
.wl-count-badge.show{opacity:1}

/* ── FOOTER ── */
footer{background:var(--surface);border-top:1px solid var(--border);padding:48px 4% 32px}
.footer-grid{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:40px;margin-bottom:48px}
.footer-logo{font-family:'Bebas Neue',sans-serif;font-size:28px;letter-spacing:2px;background:linear-gradient(135deg,var(--red),var(--red2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;margin-bottom:12px}
.footer-tagline{font-size:13px;color:var(--muted);line-height:1.7;max-width:240px}
.footer-col-title{font-size:11px;font-weight:800;letter-spacing:2px;text-transform:uppercase;color:var(--muted);margin-bottom:16px}
.footer-links{list-style:none;display:flex;flex-direction:column;gap:10px}
.footer-links a{font-size:13px;color:rgba(240,240,245,.5);text-decoration:none;transition:color .2s;cursor:pointer}
.footer-links a:hover{color:var(--red)}
.footer-bottom{display:flex;justify-content:space-between;align-items:center;border-top:1px solid var(--border);padding-top:28px;flex-wrap:wrap;gap:16px}
.footer-legal{font-size:12px;color:var(--muted)}
.footer-legal a{color:var(--red);text-decoration:none}
.disclaimer{background:rgba(255,209,102,.05);border:1px solid rgba(255,209,102,.15);border-radius:var(--radius);padding:14px 20px;margin-top:20px;font-size:12px;color:rgba(255,209,102,.7);line-height:1.6;text-align:center}

/* ── TOAST ── */
.toast{position:fixed;bottom:30px;left:50%;transform:translateX(-50%) translateY(20px);background:var(--card2);border:1px solid var(--border);color:var(--text);padding:12px 24px;border-radius:var(--radius);font-size:14px;font-weight:600;z-index:600;opacity:0;transition:all .3s;pointer-events:none}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0)}

/* ── RESPONSIVE ── */
@media(max-width:900px){
  .nav-links{display:none}
  .hamburger{display:block}
  .footer-grid{grid-template-columns:1fr 1fr;gap:28px}
  .hero-title{font-size:52px}
}
@media(max-width:600px){
  .hero{padding:0 4% 60px}
  .hero-title{font-size:42px}
  .hero-desc{display:none}
  .footer-grid{grid-template-columns:1fr}
  .modal-body{padding:16px 20px 28px}
  .modal-title{font-size:30px}
  .sources-grid{grid-template-columns:repeat(2,1fr)}
}
</style>
</head>
<body>

<!-- NAV -->
<nav id="nav">
  <div class="nav-logo" onclick="scrollTo(0,0)">Anime<span>Vault</span></div>
  <div class="nav-links">
    <a class="active" onclick="filterGenre('')">Home</a>
    <a onclick="document.getElementById('genre-strip').scrollIntoView({behavior:'smooth'})">Browse</a>
    <a onclick="document.getElementById('sources-section').scrollIntoView({behavior:'smooth'})">Where to Watch</a>
    <a onclick="toggleWatchlist()">My List</a>
  </div>
  <div class="nav-right">
    <button class="nav-search-btn" onclick="toggleSearch()" title="Search">🔍</button>
    <div style="position:relative">
      <div class="nav-avatar" onclick="toggleWatchlist()" title="My Watchlist">🎌</div>
      <div class="wl-count-badge" id="wlBadge">0</div>
    </div>
    <button class="hamburger" onclick="showToast('Mobile menu coming soon!')">☰</button>
  </div>
</nav>

<!-- SEARCH OVERLAY -->
<div class="search-overlay" id="searchOverlay">
  <div class="search-box">
    <input type="text" id="searchInput" placeholder="Search anime titles, genres, studios…" oninput="handleSearch(this.value)" autofocus>
    <button class="search-close" onclick="toggleSearch()">✕</button>
  </div>
  <div class="search-tags">
    <div class="search-tag" onclick="quickSearch('action')">⚔️ Action</div>
    <div class="search-tag" onclick="quickSearch('romance')">💕 Romance</div>
    <div class="search-tag" onclick="quickSearch('isekai')">🌀 Isekai</div>
    <div class="search-tag" onclick="quickSearch('horror')">👻 Horror</div>
    <div class="search-tag" onclick="quickSearch('slice of life')">🌸 Slice of Life</div>
    <div class="search-tag" onclick="quickSearch('mecha')">🤖 Mecha</div>
    <div class="search-tag" onclick="quickSearch('sports')">⚽ Sports</div>
    <div class="search-tag" onclick="quickSearch('fantasy')">🧙 Fantasy</div>
  </div>
  <div class="search-results" id="searchResults"></div>
</div>

<!-- HERO -->
<div class="hero" id="heroSection">
  <div class="hero-bg">
    <img src="https://images.unsplash.com/photo-1578632767115-351597cf2477?w=1600&q=80" alt="Hero" id="heroBg">
  </div>
  <div class="hero-content">
    <div class="hero-badge">🔥 Trending Now</div>
    <h1 class="hero-title" id="heroTitle">ATTACK<br>ON <span class="accent">TITAN</span></h1>
    <div class="hero-meta">
      <span class="hero-score">★ 9.1</span>
      <span class="hero-year">2013–2023</span>
      <span class="hero-eps">87 Episodes</span>
      <span style="background:rgba(6,214,160,.15);color:var(--cyan);font-size:11px;font-weight:800;padding:3px 10px;border-radius:20px">Available Free</span>
    </div>
    <div class="hero-genres">
      <span class="hero-genre-tag">Action</span>
      <span class="hero-genre-tag">Dark Fantasy</span>
      <span class="hero-genre-tag">Post-Apocalyptic</span>
    </div>
    <p class="hero-desc" id="heroDesc">In a world where humanity hides behind enormous walls to escape the terror of the Titans — giant humanoid creatures who devour humans — young Eren Yeager vows revenge after his hometown is destroyed.</p>
    <div class="hero-actions">
      <button class="btn-watch" onclick="openTrailer('fubTsm2mugI')">
        <span class="btn-watch-icon">▶</span> Watch Trailer
      </button>
      <button class="btn-more" onclick="openModal(ANIME[0])">ℹ More Info</button>
      <button class="btn-add" onclick="addToWatchlist(ANIME[0])" title="Add to My List">＋</button>
    </div>
  </div>
</div>

<!-- ROWS -->
<div class="rows" id="mainRows">

  <!-- GENRE STRIP -->
  <div id="genre-strip" style="margin-bottom:32px">
    <div class="genre-pills" id="genrePills">
      <div class="genre-pill active" onclick="filterGenre('')">All Anime</div>
      <div class="genre-pill" onclick="filterGenre('action')">⚔️ Action</div>
      <div class="genre-pill" onclick="filterGenre('romance')">💕 Romance</div>
      <div class="genre-pill" onclick="filterGenre('isekai')">🌀 Isekai</div>
      <div class="genre-pill" onclick="filterGenre('horror')">👻 Horror</div>
      <div class="genre-pill" onclick="filterGenre('slice of life')">🌸 Slice of Life</div>
      <div class="genre-pill" onclick="filterGenre('sports')">⚽ Sports</div>
      <div class="genre-pill" onclick="filterGenre('mecha')">🤖 Mecha</div>
      <div class="genre-pill" onclick="filterGenre('fantasy')">🧙 Fantasy</div>
      <div class="genre-pill" onclick="filterGenre('psychological')">🧠 Psychological</div>
      <div class="genre-pill" onclick="filterGenre('comedy')">😄 Comedy</div>
      <div class="genre-pill" onclick="filterGenre('shounen')">💥 Shounen</div>
    </div>
  </div>

  <div id="row-trending" class="row">
    <div class="row-header">
      <div class="row-title">🔥 Trending Now <span class="tag tag-new">NEW</span></div>
      <span class="row-see-all" onclick="showAllAnime()">See All →</span>
    </div>
    <div class="cards-track" id="track-trending"></div>
  </div>

  <div id="row-toprated" class="row">
    <div class="row-header">
      <div class="row-title">⭐ Top Rated All Time <span class="tag tag-top">TOP</span></div>
      <span class="row-see-all" onclick="showAllAnime()">See All →</span>
    </div>
    <div class="cards-track" id="track-toprated"></div>
  </div>

  <div id="row-free" class="row">
    <div class="row-header">
      <div class="row-title">✅ Watch Free Today <span class="tag tag-free">FREE</span></div>
      <span class="row-see-all" onclick="showAllAnime()">See All →</span>
    </div>
    <div class="cards-track" id="track-free"></div>
  </div>

  <div id="row-classics" class="row">
    <div class="row-header">
      <div class="row-title">🏛️ Timeless Classics</div>
      <span class="row-see-all" onclick="showAllAnime()">See All →</span>
    </div>
    <div class="cards-track" id="track-classics"></div>
  </div>

  <div id="row-new" class="row">
    <div class="row-header">
      <div class="row-title">🆕 New Releases <span class="tag tag-new">2024</span></div>
      <span class="row-see-all" onclick="showAllAnime()">See All →</span>
    </div>
    <div class="cards-track" id="track-new"></div>
  </div>

</div>

<!-- WHERE TO WATCH -->
<div id="sources-section" class="sources">
  <div class="sources-title">📺 Where to Watch Legally</div>
  <div class="sources-sub">AnimeVault links you to official, licensed streaming sources. Support the creators!</div>
  <div class="sources-grid">
    <a class="source-card" href="https://www.crunchyroll.com" target="_blank" rel="noopener">
      <div class="source-icon">🟠</div>
      <div class="source-name">Crunchyroll</div>
      <div class="source-type">Largest Anime Library</div>
      <span class="source-tag st-free">Free + Premium</span>
    </a>
    <a class="source-card" href="https://www.netflix.com" target="_blank" rel="noopener">
      <div class="source-icon">🔴</div>
      <div class="source-name">Netflix</div>
      <div class="source-type">Originals & Licensed</div>
      <span class="source-tag st-sub">Subscription</span>
    </a>
    <a class="source-card" href="https://www.funimation.com" target="_blank" rel="noopener">
      <div class="source-icon">🟣</div>
      <div class="source-name">Funimation</div>
      <div class="source-type">Dubbed Specialist</div>
      <span class="source-tag st-free">Free + Premium</span>
    </a>
    <a class="source-card" href="https://www.hidive.com" target="_blank" rel="noopener">
      <div class="source-icon">🔵</div>
      <div class="source-name">HIDIVE</div>
      <div class="source-type">Simulcast & Classics</div>
      <span class="source-tag st-sub">Subscription</span>
    </a>
    <a class="source-card" href="https://www.youtube.com/@CrunchyrollDubs" target="_blank" rel="noopener">
      <div class="source-icon">▶️</div>
      <div class="source-name">YouTube</div>
      <div class="source-type">Official Channels</div>
      <span class="source-tag st-youtube">Free</span>
    </a>
    <a class="source-card" href="https://www.amazon.com/Prime-Video" target="_blank" rel="noopener">
      <div class="source-icon">🟡</div>
      <div class="source-name">Prime Video</div>
      <div class="source-type">Exclusive Originals</div>
      <span class="source-tag st-sub">Prime</span>
    </a>
  </div>
  <div class="disclaimer">⚠️ AnimeVault is a discovery platform only. We link exclusively to official, licensed streaming services. We do not host, stream, or distribute any copyrighted content. Always watch anime legally to support the creators and studios who make it possible.</div>
</div>

<!-- DETAIL MODAL -->
<div class="modal-overlay" id="detailModal">
  <div class="modal" id="modalContent">
    <div class="modal-hero">
      <img id="modalHeroImg" src="" alt="">
      <div class="modal-hero-overlay"></div>
      <button class="modal-close" onclick="closeModal()">✕</button>
    </div>
    <div class="modal-body">
      <div class="modal-title" id="modalTitle"></div>
      <div class="modal-meta">
        <span class="modal-score" id="modalScore"></span>
        <span class="modal-info" id="modalYear"></span>
        <span class="modal-info" id="modalEps"></span>
        <span class="modal-info" id="modalStudio"></span>
      </div>
      <div class="modal-genres" id="modalGenres"></div>
      <div class="modal-desc" id="modalDesc"></div>
      <div class="modal-actions">
        <button class="btn-watch" id="modalTrailerBtn">▶ Watch Trailer</button>
        <button class="btn-more" id="modalAddBtn">＋ Add to My List</button>
      </div>
      <div class="modal-sources-title">Available On</div>
      <div class="modal-sources-grid" id="modalSources"></div>
      <div style="margin-top:24px">
        <div class="modal-sources-title" style="margin-bottom:12px">Episodes</div>
        <div class="ep-grid" id="epGrid"></div>
      </div>
    </div>
  </div>
</div>

<!-- TRAILER MODAL -->
<div class="trailer-overlay" id="trailerOverlay">
  <div class="trailer-wrap">
    <button class="trailer-close" onclick="closeTrailer()">✕</button>
    <iframe id="trailerFrame" src="" allow="autoplay;encrypted-media" allowfullscreen></iframe>
  </div>
</div>

<!-- WATCHLIST PANEL -->
<div class="watchlist-panel" id="watchlistPanel">
  <div class="wl-title">My List <button class="wl-close" onclick="toggleWatchlist()">✕</button></div>
  <div id="watchlistItems">
    <div class="wl-empty">✨ Your list is empty!<br><br>Browse anime and tap <strong>+</strong> to add titles to watch later.</div>
  </div>
</div>

<!-- FOOTER -->
<footer>
  <div class="footer-grid">
    <div>
      <div class="footer-logo">AnimeVault</div>
      <div class="footer-tagline">Your ultimate guide to discovering and watching anime legally across all major platforms.</div>
    </div>
    <div>
      <div class="footer-col-title">Discover</div>
      <ul class="footer-links">
        <li><a onclick="filterGenre('')">All Anime</a></li>
        <li><a onclick="filterGenre('action')">Action</a></li>
        <li><a onclick="filterGenre('romance')">Romance</a></li>
        <li><a onclick="filterGenre('isekai')">Isekai</a></li>
        <li><a onclick="filterGenre('horror')">Horror</a></li>
      </ul>
    </div>
    <div>
      <div class="footer-col-title">Platforms</div>
      <ul class="footer-links">
        <li><a href="https://www.crunchyroll.com" target="_blank">Crunchyroll</a></li>
        <li><a href="https://www.netflix.com" target="_blank">Netflix</a></li>
        <li><a href="https://www.funimation.com" target="_blank">Funimation</a></li>
        <li><a href="https://www.hidive.com" target="_blank">HIDIVE</a></li>
        <li><a href="https://www.amazon.com/Prime-Video" target="_blank">Prime Video</a></li>
      </ul>
    </div>
    <div>
      <div class="footer-col-title">About</div>
      <ul class="footer-links">
        <li><a>About Us</a></li>
        <li><a>Privacy Policy</a></li>
        <li><a>Terms of Service</a></li>
        <li><a>Contact</a></li>
        <li><a>Legal Notice</a></li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <div class="footer-legal">© 2025 AnimeVault. A discovery platform. All anime titles, images and trademarks belong to their respective owners. We link only to <a href="#sources-section">licensed streaming services</a>.</div>
  </div>
</footer>

<!-- TOAST -->
<div class="toast" id="toast"></div>

<script>
// ══════════ ANIME DATA ══════════
const ANIME = [
  {id:1,title:"Attack on Titan",year:"2013–2023",eps:87,score:9.1,studio:"MAPPA / WIT",genres:["action","dark fantasy","post-apocalyptic","shounen"],desc:"Humanity lives behind enormous walls to escape the terror of Titans — giant humanoid creatures who devour humans. Young Eren Yeager vows revenge after his hometown is destroyed.",img:"https://images.unsplash.com/photo-1578632767115-351597cf2477?w=800&q=80",badge:"free",trailer:"fubTsm2mugI",trending:true,toprated:true,free:true,classic:false,newrel:false,
  sources:[{icon:"🟠",name:"Crunchyroll",type:"Free + Sub",url:"https://www.crunchyroll.com/series/GR751KNZY"},{icon:"🔴",name:"Netflix",type:"Subscription",url:"https://www.netflix.com"},{icon:"▶️",name:"YouTube",type:"Free",url:"https://www.youtube.com/@Crunchyroll"}]},

  {id:2,title:"Demon Slayer",year:"2019–",eps:44,score:8.9,studio:"ufotable",genres:["action","fantasy","historical","shounen"],desc:"Tanjiro Kamado's life is shattered when demons slaughter his family. His sister Nezuko is the sole survivor, but she has been transformed into a demon. Tanjiro sets out to find a cure and avenge his family.",img:"https://images.unsplash.com/photo-1580477667995-2b94f01c9516?w=800&q=80",badge:"new",trailer:"VQGCKyvzIM4",trending:true,toprated:true,free:false,classic:false,newrel:true,
  sources:[{icon:"🟠",name:"Crunchyroll",type:"Subscription",url:"https://www.crunchyroll.com"},{icon:"🔴",name:"Netflix",type:"Subscription",url:"https://www.netflix.com"},{icon:"🟡",name:"Prime Video",type:"Prime",url:"https://www.amazon.com/Prime-Video"}]},

  {id:3,title:"Fullmetal Alchemist: Brotherhood",year:"2009–2010",eps:64,score:9.2,studio:"Bones",genres:["action","adventure","fantasy","shounen"],desc:"Two brothers use alchemy in their search for the Philosopher's Stone to restore their bodies after a failed alchemical ritual. One of the greatest anime stories ever told.",img:"https://images.unsplash.com/photo-1614680376573-df3480f0c6ff?w=800&q=80",badge:"free",trailer:"--IcmZkvL0Q",trending:false,toprated:true,free:true,classic:true,newrel:false,
  sources:[{icon:"🟠",name:"Crunchyroll",type:"Free",url:"https://www.crunchyroll.com"},{icon:"▶️",name:"YouTube",type:"Free",url:"https://www.youtube.com"}]},

  {id:4,title:"One Piece",year:"1999–",eps:1100,score:9.0,studio:"Toei Animation",genres:["action","adventure","comedy","shounen"],desc:"Monkey D. Luffy sets out on a voyage to become King of the Pirates, gathering a crew and searching for the legendary treasure One Piece across a world of endless adventure.",img:"https://images.unsplash.com/photo-1571757767119-68b8dbed8c97?w=800&q=80",badge:"free",trailer:"MCDfizqKDi0",trending:true,toprated:true,free:true,classic:true,newrel:false,
  sources:[{icon:"🟠",name:"Crunchyroll",type:"Free",url:"https://www.crunchyroll.com"},{icon:"🔴",name:"Netflix",type:"Subscription",url:"https://www.netflix.com"}]},

  {id:5,title:"Jujutsu Kaisen",year:"2020–",eps:47,score:8.7,studio:"MAPPA",genres:["action","horror","supernatural","shounen"],desc:"Yuji Itadori swallows a cursed object and becomes the host for the most powerful Curse — all to save his friends and help them reach a proper death.",img:"https://images.unsplash.com/photo-1614732414444-096e5f1122d5?w=800&q=80",badge:"new",trailer:"pkKu9hLT-t8",trending:true,toprated:false,free:false,classic:false,newrel:true,
  sources:[{icon:"🟠",name:"Crunchyroll",type:"Subscription",url:"https://www.crunchyroll.com"},{icon:"🔴",name:"Netflix",type:"Subscription",url:"https://www.netflix.com"}]},

  {id:6,title:"Naruto Shippuden",year:"2007–2017",eps:500,score:8.5,studio:"Pierrot",genres:["action","adventure","shounen"],desc:"Naruto Uzumaki, a young ninja with a fox demon inside him, seeks recognition and dreams of becoming the Hokage, the strongest ninja of his village.",img:"https://images.unsplash.com/photo-1541701494587-cb58502866ab?w=800&q=80",badge:"free",trailer:"tXZ-WNm7hEY",trending:false,toprated:true,free:true,classic:true,newrel:false,
  sources:[{icon:"🟠",name:"Crunchyroll",type:"Free",url:"https://www.crunchyroll.com"},{icon:"▶️",name:"YouTube",type:"Free",url:"https://www.youtube.com"}]},

  {id:7,title:"Your Name",year:"2016",eps:1,score:9.0,studio:"CoMix Wave Films",genres:["romance","fantasy","drama"],desc:"Two strangers find themselves linked in a dreamlike way — a high school boy in Tokyo and a girl from a small mountain town experience each other's lives through a mysterious body-swapping phenomenon.",img:"https://images.unsplash.com/photo-1535016120720-40c646be5580?w=800&q=80",badge:"free",trailer:"xU47nhruN-Q",trending:false,toprated:true,free:true,classic:false,newrel:false,
  sources:[{icon:"🟠",name:"Crunchyroll",type:"Free",url:"https://www.crunchyroll.com"},{icon:"🔴",name:"Netflix",type:"Subscription",url:"https://www.netflix.com"}]},

  {id:8,title:"Spy × Family",year:"2022–",eps:37,score:8.5,studio:"Wit × CloverWorks",genres:["action","comedy","slice of life","shounen"],desc:"A spy must maintain a fake family — with a wife who's secretly an assassin and a daughter who's secretly a telepath — to complete his mission. Wholesome chaos ensues.",img:"https://images.unsplash.com/photo-1586023492125-27b2c045efd7?w=800&q=80",badge:"new",trailer:"9rvm3JMqE2E",trending:true,toprated:false,free:false,classic:false,newrel:true,
  sources:[{icon:"🟠",name:"Crunchyroll",type:"Subscription",url:"https://www.crunchyroll.com"},{icon:"▶️",name:"YouTube",type:"Free Eps",url:"https://www.youtube.com/@Crunchyroll"}]},

  {id:9,title:"Hunter x Hunter",year:"2011–2014",eps:148,score:9.0,studio:"Madhouse",genres:["action","adventure","fantasy","shounen"],desc:"Gon Freecss discovers his father is a legendary Hunter and sets out to become one himself. A profoundly humanistic story about friendship, power, and the cost of ambition.",img:"https://images.unsplash.com/photo-1551218808-94e220e084d2?w=800&q=80",badge:"free",trailer:"D9iTQRB4XRk",trending:false,toprated:true,free:true,classic:true,newrel:false,
  sources:[{icon:"🟠",name:"Crunchyroll",type:"Free",url:"https://www.crunchyroll.com"},{icon:"🔴",name:"Netflix",type:"Subscription",url:"https://www.netflix.com"}]},

  {id:10,title:"Chainsaw Man",year:"2022–",eps:12,score:8.6,studio:"MAPPA",genres:["action","horror","dark fantasy","shounen"],desc:"Denji's mundane life as a devil hunter is transformed when he merges with his dog-devil Pochita, becoming Chainsaw Man — a devil with the power of a hero.",img:"https://images.unsplash.com/photo-1518709268805-4e9042af9f23?w=800&q=80",badge:"new",trailer:"dDSv_7Nn0ao",trending:true,toprated:false,free:false,classic:false,newrel:true,
  sources:[{icon:"🟠",name:"Crunchyroll",type:"Subscription",url:"https://www.crunchyroll.com"},{icon:"▶️",name:"YouTube",type:"Free Trailer",url:"https://www.youtube.com"}]},

  {id:11,title:"Violet Evergarden",year:"2018",eps:13,score:8.9,studio:"Kyoto Animation",genres:["drama","fantasy","slice of life","romance"],desc:"A former soldier begins work as an Auto Memory Doll, writing letters for others, as she attempts to understand the last words her loved one said to her: 'I love you.'",img:"https://images.unsplash.com/photo-1498736297812-3a08021f206f?w=800&q=80",badge:"free",trailer:"BmF-MVqSGaE",trending:false,toprated:true,free:true,classic:false,newrel:false,
  sources:[{icon:"🔴",name:"Netflix",type:"Subscription",url:"https://www.netflix.com"},{icon:"▶️",name:"YouTube",type:"Free Eps",url:"https://www.youtube.com"}]},

  {id:12,title:"Mushoku Tensei",year:"2021–",eps:46,score:8.5,studio:"Studio Bind",genres:["isekai","fantasy","adventure"],desc:"A 34-year-old jobless man is reborn into a magical fantasy world as Rudeus Greyrat. Given a second chance at life, he vows to live without regret.",img:"https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=800&q=80",badge:"new",trailer:"YRdFUPTEPl0",trending:true,toprated:false,free:false,classic:false,newrel:true,
  sources:[{icon:"🟠",name:"Crunchyroll",type:"Subscription",url:"https://www.crunchyroll.com"},{icon:"🟡",name:"Prime Video",type:"Prime",url:"https://www.amazon.com/Prime-Video"}]},

  {id:13,title:"Dragon Ball Z",year:"1989–1996",eps:291,score:8.7,studio:"Toei Animation",genres:["action","adventure","fantasy","shounen"],desc:"Son Goku and his allies protect Earth from increasingly powerful villains including alien refugees, artificial humans, and magical creatures. The defining anime of a generation.",img:"https://images.unsplash.com/photo-1607604276583-eef5d076aa5f?w=800&q=80",badge:"free",trailer:"E2ViBzLvFRU",trending:false,toprated:false,free:true,classic:true,newrel:false,
  sources:[{icon:"🟠",name:"Crunchyroll",type:"Free",url:"https://www.crunchyroll.com"},{icon:"▶️",name:"YouTube",type:"Free",url:"https://www.youtube.com"}]},

  {id:14,title:"Frieren: Beyond Journey's End",year:"2023–",eps:28,score:9.3,studio:"Madhouse",genres:["fantasy","adventure","slice of life","drama"],desc:"An elven mage reflects on her adventures with a party of heroes — and grapples with the weight of immortality and the fleeting nature of human connection.",img:"https://images.unsplash.com/photo-1477959858617-67f85cf4f1df?w=800&q=80",badge:"new",trailer:"B_1DKLcvMSA",trending:true,toprated:true,free:false,classic:false,newrel:true,
  sources:[{icon:"🟠",name:"Crunchyroll",type:"Subscription",url:"https://www.crunchyroll.com"},{icon:"🔵",name:"HIDIVE",type:"Subscription",url:"https://www.hidive.com"}]},

  {id:15,title:"Cowboy Bebop",year:"1998–1999",eps:26,score:9.0,studio:"Sunrise",genres:["action","sci-fi","noir","space"],desc:"The adventures of a group of bounty hunters aboard the spacecraft Bebop in 2071, a future where humanity has colonised many planets of the Solar System.",img:"https://images.unsplash.com/photo-1419242902214-272b3f66ee7a?w=800&q=80",badge:"free",trailer:"FeT_bwxA9rA",trending:false,toprated:true,free:true,classic:true,newrel:false,
  sources:[{icon:"🟠",name:"Crunchyroll",type:"Free",url:"https://www.crunchyroll.com"},{icon:"🔴",name:"Netflix",type:"Subscription",url:"https://www.netflix.com"}]},

  {id:16,title:"Blue Lock",year:"2022–",eps:24,score:8.4,studio:"Eight Bit",genres:["sports","psychology","action","shounen"],desc:"To create the world's greatest striker, 300 high school soccer players are put through a brutal training program called Blue Lock. Only one will survive.",img:"https://images.unsplash.com/photo-1431324155629-1a6dae1434d5w=800&q=80",badge:"new",trailer:"a4PkPoE5l-A",trending:true,toprated:false,free:false,classic:false,newrel:true,
  sources:[{icon:"🟠",name:"Crunchyroll",type:"Subscription",url:"https://www.crunchyroll.com"}]},
];

// ══════════ STATE ══════════
let watchlist = JSON.parse(localStorage.getItem('av_watchlist') || '[]');
let watchedEps = JSON.parse(localStorage.getItem('av_eps') || '{}');
let currentAnime = null;

// ══════════ RENDER ROWS ══════════
function makeCard(anime, showRank, rank) {
  const inList = watchlist.some(w => w.id === anime.id);
  return `
    <div class="anime-card" onclick="openModal(ANIME[${anime.id-1}])">
      ${showRank ? `<div class="anime-rank">#${rank}</div>` : ''}
      ${anime.badge ? `<span class="anime-badge badge-${anime.badge === 'free' ? 'free' : anime.badge === 'new' ? 'new' : 'dub'}">${anime.badge === 'free' ? 'FREE' : anime.badge === 'new' ? 'NEW' : 'DUB'}</span>` : ''}
      <img class="anime-poster" src="${anime.img}" alt="${anime.title}" loading="lazy">
      <div class="anime-hover">
        <div class="ah-title">${anime.title}</div>
        <div class="ah-meta">
          <span class="ah-score">★ ${anime.score}</span>
          <span>${anime.year}</span>
        </div>
        <div class="ah-btns">
          <button class="ah-btn play" onclick="event.stopPropagation();openTrailer('${anime.trailer}')">▶ Trailer</button>
          <button class="ah-btn add" onclick="event.stopPropagation();addToWatchlist(ANIME[${anime.id-1}])">${inList ? '✓' : '+'}</button>
        </div>
      </div>
    </div>`;
}

function renderRow(trackId, list, showRank) {
  const track = document.getElementById(trackId);
  if (!track) return;
  track.innerHTML = list.map((a, i) => makeCard(a, showRank, i+1)).join('');
}

function renderAll() {
  renderRow('track-trending', ANIME.filter(a => a.trending), false);
  renderRow('track-toprated', ANIME.filter(a => a.toprated).sort((a,b) => b.score - a.score), true);
  renderRow('track-free', ANIME.filter(a => a.free), false);
  renderRow('track-classics', ANIME.filter(a => a.classic), false);
  renderRow('track-new', ANIME.filter(a => a.newrel), false);
}

// ══════════ FILTER ══════════
function filterGenre(g) {
  document.querySelectorAll('.genre-pill').forEach(p => p.classList.remove('active'));
  event.target?.classList.add('active');
  if (!g) { renderAll(); return; }
  const filtered = ANIME.filter(a => a.genres.some(genre => genre.includes(g)));
  ['track-trending','track-toprated','track-free','track-classics','track-new'].forEach(id => {
    const el = document.getElementById(id);
    if (el) el.innerHTML = filtered.length ? filtered.map(a => makeCard(a, false, 0)).join('') : '<div style="padding:20px;color:var(--muted);font-size:14px">No anime found for this genre in this row.</div>';
  });
  showToast(`Showing ${filtered.length} anime in: ${g}`);
}

function showAllAnime() {
  showToast('Showing all ' + ANIME.length + ' titles!');
  renderAll();
}

// ══════════ SEARCH ══════════
function toggleSearch() {
  const overlay = document.getElementById('searchOverlay');
  overlay.classList.toggle('open');
  if (overlay.classList.contains('open')) {
    setTimeout(() => document.getElementById('searchInput').focus(), 100);
    document.getElementById('searchResults').innerHTML = '';
  }
}

function handleSearch(q) {
  const results = document.getElementById('searchResults');
  if (!q.trim()) { results.innerHTML = ''; return; }
  const found = ANIME.filter(a =>
    a.title.toLowerCase().includes(q.toLowerCase()) ||
    a.genres.some(g => g.includes(q.toLowerCase()))
  );
  results.innerHTML = found.map(a => `
    <div class="anime-card" onclick="toggleSearch();openModal(ANIME[${a.id-1}])" style="width:auto">
      <img class="anime-poster" src="${a.img}" alt="${a.title}" style="aspect-ratio:3/4" loading="lazy">
      <div class="anime-hover">
        <div class="ah-title">${a.title}</div>
        <div class="ah-meta"><span class="ah-score">★ ${a.score}</span></div>
        <div class="ah-btns"><button class="ah-btn play" onclick="event.stopPropagation();toggleSearch();openTrailer('${a.trailer}')">▶</button><button class="ah-btn add" onclick="event.stopPropagation();addToWatchlist(ANIME[${a.id-1}])">+</button></div>
      </div>
    </div>
  `).join('') || '<div style="color:var(--muted);font-size:14px;padding:20px;text-align:center">No results found. Try another title or genre.</div>';
}

function quickSearch(g) {
  document.getElementById('searchInput').value = g;
  handleSearch(g);
}

// ══════════ MODAL ══════════
function openModal(anime) {
  currentAnime = anime;
  document.getElementById('modalHeroImg').src = anime.img;
  document.getElementById('modalTitle').textContent = anime.title;
  document.getElementById('modalScore').textContent = '★ ' + anime.score + ' / 10';
  document.getElementById('modalYear').textContent = anime.year;
  document.getElementById('modalEps').textContent = anime.eps + ' ep' + (anime.eps > 1 ? 's' : '');
  document.getElementById('modalStudio').textContent = '🎬 ' + anime.studio;
  document.getElementById('modalGenres').innerHTML = anime.genres.map(g => `<span class="modal-genre">${g}</span>`).join('');
  document.getElementById('modalDesc').textContent = anime.desc;

  const inList = watchlist.some(w => w.id === anime.id);
  document.getElementById('modalAddBtn').textContent = inList ? '✓ In My List' : '＋ Add to My List';
  document.getElementById('modalTrailerBtn').onclick = () => openTrailer(anime.trailer);
  document.getElementById('modalAddBtn').onclick = () => { addToWatchlist(anime); };

  document.getElementById('modalSources').innerHTML = anime.sources.map(s => `
    <a class="modal-source-btn" href="${s.url}" target="_blank" rel="noopener" onclick="showToast('Opening ${s.name}…')">
      <span class="msb-icon">${s.icon}</span>
      <div class="msb-info"><div class="msb-name">${s.name}</div><div class="msb-type">${s.type}</div></div>
    </a>
  `).join('');

  // Episode grid
  const eps = Math.min(anime.eps, 48);
  const watched = watchedEps[anime.id] || [];
  let epHTML = '';
  for (let i = 1; i <= eps; i++) {
    const isWatched = watched.includes(i);
    epHTML += `<button class="ep-btn ${isWatched ? 'watched' : ''}" onclick="toggleEp(${anime.id}, ${i}, this)" title="Episode ${i}">Ep ${i}</button>`;
  }
  if (anime.eps > 48) epHTML += `<div style="font-size:12px;color:var(--muted);padding:8px;text-align:center">+${anime.eps - 48} more episodes</div>`;
  document.getElementById('epGrid').innerHTML = epHTML;

  document.getElementById('detailModal').classList.add('open');
  document.body.style.overflow = 'hidden';
}

function closeModal() {
  document.getElementById('detailModal').classList.remove('open');
  document.body.style.overflow = '';
}

// ══════════ TRAILER ══════════
function openTrailer(ytId) {
  const overlay = document.getElementById('trailerOverlay');
  document.getElementById('trailerFrame').src = `https://www.youtube-nocookie.com/embed/${ytId}?autoplay=1&rel=0`;
  overlay.classList.add('open');
  document.body.style.overflow = 'hidden';
}

function closeTrailer() {
  document.getElementById('trailerFrame').src = '';
  document.getElementById('trailerOverlay').classList.remove('open');
  document.body.style.overflow = '';
}

// ══════════ WATCHLIST ══════════
function addToWatchlist(anime) {
  const exists = watchlist.some(w => w.id === anime.id);
  if (exists) {
    watchlist = watchlist.filter(w => w.id !== anime.id);
    showToast(`Removed "${anime.title}" from your list`);
  } else {
    watchlist.push(anime);
    showToast(`Added "${anime.title}" to your list! 📌`);
  }
  localStorage.setItem('av_watchlist', JSON.stringify(watchlist));
  updateWatchlistUI();
  renderAll();
  if (currentAnime) {
    const inList = watchlist.some(w => w.id === currentAnime.id);
    document.getElementById('modalAddBtn').textContent = inList ? '✓ In My List' : '＋ Add to My List';
  }
}

function toggleWatchlist() {
  document.getElementById('watchlistPanel').classList.toggle('open');
}

function updateWatchlistUI() {
  const badge = document.getElementById('wlBadge');
  badge.textContent = watchlist.length;
  badge.classList.toggle('show', watchlist.length > 0);

  const items = document.getElementById('watchlistItems');
  if (!watchlist.length) {
    items.innerHTML = '<div class="wl-empty">✨ Your list is empty!<br><br>Browse anime and tap <strong>+</strong> to add titles to watch later.</div>';
    return;
  }
  items.innerHTML = watchlist.map(a => `
    <div class="wl-item">
      <img class="wl-thumb" src="${a.img}" alt="${a.title}" loading="lazy">
      <div class="wl-info">
        <div class="wl-name">${a.title}</div>
        <div class="wl-ep">★ ${a.score} · ${a.eps} eps</div>
      </div>
      <button class="wl-remove" onclick="addToWatchlist(ANIME[${a.id-1}])">✕</button>
    </div>
  `).join('');
}

// ══════════ EPISODE TRACKER ══════════
function toggleEp(animeId, epNum, btn) {
  if (!watchedEps[animeId]) watchedEps[animeId] = [];
  const idx = watchedEps[animeId].indexOf(epNum);
  if (idx > -1) {
    watchedEps[animeId].splice(idx, 1);
    btn.classList.remove('watched');
    showToast(`Episode ${epNum} marked as unwatched`);
  } else {
    watchedEps[animeId].push(epNum);
    btn.classList.add('watched');
    showToast(`Episode ${epNum} marked as watched ✓`);
  }
  localStorage.setItem('av_eps', JSON.stringify(watchedEps));
}

// ══════════ TOAST ══════════
function showToast(msg, dur=3000) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  clearTimeout(t._timer);
  t._timer = setTimeout(() => t.classList.remove('show'), dur);
}

// ══════════ CLOSE ON OUTSIDE CLICK ══════════
document.getElementById('detailModal').addEventListener('click', e => { if (e.target === document.getElementById('detailModal')) closeModal(); });
document.getElementById('trailerOverlay').addEventListener('click', e => { if (e.target === document.getElementById('trailerOverlay')) closeTrailer(); });
document.addEventListener('keydown', e => {
  if (e.key === 'Escape') { closeModal(); closeTrailer(); document.getElementById('searchOverlay').classList.remove('open'); }
});

// ══════════ NAV SCROLL ══════════
window.addEventListener('scroll', () => {
  document.getElementById('nav').classList.toggle('scrolled', window.scrollY > 60);
});

// ══════════ INIT ══════════
renderAll();
updateWatchlistUI();
</script>
</body>
</html>
