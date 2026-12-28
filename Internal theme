<!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#0a3328">
<title>NoorVerse | نور القرآن</title>
<style>
:root{
  --bg:#efe8d6;
  --surface:#fbf7ed;
  --surface-2:#f4ede0;
  --emerald:#0a3328;
  --emerald-2:#145240;
  --gold:#d8b25a;
  --gold-soft:#e8cf8e;
  --text:#172a23;
  --muted:#5a6b62;
  --line:rgba(20,58,44,0.14);
  --gold-line:rgba(216,178,90,0.55);
  --danger:#a22b1e;
  --ok:#196b3d;
  --shadow:0 12px 30px rgba(10,51,40,0.10);
  --radius:22px;
  --max:1320px;
}
body.dark{
  --bg:#061b15;
  --surface:#0e2e24;
  --surface-2:#153d31;
  --emerald:#07241c;
  --emerald-2:#124637;
  --gold:#d8b66a;
  --gold-soft:#f2db9e;
  --text:#f5f0e4;
  --muted:#b7c9bf;
  --line:rgba(255,255,255,0.12);
  --gold-line:rgba(216,182,106,0.45);
  --danger:#ff9f94;
  --ok:#9be2b2;
  --shadow:0 16px 40px rgba(0,0,0,0.38);
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  margin:0;
  background:var(--bg);
  color:var(--text);
  font-family:Tahoma,"Noto Naskh Arabic",Arial,sans-serif;
  line-height:1.65;
  transition:background .2s,color .2s;
}
button,input,select{font:inherit}
button{
  cursor:pointer;border:0;border-radius:14px;padding:10px 16px;
  background:var(--gold);color:#0f241c;font-weight:700;
  transition:transform .15s,opacity .15s,background .15s;
}
button:hover:not(:disabled){transform:translateY(-1px)}
button:disabled{opacity:.45;cursor:not-allowed;transform:none}
button.secondary{background:var(--surface-2);color:var(--text);border:1px solid var(--line)}
button.ghost{background:transparent;color:var(--emerald);border:1px solid var(--gold-line)}
body.dark button.ghost{color:var(--gold-soft)}
input,select{
  width:100%;min-width:0;background:var(--surface);color:var(--text);
  border:1px solid var(--line);border-radius:12px;padding:9px 12px;
}
:focus-visible{outline:2px solid var(--gold);outline-offset:2px}

