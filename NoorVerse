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
  cursor:pointer;
  border:0;
  border-radius:12px;
  padding:10px 15px;
  background:var(--gold);
  color:#14241c;
  font-weight:700;
  transition:transform .15s,opacity .15s,background .15s;
}
button:hover:not(:disabled){transform:translateY(-1px)}
button:disabled{opacity:.45;cursor:not-allowed;transform:none}
button.secondary{background:var(--surface2);color:var(--text);border:1px solid var(--line)}
button.ghost{background:transparent;color:var(--gold2);border:1px solid var(--gold-line)}
button.small{padding:7px 11px;font-size:12px;border-radius:10px}
input,select{
  width:100%;
  min-width:0;
  background:var(--bg);
  color:var(--text);
  border:1px solid var(--line);
  border-radius:12px;
  padding:10px 12px;
}
:focus-visible{outline:2px solid var(--gold);outline-offset:2px}

header{
  position:sticky;top:0;z-index:30;
  background:color-mix(in srgb,var(--bg) 90%,transparent);
  backdrop-filter:blur(14px);
  border-bottom:1px solid var(--line);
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
.header-actions select{width:auto;max-width:125px;padding:8px 10px}

main{max-width:var(--max);margin:auto;padding:24px 20px 60px;display:flex;flex-direction:column;gap:28px}

/* Hero Card */
.hero{
  position:relative;overflow:hidden;
  border:1px solid var(--gold-line);border-radius:26px;padding:42px 24px;text-align:center;
  background:radial-gradient(circle at 15% 15%,rgba(216,182,106,0.18),transparent 30%),linear-gradient(125deg,#134233,#09271f 64%,#46381e);
  box-shadow:var(--shadow);
}
.hero:after{content:"☾";position:absolute;left:6%;top:-40px;font-size:170px;color:rgba(240,217,156,0.09);pointer-events:none}
.hero-kicker{color:#f0d99c;letter-spacing:1.5px;font-size:13px}
.hero h1{font-size:clamp(25px,4.5vw,40px);line-height:1.3;color:#f5dfaa;margin:10px 0}
.hero p{max-width:620px;margin:0 auto 18px;color:#e4e9df}
.hero-actions{display:flex;justify-content:center;gap:10px;flex-wrap:wrap}
.hero .secondary{background:rgba(255,255,255,0.1);color:#fff;border-color:rgba(255,255,255,0.28)}

/* Section & Card System */
.section{scroll-margin-top:95px;display:flex;flex-direction:column;gap:14px}
.section-head{display:flex;justify-content:space-between;align-items:flex-end;gap:12px;flex-wrap:wrap}
.section-head h2{margin:0;color:var(--gold2);font-size:21px}
.section-head p{margin:2px 0 0;color:var(--muted);font-size:12px}
.card{
  background:var(--surface);
  border:1px solid var(--line);
  border-radius:var(--radius);
  padding:18px;
  box-shadow:var(--shadow);
}
.card.gold-border{border-color:var(--gold-line)}
.pill{
  display:inline-flex;align-items:center;gap:6px;
  padding:5px 11px;border:1px solid var(--line);border-radius:99px;
  color:var(--muted);font-size:12px;background:var(--surface2);
}
.pill.ok{color:var(--ok);border-color:rgba(155,226,178,0.35);background:var(--ok-bg)}
.pill.error{color:var(--danger);border-color:rgba(255,159,148,0.35);background:var(--danger-bg)}

/* Alert Banner */
.alert{
  padding:11px 14px;border-radius:12px;font-size:13px;line-height:1.6;
  border:1px solid transparent;display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;
}
.alert.info{background:var(--surface2);border-color:var(--line);color:var(--muted)}
.alert.error{background:var(--danger-bg);border-color:rgba(255,159,148,0.4);color:var(--danger)}
.alert.ok{background:var(--ok-bg);border-color:rgba(155,226,178,0.4);color:var(--ok)}
.alert.warn{background:var(--warn-bg);border-color:rgba(255,213,128,0.4);color:var(--warn)}

/* Daily Verse */
.daily{text-align:center;background:linear-gradient(145deg,var(--surface),var(--surface2))}
.arabic{
  font-family:"Noto Naskh Arabic","Amiri","Traditional Arabic",serif;
  font-size:clamp(24px,3.6vw,34px);line-height:2.1;color:var(--gold2);direction:rtl;
}
.translation-text{color:var(--muted);line-height:1.95;margin:8px auto;max-width:820px;font-size:15px}
.reference{font-size:12px;color:var(--gold2)}

/* Independent Grid Cards for Quran */
.toolbar-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px}
.field{display:flex;flex-direction:column;gap:6px}
.field label{font-size:12px;color:var(--muted)}

.reader-grid{
  display:grid;
  grid-template-columns:290px minmax(0,1fr);
  gap:16px;
  align-items:start;
}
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
  background:var(--surface2);
  border:1px solid var(--line);
  border-radius:16px;
  padding:16px;
  text-align:center;
  transition:border-color .2s,background .2s;
}
.ayah-card.active{
  border-color:var(--gold);
  background:color-mix(in srgb,var(--surface2) 85%,var(--gold) 15%);
}
.ayah-num{
  display:inline-grid;place-items:center;min-width:30px;height:30px;
  border:1px solid var(--gold);border-radius:50%;color:var(--gold2);font-size:12px;margin-bottom:8px;
}
.ayah-actions{display:flex;justify-content:center;gap:8px;flex-wrap:wrap;margin-top:10px}

/* Dedicated Audio Card */
.audio-panel{
  background:linear-gradient(155deg,var(--surface2),var(--surface));
  border:1px solid var(--gold-line);
  display:flex;flex-direction:column;gap:12px;
}
.audio-head{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
.audio-head strong{color:var(--gold2)}
.audio-controls{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.audio-panel audio{width:100%;height:42px;border-radius:10px}

/* Reciters Cards */
.reciter-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px}
.reciter-meta-card{
  display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;
  background:var(--surface2);border:1px solid var(--line);border-radius:14px;padding:12px 14px;
}

/* Learn & Bookmark Cards */
.feature-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:14px}
.feature{display:flex;flex-direction:column;justify-content:space-between;gap:10px}
.feature h3{color:var(--gold2);margin:0}
.feature p{font-size:13px;color:var(--muted);margin:0}
.bookmark-row{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap}
.empty{padding:26px;text-align:center;color:var(--muted);font-size:14px}

footer{
  border-top:1px solid var(--line);text-align:center;padding:28px 18px;
  color:var(--muted);font-size:12px;margin-top:10px;
}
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
      <a href="#home">خانه</a>
      <a href="#reciters">قاریان</a>
      <a href="#quran">قرآن و پخش صوت</a>
      <a href="#saved">نشانک</a>
      <a href="#learn">آموزش</a>
    </nav>
    <div class="header-actions">
      <button class="secondary small" id="themeToggle" type="button" aria-label="تغییر پوسته">☼</button>
    </div>
  </div>
</header>

<main>
  <!-- Hero -->
  <section class="hero" id="home">
    <div class="hero-kicker">بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ</div>
    <h1>بگذار قرآن قلبت را روشن کند</h1>
    <p>تلاوت کن، با صدای قاریان معتبر گوش بده و در پیام آیات تأمل کن.</p>
    <div class="hero-actions">
      <button type="button" onclick="document.querySelector('#quran').scrollIntoView({behavior:'smooth'})">باز کردن قرآن</button>
      <button type="button" class="secondary" onclick="document.querySelector('#reciters').scrollIntoView({behavior:'smooth'})">انتخاب قاری</button>
    </div>
  </section>

  <!-- Daily Verse Card -->
  <section class="section" id="daily">
    <div class="section-head">
      <div><h2>آیه روز</h2><p>یک یادآوری کوتاه برای امروز</p></div>
      <span class="pill">سوره الشرح • آیه ۵</span>
    </div>
    <div class="card daily gold-border">
      <div class="arabic" id="dailyArabic">إِنَّ مَعَ الْعُسْرِ يُسْرًا</div>
      <p class="translation-text" id="dailyTranslation">همانا با دشواری آسانی است.</p>
    </div>
  </section>

  <!-- Independent Reciters Card -->
  <section class="section" id="reciters">
    <div class="section-head">
      <div><h2>قاریان قرآن</h2><p>دریافت فهرست واقعی از سرویس MP3Quran برای پخش سوره کامل</p></div>
      <span class="pill" id="reciterCount">در حال دریافت...</span>
    </div>
    <div class="card gold-border" style="display:flex;flex-direction:column;gap:14px">
      <div class="reciter-grid">
        <div class="field">
          <label for="reciterSearch">جست‌وجوی قاری</label>
          <input id="reciterSearch" placeholder="مثلاً: مشاری، عبدالباسط، حصری...">
        </div>
        <div class="field">
          <label for="reciterSelect">قاری (پخش سوره)</label>
          <select id="reciterSelect"><option value="">در حال دریافت فهرست...</option></select>
        </div>
        <div class="field">
          <label for="moshafSelect">مجموعه تلاوت / روایت</label>
          <select id="moshafSelect"><option value="">ابتدا قاری را انتخاب کنید</option></select>
        </div>
      </div>

      <div class="reciter-meta-card">
        <div style="font-size:13px" id="moshafInfo">پس از انتخاب قاری، تعداد سوره‌های موجود نمایش داده می‌شود.</div>
        <button class="secondary small" id="retryReciters" type="button">↻ بروزرسانی فهرست قاریان</button>
      </div>

      <div class="alert info" id="reciterStatus" aria-live="polite">
        در حال دریافت فهرست قاریان از سرویس MP3Quran...
      </div>
    </div>
  </section>

  <!-- Quran Toolbar Card -->
  <section class="section" id="quran">
    <div class="section-head">
      <div><h2>قرآن کریم</h2><p>هر بخش در کارت مستقل برای مطالعه و گوش‌دادن آسان‌تر</p></div>
      <span class="pill" id="apiStatus">در حال اتصال...</span>
    </div>

    <div class="card">
      <div class="toolbar-grid">
        <div class="field">
          <label for="surahSelect">انتخاب سوره</label>
          <select id="surahSelect"></select>
        </div>
        <div class="field">
          <label for="translationSelect">ترجمه</label>
          <select id="translationSelect">
            <option value="fa.ansarian">فارسی | انصاریان</option>
            <option value="en.sahih">English | Sahih International</option>
            <option value="ru.kuliev">Русский | Кулиев</option>
            <option value="ur.jalandhry">اردو | جالندھری</option>
            <option value="tr.diyanet">Türkçe | Diyanet</option>
            <option value="fr.hamidullah">Français | Hamidullah</option>
          </select>
        </div>
        <div class="field">
          <label for="surahSearch">جست‌وجوی سوره</label>
          <input id="surahSearch" placeholder="نام یا شماره سوره...">
        </div>
        <div class="field">
          <label for="viewMode">حالت نمایش</label>
          <select id="viewMode">
            <option value="both">عربی + ترجمه</option>
            <option value="arabic">فقط عربی</option>
            <option value="translation">فقط ترجمه</option>
          </select>
        </div>
      </div>
    </div>

    <!-- Split Independent Cards: Surah List + Reader/Audio -->
    <div class="reader-grid">
      <aside class="card surah-panel">
        <strong style="color:var(--gold2)">فهرست سوره‌ها</strong>
        <div class="surah-list" id="surahList"><div class="empty">در حال بارگذاری سوره‌ها...</div></div>
      </aside>

      <div class="reader-stack">
        <!-- Dedicated Audio Player Card -->
        <div class="card audio-panel">
          <div class="audio-head">
            <div>
              <strong>پخش‌کننده صوت</strong>
              <div style="font-size:12px;color:var(--muted)" id="nowPlayingLabel">آماده پخش سوره یا آیه</div>
            </div>
            <span class="pill" id="audioBadge">آماده</span>
          </div>
          <div class="audio-controls">
            <button id="playSurah" type="button">▶ پخش سوره کامل</button>
            <button class="secondary" id="playAyah" type="button">▶ پخش آیه انتخاب‌شده</button>
            <button class="secondary" id="stopAudio" type="button">■ توقف</button>
            <button class="secondary small" id="prevAyah" type="button" title="آیه قبل">‹</button>
            <button class="secondary small" id="nextAyah" type="button" title="آیه بعد">›</button>
          </div>
          <audio id="audioPlayer" controls preload="none"></audio>
          <div class="alert info" id="audioStatus" aria-live="polite">
            برای پخش سوره کامل، قاری انتخاب‌شده استفاده می‌شود. برای پخش آیه‌به‌آیه از تلاوت مشاری العفاسی (AlQuran Cloud) استفاده می‌شود.
          </div>
        </div>

        <!-- Surah Header Card -->
        <div class="card reader-top">
          <div>
            <h3 id="surahHeading">در حال آماده‌سازی...</h3>
            <div style="font-size:12px;color:var(--muted)" id="surahMeta"></div>
          </div>
          <button class="ghost small" id="bookmarkCurrent" type="button">☆ ذخیره آخرین آیه</button>
        </div>

        <!-- Independent Ayah Cards Container -->
        <div class="ayah-list" id="ayahList">
          <div class="card empty">در حال دریافت آیات سوره...</div>
        </div>
      </div>
    </div>
  </section>

  <!-- Bookmark Card -->
  <section class="section" id="saved">
    <div class="section-head">
      <div><h2>نشانک و ادامه مطالعه</h2><p>آخرین محل مطالعه در همین مرورگر ذخیره می‌شود</p></div>
    </div>
    <div class="card bookmark-row">
      <div>
        <strong id="savedLabel">هنوز نشانکی ذخیره نشده است.</strong>
        <div style="font-size:12px;color:var(--muted)">این اطلاعات فقط روی همین دستگاه ذخیره می‌شود.</div>
      </div>
      <button class="secondary" id="resumeReading" type="button" disabled>ادامه مطالعه</button>
    </div>
  </section>

  <!-- Learn Cards -->
  <section class="section" id="learn">
    <div class="section-head">
      <div><h2>یادگیری قرآن</h2><p>مقدمه‌ای برای شروع یادگیری</p></div>
    </div>
    <div class="feature-grid">
      <article class="card feature">
        <div><h3>الفبای عربی</h3><p>با شکل حروف عربی و شیوه پیوستن آن‌ها در واژه‌ها آشنا شو.</p></div>
        <button class="secondary small" type="button" onclick="showLesson('alphabet')">مشاهده درس</button>
      </article>
      <article class="card feature">
        <div><h3>مقدمه تجوید</h3><p>با مفاهیم پایه مانند مخارج حروف، مد و غنه آشنا شو.</p></div>
        <button class="secondary small" type="button" onclick="showLesson('tajweed')">مشاهده درس</button>
      </article>
      <article class="card feature">
        <div><h3>آموزش نماز</h3><p>مرور کلی مراحل نماز با توجه به تفاوت‌های فقهی.</p></div>
        <button class="secondary small" type="button" onclick="showLesson('prayer')">مشاهده درس</button>
      </article>
    </div>
    <div class="card" id="lessonContent" hidden style="line-height:2;font-size:14px;color:var(--muted)"></div>
  </section>
</main>

<footer>
  <strong>NoorVerse | نور القرآن</strong>
  <p>متن و صوت قرآن از سرویس‌های خارجی (AlQuran Cloud و MP3Quran) دریافت می‌شود.</p>
</footer>
<div class="toast" id="toast" role="status" aria-live="polite"></div>

<script>
"use strict";
const QAPI = "https://api.alquran.cloud/v1";
const MAPI = "https://mp3quran.net/api/v3";
const AYAH_AUDIO_EDITION = "ar.alafasy"; // منبع معتبر صوت آیه‌به‌آیه

const $ = id => document.getElementById(id);
const state = {
  surahs: [],
  surah: 1,
  ayahs: [],
  reciters: [],
  filteredReciters: [],
  reciter: null,
  moshaf: null,
  selectedAyah: 1,
  playingMode: "",
  requestToken: 0
};

// Theme
if (localStorage.getItem("nv-theme") === "light") document.body.classList.add("light");
$("themeToggle").addEventListener("click", () => {
  document.body.classList.toggle("light");
  localStorage.setItem("nv-theme", document.body.classList.contains("light") ? "light" : "dark");
});

function toast(msg) {
  const el = $("toast");
  el.textContent = msg;
  el.style.display = "block";
  clearTimeout(toast.t);
  toast.t = setTimeout(() => el.style.display = "none", 2600);
}

function setAlert(id, msg, type = "info") {
  const el = $(id);
  el.className = "alert " + type;
  el.textContent = msg;
}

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
  } finally {
    clearTimeout(timer);
  }
}

async function fetchAlQuran(path) {
  const j = await fetchRawJSON(QAPI + path);
  if (j.code && j.code !== 200) throw new Error(j.status || "خطا در دریافت اطلاعات از AlQuran Cloud");
  return j.data;
}

// Bookmarks
function getSaved() {
  try { return JSON.parse(localStorage.getItem("nv-bookmark") || "null"); }
  catch { return null; }
}
function updateSavedUI() {
  const b = getSaved();
  $("savedLabel").textContent = b ? `${b.surahName || "سوره"} • آیه ${b.ayah}` : "هنوز نشانکی ذخیره نشده است.";
  $("resumeReading").disabled = !b;
}
function saveBookmark(ayah) {
  const s = state.surahs.find(x => x.number === state.surah);
  localStorage.setItem("nv-bookmark", JSON.stringify({
    surah: state.surah,
    surahName: s?.name || s?.englishName || `سوره ${state.surah}`,
    ayah,
    updatedAt: Date.now()
  }));
  state.selectedAyah = ayah;
  updateSavedUI();
  toast(`آیه ${ayah} نشانک شد.`);
}
$("bookmarkCurrent").addEventListener("click", () => saveBookmark(state.selectedAyah));
$("resumeReading").addEventListener("click", () => { const b = getSaved(); if (b) openSurah(b.surah, b.ayah); });
updateSavedUI();

// Load Daily Verse
async function loadDaily() {
  try {
    const [ar, tr] = await Promise.all([
      fetchAlQuran("/ayah/94:5/quran-uthmani"),
      fetchAlQuran(`/ayah/94:5/${$("translationSelect").value}`)
    ]);
    $("dailyArabic").textContent = ar.text;
    $("dailyTranslation").textContent = tr.text;
  } catch {
    $("dailyTranslation").textContent = "همانا با دشواری آسانی است.";
  }
}

// Load Surahs
async function loadSurahs() {
  try {
    state.surahs = await fetchAlQuran("/surah");
    $("surahSelect").replaceChildren();
    state.surahs.forEach(s => {
      const o = document.createElement("option");
      o.value = s.number;
      o.textContent = `${s.number}. ${s.name} (${s.englishName})`;
      $("surahSelect").append(o);
    });
    $("apiStatus").textContent = "متصل به سرویس قرآن";
    $("apiStatus").className = "pill ok";
    renderSurahList();
    const saved = getSaved();
    await openSurah(saved?.surah || Number(localStorage.getItem("nv-last-surah")) || 1, saved?.ayah || 1);
  } catch (e) {
    $("apiStatus").textContent = "قطع ارتباط با سرویس قرآن";
    $("apiStatus").className = "pill error";
    $("surahList").innerHTML = `<div class="alert error">دریافت فهرست سوره‌ها ناموفق بود: ${e.message}</div>`;
  }
}

function renderSurahList() {
  const q = $("surahSearch").value.trim().toLowerCase();
  const box = $("surahList");
  box.replaceChildren();
  const list = state.surahs.filter(s =>
    String(s.number) === q ||
    s.name.includes(q) ||
    s.englishName.toLowerCase().includes(q)
  );
  list.forEach(s => {
    const b = document.createElement("button");
    b.type = "button";
    b.className = "surah-row" + (s.number === state.surah ? " active" : "");
    b.innerHTML = `<span class="surah-meta"><strong>${s.number}. ${s.englishName}</strong><small>${s.numberOfAyahs} آیه</small></span><span class="surah-ar">${s.name}</span>`;
    b.addEventListener("click", () => openSurah(s.number, 1));
    box.append(b);
  });
  if (!list.length) box.innerHTML = `<div class="empty">سوره‌ای یافت نشد.</div>`;
}

$("surahSearch").addEventListener("input", renderSurahList);
$("surahSelect").addEventListener("change", e => openSurah(Number(e.target.value), 1));
$("translationSelect").addEventListener("change", () => { openSurah(state.surah, state.selectedAyah); loadDaily(); });
$("viewMode").addEventListener("change", renderAyahs);

// Open Surah (Text + Translation + REAL Ayah Audio!)
async function openSurah(number, focusAyah = 1) {
  const token = ++state.requestToken;
  state.surah = Number(number);
  state.selectedAyah = Number(focusAyah) || 1;
  $("surahSelect").value = state.surah;
  $("surahHeading").textContent = "در حال دریافت سوره...";
  $("ayahList").innerHTML = `<div class="card empty">در حال بارگذاری متن، ترجمه و صوت آیات...</div>`;

  try {
    const edition = $("translationSelect").value;
    const [ar, tr, aud] = await Promise.allSettled([
      fetchAlQuran(`/surah/${state.surah}/quran-uthmani`),
      fetchAlQuran(`/surah/${state.surah}/${edition}`),
      fetchAlQuran(`/surah/${state.surah}/${AYAH_AUDIO_EDITION}`)
    ]);

    if (token !== state.requestToken) return;
    if (ar.status !== "fulfilled") throw ar.reason || new Error("دریافت متن عربی ناموفق بود.");

    const arData = ar.value;
    const trAyahs = tr.status === "fulfilled" ? tr.value.ayahs : [];
    const audAyahs = aud.status === "fulfilled" ? aud.value.ayahs : [];

    state.ayahs = arData.ayahs.map((a, i) => ({
      number: a.numberInSurah,
      arabic: a.text,
      translation: trAyahs[i]?.text || "ترجمه برای این آیه در دسترس نیست.",
      audio: audAyahs[i]?.audio || audAyahs[i]?.audioSecondary?.[0] || null
    }));

    $("surahHeading").textContent = `${arData.name} • ${arData.englishName}`;
    $("surahMeta").textContent = `${arData.numberOfAyahs} آیه • ${arData.revelationType === "Meccan" ? "مکی" : "مدنی"}`;
    localStorage.setItem("nv-last-surah", state.surah);

    if (aud.status !== "fulfilled") {
      setAlert("audioStatus", "سرویس صوت آیه‌به‌آیه در دسترس نیست. می‌توانید از دکمه «پخش سوره کامل» با قاری انتخاب‌شده استفاده کنید.", "warn");
    }

    renderAyahs();
    renderSurahList();
    highlightAyah(state.selectedAyah, focusAyah > 1);
  } catch (e) {
    if (token !== state.requestToken) return;
    $("surahHeading").textContent = "خطا در بارگذاری";
    $("ayahList").innerHTML = `<div class="alert error">خطا در دریافت اطلاعات سوره: ${e.message}</div>`;
  }
}

function renderAyahs() {
  const box = $("ayahList");
  box.replaceChildren();
  const mode = $("viewMode").value;
  state.ayahs.forEach(a => {
    const card = document.createElement("article");
    card.className = "ayah-card" + (a.number === state.selectedAyah ? " active" : "");
    card.id = "ayah-" + a.number;

    const num = document.createElement("span");
    num.className = "ayah-num";
    num.textContent = a.number;
    card.append(num);

    if (mode !== "translation") {
      const ar = document.createElement("div");
      ar.className = "arabic";
      ar.textContent = a.arabic;
      card.append(ar);
    }
    if (mode !== "arabic") {
      const tr = document.createElement("p");
      tr.className = "translation-text";
      tr.textContent = a.translation;
      card.append(tr);
    }

    const actions = document.createElement("div");
    actions.className = "ayah-actions";

    const playBtn = document.createElement("button");
    playBtn.type = "button";
    playBtn.className = "secondary small";
    playBtn.textContent = "▶ پخش این آیه";
    playBtn.addEventListener("click", () => {
      state.selectedAyah = a.number;
      highlightAyah(a.number, false);
      playSelectedAyah();
    });

    const saveBtn = document.createElement("button");
    saveBtn.type = "button";
    saveBtn.className = "ghost small";
    saveBtn.textContent = "☆ ذخیره";
    saveBtn.addEventListener("click", () => saveBookmark(a.number));

    actions.append(playBtn, saveBtn);
    card.append(actions);
    box.append(card);
  });
}

function highlightAyah(num, scroll = true) {
  document.querySelectorAll(".ayah-card.active").forEach(el => el.classList.remove("active"));
  const target = document.getElementById("ayah-" + num);
  if (target) {
    target.classList.add("active");
    if (scroll) target.scrollIntoView({ behavior: "smooth", block: "center" });
  }
}

// REAL Reciters Loader (Fixed mp3quran v3 JSON shape!)
async function loadReciters() {
  $("reciterCount").textContent = "در حال دریافت...";
  $("reciterCount").className = "pill";
  setAlert("reciterStatus", "در حال اتصال به سرویس MP3Quran برای دریافت فهرست قاریان...", "info");

  try {
    const json = await fetchRawJSON(`${MAPI}/reciters?language=ar`);
    const list = Array.isArray(json.reciters) ? json.reciters : (Array.isArray(json.data) ? json.data : []);
    if (!list.length) throw new Error("فهرست قاریان از سرور خالی برگشت.");

    state.reciters = list;
    state.filteredReciters = list;
    renderReciterOptions(list);
    $("reciterCount").textContent = `${list.length} قاری واقعی`;
    $("reciterCount").className = "pill ok";
    setAlert("reciterStatus", "فهرست واقعی قاریان از MP3Quran دریافت شد.", "ok");
    selectReciter(0);
  } catch (e) {
    state.reciters = [];
    state.filteredReciters = [];
    $("reciterSelect").innerHTML = `<option value="">عدم دسترسی به فهرست قاریان</option>`;
    $("moshafSelect").innerHTML = `<option value="">سرویس قاریان قطع است</option>`;
    $("reciterCount").textContent = "خطای سرویس";
    $("reciterCount").className = "pill error";
    setAlert("reciterStatus", `سرویس قاریان (MP3Quran) در دسترس نیست: ${e.message}. اینترنت یا VPN را بررسی کرده و دوباره تلاش کنید.`, "error");
  }
}

$("retryReciters").addEventListener("click", loadReciters);

function renderReciterOptions(list) {
  const sel = $("reciterSelect");
  sel.replaceChildren();
  list.forEach((r, i) => {
    const o = document.createElement("option");
    o.value = i;
    o.textContent = r.name || `قاری ${i + 1}`;
    sel.append(o);
  });
  if (!list.length) {
    const o = document.createElement("option");
    o.value = "";
    o.textContent = "قاری با این نام پیدا نشد";
    sel.append(o);
  }
}

$("reciterSearch").addEventListener("input", () => {
  const q = $("reciterSearch").value.trim().toLowerCase();
  state.filteredReciters = q
    ? state.reciters.filter(r => (r.name || "").toLowerCase().includes(q))
    : state.reciters;
  renderReciterOptions(state.filteredReciters);
  if (state.filteredReciters.length) {
    $("reciterSelect").value = "0";
    selectReciter(0);
  }
});

$("reciterSelect").addEventListener("change", () => {
  const idx = Number($("reciterSelect").value);
  if (!Number.isNaN(idx)) selectReciter(idx);
});

function selectReciter(index) {
  state.reciter = state.filteredReciters[index] || null;
  state.moshaf = null;
  const sel = $("moshafSelect");
  sel.replaceChildren();
  const moshafs = state.reciter?.moshaf || [];
  moshafs.forEach((m, i) => {
    const o = document.createElement("option");
    o.value = i;
    o.textContent = m.name || `مجموعه ${i + 1}`;
    sel.append(o);
  });
  if (moshafs.length) {
    sel.value = "0";
    selectMoshaf(0);
  } else {
    $("moshafInfo").textContent = "برای این قاری مجموعه صوتی ثبت نشده است.";
  }
}

function selectMoshaf(index) {
  const m = state.reciter?.moshaf?.[index];
  state.moshaf = m || null;
  if (!m) {
    $("moshafInfo").textContent = "مجموعه صوتی موجود نیست.";
    return;
  }
  const allowed = (m.surah_list || "").split(",").filter(Boolean);
  $("moshafInfo").textContent = `${m.name || "تلاوت"} • ${allowed.length ? allowed.length + " سوره در این مجموعه موجود است" : "همه سوره‌ها"}`;
}

$("moshafSelect").addEventListener("change", e => selectMoshaf(Number(e.target.value)));

// Audio Playback (Surah + Ayah + Clear Errors)
function surahAudioUrl(surah) {
  if (!state.moshaf?.server) return null;
  const allowed = (state.moshaf.surah_list || "").split(",").filter(Boolean);
  if (allowed.length && !allowed.includes(String(surah))) return null;
  const base = state.moshaf.server.replace(/\/?$/, "/");
  return base + pad3(surah) + ".mp3";
}

function setAudioBadge(text, cls = "") {
  const b = $("audioBadge");
  b.textContent = text;
  b.className = "pill " + cls;
}

function stopPlayback() {
  const a = $("audioPlayer");
  a.pause();
  a.removeAttribute("src");
  a.load();
  state.playingMode = "";
  setAudioBadge("متوقف", "");
  $("nowPlayingLabel").textContent = "پخش متوقف شد.";
  setAlert("audioStatus", "پخش متوقف شد.", "info");
}
$("stopAudio").addEventListener("click", stopPlayback);

$("playSurah").addEventListener("click", async () => {
  if (!state.moshaf) {
    setAlert("audioStatus", "ابتدا از بخش «قاریان قرآن» یک قاری را انتخاب کنید. اگر فهرست بارگذاری نشده، دکمه بروزرسانی را بزنید.", "error");
    setAudioBadge("بدون قاری", "error");
    return;
  }
  const url = surahAudioUrl(state.surah);
  if (!url) {
    setAlert("audioStatus", `سوره ${state.surah} برای قاری «${state.reciter?.name}» در سرویس MP3Quran موجود نیست. لطفاً قاری یا روایت دیگری انتخاب کنید.`, "warn");
    setAudioBadge("ناموجود", "error");
    return;
  }
  state.playingMode = "surah";
  const audio = $("audioPlayer");
  audio.src = url;
  audio.load();
  $("nowPlayingLabel").textContent = `سوره ${state.surah} • ${state.reciter?.name || ""}`;
  setAudioBadge("در حال بارگذاری...", "");
  try {
    await audio.play();
    setAudioBadge("در حال پخش", "ok");
    setAlert("audioStatus", `در حال پخش سوره ${state.surah} با صدای ${state.reciter?.name || "قاری انتخاب‌شده"}.`, "ok");
  } catch (e) {
    setAudioBadge("خطا", "error");
    setAlert("audioStatus", e.name === "NotAllowedError"
      ? "مرورگر اجازه پخش خودکار نداد؛ دوباره دکمه پخش روی پلیر را بزنید."
      : "پخش سوره آغاز نشد. احتمالاً سرویس صوت قاری در دسترس نیست یا اتصال اینترنت قطع است.", "error");
  }
});

async function playSelectedAyah() {
  const ayah = state.ayahs.find(a => a.number === state.selectedAyah);
  if (!ayah) {
    setAlert("audioStatus", "آیه انتخاب‌شده پیدا نشد.", "error");
    return;
  }
  if (!ayah.audio) {
    setAlert("audioStatus", "لینک صوتی این آیه از سرویس AlQuran Cloud دریافت نشد. از «پخش سوره کامل» استفاده کنید یا اتصال اینترنت را بررسی کنید.", "error");
    setAudioBadge("ناموجود", "error");
    return;
  }
  state.playingMode = "ayah";
  const audio = $("audioPlayer");
  audio.src = ayah.audio;
  audio.load();
  highlightAyah(ayah.number, true);
  $("nowPlayingLabel").textContent = `آیه ${ayah.number} از سوره ${state.surah} • مشاری العفاسی`;
  setAudioBadge("در حال بارگذاری...", "");
  try {
    await audio.play();
    setAudioBadge("در حال پخش آیه", "ok");
    setAlert("audioStatus", `در حال پخش آیه ${ayah.number}.`, "ok");
  } catch (e) {
    setAudioBadge("خطا", "error");
    setAlert("audioStatus", e.name === "NotAllowedError"
      ? "برای شروع، دکمه پخش را روی پلیر بزنید."
      : "پخش صوت آیه ممکن نشد. سرویس صوتی ممکن است در دسترس نباشد.", "error");
  }
}

$("playAyah").addEventListener("click", playSelectedAyah);
$("prevAyah").addEventListener("click", () => {
  state.selectedAyah = Math.max(1, state.selectedAyah - 1);
  highlightAyah(state.selectedAyah, true);
});
$("nextAyah").addEventListener("click", () => {
  state.selectedAyah = Math.min(state.ayahs.length || 1, state.selectedAyah + 1);
  highlightAyah(state.selectedAyah, true);
});

$("audioPlayer").addEventListener("ended", async () => {
  if (state.playingMode !== "ayah") {
    setAudioBadge("پایان یافت", "ok");
    return;
  }
  if (state.selectedAyah < state.ayahs.length) {
    state.selectedAyah++;
    await playSelectedAyah();
  } else {
    setAudioBadge("پایان سوره", "ok");
    setAlert("audioStatus", "تلاوت آیه‌به‌آیه این سوره به پایان رسید.", "ok");
  }
});

$("audioPlayer").addEventListener("error", () => {
  if (!$("audioPlayer").getAttribute("src")) return;
  setAudioBadge("خطای صوت", "error");
  setAlert("audioStatus", "خطا: فایل صوتی بارگذاری نشد. ممکن است سرور صوت قطع باشد یا دسترسی به آن محدود شده باشد.", "error");
});

// Lessons
const lessons = {
  alphabet: `<h3 style="color:var(--gold2);margin-top:0">الفبای عربی</h3><p>الفبای عربی ۲۸ حرف دارد. شکل برخی حروف با توجه به جایگاه آن‌ها در واژه (آغازین، میانی، پایانی) تغییر می‌کند.</p><p><strong>حروف:</strong> ا ب ت ث ج ح خ د ذ ر ز س ش ص ض ط ظ ع غ ف ق ك ل م ن ه و ي</p>`,
  tajweed: `<h3 style="color:var(--gold2);margin-top:0">مقدمه تجوید</h3><p><strong>مخارج حروف:</strong> محل تولید صدا در دستگاه گفتار. <strong>مد:</strong> کشش برخی صداها طبق قواعد تلاوت. <strong>غنه:</strong> صدای خیشومی در موارد مشخص.</p>`,
  prayer: `<h3 style="color:var(--gold2);margin-top:0">آموزش مقدماتی نماز</h3><p>در نماز، نیت، تکبیرةالاحرام، قرائت، رکوع، سجده، تشهد و سلام از اجزای اصلی هستند که برخی جزئیات آن میان مذاهب فقهی تفاوت دارد.</p>`
};
function showLesson(key) {
  const box = $("lessonContent");
  box.innerHTML = lessons[key] || "";
  box.hidden = false;
  box.scrollIntoView({ behavior: "smooth", block: "center" });
}

// Start
loadDaily();
loadSurahs();
loadReciters();
</script>
</body>
</html>
