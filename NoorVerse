<!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#07221a">
<meta name="description" content="NoorVerse: قرآن کریم، ترجمه‌ها، تلاوت محمد اللحیدان و قاریان">
<title>NoorVerse | نور القرآن</title>
<style>
:root{
  --bg:#061b15;
  --surface:#0c2c22;
  --surface2:#123b2e;
  --surface3:#194a3a;
  --text:#f5f0e4;
  --muted:#bfd0c6;
  --gold:#d8b66a;
  --gold2:#f2db9e;
  --line:rgba(216,182,106,0.22);
  --gold-line:rgba(216,182,106,0.52);
  --shadow:0 16px 40px rgba(0,0,0,0.38);
  --danger:#ff9f94;
  --danger-bg:rgba(255,107,90,0.14);
  --ok:#9be2b2;
  --ok-bg:rgba(76,195,117,0.14);
  --warn:#ffd580;
  --warn-bg:rgba(255,193,7,0.14);
  --radius:20px;
  --max:1180px;
  --filigree:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='64' height='64' viewBox='0 0 64 64'%3E%3Cg fill='none' stroke='%23d8b66a' stroke-opacity='0.14' stroke-width='1'%3E%3Cpath d='M32 4 L44 20 L60 32 L44 44 L32 60 L20 44 L4 32 L20 20 Z'/%3E%3Ccircle cx='32' cy='32' r='10'/%3E%3C/g%3E%3C/svg%3E");
}
body.light{
  --bg:#f2ece0;
  --surface:#fcf9f1;
  --surface2:#f2ead8;
  --surface3:#e6dbc3;
  --text:#172b23;
  --muted:#566960;
  --gold:#9b7128;
  --gold2:#795414;
  --line:rgba(155,113,40,0.24);
  --gold-line:rgba(155,113,40,0.55);
  --shadow:0 12px 28px rgba(15,44,34,0.09);
  --danger:#a22b1e;
  --danger-bg:rgba(162,43,30,0.1);
  --ok:#1a6e3f;
  --ok-bg:rgba(26,110,63,0.1);
  --warn:#8a5a00;
  --warn-bg:rgba(138,90,0,0.1);
}
html,body{max-width:100%;overflow-x:hidden;-webkit-text-size-adjust:100%}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  margin:0;
  background:
    radial-gradient(circle at 50% 0%,rgba(216,182,106,0.12),transparent 42%),
    var(--filigree),
    var(--bg);
  color:var(--text);
  font-family:Tahoma,"Noto Naskh Arabic",Arial,sans-serif;
  line-height:1.65;
}
button,input,select{font:inherit}
button{
  cursor:pointer;border:0;border-radius:12px;padding:10px 15px;
  background:linear-gradient(180deg,var(--gold2),var(--gold));color:#11231b;font-weight:700;
  transition:transform .15s,opacity .15s;
}
button:hover:not(:disabled){transform:translateY(-1px)}
button:disabled{opacity:.45;cursor:not-allowed;transform:none}
button.secondary{background:var(--surface2);color:var(--text);border:1px solid var(--gold-line)}
button.ghost{background:transparent;color:var(--gold2);border:1px solid var(--gold-line)}
button.small{padding:7px 11px;font-size:12px;border-radius:10px}
input,select{
  width:100%;min-width:0;background:var(--bg);color:var(--text);
  border:1px solid var(--gold-line);border-radius:12px;padding:10px 12px;
}
:focus-visible{outline:2px solid var(--gold);outline-offset:2px}

/* Mashrabiya frame helper */
.mashrabiya{
  position:relative;
  background:
    radial-gradient(circle at 50% 0%,rgba(216,182,106,0.12),transparent 65%),
    var(--surface);
  border:1.5px solid var(--gold-line);
  border-radius:var(--radius);
  box-shadow:var(--shadow);
}
.mashrabiya::before{
  content:"";position:absolute;inset:6px;border-radius:calc(var(--radius) - 5px);
  border:1px dashed rgba(216,182,106,0.28);pointer-events:none;
}

/* Header */
header{
  position:sticky;top:0;z-index:35;
  background:color-mix(in srgb,var(--bg) 92%,transparent);
  backdrop-filter:blur(14px);
  border-bottom:1px solid var(--gold-line);
}
.header-inner{
  max-width:var(--max);margin:auto;padding:10px 16px;
  display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap;
}
.brand{display:flex;align-items:center;gap:10px;text-decoration:none;color:inherit}
.brand-mark{
  width:42px;height:42px;border-radius:50%;border:1.5px solid var(--gold);
  display:grid;place-items:center;color:var(--gold2);font-size:21px;background:rgba(216,182,106,0.09);
}
.brand-name{font-weight:800;color:var(--gold2);font-size:18px;line-height:1.1}
.brand-sub{font-size:11px;color:var(--muted)}
nav{display:flex;gap:6px;flex-wrap:wrap}
nav a{
  text-decoration:none;color:var(--muted);font-size:13px;padding:6px 12px;
  border-radius:999px;border:1px solid transparent;white-space:nowrap;
}
nav a:hover{color:var(--gold2);border-color:var(--gold-line);background:rgba(216,182,106,0.08)}
.header-actions{display:flex;gap:8px;align-items:center}
.header-actions select{width:auto;padding:7px 10px;border-radius:999px;font-size:12.5px}

main{max-width:var(--max);margin:auto;padding:20px 16px 56px;display:flex;flex-direction:column;gap:22px}

