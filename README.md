[27/12, 10:57 pm] Afzal Bahy Ac: <!DOCTYPE html>
<html lang="ur" dir="rtl" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>مرکزی جامعہ سیفیہ محمدیہ کاکول ایبٹ آباد | Markazi Jamia Saifia Muhammadia</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Nastaliq+Urdu:wght@400;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            urdu: ['"Noto Nastaliq Urdu"', 'serif'],
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
          },
          colors: {
            emeraldDeep: '#064e3b',
            emeraldMid: '#047857',
            goldAccent: '#d97706',
            goldLight: '#fef3c7',
          }
        }
      }
    }
  </script>
  <style>
    body {
      font-family: 'Noto Nastaliq Urdu', 'Plus Jakarta Sans', serif;
      line-height: 2.1;
    }
    .ltr-num, input[type="number"], input[type="tel"], input[type="password"], .en-text {
      font-family: 'Plus Jakarta Sans', sans-serif;
      direction: ltr;
    }
    .urdu-input {
      font-family: 'Noto Nastaliq Urdu', serif;
      line-height: 2;
    }
    /* Custom scrollbar */
    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: #f1f5f9; }
    ::-webkit-scrollbar-thumb { background: #047857; border-radius: 4px; }
    .dark ::-webkit-scrollbar-track { background: #0f172a; }
    
    /* Half-A4 Receipt Styling */
    #receiptRenderArea {
      width: 794px;
      min-height: 550px;
      background: #ffffff !important;
      color: #0f172a !important;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 dark:bg-slate-950 dark:text-slate-100 transition-colors duration-300">

  <!-- Frozen Top Navbar -->
  <header class="sticky top-0 z-50 bg-white/95 dark:bg-slate-900/95 backdrop-blur-md border-b border-emerald-700/20 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 py-2.5 flex items-center justify-between gap-3">
      <!-- Logo & Title -->
      <div class="flex items-center gap-3">
        <div class="relative group">
          <img id="headerLogo" src="" alt="Jamia Logo" class="w-12 h-12 md:w-14 md:h-14 rounded-full object-cover border-2 border-amber-500 shadow-md bg-emerald-900" />
        </div>
        <div>
          <h1 id="headerTitleUrdu" class="text-base md:text-xl font-bold text-emerald-900 dark:text-emerald-400 leading-snug">
            مرکزی جامعہ سیفیہ محمدیہ کاکول ایبٹ آباد
          </h1>
          <p id="headerTitleEn" class="en-text text-xs text-slate-500 dark:text-slate-400 font-semibold tracking-wide text-right">
            Markazi Jamia Saifia Muhammadia Kakol Abbottabad
          </p>
        </div>
      </div>
[27/12, 10:59 pm] Afzal Bahy Ac: <!-- Nav Links (Desktop) -->
      <nav class="hidden lg:flex items-center gap-5 text-sm font-semibold text-slate-700 dark:text-slate-200">
        <a href="#intro" class="hover:text-emerald-700 dark:hover:text-emerald-400">تعارف</a>
        <a href="#branches" class="hover:text-emerald-700 dark:hover:text-emerald-400">شاخیں و پرنسپل</a>
        <a href="#shura" class="hover:text-emerald-700 dark:hover:text-emerald-400">مجلسِ شوریٰ</a>
        <a href="#education" class="hover:text-emerald-700 dark:hover:text-emerald-400">نظامِ تعلیم</a>
        <a href="#ulama" class="hover:text-emerald-700 dark:hover:text-emerald-400">خدماتِ علماء</a>
        <a href="#gallery" class="hover:text-emerald-700 dark:hover:text-emerald-400">تصویری ریکارڈ</a>
        <a href="#utility-bills" class="hover:text-emerald-700 dark:hover:text-emerald-400">گیس و بجلی بلز</a>
        <a href="#admission" class="hover:text-emerald-700 dark:hover:text-emerald-400">آن لائن داخلہ</a>
        <a href="#finance" class="hover:text-emerald-700 dark:hover:text-emerald-400">فیس / چندہ</a>
      </nav>

      <!-- Action Controls -->
      <div class="flex items-center gap-2">
        <button onclick="toggleTheme()" title="تھیم تبدیل کریں" class="p-2 rounded-lg bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-amber-400 hover:bg-emerald-50 dark:hover:bg-slate-700 border border-slate-200 dark:border-slate-700">
          <span id="themeIcon" class="en-text text-sm font-bold">🌙</span>
        </button>
        <button onclick="openAdminModal()" class="px-3 py-1.5 rounded-lg bg-emerald-800 hover:bg-emerald-700 text-white text-xs md:text-sm font-semibold shadow flex items-center gap-1.5">
          <span>ایڈمن پینل</span>
          <span class="en-text text-xs">🔐</span>
        </button>
        <button onclick="toggleMobileMenu()" class="lg:hidden p-2 rounded-lg bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200">
          ☰
        </button>
      </div>
    </div>

    <!-- Mobile Dropdown Menu -->
    <div id="mobileMenu" class="hidden lg:hidden bg-white dark:bg-slate-900 border-t border-slate-200 dark:border-slate-800 px-4 py-3 space-y-2 text-sm">
      <div class="grid grid-cols-2 gap-2">
        <a href="#intro" onclick="toggleMobileMenu()" class="p-2 rounded bg-slate-50 dark:bg-slate-800">تعارف و سہولیات</a>
        <a href="#branches" onclick="toggleMobileMenu()" class="p-2 rounded bg-slate-50 dark:bg-slate-800">شاخیں و پرنسپل</a>
        <a href="#shura" onclick="toggleMobileMenu()" class="p-2 rounded bg-slate-50 dark:bg-slate-800">مجلسِ شوریٰ</a>
        <a href="#education" onclick="toggleMobileMenu()" class="p-2 rounded bg-slate-50 dark:bg-slate-800">نظامِ تعلیم و ہاسٹل</a>
        <a href="#ulama" onclick="toggleMobileMenu()" class="p-2 rounded bg-slate-50 dark:bg-slate-800">فارغ التحصیل علماء</a>
        <a href="#achievements" onclick="toggleMobileMenu()" class="p-2 rounded bg-slate-50 dark:bg-slate-800">کامیابیاں و منصوبے</a>
        <a href="#gallery" onclick="toggleMobileMenu()" class="p-2 rounded bg-slate-50 dark:bg-slate-800">تصویری ریکارڈ</a>
        <a href="#utility-bills" onclick="toggleMobileMenu()" class="p-2 rounded bg-slate-50 dark:bg-slate-800">گیس و بجلی بلز</a>
        <a href="#admission" onclick="toggleMobileMenu()" class="p-2 rounded bg-emerald-50 dark:bg-emerald-900/40 text-emerald-800 dark:text-emerald-300 font-bold">آن لائن داخلہ فارم</a>
        <a href="#finance" onclick="toggleMobileMenu()" class="col-span-2 p-2 rounded bg-amber-50 dark:bg-amber-900/30 text-amber-800 dark:text-amber-300 font-bold text-center">آن لائن فیس / چندہ و بینک اکاؤنٹ</a>
      </div>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="relative bg-gradient-to-bl from-emerald-950 via-emerald-900 to-teal-900 text-white py-12 md:py-16 px-4 overflow-hidden">
    <div class="max-w-7xl mx-auto relative z-10 grid md:grid-cols-12 gap-8 items-center">
      <div class="md:col-span-8 space-y-4">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/20 border border-amber-400/40 text-amber-300 text-xs md:text-sm">
          <span>علمِ نبوی ﷺ، تزکیۂ نفس اور خدمتِ دین کا عظیم مرکز</span>
        </div>
        <h2 id="heroTitle" class="text-2xl md:text-4xl font-bold leading-relaxed">
          مرکزی جامعہ سیفیہ محمدیہ کاکول ایبٹ آباد
        </h2>
        <p id="heroSubtitle" class="text-emerald-100 text-sm md:text-base max-w-3xl leading-loose">
          قرآن و سنت، فقہِ اسلامی، حفظ و ناظرہ اور عصری علوم کا حسین امتزاج — جہاں ملک و بیرونِ ملک دینِ متین کی خدمت کرنے والے باصلاحیت علماء و حفاظ تیار کیے جاتے ہیں۔
        </p>
        <div class="pt-3 flex flex-wrap gap-3">
          <a href="#admission" class="px-5 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold text-sm shadow-lg transition">
            آن لائن داخلہ فارم پُر کریں
          </a>
          <a href="#finance" class="px-5 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 border border-white/30 text-white font-semibold text-sm transition">
            آن لائن فیس / چندہ جمع کروائیں
          </a>
        </div>
      </div>
      <div class="md:col-span-4 flex justify-center">
        <div class="bg-white/10 backdrop-blur-md border border-white/20 rounded-2xl p-6 text-center shadow-2xl w-full max-w-xs">
          <img id="heroLogo" src="" alt="Jamia Emblem" class="w-28 h-28 mx-auto rounded-full border-4 border-amber-400 shadow-lg object-cover bg-emerald-950 mb-3" />
          <p class="font-bold text-lg text-amber-300">کاکول، ایبٹ آباد</p>
          <p class="en-text text-xs text-emerald-200 mt-1">Khyber Pakhtunkhwa, Pakistan</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Key Metrics Strip (Points 1, 3, 7, 10) -->
  <section class="max-w-7xl mx-auto px-4 -mt-8 relative z-20">
    <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
      <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 shadow-md border border-slate-200 dark:border-slate-800 text-center">
        <p class="text-xs text-slate-500 dark:text-slate-400 font-semibold">کل شاخیں (Total Branches)</p>
        <p id="statBranches" class="ltr-num text-3xl font-extrabold text-emerald-800 dark:text-emerald-400 my-1">12</p>
        <p class="text-xs text-emerald-600 dark:text-emerald-500">ایبٹ آباد و گردونواح</p>
      </div>
      <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 shadow-md border border-slate-200 dark:border-slate-800 text-center">
        <p class="text-xs text-slate-500 dark:text-slate-400 font-semibold">کل عملہ و اساتذہ (Total Staff)</p>
        <p id="statStaff" class="ltr-num text-3xl font-extrabold text-amber-600 dark:text-amber-400 my-1">145</p>
        <p class="text-xs text-slate-500">مدرّسین، منتظمین و خدام</p>
      </div>
      <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 shadow-md border border-slate-200 dark:border-slate-800 text-center">
        <p class="text-xs text-slate-500 dark:text-slate-400 font-semibold">سالانہ فارغ التحصیل طلبہ</p>
        <p id="statAnnualGrads" class="ltr-num text-3xl font-extrabold text-emerald-800 dark:text-emerald-400 my-1">180+</p>
        <p class="text-xs text-slate-500">حفاظ، قراء و علماء</p>
      </div>
      <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 shadow-md border border-slate-200 dark:border-slate-800 text-center">
        <p class="text-xs text-slate-500 dark:text-slate-400 font-semibold">کل فارغ التحصیل علماء کرام</p>
        <p id="statTotalUlama" class="ltr-num text-3xl font-extrabold text-amber-600 dark:text-amber-400 my-1">1,250+</p>
        <p class="text-xs text-slate-500">اندرون و بیرونِ ملک مصروفِ عمل</p>
      </div>
    </div>
  </section>
[27/12, 11:00 pm] Afzal Bahy Ac: <!-- Main Content Container -->
  <main class="max-w-7xl mx-auto px-4 py-12 space-y-16">

    <!-- 5 & 13. Idare ka Mukammal Taaruf & Saholiyat -->
    <section id="intro" class="scroll-mt-24 grid lg:grid-cols-12 gap-8 items-start">
      <div class="lg:col-span-7 bg-white dark:bg-slate-900 p-6 md:p-8 rounded-2xl shadow-sm border border-slate-200 dark:border-slate-800">
        <div class="flex items-center gap-2 text-amber-600 font-bold text-sm mb-1">
          <span>🕌</span>
          <span>تعارفِ جامعہ</span>
        </div>
        <h3 class="text-2xl font-bold text-emerald-900 dark:text-emerald-400 mb-4">ادارے کا مکمل تعارف</h3>
        <div id="jamiaIntroText" class="space-y-4 text-slate-700 dark:text-slate-300 text-sm md:text-base leading-loose">
          <p>
            <strong>مرکزی جامعہ سیفیہ محمدیہ کاکول ایبٹ آباد</strong> ایک عظیم دینی، علمی اور روحانی درسگاہ ہے جس کا قیام خالصتاً کتاب و سنت کی ترویج، عقائدِ اہلسنت کے تحفظ اور نئی نسل کی اخلاقی و روحانی تربیت کے لیے عمل میں لایا گیا۔
          </p>
          <p>
            کاکول ایبٹ آباد کے پُرفضا اور پُرسکون ماحول میں واقع یہ مرکزی جامعہ نہ صرف ہزارہ ڈویژن بلکہ پورے ملک کے طلبہ کے لیے علمِ دین کی پیاس بجھانے کا مرکز ہے۔ یہاں قدیم دینی علوم کے ساتھ ساتھ جدید دور کے تقاضوں کے مطابق کمپیوٹر، انگریزی اور خطابت کی خصوصی تربیت دی جاتی ہے تاکہ فارغ التحصیل علماء ہر محاذ پر اسلام کی مؤثر نمائندگی کر سکیں۔
          </p>
        </div>
      </div>

      <!-- 13. Adare ki Saholiyat -->
      <div class="lg:col-span-5 bg-emerald-900 text-white p-6 md:p-8 rounded-2xl shadow-md">
        <h3 class="text-xl font-bold text-amber-300 mb-4 flex items-center gap-2">
          <span>✨</span>
          <span>ادارے کی نمایاں سہولیات</span>
        </h3>
        <ul id="facilitiesList" class="space-y-3 text-sm text-emerald-50">
          <li class="flex items-start gap-2.5"><span class="text-amber-400 font-bold">✔</span> مستحق اور نادار طلبہ کے لیے مکمل مفت تعلیم، رہائش اور معیاری طعام</li>
          <li class="flex items-start gap-2.5"><span class="text-amber-400 font-bold">✔</span> وسیع و عریض جامع مسجد اور روحانی تربیت گاہ</li>
          <li class="flex items-start gap-2.5"><span class="text-amber-400 font-bold">✔</span> ہزاروں نایاب کتب پر مشتمل عظیم الشان لائبریری (دارالمطالعہ)</li>
          <li class="flex items-start gap-2.5"><span class="text-amber-400 font-bold">✔</span> جدید کمپیوٹر لیب اور انٹرنیٹ ریسرچ کی سہولت</li>
          <li class="flex items-start gap-2.5"><span class="text-amber-400 font-bold">✔</span> طلبہ کی صحت کے لیے ڈسپنسری اور فرسٹ ایڈ کا انتظام</li>
          <li class="flex items-start gap-2.5"><span class="text-amber-400 font-bold">✔</span> صاف ٹھنڈے پانی کے فلٹریشن پلانٹس اور سولر بیک اپ سسٹم</li>
        </ul>
      </div>
    </section>

    <!-- 1, 2, 3, 4. Branches, Locations, Staff & Principals with Pictures -->
    <section id="branches" class="scroll-mt-24 space-y-6">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 border-b border-slate-200 dark:border-slate-800 pb-4">
        <div>
          <span class="text-amber-600 font-bold text-sm">ملحقہ شاخیں و قیادت</span>
          <h3 class="text-2xl font-bold text-emerald-900 dark:text-emerald-400">شاخیں، مقامات، عملہ اور پرنسپل صاحبان</h3>
        </div>
        <p class="text-xs md:text-sm text-slate-500 dark:text-slate-400">ایڈمن پینل سے نئی شاخ اور پرنسپل کی تصویر شامل یا تبدیل کی جا سکتی ہے</p>
      </div>

      <div id="branchesGrid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- Rendered dynamically by JS -->
      </div>
    </section>

    <!-- 6. Majlis-e-Shura ke Arakeen -->
    <section id="shura" class="scroll-mt-24 bg-white dark:bg-slate-900 rounded-2xl p-6 md:p-8 border border-slate-200 dark:border-slate-800 shadow-sm">
      <div class="mb-6">
        <span class="text-amber-600 font-bold text-sm">انتظامی و سرپرست کونسل</span>
        <h3 class="text-2xl font-bold text-emerald-900 dark:text-emerald-400">مجلسِ شوریٰ کے معزز اراکین</h3>
      </div>
      <div id="shuraGrid" class="grid sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
        <!-- Rendered dynamically by JS -->
      </div>
    </section>

    <!-- 8 & 9. Taleemi Nizam & Hostels Information -->
    <section id="education" class="scroll-mt-24 grid lg:grid-cols-12 gap-8">
      <!-- 9. Taleemi Nizam & Nisaab -->
      <div class="lg:col-span-7 bg-white dark:bg-slate-900 rounded-2xl p-6 md:p-8 border border-slate-200 dark:border-slate-800 shadow-sm">
        <span class="text-amber-600 font-bold text-sm">شعبہ جات و نصاب</span>
        <h3 class="text-2xl font-bold text-emerald-900 dark:text-emerald-400 mb-4">تعلیمی نظام اور نصابِ تعلیم</h3>
        <div class="overflow-x-auto">
          <table class="w-full text-right border-collapse text-sm">
            <thead>
              <tr class="bg-emerald-900 text-white">
                <th class="p-3 rounded-tr-lg">شعبہ / درجہ</th>
                <th class="p-3">دورانیہ</th>
                <th class="p-3 rounded-tl-lg">نصاب و تفصیل</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200 dark:divide-slate-800">
              <tr>
                <td class="p-3 font-bold text-emerald-800 dark:text-emerald-400">شعبہ ناظرہ و تجوید</td>
                <td class="p-3 ltr-num text-right">1 - 2 سال</td>
                <td class="p-3">مکمل قرآن مجید مخارج و قواعدِ تجوید کے ساتھ اور بنیادی مسنون دعائیں</td>
              </tr>
              <tr>
                <td class="p-3 font-bold text-emerald-800 dark:text-emerald-400">شعبہ حفظ القرآن الکریم</td>
                <td class="p-3 ltr-num text-right">2 - 3 سال</td>
                <td class="p-3">مکمل قرآن پاک کا پختہ حفظ، گردان اور منزل کی خصوصی مشق</td>
              </tr>
              <tr>
                <td class="p-3 font-bold text-emerald-800 dark:text-emerald-400">درسِ نظامی (عالم کورس)</td>
                <td class="p-3 ltr-num text-right">8 سال</td>
                <td class="p-3">صرف، نحو، منطق، فقہ، اصولِ فقہ، تفسیر، حدیث (دورہ حدیث شریف)</td>
              </tr>
              <tr>
                <td class="p-3 font-bold text-emerald-800 dark:text-emerald-400">تخصص فی الفقہ والافتاء</td>
                <td class="p-3 ltr-num text-right">2 سال</td>
                <td class="p-3">جدید فقہی مسائل پر تحقیق اور فتویٰ نویسی کی عملی تربیت</td>
              </tr>
              <tr>
                <td class="p-3 font-bold text-emerald-800 dark:text-emerald-400">عصری تعلیم (مڈل تا ایف اے)</td>
                <td class="p-3 ltr-num text-right">متوازی</td>
                <td class="p-3">ایبٹ آباد تعلیمی بورڈ کے تحت میٹرک و انٹرمیڈیٹ اور انگلش/کمپیوٹر کورسز</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
[27/12, 11:01 pm] Afzal Bahy Ac: <!-- 8. Hostels Information -->
      <div class="lg:col-span-5 bg-white dark:bg-slate-900 rounded-2xl p-6 md:p-8 border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col justify-between">
        <div>
          <span class="text-amber-600 font-bold text-sm">دارالاقامہ</span>
          <h3 class="text-2xl font-bold text-emerald-900 dark:text-emerald-400 mb-4">ہاسٹلز کی معلومات</h3>
          <p class="text-sm text-slate-600 dark:text-slate-300 mb-4">
            بیرونِ شہر اور دور دراز علاقوں سے آنے والے طلبہ کے لیے جامعہ میں محفوظ، صاف ستھرے اور باوقار ہاسٹلز (دارالاقامہ) قائم ہیں:
          </p>
          <div class="space-y-3 text-sm">
            <div class="p-3.5 rounded-xl bg-slate-50 dark:bg-slate-800/80 border border-slate-200 dark:border-slate-700">
              <p class="font-bold text-emerald-800 dark:text-emerald-400">1. دارالاقامہ مرکز کاکول (بوائز ہاسٹل)</p>
              <p class="text-xs text-slate-600 dark:text-slate-400 mt-1">گنجائش: 450 طلبہ | کشادہ کمرے، 24 گھنٹے نگراں اساتذہ، تین وقت کا معیاری کھانا اور مطالعہ ہال۔</p>
            </div>
            <div class="p-3.5 rounded-xl bg-slate-50 dark:bg-slate-800/80 border border-slate-200 dark:border-slate-700">
              <p class="font-bold text-emerald-800 dark:text-emerald-400">2. شاخ جات کے ذیلی ہاسٹلز</p>
              <p class="text-xs text-slate-600 dark:text-slate-400 mt-1">گنجائش: 350 طلبہ | ایبٹ آباد شہر، حویلیاں اور نواحی شاخوں میں مقامی طلبہ کے لیے رہائشی سہولت۔</p>
            </div>
            <div class="p-3.5 rounded-xl bg-amber-50 dark:bg-amber-950/30 border border-amber-200 dark:border-amber-800/50">
              <p class="font-bold text-amber-800 dark:text-amber-400">نظم و ضبط و اوقاتِ کار</p>
              <p class="text-xs text-slate-700 dark:text-slate-300 mt-1">نمازِ باجماعت کی پابندی، رات کو تکرارِ اسباق، اور ہفتہ وار تربیتی نشستیں لازمی ہیں۔</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 7, 10, 11, 12. Farigh-ul-Tahseel Ulama & Androon/Beroon Mulk Khidmat -->
    <section id="ulama" class="scroll-mt-24 space-y-6">
      <div>
        <span class="text-amber-600 font-bold text-sm">علمی و دعوتی فیضان</span>
        <h3 class="text-2xl font-bold text-emerald-900 dark:text-emerald-400">فارغ التحصیل علماء کا تعارف اور اندرون و بیرونِ ملک خدمات</h3>
      </div>

      <div class="grid md:grid-cols-3 gap-6">
        <!-- Card 10 -->
        <div class="bg-white dark:bg-slate-900 p-6 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
          <div class="w-12 h-12 rounded-xl bg-emerald-100 dark:bg-emerald-900/50 text-emerald-800 dark:text-emerald-300 flex items-center justify-center text-2xl mb-4">🎓</div>
          <h4 class="text-lg font-bold text-emerald-900 dark:text-emerald-400 mb-2">فارغ التحصیل علماء کا تعارف</h4>
          <p class="text-sm text-slate-600 dark:text-slate-300 leading-relaxed">
            اب تک جامعہ سے <strong>1,250 سے زائد علماء کرام</strong> اور <strong>2,000 سے زائد حفاظ و قراء</strong> فارغ التحصیل ہو چکے ہیں، جبکہ ہر سال اوسطاً <strong>180 طلبہ</strong> دستارِ فضیلت حاصل کرتے ہیں۔ یہ فضلاء علمِ دین، اعتدال، اخلاص اور عملی کردار میں اپنی مثال آپ ہیں۔
          </p>
        </div>

        <!-- Card 11 -->
        <div class="bg-white dark:bg-slate-900 p-6 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
          <div class="w-12 h-12 rounded-xl bg-amber-100 dark:bg-amber-900/40 text-amber-700 dark:text-amber-300 flex items-center justify-center text-2xl mb-4">🇵🇰</div>
          <h4 class="text-lg font-bold text-emerald-900 dark:text-emerald-400 mb-2">اندرونِ ملک علماء کی خدمات</h4>
          <p class="text-sm text-slate-600 dark:text-slate-300 leading-relaxed">
            پاکستان کے چاروں صوبوں، آزاد کشمیر اور گلگت بلتستان میں جامعہ کے فضلاء بطور خطیب، امام، مدرّس، مہتمم، اسکول و کالج لیکچرار اور فلاحی کارکن خدمات انجام دے رہے ہیں۔ سینکڑوں مساجد و مدارس ان کی زیرِ نگرانی آباد ہیں۔
          </p>
        </div>

        <!-- Card 12 -->
        <div class="bg-white dark:bg-slate-900 p-6 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
          <div class="w-12 h-12 rounded-xl bg-teal-100 dark:bg-teal-900/40 text-teal-800 dark:text-teal-300 flex items-center justify-center text-2xl mb-4">🌍</div>
          <h4 class="text-lg font-bold text-emerald-900 dark:text-emerald-400 mb-2">بیرونِ ملک علماء کی خدمات</h4>
          <p class="text-sm text-slate-600 dark:text-slate-300 leading-relaxed">
            برطانیہ (UK)، یورپ، امریکہ، متحدہ عرب امارات، سعودی عرب اور جنوبی افریقہ کے اسلامی مراکز اور مساجد میں جامعہ کے فارغ التحصیل علماء امامت، خطابت، آن لائن تدریس اور نئی نسل کی دینی تربیت کا فریضہ بخوبی نبھا رہے ہیں۔
          </p>
        </div>
      </div>
    </section>

    <!-- 15 & 16. Numaya Kamyabiyan & Mustaqbil ke Mansoobay -->
    <section id="achievements" class="scroll-mt-24 grid md:grid-cols-2 gap-6">
      <!-- 15. Numaya Kamyabiyan -->
      <div class="bg-gradient-to-br from-emerald-900 to-emerald-950 text-white p-6 md:p-8 rounded-2xl shadow-md">
        <span class="text-amber-400 font-bold text-sm">اعزازات و سنگِ میل</span>
        <h3 class="text-2xl font-bold mb-4">ادارے کی نمایاں کامیابیاں</h3>
        <ul class="space-y-3 text-sm text-emerald-100">
          <li class="flex items-start gap-2"><span class="text-amber-400">★</span> وفاق المدارس / تنظیم المدارس کے سالانہ امتحانات میں ملک گیر نمایاں پوزیشنز کا حصول۔</li>
          <li class="flex items-start gap-2"><span class="text-amber-400">★</span> ایبٹ آباد و گردونواح میں 12 فعال دینی تعلیمی شاخوں کا کامیاب قیام۔</li>
          <li class="flex items-start gap-2"><span class="text-amber-400">★</span> مستحق طلبہ کے لیے 100% مفت رہائش و طعام کا مستقل اور شفاف نظام۔</li>
          <li class="flex items-start gap-2"><span class="text-amber-400">★</span> قدرتی آفات اور ہنگامی حالات میں فلاحی و امدادی سرگرمیوں میں پیش پیش کردار۔</li>
        </ul>
      </div>

      <!-- 16. Mustaqbil ke Mansoobay -->
      <div class="bg-white dark:bg-slate-900 p-6 md:p-8 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
        <span class="text-amber-600 font-bold text-sm">وژن اور ترقیاتی اہداف</span>
        <h3 class="text-2xl font-bold text-emerald-900 dark:text-emerald-400 mb-4">مستقبل کے منصوبے</h3>
        <ul class="space-y-3 text-sm text-slate-700 dark:text-slate-300">
          <li class="flex items-start gap-2"><span class="text-emerald-600 font-bold">◈</span> <strong>جدید ای-لائبریری اور ریسرچ سینٹر:</strong> اسلامی تحقیق کے لیے ڈیجیٹل لائبریری کا قیام۔</li>
          <li class="flex items-start gap-2"><span class="text-emerald-600 font-bold">◈</span> <strong>جامعہ اسلامیہ ماڈل اسکول و کالج:</strong> عصری و دینی تعلیم کے امتزاج پر مبنی معیاری تعلیمی بلاک۔</li>
          <li class="flex items-start gap-2"><span class="text-emerald-600 font-bold">◈</span> <strong>دارالافتاء آن لائن پورٹل:</strong> عوام الناس کے شرعی مسائل کے فوری حل کے لیے عالمی ویب پورٹل۔</li>
          <li class="flex items-start gap-2"><span class="text-emerald-600 font-bold">◈</span> <strong>نئے رہائشی ہاسٹل کی توسیع:</strong> مزید 300 طلبہ کے لیے جدید سہولیات سے آراستہ عمارت کی تعمیر۔</li>
        </ul>
      </div>
    </section>
[27/12, 11:02 pm] Afzal Bahy Ac: <!-- 17. Tasveeri Records (Photo Gallery) -->
    <section id="gallery" class="scroll-mt-24 space-y-6">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 border-b border-slate-200 dark:border-slate-800 pb-4">
        <div>
          <span class="text-amber-600 font-bold text-sm">یادگار لمحات و عمارات</span>
          <h3 class="text-2xl font-bold text-emerald-900 dark:text-emerald-400">تصویری ریکارڈ (Photo Gallery)</h3>
        </div>
        <p class="text-xs text-slate-500">ایڈمن پینل سے نئی تصاویر اپ لوڈ، ایڈٹ اور اپ ڈیٹ کی جا سکتی ہیں</p>
      </div>
      <div id="galleryGrid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- Rendered dynamically by JS -->
      </div>
    </section>

    <!-- Utility Bills Section (Gas & Electricity Bills - Admin Controlled) -->
    <section id="utility-bills" class="scroll-mt-24 space-y-6">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 border-b border-slate-200 dark:border-slate-800 pb-4">
        <div>
          <span class="text-amber-600 font-bold text-sm">شفافیت اور عوامی آگاہی</span>
          <h3 class="text-2xl font-bold text-emerald-900 dark:text-emerald-400">گیس اور بجلی کے ماہانہ بلز (Utility Bills)</h3>
        </div>
        <p class="text-xs text-slate-500 dark:text-slate-400">مدرسے کے ماہانہ بجلی اور گیس کے بلز کی تفصیل و تصاویر (ایڈمن پینل سے کنٹرول شدہ)</p>
      </div>
      <div id="utilityBillsGrid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- Rendered dynamically by JS -->
      </div>
    </section>

    <!-- 18. Online Dakhla Form & Information -->
    <section id="admission" class="scroll-mt-24 bg-white dark:bg-slate-900 rounded-2xl p-6 md:p-8 border border-slate-200 dark:border-slate-800 shadow-sm">
      <div class="grid lg:grid-cols-12 gap-8">
        <!-- Admission Rules & Info -->
        <div class="lg:col-span-5 space-y-4">
          <span class="text-amber-600 font-bold text-sm">تعلیمی سال 2026-2027</span>
          <h3 class="text-2xl font-bold text-emerald-900 dark:text-emerald-400">آن لائن داخلہ فارم و معلومات</h3>
          <p class="text-sm text-slate-600 dark:text-slate-300 leading-relaxed">
            مرکزی جامعہ سیفیہ محمدیہ کاکول ایبٹ آباد اور تمام ملحقہ شاخوں میں نئے داخلوں کا آغاز ہو چکا ہے۔ خواہشمند طلبہ نیچے دیا گیا فارم پُر کریں۔
          </p>
          <div class="p-4 rounded-xl bg-emerald-50 dark:bg-emerald-950/50 border border-emerald-200 dark:border-emerald-800 space-y-2 text-xs md:text-sm">
            <p class="font-bold text-emerald-900 dark:text-emerald-300">داخلہ کے لیے ضروری ہدایات و کاغذات:</p>
            <ul class="list-disc list-inside space-y-1 text-slate-700 dark:text-slate-300">
              <li>طالب علم کا ب فارم (B-Form) یا شناختی کارڈ کی کاپی</li>
              <li>والد / سرپرست کے شناختی کارڈ کی کاپی</li>
              <li>سابقہ مدرسہ یا اسکول کا سرٹیفکیٹ (اگر ہو)</li>
              <li>2 عدد حالیہ پاسپورٹ سائز تصاویر</li>
              <li>مقامی و رہائشی (ہاسٹل) دونوں سہولیات دستیاب ہیں</li>
            </ul>
          </div>
        </div>

        <!-- Online Admission Form -->
        <div class="lg:col-span-7 bg-slate-50 dark:bg-slate-800/60 p-6 rounded-2xl border border-slate-200 dark:border-slate-700">
          <form id="admissionForm" onsubmit="submitAdmission(event)" class="space-y-4">
            <div class="grid sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-bold mb-1">طالب علم کا مکمل نام *</label>
                <input type="text" id="admStudentName" required placeholder="مثلاً: محمد احمد" class="urdu-input w-full px-3.5 py-2 rounded-xl border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-900 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-bold mb-1">ولدیت (Father's Name) *</label>
                <input type="text" id="admFatherName" required placeholder="مثلاً: محمد یوسف" class="urdu-input w-full px-3.5 py-2 rounded-xl border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-900 text-sm" />
              </div>
            </div>

            <div class="grid sm:grid-cols-3 gap-4">
              <div>
                <label class="block text-xs font-bold mb-1">عمر (سال) *</label>
                <input type="number" id="admAge" required min="5" max="40" placeholder="14" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-900 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-bold mb-1">مطلوبہ شعبہ *</label>
                <select id="admCourse" required class="urdu-input w-full px-3.5 py-2 rounded-xl border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-900 text-sm">
                  <option value="ناظرہ و تجوید">ناظرہ و تجوید</option>
                  <option value="حفظ القرآن الکریم">حفظ القرآن الکریم</option>
                  <option value="درسِ نظامی (عالم کورس)">درسِ نظامی (عالم کورس)</option>
                  <option value="تخصص فی الفقہ">تخصص فی الفقہ</option>
                  <option value="عصری تعلیم + دینیات">عصری تعلیم + دینیات</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-bold mb-1">رہائش کی نوعیت *</label>
                <select id="admResidence" required class="urdu-input w-full px-3.5 py-2 rounded-xl border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-900 text-sm">
                  <option value="رہائشی (ہاسٹل)">رہائشی (ہاسٹل)</option>
                  <option value="غیر رہائشی (مقامی)">غیر رہائشی (مقامی)</option>
                </select>
              </div>
            </div>

            <div class="grid sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-bold mb-1">موبائل / واٹس ایپ نمبر *</label>
                <input type="tel" id="admPhone" required placeholder="03XX-XXXXXXX" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-900 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-bold mb-1">مکمل پتہ / ضلع *</label>
                <input type="text" id="admAddress" required placeholder="گاؤں / محلہ / شہر" class="urdu-input w-full px-3.5 py-2 rounded-xl border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-900 text-sm" />
              </div>
            </div>

            <div class="pt-2 flex flex-wrap gap-3">
              <button type="submit" class="px-6 py-2.5 rounded-xl bg-emerald-800 hover:bg-emerald-700 text-white font-bold text-sm shadow transition flex items-center gap-2">
                <span>درخواست جمع کروائیں (WhatsApp)</span>
              </button>
            </div>
          </form>
        </div>
      </div>
    </section>

    <!-- 19. Online Fee / Chanda Jama & Markaz Bank Account + Half-A4 Receipt -->
    <section id="finance" class="scroll-mt-24 bg-white dark:bg-slate-900 rounded-2xl p-6 md:p-8 border border-slate-200 dark:border-slate-800 shadow-sm">
      <div class="mb-6">
        <span class="text-amber-600 font-bold text-sm">تعاون، فیس اور بینک تفصیلات</span>
        <h3 class="text-2xl font-bold text-emerald-900 dark:text-emerald-400">آن لائن فیس / چندہ جمع کروائیں اور مرکز کا بینک اکاؤنٹ</h3>
      </div>

      <div class="grid lg:grid-cols-12 gap-8">
        <!-- Bank Account Card -->
        <div class="lg:col-span-5 space-y-4">
          <div class="p-6 rounded-2xl bg-gradient-to-br from-slate-900 to-emerald-950 text-white border border-amber-500/40 shadow-lg">
            <div class="flex items-center justify-between mb-4">
              <span class="text-amber-400 font-bold text-sm">مرکز کا آفیشل بینک اکاؤنٹ</span>
              <span class="en-text text-xs px-2 py-0.5 rounded bg-amber-500/20 text-amber-300">Official Account</span>
            </div>
            <div id="bankDetailsDisplay" class="space-y-2.5 text-sm">
              <!-- Populated by JS -->
            </div>
            <button onclick="copyBankDetails()" class="mt-4 w-full py-2 rounded-xl bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold text-xs transition">
              اکاؤنٹ نمبر کاپی کریں (Copy Account)
            </button>
          </div>

          <div class="p-4 rounded-xl bg-amber-50 dark:bg-amber-950/30 border border-amber-200 dark:border-amber-800 text-xs text-slate-700 dark:text-slate-300 leading-relaxed">
            <strong>نوٹ:</strong> آن لائن بینک ٹرانسفر، ایزی پیسہ یا جاز کیش کے ذریعے رقم بھیجنے کے بعد دائیں جانب دیے گئے فارم سے اپنی <strong>آدھے A4 سائز کی آفیشل کمپیوٹرائزڈ رسید (JPG)</strong> فوری ڈاؤن لوڈ کریں اور واٹس ایپ پر تصدیق کریں۔
          </div>
        </div>
[27/12, 11:03 pm] Afzal Bahy Ac: <!-- Online Fee / Chanda Form & Receipt Generator -->
        <div class="lg:col-span-7 bg-slate-50 dark:bg-slate-800/60 p-6 rounded-2xl border border-slate-200 dark:border-slate-700">
          <h4 class="font-bold text-lg text-emerald-900 dark:text-emerald-400 mb-4">آن لائن فیس / چندہ اندراج و رسید جنریٹر</h4>
          <form id="feeForm" onsubmit="generateFeeReceipt(event)" class="space-y-4">
            <div class="grid sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-bold mb-1">جمع کنندہ / طالب علم کا نام *</label>
                <input type="text" id="feePayerName" required placeholder="نام درج کریں" class="urdu-input w-full px-3.5 py-2 rounded-xl border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-900 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-bold mb-1">مد (Payment Category) *</label>
                <select id="feeCategory" required class="urdu-input w-full px-3.5 py-2 rounded-xl border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-900 text-sm">
                  <option value="ماہانہ تعلیمی فیس">ماہانہ تعلیمی فیس</option>
                  <option value="ہاسٹل و طعام فیس">ہاسٹل و طعام فیس</option>
                  <option value="نفلی صدقہ / عطیات">نفلی صدقہ / عطیات</option>
                  <option value="زکوٰۃ / فطرانہ">زکوٰۃ / فطرانہ</option>
                  <option value="تعمیراتی فنڈ">تعمیراتی فنڈ</option>
                </select>
              </div>
            </div>

            <div class="grid sm:grid-cols-3 gap-4">
              <div>
                <label class="block text-xs font-bold mb-1">رقم (روپے PKR) *</label>
                <input type="number" id="feeAmount" required min="100" placeholder="2000" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-900 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-bold mb-1">طریقہ ادائیگی *</label>
                <select id="feeMethod" required class="urdu-input w-full px-3.5 py-2 rounded-xl border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-900 text-sm">
                  <option value="بینک ٹرانسفر (Online)">بینک ٹرانسفر (Online)</option>
                  <option value="ایزی پیسہ (EasyPaisa)">ایزی پیسہ (EasyPaisa)</option>
                  <option value="جاز کیش (JazzCash)">جاز کیش (JazzCash)</option>
                  <option value="نقد (Cash)">نقد (Cash)</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-bold mb-1">ٹرانزیکشن آئی ڈی / حوالہ</label>
                <input type="text" id="feeRef" placeholder="TID / Ref No" class="en-text w-full px-3.5 py-2 rounded-xl border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-900 text-sm" />
              </div>
            </div>

            <div class="pt-2 flex flex-wrap gap-3">
              <button type="submit" class="px-6 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold text-sm shadow transition">
                رسید تیار کریں (Generate Receipt)
              </button>
            </div>
          </form>

          <!-- Receipt Preview & Download Box -->
          <div id="receiptPreviewWrapper" class="hidden mt-6 pt-6 border-t border-slate-300 dark:border-slate-700 space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <span class="text-sm font-bold text-emerald-700 dark:text-emerald-400">آپ کی رسید تیار ہے (Half-A4 Light Theme):</span>
              <div class="flex gap-2">
                <button onclick="downloadReceiptJPG()" class="px-4 py-2 rounded-lg bg-emerald-800 hover:bg-emerald-700 text-white text-xs font-bold shadow">
                  JPG ڈاؤن لوڈ کریں 📥
                </button>
                <button onclick="sendReceiptWhatsApp()" class="px-4 py-2 rounded-lg bg-green-600 hover:bg-green-700 text-white text-xs font-bold shadow">
                  واٹس ایپ پر بھیجیں 💬
                </button>
              </div>
            </div>

            <!-- Scrollable container for exact 794px Half-A4 render -->
            <div class="overflow-x-auto border border-slate-300 rounded-xl bg-slate-200 p-2">
              <div id="receiptRenderArea" class="p-8 border-4 border-double border-emerald-900 rounded-lg mx-auto relative">
                <!-- Receipt Header -->
                <div class="flex items-center justify-between border-b-2 border-emerald-900 pb-4 mb-5">
                  <div class="flex items-center gap-4">
                    <img id="recLogo" src="" alt="Logo" class="w-16 h-16 rounded-full border-2 border-amber-600 object-cover" />
                    <div>
                      <h2 class="text-xl font-bold text-emerald-950">مرکزی جامعہ سیفیہ محمدیہ کاکول ایبٹ آباد</h2>
                      <p class="en-text text-xs font-bold text-slate-600 text-right">Markazi Jamia Saifia Muhammadia Kakol Abbottabad</p>
                      <p class="text-xs text-slate-600 mt-0.5">کاکول روڈ، ایبٹ آباد، خیبر پختونخوا</p>
                    </div>
                  </div>
                  <div class="text-left">
                    <span class="px-3 py-1 bg-emerald-900 text-white text-xs font-bold rounded">آفیشل رسید (Official Receipt)</span>
                    <p class="en-text text-xs font-bold text-slate-700 mt-2">Receipt #: <span id="recNumber">JM-1001</span></p>
                    <p class="en-text text-xs text-slate-600">Date: <span id="recDate"></span></p>
                  </div>
                </div>

                <!-- Receipt Body Table -->
                <div class="grid grid-cols-2 gap-4 text-sm mb-6 bg-slate-50 p-4 rounded-lg border border-slate-200">
                  <div>
                    <span class="text-slate-500 text-xs block">نام جمع کنندہ / طالب علم:</span>
                    <strong id="recName" class="text-base text-slate-900">---</strong>
                  </div>
                  <div>
                    <span class="text-slate-500 text-xs block">مد ادائیگی (Category):</span>
                    <strong id="recCategory" class="text-base text-emerald-900">---</strong>
                  </div>
                  <div>
                    <span class="text-slate-500 text-xs block">طریقہ ادائیگی (Method):</span>
                    <strong id="recMethod" class="text-sm text-slate-800">---</strong>
                  </div>
                  <div>
                    <span class="text-slate-500 text-xs block">ٹرانزیکشن آئی ڈی (TID):</span>
                    <strong id="recTid" class="en-text text-sm text-slate-800">---</strong>
                  </div>
                </div>

                <!-- Amount Box -->
                <div class="flex items-center justify-between bg-emerald-50 border-2 border-emerald-800 rounded-xl px-6 py-4 mb-8">
                  <span class="font-bold text-emerald-950 text-base">کل موصول شدہ رقم (Total Amount):</span>
                  <span class="en-text text-2xl font-extrabold text-emerald-900">PKR <span id="recAmount">0</span>/-</span>
                </div>

                <!-- Signature Footer -->
                <div class="flex items-end justify-between pt-6 border-t border-slate-300 text-xs text-slate-600">
                  <div>
                    <p>جزاکم اللہ خیراً کثیراً — آپ کا تعاون اشاعتِ دین کا ذریعہ ہے۔</p>
                    <p class="en-text text-[11px] text-slate-500 mt-1">System Generated Digital & Manual Verification Slip</p>
                  </div>
                  <div class="text-center w-44">
                    <div class="border-b border-slate-800 h-8 mb-1"></div>
                    <p class="font-bold text-slate-800">دستخط و مہر کیشیئر / ناظمِ مالیات</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>
[27/12, 11:03 pm] Afzal Bahy Ac: <!-- 14. Social Media & Footer -->
  <footer class="bg-slate-950 text-slate-300 border-t border-slate-800 pt-12 pb-8 px-4">
    <div class="max-w-7xl mx-auto grid md:grid-cols-3 gap-8 pb-8 border-b border-slate-800">
      <div>
        <div class="flex items-center gap-3 mb-3">
          <img id="footerLogo" src="" alt="Logo" class="w-12 h-12 rounded-full border border-amber-500 object-cover" />
          <div>
            <h4 class="font-bold text-white text-base">مرکزی جامعہ سیفیہ محمدیہ</h4>
            <p class="text-xs text-amber-400">کاکول، ایبٹ آباد</p>
          </div>
        </div>
        <p class="text-xs text-slate-400 leading-relaxed">
          قرآن و سنت کی تعلیمات کے فروغ اور باکردار علماء و حفاظ کی تیاری کے لیے کوشاں ایک مستند دینی ادارہ۔
        </p>
      </div>

      <!-- 14. Social Media Information -->
      <div>
        <h4 class="font-bold text-white text-base mb-3">سوشل میڈیا و رابطہ (Social Media)</h4>
        <ul id="socialLinksList" class="space-y-2 text-xs">
          <!-- Populated dynamically -->
        </ul>
      </div>

      <div>
        <h4 class="font-bold text-white text-base mb-3">مرکزی دفتر کا پتہ</h4>
        <p class="text-xs text-slate-400 leading-loose">
          مرکزی جامعہ سیفیہ محمدیہ، مین کاکول روڈ، ایبٹ آباد، خیبر پختونخوا، پاکستان۔
        </p>
        <p id="footerPhoneDisplay" class="en-text text-xs text-amber-400 mt-2 font-semibold">WhatsApp: +92 300 0000000</p>
      </div>
    </div>
    <div class="max-w-7xl mx-auto pt-6 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-2">
      <p>© 2026 مرکزی جامعہ سیفیہ محمدیہ کاکول ایبٹ آباد۔ جملہ حقوق محفوظ ہیں۔</p>
      <p class="en-text">Zero-Overhead Digital Portal</p>
    </div>
  </footer>

  <!-- ADMIN PANEL MODAL -->
  <div id="adminModal" class="hidden fixed inset-0 z-50 bg-black/70 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto">
    <div class="bg-white dark:bg-slate-900 rounded-2xl max-w-4xl w-full max-h-[90vh] overflow-y-auto border border-slate-200 dark:border-slate-700 shadow-2xl">
      <!-- Modal Header -->
      <div class="sticky top-0 z-10 bg-emerald-950 text-white px-6 py-4 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span>🔐</span>
          <h3 class="font-bold text-base md:text-lg">ایڈمن کنٹرول پینل (Admin Panel)</h3>
        </div>
        <button onclick="closeAdminModal()" class="text-slate-300 hover:text-white text-xl font-bold px-2">✕</button>
      </div>

      <!-- Login View -->
      <div id="adminLoginView" class="p-8 max-w-md mx-auto text-center space-y-4">
        <p class="text-sm text-slate-600 dark:text-slate-300">ایڈمن پینل کھولنے کے لیے پاس ورڈ درج کریں:</p>
        <input type="password" id="adminPassInput" placeholder="Password (Default: admin123)" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-center" />
        <button onclick="verifyAdmin()" class="w-full py-2.5 rounded-xl bg-emerald-800 hover:bg-emerald-700 text-white font-bold text-sm">
          لاگ اِن کریں (Login)
        </button>
      </div>
[27/12, 11:04 pm] Afzal Bahy Ac: <!-- Authenticated Dashboard View -->
      <div id="adminDashboardView" class="hidden p-6 space-y-6">
        <!-- Admin Tabs -->
        <div class="flex flex-wrap gap-2 border-b border-slate-200 dark:border-slate-700 pb-3">
          <button onclick="switchAdminTab('tabBranding')" class="admin-tab-btn px-3 py-1.5 rounded-lg bg-emerald-800 text-white text-xs font-bold" data-target="tabBranding">1. لوگو اور اعداد و شمار</button>
          <button onclick="switchAdminTab('tabBranches')" class="admin-tab-btn px-3 py-1.5 rounded-lg bg-slate-100 dark:bg-slate-800 text-xs font-bold" data-target="tabBranches">2. شاخیں اور پرنسپل</button>
          <button onclick="switchAdminTab('tabBank')" class="admin-tab-btn px-3 py-1.5 rounded-lg bg-slate-100 dark:bg-slate-800 text-xs font-bold" data-target="tabBank">3. بینک اکاؤنٹ و سوشل میڈیا</button>
          <button onclick="switchAdminTab('tabGallery')" class="admin-tab-btn px-3 py-1.5 rounded-lg bg-slate-100 dark:bg-slate-800 text-xs font-bold" data-target="tabGallery">4. تصویری ریکارڈ (Gallery)</button>
          <button onclick="switchAdminTab('tabAccounts')" class="admin-tab-btn px-3 py-1.5 rounded-lg bg-slate-100 dark:bg-slate-800 text-xs font-bold" data-target="tabAccounts">5. چندہ و اخراجات (خفیہ ریکارڈ)</button>
          <button onclick="switchAdminTab('tabBills')" class="admin-tab-btn px-3 py-1.5 rounded-lg bg-slate-100 dark:bg-slate-800 text-xs font-bold" data-target="tabBills">6. گیس و بجلی بلز</button>
        </div>

        <!-- Tab 1: Logo & Stats -->
        <div id="tabBranding" class="admin-tab-pane space-y-5">
          <div class="p-4 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 space-y-3">
            <h4 class="font-bold text-sm text-emerald-800 dark:text-emerald-400">ادارے کا لوگو تبدیل کریں (Custom Logo Upload)</h4>
            <p class="text-xs text-slate-500">اپنے مدرسے کا اصل لوگو (PNG/JPG) منتخب کریں، یہ خودکار طور پر ہیڈر، ہیرو سیکشن اور رسیدوں پر لگ جائے گا:</p>
            <input type="file" accept="image/*" onchange="handleLogoUpload(event)" class="text-xs block w-full" />
          </div>

          <div class="grid sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-bold mb-1">کل شاخیں (Total Branches)</label>
              <input type="text" id="editBranchesCount" class="w-full px-3 py-2 rounded-lg border dark:bg-slate-800 dark:border-slate-700 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1">کل عملہ (Total Staff)</label>
              <input type="text" id="editStaffCount" class="w-full px-3 py-2 rounded-lg border dark:bg-slate-800 dark:border-slate-700 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1">سالانہ فارغ التحصیل طلبہ</label>
              <input type="text" id="editAnnualGrads" class="w-full px-3 py-2 rounded-lg border dark:bg-slate-800 dark:border-slate-700 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1">کل فارغ التحصیل علماء</label>
              <input type="text" id="editTotalUlama" class="w-full px-3 py-2 rounded-lg border dark:bg-slate-800 dark:border-slate-700 text-sm" />
            </div>
          </div>
          <button onclick="saveBrandingAndStats()" class="px-5 py-2 rounded-xl bg-emerald-800 text-white text-xs font-bold">تبدیلیاں محفوظ کریں</button>
        </div>

        <!-- Tab 2: Branches & Principals -->
        <div id="tabBranches" class="admin-tab-pane hidden space-y-5">
          <div class="p-4 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 space-y-3">
            <h4 class="font-bold text-sm text-emerald-800 dark:text-emerald-400">نئی شاخ اور پرنسپل شامل کریں</h4>
            <div class="grid sm:grid-cols-2 gap-3">
              <input type="text" id="newBranchName" placeholder="شاخ کا نام (مثلاً: جامعہ سیفیہ حویلیاں)" class="urdu-input px-3 py-2 rounded-lg border dark:bg-slate-900 dark:border-slate-700 text-xs" />
              <input type="text" id="newBranchLoc" placeholder="مقام / پتہ" class="urdu-input px-3 py-2 rounded-lg border dark:bg-slate-900 dark:border-slate-700 text-xs" />
              <input type="text" id="newPrincipalName" placeholder="پرنسپل کا نام" class="urdu-input px-3 py-2 rounded-lg border dark:bg-slate-900 dark:border-slate-700 text-xs" />
              <input type="text" id="newBranchStaff" placeholder="عملے کی تعداد (مثلاً: 15 اساتذہ)" class="urdu-input px-3 py-2 rounded-lg border dark:bg-slate-900 dark:border-slate-700 text-xs" />
            </div>
            <div>
              <label class="block text-xs mb-1">پرنسپل کی تصویر اپ لوڈ کریں:</label>
              <input type="file" id="newPrincipalPhoto" accept="image/*" class="text-xs" />
            </div>
            <button onclick="addNewBranch()" class="px-4 py-2 rounded-lg bg-amber-500 text-slate-950 font-bold text-xs">شاخ شامل کریں +</button>
          </div>
          <div id="adminBranchesList" class="space-y-2"></div>
        </div>

        <!-- Tab 3: Bank & Social -->
        <div id="tabBank" class="admin-tab-pane hidden space-y-4">
          <div class="grid sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-bold mb-1">بینک کا نام (Bank Name)</label>
              <input type="text" id="editBankName" class="en-text w-full px-3 py-2 rounded-lg border dark:bg-slate-800 dark:border-slate-700 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1">اکاؤنٹ ٹائٹل (Account Title)</label>
              <input type="text" id="editAccTitle" class="en-text w-full px-3 py-2 rounded-lg border dark:bg-slate-800 dark:border-slate-700 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1">اکاؤنٹ نمبر / IBAN</label>
              <input type="text" id="editAccNumber" class="en-text w-full px-3 py-2 rounded-lg border dark:bg-slate-800 dark:border-slate-700 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1">آفیشل واٹس ایپ نمبر (923XXXXXXXXX)</label>
              <input type="text" id="editWhatsapp" class="en-text w-full px-3 py-2 rounded-lg border dark:bg-slate-800 dark:border-slate-700 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1">فیس بک پیج لنک (Facebook)</label>
              <input type="text" id="editFbUrl" class="en-text w-full px-3 py-2 rounded-lg border dark:bg-slate-800 dark:border-slate-700 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1">یوٹیوب چینل لنک (YouTube)</label>
              <input type="text" id="editYtUrl" class="en-text w-full px-3 py-2 rounded-lg border dark:bg-slate-800 dark:border-slate-700 text-sm" />
            </div>
          </div>
          <button onclick="saveBankAndSocial()" class="px-5 py-2 rounded-xl bg-emerald-800 text-white text-xs font-bold">بینک اور سوشل تفصیلات محفوظ کریں</button>
        </div>

        <!-- Tab 4: Gallery -->
        <div id="tabGallery" class="admin-tab-pane hidden space-y-4">
          <div class="p-4 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 space-y-3">
            <h4 class="font-bold text-sm">تصویری ریکارڈ میں نئی تصویر شامل کریں</h4>
            <input type="text" id="newGalleryCaption" placeholder="تصویر کا عنوان (مثلاً: سالانہ دستار بندی تقریب 2026)" class="urdu-input w-full px-3 py-2 rounded-lg border dark:bg-slate-900 dark:border-slate-700 text-xs" />
            <input type="file" id="newGalleryFile" accept="image/*" class="text-xs" />
            <button onclick="addGalleryPhoto()" class="px-4 py-2 rounded-lg bg-emerald-800 text-white font-bold text-xs">تصویر اپ لوڈ کریں</button>
          </div>
          <div id="adminGalleryList" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4"></div>
        </div>

        <!-- Tab 5: Private Chanda & Expense Ledger (Admin Only) -->
        <div id="tabAccounts" class="admin-tab-pane hidden space-y-5">
          <div class="p-3 rounded-xl bg-amber-50 dark:bg-amber-950/40 border border-amber-300 dark:border-amber-800 text-xs text-amber-900 dark:text-amber-300 font-semibold">
            🔒 یہ سیکشن صرف ایڈمن کے لیے ہے — عام صارفین کو جمع شدہ چندہ اور اخراجات کا یہ ریکارڈ نظر نہیں آتا۔
          </div>

          <!-- Summary Cards (Total Chanda, Total Expense, Net Balance) -->
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
            <div class="p-4 rounded-xl bg-emerald-50 dark:bg-emerald-950/50 border border-emerald-200 dark:border-emerald-800 text-center">
              <p class="text-xs text-slate-600 dark:text-slate-400 font-bold">کل جمع شدہ چندہ / فیس</p>
              <p id="adminTotalChanda" class="en-text text-2xl font-extrabold text-emerald-700 dark:text-emerald-400 mt-1">PKR 0</p>
            </div>
            <div class="p-4 rounded-xl bg-rose-50 dark:bg-rose-950/50 border border-rose-200 dark:border-rose-800 text-center">
              <p class="text-xs text-slate-600 dark:text-slate-400 font-bold">Total Expense (کل اخراجات)</p>
              <p id="adminTotalExpense" class="en-text text-2xl font-extrabold text-rose-700 dark:text-rose-400 mt-1">PKR 0</p>
            </div>
            <div class="p-4 rounded-xl bg-amber-50 dark:bg-amber-950/50 border border-amber-200 dark:border-amber-800 text-center">
              <p class="text-xs text-slate-600 dark:text-slate-400 font-bold">موجودہ بیلنس (Net Balance)</p>
              <p id="adminNetBalance" class="en-text text-2xl font-extrabold text-amber-700 dark:text-amber-400 mt-1">PKR 0</p>
            </div>
          </div>

          <!-- Add New Entry Form -->
          <div class="p-4 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 space-y-3">
            <h4 class="font-bold text-sm text-emerald-800 dark:text-emerald-400">نیا چندہ یا خرچہ درج کریں</h4>
            <div class="grid sm:grid-cols-4 gap-3">
              <select id="ledgerType" class="urdu-input px-3 py-2 rounded-lg border dark:bg-slate-900 dark:border-slate-700 text-xs">
                <option value="chanda">چندہ / آمدن (Chanda / Fee)</option>
                <option value="expense">خرچہ (Total Expense)</option>
              </select>
              <input type="text" id="ledgerDesc" placeholder="تفصیل / مد (مثلاً: ماہانہ چندہ یا راشن بل)" class="urdu-input sm:col-span-2 px-3 py-2 rounded-lg border dark:bg-slate-900 dark:border-slate-700 text-xs" />
              <input type="number" id="ledgerAmount" min="1" placeholder="رقم (PKR)" class="en-text px-3 py-2 rounded-lg border dark:bg-slate-900 dark:border-slate-700 text-xs" />
            </div>
            <button onclick="addLedgerEntry()" class="px-4 py-2 rounded-lg bg-emerald-800 hover:bg-emerald-700 text-white font-bold text-xs">اندراج محفوظ کریں +</button>
          </div>
[27/12, 11:05 pm] Afzal Bahy Ac: <!-- Tab 6: Gas & Bijli Bills Control -->
        <div id="tabBills" class="admin-tab-pane hidden space-y-5">
          <div class="p-4 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 space-y-3">
            <h4 class="font-bold text-sm text-emerald-800 dark:text-emerald-400">نیا گیس یا بجلی کا بل شامل کریں (عوام کو دکھانے کے لیے)</h4>
            <div class="grid sm:grid-cols-2 gap-3">
              <select id="newBillType" class="urdu-input px-3 py-2 rounded-lg border dark:bg-slate-900 dark:border-slate-700 text-xs">
                <option value="بجلی کا بل (Electricity)">بجلی کا بل (Electricity)</option>
                <option value="گیس کا بل (Sui Gas)">گیس کا بل (Sui Gas)</option>
              </select>
              <input type="text" id="newBillMonth" placeholder="مہینہ و سال (مثلاً: دسمبر 2026)" class="urdu-input px-3 py-2 rounded-lg border dark:bg-slate-900 dark:border-slate-700 text-xs" />
              <input type="number" id="newBillAmount" min="0" placeholder="بل کی رقم (PKR)" class="en-text px-3 py-2 rounded-lg border dark:bg-slate-900 dark:border-slate-700 text-xs" />
              <select id="newBillStatus" class="urdu-input px-3 py-2 rounded-lg border dark:bg-slate-900 dark:border-slate-700 text-xs">
                <option value="ادا شدہ (Paid)">ادا شدہ (Paid)</option>
                <option value="واجب الادا (Unpaid)">واجب الادا (Unpaid)</option>
              </select>
            </div>
            <div>
              <label class="block text-xs mb-1">بل کی تصویر اپ لوڈ کریں (Bill Picture):</label>
              <input type="file" id="newBillFile" accept="image/*" class="text-xs" />
            </div>
            <button onclick="addUtilityBill()" class="px-4 py-2 rounded-lg bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold text-xs">بل اپ لوڈ کریں +</button>
          </div>
          <div id="adminBillsList" class="grid grid-cols-1 sm:grid-cols-2 gap-4"></div>
        </div>
      </div>
    </div>
  </div>

  <script>
    // Default SVG Logo Data URI (Customizable via Admin Panel)
    const DEFAULT_LOGO = "data:image/svg+xml;utf8," + encodeURIComponent(`
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200">
        <defs>
          <linearGradient id="g" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0%" stop-color="#064e3b"/>
            <stop offset="100%" stop-color="#022c22"/>
          </linearGradient>
        </defs>
        <circle cx="100" cy="100" r="95" fill="url(#g)" stroke="#f59e0b" stroke-width="6"/>
        <circle cx="100" cy="100" r="82" fill="none" stroke="#fbbf24" stroke-width="1.5" stroke-dasharray="4 4"/>
        <path d="M100 35 L125 65 L75 65 Z" fill="#f59e0b"/>
        <rect x="80" y="65" width="40" height="45" fill="#fef3c7" rx="3"/>
        <path d="M60 110 Q100 90 140 110 L140 130 Q100 110 60 130 Z" fill="#f59e0b"/>
        <text x="100" y="158" font-family="sans-serif" font-size="14" font-weight="bold" fill="#ffffff" text-anchor="middle">JAMIA SAIFIA</text>
        <text x="100" y="174" font-family="sans-serif" font-size="10" fill="#fbbf24" text-anchor="middle">KAKOL ABBOTTABAD</text>
      </svg>
    `);

    const DEFAULT_AVATAR = "data:image/svg+xml;utf8," + encodeURIComponent(`
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120">
        <rect width="120" height="120" fill="#064e3b"/>
        <circle cx="60" cy="44" r="22" fill="#d97706"/>
        <path d="M22 110 C22 80, 98 80, 98 110" fill="#fef3c7"/>
      </svg>
    `);

    const DEFAULT_GALLERY_IMG_1 = "data:image/svg+xml;utf8," + encodeURIComponent(`
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 360">
        <rect width="600" height="360" fill="#064e3b"/>
        <path d="M180 260 L180 150 Q300 60 420 150 L420 260 Z" fill="#047857" stroke="#f59e0b" stroke-width="4"/>
        <rect x="130" y="110" width="22" height="150" fill="#fef3c7"/>
        <rect x="448" y="110" width="22" height="150" fill="#fef3c7"/>
        <text x="300" y="315" font-family="sans-serif" font-size="20" font-weight="bold" fill="#ffffff" text-anchor="middle">Markazi Jamia Campus - Kakol</text>
      </svg>
    `);

    const DEFAULT_GALLERY_IMG_2 = "data:image/svg+xml;utf8," + encodeURIComponent(`
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 360">
        <rect width="600" height="360" fill="#1e293b"/>
        <circle cx="300" cy="150" r="70" fill="#d97706" opacity="0.9"/>
        <text x="300" y="158" font-family="sans-serif" font-size="24" font-weight="bold" fill="#ffffff" text-anchor="middle">Dastar-e-Fazilat</text>
        <text x="300" y="315" font-family="sans-serif" font-size="18" fill="#fbbf24" text-anchor="middle">Annual Convocation Ceremony</text>
      </svg>
    `);

    const DEFAULT_BILL_IMG = "data:image/svg+xml;utf8," + encodeURIComponent(`
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 360">
        <rect width="600" height="360" fill="#f8fafc"/>
        <rect x="30" y="25" width="540" height="310" rx="12" fill="#ffffff" stroke="#047857" stroke-width="3"/>
        <rect x="30" y="25" width="540" height="55" rx="10" fill="#064e3b"/>
        <text x="300" y="60" font-family="sans-serif" font-size="20" font-weight="bold" fill="#ffffff" text-anchor="middle">UTILITY BILL COPY (PESCO / SNGPL)</text>
        <line x1="60" y1="120" x2="540" y2="120" stroke="#cbd5e1" stroke-width="2"/>
        <line x1="60" y1="165" x2="540" y2="165" stroke="#cbd5e1" stroke-width="2"/>
        <line x1="60" y1="210" x2="540" y2="210" stroke="#cbd5e1" stroke-width="2"/>
        <rect x="360" y="245" width="170" height="55" rx="8" fill="#fef3c7" stroke="#d97706" stroke-width="2"/>
        <text x="445" y="278" font-family="sans-serif" font-size="18" font-weight="bold" fill="#92400e" text-anchor="middle">VERIFIED BILL</text>
      </svg>
    `);

    // Initial State Data
    const initialData = {
      logo: DEFAULT_LOGO,
      stats: {
        branches: "12",
        staff: "145",
        annualGrads: "180+",
        totalUlama: "1,250+"
      },
      branches: [
        {
          name: "مرکزی جامعہ سیفیہ محمدیہ (مرکز)",
          location: "مین کاکول روڈ، ایبٹ آباد",
          principal: "حضرت علامہ مولانا مفتی محمد سعید سیفی صاحب",
          staff: "45 اساتذہ و عملہ",
          photo: DEFAULT_AVATAR
        },
        {
          name: "جامعہ سیفیہ محمدیہ شاخ حویلیاں",
          location: "حویلیاں شہر، ضلع ایبٹ آباد",
          principal: "مولانا قاری عبدالرحمٰن سیفی صاحب",
          staff: "18 اساتذہ و عملہ",
          photo: DEFAULT_AVATAR
        },
        {
          name: "جامعہ سیفیہ محمدیہ شاخ شیروان",
          location: "شیروان، ایبٹ آباد",
          principal: "مولانا حافظ محمد طارق محمود صاحب",
          staff: "14 اساتذہ و عملہ",
          photo: DEFAULT_AVATAR
        },
        {
          name: "دارالعلوم سیفیہ محمدیہ نواں شہر",
          location: "نواں شہر، ایبٹ آباد",
          principal: "مولانا مفتی زاہد حسین سیفی صاحب",
          staff: "20 اساتذہ و عملہ",
          photo: DEFAULT_AVATAR
        },
        {
          name: "مدرسہ سیفیہ تحفیظ القرآن مانسہرہ روڈ",
          location: "مندیاں، ایبٹ آباد",
          principal: "قاری محمد عثمان سیفی صاحب",
          staff: "16 اساتذہ و عملہ",
          photo: DEFAULT_AVATAR
        },
        {
          name: "جامعہ سیفیہ للبنات (شعبہ طالبات)",
          location: "کاکول، ایبٹ آباد",
          principal: "معلمہ و ناظمہ شعبہ بنات (زیرِ سرپرستی مہتمم اعلیٰ)",
          staff: "32 معلمات و عملہ",
          photo: DEFAULT_AVATAR
        }
      ],
      shura: [
        { name: "حضرت علامہ مفتی محمد سعید سیفی", role: "مہتمم اعلیٰ و صدر مجلسِ شوریٰ" },
        { name: "مولانا قاری عبدالرحمٰن سیفی", role: "نائب مہتمم و ناظمِ تعلیمات" },
        { name: "حاجی محمد اکرم خان", role: "سرپرست و ناظمِ مالیات" },
        { name: "مولانا مفتی زاہد حسین سیفی", role: "رکنِ شوریٰ و صدر دارالافتاء" },
        { name: "پروفیسر ڈاکٹر خالد محمود", role: "مشیرِ عصری تعلیم و نصاب" },
        { name: "چوہدری محمد فاروق", role: "رکنِ مجلسِ شوریٰ و تعمیرات" },
        { name: "مولانا حافظ محمد طارق", role: "ناظمِ دارالاقامہ (ہاسٹلز)" },
        { name: "ملک محمد اشرف", role: "رکنِ شوریٰ و رابطہ عوام" }
      ],
      gallery: [
        { caption: "مرکزی جامعہ سیفیہ محمدیہ کاکول ایبٹ آباد کی مرکزی عمارت", image: DEFAULT_GALLERY_IMG_1 },
        { caption: "سالانہ تقریبِ دستارِ فضیلت و تقسیمِ اسناد", image: DEFAULT_GALLERY_IMG_2 }
      ],
      bank: {
        bankName: "Meezan Bank Limited (Abbottabad Branch)",
        accTitle: "Markazi Jamia Saifia Muhammadia",
        accNumber: "PK36MEZN0004010104567890",
        whatsapp: "923000000000",
        facebook: "https://facebook.com",
        youtube: "https://youtube.com"
      },
      ledger: [
        { id: 1, type: "chanda", desc: "ماہانہ تعاون و چندہ اہلِ خیر", amount: 85000, date: "2026-12-01" },
        { id: 2, type: "expense", desc: "ہاسٹل راشن و طعام اخراجات", amount: 42000, date: "2026-12-05" }
      ],
      utilityBills: [
        { id: 101, type: "بجلی کا بل (Electricity)", month: "نومبر 2026", amount: 24500, status: "ادا شدہ (Paid)", image: DEFAULT_BILL_IMG },
        { id: 102, type: "گیس کا بل (Sui Gas)", month: "نومبر 2026", amount: 14200, status: "ادا شدہ (Paid)", image: DEFAULT_BILL_IMG }
      ]
    };

    // Load o
