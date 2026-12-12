# LaLumbre
<!DOCTYPE html>
<html lang="es-MX">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>La Lumbre · Cocina mexicana a la leña (demo)</title>
<meta name="description" content="Cocina mexicana a la leña. Reserva tu mesa o pide para llevar por WhatsApp.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght,SOFT@0,9..144,300..800,0..100;1,9..144,300..800,0..100&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
@property --mesh-angle { syntax: "<angle>"; inherits: false; initial-value: 0deg; }
:root{
  --bg:#0E0B09; --bg-2:#15110E; --bg-3:#1E1813;
  --cream:#F2EBDA; --cream-2:#DDD2BC; --cream-3:#8B7E68;
  --accent:#D2582A; --accent-2:#B04419; --gold:#C49A5B;
  --line:rgba(242,235,218,.12);
  --wa:#25D366;
  --serif:"Fraunces", Georgia, serif; --sans:"Inter", system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
  --wrap:min(1180px, 92vw);
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--cream);font-family:var(--sans);font-size:17px;line-height:1.6;-webkit-font-smoothing:antialiased;overflow-x:hidden}
img{max-width:100%;display:block}
a{color:inherit;text-decoration:none}
.wrap{width:var(--wrap);margin-inline:auto}
em{font-style:italic;font-variation-settings:"SOFT" 100;color:var(--gold)}
.kicker{font-size:.78rem;letter-spacing:.22em;text-transform:uppercase;color:var(--cream-3)}
.h2{font-family:var(--serif);font-weight:400;font-size:clamp(2.2rem,5vw,3.8rem);line-height:1.05;letter-spacing:-.01em;margin:.4em 0 .5em}
.lead{color:var(--cream-2);max-width:56ch}
section{padding:clamp(80px,12vw,140px) 0;position:relative}