/* Topbar */
.topbar{
  position:sticky;top:0;z-index:40;
  background:linear-gradient(90deg,#062119,#0d3d2f 50%,#062119);
  border-bottom:1px solid rgba(216,178,90,0.35);
  color:#f5f0e4;
}
.topbar-inner{
  max-width:var(--max);margin:auto;padding:10px 20px;
  display:flex;align-items:center;justify-content:space-between;gap:14px;flex-wrap:wrap;
}
.brand{display:flex;align-items:center;gap:10px;text-decoration:none;color:#f5f0e4}
.brand-badge{
  width:46px;height:46px;border-radius:50%;border:2px solid var(--gold);
  background:radial-gradient(circle,#1a5643,#08241c);
  display:grid;place-items:center;color:var(--gold-soft);font-size:22px;
}
.brand-title{font-weight:800;font-size:20px;color:var(--gold-soft);line-height:1.1}
.brand-sub{font-size:11px;color:#cde0d6}
.nav{display:flex;gap:8px;flex-wrap:wrap}
.nav a{
  text-decoration:none;color:#e3ece7;font-size:13px;padding:7px 14px;border-radius:99px;
  display:inline-flex;align-items:center;gap:6px;
}
.nav a:hover,.nav a.active{background:rgba(216,178,90,0.16);color:var(--gold-soft);border:1px solid rgba(216,178,90,0.35)}
.top-actions{display:flex;gap:8px;align-items:center}
.top-actions select{
  width:auto;background:#0b3126;color:#f5f0e4;border:1px solid rgba(216,178,90,0.45);
  border-radius:99px;padding:7px 13px;font-size:13px;
}
.theme-pill{
  background:#0b3126;color:var(--gold-soft);border:1px solid rgba(216,178,90,0.45);
  border-radius:99px;padding:7px 12px;font-size:13px;
}

/* Hero Banner */
.hero{
  position:relative;overflow:hidden;
  background:
    radial-gradient(circle at 78% 22%,rgba(216,178,90,0.22),transparent 34%),
    linear-gradient(180deg,#082920 0%,#0f4334 62%,#163b2d 100%);
  color:#f6f2e8;
  border-bottom:3px solid var(--gold);
}
.hero-inner{
  position:relative;z-index:2;
  max-width:var(--max);margin:auto;padding:34px 20px 42px;
  display:grid;grid-template-columns:1.15fr 0.85fr;gap:24px;align-items:center;
}
.hero-kicker{color:var(--gold-soft);font-size:13px;letter-spacing:1px}
.hero h1{margin:8px 0 10px;font-size:clamp(28px,4.4vw,46px);line-height:1.22;color:#fff}
.hero h1 span{color:var(--gold)}
.hero p{margin:0 0 18px;color:#dce8e2;max-width:560px}
.hero-cta{
  background:linear-gradient(180deg,#f0cf7b,#d2a94d);
  color:#11261e;border-radius:16px;padding:12px 22px;font-weight:800;
  box-shadow:0 8px 22px rgba(0,0,0,0.25);
}

/* Verse of the Day Frame */
.votd{
  position:relative;
  background:var(--surface);color:var(--text);
  border:2px solid var(--gold);border-radius:24px;padding:24px 22px 18px;text-align:center;
  box-shadow:0 16px 38px rgba(0,0,0,0.35);
}
.votd-tag{
  position:absolute;top:-14px;left:50%;transform:translateX(-50%);
  background:var(--emerald);color:var(--gold-soft);border:1px solid var(--gold);
  border-radius:99px;padding:3px 14px;font-size:12px;white-space:nowrap;
}
.votd-ar{
  font-family:"Noto Naskh Arabic","Amiri",serif;
  font-size:clamp(24px,3.2vw,34px);color:var(--emerald);line-height:1.9;
}
body.dark .votd-ar{color:var(--gold-soft)}
.votd-tr{font-size:14px;color:var(--muted);margin:6px 0}
.votd-ref{font-size:12px;color:var(--gold);font-weight:700}
.votd-actions{margin-top:10px;display:flex;justify-content:center;gap:8px}

/* Main Workspace */
.wrap{max-width:var(--max);margin:auto;padding:22px 20px 36px;display:flex;flex-direction:column;gap:24px}

/* Unified Workspace Card */
.workspace{
  display:grid;grid-template-columns:300px minmax(0,1fr);
  background:var(--surface);border:1.5px solid var(--gold-line);
  border-radius:var(--radius);overflow:hidden;box-shadow:var(--shadow);
}
.sidebar{
  background:var(--surface-2);border-inline-end:1px solid var(--line);
  padding:16px;display:flex;flex-direction:column;gap:12px;
}
.sidebar-head{display:flex;align-items:center;justify-content:space-between;gap:8px}
.sidebar-head h2{margin:0;font-size:17px;color:var(--emerald)}
body.dark .sidebar-head h2{color:var(--gold-soft)}
.surah-list{display:flex;flex-direction:column;gap:5px;max-height:540px;overflow:auto;padding-inline-end:2px}
.surah-item{
  width:100%;display:flex;align-items:center;justify-content:space-between;gap:8px;
  padding:9px 11px;border-radius:14px;background:transparent;color:var(--text);
  border:1px solid transparent;font-weight:600;text-align:start;
}
.surah-item:hover{background:var(--surface)}
.surah-item.active{
  background:linear-gradient(90deg,#e9cf8c,#d8b25a);color:#12271f;
  border-color:var(--gold);
}
.surah-num{
  width:26px;height:26px;border-radius:50%;display:grid;place-items:center;
  font-size:12px;background:var(--surface);border:1px solid var(--gold-line);flex:0 0 auto;
}
.surah-ar{font-family:"Noto Naskh Arabic",serif;font-size:15px}

.reader-main{padding:18px 20px;display:flex;flex-direction:column;gap:14px}
.reader-toolbar{
  display:grid;grid-template-columns:1.2fr 1.2fr auto auto;gap:10px;align-items:center;
}
.font-ctrl{display:inline-flex;border:1px solid var(--line);border-radius:12px;overflow:hidden;background:var(--surface-2)}
.font-ctrl button{background:transparent;color:var(--text);border-radius:0;padding:8px 12px}

.ayah-stage{
  background:var(--surface-2);border:1px solid var(--gold-line);
  border-radius:18px;padding:22px 20px;text-align:center;
  display:flex;flex-direction:column;gap:10px;
}
.ayah-stage-ar{
  font-family:"Noto Naskh Arabic","Amiri",serif;
  font-size:32px;line-height:2;color:var(--emerald);
}
body.dark .ayah-stage-ar{color:var(--gold-soft)}
.ayah-stage-tr{font-size:15px;color:var(--text);margin:0}

/* Player Bar */
.player-bar{
  background:var(--surface);border:1px solid var(--line);border-radius:16px;
  padding:12px 14px;display:flex;flex-direction:column;gap:10px;
}
.player-row{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.play-circle{
  width:42px;height:42px;border-radius:50%;padding:0;
  display:grid;place-items:center;font-size:16px;
  background:var(--emerald);color:var(--gold-soft);
}
body.dark .play-circle{background:var(--gold);color:#0f241c}
.player-bar audio{flex:1;min-width:220px;height:38px}
.status-msg{font-size:12.5px;color:var(--muted)}
.status-msg.error{color:var(--danger);font-weight:700}
.status-msg.ok{color:var(--ok);font-weight:700}

/* Ayahs Feed */
.ayahs-feed{display:flex;flex-direction:column;gap:10px;max-height:460px;overflow:auto;padding-inline-end:2px}
.ayah-card{
  background:var(--surface);border:1px solid var(--line);border-radius:16px;
  padding:14px 16px;display:flex;flex-direction:column;gap:8px;
}
.ayah-card.active{border-color:var(--gold);box-shadow:0 0 0 2px rgba(216,178,90,0.2)}
.ayah-top{display:flex;justify-content:space-between;align-items:center;gap:8px}
.ayah-badge{
  min-width:30px;height:30px;border-radius:50%;border:1px solid var(--gold);
  display:grid;place-items:center;font-size:12px;font-weight:700;color:var(--emerald);
}
body.dark .ayah-badge{color:var(--gold-soft)}
.ayah-ar{font-family:"Noto Naskh Arabic","Amiri",serif;font-size:26px;line-height:2;text-align:center}
.ayah-tr{font-size:14px;color:var(--muted);text-align:center;margin:0}

/* Explore NoorVerse Cards */
.explore-head{
  display:flex;align-items:center;gap:14px;justify-content:center;
  color:var(--emerald);font-weight:800;font-size:20px;
}
body.dark .explore-head{color:var(--gold-soft)}
.explore-head::before,.explore-head::after{
  content:"";height:1.5px;flex:1;max-width:260px;
  background:linear-gradient(90deg,transparent,var(--gold));
}
.explore-grid{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:14px}
.explore-card{
  background:var(--surface);border:1px solid var(--gold-line);border-radius:20px;
  padding:16px 14px;text-align:center;display:flex;flex-direction:column;align-items:center;gap:8px;
  box-shadow:var(--shadow);cursor:pointer;transition:transform .16s,border-color .16s;
}
.explore-card:hover{transform:translateY(-3px);border-color:var(--gold)}
.explore-icon{font-size:32px}
.explore-card strong{font-size:15px;color:var(--emerald)}
body.dark .explore-card strong{color:var(--gold-soft)}
.explore-card small{font-size:12px;color:var(--muted)}
.explore-arrow{
  margin-top:auto;width:30px;height:30px;border-radius:50%;
  background:var(--emerald);color:var(--gold-soft);display:grid;place-items:center;font-size:13px;
}

/* Secondary Panels */
.panel{
  background:var(--surface);border:1px solid var(--gold-line);
  border-radius:var(--radius);padding:18px 20px;box-shadow:var(--shadow);
}
.panel h3{margin:0 0 10px;color:var(--emerald)}
body.dark .panel h3{color:var(--gold-soft)}
.grid-3{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px}

/* Footer Banner */
.footer-banner{
  background:linear-gradient(90deg,#062119,#0d3d2f 50%,#062119);
  color:#f5f0e4;border-top:2px solid var(--gold);padding:18px 20px;
}
.footer-inner{
  max-width:var(--max);margin:auto;display:flex;align-items:center;
  justify-content:space-between;gap:16px;flex-wrap:wrap;font-size:13px;
}
.footer-quote em{color:var(--gold-soft);font-style:italic}

@media(max-width:1050px){
  .explore-grid{grid-template-columns:repeat(3,minmax(0,1fr))}
  .hero-inner{grid-template-columns:1fr}
}
@media(max-width:860px){
  .workspace{grid-template-columns:1fr}
  .sidebar{border-inline-end:0;border-bottom:1px solid var(--line)}
  .reader-toolbar{grid-template-columns:1fr 1fr}
  .grid-3{grid-template-columns:1fr}
}
@media(max-width:560px){
  .explore-grid{grid-template-columns:1fr 1fr}
  .reader-toolbar{grid-template-columns:1fr}
}
</style>
</head>
<body>

<header class="topbar">
  <div class="topbar-inner">
    <a class="brand" href="#top">
      <span class="brand-badge">☾</span>
      <span>
        <span class="brand-title">NoorVerse</span><br>
        <span class="brand-sub" data-i18n="tagline">نور القرآن</span>
      </span>
    </a>
    <nav class="nav" aria-label="ناوبری">
      <a href="#top" class="active" data-i18n="navHome">خانه</a>
      <a href="#workspace" data-i18n="navQuran">قرآن</a>
      <a href="#recitersBox" data-i18n="navReciters">قاریان</a>
      <a href="#learnBox" data-i18n="navLearn">آموزش</a>
    </nav>
    <div class="top-actions">
      <select id="uiLang" aria-label="زبان">
        <option value="fa">فارسی</option>
        <option value="en">English</option>
        <option value="ar">العربية</option>
        <option value="ru">Русский</option>
        <option value="tr">Türkçe</option>
      </select>
      <button class="theme-pill" id="themeBtn" type="button" aria-label="تغییر پوسته">☀ / ☾</button>
    </div>
  </div>
</header>

<section class="hero" id="top">
  <div class="hero-inner">
    <div>
      <div class="hero-kicker">بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ</div>
      <h1 data-i18n="heroTitle">بگذار <span>قرآن</span> قلبت را روشن کند</h1>
      <p data-i18n="heroSub">بخوان، گوش بده، بیاموز و در کلام الهی آرامش بیاب</p>
      <button class="hero-cta" type="button" onclick="document.getElementById('workspace').scrollIntoView({behavior:'smooth'})">
        📖 <span data-i18n="enterQuran">ورود به قرآن</span> →
      </button>
    </div>

    <div class="votd">
      <span class="votd-tag">★ <span data-i18n="votd">آیه روز</span></span>
      <div class="votd-ar" id="votdAr">در حال بارگذاری...</div>
      <p class="votd-tr" id="votdTr"></p>
      <div class="votd-ref" id="votdRef"></div>
      <div class="votd-actions">
        <button class="secondary" type="button" id="shuffleVotd" style="padding:6px 12px;font-size:12px">↻ <span data-i18n="shuffle">آیه تصادفی</span></button>
      </div>
    </div>
  </div>
</section>

<main class="wrap">
  <!-- Main Split Quran Workspace -->
  <section class="workspace" id="workspace">
    <aside class="sidebar">
      <div class="sidebar-head">
        <h2>📖 <span data-i18n="surahs">سوره‌ها</span></h2>
        <span id="surahCount" style="font-size:12px;color:var(--muted)">114</span>
      </div>
      <input id="surahSearch" placeholder="جست‌وجوی سوره..." aria-label="جست‌وجوی سوره">
      <div class="surah-list" id="surahList"></div>
    </aside>

    <div class="reader-main">
      <div class="reader-toolbar">
        <select id="editionSelect" aria-label="ترجمه">
          <option value="fa.ansarian">ترجمه: فارسی (انصاریان)</option>
          <option value="en.sahih">Translation: English - Sahih</option>
          <option value="ar.muyassar">التفسير الميسر</option>
          <option value="ru.kuliev">Перевод: Кулиев</option>
          <option value="tr.diyanet">Meal: Diyanet</option>
        </select>

        <select id="reciterSelect" aria-label="قاری">
          <option value="">در حال دریافت فهرست قاریان...</option>
        </select>

        <div class="font-ctrl">
          <button type="button" id="fontMinus" title="کوچک‌تر">A−</button>
          <button type="button" id="fontPlus" title="بزرگ‌تر">A+</button>
        </div>

        <button class="ghost" type="button" id="bookmarkBtn" title="ذخیره نشانک">☆</button>
      </div>

      <!-- Featured Current Verse Stage -->
      <div class="ayah-stage">
        <div class="ayah-stage-ar" id="stageAr">بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ</div>
        <p class="ayah-stage-tr" id="stageTr">انتخاب سوره برای نمایش آیات</p>
      </div>

      <!-- Audio Bar -->
      <div class="player-bar">
        <div class="player-row">
          <button class="play-circle" type="button" id="playBtn" title="پخش">▶</button>
          <button class="secondary" type="button" id="playAyahBtn" data-i18n="playAyah">پخش آیه</button>
          <button class="secondary" type="button" id="stopBtn" data-i18n="stop">توقف</button>
          <audio id="audioPlayer" controls preload="none"></audio>
        </div>
        <div class="status-msg" id="audioStatus" aria-live="polite">آماده پخش</div>
      </div>

      <!-- Ayahs List -->
      <div class="ayahs-feed" id="ayahsFeed"></div>
    </div>
  </section>

  <!-- Explore NoorVerse Cards -->
  <section>
    <div class="explore-head" data-i18n="explore">کاوش در نورورس</div>
    <div class="explore-grid" style="margin-top:14px">
      <div class="explore-card" onclick="document.getElementById('workspace').scrollIntoView({behavior:'smooth'})">
        <div class="explore-icon">📖</div>
        <strong data-i18n="navQuran">قرآن</strong>
        <small data-i18n="cQuranSub">ترجمه و تلاوت</small>
        <span class="explore-arrow">›</span>
      </div>
      <div class="explore-card" onclick="document.getElementById('recitersBox').scrollIntoView({behavior:'smooth'})">
        <div class="explore-icon">🎧</div>
        <strong data-i18n="navReciters">قاریان</strong>
        <small id="recitersBadge">MP3Quran</small>
        <span class="explore-arrow">›</span>
      </div>
      <div class="explore-card" onclick="toggleBox('prayerBox')">
        <div class="explore-icon">🕌</div>
        <strong data-i18n="prayerTimes">اوقات شرعی</strong>
        <small data-i18n="cPrayerSub">قبله و زمان نماز</small>
        <span class="explore-arrow">›</span>
      </div>
      <div class="explore-card" onclick="document.getElementById('learnBox').scrollIntoView({behavior:'smooth'})">
        <div class="explore-icon">📚</div>
        <strong data-i18n="navLearn">آموزش</strong>
        <small data-i18n="cLearnSub">حروف و تجوید</small>
        <span class="explore-arrow">›</span>
      </div>
      <div class="explore-card" onclick="document.body.classList.toggle('dark')">
        <div class="explore-icon">🏔️</div>
        <strong data-i18n="wallpapers">نما و پوسته</strong>
        <small data-i18n="cThemeSub">روز و شب زمردی</small>
        <span class="explore-arrow">›</span>
      </div>
    </div>
  </section>

  <!-- Reciters Details -->
  <section class="panel" id="recitersBox">
    <div style="display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap">
      <h3>🎧 <span data-i18n="recitersPanel">فهرست واقعی قاریان (MP3Quran)</span></h3>
      <button class="secondary" type="button" id="reloadReciters" style="padding:7px 12px;font-size:12px">↻ بروزرسانی</button>
    </div>
    <div class="grid-3">
      <input id="reciterFilter" placeholder="جست‌وجوی نام قاری...">
      <select id="moshafSelect"><option value="">مجموعه / روایت</option></select>
      <div class="status-msg" id="reciterStatus">در حال دریافت...</div>
    </div>
  </section>

  <!-- Prayer Box (toggleable) -->
  <section class="panel" id="prayerBox" hidden>
    <h3>🕌 <span data-i18n="prayerTimes">اوقات شرعی و قبله</span></h3>
    <p style="margin:0;color:var(--muted)" id="qiblaInfo">برای مشاهده جهت قبله و اوقات دقیق محلی، از موقعیت مرورگر یا تنظیمات شهر استفاده کنید.</p>
  </section>

  <!-- Learn Box -->
  <section class="panel" id="learnBox">
    <h3>📚 <span data-i18n="navLearn">آموزش مقدماتی</span></h3>
    <div class="grid-3">
      <div class="ayah-card"><strong>الفبای عربی</strong><p class="ayah-tr">۲۸ حرف و شکل اتصال در آغاز، وسط و پایان کلمه.</p></div>
      <div class="ayah-card"><strong>مقدمه تجوید</strong><p class="ayah-tr">مخارج حروف، مد و غنه در تلاوت صحیح.</p></div>
      <div class="ayah-card"><strong>نشانک مطالعه</strong><p class="ayah-tr" id="bookmarkText">هنوز نشانکی ذخیره نشده است.</p></div>
    </div>
  </section>
</main>

<footer class="footer-banner">
  <div class="footer-inner">
    <div class="footer-quote"><em>«وَهُوَ مَعَكُمْ أَيْنَ مَا كُنتُمْ»</em> — الحدید: ۴</div>
    <div><strong>NoorVerse</strong> — Light for a better tomorrow</div>
  </div>
</footer>

<script>
"use strict";
const QAPI = "https://api.alquran.cloud/v1";
const MAPI = "https://mp3quran.net/api/v3";
const DAILY_REFS = ["94:6","94:5","2:286","13:28","57:4","65:3","93:3","55:13"];

const i18n = {
  fa:{tagline:"نور القرآن",navHome:"خانه",navQuran:"قرآن",navReciters:"قاریان",navLearn:"آموزش",heroTitle:"بگذار <span>قرآن</span> قلبت را روشن کند",heroSub:"بخوان، گوش بده، بیاموز و در کلام الهی آرامش بیاب",enterQuran:"ورود به قرآن",votd:"آیه روز",shuffle:"آیه تصادفی",surahs:"سوره‌ها",playAyah:"پخش آیه",stop:"توقف",explore:"کاوش در نورورس",cQuranSub:"ترجمه و تلاوت",prayerTimes:"اوقات شرعی",cPrayerSub:"قبله و زمان نماز",cLearnSub:"حروف و تجوید",wallpapers:"نما و پوسته",cThemeSub:"روز و شب زمردی",recitersPanel:"فهرست واقعی قاریان (MP3Quran)"},
  en:{tagline:"Light of the Quran",navHome:"Home",navQuran:"Quran",navReciters:"Reciters",navLearn:"Learn",heroTitle:"Let the <span>Quran</span> illuminate your heart",heroSub:"Read, listen, learn and find peace in the words of Allah",enterQuran:"Enter the Quran",votd:"Verse of the Day",shuffle:"Random verse",surahs:"Surahs",playAyah:"Play Ayah",stop:"Stop",explore:"Explore NoorVerse",cQuranSub:"Translation & recitation",prayerTimes:"Prayer Times",cPrayerSub:"Qibla & schedule",cLearnSub:"Letters & Tajweed",wallpapers:"Themes",cThemeSub:"Emerald day & night",recitersPanel:"Live Reciters (MP3Quran)"},
  ar:{tagline:"نور القرآن",navHome:"الرئيسية",navQuran:"القرآن",navReciters:"القراء",navLearn:"التعلم",heroTitle:"دع <span>القرآن</span> ينير قلبك",heroSub:"اقرأ واستمع وتعلّم وجد الطمأنينة",enterQuran:"افتح القرآن",votd:"آية اليوم",shuffle:"آية عشوائية",surahs:"السور",playAyah:"تشغيل الآية",stop:"إيقاف",explore:"استكشف نورفيرس",cQuranSub:"ترجمة وتلاوة",prayerTimes:"مواقيت الصلاة",cPrayerSub:"القبلة والأوقات",cLearnSub:"الحروف والتجويد",wallpapers:"المظهر",cThemeSub:"نهاري وليلي",recitersPanel:"قائمة القراء (MP3Quran)"},
  ru:{tagline:"Свет Корана",navHome:"Главная",navQuran:"Коран",navReciters:"Чтецы",navLearn:"Обучение",heroTitle:"Пусть <span>Коран</span> озарит сердце",heroSub:"Читайте, слушайте и находите покой",enterQuran:"Открыть Коран",votd:"Аят дня",shuffle:"Случайный аят",surahs:"Суры",playAyah:"Слушать аят",stop:"Стоп",explore:"Разделы NoorVerse",cQuranSub:"Перевод и чтение",prayerTimes:"Время намаза",cPrayerSub:"Кибла и расписание",cLearnSub:"Буквы и таджвид",wallpapers:"Тема",cThemeSub:"День и ночь",recitersPanel:"Чтецы (MP3Quran)"},
  tr:{tagline:"Kur'an'ın Nuru",navHome:"Ana Sayfa",navQuran:"Kur'an",navReciters:"Hafızlar",navLearn:"Öğren",heroTitle:"Bırak <span>Kur'an</span> kalbini aydınlatsın",heroSub:"Oku, dinle ve huzur bul",enterQuran:"Kur'an'a Gir",votd:"Günün Ayeti",shuffle:"Rastgele ayet",surahs:"Sureler",playAyah:"Ayeti Çal",stop:"Durdur",explore:"NoorVerse Keşfet",cQuranSub:"Meal ve tilavet",prayerTimes:"Namaz Vakitleri",cPrayerSub:"Kıble ve vakitler",cLearnSub:"Harfler ve tecvid",wallpapers:"Tema",cThemeSub:"Gündüz ve gece",recitersPanel:"Hafızlar (MP3Quran)"}
};

const $ = id => document.getElementById(id);
const state = {
  surahs:[], surah:1, ayahs:[], reciters:[], filtered:[],
  reciter:null, moshaf:null, selectedAyah:1, fontScale:1, token:0
};

function applyLang(){
  const l = $("uiLang").value;
  document.documentElement.lang = l;
  document.documentElement.dir = ["fa","ar"].includes(l) ? "rtl" : "ltr";
  const d = i18n[l] || i18n.fa;
  document.querySelectorAll("[data-i18n]").forEach(el=>{
    const k = el.dataset.i18n;
    if (d[k]) el.innerHTML = d[k];
  });
  localStorage.setItem("nv_lang", l);
}
$("uiLang").value = localStorage.getItem("nv_lang") || "fa";
$("uiLang").addEventListener("change", applyLang);
applyLang();

if (localStorage.getItem("nv_dark") === "1") document.body.classList.add("dark");
$("themeBtn").addEventListener("click", ()=>{
  document.body.classList.toggle("dark");
  localStorage.setItem("nv_dark", document.body.classList.contains("dark") ? "1" : "0");
});

function toggleBox(id){ const el=$(id); el.hidden=!el.hidden; el.scrollIntoView({behavior:"smooth",block:"nearest"}); }
function setStatus(msg, cls=""){ const el=$("audioStatus"); el.textContent=msg; el.className="status-msg "+cls; }
function pad3(n){ return String(n).padStart(3,"0"); }

async function fetchJSON(url, ms=12000){
  const ctrl = new AbortController();
  const t = setTimeout(()=>ctrl.abort(), ms);
  try{
    const r = await fetch(url, {signal:ctrl.signal});
    if (!r.ok) throw new Error("HTTP "+r.status);
    return await r.json();
  } finally { clearTimeout(t); }
}

function dailyRef(random=false){
  const day = new Date().toISOString().slice(0,10);
  const saved = JSON.parse(localStorage.getItem("nv_votd")||"null");
  if (!random && saved?.day===day && saved.ref) return saved.ref;
  const idx = random ? Math.floor(Math.random()*DAILY_REFS.length) : Math.floor(Date.now()/86400000)%DAILY_REFS.length;
  const ref = DAILY_REFS[idx];
  localStorage.setItem("nv_votd", JSON.stringify({day,ref}));
  return ref;
}
async function loadVotd(random=false){
  const ref = dailyRef(random);
  try{
    const [ar,tr] = await Promise.all([
      fetchJSON(`${QAPI}/ayah/${ref}/quran-uthmani`),
      fetchJSON(`${QAPI}/ayah/${ref}/${$("editionSelect").value}`)
    ]);
    $("votdAr").textContent = ar.data.text;
    $("votdTr").textContent = tr.data.text;
    $("votdRef").textContent = `${ar.data.surah.englishName} ${ar.data.surah.number}:${ar.data.numberInSurah}`;
  }catch{
    $("votdTr").textContent = "عدم دسترسی موقت به آیه روز";
  }
}
$("shuffleVotd").addEventListener("click", ()=>loadVotd(true));

async function loadSurahs(){
  try{
    const j = await fetchJSON(`${QAPI}/surah`);
    state.surahs = j.data || [];
    $("surahCount").textContent = state.surahs.length;
    renderSurahs();
    await openSurah(1,1);
  }catch(e){
    $("surahList").innerHTML = `<div class="status-msg error">خطا در دریافت سوره‌ها: ${e.message}</div>`;
  }
}
function renderSurahs(){
  const q = $("surahSearch").value.trim().toLowerCase();
  const list = state.surahs.filter(s => String(s.number)===q || s.name.includes(q) || s.englishName.toLowerCase().includes(q));
  const box = $("surahList"); box.replaceChildren();
  list.forEach(s=>{
    const b = document.createElement("button");
    b.type="button";
    b.className="surah-item"+(s.number===state.surah?" active":"");
    b.innerHTML = `<span style="display:flex;align-items:center;gap:8px"><span class="surah-num">${s.number}</span><span>${s.englishName}</span></span><span class="surah-ar">${s.name}</span>`;
    b.addEventListener("click", ()=>openSurah(s.number,1));
    box.append(b);
  });
}
$("surahSearch").addEventListener("input", renderSurahs);

async function openSurah(num, focus=1){
  const tk = ++state.token;
  state.surah = num; state.selectedAyah = focus;
  renderSurahs();
  try{
    const ed = $("editionSelect").value;
    const [ar,tr] = await Promise.all([
      fetchJSON(`${QAPI}/surah/${num}/quran-uthmani`),
      fetchJSON(`${QAPI}/surah/${num}/${ed}`)
    ]);
    if (tk!==state.token) return;
    state.ayahs = ar.data.ayahs.map((a,i)=>({
      number:a.numberInSurah, arabic:a.text, translation:tr.data.ayahs[i]?.text||""
    }));
    renderAyahs();
    selectAyah(focus);
  }catch(e){
    $("ayahsFeed").innerHTML = `<div class="status-msg error">خطا در بارگذاری سوره: ${e.message}</div>`;
  }
}
function renderAyahs(){
  const box = $("ayahsFeed"); box.replaceChildren();
  state.ayahs.forEach(a=>{
    const c = document.createElement("article");
    c.className="ayah-card"+(a.number===state.selectedAyah?" active":"");
    c.id="ayah-"+a.number;
    c.innerHTML=`<div class="ayah-top"><span class="ayah-badge">${a.number}</span><button type="button" class="secondary" style="padding:5px 10px;font-size:12px">▶</button></div><div class="ayah-ar" style="font-size:${26*state.fontScale}px">${a.arabic}</div><p class="ayah-tr">${a.translation}</p>`;
    c.querySelector("button").addEventListener("click", ()=>{ selectAyah(a.number); playSurah(); });
    box.append(c);
  });
}
function selectAyah(n){
  state.selectedAyah = n;
  const a = state.ayahs.find(x=>x.number===n);
  if (a){ $("stageAr").textContent=a.arabic; $("stageTr").textContent=a.translation; }
  document.querySelectorAll(".ayah-card").forEach(el=>el.classList.toggle("active", el.id==="ayah-"+n));
}

$("editionSelect").addEventListener("change", ()=>{ openSurah(state.surah, state.selectedAyah); loadVotd(false); });
$("fontPlus").addEventListener("click", ()=>{ state.fontScale=Math.min(1.45,+(state.fontScale+0.1).toFixed(2)); renderAyahs(); });
$("fontMinus").addEventListener("click", ()=>{ state.fontScale=Math.max(0.8,+(state.fontScale-0.1).toFixed(2)); renderAyahs(); });

function renderBookmark(){
  const b = JSON.parse(localStorage.getItem("nv_bm")||"null");
  $("bookmarkText").textContent = b ? `سوره ${b.surah} • آیه ${b.ayah}` : "هنوز نشانکی ذخیره نشده است.";
}
$("bookmarkBtn").addEventListener("click", ()=>{
  localStorage.setItem("nv_bm", JSON.stringify({surah:state.surah,ayah:state.selectedAyah}));
  renderBookmark();
  setStatus(`نشانک سوره ${state.surah} آیه ${state.selectedAyah} ذخیره شد.`, "ok");
});
renderBookmark();

// MP3Quran Reciters (default: محمد اللحیدان)
async function loadReciters(){
  $("reciterStatus").textContent = "در حال دریافت از MP3Quran...";
  try{
    const j = await fetchJSON(`${MAPI}/reciters?language=ar`);
    const list = Array.isArray(j.reciters) ? j.reciters : [];
    if (!list.length) throw new Error("فهرست خالی است");
    state.reciters = list; state.filtered = list;
    $("recitersBadge").textContent = `${list.length} قاری`;
    fillReciterSelect(list);
    const defIdx = list.findIndex(r => (r.name||"").includes("اللحيدان") || (r.name||"").includes("اللحیدان"));
    const pick = defIdx >= 0 ? defIdx : 0;
    $("reciterSelect").value = String(pick);
    onReciterChange(pick);
    $("reciterStatus").textContent = `متصل • قاری پیش‌فرض: ${list[pick].name}`;
    $("reciterStatus").className = "status-msg ok";
  }catch(e){
    $("reciterSelect").innerHTML = `<option value="">سرویس قاریان قطع است</option>`;
    $("reciterStatus").textContent = `خطای سرویس قاریان: ${e.message}`;
    $("reciterStatus").className = "status-msg error";
  }
}
function fillReciterSelect(list){
  const sel = $("reciterSelect"); sel.replaceChildren();
  list.forEach((r,i)=>{ const o=document.createElement("option"); o.value=i; o.textContent=r.name; sel.append(o); });
}
function onReciterChange(idx){
  state.reciter = state.filtered[idx] || null;
  const mSel = $("moshafSelect"); mSel.replaceChildren();
  const moshafs = state.reciter?.moshaf || [];
  moshafs.forEach((m,i)=>{ const o=document.createElement("option"); o.value=i; o.textContent=m.name; mSel.append(o); });
  state.moshaf = moshafs[0] || null;
}
$("reciterSelect").addEventListener("change", e=>onReciterChange(Number(e.target.value)));
$("moshafSelect").addEventListener("change", e=>{ state.moshaf = state.reciter?.moshaf?.[Number(e.target.value)] || null; });
$("reciterFilter").addEventListener("input", ()=>{
  const q = $("reciterFilter").value.trim().toLowerCase();
  state.filtered = q ? state.reciters.filter(r=>(r.name||"").toLowerCase().includes(q)) : state.reciters;
  fillReciterSelect(state.filtered);
  if (state.filtered.length) onReciterChange(0);
});
$("reloadReciters").addEventListener("click", loadReciters);

async function playSurah(){
  if (!state.moshaf?.server){
    setStatus("سرویس صوت قاری در دسترس نیست یا قاری انتخاب نشده است.", "error");
    return;
  }
  const allowed = (state.moshaf.surah_list||"").split(",").filter(Boolean);
  if (allowed.length && !allowed.includes(String(state.surah))){
    setStatus(`سوره ${state.surah} در مجموعه ${state.reciter?.name} موجود نیست.`, "error");
    return;
  }
  const url = state.moshaf.server.replace(/\/?$/,"/") + pad3(state.surah) + ".mp3";
  const player = $("audioPlayer");
  player.src = url;
  try{
    await player.play();
    setStatus(`در حال پخش سوره ${state.surah} • ${state.reciter?.name}`, "ok");
  }catch{
    setStatus("خطا در پخش صوت. اتصال اینترنت یا سرور قاری را بررسی کنید.", "error");
  }
}
$("playBtn").addEventListener("click", playSurah);
$("playAyahBtn").addEventListener("click", playSurah);
$("stopBtn").addEventListener("click", ()=>{ const p=$("audioPlayer"); p.pause(); p.removeAttribute("src"); p.load(); setStatus("پخش متوقف شد."); });
$("audioPlayer").addEventListener("error", ()=>{ if ($("audioPlayer").getAttribute("src")) setStatus("خطا: فایل صوتی بارگذاری نشد یا سرویس صوت قطع است.", "error"); });

loadVotd(false);
loadSurahs();
loadReciters();
</script>
</body>
</html>
