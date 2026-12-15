<!DOCTYPE html>
<html lang="es"><head><meta charset="utf-8">
<title>Visualizador 3D – Cine neón</title>
<meta name="claude:search" content="Visualizador del carrusel 3D de la plantilla Blogger Cine neón de youpuro: tarjetas de video en coverflow con luces violeta, arrastre, flechas y autoplay. Datos de ejemplo, sin conexión al blog.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="color-scheme" content="dark">
<style>

/* ===== Tema "Cine neón" v3: carrusel con video + luces LED + ticker + tarjetas 3D =====
   Creado por youpuro. © 2026 youpuro. Todos los derechos reservados.
   Uso exclusivamente personal. Prohibida su reventa o redistribución. ===== */
*{box-sizing:border-box;margin:0;padding:0}
html{background:#07070d}
body{background:#07070d;color:#f4f1ff;font:15px/1.45 'Trebuchet MS',Verdana,sans-serif;overflow-x:hidden}
a{color:inherit;text-decoration:none}
img{max-width:100%}

@keyframes ledflow{from{background-position:0 0}to{background-position:300% 0}}
@keyframes ledrun{from{transform:translateX(-10%)}to{transform:translateX(200%)}}
@keyframes rise{from{opacity:0;transform:translateY(22px)}to{opacity:1;transform:none}}
@keyframes drift{from{transform:translate(0,0) scale(1)}to{transform:translate(8%,10%) scale(1.15)}}
@keyframes prog{from{width:0}to{width:100%}}
@keyframes tick{from{transform:translateX(0)}to{transform:translateX(-50%)}}
@keyframes blink{50%{opacity:.2}}
@keyframes pulse2{from{transform:scale(1)}to{transform:scale(1.1)}}
@keyframes pulse{from{opacity:.35}to{opacity:1}}

/* ---------- Barra superior ---------- */
.nav{position:fixed;top:0;left:0;right:0;z-index:100;display:flex;align-items:center;gap:20px;
  padding:12px 4%;background:linear-gradient(180deg,rgba(7,7,13,.92),rgba(7,7,13,0));transition:background .3s}
.nav.solid{background:#07070d;box-shadow:0 2px 20px rgba(0,0,0,.6)}
.nav.solid:after{content:'';position:absolute;left:0;right:0;bottom:0;height:2px;
  background:linear-gradient(90deg,#ff2e93,#c6ff3d,#00e5ff,#b24bff,#ffb300,#ff2e93);background-size:300% 100%;animation:ledflow 6s linear infinite}
.logo{font-family:'Courier New',monospace;font-size:24px;font-weight:900;letter-spacing:3px;text-transform:uppercase;
  color:#c6ff3d;text-shadow:0 0 16px rgba(198,255,61,.5);white-space:nowrap}
.logo i{color:#ff2e93;font-style:normal}
.navlinks{display:flex;align-items:center;gap:18px;font-size:14px;color:#cfcbe6;white-space:nowrap}
.navlinks a:hover{color:#c6ff3d}
.navlinks .section,.navlinks .widget{margin:0;padding:0}
.navlinks h2,.navlinks .label-count{display:none}
.navlinks ul{display:flex;gap:18px;list-style:none}
.navlinks li{display:block;padding:0}
.search{margin-left:auto;display:flex;align-items:center;background:rgba(0,0,0,.5);border:1px solid #2a2a3d;border-radius:4px}
.search input{width:150px;background:transparent;border:0;color:#fff;padding:8px 10px;font-size:14px;outline:none;transition:width .3s}
.search input:focus{width:240px}
.search button{background:transparent;border:0;padding:0 12px;cursor:pointer;display:flex;align-items:center;align-self:stretch}
.mag{position:relative;display:block;width:20px;height:20px;transition:transform .2s}
.mag:before{content:'';position:absolute;top:0;left:0;width:12px;height:12px;border:2px solid #c6ff3d;border-radius:50%;box-shadow:0 0 8px rgba(198,255,61,.7),inset 0 0 6px rgba(198,255,61,.3)}
.mag:after{content:'';position:absolute;right:2px;bottom:0;width:3px;height:7px;background:#c6ff3d;border-radius:2px;transform:rotate(-45deg);box-shadow:0 0 8px rgba(198,255,61,.7)}
.search button:hover .mag{transform:scale(1.15)}

.page{padding-top:68px;min-height:70vh}
#nf .hero{margin-top:-68px}

/* ---------- Carrusel principal ---------- */
.hero{position:relative;overflow:hidden;background:#07070d}
.hslides{display:grid}
.hs{position:relative;grid-area:1/1;display:flex;flex-direction:column;justify-content:flex-start;padding:112px 4% 110px;
  opacity:0;visibility:hidden;transform:scale(1.03);transition:opacity .8s,transform 1.4s,visibility .8s}
.hs.on{opacity:1;visibility:visible;transform:none}
.hbg{position:absolute;top:0;left:0;right:0;bottom:0;background:#07070d;overflow:hidden}
.hbg:before{content:'';position:absolute;top:0;left:0;right:0;bottom:0;background:var(--c);opacity:.07}
.glow{position:absolute;border-radius:50%;background:radial-gradient(circle,var(--c),rgba(0,0,0,0) 65%);opacity:.32;filter:blur(30px);animation:drift 9s ease-in-out infinite alternate}
.g1{top:-25%;left:5%;width:65%;height:60%}
.g2{bottom:-20%;right:-10%;width:60%;height:60%;animation-delay:-4s}
.himg{position:absolute;top:0;left:0;width:100%;height:100%;object-fit:cover;filter:blur(16px) brightness(.5);transform:translateY(var(--py,0px)) scale(1.15);will-change:transform}
.hshade{position:absolute;top:0;left:0;right:0;bottom:0;
  background:linear-gradient(90deg,rgba(7,7,13,.78),rgba(7,7,13,.3) 62%,rgba(7,7,13,.5)),linear-gradient(0deg,#07070d,rgba(7,7,13,0) 38%)}
.hinfo{position:relative;z-index:2;max-width:660px}
.hs.on .hinfo>*,.hs.on .hvid{animation:rise .8s both}
.hs.on .hinfo>*:nth-child(2){animation-delay:.1s}
.hs.on .hinfo>*:nth-child(3){animation-delay:.2s}
.hs.on .hinfo>*:nth-child(4){animation-delay:.3s}
.hs.on .hinfo>*:nth-child(5){animation-delay:.4s}
.kick{font:700 12px 'Courier New',monospace;letter-spacing:4px;color:var(--c);text-transform:uppercase;margin-bottom:14px}
.seo-h1{position:absolute;width:1px;height:1px;margin:-1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap}
.hinfo h1,.hinfo h2{font-size:clamp(40px,8vw,84px);line-height:.95;font-weight:900;letter-spacing:-2px;overflow-wrap:anywhere}
.t1{display:block;color:#fff}
.t2{display:block;color:rgba(0,0,0,0);-webkit-text-stroke:2px var(--c);text-shadow:0 0 22px var(--c)}
.ledbar{position:relative;width:90px;height:4px;border-radius:3px;background:var(--c);margin:18px 0;box-shadow:0 0 14px var(--c),0 0 30px var(--c)}
.ledbar:after{content:'';position:absolute;left:100%;top:1px;width:130px;height:2px;background:linear-gradient(90deg,var(--c),rgba(0,0,0,0));opacity:.5}
.auth{color:#9a97b0;font-weight:700;letter-spacing:2px;text-transform:uppercase;font-size:14px}
.btns{display:flex;gap:12px;margin-top:22px;flex-wrap:wrap}
.b1,.b2{padding:13px 34px;border-radius:30px;font-weight:900;font-size:15px;letter-spacing:1px;text-align:center}
.b1{background:var(--c);color:#07070d;box-shadow:0 0 24px var(--c)}
.b1:hover{background:#fff;box-shadow:0 0 30px #fff}
.b2{border:1px solid rgba(255,255,255,.28);background:rgba(0,0,0,.4);color:#fff}
.b2:hover{border-color:var(--c);color:var(--c)}

/* Video de la entrada, arriba del título */
.hvid{position:relative;z-index:2;width:100%;max-width:720px;aspect-ratio:16/9;background:#000;border-radius:10px;overflow:hidden;
  border:2px solid var(--c);box-shadow:0 0 28px var(--c),0 14px 50px rgba(0,0,0,.7);margin-bottom:24px}
.hvid iframe,.hvid video{position:absolute;top:0;left:0;width:100%;height:100%;border:0;background:#000}
.fac{position:absolute;top:0;left:0;width:100%;height:100%;border:0;padding:0;cursor:pointer;background:#0b0b15;color:#fff;
  display:flex;align-items:center;justify-content:center;flex-direction:column;gap:12px}
.fac img{position:absolute;top:0;left:0;width:100%;height:100%;object-fit:cover;opacity:.8}
.fac:before{content:'';position:absolute;top:0;left:0;right:0;bottom:0;z-index:1;background:linear-gradient(135deg,var(--c),rgba(0,0,0,0) 70%);opacity:.16}
.fbtn{position:relative;z-index:2;width:76px;height:76px;border-radius:50%;border:3px solid var(--c);color:var(--c);display:flex;align-items:center;justify-content:center;
  font-size:28px;padding-left:5px;background:rgba(7,7,13,.62);box-shadow:0 0 28px var(--c);animation:pulse2 1.6s ease-in-out infinite alternate}
.ftxt{position:relative;z-index:2;font:700 12px 'Courier New',monospace;letter-spacing:3px;text-shadow:0 2px 8px #000}

.hled{position:absolute;top:68px;left:0;right:0;height:4px;overflow:hidden;z-index:5;pointer-events:none}
.hled span{position:absolute;top:0;left:0;width:34%;height:4px;background:linear-gradient(90deg,rgba(0,0,0,0),var(--c),rgba(0,0,0,0));
  box-shadow:0 0 30px 8px var(--c);animation:ledrun 4s ease-in-out infinite alternate}
.harr{position:absolute;top:50%;width:46px;height:46px;margin-top:-23px;border-radius:50%;background:rgba(7,7,13,.55);
  border:1px solid rgba(255,255,255,.18);color:#fff;font-size:24px;cursor:pointer;z-index:6;transition:.2s}
.harr:hover{border-color:var(--c);color:var(--c);box-shadow:0 0 16px var(--c)}
.hprev{left:1.5%}
.hnext{right:1.5%}
.hdots{position:absolute;bottom:30px;left:0;right:0;display:flex;justify-content:center;gap:7px;z-index:6}
.hdots b{display:block;width:8px;height:8px;border-radius:4px;background:rgba(255,255,255,.25);cursor:pointer;transition:.3s}
.hdots b.on{width:28px;background:var(--c);box-shadow:0 0 12px var(--c)}
.hprog{position:absolute;left:0;right:0;bottom:0;height:3px;background:rgba(255,255,255,.08);z-index:6}
.hprog span{display:block;height:100%;width:0;background:var(--c);box-shadow:0 0 12px var(--c)}
.hprog span.run{animation:prog 9s linear forwards}
.single .harr,.single .hdots{display:none}
.hskel{padding:120px 4% 130px}
.hskel .hinfo{position:relative}
.hskel .t2{animation:pulse 1.1s ease-in-out infinite alternate}
@media(min-width:900px){
  .hs{flex-direction:row;align-items:center;gap:48px;padding:110px 7% 100px}
  .hvid{order:2;flex:0 0 52%;width:52%;margin-bottom:0}
  .hinfo{order:1;flex:1}
}

/* ---------- Ticker tipo noticiero ---------- */
.tick{position:relative;display:flex;align-items:stretch;height:46px;background:#0b0b15;overflow:hidden;margin-top:-1px}
.tick:before,.tick:after{content:'';position:absolute;left:0;right:0;height:2px;z-index:3;
  background:linear-gradient(90deg,#ff2e93,#c6ff3d,#00e5ff,#b24bff,#ffb300,#ff2e93);background-size:300% 100%;animation:ledflow 6s linear infinite}
.tick:before{top:0}
.tick:after{bottom:0}
.tbadge{position:relative;z-index:2;display:flex;align-items:center;gap:8px;background:#ff2e93;color:#fff;padding:0 26px 0 16px;
  font:900 13px 'Courier New',monospace;letter-spacing:2px;white-space:nowrap;clip-path:polygon(0 0,100% 0,92% 100%,0 100%)}
.tbadge i{display:block;width:9px;height:9px;border-radius:50%;background:#fff;animation:blink 1s infinite}
.tview{flex:1;overflow:hidden;display:flex;align-items:center}
.ttrack{display:flex;white-space:nowrap;animation:tick 40s linear infinite}
.tview:hover .ttrack{animation-play-state:paused}
.ti{padding:0 24px;font:700 14px 'Courier New',monospace;letter-spacing:1px;text-transform:uppercase;color:#f4f1ff}
.ti b{color:#c6ff3d;margin-right:10px}
.ti u{color:#8f8ca8;text-decoration:none;margin-left:8px;font-size:12px}
.ti:hover{color:#c6ff3d}

/* ---------- Filas ---------- */
.row{position:relative;margin-top:26px;padding:0 4%}
.row h3{font-size:20px;font-weight:800;border-left:4px solid #c6ff3d;padding-left:10px;text-shadow:0 0 14px rgba(198,255,61,.35)}
.scroller{display:flex;gap:14px;overflow-x:auto;padding:20px 6px 30px;scrollbar-width:none;scroll-snap-type:x proximity}
.scroller::-webkit-scrollbar{display:none}
.arr{position:absolute;top:50px;bottom:30px;width:4%;min-width:34px;background:rgba(7,7,13,.75);color:#fff;border:0;
  font-size:32px;cursor:pointer;opacity:0;z-index:6;transition:opacity .2s}
.arr.l{left:0}
.arr.r{right:0}
@media(hover:hover){.row:hover .arr{opacity:1}}
@media(hover:none){.arr{display:none}}

/* ---------- Tarjetas 3D ---------- */
.t3{position:relative;display:block;flex:none;width:260px;aspect-ratio:16/9;perspective:800px;scroll-snap-align:start;--c:#c6ff3d}
.face{position:absolute;top:0;left:0;right:0;bottom:0;transform-style:preserve-3d;border-radius:8px;
  border:1px solid rgba(255,255,255,.14);background:#14141f;transition:transform .18s ease-out,border-color .2s,box-shadow .2s;
  box-shadow:0 14px 26px rgba(0,0,0,.55)}
.img{position:absolute;top:0;left:0;right:0;bottom:0;border-radius:7px;overflow:hidden;background:#14141f}
.img img{display:block;width:100%;height:100%;object-fit:cover}
.nt{position:relative;display:flex;width:100%;height:100%;align-items:center;justify-content:center;background:linear-gradient(135deg,#1d1d2c,#0b0b15)}
.nt:before{content:'';position:absolute;top:0;left:0;right:0;bottom:0;background:var(--c);opacity:.16}
.nt b{position:relative;font-size:64px;color:var(--c);text-shadow:0 0 24px var(--c)}
.glare{position:absolute;top:0;left:0;right:0;bottom:0;border-radius:7px;opacity:0;pointer-events:none;transition:opacity .2s;
  background:radial-gradient(circle at var(--gx,50%) var(--gy,50%),rgba(255,255,255,.38),rgba(255,255,255,0) 55%)}
.pl{position:absolute;top:50%;left:50%;width:46px;height:46px;margin:-23px 0 0 -23px;border-radius:50%;display:flex;align-items:center;justify-content:center;
  background:rgba(7,7,13,.55);border:2px solid var(--c);color:var(--c);font-size:16px;padding-left:3px;
  box-shadow:0 0 18px var(--c);transform:translateZ(56px);opacity:.85}
.tt{position:absolute;left:0;right:0;bottom:0;padding:30px 12px 9px;font-size:13px;font-weight:800;line-height:1.2;transform:translateZ(34px);
  text-shadow:0 2px 6px #000;background:linear-gradient(0deg,rgba(7,7,13,.95),rgba(7,7,13,0));border-radius:0 0 7px 7px;
  display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden}
.dt{position:absolute;top:8px;right:8px;background:rgba(7,7,13,.75);color:var(--c);font:700 11px 'Courier New',monospace;padding:2px 7px;border-radius:3px;transform:translateZ(40px)}
@media(hover:hover){.t3:hover .face{border-color:var(--c);box-shadow:0 20px 34px rgba(0,0,0,.65),0 0 26px var(--c)}.t3:hover .glare{opacity:1}}

.pv{position:absolute;top:0;left:0;width:100%;height:100%;border:0;background:#000;pointer-events:none}
.hp .pl{display:none}
.hvid.live .pv{pointer-events:auto}
.fac.tr{background:rgba(0,0,0,0)}


/* ---------- Estrenos épicos: solo la fila Últimos videos ---------- */
@keyframes premiereIn{0%{opacity:0;transform:translateY(34px) scale(.96);filter:blur(5px)}100%{opacity:1;transform:none;filter:none}}
@keyframes premiereEdge{0%,100%{opacity:.55;filter:brightness(.9)}50%{opacity:1;filter:brightness(1.55)}}
@keyframes premiereSweep{0%{transform:translateX(-160%) skewX(-18deg)}55%,100%{transform:translateX(260%) skewX(-18deg)}}
@keyframes cardSweep{0%{transform:translateX(0) skewX(-18deg)}20%,100%{transform:translateX(560%) skewX(-18deg)}}
@keyframes btnSweep{0%{transform:translateX(0) skewX(-18deg)}20%,100%{transform:translateX(480%) skewX(-18deg)}}
@keyframes premierePulse{0%,100%{box-shadow:0 0 0 0 rgba(177,67,255,0),0 0 16px rgba(177,67,255,.25)}50%{box-shadow:0 0 0 5px rgba(177,67,255,.06),0 0 30px rgba(177,67,255,.48)}}
.row-latest{isolation:isolate;margin:34px 3.2% 42px;padding:22px 18px 18px;border:1px solid rgba(186,103,255,.35);border-radius:20px;overflow:hidden;
  background:radial-gradient(ellipse at 8% 0%,rgba(149,42,255,.20),transparent 42%),radial-gradient(ellipse at 100% 100%,rgba(255,37,180,.10),transparent 45%),linear-gradient(145deg,#100b20 0%,#080711 58%,#12091d 100%);
  box-shadow:0 18px 48px rgba(0,0,0,.55),inset 0 1px 0 rgba(255,255,255,.08)}
.row-latest:before{content:'';position:absolute;inset:0;z-index:-1;pointer-events:none;background:linear-gradient(115deg,transparent 15%,rgba(188,111,255,.07) 48%,transparent 72%);background-size:220% 100%;animation:premiereSweep 15s ease-in-out infinite}
.row-latest:after{content:'';position:absolute;left:0;right:0;top:0;height:3px;background:linear-gradient(90deg,#5b20ff,#e52cff,#fff,#8d35ff,#5b20ff);background-size:200% 100%;animation:ledflow 5s linear infinite;box-shadow:0 0 18px #a83cff}
.row-latest .latest-head{display:flex;align-items:center;gap:13px;margin:0 2px 17px;padding:3px 0 4px;border:0;text-shadow:0 0 18px rgba(191,103,255,.35)}
.row-latest .latest-head:before{content:'';display:block;flex:none;width:5px;height:40px;border-radius:8px;background:linear-gradient(180deg,#fff,#c65aff 45%,#642cff);box-shadow:0 0 16px #a64dff}
.row-latest .latest-title{font-size:clamp(20px,3vw,29px);font-weight:900;letter-spacing:-.5px}
.row-latest .latest-tag{display:inline-flex;align-items:center;min-height:27px;padding:4px 12px;border:1px solid rgba(209,137,255,.55);border-radius:20px;color:#e5c7ff;background:rgba(117,36,174,.20);font:700 10px 'Courier New',monospace;letter-spacing:1.7px;text-transform:uppercase;box-shadow:inset 0 0 12px rgba(173,80,255,.12)}

/* ---------- Listados (etiquetas / búsqueda) ---------- */
.plist{padding:24px 4% 10px}
.lhead{font-size:26px;font-weight:900;margin-bottom:16px}
.tgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:22px 16px}
.tgrid .t3{width:auto}
.tgrid .t3:nth-child(5n+2){--c:#ff2e93}
.tgrid .t3:nth-child(5n+3){--c:#00e5ff}
.tgrid .t3:nth-child(5n+4){--c:#b24bff}
.tgrid .t3:nth-child(5n+5){--c:#ffb300}
.pager{display:flex;justify-content:center;gap:12px;margin:28px 0}
.more .tgrid{padding:18px 0 0}
.more-cta{display:flex;justify-content:center;padding:26px 0 6px}
.morebtn{display:inline-flex;align-items:center;gap:10px;padding:13px 30px;border:2px solid #c6ff3d;border-radius:40px;color:#c6ff3d;background:rgba(198,255,61,.06);font:800 13px 'Courier New',monospace;letter-spacing:2px;text-transform:uppercase;transition:background .25s,color .25s,box-shadow .25s}
.morebtn:hover,.morebtn:active{background:#c6ff3d;color:#07070d;box-shadow:0 0 24px rgba(198,255,61,.55)}
.pager a{border:2px solid #2a2a3d;padding:10px 20px;border-radius:3px;font:13px 'Courier New',monospace;text-transform:uppercase}
.pager a:hover{border-color:#c6ff3d;color:#c6ff3d}

/* ---------- Página de video ---------- */
.player{width:100%;max-width:1280px;margin:0 auto;aspect-ratio:16/9;background:#000;box-shadow:0 0 60px rgba(198,255,61,.16)}
.player iframe,.post-body iframe{display:block;width:100%;height:100%;border:0;aspect-ratio:16/9}
.ledline{height:3px;max-width:1280px;margin:0 auto;background:linear-gradient(90deg,#ff2e93,#c6ff3d,#00e5ff,#b24bff,#ffb300,#ff2e93);
  background-size:300% 100%;animation:ledflow 6s linear infinite;box-shadow:0 0 18px rgba(198,255,61,.5)}
.info{max-width:1280px;margin:0 auto;padding:22px 4% 10px}
.vtitle{font-size:clamp(24px,4vw,38px);font-weight:900;line-height:1.1}
.vmeta{color:#c6ff3d;font:13px 'Courier New',monospace;margin:10px 0 14px}
.desc{color:#dcd8f0;max-width:900px}
.post-body{overflow-wrap:anywhere}
.post-body img{height:auto;border-radius:4px}
.tags{margin-top:14px}
.tags a{display:inline-block;border:1px solid #2a2a3d;padding:4px 10px;margin:0 6px 6px 0;border-radius:3px;font:12px 'Courier New',monospace;text-transform:uppercase}
.tags a:hover{border-color:#ff2e93;color:#ff2e93}

/* ---------- Pie ---------- */
.foot{margin-top:40px;padding:22px 4% 16px;border-top:1px solid #2a2a3d;color:#8f8ca8;font-size:13px}
.foot-sec{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:14px}
.foot .widget{background:#14141f;border:1px solid #2a2a3d;border-radius:4px;padding:14px;margin:0}
.foot h2,.foot h3{font:700 12px 'Courier New',monospace;color:#c6ff3d;letter-spacing:2px;text-transform:uppercase;margin-bottom:8px}
.foot ul{list-style:none}
.foot li{padding:5px 0}
.foot a:hover{color:#ff2e93}
.foot input[type=text]{background:#07070d;border:1px solid #2a2a3d;color:#fff;padding:6px;max-width:100%}
.foot input[type=submit]{background:#c6ff3d;border:0;padding:6px 10px;font-weight:700}
.foot .item-thumbnail img{width:90px;height:56px;object-fit:cover;border-radius:3px}
.copy{text-align:center;margin-top:22px;font:12px 'Courier New',monospace}

/* ---------- Extras premium ---------- */
@keyframes shim{from{background-position:-200% 0}to{background-position:200% 0}}
@keyframes neon{0%{opacity:0}6%{opacity:.9}8%{opacity:.15}12%{opacity:1}16%{opacity:.35}20%,100%{opacity:1}}
@keyframes introbar{from{width:0}to{width:100%}}
@keyframes introout{to{opacity:0;visibility:hidden}}

/* Intro con el logo (se descarta sola aunque falle el JS) */
#intro{position:fixed;top:0;left:0;right:0;bottom:0;z-index:1000;background:#07070d;display:flex;flex-direction:column;
  align-items:center;justify-content:center;animation:introout .6s ease 1.8s forwards}
.noi #intro{display:none}
.ilogo{font-family:'Courier New',monospace;font-weight:900;font-size:clamp(34px,10vw,76px);letter-spacing:6px;text-transform:uppercase;
  color:#c6ff3d;text-shadow:0 0 18px #c6ff3d,0 0 50px rgba(198,255,61,.6);animation:neon 1.4s linear both}
.ilogo i{color:#ff2e93;font-style:normal;text-shadow:0 0 18px #ff2e93,0 0 50px rgba(255,46,147,.6)}
.ibar{margin-top:22px;width:min(320px,60vw);height:3px;background:rgba(255,255,255,.08);overflow:hidden;border-radius:2px}
.ibar span{display:block;height:100%;background:linear-gradient(90deg,#ff2e93,#c6ff3d,#00e5ff);box-shadow:0 0 14px #c6ff3d;animation:introbar 1.6s ease-out both}

/* Esqueleto brillante mientras carga */
.skrow{display:flex;gap:14px;overflow:hidden;padding:0 4%;margin-top:26px}
.sk{flex:none;width:260px;aspect-ratio:16/9;border-radius:8px;
  background:linear-gradient(100deg,#14141f 30%,#23233a 50%,#14141f 70%);background-size:200% 100%;animation:shim 1.3s linear infinite}

/* Foco de luz que sigue el cursor en el carrusel */
.hspot{position:absolute;top:0;left:0;right:0;bottom:0;z-index:3;pointer-events:none;mix-blend-mode:screen;
  background:radial-gradient(520px circle at var(--mx,50%) var(--my,30%),rgba(255,255,255,.08),rgba(255,255,255,0) 60%)}

/* Botones del carrusel */
.bsec{display:flex;gap:12px}
button.b2{font-family:inherit;cursor:pointer}
.b2.on{border-color:var(--c);color:var(--c)}

/* Botón de Mi lista e insignias en las tarjetas */
.addb{position:absolute;top:8px;left:8px;width:28px;height:28px;border-radius:50%;background:rgba(7,7,13,.74);
  border:2px solid var(--c);transform:translateZ(46px);cursor:pointer;z-index:3;transition:background .2s}
.addb:before,.addb:after{content:'';position:absolute;background:var(--c);border-radius:1px}
.addb:before{left:50%;top:6px;width:2px;height:12px;margin-left:-1px}
.addb:after{top:50%;left:6px;height:2px;width:12px;margin-top:-1px}
.addb.on{background:var(--c)}
.addb.on:after{display:none}
.addb.on:before{background:rgba(0,0,0,0);width:5px;height:10px;border:solid #07070d;border-width:0 2px 2px 0;left:8px;top:3px;margin:0;transform:rotate(45deg);border-radius:0}
.bd{position:absolute;top:11px;left:44px;background:#ff2e93;color:#fff;font:900 10px 'Courier New',monospace;letter-spacing:1px;
  padding:2px 6px;border-radius:3px;transform:translateZ(44px);box-shadow:0 0 12px #ff2e93}

/* Top 10 */
.t10{position:relative;flex:none;display:flex;align-items:center;scroll-snap-align:start}
.t10 .t3{width:150px;aspect-ratio:3/4}
.num{position:relative;font:900 150px/1 'Trebuchet MS',Verdana,sans-serif;letter-spacing:-12px;padding-left:4px;margin-right:-4px;
  color:rgba(0,0,0,0);-webkit-text-stroke:3px var(--c);text-shadow:0 0 22px var(--c)}

/* Página de video: herramientas y compartir */
.vtools{display:flex;flex-wrap:wrap;gap:10px;margin:2px 0 14px}
.vbtn{background:rgba(255,255,255,.06);color:#f4f1ff;border:1px solid #2a2a3d;border-radius:30px;padding:9px 18px;cursor:pointer;
  font:800 13px 'Trebuchet MS',Verdana,sans-serif;letter-spacing:1px}
#vcine:before{content:'';display:inline-block;width:10px;height:10px;border-radius:50%;border:2px solid currentColor;
  background:linear-gradient(90deg,currentColor 50%,rgba(0,0,0,0) 50%);margin-right:8px;vertical-align:-1px}
.t10 .dt{display:none}
.vbtn:hover,.vbtn.on{border-color:#c6ff3d;color:#c6ff3d;box-shadow:0 0 14px rgba(198,255,61,.35)}
.share{display:flex;flex-wrap:nowrap;gap:8px;margin:0 0 16px}
.share a{width:42px;height:42px;border-radius:50%;border:1px solid #2a2a3d;display:flex;align-items:center;justify-content:center;color:#cfcbe6;transition:.2s}
.share svg{width:21px;height:21px;fill:currentColor}
#sh-wa:hover{color:#25d366;border-color:#25d366;box-shadow:0 0 14px rgba(37,211,102,.5)}
#sh-fb:hover{color:#4c8dff;border-color:#4c8dff;box-shadow:0 0 14px rgba(76,141,255,.5)}
#sh-x:hover{color:#fff;border-color:#fff;box-shadow:0 0 14px rgba(255,255,255,.4)}
#sh-tg:hover{color:#29a9eb;border-color:#29a9eb;box-shadow:0 0 14px rgba(41,169,235,.5)}
#sh-cp:hover{color:#c6ff3d;border-color:#c6ff3d;box-shadow:0 0 14px rgba(198,255,61,.5)}
#cine{display:none;position:fixed;top:0;left:0;right:0;bottom:0;background:rgba(0,0,0,.95);z-index:60}
.cine #cine{display:block}
.cine .player,.cine .ledline{position:relative;z-index:70}
.cine .nav{opacity:.15}

/* Buscador en vivo */
.search{position:relative}
.sres{display:none;position:absolute;top:calc(100% + 8px);right:0;width:340px;max-width:92vw;background:#0b0b15;border:1px solid #2a2a3d;
  border-radius:8px;box-shadow:0 18px 40px rgba(0,0,0,.7),0 0 24px rgba(198,255,61,.12);overflow:hidden;z-index:120}
.sres.on{display:block}
.sri{display:flex;align-items:center;gap:12px;padding:8px 12px;border-bottom:1px solid #1d1d2c}
.sri:hover{background:#14141f}
.srt{flex:none;width:72px;height:41px;border-radius:4px;overflow:hidden;background:#14141f;display:flex;align-items:center;justify-content:center;color:#c6ff3d;font-weight:900}
.srt img{width:100%;height:100%;object-fit:cover}
.srx{font-size:14px;font-weight:700;line-height:1.2;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden}
.srall{display:block;padding:10px 12px;text-align:center;font:700 12px 'Courier New',monospace;color:#c6ff3d;letter-spacing:1px}
.srn{padding:14px;text-align:center;color:#8f8ca8;font-size:13px}

/* Aviso, botón subir y barra inferior (celular) */
#toast{position:fixed;left:50%;bottom:28px;transform:translate(-50%,30px);background:#14141f;border:1px solid #c6ff3d;color:#f4f1ff;
  padding:10px 20px;border-radius:30px;font:700 13px 'Trebuchet MS',Verdana,sans-serif;box-shadow:0 0 22px rgba(198,255,61,.35);
  opacity:0;pointer-events:none;transition:.3s;z-index:300;white-space:nowrap}
#toast.on{opacity:1;transform:translate(-50%,0)}
#up{position:fixed;right:20px;bottom:24px;width:46px;height:46px;border-radius:50%;background:rgba(7,7,13,.85);border:2px solid #c6ff3d;
  box-shadow:0 0 18px rgba(198,255,61,.45);opacity:0;pointer-events:none;transition:.3s;z-index:90;cursor:pointer}
#up.on{opacity:1;pointer-events:auto}
#up:before{content:'';position:absolute;left:50%;top:50%;width:10px;height:10px;margin:-2px 0 0 -7px;border:solid #c6ff3d;border-width:3px 0 0 3px;transform:rotate(45deg)}
.tabs{display:none;position:fixed;left:0;right:0;bottom:0;z-index:95;background:rgba(7,7,13,.97);border-top:1px solid #2a2a3d;
  padding:6px 4px calc(6px + env(safe-area-inset-bottom,0px))}
.tabs a{flex:1;display:flex;flex-direction:column;align-items:center;gap:3px;font:700 10px 'Trebuchet MS',Verdana,sans-serif;color:#8f8ca8;letter-spacing:.5px}
.tabs svg{width:22px;height:22px;fill:currentColor}
.tabs a.on{color:#c6ff3d;text-shadow:0 0 10px rgba(198,255,61,.6)}

/* Respeta "reducir movimiento" del teléfono */
@media(prefers-reduced-motion:reduce){
  *{animation-duration:.01ms!important;animation-iteration-count:1!important;transition-duration:.01ms!important}
  #intro{display:none}
  .ttrack{animation:none!important}
  .tview{overflow-x:auto}
}

/* ---------- Modo ahorro ---------- */
.lite *{animation:none!important;transition:none!important}
.lite .glow,.lite .himg,.lite .hspot,.lite .hprog{display:none}
.lite .tview{overflow-x:auto}
.sdot{display:inline-block;width:8px;height:8px;border-radius:50%;background:#555;margin-right:7px;vertical-align:1px}
#sav.on .sdot{background:#c6ff3d;box-shadow:0 0 8px #c6ff3d}

/* ---------- En línea ---------- */
.onl{display:inline-flex;align-items:center;gap:7px;font:700 12px 'Courier New',monospace;letter-spacing:1px;color:#c6ff3d;white-space:nowrap}
.onl i{display:block;width:8px;height:8px;border-radius:50%;background:#00ff9d;box-shadow:0 0 10px #00ff9d;animation:blink 1.4s infinite}
.vnow{display:inline-flex;align-items:center;gap:8px;margin:-4px 0 12px;font:700 12px 'Courier New',monospace;letter-spacing:1px;color:#00ff9d}
.vnow:before{content:'';display:block;width:8px;height:8px;border-radius:50%;background:#00ff9d;box-shadow:0 0 10px #00ff9d;animation:blink 1.4s infinite}

/* ---------- Perfiles ---------- */
.pav{flex:none;width:36px;height:36px;border-radius:50%;border:2px solid var(--c,#c6ff3d);background:#14141f;color:var(--c,#c6ff3d);
  font:900 15px 'Trebuchet MS',Verdana,sans-serif;cursor:pointer;box-shadow:0 0 12px var(--c,#c6ff3d)}
#who{display:none;position:fixed;top:0;left:0;right:0;bottom:0;z-index:900;background:#07070d;flex-direction:column;align-items:center;justify-content:center;padding:20px;text-align:center}
#who.on{display:flex}
.whot{font:900 clamp(22px,5vw,40px) 'Courier New',monospace;letter-spacing:4px;color:#fff;margin-bottom:34px}
.whol{display:flex;flex-wrap:wrap;gap:26px;justify-content:center;max-width:760px}
.wp{background:none;border:0;cursor:pointer;color:#cfcbe6;width:110px;font:700 14px 'Trebuchet MS',Verdana,sans-serif}
.wav{display:flex;align-items:center;justify-content:center;width:100px;height:100px;border-radius:14px;margin:0 auto 10px;border:3px solid var(--c);
  background:linear-gradient(135deg,#1d1d2c,#0b0b15);color:var(--c);font-size:44px;font-weight:900;text-shadow:0 0 18px var(--c);box-shadow:0 0 22px var(--c);transition:transform .2s}
.wp:hover .wav{transform:scale(1.1)}
.wedit{margin-top:40px;background:none;border:1px solid #555;color:#cfcbe6;padding:10px 24px;font:700 13px 'Courier New',monospace;letter-spacing:2px;cursor:pointer}
.wedit:hover{border-color:#c6ff3d;color:#c6ff3d}
#who.edit .wav:after{content:'✎';position:absolute;font-size:22px;margin-left:60px;margin-top:-60px;color:#fff}

/* ---------- Series ---------- */
#eps{margin:0 0 16px}
.eph{font:800 14px 'Courier New',monospace;letter-spacing:2px;text-transform:uppercase;margin-bottom:10px}
.epk{background:#b24bff;color:#fff;padding:2px 8px;border-radius:3px;margin-right:8px;font-size:11px}
.epc{color:#8f8ca8;font-weight:400;margin-left:8px}
.epl{max-height:250px;overflow-y:auto;border:1px solid #2a2a3d;border-radius:8px;background:#0b0b15}
.ep{display:flex;align-items:center;gap:12px;padding:10px 12px;border-bottom:1px solid #1d1d2c}
.ep:hover{background:#14141f}
.ep.on{background:#14141f;box-shadow:inset 3px 0 0 #c6ff3d}
.epn{flex:none;width:28px;font:900 18px 'Courier New',monospace;color:#c6ff3d;text-align:center}
.ept{font-size:14px;font-weight:700;line-height:1.2}
.epb{display:flex;gap:10px;margin-top:10px;flex-wrap:wrap}
.nxt{position:absolute;top:0;left:0;right:0;bottom:0;z-index:5;background:rgba(7,7,13,.92);display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:16px;gap:8px}
.nxt small{font:700 11px 'Courier New',monospace;letter-spacing:3px;color:#c6ff3d}
.nxt strong{font-size:clamp(16px,3vw,24px);line-height:1.2}
.nxc{font:900 54px 'Courier New',monospace;color:#ff2e93;text-shadow:0 0 20px #ff2e93;line-height:1}
.nxa{display:flex;gap:10px}
.player{position:relative}

/* ---------- Progreso en tarjetas ---------- */
.prg{position:absolute;left:0;right:0;bottom:0;height:4px;background:rgba(255,255,255,.2);transform:translateZ(40px);border-radius:0 0 7px 7px;overflow:hidden}
.prg i{display:block;height:100%;background:var(--c);box-shadow:0 0 8px var(--c)}

/* ---------- Explorar ---------- */
.xgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(170px,1fr));gap:12px;padding:18px 0 6px}
.xc{position:relative;display:flex;flex-direction:column;justify-content:flex-end;min-height:96px;padding:14px;border-radius:10px;overflow:hidden;
  border:1px solid var(--c);background:linear-gradient(135deg,#14141f,#0b0b15);transition:transform .2s,box-shadow .2s}
.xc:before{content:'';position:absolute;top:0;left:0;right:0;bottom:0;background:linear-gradient(135deg,var(--c),rgba(0,0,0,0) 70%);opacity:.28}
.xc img{position:absolute;top:0;left:0;width:100%;height:100%;object-fit:cover;opacity:.3}
.xn{position:relative;font:900 20px 'Trebuchet MS',Verdana,sans-serif;line-height:1.1;text-shadow:0 2px 10px #000}
.xk{position:relative;font:700 11px 'Courier New',monospace;letter-spacing:1px;color:var(--c);margin-top:4px}
.xs{position:absolute;top:8px;right:8px;background:#b24bff;color:#fff;font:900 9px 'Courier New',monospace;padding:2px 6px;border-radius:3px;letter-spacing:1px}
@media(hover:hover){.xc:hover{transform:translateY(-4px);box-shadow:0 10px 26px rgba(0,0,0,.6),0 0 22px var(--c)}}

/* ---------- Comentarios ---------- */
.cbox{max-width:900px;margin-top:30px;padding-top:20px;border-top:1px solid #2a2a3d}
.ch{font:900 14px 'Courier New',monospace;letter-spacing:3px;color:#c6ff3d;margin-bottom:14px}
.ch b{color:#8f8ca8;font-weight:400}
.cm{display:flex;gap:12px;padding:12px 0;border-bottom:1px solid #1d1d2c}
.cav{flex:none;width:38px;height:38px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:900;color:#07070d;background:var(--c,#c6ff3d)}
.cm b{font-size:14px}
.cd{margin-left:8px;color:#8f8ca8;font:12px 'Courier New',monospace}
.cm p{margin-top:4px;color:#dcd8f0;overflow-wrap:anywhere}
.cm0{color:#8f8ca8;padding:8px 0 14px;font-size:14px}
.cnote{color:#b9b6d3;font-size:13px;margin:18px 0 14px;padding:10px 14px;border-left:3px solid #c6ff3d;background:rgba(198,255,61,.06);border-radius:0 8px 8px 0}
.cfbox{position:relative;border:2px solid transparent;border-radius:16px;padding:16px 12px 10px;
  background:linear-gradient(160deg,#171028,#0b0b15 70%) padding-box,linear-gradient(90deg,#c6ff3d,#ff2e93,#b24bff,#ffb300,#c6ff3d) border-box;
  background-size:100% 100%,300% 100%;animation:cfled 6s linear infinite;box-shadow:0 0 26px rgba(178,75,255,.28),0 14px 34px rgba(0,0,0,.55)}
.cfbox:focus-within{box-shadow:0 0 34px rgba(198,255,61,.38),0 14px 34px rgba(0,0,0,.55)}
@keyframes cfled{from{background-position:0 0,0 0}to{background-position:0 0,300% 0}}
.cfbox h4{margin:0 4px 10px;padding-bottom:10px;border-bottom:1px solid #2a2a3d;color:#c6ff3d;font:900 13px 'Courier New',monospace;letter-spacing:3px;text-transform:uppercase;text-shadow:0 0 12px rgba(198,255,61,.6)}
.cfbox h4:before{content:'\25B6';color:#ff2e93;margin-right:8px}
.cfbox p{color:#b9b6d3;margin:0 4px 8px}
.cfbox iframe{display:block;width:100%;min-height:130px;border:0;color-scheme:light;filter:invert(1) hue-rotate(180deg);mix-blend-mode:screen}

/* ---------- Barra promocional ---------- */
.promo-sec,.foot-sec{display:none}
.promo{position:fixed;left:0;right:0;bottom:0;z-index:92;display:flex;align-items:center;gap:14px;padding:10px 4%;
  background:linear-gradient(90deg,#1a0f2e,#0b0b15);border-top:2px solid #ffb300;box-shadow:0 -6px 28px rgba(255,179,0,.18);
  transform:translateY(110%);transition:transform .5s}
.promo.on{transform:none}
.promo:before{content:'';position:absolute;left:0;right:0;top:-2px;height:2px;background:linear-gradient(90deg,#ffb300,#ff2e93,#c6ff3d,#ffb300);background-size:300% 100%;animation:ledflow 5s linear infinite}
.promo img{flex:none;width:44px;height:44px;border-radius:8px;object-fit:cover}
.pt{flex:1;font:800 13px 'Trebuchet MS',Verdana,sans-serif;letter-spacing:.5px;text-transform:uppercase;line-height:1.25}
.pbtn{flex:none;background:#ffb300;color:#07070d;border-radius:30px;padding:9px 20px;font:900 12px 'Trebuchet MS',Verdana,sans-serif;letter-spacing:1px;box-shadow:0 0 18px rgba(255,179,0,.6)}
.px{flex:none;position:relative;width:26px;height:26px;background:none;border:0;cursor:pointer}
.px:before,.px:after{content:'';position:absolute;left:50%;top:50%;width:14px;height:2px;margin:-1px 0 0 -7px;background:#8f8ca8;transform:rotate(45deg)}
.px:after{transform:rotate(-45deg)}
.promo-on .foot{padding-bottom:80px}
.cine .promo{display:none}

/* ---------- Celular ---------- */
@media(max-width:760px){
  .nav{flex-wrap:wrap;gap:6px 12px;padding:10px 12px}
  .logo{font-size:19px}
  .search input{width:110px}
  .search input:focus{width:150px}
  .navlinks{order:3;width:100%;overflow-x:auto;gap:14px;padding-bottom:4px;scrollbar-width:none}
  .page{padding-top:96px}
  #nf .hero{margin-top:-96px}
  .hled{top:96px}
  .hs{padding:124px 12px 112px}
  .hskel{padding:124px 12px 130px}
  .hinfo{max-width:none}
  .hinfo h1,.hinfo h2{font-size:clamp(38px,12vw,64px)}
  .t2{-webkit-text-stroke:1.5px var(--c)}
  .btns{flex-direction:column;max-width:340px}
  .harr{top:auto;bottom:64px;width:38px;height:38px;margin-top:0;font-size:20px}
  .hprev{left:12px}
  .hnext{right:12px}
  .tick{height:40px}
  .tbadge{font-size:11px;padding:0 20px 0 10px}
  .ti{font-size:12px}
  .row{padding:0 10px}
  .row h3{font-size:17px}
  .t3{width:62vw}
  .tgrid{grid-template-columns:1fr 1fr;gap:16px 10px}
  .plist{padding:20px 10px 10px}
  .info{padding:18px 12px 10px}
  .foot{padding:24px 12px 16px}
  .bsec .b2{flex:1;padding:13px 8px;font-size:13px}
  .sk{width:62vw}
  .t10 .t3{width:30vw}
  .num{font-size:100px;letter-spacing:-8px}
  .sres{position:fixed;left:10px;right:10px;top:54px;width:auto;max-width:none}
  .share a{width:44px;height:44px}
  .promo{bottom:calc(50px + env(safe-area-inset-bottom,0px));margin-bottom:-1px;padding:8px 12px;gap:10px}
  .promo img{display:none}
  .pt{font-size:11px}
  .pbtn{padding:8px 14px;font-size:11px}
  .promo-on .foot{padding-bottom:130px}
  .wp{width:96px}
  .wav{width:84px;height:84px;font-size:36px}
  .tabs{display:flex}
  body{padding-bottom:66px}
  #up{display:none}
  #toast{bottom:82px}
}

/* ===== Últimos videos: carrusel 3D cinematográfico (v5) — único bloque, sin parches encima ===== */
@keyframes lcRise{0%{transform:translate3d(0,0,0);opacity:0}12%{opacity:.95}100%{transform:translate3d(var(--dx,0),-440px,0);opacity:0}}
@keyframes lcProg{from{transform:scaleX(0)}to{transform:scaleX(1)}}
@keyframes lcBeam{from{transform:translateX(-50%) rotate(-5deg)}to{transform:translateX(-50%) rotate(5deg)}}
@keyframes lcRing{0%,100%{opacity:.65;transform:translateX(-50%) scale(1,.2)}50%{opacity:1;transform:translateX(-50%) scale(1.07,.22)}}
.row-latest .latest-count{margin-left:auto;font:700 12px 'Courier New',monospace;letter-spacing:2px;color:#b8a9ce;white-space:nowrap}
.row-latest .latest-count b{color:#fff;font-size:21px;text-shadow:0 0 14px #c13cff}

.lc-stage{--w:clamp(250px,30vw,370px);--top:34px;position:relative;height:calc(var(--w)*.625 + 300px);margin:0 -18px;overflow:hidden;
  perspective:1500px;perspective-origin:50% 36%;touch-action:pan-y;cursor:grab;user-select:none;-webkit-user-select:none;outline:0}
.row-latest.lc-js .lc-stage{opacity:0;transform:translateY(34px);transition:opacity 1.1s ease,transform 1.3s cubic-bezier(.2,.8,.2,1)}
.row-latest.lc-js.lc-ready .lc-stage{opacity:1;transform:none}
.lc-stage.drag{cursor:grabbing}
.lc-stage:focus-visible{box-shadow:inset 0 0 0 2px rgba(205,139,255,.6)}
.lc-bg{position:absolute;inset:0;z-index:0;pointer-events:none;overflow:hidden}
.lc-bg i{position:absolute;inset:-14%;background-size:cover;background-position:center;filter:blur(40px) saturate(1.6) brightness(.6);opacity:0;transform:scale(1.1);transition:opacity 1.2s ease}
.lc-bg i.on{opacity:.6}
.lc-bg:after{content:'';position:absolute;inset:0;background:radial-gradient(ellipse at 50% 46%,rgba(8,6,17,0) 22%,rgba(8,6,17,.78) 88%),linear-gradient(180deg,rgba(8,6,17,.2),rgba(8,6,17,.72))}
.lc-beam{position:absolute;z-index:1;left:50%;top:-30px;width:130%;height:110%;pointer-events:none;transform-origin:50% 0;mix-blend-mode:screen;
  background:conic-gradient(from 168deg at 50% 0,rgba(0,0,0,0) 0deg,rgba(196,110,255,.20) 12deg,rgba(0,0,0,0) 24deg);animation:lcBeam 7s ease-in-out infinite alternate}
.lc-parts{position:absolute;inset:0;z-index:1;pointer-events:none;overflow:hidden}
.lc-parts i{position:absolute;bottom:56px;left:var(--l);width:var(--s);height:var(--s);border-radius:50%;background:#f0cdff;box-shadow:0 0 10px 2px #b94bff;opacity:0;animation:lcRise var(--t) linear var(--d) infinite}
.lc-floor{position:absolute;z-index:1;left:50%;top:calc(var(--top) + var(--ch,360px) - 30px);width:calc(var(--w)*1.55);height:100px;border-radius:50%;pointer-events:none;
  border:2px solid rgba(226,150,255,.9);box-shadow:0 0 44px 6px rgba(164,60,255,.75),inset 0 0 46px rgba(164,60,255,.65);transform:translateX(-50%) scale(1,.2);animation:lcRing 3.6s ease-in-out infinite}
.lc-track{position:absolute;inset:0;z-index:2;transform-style:preserve-3d}

.row-latest .latest-card{--c:#e8b6ff;position:absolute;left:50%;top:var(--top);width:var(--w);margin-left:calc(var(--w)/-2);display:flex;flex-direction:column;overflow:hidden;
  border-radius:18px;border:1px solid rgba(202,137,255,.7);background:linear-gradient(155deg,#1a102b,#090812 65%);
  box-shadow:0 24px 48px rgba(0,0,0,.65),0 0 22px rgba(159,65,255,.3),inset 0 0 0 1px rgba(255,255,255,.07);
  backface-visibility:hidden;-webkit-backface-visibility:hidden;will-change:transform,opacity;cursor:pointer;-webkit-user-drag:none;}
.row-latest .latest-card:before{content:'';position:absolute;z-index:4;inset:0;pointer-events:none;border-radius:18px;padding:1px;
  background:linear-gradient(135deg,rgba(255,255,255,.8),rgba(190,75,255,.8) 28%,transparent 52%,rgba(255,55,196,.65) 78%,rgba(255,255,255,.3));
  -webkit-mask:linear-gradient(#000 0 0) content-box,linear-gradient(#000 0 0);-webkit-mask-composite:xor;mask-composite:exclude;animation:premiereEdge 4s ease-in-out infinite}
.row-latest .latest-card:after{content:'';position:absolute;z-index:5;inset:0;border-radius:inherit;background:#06040d;opacity:var(--dim,0);pointer-events:none}
.row-latest .latest-card.is-active{border-color:#fff;box-shadow:0 0 0 1px rgba(255,255,255,.3),0 0 46px 4px rgba(190,80,255,.7),0 34px 70px rgba(0,0,0,.7)}
.row-latest .latest-poster{position:relative;display:block;aspect-ratio:16/10;width:100%;overflow:hidden;background:radial-gradient(circle at 50% 40%,#291442,#090711 72%)}
.row-latest .latest-poster img{position:absolute;inset:0;display:block;width:100%;height:100%;object-fit:cover;transform:scale(1.14) translate(var(--px,0px),var(--py,0px));transition:transform .45s ease-out;-webkit-user-drag:none;pointer-events:none}
.row-latest .latest-poster .nt{position:absolute;inset:0}
.latest-poster .pv{position:absolute;inset:0;width:100%;height:100%;border:0;background:#000;pointer-events:none}
.row-latest .latest-poster .ph{position:absolute;inset:0;z-index:0;display:grid;place-items:center;color:#d9b5ff;font:900 16px 'Courier New',monospace;letter-spacing:3px;background:radial-gradient(circle at 50% 40%,#39205b,#090711 72%)}
.row-latest .latest-poster img{z-index:1}
.latest-poster .pv{z-index:1;background:transparent!important}
.latest-dbg{position:absolute;left:0;right:0;bottom:0;z-index:9;padding:4px 6px;background:rgba(0,0,0,.85);color:#7CFC00;font:9px/1.2 monospace;word-break:break-all;max-height:55%;overflow:hidden;pointer-events:none}
.latest-poster:after{content:'';position:absolute;inset:40% 0 0;background:linear-gradient(0deg,rgba(7,5,15,.8),transparent);pointer-events:none}
.latest-poster .glare{position:absolute;inset:0;z-index:3;pointer-events:none;opacity:0;mix-blend-mode:overlay;transition:opacity .4s;
  background:radial-gradient(circle at var(--gx,50%) var(--gy,0%),rgba(255,255,255,.55),rgba(255,255,255,0) 55%)}
.is-active .latest-poster .glare{opacity:1}
.latest-poster:before{content:'';position:absolute;z-index:3;top:-20%;left:-40%;width:30%;height:140%;pointer-events:none;opacity:0;transform:skewX(-18deg);
  background:linear-gradient(90deg,rgba(255,255,255,0),rgba(255,255,255,.28),rgba(255,255,255,0))}
.is-active .latest-poster:before{opacity:1;animation:cardSweep 15s ease-in-out 1.4s infinite}
.latest-play{position:absolute;z-index:2;left:50%;top:50%;width:62px;height:62px;display:flex;align-items:center;justify-content:center;transform:translate(-50%,-50%);padding-left:5px;border-radius:50%;
  border:2px solid rgba(255,255,255,.9);background:rgba(14,7,25,.58);color:#fff;font-size:24px;text-shadow:0 0 12px #d65cff;
  box-shadow:0 0 0 7px rgba(186,75,255,.13),0 0 30px rgba(188,73,255,.85);backdrop-filter:blur(5px);transition:transform .3s,background .3s}
.row-latest .latest-card .addb{z-index:6;top:13px;left:13px;width:35px;height:35px;background:rgba(8,5,18,.82);border-color:#e2b6ff;box-shadow:0 0 16px rgba(183,73,255,.75)}
.row-latest .latest-card .bd{z-index:6;top:17px;left:58px;padding:4px 10px;border-radius:5px;background:linear-gradient(100deg,#8d22ff,#e32dbd);font-size:10px;letter-spacing:1.5px;box-shadow:0 0 18px rgba(199,50,255,.65)}
.row-latest .latest-card .dt{z-index:6;top:14px;right:13px;padding:5px 9px;border:1px solid rgba(255,255,255,.32);border-radius:20px;color:#fff;background:rgba(8,5,18,.72);font-size:10px;letter-spacing:1px;transform:none}
.latest-info{position:relative;display:flex;flex-direction:column;gap:11px;padding:14px 15px 14px;background:linear-gradient(180deg,rgba(20,12,34,.98),#0b0814)}
.latest-name{min-height:42px;color:#fff;font-size:18px;font-weight:900;line-height:1.2;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden;text-shadow:0 2px 12px rgba(0,0,0,.8)}
.latest-meta{display:flex;align-items:center;justify-content:space-between;gap:8px;color:#b8a9ce;font:700 10px 'Courier New',monospace;letter-spacing:1px;text-transform:uppercase}
.latest-meta span:first-child:before{content:'\25C6';margin-right:6px;color:#d85cff;text-shadow:0 0 9px #d85cff}
.latest-watch{position:relative;display:flex;align-items:center;justify-content:center;gap:9px;min-height:43px;overflow:hidden;border:1px solid #d18aff;border-radius:9px;
  background:linear-gradient(100deg,rgba(111,39,164,.55),rgba(39,15,65,.9));color:#fff;font:900 11px 'Courier New',monospace;letter-spacing:2px;text-transform:uppercase;text-shadow:0 0 10px rgba(224,160,255,.8);
  box-shadow:inset 0 0 16px rgba(182,83,255,.18),0 0 15px rgba(161,65,255,.24)}
.latest-watch:after{content:'';position:absolute;top:-30%;left:-45%;width:35%;height:160%;background:rgba(255,255,255,.2);filter:blur(5px);transform:skewX(-18deg);animation:btnSweep 15s ease-in-out 2.2s infinite}
.latest-watch b{font-family:Arial,sans-serif;font-size:13px}
.is-active:hover .latest-play{transform:translate(-50%,-50%) scale(1.14);background:rgba(130,35,190,.82)}
.is-active:hover .latest-watch{background:linear-gradient(100deg,#8d35d6,#43116b);box-shadow:0 0 24px rgba(199,91,255,.55)}

.latest-controls{display:flex;align-items:center;justify-content:center;gap:12px;padding:6px 0 4px}
.latest-controls button{display:grid;place-items:center;width:38px;height:38px;border:1px solid rgba(205,139,255,.55);border-radius:50%;background:rgba(22,10,38,.85);color:#fff;font-size:19px;cursor:pointer;box-shadow:0 0 16px rgba(177,67,255,.25);transition:transform .2s,box-shadow .2s}
.latest-controls button:hover{transform:scale(1.1);box-shadow:0 0 22px rgba(177,67,255,.7)}
.latest-dots{display:flex;align-items:center;justify-content:center;gap:7px;flex-wrap:wrap;max-width:60%}
.latest-dots button{width:7px;height:7px;padding:0;border:0;border-radius:50%;background:#665477;box-shadow:none;transition:width .35s,background .35s}
.latest-dots button:hover{transform:none;box-shadow:none;background:#9c82b8}
.latest-dots button[aria-current='true']{width:25px;border-radius:8px;background:linear-gradient(90deg,#a52bff,#f02cc5);box-shadow:0 0 13px #c13cff}
.latest-prog{height:3px;max-width:340px;margin:10px auto 2px;border-radius:3px;background:rgba(255,255,255,.1);overflow:hidden}
.latest-prog i{display:block;height:100%;transform-origin:0 50%;transform:scaleX(0);background:linear-gradient(90deg,#8d35ff,#ff2cc5);box-shadow:0 0 12px #c13cff}
.latest-prog.run i{animation:lcProg var(--iv,5.2s) linear forwards}
.latest-prog.hold i{animation-play-state:paused}
@media(max-width:760px){
  .row-latest{margin:27px 8px 34px;padding:18px 10px 12px;border-radius:15px}
  .row-latest .latest-head{gap:9px;margin-bottom:6px}
  .row-latest .latest-head:before{height:34px}
  .row-latest .latest-title{font-size:20px}
  .row-latest .latest-tag{display:none}
  .lc-stage{--w:min(68vw,300px);margin:0 -10px;perspective:1100px}
  .latest-name{font-size:16px;min-height:38px}
  .latest-dots{max-width:52%}
}
@media(prefers-reduced-motion:reduce){.lc-beam,.lc-parts i,.lc-floor,.is-active .latest-poster:before,.latest-watch:after,.row-latest:before{animation:none!important}.lc-parts{display:none}}
.lite .lc-parts,.lite .lc-bg,.lite .lc-beam{display:none}
.lite .row-latest .latest-card{-webkit-box-reflect:none}
/* ---- Rendimiento ---- */
.row:not(.row-latest),.xgrid,.foot{content-visibility:auto;contain-intrinsic-size:auto 320px}
@media(max-width:820px),(hover:none){
  .row-latest .latest-card{-webkit-box-reflect:none!important}
  .lc-parts i:nth-child(n+7){display:none}
  .himg{filter:brightness(.5)!important}
  .glow{filter:none!important;opacity:.35}
  .latest-poster .glare{display:none}
}


:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
.vz-top{max-width:1280px;margin:0 auto;padding:18px 4% 0}
.vz-top h1{font:900 18px 'Courier New',monospace;letter-spacing:3px;color:#c6ff3d;text-transform:uppercase}
.vz-top p{color:#b8a9ce;font-size:13px;margin-top:6px}
.vz-note{max-width:1280px;margin:10px auto 40px;padding:0 4%;color:#8f8ca8;font:12px 'Courier New',monospace}
.row-latest{max-width:1280px;margin-left:auto;margin-right:auto}
</style></head>
<body>
<div class="vz-top"><h1>Visualizador 3D · Cine neón</h1><p>Arrastra, usa ← → o los botones. Se pausa al pasar el cursor. Usa el CSS y JS reales de tu plantilla.</p></div>
<section class="row row-latest"><h3 class="latest-head"><span class="latest-title">Últimos videos</span><span class="latest-tag">Nuevos estrenos</span><span class="latest-count" aria-hidden="true"><b>01</b> / 06</span></h3>
<div class="lc-stage" tabindex="0" role="region" aria-roledescription="carrusel" aria-label="Últimos videos"><div class="lc-bg"><i></i><i></i></div><div class="lc-beam"></div><div class="lc-floor"></div><div class="lc-parts" aria-hidden="true"><i style="--l:8%;--s:3px;--t:5s;--d:-0s;--dx:-28px"></i><i style="--l:16%;--s:4px;--t:6s;--d:-1s;--dx:-14px"></i><i style="--l:24%;--s:5px;--t:7s;--d:-2s;--dx:0px"></i><i style="--l:32%;--s:3px;--t:8s;--d:-3s;--dx:14px"></i><i style="--l:40%;--s:4px;--t:5s;--d:-4s;--dx:28px"></i><i style="--l:48%;--s:5px;--t:6s;--d:-5s;--dx:-28px"></i><i style="--l:56%;--s:3px;--t:7s;--d:-6s;--dx:-14px"></i><i style="--l:64%;--s:4px;--t:8s;--d:-7s;--dx:0px"></i><i style="--l:72%;--s:5px;--t:5s;--d:-8s;--dx:14px"></i><i style="--l:80%;--s:3px;--t:6s;--d:-9s;--dx:28px"></i><i style="--l:88%;--s:4px;--t:7s;--d:-10s;--dx:-28px"></i></div><div class="lc-track"><a class="latest-card" href="#v0" tabindex="-1" aria-hidden="true" draggable="false"><div class="latest-poster"><span class="ph">GUENEPON ORIGINAL</span><img class="latest-thumb" loading="eager" draggable="false" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHdpZHRoPSc2NDAnIGhlaWdodD0nNDAwJz48ZGVmcz48bGluZWFyR3JhZGllbnQgaWQ9J2cnIHgxPScwJyB5MT0nMCcgeDI9JzEnIHkyPScxJz48c3RvcCBvZmZzZXQ9JzAnIHN0b3AtY29sb3I9JyNmZjJlOTMnLz48c3RvcCBvZmZzZXQ9JzEnIHN0b3AtY29sb3I9JyM3YTFmZmYnLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB3aWR0aD0nNjQwJyBoZWlnaHQ9JzQwMCcgZmlsbD0ndXJsKCNnKScvPjxjaXJjbGUgY3g9JzEyMCcgY3k9JzEyMCcgcj0nOTAnIGZpbGw9J3JnYmEoMjU1LDI1NSwyNTUsLjE0KScvPjxjaXJjbGUgY3g9JzUwMCcgY3k9JzMwMCcgcj0nMTMwJyBmaWxsPSdyZ2JhKDAsMCwwLC4xOCknLz48dGV4dCB4PSczMjAnIHk9JzIyNScgZm9udC1mYW1pbHk9J0NvdXJpZXIgTmV3LG1vbm9zcGFjZScgZm9udC1zaXplPSc1NCcgZm9udC13ZWlnaHQ9JzkwMCcgZmlsbD0nd2hpdGUnIHRleHQtYW5jaG9yPSdtaWRkbGUnPkVQIDAxPC90ZXh0Pjwvc3ZnPg==" alt="Noche de Guenepos"/><i class="glare"></i><span class="latest-play">▶</span><span class="addb" role="button" aria-label="Mi lista"></span><span class="bd">NUEVO</span><span class="dt">15 DIC</span></div><div class="latest-info"><div class="latest-name">Noche de Guenepos</div><div class="latest-meta"><span>Guenepon estreno</span><span>VIDEO</span></div><span class="latest-watch"><b>▶</b> VER AHORA</span></div></a><a class="latest-card" href="#v1" tabindex="-1" aria-hidden="true" draggable="false"><div class="latest-poster"><span class="ph">GUENEPON ORIGINAL</span><img class="latest-thumb" loading="eager" draggable="false" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHdpZHRoPSc2NDAnIGhlaWdodD0nNDAwJz48ZGVmcz48bGluZWFyR3JhZGllbnQgaWQ9J2cnIHgxPScwJyB5MT0nMCcgeDI9JzEnIHkyPScxJz48c3RvcCBvZmZzZXQ9JzAnIHN0b3AtY29sb3I9JyMwMGU1ZmYnLz48c3RvcCBvZmZzZXQ9JzEnIHN0b3AtY29sb3I9JyMyYTNjZmYnLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB3aWR0aD0nNjQwJyBoZWlnaHQ9JzQwMCcgZmlsbD0ndXJsKCNnKScvPjxjaXJjbGUgY3g9JzE5MCcgY3k9JzEyMCcgcj0nOTAnIGZpbGw9J3JnYmEoMjU1LDI1NSwyNTUsLjE0KScvPjxjaXJjbGUgY3g9JzUwMCcgY3k9JzMwMCcgcj0nMTMwJyBmaWxsPSdyZ2JhKDAsMCwwLC4xOCknLz48dGV4dCB4PSczMjAnIHk9JzIyNScgZm9udC1mYW1pbHk9J0NvdXJpZXIgTmV3LG1vbm9zcGFjZScgZm9udC1zaXplPSc1NCcgZm9udC13ZWlnaHQ9JzkwMCcgZmlsbD0nd2hpdGUnIHRleHQtYW5jaG9yPSdtaWRkbGUnPkVQIDAyPC90ZXh0Pjwvc3ZnPg==" alt="El Show de Youpuro"/><i class="glare"></i><span class="latest-play">▶</span><span class="addb" role="button" aria-label="Mi lista"></span><span class="bd">NUEVO</span><span class="dt">14 DIC</span></div><div class="latest-info"><div class="latest-name">El Show de Youpuro</div><div class="latest-meta"><span>Guenepon estreno</span><span>VIDEO</span></div><span class="latest-watch"><b>▶</b> VER AHORA</span></div></a><a class="latest-card" href="#v2" tabindex="-1" aria-hidden="true" draggable="false"><div class="latest-poster"><span class="ph">GUENEPON ORIGINAL</span><img class="latest-thumb" loading="eager" draggable="false" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHdpZHRoPSc2NDAnIGhlaWdodD0nNDAwJz48ZGVmcz48bGluZWFyR3JhZGllbnQgaWQ9J2cnIHgxPScwJyB5MT0nMCcgeDI9JzEnIHkyPScxJz48c3RvcCBvZmZzZXQ9JzAnIHN0b3AtY29sb3I9JyNjNmZmM2QnLz48c3RvcCBvZmZzZXQ9JzEnIHN0b3AtY29sb3I9JyMwYThmNWEnLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB3aWR0aD0nNjQwJyBoZWlnaHQ9JzQwMCcgZmlsbD0ndXJsKCNnKScvPjxjaXJjbGUgY3g9JzI2MCcgY3k9JzEyMCcgcj0nOTAnIGZpbGw9J3JnYmEoMjU1LDI1NSwyNTUsLjE0KScvPjxjaXJjbGUgY3g9JzUwMCcgY3k9JzMwMCcgcj0nMTMwJyBmaWxsPSdyZ2JhKDAsMCwwLC4xOCknLz48dGV4dCB4PSczMjAnIHk9JzIyNScgZm9udC1mYW1pbHk9J0NvdXJpZXIgTmV3LG1vbm9zcGFjZScgZm9udC1zaXplPSc1NCcgZm9udC13ZWlnaHQ9JzkwMCcgZmlsbD0nd2hpdGUnIHRleHQtYW5jaG9yPSdtaWRkbGUnPkVQIDAzPC90ZXh0Pjwvc3ZnPg==" alt="Silencio Premium"/><i class="glare"></i><span class="latest-play">▶</span><span class="addb" role="button" aria-label="Mi lista"></span><span class="dt">13 DIC</span></div><div class="latest-info"><div class="latest-name">Silencio Premium</div><div class="latest-meta"><span>Guenepon estreno</span><span>EN CURSO</span></div><span class="latest-watch"><b>▶</b> VER AHORA</span></div></a><a class="latest-card" href="#v3" tabindex="-1" aria-hidden="true" draggable="false"><div class="latest-poster"><span class="ph">GUENEPON ORIGINAL</span><img class="latest-thumb" loading="eager" draggable="false" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHdpZHRoPSc2NDAnIGhlaWdodD0nNDAwJz48ZGVmcz48bGluZWFyR3JhZGllbnQgaWQ9J2cnIHgxPScwJyB5MT0nMCcgeDI9JzEnIHkyPScxJz48c3RvcCBvZmZzZXQ9JzAnIHN0b3AtY29sb3I9JyNmZmIzMDAnLz48c3RvcCBvZmZzZXQ9JzEnIHN0b3AtY29sb3I9JyNmZjJlNWEnLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB3aWR0aD0nNjQwJyBoZWlnaHQ9JzQwMCcgZmlsbD0ndXJsKCNnKScvPjxjaXJjbGUgY3g9JzMzMCcgY3k9JzEyMCcgcj0nOTAnIGZpbGw9J3JnYmEoMjU1LDI1NSwyNTUsLjE0KScvPjxjaXJjbGUgY3g9JzUwMCcgY3k9JzMwMCcgcj0nMTMwJyBmaWxsPSdyZ2JhKDAsMCwwLC4xOCknLz48dGV4dCB4PSczMjAnIHk9JzIyNScgZm9udC1mYW1pbHk9J0NvdXJpZXIgTmV3LG1vbm9zcGFjZScgZm9udC1zaXplPSc1NCcgZm9udC13ZWlnaHQ9JzkwMCcgZmlsbD0nd2hpdGUnIHRleHQtYW5jaG9yPSdtaWRkbGUnPkVQIDA0PC90ZXh0Pjwvc3ZnPg==" alt="Guenepó City en Vivo"/><i class="glare"></i><span class="latest-play">▶</span><span class="addb" role="button" aria-label="Mi lista"></span><span class="dt">12 DIC</span></div><div class="latest-info"><div class="latest-name">Guenepó City en Vivo</div><div class="latest-meta"><span>Guenepon estreno</span><span>VIDEO</span></div><span class="latest-watch"><b>▶</b> VER AHORA</span></div></a><a class="latest-card" href="#v4" tabindex="-1" aria-hidden="true" draggable="false"><div class="latest-poster"><span class="ph">GUENEPON ORIGINAL</span><img class="latest-thumb" loading="eager" draggable="false" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHdpZHRoPSc2NDAnIGhlaWdodD0nNDAwJz48ZGVmcz48bGluZWFyR3JhZGllbnQgaWQ9J2cnIHgxPScwJyB5MT0nMCcgeDI9JzEnIHkyPScxJz48c3RvcCBvZmZzZXQ9JzAnIHN0b3AtY29sb3I9JyNiMjRiZmYnLz48c3RvcCBvZmZzZXQ9JzEnIHN0b3AtY29sb3I9JyNmZjJlOTMnLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB3aWR0aD0nNjQwJyBoZWlnaHQ9JzQwMCcgZmlsbD0ndXJsKCNnKScvPjxjaXJjbGUgY3g9JzQwMCcgY3k9JzEyMCcgcj0nOTAnIGZpbGw9J3JnYmEoMjU1LDI1NSwyNTUsLjE0KScvPjxjaXJjbGUgY3g9JzUwMCcgY3k9JzMwMCcgcj0nMTMwJyBmaWxsPSdyZ2JhKDAsMCwwLC4xOCknLz48dGV4dCB4PSczMjAnIHk9JzIyNScgZm9udC1mYW1pbHk9J0NvdXJpZXIgTmV3LG1vbm9zcGFjZScgZm9udC1zaXplPSc1NCcgZm9udC13ZWlnaHQ9JzkwMCcgZmlsbD0nd2hpdGUnIHRleHQtYW5jaG9yPSdtaWRkbGUnPkVQIDA1PC90ZXh0Pjwvc3ZnPg==" alt="YouFlexing: El Comercial"/><i class="glare"></i><span class="latest-play">▶</span><span class="addb" role="button" aria-label="Mi lista"></span><span class="dt">11 DIC</span></div><div class="latest-info"><div class="latest-name">YouFlexing: El Comercial</div><div class="latest-meta"><span>Guenepon estreno</span><span>VIDEO</span></div><span class="latest-watch"><b>▶</b> VER AHORA</span></div></a><a class="latest-card" href="#v5" tabindex="-1" aria-hidden="true" draggable="false"><div class="latest-poster"><span class="ph">GUENEPON ORIGINAL</span><img class="latest-thumb" loading="eager" draggable="false" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHdpZHRoPSc2NDAnIGhlaWdodD0nNDAwJz48ZGVmcz48bGluZWFyR3JhZGllbnQgaWQ9J2cnIHgxPScwJyB5MT0nMCcgeDI9JzEnIHkyPScxJz48c3RvcCBvZmZzZXQ9JzAnIHN0b3AtY29sb3I9JyMwMGZmYTYnLz48c3RvcCBvZmZzZXQ9JzEnIHN0b3AtY29sb3I9JyMwMDY2ZmYnLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB3aWR0aD0nNjQwJyBoZWlnaHQ9JzQwMCcgZmlsbD0ndXJsKCNnKScvPjxjaXJjbGUgY3g9JzQ3MCcgY3k9JzEyMCcgcj0nOTAnIGZpbGw9J3JnYmEoMjU1LDI1NSwyNTUsLjE0KScvPjxjaXJjbGUgY3g9JzUwMCcgY3k9JzMwMCcgcj0nMTMwJyBmaWxsPSdyZ2JhKDAsMCwwLC4xOCknLz48dGV4dCB4PSczMjAnIHk9JzIyNScgZm9udC1mYW1pbHk9J0NvdXJpZXIgTmV3LG1vbm9zcGFjZScgZm9udC1zaXplPSc1NCcgZm9udC13ZWlnaHQ9JzkwMCcgZmlsbD0nd2hpdGUnIHRleHQtYW5jaG9yPSdtaWRkbGUnPkVQIDA2PC90ZXh0Pjwvc3ZnPg==" alt="Party con Youpuro"/><i class="glare"></i><span class="latest-play">▶</span><span class="addb" role="button" aria-label="Mi lista"></span><span class="dt">10 DIC</span></div><div class="latest-info"><div class="latest-name">Party con Youpuro</div><div class="latest-meta"><span>Guenepon estreno</span><span>VIDEO</span></div><span class="latest-watch"><b>▶</b> VER AHORA</span></div></a></div></div>
<div class="latest-controls"><button class="latest-prev" type="button" aria-label="Video anterior">‹</button><div class="latest-dots"><button type="button" data-slide="0" aria-label="Mostrar video 1" aria-current="true"></button><button type="button" data-slide="1" aria-label="Mostrar video 2" ></button><button type="button" data-slide="2" aria-label="Mostrar video 3" ></button><button type="button" data-slide="3" aria-label="Mostrar video 4" ></button><button type="button" data-slide="4" aria-label="Mostrar video 5" ></button><button type="button" data-slide="5" aria-label="Mostrar video 6" ></button></div><button class="latest-next" type="button" aria-label="Video siguiente">›</button></div><div class="latest-prog" aria-hidden="true"><i></i></div></section>
<p class="vz-note">Datos de ejemplo. Los clics en las tarjetas activas no navegan (enlaces de prueba).</p>
<script>
(function(){
var d=document,SLOW=false,REG={};
function badThumb(poster,img){
      if(!poster||poster.getAttribute('data-bad'))return;
      poster.setAttribute('data-bad','1');
      if(img&&img.parentNode)img.parentNode.removeChild(img);
      poster.classList.add('thumb-missing');
      var src=poster.getAttribute('data-s');
      if(src&&!SLOW&&(+poster.getAttribute('data-n')||0)<3&&!poster.querySelector('.pv')){
        var f=d.createElement('iframe');f.className='pv';f.tabIndex=-1;f.setAttribute('scrolling','no');f.setAttribute('title','');f.setAttribute('loading','lazy');
        f.src=src;poster.insertBefore(f,poster.firstChild);poster.classList.add('has-pv');
      }
    }
    function fixLatestThumbs(root){
      var im=root.querySelectorAll('.latest-poster'),dbg=/bkdebug/.test(location.search);
      for(var i=0;i<im.length;i++)(function(po,n){
        var img=po.querySelector('img.latest-thumb');po.setAttribute('data-n',n);
        if(dbg){var v=REG[(po.parentNode.getAttribute('href')||'')]||{};var x=d.createElement('div');x.className='latest-dbg';x.textContent='img: '+(v.i||'(vacío)')+' | player: '+(v.s||'(vacío)');po.appendChild(x)}
        if(!img){badThumb(po,null);return}
        var done=false;
        function ok(){return img.complete&&img.naturalWidth>120}
        function chk(){if(done)return;if(img.naturalWidth&&img.naturalWidth<=120){done=true;badThumb(po,img)}else if(ok())done=true}
        if(img.complete){if(img.naturalWidth===0&&!img.dataset.fallback){done=true;badThumb(po,img)}else chk()}
        img.addEventListener('load',chk);
        img.addEventListener('error',function(){setTimeout(function(){if(!done&&(img.style.display=='none'||(!img.dataset.fallback&&img.naturalWidth===0))){done=true;badThumb(po,img)}},80)});
        setTimeout(function(){if(!done&&!ok()){done=true;badThumb(po,img)}},4500);
      })(im[i],i);
    }
    function initLatestCarousel(){
      var root=d.querySelector('.row-latest');if(!root)return;
      fixLatestThumbs(root);
      var stage=root.querySelector('.lc-stage'),track=root.querySelector('.lc-track');
      var cards=[].slice.call(root.querySelectorAll('.latest-card'));
      if(!stage||!track||!cards.length)return;
      root.classList.add('lc-js');
      var N=cards.length,VIS=3,IV=5200;
      var dots=[].slice.call(root.querySelectorAll('.latest-dots button'));
      var prev=root.querySelector('.latest-prev'),next=root.querySelector('.latest-next');
      var counter=root.querySelector('.latest-count b'),prog=root.querySelector('.latest-prog');
      var bgs=[].slice.call(root.querySelectorAll('.lc-bg i')),bgi=0;
      var reduce=false;try{reduce=window.matchMedia('(prefers-reduced-motion: reduce)').matches}catch(e){}
      var calm=reduce||/(^|\s)lite(\s|$)/.test(d.documentElement.className);
      var pos=0,target=0,from=0,t0=0,dur=0,raf=0,W=300,idx=-1;
      var tx=0,ty=0,tiltX=0,tiltY=0;
      var down=false,dragging=false,suppress=false,sx=0,spos=0,lx=0,lt=0,vel=0;
      var timer=null,paused=false,visible=false,started=false;
      stage.style.setProperty('--iv',IV+'ms');if(prog)prog.style.setProperty('--iv',IV+'ms');
      function mod(n){return((n%N)+N)%N}
      function two(n){return n<10?'0'+n:''+n}
      function ease(t){var c1=.75,c3=c1+1;return 1+c3*Math.pow(t-1,3)+c1*Math.pow(t-1,2)}
      function measure(){
        W=cards[0].offsetWidth||300;
        var h=cards[0].offsetHeight||360;
        stage.style.setProperty('--ch',h+'px');
        stage.style.height=(h+34+110)+'px';
      }
      function setBg(card){
        if(!bgs.length||calm)return;
        var im=card.querySelector('img'),src=im&&(im.currentSrc||im.src);if(!src)return;
        var nx=bgs[bgi^1];nx.style.backgroundImage='url("'+src+'")';
        bgs[bgi].classList.remove('on');nx.classList.add('on');bgi^=1;
      }
      function activate(cp){
        idx=cp;
        cards.forEach(function(c,i){
          var on=i===cp;
          c.classList.toggle('is-active',on);
          c.setAttribute('aria-hidden',on?'false':'true');
          c.tabIndex=on?0:-1;
        });
        dots.forEach(function(dt,i){dt.setAttribute('aria-current',i===cp?'true':'false')});
        if(counter)counter.textContent=two(cp+1);
        setBg(cards[cp]);
        for(var k=1;k<=2;k++){[cards[mod(cp+k)],cards[mod(cp-k)]].forEach(function(c){var im=c.querySelector('img');if(im&&im.loading==='lazy')im.loading='eager'})}
        var a=cards[cp];a.style.setProperty('--px','0px');a.style.setProperty('--py','0px');
      }
      function place(){
        var cp=mod(Math.round(pos));
        if(cp!==idx)activate(cp);
        for(var i=0;i<N;i++){
          var c=cards[i],o=i-pos;o-=N*Math.round(o/N);
          var a=Math.abs(o);
          if(a>VIS){if(!c._h){c.style.display='none';c._h=1}continue}
          if(c._h){c.style.display='';c._h=0}
          var s=o<0?-1:1,m=a<1?a:1,e=a>1?a-1:0,k=1-m;
          var x=s*(m*W*.76+e*W*.30);
          var z=-(m*230+e*130)+k*80;
          var ry=-s*(m*56+e*5)+tiltY*k;
          var rx=tiltX*k;
          var sc=1-m*.07-e*.05;
          var op=a<2.2?1:Math.max(0,1-(a-2.2)/.8);
          c.style.transform='translate3d('+x.toFixed(1)+'px,0,'+z.toFixed(1)+'px) rotateX('+rx.toFixed(2)+'deg) rotateY('+ry.toFixed(2)+'deg) scale('+sc.toFixed(3)+')';
          c.style.opacity=op.toFixed(3);
          c.style.zIndex=100-Math.round(a*10);
          c.style.setProperty('--dim',Math.min(.78,m*.6+e*.12).toFixed(3));
        }
      }
      function tick(now){
        raf=0;var busy=false;
        if(!dragging&&pos!==target){
          var t=dur>0?Math.min(1,(now-t0)/dur):1;
          if(t>=1)pos=target;else{pos=from+(target-from)*ease(t);busy=true}
        }
        tiltX+=(tx-tiltX)*.12;tiltY+=(ty-tiltY)*.12;
        if(Math.abs(tx-tiltX)>.02||Math.abs(ty-tiltY)>.02)busy=true;else{tiltX=tx;tiltY=ty}
        place();
        if(busy||dragging)raf=requestAnimationFrame(tick);
      }
      function loop(){if(!raf)raf=requestAnimationFrame(tick)}
      function go(n){
        target=n;from=pos;t0=performance.now();
        dur=calm?0:Math.min(1500,850+Math.abs(n-pos)*160);
        loop();
      }
      function nearest(i){var o=i-pos;o-=N*Math.round(o/N);return Math.round(pos)+Math.round(o)}
      function stop(){if(timer){clearInterval(timer);timer=null}if(prog){prog.classList.add('hold')}}
      function start(){
        stop();
        if(calm||N<2||document.hidden||paused||!visible||down)return;
        timer=setInterval(function(){go(Math.round(target)+1)},IV);
        if(prog){prog.classList.remove('run','hold');void prog.offsetWidth;prog.classList.add('run')}
      }
      function move(n){go(n);start()}
      if(prev)prev.addEventListener('click',function(){move(Math.round(target)-1)});
      if(next)next.addEventListener('click',function(){move(Math.round(target)+1)});
      dots.forEach(function(dt,i){dt.addEventListener('click',function(){move(nearest(i))})});

      /* arrastre / swipe con inercia */
      stage.addEventListener('pointerdown',function(e){
        if(e.button>0)return;
        down=true;dragging=false;suppress=false;sx=lx=e.clientX;lt=performance.now();vel=0;
        target=from=pos;spos=pos;stop();
      });
      stage.addEventListener('pointermove',function(e){
        if(down){
          var dx=e.clientX-sx;
          if(!dragging&&Math.abs(dx)>7){dragging=true;suppress=true;stage.classList.add('drag');try{stage.setPointerCapture(e.pointerId)}catch(_){}}
          if(dragging){
            var now=performance.now(),dt=Math.max(1,now-lt);
            vel=.8*vel+.2*((lx-e.clientX)/(W*.62))/dt*1000;lx=e.clientX;lt=now;
            pos=spos-dx/(W*.62);tx=ty=0;loop();
          }
          return;
        }
        if(calm||e.pointerType!=='mouse')return;
        var r=stage.getBoundingClientRect(),nx=(e.clientX-r.left)/r.width-.5,ny=(e.clientY-r.top)/r.height-.5;
        tx=-ny*9;ty=nx*12;
        var a=cards[mod(Math.round(pos))];
        a.style.setProperty('--px',(-nx*14).toFixed(1)+'px');a.style.setProperty('--py',(-ny*10).toFixed(1)+'px');
        var ar=a.getBoundingClientRect();
        a.style.setProperty('--gx',Math.max(0,Math.min(100,(e.clientX-ar.left)/ar.width*100)).toFixed(0)+'%');
        a.style.setProperty('--gy',Math.max(0,Math.min(100,(e.clientY-ar.top)/ar.height*100)).toFixed(0)+'%');
        loop();
      });
      function release(){
        if(!down)return;down=false;
        if(dragging){
          dragging=false;stage.classList.remove('drag');
          var n=Math.round(pos+Math.max(-2,Math.min(2,vel*.28)));
          go(n);
          setTimeout(function(){suppress=false},60);
        }
        start();
      }
      stage.addEventListener('pointerup',release);
      stage.addEventListener('pointercancel',function(){suppress=false;release()});
      stage.addEventListener('pointerleave',function(e){
        if(e.pointerType==='mouse'&&!down){tx=ty=0;var a=cards[mod(Math.round(pos))];a.style.setProperty('--px','0px');a.style.setProperty('--py','0px');loop()}
      });
      stage.addEventListener('dragstart',function(e){e.preventDefault()});
      stage.addEventListener('click',function(e){
        if(suppress){e.preventDefault();e.stopPropagation();suppress=false;return}
        var t=e.target;if(!t||!t.closest||t.closest('.addb'))return;
        var c=t.closest('.latest-card');if(!c)return;
        var i=cards.indexOf(c);
        if(i>-1&&i!==mod(Math.round(pos))){e.preventDefault();move(nearest(i))}
      },true);
      stage.addEventListener('keydown',function(e){
        if(e.key==='ArrowRight'){e.preventDefault();move(Math.round(target)+1)}
        else if(e.key==='ArrowLeft'){e.preventDefault();move(Math.round(target)-1)}
      });
      root.addEventListener('mouseenter',function(){paused=true;stop()});
      root.addEventListener('mouseleave',function(){paused=false;start()});
      root.addEventListener('focusin',function(){paused=true;stop()});
      root.addEventListener('focusout',function(){paused=false;start()});
      document.addEventListener('visibilitychange',function(){if(document.hidden)stop();else start()});
      window.addEventListener('resize',function(){measure();place()});

      /* arranque: medir, pintar y entrada cinematográfica al ver la sección */
      measure();place();
      var imgs=[].slice.call(root.querySelectorAll('.latest-thumb'));
      imgs.slice(0,3).forEach(function(im){if(!im.complete)im.addEventListener('load',function(){measure();place();if(cards[idx]&&cards[idx].contains(im))setBg(cards[idx])})});
      function reveal(){
        if(started)return;started=true;visible=true;
        root.classList.add('lc-ready');
        measure();
        if(!calm){pos=from=-1.9;target=0;t0=performance.now();dur=1900;loop()}
        else place();
        start();
      }
      if('IntersectionObserver' in window){
        var io=new IntersectionObserver(function(es){
          es.forEach(function(en){
            visible=en.isIntersecting;
            if(visible){if(!started)reveal();else start()}else stop();
          });
        },{threshold:.2});
        io.observe(stage);
      }else reveal();
    }

d.addEventListener('click',function(e){var a=e.target.closest&&e.target.closest('a.latest-card');if(a)e.preventDefault()});
initLatestCarousel();
})();
</script>
</body></html>
