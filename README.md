<html lang="ku" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, viewport-fit=cover">
<title>CAFE_64</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Arabic:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://unpkg.com/lucide@latest"></script>
<style>
:root{--bg:#FFF8F0;--fg:#2D1810;--muted:#9A8578;--accent:#C17F4E;--card:rgba(255,255,255,0.72);--glass:rgba(255,255,255,0.55);--glass-border:rgba(255,255,255,0.7);--glass-shine:rgba(255,255,255,0.9);--nav-bg:rgba(255,248,240,0.72);--shadow:rgba(45,24,16,0.1);--cat-bg:rgba(193,127,78,0.12);--cat-active:rgba(193,127,78,0.25);--danger:#DC2626;--success:#16A34A}
.dark{--bg:#1A1210;--fg:#F5E6D8;--muted:#9A8578;--accent:#D4956A;--card:rgba(40,28,22,0.72);--glass:rgba(60,40,30,0.5);--glass-border:rgba(100,70,50,0.4);--glass-shine:rgba(255,255,255,0.08);--nav-bg:rgba(26,18,16,0.78);--shadow:rgba(0,0,0,0.3);--cat-bg:rgba(212,149,106,0.12);--cat-active:rgba(212,149,106,0.25)}
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{width:100%;height:100%;overflow:hidden;font-family:'Noto Sans Arabic',sans-serif;background:var(--bg);color:var(--fg);transition:background .5s,color .5s}
body{display:flex;flex-direction:column}
#app{flex:1;overflow:hidden;position:relative}
.page{position:absolute;inset:0;overflow-y:auto;overflow-x:hidden;padding:80px 16px 110px;opacity:0;transform:translateY(30px) scale(0.97);pointer-events:none;transition:all .55s cubic-bezier(.4,0,.2,1);-webkit-overflow-scrolling:touch}
.page.active{opacity:1;transform:translateY(0) scale(1);pointer-events:auto}
.page::-webkit-scrollbar{display:none}
.liquid-bg{position:fixed;inset:0;z-index:0;overflow:hidden;pointer-events:none}
.blob{position:absolute;border-radius:50%;filter:blur(80px);opacity:.35;animation:blobFloat 12s ease-in-out infinite}
.dark .blob{opacity:.2}
.blob-1{width:300px;height:300px;background:radial-gradient(circle,#C17F4E,transparent);top:-50px;right:-80px}
.blob-2{width:250px;height:250px;background:radial-gradient(circle,#8B5E3C,transparent);bottom:100px;left:-60px;animation-delay:-4s}
.blob-3{width:200px;height:200px;background:radial-gradient(circle,#D4A574,transparent);top:40%;right:20%;animation-delay:-8s}
.dark .blob-1{background:radial-gradient(circle,#D4956A,transparent)}
.dark .blob-2{background:radial-gradient(circle,#6B3F22,transparent)}
.dark .blob-3{background:radial-gradient(circle,#8B5E3C,transparent)}
@keyframes blobFloat{0%,100%{transform:translate(0,0) scale(1)}25%{transform:translate(30px,-40px) scale(1.1)}50%{transform:translate(-20px,20px) scale(.95)}75%{transform:translate(15px,30px) scale(1.05)}}
.glass-card{background:var(--card);backdrop-filter:blur(20px) saturate(1.4);-webkit-backdrop-filter:blur(20px) saturate(1.4);border:1px solid var(--glass-border);border-radius:20px;box-shadow:0 8px 32px var(--shadow),inset 0 1px 0 var(--glass-shine);transition:all .4s cubic-bezier(.4,0,.2,1);position:relative;overflow:hidden}
.glass-card::before{content:'';position:absolute;top:0;left:0;right:0;height:50%;background:linear-gradient(180deg,var(--glass-shine),transparent);pointer-events:none;border-radius:20px 20px 0 0;opacity:.3}
.dark .glass-card::before{opacity:.05}
.glass-card:active{transform:scale(.97)}
.header-glass{background:var(--nav-bg);backdrop-filter:blur(24px) saturate(1.5);-webkit-backdrop-filter:blur(24px) saturate(1.5);border-bottom:1px solid var(--glass-border);box-shadow:0 2px 20px var(--shadow)}
.nav-glass{background:var(--nav-bg);backdrop-filter:blur(30px) saturate(1.6);-webkit-backdrop-filter:blur(30px) saturate(1.6);border-top:1px solid var(--glass-border);box-shadow:0 -4px 30px var(--shadow)}
.nav-item{display:flex;flex-direction:column;align-items:center;gap:2px;padding:6px 0;flex:1;transition:all .4s cubic-bezier(.4,0,.2,1);position:relative;cursor:pointer}
.nav-icon-wrap{width:44px;height:32px;border-radius:16px;display:flex;align-items:center;justify-content:center;transition:all .5s cubic-bezier(.4,0,.2,1);background:transparent}
.nav-item.active .nav-icon-wrap{background:var(--accent);box-shadow:0 4px 15px rgba(193,127,78,.4);transform:translateY(-4px) scale(1.05)}
.nav-label{font-size:10px;font-weight:500;color:var(--muted);transition:all .4s}
.nav-item.active .nav-label{color:var(--accent);font-weight:700;transform:translateY(-2px)}
.badge{position:absolute;top:0;right:calc(50% - 22px);min-width:18px;height:18px;border-radius:9px;background:#EF4444;color:#fff;font-size:10px;font-weight:700;display:flex;align-items:center;justify-content:center;padding:0 5px;transform:scale(0);transition:transform .3s cubic-bezier(.68,-.55,.27,1.55)}
.badge.show{transform:scale(1)}
.cat-btn{padding:10px 20px;border-radius:25px;font-size:13px;font-weight:600;border:1px solid var(--glass-border);background:var(--cat-bg);color:var(--fg);cursor:pointer;transition:all .35s cubic-bezier(.4,0,.2,1);white-space:nowrap;backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);font-family:inherit}
.cat-btn.active{background:var(--accent);color:#fff;border-color:var(--accent);box-shadow:0 4px 15px rgba(193,127,78,.35);transform:scale(1.05)}
.menu-item{display:flex;align-items:center;gap:14px;padding:12px;border-radius:18px;background:var(--card);border:1px solid var(--glass-border);backdrop-filter:blur(15px);-webkit-backdrop-filter:blur(15px);transition:all .35s cubic-bezier(.4,0,.2,1);position:relative;overflow:hidden}
.menu-item::after{content:'';position:absolute;top:0;left:0;right:0;height:40%;background:linear-gradient(180deg,rgba(255,255,255,.15),transparent);pointer-events:none}
.dark .menu-item::after{opacity:.03}
.menu-item:active{transform:scale(.98)}
.menu-img{width:82px;height:82px;border-radius:16px;object-fit:cover;flex-shrink:0;border:1px solid var(--glass-border)}
.qty-btn{width:34px;height:34px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:18px;font-weight:700;cursor:pointer;transition:all .25s;border:none;font-family:inherit}
.qty-btn.plus{background:var(--accent);color:#fff;box-shadow:0 2px 8px rgba(193,127,78,.3)}
.qty-btn.plus:active{transform:scale(.9)}
.qty-btn.minus{background:var(--cat-bg);color:var(--accent);border:1px solid var(--glass-border)}
.qty-btn.minus:active{transform:scale(.9)}
.qty-btn.remove{background:rgba(220,38,38,.1);color:var(--danger);width:30px;height:30px;font-size:14px;border-radius:50%}
.send-btn{width:100%;padding:16px;border-radius:16px;background:linear-gradient(135deg,var(--accent),#A06830);color:#fff;font-size:16px;font-weight:700;border:none;cursor:pointer;box-shadow:0 6px 25px rgba(193,127,78,.4);transition:all .35s cubic-bezier(.4,0,.2,1);position:relative;overflow:hidden;font-family:inherit}
.send-btn::before{content:'';position:absolute;top:0;left:-100%;width:100%;height:100%;background:linear-gradient(90deg,transparent,rgba(255,255,255,.2),transparent);transition:left .6s}
.send-btn:active{transform:scale(.97)}
.gallery-item{border-radius:16px;overflow:hidden;position:relative;aspect-ratio:1;cursor:pointer;transition:transform .4s cubic-bezier(.4,0,.2,1)}
.gallery-item:active{transform:scale(.96)}
.gallery-item img{width:100%;height:100%;object-fit:cover;transition:transform .6s}
.gallery-overlay{position:absolute;inset:0;background:linear-gradient(transparent 50%,rgba(0,0,0,.5));opacity:0;transition:opacity .3s;display:flex;align-items:flex-end;justify-content:center;padding-bottom:12px}
.gallery-item:hover .gallery-overlay,.gallery-item:active .gallery-overlay{opacity:1}
.toast{position:fixed;top:90px;left:50%;transform:translateX(-50%) translateY(-20px);padding:12px 24px;border-radius:14px;font-size:13px;font-weight:600;z-index:9999;opacity:0;transition:all .4s cubic-bezier(.4,0,.2,1);backdrop-filter:blur(20px);-webkit-backdrop-filter:blur(20px);pointer-events:none;white-space:nowrap}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0)}
.toast.success{background:rgba(22,163,74,.9);color:#fff}
.toast.error{background:rgba(220,38,38,.9);color:#fff}
.toast.info{background:var(--card);color:var(--fg);border:1px solid var(--glass-border)}
.table-card{aspect-ratio:1;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:8px;border-radius:20px;font-weight:700;font-size:18px;cursor:pointer;transition:all .4s cubic-bezier(.4,0,.2,1);position:relative;overflow:hidden}
.table-card.selected{box-shadow:0 0 0 3px var(--accent),0 8px 30px rgba(193,127,78,.3)}
.lightbox{position:fixed;inset:0;z-index:10000;background:rgba(0,0,0,.92);display:flex;align-items:center;justify-content:center;flex-direction:column;gap:16px;opacity:0;pointer-events:none;transition:opacity .35s}
.lightbox.open{opacity:1;pointer-events:auto}
.lightbox img{max-width:95%;max-height:70vh;border-radius:12px;object-fit:contain}
.header-btn{width:36px;height:36px;border-radius:12px;display:flex;align-items:center;justify-content:center;background:var(--cat-bg);border:1px solid var(--glass-border);cursor:pointer;transition:all .3s;color:var(--fg)}
.header-btn:active{transform:scale(.9)}
.lang-dropdown{position:absolute;top:50px;left:12px;background:var(--card);backdrop-filter:blur(20px);-webkit-backdrop-filter:blur(20px);border:1px solid var(--glass-border);border-radius:14px;padding:6px;min-width:120px;box-shadow:0 8px 30px var(--shadow);opacity:0;transform:translateY(-10px) scale(.95);pointer-events:none;transition:all .3s cubic-bezier(.4,0,.2,1);z-index:100}
.lang-dropdown.open{opacity:1;transform:translateY(0) scale(1);pointer-events:auto}
.lang-opt{padding:10px 16px;border-radius:10px;cursor:pointer;font-size:13px;font-weight:500;transition:background .2s;text-align:center}
.lang-opt:hover,.lang-opt.active{background:var(--cat-active)}
.fade-up{opacity:0;transform:translateY(20px);transition:all .5s cubic-bezier(.4,0,.2,1)}
.fade-up.visible{opacity:1;transform:translateY(0)}
.welcome-logo{animation:logoFloat 4s ease-in-out infinite}
@keyframes logoFloat{0%,100%{transform:translateY(0)}50%{transform:translateY(-10px)}}
.welcome-stars{animation:starsPulse 2s ease-in-out infinite}
@keyframes starsPulse{0%,100%{opacity:1}50%{opacity:.5}}
.welcome-icon-ring{width:56px;height:56px;border-radius:50%;background:linear-gradient(135deg,var(--accent),#A06830);display:flex;align-items:center;justify-content:center;box-shadow:0 6px 25px rgba(193,127,78,.4);margin-bottom:20px;animation:iconPulse 3s ease-in-out infinite}
@keyframes iconPulse{0%,100%{box-shadow:0 6px 25px rgba(193,127,78,.4)}50%{box-shadow:0 6px 40px rgba(193,127,78,.65)}}
.close-lightbox{position:absolute;top:20px;right:20px;background:rgba(255,255,255,.15);border:none;width:40px;height:40px;border-radius:50%;color:#fff;cursor:pointer;display:flex;align-items:center;justify-content:center}
@media(min-width:640px){.page{max-width:480px;margin:0 auto}}
</style>
</head>
<body>
<div class="liquid-bg"><div class="blob blob-1"></div><div class="blob blob-2"></div><div class="blob blob-3"></div></div>
<div id="toast" class="toast"></div>

<header class="header-glass fixed top-0 left-0 right-0 z-50 px-4 py-3 flex items-center justify-between" style="padding-top:max(12px,env(safe-area-inset-top))">
  <div class="flex items-center gap-3">
    <div id="langBtn" class="header-btn" onclick="toggleLang()">
      <i data-lucide="globe" style="width:18px;height:18px"></i>
    </div>
    <div id="langDropdown" class="lang-dropdown">
      <div class="lang-opt" data-lang="ku" onclick="setLang('ku')">کوردی</div>
      <div class="lang-opt" data-lang="ar" onclick="setLang('ar')">العربية</div>
      <div class="lang-opt" data-lang="en" onclick="setLang('en')">English</div>
    </div>
    <div id="themeBtn" class="header-btn" onclick="toggleTheme()">
      <i data-lucide="sun" style="width:18px;height:18px" class="theme-icon-light"></i>
      <i data-lucide="moon" style="width:18px;height:18px;display:none" class="theme-icon-dark"></i>
    </div>
  </div>
  <div class="flex items-center gap-2">
    <span style="font-weight:800;font-size:15px;letter-spacing:1px;color:var(--accent)">CAFE_64</span>
  </div>
</header>

<div id="app">
  <!-- Welcome -->
  <div class="page active" id="page-welcome">
    <div class="flex flex-col items-center justify-center" style="min-height:calc(100vh - 190px)">
      <div class="welcome-icon-ring">
        <i data-lucide="coffee" style="width:28px;height:28px;color:#fff"></i>
      </div>
      <div class="welcome-logo mb-6">
        <img id="logoImg" src="" alt="CAFE 64" style="width:220px;height:220px;object-fit:contain;border-radius:28px" class="glass-card p-4">
      </div>
      <h1 id="welcomeTitle" class="text-2xl font-black mb-2" style="color:var(--accent)"></h1>
      <p id="welcomeSub" class="text-center mb-8 px-4" style="color:var(--muted);font-size:14px;line-height:1.8"></p>
      <div class="welcome-stars flex gap-2 mb-8">
        <span style="color:var(--accent);font-size:22px">&#9733;</span>
        <span style="color:var(--accent);font-size:22px">&#9733;</span>
        <span style="color:var(--accent);font-size:22px">&#9733;</span>
      </div>
      <button onclick="navigateTo('tables')" class="send-btn" style="width:auto;padding:15px 52px;border-radius:30px">
        <span id="startOrder"></span>
      </button>
    </div>
  </div>

  <!-- Tables -->
  <div class="page" id="page-tables">
    <h2 id="tablesTitle" class="text-xl font-black mb-1"></h2>
    <p id="tablesSub" class="mb-5" style="color:var(--muted);font-size:13px"></p>
    <div id="tablesGrid" class="grid grid-cols-3 gap-3"></div>
  </div>

  <!-- Menu -->
  <div class="page" id="page-menu">
    <div class="flex items-center justify-between mb-4">
      <div>
        <h2 id="menuTitle" class="text-xl font-black"></h2>
        <p id="tableLabel" class="mt-1" style="color:var(--accent);font-size:13px;font-weight:600"></p>
      </div>
      <div class="header-btn" style="width:44px;height:44px;position:relative" onclick="navigateTo('order')">
        <i data-lucide="shopping-bag" style="width:20px;height:20px"></i>
        <span id="menuBadge" class="badge">0</span>
      </div>
    </div>
    <div id="catTabs" class="flex gap-2 overflow-x-auto pb-3 mb-4" style="-webkit-overflow-scrolling:touch;scrollbar-width:none"></div>
    <div id="menuList" class="flex flex-col gap-3"></div>
  </div>

  <!-- Order -->
  <div class="page" id="page-order">
    <div class="flex items-center justify-between mb-4">
      <h2 id="orderTitle" class="text-xl font-black"></h2>
      <button onclick="clearOrder()" class="text-xs font-semibold px-3 py-1.5 rounded-full" style="background:rgba(220,38,38,.1);color:var(--danger)">
        <span id="clearOrder"></span>
      </button>
    </div>
    <div id="orderTableInfo" class="glass-card p-3 mb-4 text-center" style="display:none">
      <span style="color:var(--muted);font-size:12px" id="olTableLabel"></span>
      <span id="orderTableName" class="font-bold mr-1" style="color:var(--accent)"></span>
    </div>
    <div id="orderList" class="flex flex-col gap-3 mb-4"></div>
    <div id="orderEmpty" class="flex flex-col items-center justify-center py-12" style="color:var(--muted)">
      <i data-lucide="shopping-bag" style="width:48px;height:48px;opacity:.3"></i>
      <p id="emptyOrder" class="mt-3 text-sm"></p>
    </div>
    <div id="orderFooter" style="display:none" class="glass-card p-4 mt-2">
      <div class="flex justify-between items-center mb-3">
        <span id="totalLabel" class="font-semibold" style="color:var(--muted)"></span>
        <span id="orderTotal" class="font-black text-lg" style="color:var(--accent)"></span>
      </div>
      <button onclick="sendToWhatsApp()" class="send-btn flex items-center justify-center gap-2">
        <i data-lucide="send" style="width:18px;height:18px"></i>
        <span id="sendOrder"></span>
      </button>
    </div>
  </div>

  <!-- Gallery -->
  <div class="page" id="page-gallery">
    <h2 id="galleryTitle" class="text-xl font-black mb-1"></h2>
    <p id="gallerySub" class="mb-5" style="color:var(--muted);font-size:13px"></p>
    <div id="galleryGrid" class="grid grid-cols-2 gap-3"></div>
  </div>
</div>

<nav class="nav-glass fixed bottom-0 left-0 right-0 z-50 flex px-2" style="padding-bottom:max(8px,env(safe-area-inset-bottom))">
  <div class="nav-item" data-page="tables" onclick="navigateTo('tables')">
    <div class="nav-icon-wrap"><i data-lucide="grid-3x3" style="width:20px;height:20px"></i></div>
    <span class="nav-label" id="navTables"></span>
  </div>
  <div class="nav-item" data-page="order" onclick="navigateTo('order')">
    <div class="nav-icon-wrap">
      <i data-lucide="shopping-bag" style="width:20px;height:20px"></i>
      <span id="navBadge" class="badge">0</span>
    </div>
    <span class="nav-label" id="navOrder"></span>
  </div>
  <div class="nav-item" data-page="gallery" onclick="navigateTo('gallery')">
    <div class="nav-icon-wrap"><i data-lucide="image" style="width:20px;height:20px"></i></div>
    <span class="nav-label" id="navGallery"></span>
  </div>
</nav>

<div id="lightbox" class="lightbox" onclick="closeLightbox()">
  <img id="lightboxImg" src="" alt="">
  <button onclick="event.stopPropagation();downloadGalleryImg()" class="send-btn" style="width:auto;padding:12px 32px;border-radius:30px;display:flex;align-items:center;gap:8px">
    <i data-lucide="download" style="width:18px;height:18px"></i>
    <span id="downloadBtn"></span>
  </button>
  <button class="close-lightbox" onclick="closeLightbox()">
    <i data-lucide="x" style="width:22px;height:22px"></i>
  </button>
</div>

<script>
/* ============================================
   CAFE_64 - GitHub Pages Compatible Version
   ============================================ */

// ===== LOGO: Base64 embedded - no external link needed =====
var LOGO_SRC = "data:image/svg+xml;base64," + btoa(
'<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 400" width="400" height="400">' +
'<rect width="400" height="400" rx="30" fill="#3C2415"/>' +
'<rect x="20" y="20" width="360" height="360" rx="22" fill="#2D1810" stroke="#C17F4E" stroke-width="2"/>' +
'<text x="200" y="175" text-anchor="middle" font-family="serif" font-size="100" fill="#C17F4E">☕</text>' +
'<text x="200" y="270" text-anchor="middle" font-family="Georgia,serif" font-size="48" font-weight="bold" fill="#D4A574" letter-spacing="4">Cafe 64</text>' +
'<text x="148" y="320" text-anchor="middle" font-size="22" fill="#C17F4E">&#9733;</text>' +
'<text x="200" y="320" text-anchor="middle" font-size="22" fill="#C17F4E">&#9733;</text>' +
'<text x="252" y="320" text-anchor="middle" font-size="22" fill="#C17F4E">&#9733;</text>' +
'</svg>'
);

// ===== MENU DATA with reliable image sources =====
var menuData = {
  cake: [
    {id:'c1',name:{ku:'تیرامیسو',ar:'تييراميسو',en:'Tiramisu'},price:8000,img:'https://images.unsplash.com/photo-1571877227200-a0d98ea607e9?w=400&h=400&fit=crop'},
    {id:'c2',name:{ku:'کێکی شۆکولاتە',ar:'كيك الشوكولاتة',en:'Chocolate Cake'},price:7000,img:'https://images.unsplash.com/photo-1578985545062-69928b1d9587?w=400&h=400&fit=crop'},
    {id:'c3',name:{ku:'چیزکەیک',ar:'تشيز كيك',en:'Cheesecake'},price:9000,img:'https://images.unsplash.com/photo-1524351199678-941a58a3df50?w=400&h=400&fit=crop'},
    {id:'c4',name:{ku:'کێکی موراببا',ar:'كيك المربى',en:'Jam Cake'},price:6000,img:'https://images.unsplash.com/photo-1488477181946-6428a0291777?w=400&h=400&fit=crop'},
    {id:'c5',name:{ku:'کێکی کەرەو',ar:'كيك الجزر',en:'Carrot Cake'},price:7500,img:'https://images.unsplash.com/photo-1621303837174-89787a7d4729?w=400&h=400&fit=crop'}
  ],
  sweet: [
    {id:'s1',name:{ku:'کنافە',ar:'كنافة',en:'Kunafa'},price:6000,img:'https://images.unsplash.com/photo-1579888944880-d98341245702?w=400&h=400&fit=crop'},
    {id:'s2',name:{ku:'باقلوا',ar:'باقلوا',en:'Baklava'},price:5000,img:'https://images.unsplash.com/photo-1598110750624-207050c4f28c?w=400&h=400&fit=crop'},
    {id:'s3',name:{ku:'بلەوەر',ar:'بلوارة',en:'Blawar'},price:4500,img:'https://images.unsplash.com/photo-1558961363-fa8fdf82db35?w=400&h=400&fit=crop'},
    {id:'s4',name:{ku:'ڕەشەک',ar:'رشك',en:'Reshk'},price:4000,img:'https://images.unsplash.com/photo-1587668178277-295251f900ce?w=400&h=400&fit=crop'},
    {id:'s5',name:{ku:'حەلوا',ar:'حلوى',en:'Halva'},price:3500,img:'https://images.unsplash.com/photo-1590080875515-8a3a8dc5735e?w=400&h=400&fit=crop'}
  ],
  coffee: [
    {id:'co1',name:{ku:'ئەسپرێسۆ',ar:'إسبريسو',en:'Espresso'},price:3000,img:'https://images.unsplash.com/photo-1510707577719-ae7c14805e3a?w=400&h=400&fit=crop'},
    {id:'co2',name:{ku:'ئەمریکانۆ',ar:'أمريكانو',en:'Americano'},price:3500,img:'https://images.unsplash.com/photo-1551030173-122aabc4489c?w=400&h=400&fit=crop'},
    {id:'co3',name:{ku:'کاپوچینۆ',ar:'كابتشينو',en:'Cappuccino'},price:4500,img:'https://images.unsplash.com/photo-1572442388796-11668a67e53d?w=400&h=400&fit=crop'},
    {id:'co4',name:{ku:'لاتە',ar:'لاتيه',en:'Latte'},price:4500,img:'https://images.unsplash.com/photo-1461023058943-07fcbe16d735?w=400&h=400&fit=crop'},
    {id:'co5',name:{ku:'مۆکا',ar:'موكا',en:'Mocha'},price:5000,img:'https://images.unsplash.com/photo-1578314675249-a6910f80cc4e?w=400&h=400&fit=crop'},
    {id:'co6',name:{ku:'ماکیاتۆ',ar:'ماكياتو',en:'Macchiato'},price:4000,img:'https://images.unsplash.com/photo-1536256263959-770b48d82b0a?w=400&h=400&fit=crop'}
  ],
  cold: [
    {id:'cd1',name:{ku:'ئایس لاتە',ar:'آيس لاتيه',en:'Iced Latte'},price:5000,img:'https://images.unsplash.com/photo-1461023058943-07fcbe16d735?w=400&h=400&fit=crop'},
    {id:'cd2',name:{ku:'فراپیچینۆ',ar:'فرابتشينو',en:'Frappuccino'},price:6000,img:'https://images.unsplash.com/photo-1572490122747-3968b75cc699?w=400&h=400&fit=crop'},
    {id:'cd3',name:{ku:'لیمۆنادە',ar:'ليمونادة',en:'Lemonade'},price:4000,img:'https://images.unsplash.com/photo-1621263764928-df1444c5e859?w=400&h=400&fit=crop'},
    {id:'cd4',name:{ku:'مۆهیتۆ',ar:'موهيتو',en:'Mojito'},price:5000,img:'https://images.unsplash.com/photo-1551538827-9c037cb4f32a?w=400&h=400&fit=crop'},
    {id:'cd5',name:{ku:'شەربەتی ئەنانیس',ar:'عصير اليانسون',en:'Anise Drink'},price:3500,img:'https://images.unsplash.com/photo-1544145945-f90425340c7e?w=400&h=400&fit=crop'}
  ]
};

// ===== TRANSLATIONS =====
var translations = {
  ku:{
    welcomeTitle:'بەخێربێیت بۆ CAFE_64',
    welcomeSub:'تا سەردەمێکی خۆش لەگەڵ قاوەی تازە و شیرینی دڵخۆشکەر',
    startOrder:'دەستپێبکە',
    tablesTitle:'مێزەکان',
    tablesSub:'مێزێک هەڵبژێرە بۆ دەستپێکردنی ئۆردەرەکەت',
    table:'مێز',
    menuTitle:'مێنو',
    tableLabel:'مێز:',
    cake:'کێک',
    sweet:'شیرینی',
    coffee:'قاوە',
    cold:'خواردنەوەی سارد',
    orderTitle:'ئۆردەر',
    clearOrder:'سڕینەوەی هەموو',
    emptyOrder:'هیچ شتێک نەبەسترایەوە',
    totalLabel:'کۆی گشتی:',
    dinar:'دینار',
    sendOrder:'ناردن بۆ واتسئەپ',
    galleryTitle:'گەلەری',
    gallerySub:'وێنەکانی کافێیەکەمان ببینە - کلیک بکە بۆ داگرتن',
    download:'داگرتن',
    navTables:'مێزەکان',
    navOrder:'ئۆردەر',
    navGallery:'گەلەری',
    orderSent:'ئۆردەرەکەت نێردرا!',
    orderEmpty:'تکایە سەرەتا شتێک زیاد بکە',
    noTable:'تکایە سەرەتا مێزێک هەڵبژێرە',
    downloadStarted:'دەستکرد بە داگرتن...',
    olTableLabel:'مێز:'
  },
  ar:{
    welcomeTitle:'مرحباً بك في CAFE_64',
    welcomeSub:'استمتع بوقت ممتع مع قهوة طازجة وحلويات لذيذة',
    startOrder:'ابدأ',
    tablesTitle:'الطاولات',
    tablesSub:'اختر طاولة لبدء طلبك',
    table:'طاولة',
    menuTitle:'القائمة',
    tableLabel:'طاولة:',
    cake:'كيك',
    sweet:'حلويات',
    coffee:'قهوة',
    cold:'مشروبات باردة',
    orderTitle:'الطلب',
    clearOrder:'حذف الكل',
    emptyOrder:'لم يتم إضافة شيء',
    totalLabel:'المجموع:',
    dinar:'دينار',
    sendOrder:'إرسال عبر واتساب',
    galleryTitle:'معرض الصور',
    gallerySub:'شاهد صور مقهانا - انقر للتحميل',
    download:'تحميل',
    navTables:'الطاولات',
    navOrder:'الطلب',
    navGallery:'معرض',
    orderSent:'تم إرسال طلبك!',
    orderEmpty:'الرجاء إضافة شيء أولاً',
    noTable:'الرجاء اختيار طاولة أولاً',
    downloadStarted:'بدأ التحميل...',
    olTableLabel:'طاولة:'
  },
  en:{
    welcomeTitle:'Welcome to CAFE_64',
    welcomeSub:'Enjoy a great time with fresh coffee and delicious sweets',
    startOrder:'Get Started',
    tablesTitle:'Tables',
    tablesSub:'Choose a table to start your order',
    table:'Table',
    menuTitle:'Menu',
    tableLabel:'Table:',
    cake:'Cake',
    sweet:'Sweets',
    coffee:'Coffee',
    cold:'Cold Drinks',
    orderTitle:'Order',
    clearOrder:'Clear All',
    emptyOrder:'Nothing added yet',
    totalLabel:'Total:',
    dinar:'IQD',
    sendOrder:'Send via WhatsApp',
    galleryTitle:'Gallery',
    gallerySub:'Browse our cafe photos - Tap to download',
    download:'Download',
    navTables:'Tables',
    navOrder:'Order',
    navGallery:'Gallery',
    orderSent:'Your order has been sent!',
    orderEmpty:'Please add something first',
    noTable:'Please select a table first',
    downloadStarted:'Download started...',
    olTableLabel:'Table:'
  }
};

var galleryImages = [
  'https://images.unsplash.com/photo-1554118811-1e0d58224f24?w=800&h=800&fit=crop',
  'https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?w=800&h=800&fit=crop',
  'https://images.unsplash.com/photo-1509042239860-f550ce710b93?w=800&h=800&fit=crop',
  'https://images.unsplash.com/photo-1442512595331-e89e73853f31?w=800&h=800&fit=crop',
  'https://images.unsplash.com/photo-1501339847302-ac426a4a7cbb?w=800&h=800&fit=crop',
  'https://images.unsplash.com/photo-1511920170033-f8396924c348?w=800&h=800&fit=crop',
  'https://images.unsplash.com/photo-1600093463592-8e36ae95ef56?w=800&h=800&fit=crop',
  'https://images.unsplash.com/photo-1559305616-3f99cd43e353?w=800&h=800&fit=crop'
];

// ===== STATE =====
var state = {
  currentPage: 'welcome',
  selectedTable: null,
  activeCategory: 'cake',
  order: [],
  lang: 'ku',
  dark: false,
  lightboxSrc: ''
};

// ===== HELPERS =====
function t(key) { return translations[state.lang][key] || key; }
function formatPrice(n) { return n.toLocaleString() + ' ' + t('dinar'); }
function getOrderCount() { return state.order.reduce(function(s,i){ return s+i.qty; }, 0); }
function getOrderTotal() { return state.order.reduce(function(s,i){ return s+i.price*i.qty; }, 0); }

// ===== TOAST =====
var toastTimer = null;
function showToast(msg, type) {
  type = type || 'info';
  var el = document.getElementById('toast');
  el.textContent = msg;
  el.className = 'toast ' + type;
  requestAnimationFrame(function(){ el.classList.add('show'); });
  if (toastTimer) clearTimeout(toastTimer);
  toastTimer = setTimeout(function(){ el.classList.remove('show'); }, 2500);
}

// ===== THEME =====
function toggleTheme() {
  state.dark = !state.dark;
  document.documentElement.classList.toggle('dark', state.dark);
  var lightIcon = document.querySelector('.theme-icon-light');
  var darkIcon = document.querySelector('.theme-icon-dark');
  if (lightIcon) lightIcon.style.display = state.dark ? 'none' : 'block';
  if (darkIcon) darkIcon.style.display = state.dark ? 'block' : 'none';
}

// ===== LANGUAGE =====
function toggleLang() {
  document.getElementById('langDropdown').classList.toggle('open');
}
function setLang(lang) {
  state.lang = lang;
  document.documentElement.lang = lang;
  document.documentElement.dir = lang === 'en' ? 'ltr' : 'rtl';
  document.getElementById('langDropdown').classList.remove('open');
  var opts = document.querySelectorAll('.lang-opt');
  for (var i = 0; i < opts.length; i++) {
    if (opts[i].getAttribute('data-lang') === lang) {
      opts[i].classList.add('active');
    } else {
      opts[i].classList.remove('active');
    }
  }
  applyTranslations();
  renderCurrentPage();
}
function applyTranslations() {
  var map = {
    'welcomeTitle': 'welcomeTitle',
    'welcomeSub': 'welcomeSub',
    'startOrder': 'startOrder',
    'tablesTitle': 'tablesTitle',
    'tablesSub': 'tablesSub',
    'menuTitle': 'menuTitle',
    'orderTitle': 'orderTitle',
    'clearOrder': 'clearOrder',
    'emptyOrder': 'emptyOrder',
    'totalLabel': 'totalLabel',
    'sendOrder': 'sendOrder',
    'galleryTitle': 'galleryTitle',
    'gallerySub': 'gallerySub',
    'downloadBtn': 'download',
    'navTables': 'navTables',
    'navOrder': 'navOrder',
    'navGallery': 'navGallery',
    'olTableLabel': 'olTableLabel'
  };
  for (var elId in map) {
    var el = document.getElementById(elId);
    if (el) el.textContent = t(map[elId]);
  }
}

// ===== NAVIGATION =====
function navigateTo(page) {
  if ((page === 'menu' || page === 'order') && !state.selectedTable) {
    showToast(t('noTable'), 'error');
    return;
  }
  var pages = document.querySelectorAll('.page');
  for (var i = 0; i < pages.length; i++) {
    pages[i].classList.remove('active');
  }
  var target = document.getElementById('page-' + page);
  if (target) {
    setTimeout(function(){ target.classList.add('active'); }, 30);
  }
  var navItems = document.querySelectorAll('.nav-item');
  for (var j = 0; j < navItems.length; j++) {
    if (navItems[j].getAttribute('data-page') === page) {
      navItems[j].classList.add('active');
    } else {
      navItems[j].classList.remove('active');
    }
  }
  state.currentPage = page;
  renderCurrentPage();
  document.getElementById('langDropdown').classList.remove('open');
}

function renderCurrentPage() {
  if (state.currentPage === 'tables') renderTables();
  if (state.currentPage === 'menu') renderMenu();
  if (state.currentPage === 'order') renderOrder();
  if (state.currentPage === 'gallery') renderGallery();
  updateBadges();
}

// ===== BADGES =====
function updateBadges() {
  var c = getOrderCount();
  var ids = ['menuBadge', 'navBadge'];
  for (var i = 0; i < ids.length; i++) {
    var el = document.getElementById(ids[i]);
    if (el) {
      el.textContent = c;
      if (c > 0) { el.classList.add('show'); }
      else { el.classList.remove('show'); }
    }
  }
}

// ===== TABLES =====
function renderTables() {
  var grid = document.getElementById('tablesGrid');
  grid.innerHTML = '';
  for (var i = 1; i <= 15; i++) {
    (function(n){
      var isSelected = state.selectedTable === n;
      var card = document.createElement('div');
      card.className = 'glass-card table-card' + (isSelected ? ' selected' : '');
      card.innerHTML = '<svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="' + (isSelected ? '#fff' : 'var(--accent)') + '" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M19 9V6a2 2 0 0 0-2-2H7a2 2 0 0 0-2 2v3"/><path d="M3 11v5a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-5a2 2 0 0 0-4 0v2H7v-2a2 2 0 0 0-4 0Z"/><path d="M5 18v2"/><path d="M19 18v2"/></svg>';
      card.innerHTML += '<span style="color:' + (isSelected ? '#fff' : 'var(--fg)') + ';font-size:15px">' + t('table') + ' ' + n + '</span>';
      card.onclick = function() { selectTable(n); };
      grid.appendChild(card);
    })(i);
  }
}

function selectTable(n) {
  state.selectedTable = n;
  state.order = [];
  updateBadges();
  renderTables();
  setTimeout(function(){ navigateTo('menu'); }, 300);
}

// ===== MENU =====
function renderMenu() {
  document.getElementById('tableLabel').textContent = t('tableLabel') + ' ' + state.selectedTable;
  var cats = ['cake', 'sweet', 'coffee', 'cold'];
  var catKeys = {cake:'cake', sweet:'sweet', coffee:'coffee', cold:'cold'};
  var tabsEl = document.getElementById('catTabs');
  tabsEl.innerHTML = '';
  for (var c = 0; c < cats.length; c++) {
    (function(cat){
      var btn = document.createElement('button');
      btn.className = 'cat-btn' + (state.activeCategory === cat ? ' active' : '');
      btn.textContent = t(catKeys[cat]);
      btn.onclick = function() { state.activeCategory = cat; renderMenu(); };
      tabsEl.appendChild(btn);
    })(cats[c]);
  }
  var list = document.getElementById('menuList');
  var items = menuData[state.activeCategory];
  list.innerHTML = '';
  for (var i = 0; i < items.length; i++) {
    (function(item, idx){
      var inOrder = null;
      for (var j = 0; j < state.order.length; j++) {
        if (state.order[j].id === item.id) { inOrder = state.order[j]; break; }
      }
      var qty = inOrder ? inOrder.qty : 0;
      var div = document.createElement('div');
      div.className = 'menu-item fade-up';
      div.style.transitionDelay = (idx * 60) + 'ms';
      var html = '<img src="' + item.img + '" alt="' + item.name[state.lang] + '" class="menu-img" onerror="this.src=\'data:image/svg+xml;base64,' + btoa('<svg xmlns="http://www.w3.org/2000/svg" width="82" height="82"><rect width="82" height="82" rx="16" fill="#e8ddd4"/><text x="41" y="46" text-anchor="middle" font-size="28">☕</text></svg>') + '\'">';
      html += '<div style="flex:1;min-width:0">';
      html += '<div style="font-weight:700;font-size:14px;margin-bottom:3px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis">' + item.name[state.lang] + '</div>';
      html += '<div style="color:var(--accent);font-weight:800;font-size:13px">' + formatPrice(item.price) + '</div>';
      html += '</div>';
      html += '<div style="display:flex;align-items:center;gap:6px;flex-shrink:0">';
      if (qty > 0) {
        html += '<button class="qty-btn minus" onclick="event.stopPropagation();changeQty(\'' + item.id + '\',-1)">&#8722;</button>';
        html += '<span style="font-weight:800;font-size:15px;min-width:22px;text-align:center">' + qty + '</span>';
      }
      html += '<button class="qty-btn plus" onclick="event.stopPropagation();changeQty(\'' + item.id + '\',1)">+</button>';
      html += '</div>';
      div.innerHTML = html;
      list.appendChild(div);
    })(items[i], i);
  }
  requestAnimationFrame(function(){
    var fades = list.querySelectorAll('.fade-up');
    for (var k = 0; k < fades.length; k++) { fades[k].classList.add('visible'); }
  });
}

function changeQty(id, delta) {
  var existing = null;
  for (var i = 0; i < state.order.length; i++) {
    if (state.order[i].id === id) { existing = state.order[i]; break; }
  }
  if (delta > 0) {
    if (existing) { existing.qty++; }
    else {
      var item = null;
      var cats = Object.keys(menuData);
      for (var c = 0; c < cats.length; c++) {
        var arr = menuData[cats[c]];
        for (var j = 0; j < arr.length; j++) {
          if (arr[j].id === id) { item = arr[j]; break; }
        }
        if (item) break;
      }
      if (item) state.order.push({id:item.id, name:item.name, price:item.price, img:item.img, qty:1});
    }
  } else {
    if (existing) {
      existing.qty--;
      if (existing.qty <= 0) {
        state.order = state.order.filter(function(o){ return o.id !== id; });
      }
    }
  }
  updateBadges();
  renderMenu();
}

// ===== ORDER =====
function renderOrder() {
  var list = document.getElementById('orderList');
  var empty = document.getElementById('orderEmpty');
  var footer = document.getElementById('orderFooter');
  var tableInfo = document.getElementById('orderTableInfo');
  if (state.selectedTable) {
    tableInfo.style.display = 'block';
    document.getElementById('orderTableName').textContent = state.selectedTable;
  } else {
    tableInfo.style.display = 'none';
  }
  if (state.order.length === 0) {
    list.innerHTML = '';
    empty.style.display = 'flex';
    footer.style.display = 'none';
    return;
  }
  empty.style.display = 'none';
  footer.style.display = 'block';
  document.getElementById('orderTotal').textContent = formatPrice(getOrderTotal());
  list.innerHTML = '';
  for (var i = 0; i < state.order.length; i++) {
    (function(item, idx){
      var div = document.createElement('div');
      div.className = 'menu-item fade-up';
      div.style.transitionDelay = (idx * 50) + 'ms';
      var html = '<img src="' + item.img + '" alt="' + item.name[state.lang] + '" style="width:55px;height:55px;border-radius:12px;object-fit:cover;flex-shrink:0;border:1px solid var(--glass-border)" onerror="this.style.background=\'var(--cat-bg)\'">';
      html += '<div style="flex:1;min-width:0">';
      html += '<div style="font-weight:700;font-size:13px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis">' + item.name[state.lang] + '</div>';
      html += '<div style="color:var(--accent);font-weight:700;font-size:12px">' + formatPrice(item.price * item.qty) + '</div>';
      html += '</div>';
      html += '<div style="display:flex;align-items:center;gap:5px;flex-shrink:0">';
      html += '<button class="qty-btn remove" onclick="removeItem(\'' + item.id + '\')">&#10005;</button>';
      html += '<button class="qty-btn minus" onclick="changeQtyOrder(\'' + item.id + '\',-1)">&#8722;</button>';
      html += '<span style="font-weight:800;font-size:14px;min-width:18px;text-align:center">' + item.qty + '</span>';
      html += '<button class="qty-btn plus" onclick="changeQtyOrder(\'' + item.id + '\',1)">+</button>';
      html += '</div>';
      div.innerHTML = html;
      list.appendChild(div);
    })(state.order[i], i);
  }
  requestAnimationFrame(function(){
    var fades = list.querySelectorAll('.fade-up');
    for (var k = 0; k < fades.length; k++) { fades[k].classList.add('visible'); }
  });
}

function changeQtyOrder(id, delta) { changeQty(id, delta); renderOrder(); }
function removeItem(id) {
  state.order = state.order.filter(function(o){ return o.id !== id; });
  updateBadges();
  renderOrder();
}
function clearOrder() {
  state.order = [];
  updateBadges();
  renderOrder();
}

// ===== WHATSAPP =====
function sendToWhatsApp() {
  if (state.order.length === 0) { showToast(t('orderEmpty'), 'error'); return; }
  var phone = '9647505850338';
  var msg = '\u2615 *CAFE_64*\n';
  msg += '\uD83D\uDE9B ' + t('tableLabel') + ' ' + state.selectedTable + '\n';
  msg += '\u2501\u2501\u2501\u2501\u2501\u2501\u2501\u2501\u2501\u2501\u2501\u2501\u2501\u2501\u2501\n';
  for (var i = 0; i < state.order.length; i++) {
    var item = state.order[i];
    msg += '\u25B8 ' + item.name[state.lang] + ' \u00D7 ' + item.qty + ' = ' + formatPrice(item.price * item.qty) + '\n';
  }
  msg += '\u2501\u2501\u2501\u2501\u2501\u2501\u2501\u2501\u2501\u2501\u2501\u2501\u2501\u2501\u2501\n';
  msg += '\uD83D\uDCB0 ' + t('totalLabel') + ' ' + formatPrice(getOrderTotal());
  window.open('https://wa.me/' + phone + '?text=' + encodeURIComponent(msg), '_blank');
  showToast(t('orderSent'), 'success');
}

// ===== GALLERY =====
function renderGallery() {
  var grid = document.getElementById('galleryGrid');
  grid.innerHTML = '';
  for (var i = 0; i < galleryImages.length; i++) {
    (function(src, idx){
      var div = document.createElement('div');
      div.className = 'gallery-item glass-card fade-up';
      div.style.transitionDelay = (idx * 70) + 'ms';
      div.innerHTML = '<img src="' + src + '" alt="CAFE 64" loading="lazy">' +
        '<div class="gallery-overlay">' +
        '<div style="display:flex;align-items:center;gap:6px;color:#fff;font-size:12px;font-weight:600">' +
        '<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>' +
        '<span>' + t('download') + '</span></div></div>';
      div.onclick = function() { openLightbox(src); };
      grid.appendChild(div);
    })(galleryImages[i], i);
  }
  requestAnimationFrame(function(){
    var fades = grid.querySelectorAll('.fade-up');
    for (var k = 0; k < fades.length; k++) { fades[k].classList.add('visible'); }
  });
}

function openLightbox(src) {
  state.lightboxSrc = src;
  document.getElementById('lightboxImg').src = src;
  document.getElementById('lightbox').classList.add('open');
}
function closeLightbox() {
  document.getElementById('lightbox').classList.remove('open');
}
function downloadGalleryImg() {
  showToast(t('downloadStarted'), 'info');
  var a = document.createElement('a');
  a.href = state.lightboxSrc;
  a.download = 'CAFE64_' + Date.now() + '.jpg';
  a.target = '_blank';
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
}

// ===== INIT =====
function init() {
  // Set logo from base64
  document.getElementById('logoImg').src = LOGO_SRC;
  // Apply initial translations
  var kuOpt = document.querySelector('.lang-opt[data-lang="ku"]');
  if (kuOpt) kuOpt.classList.add('active');
  applyTranslations();
  // Close lang dropdown on outside click
  document.addEventListener('click', function(e) {
    if (!e.target.closest('#langBtn') && !e.target.closest('#langDropdown')) {
      document.getElementById('langDropdown').classList.remove('open');
    }
  });
}

document.addEventListener('DOMContentLoaded', init);
</script>
</body>
</html>
