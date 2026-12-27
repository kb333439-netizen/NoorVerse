# NoorVerse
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
 --bg:#071c17;--surface:#102f26;--surface2:#173d31;--surface3:#204b3c;
 --text:#f6f2e8;--muted:#b9c9bf;--gold:#d8b66a;--gold2:#f0d99c;
 --line:#ffffff1c;--shadow:0 18px 50px #0003;--danger:#ffb4a9;--ok:#a8d8b5;
 --radius:20px;--max:1180px
}
body.light{
 --bg:#f4f1e8;--surface:#fffdf7;--surface2:#eee9dc;--surface3:#e5decd;
 --text:#26382f;--muted:#68776e;--gold:#98702c;--gold2:#79551d;
 --line:#263c2d20;--shadow:0 14px 40px #3b342015;--danger:#a23a2b;--ok:#267342
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--text);font-family:Tahoma,Arial,sans-serif;line-height:1.65;transition:background .2s,color .2s}
button,input,select{font:inherit}
button{cursor:pointer;border:0;border-radius:12px;padding:11px 16px;background:var(--gold);color:#18271e;font-weight:700;transition:transform .15s,opacity .15s}
button:hover{transform:translateY(-1px)}
button:disabled{opacity:.45;cursor:not-allowed;transform:none}
button.secondary{background:var(--surface2);color:var(--text);border:1px solid var(--line)}
button.ghost{background:transparent;color:var(--gold2);border:1px solid var(--line)}
a{color:inherit}
input,select{width:100%;min-width:0;background:var(--bg);color:var(--text);border:1px solid var(--line);border-radius:12px;padding:11px 12px}
:focus-visible{outline:2px solid var(--gold);outline-offset:3px}
header{position:sticky;top:0;z-index:20;background:color-mix(in srgb,var(--bg) 92%,transparent);backdrop-filter:blur(14px);border-bottom:1px solid var(--line)}
.header-inner{max-width:var(--max);margin:auto;padding:13px 20px;display:flex;align-items:center;gap:20px;justify-content:space-between;flex-wrap:wrap}
.brand{display:flex;align-items:center;gap:11px;text-decoration:none}
.brand-mark{width:44px;height:44px;border:1px solid var(--gold);border-radius:50%;display:grid;place-items:center;color:var(--gold2);font-size:25px}
.brand-name{font-weight:800;color:var(--gold2);font-size:20px;line-height:1.2}
.brand-sub{font-size:11px;color:var(--muted)}
nav{display:flex;gap:17px;flex-wrap:wrap}
nav a{text-decoration:none;color:var(--muted);font-size:13px}
nav a:hover{color:var(--gold2)}
.header-actions{display:flex;gap:8px;align-items:center}
.header-actions select{width:auto;max-width:130px}
main{max-width:var(--max);margin:auto;padding:25px 20px 55px}
.hero{position:relative;overflow:hidden;border:1px solid #d8b66a55;border-radius:26px;padding:45px 24px;text-align:center;background:radial-gradient(circle at 15% 15%,#d8b66a24,transparent 28%),linear-gradient(125deg,#123e30,#09271f 66%,#4a3b20);box-shadow:var(--shadow)}
.hero:after{content:"☾";position:absolute;left:7%;top:-44px;font-size:180px;color:#e5c77918;pointer-events:none}
.hero-kicker{color:#f0d99c;letter-spacing:2px;font-size:13px}
.hero h1{font-size:clamp(27px,5vw,43px);line-height:1.3;color:#f5dfaa;margin:9px 0}
.hero p{max-width:650px;margin:0 auto 18px;color:#e4e9df}
.hero .hero-actions{display:flex;justify-content:center;gap:10px;flex-wrap:wrap}
.hero .secondary{background:#ffffff13;color:#fff;border-color:#ffffff30}
.section{margin-top:32px;scroll-margin-top:100px}
.section-head{display:flex;justify-content:space-between;align-items:end;gap:12px;margin-bottom:14px;flex-wrap:wrap}
.section-head h2{margin:0;color:var(--gold2);font-size:22px}
.section-head p{margin:3px 0 0;color:var(--muted);font-size:12px}
.card{background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);padding:19px;box-shadow:var(--shadow)}
.daily{text-align:center;background:linear-gradient(145deg,var(--surface),var(--surface2))}
.arabic{font-family:"Noto Naskh Arabic","Amiri","Traditional Arabic",serif;font-size:clamp(25px,4vw,35px);line-height:2.1;color:var(--gold2);direction:rtl}
.daily .arabic{font-size:32px}
.translation-text{color:var(--muted);line-height:2;margin:8px auto;max-width:850px}
.reference{font-size:12px;color:var(--gold2)}
.toolbar{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px}
.field{display:flex;flex-direction:column;gap:6px}
.field label{font-size:12px;color:var(--muted)}
.reader-layout{display:grid;grid-template-columns:300px minmax(0,1fr);gap:15px;margin-top:15px;align-items:start}
.surah-panel{max-height:690px;overflow:auto}
.surah-list{display:flex;flex-direction:column;gap:4px;margin-top:10px}
.surah-row{display:flex;align-items:center;justify-content:space-between;gap:8px;text-align:start;padding:10px;border-radius:11px;background:transparent;color:var(--text);border:1px solid transparent;font-weight:400}
.surah-row:hover,.surah-row.active{background:var(--surface2);border-color:var(--line)}
.surah-row .surah-meta{display:flex;flex-direction:column}
.surah-row small{color:var(--muted);font-size:11px}
.surah-row .surah-ar{color:var(--gold2);font-family:serif}
.reader-top{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
.reader-top h3{margin:0;color:var(--gold2)}
.ayah-list{margin-top:12px}
.ayah{padding:18px 8px;border-bottom:1px solid var(--line);text-align:center}
.ayah:last-child{border-bottom:0}
.ayah-num{display:inline-grid;place-items:center;min-width:30px;height:30px;border:1px solid var(--gold);border-radius:50%;color:var(--gold2);font-size:12px;margin-bottom:8px}
.ayah-actions{display:flex;justify-content:center;gap:7px;flex-wrap:wrap;margin-top:9px}
.ayah-actions button{padding:7px 10px;font-size:11px}
.audio-card{margin-top:14px}
.audio-controls{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.audio-controls audio{width:100%;margin-top:10px}
.status{font-size:12px;color:var(--muted);min-height:20px}
.status.error{color:var(--danger)}.status.success{color:var(--ok)}
.two-col{display:grid;grid-template-columns:1fr 1fr;gap:15px}
.reciter-details{display:flex;gap:10px;align-items:center;flex-wrap:wrap}
.reciter-details select{flex:1;min-width:200px}
.pill{display:inline-block;padding:4px 9px;border:1px solid var(--line);border-radius:99px;color:var(--muted);font-size:11px}
.feature-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
.feature h3{color:var(--gold2);margin:0 0 8px}
.feature p{font-size:13px;color:var(--muted);margin:0 0 12px}
.lesson-content{line-height:2;color:var(--muted);font-size:14px}
.lesson-content h4{color:var(--gold2);margin-bottom:4px}
.bookmark-row{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap}
.empty{padding:28px;text-align:center;color:var(--muted)}
footer{border-top:1px solid var(--line);text-align:center;padding:30px 18px;color:var(--muted);font-size:12px}
.toast{position:fixed;bottom:18px;left:50%;transform:translateX(-50%);background:var(--surface3);border:1px solid var(--line);padding:10px 16px;border-radius:12px;z-index:50;box-shadow:var(--shadow);display:none;max-width:90vw}
@media(max-width:850px){.toolbar{grid-template-columns:repeat(2,minmax(0,1fr))}.reader-layout{grid-template-columns:1fr}.surah-panel{max-height:310px}.feature-grid{grid-template-columns:1fr 1fr}}
@media(max-width:600px){.header-inner{padding:11px 14px}nav{order:3;width:100%;justify-content:center;gap:13px}.header-actions{margin-inline-start:auto}.hero{padding:34px 16px}.toolbar,.two-col,.feature-grid{grid-template-columns:1fr}main{padding-inline:13px}.card{padding:15px}.daily .arabic{font-size:27px}}
</style>
</head>
<body>
<header>
 <div class="header-inner">
  <a class="brand" href="#home" aria-label="NoorVerse home"><span class="brand-mark">۞</span><span><span class="brand-name">NoorVerse</span><br><span class="brand-sub">نور القرآن</span></span></a>
  <nav aria-label="Main navigation">
   <a href="#home" data-i18n="navHome">خانه</a><a href="#quran" data-i18n="navQuran">قرآن</a><a href="#reciters" data-i18n="navReciters">قاریان</a><a href="#learn" data-i18n="navLearn">آموزش</a>
  </nav>
  <div class="header-actions">
   <select id="uiLanguage" aria-label="زبان رابط">
    <option value="fa">فارسی</option><option value="ru">Русский</option><option value="en">English</option><option value="ar">العربية</option><option value="tr">Türkçe</option><option value="ur">اردو</option><option value="id">Indonesia</option><option value="fr">Français</option><option value="de">Deutsch</option><option value="bn">বাংলা</option><option value="ms">Melayu</option><option value="tt">Татарча</option>
   </select>
   <button class="secondary" id="themeToggle" aria-label="تغییر پوسته">☼</button>
  </div>
 </div>
</header>
<main>
<section class="hero" id="home">
 <div class="hero-kicker">بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ</div>
 <h1 data-i18n="heroTitle">بگذار قرآن قلبت را روشن کند</h1>
 <p data-i18n="heroText">تلاوت کن، گوش بده و در پیام آیات تأمل کن.</p>
 <div class="hero-actions"><button onclick="document.querySelector('#quran').scrollIntoView({behavior:'smooth'})" data-i18n="openQuran">باز کردن قرآن</button><button class="secondary" onclick="document.querySelector('#reciters').scrollIntoView({behavior:'smooth'})" data-i18n="exploreReciters">شناخت قاریان</button></div>
</section>

<section class="section" id="daily">
 <div class="section-head"><div><h2 data-i18n="dailyTitle">آیه روز</h2><p data-i18n="dailySub">یک یادآوری کوتاه برای امروز</p></div><span class="pill">NoorVerse</span></div>
 <div class="card daily"><div class="arabic" id="dailyArabic">إِنَّ مَعَ الْعُسْرِ يُسْرًا</div><p class="translation-text" id="dailyTranslation">همانا با دشواری آسانی است.</p><div class="reference" id="dailyRef">سوره شرح، آیه ۶</div></div>
</section>

<section class="section" id="quran">
 <div class="section-head"><div><h2 data-i18n="quranTitle">قرآن کریم</h2><p data-i18n="quranSub">متن عربی و ترجمه را جداگانه انتخاب کن</p></div><span class="pill" id="apiStatus">اتصال به منابع قرآن</span></div>
 <div class="card">
  <div class="toolbar">
   <div class="field"><label for="surahSelect" data-i18n="chooseSurah">انتخاب سوره</label><select id="surahSelect"></select></div>
   <div class="field"><label for="translationSelect" data-i18n="chooseTranslation">ترجمه</label><select id="translationSelect">
    <option value="fa.ansarian">فارسی | Ansarian</option><option value="en.sahih">English | Sahih International</option><option value="ru.kuliev">Русский | Кулиев</option><option value="ur.jalandhry">اردو | جالندھری</option><option value="tr.diyanet">Türkçe | Diyanet</option><option value="fr.hamidullah">Français | Hamidullah</option><option value="de.aburida">Deutsch | Abu Rida</option><option value="id.indonesian">Indonesia | Indonesian</option>
   </select></div>
   <div class="field"><label for="surahSearch" data-i18n="searchSurah">جست‌وجوی سوره</label><input id="surahSearch" placeholder="نام یا شماره سوره"></div>
   <div class="field"><label for="viewMode" data-i18n="displayMode">نمایش</label><select id="viewMode"><option value="both">عربی + ترجمه</option><option value="arabic">عربی فقط</option><option value="translation">ترجمه فقط</option></select></div>
  </div>
  <div class="reader-layout">
   <aside class="card surah-panel"><strong data-i18n="surahList">فهرست سوره‌ها</strong><div class="surah-list" id="surahList"><div class="empty">در حال بارگذاری...</div></div></aside>
   <section class="card">
    <div class="reader-top"><div><h3 id="surahHeading">در حال آماده‌سازی</h3><div class="status" id="surahMeta"></div></div><button class="ghost" id="bookmarkCurrent" type="button">☆ <span data-i18n="saveLastRead">ذخیره آخرین آیه</span></button></div>
    <div class="ayah-list" id="ayahList"><div class="empty" data-i18n="selectPrompt">برای شروع یک سوره را انتخاب کن.</div></div>
    <div class="audio-card">
     <div class="audio-controls">
      <button id="playSurah">▶ <span data-i18n="playSurah">پخش سوره</span></button>
      <button class="secondary" id="playAyah">▶ <span data-i18n="playAyah">پخش آیه انتخاب‌شده</span></button>
      <button class="secondary" id="stopAudio">■ <span data-i18n="stop">توقف</span></button>
      <button class="secondary" id="prevAyah">‹</button><button class="secondary" id="nextAyah">›</button>
     </div>
     <audio id="audioPlayer" controls preload="none"></audio>
     <div class="status" id="audioStatus" aria-live="polite">برای پخش، یک قاری انتخاب کن.</div>
    </div>
   </section>
  </div>
 </div>
</section>

<section class="section" id="reciters">
 <div class="section-head"><div><h2 data-i18n="reciterTitle">قاریان قرآن</h2><p data-i18n="reciterSub">فهرست از سرویس MP3Quran دریافت می‌شود</p></div><span class="pill" id="reciterCount">در حال دریافت...</span></div>
 <div class="card">
  <div class="toolbar">
   <div class="field"><label for="reciterSearch" data-i18n="searchReciter">جست‌وجوی قاری</label><input id="reciterSearch" placeholder="نام قاری..."></div>
   <div class="field"><label for="reciterSelect" data-i18n="chooseReciter">قاری</label><select id="reciterSelect"><option value="">در حال دریافت...</option></select></div>
   <div class="field"><label for="moshafSelect" data-i18n="chooseMoshaf">مجموعه تلاوت / روایت</label><select id="moshafSelect"><option value="">ابتدا قاری را انتخاب کن</option></select></div>
   <div class="field"><label data-i18n="availability">دسترسی صوت</label><div class="status" id="moshafInfo">اطلاعات مجموعه پس از انتخاب نمایش داده می‌شود.</div></div>
  </div>
  <p class="status" id="reciterStatus" aria-live="polite">فهرست قاریان در حال بارگذاری است.</p>
 </div>
</section>

<section class="section" id="saved">
 <div class="section-head"><div><h2 data-i18n="savedTitle">نشانک و ادامه مطالعه</h2><p data-i18n="savedSub">آخرین محل مطالعه در همین مرورگر ذخیره می‌شود</p></div></div>
 <div class="card bookmark-row"><div><strong id="savedLabel">هنوز نشانکی ذخیره نشده است.</strong><div class="status" data-i18n="localOnly">این اطلاعات فقط روی همین دستگاه ذخیره می‌شود.</div></div><button class="secondary" id="resumeReading" disabled data-i18n="resume">ادامه مطالعه</button></div>
</section>

<section class="section" id="learn">
 <div class="section-head"><div><h2 data-i18n="learnTitle">یادگیری قرآن</h2><p data-i18n="learnSub">مقدمه‌ای برای شروع یادگیری</p></div></div>
 <div class="feature-grid">
  <article class="card feature"><h3 data-i18n="alphabetTitle">الفبای عربی</h3><p data-i18n="alphabetText">با شکل حروف عربی و شیوه پیوستن آن‌ها در واژه‌ها آشنا شو.</p><button class="secondary" onclick="showLesson('alphabet')" data-i18n="learnMore">مشاهده درس</button></article>
  <article class="card feature"><h3 data-i18n="tajweedTitle">مقدمه تجوید</h3><p data-i18n="tajweedText">با مفاهیم پایه مانند مخارج حروف، مد و غنه آشنا شو.</p><button class="secondary" onclick="showLesson('tajweed')" data-i18n="learnMore">مشاهده درس</button></article>
  <article class="card feature"><h3 data-i18n="prayerTitle">آموزش نماز</h3><p data-i18n="prayerText">مرور کلی مراحل نماز با توجه به تفاوت‌های فقهی.</p><button class="secondary" onclick="showLesson('prayer')" data-i18n="learnMore">مشاهده درس</button></article>
 </div>
 <div class="card lesson-content" id="lessonContent" hidden></div>
</section>
</main>
<footer><strong>NoorVerse | نور القرآن</strong><p data-i18n="footerText">قرآن را بخوان، گوش بده و در معناهای آن تأمل کن.</p><p>Quran text and audio are provided by external services. Translation is an interpretation of meaning.</p></footer>
<div class="toast" id="toast" role="status" aria-live="polite"></div>

<script>
"use strict";
const QAPI="https://api.alquran.cloud/v1";
const MAPI="https://mp3quran.net/api/v3";
const $=id=>document.getElementById(id);
const state={surahs:[],surah:1,ayahs:[],translations:[],reciters:[],reciter:null,moshaf:null,selectedAyah:1,playingMode:"",audioQueue:[],queueIndex:0,requestToken:0};
const editions={
 "fa.ansarian":"فارسی | Ansarian","en.sahih":"English | Sahih International","ru.kuliev":"Русский | Кулиев","ur.jalandhry":"اردو | جالندھری","tr.diyanet":"Türkçe | Diyanet","fr.hamidullah":"Français | Hamidullah","de.aburida":"Deutsch | Abu Rida","id.indonesian":"Indonesia | Indonesian"
};
const i18n={
 fa:{navHome:"خانه",navQuran:"قرآن",navReciters:"قاریان",navLearn:"آموزش",heroTitle:"بگذار قرآن قلبت را روشن کند",heroText:"تلاوت کن، گوش بده و در پیام آیات تأمل کن.",openQuran:"باز کردن قرآن",exploreReciters:"شناخت قاریان",dailyTitle:"آیه روز",dailySub:"یک یادآوری کوتاه برای امروز",quranTitle:"قرآن کریم",quranSub:"متن عربی و ترجمه را جداگانه انتخاب کن",chooseSurah:"انتخاب سوره",chooseTranslation:"ترجمه",searchSurah:"جست‌وجوی سوره",displayMode:"نمایش",surahList:"فهرست سوره‌ها",saveLastRead:"ذخیره آخرین آیه",selectPrompt:"برای شروع یک سوره را انتخاب کن.",playSurah:"پخش سوره",playAyah:"پخش آیه انتخاب‌شده",stop:"توقف",reciterTitle:"قاریان قرآن",reciterSub:"فهرست از سرویس MP3Quran دریافت می‌شود",searchReciter:"جست‌وجوی قاری",chooseReciter:"قاری",chooseMoshaf:"مجموعه تلاوت / روایت",availability:"دسترسی صوت",savedTitle:"نشانک و ادامه مطالعه",savedSub:"آخرین محل مطالعه در همین مرورگر ذخیره می‌شود",localOnly:"این اطلاعات فقط روی همین دستگاه ذخیره می‌شود.",resume:"ادامه مطالعه",learnTitle:"یادگیری قرآن",learnSub:"مقدمه‌ای برای شروع یادگیری",alphabetTitle:"الفبای عربی",alphabetText:"با شکل حروف عربی و شیوه پیوستن آن‌ها در واژه‌ها آشنا شو.",tajweedTitle:"مقدمه تجوید",tajweedText:"با مفاهیم پایه مانند مخارج حروف، مد و غنه آشنا شو.",prayerTitle:"آموزش نماز",prayerText:"مرور کلی مراحل نماز با توجه به تفاوت‌های فقهی.",learnMore:"مشاهده درس",footerText:"قرآن را بخوان، گوش بده و در معناهای آن تأمل کن."},
 en:{navHome:"Home",navQuran:"Quran",navReciters:"Reciters",navLearn:"Learn",heroTitle:"Let the Quran Light Your Heart",heroText:"Read, listen and reflect on the message of the verses.",openQuran:"Open Quran",exploreReciters:"Explore reciters",dailyTitle:"Verse of the Day",dailySub:"A short reminder for today",quranTitle:"The Holy Quran",quranSub:"Choose Arabic text and translation separately",chooseSurah:"Choose surah",chooseTranslation:"Translation",searchSurah:"Search surah",displayMode:"Display",surahList:"Surah list",saveLastRead:"Save last ayah",selectPrompt:"Choose a surah to begin.",playSurah:"Play surah",playAyah:"Play selected ayah",stop:"Stop",reciterTitle:"Quran reciters",reciterSub:"List provided by MP3Quran",searchReciter:"Search reciter",chooseReciter:"Reciter",chooseMoshaf:"Recitation / riwayah",availability:"Audio availability",savedTitle:"Bookmark and continue",savedSub:"Your last reading place is saved in this browser",localOnly:"This information stays on this device.",resume:"Resume",learnTitle:"Learn Quran",learnSub:"An introduction to learning",alphabetTitle:"Arabic alphabet",alphabetText:"Learn Arabic letter forms and how letters connect.",tajweedTitle:"Introduction to tajweed",tajweedText:"Explore articulation points, madd and ghunnah.",prayerTitle:"Prayer guide",prayerText:"A general overview that acknowledges jurisprudential differences.",learnMore:"Open lesson",footerText:"Read, listen and reflect on the Quran."},
 ru:{navHome:"Главная",navQuran:"Коран",navReciters:"Чтецы",navLearn:"Обучение",heroTitle:"Пусть Коран освещает ваше сердце",heroText:"Читайте, слушайте и размышляйте над аятами.",openQuran:"Открыть Коран",exploreReciters:"Чтецы",dailyTitle:"Аят дня",dailySub:"Короткое напоминание на сегодня",quranTitle:"Священный Коран",quranSub:"Выберите арабский текст и перевод отдельно",chooseSurah:"Выберите суру",chooseTranslation:"Перевод",searchSurah:"Поиск суры",displayMode:"Отображение",surahList:"Список сур",saveLastRead:"Сохранить аят",selectPrompt:"Выберите суру.",playSurah:"Слушать суру",playAyah:"Слушать выбранный аят",stop:"Стоп",reciterTitle:"Чтецы Корана",reciterSub:"Список предоставлен MP3Quran",searchReciter:"Поиск чтеца",chooseReciter:"Чтец",chooseMoshaf:"Чтение / риваят",availability:"Доступность аудио",savedTitle:"Закладка и продолжение",savedSub:"Последнее место чтения сохраняется в этом браузере",localOnly:"Данные хранятся только на этом устройстве.",resume:"Продолжить",learnTitle:"Изучение Корана",learnSub:"Введение в обучение",alphabetTitle:"Арабский алфавит",alphabetText:"Изучите формы арабских букв и их соединение.",tajweedTitle:"Введение в таджвид",tajweedText:"Основы: места образования звуков, мадд и гунна.",prayerTitle:"Обучение намазу",prayerText:"Общий обзор с учётом различий в фикхе.",learnMore:"Открыть урок",footerText:"Читайте Коран, слушайте и размышляйте."}
};
function locale(){return $("uiLanguage").value}
function tr(key){return (i18n[locale()]||i18n.fa)[key]||i18n.fa[key]||key}
function applyLanguage(){
 const lang=locale();document.documentElement.lang=lang;
 document.documentElement.dir=["fa","ar","ur"].includes(lang)?"rtl":"ltr";
 document.querySelectorAll("[data-i18n]").forEach(el=>{const k=el.dataset.i18n;if(tr(k))el.textContent=tr(k)});
 localStorage.setItem("nv-lang",lang);
}
$("uiLanguage").value=localStorage.getItem("nv-lang")||"fa";
$("uiLanguage").addEventListener("change",applyLanguage);applyLanguage();
if(localStorage.getItem("nv-theme")==="light")document.body.classList.add("light");
$("themeToggle").addEventListener("click",()=>{document.body.classList.toggle("light");localStorage.setItem("nv-theme",document.body.classList.contains("light")?"light":"dark")});
function toast(msg){const el=$("toast");el.textContent=msg;el.style.display="block";clearTimeout(toast.timer);toast.timer=setTimeout(()=>el.style.display="none",2600)}
function setStatus(id,msg,type=""){const el=$(id);el.textContent=msg;el.className="status "+type}
async function fetchJSON(url){
 const r=await fetch(url,{headers:{Accept:"application/json"}});
 if(!r.ok)throw new Error("HTTP "+r.status);
 const j=await r.json();
 if(j.code&&j.code!==200)throw new Error(j.status||"API error");
 return j.data;
}
function pad3(n){return String(n).padStart(3,"0")}
function safeText(node,text){node.textContent=text??""}
function getSaved(){try{return JSON.parse(localStorage.getItem("nv-bookmark")||"null")}catch{return null}}
function updateSavedUI(){
 const b=getSaved();$("savedLabel").textContent=b?`${b.surahName||"Surah"} • Ayah ${b.ayah}`:"هنوز نشانکی ذخیره نشده است.";
 $("resumeReading").disabled=!b;
}
async function loadSurahs(){
 try{
  state.surahs=await fetchJSON(QAPI+"/surah");
  $("surahSelect").replaceChildren();
  state.surahs.forEach(s=>{const o=document.createElement("option");o.value=s.number;o.textContent=`${s.number}. ${s.englishName} • ${s.name}`;$("surahSelect").append(o)});
  renderSurahList();
  const saved=getSaved();const initial=saved?.surah||Number(localStorage.getItem("nv-last-surah"))||1;
  await openSurah(initial,saved?.ayah||1);
  $("apiStatus").textContent="متصل";
 }catch(e){$("apiStatus").textContent="خطای اتصال";$("surahList").textContent="فهرست سوره‌ها بارگذاری نشد. اتصال اینترنت را بررسی کن.";console.error(e)}
}
function renderSurahList(){
 const q=$("surahSearch").value.trim().toLowerCase();const box=$("surahList");box.replaceChildren();
 const filtered=state.surahs.filter(s=>String(s.number)===q||s.name.includes(q)||s.englishName.toLowerCase().includes(q)||s.englishNameTranslation.toLowerCase().includes(q));
 filtered.forEach(s=>{
  const b=document.createElement("button");b.type="button";b.className="surah-row"+(s.number===state.surah?" active":"");
  const left=document.createElement("span");left.className="surah-meta";
  const name=document.createElement("strong");name.textContent=`${s.number}. ${s.englishName}`;
  const meta=document.createElement("small");meta.textContent=`${s.englishNameTranslation} • ${s.numberOfAyahs} آیه`;
  const ar=document.createElement("span");ar.className="surah-ar";ar.textContent=s.name;left.append(name,meta);b.append(left,ar);b.addEventListener("click",()=>openSurah(s.number));box.append(b);
 });
 if(!filtered.length){const p=document.createElement("p");p.className="empty";p.textContent="سوره‌ای پیدا نشد.";box.append(p)}
}
$("surahSearch").addEventListener("input",renderSurahList);
$("surahSelect").addEventListener("change",e=>openSurah(Number(e.target.value)));
$("translationSelect").addEventListener("change",()=>openSurah(state.surah,state.selectedAyah));
$("viewMode").addEventListener("change",()=>renderAyahs());
async function openSurah(number,focusAyah=1){
 const token=++state.requestToken;state.surah=Number(number);state.selectedAyah=Number(focusAyah)||1;
 $("surahSelect").value=state.surah;$("surahHeading").textContent="در حال دریافت...";
 $("ayahList").replaceChildren();setStatus("audioStatus","برای پخش، قاری را انتخاب کن.");
 try{
  const edition=$("translationSelect").value;
  const [ar,trn]=await Promise.all([fetchJSON(`${QAPI}/surah/${state.surah}/quran-uthmani`),fetchJSON(`${QAPI}/surah/${state.surah}/${edition}`)]);
  if(token!==state.requestToken)return;
  if(ar.ayahs.length!==trn.ayahs.length)throw new Error("تعداد آیات ترجمه با متن عربی یکسان نیست.");
  state.ayahs=ar.ayahs.map((a,i)=>({number:a.numberInSurah,arabic:a.text,translation:trn.ayahs[i].text,audio:a.audio||null}));
  const surahInfo=state.surahs.find(s=>s.number===state.surah);
  $("surahHeading").textContent=`${ar.name} • ${ar.englishName}`;
  $("surahMeta").textContent=`${ar.numberOfAyahs} آیه • ${ar.revelationType==="Meccan"?"مکی":"مدنی"}`;
  renderAyahs();renderSurahList();localStorage.setItem("nv-last-surah",state.surah);
  if(focusAyah>1)setTimeout(()=>document.getElementById("ayah-"+focusAyah)?.scrollIntoView({block:"center",behavior:"smooth"}),100);
 }catch(e){if(token!==state.requestToken)return;$("ayahList").textContent="بارگذاری این سوره یا ترجمه ناموفق بود. ترجمه دیگری انتخاب کن یا اتصال را بررسی کن.";setStatus("audioStatus",e.message,"error");console.error(e)}
}
function renderAyahs(){
 const box=$("ayahList");box.replaceChildren();const mode=$("viewMode").value;
 state.ayahs.forEach(a=>{
  const article=document.createElement("article");article.className="ayah";article.id="ayah-"+a.number;
  const n=document.createElement("span");n.className="ayah-num";n.textContent=a.number;
  article.append(n);
  if(mode!=="translation"){const ar=document.createElement("div");ar.className="arabic";ar.textContent=a.arabic;article.append(ar)}
  if(mode!=="arabic"){const t=document.createElement("p");t.className="translation-text";t.textContent=a.translation;article.append(t)}
  const actions=document.createElement("div");actions.className="ayah-actions";
  const play=document.createElement("button");play.type="button";play.className="secondary";play.textContent="▶ پخش این آیه";play.addEventListener("click",()=>{state.selectedAyah=a.number;playSelectedAyah()});
  const save=document.createElement("button");save.type="button";save.className="ghost";save.textContent="☆ ذخیره";save.addEventListener("click",()=>saveBookmark(a.number));
  actions.append(play,save);article.append(actions);box.append(article);
 });
}
function saveBookmark(ayah){
 const s=state.surahs.find(x=>x.number===state.surah);const b={surah:state.surah,surahName:s?.englishName||"",ayah,updatedAt:Date.now()};
 localStorage.setItem("nv-bookmark",JSON.stringify(b));state.selectedAyah=ayah;updateSavedUI();toast("نشانک ذخیره شد.");
}
$("bookmarkCurrent").addEventListener("click",()=>saveBookmark(state.selectedAyah));
$("resumeReading").addEventListener("click",()=>{const b=getSaved();if(b)openSurah(b.surah,b.ayah)});
updateSavedUI();

async function loadReciters(){
 try{
  const data=await fetchJSON(`${MAPI}/reciters?language=ar`);
  state.reciters=Array.isArray(data)?data:(data.reciters||[]);
  renderReciterOptions(state.reciters);
  $("reciterCount").textContent=`${state.reciters.length} قاری / مجموعه`;
  setStatus("reciterStatus","فهرست از MP3Quran دریافت شد. تعداد نمایش‌داده‌شده مربوط به رکوردهای API است.");
  if(state.reciters.length){$("reciterSelect").value="0";selectReciter(0)}
 }catch(e){
  $("reciterSelect").innerHTML='<option value="">فهرست قاریان در دسترس نیست</option>';
  $("reciterCount").textContent="دریافت ناموفق";
  setStatus("reciterStatus","سرویس قاریان در دسترس نیست. بعداً دوباره تلاش کن.","error");console.error(e);
 }
}
function renderReciterOptions(list){
 const select=$("reciterSelect");select.replaceChildren();
 list.forEach((r,i)=>{const o=document.createElement("option");o.value=i;o.textContent=r.name||`Reciter ${i+1}`;select.append(o)});
 if(!list.length){const o=document.createElement("option");o.textContent="قاری پیدا نشد";select.append(o)}
}
$("reciterSearch").addEventListener("input",()=>{
 const q=$("reciterSearch").value.trim().toLowerCase();
 const filtered=state.reciters.filter(r=>(r.name||"").toLowerCase().includes(q));
 renderReciterOptions(filtered);
 $("reciterSelect").dataset.filtered="1";
});
$("reciterSelect").addEventListener("change",()=>{
 const q=$("reciterSearch").value.trim().toLowerCase();
 const list=q?state.reciters.filter(r=>(r.name||"").toLowerCase().includes(q)):state.reciters;
 selectReciter(Number($("reciterSelect").value),list);
});
function selectReciter(index,list=state.reciters){
 state.reciter=list[index]||null;state.moshaf=null;
 const sel=$("moshafSelect");sel.replaceChildren();
 const moshafs=state.reciter?.moshaf||[];
 moshafs.forEach((m,i)=>{const o=document.createElement("option");o.value=i;o.textContent=m.name||`Moshaf ${i+1}`;sel.append(o)});
 if(moshafs.length){sel.value="0";selectMoshaf(0)}
 else{$("moshafInfo").textContent="برای این رکورد مجموعه صوتی ثبت نشده است."}
}
function selectMoshaf(index){
 const m=state.reciter?.moshaf?.[index];state.moshaf=m||null;
 if(!m){$("moshafInfo").textContent="مجموعه صوتی موجود نیست.";return}
 const allowed=(m.surah_list||"").split(",").filter(Boolean);
 $("moshafInfo").textContent=`${m.name||"مجموعه تلاوت"} • ${allowed.length?allowed.length+" سوره در فهرست API":"فهرست سوره‌ها مشخص نشده"}`;
}
$("moshafSelect").addEventListener("change",e=>selectMoshaf(Number(e.target.value)));
function surahAudioUrl(surah){
 if(!state.moshaf?.server)return null;
 const allowed=(state.moshaf.surah_list||"").split(",").filter(Boolean);
 if(allowed.length&&!allowed.includes(String(surah)))return null;
 return state.moshaf.server+pad3(surah)+".mp3";
}
function stopPlayback(){const a=$("audioPlayer");a.pause();a.removeAttribute("src");a.load();state.audioQueue=[];state.playingMode="";setStatus("audioStatus","پخش متوقف شد.")}
$("stopAudio").addEventListener("click",stopPlayback);
$("playSurah").addEventListener("click",async()=>{
 const url=surahAudioUrl(state.surah);
 if(!url){setStatus("audioStatus","برای این قاری فایل سوره در اطلاعات API موجود نیست. قاری یا مجموعه دیگری انتخاب کن.","error");return}
 state.playingMode="surah";const audio=$("audioPlayer");audio.src=url;audio.load();
 try{await audio.play();setStatus("audioStatus","در حال پخش سوره.");}
 catch(e){setStatus("audioStatus",e.name==="NotAllowedError"?"مرورگر پخش خودکار را متوقف کرد. دوباره دکمه پخش را لمس کن.":"پخش فایل آغاز نشد.","error")}
});
async function playSelectedAyah(){
 const ayah=state.ayahs.find(a=>a.number===state.selectedAyah);
 if(!ayah){setStatus("audioStatus","آیه انتخاب‌شده پیدا نشد.","error");return}
 if(!ayah.audio){setStatus("audioStatus","برای این آیه نشانی صوتی از منبع دریافت نشد. از پخش سوره استفاده کن.","error");return}
 state.playingMode="ayah";const audio=$("audioPlayer");audio.src=ayah.audio;audio.load();
 try{await audio.play();setStatus("audioStatus",`در حال پخش آیه ${ayah.number}`)}
 catch(e){setStatus("audioStatus",e.name==="NotAllowedError"?"برای شروع، دکمه پخش را دوباره لمس کن.":"فایل صوتی پخش نشد.","error")}
}
$("playAyah").addEventListener("click",playSelectedAyah);
$("prevAyah").addEventListener("click",()=>{state.selectedAyah=Math.max(1,state.selectedAyah-1);document.getElementById("ayah-"+state.selectedAyah)?.scrollIntoView({behavior:"smooth",block:"center"})});
$("nextAyah").addEventListener("click",()=>{state.selectedAyah=Math.min(state.ayahs.length,state.selectedAyah+1);document.getElementById("ayah-"+state.selectedAyah)?.scrollIntoView({behavior:"smooth",block:"center"})});
$("audioPlayer").addEventListener("ended",async()=>{
 if(state.playingMode!=="ayah")return;
 if(state.selectedAyah<state.ayahs.length){state.selectedAyah++;await playSelectedAyah();document.getElementById("ayah-"+state.selectedAyah)?.scrollIntoView({behavior:"smooth",block:"center"})}
 else setStatus("audioStatus","تلاوت آیه‌به‌آیه این سوره به پایان رسید.","success");
});
$("audioPlayer").addEventListener("error",()=>{if($("audioPlayer").src)setStatus("audioStatus","فایل صوتی در دسترس نیست یا قالب آن پشتیبانی نمی‌شود.","error")});

async function loadDaily(){
 try{
  const [ar,translation]=await Promise.all([
   fetchJSON(`${QAPI}/ayah/94:5/quran-uthmani`),
   fetchJSON(`${QAPI}/ayah/94:5/${$("translationSelect").value}`)
  ]);
  $("dailyArabic").textContent=ar.text;$("dailyTranslation").textContent=translation.text;
  $("dailyRef").textContent="سوره الشرح • آیه ۵";
 }catch(e){$("dailyTranslation").textContent="ترجمه آیه در حال حاضر در دسترس نیست."}
}
$("translationSelect").addEventListener("change",loadDaily);

const lessons={
 alphabet:`<h3>الفبای عربی</h3><p>الفبای عربی ۲۸ حرف دارد. شکل برخی حروف با توجه به جایگاه آن‌ها در واژه تغییر می‌کند. برای یادگیری، ابتدا نام و صدای هر حرف را بشناس و سپس شکل آغازین، میانی و پایانی آن را تمرین کن.</p><p><strong>نمونه حروف:</strong> ا ب ت ث ج ح خ د ذ ر ز س ش ص ض ط ظ ع غ ف ق ك ل م ن ه و ي</p><p>تلفظ دقیق برخی حروف عربی در زبان‌های دیگر معادل مستقیمی ندارد؛ شنیدن نمونه از معلم معتبر کمک‌کننده است.</p>`,
 tajweed:`<h3>مقدمه تجوید</h3><p><strong>مخارج حروف:</strong> محل تولید صدا در دستگاه گفتار. <strong>مد:</strong> کشش برخی صداها طبق قواعد تلاوت. <strong>غنه:</strong> صدای خیشومی در موارد مشخص.</p><p>این توضیح صرفاً آشنایی مقدماتی است. برای تلفظ صحیح، تمرین شنیداری با معلم واجد صلاحیت و یک مصحف آموزشی معتبر لازم است.</p>`,
 prayer:`<h3>آموزش مقدماتی نماز</h3><p>در نماز، نیت، تکبیر آغازین، قرائت، رکوع، سجده، تشهد و سلام از اجزای شناخته‌شده‌اند. ترتیب و برخی جزئیات اجرایی میان مذاهب فقهی تفاوت دارد.</p><p>این بخش راهنمای جامع فقهی یا فتوا نیست. برای یادگیری عملی، از آموزش معتبر مذهب خود و راهنمایی فرد آگاه استفاده کن.</p>`
};
function showLesson(key){const box=$("lessonContent");box.innerHTML=lessons[key]||"";box.hidden=false;box.scrollIntoView({behavior:"smooth",block:"center"})}
loadDaily();loadSurahs();loadReciters();
</script>
</body>
</html>