/* Hero */
.hero{
  padding:34px 20px;text-align:center;
  background:
    radial-gradient(circle at 50% 15%,rgba(216,182,106,0.22),transparent 45%),
    linear-gradient(155deg,#124635,#08241c 65%,#3b2e16);
}
.hero-kicker{color:var(--gold2);font-size:13px;letter-spacing:1px}
.hero h1{margin:8px 0;font-size:clamp(24px,4.2vw,38px);color:#fff6de;line-height:1.3}
.hero p{max-width:600px;margin:0 auto 16px;color:#e6ede8;font-size:14px}
.hero-actions{display:flex;justify-content:center;gap:10px;flex-wrap:wrap}

/* Sections */
.section{scroll-margin-top:88px;display:flex;flex-direction:column;gap:12px}
.section-head{display:flex;justify-content:space-between;align-items:flex-end;gap:10px;flex-wrap:wrap}
.section-head h2{margin:0;color:var(--gold2);font-size:20px}
.section-head p{margin:2px 0 0;color:var(--muted);font-size:12px}
.pill{
  display:inline-flex;align-items:center;gap:6px;padding:5px 12px;
  border-radius:999px;border:1px solid var(--gold-line);background:var(--surface2);
  color:var(--gold2);font-size:12px;
}
.pill.ok{color:var(--ok);background:var(--ok-bg)}
.pill.error{color:var(--danger);background:var(--danger-bg)}

.alert{
  padding:10px 13px;border-radius:12px;font-size:13px;border:1px solid var(--line);
  background:var(--surface2);color:var(--muted);
}
.alert.ok{color:var(--ok);background:var(--ok-bg);border-color:rgba(155,226,178,0.35)}
.alert.error{color:var(--danger);background:var(--danger-bg);border-color:rgba(255,159,148,0.4)}
.alert.warn{color:var(--warn);background:var(--warn-bg);border-color:rgba(255,213,128,0.4)}

/* Daily */
.daily{padding:22px 18px;text-align:center;display:flex;flex-direction:column;gap:8px;align-items:center}
.arabic{
  font-family:"Noto Naskh Arabic","Amiri","Traditional Arabic",serif;
  font-size:clamp(24px,4vw,34px);line-height:2.05;color:var(--gold2);direction:rtl;
}
.translation-text{margin:0 auto;max-width:780px;color:var(--muted);font-size:14.5px;line-height:1.9}

/* Grids */
.card{padding:16px;display:flex;flex-direction:column;gap:12px}
.reciter-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px}
.toolbar-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px}
.field{display:flex;flex-direction:column;gap:5px}
.field label{font-size:12px;color:var(--muted)}

/* Surah chips on mobile + list on desktop */
.surah-chips{display:flex;gap:8px;overflow-x:auto;padding-bottom:4px}
.surah-chip{
  flex:0 0 auto;background:var(--surface2);color:var(--text);border:1px solid var(--gold-line);
  border-radius:999px;padding:7px 13px;font-size:12.5px;font-weight:700;
}
.surah-chip.active{background:linear-gradient(180deg,var(--gold2),var(--gold));color:#11231b}

.reader-grid{display:grid;grid-template-columns:280px minmax(0,1fr);gap:16px;align-items:start}
.surah-panel{max-height:660px;overflow:auto;padding:14px;gap:8px}
.surah-row{
  width:100%;display:flex;justify-content:space-between;align-items:center;gap:8px;
  padding:9px 12px;border-radius:12px;background:transparent;color:var(--text);
  border:1px solid transparent;text-align:start;font-weight:600;
}
.surah-row:hover,.surah-row.active{background:var(--surface2);border-color:var(--gold-line)}
.surah-row .ar{color:var(--gold2);font-family:"Noto Naskh Arabic",serif;font-size:15px}

.reader-stack{display:flex;flex-direction:column;gap:12px}
.audio-controls{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
audio{width:100%;height:40px}

.ayah-list{display:flex;flex-direction:column;gap:10px}
.ayah-card{padding:16px;text-align:center;gap:8px}
.ayah-card.active{border-color:var(--gold);box-shadow:0 0 0 2px rgba(216,182,106,0.22)}
.ayah-num{
  width:30px;height:30px;border-radius:50%;border:1px solid var(--gold);
  display:inline-grid;place-items:center;margin:0 auto;font-size:12px;color:var(--gold2);font-weight:700;
}
.ayah-actions{display:flex;justify-content:center;gap:8px;margin-top:4px}

.bookmark-row{flex-direction:row;justify-content:space-between;align-items:center;flex-wrap:wrap}
.feature-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px}

footer{
  border-top:1px solid var(--gold-line);background:var(--surface);
  text-align:center;padding:24px 16px;color:var(--muted);font-size:12px;
}

@media(max-width:900px){
  .toolbar-grid,.reciter-grid,.feature-grid{grid-template-columns:1fr 1fr}
  .reader-grid{grid-template-columns:1fr}
  .surah-panel{display:none}
}
@media(max-width:640px){
  .header-inner{padding:10px 12px}
  nav{order:3;width:100%;overflow-x:auto;flex-wrap:nowrap;padding-bottom:2px}
  main{padding:14px 12px 44px;gap:18px}
  .toolbar-grid,.reciter-grid,.feature-grid{grid-template-columns:1fr}
  .audio-controls{display:grid;grid-template-columns:1fr 1fr}
  .audio-controls #playSurah{grid-column:1 / -1}
}
@media(min-width:901px){
  .surah-chips{display:none}
}
</style>
</head>
<body>

<header>
  <div class="header-inner">
    <a class="brand" href="#home">
      <span class="brand-mark">۞</span>
      <span>
        <span class="brand-name">NoorVerse</span><br>
        <span class="brand-sub">نور القرآن</span>
      </span>
    </a>
    <nav aria-label="منوی اصلی">
      <a href="#home" data-i18n="navHome">خانه</a>
      <a href="#reciters" data-i18n="navReciters">قاریان</a>
      <a href="#quran" data-i18n="navQuran">قرآن و پخش صوت</a>
      <a href="#saved" data-i18n="navSaved">نشانک</a>
      <a href="#learn" data-i18n="navLearn">آموزش</a>
    </nav>
    <div class="header-actions">
      <select id="uiLanguage" aria-label="زبان رابط">
        <option value="fa">فارسی</option>
        <option value="en">English</option>
        <option value="ar">العربية</option>
        <option value="ru">Русский</option>
        <option value="tr">Türkçe</option>
        <option value="ur">اردو</option>
        <option value="fr">Français</option>
        <option value="de">Deutsch</option>
        <option value="id">Indonesia</option>
      </select>
      <button class="secondary small" id="themeToggle" type="button" title="تغییر روشنایی">☼</button>
    </div>
  </div>
</header>

<main>
  <section class="mashrabiya hero" id="home">
    <div class="hero-kicker">بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ</div>
    <h1 data-i18n="heroTitle">بگذار قرآن قلبت را روشن کند</h1>
    <p data-i18n="heroText">تلاوت کن، با صدای محمد اللحیدان و قاریان معتبر گوش بده و در پیام آیات تأمل کن.</p>
    <div class="hero-actions">
      <button type="button" onclick="document.querySelector('#quran').scrollIntoView({behavior:'smooth'})" data-i18n="openQuran">باز کردن قرآن</button>
      <button type="button" class="secondary" onclick="document.querySelector('#reciters').scrollIntoView({behavior:'smooth'})" data-i18n="chooseReciterBtn">انتخاب قاری</button>
    </div>
  </section>

  <section class="section" id="daily">
    <div class="section-head">
      <div><h2 data-i18n="dailyTitle">آیه روز</h2><p data-i18n="dailySub">آیه‌ای که هر روز به‌صورت خودکار تغییر می‌کند</p></div>
      <div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap">
        <span class="pill" id="dailyRef">در حال انتخاب...</span>
        <button class="secondary small" type="button" id="shuffleDaily" data-i18n="shuffleDaily">↻ آیه تصادفی دیگر</button>
      </div>
    </div>
    <div class="mashrabiya daily">
      <div class="arabic" id="dailyArabic">در حال بارگذاری...</div>
      <p class="translation-text" id="dailyTranslation"></p>
    </div>
  </section>

  <section class="section" id="reciters">
    <div class="section-head">
      <div><h2 data-i18n="reciterTitle">قاریان قرآن</h2><p data-i18n="reciterSub">فهرست واقعی از سرویس MP3Quran (پیش‌فرض: محمد اللحیدان)</p></div>
      <span class="pill" id="reciterCount" data-i18n="loading">در حال دریافت...</span>
    </div>
    <div class="mashrabiya card">
      <div class="reciter-grid">
        <div class="field">
          <label for="reciterSearch" data-i18n="searchReciter">جست‌وجوی قاری</label>
          <input id="reciterSearch" placeholder="محمد اللحیدان...">
        </div>
        <div class="field">
          <label for="reciterSelect" data-i18n="chooseReciter">قاری</label>
          <select id="reciterSelect"><option value="">در حال دریافت...</option></select>
        </div>
        <div class="field">
          <label for="moshafSelect" data-i18n="chooseMoshaf">مجموعه تلاوت / روایت</label>
          <select id="moshafSelect"><option value="">ابتدا قاری را انتخاب کنید</option></select>
        </div>
      </div>
      <div style="display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap">
        <span id="moshafInfo" style="font-size:13px;color:var(--muted)">—</span>
        <button class="secondary small" id="retryReciters" type="button" data-i18n="refreshReciters">↻ بروزرسانی فهرست قاریان</button>
      </div>
      <div class="alert" id="reciterStatus">در حال اتصال به سرویس MP3Quran...</div>
    </div>
  </section>

  <section class="section" id="quran">
    <div class="section-head">
      <div><h2 data-i18n="quranTitle">قرآن کریم</h2><p data-i18n="quranSub">کارت‌های مستقل با قاب مشبک طلایی</p></div>
      <span class="pill" id="apiStatus" data-i18n="connecting">در حال اتصال...</span>
    </div>

    <div class="mashrabiya card">
      <div class="toolbar-grid">
        <div class="field">
          <label for="surahSelect" data-i18n="chooseSurah">انتخاب سوره</label>
          <select id="surahSelect"></select>
        </div>
        <div class="field">
          <label for="translationSelect" data-i18n="chooseTranslation">ترجمه</label>
          <select id="translationSelect">
            <option value="fa.ansarian">فارسی | انصاریان</option>
            <option value="en.sahih">English | Sahih International</option>
            <option value="ar.muyassar">العربية | التفسير الميسر</option>
            <option value="ru.kuliev">Русский | Кулиев</option>
            <option value="ur.jalandhry">اردو | جالندھری</option>
            <option value="tr.diyanet">Türkçe | Diyanet</option>
            <option value="fr.hamidullah">Français | Hamidullah</option>
            <option value="de.aburida">Deutsch | Abu Rida</option>
            <option value="id.indonesian">Indonesia | Indonesian</option>
          </select>
        </div>
        <div class="field">
          <label for="surahSearch" data-i18n="searchSurah">جست‌وجوی سوره</label>
          <input id="surahSearch" placeholder="نام یا شماره سوره...">
        </div>
        <div class="field">
          <label for="viewMode" data-i18n="displayMode">حالت نمایش</label>
          <select id="viewMode">
            <option value="both" data-i18n="modeBoth">عربی + ترجمه</option>
            <option value="arabic" data-i18n="modeArabic">فقط عربی</option>
            <option value="translation" data-i18n="modeTranslation">فقط ترجمه</option>
          </select>
        </div>
      </div>
      <div class="surah-chips" id="surahChips" aria-label="انتخاب سریع سوره"></div>
    </div>

    <div class="reader-grid">
      <aside class="mashrabiya surah-panel">
        <strong style="color:var(--gold2)" data-i18n="surahList">فهرست سوره‌ها</strong>
        <div id="surahList"></div>
      </aside>

      <div class="reader-stack">
        <div class="mashrabiya card">
          <div style="display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap">
            <div>
              <strong style="color:var(--gold2)" data-i18n="audioPlayerTitle">پخش‌کننده صوت</strong>
              <div id="nowPlayingLabel" style="font-size:12px;color:var(--muted)">آماده پخش با صدای محمد اللحیدان</div>
            </div>
            <span class="pill" id="audioBadge" data-i18n="ready">آماده</span>
          </div>
          <div class="audio-controls">
            <button id="playSurah" type="button">▶ <span data-i18n="playSurah">پخش سوره کامل</span></button>
            <button class="secondary" id="playAyah" type="button">▶ <span data-i18n="playAyah">پخش با قاری انتخاب‌شده</span></button>
            <button class="secondary" id="stopAudio" type="button">■ <span data-i18n="stop">توقف</span></button>
            <button class="secondary small" id="prevAyah" type="button">‹</button>
            <button class="secondary small" id="nextAyah" type="button">›</button>
          </div>
          <audio id="audioPlayer" controls preload="none"></audio>
          <div class="alert" id="audioStatus" aria-live="polite" data-i18n="audioHint">
            قاری پیش‌فرض محمد اللحیدان (MP3Quran) است؛ با تغییر قاری از فهرست، پخش به‌روز می‌شود.
          </div>
        </div>

        <div class="mashrabiya card bookmark-row">
          <div>
            <h3 id="surahHeading" style="margin:0;color:var(--gold2)">در حال آماده‌سازی...</h3>
            <div id="surahMeta" style="font-size:12px;color:var(--muted)"></div>
          </div>
          <button class="ghost small" id="bookmarkCurrent" type="button">☆ <span data-i18n="saveLastRead">ذخیره آخرین آیه</span></button>
        </div>

        <div class="ayah-list" id="ayahList"></div>
      </div>
    </div>
  </section>

  <section class="section" id="saved">
    <div class="section-head">
      <div><h2 data-i18n="savedTitle">نشانک و ادامه مطالعه</h2><p data-i18n="savedSub">ذخیره محلی در مرورگر</p></div>
    </div>
    <div class="mashrabiya card bookmark-row">
      <div>
        <strong id="savedLabel">هنوز نشانکی ذخیره نشده است.</strong>
        <div style="font-size:12px;color:var(--muted)" data-i18n="localOnly">فقط روی همین دستگاه ذخیره می‌شود.</div>
      </div>
      <button class="secondary" id="resumeReading" type="button" disabled data-i18n="resume">ادامه مطالعه</button>
    </div>
  </section>

  <section class="section" id="learn">
    <div class="section-head">
      <div><h2 data-i18n="learnTitle">یادگیری قرآن</h2><p data-i18n="learnSub">مقدمه‌ای برای شروع یادگیری</p></div>
    </div>
    <div class="feature-grid">
      <article class="mashrabiya card">
        <strong style="color:var(--gold2)" data-i18n="alphabetTitle">الفبای عربی</strong>
        <p style="margin:0;font-size:13px;color:var(--muted)" data-i18n="alphabetText">شکل حروف و نحوه پیوستن آن‌ها.</p>
        <button class="secondary small" type="button" onclick="showLesson('alphabet')" data-i18n="learnMore">مشاهده درس</button>
      </article>
      <article class="mashrabiya card">
        <strong style="color:var(--gold2)" data-i18n="tajweedTitle">مقدمه تجوید</strong>
        <p style="margin:0;font-size:13px;color:var(--muted)" data-i18n="tajweedText">مخارج حروف، مد و غنه.</p>
        <button class="secondary small" type="button" onclick="showLesson('tajweed')" data-i18n="learnMore">مشاهده درس</button>
      </article>
      <article class="mashrabiya card">
        <strong style="color:var(--gold2)" data-i18n="prayerTitle">آموزش نماز</strong>
        <p style="margin:0;font-size:13px;color:var(--muted)" data-i18n="prayerText">مرور کلی مراحل نماز.</p>
        <button class="secondary small" type="button" onclick="showLesson('prayer')" data-i18n="learnMore">مشاهده درس</button>
      </article>
    </div>
    <div class="mashrabiya card" id="lessonContent" hidden></div>
  </section>
</main>

<footer>
  <strong>NoorVerse | نور القرآن</strong> — تم مشبک طلایی و زمردی
</footer>

<script>
"use strict";
const QAPI = "https://api.alquran.cloud/v1";
const MAPI = "https://mp3quran.net/api/v3";
const DAILY_VERSES = ["94:5","94:6","2:286","3:139","13:28","29:69","55:13","65:3","73:20","93:3","17:82","24:35","39:53","49:13","57:4"];

const i18n = {
  fa:{navHome:"خانه",navReciters:"قاریان",navQuran:"قرآن و پخش صوت",navSaved:"نشانک",navLearn:"آموزش",heroTitle:"بگذار قرآن قلبت را روشن کند",heroText:"تلاوت کن، با صدای محمد اللحیدان و قاریان معتبر گوش بده و در پیام آیات تأمل کن.",openQuran:"باز کردن قرآن",chooseReciterBtn:"انتخاب قاری",dailyTitle:"آیه روز",dailySub:"آیه‌ای که هر روز به‌صورت خودکار تغییر می‌کند",shuffleDaily:"↻ آیه تصادفی دیگر",reciterTitle:"قاریان قرآن",reciterSub:"فهرست واقعی از سرویس MP3Quran (پیش‌فرض: محمد اللحیدان)",loading:"در حال دریافت...",searchReciter:"جست‌وجوی قاری",chooseReciter:"قاری",chooseMoshaf:"مجموعه تلاوت / روایت",refreshReciters:"↻ بروزرسانی فهرست قاریان",quranTitle:"قرآن کریم",quranSub:"کارت‌های مستقل با قاب مشبک طلایی",connecting:"در حال اتصال...",chooseSurah:"انتخاب سوره",chooseTranslation:"ترجمه",searchSurah:"جست‌وجوی سوره",displayMode:"حالت نمایش",modeBoth:"عربی + ترجمه",modeArabic:"فقط عربی",modeTranslation:"فقط ترجمه",surahList:"فهرست سوره‌ها",audioPlayerTitle:"پخش‌کننده صوت",ready:"آماده",playSurah:"پخش سوره کامل",playAyah:"پخش با قاری انتخاب‌شده",stop:"توقف",saveLastRead:"ذخیره آخرین آیه",audioHint:"قاری پیش‌فرض محمد اللحیدان (MP3Quran) است؛ با تغییر قاری از فهرست، پخش به‌روز می‌شود.",savedTitle:"نشانک و ادامه مطالعه",savedSub:"ذخیره محلی در مرورگر",localOnly:"فقط روی همین دستگاه ذخیره می‌شود.",resume:"ادامه مطالعه",learnTitle:"یادگیری قرآن",learnSub:"مقدمه‌ای برای شروع یادگیری",alphabetTitle:"الفبای عربی",alphabetText:"شکل حروف و نحوه پیوستن آن‌ها.",tajweedTitle:"مقدمه تجوید",tajweedText:"مخارج حروف، مد و غنه.",prayerTitle:"آموزش نماز",prayerText:"مرور کلی مراحل نماز.",learnMore:"مشاهده درس"},
  en:{navHome:"Home",navReciters:"Reciters",navQuran:"Quran & Audio",navSaved:"Bookmarks",navLearn:"Learn",heroTitle:"Let the Quran Light Your Heart",heroText:"Read, listen to Mohammad Al-Lohaidan and trusted reciters, and reflect.",openQuran:"Open Quran",chooseReciterBtn:"Choose Reciter",dailyTitle:"Verse of the Day",dailySub:"Changes automatically every day",shuffleDaily:"↻ Another verse",reciterTitle:"Quran Reciters",reciterSub:"Live MP3Quran list (Default: Mohammad Al-Lohaidan)",loading:"Loading...",searchReciter:"Search reciter",chooseReciter:"Reciter",chooseMoshaf:"Moshaf / Riwayah",refreshReciters:"↻ Refresh Reciters",quranTitle:"The Holy Quran",quranSub:"Independent mashrabiya cards",connecting:"Connecting...",chooseSurah:"Surah",chooseTranslation:"Translation",searchSurah:"Search surah",displayMode:"Display",modeBoth:"Arabic + Translation",modeArabic:"Arabic only",modeTranslation:"Translation only",surahList:"Surahs",audioPlayerTitle:"Audio Player",ready:"Ready",playSurah:"Play Full Surah",playAyah:"Play Selected Reciter",stop:"Stop",saveLastRead:"Save ayah",audioHint:"Default reciter is Mohammad Al-Lohaidan via MP3Quran.",savedTitle:"Bookmarks",savedSub:"Stored locally",localOnly:"Saved only on this device.",resume:"Resume",learnTitle:"Learn Quran",learnSub:"Getting started",alphabetTitle:"Arabic Alphabet",alphabetText:"Letter forms and joining.",tajweedTitle:"Tajweed Intro",tajweedText:"Makhraj, madd, and ghunnah.",prayerTitle:"Prayer Guide",prayerText:"Overview of prayer steps.",learnMore:"View lesson"},
  ar:{navHome:"الرئيسية",navReciters:"القراء",navQuran:"القرآن والصوت",navSaved:"المحفوظات",navLearn:"التعلم",heroTitle:"دع القرآن ينير قلبك",heroText:"اقرأ واستمع إلى محمد اللحيدان وكبار القراء.",openQuran:"فتح القرآن",chooseReciterBtn:"اختيار القارئ",dailyTitle:"آية اليوم",dailySub:"تتغير تلقائيًا كل يوم",shuffleDaily:"↻ آية عشوائية",reciterTitle:"قراء القرآن",reciterSub:"قائمة MP3Quran (الافتراضي: محمد اللحیدان)",loading:"جارٍ التحميل...",searchReciter:"بحث عن قاری",chooseReciter:"القارئ",chooseMoshaf:"المصحف / الرواية",refreshReciters:"↻ تحديث القراء",quranTitle:"القرآن الكريم",quranSub:"بطاقات مستقلة بإطار ذهبي",connecting:"جارٍ الاتصال...",chooseSurah:"السورة",chooseTranslation:"الترجمة",searchSurah:"بحث عن سورة",displayMode:"العرض",modeBoth:"عربي + ترجمة",modeArabic:"عربي فقط",modeTranslation:"ترجمة فقط",surahList:"السور",audioPlayerTitle:"مشغل الصوت",ready:"جاهز",playSurah:"تشغيل السورة كاملة",playAyah:"تشغيل بالقارئ المختار",stop:"إيقاف",saveLastRead:"حفظ الآية",audioHint:"القارئ الافتراضي محمد اللحیدان عبر MP3Quran.",savedTitle:"الإشارات",savedSub:"محفوظ محليًا",localOnly:"على هذا الجهاز فقط.",resume:"متابعة",learnTitle:"تعلم القرآن",learnSub:"مقدمة",alphabetTitle:"الحروف العربية",alphabetText:"أشكال الحروف واتصالها.",tajweedTitle:"مقدمة التجويد",tajweedText:"المخارج والمد والغنة.",prayerTitle:"تعليم الصلاة",prayerText:"نظرة عامة.",learnMore:"عرض الدرس"},
  ru:{navHome:"Главная",navReciters:"Чтецы",navQuran:"Коран и аудио",navSaved:"Закладки",navLearn:"Обучение",heroTitle:"Пусть Коран осветит сердце",heroText:"Слушайте Мухаммада аль-Люхайдана и других чтецов.",openQuran:"Открыть Коран",chooseReciterBtn:"Выбрать чтеца",dailyTitle:"Аят дня",dailySub:"Меняется каждый день",shuffleDaily:"↻ Другой аят",reciterTitle:"Чтецы",reciterSub:"MP3Quran (по умолчанию: аль-Люхайдан)",loading:"Загрузка...",searchReciter:"Поиск",chooseReciter:"Чтец",chooseMoshaf:"Мусхаф",refreshReciters:"↻ Обновить",quranTitle:"Коран",quranSub:"Карточки в стиле машрабия",connecting:"Подключение...",chooseSurah:"Сура",chooseTranslation:"Перевод",searchSurah:"Поиск суры",displayMode:"Вид",modeBoth:"Арабский + перевод",modeArabic:"Только арабский",modeTranslation:"Только перевод",surahList:"Суры",audioPlayerTitle:"Плеер",ready:"Готово",playSurah:"Слушать суру",playAyah:"Слушать выбранного",stop:"Стоп",saveLastRead:"Сохранить",audioHint:"По умолчанию — аль-Люхайдан (MP3Quran).",savedTitle:"Закладки",savedSub:"Локально",localOnly:"Только на устройстве.",resume:"Продолжить",learnTitle:"Обучение",learnSub:"Введение",alphabetTitle:"Алфавит",alphabetText:"Формы букв.",tajweedTitle:"Таджвид",tajweedText:"Махаридж и мадд.",prayerTitle:"Намаз",prayerText:"Обзор.",learnMore:"Открыть"},
  tr:{navHome:"Ana Sayfa",navReciters:"Hafızlar",navQuran:"Kur'an ve Ses",navSaved:"Yer İmleri",navLearn:"Öğren",heroTitle:"Kur'an kalbini aydınlatsın",heroText:"Muhammed el-Luhaydan ve diğer hafızları dinleyin.",openQuran:"Kur'an'ı Aç",chooseReciterBtn:"Hafız Seç",dailyTitle:"Günün Ayeti",dailySub:"Her gün değişir",shuffleDaily:"↻ Başka ayet",reciterTitle:"Hafızlar",reciterSub:"MP3Quran (Varsayılan: el-Luhaydan)",loading:"Yükleniyor...",searchReciter:"Ara",chooseReciter:"Hafız",chooseMoshaf:"Mushaf",refreshReciters:"↻ Yenile",quranTitle:"Kur'an",quranSub:"Bağımsız kartlar",connecting:"Bağlanıyor...",chooseSurah:"Sure",chooseTranslation:"Meal",searchSurah:"Sure ara",displayMode:"Görünüm",modeBoth:"Arapça + Meal",modeArabic:"Sadece Arapça",modeTranslation:"Sadece Meal",surahList:"Sureler",audioPlayerTitle:"Oynatıcı",ready:"Hazır",playSurah:"Sureyi Oynat",playAyah:"Seçili Hafızla",stop:"Durdur",saveLastRead:"Kaydet",audioHint:"Varsayılan hafız el-Luhaydan (MP3Quran).",savedTitle:"Yer İmleri",savedSub:"Yerel kayıt",localOnly:"Bu cihazda saklanır.",resume:"Devam",learnTitle:"Öğren",learnSub:"Giriş",alphabetTitle:"Alfabe",alphabetText:"Harf biçimleri.",tajweedTitle:"Tecvid",tajweedText:"Mahreç ve med.",prayerTitle:"Namaz",prayerText:"Genel özet.",learnMore:"Gör"},
  ur:{navHome:"گھر",navReciters:"قاری",navQuran:"قرآن و آڈیو",navSaved:"بک مارکس",navLearn:"سیکھیں",heroTitle:"قرآن دل کو روشن کرے",heroText:"محمد اللحیدان کی تلاوت سنیں۔",openQuran:"قرآن کھولیں",chooseReciterBtn:"قاری",dailyTitle:"آج کی آیت",dailySub:"روزانہ بدلتی ہے",shuffleDaily:"↻ نئی آیت",reciterTitle:"قاری",reciterSub:"MP3Quran (ڈیفالٹ: محمد اللحیدان)",loading:"لوڈ...",searchReciter:"تلاش",chooseReciter:"قاری",chooseMoshaf:"مصحف",refreshReciters:"↻ تازہ",quranTitle:"قرآن",quranSub:"الگ کارڈز",connecting:"ربط...",chooseSurah:"سورۃ",chooseTranslation:"ترجمہ",searchSurah:"سورۃ تلاش",displayMode:"نمائش",modeBoth:"عربی + ترجمہ",modeArabic:"صرف عربی",modeTranslation:"صرف ترجمہ",surahList:"سورتیں",audioPlayerTitle:"پلیئر",ready:"تیار",playSurah:"مکمل سورۃ",playAyah:"منتخب قاری",stop:"روکیں",saveLastRead:"محفوظ",audioHint:"ڈیفالٹ محمد اللحیدان۔",savedTitle:"بک مارکس",savedSub:"مقامی",localOnly:"اسی ڈیوائس پر۔",resume:"جاری",learnTitle:"سیکھیں",learnSub:"تعارف",alphabetTitle:"حروف",alphabetText:"اشکال۔",tajweedTitle:"تجوید",tajweedText:"مخارج۔",prayerTitle:"نماز",prayerText:"خلاصہ۔",learnMore:"دیکھیں"},
  fr:{navHome:"Accueil",navReciters:"Récitateurs",navQuran:"Coran",navSaved:"Signets",navLearn:"Apprendre",heroTitle:"Que le Coran éclaire votre cœur",heroText:"Écoutez Mohammad Al-Lohaidan.",openQuran:"Ouvrir",chooseReciterBtn:"Récitateur",dailyTitle:"Verset du jour",dailySub:"Quotidien",shuffleDaily:"↻ Autre verset",reciterTitle:"Récitateurs",reciterSub:"MP3Quran",loading:"Chargement...",searchReciter:"Recherche",chooseReciter:"Récitateur",chooseMoshaf:"Moshaf",refreshReciters:"↻ Actualiser",quranTitle:"Coran",quranSub:"Cartes",connecting:"Connexion...",chooseSurah:"Sourate",chooseTranslation:"Traduction",searchSurah:"Chercher",displayMode:"Affichage",modeBoth:"Arabe + Traduction",modeArabic:"Arabe",modeTranslation:"Traduction",surahList:"Sourates",audioPlayerTitle:"Audio",ready:"Prêt",playSurah:"Sourate complète",playAyah:"Récitateur choisi",stop:"Stop",saveLastRead:"Enregistrer",audioHint:"Par défaut : Al-Lohaidan.",savedTitle:"Signets",savedSub:"Local",localOnly:"Sur cet appareil.",resume:"Reprendre",learnTitle:"Apprendre",learnSub:"Intro",alphabetTitle:"Alphabet",alphabetText:"Lettres.",tajweedTitle:"Tajwid",tajweedText:"Règles.",prayerTitle:"Prière",prayerText:"Aperçu.",learnMore:"Voir"},
  de:{navHome:"Start",navReciters:"Rezitatoren",navQuran:"Koran",navSaved:"Lesezeichen",navLearn:"Lernen",heroTitle:"Koran erleuchtet das Herz",heroText:"Mit Mohammad Al-Lohaidan.",openQuran:"Öffnen",chooseReciterBtn:"Rezitator",dailyTitle:"Vers des Tages",dailySub:"Täglich",shuffleDaily:"↻ Zufällig",reciterTitle:"Rezitatoren",reciterSub:"MP3Quran",loading:"Lädt...",searchReciter:"Suche",chooseReciter:"Rezitator",chooseMoshaf:"Moshaf",refreshReciters:"↻ Neu laden",quranTitle:"Koran",quranSub:"Karten",connecting:"Verbinde...",chooseSurah:"Sure",chooseTranslation:"Übersetzung",searchSurah:"Suchen",displayMode:"Ansicht",modeBoth:"Arabisch + Übersetzung",modeArabic:"Arabisch",modeTranslation:"Übersetzung",surahList:"Suren",audioPlayerTitle:"Audio",ready:"Bereit",playSurah:"Ganze Sure",playAyah:"Gewählter",stop:"Stopp",saveLastRead:"Speichern",audioHint:"Standard: Al-Lohaidan.",savedTitle:"Lesezeichen",savedSub:"Lokal",localOnly:"Nur hier.",resume:"Fortsetzen",learnTitle:"Lernen",learnSub:"Intro",alphabetTitle:"Alphabet",alphabetText:"Buchstaben.",tajweedTitle:"Tajwid",tajweedText:"Regeln.",prayerTitle:"Gebet",prayerText:"Überblick.",learnMore:"Öffnen"},
  id:{navHome:"Beranda",navReciters:"Qari",navQuran:"Al-Qur'an",navSaved:"Penanda",navLearn:"Belajar",heroTitle:"Al-Qur'an menerangi hati",heroText:"Bersama Mohammad Al-Lohaidan.",openQuran:"Buka",chooseReciterBtn:"Pilih Qari",dailyTitle:"Ayat Hari Ini",dailySub:"Harian",shuffleDaily:"↻ Acak",reciterTitle:"Qari",reciterSub:"MP3Quran",loading:"Memuat...",searchReciter:"Cari",chooseReciter:"Qari",chooseMoshaf:"Mushaf",refreshReciters:"↻ Muat Ulang",quranTitle:"Al-Qur'an",quranSub:"Kartu",connecting:"Menghubungkan...",chooseSurah:"Surah",chooseTranslation:"Terjemahan",searchSurah:"Cari",displayMode:"Tampilan",modeBoth:"Arab + Terjemahan",modeArabic:"Arab",modeTranslation:"Terjemahan",surahList:"Surah",audioPlayerTitle:"Audio",ready:"Siap",playSurah:"Surah Penuh",playAyah:"Qari Terpilih",stop:"Berhenti",saveLastRead:"Simpan",audioHint:"Default: Al-Lohaidan.",savedTitle:"Penanda",savedSub:"Lokal",localOnly:"Di perangkat ini.",resume:"Lanjutkan",learnTitle:"Belajar",learnSub:"Intro",alphabetTitle:"Alfabet",alphabetText:"Huruf.",tajweedTitle:"Tajwid",tajweedText:"Aturan.",prayerTitle:"Shalat",prayerText:"Ringkasan.",learnMore:"Lihat"}
};

const $ = id => document.getElementById(id);
const state = { surahs:[], surah:1, ayahs:[], reciters:[], filtered:[], reciter:null, moshaf:null, selectedAyah:1, defaultReciter:null, token:0 };

function applyLang(){
  const l = $("uiLanguage").value;
  document.documentElement.lang = l;
  document.documentElement.dir = ["fa","ar","ur"].includes(l) ? "rtl" : "ltr";
  const d = i18n[l] || i18n.fa;
  document.querySelectorAll("[data-i18n]").forEach(el=>{ if (d[el.dataset.i18n]) el.textContent = d[el.dataset.i18n]; });
  localStorage.setItem("nv-lang", l);
}
$("uiLanguage").value = localStorage.getItem("nv-lang") || "fa";
$("uiLanguage").addEventListener("change", applyLang);
applyLang();

if (localStorage.getItem("nv-theme") === "light") document.body.classList.add("light");
$("themeToggle").addEventListener("click", ()=>{
  document.body.classList.toggle("light");
  localStorage.setItem("nv-theme", document.body.classList.contains("light") ? "light" : "dark");
});

function setAlert(id, msg, cls=""){ const el=$(id); el.className="alert "+cls; el.textContent=msg; }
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

function getDailyRef(random=false){
  const day = new Date().toISOString().slice(0,10);
  const saved = JSON.parse(localStorage.getItem("nv-daily")||"null");
  if (!random && saved?.day===day && saved.ref) return saved.ref;
  const idx = random ? Math.floor(Math.random()*DAILY_VERSES.length) : Math.floor(Date.now()/86400000)%DAILY_VERSES.length;
  const ref = DAILY_VERSES[idx];
  localStorage.setItem("nv-daily", JSON.stringify({day,ref}));
  return ref;
}
async function loadDaily(random=false){
  const ref = getDailyRef(random);
  try{
    const [ar,tr] = await Promise.all([
      fetchJSON(`${QAPI}/ayah/${ref}/quran-uthmani`),
      fetchJSON(`${QAPI}/ayah/${ref}/${$("translationSelect").value}`)
    ]);
    $("dailyArabic").textContent = ar.data.text;
    $("dailyTranslation").textContent = tr.data.text;
    $("dailyRef").textContent = `${ar.data.surah.name} • آیه ${ar.data.numberInSurah}`;
  }catch{ $("dailyTranslation").textContent = "عدم دسترسی موقت به آیه روز"; }
}
$("shuffleDaily").addEventListener("click", ()=>loadDaily(true));

function getSaved(){ try{ return JSON.parse(localStorage.getItem("nv-bookmark")||"null"); }catch{ return null; } }
function updateSavedUI(){
  const b = getSaved();
  $("savedLabel").textContent = b ? `${b.surahName} • آیه ${b.ayah}` : "هنوز نشانکی ذخیره نشده است.";
  $("resumeReading").disabled = !b;
}
function saveBookmark(ayah){
  const s = state.surahs.find(x=>x.number===state.surah);
  localStorage.setItem("nv-bookmark", JSON.stringify({surah:state.surah,surahName:s?.name||`سوره ${state.surah}`,ayah}));
  state.selectedAyah = ayah; updateSavedUI();
}
$("bookmarkCurrent").addEventListener("click", ()=>saveBookmark(state.selectedAyah));
$("resumeReading").addEventListener("click", ()=>{ const b=getSaved(); if(b) openSurah(b.surah,b.ayah); });
updateSavedUI();

async function loadSurahs(){
  try{
    const j = await fetchJSON(`${QAPI}/surah`);
    state.surahs = j.data || [];
    $("surahSelect").replaceChildren();
    state.surahs.forEach(s=>{
      const o=document.createElement("option"); o.value=s.number; o.textContent=`${s.number}. ${s.name} (${s.englishName})`;
      $("surahSelect").append(o);
    });
    $("apiStatus").textContent="متصل"; $("apiStatus").className="pill ok";
    renderSurahs();
    const b = getSaved();
    await openSurah(b?.surah || 1, b?.ayah || 1);
  }catch(e){
    $("apiStatus").textContent="قطع ارتباط"; $("apiStatus").className="pill error";
    setAlert("audioStatus","خطا در دریافت سوره‌ها: "+e.message,"error");
  }
}
function renderSurahs(){
  const q = $("surahSearch").value.trim().toLowerCase();
  const list = state.surahs.filter(s=>String(s.number)===q || s.name.includes(q) || s.englishName.toLowerCase().includes(q));
  const box = $("surahList"); box.replaceChildren();
  const chips = $("surahChips"); chips.replaceChildren();
  list.forEach(s=>{
    const b = document.createElement("button"); b.type="button";
    b.className="surah-row"+(s.number===state.surah?" active":"");
    b.innerHTML=`<span>${s.number}. ${s.englishName}</span><span class="ar">${s.name}</span>`;
    b.addEventListener("click",()=>openSurah(s.number,1));
    box.append(b);

    const c = document.createElement("button"); c.type="button";
    c.className="surah-chip"+(s.number===state.surah?" active":"");
    c.textContent=`${s.number}. ${s.name}`;
    c.addEventListener("click",()=>openSurah(s.number,1));
    chips.append(c);
  });
}
$("surahSearch").addEventListener("input",renderSurahs);
$("surahSelect").addEventListener("change",e=>openSurah(Number(e.target.value),1));
$("translationSelect").addEventListener("change",()=>{ openSurah(state.surah,state.selectedAyah); loadDaily(false); });
$("viewMode").addEventListener("change",renderAyahs);

async function openSurah(num, focus=1){
  const tk = ++state.token; state.surah = num; state.selectedAyah = focus;
  $("surahSelect").value = num; renderSurahs();
  try{
    const ed = $("translationSelect").value;
    const [ar,tr] = await Promise.all([
      fetchJSON(`${QAPI}/surah/${num}/quran-uthmani`),
      fetchJSON(`${QAPI}/surah/${num}/${ed}`)
    ]);
    if (tk!==state.token) return;
    state.ayahs = ar.data.ayahs.map((a,i)=>({number:a.numberInSurah,arabic:a.text,translation:tr.data.ayahs[i]?.text||""}));
    $("surahHeading").textContent = `${ar.data.name} • ${ar.data.englishName}`;
    $("surahMeta").textContent = `${ar.data.numberOfAyahs} آیه`;
    renderAyahs();
  }catch(e){ setAlert("audioStatus","خطا در بارگذاری سوره: "+e.message,"error"); }
}
function renderAyahs(){
  const box = $("ayahList"); box.replaceChildren(); const mode = $("viewMode").value;
  state.ayahs.forEach(a=>{
    const c = document.createElement("article");
    c.className="mashrabiya ayah-card"+(a.number===state.selectedAyah?" active":"");
    c.id="ayah-"+a.number;
    c.innerHTML=`<span class="ayah-num">${a.number}</span>`+
      (mode!=="translation"?`<div class="arabic">${a.arabic}</div>`:"")+
      (mode!=="arabic"?`<p class="translation-text">${a.translation}</p>`:"")+
      `<div class="ayah-actions"><button type="button" class="secondary small">▶</button><button type="button" class="ghost small">☆</button></div>`;
    const [pBtn,sBtn] = c.querySelectorAll("button");
    pBtn.addEventListener("click",()=>{ state.selectedAyah=a.number; playWithActiveReciter(); });
    sBtn.addEventListener("click",()=>saveBookmark(a.number));
    box.append(c);
  });
}

function isLohaidan(name){
  const n=(name||"").toLowerCase();
  return n.includes("اللحيدان")||n.includes("اللحیدان")||n.includes("lohaidan")||n.includes("luhaidan");
}
async function loadReciters(){
  setAlert("reciterStatus","در حال دریافت فهرست قاریان از MP3Quran...");
  try{
    const j = await fetchJSON(`${MAPI}/reciters?language=ar`);
    const list = Array.isArray(j.reciters)?j.reciters:[];
    if (!list.length) throw new Error("فهرست خالی است");
    state.reciters = list; state.filtered = list;
    state.defaultReciter = list.find(r=>isLohaidan(r.name)) || null;
    $("reciterCount").textContent = `${list.length} قاری`; $("reciterCount").className="pill ok";
    fillReciters(list);
    const idx = state.defaultReciter ? list.indexOf(state.defaultReciter) : 0;
    $("reciterSelect").value = String(idx);
    selectReciter(idx);
    setAlert("reciterStatus",`قاری پیش‌فرض: ${state.filtered[idx]?.name || ""}`,"ok");
  }catch(e){
    $("reciterCount").textContent="خطای سرویس"; $("reciterCount").className="pill error";
    setAlert("reciterStatus","سرویس قاریان در دسترس نیست: "+e.message,"error");
  }
}
function fillReciters(list){
  const s=$("reciterSelect"); s.replaceChildren();
  list.forEach((r,i)=>{ const o=document.createElement("option"); o.value=i; o.textContent=r.name; s.append(o); });
}
function selectReciter(idx){
  state.reciter = state.filtered[idx] || null;
  const mSel=$("moshafSelect"); mSel.replaceChildren();
  const ms = state.reciter?.moshaf || [];
  ms.forEach((m,i)=>{ const o=document.createElement("option"); o.value=i; o.textContent=m.name; mSel.append(o); });
  state.moshaf = ms[0] || null;
  $("moshafInfo").textContent = state.moshaf ? `${state.moshaf.name}` : "مجموعه صوتی موجود نیست";
}
$("reciterSearch").addEventListener("input",()=>{
  const q=$("reciterSearch").value.trim().toLowerCase();
  state.filtered = q ? state.reciters.filter(r=>(r.name||"").toLowerCase().includes(q)) : state.reciters;
  fillReciters(state.filtered);
  if(state.filtered.length) selectReciter(0);
});
$("reciterSelect").addEventListener("change",e=>selectReciter(Number(e.target.value)));
$("moshafSelect").addEventListener("change",e=>{ state.moshaf = state.reciter?.moshaf?.[Number(e.target.value)] || null; });
$("retryReciters").addEventListener("click",loadReciters);

async function playWithActiveReciter(){
  const r = state.reciter || state.defaultReciter;
  const m = state.moshaf || state.defaultReciter?.moshaf?.[0];
  if (!m?.server){ setAlert("audioStatus","قاری یا مجموعه صوتی در دسترس نیست.","error"); return; }
  const allowed = (m.surah_list||"").split(",").filter(Boolean);
  if (allowed.length && !allowed.includes(String(state.surah))){
    setAlert("audioStatus","این سوره در مجموعه قاری انتخاب‌شده موجود نیست.","warn"); return;
  }
  const url = m.server.replace(/\/?$/,"/") + pad3(state.surah) + ".mp3";
  const a = $("audioPlayer"); a.src = url;
  $("nowPlayingLabel").textContent = `سوره ${state.surah} • ${r?.name || ""}`;
  try{ await a.play(); $("audioBadge").textContent="در حال پخش"; $("audioBadge").className="pill ok"; setAlert("audioStatus",`در حال پخش با صدای ${r?.name}`,"ok"); }
  catch{ $("audioBadge").textContent="خطا"; $("audioBadge").className="pill error"; setAlert("audioStatus","خطا در پخش صوت.","error"); }
}
$("playSurah").addEventListener("click",playWithActiveReciter);
$("playAyah").addEventListener("click",playWithActiveReciter);
$("stopAudio").addEventListener("click",()=>{ const a=$("audioPlayer"); a.pause(); a.removeAttribute("src"); a.load(); $("audioBadge").textContent="متوقف"; });
$("prevAyah").addEventListener("click",()=>{ state.selectedAyah=Math.max(1,state.selectedAyah-1); renderAyahs(); });
$("nextAyah").addEventListener("click",()=>{ state.selectedAyah=Math.min(state.ayahs.length||1,state.selectedAyah+1); renderAyahs(); });
$("audioPlayer").addEventListener("error",()=>{ if($("audioPlayer").getAttribute("src")) setAlert("audioStatus","فایل صوتی بارگذاری نشد یا سرور قطع است.","error"); });

const lessons={
  alphabet:"<strong>الفبای عربی:</strong> ۲۸ حرف با شکل‌های متفاوت در آغاز، وسط و پایان کلمه.",
  tajweed:"<strong>مقدمه تجوید:</strong> مخارج حروف، مد و غنه.",
  prayer:"<strong>آموزش نماز:</strong> نیت، تکبیرةالاحرام، قرائت، رکوع، سجده، تشهد و سلام."
};
function showLesson(k){ const b=$("lessonContent"); b.innerHTML=lessons[k]||""; b.hidden=false; }

loadDaily(false); loadSurahs(); loadReciters();
</script>
</body>
</html>
