<!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#09271f">
<meta name="description" content="NoorVerse: قرآن کریم، ترجمه‌ها، تلاوت قاریان و آموزش مقدماتی">
<title>NoorVerse | نور القرآن</title>
<style>
:root{
  --bg:#061a15;
  --surface:#0d2a22;
  --surface2:#13382d;
  --surface3:#1b4739;
  --text:#f6f2e8;
  --muted:#b4c6bc;
  --gold:#d8b66a;
  --gold2:#f2db9e;
  --line:rgba(255,255,255,0.12);
  --gold-line:rgba(216,182,106,0.35);
  --shadow:0 16px 42px rgba(0,0,0,0.32);
  --danger:#ff9f94;
  --danger-bg:rgba(255,107,90,0.12);
  --ok:#9be2b2;
  --ok-bg:rgba(76,195,117,0.12);
  --warn:#ffd580;
  --warn-bg:rgba(255,193,7,0.12);
  --radius:20px;
  --max:1200px;
}
body.light{
  --bg:#f3f0e6;
  --surface:#fffdf8;
  --surface2:#ece6d8;
  --surface3:#e2dac8;
  --text:#1f3329;
  --muted:#5f7066;
  --gold:#9a712a;
  --gold2:#7a5516;
  --line:rgba(31,51,41,0.14);
  --gold-line:rgba(154,113,42,0.35);
  --shadow:0 12px 30px rgba(59,52,32,0.09);
  --danger:#a22b1e;
  --danger-bg:rgba(162,43,30,0.09);
  --ok:#1f6e3b;
  --ok-bg:rgba(31,110,59,0.09);
  --warn:#8a5a00;
  --warn-bg:rgba(138,90,0,0.09);
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  margin:0;
  background:radial-gradient(circle at top right,rgba(216,182,106,0.06),transparent 35%),var(--bg);
  color:var(--text);
  font-family:Tahoma,Arial,sans-serif;
  line-height:1.65;
  transition:background .2s,color .2s;
}
button,input,select{font:inherit}
button{
  cursor:pointer;border:0;border-radius:12px;padding:10px 15px;
  background:var(--gold);color:#14241c;font-weight:700;
  transition:transform .15s,opacity .15s,background .15s;
}
button:hover:not(:disabled){transform:translateY(-1px)}
button:disabled{opacity:.45;cursor:not-allowed;transform:none}
button.secondary{background:var(--surface2);color:var(--text);border:1px solid var(--line)}
button.ghost{background:transparent;color:var(--gold2);border:1px solid var(--gold-line)}
button.small{padding:7px 11px;font-size:12px;border-radius:10px}
input,select{
  width:100%;min-width:0;background:var(--bg);color:var(--text);
  border:1px solid var(--line);border-radius:12px;padding:10px 12px;
}
:focus-visible{outline:2px solid var(--gold);outline-offset:2px}

header{
  position:sticky;top:0;z-index:30;
  background:color-mix(in srgb,var(--bg) 90%,transparent);
  backdrop-filter:blur(14px);border-bottom:1px solid var(--line);
}
.header-inner{
  max-width:var(--max);margin:auto;padding:12px 20px;
  display:flex;align-items:center;gap:18px;justify-content:space-between;flex-wrap:wrap;
}
.brand{display:flex;align-items:center;gap:11px;text-decoration:none;color:inherit}
.brand-mark{
  width:42px;height:42px;border:1px solid var(--gold);border-radius:50%;
  display:grid;place-items:center;color:var(--gold2);font-size:23px;
  background:rgba(216,182,106,0.08);
}
.brand-name{font-weight:800;color:var(--gold2);font-size:19px;line-height:1.15}
.brand-sub{font-size:11px;color:var(--muted)}
nav{display:flex;gap:16px;flex-wrap:wrap}
nav a{text-decoration:none;color:var(--muted);font-size:13px;padding:4px 2px}
nav a:hover{color:var(--gold2)}
.header-actions{display:flex;gap:8px;align-items:center}
.header-actions select{width:auto;max-width:138px;padding:8px 10px}

main{max-width:var(--max);margin:auto;padding:24px 20px 60px;display:flex;flex-direction:column;gap:28px}

