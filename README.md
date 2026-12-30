<div align="center">

# R1tec Launcher

**A home screen for Android TV with prayer times, weather and today's football matches.**
**واجهة رئيسية لأجهزة Android TV مع أوقات الصلاة والطقس ومباريات اليوم.**

[English](#english) · [العربية](#العربية)

### [⬇ Download R1tec-Launcher.apk / تحميل](https://github.com/r1tec-store/R1tec-Launcher/releases/latest/download/R1tec-Launcher.apk)

<img src="docs/images/downloader.png" width="48" align="center"> **Downloader code / كود داونلودر: 6185367**

In the *Downloader* app on your TV, type **6185367** to install the latest version.<br>
في تطبيق *Downloader* على التلفاز، اكتب الكود **6185367** لتثبيت آخر إصدار.

Permanent link — always the latest version / رابط دائم — دائماً آخر إصدار:  
`https://github.com/r1tec-store/R1tec-Launcher/releases/latest/download/R1tec-Launcher.apk`

Version number, changes and checksum: [latest release](https://github.com/r1tec-store/R1tec-Launcher/releases/latest) · رقم الإصدار والتغييرات: [آخر إصدار](https://github.com/r1tec-store/R1tec-Launcher/releases/latest)

![Home screen](docs/screenshots/01-home.jpg)

</div>

---

## English

R1tec Launcher replaces the default Android TV home screen with a clean, remote-friendly interface. Everything you need is on one screen: the time and the Hijri and Gregorian dates, prayer times, the weather, today's matches for your teams, and your apps.

### Download and install

1. Download [`R1tec-Launcher.apk`](https://github.com/r1tec-store/R1tec-Launcher/releases/latest/download/R1tec-Launcher.apk) (always the latest version).
2. Install it on the TV, for example with a file manager, *Downloader*, or `adb install R1tec-Launcher.apk`.
3. Open R1tec Launcher. On first launch the **Make R1tec your home screen** window opens: press **Set now** to make R1tec the default Home app (see *Remote and Home* below).
   Installing from a PC? `install-on-tv.bat <TV_IP>` installs the app and sets it as Home automatically.

**Requirements:** Android TV / Google TV, Android 8.0 (API 26) or newer.

### Features

#### Home screen
- Large clock with the weekday and both the **Hijri and Gregorian** dates.
- **Animated living sky** (sun, moon, stars and drifting clouds that follow the time of day), or **live video wallpapers** (see *Live wallpapers* below).
- **Favorites row** of exactly **5 apps**, plus an **Applications** grid with **every installed app**, including phone apps that are not made for TV.
- **Change a favorite:** hold OK on an app → *Move to favorites*; it replaces the last favorite, so the row always stays at 5. *Move app* reorders apps and carries them between the two rows (**Up/Down** between rows, arrows to place, OK to save); moving an app out of favorites brings the first app of the grid up, so the row never has fewer or more than 5.
- Focused apps get a **gold ring** and zoom in, in both rows; the prayer and weather widgets and the match cards get the same gold ring.
- Top bar with quick actions: settings, Wi-Fi, **sources** (HDMI 1, 2, 3 listed first, then AV and the other inputs) and widget refresh.
- **Continue:** a top-bar button with the last app you opened from the launcher (for example *Continue: YouTube*) reopens it in one press.
- **Update x.y.z:** when a new version is published, a button appears in the top bar to install it.
- Fully navigable with the TV remote (Up/Down/Left/Right go to the nearest widget, match card or top-bar button), with **Arabic (RTL) and English** interfaces. Two fonts that cover Arabic and English: **Tajawal** (default) and **Almarai** (Settings → Appearance → Font). Starts in about 2 seconds.

#### Idle screen
- After **15 seconds** without a button press, the apps and widgets fade out and only the **clock and date** stay over the wallpaper, in large **transparent glass** digits with the date on one line (weekday - Hijri date - Gregorian date), like a screensaver on the home screen. Any button brings everything back; within 5 seconds of the clock appearing, that press also does its action, after that it only wakes the screen.
- Choose the delay (15 s, 30 s, 1 min or 5 min) and what stays visible (clock and date, clock only, date only, or nothing) in Settings → Appearance.

#### Live wallpapers
- Video wallpapers such as Rainy forest porch, Fireplace in the rain, Beach cave, Palm trees at sunset, Campfire and Snowy forest fireplace. They are **not bundled in the APK** (it stays small): the launcher lists them from this repository and downloads one only when you ask.
- Settings → Appearance → Wallpaper shows a picture of each one with **Download / Apply / Delete** under it; the two built-in wallpapers (Dynamic sky, Daily) have **Apply**.
- **Daily** plays one of the live wallpapers you downloaded, a different one each day (only downloaded ones). With none downloaded it shows a daily artwork.
- **Sound:** wallpapers that have sound play it **quietly on the idle screen and the screensaver only**; the home screen with your apps stays silent. Sound is **off by default**; choose Off / Low / Medium / High in Settings → Appearance → *Live wallpaper sound*.

![Apps](docs/screenshots/02-apps.jpg)

#### Today's matches widget
- Live list of today's football matches from **365Scores**: score, minute, half, round and competition. Matches in progress get a red **LIVE** tag.
- Keeps refreshing in the background while another app is open, and updates the moment you return home (no waiting).
- **Finished matches stay** in today's strip, after the live and upcoming games.
- Follow **teams**, from clubs in 40+ leagues to **all national teams** (216 teams, including Morocco, Algeria, Saudi Arabia, Egypt, France and Brazil).
- Follow **competitions**: Premier League, LaLiga, Serie A, Bundesliga, Ligue 1, Champions League, Botola Pro, AFCON, World Cup, qualifiers and friendlies.
- Filter by *selected teams only* and/or *selected competitions only*. Out of the box it ships with 67 popular teams selected and the "selected teams only" filter on.
- **Match details:** date and time, round, stadium and referee.
- **Match alerts** on the TV: goals, score corrections and VAR, kick-off and half-time, cards, penalties and substitutions, with a choice of alert sound and volume and a *favorites only* option.

| Match details | Teams by competition (National Teams) |
|---|---|
| ![Match details](docs/screenshots/11-match-details.jpg) | ![Teams picker](docs/screenshots/10-teams-picker.jpg) |

| Teams | Competitions | Alerts |
|---|---|---|
| ![Teams](docs/screenshots/09-matches-teams.jpg) | ![Competitions](docs/screenshots/12-matches-competitions.jpg) | ![Alerts](docs/screenshots/13-matches-alerts.jpg) |

#### Prayer times
- Five daily prayers plus sunrise, with the next prayer highlighted.
- Calculation methods per country, including Morocco, Saudi Arabia, Algeria, Tunisia, Egypt, Jordan, Kuwait, Palestine and more.
- Prayer times and adhan only (no personal alarms).
- **Adhan** with several reciters or your own audio file, adjustable volume, and reminders before each prayer.
- City search, or location by GPS or network. Selecting the widget before a city is set opens the city picker.

![Prayer times](docs/screenshots/03-prayer-times.jpg)

#### Weather
- Current conditions, temperature, feels-like, humidity and wind (Open-Meteo).
- Automatic location or city search. Selecting the widget before a city is set opens the city picker.

#### Updates
- **About → Check for updates** reads the latest release on this GitHub repository, shows its notes, then downloads and installs it.
- The home screen also checks in the background (at most once an hour), announces a new version as soon as it is published and shows an **Update** button in the top bar.
- Downloads are HTTPS-only from GitHub, and the APK must be R1tec Launcher, newer than the installed version and **signed with the same key** before it is installed. Android asks once to allow R1tec to install updates.

#### Settings
- **General:** default Home screen, home setup guide, quick settings, screensaver, Backup / Restore of settings.
- **Appearance:** wallpaper (Dynamic sky, Daily, or downloadable live wallpapers with Download / Apply / Delete), hide apps and widgets when idle (15 s / 30 s / 1 min / 5 min), what is shown when idle and on the screensaver (clock and date / clock only / date only / nothing), live wallpaper sound (Off / Low / Medium / High), font (Tajawal / Almarai), theme, container opacity, corner radius, reset.
- **Language and time:** Arabic or English, 12/24-hour clock, and **Internet time** (on by default): the clock, date, prayer times and match times follow the time zone of your internet connection instead of the TV's clock setting. Turn it off to use the device clock.
- **Applications:** hidden apps (show them again) and the device's app manager.
- **Remote and Home:** **Set as default (once)** makes R1tec the default Home app with no PC and no launcher-manager app (it uses the TV's own debugging once; turn on USB debugging in Developer options first). It stays the default after a reboot and on the Home button, and the TV's launcher comes back by itself if you uninstall R1tec. Optional **Home redirect** (Accessibility, off by default) for Google TV devices where Home always opens the system launcher.
- **Widgets:** one-click On/Off switch for each widget (weather, prayer, matches) independently, plus each widget's own settings.
- **Screensaver** (Android "Daydream", shown as *R1tec — شاشة التوقف*): no widgets, only the glass clock and/or date (same choice as the idle screen), over your live wallpaper with its sound, or over the animated sky.
- **Backup / Restore:** back up and restore all launcher and widget settings.

| Quick menu | General | Widgets |
|---|---|---|
| ![Quick menu](docs/screenshots/04-quick-menu.jpg) | ![General](docs/screenshots/05-settings-general.jpg) | ![Widgets](docs/screenshots/08-settings-widgets.jpg) |

| Appearance | Applications | About |
|---|---|---|
| ![Appearance](docs/screenshots/06-settings-appearance.jpg) | ![Applications](docs/screenshots/07-settings-apps.jpg) | ![About](docs/screenshots/14-about.jpg) |

### Permissions

| Permission | Why |
|---|---|
| Internet, network and Wi-Fi state | Matches, weather and prayer data; the Wi-Fi menu |
| Location (coarse and fine) | Automatic city for prayer times and weather (optional) |
| Notifications and foreground service (media playback) | Match alerts and adhan playback |
| Exact alarms, boot completed and wake lock | Prayer reminders that fire on time, even after a restart |
| Request delete packages | Uninstall apps from the launcher |
| Request install packages | Install updates downloaded from GitHub (you confirm each install) |

### Data sources
- Matches: [365Scores](https://www.365scores.com)
- Weather: [Open-Meteo](https://open-meteo.com)
- Prayer calendar: [Aladhan](https://aladhan.com) and on-device calculation
- Daily artwork: Unsplash (NEOM, Hala AlGhanim)
- Live wallpapers: downloaded from the [`wallpapers`](wallpapers) folder of this repository
- Internet time zone: [time.now](https://time.now) (current offset), with [ipwho.is](https://ipwho.is) or [ipapi.co](https://ipapi.co) as fallback

R1tec Launcher is not affiliated with 365Scores, Open-Meteo or Aladhan.

---

## العربية

<div dir="rtl">

يستبدل R1tec Launcher الواجهة الرئيسية الافتراضية في Android TV بواجهة أنيقة سهلة الاستعمال بالريموت. كل ما تحتاجه في شاشة واحدة: الساعة والتاريخ الهجري والميلادي، وأوقات الصلاة، والطقس، ومباريات اليوم لفرقك، وتطبيقاتك.

### التحميل والتثبيت

1. حمّل الملف [`R1tec-Launcher.apk`](https://github.com/r1tec-store/R1tec-Launcher/releases/latest/download/R1tec-Launcher.apk) (دائماً آخر إصدار).
2. ثبّته على التلفاز، مثلاً عبر مدير الملفات أو تطبيق *Downloader*، أو بالأمر `adb install R1tec-Launcher.apk`.
3. افتح R1tec Launcher. عند أول تشغيل تظهر نافذة **اجعل R1tec شاشتك الرئيسية**: اضغط **تعيين الآن** ليصبح R1tec الشاشة الرئيسية الافتراضية (انظر *الريموت وHome* أدناه).
   للتثبيت من الحاسوب: الأمر `install-on-tv.bat <IP_التلفاز>` يثبّت التطبيق ويجعله الشاشة الرئيسية تلقائياً.

**المتطلبات:** Android TV أو Google TV، بنظام Android 8.0 (API 26) أو أحدث.

### المميزات

#### الشاشة الرئيسية
- ساعة كبيرة مع اليوم والتاريخ **الهجري والميلادي**.
- **سماء حيّة متحركة** (شمس وقمر ونجوم وسحب تتغير حسب الوقت)، أو **خلفيات فيديو متحركة** (انظر *الخلفيات المتحركة* أدناه).
- **صف المفضلة** بـ**5 تطبيقات** بالضبط، وشبكة **التطبيقات** بـ**كل التطبيقات المثبتة**، بما فيها تطبيقات الهاتف غير المخصّصة للتلفاز.
- **تغيير تطبيق في المفضلة:** اضغط مطولاً على OK فوق تطبيق ← *نقل إلى المفضلة*؛ يحلّ محل آخر تطبيق في المفضلة فيبقى الصف دائماً 5. و*نقل التطبيق* لإعادة الترتيب والنقل بين الصفين (**أعلى/أسفل** بين الصفين، والأسهم لتحديد المكان، وOK للحفظ)؛ عند إخراج تطبيق من المفضلة يصعد أول تطبيق من الشبكة مكانه، فلا يقل الصف ولا يزيد عن 5.
- التطبيق المحدد يظهر بـ**إطار ذهبي** ويتكبّر، في الصفين معاً؛ وويدجت الصلاة والطقس وبطاقات المباريات تظهر بنفس الإطار الذهبي.
- شريط علوي للوصول السريع: الإعدادات، والواي فاي، و**المصادر** (HDMI 1 و2 و3 أولاً، ثم AV وباقي المصادر)، وتحديث الويدجات.
- **متابعة:** زر في الشريط العلوي بآخر تطبيق فتحته من اللانشر (مثلاً *متابعة: YouTube*) يعيد فتحه بضغطة واحدة.
- **تحديث x.y.z:** عند نشر إصدار جديد يظهر زر في الشريط العلوي لتثبيته.
- تنقل كامل بالريموت (الأسهم تنتقل إلى أقرب ويدجت أو بطاقة مباراة أو زر في الشريط العلوي)، وواجهة **بالعربية (من اليمين لليسار) وبالإنجليزية**. خطان يدعمان العربية والإنجليزية: **تجوال** (الافتراضي) و**المراعي** (الإعدادات ← المظهر ← الخط). يقلع في حوالي ثانيتين.

#### شاشة الخمول
- بعد **15 ثانية** بدون ضغط أي زر، تختفي التطبيقات والويدجات وتبقى **الساعة والتاريخ** فقط فوق الخلفية، بأرقام كبيرة **زجاجية شفافة** والتاريخ في سطر واحد (اليوم - التاريخ الهجري - التاريخ الميلادي)، كشاشة توقف على الواجهة الرئيسية. أي زر يعيد كل شيء؛ خلال 5 ثوانٍ من ظهور الساعة تنفّذ الضغطة عملها أيضاً، وبعدها توقظ الشاشة فقط.
- اختر المدة (15 ثانية، 30 ثانية، دقيقة أو 5 دقائق) وما يبقى ظاهراً (الساعة والتاريخ، الساعة فقط، التاريخ فقط، أو لا شيء) من الإعدادات ← المظهر.

#### الخلفيات المتحركة
- خلفيات فيديو مثل مطر على شرفة الغابة، ومدفأة تحت المطر، وكهف الشاطئ، ونخيل وقت الغروب، ونار المخيم، ومدفأة الغابة الثلجية. وهي **غير مدمجة في التطبيق** (فيبقى حجمه صغيراً): يعرضها اللانشر من هذا المستودع ولا يحمّل أي واحدة إلا عند طلبك.
- الإعدادات ← المظهر ← الخلفية تعرض صورة كل خلفية مع أزرار **تحميل / تطبيق / حذف** تحتها، وللخلفيتين المدمجتين (السماء الديناميكية، التبديل اليومي) زر **تطبيق**.
- **التبديل اليومي** يعرض إحدى الخلفيات المتحركة التي حمّلتها، واحدة مختلفة كل يوم (المحمّلة فقط). وإن لم تحمّل أي خلفية يعرض لوحة يومية.
- **الصوت:** الخلفيات التي تحتوي على صوت تُشغّله **بصوت خافت في شاشة الخمول وشاشة التوقف فقط**، والواجهة الرئيسية مع التطبيقات تبقى صامتة. الصوت **متوقف افتراضياً**؛ اختر إيقاف / منخفض / متوسط / مرتفع من الإعدادات ← المظهر ← *صوت الخلفية المتحركة*.

#### ويدجت مباريات اليوم
- قائمة حيّة بمباريات اليوم من **365Scores**: النتيجة، والدقيقة، والشوط، والجولة، والبطولة. المباريات الجارية تحمل علامة حمراء **مباشر**.
- تستمر في التحديث في الخلفية أثناء فتح تطبيق آخر، وتتحدّث فور العودة إلى الرئيسية دون انتظار.
- **المباريات المنتهية تبقى** في شريط مباريات اليوم، بعد المباريات المباشرة والقادمة.
- متابعة **الفرق**: أندية من أكثر من 40 دوري، و**كل المنتخبات الوطنية** (216 منتخباً، منها المغرب والجزائر والسعودية ومصر وفرنسا والبرازيل).
- متابعة **البطولات**: الدوري الإنجليزي والإسباني والإيطالي والألماني والفرنسي، ودوري الأبطال، والبطولة الاحترافية المغربية، وكأس أمم إفريقيا، وكأس العالم، والتصفيات، والمباريات الودية.
- فلترة بـ*الفرق المحددة فقط* و/أو *البطولات المحددة فقط*. يأتي افتراضياً مع 67 فريقاً مختاراً، وفلتر "الفرق المحددة فقط" مفعّل.
- **تفاصيل المباراة:** الموعد، والجولة، والملعب، والحكم.
- **تنبيهات المباريات** على التلفاز: الأهداف، وتصحيح النتيجة والـVAR، وبداية المباراة ونهاية الأشواط، والبطاقات، وضربات الجزاء، والتبديلات، مع اختيار صوت التنبيه ومستواه، وخيار *المفضلة فقط*.

#### أوقات الصلاة
- الصلوات الخمس والشروق، مع إبراز الصلاة القادمة.
- طرق حساب حسب البلد، منها المغرب والسعودية والجزائر وتونس ومصر والأردن والكويت وفلسطين وغيرها.
- أوقات الصلاة والأذان فقط (بدون منبهات شخصية).
- **الأذان** بعدة أصوات أو بملف صوتي خاص، مع التحكم في مستوى الصوت، وتذكير قبل كل صلاة.
- البحث عن المدينة، أو تحديد الموقع عبر GPS أو الشبكة. الضغط على الويدجت قبل تحديد المدينة يفتح إعداد المدينة مباشرة.

#### الطقس
- الحالة الحالية، ودرجة الحرارة، والإحساس الحراري، والرطوبة، والرياح (من Open-Meteo).
- تحديد الموقع تلقائياً أو بالبحث عن المدينة. الضغط على الويدجت قبل تحديد المدينة يفتح إعداد المدينة مباشرة.

#### التحديثات
- **حول البرنامج ← التحقق من التحديثات** يقرأ آخر إصدار في هذا المستودع على GitHub، ويعرض ملاحظاته، ثم ينزّله ويثبّته.
- تتحقق الشاشة الرئيسية أيضاً في الخلفية (مرة في الساعة على الأكثر)، وتنبّهك إلى الإصدار الجديد فور نشره وتعرض زر **تحديث** في الشريط العلوي.
- التنزيل عبر HTTPS من GitHub فقط، ولا يُثبَّت الملف إلا إذا كان R1tec Launcher، وأحدث من الإصدار المثبت، و**موقّعاً بنفس المفتاح**. يطلب Android مرة واحدة السماح لـ R1tec بتثبيت التحديثات.

#### الإعدادات
- **عام:** الشاشة الرئيسية الافتراضية، ودليل الإعداد، والإعدادات السريعة، وشاشة التوقف، والنسخ الاحتياطي / الاستعادة.
- **المظهر:** الخلفية (السماء الديناميكية، أو التبديل اليومي، أو خلفيات متحركة قابلة للتحميل مع تحميل / تطبيق / حذف)، وإخفاء التطبيقات والويدجات عند الخمول (15 ث / 30 ث / دقيقة / 5 دقائق)، وما يظهر أثناء الخمول وفي شاشة التوقف (الساعة والتاريخ / الساعة فقط / التاريخ فقط / لا شيء)، وصوت الخلفية المتحركة (إيقاف / منخفض / متوسط / مرتفع)، والخط (تجوال / المراعي)، والثيم، وشفافية الحاويات، وانحناء الزوايا، وإعادة الضبط.
- **اللغة والتوقيت:** العربية أو الإنجليزية، ونظام 12 أو 24 ساعة، و**وقت الإنترنت** (مفعّل افتراضياً): الساعة والتاريخ وأوقات الصلاة ومواعيد المباريات تتبع المنطقة الزمنية لاتصال الإنترنت بدلاً من إعداد ساعة التلفاز. عطّله لاستعمال ساعة الجهاز.
- **التطبيقات:** التطبيقات المخفية (إعادة إظهارها) وإدارة تطبيقات الجهاز.
- **الريموت وHome:** **تعيين كلانشر افتراضي (مرة واحدة)** يجعل R1tec الشاشة الرئيسية الافتراضية دون كمبيوتر ودون تطبيق Launcher Manager (يستخدم تصحيح الأخطاء في التلفاز مرة واحدة؛ فعّل «تصحيح أخطاء USB» من خيارات المطوّر أولاً). يبقى افتراضياً بعد إعادة التشغيل وعند زر Home، ويعود لانشر التلفاز تلقائياً عند حذف R1tec. و**تحويل زر Home** الاختياري (إمكانية الوصول، غير مفعّل افتراضياً) لأجهزة Google TV التي يفتح فيها زر Home لانشر النظام دائماً.
- **الويدجات:** مفتاح تفعيل/تعطيل بضغطة واحدة لكل ويدجت على حدة (الطقس، الصلاة، المباريات)، ولكل منها إعداداته.
- **شاشة التوقف** (Daydream، تظهر باسم *R1tec — شاشة التوقف*): بدون ويدجات، الساعة الزجاجية و/أو التاريخ فقط (نفس اختيار شاشة الخمول)، فوق خلفيتك المتحركة مع صوتها، أو فوق السماء المتحركة.
- **النسخ الاحتياطي / الاستعادة:** حفظ واستعادة كل إعدادات اللانشر والويدجات.

### الأذونات

| الإذن | السبب |
|---|---|
| الإنترنت وحالة الشبكة والواي فاي | بيانات المباريات والطقس والصلاة، وقائمة الواي فاي |
| الموقع | تحديد المدينة تلقائياً للصلاة والطقس (اختياري) |
| الإشعارات والخدمة الأمامية (تشغيل الوسائط) | تنبيهات المباريات وتشغيل الأذان |
| المنبهات الدقيقة، والتشغيل عند الإقلاع، ومنع السكون | تذكير الصلاة في وقته حتى بعد إعادة التشغيل |
| طلب حذف التطبيقات | حذف التطبيقات من داخل اللانشر |
| طلب تثبيت التطبيقات | تثبيت التحديثات المنزّلة من GitHub (بعد تأكيدك لكل تثبيت) |

### مصادر البيانات
- المباريات: [365Scores](https://www.365scores.com)
- الطقس: [Open-Meteo](https://open-meteo.com)
- أوقات الصلاة: [Aladhan](https://aladhan.com) والحساب على الجهاز
- اللوحة اليومية: Unsplash (NEOM، هلا الغانم)
- الخلفيات المتحركة: تُحمَّل من مجلد [`wallpapers`](wallpapers) في هذا المستودع
- المنطقة الزمنية عبر الإنترنت: [time.now](https://time.now) (الفارق الحالي عن UTC)، مع [ipwho.is](https://ipwho.is) أو [ipapi.co](https://ipapi.co) كبديل

لا يرتبط R1tec Launcher بأي من 365Scores أو Open-Meteo أو Aladhan.

</div>