/* Demo ribbon */
.demo-bar{position:fixed;top:0;left:0;right:0;z-index:60;background:var(--gold);color:#1a120b;font-size:.78rem;font-weight:600;text-align:center;padding:6px 12px}

/* Nav */
.nav{position:fixed;top:30px;left:0;right:0;z-index:50;transition:background .3s,backdrop-filter .3s}
.nav.scrolled{background:rgba(14,11,9,.82);backdrop-filter:blur(10px);border-bottom:1px solid var(--line)}
.nav-in{display:flex;align-items:center;justify-content:space-between;height:68px}
.logo{font-family:var(--serif);font-size:1.45rem;letter-spacing:.01em}
.logo span{color:var(--accent)}
.nav-links{display:flex;gap:28px;font-size:.92rem;color:var(--cream-2)}
.nav-links a:hover{color:var(--cream)}
.btn{display:inline-flex;align-items:center;gap:10px;padding:14px 24px;border-radius:999px;font-weight:600;font-size:.95rem;border:1px solid transparent;cursor:pointer;transition:transform .2s,background .2s,border-color .2s;font-family:var(--sans)}
.btn:hover{transform:translateY(-2px)}
.btn-primary{background:var(--accent);color:#fff}
.btn-primary:hover{background:var(--accent-2)}
.btn-ghost{border-color:var(--line);color:var(--cream)}
.btn-ghost:hover{border-color:var(--cream-3)}
.btn-wa{background:var(--wa);color:#0b2414}
.btn svg{width:18px;height:18px}
.nav .btn{padding:10px 18px;font-size:.88rem}
@media (max-width:860px){.nav-links{display:none}}

/* Hero */
.hero{min-height:100svh;display:grid;place-items:center;text-align:center;overflow:hidden;padding-top:140px}
.hero-mesh{position:absolute;inset:-20%;background:
  radial-gradient(40% 35% at 30% 40%, rgba(210,88,42,.55), transparent 70%),
  radial-gradient(35% 30% at 70% 60%, rgba(196,154,91,.35), transparent 70%),
  conic-gradient(from var(--mesh-angle) at 50% 50%, #2a140b, #0E0B09, #3a1a0c, #0E0B09, #2a140b);
  filter:blur(70px);animation:mesh 22s linear infinite;opacity:.9}
@keyframes mesh{to{--mesh-angle:360deg}}
.hero-grain{position:absolute;inset:0;opacity:.09;pointer-events:none;background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E")}
.hero-in{position:relative;z-index:2;padding:0 4vw}
.hero-meta{display:inline-flex;align-items:center;gap:10px;font-size:.85rem;color:var(--cream-2);border:1px solid var(--line);border-radius:999px;padding:6px 14px;background:rgba(14,11,9,.35)}
.dot{width:8px;height:8px;border-radius:50%;background:var(--cream-3)}
.dot.open{background:#5BD27A;box-shadow:0 0 0 4px rgba(91,210,122,.18)}
.hero-glyph{display:block;font-family:var(--serif);font-style:italic;font-variation-settings:"SOFT" 100;color:var(--gold);font-size:1.15rem;letter-spacing:.35em;margin:30px 0 14px}
.hero-title{font-family:var(--serif);font-weight:350;font-size:clamp(3rem,9vw,7.4rem);line-height:.95;letter-spacing:-.02em}
.hero-title span{display:block}
.hero-sub{color:var(--cream-2);max-width:44ch;margin:26px auto 36px;font-size:1.08rem}
.hero-actions{display:flex;gap:14px;justify-content:center;flex-wrap:wrap}
.scroll-hint{position:absolute;bottom:28px;left:50%;transform:translateX(-50%);z-index:2;font-size:.72rem;letter-spacing:.3em;color:var(--cream-3);text-transform:uppercase}

/* Placeholder photo */
.ph{position:relative;border-radius:18px;overflow:hidden;background:
  radial-gradient(60% 60% at 30% 30%, rgba(210,88,42,.35), transparent 70%),
  radial-gradient(50% 50% at 75% 75%, rgba(196,154,91,.28), transparent 70%), var(--bg-3);
  border:1px solid var(--line);display:grid;place-items:center}
.ph::after{content:attr(data-label);position:absolute;bottom:14px;left:16px;font-size:.72rem;letter-spacing:.18em;text-transform:uppercase;color:var(--cream-3)}
.ph svg{width:56px;height:56px;opacity:.35}

/* Nosotros */
.about-grid{display:grid;grid-template-columns:1.1fr 1fr;gap:clamp(30px,6vw,80px);align-items:center}
.about-grid .ph{aspect-ratio:4/5}
.pillars{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;margin-top:40px}
.pillar{border-top:1px solid var(--line);padding-top:18px}
.pillar b{display:block;font-family:var(--serif);font-weight:500;font-size:1.25rem;margin-bottom:6px}
.pillar p{color:var(--cream-3);font-size:.92rem}
@media (max-width:860px){.about-grid{grid-template-columns:1fr}.pillars{grid-template-columns:1fr}}

/* Menú */
.menu{background:var(--bg-2)}
.menu-head{display:flex;justify-content:space-between;align-items:end;gap:30px;flex-wrap:wrap}
.tabs{display:flex;gap:8px;flex-wrap:wrap;margin:36px 0 30px}
.tab{background:none;border:1px solid var(--line);color:var(--cream-2);padding:10px 18px;border-radius:999px;font:500 .9rem var(--sans);cursor:pointer;transition:.2s}
.tab[aria-selected="true"]{background:var(--cream);color:var(--bg);border-color:var(--cream)}
.dishes{display:grid;grid-template-columns:1fr 1fr;gap:0 60px}
.dish{display:grid;grid-template-columns:1fr auto;gap:4px 20px;padding:22px 0;border-bottom:1px solid var(--line)}
.dish h3{font-family:var(--serif);font-weight:450;font-size:1.3rem}
.dish .price{font-family:var(--serif);color:var(--gold);font-size:1.2rem}
.dish p{color:var(--cream-3);font-size:.92rem;grid-column:1/-1}
.dish .tag{font-size:.7rem;letter-spacing:.12em;text-transform:uppercase;color:var(--accent);margin-left:8px;vertical-align:middle}
.menu-cta{margin-top:40px;display:flex;gap:14px;flex-wrap:wrap}
@media (max-width:860px){.dishes{grid-template-columns:1fr}}

/* Experiencias */
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:22px;margin-top:40px}
.card{background:var(--bg-3);border:1px solid var(--line);border-radius:20px;overflow:hidden;transform-style:preserve-3d;transition:transform .25s ease;position:relative}
.card .ph{aspect-ratio:16/11;border-radius:0;border:0;border-bottom:1px solid var(--line)}
.card-body{padding:24px}
.card h3{font-family:var(--serif);font-weight:450;font-size:1.45rem;margin-bottom:8px}
.card p{color:var(--cream-3);font-size:.94rem;margin-bottom:18px}
.card a{color:var(--gold);font-weight:600;font-size:.92rem}
.card .halo{position:absolute;inset:0;pointer-events:none;opacity:0;transition:opacity .3s;background:radial-gradient(300px circle at var(--mx,50%) var(--my,50%), rgba(196,154,91,.14), transparent 60%)}
.card:hover .halo{opacity:1}
@media (max-width:860px){.cards{grid-template-columns:1fr}}

/* Reservar */
.reserve{background:var(--bg-2)}
.reserve-grid{display:grid;grid-template-columns:1fr 1.1fr;gap:clamp(30px,6vw,80px);align-items:start}
.form{background:var(--bg-3);border:1px solid var(--line);border-radius:22px;padding:clamp(22px,4vw,40px);display:grid;grid-template-columns:1fr 1fr;gap:16px}
.field{display:flex;flex-direction:column;gap:6px}
.field.full{grid-column:1/-1}
.field label{font-size:.78rem;letter-spacing:.12em;text-transform:uppercase;color:var(--cream-3)}
.field input,.field select,.field textarea{background:var(--bg);border:1px solid var(--line);color:var(--cream);border-radius:12px;padding:13px 14px;font:400 1rem var(--sans);outline:none;transition:border-color .2s}
.field input:focus,.field select:focus,.field textarea:focus{border-color:var(--gold)}
.field textarea{resize:vertical;min-height:80px}
.form .btn{grid-column:1/-1;justify-content:center;padding:16px}
.form-note{grid-column:1/-1;font-size:.82rem;color:var(--cream-3);text-align:center}
.perks{list-style:none;margin-top:30px;display:grid;gap:14px}
.perks li{display:flex;gap:12px;color:var(--cream-2)}
.perks li::before{content:"";flex:none;width:8px;height:8px;margin-top:9px;border-radius:50%;background:var(--accent)}
@media (max-width:860px){.reserve-grid{grid-template-columns:1fr}.form{grid-template-columns:1fr}}

/* Ubicación */
.visit-grid{display:grid;grid-template-columns:1.2fr 1fr;gap:clamp(30px,5vw,60px);margin-top:40px}
.map{aspect-ratio:16/11}
.hours{list-style:none}
.hours li{display:flex;justify-content:space-between;padding:14px 0;border-bottom:1px solid var(--line);color:var(--cream-2)}
.hours li.today{color:var(--cream);font-weight:600}
.hours li.today span:first-child::after{content:" · hoy";color:var(--accent);font-weight:500}
.info{margin-top:28px;display:grid;gap:8px;color:var(--cream-2)}
.info b{color:var(--cream);font-weight:600}
@media (max-width:860px){.visit-grid{grid-template-columns:1fr}}

/* Footer */
footer{border-top:1px solid var(--line);padding:40px 0 110px;color:var(--cream-3);font-size:.86rem}
.foot{display:flex;justify-content:space-between;gap:20px;flex-wrap:wrap}

/* WhatsApp flotante */
.wa-float{position:fixed;right:20px;bottom:20px;z-index:55;width:60px;height:60px;border-radius:50%;background:var(--wa);display:grid;place-items:center;box-shadow:0 10px 30px rgba(0,0,0,.4);transition:transform .2s}
.wa-float:hover{transform:scale(1.08)}
.wa-float svg{width:32px;height:32px;fill:#fff}
.wa-float::before{content:"";position:absolute;inset:0;border-radius:50%;background:var(--wa);animation:pulse 2.4s ease-out infinite;z-index:-1}
@keyframes pulse{from{transform:scale(1);opacity:.6}to{transform:scale(1.7);opacity:0}}

/* Aviso demo (toast) */
.toast{position:fixed;left:50%;bottom:24px;transform:translate(-50%,140%);z-index:70;background:var(--cream);color:var(--bg);border-radius:16px;padding:18px 20px;max-width:min(520px,92vw);box-shadow:0 20px 50px rgba(0,0,0,.5);transition:transform .35s ease;font-size:.92rem}
.toast.show{transform:translate(-50%,0)}
.toast b{display:block;margin-bottom:6px}
.toast pre{white-space:pre-wrap;font:500 .86rem var(--sans);background:rgba(14,11,9,.07);border-radius:10px;padding:10px 12px;margin-top:8px}
.toast button{position:absolute;top:8px;right:12px;background:none;border:0;font-size:1.3rem;cursor:pointer;color:var(--bg)}

/* Reveal */
.reveal{opacity:0;transform:translateY(26px);transition:opacity .9s ease,transform .9s ease}
.reveal.in{opacity:1;transform:none}
@media (prefers-reduced-motion: reduce){
  .hero-mesh,.wa-float::before{animation:none}
  .card{transition:none}
}
</style>
</head>
<body>

<div class="demo-bar">Sitio de demostración · Negocio, menú y datos ficticios</div>

<header class="nav" id="nav">
  <div class="wrap nav-in">
    <a href="#inicio" class="logo">La Lumbre<span>.</span></a>
    <nav class="nav-links">
      <a href="#nosotros">Nosotros</a>
      <a href="#menu">Menú</a>
      <a href="#experiencias">Eventos</a>
      <a href="#reservar">Reservar</a>
      <a href="#visitanos">Ubicación</a>
    </nav>
    <a href="#reservar" class="btn btn-primary">Reservar mesa</a>
  </div>
</header>

<main>
<!-- 1 · INICIO -->
<section class="hero" id="inicio">
  <div class="hero-mesh"></div>
  <div class="hero-grain"></div>
  <div class="hero-in">
    <div class="hero-meta"><span class="dot" id="openDot"></span><span id="openText">Colonia Centro · Cocina mexicana</span></div>
    <span class="hero-glyph">maíz · leña · fuego</span>
    <h1 class="hero-title">
      <span>Cocina mexicana</span>
      <span><em>a la leña</em>.</span>
    </h1>
    <p class="hero-sub">Tortillas hechas a mano, carnes al carbón de encino y las recetas de casa, servidas como en domingo familiar.</p>
    <div class="hero-actions">
      <a href="#" class="btn btn-wa" data-wa="Hola, quiero reservar una mesa en La Lumbre.">
        <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 2a10 10 0 0 0-8.6 15.1L2 22l5-1.3A10 10 0 1 0 12 2Zm5.3 14.1c-.2.6-1.3 1.2-1.8 1.2-.5.1-1 .1-3.3-.8-2.8-1.1-4.6-4-4.7-4.2-.1-.2-1.1-1.5-1.1-2.9s.7-2 1-2.3c.2-.3.5-.3.7-.3h.5c.2 0 .4 0 .6.5l.9 2.1c.1.2.1.4 0 .5l-.3.5-.4.4c-.1.1-.3.3-.1.6.2.3.8 1.3 1.7 2.1 1.2 1 2.1 1.3 2.4 1.5.3.1.5.1.6-.1l.9-1c.2-.3.4-.2.6-.1l2 1c.3.1.4.2.5.3.1.2.1.8-.2 1.4Z"/></svg>
        Reservar por WhatsApp
      </a>
      <a href="#menu" class="btn btn-ghost">Ver el menú</a>
    </div>
  </div>
  <div class="scroll-hint">Desliza</div>
</section>

<!-- 2 · NOSOTROS -->
<section id="nosotros">
  <div class="wrap about-grid">
    <div class="ph reveal" data-label="Foto · cocina y comal">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2"><rect x="3" y="5" width="18" height="14" rx="2"/><circle cx="9" cy="10" r="2"/><path d="m21 16-5-5-8 8"/></svg>
    </div>
    <div class="reveal">
      <span class="kicker">Nuestra historia</span>
      <h2 class="h2">Tres generaciones <em>alrededor del fogón</em>.</h2>
      <p class="lead">Empezamos con un comal y una mesa en el patio de la abuela. Hoy seguimos cocinando igual: con masa nixtamalizada todos los días, salsas molcajeteadas y fuego de leña de encino que le da a cada platillo su sabor ahumado.</p>
      <div class="pillars">
        <div class="pillar"><b>Maíz del día</b><p>Nixtamalizamos cada mañana para tortillas y sopes.</p></div>
        <div class="pillar"><b>Leña de encino</b><p>Asamos carnes y verduras directo al carbón.</p></div>
        <div class="pillar"><b>Recetas de casa</b><p>Moles y guisados como los hacía la familia.</p></div>
      </div>
    </div>
  </div>
</section>

<!-- 3 · MENÚ -->
<section class="menu" id="menu">
  <div class="wrap">
    <div class="menu-head reveal">
      <div>
        <span class="kicker">Menú</span>
        <h2 class="h2">Lo que sale <em>del fogón</em>.</h2>
      </div>
      <p class="lead">Precios en pesos, IVA incluido. Pregunta por el platillo del día.</p>
    </div>
    <div class="tabs reveal" role="tablist" id="tabs"></div>
    <div class="dishes" id="dishes"></div>
    <div class="menu-cta reveal">
      <a href="#" class="btn btn-wa" data-wa="Hola, quiero hacer un pedido para llevar en La Lumbre.">Pedir para llevar por WhatsApp</a>
    </div>
  </div>
</section>

<!-- 4 · EVENTOS / EXPERIENCIAS -->
<section id="experiencias">
  <div class="wrap">
    <div class="reveal">
      <span class="kicker">Más que una comida</span>
      <h2 class="h2">Celebra <em>con nosotros</em>.</h2>
    </div>
    <div class="cards">
      <article class="card reveal"><div class="halo"></div>
        <div class="ph" data-label="Foto · cumpleaños"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2"><rect x="3" y="5" width="18" height="14" rx="2"/><circle cx="9" cy="10" r="2"/><path d="m21 16-5-5-8 8"/></svg></div>
        <div class="card-body"><h3>Cumpleaños y aniversarios</h3><p>Apartamos tu mesa, decoramos y te consentimos con postre de la casa.</p><a href="#" data-wa="Hola, quiero información para celebrar un cumpleaños en La Lumbre.">Cotizar mi celebración →</a></div>
      </article>
      <article class="card reveal"><div class="halo"></div>
        <div class="ph" data-label="Foto · terraza"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2"><rect x="3" y="5" width="18" height="14" rx="2"/><circle cx="9" cy="10" r="2"/><path d="m21 16-5-5-8 8"/></svg></div>
        <div class="card-body"><h3>Comidas de empresa</h3><p>Menús por persona para grupos de 10 a 60 invitados, con factura.</p><a href="#" data-wa="Hola, quiero cotizar una comida de empresa en La Lumbre.">Pedir menú para grupos →</a></div>
      </article>
      <article class="card reveal"><div class="halo"></div>
        <div class="ph" data-label="Foto · taquiza"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2"><rect x="3" y="5" width="18" height="14" rx="2"/><circle cx="9" cy="10" r="2"/><path d="m21 16-5-5-8 8"/></svg></div>
        <div class="card-body"><h3>Taquiza a domicilio</h3><p>Llevamos el fogón a tu casa: guisados, tortillas al momento y salsas.</p><a href="#" data-wa="Hola, quiero cotizar una taquiza a domicilio.">Cotizar taquiza →</a></div>
      </article>
    </div>
  </div>
</section>

<!-- 5 · RESERVAR -->
<section class="reserve" id="reservar">
  <div class="wrap reserve-grid">
    <div class="reveal">
      <span class="kicker">Reservaciones</span>
      <h2 class="h2">Aparta tu mesa <em>en un minuto</em>.</h2>
      <p class="lead">Llena los datos y se abre WhatsApp con tu mensaje listo. Te confirmamos en minutos.</p>
      <ul class="perks">
        <li>Sin apps ni registros: solo WhatsApp.</li>
        <li>Mesas para grupos y terraza con calefactores.</li>
        <li>Tolerancia de 15 minutos en tu reservación.</li>
      </ul>
    </div>
    <form class="form reveal" id="reserveForm" novalidate>
      <div class="field"><label for="f-name">Nombre</label><input id="f-name" required placeholder="Tu nombre"></div>
      <div class="field"><label for="f-people">Personas</label>
        <select id="f-people"><option>2</option><option>3</option><option selected>4</option><option>5</option><option>6</option><option>7 a 10</option><option>Más de 10</option></select></div>
      <div class="field"><label for="f-date">Fecha</label><input id="f-date" type="date" required></div>
      <div class="field"><label for="f-time">Hora</label>
        <select id="f-time"></select></div>
      <div class="field full"><label for="f-notes">Comentarios (opcional)</label><textarea id="f-notes" placeholder="Cumpleaños, silla para bebé, terraza…"></textarea></div>
      <button class="btn btn-wa" type="submit">Enviar reservación por WhatsApp</button>
      <p class="form-note">Tus datos solo se usan para tu reservación.</p>
    </form>
  </div>
</section>

<!-- 6 · UBICACIÓN Y HORARIOS -->
<section id="visitanos">
  <div class="wrap">
    <div class="reveal">
      <span class="kicker">Visítanos</span>
      <h2 class="h2">Te esperamos <em>en el Centro</em>.</h2>
    </div>
    <div class="visit-grid">
      <div class="ph map reveal" data-label="Mapa de Google · se inserta con la dirección real">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2"><path d="M12 21s-7-6.2-7-11a7 7 0 0 1 14 0c0 4.8-7 11-7 11Z"/><circle cx="12" cy="10" r="2.5"/></svg>
      </div>
      <div class="reveal">
        <ul class="hours" id="hours"></ul>
        <div class="info">
          <div><b>Dirección:</b> Calle Hidalgo 123, Col. Centro (ejemplo)</div>
          <div><b>Teléfono:</b> (000) 000 0000 (ejemplo)</div>
          <div><b>Estacionamiento:</b> convenio en la esquina</div>
        </div>
        <div class="hero-actions" style="justify-content:flex-start;margin-top:28px">
          <a href="#" class="btn btn-ghost" id="mapsBtn">Cómo llegar</a>
          <a href="#" class="btn btn-wa" data-wa="Hola, tengo una pregunta para La Lumbre.">Escríbenos</a>
        </div>
      </div>
    </div>
  </div>
</section>
</main>

<footer>
  <div class="wrap foot">
    <div><span class="logo" style="font-size:1.1rem">La Lumbre<span>.</span></span><br>Cocina mexicana a la leña</div>
    <div>Sitio de demostración · Todos los datos son de ejemplo.</div>
  </div>
</footer>

<a href="#" class="wa-float" aria-label="Escríbenos por WhatsApp" data-wa="Hola, vi su página y quiero más información.">
  <svg viewBox="0 0 24 24"><path d="M12 2a10 10 0 0 0-8.6 15.1L2 22l5-1.3A10 10 0 1 0 12 2Zm5.3 14.1c-.2.6-1.3 1.2-1.8 1.2-.5.1-1 .1-3.3-.8-2.8-1.1-4.6-4-4.7-4.2-.1-.2-1.1-1.5-1.1-2.9s.7-2 1-2.3c.2-.3.5-.3.7-.3h.5c.2 0 .4 0 .6.5l.9 2.1c.1.2.1.4 0 .5l-.3.5-.4.4c-.1.1-.3.3-.1.6.2.3.8 1.3 1.7 2.1 1.2 1 2.1 1.3 2.4 1.5.3.1.5.1.6-.1l.9-1c.2-.3.4-.2.6-.1l2 1c.3.1.4.2.5.3.1.2.1.8-.2 1.4Z"/></svg>
</a>

<div class="toast" id="toast" role="status"><button aria-label="Cerrar" id="toastClose">×</button><b>Modo demostración</b>En el sitio del cliente, este botón abre WhatsApp con este mensaje ya escrito:<pre id="toastMsg"></pre></div>

<script>
(function () {
  "use strict";

  /* ======= DATOS DEL NEGOCIO: cambia esto para cada cliente ======= */
  window.__BRAND__ = {
    name: "La Lumbre",
    // Número de WhatsApp con lada del país, sin espacios (México: 52 + 10 dígitos).
    // Mientras sea "DEMO", los botones muestran el mensaje en vez de abrir WhatsApp.
    whatsapp: "DEMO",
    mapsQuery: "Calle Hidalgo 123 Centro",
    // Horario: 0 = domingo … 6 = sábado. null = cerrado.
    hours: { 0:["09:00","18:00"], 1:null, 2:["13:00","22:00"], 3:["13:00","22:00"], 4:["13:00","22:00"], 5:["13:00","23:00"], 6:["09:00","23:00"] },
    menu: {
      "Entradas": [
        { n:"Sopes de la casa", p:95, d:"Masa recién hecha, frijol, chorizo de la región, crema y queso fresco." },
        { n:"Queso fundido al fogón", p:120, d:"Con chorizo o champiñones, tortillas de harina hechas a mano.", t:"Favorito" },
        { n:"Guacamole molcajeteado", p:110, d:"Aguacate, chile serrano, cebolla y chicharrón para acompañar." },
        { n:"Esquites tatemados", p:70, d:"Elote asado a la leña, mayonesa de chipotle y queso cotija." }
      ],
      "Platos fuertes": [
        { n:"Arrachera al carbón", p:290, d:"300 g, cebollitas, nopal asado, guacamole y frijoles charros.", t:"De la casa" },
        { n:"Mole de la abuela", p:220, d:"Pierna de pollo en mole poblano de 28 ingredientes, arroz rojo." },
        { n:"Tacos de costilla", p:185, d:"Orden de 4, tortilla de maíz azul, salsa de molcajete." },
        { n:"Pescado zarandeado", p:310, d:"Filete adobado y asado en varas, ensalada y tortillas." }
      ],
      "Bebidas": [
        { n:"Agua fresca del día", p:45, d:"Jamaica, horchata o la fruta de temporada. Jarra: $120." },
        { n:"Café de olla", p:40, d:"Con piloncillo y canela, en jarrito de barro." },
        { n:"Michelada de la casa", p:85, d:"Con salsas preparadas por nosotros y escarchado de chile." },
        { n:"Mezcal joven", p:95, d:"Espadín de Oaxaca, servido con naranja y sal de gusano." }
      ],
      "Postres": [
        { n:"Flan napolitano", p:70, d:"Receta familiar con cajeta de Celaya." },
        { n:"Churros con chocolate", p:85, d:"Recién hechos, con chocolate de metate caliente.", t:"Favorito" },
        { n:"Pastel de elote", p:75, d:"Tibio, con helado de vainilla." }
      ]
    }
  };

  var B = window.__BRAND__;
  var $ = function (s, c) { return (c || document).querySelector(s); };
  var $$ = function (s, c) { return Array.prototype.slice.call((c || document).querySelectorAll(s)); };
  var esc = function (s) { return String(s == null ? "" : s).replace(/[&<>"']/g, function (c) { return { "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[c]; }); };
  var safe = function (fn) { try { fn(); } catch (e) { if (window.console) console.warn(e); } };
  var reduced = window.matchMedia && matchMedia("(prefers-reduced-motion: reduce)").matches;
  var DAYS = ["Domingo","Lunes","Martes","Miércoles","Jueves","Viernes","Sábado"];

  /* WhatsApp */
  var toastTimer;
  function openWA(msg) {
    if (B.whatsapp && B.whatsapp !== "DEMO") {
      window.open("https://wa.me/" + B.whatsapp + "?text=" + encodeURIComponent(msg), "_blank", "noopener");
      return;
    }
    $("#toastMsg").textContent = msg;
    $("#toast").classList.add("show");
    clearTimeout(toastTimer);
    toastTimer = setTimeout(function () { $("#toast").classList.remove("show"); }, 7000);
  }
  safe(function () {
    document.addEventListener("click", function (e) {
      var a = e.target.closest && e.target.closest("[data-wa]");
      if (!a) return;
      e.preventDefault();
      openWA(a.getAttribute("data-wa"));
    });
    $("#toastClose").addEventListener("click", function () { $("#toast").classList.remove("show"); });
  });

  /* Nav al hacer scroll */
  safe(function () {
    var nav = $("#nav");
    var onScroll = function () { nav.classList.toggle("scrolled", window.scrollY > 40); };
    window.addEventListener("scroll", onScroll, { passive: true }); onScroll();
  });

  /* Abierto / cerrado ahora */
  function toMin(t) { var p = t.split(":"); return +p[0] * 60 + +p[1]; }
  safe(function () {
    var now = new Date(), h = B.hours[now.getDay()];
    var m = now.getHours() * 60 + now.getMinutes();
    var open = h && m >= toMin(h[0]) && m < toMin(h[1]);
    $("#openDot").classList.toggle("open", !!open);
    $("#openText").textContent = open ? "Abierto ahora · cerramos a las " + h[1] : "Cerrado ahora · Colonia Centro";
  });

  /* Horarios */
  safe(function () {
    var today = new Date().getDay(), order = [1,2,3,4,5,6,0];
    $("#hours").innerHTML = order.map(function (d) {
      var h = B.hours[d];
      return '<li class="' + (d === today ? "today" : "") + '"><span>' + DAYS[d] + "</span><span>" + (h ? h[0] + " – " + h[1] : "Cerrado") + "</span></li>";
    }).join("");
    $("#mapsBtn").href = "https://www.google.com/maps/search/?api=1&query=" + encodeURIComponent(B.mapsQuery);
    $("#mapsBtn").target = "_blank"; $("#mapsBtn").rel = "noopener";
  });

  /* Menú con pestañas */
  safe(function () {
    var cats = Object.keys(B.menu), tabs = $("#tabs"), box = $("#dishes");
    function render(cat) {
      $$(".tab", tabs).forEach(function (t) { t.setAttribute("aria-selected", t.dataset.cat === cat ? "true" : "false"); });
      box.innerHTML = B.menu[cat].map(function (d) {
        return '<div class="dish"><h3>' + esc(d.n) + (d.t ? '<span class="tag">' + esc(d.t) + "</span>" : "") +
          '</h3><span class="price">$' + d.p + "</span><p>" + esc(d.d) + "</p></div>";
      }).join("");
    }
    tabs.innerHTML = cats.map(function (c) { return '<button class="tab" role="tab" data-cat="' + esc(c) + '">' + esc(c) + "</button>"; }).join("");
    tabs.addEventListener("click", function (e) { var b = e.target.closest(".tab"); if (b) render(b.dataset.cat); });
    render(cats[0]);
  });

  /* Formulario de reservación → WhatsApp */
  safe(function () {
    var date = $("#f-date"), time = $("#f-time");
    var t = new Date(); t.setMinutes(t.getMinutes() - t.getTimezoneOffset());
    date.min = t.toISOString().slice(0, 10); date.value = date.min;
    function fillTimes() {
      var d = new Date(date.value + "T12:00"), h = B.hours[d.getDay()];
      if (!h) { time.innerHTML = "<option>Cerrado ese día</option>"; time.disabled = true; return; }
      time.disabled = false;
      var out = [];
      for (var m = toMin(h[0]); m <= toMin(h[1]) - 60; m += 30) {
        var hh = Math.floor(m / 60), mm = m % 60, h12 = ((hh + 11) % 12) + 1;
        out.push("<option>" + h12 + ":" + (mm ? "30" : "00") + (hh < 12 ? " am" : " pm") + "</option>");
      }
      time.innerHTML = out.join("");
    }
    date.addEventListener("change", fillTimes); fillTimes();

    $("#reserveForm").addEventListener("submit", function (e) {
      e.preventDefault();
      var name = $("#f-name").value.trim();
      if (!name) { $("#f-name").focus(); $("#f-name").style.borderColor = "var(--accent)"; return; }
      if (time.disabled) { date.focus(); return; }
      var d = new Date(date.value + "T12:00");
      var nice = DAYS[d.getDay()] + " " + d.getDate() + "/" + (d.getMonth() + 1);
      var msg = "Hola, quiero reservar en " + B.name + ":\n" +
        "• Nombre: " + name + "\n• Personas: " + $("#f-people").value +
        "\n• Día: " + nice + "\n• Hora: " + time.value +
        ($("#f-notes").value.trim() ? "\n• Comentarios: " + $("#f-notes").value.trim() : "");
      openWA(msg);
    });
  });

  /* Tilt + halo en tarjetas */
  safe(function () {
    if (reduced || !window.matchMedia("(hover: hover)").matches) return;
    $$(".card").forEach(function (c) {
      c.addEventListener("mousemove", function (e) {
        var r = c.getBoundingClientRect(), x = (e.clientX - r.left) / r.width, y = (e.clientY - r.top) / r.height;
        c.style.transform = "perspective(900px) rotateY(" + ((x - .5) * 10) + "deg) rotateX(" + ((.5 - y) * 10) + "deg)";
        c.style.setProperty("--mx", x * 100 + "%"); c.style.setProperty("--my", y * 100 + "%");
      });
      c.addEventListener("mouseleave", function () { c.style.transform = ""; });
    });
  });

  /* Aparición al hacer scroll (con red de seguridad) */
  safe(function () {
    var els = $$(".reveal");
    var showAll = function () { els.forEach(function (el) { el.classList.add("in"); }); };
    if (!("IntersectionObserver" in window)) return showAll();
    var io = new IntersectionObserver(function (entries) {
      entries.forEach(function (en) { if (en.isIntersecting) { en.target.classList.add("in"); io.unobserve(en.target); } });
    }, { threshold: 0.05 });
    els.forEach(function (el) { io.observe(el); });
    setTimeout(showAll, 4000);
  });
})();
</script>
</body>
</html>
