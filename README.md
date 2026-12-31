<!DOCTYPE html>
<html lang="kk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>GRAND MEDIA — Мереке Мұқан | Сценарий курсы</title>
<style>
:root{
  --gold:#f5b335; --gold2:#ffcf6b; --amber:#ff8a00;
  --bg:#0a0908; --bg2:#141210;
  --txt:#f4efe6; --muted:#a59c8d;
  --line:rgba(245,179,53,.28);
}
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--txt);font-family:'Segoe UI',system-ui,Arial,sans-serif;line-height:1.6;overflow-x:hidden}
body::before{content:"";position:fixed;inset:0;pointer-events:none;z-index:99;background:repeating-linear-gradient(0deg,rgba(255,255,255,.018) 0 1px,transparent 1px 3px);mix-blend-mode:overlay}
body::after{content:"";position:fixed;inset:0;pointer-events:none;z-index:98;background:radial-gradient(circle at 50% 35%,transparent 45%,rgba(0,0,0,.65) 100%)}

.film-side{position:fixed;top:0;bottom:0;width:46px;z-index:5;pointer-events:none;background:#0d0b08;border-left:1px solid rgba(245,179,53,.2);border-right:1px solid rgba(245,179,53,.2)}
.film-side.left{left:0}.film-side.right{right:0}
.film-side::before{content:"";position:absolute;inset:0;background:radial-gradient(circle,rgba(245,179,53,.85) 2.5px,transparent 3px) repeat-y;background-size:46px 28px;animation:holeMove 6s linear infinite}
@keyframes holeMove{to{background-position-y:28px}}

.wrap{max-width:1180px;margin:auto;padding:0 70px;position:relative;z-index:3}
section{padding:90px 0;position:relative;z-index:3}
.gold{background:linear-gradient(90deg,var(--gold),#ffe0a3);-webkit-background-clip:text;background-clip:text;color:transparent}
h1{font-size:clamp(38px,6.5vw,76px);line-height:1.02;font-weight:900;letter-spacing:-.02em}
h2{font-size:clamp(28px,4.5vw,48px);margin-bottom:16px;font-weight:900;letter-spacing:-.02em}
h3{font-size:21px;margin-bottom:8px}
p{color:#cfc6b6;font-size:17px}

/* HEADER */
header{position:fixed;top:0;left:0;right:0;z-index:60;background:rgba(8,7,6,.82);backdrop-filter:blur(14px);border-bottom:1px solid rgba(245,179,53,.2)}
.nav{height:76px;display:flex;align-items:center;justify-content:space-between}
.logo{display:flex;align-items:center;gap:10px;text-decoration:none;font-weight:900;letter-spacing:.14em;line-height:1.05}
.logo-text b{display:block;color:#fff;font-size:19px}
.logo-text span{display:block;color:var(--gold);font-size:12px;letter-spacing:.24em}
.nav-links{display:flex;gap:28px;align-items:center}
.nav-links a{color:#e9e1d2;text-decoration:none;font-size:14px;letter-spacing:.06em;text-transform:uppercase;transition:color .2s}
.nav-links a:hover{color:var(--gold)}
.nav .btn{padding:11px 22px;font-size:13px}

/* КНОПКИ */
.btn{display:inline-flex;align-items:center;gap:10px;background:linear-gradient(135deg,var(--gold),var(--amber));color:#1a1204;font-weight:900;padding:16px 34px;border-radius:100px;text-decoration:none;font-size:15px;box-shadow:0 12px 34px rgba(255,138,0,.35);transition:transform .2s, box-shadow .2s}
.btn:hover{transform:translateY(-3px) scale(1.02);box-shadow:0 18px 44px rgba(255,138,0,.5)}
.btn-ghost{display:inline-flex;align-items:center;gap:12px;color:#f4efe6;text-decoration:none;font-weight:800;font-size:15px}
.play{width:46px;height:46px;border:1.5px solid var(--gold);border-radius:50%;display:flex;align-items:center;justify-content:center;color:var(--gold);font-size:14px}

/* HERO */
.hero{min-height:100vh;display:flex;align-items:center;padding:130px 0 70px;overflow:hidden}
.hero-bg{position:absolute;inset:0;z-index:0;background:radial-gradient(circle at 70% 45%,rgba(255,150,0,.35),transparent 40%),radial-gradient(circle at 25% 20%,rgba(245,179,53,.14),transparent 45%),#090807}
.hero-spot{position:absolute;right:4%;top:50%;width:620px;height:620px;transform:translateY(-50%);z-index:1;pointer-events:none;background:conic-gradient(from 220deg,transparent 0 30%,rgba(255,180,60,.25) 42%,rgba(255,180,60,.05) 55%,transparent 70%);filter:blur(2px);border-radius:50%;animation:spin 24s linear infinite}
@keyframes spin{to{transform:translateY(-50%) rotate(360deg)}}
.hero-watermark{position:absolute;right:14%;top:8%;font-size:min(52vw,720px);font-weight:900;color:rgba(245,179,53,.07);line-height:1;z-index:0;pointer-events:none;font-family:Georgia,serif}
.hero-grid{display:grid;grid-template-columns:1.05fr .95fr;gap:40px;align-items:center;position:relative;z-index:3}
.badge{display:inline-flex;align-items:center;gap:8px;border:1px solid var(--line);color:var(--gold2);padding:8px 18px;border-radius:100px;font-size:12px;font-weight:800;letter-spacing:.12em;margin-bottom:26px;text-transform:uppercase}
.hero p.lead{margin-top:22px;font-size:18px;max-width:560px;color:#d8cfbf;border-left:2px solid var(--gold);padding-left:16px}
.hero-actions{display:flex;align-items:center;gap:26px;margin-top:34px;flex-wrap:wrap}
.stats{display:flex;gap:34px;margin-top:42px;flex-wrap:wrap}
.stat{display:flex;align-items:center;gap:10px}
.stat b{font-size:24px;color:var(--gold2);display:block;line-height:1}
.stat small{font-size:12px;color:var(--muted);letter-spacing:.06em}
.stat .ico{font-size:22px;opacity:.9}

/* КИНОЛЕНТА */
.film-strip{position:relative;background:#0d0b08;padding:30px 0;overflow:hidden;border-top:1px solid var(--line);border-bottom:1px solid var(--line)}
.film-strip::before,.film-strip::after{content:"";position:absolute;left:0;right:0;height:14px;background:radial-gradient(circle,rgba(245,179,53,.85) 3px,transparent 3.5px) repeat-x;background-size:28px 14px;z-index:2}
.film-strip::before{top:6px}.film-strip::after{bottom:6px}
.film-track{display:flex;gap:22px;width:max-content;animation:scroll 32s linear infinite}
.frame{width:175px;height:106px;border:2px solid rgba(245,179,53,.65);border-radius:4px;overflow:hidden;flex-shrink:0;background:#1a1408}
.frame img{width:100%;height:100%;object-fit:cover;filter:sepia(.2) contrast(1.08)}
@keyframes scroll{to{transform:translateX(-50%)}}

/* ФИЛЬМЫ */
.sec-head{display:flex;justify-content:space-between;align-items:flex-end;gap:20px;margin-bottom:30px;flex-wrap:wrap}
.sec-head .left small{color:var(--gold);letter-spacing:.22em;font-size:12px;font-weight:800;text-transform:uppercase}
.sec-head .left h2{margin:6px 0 0}
.sec-head a{color:var(--gold2);text-decoration:none;font-size:14px;font-weight:800;letter-spacing:.08em}
.films-row{display:grid;grid-template-columns:repeat(5,1fr);gap:16px}
.poster{position:relative;border-radius:10px;overflow:hidden;aspect-ratio:2/3;background:linear-gradient(160deg,#3a2410,#0a0807);border:1px solid rgba(245,179,53,.35);cursor:pointer;transition:transform .4s, box-shadow .4s}
.poster:hover{transform:translateY(-8px);box-shadow:0 26px 60px rgba(0,0,0,.75),0 0 0 1px var(--gold)}
.poster img{width:100%;height:100%;object-fit:cover;display:block;transition:transform .6s, filter .4s;filter:contrast(1.06) saturate(.95)}
.poster:hover img{transform:scale(1.07);filter:contrast(1.1) saturate(1.05)}
.poster .ov{position:absolute;inset:0;background:linear-gradient(transparent 45%,rgba(0,0,0,.92));z-index:2}
.poster .info{position:absolute;left:0;right:0;bottom:0;padding:14px;z-index:3}
.poster .info span{display:block;font-size:9px;letter-spacing:.18em;color:var(--gold);margin-bottom:4px}
.poster .info b{font-size:14px;font-weight:900;line-height:1.1;display:block}

/* ПРОГРАММА */
.month{display:flex;gap:26px;padding:30px 0;border-bottom:1px solid var(--line)}
.month:last-child{border-bottom:none}
.month .m{font-size:40px;font-weight:900;color:var(--gold);min-width:120px;line-height:1}
.month h3{color:#fff}

/* КАРТОЧКИ */
.grid{display:grid;gap:20px}
.g3{grid-template-columns:repeat(3,1fr)}
.g2{grid-template-columns:repeat(2,1fr)}
.card{background:linear-gradient(180deg,#14110d,#0b0a08);border:1px solid rgba(245,179,53,.22);border-radius:12px;padding:28px;transition:border-color .3s, transform .3s}
.card:hover{border-color:var(--gold);transform:translateY(-5px)}
.card h3{color:var(--gold2)}
.card .num{color:var(--gold);font-weight:900;letter-spacing:.2em;font-size:12px;display:block;margin-bottom:12px}

.highlight{border:1px solid var(--gold);border-radius:16px;padding:56px 40px;text-align:center;background:radial-gradient(circle at 50% 0%,rgba(255,170,40,.22),transparent 60%),linear-gradient(135deg,rgba(245,179,53,.1),rgba(255,94,0,.03))}
.highlight h2{color:var(--gold2)}

.check{list-style:none}
.check li{padding:11px 0 11px 34px;position:relative;color:#e9e1d3}
.check li::before{content:"✓";position:absolute;left:0;color:var(--gold);font-weight:900}

.speaker{display:grid;grid-template-columns:1fr 1.35fr;gap:50px;align-items:center}
.avatar{border:2px solid var(--gold);border-radius:16px;overflow:hidden;aspect-ratio:1;background:#111;box-shadow:0 0 70px rgba(245,179,53,.25)}
.avatar img{width:100%;height:100%;object-fit:cover;display:block}
.tags span{display:inline-block;border:1px solid rgba(245,179,53,.35);color:var(--gold2);padding:6px 14px;border-radius:100px;margin:4px;font-size:14px}

/* ЦЕНА + ОГРАНИЧЕНИЕ */
.price-wrap{position:relative;background:linear-gradient(180deg,#14110d,#0b0a08);border:1px solid rgba(245,179,53,.35);border-radius:16px;padding:46px}
.price-box{display:grid;grid-template-columns:1.2fr 1fr;gap:40px;align-items:center}
.price-old{font-size:22px;color:#ff5b5b;text-decoration:line-through;text-decoration-color:#ff2b2b;text-decoration-thickness:2px;margin-bottom:6px;font-weight:700}
.price{font-size:clamp(44px,6vw,62px);font-weight:900;color:var(--gold2);line-height:1}
.price small{display:block;font-size:15px;color:#cfc6b6;font-weight:400;margin-top:10px}
.limit{
  position:absolute;top:-16px;right:26px;
  background:linear-gradient(135deg,#ff2b2b,#ff7a00);
  color:#fff;font-weight:900;font-size:13px;letter-spacing:.08em;
  padding:8px 18px;border-radius:100px;
  box-shadow:0 8px 24px rgba(255,43,43,.45);
  animation:pulse 1.6s ease-in-out infinite;
}
@keyframes pulse{0%,100%{transform:scale(1)}50%{transform:scale(1.08)}}

.final{text-align:center;background:radial-gradient(circle,rgba(255,150,0,.22),transparent 60%),#0e0c0a;border-top:1px solid var(--line);border-bottom:1px solid var(--line)}
.final h2{font-size:clamp(30px,5vw,56px)}

footer{padding:48px 0;text-align:center;color:var(--muted);font-size:14px}
footer a{color:var(--gold);text-decoration:none}

.float-wa{position:fixed;right:24px;bottom:24px;z-index:999;width:62px;height:62px;border-radius:50%;background:#25D366;display:flex;align-items:center;justify-content:center;font-size:30px;text-decoration:none;box-shadow:0 12px 34px rgba(0,0,0,.6);transition:transform .2s}
.float-wa:hover{transform:scale(1.08)}

@media(max-width:980px){
  .wrap{padding:0 34px}
  .film-side{display:none}
  .hero-grid,.speaker,.price-box,.g3,.g2{grid-template-columns:1fr}
  .films-row{grid-template-columns:repeat(2,1fr)}
  .nav-links{display:none}
  .month{flex-direction:column;gap:10px}
  .month .m{min-width:0}
  .price-wrap{padding:32px 24px}
  .highlight{padding:40px 24px}
  .limit{right:16px;font-size:11px;padding:7px 14px}
}
</style>
</head>
<body>

<div class="film-side left"></div>
<div class="film-side right"></div>

<header>
  <div class="wrap nav">
    <a class="logo" href="#home">
      <div class="logo-text"><b>GRAND</b><span>MEDIA</span></div>
    </a>
    <nav class="nav-links">
      <a href="#home">Басты бет</a>
      <a href="#about">Курс туралы</a>
      <a href="#program">Бағдарлама</a>
      <a href="#works">Фильмдер</a>
      <a href="#contact">Контакт</a>
    </nav>
    <a class="btn" target="_blank" rel="noopener" href="https://wa.me/77076014595">Байланысу →</a>
  </div>
</header>

<section class="hero" id="home">
  <div class="hero-bg"></div>
  <div class="hero-watermark">G</div>
  <div class="hero-spot"></div>
  <div class="wrap hero-grid">
    <div>
      <span class="badge">🎥 СЦЕНАРИЙ КУРСЫ • ОФЛАЙН</span>
      <h1>Өз идеяңды<br><span class="gold">кино сценарийіне</span><br>айналдыр!</h1>
      <p class="lead">Мереке Мұқанның авторлық курсы — идеядан дайын сценарийге дейінгі толық жол.</p>
      <div class="hero-actions">
        <a class="btn" target="_blank" rel="noopener" href="https://wa.me/77076014595">КУРСҚА ҚАТЫСУ →</a>
        <a class="btn-ghost" href="#program"><span class="play">▶</span> Курсты көру <small style="color:var(--muted);font-weight:400">2 мин видео</small></a>
      </div>
      <div class="stats">
        <div class="stat"><span class="ico">🎬</span><div><b>120+</b><small>ОҚУШЫ</small></div></div>
        <div class="stat"><span class="ico">🎞️</span><div><b>10+</b><small>ТӘЖІРИБЕ ЖЫЛЫ</small></div></div>
        <div class="stat"><span class="ico">⭐</span><div><b>Практика</b><small>НАҚТЫ КЕЙІСТЕР</small></div></div>
      </div>
    </div>
    <div style="border:2px solid var(--gold);border-radius:16px;overflow:hidden;transform:rotate(2deg);box-shadow:0 0 70px rgba(245,179,53,.3)">
      <img src="https://i.ibb.co.com/1YjHmhss/IMG-20261229-WA0064.jpg" alt="Мереке Мұқан" style="width:100%;height:100%;object-fit:cover;display:block">
    </div>
  </div>
</section>

<div class="film-strip"><div class="film-track">
  <div class="frame"><img src="https://i.ibb.co.com/VYLZhfzp/IMG-20261229-WA0066.jpg"></div>
  <div class="frame"><img src="https://i.ibb.co.com/67sX10hb/IMG-20261229-WA0068.jpg"></div>
  <div class="frame"><img src="https://i.ibb.co.com/zWRLVjwF/IMG-20261229-WA0069.jpg"></div>
  <div class="frame"><img src="https://i.ibb.co.com/dwNPP5TG/IMG-20261229-WA0070.jpg"></div>
  <div class="frame"><img src="https://i.ibb.co.com/VYLZhfzp/IMG-20261229-WA0066.jpg"></div>
  <div class="frame"><img src="https://i.ibb.co.com/67sX10hb/IMG-20261229-WA0068.jpg"></div>
  <div class="frame"><img src="https://i.ibb.co.com/zWRLVjwF/IMG-20261229-WA0069.jpg"></div>
  <div class="frame"><img src="https://i.ibb.co.com/dwNPP5TG/IMG-20261229-WA0070.jpg"></div>
</div></div>

<section id="works">
  <div class="wrap">
    <div class="sec-head">
      <div class="left">
        <small>МЕНІҢ ФИЛЬМДЕРІМ</small>
        <h2>Менің қатысуыммен жасалған <span class="gold">фильмдер</span></h2>
      </div>
      <a href="#contact">БАРЛЫҒЫН КӨРУ →</a>
    </div>
    <div class="films-row">
      <div class="poster"><img src="https://i.ibb.co.com/VYLZhfzp/IMG-20261229-WA0066.jpg"><div class="ov"></div><div class="info"><span>GRAND MEDIA</span><b>Акимат қайда қарап отыр?</b></div></div>
      <div class="poster"><img src="https://i.ibb.co.com/67sX10hb/IMG-20261229-WA0068.jpg"><div class="ov"></div><div class="info"><span>КОМЕДИЯ</span><b>Мама + Папа</b></div></div>
      <div class="poster"><img src="https://i.ibb.co.com/zWRLVjwF/IMG-20261229-WA0069.jpg"><div class="ov"></div><div class="info"><span>КОМЕДИЯ</span><b>Операция Алтын адам</b></div></div>
      <div class="poster"><img src="https://i.ibb.co.com/dwNPP5TG/IMG-20261229-WA0070.jpg"><div class="ov"></div><div class="info"><span>ДРАМА • 2016</span><b>04:29</b></div></div>
      <div class="poster"><img src="https://i.ibb.co.com/1YjHmhss/IMG-20261229-WA0064.jpg"><div class="ov"></div><div class="info"><span>РЕЖИССЁР</span><b>Мереке Мұқан</b></div></div>
    </div>
  </div>
</section>

<section id="about">
  <div class="wrap">
    <span class="badge">БІР ИДЕЯ. ҮЛКЕН МҮМКІНДІК.</span>
    <h2>Тәжірибелі жазушы болудың <span class="gold">қажеті жоқ</span></h2>
    <p style="max-width:720px">Сценарий жазуды үйрену үшін міндетті түрде тәжірибелі жазушы болудың қажеті жоқ. Біздің алғашқы шәкірттеріміздің нәтижесі — нақты сценарийлік жобалар.</p>
    <div class="grid g3" style="margin-top:36px">
      <div class="card"><span class="num">01</span><h3>2 мультсериал</h3><p>Алғашқы шәкірттеріміздің сценарийі бойынша жазылды.</p></div>
      <div class="card"><span class="num">02</span><h3>1 толықметражды фильм</h3><p>Толыққанды сценарийлік жобаға айналды.</p></div>
      <div class="card"><span class="num">03</span><h3>Сенің идеяң</h3><p>Келесі қызықты оқиға сенің идеяңнан басталуы мүмкін!</p></div>
    </div>
  </div>
</section>

<section>
  <div class="wrap">
    <h2>Бұл курс <span class="gold">кімдерге арналған?</span></h2>
    <div class="grid g2" style="margin-top:30px">
      <div class="card"><h3>Сценарист болуды армандайтындарға</h3></div>
      <div class="card"><h3>Өз кино идеясын жүзеге асырғысы келетіндерге</h3></div>
      <div class="card"><h3>Сценарий жазуды нөлден үйренгісі келетіндерге</h3></div>
      <div class="card"><h3>Кино саласында жұмыс істегісі келетіндерге</h3></div>
      <div class="card"><h3>YouTube арнасына қызықты сценарийлер жазуды үйренгісі келетіндерге</h3></div>
      <div class="card"><h3>Шығармашылық қабілетін дамытқысы келетіндерге</h3></div>
    </div>
    <p style="margin-top:22px;color:var(--gold2);font-weight:900">Алдын ала тәжірибе қажет емес.</p>
  </div>
</section>

<section id="program">
  <div class="wrap">
    <h2>Біз не <span class="gold">үйретеміз?</span></h2>
    <div class="month"><div class="m">1-ай</div><div><h3>Идея және оқиға</h3><p>Кино идеясын табу, жанр таңдау, логлайн мен синопсис жазу, оқиғаның негізгі қақтығысын құру.</p></div></div>
    <div class="month"><div class="m">2-ай</div><div><h3>Кейіпкерлер</h3><p>Басты кейіпкер мен қарсылас бейнесін жасау, олардың мақсатын, мінезін, қорқынышын және өзгеру жолын анықтау.</p></div></div>
    <div class="month"><div class="m">3-ай</div><div><h3>Сценарий құрылымы</h3><p>Үш актілі құрылым, драматургиялық бұрылыстар, сахналар, диалогтар және сценарийді редакциялау.</p></div></div>
  </div>
</section>

<section>
  <div class="wrap">
    <div class="highlight">
      <h2>СЕН ЖАЛҒЫЗ ОҚЫМАЙСЫҢ.<br><span class="gold">БІР ФИЛЬМДІ БІРГЕ ЖАЗАСЫҢ!</span></h2>
      <p>Курс барысында барлық қатысушы Мереке Мұқанның жетекшілігімен бір команда болып толықметражды фильм сценарийін әзірлейді.</p>
    </div>
  </div>
</section>

<section>
  <div class="wrap">
    <h2>4-АЙ <span class="gold">ТЕГІН!</span></h2>
    <p style="margin-bottom:26px">Үш айлық оқудан кейін тағы бір ай тегін практикалық жұмыс күтіп тұр. Осы кезеңде:</p>
    <ul class="check">
      <li>Ортақ сценарийді толықтырамыз</li>
      <li>Қажетті түзетулер енгіземіз</li>
      <li>Сценарийдің толық нұсқасын аяқтаймыз</li>
      <li>Кинофондқа ұсынуға дайындаламыз</li>
      <li>Жобаны комиссия алдында қорғауға әзірленеміз</li>
    </ul>
    <p style="margin-top:20px;font-weight:900;color:var(--gold2)">Бұл кезең үшін қосымша ақы төлемейсің!</p>
    <p style="margin-top:10px;font-size:14px">Кинофондтың жобаны мақұлдауы немесе фильмнің түсірілімге алынуы кепілдендірілмейді.</p>
  </div>
</section>

<section>
  <div class="wrap speaker">
    <div class="avatar"><img src="https://i.ibb.co.com/1YjHmhss/IMG-20261229-WA0064.jpg" alt="Мереке Мұқан"></div>
    <div>
      <span class="badge">КУРС ЖЕТЕКШІСІ</span>
      <h2>МЕРЕКЕ МҰҚАН</h2>
      <p>Режиссер, сценарист және продюсер. Кино саласында 10 жылдан астам тәжірибесі бар. 2016 жылы «04:29» толықметражды фильмімен дебют жасаған.</p>
      <div class="tags" style="margin-top:16px">
        <span>04:29</span><span>Мама + Папа</span><span>50/50</span><span>Акимат қайда қарап отыр?</span><span>Операция Алтын адам</span>
      </div>
    </div>
  </div>
</section>

<section>
  <div class="wrap">
    <h2>Курс соңында <span class="gold">неге қол жеткізесің?</span></h2>
    <ul class="check" style="margin-top:26px;max-width:760px">
      <li>Сценарий жазудың негізгі қағидаларын меңгересің</li>
      <li>Идеяны толыққанды оқиғаға айналдыруды үйренесің</li>
      <li>Кейіпкерлер мен драматургиялық құрылым жасай аласың</li>
      <li>Сахна мен диалог жазу дағдыларын дамытасың</li>
      <li>Бір толықметражды фильм сценарийін әзірлеуге қатысасың</li>
      <li>Жобаны таныстыру және қорғау тәжірибесін аласың</li>
      <li>Сертификат иеленесің</li>
    </ul>
  </div>
</section>

<section id="price">
  <div class="wrap">
    <h2>Оқу форматы және құны</h2>
    <div class="price-wrap">
      <div class="limit">🔥 ТЕК 10 ОРЫН!</div>
      <div class="price-box">
        <div>
          <div class="price-old">400 000 ₸</div>
          <div class="price">250 000 ₸<small>12 айға бөліп төлеу: 20 833 ₸/ай</small></div>
          <p style="margin-top:16px;font-size:15px">Бөліп төлегенде қосымша үстеме ақы қосылмайды. Жалпы төлем сомасы өзгермейді.</p>
        </div>
        <div>
          <ul class="check">
            <li>Оқу ұзақтығы: 3 ай + 1 ай тегін практика</li>
            <li>Форматы: офлайн</li>
            <li>Жас ерекшелігі: 18 жастан бастап</li>
            <li>Сабақ: аптасына 2 рет, 2 сағаттан</li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="final" id="contact">
  <div class="wrap">
    <h2>СЕНІҢ ИДЕЯҢ <span class="gold">КЕЛЕСІ КИНО ТАРИХЫНА</span> АЙНАЛУЫ МҮМКІН!</h2>
    <p style="max-width:560px;margin:18px auto 30px">Оны жүзеге асырудың алғашқы қадамын бүгін жаса. Өз тарихыңды жаз. Оны киноға айналдыруды үйрен.</p>
    <a class="btn" target="_blank" rel="noopener" href="https://wa.me/77076014595">КУРСҚА ТІРКЕЛУ</a>
    <p style="margin-top:22px;font-size:15px">WhatsApp: <a href="https://wa.me/77076014595" target="_blank" rel="noopener">+7 707 601 45 95</a></p>
  </div>
</section>

<footer>
  <div class="wrap">
    <div class="logo" style="justify-content:center;margin-bottom:10px">
      <div class="logo-text"><b>GRAND</b><span>MEDIA</span></div>
    </div>
    <p>Сценарий жазуды үйрен — кино әлеміне алғашқы қадам.</p>
  </div>
</footer>

<a class="float-wa" href="https://wa.me/77076014595" target="_blank" rel="noopener" title="WhatsApp">💬</a>

</body>
</html>