.hero{
  position:relative;overflow:hidden;border:1px solid var(--gold-line);border-radius:26px;
  padding:42px 24px;text-align:center;
  background:radial-gradient(circle at 15% 15%,rgba(216,182,106,0.18),transparent 30%),linear-gradient(125deg,#134233,#09271f 64%,#46381e);
  box-shadow:var(--shadow);
}
.hero:after{content:"☾";position:absolute;left:6%;top:-40px;font-size:170px;color:rgba(240,217,156,0.09);pointer-events:none}
.hero-kicker{color:#f0d99c;letter-spacing:1.5px;font-size:13px}
.hero h1{font-size:clamp(25px,4.5vw,40px);line-height:1.3;color:#f5dfaa;margin:10px 0}
.hero p{max-width:620px;margin:0 auto 18px;color:#e4e9df}
.hero-actions{display:flex;justify-content:center;gap:10px;flex-wrap:wrap}
.hero .secondary{background:rgba(255,255,255,0.1);color:#fff;border-color:rgba(255,255,255,0.28)}

.section{scroll-margin-top:95px;display:flex;flex-direction:column;gap:14px}
.section-head{display:flex;justify-content:space-between;align-items:flex-end;gap:12px;flex-wrap:wrap}
.section-head h2{margin:0;color:var(--gold2);font-size:21px}
.section-head p{margin:2px 0 0;color:var(--muted);font-size:12px}
.card{
  background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);
  padding:18px;box-shadow:var(--shadow);
}
.card.gold-border{border-color:var(--gold-line)}
.pill{
  display:inline-flex;align-items:center;gap:6px;padding:5px 11px;
  border:1px solid var(--line);border-radius:99px;color:var(--muted);font-size:12px;background:var(--surface2);
}
.pill.ok{color:var(--ok);border-color:rgba(155,226,178,0.35);background:var(--ok-bg)}
.pill.error{color:var(--danger);border-color:rgba(255,159,148,0.35);background:var(--danger-bg)}

.alert{
  padding:11px 14px;border-radius:12px;font-size:13px;line-height:1.6;
  border:1px solid transparent;display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;
}
.alert.info{background:var(--surface2);border-color:var(--line);color:var(--muted)}
.alert.error{background:var(--danger-bg);border-color:rgba(255,159,148,0.4);color:var(--danger)}
.alert.ok{background:var(--ok-bg);border-color:rgba(155,226,178,0.4);color:var(--ok)}
.alert.warn{background:var(--warn-bg);border-color:rgba(255,213,128,0.4);color:var(--warn)}

.daily{text-align:center;background:linear-gradient(145deg,var(--surface),var(--surface2));display:flex;flex-direction:column;gap:10px;align-items:center}
.arabic{
  font-family:"Noto Naskh Arabic","Amiri","Traditional Arabic",serif;
  font-size:clamp(24px,3.6vw,34px);line-height:2.1;color:var(--gold2);direction:rtl;
}
.translation-text{color:var(--muted);line-height:1.95;margin:0 auto;max-width:820px;font-size:15px}

.toolbar-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px}
.field{display:flex;flex-direction:column;gap:6px}
.field label{font-size:12px;color:var(--muted)}

.reader-grid{display:grid;grid-template-columns:290px minmax(0,1fr);gap:16px;align-items:start}
.surah-panel{max-height:700px;overflow:auto;display:flex;flex-direction:column;gap:10px}
.surah-list{display:flex;flex-direction:column;gap:5px}
.surah-row{
  display:flex;align-items:center;justify-content:space-between;gap:8px;
  text-align:start;padding:10px 12px;border-radius:12px;
  background:transparent;color:var(--text);border:1px solid transparent;font-weight:400;width:100%;
}
.surah-row:hover,.surah-row.active{background:var(--surface2);border-color:var(--gold-line)}
.surah-row .surah-meta{display:flex;flex-direction:column}
.surah-row small{color:var(--muted);font-size:11px}
.surah-row .surah-ar{color:var(--gold2);font-family:serif;font-size:16px}

.reader-stack{display:flex;flex-direction:column;gap:14px}
.reader-top{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
.reader-top h3{margin:0;color:var(--gold2);font-size:20px}
.ayah-list{display:flex;flex-direction:column;gap:12px}
.ayah-card{
  background:var(--surface2);border:1px solid var(--line);border-radius:16px;
  padding:16px;text-align:center;transition:border-color .2s,background .2s;
}
.ayah-card.active{border-color:var(--gold);background:color-mix(in srgb,var(--surface2) 85%,var(--gold) 15%)}
.ayah-num{
  display:inline-grid;place-items:center;min-width:30px;height:30px;
  border:1px solid var(--gold);border-radius:50%;color:var(--gold2);font-size:12px;margin-bottom:8px;
}
.ayah-actions{display:flex;justify-content:center;gap:8px;flex-wrap:wrap;margin-top:10px}

.audio-panel{
  background:linear-gradient(155deg,var(--surface2),var(--surface));
  border:1px solid var(--gold-line);display:flex;flex-direction:column;gap:12px;
}
.audio-head{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
.audio-head strong{color:var(--gold2)}
.audio-controls{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.audio-panel audio{width:100%;height:42px;border-radius:10px}

.reciter-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px}
.reciter-meta-card{
  display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;
  background:var(--surface2);border:1px solid var(--line);border-radius:14px;padding:12px 14px;
}

.feature-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:14px}
.feature{display:flex;flex-direction:column;justify-content:space-between;gap:10px}
.feature h3{color:var(--gold2);margin:0}
.feature p{font-size:13px;color:var(--muted);margin:0}
.bookmark-row{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap}
.empty{padding:26px;text-align:center;color:var(--muted);font-size:14px}

footer{border-top:1px solid var(--line);text-align:center;padding:28px 18px;color:var(--muted);font-size:12px;margin-top:10px}
.toast{
  position:fixed;bottom:18px;left:50%;transform:translateX(-50%);
  background:var(--surface3);border:1px solid var(--gold-line);padding:10px 18px;
  border-radius:12px;z-index:60;box-shadow:var(--shadow);display:none;max-width:90vw;
}

@media(max-width:900px){
  .toolbar-grid{grid-template-columns:repeat(2,minmax(0,1fr))}
  .reader-grid{grid-template-columns:1fr}
  .surah-panel{max-height:280px}
  .reciter-grid,.feature-grid{grid-template-columns:1fr 1fr}
}
@media(max-width:600px){
  .header-inner{padding:11px 14px}
  nav{order:3;width:100%;justify-content:center;gap:14px}
  .header-actions{margin-inline-start:auto}
  main{padding:18px 13px 45px;gap:22px}
  .hero{padding:30px 16px}
  .toolbar-grid,.reciter-grid,.feature-grid{grid-template-columns:1fr}
  .card{padding:14px}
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
      <button class="secondary small" id="themeToggle" type="button" aria-label="تغییر پوسته">☼</button>
    </div>
  </div>
</header>

<main>
  <section class="hero" id="home">
    <div class="hero-kicker">بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ</div>
    <h1 data-i18n="heroTitle">بگذار قرآن قلبت را روشن کند</h1>
    <p data-i18n="heroText">تلاوت کن، با صدای قاریان معتبر گوش بده و در پیام آیات تأمل کن.</p>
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
    <div class="card daily gold-border">
      <div class="arabic" id="dailyArabic">در حال بارگذاری...</div>
      <p class="translation-text" id="dailyTranslation"></p>
    </div>
  </section>

  <section class="section" id="reciters">
    <div class="section-head">
      <div><h2 data-i18n="reciterTitle">قاریان قرآن</h2><p data-i18n="reciterSub">دریافت فهرست واقعی از سرویس MP3Quran برای پخش سوره کامل</p></div>
      <span class="pill" id="reciterCount" data-i18n="loading">در حال دریافت...</span>
    </div>
    <div class="card gold-border" style="display:flex;flex-direction:column;gap:14px">
      <div class="reciter-grid">
        <div class="field">
          <label for="reciterSearch" data-i18n="searchReciter">جست‌وجوی قاری</label>
          <input id="reciterSearch" placeholder="مثلاً: Siratullah Raupov، عبدالباسط...">
        </div>
        <div class="field">
          <label for="reciterSelect" data-i18n="chooseReciter">قاری (پخش سوره)</label>
          <select id="reciterSelect"><option value="">در حال دریافت فهرست...</option></select>
        </div>
        <div class="field">
          <label for="moshafSelect" data-i18n="chooseMoshaf">مجموعه تلاوت / روایت</label>
          <select id="moshafSelect"><option value="">ابتدا قاری را انتخاب کنید</option></select>
        </div>
      </div>

      <div class="reciter-meta-card">
        <div style="font-size:13px" id="moshafInfo">پس از انتخاب قاری، تعداد سوره‌های موجود نمایش داده می‌شود.</div>
        <button class="secondary small" id="retryReciters" type="button" data-i18n="refreshReciters">↻ بروزرسانی فهرست قاریان</button>
      </div>

      <div class="alert info" id="reciterStatus" aria-live="polite">
        در حال دریافت فهرست قاریان از سرویس MP3Quran...
      </div>
    </div>
  </section>

  <section class="section" id="quran">
    <div class="section-head">
      <div><h2 data-i18n="quranTitle">قرآن کریم</h2><p data-i18n="quranSub">هر بخش در کارت مستقل برای مطالعه و گوش‌دادن آسان‌تر</p></div>
      <span class="pill" id="apiStatus" data-i18n="connecting">در حال اتصال...</span>
    </div>

    <div class="card">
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
    </div>

    <div class="reader-grid">
      <aside class="card surah-panel">
        <strong style="color:var(--gold2)" data-i18n="surahList">فهرست سوره‌ها</strong>
        <div class="surah-list" id="surahList"><div class="empty">در حال بارگذاری سوره‌ها...</div></div>
      </aside>

      <div class="reader-stack">
        <div class="card audio-panel">
          <div class="audio-head">
            <div>
              <strong data-i18n="audioPlayerTitle">پخش‌کننده صوت</strong>
              <div style="font-size:12px;color:var(--muted)" id="nowPlayingLabel">آماده پخش سوره یا آیه</div>
            </div>
            <span class="pill" id="audioBadge" data-i18n="ready">آماده</span>
          </div>
          <div class="audio-controls">
            <button id="playSurah" type="button">▶ <span data-i18n="playSurah">پخش سوره کامل</span></button>
            <button class="secondary" id="playAyah" type="button">▶ <span data-i18n="playAyah">پخش آیه انتخاب‌شده</span></button>
            <button class="secondary" id="stopAudio" type="button">■ <span data-i18n="stop">توقف</span></button>
            <button class="secondary small" id="prevAyah" type="button" title="آیه قبل">‹</button>
            <button class="secondary small" id="nextAyah" type="button" title="آیه بعد">›</button>
          </div>
          <audio id="audioPlayer" controls preload="none"></audio>
          <div class="alert info" id="audioStatus" aria-live="polite" data-i18n="audioHint">
            اولویت پخش با قاری Siratullah Raupov است و برای پخش سوره کامل از قاری انتخاب‌شده در فهرست استفاده می‌شود.
          </div>
        </div>

        <div class="card reader-top">
          <div>
            <h3 id="surahHeading">در حال آماده‌سازی...</h3>
            <div style="font-size:12px;color:var(--muted)" id="surahMeta"></div>
          </div>
          <button class="ghost small" id="bookmarkCurrent" type="button">☆ <span data-i18n="saveLastRead">ذخیره آخرین آیه</span></button>
        </div>

        <div class="ayah-list" id="ayahList">
          <div class="card empty">در حال دریافت آیات سوره...</div>
        </div>
      </div>
    </div>
  </section>

  <section class="section" id="saved">
    <div class="section-head">
      <div><h2 data-i18n="savedTitle">نشانک و ادامه مطالعه</h2><p data-i18n="savedSub">آخرین محل مطالعه در همین مرورگر ذخیره می‌شود</p></div>
    </div>
    <div class="card bookmark-row">
      <div>
        <strong id="savedLabel">هنوز نشانکی ذخیره نشده است.</strong>
        <div style="font-size:12px;color:var(--muted)" data-i18n="localOnly">این اطلاعات فقط روی همین دستگاه ذخیره می‌شود.</div>
      </div>
      <button class="secondary" id="resumeReading" type="button" disabled data-i18n="resume">ادامه مطالعه</button>
    </div>
  </section>

  <section class="section" id="learn">
    <div class="section-head">
      <div><h2 data-i18n="learnTitle">یادگیری قرآن</h2><p data-i18n="learnSub">مقدمه‌ای برای شروع یادگیری</p></div>
    </div>
    <div class="feature-grid">
      <article class="card feature">
        <div><h3 data-i18n="alphabetTitle">الفبای عربی</h3><p data-i18n="alphabetText">با شکل حروف عربی و شیوه پیوستن آن‌ها در واژه‌ها آشنا شو.</p></div>
        <button class="secondary small" type="button" onclick="showLesson('alphabet')" data-i18n="learnMore">مشاهده درس</button>
      </article>
      <article class="card feature">
        <div><h3 data-i18n="tajweedTitle">مقدمه تجوید</h3><p data-i18n="tajweedText">با مفاهیم پایه مانند مخارج حروف، مد و غنه آشنا شو.</p></div>
        <button class="secondary small" type="button" onclick="showLesson('tajweed')" data-i18n="learnMore">مشاهده درس</button>
      </article>
      <article class="card feature">
        <div><h3 data-i18n="prayerTitle">آموزش نماز</h3><p data-i18n="prayerText">مرور کلی مراحل نماز با توجه به تفاوت‌های فقهی.</p></div>
        <button class="secondary small" type="button" onclick="showLesson('prayer')" data-i18n="learnMore">مشاهده درس</button>
      </article>
    </div>
    <div class="card" id="lessonContent" hidden style="line-height:2;font-size:14px;color:var(--muted)"></div>
  </section>
</main>

<footer>
  <strong>NoorVerse | نور القرآن</strong>
  <p data-i18n="footerText">متن و صوت قرآن از سرویس‌های خارجی (AlQuran Cloud و MP3Quran) دریافت می‌شود.</p>
</footer>
<div class="toast" id="toast" role="status" aria-live="polite"></div>

<script>
"use strict";
const QAPI = "https://api.alquran.cloud/v1";
const MAPI = "https://mp3quran.net/api/v3";
const PREFERRED_RECITER_QUERY = "siratullah raupov";

// فهرست آیات منتخب برای تغییر روزانه و تصادفی
const DAILY_VERSES = [
  "94:5", "2:286", "3:139", "13:28", "29:69",
  "55:13", "65:3", "73:20", "93:3", "94:6",
  "17:82", "24:35", "39:53", "49:13", "57:4"
];

const i18n = {
  fa: {
    navHome:"خانه", navReciters:"قاریان", navQuran:"قرآن و پخش صوت", navSaved:"نشانک", navLearn:"آموزش",
    heroTitle:"بگذار قرآن قلبت را روشن کند", heroText:"تلاوت کن، با صدای قاریان معتبر گوش بده و در پیام آیات تأمل کن.",
    openQuran:"باز کردن قرآن", chooseReciterBtn:"انتخاب قاری",
    dailyTitle:"آیه روز", dailySub:"آیه‌ای که هر روز به‌صورت خودکار تغییر می‌کند", shuffleDaily:"↻ آیه تصادفی دیگر",
    reciterTitle:"قاریان قرآن", reciterSub:"دریافت فهرست واقعی از سرویس MP3Quran برای پخش سوره کامل",
    loading:"در حال دریافت...", searchReciter:"جست‌وجوی قاری", chooseReciter:"قاری (پخش سوره)",
    chooseMoshaf:"مجموعه تلاوت / روایت", refreshReciters:"↻ بروزرسانی فهرست قاریان",
    quranTitle:"قرآن کریم", quranSub:"هر بخش در کارت مستقل برای مطالعه و گوش‌دادن آسان‌تر", connecting:"در حال اتصال...",
    chooseSurah:"انتخاب سوره", chooseTranslation:"ترجمه", searchSurah:"جست‌وجوی سوره", displayMode:"حالت نمایش",
    modeBoth:"عربی + ترجمه", modeArabic:"فقط عربی", modeTranslation:"فقط ترجمه", surahList:"فهرست سوره‌ها",
    audioPlayerTitle:"پخش‌کننده صوت", ready:"آماده", playSurah:"پخش سوره کامل", playAyah:"پخش آیه انتخاب‌شده",
    stop:"توقف", saveLastRead:"ذخیره آخرین آیه",
    audioHint:"اولویت پخش با قاری Siratullah Raupov است و برای پخش سوره کامل از قاری انتخاب‌شده در فهرست استفاده می‌شود.",
    savedTitle:"نشانک و ادامه مطالعه", savedSub:"آخرین محل مطالعه در همین مرورگر ذخیره می‌شود",
    localOnly:"این اطلاعات فقط روی همین دستگاه ذخیره می‌شود.", resume:"ادامه مطالعه",
    learnTitle:"یادگیری قرآن", learnSub:"مقدمه‌ای برای شروع یادگیری",
    alphabetTitle:"الفبای عربی", alphabetText:"با شکل حروف عربی و شیوه پیوستن آن‌ها در واژه‌ها آشنا شو.",
    tajweedTitle:"مقدمه تجوید", tajweedText:"با مفاهیم پایه مانند مخارج حروف، مد و غنه آشنا شو.",
    prayerTitle:"آموزش نماز", prayerText:"مرور کلی مراحل نماز با توجه به تفاوت‌های فقهی.",
    learnMore:"مشاهده درس", footerText:"متن و صوت قرآن از سرویس‌های خارجی (AlQuran Cloud و MP3Quran) دریافت می‌شود."
  },
  en: {
    navHome:"Home", navReciters:"Reciters", navQuran:"Quran & Audio", navSaved:"Bookmarks", navLearn:"Learn",
    heroTitle:"Let the Quran Light Your Heart", heroText:"Read, listen to trusted reciters, and reflect on the verses.",
    openQuran:"Open Quran", chooseReciterBtn:"Choose Reciter",
    dailyTitle:"Verse of the Day", dailySub:"Changes automatically every day", shuffleDaily:"↻ Another random verse",
    reciterTitle:"Quran Reciters", reciterSub:"Live list from MP3Quran for full-surah playback",
    loading:"Loading...", searchReciter:"Search reciter", chooseReciter:"Reciter (Surah audio)",
    chooseMoshaf:"Moshaf / Riwayah", refreshReciters:"↻ Refresh Reciters",
    quranTitle:"The Holy Quran", quranSub:"Independent cards for reading and listening", connecting:"Connecting...",
    chooseSurah:"Choose surah", chooseTranslation:"Translation", searchSurah:"Search surah", displayMode:"Display mode",
    modeBoth:"Arabic + Translation", modeArabic:"Arabic only", modeTranslation:"Translation only", surahList:"Surah list",
    audioPlayerTitle:"Audio Player", ready:"Ready", playSurah:"Play Full Surah", playAyah:"Play Selected Ayah",
    stop:"Stop", saveLastRead:"Save last ayah",
    audioHint:"Prefers Siratullah Raupov when available; full surah uses the selected MP3Quran reciter.",
    savedTitle:"Bookmarks & Continue", savedSub:"Your last position is stored locally in this browser",
    localOnly:"Stored only on this device.", resume:"Resume",
    learnTitle:"Learn Quran", learnSub:"An introduction to getting started",
    alphabetTitle:"Arabic Alphabet", alphabetText:"Learn Arabic letter forms and how they connect.",
    tajweedTitle:"Tajweed Intro", tajweedText:"Explore articulation points, madd, and ghunnah.",
    prayerTitle:"Prayer Guide", prayerText:"A general overview acknowledging jurisprudential differences.",
    learnMore:"View lesson", footerText:"Quran text and audio are provided by external services (AlQuran Cloud & MP3Quran)."
  },
  ar: {
    navHome:"الرئيسية", navReciters:"القراء", navQuran:"القرآن والصوت", navSaved:"المحفوظات", navLearn:"التعلم",
    heroTitle:"دع القرآن ينير قلبك", heroText:"اقرأ واستمع إلى كبار القراء وتدبر معاني الآيات.",
    openQuran:"فتح القرآن", chooseReciterBtn:"اختيار القارئ",
    dailyTitle:"آية اليوم", dailySub:"تتغير تلقائيًا كل يوم", shuffleDaily:"↻ آية عشوائية أخرى",
    reciterTitle:"قراء القرآن", reciterSub:"قائمة حقيقية من MP3Quran لتلاوة السور الكاملة",
    loading:"جارٍ التحميل...", searchReciter:"بحث عن قارئ", chooseReciter:"القارئ (تلاوة السورة)",
    chooseMoshaf:"المصحف / الرواية", refreshReciters:"↻ تحديث قائمة القراء",
    quranTitle:"القرآن الكريم", quranSub:"بطاقات مستقلة للقراءة والاستماع", connecting:"جارٍ الاتصال...",
    chooseSurah:"اختر السورة", chooseTranslation:"الترجمة / التفسير", searchSurah:"بحث عن سورة", displayMode:"طريقة العرض",
    modeBoth:"عربي + ترجمة", modeArabic:"عربي فقط", modeTranslation:"ترجمة فقط", surahList:"قائمة السور",
    audioPlayerTitle:"مشغل الصوت", ready:"جاهز", playSurah:"تشغيل السورة كاملة", playAyah:"تشغيل الآية المحددة",
    stop:"إيقاف", saveLastRead:"حفظ آخر آية",
    audioHint:"تُفضّل تلاوة Siratullah Raupov عند توفرها، وتستخدم السورة الكاملة القارئ المختار.",
    savedTitle:"الإشارات المرجعية", savedSub:"يتم حفظ آخر موضع قراءة في هذا المتصفح",
    localOnly:"يُحفظ على هذا الجهاز فقط.", resume:"متابعة القراءة",
    learnTitle:"تعلم القرآن", learnSub:"مقدمة للبدء بالتعلم",
    alphabetTitle:"الحروف العربية", alphabetText:"تعرّف على أشكال الحروف واتصالها.",
    tajweedTitle:"مقدمة في التجويد", tajweedText:"مخارج الحروف والمد والغنة.",
    prayerTitle:"تعليم الصلاة", prayerText:"نظرة عامة مع مراعاة الفروق الفقهية.",
    learnMore:"عرض الدرس", footerText:"يتم توفير النص والصوت عبر خدمات خارجية (AlQuran Cloud و MP3Quran)."
  },
  ru: {
    navHome:"Главная", navReciters:"Чтецы", navQuran:"Коран и аудио", navSaved:"Закладки", navLearn:"Обучение",
    heroTitle:"Пусть Коран осветит ваше сердце", heroText:"Читайте, слушайте известных чтецов и размышляйте.",
    openQuran:"Открыть Коран", chooseReciterBtn:"Выбрать чтеца",
    dailyTitle:"Аят дня", dailySub:"Автоматически меняется каждый день", shuffleDaily:"↻ Другой случайный аят",
    reciterTitle:"Чтецы Корана", reciterSub:"Список из MP3Quran для воспроизведения сур",
    loading:"Загрузка...", searchReciter:"Поиск чтеца", chooseReciter:"Чтец (сура)",
    chooseMoshaf:"Мусхаф / риваят", refreshReciters:"↻ Обновить чтецов",
    quranTitle:"Священный Коран", quranSub:"Отдельные карточки для чтения и прослушивания", connecting:"Подключение...",
    chooseSurah:"Выберите суру", chooseTranslation:"Перевод", searchSurah:"Поиск суры", displayMode:"Режим показа",
    modeBoth:"Арабский + перевод", modeArabic:"Только арабский", modeTranslation:"Только перевод", surahList:"Список сур",
    audioPlayerTitle:"Аудиоплеер", ready:"Готово", playSurah:"Слушать суру", playAyah:"Слушать аят",
    stop:"Стоп", saveLastRead:"Сохранить аят",
    audioHint:"Приоритет у Siratullah Raupov; для суры используется выбранный чтец.",
    savedTitle:"Закладки", savedSub:"Последнее место сохраняется в браузере",
    localOnly:"Хранится только на этом устройстве.", resume:"Продолжить",
    learnTitle:"Изучение Корана", learnSub:"Введение в обучение",
    alphabetTitle:"Арабский алфавит", alphabetText:"Формы букв и их соединение.",
    tajweedTitle:"Основы таджвида", tajweedText:"Махаридж, мадд и гунна.",
    prayerTitle:"Обучение намазу", prayerText:"Общий обзор с учётом различий в фикхе.",
    learnMore:"Открыть урок", footerText:"Текст и аудио предоставлены внешними сервисами."
  },
  tr: {
    navHome:"Ana Sayfa", navReciters:"Hafızlar", navQuran:"Kur'an ve Ses", navSaved:"Yer İmleri", navLearn:"Öğren",
    heroTitle:"Kur'an kalbinizi aydınlatsın", heroText:"Okuyun, dinleyin ve ayetler üzerinde düşünün.",
    openQuran:"Kur'an'ı Aç", chooseReciterBtn:"Hafız Seç",
    dailyTitle:"Günün Ayeti", dailySub:"Her gün otomatik değişir", shuffleDaily:"↻ Başka rastgele ayet",
    reciterTitle:"Kur'an Hafızları", reciterSub:"Tam sure için MP3Quran listesi",
    loading:"Yükleniyor...", searchReciter:"Hafız ara", chooseReciter:"Hafız (Sure)",
    chooseMoshaf:"Mushaf / Kıraat", refreshReciters:"↻ Hafızları Yenile",
    quranTitle:"Kur'an-ı Kerim", quranSub:"Bağımsız kartlarla okuma ve dinleme", connecting:"Bağlanıyor...",
    chooseSurah:"Sure seç", chooseTranslation:"Meal", searchSurah:"Sure ara", displayMode:"Görünüm",
    modeBoth:"Arapça + Meal", modeArabic:"Sadece Arapça", modeTranslation:"Sadece Meal", surahList:"Sure listesi",
    audioPlayerTitle:"Ses Oynatıcı", ready:"Hazır", playSurah:"Sureyi Oynat", playAyah:"Seçili Ayeti Oynat",
    stop:"Durdur", saveLastRead:"Son ayeti kaydet",
    audioHint:"Öncelik Siratullah Raupov; tam sure seçili hafızdan çalınır.",
    savedTitle:"Yer İmleri", savedSub:"Son konum bu tarayıcıda saklanır",
    localOnly:"Yalnızca bu cihazda saklanır.", resume:"Devam Et",
    learnTitle:"Kur'an Öğrenimi", learnSub:"Başlangıç rehberi",
    alphabetTitle:"Arap Alfabesi", alphabetText:"Harf biçimleri ve bitişmeleri.",
    tajweedTitle:"Tecvid Giriş", tajweedText:"Mahreç, med ve gunne.",
    prayerTitle:"Namaz Rehberi", prayerText:"Fıkhi farklılıkları gözeten genel özet.",
    learnMore:"Dersi Gör", footerText:"Metin ve ses harici servislerden sağlanır."
  },
  ur: {
    navHome:"گھر", navReciters:"قاری", navQuran:"قرآن و آڈیو", navSaved:"بک مارکس", navLearn:"سیکھیں",
    heroTitle:"قرآن کو اپنے دل کو روشن کرنے دیں", heroText:"پڑھیں، سنیں اور آیات میں تدبر کریں۔",
    openQuran:"قرآن کھولیں", chooseReciterBtn:"قاری منتخب کریں",
    dailyTitle:"آج کی آیت", dailySub:"ہر روز خودکار تبدیل ہوتی ہے", shuffleDaily:"↻ ایک اور تصادفی آیت",
    reciterTitle:"قراءِ قرآن", reciterSub:"مکمل سورت کے لیے MP3Quran فہرست",
    loading:"لوڈ ہو رہا ہے...", searchReciter:"قاری تلاش کریں", chooseReciter:"قاری (سورت)",
    chooseMoshaf:"مصحف / روایت", refreshReciters:"↻ فہرست تازہ کریں",
    quranTitle:"قرآن کریم", quranSub:"مطالعہ اور سماعت کے لیے الگ کارڈز", connecting:"منسلک ہو رہا ہے...",
    chooseSurah:"سورت منتخب کریں", chooseTranslation:"ترجمہ", searchSurah:"سورت تلاش کریں", displayMode:"اندازِ نمایش",
    modeBoth:"عربی + ترجمہ", modeArabic:"صرف عربی", modeTranslation:"صرف ترجمہ", surahList:"فہرستِ سورت",
    audioPlayerTitle:"آڈیو پلیئر", ready:"تیار", playSurah:"مکمل سورت چلائیں", playAyah:"منتخب آیت چلائیں",
    stop:"روکیں", saveLastRead:"آخری آیت محفوظ کریں",
    audioHint:"ترجیح Siratullah Raupov ہے؛ مکمل سورت منتخب قاری سے چلتی ہے۔",
    savedTitle:"بک مارکس", savedSub:"آخری مقام اسی براؤزر میں محفوظ ہوتا ہے",
    localOnly:"صرف اسی ڈیوائس پر محفوظ رہتا ہے۔", resume:"جاری رکھیں",
    learnTitle:"قرآن سیکھیں", learnSub:"ابتدائی تعارف",
    alphabetTitle:"عربی حروفِ تہجی", alphabetText:"حروف کی شکلیں اور جوڑ سیکھیں۔",
    tajweedTitle:"تجوید کا تعارف", tajweedText:"مخارج، مد اور غنہ۔",
    prayerTitle:"نماز کی رہنمائی", prayerText:"فقہی اختلافات کے ساتھ عمومی جائزہ۔",
    learnMore:"سبق دیکھیں", footerText:"متن اور آڈیو بیرونی سروسز سے فراہم کیے جاتے ہیں۔"
  },
  fr: {
    navHome:"Accueil", navReciters:"Récitateurs", navQuran:"Coran & Audio", navSaved:"Signets", navLearn:"Apprendre",
    heroTitle:"Laissez le Coran éclairer votre cœur", heroText:"Lisez, écoutez et méditez les versets.",
    openQuran:"Ouvrir le Coran", chooseReciterBtn:"Choisir un récitateur",
    dailyTitle:"Verset du jour", dailySub:"Change automatiquement chaque jour", shuffleDaily:"↻ Autre verset aléatoire",
    reciterTitle:"Récitateurs", reciterSub:"Liste MP3Quran pour la sourate complète",
    loading:"Chargement...", searchReciter:"Rechercher", chooseReciter:"Récitateur",
    chooseMoshaf:"Moshaf / Riwayah", refreshReciters:"↻ Actualiser",
    quranTitle:"Le Saint Coran", quranSub:"Cartes indépendantes", connecting:"Connexion...",
    chooseSurah:"Choisir une sourate", chooseTranslation:"Traduction", searchSurah:"Rechercher une sourate", displayMode:"Affichage",
    modeBoth:"Arabe + Traduction", modeArabic:"Arabe uniquement", modeTranslation:"Traduction uniquement", surahList:"Liste des sourates",
    audioPlayerTitle:"Lecteur audio", ready:"Prêt", playSurah:"Lire la sourate", playAyah:"Lire le verset",
    stop:"Stop", saveLastRead:"Enregistrer le verset",
    audioHint:"Priorité à Siratullah Raupov ; sourate complète via le récitateur choisi.",
    savedTitle:"Signets", savedSub:"Dernière position enregistrée localement",
    localOnly:"Stocké uniquement sur cet appareil.", resume:"Reprendre",
    learnTitle:"Apprendre le Coran", learnSub:"Introduction",
    alphabetTitle:"Alphabet arabe", alphabetText:"Formes des lettres et liaisons.",
    tajweedTitle:"Intro au tajwid", tajweedText:"Points d'articulation, madd et ghunnah.",
    prayerTitle:"Guide de prière", prayerText:"Aperçu général tenant compte des écoles.",
    learnMore:"Voir la leçon", footerText:"Texte et audio fournis par des services externes."
  },
  de: {
    navHome:"Start", navReciters:"Rezitatoren", navQuran:"Koran & Audio", navSaved:"Lesezeichen", navLearn:"Lernen",
    heroTitle:"Lass den Koran dein Herz erleuchten", heroText:"Lesen, hören und über Verse nachdenken.",
    openQuran:"Koran öffnen", chooseReciterBtn:"Rezitator wählen",
    dailyTitle:"Vers des Tages", dailySub:"Ändert sich täglich automatisch", shuffleDaily:"↻ Zufälliger Vers",
    reciterTitle:"Koran-Rezitatoren", reciterSub:"MP3Quran-Liste für ganze Suren",
    loading:"Lädt...", searchReciter:"Rezitator suchen", chooseReciter:"Rezitator",
    chooseMoshaf:"Moshaf / Riwayah", refreshReciters:"↻ Aktualisieren",
    quranTitle:"Der Heilige Koran", quranSub:"Eigenständige Karten", connecting:"Verbinde...",
    chooseSurah:"Sure wählen", chooseTranslation:"Übersetzung", searchSurah:"Sure suchen", displayMode:"Ansicht",
    modeBoth:"Arabisch + Übersetzung", modeArabic:"Nur Arabisch", modeTranslation:"Nur Übersetzung", surahList:"Surenliste",
    audioPlayerTitle:"Audioplayer", ready:"Bereit", playSurah:"Sure abspielen", playAyah:"Vers abspielen",
    stop:"Stopp", saveLastRead:"Vers speichern",
    audioHint:"Bevorzugt Siratullah Raupov; ganze Sure über den gewählten Rezitator.",
    savedTitle:"Lesezeichen", savedSub:"Lokal im Browser gespeichert",
    localOnly:"Nur auf diesem Gerät gespeichert.", resume:"Fortsetzen",
    learnTitle:"Koran lernen", learnSub:"Einführung",
    alphabetTitle:"Arabisches Alphabet", alphabetText:"Buchstabenformen und Verbindungen.",
    tajweedTitle:"Tajweed-Einführung", tajweedText:"Aussprache, Madd und Ghunna.",
    prayerTitle:"Gebetsleitfaden", prayerText:"Allgemeiner Überblick.",
    learnMore:"Lektion öffnen", footerText:"Text und Audio stammen von externen Diensten."
  },
  id: {
    navHome:"Beranda", navReciters:"Qari", navQuran:"Al-Qur'an & Audio", navSaved:"Penanda", navLearn:"Belajar",
    heroTitle:"Biarkan Al-Qur'an menerangi hatimu", heroText:"Baca, dengarkan, dan renungkan ayat.",
    openQuran:"Buka Al-Qur'an", chooseReciterBtn:"Pilih Qari",
    dailyTitle:"Ayat Hari Ini", dailySub:"Berubah otomatis setiap hari", shuffleDaily:"↻ Ayat acak lain",
    reciterTitle:"Qari Al-Qur'an", reciterSub:"Daftar MP3Quran untuk surah penuh",
    loading:"Memuat...", searchReciter:"Cari qari", chooseReciter:"Qari",
    chooseMoshaf:"Mushaf / Riwayat", refreshReciters:"↻ Muat Ulang",
    quranTitle:"Al-Qur'an", quranSub:"Kartu terpisah untuk membaca & mendengar", connecting:"Menghubungkan...",
    chooseSurah:"Pilih surah", chooseTranslation:"Terjemahan", searchSurah:"Cari surah", displayMode:"Tampilan",
    modeBoth:"Arab + Terjemahan", modeArabic:"Arab saja", modeTranslation:"Terjemahan saja", surahList:"Daftar surah",
    audioPlayerTitle:"Pemutar Audio", ready:"Siap", playSurah:"Putar Surah", playAyah:"Putar Ayat",
    stop:"Berhenti", saveLastRead:"Simpan ayat",
    audioHint:"Prioritas Siratullah Raupov; surah penuh memakai qari terpilih.",
    savedTitle:"Penanda", savedSub:"Tersimpan di browser ini",
    localOnly:"Hanya tersimpan di perangkat ini.", resume:"Lanjutkan",
    learnTitle:"Belajar Al-Qur'an", learnSub:"Pengantar belajar",
    alphabetTitle:"Alfabet Arab", alphabetText:"Bentuk huruf dan sambungannya.",
    tajweedTitle:"Pengantar Tajwid", tajweedText:"Makhraj, mad, dan ghunnah.",
    prayerTitle:"Panduan Shalat", prayerText:"Ringkasan umum.",
    learnMore:"Lihat pelajaran", footerText:"Teks dan audio disediakan layanan eksternal."
  }
};

const $ = id => document.getElementById(id);
const state = {
  surahs: [], surah: 1, ayahs: [], reciters: [], filteredReciters: [],
  reciter: null, moshaf: null, selectedAyah: 1, playingMode: "", requestToken: 0,
  dailyRef: null, preferredReciter: null
};

function applyLanguage() {
  const lang = $("uiLanguage").value;
  document.documentElement.lang = lang;
  document.documentElement.dir = ["fa", "ar", "ur"].includes(lang) ? "rtl" : "ltr";
  const dict = i18n[lang] || i18n.fa;
  document.querySelectorAll("[data-i18n]").forEach(el => {
    const k = el.dataset.i18n;
    if (dict[k]) el.textContent = dict[k];
  });
  localStorage.setItem("nv-lang", lang);
}
$("uiLanguage").value = localStorage.getItem("nv-lang") || "fa";
$("uiLanguage").addEventListener("change", applyLanguage);
applyLanguage();

if (localStorage.getItem("nv-theme") === "light") document.body.classList.add("light");
$("themeToggle").addEventListener("click", () => {
  document.body.classList.toggle("light");
  localStorage.setItem("nv-theme", document.body.classList.contains("light") ? "light" : "dark");
});

function toast(msg) {
  const el = $("toast"); el.textContent = msg; el.style.display = "block";
  clearTimeout(toast.t); toast.t = setTimeout(() => el.style.display = "none", 2600);
}
function setAlert(id, msg, type = "info") { const el = $(id); el.className = "alert " + type; el.textContent = msg; }
function pad3(n) { return String(n).padStart(3, "0"); }

async function fetchRawJSON(url, timeoutMs = 12000) {
  const ctrl = new AbortController();
  const timer = setTimeout(() => ctrl.abort(), timeoutMs);
  try {
    const res = await fetch(url, { headers: { Accept: "application/json" }, signal: ctrl.signal });
    if (!res.ok) throw new Error(`پاسخ نامعتبر سرور (کد ${res.status})`);
    return await res.json();
  } catch (e) {
    if (e.name === "AbortError") throw new Error("زمان اتصال به سرویس به پایان رسید (Timeout).");
    throw e;
  } finally { clearTimeout(timer); }
}
async function fetchAlQuran(path) {
  const j = await fetchRawJSON(QAPI + path);
  if (j.code && j.code !== 200) throw new Error(j.status || "خطا در دریافت اطلاعات از AlQuran Cloud");
  return j.data;
}

// آیه روز: تغییر خودکار بر اساس تاریخ هر روز
function getDailyKey() {
  const d = new Date();
  return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}-${String(d.getDate()).padStart(2, "0")}`;
}
function getDailyVerseRef(forceRandom = false) {
  const todayKey = getDailyKey();
  const saved = JSON.parse(localStorage.getItem("nv-daily-verse") || "null");
  if (!forceRandom && saved && saved.date === todayKey && saved.ref) return saved.ref;
  const dayNum = Math.floor(Date.now() / 86400000);
  const ref = forceRandom
    ? DAILY_VERSES[Math.floor(Math.random() * DAILY_VERSES.length)]
    : DAILY_VERSES[dayNum % DAILY_VERSES.length];
  localStorage.setItem("nv-daily-verse", JSON.stringify({ date: todayKey, ref }));
  return ref;
}

async function loadDaily(forceRandom = false) {
  const ref = getDailyVerseRef(forceRandom);
  state.dailyRef = ref;
  $("dailyRef").textContent = `آیه ${ref}`;
  try {
    const [ar, tr] = await Promise.all([
      fetchAlQuran(`/ayah/${ref}/quran-uthmani`),
      fetchAlQuran(`/ayah/${ref}/${$("translationSelect").value}`)
    ]);
    $("dailyArabic").textContent = ar.text;
    $("dailyTranslation").textContent = tr.text;
    $("dailyRef").textContent = `${ar.surah?.name || ""} • آیه ${ar.numberInSurah}`;
  } catch {
    $("dailyTranslation").textContent = "دریافت آیه روز در حال حاضر ممکن نیست.";
  }
}
$("shuffleDaily").addEventListener("click", () => loadDaily(true));

// Bookmarks
function getSaved() { try { return JSON.parse(localStorage.getItem("nv-bookmark") || "null"); } catch { return null; } }
function updateSavedUI() {
  const b = getSaved();
  $("savedLabel").textContent = b ? `${b.surahName || "سوره"} • آیه ${b.ayah}` : "هنوز نشانکی ذخیره نشده است.";
  $("resumeReading").disabled = !b;
}
function saveBookmark(ayah) {
  const s = state.surahs.find(x => x.number === state.surah);
  localStorage.setItem("nv-bookmark", JSON.stringify({
    surah: state.surah, surahName: s?.name || s?.englishName || `سوره ${state.surah}`, ayah, updatedAt: Date.now()
  }));
  state.selectedAyah = ayah; updateSavedUI(); toast(`آیه ${ayah} نشانک شد.`);
}
$("bookmarkCurrent").addEventListener("click", () => saveBookmark(state.selectedAyah));
$("resumeReading").addEventListener("click", () => { const b = getSaved(); if (b) openSurah(b.surah, b.ayah); });
updateSavedUI();

// Surahs
async function loadSurahs() {
  try {
    state.surahs = await fetchAlQuran("/surah");
    $("surahSelect").replaceChildren();
    state.surahs.forEach(s => {
      const o = document.createElement("option");
      o.value = s.number; o.textContent = `${s.number}. ${s.name} (${s.englishName})`;
      $("surahSelect").append(o);
    });
    $("apiStatus").textContent = "متصل"; $("apiStatus").className = "pill ok";
    renderSurahList();
    const saved = getSaved();
    await openSurah(saved?.surah || Number(localStorage.getItem("nv-last-surah")) || 1, saved?.ayah || 1);
  } catch (e) {
    $("apiStatus").textContent = "قطع ارتباط"; $("apiStatus").className = "pill error";
    $("surahList").innerHTML = `<div class="alert error">دریافت فهرست سوره‌ها ناموفق بود: ${e.message}</div>`;
  }
}

function renderSurahList() {
  const q = $("surahSearch").value.trim().toLowerCase();
  const box = $("surahList"); box.replaceChildren();
  const list = state.surahs.filter(s => String(s.number) === q || s.name.includes(q) || s.englishName.toLowerCase().includes(q));
  list.forEach(s => {
    const b = document.createElement("button"); b.type = "button";
    b.className = "surah-row" + (s.number === state.surah ? " active" : "");
    b.innerHTML = `<span class="surah-meta"><strong>${s.number}. ${s.englishName}</strong><small>${s.numberOfAyahs} آیه</small></span><span class="surah-ar">${s.name}</span>`;
    b.addEventListener("click", () => openSurah(s.number, 1)); box.append(b);
  });
  if (!list.length) box.innerHTML = `<div class="empty">سوره‌ای یافت نشد.</div>`;
}
$("surahSearch").addEventListener("input", renderSurahList);
$("surahSelect").addEventListener("change", e => openSurah(Number(e.target.value), 1));
$("translationSelect").addEventListener("change", () => { openSurah(state.surah, state.selectedAyah); loadDaily(false); });
$("viewMode").addEventListener("change", renderAyahs);

async function openSurah(number, focusAyah = 1) {
  const token = ++state.requestToken; state.surah = Number(number); state.selectedAyah = Number(focusAyah) || 1;
  $("surahSelect").value = state.surah; $("surahHeading").textContent = "در حال دریافت سوره...";
  $("ayahList").innerHTML = `<div class="card empty">در حال بارگذاری متن و ترجمه آیات...</div>`;
  try {
    const edition = $("translationSelect").value;
    const [ar, tr] = await Promise.all([
      fetchAlQuran(`/surah/${state.surah}/quran-uthmani`),
      fetchAlQuran(`/surah/${state.surah}/${edition}`)
    ]);
    if (token !== state.requestToken) return;
    state.ayahs = ar.ayahs.map((a, i) => ({
      number: a.numberInSurah,
      arabic: a.text,
      translation: tr.ayahs[i]?.text || "ترجمه برای این آیه در دسترس نیست."
    }));
    $("surahHeading").textContent = `${ar.name} • ${ar.englishName}`;
    $("surahMeta").textContent = `${ar.numberOfAyahs} آیه • ${ar.revelationType === "Meccan" ? "مکی" : "مدنی"}`;
    localStorage.setItem("nv-last-surah", state.surah);
    renderAyahs(); renderSurahList(); highlightAyah(state.selectedAyah, focusAyah > 1);
  } catch (e) {
    if (token !== state.requestToken) return;
    $("surahHeading").textContent = "خطا در بارگذاری";
    $("ayahList").innerHTML = `<div class="alert error">خطا در دریافت اطلاعات سوره: ${e.message}</div>`;
  }
}

function renderAyahs() {
  const box = $("ayahList"); box.replaceChildren(); const mode = $("viewMode").value;
  state.ayahs.forEach(a => {
    const card = document.createElement("article");
    card.className = "ayah-card" + (a.number === state.selectedAyah ? " active" : "");
    card.id = "ayah-" + a.number;
    const num = document.createElement("span"); num.className = "ayah-num"; num.textContent = a.number; card.append(num);
    if (mode !== "translation") { const ar = document.createElement("div"); ar.className = "arabic"; ar.textContent = a.arabic; card.append(ar); }
    if (mode !== "arabic") { const tr = document.createElement("p"); tr.className = "translation-text"; tr.textContent = a.translation; card.append(tr); }
    const actions = document.createElement("div"); actions.className = "ayah-actions";
    const playBtn = document.createElement("button"); playBtn.type = "button"; playBtn.className = "secondary small"; playBtn.textContent = "▶";
    playBtn.addEventListener("click", () => { state.selectedAyah = a.number; highlightAyah(a.number, false); playSelectedAyah(); });
    const saveBtn = document.createElement("button"); saveBtn.type = "button"; saveBtn.className = "ghost small"; saveBtn.textContent = "☆";
    saveBtn.addEventListener("click", () => saveBookmark(a.number));
    actions.append(playBtn, saveBtn); card.append(actions); box.append(card);
  });
}
function highlightAyah(num, scroll = true) {
  document.querySelectorAll(".ayah-card.active").forEach(el => el.classList.remove("active"));
  const target = document.getElementById("ayah-" + num);
  if (target) { target.classList.add("active"); if (scroll) target.scrollIntoView({ behavior: "smooth", block: "center" }); }
}

// Reciters (MP3Quran) + auto-detect Siratullah Raupov
async function loadReciters() {
  $("reciterCount").textContent = "در حال دریافت..."; $("reciterCount").className = "pill";
  setAlert("reciterStatus", "در حال اتصال به سرویس MP3Quran برای دریافت فهرست قاریان...", "info");
  try {
    const json = await fetchRawJSON(`${MAPI}/reciters?language=ar`);
    const list = Array.isArray(json.reciters) ? json.reciters : (Array.isArray(json.data) ? json.data : []);
    if (!list.length) throw new Error("فهرست قاریان از سرور خالی برگشت.");
    state.reciters = list;
    state.filteredReciters = list;
    state.preferredReciter = list.find(r => (r.name || "").toLowerCase().includes(PREFERRED_RECITER_QUERY)) || null;

    renderReciterOptions(list);
    $("reciterCount").textContent = `${list.length} قاری`; $("reciterCount").className = "pill ok";

    if (state.preferredReciter) {
      const idx = list.indexOf(state.preferredReciter);
      $("reciterSelect").value = String(idx);
      selectReciter(idx);
      setAlert("reciterStatus", `قاری ${state.preferredReciter.name} در فهرست پیدا و انتخاب شد.`, "ok");
    } else {
      selectReciter(0);
      setAlert("reciterStatus", "فهرست قاریان از MP3Quran دریافت شد (رکورد Siratullah Raupov در این زبان/سرویس یافت نشد؛ قاری اول انتخاب شد).", "warn");
    }
  } catch (e) {
    state.reciters = []; state.filteredReciters = []; state.preferredReciter = null;
    $("reciterSelect").innerHTML = `<option value="">عدم دسترسی به فهرست قاریان</option>`;
    $("moshafSelect").innerHTML = `<option value="">سرویس قاریان قطع است</option>`;
    $("reciterCount").textContent = "خطای سرویس"; $("reciterCount").className = "pill error";
    setAlert("reciterStatus", `سرویس قاریان (MP3Quran) در دسترس نیست: ${e.message}`, "error");
  }
}
$("retryReciters").addEventListener("click", loadReciters);

function renderReciterOptions(list) {
  const sel = $("reciterSelect"); sel.replaceChildren();
  list.forEach((r, i) => { const o = document.createElement("option"); o.value = i; o.textContent = r.name || `قاری ${i + 1}`; sel.append(o); });
  if (!list.length) { const o = document.createElement("option"); o.value = ""; o.textContent = "قاری با این نام پیدا نشد"; sel.append(o); }
}
$("reciterSearch").addEventListener("input", () => {
  const q = $("reciterSearch").value.trim().toLowerCase();
  state.filteredReciters = q ? state.reciters.filter(r => (r.name || "").toLowerCase().includes(q)) : state.reciters;
  renderReciterOptions(state.filteredReciters);
  if (state.filteredReciters.length) { $("reciterSelect").value = "0"; selectReciter(0); }
});
$("reciterSelect").addEventListener("change", () => { const idx = Number($("reciterSelect").value); if (!Number.isNaN(idx)) selectReciter(idx); });
function selectReciter(index) {
  state.reciter = state.filteredReciters[index] || null; state.moshaf = null;
  const sel = $("moshafSelect"); sel.replaceChildren();
  const moshafs = state.reciter?.moshaf || [];
  moshafs.forEach((m, i) => { const o = document.createElement("option"); o.value = i; o.textContent = m.name || `مجموعه ${i + 1}`; sel.append(o); });
  if (moshafs.length) { sel.value = "0"; selectMoshaf(0); } else $("moshafInfo").textContent = "مجموعه صوتی ثبت نشده است.";
}
function selectMoshaf(index) {
  const m = state.reciter?.moshaf?.[index]; state.moshaf = m || null;
  if (!m) { $("moshafInfo").textContent = "مجموعه صوتی موجود نیست."; return; }
  const allowed = (m.surah_list || "").split(",").filter(Boolean);
  $("moshafInfo").textContent = `${m.name || "تلاوت"} • ${allowed.length ? allowed.length + " سوره" : "همه سوره‌ها"}`;
}
$("moshafSelect").addEventListener("change", e => selectMoshaf(Number(e.target.value)));

function surahAudioUrlForMoshaf(moshaf, surah) {
  if (!moshaf?.server) return null;
  const allowed = (moshaf.surah_list || "").split(",").filter(Boolean);
  if (allowed.length && !allowed.includes(String(surah))) return null;
  return moshaf.server.replace(/\/?$/, "/") + pad3(surah) + ".mp3";
}
function setAudioBadge(text, cls = "") { const b = $("audioBadge"); b.textContent = text; b.className = "pill " + cls; }
function stopPlayback() {
  const a = $("audioPlayer"); a.pause(); a.removeAttribute("src"); a.load();
  state.playingMode = ""; setAudioBadge("متوقف", ""); $("nowPlayingLabel").textContent = "پخش متوقف شد.";
  setAlert("audioStatus", "پخش متوقف شد.", "info");
}
$("stopAudio").addEventListener("click", stopPlayback);

$("playSurah").addEventListener("click", async () => {
  const targetReciter = state.reciter || state.preferredReciter;
  const targetMoshaf = state.moshaf || state.preferredReciter?.moshaf?.[0] || null;
  if (!targetMoshaf) { setAlert("audioStatus", "ابتدا یک قاری انتخاب کنید.", "error"); setAudioBadge("بدون قاری", "error"); return; }
  const url = surahAudioUrlForMoshaf(targetMoshaf, state.surah);
  if (!url) { setAlert("audioStatus", "این سوره در مجموعه قاری انتخاب‌شده موجود نیست.", "warn"); setAudioBadge("ناموجود", "error"); return; }
  state.playingMode = "surah"; const audio = $("audioPlayer"); audio.src = url; audio.load();
  $("nowPlayingLabel").textContent = `سوره ${state.surah} • ${targetReciter?.name || ""}`; setAudioBadge("در حال بارگذاری...", "");
  try { await audio.play(); setAudioBadge("در حال پخش", "ok"); setAlert("audioStatus", `در حال پخش سوره ${state.surah} با صدای ${targetReciter?.name || "قاری انتخاب‌شده"}.`, "ok"); }
  catch (e) { setAudioBadge("خطا", "error"); setAlert("audioStatus", e.name === "NotAllowedError" ? "دوباره دکمه پخش را بزنید." : "سرویس صوت در دسترس نیست.", "error"); }
});

async function playSelectedAyah() {
  const ayah = state.ayahs.find(a => a.number === state.selectedAyah);
  if (!ayah) { setAlert("audioStatus", "آیه انتخاب‌شده پیدا نشد.", "error"); return; }

  // اولویت با Siratullah Raupov؛ در صورت نبود در API آیه‌به‌آیه، استفاده از قاری انتخاب‌شده
  const preferredMoshaf = state.preferredReciter?.moshaf?.[0] || null;
  const activeReciter = state.preferredReciter || state.reciter;
  const activeMoshaf = preferredMoshaf || state.moshaf;

  let url = null;
  if (activeMoshaf) {
    // اگر قاری در MP3Quran باشد، فایل سوره را با قاری ترجیحی پخش می‌کنیم؛ در غیر این صورت خطای واضح می‌دهیم
    url = surahAudioUrlForMoshaf(activeMoshaf, state.surah);
  }

  if (!url) {
    setAlert("audioStatus", "فایل صوتی Siratullah Raupov برای این سوره/آیه در سرویس MP3Quran در دسترس نیست.", "error");
    setAudioBadge("ناموجود", "error");
    return;
  }

  state.playingMode = "ayah";
  const audio = $("audioPlayer");
  audio.src = url;
  audio.load();
  highlightAyah(ayah.number, true);
  $("nowPlayingLabel").textContent = `آیه ${ayah.number} • سوره ${state.surah} • ${activeReciter?.name || "Siratullah Raupov"}`;
  setAudioBadge("در حال پخش", "");
  try {
    await audio.play();
    setAudioBadge("در حال پخش", "ok");
    setAlert("audioStatus", `در حال پخش آیه ${ayah.number} با صدای ${activeReciter?.name || "Siratullah Raupov"}.`, "ok");
  } catch (e) {
    setAudioBadge("خطا", "error");
    setAlert("audioStatus", e.name === "NotAllowedError" ? "دوباره دکمه پخش را بزنید." : "پخش صوت ممکن نشد.", "error");
  }
}
$("playAyah").addEventListener("click", playSelectedAyah);
$("prevAyah").addEventListener("click", () => { state.selectedAyah = Math.max(1, state.selectedAyah - 1); highlightAyah(state.selectedAyah, true); });
$("nextAyah").addEventListener("click", () => { state.selectedAyah = Math.min(state.ayahs.length || 1, state.selectedAyah + 1); highlightAyah(state.selectedAyah, true); });
$("audioPlayer").addEventListener("ended", () => { setAudioBadge("پایان یافت", "ok"); });
$("audioPlayer").addEventListener("error", () => {
  if (!$("audioPlayer").getAttribute("src")) return;
  setAudioBadge("خطای صوت", "error");
  setAlert("audioStatus", "خطا: فایل صوتی بارگذاری نشد یا سرور صوت قطع است.", "error");
});

const lessons = {
  alphabet: `<h3 style="color:var(--gold2);margin-top:0">الفبای عربی</h3><p>الفبای عربی ۲۸ حرف دارد. شکل برخی حروف با توجه به جایگاه آن‌ها تغییر می‌کند.</p><p><strong>حروف:</strong> ا ب ت ث ج ح خ د ذ ر ز س ش ص ض ط ظ ع غ ف ق ك ل م ن ه و ي</p>`,
  tajweed: `<h3 style="color:var(--gold2);margin-top:0">مقدمه تجوید</h3><p><strong>مخارج حروف:</strong> محل تولید صدا. <strong>مد:</strong> کشش صدا. <strong>غنه:</strong> صدای خیشومی.</p>`,
  prayer: `<h3 style="color:var(--gold2);margin-top:0">آموزش نماز</h3><p>نیت، تکبیرةالاحرام، قرائت، رکوع، سجده، تشهد و سلام از ارکان شناخته‌شده نماز هستند.</p>`
};
function showLesson(key) { const box = $("lessonContent"); box.innerHTML = lessons[key] || ""; box.hidden = false; box.scrollIntoView({ behavior: "smooth", block: "center" }); }

loadDaily(false); loadSurahs(); loadReciters();
</script>
</body>
</html>
