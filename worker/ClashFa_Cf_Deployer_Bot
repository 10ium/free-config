/**
 * Advanced Cloudflare Orchestrator, Web Dashboard & Telegram Bot
 * Language: Persian (Farsi)
 * 
 * Features:
 * - 21 Presets (ClashFa, Config & Proxy, DNS, Custom)
 * - Telegram Bot with HTML-safe rendering & message chunking
 * - Full-Featured Persian Modern Responsive Web Dashboard (at / and /dashboard)
 * - Cloudflare API v4 layer with timeout resilience & token permissions audit
 * - Worker source code downloader (.js) & safe bindings manager
 * - Automated D1 SQL schema deployment & KV management
 * 
 * Bindings Required:
 * - BOT_KV (KV Namespace)
 * 
 * Environment Variables:
 * - TELEGRAM_BOT_TOKEN (String)
 * - SECRET_TOKEN (String, optional for webhook protection)
 */

// Standards definitions from original Go template
const CharsetAlphaNumeric = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
const CharsetSpecialCharacters = "!@#$%^&*()_+[]{}|;:',.<>?";
const CharsetTrojanPassword = CharsetAlphaNumeric + CharsetSpecialCharacters;
const CharsetURIPath = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@$&*_-+;:,.";



const PRESETS = [
  {
    "id": "cf_decryptor_bot",
    "name": "CF Decryptor Bot 🔓",
    "summary": "رمزگشایی انواع کانفیگ‌های قفل‌شده و تبدیل به ۳ هسته میهومو (کلش)، سینگ‌باکس و ایکس‌ری با ساخت فایل و لینک اشتراک آنلاین.",
    "url": "https://raw.githubusercontent.com/10ium/dream-workers/main/workers/config-decryptor-bot/worker.js",
    "pathSuffix": "/setup",
    "kvBindings": [
      "BOT_KV"
    ],
    "vars": [
      {
        "name": "BOT_TOKEN",
        "required": true,
        "autoGenType": "alphanumeric",
        "description": "توکن ربات تلگرام از BotFather"
      },
      {
        "name": "DEFAULT_OUTPUT_FORMAT",
        "required": false,
        "defaultValue": "xray",
        "autoGenType": "static",
        "description": "فرمت پیشفرض خروجی (xray / singbox / mihomo)"
      },
      {
        "name": "DEFAULT_MERGE_OUTPUT",
        "required": false,
        "defaultValue": "true",
        "autoGenType": "static",
        "description": "ادغام فایلها در یک خروجی واحد (true / false)"
      },
      {
        "name": "DEFAULT_IGNORE_EXPIRED",
        "required": false,
        "defaultValue": "true",
        "autoGenType": "static",
        "description": "فیلتر خودکار کانفیگهای منقضیشده (true / false)"
      },
      {
        "name": "WEBHOOK_SECRET",
        "required": false,
        "autoGenType": "alphanumeric",
        "description": "کلید امنیتی اختیاری برای وب‌هوک تلگرام"
      }
    ],
    "features": [
      "رمزگشایی کانفیگ‌های قفل‌شده انواع برنامه‌ها (نپسترنت، دارک‌تانل، HTTP Custom، نت‌مود، HA Tunnel و SlipNet)",
      "تبدیل و تولید خروجی استاندارد برای هر ۳ هسته اصلی: میهومو (کلش)، سینگ‌باکس و Xray",
      "امکان ادغام تمام کانفیگ‌ها در یک فایل واحد یا تحویل فایل‌های مجزا برای هر هسته",
      "ساخت لینک ساب‌اسکریپشن آنلاین برای اتصال و به‌روزرسانی خودکار در برنامه‌ها",
      "فیلتر خودکار کانفیگ‌های منقضی و حذف نمونه‌های تکراری و خراب"
    ],
    "useCase": "رمزگشایی کانفیگ‌های قفل‌شده، تبدیل به فرمت‌های استاندارد ۳ هسته محبوب، یا تولید لینک اشتراک تجمیعی.",
    "panelInfo": {
      "path": "/setup",
      "defaultUser": "-",
      "defaultPass": "-"
    },
    "description": "این ورکر فایل‌های قفل‌شده برنامه‌های مختلف (مانند نپسترنت، دارک‌تانل و HTTP Custom) را رمزگشایی کرده و آن‌ها را به فرمت استاندارد ۳ هسته محبوب (میهومو/کلش، سینگ‌باکس و ایکس‌ری) تبدیل می‌کند. همچنین امکان تجمیع کانفیگ‌ها در یک فایل، ساخت لینک اشتراک آنلاین برای به‌روزرسانی خودکار، و حذف کانفیگ‌های منقضی‌شده را دارد.",
    "category": "clashfa",
    "platform": "worker"
  },
  {
    "id": "iptv_player",
    "name": "IPTV Player 📺",
    "summary": "پخش‌کننده آنلاین شبکه‌های تلویزیونی در مرورگر با پشتیبانی از چند کیفیت، صوت، زیرنویس و ترجمه هوش مصنوعی.",
    "url": "https://raw.githubusercontent.com/10ium/dream-workers/main/workers/iptv-pro-player/worker.js",
    "pathSuffix": "/",
    "kvBindings": [],
    "vars": [],
    "features": [
      "پخش زنده شبکه‌های تلویزیونی استریم آنلاین مستقیم در مرورگر بدون نیاز به نصب نرم‌افزار",
      "پشتیبانی از کیفیت‌های مختلف تصویر (Quality)، ترک‌های صوتی دوبله و زیرنویس کانال‌ها",
      "مجهز به قابلیت ترجمه هوشمند زیرنویس به زبان فارسی با هوش مصنوعی",
      "دسته‌بندی موضوعی شبکه‌ها، لیست علاقه‌مندی‌ها و سازگاری با موبایل، کامپیوتر و تلویزیون"
    ],
    "useCase": "تماشای شبکه‌های تلویزیونی آنلاین با امکان تغییر کیفیت و زیرنویس فارسی در مرورگر.",
    "panelInfo": {
      "path": "/",
      "defaultUser": "-",
      "defaultPass": "-"
    },
    "description": "یک رابط کاربری وب در مرورگر برای مشاهده شبکه‌های تلویزیونی استریم آنلاین با پشتیبانی از صداها و زیرنویس‌های مختلف و قابلیت ترجمه زیرنویس با هوش مصنوعی.",
    "category": "clashfa",
    "platform": "worker",
    "aiBindings": [
      "AI"
    ]
  },
  {
    "id": "faceless-bot",
    "name": "Faceless Chat Bot 🎭",
    "summary": "ربات پیام ناشناس تلگرام با امنیت بالا، بدون جوین اجباری و بدون تبلیغات مزاحم.",
    "url": "https://raw.githubusercontent.com/10ium/dream-workers/main/workers/faceless-chat-bot/worker.js",
    "pathSuffix": "/setup",
    "kvBindings": [],
    "d1Bindings": [
      "DB"
    ],
    "vars": [
      {
        "name": "D1_ID_DB",
        "required": true,
        "autoGenType": "d1_auto",
        "description": "دیتابیس D1 ابری فیسلس (DB)"
      },
      {
        "name": "BOT_USERNAME",
        "required": true,
        "defaultValue": "facelesscahtbot",
        "autoGenType": "alphanumeric",
        "description": "آیدی ربات بدون @"
      },
      {
        "name": "ADMIN_IDS",
        "required": true,
        "autoGenType": "chat_id",
        "description": "شناسه عددی ادمین اصلی"
      },
      {
        "name": "BOT_TOKEN",
        "required": true,
        "autoGenType": "alphanumeric",
        "description": "توکن ربات تلگرام از BotFather"
      },
      {
        "name": "WEBHOOK_SECRET",
        "required": false,
        "autoGenType": "alphanumeric",
        "length": 32,
        "description": "کلید امنیتی وبهوک"
      },
      {
        "name": "SECRET_SALT",
        "required": false,
        "autoGenType": "alphanumeric",
        "length": 32,
        "description": "رشته Salt رمزنگاری"
      },
      {
        "name": "AES_KEY",
        "required": false,
        "autoGenType": "aes_key",
        "length": 32,
        "description": "کلید رمزنگاری AES"
      }
    ],
    "features": [
      "امنیت بالا و رمزنگاری داده‌ها همراه با عدم ذخیره‌سازی دائمی پیام‌ها",
      "بدون نیاز به عضویت (جوین) اجباری در کانال برای فرستنده پیام",
      "بدون ارسال پیام‌های تبلیغاتی یا پیام‌های فیک از سمت ربات",
      "امکان محدودسازی و فیلتر انواع محتوای ارسالی (متن، عکس، ویدیو، استیکر و لینک)",
      "امکان پاسخ‌دهی مستقیم به پیام‌های ناشناس دریافت شده"
    ],
    "useCase": "دریافت پیام‌ها و نظرات ناشناس از مخاطبان در محیطی کاملاً امن، خصوصی و بدون مزاحمت.",
    "panelInfo": {
      "path": "/setup",
      "defaultUser": "-",
      "defaultPass": "-"
    },
    "description": "این ورکر یک ربات پیام ناشناس مستقل برای شما می‌سازد. بر خلاف بیشتر ربات‌های عمومی، پیام‌ها را به صورت دائمی ذخیره نمی‌کند، هیچ‌گونه پیام فیک یا تبلیغاتی ارسال نمی‌کند، کاربر نیازی به عضویت اجباری در کانال ندارد و امکان محدودسازی انواع محتوا نیز در آن وجود دارد.",
    "category": "clashfa",
    "platform": "worker"
  },
  {
    "id": "clashfa_cf_deployer_bot",
    "name": "Cloudflare Deployer Bot ⚡",
    "summary": "ربات تلگرام و پنل وب برای استقرار خودکار و مدیریت قالب‌ها و اسکریپت‌های کلادفلر.",
    "url": "https://raw.githubusercontent.com/10ium/dream-workers/main/workers/clashfa-cf-deployer-bot/worker.js",
    "pathSuffix": "/setup",
    "kvBindings": [
      "BOT_KV"
    ],
    "vars": [
      {
        "name": "BOT_TOKEN",
        "required": true,
        "autoGenType": "alphanumeric",
        "description": "توکن ربات تلگرام از BotFather"
      }
    ],
    "features": [
      "استقرار قالب‌های آماده کلادفلر تنها با چند کلیک در تلگرام یا وب",
      "مدیریت پروژه‌ها شامل مشاهده وضعیت، دریافت آدرس‌ها و ویرایش متغیرها",
      "رابط کاربری دوگانه از طریق ربات تلگرام و داشبورد وب",
      "ساخت خودکار پیش‌نیازهای ورکرها مانند دیتابیس D1 و حافظه KV"
    ],
    "useCase": "راه‌اندازی و مدیریت آسان انواع ورکرها روی اکانت شخصی کلادفلر.",
    "panelInfo": {
      "path": "/setup",
      "defaultUser": "-",
      "defaultPass": "-"
    },
    "description": "این سیستم به شما امکان می‌دهد قالب‌ها و اسکریپت‌های مختلف کلادفلر را بدون نیاز به کدنویسی، مستقیماً از طریق تلگرام یا پنل تحت وب روی حساب کلادفلر خود راه‌اندازی و مدیریت کنید.",
    "category": "clashfa",
    "platform": "worker"
  },
  {
    "id": "clashfa_mirror",
    "name": "ClashFa Mirror Pro 🪞",
    "summary": "شتاب‌دهنده دانلود از گیت‌هاب با تفکیک سیستم‌عامل، میرور کامل سایت‌ها و بازنویسی پرووایدرهای کلش.",
    "url": "https://raw.githubusercontent.com/10ium/dream-workers/main/workers/clashfa-mirror-pro/worker.js",
    "pathSuffix": "/",
    "kvBindings": [],
    "vars": [
      {
        "name": "GITHUB_TOKEN",
        "required": false,
        "defaultValue": "",
        "autoGenType": "static",
        "description": "توکن اختیاری گیت‌هاب برای افزایش محدودیت درخواست"
      }
    ],
    "features": [
      "دانلود آسان برنامه‌ها از Releases گیت‌هاب با تفکیک خودکار بر اساس سیستم‌عامل و نوع پردازنده",
      "میرور مستقیم انواع فایل‌ها و سایت‌ها (پشتیبانی از گیت‌هاب، گیت‌لب، HuggingFace و دستور git clone)",
      "میرور و عبور سابسکریپشن‌های کانفیگ همراه با بازنویسی و میرور خودکار پرووایدرهای اشتراک کلش",
      "سامانه جایگزین هوشمند (Fallback به jsDelivr) در صورت بروز اختلال در دریافت فایل خام گیت‌هاب"
    ],
    "useCase": "دانلود راحت نرم‌افزارها بر اساس نوع سیستم‌عامل و میرور سابسکریپشن‌ها و فایل‌های گیت‌هاب.",
    "panelInfo": {
      "path": "/",
      "defaultUser": "-",
      "defaultPass": "-"
    },
    "description": "این ورکر به عنوان یک میرور پیشرفته برای فایل‌ها، سورس‌ها و سایت‌ها عمل می‌کند. ریلیزهای برنامه‌ها را بر اساس سیستم‌عامل و پردازنده تفکیک می‌کند و در صورت سابسکریپشن کلش، تمام پرووایدرهای داخلی آن را نیز بازنویسی و میرور می‌نماید.",
    "category": "clashfa",
    "platform": "worker"
  },
  {
    "id": "tg_proxy_assistant",
    "name": "TG Proxy Assistant 🤖",
    "summary": "ربات تلگرام برای واکشی پروکسی‌ها با امکان ارسال به کانال یا دریافت مستقیم فایل کانفیگ در چت.",
    "url": "https://raw.githubusercontent.com/10ium/dream-workers/main/workers/tg-proxy-assistant/worker.js",
    "pathSuffix": "/setup",
    "kvBindings": [
      "PROXY_KV"
    ],
    "vars": [
      {
        "name": "BOT_TOKEN",
        "required": true,
        "autoGenType": "alphanumeric",
        "description": "توکن ربات تلگرام از BotFather"
      },
      {
        "name": "ADMIN_USERNAME",
        "required": false,
        "defaultValue": "admin",
        "autoGenType": "static",
        "description": "نام کاربری پنل مدیریت (پیش‌فرض: admin)"
      },
      {
        "name": "ADMIN_PASSWORD",
        "required": false,
        "autoGenType": "alphanumeric",
        "description": "رمز عبور پنل مدیریت وب"
      },
      {
        "name": "WEBHOOK_SECRET",
        "required": false,
        "autoGenType": "alphanumeric",
        "description": "کلید امنیتی اختیاری برای وب‌هوک تلگرام"
      }
    ],
    "features": [
      "واکشی خودکار لینک‌های پروکسی و کانفیگ از منابع متنی آنلاین",
      "امکان تنظیم ارسال زمان‌بندی‌شده به کانال تلگرام یا تحویل مستقیم فایل کانفیگ‌ها داخل چت ربات",
      "پشتیبانی از پروتکل‌های مختلف پروکسی و کانفیگ",
      "ثبت گزارش عملکرد و مدیریت وضعیت در حافظه KV"
    ],
    "useCase": "اشتراک‌گذاری خودکار پروکسی در کانال تلگرام یا دریافت فایل‌های کانفیگ به صورت مستقیم از ربات.",
    "panelInfo": {
      "path": "/",
      "defaultUser": "-",
      "defaultPass": "-"
    },
    "description": "این ورکر یک ربات تلگرامی است که به منابع متنی آنلاین متصل می‌شود و می‌تواند پروکسی‌ها را به کانال ارسال کند یا فایل‌های کانفیگ آماده را به صورت مستقیم در چت به شما تحویل دهد.",
    "category": "clashfa",
    "platform": "worker"
  },
  {
    "id": "mihomo_converter",
    "name": "Mihomo Converter 🔄",
    "summary": "مبدل کانفیگ‌های متفرقه به فایل سابسکریپشن استاندارد نرم‌افزار کلش (Mihomo).",
    "url": "https://raw.githubusercontent.com/10ium/dream-workers/main/workers/great-mihomo-converter/worker.js",
    "pathSuffix": "",
    "kvBindings": [],
    "vars": [],
    "features": [
      "تبدیل کانفیگ‌های متفرقه به یک فایل اشتراک استاندارد برای کلاینت کلش",
      "دسته‌بندی خودکار پروکسی‌ها در گروه‌های سوئیچ دستی و انتخاب خودکار",
      "جداسازی مسیر ترافیک سایت‌های داخلی و خارجی بر اساس قوانین مسیریابی",
      "ارائه لینک سابسکریپشن آنلاین در مسیر /sub"
    ],
    "useCase": "یکپارچه‌سازی و تبدیل کانفیگ‌های متفرقه به پروفایل استاندارد برای برنامه کلش.",
    "panelInfo": {
      "path": "/",
      "defaultUser": "-",
      "defaultPass": "-"
    },
    "description": "این ورکر لینک‌های کانفیگ را دریافت کرده و آن‌ها را همراه با قوانین تفکیک ترافیک (سایت‌های ایرانی و خارجی) به یک لینک سابسکریپشن منظم برای کلاینت‌های کلش یا میهومو تبدیل می‌کند.",
    "category": "clashfa",
    "platform": "worker"
  },
  {
    "id": "iran_proxy",
    "name": "Iran Proxy 🇮🇷",
    "summary": "تجمیع‌کننده پروکسی‌های دارای موقعیت مکانی ایران از منابع متنی عمومی آنلاین.",
    "url": "https://raw.githubusercontent.com/10ium/dream-workers/main/workers/iran-proxy-collector/worker.js",
    "pathSuffix": "/",
    "kvBindings": [],
    "vars": [],
    "features": [
      "واکشی و تجمیع پروکسی‌های دارای آی‌پی ایران از منابع متنی عمومی",
      "ارائه خروجی در فرمت‌های متنوع متنی (/sub)، یمل کلش (/clash) و جیسون (/json)",
      "ذخیره موقت داده‌ها در کش کلادفلر برای پاسخ‌دهی سریع به درخواست‌ها",
      "دارای صفحه وب برای مشاهده آمار پروکسی‌ها و کپی مستقیم لینک‌ها"
    ],
    "useCase": "دسترسی به لیست پروکسی‌های داخلی ایران برای استفاده در نرم‌افزارهای مختلف.",
    "panelInfo": {
      "path": "/",
      "defaultUser": "-",
      "defaultPass": "-"
    },
    "description": "این ورکر پروکسی‌های عمومی فعال با آی‌پی ایران را از منابع آنلاین جمع‌آوری کرده و در قالب فرمت‌های استاندارد مختلف در اختیارتان می‌گذارد.",
    "category": "clashfa",
    "platform": "worker"
  },
  {
    "id": "telegram_shipper_bot",
    "name": "Telegram Shipper Bot 💘",
    "summary": "ربات هوشمند انتخاب زوج و جفت‌چین اعضا در گروه‌های تلگرام با الگوریتم محاسبه سازگاری و دیتابیس D1.",
    "url": "https://raw.githubusercontent.com/10ium/dream-workers/main/workers/telegram-shipper-bot/worker.js",
    "pathSuffix": "/set_webhook",
    "kvBindings": [],
    "d1Bindings": [
      "DB"
    ],
    "vars": [
      {
        "name": "BOT_TOKEN",
        "required": true,
        "autoGenType": "alphanumeric",
        "description": "توکن ربات تلگرام دریافتی از BotFather"
      },
      {
        "name": "D1_ID_DB",
        "required": true,
        "autoGenType": "d1_auto",
        "description": "دیتابیس ابری D1 برای ذخیره کاربران، گروه‌ها، زوج‌های روزانه و شهرهای ایران (DB)"
      },
      {
        "name": "WEBHOOK_SECRET",
        "required": false,
        "autoGenType": "alphanumeric",
        "description": "کلید امنیتی اختیاری برای محافظت از وب‌هوک تلگرام"
      }
    ],
    "features": [
      "الگوریتم هوشمند انتخاب زوج‌های روزانه در گروه بر اساس درصد سازگاری و شانس تصادفی",
      "محاسبه فاصله مکانی میان اعضا با استفاده از مختصات دقیق بیش از ۱۴۶۰ شهر ایران در دیتابیس D1",
      "امکان ساخت و ویرایش پروفایل شخصی در چت خصوصی ربات (سن، تاریخ تولد شمسی و معیارهای رفتاری)",
      "قابلیت انصراف از جفت‌چین یا حضور مجدد با دستورات /noship و /shipme",
      "امکان بلاک کردن افراد خاص برای جلوگیری از جفت شدن با آن‌ها (/myblocks) و سیستم ضد تکرار زوج‌های ۷ روز گذشته",
      "فعال‌سازی و راه‌اندازی ۱۰۰٪ خودکار وب‌هوک و دستورات ربات بدون نیاز به سرور (با یک کلیک در مسیر /set_webhook)"
    ],
    "useCase": "افزایش چشمگیر تعامل، صمیمیت و سرگرمی بین اعضای گروه‌های تلگرام با اجرای جفت‌چین و انتخاب زوج‌های روزانه.",
    "panelInfo": {
      "path": "/set_webhook",
      "defaultUser": "ربات تلگرام",
      "defaultPass": "توکن ربات"
    },
    "description": "این ورکر یک ربات تفریحی و تعاملی برای گروه‌های تلگرامی است که اعضای گروه را به صورت روزانه با یکدیگر جفت (شیپ) می‌کند. ربات با استفاده از دیتابیس ابری D1، اطلاعات پروفایل اعضا (سن، هدف آشنایی، سبک شخصیتی و موقعیت جغرافیایی تمام شهرهای ایران) را نگهداری کرده و با محاسبه فاصله مکانی و معیارهای سازگاری، جفت‌های روز را معرفی می‌کند.",
    "category": "clashfa",
    "platform": "worker"
  },
  {
    "id": "just_one_game_bot",
    "name": "Just One Game Bot 🎲",
    "summary": "ربات بازی تیمی و دورهمی «یک کلمه» با ۹۶۰ کلمه فارسی، حالت مخفی گروهی، پیوی، اینلاین و حریف‌یابی آنلاین.",
    "url": "https://raw.githubusercontent.com/10ium/dream-workers/main/workers/just-one-game-bot/worker.js",
    "pathSuffix": "/setup",
    "kvBindings": [
      "BOT_KV"
    ],
    "d1Bindings": [
      "BOT_DB"
    ],
    "vars": [
      {
        "name": "BOT_TOKEN",
        "required": true,
        "autoGenType": "alphanumeric",
        "description": "توکن ربات تلگرام از BotFather"
      },
      {
        "name": "ADMIN_ID",
        "required": false,
        "autoGenType": "static",
        "defaultValue": "",
        "description": "آیدی عددی ادمین (اختیاری)"
      },
      {
        "name": "WEBHOOK_SECRET",
        "required": false,
        "autoGenType": "alphanumeric",
        "description": "کلید امنیتی وب‌هوک تلگرام"
      }
    ],
    "features": [
      "بازی تیمی و دورهمی «یک کلمه» با بیش از ۹۶۰ کلمه فارسی در دسته‌های مختلف",
      "پشتیبانی از بازی در گروه، پیوی، حالت اینلاین و حریف‌یابی آنلاین",
      "ساخت خودکار جداول دیتابیس D1 (BOT_DB) و راه‌اندازی سریع با /setup"
    ],
    "useCase": "سرگرمی و بازی گروهی فارسی در تلگرام بدون نیاز به سرور.",
    "panelInfo": {
      "path": "/setup",
      "defaultUser": "-",
      "defaultPass": "-"
    },
    "description": "ربات بازی گروهی «یک کلمه» (Just One) با دیتابیس D1 و KV و راه‌اندازی خودکار وب‌هوک.",
    "category": "clashfa",
    "platform": "worker"
  },
  {
    "id": "kelex_ai_bot",
    "name": "Kelex AI Bot 🧠",
    "summary": "ربات هوشمند تلگرام با مترجم ۱۰۰ زبان، ابزارهای زنده (آب‌وهوا، ارز، ویکی‌پدیا) و تبدیل ویس و موزیک به متن.",
    "url": "https://raw.githubusercontent.com/10ium/dream-workers/main/workers/kelex-ai-bot/worker.js",
    "pathSuffix": "/setup",
    "kvBindings": [],
    "d1Bindings": [
      "DB"
    ],
    "aiBindings": [
      "AI"
    ],
    "vars": [
      {
        "name": "TELEGRAM_BOT_TOKEN",
        "required": true,
        "autoGenType": "alphanumeric",
        "description": "توکن ربات تلگرام از BotFather"
      },
      {
        "name": "OWNER_ID",
        "required": false,
        "autoGenType": "static",
        "defaultValue": "",
        "description": "آیدی عددی مالک ربات (اختیاری)"
      },
      {
        "name": "ENCRYPTION_SECRET",
        "required": false,
        "autoGenType": "alphanumeric",
        "description": "کلید رمزنگاری خودکار برای ذخیره امن کلیدها"
      },
      {
        "name": "WEBHOOK_SECRET",
        "required": false,
        "autoGenType": "alphanumeric",
        "description": "کلید امنیتی وب‌هوک تلگرام"
      },
      {
        "name": "OWNER_GEMINI_KEY",
        "required": false,
        "autoGenType": "static",
        "defaultValue": "",
        "description": "کلید Gemini API (اختیاری)"
      },
      {
        "name": "OWNER_OPENROUTER_KEY",
        "required": false,
        "autoGenType": "static",
        "defaultValue": "",
        "description": "کلید OpenRouter API (اختیاری)"
      }
    ],
    "features": [
      "چت هوشمند و مترجم ۱۰۰ زبان با ابزارهای زنده (آب‌وهوا، ارز و ویکی‌پدیا)",
      "تبدیل ویس و موزیک به متن (آنلاین و آفلاین) با مینی‌اپ TinyASR",
      "اتصال خودکار دیتابیس D1 (DB)، هوش مصنوعی Workers AI (AI) و راه‌اندازی خودکار با /setup"
    ],
    "useCase": "دستیار هوش مصنوعی کامل در تلگرام روی اکانت رایگان کلادفلر.",
    "panelInfo": {
      "path": "/setup",
      "defaultUser": "-",
      "defaultPass": "-"
    },
    "description": "ربات هوش مصنوعی Kelex با مسیر /setup خودکار که جدول‌های دیتابیس D1 و وب‌هوک تلگرام را تنظیم می‌کند.",
    "category": "clashfa",
    "platform": "worker"
  },
  {
    "id": "tg_rich_studio",
    "name": "Telegram Rich Studio ✨",
    "summary": "استودیوی بصری وب و مینی‌اپ تلگرام برای ساخت، هوش مصنوعی، زمان‌بندی و ویرایش پست‌های حرفه‌ای تلگرام.",
    "url": "https://raw.githubusercontent.com/10ium/dream-workers/main/workers/tg-rich-studio/worker.js",
    "pathSuffix": "/setup",
    "kvBindings": [
      "FILES"
    ],
    "d1Bindings": [
      "DB"
    ],
    "vars": [
      {
        "name": "BOT_TOKEN",
        "required": true,
        "autoGenType": "alphanumeric",
        "description": "توکن ربات تلگرام از BotFather"
      },
      {
        "name": "ADMIN_KEY",
        "required": false,
        "autoGenType": "alphanumeric",
        "description": "رمز عبور پنل مدیریت استودیو"
      },
      {
        "name": "AGENT_API_KEY",
        "required": false,
        "autoGenType": "alphanumeric",
        "description": "کلید API اختیاری برای اتصال دستیار"
      },
      {
        "name": "WEBHOOK_SECRET",
        "required": false,
        "autoGenType": "alphanumeric",
        "description": "کلید امنیتی وب‌هوک تلگرام"
      }
    ],
    "features": [
      "ساخت و ویرایش پست‌های حرفه‌ای و پیام‌های غنی تلگرام در پنل وب و مینی‌اپ",
      "استفاده از KV رایگان (FILES) و دیتابیس D1 (DB) بدون نیاز به R2 یا کارت بانکی",
      "پشتیبانی از /setup خودکار، زمان‌بندی ارسال پست و قالب‌های آماده"
    ],
    "useCase": "مدیریت و تولید حرفه‌ای پست‌های کانال و گروه تلگرام با ظاهر بصری.",
    "panelInfo": {
      "path": "/setup",
      "defaultUser": "admin",
      "defaultPass": "ADMIN_KEY"
    },
    "description": "استودیوی بصری ساخت پست‌های غنی تلگرام با دیتابیس D1 و KV و راه‌اندازی خودکار با /setup.",
    "category": "clashfa",
    "platform": "worker"
  },
  {
    "id": "chainsaz_bot",
    "name": "ChainSaz Bot 🔗",
    "summary": "ربات زنجیره‌ساز کانفیگ فیلترشکن با ۱۸ پروتکل و خروجی آماده برای FlClash، MahsaNG، Hiddify، Throne و v2rayNG.",
    "url": "https://raw.githubusercontent.com/10ium/dream-workers/main/workers/chainsaz-bot/worker.js",
    "pathSuffix": "/setup",
    "kvBindings": [],
    "d1Bindings": [],
    "durableObjects": [
      {
        "name": "USER_STATE_DO",
        "class_name": "UserStateDO"
      },
      {
        "name": "SUBS_DO",
        "class_name": "SubsDO"
      }
    ],
    "vars": [
      {
        "name": "BOT_TOKEN",
        "required": true,
        "autoGenType": "alphanumeric",
        "description": "توکن ربات تلگرام از BotFather"
      },
      {
        "name": "SETUP_SECRET",
        "required": false,
        "autoGenType": "alphanumeric",
        "description": "کلید امنیتی اجرای مسیر /setup"
      },
      {
        "name": "WEBHOOK_SECRET",
        "required": false,
        "autoGenType": "alphanumeric",
        "description": "کلید امنیتی وب‌هوک تلگرام"
      }
    ],
    "features": [
      "کاملاً رایگان بدون نیاز به KV یا D1 با استفاده از SQLite Durable Objects",
      "پشتیبانی از ۱۸ پروتکل و تمام خروجی‌های WarpScout و Masque-Generator",
      "ساخت لینک ساب و زنجیره آماده برای FlClash، MahsaNG، Hiddify، Throne، Exclave و PattNG"
    ],
    "useCase": "زنجیره‌سازی و ترکیب حرفه‌ای کانفیگ‌های وی‌پی‌ان در تلگرام.",
    "panelInfo": {
      "path": "/setup",
      "defaultUser": "-",
      "defaultPass": "SETUP_SECRET"
    },
    "description": "ربات زنجیره‌ساز کانفیگ (ChainSazBot v2.0.0) با ذخیره‌سازی SQLite Durable Objects و راه‌اندازی خودکار وب‌هوک.",
    "category": "clashfa",
    "platform": "worker"
  },
  {
    "id": "edgetunnel",
    "name": "EdgeTunnel (cmliu) 🚇",
    "summary": "اسکریپت تونل ترافیک روی شبکه کلادفلر همراه با صفحه وب نمایش کانفیگ‌ها و کدهای QR.",
    "url": "https://raw.githubusercontent.com/cmliu/edgetunnel/main/_worker.js",
    "pathSuffix": "/admin",
    "kvBindings": [
      "KV"
    ],
    "vars": [
      {
        "name": "ADMIN",
        "required": true,
        "autoGenType": "alphanumeric",
        "description": "نام کاربری ادمین پنل"
      },
      {
        "name": "KEY",
        "required": true,
        "autoGenType": "alphanumeric",
        "description": "کلید عبور امنیتی پنل"
      },
      {
        "name": "UUID",
        "required": true,
        "autoGenType": "uuid",
        "description": "شناسه کاربری اتصال VLESS"
      },
      {
        "name": "PROXYIP",
        "required": false,
        "autoGenType": "static",
        "defaultValue": "bpb.yousef.isegaro.com",
        "description": "آدرس یا دامنه پروکسی آی‌پی تمیز"
      }
    ],
    "features": [
      "ایجاد اتصال پروکسی مبتنی بر وب‌سوکت روی زیرساخت کلادفلر",
      "صفحه ادمین در مسیر /admin برای دریافت مستقیم لینک‌ها و کدهای QR",
      "پشتیبانی از اتصال به پروکسی‌های کمکی (Proxy IP) برای تغییر مسیر خروجی",
      "امکان تنظیم نام کاربری و پسورد ورود به صفحه از طریق متغیرها"
    ],
    "useCase": "ساخت سریع ورکر پروکسی همراه با صفحه وب برای دریافت راحت کانفیگ‌ها.",
    "panelInfo": {
      "path": "/admin",
      "defaultUser": "متغیر ADMIN",
      "defaultPass": "متغیر KEY"
    },
    "description": "این ورکر ترافیک اینترنت را از طریق کلادفلر عبور می‌دهد و در مسیر /admin یک رابط وب ساده برای مشاهده و کپی کردن کدهای QR و کانفیگ‌ها در اختیارتان می‌گذارد.",
    "category": "config",
    "platform": "worker"
  },
  {
    "id": "cf_vless_trojan_yongge",
    "name": "CF VLESS & Trojan (yonggekkk) 👑",
    "summary": "ورکر چندپروتکله با قابلیت تولید لینک‌های اشتراک کلاینت‌های Clash، Sing-box و ویتوری.",
    "url": "https://raw.githubusercontent.com/yonggekkk/Cloudflare-vless-trojan/main/Vless_workers_pages/_worker%E6%98%8E.js",
    "pathSuffix": "/{uuid}",
    "kvBindings": [],
    "vars": [
      {
        "name": "uuid",
        "required": true,
        "autoGenType": "uuid",
        "description": "شناسه کاربری اتصال VLESS (حروف کوچک)"
      },
      {
        "name": "pswd",
        "required": true,
        "autoGenType": "alphanumeric",
        "description": "رمز عبور تروجان (حروف کوچک)"
      },
      {
        "name": "proxyip",
        "required": false,
        "autoGenType": "static",
        "defaultValue": "",
        "description": "آی‌پی یا دامنه تمیز اختیاری"
      }
    ],
    "features": [
      "پشتیبانی از روش‌های اتصال مختلف در قالب یک ورکر",
      "تولید مستقیم لینک‌های اشتراک مناسب برای نرم‌افزارهای کلش، سینگ‌باکس و v2ray",
      "صفحه وب برای دسترسی و کپی آسان بارکدها و لینک‌ها",
      "امکان وارد کردن آی‌پی تمیز دلخواه"
    ],
    "useCase": "کاربرانی که می‌خواهند با یک ورکر به نرم‌افزارهای مختلف کلاینت متصل شوند.",
    "panelInfo": {
      "path": "/{uuid}",
      "defaultUser": "-",
      "defaultPass": "-"
    },
    "description": "این ورکر با باز کردن آدرس آن در مرورگر، انواع لینک‌های اتصال و سابسکریپشن متناسب با نرم‌افزارهای مختلف (کلش، سینگ‌باکس و v2ray) را نمایش می‌دهد.",
    "category": "config",
    "platform": "worker"
  },
  {
    "id": "irnova",
    "name": "IRNova Proxy (Nova) 🛡️",
    "summary": "پنل مدیریت پروکسی با امکان ساخت حساب کاربری با سقف حجم و زمان مشخص.",
    "url": "https://raw.githubusercontent.com/IRNova/Nova-Proxy/main/worker.js",
    "pathSuffix": "/admin",
    "kvBindings": [
      "KV"
    ],
    "d1Bindings": [
      "DB"
    ],
    "vars": [
      {
        "name": "D1_ID_DB",
        "required": true,
        "autoGenType": "d1_auto",
        "description": "دیتابیس ابری D1 برای ذخیره کاربران و تنظیمات (DB)"
      }
    ],
    "features": [
      "امکان ساخت حساب‌های کاربری با تعیین حجم مجاز و تاریخ انقضا",
      "دارای پنل مدیریت تحت وب در مسیر /admin برای ویرایش کاربران",
      "تولید لینک اتصال و کد QR برای استفاده در نرم‌افزارهای کلاینت",
      "پشتیبانی از پروتکل‌های متداول پروکسی و سابسکریپشن آنلاین"
    ],
    "useCase": "راه‌اندازی پنل پروکسی شخصی تحت وب برای کنترل مصرف چند کاربر.",
    "panelInfo": {
      "path": "/admin",
      "defaultUser": "admin",
      "defaultPass": "admin123"
    },
    "description": "این ورکر یک پنل تحت وب برای ساخت و مدیریت اکانت‌های پروکسی فراهم می‌کند. از طریق مسیر /admin می‌توانید کاربر تعریف کرده و لینک اتصال یا بارکد QR دریافت کنید.",
    "category": "config",
    "platform": "worker"
  },
  {
    "id": "nahan",
    "name": "Nahan Project (itsyebekhe) 🌊",
    "summary": "سامانه توزیع ترافیک و ارائه لینک سابسکریپشن تجمیعی برای پنهان‌سازی سرورها پشت کلادفلر.",
    "url": "https://raw.githubusercontent.com/itsyebekhe/nahan/main/_worker.js",
    "pathSuffix": "/sync/dash",
    "kvBindings": [],
    "d1Bindings": [
      "IOT_DB"
    ],
    "vars": [
      {
        "name": "D1_ID_IOT_DB",
        "required": true,
        "autoGenType": "d1_auto",
        "description": "دیتابیس ابری D1 برای جدول توزیع ترافیک (IOT_DB)"
      }
    ],
    "features": [
      "مخفی نگه‌داشتن آدرس سرورهای اصلی پشت شبکه کلادفلر",
      "ارائه یک لینک اشتراک ثابت برای دریافت کانفیگ‌ها در کلاینت‌ها",
      "داشبورد مدیریتی تحت وب برای مشاهده وضعیت اتصالات",
      "قابلیت هدایت و رله ترافیک به سمت سرورهای تعریف‌شده"
    ],
    "useCase": "محافظت از مشخصات سرورها و تحویل لینک سابسکریپشن ثابت به کاربران.",
    "panelInfo": {
      "path": "/sync/dash",
      "defaultUser": "admin",
      "defaultPass": "admin"
    },
    "description": "پروژه نهان ترافیک کلاینت را دریافت کرده و به سرورهای پشتیبان منتقل می‌کند تا آدرس اصلی سرور پنهان بماند و کاربران یک لینک اشتراک یکپارچه دریافت کنند.",
    "category": "config",
    "platform": "worker"
  },
  {
    "id": "cf_proxy_eooce",
    "name": "Cloudflare Proxy (eooce) 🚀",
    "summary": "اسکریپت مستقیم پروکسی روی کلادفلر با ساختار سبک و بدون وابستگی به دیتابیس.",
    "url": "https://raw.githubusercontent.com/eooce/Cloudflare-proxy/main/_worker.js",
    "pathSuffix": "/?ed=2560",
    "kvBindings": [],
    "vars": [
      {
        "name": "PASSWORD",
        "required": true,
        "autoGenType": "alphanumeric",
        "description": "رمز عبور دسترسی به نود"
      },
      {
        "name": "UUID",
        "required": false,
        "autoGenType": "uuid",
        "defaultValue": "5dc15e15-f285-4a9d-959b-0e4fbdd77b63",
        "description": "شناسه اتصال VLESS"
      },
      {
        "name": "PROXYIP",
        "required": false,
        "autoGenType": "static",
        "defaultValue": "13.230.34.30",
        "description": "آی‌پی تمیز کمکی"
      },
      {
        "name": "SUB_PATH",
        "required": false,
        "autoGenType": "uri_path",
        "defaultValue": "link",
        "description": "مسیر لینک اشتراک"
      },
      {
        "name": "DISABLE_TROJAN",
        "required": false,
        "autoGenType": "static",
        "defaultValue": "false",
        "description": "غیرفعال‌سازی تروجان (true/false)"
      }
    ],
    "features": [
      "راه‌اندازی سریع با حداقل متغیرها بدون نیاز به ساخت دیتابیس",
      "ساختار سبک برای پردازش مستقیم ترافیک",
      "قابلیت کنترل دسترسی با رمز عبور و مسیر مشخص سابسکریپشن",
      "امکان وارد کردن آی‌پی تمیز کمکی (Proxy IP)"
    ],
    "useCase": "داشتن یک ورکر پروکسی ساده و بدون تنظیمات پیچیده برای استفاده روزمره.",
    "panelInfo": {
      "path": "/?ed=2560",
      "defaultUser": "-",
      "defaultPass": "متغیر PASSWORD"
    },
    "description": "یک ورکر سبک برای برقراری اتصال پروکسی که نیازی به منابع جانبی کلادفلر (D1 یا KV) ندارد و کانفیگ اتصال را از طریق پارامترهای آدرس تحویل می‌دهد.",
    "category": "config",
    "platform": "worker"
  },
  {
    "id": "netra_panel",
    "name": "Netra Panel (NetraIR) 💜",
    "summary": "پنل وب برای ساخت و دریافت کانفیگ‌های پروکسی با پشتیبانی از سیستم‌های فرگمنت و وارپ.",
    "url": "https://raw.githubusercontent.com/netrair/netra-panel/main/worker.js",
    "pathSuffix": "/panel",
    "kvBindings": [
      "kv"
    ],
    "vars": [],
    "features": [
      "رابط کاربری گرافیکی در مسیر /panel برای تولید و دریافت کانفیگ",
      "پشتیبانی از تنظیمات فرگمنت (Fragment) و وارپ (WARP) برای پایداری اتصال",
      "سازگار با انواع شبکه‌های اینترنت موبایل و خانگی",
      "امکان تعیین رمز ورود دلخواه به پنل در اولین بازگشایی"
    ],
    "useCase": "تولید و دریافت کانفیگ‌های مجهز به فرگمنت و وارپ از طریق مرورگر.",
    "panelInfo": {
      "path": "/panel",
      "defaultUser": "تعیین در اولین ورود",
      "defaultPass": "تعیین در اولین ورود"
    },
    "description": "نترا پنل یک محیط گرافیکی در مرورگر ایجاد می‌کند که از مسیر /panel باز می‌شود. با استفاده از این پنل می‌توانید کانفیگ‌های دارای فرگمنت و وارپ را تولید و دریافت کنید.",
    "category": "config",
    "platform": "worker"
  },
  {
    "id": "foxcloud",
    "name": "FoxCloud (code3-dev) 🦊",
    "summary": "اسکریپت پروکسی مبتنی بر ماژول کلادفلر با صفحه وب نمایش QR Code و مسیر سابسکریپشن.",
    "url": "https://github.com/code3-dev/foxcloud/releases/latest/download/worker.js",
    "pathSuffix": "/sub",
    "kvBindings": [],
    "vars": [
      {
        "name": "UUID",
        "required": true,
        "autoGenType": "uuid",
        "description": "شناسه کاربری اتصال VLESS"
      },
      {
        "name": "PROXY_IP",
        "required": false,
        "autoGenType": "static",
        "defaultValue": "",
        "description": "آی‌پی یا دامنه تمیز اختیاری"
      }
    ],
    "features": [
      "پیاده‌سازی بر بستر معماری ماژولار کلادفلر",
      "صفحه وب برای نمایش کدهای QR جهت اتصال در موبایل",
      "ارائه لینک سابسکریپشن آنلاین در مسیر /sub",
      "پشتیبانی از تعیین آی‌پی تمیز برای بهینه‌سازی مسیر اتصال"
    ],
    "useCase": "اسکن مستقیم کد QR و استفاده از لینک سابسکریپشن در نرم‌افزارهای کلاینت.",
    "panelInfo": {
      "path": "/sub",
      "defaultUser": "-",
      "defaultPass": "-"
    },
    "description": "فاکس‌کلود یک ورکر ماژولار است که در مسیر /sub لینک سابسکریپشن و در صفحه اصلی کدهای QR آماده برای اسکن در اپلیکیشن‌های موبایل را نمایش می‌دهد.",
    "category": "config",
    "platform": "worker"
  },
  {
    "id": "emotional_damage",
    "name": "Emotional Damage (NiREvil) 💥",
    "summary": "ورکر پروکسی با قابلیت رله روی سرورهای SOCKS5 و پشتیبانی از مسیر اختصاصی با شناسه کاربر.",
    "url": "https://raw.githubusercontent.com/NiREvil/Emotional-Damage/main/_worker.js",
    "pathSuffix": "/{UUID}",
    "kvBindings": [],
    "vars": [
      {
        "name": "UUID",
        "required": true,
        "autoGenType": "uuid",
        "description": "شناسه کاربری اتصال VLESS"
      },
      {
        "name": "PROXYIP",
        "required": false,
        "autoGenType": "static",
        "defaultValue": "",
        "description": "آدرس پروکسی آی‌پی تمیز"
      },
      {
        "name": "SOCKS5",
        "required": false,
        "autoGenType": "static",
        "defaultValue": "",
        "description": "سرور رله SOCKS5 اختیاری"
      }
    ],
    "features": [
      "قابلیت ارسال ترافیک خروجی به سرورهای میانی SOCKS5",
      "استفاده از شناسه کاربری (UUID) به عنوان مسیر دسترسی به تنظیمات",
      "پشتیبانی از اتصال به آی‌پی‌های کمکی (Proxy IP)",
      "ارائه خروجی‌های متناسب با کلاینت‌های متداول"
    ],
    "useCase": "هدایت ترافیک کلادفلر به سمت رله‌های SOCKS5.",
    "panelInfo": {
      "path": "/{UUID}",
      "defaultUser": "-",
      "defaultPass": "-"
    },
    "description": "این اسکریپت امکان عبور دادن ترافیک از سرورهای میانی SOCKS5 را فراهم می‌کند و مشخصات اتصال را در مسیری اختصاصی با شناسه کاربر (UUID) به نمایش می‌گذارد.",
    "category": "config",
    "platform": "worker"
  },
  {
    "id": "hamed_panel",
    "name": "Hamed Panel (Aurora) 🌅",
    "summary": "پنل مدیریت پروکسی Aurora با قابلیت تعریف کاربران و اختصاص حجم و زمان انقضا.",
    "url": "https://raw.githubusercontent.com/hamedp-71/Hamed_Panel/main/_worker.js",
    "pathSuffix": "/panel",
    "kvBindings": [
      "SESSIONS_KV"
    ],
    "d1Bindings": [
      "IOT_DB"
    ],
    "vars": [],
    "features": [
      "امکان ایجاد کاربران مختلف با تعیین سقف حجم مصرفی و مهلت زمانی",
      "دارای داشبورد مدیریت در مسیر /panel برای کنترل وضعیت حساب‌ها",
      "ارائه لینک سابسکریپشن و کدهای QR برای کاربران تعریف‌شده",
      "پشتیبانی از ویرایش و تغییر آی‌پی‌های اتصال"
    ],
    "useCase": "راه‌اندازی پنل شخصی برای تعریف چند حساب با سهمیه حجم و زمان مشخص.",
    "panelInfo": {
      "path": "/panel",
      "defaultUser": "admin",
      "defaultPass": "admin"
    },
    "description": "این پنل امکان تعریف و مدیریت چندین کاربر را به همراه تخصیص سهمیه حجم مصرفی و مهلت زمانی فراهم می‌کند. ورود به پنل از مسیر /panel صورت می‌گیرد.",
    "category": "config",
    "platform": "worker"
  },
  {
    "id": "apex_panel",
    "name": "Apex Panel (Netra) 🏔️",
    "summary": "پنل مدیریت پروکسی اپکس با رابط کاربری مدرن و امکانات کنترل کاربران و اتصالات.",
    "url": "https://raw.githubusercontent.com/netrair/apex/main/worker.js",
    "pathSuffix": "/apex/panel",
    "kvBindings": [
      "kv"
    ],
    "d1Bindings": [
      "netra"
    ],
    "vars": [],
    "features": [
      "رابط کاربری مدرن و واکنش‌گرا تحت وب در مسیر /apex/panel",
      "امکان تعریف کاربران و تعیین مشخصات اتصال",
      "تولید کانفیگ‌ها و لینک‌های سابسکریپشن مستقیم از پنل",
      "تنظیم رمز عبور پنل در مرحله راه‌اندازی اولیه"
    ],
    "useCase": "مدیریت کاربران و دریافت کانفیگ‌های متصل از طریق رابط کاربری وب.",
    "panelInfo": {
      "path": "/apex/panel",
      "defaultUser": "admin",
      "defaultPass": "تعیین در اولین ورود"
    },
    "description": "اپکس یک پنل وب با طراحی جدید و واکنش‌گرا است که امکان تعریف حساب‌ها و پایش ترافیک را از طریق مسیر /apex/panel در اختیارتان می‌گذارد.",
    "category": "config",
    "platform": "worker"
  },
  {
    "id": "proxygosha",
    "name": "ProxyGosha (amirmarandi) ✈️",
    "summary": "پروکسی اختصاصی تلگرام نسل جدید WEB Proxy بر بستر ورکر کلادفلر بدون نیاز به سرور مجازی.",
    "url": "https://raw.githubusercontent.com/amirmarandidev/ProxyGosha/main/worker.js",
    "pathSuffix": "/{ADMIN_KEY}",
    "kvBindings": [],
    "d1Bindings": [],
    "vars": [
      {
        "name": "ADMIN_KEY",
        "required": true,
        "autoGenType": "alphanumeric",
        "length": 24,
        "description": "رمز عبور ورود به پنل مدیریت پروکسی (حداقل ۱۶ کاراکتر)"
      },
      {
        "name": "SECRET",
        "required": false,
        "autoGenType": "alphanumeric",
        "length": 32,
        "description": "سکرت هگز ۳۲ کاراکتری اختیاری پورت ۴۴۳ جهت ثبات دائمی لینک‌ها"
      },
      {
        "name": "EXTRA_HOSTS",
        "required": false,
        "autoGenType": "static",
        "defaultValue": "",
        "description": "دامنه‌های کمکی متصل به ورکر جهت تولید لینک‌های بیشتر (اختیاری)"
      }
    ],
    "features": [
      "پشتیبانی از پروتکل جدید WEB Proxy تلگرام با ترافیک وب HTTPS عادی",
      "پنل اختصاصی وب برای مشاهده و کپی لینک‌های اتصال و مشخصات سرور",
      "پشتیبانی از چندین پورت مختلف با سکرت‌های مجزا جهت دور زدن اختلالات",
      "دارای صفحه فروشگاه استتاری (Fake Shop) برای جلوگیری از شناسایی"
    ],
    "useCase": "استفاده از تلگرام بدون فیلترشکن با پروتکل WEB Proxy روی بستر پایدار کلادفلر.",
    "panelInfo": {
      "path": "/{ADMIN_KEY}",
      "defaultUser": "-",
      "defaultPass": "متغیر ADMIN_KEY"
    },
    "description": "پروکسی‌گوشا از پروتکل رسمی جدید WEB Proxy تلگرام استفاده می‌کند. ترافیک آن شبیه ترافیک معمولی وب است و در نتیجه ثبات فوق‌العاده‌ای دارد. با باز کردن آدرس پنل می‌توانید لینک‌های اتصال سریع را در تلگرام ادد کنید.",
    "category": "tgproxy",
    "platform": "worker"
  },
  {
    "id": "seydi_webproxy",
    "name": "Telegram WebProxy (Seydi) 🛰️",
    "summary": "سرور سبک WEB Proxy تلگرام سازگار کامل با پلن رایگان ورکر بدون وابستگی به دیتابیس.",
    "url": "https://raw.githubusercontent.com/mrjavadseydi/telegram-webproxy-worker/main/worker.js",
    "pathSuffix": "/{SECRET}",
    "kvBindings": [],
    "d1Bindings": [],
    "vars": [
      {
        "name": "SECRET",
        "required": true,
        "autoGenType": "alphanumeric",
        "length": 32,
        "description": "رمز عبور یا سکرت ۳۲ کاراکتری اتصال پروکسی تلگرام"
      }
    ],
    "features": [
      "پیاده‌سازی سبک پروتکل v1 رسمی tproxy-server تلگرام در لبه کلادفلر",
      "پنل وب اختصاصی در مسیر /{SECRET} برای کپی لینک‌های آماده t.me/webproxy",
      "اتصال مستقیم و پرسرعت به مراکز داده (DC) رسمی تلگرام",
      "سازگار با سکرت‌های ساده یا هگز ۳۲ رقمی با امنیت رمزنگاری SHA-256"
    ],
    "useCase": "اتصال سریع و مستقیم اپلیکیشن تلگرام به پروکسی WEB اختصاصی شما.",
    "panelInfo": {
      "path": "/{SECRET}",
      "defaultUser": "-",
      "defaultPass": "متغیر SECRET"
    },
    "description": "این ورکر سبک به طور اختصاصی برای میزبانی پروکسی وب تلگرام طراحی شده است. پس از استقرار، صفحه مشخصات و لینک آماده t.me در مسیر رمز شما نمایش داده می‌شود.",
    "category": "tgproxy",
    "platform": "worker"
  },
  {
    "id": "doh_4n0nymou3",
    "name": "DoH Proxy (4n0nymou3) 🌐",
    "summary": "پروکسی دی‌ان‌اس بر بستر HTTPS (DoH) برای رمزنگاری درخواست‌های DNS در شبکه.",
    "url": "https://raw.githubusercontent.com/4n0nymou3/cloudflare-doh-proxy/main/manual-worker/worker.js",
    "pathSuffix": "",
    "kvBindings": [],
    "vars": [],
    "features": [
      "پاسخ‌دهی به پرس‌وجوهای DNS از طریق پروتکل امن HTTPS",
      "رفع اختلالات ناشی از دستکاری و آلودگی DNS در شبکه",
      "استفاده از اندپوینت استاندارد /dns-query",
      "قابل تنظیم در مرورگرها، برنامه‌های فیلترشکن و اپ‌های اختصاصی DNS"
    ],
    "useCase": "رمزنگاری ترافیک DNS برای حل مشکل لود نشدن سایت‌ها؛ قابل استفاده در مرورگر، کلاینت‌های فیلترشکن و اپ‌های DNS.",
    "panelInfo": {
      "path": "/",
      "defaultUser": "-",
      "defaultPass": "-"
    },
    "description": "این ورکر به عنوان یک سرور DoH عمل می‌کند و درخواست‌های نام دامنه شما را رمزنگاری کرده و پاسخ معتبر را برمی‌گرداند تا از اختلال در DNS جلوگیری شود. در مرورگرها (کروم، فایرفاکس)، نرم‌افزارهای فیلترشکن (v2rayNG, Hiddify, Clash) و نرم‌افزارهای مخصوص DNS قابل استفاده است.",
    "category": "dns",
    "platform": "worker"
  },
  {
    "id": "doh_thegreatazizi",
    "name": "Secure DoH (TheGreatAzizi) 🔒",
    "summary": "سرور DoH ایمن با مکانیزم‌های جلوگیری از نشت درخواست‌ها و رمزنگاری ترافیک DNS.",
    "url": "https://raw.githubusercontent.com/TheGreatAzizi/Secure-DNS-over-HTTPS-Cloudflare-Worker/main/Worker.js",
    "pathSuffix": "",
    "kvBindings": [],
    "vars": [],
    "features": [
      "رمزنگاری درخواست‌های نام دامنه جهت جلوگیری از شنود ارائه‌دهنده اینترنت",
      "پاسخ‌دهی به درخواست‌های استاندارد DoH در مسیر /dns-query",
      "کاهش خطاهای اتصال ناشی از فیلترینگ بر پایه DNS",
      "قابل استفاده مستقیم در مرورگرها، برنامه‌های فیلترشکن و تنظیمات تلفن همراه"
    ],
    "useCase": "افزایش امنیت و حفظ حریم خصوصی در ارسال درخواست‌های DNS در مرورگرها، کلاینت‌های فیلترشکن و برنامه‌های تغییر DNS.",
    "panelInfo": {
      "path": "/",
      "defaultUser": "-",
      "defaultPass": "-"
    },
    "description": "یک سرویس DoH برای رمزنگاری درخواست‌های ترجمه دامنه که به جلوگیری از رهگیری و تغییر پاسخ‌های DNS کمک می‌کند. به راحتی در مرورگر، تنظیمات DNS اپ‌های وی‌پی‌ان و برنامه‌های اختصاصی دی‌ان‌اس ست می‌شود.",
    "category": "dns",
    "platform": "worker"
  },
  {
    "id": "doh_code3_dev",
    "name": "DoH Gateway (code3-dev) 🚦",
    "summary": "دروازه دی‌ان‌اس مبتنی بر HTTPS با هدایت درخواست‌ها به سرورهای بالادستی.",
    "url": "https://raw.githubusercontent.com/code3-dev/doh-proxy-worker/master/workers.js",
    "pathSuffix": "",
    "kvBindings": [],
    "vars": [],
    "features": [
      "هدایت درخواست‌های DNS به سرورهای بالادستی از بستر کلادفلر",
      "پشتیبانی از پروتکل استاندارد DoH با مسیر /dns-query",
      "کاهش تاخیر در پاسخ‌دهی به نام‌های دامنه",
      "قابل استفاده در انواع مرورگرها، نرم‌افزارهای پروکسی و اپ‌های موبایل"
    ],
    "useCase": "هدایت ایمن ترافیک DNS برای پایدارسازی دسترسی به خدمات وب در مرورگرها، برنامه‌های فیلترشکن و نرم‌افزارهای دی‌ان‌اس.",
    "panelInfo": {
      "path": "/",
      "defaultUser": "-",
      "defaultPass": "-"
    },
    "description": "این ورکر درخواست‌های DNS را از طریق پروتکل HTTPS دریافت کرده و به سرورهای معتبر بالادستی ارسال می‌کند تا پاسخی بدون دستکاری دریافت شود. در انواع مرورگرهای وب، کلاینت‌های فیلترشکن و نرم‌افزارهای DNS کار می‌کند.",
    "category": "dns",
    "platform": "worker"
  },
  {
    "id": "doh_seramo",
    "name": "DoH AntiFilter (seramo) 📡",
    "summary": "سرور DoH تنظیم‌شده برای عبور از محدودیت‌های دی‌ان‌اس روی انواع شبکه‌های اینترنت.",
    "url": "https://raw.githubusercontent.com/seramo/doh-proxy-worker/main/worker.js",
    "pathSuffix": "",
    "kvBindings": [],
    "vars": [],
    "features": [
      "تنظیم ساختار برای عبور از فیلترینگ و مسمومیت DNS روی انواع شبکه‌های اینترنت",
      "پاسخ‌دهی روی اندپوینت استاندارد /dns-query",
      "رفع خطاهای اتصال به سایت‌ها و بازی‌ها بدون نیاز به فیلترشکن",
      "سازگار با مرورگرها، نرم‌افزارهای فیلترشکن و اپلیکیشن‌های ویژه DNS"
    ],
    "useCase": "رفع اختلالات DNS روی انواع اینترنت‌های موبایل و خانگی؛ قابل استفاده در مرورگر، کلاینت‌های فیلترشکن و اپ‌های دی‌ان‌اس.",
    "panelInfo": {
      "path": "/",
      "defaultUser": "-",
      "defaultPass": "-"
    },
    "description": "ورکر DoH که به طور ویژه برای خنثی کردن اختلالات ایجادشده روی رکوردهای DNS تنظیم شده است تا دامنه‌ها به آدرس‌های صحیح هدایت شوند. قابل استفاده مستقیم در مرورگرها، بخش تنظیمات DNS کلاینت‌های فیلترشکن و منوی Private DNS تلفن همراه است.",
    "category": "dns",
    "platform": "worker"
  }
];

function resolvePathSuffix(preset, contextVars = {}) {
  if (!preset) return "";
  let s = preset.pathSuffix || "";
  if (!s) return "";
  const uuidVal = contextVars.UUID || contextVars.uuid || "";
  if (s.includes("{UUID}") && uuidVal) {
    s = s.replace("{UUID}", uuidVal);
  }
  if (s.includes("{uuid}") && uuidVal) {
    s = s.replace("{uuid}", uuidVal);
  }
  if (s.includes("{ADMIN_KEY}")) {
    const adminKey = contextVars.ADMIN_KEY || "";
    s = s.replace("{ADMIN_KEY}", adminKey);
  }
  if (s.includes("{SECRET}")) {
    const sec = contextVars.SECRET || "";
    s = s.replace("{SECRET}", sec);
  }
  if ((preset.id === "faceless-bot" || preset.id === "faceless_chat_bot") && contextVars && contextVars.WEBHOOK_SECRET) {
    return "/setup?secret=" + encodeURIComponent(contextVars.WEBHOOK_SECRET);
  }
  return s;
}



// Shipper Bot Embedded D1 Database Initialization SQL
const SHIPPER_SCHEMA_SQL = "-- ============================================================================\n-- JoftChin Cupid Bot - Database Schema (Cloudflare D1 / SQLite)\n-- ============================================================================\n\nCREATE TABLE IF NOT EXISTS groups (\n    chat_id INTEGER PRIMARY KEY,\n    title TEXT,\n    username TEXT,\n    is_forum BOOLEAN DEFAULT 0,\n    is_active BOOLEAN DEFAULT 1,\n    mode_override TEXT DEFAULT 'default',\n    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP\n);\n\nCREATE TABLE IF NOT EXISTS group_members (\n    chat_id INTEGER,\n    user_id INTEGER,\n    first_name TEXT,\n    username TEXT,\n    is_opted_out BOOLEAN DEFAULT 0,\n    last_active TIMESTAMP DEFAULT CURRENT_TIMESTAMP,\n    PRIMARY KEY (chat_id, user_id)\n);\n\nCREATE TABLE IF NOT EXISTS user_profiles (\n    user_id INTEGER PRIMARY KEY,\n    first_name TEXT,\n    username TEXT,\n    birth_year INTEGER,\n    birth_month INTEGER,\n    birth_day INTEGER,\n    birth_date_gregorian TEXT,\n    last_birthday_year INTEGER DEFAULT 0,\n    province TEXT,\n    city TEXT,\n    city_lat REAL,\n    city_lon REAL,\n    gender_identity TEXT,\n    target_genders TEXT,\n    relationship_goal TEXT,\n    relationship_structure TEXT,\n    relationship_status TEXT,\n    religion TEXT,\n    religion_importance TEXT,\n    max_distance_km INTEGER DEFAULT 500,\n    distance_importance TEXT,\n    age_min_diff INTEGER DEFAULT -5,\n    age_max_diff INTEGER DEFAULT 5,\n    bdsm_interest TEXT,\n    bdsm_roles TEXT,\n    is_global_opted_out BOOLEAN DEFAULT 0,\n    onboarding_step TEXT DEFAULT 'done',\n    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP\n);\n\nCREATE TABLE IF NOT EXISTS user_ship_blocks (\n    user_id INTEGER,\n    blocked_user_id INTEGER,\n    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,\n    PRIMARY KEY (user_id, blocked_user_id)\n);\n\nCREATE TABLE IF NOT EXISTS daily_couples (\n    id INTEGER PRIMARY KEY AUTOINCREMENT,\n    chat_id INTEGER,\n    topic_id INTEGER DEFAULT 0,\n    message_id INTEGER,\n    ship_date TEXT,\n    user1_id INTEGER,\n    user2_id INTEGER,\n    user3_id INTEGER DEFAULT NULL,\n    compatibility_score INTEGER,\n    reason TEXT,\n    reroll_count INTEGER DEFAULT 0,\n    community_recharge_used INTEGER DEFAULT 0,\n    celebration_sent INTEGER DEFAULT 0,\n    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP\n);\n\nCREATE TABLE IF NOT EXISTS couple_reactions (\n    chat_id INTEGER,\n    message_id INTEGER,\n    user_id INTEGER,\n    reaction_val INTEGER,\n    PRIMARY KEY (chat_id, message_id, user_id)\n);\n\nCREATE TABLE IF NOT EXISTS direct_ship_pool (\n    user_id INTEGER PRIMARY KEY,\n    is_active BOOLEAN DEFAULT 0,\n    share_username BOOLEAN DEFAULT 0,\n    shared_group_chat_id INTEGER DEFAULT NULL,\n    shared_group_link TEXT DEFAULT NULL,\n    last_matched_at TIMESTAMP DEFAULT NULL,\n    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP\n);\n\nCREATE TABLE IF NOT EXISTS group_directory (\n    chat_id INTEGER PRIMARY KEY,\n    title TEXT,\n    description TEXT,\n    invite_link TEXT,\n    member_count INTEGER DEFAULT 0,\n    is_public_listed BOOLEAN DEFAULT 0,\n    last_verified_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP\n);\n\nCREATE TABLE IF NOT EXISTS bot_settings (\n    key TEXT PRIMARY KEY,\n    value TEXT\n);\n\nCREATE TABLE IF NOT EXISTS iran_cities (\n    id INTEGER PRIMARY KEY AUTOINCREMENT,\n    province TEXT,\n    city TEXT,\n    lat REAL,\n    lon REAL\n);\n\n-- Indices for high performance queries\nCREATE INDEX IF NOT EXISTS idx_group_members_chat ON group_members(chat_id);\nCREATE INDEX IF NOT EXISTS idx_group_members_user ON group_members(user_id);\nCREATE INDEX IF NOT EXISTS idx_daily_couples_chat_date ON daily_couples(chat_id, ship_date);\nCREATE INDEX IF NOT EXISTS idx_daily_couples_chat_msg ON daily_couples(chat_id, message_id);\nCREATE UNIQUE INDEX IF NOT EXISTS idx_daily_couples_active_unique ON daily_couples(chat_id, topic_id, ship_date) WHERE reroll_count = 0;\nCREATE INDEX IF NOT EXISTS idx_iran_cities_prov_city ON iran_cities(province, city);\nCREATE INDEX IF NOT EXISTS idx_iran_cities_city ON iran_cities(city);\nCREATE INDEX IF NOT EXISTS idx_direct_pool_active ON direct_ship_pool(is_active, user_id);\nCREATE INDEX IF NOT EXISTS idx_user_ship_blocks_blocked ON user_ship_blocks(blocked_user_id);\n\n-- Default Settings\nINSERT OR IGNORE INTO bot_settings (key, value) VALUES ('mode', 'public'), ('owner_id', '0');\n";
const SHIPPER_CITIES_SQL = "-- Seeding 1460 Clean Iranian Cities with GPS Coordinates\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('مرکزی', 'اراک', 34.0949, 49.6981), ('مرکزی', 'کارچان', 34.0954, 49.7013), ('مرکزی', 'ساروق', 34.0954, 49.7013), ('مرکزی', 'داودآباد', 34.0954, 49.7013), ('مرکزی', 'آشتیان', 34.523, 50.0061), ('مرکزی', 'تفرش', 34.6931, 50.016), ('مرکزی', 'خمین', 33.6389, 50.08), ('مرکزی', 'قورچی باشی', 34.0954, 49.7013), ('مرکزی', 'دلیجان', 33.9905, 50.6838), ('مرکزی', 'نراق', 34.0954, 49.7013), ('مرکزی', 'ساوه', 35.0213, 50.3566), ('مرکزی', 'غرق آباد', 34.0954, 49.7013), ('مرکزی', 'نوبران', 34.0954, 49.7013), ('مرکزی', 'آوه', 34.0954, 49.7013), ('مرکزی', 'آستانه', 34.0954, 49.7013), ('مرکزی', 'شازند', 33.9313, 49.4063), ('مرکزی', 'مهاجران', 34.0954, 49.7013), ('مرکزی', 'هندودر', 34.0954, 49.7013), ('مرکزی', 'توره', 34.0954, 49.7013), ('مرکزی', 'شهباز', 34.0954, 49.7013), ('مرکزی', 'محلات', 33.9111, 50.4532), ('مرکزی', 'نیمور', 34.0954, 49.7013), ('گیلان', 'آستارا', 38.4308, 48.8699), ('گیلان', 'لوندویل', 37.2808, 49.5832), ('گیلان', 'کیاشهر', 37.2808, 49.5832), ('گیلان', 'آستانه اشرفیه', 37.2632, 49.9432), ('گیلان', 'بندرانزلی', 37.4732, 49.4579), ('گیلان', 'هشتپر (تالش)', 37.2808, 49.5832), ('گیلان', 'لیسار', 37.2808, 49.5832), ('گیلان', 'اسالم', 37.2808, 49.5832), ('گیلان', 'حویق', 37.2808, 49.5832), ('گیلان', 'چوبر', 37.2808, 49.5832), ('گیلان', 'پیربازار', 37.2808, 49.5832), ('گیلان', 'خشکبیجار', 37.2808, 49.5832), ('گیلان', 'کوچصفهان', 37.2808, 49.5832), ('گیلان', 'لشت نشاء', 37.2808, 49.5832), ('گیلان', 'رشت', 37.2761, 49.5886), ('گیلان', 'سنگر', 37.2808, 49.5832), ('گیلان', 'لولمان', 37.2808, 49.5832), ('گیلان', 'لوشان', 37.2808, 49.5832), ('گیلان', 'رودبار', 36.8211, 49.4264), ('گیلان', 'منجیل', 37.2808, 49.5832), ('گیلان', 'جیرنده', 37.2808, 49.5832), ('گیلان', 'رستم آباد', 37.2808, 49.5832), ('گیلان', 'توتکابن', 37.2808, 49.5832), ('گیلان', 'بره سر', 37.2808, 49.5832), ('گیلان', 'چابکسر', 37.2808, 49.5832), ('گیلان', 'رحیم آباد', 37.2808, 49.5832), ('گیلان', 'رودسر', 37.137, 50.2917), ('گیلان', 'کلاچای', 37.2808, 49.5832);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('گیلان', 'واجارگاه', 37.2808, 49.5832), ('گیلان', 'طاهرگوراب', 37.2808, 49.5832), ('گیلان', 'ضیابر', 37.2808, 49.5832), ('گیلان', 'صومعه سرا', 37.3013, 49.315), ('گیلان', 'مرجقل', 37.2808, 49.5832), ('گیلان', 'گوراب زرمیخ', 37.2808, 49.5832), ('گیلان', 'فومن', 37.224, 49.3125), ('گیلان', 'ماسوله', 37.2808, 49.5832), ('گیلان', 'ماکلوان', 37.2808, 49.5832), ('مازندران', 'رینه', 36.5659, 53.0586), ('مازندران', 'آمل', 36.4696, 52.3507), ('مازندران', 'گزنک', 36.5659, 53.0586), ('مازندران', 'دابودشت', 36.5659, 53.0586), ('مازندران', 'امامزاده عبدالله', 36.5659, 53.0586), ('مازندران', 'بابکان', 36.5659, 53.0586), ('مازندران', 'امیرکلا', 36.5659, 53.0586), ('مازندران', 'بابل', 36.551, 52.6786), ('مازندران', 'خوش رودپی', 36.5659, 53.0586), ('مازندران', 'گلوگاه', 36.7273, 53.8089), ('مازندران', 'مرزیکلا', 36.5659, 53.0586), ('مازندران', 'زرگر', 36.5659, 53.0586), ('مازندران', 'گتاب', 36.5659, 53.0586), ('مازندران', 'بهشهر', 36.6923, 53.5526), ('مازندران', 'رستمکلا', 36.5659, 53.0586), ('مازندران', 'خلیل شهر', 36.5659, 53.0586), ('مازندران', 'شیرود', 36.5659, 53.0586), ('مازندران', 'تنکابن', 36.8163, 50.8738), ('مازندران', 'خرم آباد', 33.4878, 48.3558), ('مازندران', 'نشتارود', 36.5659, 53.0586), ('مازندران', 'دالخانی', 36.5659, 53.0586), ('مازندران', 'رامسر', 36.918, 50.648), ('مازندران', 'کتالم و سادات شهر', 36.5659, 53.0586), ('مازندران', 'اکند', 36.5659, 53.0586), ('مازندران', 'ساری', 36.5633, 53.0601), ('مازندران', 'کیاسر', 36.5659, 53.0586), ('مازندران', 'فریم', 36.5659, 53.0586), ('مازندران', 'پایین هولار', 36.5659, 53.0586), ('مازندران', 'فرح آباد', 36.5659, 53.0586), ('مازندران', 'آلاشت', 36.5659, 53.0586), ('مازندران', 'پل سفید', 36.5659, 53.0586), ('مازندران', 'زیرآب', 36.5659, 53.0586), ('آذربایجان شرقی', 'اهر', 38.4774, 47.0699), ('آذربایجان شرقی', 'اسفهلان', 38.08, 46.2919), ('آذربایجان شرقی', 'لاهیجان', 37.2042, 50.0092), ('آذربایجان شرقی', 'خسروشاه', 38.08, 46.2919), ('آذربایجان شرقی', 'باسمنج', 38.08, 46.2919), ('آذربایجان شرقی', 'تبریز', 38.08, 46.2919), ('آذربایجان شرقی', 'سردرود', 38.08, 46.2919), ('آذربایجان شرقی', 'مهربان', 38.08, 46.2919), ('آذربایجان شرقی', 'سراب', 37.9408, 47.5367);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('آذربایجان شرقی', 'شربیان', 38.08, 46.2919), ('آذربایجان شرقی', 'دوزدوزان', 38.08, 46.2919), ('آذربایجان شرقی', 'مراغه', 37.3921, 46.2391), ('آذربایجان شرقی', 'خداجو(خراجو)', 38.08, 46.2919), ('آذربایجان شرقی', 'دیزج حسین بیگ', 38.08, 46.2919), ('آذربایجان شرقی', 'زنوز', 38.08, 46.2919), ('آذربایجان شرقی', 'مرند', 38.4329, 45.7749), ('آذربایجان شرقی', 'کشکسرای', 38.08, 46.2919), ('آذربایجان شرقی', 'یامچی', 38.08, 46.2919), ('آذربایجان شرقی', 'بناب مرند', 38.08, 46.2919), ('آذربایجان غربی', 'ارومیه', 37.5527, 45.0761), ('آذربایجان غربی', 'قوشچی', 37.5528, 45.0761), ('آذربایجان غربی', 'نوشین', 37.5528, 45.0761), ('آذربایجان غربی', 'سیلوانه', 37.5528, 45.0761), ('آذربایجان غربی', 'سرو', 37.5528, 45.0761), ('آذربایجان غربی', 'پیرانشهر', 36.701, 45.1413), ('آذربایجان غربی', 'لاجان', 37.5528, 45.0761), ('آذربایجان غربی', 'خوی', 38.5503, 44.9521), ('آذربایجان غربی', 'فیرورق', 37.5528, 45.0761), ('آذربایجان غربی', 'دیزج دیز', 37.5528, 45.0761), ('آذربایجان غربی', 'قطور', 37.5528, 45.0761), ('آذربایجان غربی', 'ایواوغلی', 37.5528, 45.0761), ('آذربایجان غربی', 'زرآباد', 25.5826, 59.3616), ('آذربایجان غربی', 'سردشت', 36.1552, 45.4788), ('آذربایجان غربی', 'ربط', 37.5528, 45.0761), ('آذربایجان غربی', 'نلاس', 37.5528, 45.0761), ('آذربایجان غربی', 'تازه شهر', 37.5528, 45.0761), ('آذربایجان غربی', 'سلماس', 38.1973, 44.7653), ('آذربایجان غربی', 'ماکو', 39.2899, 44.4603), ('آذربایجان غربی', 'بازرگان', 37.5528, 45.0761), ('آذربایجان غربی', 'مهاباد', 36.7631, 45.7222), ('آذربایجان غربی', 'خلیفان', 37.5528, 45.0761), ('آذربایجان غربی', 'گوگ تپه', 37.5528, 45.0761), ('آذربایجان غربی', 'بکتاش', 37.5528, 45.0761), ('آذربایجان غربی', 'میاندوآب', 36.9667, 46.1096), ('آذربایجان غربی', 'محمدیار', 37.5528, 45.0761), ('آذربایجان غربی', 'نقده', 36.9553, 45.388), ('کرمانشاه', 'اسلام آبادغرب', 34.1089, 46.5299), ('کرمانشاه', 'حمیل', 34.3142, 47.065), ('کرمانشاه', 'کرمانشاه', 34.3142, 47.065), ('کرمانشاه', 'رباط', 34.3142, 47.065), ('کرمانشاه', 'هلشی', 34.3142, 47.065), ('کرمانشاه', 'کوزران', 34.3142, 47.065), ('کرمانشاه', 'قلعه', 34.3142, 47.065), ('کرمانشاه', 'پاوه', 35.0434, 46.3565), ('کرمانشاه', 'نودشه', 34.3142, 47.065), ('کرمانشاه', 'نوسود', 34.3142, 47.065), ('کرمانشاه', 'باینگان', 34.3142, 47.065), ('کرمانشاه', 'بانوره', 34.3142, 47.065), ('کرمانشاه', 'سرپل ذهاب', 34.4611, 45.8626);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('کرمانشاه', 'سنقر', 34.7819, 47.5994), ('کرمانشاه', 'سطر', 34.3142, 47.065), ('کرمانشاه', 'قصرشیرین', 34.5156, 45.5791), ('کرمانشاه', 'سومار', 34.3142, 47.065), ('کرمانشاه', 'کنگاور', 34.5043, 47.9653), ('کرمانشاه', 'گودین', 34.3142, 47.065), ('کرمانشاه', 'گیلانغرب', 34.1421, 45.9203), ('کرمانشاه', 'سرمست', 34.3142, 47.065), ('کرمانشاه', 'جوانرود', 34.8067, 46.4913), ('کرمانشاه', 'شروینه', 34.3142, 47.065), ('خوزستان', 'اروندکنار', 31.3183, 48.6706), ('خوزستان', 'آبادان', 30.3392, 48.3043), ('خوزستان', 'چویبده', 31.3183, 48.6706), ('خوزستان', 'اندیمشک', 32.4615, 48.3537), ('خوزستان', 'حسینیه', 31.3183, 48.6706), ('خوزستان', 'آزادی', 31.3183, 48.6706), ('خوزستان', 'چم گلک', 31.3183, 48.6706), ('خوزستان', 'بیدروبه', 31.3183, 48.6706), ('خوزستان', 'اهواز', 31.319, 48.6842), ('خوزستان', 'الهایی', 31.3183, 48.6706), ('خوزستان', 'ایذه', 31.8303, 49.8676), ('خوزستان', 'بندر امام خمینی', 31.3183, 48.6706), ('خوزستان', 'بندر ماهشهر', 30.5566, 49.1885), ('خوزستان', 'چمران', 31.3183, 48.6706), ('خوزستان', 'بهبهان', 30.5959, 50.2417), ('خوزستان', 'سردشت', 36.1552, 45.4788), ('خوزستان', 'منصوریه', 31.3183, 48.6706), ('خوزستان', 'تشان', 31.3183, 48.6706), ('خوزستان', 'خرمشهر', 30.4408, 48.1843), ('خوزستان', 'مینوشهر', 31.3183, 48.6706), ('خوزستان', 'مقاومت', 31.3183, 48.6706), ('خوزستان', 'دزفول', 32.3811, 48.4058), ('خوزستان', 'حمزه', 31.3183, 48.6706), ('خوزستان', 'شمس آباد', 31.3183, 48.6706), ('خوزستان', 'سالند', 31.3183, 48.6706), ('خوزستان', 'شهر امام', 31.3183, 48.6706), ('خوزستان', 'صفی آباد', 31.3183, 48.6706), ('خوزستان', 'میانرود', 31.3183, 48.6706), ('خوزستان', 'چغامیش', 31.3183, 48.6706), ('خوزستان', 'سیاه منصور', 31.3183, 48.6706), ('خوزستان', 'شهیون', 31.3183, 48.6706), ('خوزستان', 'منتظران', 31.3183, 48.6706), ('خوزستان', 'جندی شاپور', 31.3183, 48.6706), ('خوزستان', 'بستان', 31.3183, 48.6706), ('خوزستان', 'سوسنگرد', 31.3183, 48.6706), ('خوزستان', 'کوت سیدنعیم', 31.3183, 48.6706), ('خوزستان', 'ابوحمیظه', 31.3183, 48.6706), ('فارس', 'آباده', 31.1608, 52.6506), ('فارس', 'صغاد', 29.5918, 52.5837), ('فارس', 'بهمن', 29.5918, 52.5837);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('فارس', 'ایزدخواست', 29.5918, 52.5837), ('فارس', 'سورمق', 29.5918, 52.5837), ('فارس', 'استهبان', 29.1266, 54.0421), ('فارس', 'رونیز', 29.5918, 52.5837), ('فارس', 'ایج', 29.5918, 52.5837), ('فارس', 'اقلید', 30.8988, 52.697), ('فارس', 'دژکرد', 29.5918, 52.5837), ('فارس', 'حسن آباد', 29.5918, 52.5837), ('فارس', 'سده', 29.5918, 52.5837), ('فارس', 'جهرم', 28.5, 53.5605), ('فارس', 'قطب آباد', 29.5918, 52.5837), ('فارس', 'دوزه', 29.5918, 52.5837), ('فارس', 'پاسخن', 29.5918, 52.5837), ('فارس', 'داراب', 28.7517, 54.5406), ('فارس', 'فدامی', 29.5918, 52.5837), ('فارس', 'دو برجی', 29.5918, 52.5837), ('فارس', 'جنت شهر', 29.5918, 52.5837), ('فارس', 'رستاق', 29.5918, 52.5837), ('فارس', 'اردکان', 32.31, 54.0175), ('فارس', 'هماشهر', 29.5918, 52.5837), ('فارس', 'شیراز', 29.5918, 52.5837), ('فارس', 'شهر صدرا', 29.5918, 52.5837), ('فارس', 'خانه زنیان', 29.5918, 52.5837), ('فارس', 'داریان', 29.5918, 52.5837), ('فارس', 'فسا', 28.9383, 53.6482), ('فارس', 'زاهدشهر', 29.5918, 52.5837), ('فارس', 'ششده', 29.5918, 52.5837), ('فارس', 'نوبندگان', 29.5918, 52.5837), ('فارس', 'قره بلاغ', 29.5918, 52.5837), ('فارس', 'میانشهر', 29.5918, 52.5837), ('فارس', 'فیروزآباد', 28.8446, 52.5715), ('فارس', 'میمند', 29.5918, 52.5837), ('کرمان', 'کشکوییه', 30.2839, 57.0834), ('کرمان', 'بافت', 29.2331, 56.6022), ('کرمان', 'بزنجان', 30.2839, 57.0834), ('کرمان', 'دهبکری', 30.2839, 57.0834), ('کرمان', 'بم', 29.106, 58.357), ('کرمان', 'بروات', 30.2839, 57.0834), ('کرمان', 'جیرفت', 28.6781, 57.7406), ('کرمان', 'جبالبارز', 30.2839, 57.0834), ('کرمان', 'درب بهشت', 30.2839, 57.0834), ('کرمان', 'بلوک', 30.2839, 57.0834), ('کرمان', 'علی آباد', 30.2839, 57.0834), ('کرمان', 'رفسنجان', 30.4067, 55.9939), ('کرمان', 'صفاییه', 30.2839, 57.0834), ('کرمان', 'مس سرچشمه', 30.2839, 57.0834), ('کرمان', 'بهرمان', 30.2839, 57.0834), ('کرمان', 'جوادیه الهیه', 30.2839, 57.0834), ('کرمان', 'زرند', 30.8127, 56.564), ('کرمان', 'خانوک', 30.2839, 57.0834);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('کرمان', 'ریحان', 30.2839, 57.0834), ('کرمان', 'یزدان شهر', 30.2839, 57.0834), ('کرمان', 'سیریز', 30.2839, 57.0834), ('کرمان', 'سیرجان', 29.4514, 55.6809), ('کرمان', 'زیدآباد', 30.2839, 57.0834), ('کرمان', 'نجف شهر', 30.2839, 57.0834), ('کرمان', 'پاریز', 30.2839, 57.0834), ('کرمان', 'هماشهر', 30.2839, 57.0834), ('کرمان', 'خواجو شهر', 30.2839, 57.0834), ('کرمان', 'بلورد', 30.2839, 57.0834), ('کرمان', 'شهربابک', 30.1165, 55.1186), ('کرمان', 'خورسند', 30.2839, 57.0834), ('کرمان', 'جوزم', 30.2839, 57.0834), ('کرمان', 'خاتون آباد', 30.2839, 57.0834), ('کرمان', 'دهج', 30.2839, 57.0834), ('کرمان', 'راین', 30.2839, 57.0834), ('کرمان', 'شهداد', 30.2839, 57.0834), ('کرمان', 'گلباف', 30.2839, 57.0834), ('کرمان', 'جوپار', 30.2839, 57.0834), ('کرمان', 'ماهان', 30.2839, 57.0834), ('کرمان', 'چترود', 30.2839, 57.0834), ('کرمان', 'کرمان', 30.2832, 57.0788), ('کرمان', 'باغین', 30.2839, 57.0834), ('کرمان', 'محی آباد', 30.2839, 57.0834), ('کرمان', 'زنگی آباد', 30.2839, 57.0834), ('کرمان', 'کاظم آباد', 30.2839, 57.0834), ('کرمان', 'اختیارآباد', 30.2839, 57.0834), ('کرمان', 'اندوهجرد', 30.2839, 57.0834), ('کرمان', 'چاه مرید', 30.2839, 57.0834), ('کرمان', 'کهنوج', 27.9403, 57.6998), ('کرمان', 'ده کهان', 30.2839, 57.0834), ('خراسان رضوی', 'تایباد', 34.74, 60.7756), ('خراسان رضوی', 'کاریز', 36.2972, 59.6067), ('خراسان رضوی', 'مشهد ریزه', 36.2972, 59.6067), ('خراسان رضوی', 'نسر', 36.2972, 59.6067), ('خراسان رضوی', 'تربت حیدریه', 35.274, 59.2195), ('خراسان رضوی', 'کدکن', 36.2972, 59.6067), ('خراسان رضوی', 'بایک', 36.2972, 59.6067), ('خراسان رضوی', 'رباط سنگ', 36.2972, 59.6067), ('خراسان رضوی', 'تربت جام', 35.244, 60.6225), ('خراسان رضوی', 'احمدآباد صولت', 36.2972, 59.6067), ('خراسان رضوی', 'نصرآباد', 36.2972, 59.6067), ('خراسان رضوی', 'نیل شهر', 36.2972, 59.6067), ('خراسان رضوی', 'سمیع آباد', 36.2972, 59.6067), ('خراسان رضوی', 'لطف آباد', 36.2972, 59.6067), ('خراسان رضوی', 'درگز', 37.4445, 59.1081), ('خراسان رضوی', 'نوخندان', 36.2972, 59.6067), ('خراسان رضوی', 'چاپشلو', 36.2972, 59.6067), ('خراسان رضوی', 'سبزوار', 36.2126, 57.6819), ('خراسان رضوی', 'روداب', 36.2972, 59.6067);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('اصفهان', 'اردستان', 33.3794, 52.3698), ('اصفهان', 'زواره', 32.6546, 51.668), ('اصفهان', 'مهاباد', 36.7631, 45.7222), ('اصفهان', 'اصفهان', 32.6525, 51.6746), ('اصفهان', 'قهجاورستان', 32.6546, 51.668), ('اصفهان', 'بهارستان', 35.5183, 51.1819), ('اصفهان', 'زیار', 32.6546, 51.668), ('اصفهان', 'خمینی شهر', 32.6856, 51.5361), ('اصفهان', 'درچه', 32.6546, 51.668), ('اصفهان', 'کوشک', 32.6546, 51.668), ('اصفهان', 'اصغرآباد', 32.6546, 51.668), ('اصفهان', 'ویست', 32.6546, 51.668), ('اصفهان', 'خوانسار', 33.2205, 50.315), ('اصفهان', 'سمیرم', 31.4167, 51.5667), ('اصفهان', 'حنا', 32.6546, 51.668), ('اصفهان', 'ونک', 32.6546, 51.668), ('اصفهان', 'کمه', 32.6546, 51.668), ('اصفهان', 'بیده', 32.6546, 51.668), ('اصفهان', 'فتح آباد', 32.6546, 51.668), ('اصفهان', 'داران', 32.6546, 51.668), ('اصفهان', 'دامنه', 32.6546, 51.668), ('اصفهان', 'فریدونشهر', 32.9419, 50.1199), ('اصفهان', 'برف انبار', 32.6546, 51.668), ('اصفهان', 'طاد', 32.6546, 51.668), ('اصفهان', 'بوستان زر', 32.6546, 51.668), ('اصفهان', 'فلاورجان', 32.5553, 51.5097), ('اصفهان', 'کلیشاد و سودرجان', 32.6546, 51.668), ('اصفهان', 'قهدریجان', 32.6546, 51.668), ('اصفهان', 'پیربکران', 32.6546, 51.668), ('اصفهان', 'ابریشم', 32.6546, 51.668), ('اصفهان', 'بهاران شهر', 32.6546, 51.668), ('اصفهان', 'اشترجان', 32.6546, 51.668), ('اصفهان', 'زازران', 32.6546, 51.668), ('اصفهان', 'مینادشت', 32.6546, 51.668), ('اصفهان', 'شهرضا', 32.0088, 51.8641), ('اصفهان', 'منظریه', 32.6546, 51.668), ('سیستان و بلوچستان', 'ایرانشهر', 27.2024, 60.6848), ('سیستان و بلوچستان', 'بزمان', 29.4963, 60.8629), ('سیستان و بلوچستان', 'چاه بهار', 25.2919, 60.643), ('سیستان و بلوچستان', 'پلان', 29.4963, 60.8629), ('سیستان و بلوچستان', 'خاش', 28.2211, 61.2158), ('سیستان و بلوچستان', 'ده رییس', 29.4963, 60.8629), ('سیستان و بلوچستان', 'اسماعیل آباد', 29.4963, 60.8629), ('سیستان و بلوچستان', 'زابل', 31.0306, 61.4949), ('سیستان و بلوچستان', 'بنجار', 29.4963, 60.8629), ('سیستان و بلوچستان', 'زاهدان', 29.4963, 60.8629), ('سیستان و بلوچستان', 'نصرت آباد', 29.4963, 60.8629), ('سیستان و بلوچستان', 'سرجنگل', 29.4963, 60.8629), ('سیستان و بلوچستان', 'اسفندک', 29.4963, 60.8629), ('سیستان و بلوچستان', 'سراوان', 27.3709, 62.331);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('سیستان و بلوچستان', 'محمدی', 29.4963, 60.8629), ('سیستان و بلوچستان', 'گشت', 29.4963, 60.8629), ('سیستان و بلوچستان', 'سیرکان', 29.4963, 60.8629), ('سیستان و بلوچستان', 'چانف', 29.4963, 60.8629), ('سیستان و بلوچستان', 'نیک شهر', 26.2258, 60.2143), ('سیستان و بلوچستان', 'بنت', 29.4963, 60.8629), ('سیستان و بلوچستان', 'راسک', 26.2368, 61.399), ('سیستان و بلوچستان', 'پیشین', 29.4963, 60.8629), ('سیستان و بلوچستان', 'پارود', 29.4963, 60.8629), ('سیستان و بلوچستان', 'کنارک', 25.3604, 60.3995), ('کردستان', 'بانه', 35.9975, 45.8853), ('کردستان', 'آرمرده', 35.3144, 46.9988), ('کردستان', 'کانی سور', 35.3144, 46.9988), ('کردستان', 'بویین سفلی', 35.3144, 46.9988), ('کردستان', 'بیجار', 35.8668, 47.6051), ('کردستان', 'یاسوکند', 35.3144, 46.9988), ('کردستان', 'بابارشانی', 35.3144, 46.9988), ('کردستان', 'توپ آغاج', 35.3144, 46.9988), ('کردستان', 'پیرتاج', 35.3144, 46.9988), ('کردستان', 'سقز', 36.2499, 46.2735), ('کردستان', 'صاحب', 35.3144, 46.9988), ('کردستان', 'سنته', 35.3144, 46.9988), ('کردستان', 'سنندج', 35.315, 46.9988), ('کردستان', 'شویشه', 35.3144, 46.9988), ('کردستان', 'حسین آباد', 35.3144, 46.9988), ('کردستان', 'مالوجه', 35.3144, 46.9988), ('کردستان', 'سریش آباد', 35.3144, 46.9988), ('کردستان', 'قروه', 35.1664, 47.8056), ('کردستان', 'دلبران', 35.3144, 46.9988), ('کردستان', 'دزج', 35.3144, 46.9988), ('کردستان', 'مریوان', 35.5183, 46.183), ('کردستان', 'کانی دینار', 35.3144, 46.9988), ('کردستان', 'چناره', 35.3144, 46.9988), ('کردستان', 'برده رشه', 35.3144, 46.9988), ('کردستان', 'دیواندره', 35.9139, 47.0239), ('کردستان', 'زرینه', 35.3144, 46.9988), ('کردستان', 'هزارکانیان', 35.3144, 46.9988), ('کردستان', 'کامیاران', 34.7953, 46.9368), ('کردستان', 'موچش', 35.3144, 46.9988), ('کردستان', 'سروآباد', 35.3126, 46.3669), ('کردستان', 'اورامان تخت', 35.3144, 46.9988), ('همدان', 'تویسرکان', 34.551, 48.4435), ('همدان', 'سرکان', 34.7989, 48.515), ('همدان', 'فرسفج', 34.7989, 48.515), ('همدان', 'علی آباددمق', 34.7989, 48.515), ('همدان', 'سامن', 34.7989, 48.515), ('همدان', 'ملایر', 34.3016, 48.8217), ('همدان', 'ازندریان', 34.7989, 48.515), ('همدان', 'جوکار', 34.7989, 48.515), ('همدان', 'زنگنه', 34.7989, 48.515);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('همدان', 'اسلام شهر آق گل', 34.7989, 48.515), ('همدان', 'نهاوند', 34.1909, 48.3745), ('همدان', 'فیروزان', 34.7989, 48.515), ('همدان', 'برزول', 34.7989, 48.515), ('همدان', 'گیان', 34.7989, 48.515), ('همدان', 'مریانج', 34.7989, 48.515), ('همدان', 'همدان', 34.7992, 48.5146), ('همدان', 'جورقان', 34.7989, 48.515), ('همدان', 'قهاوند', 34.7989, 48.515), ('همدان', 'کبودرآهنگ', 35.2092, 48.7234), ('همدان', 'گل تپه', 34.7989, 48.515), ('همدان', 'شیرین سو', 34.7989, 48.515), ('همدان', 'اسدآباد', 34.7824, 48.1201), ('همدان', 'آجین', 34.7989, 48.515), ('همدان', 'پالیز', 34.7989, 48.515), ('همدان', 'بهار', 34.9072, 48.4414), ('همدان', 'لالجین', 34.7989, 48.515), ('همدان', 'صالح آباد', 36.1896, 57.6978), ('همدان', 'مهاجران', 34.7989, 48.515), ('همدان', 'رزن', 35.3862, 49.0334), ('همدان', 'دمق', 34.7989, 48.515), ('همدان', 'فامنین', 35.1159, 48.9734), ('چهارمحال و بختیاری', 'بلداجی', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'بروجن', 31.9652, 51.2873), ('چهارمحال و بختیاری', 'فرادبنه', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'گندمان', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'سفیددشت', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'نقنه', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'شهرکرد', 32.3261, 50.8572), ('چهارمحال و بختیاری', 'هفشجان', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'سورشجان', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'کیان', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'طاقانک', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'نافچ', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'سودجان', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'هارونی', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'جونقان', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'فارسان', 32.2569, 50.5609), ('چهارمحال و بختیاری', 'بآباحیدر', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'پردنجان', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'گوجان', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'چلیچه', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'فیل آباد', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'لردگان', 31.5134, 50.8267), ('چهارمحال و بختیاری', 'منج', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'سردشت', 36.1552, 45.4788), ('چهارمحال و بختیاری', 'اردل', 31.9997, 50.6623), ('چهارمحال و بختیاری', 'کاج', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'دشتک', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'سرخون', 32.3256, 50.8644);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('چهارمحال و بختیاری', 'چلگرد', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'صمصامی', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'بازفت', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'شلمزار', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'ناغان', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'گهرو', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'دستنا', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'سامان', 32.4501, 50.9109), ('چهارمحال و بختیاری', 'هوره', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'بن', 32.5404, 50.7452), ('چهارمحال و بختیاری', 'وردنجان', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'یان چشمه', 32.3256, 50.8644), ('لرستان', 'تیتکان بزنوید', 33.4878, 48.3558), ('لرستان', 'الیگودرز', 33.404, 49.6918), ('لرستان', 'شول آباد', 33.4878, 48.3558), ('لرستان', 'چمن سلطان', 33.4878, 48.3558), ('لرستان', 'شاهپوراباد', 33.4878, 48.3558), ('لرستان', 'اشترینان', 33.4878, 48.3558), ('لرستان', 'بروجرد', 33.8973, 48.7516), ('لرستان', 'ونایی', 33.4878, 48.3558), ('لرستان', 'خرم آباد', 33.4878, 48.3558), ('لرستان', 'زاغه', 33.4878, 48.3558), ('لرستان', 'سپیددشت', 33.4878, 48.3558), ('لرستان', 'بیران شهر', 33.4878, 48.3558), ('لرستان', 'نورآباد', 33.4878, 48.3558), ('لرستان', 'هفت چشمه', 33.4878, 48.3558), ('لرستان', 'برخوردار', 33.4878, 48.3558), ('لرستان', 'دورود', 33.4922, 49.0616), ('لرستان', 'چالانچولان', 33.4878, 48.3558), ('لرستان', 'کوهدشت', 33.5333, 47.61), ('لرستان', 'گراب', 33.4878, 48.3558), ('لرستان', 'کوهنانی', 33.4878, 48.3558), ('لرستان', 'درب گنبد', 33.4878, 48.3558), ('لرستان', 'ازنا', 33.4564, 49.4565), ('لرستان', 'مومن آباد', 33.4878, 48.3558), ('لرستان', 'پلدختر', 33.1525, 47.7101), ('لرستان', 'سراب حمام', 33.4878, 48.3558), ('لرستان', 'الشتر', 33.4878, 48.3558), ('لرستان', 'فیروزآباد', 28.8446, 52.5715), ('ایلام', 'ایلام', 33.6374, 46.4227), ('ایلام', 'جعفراباد', 33.6374, 46.4227), ('ایلام', 'دره شهر', 33.1445, 47.3799), ('ایلام', 'ماژین', 33.6374, 46.4227), ('ایلام', 'دشت عباس', 33.6374, 46.4227), ('ایلام', 'میمه', 33.6374, 46.4227), ('ایلام', 'دهلران', 32.6941, 47.2679), ('ایلام', 'موسیان', 33.6374, 46.4227), ('ایلام', 'پهله', 33.6374, 46.4227), ('ایلام', 'سرابله', 33.6374, 46.4227), ('ایلام', 'آسمان آباد', 33.6374, 46.4227);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('ایلام', 'شباب', 33.6374, 46.4227), ('ایلام', 'بلاوه', 33.6374, 46.4227), ('ایلام', 'صالح آباد', 36.1896, 57.6978), ('ایلام', 'مهران', 33.1222, 46.1646), ('ایلام', 'آبدانان', 32.9926, 47.4198), ('ایلام', 'سراب باغ', 33.6374, 46.4227), ('ایلام', 'مورموری', 33.6374, 46.4227), ('ایلام', 'ایوان', 33.8272, 46.3097), ('ایلام', 'زرنه', 33.6374, 46.4227), ('ایلام', 'ارکواز', 33.6374, 46.4227), ('ایلام', 'دلگشا', 33.6374, 46.4227), ('ایلام', 'مهر', 27.5521, 52.8816), ('ایلام', 'لومار', 33.6374, 46.4227), ('کهگیلویه و بویراحمد', 'سپیدار', 30.6683, 51.5878), ('کهگیلویه و بویراحمد', 'یاسوج', 30.6683, 51.5878), ('کهگیلویه و بویراحمد', 'چیتاب', 30.6683, 51.5878), ('کهگیلویه و بویراحمد', 'گراب سفلی', 30.6683, 51.5878), ('کهگیلویه و بویراحمد', 'دهدشت', 30.6683, 51.5878), ('کهگیلویه و بویراحمد', 'سوق', 30.6683, 51.5878), ('کهگیلویه و بویراحمد', 'قلعه رییسی', 30.6683, 51.5878), ('کهگیلویه و بویراحمد', 'دیشموک', 30.6683, 51.5878), ('کهگیلویه و بویراحمد', 'دوگنبدان', 30.6683, 51.5878), ('کهگیلویه و بویراحمد', 'سی سخت', 30.6683, 51.5878), ('کهگیلویه و بویراحمد', 'پاتاوه', 30.6683, 51.5878), ('کهگیلویه و بویراحمد', 'قلعه ممبی', 30.6683, 51.5878), ('کهگیلویه و بویراحمد', 'سرآسیاب یوسفی', 30.6683, 51.5878), ('کهگیلویه و بویراحمد', 'لیکک', 30.6683, 51.5878), ('کهگیلویه و بویراحمد', 'چرام', 30.7556, 50.7452), ('کهگیلویه و بویراحمد', 'سرفاریاب', 30.6683, 51.5878), ('کهگیلویه و بویراحمد', 'باشت', 30.361, 51.1574), ('کهگیلویه و بویراحمد', 'بوستان', 30.6683, 51.5878), ('کهگیلویه و بویراحمد', 'لنده', 30.9822, 50.4206), ('کهگیلویه و بویراحمد', 'مارگون', 30.9924, 51.0825), ('بوشهر', 'خارک', 28.9234, 50.8203), ('بوشهر', 'بوشهر', 28.9689, 50.8366), ('بوشهر', 'چغادک', 28.9234, 50.8203), ('بوشهر', 'عالی شهر', 28.9234, 50.8203), ('بوشهر', 'اهرم', 28.9234, 50.8203), ('بوشهر', 'دلوار', 28.9234, 50.8203), ('بوشهر', 'آباد', 28.9234, 50.8203), ('بوشهر', 'سعد آباد', 28.9234, 50.8203), ('بوشهر', 'برازجان', 28.9234, 50.8203), ('بوشهر', 'شبانکاره', 28.9234, 50.8203), ('بوشهر', 'آب پخش', 28.9234, 50.8203), ('بوشهر', 'دالکی', 28.9234, 50.8203), ('بوشهر', 'وحدتیه', 28.9234, 50.8203), ('بوشهر', 'تنگ ارم', 28.9234, 50.8203), ('بوشهر', 'کلمه', 28.9234, 50.8203), ('بوشهر', 'بوشکان', 28.9234, 50.8203), ('بوشهر', 'خورموج', 28.9234, 50.8203);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('بوشهر', 'شنبه', 28.9234, 50.8203), ('بوشهر', 'کاکی', 28.9234, 50.8203), ('بوشهر', 'بادوله', 28.9234, 50.8203), ('بوشهر', 'بندردیر', 28.9234, 50.8203), ('بوشهر', 'بردخون', 28.9234, 50.8203), ('بوشهر', 'آبدان', 28.9234, 50.8203), ('بوشهر', 'بردستان', 28.9234, 50.8203), ('بوشهر', 'دوراهک', 28.9234, 50.8203), ('بوشهر', 'شیرینو', 28.9234, 50.8203), ('بوشهر', 'بندرکنگان', 28.9234, 50.8203), ('بوشهر', 'بنک', 28.9234, 50.8203), ('بوشهر', 'سیراف', 28.9234, 50.8203), ('بوشهر', 'بندرریگ', 28.9234, 50.8203), ('بوشهر', 'بندرگناوه', 28.9234, 50.8203), ('بوشهر', 'بندردیلم', 28.9234, 50.8203), ('بوشهر', 'امام حسن', 28.9234, 50.8203), ('بوشهر', 'انارستان', 28.9234, 50.8203), ('بوشهر', 'جم', 27.8298, 52.3252), ('بوشهر', 'ریز', 28.9234, 50.8203), ('بوشهر', 'بهارستان', 35.5183, 51.1819), ('زنجان', 'ابهر', 36.1468, 49.218), ('زنجان', 'صایین قلعه', 36.6736, 48.4787), ('زنجان', 'هیدج', 36.6736, 48.4787), ('زنجان', 'قیدار', 36.6736, 48.4787), ('زنجان', 'سهرورد', 36.6736, 48.4787), ('زنجان', 'گرماب', 36.6736, 48.4787), ('زنجان', 'سجاس', 36.6736, 48.4787), ('زنجان', 'زرین رود', 36.6736, 48.4787), ('زنجان', 'کرسف', 36.6736, 48.4787), ('زنجان', 'نوربهار', 36.6736, 48.4787), ('زنجان', 'زنجان', 36.6764, 48.4963), ('زنجان', 'ارمغانخانه', 36.6736, 48.4787), ('زنجان', 'نیک پی', 36.6736, 48.4787), ('زنجان', 'زرین آباد', 36.6736, 48.4787), ('زنجان', 'حلب', 36.6736, 48.4787), ('زنجان', 'خرمدره', 36.2078, 49.1953), ('زنجان', 'گیلوان', 36.6736, 48.4787), ('زنجان', 'آب بر', 36.6736, 48.4787), ('زنجان', 'چورزق', 36.6736, 48.4787), ('زنجان', 'ماه نشان', 36.6736, 48.4787), ('زنجان', 'دندی', 36.6736, 48.4787), ('سمنان', 'دامغان', 36.1679, 54.3429), ('سمنان', 'امیریه', 35.5769, 53.3953), ('سمنان', 'دیباج', 35.5769, 53.3953), ('سمنان', 'کلاته', 35.5769, 53.3953), ('سمنان', 'سمنان', 35.5769, 53.392), ('سمنان', 'بسطام', 35.5769, 53.3953), ('سمنان', 'مجن', 35.5769, 53.3953), ('سمنان', 'شاهرود', 36.4182, 54.9763), ('سمنان', 'کلاته خیج', 35.5769, 53.3953);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('سمنان', 'بیارجمند', 35.5769, 53.3953), ('سمنان', 'رودیان', 35.5769, 53.3953), ('سمنان', 'ایوانکی', 35.5769, 53.3953), ('سمنان', 'گرمسار', 35.2182, 52.3409), ('سمنان', 'شهمیرزاد', 35.5769, 53.3953), ('سمنان', 'مهدی شهر', 35.7107, 53.3539), ('سمنان', 'درجزین', 35.5769, 53.3953), ('سمنان', 'آرادان', 35.2494, 52.4942), ('سمنان', 'کهن آباد', 35.5769, 53.3953), ('سمنان', 'میامی', 36.4109, 55.6502), ('سمنان', 'رضوان', 35.5769, 53.3953), ('سمنان', 'سرخه', 35.4633, 53.214), ('یزد', 'اردکان', 32.31, 54.0175), ('یزد', 'احمد‌آباد', 31.8974, 54.3569), ('یزد', 'عقدا', 31.8974, 54.3569), ('یزد', 'خرانق', 31.8974, 54.3569), ('یزد', 'بافق', 31.6035, 55.4025), ('یزد', 'تفت', 31.7438, 54.2028), ('یزد', 'نیر', 38.0346, 47.9986), ('یزد', 'بخ', 31.8974, 54.3569), ('یزد', 'مهریز', 31.5843, 54.4428), ('یزد', 'یزد', 31.8974, 54.3569), ('یزد', 'یزد_منطقه تاریخی', 31.8974, 54.3569), ('یزد', 'شاهدیه', 31.8974, 54.3569), ('یزد', 'حمیدیا', 31.8974, 54.3569), ('یزد', 'میبد', 32.2501, 54.0166), ('یزد', 'بفروییه', 31.8974, 54.3569), ('یزد', 'ندوشن', 31.8974, 54.3569), ('یزد', 'ابرکوه', 31.1289, 53.2824), ('یزد', 'مهردشت', 31.8974, 54.3569), ('یزد', 'اشکذر', 31.9968, 54.2085), ('یزد', 'خضرآباد', 31.8974, 54.3569), ('یزد', 'مجومرد', 31.8974, 54.3569), ('یزد', 'هرات', 31.8974, 54.3569), ('هرمزگان', 'تنب بزرگ', 27.1832, 56.2666), ('هرمزگان', 'ابوموسی', 25.875, 55.03), ('هرمزگان', 'شمیل', 27.1832, 56.2666), ('هرمزگان', 'بندرعباس', 27.1832, 56.2666), ('هرمزگان', 'بندر عباس', 27.1865, 56.2808), ('هرمزگان', 'هرمز', 27.1832, 56.2666), ('هرمزگان', 'قلعه قاضی', 27.1832, 56.2666), ('هرمزگان', 'تخت', 27.1832, 56.2666), ('هرمزگان', 'فین', 27.1832, 56.2666), ('هرمزگان', 'تازیان پایین', 27.1832, 56.2666), ('هرمزگان', 'کنگ', 27.1832, 56.2666), ('هرمزگان', 'بندر لنگه', 26.5621, 54.8838), ('هرمزگان', 'کیش', 27.1832, 56.2666), ('هرمزگان', 'چارک', 27.1832, 56.2666), ('هرمزگان', 'لمزان', 27.1832, 56.2666), ('هرمزگان', 'رمکان', 27.1832, 56.2666);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('هرمزگان', 'لافت', 27.1832, 56.2666), ('هرمزگان', 'قشم', 26.9492, 56.2691), ('هرمزگان', 'سوزا', 27.1832, 56.2666), ('هرمزگان', 'درگهان', 27.1832, 56.2666), ('هرمزگان', 'طبل', 27.1832, 56.2666), ('هرمزگان', 'زهوکی', 27.1832, 56.2666), ('هرمزگان', 'کرگان', 27.1832, 56.2666), ('هرمزگان', 'میناب', 27.131, 57.0872), ('هرمزگان', 'هشتبندی', 27.1832, 56.2666), ('هرمزگان', 'سندرک', 27.1832, 56.2666), ('هرمزگان', 'تیرور', 27.1832, 56.2666), ('هرمزگان', 'بند زرک', 27.1832, 56.2666), ('هرمزگان', 'بندر جاسک', 27.1832, 56.2666), ('هرمزگان', 'لیردف', 27.1832, 56.2666), ('هرمزگان', 'دهبارز', 27.1832, 56.2666), ('هرمزگان', 'بیکاء', 27.1832, 56.2666), ('هرمزگان', 'زیارتعلی', 27.1832, 56.2666), ('هرمزگان', 'بالا شهر', 27.1832, 56.2666), ('هرمزگان', 'حاجی آباد', 28.3091, 55.9017), ('هرمزگان', 'سرگز', 27.1832, 56.2666), ('هرمزگان', 'فارغان', 27.1832, 56.2666), ('هرمزگان', 'بستک', 27.1991, 54.3668), ('هرمزگان', 'جناح', 27.1832, 56.2666), ('هرمزگان', 'هنگوییه', 27.1832, 56.2666), ('هرمزگان', 'کوهیچ', 27.1832, 56.2666), ('تهران', 'تهران', 35.75, 51.5148), ('تهران', 'دماوند', 35.7184, 52.0696), ('تهران', 'رودهن', 35.6892, 51.389), ('تهران', 'کیلان', 35.6892, 51.389), ('تهران', 'آبسرد', 35.6892, 51.389), ('تهران', 'آبعلی', 35.6892, 51.389), ('تهران', 'ری', 35.5935, 51.44), ('تهران', 'حسن‌آباد', 35.6892, 51.389), ('تهران', 'باقرشهر', 35.6892, 51.389), ('تهران', 'کهریزک', 35.6892, 51.389), ('تهران', 'قیام‌دشت', 35.6892, 51.389), ('تهران', 'قلعه‌نو', 35.6892, 51.389), ('تهران', 'فشم', 35.6892, 51.389), ('تهران', 'لواسان', 35.6892, 51.389), ('تهران', 'تجریش', 35.6892, 51.389), ('تهران', 'شمشک', 35.6892, 51.389), ('تهران', 'ورامین', 35.3242, 51.6457), ('تهران', 'جوادآباد', 35.6892, 51.389), ('تهران', 'شهریار', 35.6588, 51.0577), ('تهران', 'صباشهر', 35.6892, 51.389), ('تهران', 'وحیدیه', 35.6892, 51.389), ('تهران', 'شاهدشهر', 35.6892, 51.389), ('تهران', 'فردوسیه', 35.6892, 51.389), ('تهران', 'باغستان', 35.6892, 51.389), ('تهران', 'اندیشه', 35.6892, 51.389);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('اردبیل', 'اردبیل', 38.2498, 48.2933), ('اردبیل', 'هیر', 38.2498, 48.2933), ('اردبیل', 'ثمرین', 38.2498, 48.2933), ('اردبیل', 'آراللو', 38.2498, 48.2933), ('اردبیل', 'بیله سوار', 39.3796, 48.3546), ('اردبیل', 'جعفرآباد', 34.7747, 50.5169), ('اردبیل', 'خلخال', 37.6184, 48.5293), ('اردبیل', 'هشتجین', 38.2498, 48.2933), ('اردبیل', 'کلور', 38.2498, 48.2933), ('اردبیل', 'مشگین شهر', 38.399, 47.682), ('اردبیل', 'رضی', 38.2498, 48.2933), ('اردبیل', 'لاهرود', 38.2498, 48.2933), ('اردبیل', 'فخراباد', 38.2498, 48.2933), ('اردبیل', 'مرادلو', 38.2498, 48.2933), ('اردبیل', 'قصابه', 38.2498, 48.2933), ('اردبیل', 'النی', 38.2498, 48.2933), ('اردبیل', 'گرمی', 39.0215, 48.0801), ('اردبیل', 'زهرا', 38.2498, 48.2933), ('اردبیل', 'اولتان', 38.2498, 48.2933), ('اردبیل', 'پارس آباد', 39.6482, 47.9174), ('اردبیل', 'مغان سر', 38.2498, 48.2933), ('اردبیل', 'اسلام اباد', 38.2498, 48.2933), ('اردبیل', 'فیروزآباد', 28.8446, 52.5715), ('اردبیل', 'گیوی', 38.2498, 48.2933), ('اردبیل', 'نمین', 38.4269, 48.4839), ('اردبیل', 'آبی بیگلو', 38.2498, 48.2933), ('اردبیل', 'عنبران', 38.2498, 48.2933), ('اردبیل', 'نیر', 38.0346, 47.9986), ('اردبیل', 'کوراییم', 38.2498, 48.2933), ('قم', 'قم', 34.6401, 50.8764), ('قم', 'سلفچگان', 34.6401, 50.8764), ('قم', 'دستجرد', 34.6401, 50.8764), ('قم', 'قنوات', 34.6401, 50.8764), ('قم', 'قاهان', 34.6401, 50.8764), ('قم', 'جعفریه', 34.6401, 50.8764), ('قم', 'کهک', 34.3938, 50.8643), ('قزوین', 'بویین زهرا', 35.7669, 50.0578), ('قزوین', 'شال', 36.2688, 50.0041), ('قزوین', 'دانسفهان', 36.2688, 50.0041), ('قزوین', 'ارداق', 36.2688, 50.0041), ('قزوین', 'سگزآباد', 36.2688, 50.0041), ('قزوین', 'عصمت آباد', 36.2688, 50.0041), ('قزوین', 'تاکستان', 36.0706, 49.6957), ('قزوین', 'اسفرورین', 36.2688, 50.0041), ('قزوین', 'ضیاآباد', 36.2688, 50.0041), ('قزوین', 'خرمدشت', 36.2688, 50.0041), ('قزوین', 'نرجه', 36.2688, 50.0041), ('قزوین', 'قزوین', 36.2688, 50.0041), ('قزوین', 'اقبالیه', 36.2688, 50.0041), ('قزوین', 'محمودآبادنمونه', 36.2688, 50.0041);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('قزوین', 'معلم کلایه', 36.2688, 50.0041), ('قزوین', 'رازمیان', 36.2688, 50.0041), ('قزوین', 'کوهین', 36.2688, 50.0041), ('قزوین', 'سیردان', 36.2688, 50.0041), ('قزوین', 'آبیک', 36.0399, 50.531), ('قزوین', 'خاکعلی', 36.2688, 50.0041), ('قزوین', 'زیاران', 36.2688, 50.0041), ('قزوین', 'قشلاق', 36.2688, 50.0041), ('قزوین', 'الوند', 36.2688, 50.0041), ('قزوین', 'شریفیه', 36.2688, 50.0041), ('قزوین', 'محمدیه', 36.2688, 50.0041), ('قزوین', 'بیدستان', 36.2688, 50.0041), ('قزوین', 'آوج', 35.5796, 49.2231), ('قزوین', 'آبگرم', 36.2688, 50.0041), ('گلستان', 'بندرگز', 36.7741, 53.948), ('گلستان', 'نوکنده', 36.8427, 54.4439), ('گلستان', 'بندرترکمن', 36.8427, 54.4439), ('گلستان', 'سیجوال', 36.8427, 54.4439), ('گلستان', 'علی آباد', 36.8427, 54.4439), ('گلستان', 'فاضل آباد', 36.8427, 54.4439), ('گلستان', 'مزرعه', 36.8427, 54.4439), ('گلستان', 'سنگدوین', 36.8427, 54.4439), ('گلستان', 'کردکوی', 36.7931, 54.1121), ('گلستان', 'گرگان', 36.8427, 54.4439), ('گلستان', 'جلین', 36.8427, 54.4439), ('گلستان', 'سرخنکلاته', 36.8427, 54.4439), ('گلستان', 'قرق', 36.8427, 54.4439), ('گلستان', 'کرند', 36.8427, 54.4439), ('گلستان', 'گنبدکاووس', 36.8427, 54.4439), ('گلستان', 'اینچه برون', 36.8427, 54.4439), ('گلستان', 'القجر', 36.8427, 54.4439), ('گلستان', 'مینودشت', 37.2302, 55.3721), ('گلستان', 'دوزین', 36.8427, 54.4439), ('گلستان', 'آق قلا', 37.0139, 54.455), ('گلستان', 'انبار آلوم', 36.8427, 54.4439), ('گلستان', 'کلاله', 37.379, 55.493), ('گلستان', 'فراغی', 36.8427, 54.4439), ('خراسان شمالی', 'اسفراین', 37.0765, 57.5101), ('خراسان شمالی', 'بجنورد', 37.4747, 57.329), ('خراسان شمالی', 'حصارگرمخان', 37.4747, 57.3292), ('خراسان شمالی', 'چناران شهر', 37.4747, 57.3292), ('خراسان شمالی', 'جاجرم', 36.9501, 56.38), ('خراسان شمالی', 'سنخواست', 37.4747, 57.3292), ('خراسان شمالی', 'شوقان', 37.4747, 57.3292), ('خراسان شمالی', 'خانلق', 37.4747, 57.3292), ('خراسان شمالی', 'شیروان', 37.3967, 57.9295), ('خراسان شمالی', 'لوجلی', 37.4747, 57.3292), ('خراسان شمالی', 'زیارت', 37.4747, 57.3292), ('خراسان شمالی', 'قوشخانه', 37.4747, 57.3292), ('خراسان شمالی', 'فاروج', 37.2312, 58.219);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('خراسان شمالی', 'تیتکانلو', 37.4747, 57.3292), ('خراسان شمالی', 'آشخانه', 37.4747, 57.3292), ('خراسان شمالی', 'قاضی', 37.4747, 57.3292), ('خراسان شمالی', 'آوا', 37.4747, 57.3292), ('خراسان شمالی', 'ایور', 37.4747, 57.3292), ('خراسان شمالی', 'گرمه', 36.987, 56.2894), ('خراسان شمالی', 'درق', 37.4747, 57.3292), ('خراسان شمالی', 'راز', 37.4747, 57.3292), ('خراسان شمالی', 'غلامان', 37.4747, 57.3292), ('خراسان شمالی', 'یکه سعود', 37.4747, 57.3292), ('خراسان شمالی', 'صفی آباد', 37.4747, 57.3292), ('خراسان جنوبی', 'بیرجند', 32.8663, 59.2211), ('خراسان جنوبی', 'قهستان', 32.8663, 59.2211), ('خراسان جنوبی', 'طبس مسینا', 32.8663, 59.2211), ('خراسان جنوبی', 'اسدیه', 32.8663, 59.2211), ('خراسان جنوبی', 'گزیک', 32.8663, 59.2211), ('خراسان جنوبی', 'سربیشه', 32.5757, 59.7982), ('خراسان جنوبی', 'مود', 32.8663, 59.2211), ('خراسان جنوبی', 'درح', 32.8663, 59.2211), ('خراسان جنوبی', 'خضری دشت بیاض', 32.8663, 59.2211), ('خراسان جنوبی', 'قاین', 32.8663, 59.2211), ('خراسان جنوبی', 'اسفدن', 32.8663, 59.2211), ('خراسان جنوبی', 'آرین شهر', 32.8663, 59.2211), ('خراسان جنوبی', 'نیمبلوک', 32.8663, 59.2211), ('خراسان جنوبی', 'نهبندان', 31.5419, 60.0365), ('خراسان جنوبی', 'شوسف', 32.8663, 59.2211), ('خراسان جنوبی', 'سرایان', 33.8602, 58.5217), ('خراسان جنوبی', 'آیسک', 32.8663, 59.2211), ('خراسان جنوبی', 'سه قلعه', 32.8663, 59.2211), ('خراسان جنوبی', 'باغستان', 32.8663, 59.2211), ('خراسان جنوبی', 'اسلامیه', 32.8663, 59.2211), ('خراسان جنوبی', 'فردوس', 34.0185, 58.1722), ('خراسان جنوبی', 'بشرویه', 33.8685, 57.4288), ('خراسان جنوبی', 'ارسک', 32.8663, 59.2211), ('خراسان جنوبی', 'حاجی آباد', 28.3091, 55.9017), ('خراسان جنوبی', 'زهان', 32.8663, 59.2211), ('خراسان جنوبی', 'آبیز', 32.8663, 59.2211), ('البرز', 'کرج', 35.8327, 50.9915), ('البرز', 'آسارا', 35.8327, 50.9915), ('البرز', 'ماهدشت', 35.8327, 50.9915), ('البرز', 'کمال شهر', 35.8327, 50.9915), ('البرز', 'محمدشهر', 35.8327, 50.9915), ('البرز', 'گرمدره', 35.8327, 50.9915), ('البرز', 'هشتگرد', 35.8327, 50.9915), ('البرز', 'گلسار', 35.8327, 50.9915), ('البرز', 'کوهسار', 35.8327, 50.9915), ('البرز', 'مهستان', 35.8327, 50.9915), ('البرز', 'نظرآباد', 35.9541, 50.6061), ('البرز', 'تنکمان', 35.8327, 50.9915), ('البرز', 'طالقان', 36.1745, 50.7691);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('البرز', 'اشتهارد', 35.7255, 50.3662), ('البرز', 'پلنگ آباد', 35.8327, 50.9915), ('البرز', 'مشکین‌دشت', 35.8327, 50.9915), ('البرز', 'فردیس', 35.7292, 50.9848), ('البرز', 'چهارباغ', 35.8389, 50.8481), ('مرکزی', 'زاویه', 34.0954, 49.7013), ('مرکزی', 'مامونیه', 34.0954, 49.7013), ('مرکزی', 'خشکرود', 34.0954, 49.7013), ('مرکزی', 'پرندک', 34.0954, 49.7013), ('مرکزی', 'رازقان', 34.0954, 49.7013), ('مرکزی', 'کمیجان', 34.7214, 49.3265), ('مرکزی', 'میلاجرد', 34.0954, 49.7013), ('مرکزی', 'جاورسیان', 34.0954, 49.7013), ('مرکزی', 'خنداب', 34.3928, 49.1841), ('مرکزی', 'فرمهین', 34.0954, 49.7013), ('مرکزی', 'خنجین', 34.0954, 49.7013), ('مرکزی', 'تلخاب', 34.0954, 49.7013), ('گیلان', 'کومله', 37.2808, 49.5832), ('گیلان', 'لنگرود', 37.1955, 50.1526), ('گیلان', 'چاف و چمخاله', 37.2808, 49.5832), ('گیلان', 'شلمان', 37.2808, 49.5832), ('گیلان', 'اطاقور', 37.2808, 49.5832), ('گیلان', 'لاهیجان', 37.2042, 50.0092), ('گیلان', 'رودبنه', 37.2808, 49.5832), ('گیلان', 'شفت', 37.1702, 49.3998), ('گیلان', 'احمد سرگوراب', 37.2808, 49.5832), ('گیلان', 'املش', 37.0966, 50.1871), ('گیلان', 'رانکوه', 37.2808, 49.5832), ('گیلان', 'پره سر', 37.2808, 49.5832), ('گیلان', 'رضوانشهر', 37.5495, 49.1374), ('گیلان', 'سیاهکل', 37.1533, 49.8714), ('گیلان', 'دیلمان', 37.2808, 49.5832), ('گیلان', 'ماسال', 37.3631, 49.1329), ('گیلان', 'بازار جمعه', 37.2808, 49.5832), ('گیلان', 'چوکام', 37.2808, 49.5832), ('گیلان', 'خمام', 37.3902, 49.6585), ('مازندران', 'قایم شهر', 36.4667, 52.8676), ('مازندران', 'ارطه', 36.5659, 53.0586), ('مازندران', 'نور', 36.5717, 52.0153), ('مازندران', 'رویان', 36.5659, 53.0586), ('مازندران', 'چمستان', 36.5659, 53.0586), ('مازندران', 'بلده', 36.5659, 53.0586), ('مازندران', 'ایزدشهر', 36.5659, 53.0586), ('مازندران', 'نوشهر', 36.6485, 51.4962), ('مازندران', 'پول', 36.5659, 53.0586), ('مازندران', 'کجور', 36.5659, 53.0586), ('مازندران', 'بابلسر', 36.6993, 52.6501), ('مازندران', 'بهنمیر', 36.5659, 53.0586), ('مازندران', 'هادی شهر', 36.5659, 53.0586), ('مازندران', 'محمودآباد', 36.6319, 52.2629);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('مازندران', 'سرخرود', 36.5659, 53.0586), ('مازندران', 'نکا', 36.6508, 53.2991), ('مازندران', 'چالوس', 36.655, 51.4204), ('مازندران', 'مرزن آباد', 36.5659, 53.0586), ('مازندران', 'هچیرود', 36.5659, 53.0586), ('مازندران', 'لاریم', 36.5659, 53.0586), ('مازندران', 'جویبار', 36.6409, 52.9121), ('مازندران', 'کوهی خیل', 36.5659, 53.0586), ('مازندران', 'آستانه سرا', 36.5659, 53.0586), ('مازندران', 'فریدونکنار', 36.6849, 52.5192), ('مازندران', 'سلمان شهر', 36.5659, 53.0586), ('مازندران', 'عباس آباد', 36.7277, 51.1057), ('مازندران', 'کلارآباد', 36.5659, 53.0586), ('مازندران', 'سورک', 36.5659, 53.0586), ('مازندران', 'طبقده', 36.5659, 53.0586), ('مازندران', 'کیاکلا', 36.5659, 53.0586), ('مازندران', 'شیرگاه', 36.5659, 53.0586), ('مازندران', 'کلاردشت', 36.5109, 51.1734), ('آذربایجان شرقی', 'میانه', 37.421, 47.715), ('آذربایجان شرقی', 'ترکمانچای', 37.5853, 47.3896), ('آذربایجان شرقی', 'آقکند', 38.08, 46.2919), ('آذربایجان شرقی', 'ترک', 38.08, 46.2919), ('آذربایجان شرقی', 'اچاچی', 38.08, 46.2919), ('آذربایجان شرقی', 'هشترود', 37.4779, 47.0508), ('آذربایجان شرقی', 'نظرکهریزی', 38.08, 46.2919), ('آذربایجان شرقی', 'بناب', 37.3404, 46.0561), ('آذربایجان شرقی', 'خوشه مهر', 38.08, 46.2919), ('آذربایجان شرقی', 'کردکندی', 38.08, 46.2919), ('آذربایجان شرقی', 'بستان آباد', 37.8463, 46.8354), ('آذربایجان شرقی', 'تیکمه داش', 38.08, 46.2919), ('آذربایجان شرقی', 'نظرلو', 38.08, 46.2919), ('آذربایجان شرقی', 'تسوج', 38.08, 46.2919), ('آذربایجان شرقی', 'خامنه', 38.08, 46.2919), ('آذربایجان شرقی', 'شبستر', 38.1804, 45.7028), ('آذربایجان شرقی', 'شرفخانه', 38.08, 46.2919), ('آذربایجان شرقی', 'صوفیان', 38.08, 46.2919), ('آذربایجان شرقی', 'شندآباد', 38.08, 46.2919), ('آذربایجان شرقی', 'سیس', 38.08, 46.2919), ('آذربایجان شرقی', 'وایقان', 38.08, 46.2919), ('آذربایجان شرقی', 'کوزه کنان', 38.08, 46.2919), ('آذربایجان شرقی', 'داریان', 38.08, 46.2919), ('آذربایجان شرقی', 'علیشاه', 38.08, 46.2919), ('آذربایجان شرقی', 'کلیبر', 38.8651, 47.0391), ('آذربایجان شرقی', 'آبش احمد', 38.08, 46.2919), ('آذربایجان شرقی', 'هریس', 38.2482, 47.1168), ('آذربایجان شرقی', 'خواجه', 38.08, 46.2919), ('آذربایجان شرقی', 'زرنق', 38.08, 46.2919), ('آذربایجان شرقی', 'بخشایش', 38.08, 46.2919), ('آذربایجان شرقی', 'کلوانق', 38.08, 46.2919), ('آذربایجان شرقی', 'اربطان', 38.08, 46.2919);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('آذربایجان شرقی', 'جلفا', 38.9379, 45.6333), ('آذربایجان شرقی', 'هادیشهر', 38.08, 46.2919), ('آذربایجان شرقی', 'سیه رود', 38.08, 46.2919), ('آذربایجان شرقی', 'ملکان', 37.1426, 46.1035), ('آذربایجان شرقی', 'مبارک شهر', 38.08, 46.2919), ('آذربایجان شرقی', 'آذرشهر', 37.759, 45.9783), ('آذربایجان شرقی', 'گوگان', 38.08, 46.2919), ('آذربایجان شرقی', 'ممقان', 38.08, 46.2919), ('آذربایجان شرقی', 'تیمورلو', 38.08, 46.2919), ('آذربایجان شرقی', 'اسکو', 37.915, 46.1226), ('آذربایجان شرقی', 'ایلخچی', 38.08, 46.2919), ('آذربایجان شرقی', 'سهند', 38.08, 46.2919), ('آذربایجان شرقی', 'قره آغاج', 38.08, 46.2919), ('آذربایجان شرقی', 'ورزقان', 38.6755, 46.1121), ('آذربایجان شرقی', 'خاروانا', 38.08, 46.2919), ('آذربایجان شرقی', 'عجب شیر', 37.4776, 45.8943), ('آذربایجان شرقی', 'جوان قلعه', 38.08, 46.2919), ('آذربایجان شرقی', 'خمارلو', 38.08, 46.2919), ('آذربایجان شرقی', 'عاشقلو', 38.08, 46.2919), ('آذربایجان شرقی', 'لاریجان', 38.08, 46.2919), ('آذربایجان شرقی', 'هوراند', 38.8612, 47.368), ('آذربایجان شرقی', 'لیلان', 38.669, 46.2113), ('آذربایجان غربی', 'بوکان', 36.521, 46.2089), ('آذربایجان غربی', 'سیمینه', 37.5528, 45.0761), ('آذربایجان غربی', 'شاهین دژ', 36.6793, 46.5669), ('آذربایجان غربی', 'کشاورز', 37.5528, 45.0761), ('آذربایجان غربی', 'محمودآباد', 36.6319, 52.2629), ('آذربایجان غربی', 'تکاب', 36.4009, 47.1133), ('آذربایجان غربی', 'تخت سلیمان', 37.5528, 45.0761), ('آذربایجان غربی', 'اشنویه', 37.0397, 45.0983), ('آذربایجان غربی', 'نالوس', 37.5528, 45.0761), ('آذربایجان غربی', 'سیه چشمه', 37.5528, 45.0761), ('آذربایجان غربی', 'آواجیق', 37.5528, 45.0761), ('آذربایجان غربی', 'پلدشت', 39.348, 45.071), ('آذربایجان غربی', 'نازک علیا', 37.5528, 45.0761), ('آذربایجان غربی', 'قره ضیاءالدین', 37.5528, 45.0761), ('آذربایجان غربی', 'حاجیلار', 37.5528, 45.0761), ('آذربایجان غربی', 'شوط', 39.2192, 44.77), ('آذربایجان غربی', 'مرگنلر', 37.5528, 45.0761), ('آذربایجان غربی', 'یولاگلدی', 37.5528, 45.0761), ('آذربایجان غربی', 'چهاربرج', 36.4411, 46.6888), ('آذربایجان غربی', 'باروق', 36.9583, 46.3249), ('آذربایجان غربی', 'میرآباد', 36.4053, 45.372), ('کرمانشاه', 'صحنه', 34.4813, 47.6908), ('کرمانشاه', 'دینور', 34.3142, 47.065), ('کرمانشاه', 'هرسین', 34.2721, 47.5861), ('کرمانشاه', 'بیستون', 34.3142, 47.065), ('کرمانشاه', 'تازه آباد', 34.3142, 47.065), ('کرمانشاه', 'ازگله', 34.3142, 47.065), ('کرمانشاه', 'میرآباد', 36.4053, 45.372);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('کرمانشاه', 'کرند', 34.3142, 47.065), ('کرمانشاه', 'گهواره', 34.3142, 47.065), ('کرمانشاه', 'ریجاب', 34.3142, 47.065), ('کرمانشاه', 'شاهو', 34.3142, 47.065), ('کرمانشاه', 'روانسر', 34.7153, 46.6533), ('خوزستان', 'باوج', 31.3183, 48.6706), ('خوزستان', 'رامهرمز', 31.28, 49.6035), ('خوزستان', 'سلطان آباد', 31.3183, 48.6706), ('خوزستان', 'رود زرد ماشین', 31.3183, 48.6706), ('خوزستان', 'شادگان', 30.6492, 48.665), ('خوزستان', 'دارخوین', 31.3183, 48.6706), ('خوزستان', 'خنافره', 31.3183, 48.6706), ('خوزستان', 'شوشتر', 32.0497, 48.8484), ('خوزستان', 'شرافت', 31.3183, 48.6706), ('خوزستان', 'گوریه', 31.3183, 48.6706), ('خوزستان', 'سرداران', 31.3183, 48.6706), ('خوزستان', 'عرب حسن', 31.3183, 48.6706), ('خوزستان', 'مسجدسلیمان', 31.9364, 49.3039), ('خوزستان', 'گلگیر', 31.3183, 48.6706), ('خوزستان', 'عنبر', 31.3183, 48.6706), ('خوزستان', 'شوش', 32.1942, 48.2436), ('خوزستان', 'حر', 31.3183, 48.6706), ('خوزستان', 'فتح المبین', 31.3183, 48.6706), ('خوزستان', 'باغ ملک', 31.524, 49.8856), ('خوزستان', 'قلعه تل', 31.3183, 48.6706), ('خوزستان', 'میداود', 31.3183, 48.6706), ('خوزستان', 'امیدیه', 30.7628, 49.7023), ('خوزستان', 'جایزان', 31.3183, 48.6706), ('خوزستان', 'میانکوه', 31.3183, 48.6706), ('خوزستان', 'تراز', 31.3183, 48.6706), ('خوزستان', 'لالی', 32.3298, 49.0932), ('خوزستان', 'هندیجان', 30.2363, 49.7119), ('خوزستان', 'زهره', 31.3183, 48.6706), ('خوزستان', 'رامشیر', 30.8931, 49.4079), ('خوزستان', 'مشراگه', 31.3183, 48.6706), ('خوزستان', 'گتوند', 32.2458, 48.8132), ('خوزستان', 'ترکالکی', 31.3183, 48.6706), ('خوزستان', 'صالح شهر', 31.3183, 48.6706), ('خوزستان', 'سماله', 31.3183, 48.6706), ('خوزستان', 'جنت مکان', 31.3183, 48.6706), ('خوزستان', 'قلعه خواجه', 31.3183, 48.6706), ('خوزستان', 'آبژدان', 31.3183, 48.6706), ('خوزستان', 'زاووت', 31.3183, 48.6706), ('خوزستان', 'هفتگل', 31.3183, 48.6706), ('خوزستان', 'هویزه', 31.4619, 48.074), ('خوزستان', 'رفیع', 31.3183, 48.6706), ('خوزستان', 'ملاثانی', 31.3183, 48.6706), ('خوزستان', 'ویس', 31.3183, 48.6706), ('خوزستان', 'شیبان', 31.3183, 48.6706), ('خوزستان', 'حمیدیه', 31.4828, 48.4332);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('خوزستان', 'آغاجاری', 30.7006, 49.8315), ('خوزستان', 'جولکی', 31.3183, 48.6706), ('خوزستان', 'کوت عبداله', 31.3183, 48.6706), ('خوزستان', 'شاوور', 31.3183, 48.6706), ('خوزستان', 'الوان', 31.3183, 48.6706), ('خوزستان', 'دهدز', 31.3183, 48.6706), ('خوزستان', 'صیدون', 31.3668, 50.0834), ('فارس', 'کازرون', 29.6192, 51.6535), ('فارس', 'خشت', 29.5918, 52.5837), ('فارس', 'کنارتخته', 29.5918, 52.5837), ('فارس', 'بالاده', 29.5918, 52.5837), ('فارس', 'لار', 29.5918, 52.5837), ('فارس', 'لطیفی', 29.5918, 52.5837), ('فارس', 'بنارویه', 29.5918, 52.5837), ('فارس', 'بیرم', 29.5918, 52.5837), ('فارس', 'خور', 29.5918, 52.5837), ('فارس', 'عماد شهر', 29.5918, 52.5837), ('فارس', 'دهکویه', 29.5918, 52.5837), ('فارس', 'فتح آباد', 29.5918, 52.5837), ('فارس', 'مرودشت', 29.8741, 52.8026), ('فارس', 'رامجرد', 29.5918, 52.5837), ('فارس', 'سیدان', 29.5918, 52.5837), ('فارس', 'کامفیروز', 29.5918, 52.5837), ('فارس', 'خانیمن', 29.5918, 52.5837), ('فارس', 'فاروق', 29.5918, 52.5837), ('فارس', 'زنگی آباد', 29.5918, 52.5837), ('فارس', 'نورآباد', 29.5918, 52.5837), ('فارس', 'خومه زار', 29.5918, 52.5837), ('فارس', 'بابامنیر', 29.5918, 52.5837), ('فارس', 'نی ریز', 29.1988, 54.3278), ('فارس', 'قطرویه', 29.5918, 52.5837), ('فارس', 'مشکان', 29.5918, 52.5837), ('فارس', 'خیرگو', 29.5918, 52.5837), ('فارس', 'لامرد', 27.334, 53.179), ('فارس', 'اشکنان', 29.5918, 52.5837), ('فارس', 'اهل', 29.5918, 52.5837), ('فارس', 'علامرودشت', 29.5918, 52.5837), ('فارس', 'چاه ورز', 29.5918, 52.5837), ('فارس', 'بوانات', 30.4551, 53.651), ('فارس', 'مزایجان', 29.5918, 52.5837), ('فارس', 'ارسنجان', 29.9124, 53.3085), ('فارس', 'صفاشهر', 29.5918, 52.5837), ('فارس', 'قادرآباد', 29.5918, 52.5837), ('فارس', 'حاجی آباد', 28.3091, 55.9017), ('فارس', 'شهرپیر', 29.5918, 52.5837), ('فارس', 'دبیران', 29.5918, 52.5837), ('فارس', 'قیر', 29.5918, 52.5837), ('فارس', 'امام شهر', 29.5918, 52.5837), ('فارس', 'مبارک آباد دیز', 29.5918, 52.5837), ('فارس', 'کارزین/فتح آباد', 29.5918, 52.5837);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('فارس', 'افزر', 29.5918, 52.5837), ('فارس', 'مهر', 27.5521, 52.8816), ('فارس', 'گله دار', 29.5918, 52.5837), ('فارس', 'وراوی', 29.5918, 52.5837), ('فارس', 'اسیر', 29.5918, 52.5837), ('فارس', 'خوزی', 29.5918, 52.5837), ('فارس', 'فال', 29.5918, 52.5837), ('فارس', 'فراشبند', 28.8601, 52.0945), ('فارس', 'دهرم', 29.5918, 52.5837), ('فارس', 'نوجین', 29.5918, 52.5837), ('فارس', 'سعادت شهر', 29.5918, 52.5837), ('فارس', 'مادر سلیمان', 29.5918, 52.5837), ('فارس', 'خنج', 27.8913, 53.4344), ('فارس', 'محمله', 29.5918, 52.5837), ('فارس', 'سروستان', 29.2735, 53.2203), ('فارس', 'کوهنجان', 29.5918, 52.5837), ('فارس', 'مصیری', 29.5918, 52.5837), ('فارس', 'کوپن', 29.5918, 52.5837), ('فارس', 'گراش', 27.6697, 54.1359), ('فارس', 'ارد', 29.5918, 52.5837), ('فارس', 'اکبرآباد', 29.5918, 52.5837), ('فارس', 'مظفری', 29.5918, 52.5837), ('فارس', 'کوار', 29.205, 52.6904), ('فارس', 'طسوج', 29.5918, 52.5837), ('فارس', 'خرامه', 29.499, 53.312), ('فارس', 'سلطان شهر', 29.5918, 52.5837), ('فارس', 'معزآباد جابری', 29.5918, 52.5837), ('فارس', 'خیرآباد', 29.5918, 52.5837), ('فارس', 'رحمت آباد', 29.5918, 52.5837), ('فارس', 'زرقان', 29.7724, 52.7189), ('فارس', 'لپویی', 29.5918, 52.5837), ('فارس', 'بیضا', 29.5918, 52.5837), ('فارس', 'توجردی', 29.5918, 52.5837), ('فارس', 'باغ صفا', 29.5918, 52.5837), ('فارس', 'حسامی', 29.5918, 52.5837), ('فارس', 'کره ای', 29.5918, 52.5837), ('فارس', 'قایمیه', 29.5918, 52.5837), ('فارس', 'نودان', 29.5918, 52.5837), ('فارس', 'خاوران', 29.5918, 52.5837), ('فارس', 'باب انار', 29.5918, 52.5837), ('فارس', 'خواجه جمالی', 29.5918, 52.5837), ('فارس', 'تم شولی', 29.5918, 52.5837), ('فارس', 'آباده طشک', 29.5918, 52.5837), ('فارس', 'کوره', 29.5918, 52.5837), ('فارس', 'بیدشهر', 29.5918, 52.5837), ('فارس', 'اوز', 27.7622, 54.0042), ('فارس', 'بلغان', 29.5918, 52.5837), ('فارس', 'جویم', 28.2548, 53.9811), ('کرمان', 'بردسیر', 29.9227, 56.5743), ('کرمان', 'لاله زار', 30.2839, 57.0834);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('کرمان', 'گلزار', 30.2839, 57.0834), ('کرمان', 'نگار', 30.2839, 57.0834), ('کرمان', 'دشتکار', 30.2839, 57.0834), ('کرمان', 'راور', 31.2656, 56.8055), ('کرمان', 'هجدک', 30.2839, 57.0834), ('کرمان', 'عنبرآباد', 28.4759, 57.848), ('کرمان', 'مردهک', 30.2839, 57.0834), ('کرمان', 'دوساری', 30.2839, 57.0834), ('کرمان', 'منوجان', 27.3989, 57.4972), ('کرمان', 'نودژ', 30.2839, 57.0834), ('کرمان', 'کوهبنان', 31.4103, 56.2826), ('کرمان', 'کیانشهر', 30.2839, 57.0834), ('کرمان', 'رودبار', 36.8211, 49.4264), ('کرمان', 'قلعه گنج', 27.5236, 57.8811), ('کرمان', 'چاه دادخدا', 30.2839, 57.0834), ('کرمان', 'رمشک', 30.2839, 57.0834), ('کرمان', 'رحمت آباد', 30.2839, 57.0834), ('کرمان', 'عباس آباد سردار', 30.2839, 57.0834), ('کرمان', 'محمدآباد', 30.2839, 57.0834), ('کرمان', 'رابر', 29.2912, 56.9131), ('کرمان', 'هنزا', 30.2839, 57.0834), ('کرمان', 'دهنو اسلام آباد', 30.2839, 57.0834), ('کرمان', 'فهرج', 28.9502, 58.885), ('کرمان', 'انار', 30.8707, 55.2702), ('کرمان', 'امین شهر', 30.2839, 57.0834), ('کرمان', 'نرماشیر', 28.9522, 58.6977), ('کرمان', 'نظام شهر', 30.2839, 57.0834), ('کرمان', 'پاسفید', 30.2839, 57.0834), ('کرمان', 'فاریاب', 28.0987, 57.2318), ('کرمان', 'علی  آباد', 30.2839, 57.0834), ('کرمان', 'ارزوییه', 28.4532, 56.3599), ('کرمان', 'گنبکی', 28.7224, 58.8642), ('کرمان', 'زهکلوت', 30.2839, 57.0834), ('خراسان رضوی', 'آلماجق', 36.2972, 59.6067), ('خراسان رضوی', 'شهر کهنه', 36.2972, 59.6067), ('خراسان رضوی', 'مزرج', 36.2972, 59.6067), ('خراسان رضوی', 'باجگیران', 36.2972, 59.6067), ('خراسان رضوی', 'قوچان', 37.106, 58.5095), ('خراسان رضوی', 'فرگ قلعه', 36.2972, 59.6067), ('خراسان رضوی', 'کاشمر', 35.2383, 58.4656), ('خراسان رضوی', 'بیدخت', 36.2972, 59.6067), ('خراسان رضوی', 'کاخک', 36.2972, 59.6067), ('خراسان رضوی', 'گناباد', 34.3529, 58.6837), ('خراسان رضوی', 'روشناوند', 36.2972, 59.6067), ('خراسان رضوی', 'مشهد', 36.2981, 59.6057), ('خراسان رضوی', 'رضویه', 36.2972, 59.6067), ('خراسان رضوی', 'ملک آباد', 36.2972, 59.6067), ('خراسان رضوی', 'نیشابور', 36.2133, 58.7957), ('خراسان رضوی', 'بار', 36.2972, 59.6067), ('خراسان رضوی', 'چکنه', 36.2972, 59.6067);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('خراسان رضوی', 'چناران', 36.6455, 59.1212), ('خراسان رضوی', 'رادکان', 36.2972, 59.6067), ('خراسان رضوی', 'سیدآباد', 36.2972, 59.6067), ('خراسان رضوی', 'سده', 36.2972, 59.6067), ('خراسان رضوی', 'خواف', 34.5723, 60.144), ('خراسان رضوی', 'سنگان', 36.2972, 59.6067), ('خراسان رضوی', 'قاسم آباد', 36.2972, 59.6067), ('خراسان رضوی', 'نشتیفان', 36.2972, 59.6067), ('خراسان رضوی', 'سلامی', 36.2972, 59.6067), ('خراسان رضوی', 'سرخس', 36.5449, 61.1577), ('خراسان رضوی', 'مزدآوند', 36.2972, 59.6067), ('خراسان رضوی', 'فریمان', 35.7069, 59.8501), ('خراسان رضوی', 'قلندر آباد', 36.2972, 59.6067), ('خراسان رضوی', 'فرهادگرد', 36.2972, 59.6067), ('خراسان رضوی', 'سفید سنگ', 36.2972, 59.6067), ('خراسان رضوی', 'بردسکن', 35.2622, 57.9708), ('خراسان رضوی', 'شهرآباد', 36.2972, 59.6067), ('خراسان رضوی', 'انابد', 36.2972, 59.6067), ('خراسان رضوی', 'رشتخوار', 34.9751, 59.6248), ('خراسان رضوی', 'جنگل', 36.2972, 59.6067), ('خراسان رضوی', 'چنار', 36.2972, 59.6067), ('خراسان رضوی', 'حسن آباد', 36.2972, 59.6067), ('خراسان رضوی', 'کلات', 36.9953, 59.7647), ('خراسان رضوی', 'شهر زو', 36.2972, 59.6067), ('خراسان رضوی', 'خلیل آباد', 35.254, 58.2857), ('خراسان رضوی', 'کندر', 36.2972, 59.6067), ('خراسان رضوی', 'عبدل آباد', 36.2972, 59.6067), ('خراسان رضوی', 'فیض آباد', 36.2972, 59.6067), ('خراسان رضوی', 'شادمهر', 36.2972, 59.6067), ('خراسان رضوی', 'بجستان', 34.5164, 58.1845), ('خراسان رضوی', 'یونسی', 36.2972, 59.6067), ('خراسان رضوی', 'شاندیز', 36.2972, 59.6067), ('خراسان رضوی', 'طرقبه', 36.2972, 59.6067), ('خراسان رضوی', 'گرماب', 36.2972, 59.6067), ('خراسان رضوی', 'همت آباد', 36.2972, 59.6067), ('خراسان رضوی', 'فیروزه', 36.2864, 58.5859), ('خراسان رضوی', 'جغتای', 36.6362, 57.0728), ('خراسان رضوی', 'ریواده', 36.2972, 59.6067), ('خراسان رضوی', 'دولت آباد', 36.2972, 59.6067), ('خراسان رضوی', 'چخماق', 36.2972, 59.6067), ('خراسان رضوی', 'نقاب', 36.2972, 59.6067), ('خراسان رضوی', 'حکم آباد', 36.2972, 59.6067), ('خراسان رضوی', 'باخرز', 35.0986, 60.1589), ('خراسان رضوی', 'قلعه نو علیا', 36.2972, 59.6067), ('خراسان رضوی', 'سلطان آباد', 36.2972, 59.6067), ('خراسان رضوی', 'مشکان', 36.2972, 59.6067), ('خراسان رضوی', 'نوده انقلاب', 36.2972, 59.6067), ('خراسان رضوی', 'داورزن', 36.3509, 56.8755), ('خراسان رضوی', 'ریوند', 36.2972, 59.6067), ('خراسان رضوی', 'صالح آباد', 36.1896, 57.6978);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('خراسان رضوی', 'جنت آباد', 36.2972, 59.6067), ('خراسان رضوی', 'ریوش', 36.2972, 59.6067), ('خراسان رضوی', 'درود', 36.2972, 59.6067), ('خراسان رضوی', 'قدمگاه', 36.2972, 59.6067), ('خراسان رضوی', 'خرو', 36.2972, 59.6067), ('خراسان رضوی', 'اسحق آباد', 36.2972, 59.6067), ('خراسان رضوی', 'شامکان', 36.2972, 59.6067), ('خراسان رضوی', 'ششتمد', 35.9597, 57.7667), ('خراسان رضوی', 'گلمکان', 36.2972, 59.6067), ('خراسان رضوی', 'گلبهار', 36.5698, 59.1904), ('خراسان رضوی', 'عشق آباد', 34.3663, 56.9299), ('اصفهان', 'قمصر', 32.6546, 51.668), ('اصفهان', 'کاشان', 34.0023, 51.4388), ('اصفهان', 'نیاسر', 32.6546, 51.668), ('اصفهان', 'جوشقان قالی', 32.6546, 51.668), ('اصفهان', 'برزک', 32.6546, 51.668), ('اصفهان', 'مشکات', 32.6546, 51.668), ('اصفهان', 'کامو و چوگان', 32.6546, 51.668), ('اصفهان', 'گلپایگان', 33.4537, 50.2884), ('اصفهان', 'گوگد', 32.6546, 51.668), ('اصفهان', 'گلشهر', 32.6546, 51.668), ('اصفهان', 'باغ بهادران', 32.6546, 51.668), ('اصفهان', 'چمگردان', 32.6546, 51.668), ('اصفهان', 'زرین شهر', 32.6546, 51.668), ('اصفهان', 'سده لنجان', 32.6546, 51.668), ('اصفهان', 'ورنامخواست', 32.6546, 51.668), ('اصفهان', 'چرمهین', 32.6546, 51.668), ('اصفهان', 'فولادشهر', 32.6546, 51.668), ('اصفهان', 'زاینده رود', 32.6546, 51.668), ('اصفهان', 'باغشاد', 32.6546, 51.668), ('اصفهان', 'انارک', 32.6546, 51.668), ('اصفهان', 'نایین', 32.86, 53.0869), ('اصفهان', 'بافران', 32.6546, 51.668), ('اصفهان', 'دهق', 32.6546, 51.668), ('اصفهان', 'علویجه', 32.6546, 51.668), ('اصفهان', 'نجف آباد', 32.6346, 51.3653), ('اصفهان', 'جوزدان', 32.6546, 51.668), ('اصفهان', 'گلدشت', 32.6546, 51.668), ('اصفهان', 'کهریزسنگ', 32.6546, 51.668), ('اصفهان', 'بادرود', 32.6546, 51.668), ('اصفهان', 'نطنز', 33.5112, 51.9181), ('اصفهان', 'خالدآباد', 32.6546, 51.668), ('اصفهان', 'طرق رود', 32.6546, 51.668), ('اصفهان', 'شاهین شهر', 32.6546, 51.668), ('اصفهان', 'گزبرخوار', 32.6546, 51.668), ('اصفهان', 'میمه', 32.6546, 51.668), ('اصفهان', 'وزوان', 32.6546, 51.668), ('اصفهان', 'گرگاب', 32.6546, 51.668), ('اصفهان', 'لای بید', 32.6546, 51.668), ('اصفهان', 'مبارکه', 32.3461, 51.502);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('اصفهان', 'مجلسی', 32.6546, 51.668), ('اصفهان', 'دیزیچه', 32.6546, 51.668), ('اصفهان', 'طالخونچه', 32.6546, 51.668), ('اصفهان', 'کرکوند', 32.6546, 51.668), ('اصفهان', 'زیباشهر', 32.6546, 51.668), ('اصفهان', 'ده سرخ', 32.6546, 51.668), ('اصفهان', 'آران و بیدگل', 34.0575, 51.4829), ('اصفهان', 'ابوزیدآباد', 32.6546, 51.668), ('اصفهان', 'نوش آباد', 32.6546, 51.668), ('اصفهان', 'سفید شهر', 32.6546, 51.668), ('اصفهان', 'تیران', 32.6546, 51.668), ('اصفهان', 'عسگران', 32.6546, 51.668), ('اصفهان', 'رضوانشهر', 37.5495, 49.1374), ('اصفهان', 'چادگان', 32.7683, 50.6287), ('اصفهان', 'رزوه', 32.6546, 51.668), ('اصفهان', 'دهاقان', 31.9399, 51.6473), ('اصفهان', 'گلشن', 27.6029, 62.7102), ('اصفهان', 'حبیب آباد', 32.6546, 51.668), ('اصفهان', 'خورزوق', 32.6546, 51.668), ('اصفهان', 'دستگرد', 32.6546, 51.668), ('اصفهان', 'دولت آباد', 32.6546, 51.668), ('اصفهان', 'شاپورآباد', 32.6546, 51.668), ('اصفهان', 'کمشچه', 32.6546, 51.668), ('اصفهان', 'سین', 32.6546, 51.668), ('اصفهان', 'خور', 32.6546, 51.668), ('اصفهان', 'فرخی', 32.6546, 51.668), ('اصفهان', 'جندق', 32.6546, 51.668), ('اصفهان', 'بویین و میاندشت', 33.0761, 50.1643), ('اصفهان', 'افوس', 32.6546, 51.668), ('اصفهان', 'کوهپایه', 32.7207, 52.6709), ('اصفهان', 'سجزی', 32.6546, 51.668), ('اصفهان', 'تودشک', 32.6546, 51.668), ('اصفهان', 'نیک آباد', 32.6546, 51.668), ('اصفهان', 'حسن اباد', 32.6546, 51.668), ('اصفهان', 'محمدآباد', 32.6546, 51.668), ('اصفهان', 'نصرآباد', 32.6546, 51.668), ('اصفهان', 'ورزنه', 33.5422, 50.5011), ('اصفهان', 'هرند', 32.5653, 52.4365), ('اصفهان', 'اژیه', 32.6546, 51.668), ('سیستان و بلوچستان', 'زهک', 30.894, 61.6804), ('سیستان و بلوچستان', 'جزینک', 29.4963, 60.8629), ('سیستان و بلوچستان', 'دوست محمد', 29.4963, 60.8629), ('سیستان و بلوچستان', 'قرقری', 29.4963, 60.8629), ('سیستان و بلوچستان', 'گلمورتی', 29.4963, 60.8629), ('سیستان و بلوچستان', 'چگرد', 29.4963, 60.8629), ('سیستان و بلوچستان', 'مهرستان', 27.131, 61.6745), ('سیستان و بلوچستان', 'آشار', 29.4963, 60.8629), ('سیستان و بلوچستان', 'سیب', 29.4963, 60.8629), ('سیستان و بلوچستان', 'سوران', 29.4963, 60.8629), ('سیستان و بلوچستان', 'هیدوچ', 29.4963, 60.8629);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('سیستان و بلوچستان', 'ادیمی', 29.4963, 60.8629), ('سیستان و بلوچستان', 'علی اکبر', 29.4963, 60.8629), ('سیستان و بلوچستان', 'محمدآباد', 29.4963, 60.8629), ('سیستان و بلوچستان', 'لادیز', 29.4963, 60.8629), ('سیستان و بلوچستان', 'میرجاوه', 29.0148, 61.4496), ('سیستان و بلوچستان', 'ریگ ملک', 29.4963, 60.8629), ('سیستان و بلوچستان', 'قصرقند', 26.2324, 60.7393), ('سیستان و بلوچستان', 'ساربوک', 29.4963, 60.8629), ('سیستان و بلوچستان', 'فنوج', 26.5753, 59.6414), ('سیستان و بلوچستان', 'گتیج', 29.4963, 60.8629), ('سیستان و بلوچستان', 'قاسم آباد', 29.4963, 60.8629), ('سیستان و بلوچستان', 'محمدان', 29.4963, 60.8629), ('سیستان و بلوچستان', 'بمپور', 27.1944, 60.4559), ('سیستان و بلوچستان', 'نوک آباد', 29.4963, 60.8629), ('سیستان و بلوچستان', 'بریس', 29.4963, 60.8629), ('سیستان و بلوچستان', 'نگور', 29.4963, 60.8629), ('سیستان و بلوچستان', 'سرباز', 26.6323, 61.2579), ('سیستان و بلوچستان', 'جالق', 29.4963, 60.8629), ('سیستان و بلوچستان', 'اسپکه', 29.4963, 60.8629), ('سیستان و بلوچستان', 'زرآباد', 25.5826, 59.3616), ('کردستان', 'دهگلان', 35.278, 47.4184), ('کردستان', 'بلبان آباد', 35.3144, 46.9988), ('همدان', 'شاهنجرین', 34.7989, 48.515), ('همدان', 'قروه درگزین', 34.7989, 48.515), ('همدان', 'کرفس', 34.7989, 48.515), ('چهارمحال و بختیاری', 'آلونی', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'مال خلیفه', 32.3256, 50.8644), ('چهارمحال و بختیاری', 'فرخ شهر', 32.2717, 50.9801), ('لرستان', 'سراب دوره', 33.4878, 48.3558), ('لرستان', 'ویسیان', 33.4878, 48.3558), ('لرستان', 'چم پلک', 33.4878, 48.3558), ('لرستان', 'چقابل', 33.4878, 48.3558), ('لرستان', 'سوری', 33.4878, 48.3558), ('لرستان', 'معمولان', 33.3793, 47.9596), ('ایلام', 'بدره', 33.3057, 47.0371), ('ایلام', 'چشمه شیرین', 33.6374, 46.4227), ('ایلام', 'توحید', 33.6374, 46.4227), ('ایلام', 'چوار', 33.6953, 46.2979), ('بوشهر', 'عسلویه', 27.4738, 52.6078), ('بوشهر', 'نخل تقی', 28.9234, 50.8203), ('بوشهر', 'چاه مبارک', 28.9234, 50.8203), ('بوشهر', 'بیدخون', 28.9234, 50.8203), ('زنجان', 'گوزلدره‌ سفلی', 36.6736, 48.4787), ('زنجان', 'سلطانیه', 36.4332, 48.7947), ('یزد', 'بهاباد', 31.8709, 56.0243), ('یزد', 'مروست', 30.4783, 54.2117), ('یزد', 'زارچ', 31.9911, 54.2319), ('هرمزگان', 'کهورستان', 27.1832, 56.2666), ('هرمزگان', 'خمیر', 26.9521, 55.5851), ('هرمزگان', 'رویدر', 27.1832, 56.2666);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('هرمزگان', 'پل', 27.1832, 56.2666), ('هرمزگان', 'پارسیان', 27.2918, 56.1532), ('هرمزگان', 'کوشکنار', 27.1832, 56.2666), ('هرمزگان', 'دشتی', 28.6543, 51.38), ('هرمزگان', 'سیریک', 26.5055, 57.122), ('هرمزگان', 'گروک', 27.1832, 56.2666), ('هرمزگان', 'کوهستک', 27.1832, 56.2666), ('هرمزگان', 'سردشت', 36.1552, 45.4788), ('هرمزگان', 'گوهران', 27.1832, 56.2666), ('تهران', 'اسلام‌شهر', 35.6892, 51.389), ('تهران', 'اسلامشهر', 35.5522, 51.235), ('تهران', 'چهاردانگه', 35.6892, 51.389), ('تهران', 'احمد‌آباد مستوفی', 35.6892, 51.389), ('تهران', 'رباط‌کریم', 35.4846, 51.0829), ('تهران', 'نصیرشهر', 35.6892, 51.389), ('تهران', 'پرند', 35.6892, 51.389), ('تهران', 'پاکدشت', 35.6892, 51.389), ('تهران', 'شریف آباد', 35.6892, 51.389), ('تهران', 'فرون‌آباد', 35.6892, 51.389), ('تهران', 'فیروزکوه', 35.7567, 52.7706), ('تهران', 'ارجمند', 35.6892, 51.389), ('تهران', 'قدس', 35.7214, 51.109), ('تهران', 'ملارد', 35.6659, 50.9767), ('تهران', 'صفادشت', 35.6892, 51.389), ('تهران', 'پیشوا', 35.308, 51.7267), ('تهران', 'جلیل‌آباد', 35.6892, 51.389), ('تهران', 'نسیم شهر', 35.6892, 51.389), ('تهران', 'گلستان', 35.6892, 51.389), ('تهران', 'صالحیه', 35.6892, 51.389), ('تهران', 'سعیدآباد', 35.6892, 51.389), ('تهران', 'خسروآباد', 35.6892, 51.389), ('تهران', 'بومهن', 35.6892, 51.389), ('تهران', 'پردیس', 35.7469, 51.8122), ('تهران', 'قرچک', 35.4287, 51.5776), ('اردبیل', 'سرعین', 38.1502, 48.0707), ('اردبیل', 'اردیموسی', 38.2498, 48.2933), ('اردبیل', 'بران علیا', 38.2498, 48.2933), ('اردبیل', 'اصلاندوز', 39.4439, 47.4056), ('اردبیل', 'زیوه', 38.2498, 48.2933), ('اردبیل', 'تازه کندانگوت', 38.2498, 48.2933), ('گلستان', 'آزادشهر', 37.0864, 55.1722), ('گلستان', 'نوده خاندوز', 36.8427, 54.4439), ('گلستان', 'نگین شهر', 36.8427, 54.4439), ('گلستان', 'خان ببین', 36.8427, 54.4439), ('گلستان', 'رامیان', 37.016, 55.1412), ('گلستان', 'دلند', 36.8427, 54.4439), ('گلستان', 'تاتار علیا', 36.8427, 54.4439), ('گلستان', 'مراوه', 36.8427, 54.4439), ('گلستان', 'گلیداغ', 36.8427, 54.4439), ('گلستان', 'گمیش تپه', 36.8427, 54.4439);\r\nINSERT INTO iran_cities (province, city, lat, lon) VALUES ('گلستان', 'سیمین شهر', 36.8427, 54.4439), ('گلستان', 'ینقاق', 36.8427, 54.4439), ('گلستان', 'گالیکش', 37.2726, 55.4339), ('گلستان', 'صادق آباد', 36.8427, 54.4439), ('خراسان شمالی', 'پیش قلعه', 37.4747, 57.3292), ('خراسان جنوبی', 'ماژان', 32.8663, 59.2211), ('خراسان جنوبی', 'خوسف', 32.7811, 58.89), ('خراسان جنوبی', 'طبس', 33.5959, 56.9244), ('خراسان جنوبی', 'عشق آباد', 34.3663, 56.9299), ('خراسان جنوبی', 'دیهوک', 32.8663, 59.2211);\r\n";



function renderWebDashboard() {
  return "<!DOCTYPE html>\r\n<html lang=\"fa\" dir=\"rtl\">\r\n<head>\r\n  <meta charset=\"UTF-8\">\r\n  <meta name=\"viewport\" content=\"width=device-width, initial-scale=1.0\">\r\n  <title>ClashFa Deployer & Orchestrator</title>\r\n  <script src=\"https://cdn.tailwindcss.com\">\r\n    function copyText(val, btn) {\r\n      navigator.clipboard.writeText(val).then(() => {\r\n        const orig = btn.innerHTML;\r\n        btn.innerHTML = '✅ کپی شد!';\r\n        btn.classList.add('bg-emerald-600', 'text-white');\r\n        setTimeout(() => {\r\n          btn.innerHTML = orig;\r\n          btn.classList.remove('bg-emerald-600', 'text-white');\r\n        }, 2000);\r\n      }).catch(() => {\r\n        alert('مقدار: ' + val);\r\n      });\r\n    }\r\n\r\n    function showDeploySuccessModal(name, url, vars, preset) {\r\n      let modal = document.getElementById('success-result-modal');\r\n      if (!modal) {\r\n        modal = document.createElement('div');\r\n        modal.id = 'success-result-modal';\r\n        modal.className = 'fixed inset-0 bg-black/80 backdrop-blur-sm z-50 flex items-center justify-center p-4';\r\n        document.body.appendChild(modal);\r\n      }\r\n\r\n      let varsHtml = '';\r\n      if (vars && Object.keys(vars).length > 0) {\r\n        varsHtml += '<div class=\"mt-4 border-t border-slate-800 pt-3\"><p class=\"text-xs font-bold text-slate-300 mb-2\">🔑 مشخصات و متغیرهای ثبت‌شده:</p>';\r\n        for (const [k, v] of Object.entries(vars)) {\r\n          const displayKey = k.startsWith('D1_ID_') ? k.replace('D1_ID_', 'D1_DB_') : k;\r\n          if (k === 'BOT_USERNAME' && v) {\r\n            const cleanUser = v.toString().replace(/^@/, '');\r\n            varsHtml += '<div class=\"flex items-center justify-between bg-slate-900 border border-indigo-900/50 rounded-xl p-2.5 mb-2\">' +\r\n              '<div class=\"flex flex-col text-right overflow-hidden mr-2\">' +\r\n                '<span class=\"text-[11px] text-indigo-400 font-mono font-bold\">🤖 آیدی ربات تلگرام:</span>' +\r\n                '<a href=\"https://t.me/' + cleanUser + '\" target=\"_blank\" class=\"text-xs text-indigo-300 font-mono font-medium hover:underline flex items-center gap-1\">@' + cleanUser + ' ↗</a>' +\r\n              '</div>' +\r\n              '<a href=\"https://t.me/' + cleanUser + '\" target=\"_blank\" class=\"px-3 py-1 bg-indigo-600 hover:bg-indigo-500 text-white rounded-lg text-xs font-medium transition shrink-0 flex items-center gap-1\">ورود به ربات 🚀</a>' +\r\n            '</div>';\r\n          } else {\r\n            varsHtml += '<div class=\"flex items-center justify-between bg-slate-900 border border-slate-800 rounded-xl p-2.5 mb-2\">' +\r\n              '<div class=\"flex flex-col text-right overflow-hidden mr-2\">' +\r\n                '<span class=\"text-[11px] text-slate-400 font-mono\">' + displayKey + '</span>' +\r\n                '<span class=\"text-xs text-emerald-400 font-mono font-medium truncate\">' + v + '</span>' +\r\n              '</div>' +\r\n              '<button onclick=\"copyText(\\'' + v + '\\', this)\" class=\"px-2.5 py-1 bg-slate-800 hover:bg-slate-700 text-slate-300 rounded-lg text-xs font-medium transition shrink-0\">📋 کپی</button>' +\r\n            '</div>';\r\n          }\r\n        }\r\n        varsHtml += '</div>';\r\n      }\r\n\r\n      let panelNotice = '';\r\n      if (preset) {\r\n        if (preset.id === 'netra_panel') {\r\n          panelNotice = '<div class=\"mt-3 p-3 bg-indigo-950/40 border border-indigo-800/40 rounded-xl text-xs text-indigo-200 leading-relaxed\">🖥️ <b>اطلاعات پنل نترا:</b> مسیر پنل <code>/panel</code> و متغیر KV متصل شد. در ورود اول رمز دلخواه خود را تعیین کنید.</div>';\r\n        } else if (preset.id === 'nahan') {\r\n          panelNotice = '<div class=\"mt-3 p-3 bg-indigo-950/40 border border-indigo-800/40 rounded-xl text-xs text-indigo-200 leading-relaxed\">🖥️ <b>اطلاعات پنل نهان:</b> مسیر پنل <code>/sync/dash</code> و نام کاربری/رمز پیش‌فرض <code>admin</code> است.</div>';\r\n        } else if (preset.id === 'irnova') {\r\n          panelNotice = '<div class=\"mt-3 p-3 bg-indigo-950/40 border border-indigo-800/40 rounded-xl text-xs text-indigo-200 leading-relaxed\">🖥️ <b>اطلاعات پنل نوا:</b> مسیر پنل <code>/admin</code> و رمز پیش‌فرض <code>admin123</code> است.</div>';\r\n        } else if (preset.id === 'hamed_panel') {\r\n          panelNotice = '<div class=\"mt-3 p-3 bg-indigo-950/40 border border-indigo-800/40 rounded-xl text-xs text-indigo-200 leading-relaxed\">🖥️ <b>مشخصات ورود به پنل حامد (Aurora):</b><br>🔹 مسیر ورود: <code>/panel</code><br>🔹 نام کاربری: <b class=\"text-emerald-400 font-mono\">admin</b><br>🔹 رمز عبور (Master Key): <b class=\"text-emerald-400 font-mono\">admin</b><br>🔹 دیتابیس ابری D1 (بایندینگ IOT_DB) متصل شد.</div>';\r\n        } else if (preset.id === 'apex_panel') {\r\n          panelNotice = '<div class=\"mt-3 p-3 bg-indigo-950/40 border border-indigo-800/40 rounded-xl text-xs text-indigo-200 leading-relaxed\">🖥️ <b>مشخصات ورود به پنل Apex (Netra):</b><br>🔹 مسیر ورود: <code>/apex/panel</code><br>🔹 دیتابیس D1 (بایندینگ netra) و جداول آماده شدند.<br>🔹 در اولین ورود نام کاربری و رمز دلخواه خود را ثبت کنید.</div>';\r\n        }\r\n      }\r\n\r\n      modal.innerHTML = '<div class=\"glass-card max-w-lg w-full rounded-2xl p-6 shadow-2xl border border-emerald-500/30 text-right\">' +\r\n        '<div class=\"flex items-center justify-between mb-4\">' +\r\n          '<h3 class=\"text-lg font-bold text-white flex items-center gap-2\">🎉 استقرار با موفقیت کامل انجام شد!</h3>' +\r\n          '<button onclick=\"document.getElementById(\\'success-result-modal\\').classList.add(\\'hidden\\')\" class=\"text-slate-400 hover:text-white text-xl\">&times;</button>' +\r\n        '</div>' +\r\n        '<p class=\"text-xs text-slate-400 mb-4\">پروژه <b>' + name + '</b> با موفقیت بر روی کلادفلر منتشر شد.</p>' +\r\n        '<div class=\"bg-slate-900 border border-slate-800 rounded-xl p-3 mb-3\">' +\r\n          '<div class=\"flex items-center justify-between mb-1\">' +\r\n            '<span class=\"text-xs text-slate-400 font-medium\">🌐 آدرس نهایی ورکر:</span>' +\r\n            '<button onclick=\"copyText(\\'' + (url || '') + '\\', this)\" class=\"px-2 py-0.5 bg-indigo-600/80 hover:bg-indigo-600 text-white rounded text-[11px] font-medium transition\">📋 کپی آدرس</button>' +\r\n          '</div>' +\r\n          '<a href=\"' + (url || '#') + '\" target=\"_blank\" class=\"text-xs text-indigo-400 hover:underline break-all font-mono\">' + (url || '') + '</a>' +\r\n        '</div>' +\r\n        panelNotice +\r\n        varsHtml +\r\n        '<div class=\"mt-6 flex justify-end\">' +\r\n          '<button onclick=\"document.getElementById(\\'success-result-modal\\').classList.add(\\'hidden\\')\" class=\"px-5 py-2 bg-indigo-600 hover:bg-indigo-500 text-white text-xs rounded-xl font-medium transition\">متوجه شدم و بستن</button>' +\r\n        '</div>' +\r\n      '</div>';\r\n\r\n      modal.classList.remove('hidden');\r\n    }\r\n\r\n  </script>\r\n  <link href=\"https://cdn.jsdelivr.net/gh/rastikerdar/vazirmatn@v33.003/Vazirmatn-font-face.css\" rel=\"stylesheet\" type=\"text/css\" />\r\n  <style>\r\n    body { font-family: 'Vazirmatn', sans-serif; }\r\n    .glass { background: rgba(30, 41, 59, 0.75); backdrop-filter: blur(12px); border: 1px solid rgba(255, 255, 255, 0.1); }\r\n    .glass-card { background: rgba(15, 23, 42, 0.65); backdrop-filter: blur(8px); border: 1px solid rgba(255, 255, 255, 0.08); }\r\n    ::-webkit-scrollbar { width: 6px; height: 6px; }\r\n    ::-webkit-scrollbar-track { background: #0f172a; }\r\n    ::-webkit-scrollbar-thumb { background: #334155; border-radius: 3px; }\r\n    ::-webkit-scrollbar-thumb:hover { background: #475569; }\r\n  </style>\r\n</head>\r\n<body class=\"bg-slate-950 text-slate-100 min-h-screen flex flex-col\">\r\n  <!-- Navbar -->\r\n  <header class=\"sticky top-0 z-50 glass border-b border-slate-800 px-4 py-3\">\r\n    <div class=\"max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-4\">\r\n      <div class=\"flex items-center gap-3\">\r\n        <div class=\"w-10 h-10 rounded-xl bg-gradient-to-tr from-indigo-500 to-purple-600 flex items-center justify-center text-xl shadow-lg shadow-indigo-500/30\">\r\n          ⚡\r\n        </div>\r\n        <div>\r\n          <h1 class=\"font-bold text-lg text-white tracking-wide\">ClashFa Deployer & Orchestrator</h1>\r\n          <p class=\"text-xs text-slate-400\">سامانه جامع استقرار و مدیریت ورکرهای کلادفلر</p>\r\n        </div>\r\n      </div>\r\n\r\n      <!-- Navigation Tabs -->\r\n      <nav class=\"flex items-center gap-1 bg-slate-900/80 p-1 rounded-xl border border-slate-800 text-sm\">\r\n        <button onclick=\"switchTab('templates')\" id=\"tab-templates\" class=\"tab-btn px-4 py-2 rounded-lg font-medium transition bg-indigo-600 text-white\">🚀 قالب‌ها</button>\r\n        <button onclick=\"switchTab('workers')\" id=\"tab-workers\" class=\"tab-btn px-4 py-2 rounded-lg font-medium transition text-slate-400 hover:text-white\">📂 مدیریت ورکرها</button>\r\n        <button onclick=\"switchTab('accounts')\" id=\"tab-accounts\" class=\"tab-btn px-4 py-2 rounded-lg font-medium transition text-slate-400 hover:text-white\">🔑 اکانت‌ها</button>\r\n        <button onclick=\"switchTab('logs')\" id=\"tab-logs\" class=\"tab-btn px-4 py-2 rounded-lg font-medium transition text-slate-400 hover:text-white\">📋 لاگ‌های سیستم</button>\r\n      </nav>\r\n\r\n      <!-- Refresh cache button -->\r\n      <div class=\"flex items-center gap-2\">\r\n        <button onclick=\"refreshPresetsCache()\" class=\"px-3 py-2 bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs rounded-lg border border-slate-700 flex items-center gap-1.5 transition\">\r\n          <span id=\"cache-icon\">🔄</span> بروزرسانی کش قالب‌ها\r\n        </button>\r\n      </div>\r\n    </div>\r\n  </header>\r\n\r\n  <!-- Main Content Area -->\r\n  <main class=\"flex-1 max-w-7xl w-full mx-auto p-4 sm:p-6\">\r\n    <!-- Notice Banner -->\r\n    <div id=\"alert-banner\" class=\"hidden mb-6 p-4 rounded-xl border text-sm flex items-center justify-between transition\"></div>\r\n\r\n    <!-- TAB 1: TEMPLATES -->\r\n    <section id=\"content-templates\" class=\"tab-content\">\r\n      <div class=\"flex flex-wrap items-center justify-between gap-4 mb-6\">\r\n        <div>\r\n          <h2 class=\"text-xl font-bold text-white flex items-center gap-2\">🚀 قالب‌های آماده استقرار</h2>\r\n          <p class=\"text-sm text-slate-400\">انتخاب از میان <span id=\"presets-total-count\">۲۱</span> ورکر بهینه‌سازی‌شده برای کلش‌فا، پروکسی و دی‌ان‌اس</p>\r\n        </div>\r\n        <div class=\"flex items-center gap-2\">\r\n          <button id=\"cat-all-btn\" onclick=\"filterCategory('all')\" class=\"cat-filter px-3 py-1.5 rounded-lg text-xs font-medium bg-indigo-600 text-white\">همه (۲۱)</button>\r\n          <button id=\"cat-clashfa-btn\" onclick=\"filterCategory('clashfa')\" class=\"cat-filter px-3 py-1.5 rounded-lg text-xs font-medium bg-slate-800 text-slate-400 hover:text-white\">کلش‌فا (۹)</button>\n          <button id=\"cat-tgproxy-btn\" onclick=\"filterCategory('tgproxy')\" class=\"cat-filter px-3 py-1.5 rounded-lg text-xs font-medium bg-slate-800 text-slate-400 hover:text-white\">پروکسی تلگرام (۲)</button>\r\n          <button id=\"cat-config-btn\" onclick=\"filterCategory('config')\" class=\"cat-filter px-3 py-1.5 rounded-lg text-xs font-medium bg-slate-800 text-slate-400 hover:text-white\">کانفیگ و پروکسی (۱۱)</button>\r\n          <button id=\"cat-dns-btn\" onclick=\"filterCategory('dns')\" class=\"cat-filter px-3 py-1.5 rounded-lg text-xs font-medium bg-slate-800 text-slate-400 hover:text-white\">دی‌ان‌اس (۴)</button>\r\n        </div>\r\n      </div>\r\n\r\n      <div id=\"presets-grid\" class=\"grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5\">\r\n        <!-- Injected via JS -->\r\n      </div>\r\n    </section>\r\n\r\n    <!-- TAB 2: WORKERS MANAGER -->\r\n    <section id=\"content-workers\" class=\"tab-content hidden\">\r\n      <div class=\"flex flex-wrap items-center justify-between gap-4 mb-6\">\r\n        <div>\r\n          <h2 class=\"text-xl font-bold text-white\">📂 مدیریت ورکرها و بایندینگ‌ها</h2>\r\n          <p class=\"text-sm text-slate-400\">مشاهده اسکریپت‌ها، دریافت سورس‌کد، تنظیمات متغیرها و حذف ورکرها</p>\r\n        </div>\r\n        <div class=\"flex items-center gap-3\">\r\n          <label class=\"text-xs text-slate-400\">انتخاب اکانت:</label>\r\n          <select id=\"workers-account-select\" onchange=\"loadWorkersList()\" class=\"bg-slate-900 border border-slate-700 text-slate-200 text-sm rounded-lg px-3 py-2 outline-none\">\r\n            <!-- Injected via JS -->\r\n          </select>\r\n          <button onclick=\"loadWorkersList()\" class=\"px-3 py-2 bg-indigo-600 hover:bg-indigo-500 text-white text-xs rounded-lg transition\">🔄 بروزرسانی لیست</button>\r\n        </div>\r\n      </div>\r\n\r\n      <div class=\"glass-card rounded-2xl p-4 overflow-x-auto\">\r\n        <table class=\"w-full text-sm text-right\">\r\n          <thead class=\"text-xs text-slate-400 border-b border-slate-800\">\r\n            <tr>\r\n              <th class=\"p-3\">#</th>\r\n              <th class=\"p-3\">نام ورکر</th>\r\n              <th class=\"p-3\">آخرین بروزرسانی</th>\r\n              <th class=\"p-3\">لینک ورکر</th>\r\n              <th class=\"p-3 text-center\">عملیات</th>\r\n            </tr>\r\n          </thead>\r\n          <tbody id=\"workers-table-body\">\r\n            <tr><td colspan=\"5\" class=\"p-6 text-center text-slate-500\">در حال دریافت اطلاعات ورکرها...</td></tr>\r\n          </tbody>\r\n        </table>\r\n      </div>\r\n    </section>\r\n\r\n    <!-- TAB 3: ACCOUNTS -->\r\n    <section id=\"content-accounts\" class=\"tab-content hidden\">\r\n      <div class=\"flex flex-wrap items-center justify-between gap-4 mb-6\">\r\n        <div>\r\n          <h2 class=\"text-xl font-bold text-white\">🔑 حساب‌های متصل کلادفلر</h2>\r\n          <p class=\"text-sm text-slate-400\">مدیریت توکن‌های API کلادفلر، بررسی مجوزها و ساب‌دامین ورکرز</p>\r\n        </div>\r\n        <button onclick=\"openAddAccountModal()\" class=\"px-4 py-2 bg-indigo-600 hover:bg-indigo-500 text-white text-sm rounded-xl font-medium shadow-lg shadow-indigo-600/30 transition flex items-center gap-1.5\">\r\n          ➕ افزودن اکانت جدید\r\n        </button>\r\n      </div>\r\n\r\n      <div id=\"accounts-cards\" class=\"grid grid-cols-1 md:grid-cols-2 gap-5\">\r\n        <!-- Injected via JS -->\r\n      </div>\r\n    </section>\r\n\r\n    <!-- TAB 4: LOGS -->\r\n    <section id=\"content-logs\" class=\"tab-content hidden\">\r\n      <div class=\"flex flex-wrap items-center justify-between gap-4 mb-6\">\r\n        <div>\r\n          <h2 class=\"text-xl font-bold text-white\">📋 لاگ‌ها و رخدادهای سیستم</h2>\r\n          <p class=\"text-sm text-slate-400\">گزارش ۵۰ رخداد اخیر دیپلوی، تغییرات بایندینگ و ارتباطات با سرورها</p>\r\n        </div>\r\n        <div class=\"flex items-center gap-2\">\r\n          <button onclick=\"loadLogs()\" class=\"px-3 py-2 bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs rounded-lg border border-slate-700 transition\">🔄 بروزرسانی لاگ‌ها</button>\r\n        </div>\r\n      </div>\r\n\r\n      <div class=\"glass-card rounded-2xl p-4 overflow-x-auto\">\r\n        <table class=\"w-full text-xs text-right font-mono\">\r\n          <thead class=\"text-slate-400 border-b border-slate-800\">\r\n            <tr>\r\n              <th class=\"p-3 w-40\">زمان (تهران)</th>\r\n              <th class=\"p-3 w-28\">نوع</th>\r\n              <th class=\"p-3\">پیام رخداد</th>\r\n            </tr>\r\n          </thead>\r\n          <tbody id=\"logs-table-body\">\r\n            <tr><td colspan=\"3\" class=\"p-6 text-center text-slate-500\">در حال دریافت لاگ‌ها...</td></tr>\r\n          </tbody>\r\n        </table>\r\n      </div>\r\n    </section>\r\n  </main>\r\n\r\n  <!-- MODAL: DEPLOY WORKER -->\r\n  <div id=\"deploy-modal\" class=\"fixed inset-0 z-50 bg-black/70 backdrop-blur-sm hidden flex items-center justify-center p-4\">\r\n    <div class=\"glass max-w-xl w-full rounded-2xl p-6 border border-slate-700 shadow-2xl relative max-h-[90vh] flex flex-col\">\r\n      <div class=\"flex items-center justify-between border-b border-slate-800 pb-3 mb-4\">\r\n        <h3 id=\"modal-preset-title\" class=\"font-bold text-lg text-white\">استقرار ورکر</h3>\r\n        <button onclick=\"closeDeployModal()\" class=\"text-slate-400 hover:text-white text-xl\">&times;</button>\r\n      </div>\r\n\r\n      <div id=\"modal-form-body\" class=\"overflow-y-auto flex-1 space-y-4 pr-1\">\r\n        <!-- Injected via JS -->\r\n      </div>\r\n\r\n      <div class=\"border-t border-slate-800 pt-4 mt-4 flex items-center justify-end gap-3\">\r\n        <button onclick=\"closeDeployModal()\" class=\"px-4 py-2 bg-slate-800 hover:bg-slate-700 text-slate-300 rounded-xl text-sm transition\">لغو</button>\r\n        <button id=\"btn-submit-deploy\" onclick=\"executeDeployFromWeb()\" class=\"px-5 py-2 bg-indigo-600 hover:bg-indigo-500 text-white rounded-xl text-sm font-medium shadow-lg shadow-indigo-600/30 transition flex items-center gap-2\">\r\n          <span>🚀 آغاز استقرار</span>\r\n        </button>\r\n      </div>\r\n    </div>\r\n  </div>\r\n\r\n  <!-- MODAL: BINDINGS MANAGER -->\r\n  <div id=\"bindings-modal\" class=\"fixed inset-0 z-50 bg-black/70 backdrop-blur-sm hidden flex items-center justify-center p-4\">\r\n    <div class=\"glass max-w-2xl w-full rounded-2xl p-6 border border-slate-700 shadow-2xl relative max-h-[85vh] flex flex-col\">\r\n      <div class=\"flex items-center justify-between border-b border-slate-800 pb-3 mb-4\">\r\n        <h3 id=\"modal-bindings-title\" class=\"font-bold text-lg text-white\">مدیریت بایندینگ‌های ورکر</h3>\r\n        <button onclick=\"closeBindingsModal()\" class=\"text-slate-400 hover:text-white text-xl\">&times;</button>\r\n      </div>\r\n\r\n      <div id=\"modal-bindings-body\" class=\"overflow-y-auto flex-1 space-y-3\">\r\n        <!-- Injected via JS -->\r\n      </div>\r\n\r\n      <div class=\"border-t border-slate-800 pt-4 mt-4 flex items-center justify-between\">\r\n        <button onclick=\"deleteAllBindingsWeb()\" class=\"px-4 py-2 bg-rose-600/20 hover:bg-rose-600/30 text-rose-400 border border-rose-600/30 rounded-xl text-xs transition\">💥 حذف همه بایندینگ‌ها</button>\r\n        <button onclick=\"closeBindingsModal()\" class=\"px-4 py-2 bg-slate-800 hover:bg-slate-700 text-slate-300 rounded-xl text-sm transition\">بستن</button>\r\n      </div>\r\n    </div>\r\n  </div>\r\n\r\n  <!-- MODAL: ADD ACCOUNT -->\r\n  <div id=\"add-account-modal\" class=\"fixed inset-0 z-50 bg-black/70 backdrop-blur-sm hidden flex items-center justify-center p-4\">\r\n    <div class=\"glass max-w-md w-full rounded-2xl p-6 border border-slate-700 shadow-2xl relative\">\r\n      <div class=\"flex items-center justify-between border-b border-slate-800 pb-3 mb-4\">\r\n        <h3 class=\"font-bold text-lg text-white\">➕ افزودن حساب کلادفلر</h3>\r\n        <button onclick=\"closeAddAccountModal()\" class=\"text-slate-400 hover:text-white text-xl\">&times;</button>\r\n      </div>\r\n\r\n      <div class=\"space-y-4 text-sm\">\r\n        <div>\r\n          <label class=\"block text-slate-400 mb-1 text-xs\">توکن اختصاصی کلادفلر (Cloudflare API Token):</label>\r\n          <input type=\"password\" id=\"input-cf-token\" placeholder=\"توکن API با دسترسی‌های کامل...\" class=\"w-full bg-slate-900 border border-slate-700 rounded-xl p-3 text-slate-200 outline-none focus:border-indigo-500 transition\">\r\n        </div>\r\n        <div class=\"bg-indigo-950/40 border border-indigo-800/40 rounded-xl p-3 text-xs text-indigo-300 leading-relaxed\">\r\n          💡 راهنما: برای عملکرد کامل سیستم، توکن شما باید شامل مجوزهای <b>Account.Workers Scripts:Edit</b> (شامل متغیرها و سکرت‌ها)، <b>Account.Cloudflare Pages:Edit</b>، <b>Account.Workers KV Storage:Edit</b>، <b>Account.D1:Edit</b> و <b>Account.Account Settings:Read</b> باشد.\r\n        </div>\r\n      </div>\r\n\r\n      <div class=\"border-t border-slate-800 pt-4 mt-6 flex items-center justify-end gap-3\">\r\n        <button onclick=\"closeAddAccountModal()\" class=\"px-4 py-2 bg-slate-800 hover:bg-slate-700 text-slate-300 rounded-xl text-sm transition\">لغو</button>\r\n        <button id=\"btn-save-account\" onclick=\"saveNewAccountWeb()\" class=\"px-5 py-2 bg-indigo-600 hover:bg-indigo-500 text-white rounded-xl text-sm font-medium shadow-lg shadow-indigo-600/30 transition flex items-center gap-2\">\r\n          <span>تایید و اتصال</span>\r\n        </button>\r\n      </div>\r\n    </div>\r\n  </div>\r\n\r\n  <!-- Client JavaScript -->\r\n  <script>\r\n    let globalPresets = [];\r\n    let globalAccounts = [];\r\n    let activePreset = null;\r\n    let currentBindingsContext = null;\r\n\r\n    const _origFetch = window.fetch.bind(window);\n    window.fetch = async function(input, init = {}) {\n      const url = typeof input === 'string' ? input : (input && input.url ? input.url : '');\n      if (url.startsWith('/api/') && url !== '/api/auth-status' && url !== '/api/auth') {\n        const savedPass = sessionStorage.getItem('web_pass') || '';\n        if (savedPass) {\n          init.headers = { ...(init.headers || {}), 'X-Web-Password': savedPass };\n        }\n      }\n      const res = await _origFetch(input, init);\n      if (res.status === 401 && url.startsWith('/api/') && url !== '/api/auth') {\n        const pass = prompt('🔒 این پنل دارای رمز عبور است. لطفاً رمز عبور را وارد کنید:');\n        if (pass !== null) {\n          sessionStorage.setItem('web_pass', pass);\n          init.headers = { ...(init.headers || {}), 'X-Web-Password': pass };\n          return _origFetch(input, init);\n        }\n      }\n      return res;\n    };\n\n    async function init() {\n      try {\n        const authRes = await _origFetch('/api/auth-status');\n        const authData = await authRes.json();\n        if (authData.required && !sessionStorage.getItem('web_pass')) {\n          const pass = prompt('🔒 این پنل دارای رمز عبور است. لطفاً رمز عبور را وارد کنید:');\n          if (pass !== null) sessionStorage.setItem('web_pass', pass);\n        }\n      } catch (_) {}\n      await loadPresets();\n      await loadAccounts();\n    }\r\n\r\n    function switchTab(tabId) {\r\n      document.querySelectorAll('.tab-btn').forEach(btn => {\r\n        btn.classList.remove('bg-indigo-600', 'text-white');\r\n        btn.classList.add('text-slate-400');\r\n      });\r\n      document.querySelectorAll('.tab-content').forEach(c => c.classList.add('hidden'));\r\n\r\n      document.getElementById('tab-' + tabId).classList.add('bg-indigo-600', 'text-white');\r\n      document.getElementById('tab-' + tabId).classList.remove('text-slate-400');\r\n      document.getElementById('content-' + tabId).classList.remove('hidden');\r\n\r\n      if (tabId === 'workers') loadWorkersList();\r\n      if (tabId === 'logs') loadLogs();\r\n      if (tabId === 'accounts') renderAccounts();\r\n    }\r\n\r\n    function showAlert(message, type) {\r\n      const banner = document.getElementById('alert-banner');\r\n      banner.classList.remove('hidden', 'bg-emerald-950/60', 'border-emerald-800', 'text-emerald-300', 'bg-rose-950/60', 'border-rose-800', 'text-rose-300', 'bg-indigo-950/60', 'border-indigo-800', 'text-indigo-300');\r\n      if (type === 'success') {\r\n        banner.classList.add('bg-emerald-950/60', 'border-emerald-800', 'text-emerald-300');\r\n      } else if (type === 'error') {\r\n        banner.classList.add('bg-rose-950/60', 'border-rose-800', 'text-rose-300');\r\n      } else {\r\n        banner.classList.add('bg-indigo-950/60', 'border-indigo-800', 'text-indigo-300');\r\n      }\r\n      banner.innerHTML = '<span>' + message + '</span><button onclick=\"this.parentElement.classList.add(\\'hidden\\')\" class=\"text-xs opacity-70 hover:opacity-100\">&times;</button>';\r\n      setTimeout(() => banner.classList.add('hidden'), 8000);\r\n    }\r\n\r\n    async function loadPresets() {\r\n      try {\r\n        const res = await fetch('/api/presets');\r\n        globalPresets = await res.json();\r\n        updateCategoryCounts();\r\n        renderPresets(globalPresets);\r\n      } catch (err) {\r\n        console.error(\"Presets loading error:\", err);\r\n      }\r\n    }\r\n\r\n    function updateCategoryCounts() {\r\n      if (!globalPresets) return;\r\n      const totalCount = globalPresets.length;\r\n      const clashfaCount = globalPresets.filter(p => p.category === 'clashfa').length;\r\n      const configCount = globalPresets.filter(p => p.category === 'config').length;\r\n      const dnsCount = globalPresets.filter(p => p.category === 'dns').length;\r\n\r\n      const totalEl = document.getElementById('presets-total-count');\r\n      if (totalEl) totalEl.textContent = totalCount;\r\n      const btnAll = document.getElementById('cat-all-btn');\r\n      if (btnAll) btnAll.textContent = 'همه (' + totalCount + ')';\r\n      const btnClashfa = document.getElementById('cat-clashfa-btn');\r\n      if (btnClashfa) btnClashfa.textContent = 'کلش‌فا (' + clashfaCount + ')';\r\n      const btnConfig = document.getElementById('cat-config-btn');\r\n      if (btnConfig) btnConfig.textContent = 'کانفیگ و پروکسی (' + configCount + ')';\r\n      const btnDns = document.getElementById('cat-dns-btn');\r\n      if (btnDns) btnDns.textContent = 'دی‌ان‌اس (' + dnsCount + ')';\r\n    }\r\n\r\n    const SENSITIVE_KEYWORDS = [\r\n      \"vpn\", \"vless\", \"vmess\", \"trojan\", \"shadowsocks\", \"shadowtls\",\r\n      \"proxy\", \"proxies\", \"sub\", \"subs\", \"subscription\",\r\n      \"filter\", \"antifilter\", \"bypass\", \"censor\", \"censorship\",\r\n      \"warp\", \"tuic\", \"hysteria\", \"hy2\", \"wireguard\", \"v2ray\", \"xray\", \"singbox\"\r\n    ];\r\n\r\n    const PRESET_SAFE_IDENTIFIERS = {\r\n      iptv_player: \"iptv\",\r\n      irnova: \"irnova\",\r\n      nahan: \"nahan\",\r\n      edgetunnel: \"edgetunnel\",\r\n      netra_panel: \"netra-panel\",\r\n      hamed_panel: \"hamed-panel\",\r\n      apex_panel: \"apex-panel\",\r\n      cf_proxy_eooce: \"eooce-node\",\r\n      foxcloud: \"foxcloud\",\r\n      emotional_damage: \"emotional-damage\",\r\n      cf_vless_trojan_yongge: \"cf-yongge\",\r\n      clashfa_mirror: \"clashfa-mirror\",\r\n      mihomo_converter: \"mihomo-convert\",\r\n      tg_proxy_assistant: \"tg-assistant\",\r\n      iran_proxy: \"iran-relay\",\r\n      \"faceless-bot\": \"faceless-bot\",\r\n      clashfa_cf_deployer_bot: \"clashfa-deployer\",\r\n      doh_4n0nymou3: \"doh-4n0nymou3\",\r\n      doh_thegreatazizi: \"doh-azizi\",\r\n      doh_code3_dev: \"doh-code3\",\r\n      doh_seramo: \"doh-seramo\"\r\n    };\r\n\r\n    function getInitialSafeName(preset) {\r\n      let base = \"\";\r\n      if (preset && preset.id && PRESET_SAFE_IDENTIFIERS[preset.id]) {\r\n        base = PRESET_SAFE_IDENTIFIERS[preset.id];\r\n      } else if (preset && (preset.id || preset.name)) {\r\n        let raw = (preset.id || preset.name).toLowerCase()\r\n          .replace(/[^a-z0-9]+/g, \"-\")\r\n          .replace(/^-+|-+$/g, \"\");\r\n        let parts = raw.split(\"-\").filter(p => p && !SENSITIVE_KEYWORDS.some(sw => p.includes(sw)));\r\n        base = parts.join(\"-\");\r\n      }\r\n      if (!base || base.length < 3) {\r\n        base = (preset && preset.platform === \"pages\") ? \"web-page\" : \"edge-worker\";\r\n      }\r\n      if (preset && preset.platform === \"pages\" && !base.includes(\"page\")) {\r\n        base = base + \"-page\";\r\n      }\r\n      const randNum = Math.floor(100 + Math.random() * 900);\r\n      return (base + \"-\" + randNum).replace(/-+/g, \"-\").replace(/^-+|-+$/g, \"\");\r\n    }\r\n\r\n    function autoGenerateDeployName() {\r\n      const name = getInitialSafeName(activePreset);\r\n      const input = document.getElementById('deploy-worker-name');\r\n      if (input) input.value = name;\r\n    }\r\n\r\n    function renderPresets(presets) {\r\n      const container = document.getElementById('presets-grid');\r\n      container.innerHTML = presets.map((p) => {\r\n        let kvBadge = (p.kvBindings && p.kvBindings.length > 0) ? '<span class=\"bg-indigo-950/80 text-indigo-300 px-1.5 py-0.5 rounded border border-indigo-800/50\">KV</span>' : '';\r\n        let d1Badge = (p.vars && p.vars.some(v => v.startsWith('D1_'))) ? '<span class=\"bg-amber-950/80 text-amber-300 px-1.5 py-0.5 rounded border border-amber-800/50\">D1</span>' : '';\r\n        let varsBadge = (p.vars && p.vars.length > 0) ? '<span class=\"bg-slate-800 text-slate-300 px-1.5 py-0.5 rounded\">' + p.vars.length + ' متغیر</span>' : '';\r\n\r\n        return '<div class=\"glass-card rounded-2xl p-5 flex flex-col justify-between hover:border-indigo-500/50 transition group\">' +\r\n          '<div>' +\r\n            '<div class=\"flex items-center justify-between gap-2 mb-3\">' +\r\n              '<span class=\"px-2.5 py-1 rounded-md text-[11px] font-medium bg-slate-800 text-slate-300 border border-slate-700\">' + getCatTitle(p.category) + '</span>' +\r\n              '<span class=\"text-xs text-slate-500 font-mono\">#' + p.id + '</span>' +\r\n            '</div>' +\r\n            '<h3 class=\"font-bold text-base text-white group-hover:text-indigo-400 transition mb-2\">' + p.name + '</h3>' +\r\n            '<p class=\"text-xs text-slate-400 line-clamp-3 leading-relaxed mb-4\">' + (p.summary || p.description || 'بدون توضیح') + '</p>' +\r\n          '</div>' +\r\n          '<div class=\"border-t border-slate-800/80 pt-4 flex items-center justify-between gap-2\">' +\r\n            '<div class=\"flex items-center gap-1.5 text-[11px] text-slate-400\">' + kvBadge + d1Badge + varsBadge + '</div>' +\r\n            '<div class=\"flex items-center gap-2\">' +\r\n              '<button onclick=\"openPresetInfoModal(\\'' + p.id + '\\')\" class=\"px-2.5 py-1.5 bg-slate-800 hover:bg-slate-700 text-slate-300 hover:text-white text-xs rounded-xl font-medium border border-slate-700 transition flex items-center gap-1\">ℹ️ توضیحات</button>' +\r\n              '<button onclick=\"openDeployModal(\\'' + p.id + '\\')\" class=\"px-3.5 py-1.5 bg-indigo-600 hover:bg-indigo-500 text-white text-xs rounded-xl font-medium shadow-md shadow-indigo-600/20 transition\">استقرار 🚀</button>' +\r\n            '</div>' +\r\n          '</div>' +\r\n        '</div>';\r\n      }).join('');\r\n    }\r\n\r\n    function getCatTitle(c) {\r\n      if (c === 'clashfa') return '🚀 کلش‌فا';\r\n      if (c === 'dns') return '🌐 دی‌ان‌اس';\r\n      if (c === 'config') return '🛰️ کانفیگ';\r\n      return 'سایر';\r\n    }\r\n\r\n    function filterCategory(cat) {\r\n      document.querySelectorAll('.cat-filter').forEach(b => {\r\n        b.classList.remove('bg-indigo-600', 'text-white');\r\n        b.classList.add('bg-slate-800', 'text-slate-400');\r\n      });\r\n      event.target.classList.add('bg-indigo-600', 'text-white');\r\n      event.target.classList.remove('bg-slate-800', 'text-slate-400');\r\n\r\n      if (cat === 'all') {\r\n        renderPresets(globalPresets);\r\n      } else {\r\n        renderPresets(globalPresets.filter(p => p.category === cat));\r\n      }\r\n    }\r\n\r\n    async function loadAccounts() {\r\n      try {\r\n        const res = await fetch('/api/accounts');\r\n        globalAccounts = await res.json();\r\n        renderAccounts();\r\n        updateAccountSelects();\r\n      } catch (err) {\r\n        console.error(\"Accounts error:\", err);\r\n      }\r\n    }\r\n\r\n    function updateAccountSelects() {\r\n      const select = document.getElementById('workers-account-select');\r\n      if (!select) return;\r\n      if (globalAccounts.length === 0) {\r\n        select.innerHTML = '<option value=\"\">هیچ حسابی متصل نیست</option>';\r\n        return;\r\n      }\r\n      select.innerHTML = globalAccounts.map((a, i) => '<option value=\"' + i + '\">' + a.name + ' (' + a.id.substring(0, 8) + '...)</option>').join('');\r\n    }\r\n\r\n    function renderAccounts() {\r\n      const container = document.getElementById('accounts-cards');\r\n      if (globalAccounts.length === 0) {\r\n        container.innerHTML = '<div class=\"col-span-2 p-8 text-center glass-card rounded-2xl text-slate-400\">هنوز هیچ حساب کلادفلری متصل نشده است. روی دکمه «افزودن اکانت جدید» کلیک کنید.</div>';\r\n        return;\r\n      }\r\n\r\n      container.innerHTML = globalAccounts.map((a, idx) => {\r\n        return '<div class=\"glass-card rounded-2xl p-5 border border-slate-800 relative\">' +\r\n          '<div class=\"flex items-center justify-between mb-4\">' +\r\n            '<div class=\"flex items-center gap-3\">' +\r\n              '<div class=\"w-10 h-10 rounded-xl bg-slate-800 flex items-center justify-center text-lg\">👤</div>' +\r\n              '<div>' +\r\n                '<h3 class=\"font-bold text-white text-base\">' + a.name + '</h3>' +\r\n                '<p class=\"text-xs text-slate-400 font-mono\">شناسه: ' + a.id + '</p>' +\r\n              '</div>' +\r\n            '</div>' +\r\n            '<button onclick=\"deleteAccountWeb(' + idx + ')\" class=\"text-rose-400 hover:text-rose-300 text-xs px-2.5 py-1 rounded-lg bg-rose-950/40 border border-rose-800/40 transition\">حذف اکانت</button>' +\r\n          '</div>' +\r\n          '<div class=\"bg-slate-900/90 rounded-xl p-3 text-xs space-y-2 mb-4\">' +\r\n            '<div class=\"flex items-center justify-between\">' +\r\n              '<span class=\"text-slate-400\">ساب‌دامین ورکرز:</span>' +\r\n              '<span class=\"font-mono text-indigo-300\">' + (a.subdomain || 'دریافت نشده') + '</span>' +\r\n            '</div>' +\r\n            '<div class=\"flex items-center justify-between\">' +\r\n              '<span class=\"text-slate-400\">توکن:</span>' +\r\n              '<span class=\"font-mono text-slate-500\">' + (a.tokenMasked || '••••••••••••') + '</span>' +\r\n            '</div>' +\r\n          '</div>' +\r\n          '<div class=\"flex items-center justify-between gap-2\">' +\r\n            '<button onclick=\"refreshSubdomainWeb(' + idx + ')\" class=\"px-3 py-1.5 bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs rounded-xl border border-slate-700 transition\">🔄 استعلام زنده ساب‌دامین</button>' +\r\n          '</div>' +\r\n        '</div>';\r\n      }).join('');\r\n    }\r\n\r\n    function openDeployModal(presetId) {\r\n      activePreset = globalPresets.find(p => p.id === presetId);\r\n      if (!activePreset) return;\r\n\r\n      document.getElementById('modal-preset-title').textContent = 'استقرار ' + activePreset.name;\r\n      const form = document.getElementById('modal-form-body');\r\n\r\n      let html = '<div>' +\r\n        '<label class=\"block text-xs text-slate-400 mb-1\">حساب مقصد کلادفلر:</label>' +\r\n        '<select id=\"deploy-acc-idx\" class=\"w-full bg-slate-900 border border-slate-700 rounded-xl p-2.5 text-sm text-slate-200 outline-none\">' +\r\n          globalAccounts.map((a, i) => '<option value=\"' + i + '\">' + a.name + '</option>').join('') +\r\n        '</select>' +\r\n      '</div>' +\r\n      '<div>' +\r\n        '<div class=\"flex items-center justify-between mb-1\">' +\r\n          '<label class=\"block text-xs text-slate-400 font-medium\">نام پروژه (' + ((activePreset && activePreset.platform === \"pages\") ? \"پیجز\" : \"ورکر\") + '):</label>' +\r\n          '<button type=\"button\" onclick=\"autoGenerateDeployName()\" class=\"text-[11px] text-indigo-400 hover:text-indigo-300 font-medium flex items-center gap-1 transition-colors\">' + ((activePreset && activePreset.platform === \"pages\") ? \"🎲 ساخت خودکار نام پیجز\" : \"🎲 ساخت خودکار نام ورکر\") + '</button>' +\r\n        '</div>' +\r\n        '<input type=\"text\" id=\"deploy-worker-name\" value=\"' + getInitialSafeName(activePreset) + '\" class=\"w-full bg-slate-900 border border-slate-700 rounded-xl p-2.5 text-sm text-slate-200 outline-none focus:border-indigo-500 transition\">' +\r\n      '</div>';\r\n\r\n      if (activePreset.vars && activePreset.vars.length > 0) {\r\n        html += '<div class=\"border-t border-slate-800 pt-3\"><p class=\"text-xs font-bold text-slate-300 mb-2\">متغیرهای محیطی قالب:</p>';\r\n        activePreset.vars.forEach(v => {\r\n          let placeholder = 'مقدار ' + v;\r\n          let isD1 = v.startsWith('D1_ID_');\r\n          html += '<div class=\"mb-3\">' +\r\n            '<div class=\"flex items-center justify-between mb-1\">' +\r\n              '<label class=\"text-xs text-slate-400 font-mono\">' + v + '</label>' +\r\n              '<button type=\"button\" onclick=\"autoFillVar(\\'' + v + '\\')\" class=\"text-[11px] text-indigo-400 hover:text-indigo-300\">🎲 مقدار خودکار</button>' +\r\n            '</div>' +\r\n            '<input type=\"text\" id=\"var-' + v + '\" placeholder=\"' + (isD1 ? 'شناسه دیتابیس D1 یا خالی برای ساخت خودکار' : placeholder) + '\" class=\"w-full bg-slate-900 border border-slate-700 rounded-xl p-2.5 text-sm text-slate-200 outline-none\">' +\r\n          '</div>';\r\n        });\r\n        html += '</div>';\r\n      }\r\n\r\n      form.innerHTML = html;\r\n      document.getElementById('deploy-modal').classList.remove('hidden');\r\n    }\r\n\r\n    function closeDeployModal() {\r\n      document.getElementById('deploy-modal').classList.add('hidden');\r\n    }\r\n\r\n    function autoFillVar(varName) {\r\n      const input = document.getElementById('var-' + varName);\r\n      if (!input) return;\r\n      if (varName === 'UUID' || varName === 'uuid') {\r\n        input.value = crypto.randomUUID();\r\n      } else if (varName.startsWith('D1_ID_')) {\r\n        input.value = 'auto';\r\n      } else if (varName === 'AES_KEY') {\r\n        input.value = Array.from(crypto.getRandomValues(new Uint8Array(16))).map(b => b.toString(16).padStart(2, '0')).join('');\r\n      } else if (varName === 'WEBHOOK_SECRET' || varName === 'SECRET_SALT') {\r\n        input.value = Math.random().toString(36).substring(2, 14);\r\n      } else if (varName === 'PROXY_IP' || varName === 'PROXYIP' || varName === 'proxyip') {\r\n        input.value = 'speed.cloudflare.com';\r\n      } else if (varName === 'SUB_PATH') {\r\n        input.value = '/sub/' + Math.random().toString(36).substring(2, 8);\r\n      } else {\r\n        input.value = Math.random().toString(36).substring(2, 10);\r\n      }\r\n    }\r\n\r\n    async function executeDeployFromWeb() {\r\n      if (!activePreset) return;\r\n      const accIdx = parseInt(document.getElementById('deploy-acc-idx').value, 10);\r\n      const workerName = document.getElementById('deploy-worker-name').value.trim();\r\n\r\n      if (!workerName) {\r\n        alert('لطفاً نام پروژه را وارد کنید.');\r\n        return;\r\n      }\r\n\r\n      const vars = {};\r\n      if (activePreset.vars) {\r\n        activePreset.vars.forEach(v => {\r\n          const el = document.getElementById('var-' + v);\r\n          if (el) vars[v] = el.value.trim();\r\n        });\r\n      }\r\n\r\n      const btn = document.getElementById('btn-submit-deploy');\r\n      btn.disabled = true;\r\n      btn.innerHTML = '<span>⏳ در حال استقرار...</span>';\r\n\r\n      try {\r\n        const res = await fetch('/api/deploy', {\r\n          method: 'POST',\r\n          headers: { 'Content-Type': 'application/json' },\r\n          body: JSON.stringify({\r\n            accIdx,\r\n            presetId: activePreset.id,\r\n            workerName,\r\n            vars\r\n          })\r\n        });\r\n        const data = await res.json();\r\n        if (data.success) {\r\n          closeDeployModal();\r\n          showDeploySuccessModal(workerName, data.url, data.finalVars, activePreset);\r\n          loadLogs();\r\n        } else {\r\n          showAlert('❌ خطا در استقرار: ' + (data.error || 'خطای نامشخص'), 'error');\r\n        }\r\n      } catch (err) {\r\n        showAlert('❌ خطا در ارتباط با سرور: ' + err.message, 'error');\r\n      } finally {\r\n        btn.disabled = false;\r\n        btn.innerHTML = '<span>🚀 آغاز استقرار</span>';\r\n      }\r\n    }\r\n\r\n    async function loadWorkersList() {\r\n      const select = document.getElementById('workers-account-select');\r\n      const tbody = document.getElementById('workers-table-body');\r\n      if (!select || !select.value) {\r\n        tbody.innerHTML = '<tr><td colspan=\"5\" class=\"p-6 text-center text-slate-500\">حسابی انتخاب نشده است.</td></tr>';\r\n        return;\r\n      }\r\n\r\n      const accIdx = parseInt(select.value, 10);\r\n      tbody.innerHTML = '<tr><td colspan=\"5\" class=\"p-6 text-center text-slate-400\">⏳ در حال دریافت لیست ورکرها از کلادفلر...</td></tr>';\r\n\r\n      try {\r\n        const res = await fetch('/api/workers?accIdx=' + accIdx);\r\n        const workers = await res.json();\r\n        if (!Array.isArray(workers) || workers.length === 0) {\r\n          tbody.innerHTML = '<tr><td colspan=\"5\" class=\"p-6 text-center text-slate-500\">هیچ ورکری در این اکانت یافت نشد.</td></tr>';\r\n          return;\r\n        }\r\n\r\n        tbody.innerHTML = workers.map((w, idx) => {\r\n          let rawSub = (globalAccounts[accIdx] && globalAccounts[accIdx].subdomain) ? globalAccounts[accIdx].subdomain.trim().replace(/^\\.+|\\.+$/g, \"\") : \"\";\r\n          let baseDomain = rawSub ? (rawSub.endsWith(\"workers.dev\") ? rawSub : rawSub + \".workers.dev\") : \"workers.dev\";\r\n          let workerUrl = \"https://\" + w.id + \".\" + baseDomain;\r\n          return '<tr class=\"border-b border-slate-800/60 hover:bg-slate-900/40 transition\">' +\r\n            '<td class=\"p-3 text-slate-500\">' + (idx + 1) + '</td>' +\r\n            '<td class=\"p-3 font-medium text-white font-mono\">' + w.id + '</td>' +\r\n            '<td class=\"p-3 text-xs text-slate-400\">' + new Date(w.modified_on).toLocaleDateString('fa-IR') + '</td>' +\r\n            '<td class=\"p-3 text-xs text-indigo-400 font-mono\"><a href=\"' + workerUrl + '\" target=\"_blank\" class=\"hover:underline\">مشاهده ↗</a></td>' +\r\n            '<td class=\"p-3 text-center\">' +\r\n              '<div class=\"flex items-center justify-center gap-2\">' +\r\n                '<button onclick=\"openBindingsModal(' + accIdx + ', \\'' + w.id + '\\')\" class=\"px-2.5 py-1 bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs rounded-lg transition\">⚙️ بایندینگ‌ها</button>' +\r\n                '<button onclick=\"downloadWorkerCodeWeb(' + accIdx + ', \\'' + w.id + '\\')\" class=\"px-2.5 py-1 bg-indigo-950/60 hover:bg-indigo-900/60 text-indigo-300 border border-indigo-800/40 text-xs rounded-lg transition\">📥 دانلود کد</button>' +\r\n                '<button onclick=\"deleteWorkerWeb(' + accIdx + ', \\'' + w.id + '\\')\" class=\"px-2.5 py-1 bg-rose-950/40 hover:bg-rose-900/40 text-rose-300 border border-rose-800/40 text-xs rounded-lg transition\">🗑️ حذف</button>' +\r\n              '</div>' +\r\n            '</td>' +\r\n          '</tr>';\r\n        }).join('');\r\n      } catch (err) {\r\n        tbody.innerHTML = '<tr><td colspan=\"5\" class=\"p-6 text-center text-rose-400\">خطا در دریافت اطلاعات: ' + err.message + '</td></tr>';\r\n      }\r\n    }\r\n\r\n    async function downloadWorkerCodeWeb(accIdx, workerName) {\r\n      try {\r\n        const res = await fetch('/api/worker-source?accIdx=' + accIdx + '&name=' + workerName);\r\n        const code = await res.text();\r\n        const blob = new Blob([code], { type: 'application/javascript' });\r\n        const url = URL.createObjectURL(blob);\r\n        const a = document.createElement('a');\r\n        a.href = url;\r\n        a.download = workerName + '.js';\r\n        document.body.appendChild(a);\r\n        a.click();\r\n        document.body.removeChild(a);\r\n        URL.revokeObjectURL(url);\r\n        showAlert('✅ سورس‌کد ورکر با موفقیت دانلود شد.', 'success');\r\n      } catch (err) {\r\n        showAlert('❌ خطا در دریافت سورس‌کد: ' + err.message, 'error');\r\n      }\r\n    }\r\n\r\n    async function deleteWorkerWeb(accIdx, workerName) {\r\n      if (!confirm('آیا مطمئن هستید که می‌خواهید ورکر ' + workerName + ' را حذف کنید؟')) return;\r\n      const cleanBindings = confirm('آیا می‌خواهید منابع متصل به این ورکر (فضاهای KV و دیتابیس‌های اختصاصی D1) نیز حذف شوند؟\\n\\n[OK]: حذف ورکر + منابع متصل\\n[Cancel]: فقط حذف خود ورکر و نگه‌داری منابع');\r\n      try {\r\n        const res = await fetch('/api/workers?accIdx=' + accIdx + '&name=' + encodeURIComponent(workerName) + '&cleanBindings=' + cleanBindings, { method: 'DELETE' });\r\n        const data = await res.json();\r\n        if (data.success) {\r\n          showAlert('✅ ورکر ' + workerName + ' با موفقیت حذف شد.', 'success');\r\n          loadWorkersList();\r\n          loadLogs();\r\n        } else {\r\n          showAlert('❌ خطا در حذف ورکر: ' + (data.error || ''), 'error');\r\n        }\r\n      } catch (err) {\r\n        showAlert('❌ خطا در حذف: ' + err.message, 'error');\r\n      }\r\n    }\r\n\r\n    async function openBindingsModal(accIdx, workerName) {\r\n      currentBindingsContext = { accIdx, workerName };\r\n      document.getElementById('modal-bindings-title').textContent = 'مدیریت بایندینگ‌های ' + workerName;\r\n      const body = document.getElementById('modal-bindings-body');\r\n      body.innerHTML = '<p class=\"text-xs text-slate-400 text-center p-4\">⏳ در حال دریافت بایندینگ‌ها...</p>';\r\n      document.getElementById('bindings-modal').classList.remove('hidden');\r\n\r\n      try {\r\n        const res = await fetch('/api/worker-bindings?accIdx=' + accIdx + '&name=' + workerName);\r\n        const data = await res.json();\r\n        const bindings = data.bindings || [];\r\n\r\n        if (bindings.length === 0) {\r\n          body.innerHTML = '<p class=\"text-xs text-slate-500 text-center p-4\">هیچ بایندینگی برای این ورکر ثبت نشده است.</p>';\r\n          return;\r\n        }\r\n\r\n        body.innerHTML = bindings.map((b, idx) => {\r\n          return '<div class=\"glass-card rounded-xl p-3 flex items-center justify-between text-xs border border-slate-800\">' +\r\n            '<div>' +\r\n              '<span class=\"font-bold text-white font-mono\">' + b.name + '</span>' +\r\n              '<span class=\"text-slate-400 mr-2\">(' + b.type + ')</span>' +\r\n              '<p class=\"text-slate-500 font-mono text-[11px] mt-1\">' + (b.namespace_id || b.database_id || b.text || '(مقدار رمز)') + '</p>' +\r\n            '</div>' +\r\n            '<button onclick=\"deleteSingleBindingWeb(' + idx + ')\" class=\"text-rose-400 hover:text-rose-300 px-2 py-1 bg-rose-950/40 rounded border border-rose-800/40 transition\">حذف بایندینگ</button>' +\r\n          '</div>';\r\n        }).join('');\r\n      } catch (err) {\r\n        body.innerHTML = '<p class=\"text-xs text-rose-400 text-center p-4\">خطا: ' + err.message + '</p>';\r\n      }\r\n    }\r\n\r\n    function closeBindingsModal() {\r\n      document.getElementById('bindings-modal').classList.add('hidden');\r\n    }\r\n\r\n    async function deleteSingleBindingWeb(bindingIdx) {\r\n      if (!currentBindingsContext) return;\r\n      if (!confirm('آیا از حذف این بایندینگ مطمئن هستید؟')) return;\r\n      try {\r\n        const res = await fetch('/api/worker-bindings?accIdx=' + currentBindingsContext.accIdx + '&name=' + currentBindingsContext.workerName + '&idx=' + bindingIdx, { method: 'DELETE' });\r\n        const data = await res.json();\r\n        if (data.success) {\r\n          showAlert('✅ بایندینگ با موفقیت حذف شد.', 'success');\r\n          openBindingsModal(currentBindingsContext.accIdx, currentBindingsContext.workerName);\r\n          loadLogs();\r\n        } else {\r\n          showAlert('❌ خطا در حذف: ' + (data.error || ''), 'error');\r\n        }\r\n      } catch (err) {\r\n        showAlert('❌ خطا: ' + err.message, 'error');\r\n      }\r\n    }\r\n\r\n    async function deleteAllBindingsWeb() {\r\n      if (!currentBindingsContext) return;\r\n      if (!confirm('آیا مطمئن هستید که می‌خواهید تمامی بایندینگ‌های این ورکر را یکجا پاک کنید؟')) return;\r\n      try {\r\n        const res = await fetch('/api/worker-bindings?accIdx=' + currentBindingsContext.accIdx + '&name=' + currentBindingsContext.workerName + '&all=true', { method: 'DELETE' });\r\n        const data = await res.json();\r\n        if (data.success) {\r\n          showAlert('✅ تمامی بایندینگ‌ها حذف شدند.', 'success');\r\n          closeBindingsModal();\r\n          loadLogs();\r\n        } else {\r\n          showAlert('❌ خطا: ' + (data.error || ''), 'error');\r\n        }\r\n      } catch (err) {\r\n        showAlert('❌ خطا: ' + err.message, 'error');\r\n      }\r\n    }\r\n\r\n    function openAddAccountModal() {\r\n      document.getElementById('input-cf-token').value = '';\r\n      document.getElementById('add-account-modal').classList.remove('hidden');\r\n    }\r\n\r\n    function closeAddAccountModal() {\r\n      document.getElementById('add-account-modal').classList.add('hidden');\r\n    }\r\n\r\n    async function saveNewAccountWeb() {\r\n      const token = document.getElementById('input-cf-token').value.trim();\r\n      if (!token) {\r\n        alert('لطفاً توکن را وارد کنید.');\r\n        return;\r\n      }\r\n\r\n      const btn = document.getElementById('btn-save-account');\r\n      btn.disabled = true;\r\n      btn.innerHTML = '<span>⏳ در حال بررسی مجوزها...</span>';\r\n\r\n      try {\r\n        const res = await fetch('/api/accounts', {\r\n          method: 'POST',\r\n          headers: { 'Content-Type': 'application/json' },\r\n          body: JSON.stringify({ token })\r\n        });\r\n        const data = await res.json();\r\n        if (data.success) {\r\n          closeAddAccountModal();\r\n          showAlert('✅ حساب کلادفلر با موفقیت اضافه شد!', 'success');\r\n          await loadAccounts();\r\n          loadLogs();\r\n        } else {\r\n          showAlert('❌ ' + (data.error || 'خطا در احراز هویت توکن'), 'error');\r\n        }\r\n      } catch (err) {\r\n        showAlert('❌ خطا در ارتباط: ' + err.message, 'error');\r\n      } finally {\r\n        btn.disabled = false;\r\n        btn.innerHTML = '<span>تایید و اتصال</span>';\r\n      }\r\n    }\r\n\r\n    async function deleteAccountWeb(idx) {\r\n      if (!confirm('آیا از حذف این حساب اطمینان دارید؟')) return;\r\n      try {\r\n        const res = await fetch('/api/accounts?idx=' + idx, { method: 'DELETE' });\r\n        const data = await res.json();\r\n        if (data.success) {\r\n          showAlert('✅ حساب کلادفلر حذف شد.', 'success');\r\n          await loadAccounts();\r\n          loadLogs();\r\n        }\r\n      } catch (err) {\r\n        showAlert('❌ خطا: ' + err.message, 'error');\r\n      }\r\n    }\r\n\r\n    async function refreshSubdomainWeb(idx) {\r\n      try {\r\n        const res = await fetch('/api/refresh-subdomain?idx=' + idx, { method: 'POST' });\r\n        const data = await res.json();\r\n        if (data.success) {\r\n          showAlert('✅ ساب‌دامین استعلام شد: ' + data.subdomain, 'success');\r\n          await loadAccounts();\r\n        } else {\r\n          showAlert('❌ خطا در استعلام: ' + (data.error || ''), 'error');\r\n        }\r\n      } catch (err) {\r\n        showAlert('❌ خطا: ' + err.message, 'error');\r\n      }\r\n    }\r\n\r\n    async function refreshPresetsCache() {\r\n      const icon = document.getElementById('cache-icon');\r\n      icon.classList.add('animate-spin');\r\n      try {\r\n        const res = await fetch('/api/refresh-cache', { method: 'POST' });\r\n        const data = await res.json();\r\n        if (data.success) {\r\n          showAlert('✅ تمام ۱۹ قالب با موفقیت از گیت‌هاب دانلود و کش شدند.', 'success');\r\n          loadLogs();\r\n        } else {\r\n          showAlert('❌ خطا در کش کردن قالب‌ها: ' + (data.error || ''), 'error');\r\n        }\r\n      } catch (err) {\r\n        showAlert('❌ خطا در ارتباط: ' + err.message, 'error');\r\n      } finally {\r\n        icon.classList.remove('animate-spin');\r\n      }\r\n    }\r\n\r\n    async function loadLogs() {\r\n      const tbody = document.getElementById('logs-table-body');\r\n      try {\r\n        const res = await fetch('/api/logs');\r\n        const logs = await res.json();\r\n        if (!Array.isArray(logs) || logs.length === 0) {\r\n          tbody.innerHTML = '<tr><td colspan=\"3\" class=\"p-6 text-center text-slate-500\">هیچ لاگی ثبت نشده است.</td></tr>';\r\n          return;\r\n        }\r\n\r\n        tbody.innerHTML = logs.map(l => {\r\n          let badgeClass = 'bg-slate-800 text-slate-300';\r\n          if (l.type === 'error') badgeClass = 'bg-rose-950 text-rose-300 border border-rose-800/40';\r\n          if (l.type === 'warning') badgeClass = 'bg-amber-950 text-amber-300 border border-amber-800/40';\r\n          if (l.type === 'info') badgeClass = 'bg-indigo-950 text-indigo-300 border border-indigo-800/40';\r\n\r\n          return '<tr class=\"border-b border-slate-800/40 hover:bg-slate-900/30 transition\">' +\r\n            '<td class=\"p-3 text-slate-400\">' + l.timestamp + '</td>' +\r\n            '<td class=\"p-3\"><span class=\"px-2 py-0.5 rounded text-[10px] uppercase font-bold ' + badgeClass + '\">' + l.type + '</span></td>' +\r\n            '<td class=\"p-3 text-slate-200 break-all\">' + l.message + '</td>' +\r\n          '</tr>';\r\n        }).join('');\r\n      } catch (err) {\r\n        tbody.innerHTML = '<tr><td colspan=\"3\" class=\"p-6 text-center text-rose-400\">خطا در بارگذاری لاگ‌ها: ' + err.message + '</td></tr>';\r\n      }\r\n    }\r\n\r\n    window.addEventListener('DOMContentLoaded', init);\r\n  \r\n    function openPresetInfoModal(presetId) {\r\n      const preset = globalPresets ? globalPresets.find(p => p.id === presetId) : null;\r\n      if (!preset) return;\r\n\r\n      const modal = document.getElementById('preset-info-modal');\r\n      const content = document.getElementById('preset-info-content');\r\n      if (!modal || !content) return;\r\n\r\n      let featuresHtml = '';\r\n      if (preset.features && preset.features.length > 0) {\r\n        featuresHtml = '<div class=\"mt-4\"><h4 class=\"text-xs font-bold text-slate-300 mb-2 flex items-center gap-1.5\">✨ امکانات و قابلیت‌ها:</h4><ul class=\"space-y-1.5 text-xs text-slate-300 list-disc list-inside bg-slate-900/60 p-3 rounded-xl border border-slate-800/80\">';\r\n        preset.features.forEach(f => {\r\n          featuresHtml += '<li>' + f + '</li>';\r\n        });\r\n        featuresHtml += '</ul></div>';\r\n      }\r\n\r\n      let panelInfoHtml = '';\r\n      if (preset.panelInfo && preset.panelInfo.path && preset.panelInfo.path !== '/') {\r\n        panelInfoHtml = '<div class=\"mt-4 p-3 bg-indigo-950/40 border border-indigo-800/50 rounded-xl text-xs text-indigo-200\">' +\r\n          '<h4 class=\"font-bold text-indigo-300 mb-1.5 flex items-center gap-1.5\">🖥️ مشخصات ورود به پنل:</h4>' +\r\n          '<div class=\"space-y-1 font-mono text-[11px]\">' +\r\n            '<div>آدرس پنل: <span class=\"text-emerald-400 font-bold\">' + preset.panelInfo.path + '</span></div>' +\r\n            '<div>نام کاربری: <span class=\"text-emerald-400 font-bold\">' + (preset.panelInfo.defaultUser || 'تعیین در اولین ورود') + '</span></div>' +\r\n            '<div>رمز عبور: <span class=\"text-emerald-400 font-bold\">' + (preset.panelInfo.defaultPass || 'تعیین در اولین ورود') + '</span></div>' +\r\n          '</div>' +\r\n        '</div>';\r\n      }\r\n\r\n      content.innerHTML = '<div class=\"flex items-center justify-between mb-4 border-b border-slate-800 pb-3\">' +\r\n        '<div>' +\r\n          '<div class=\"flex items-center gap-2 mb-1\">' +\r\n            '<span class=\"px-2 py-0.5 rounded text-[10px] font-medium bg-indigo-950 text-indigo-300 border border-indigo-800/60\">' + getCatTitle(preset.category) + '</span>' +\r\n            '<span class=\"text-xs text-slate-500 font-mono\">#' + preset.id + '</span>' +\r\n          '</div>' +\r\n          '<h3 class=\"text-lg font-bold text-white\">' + preset.name + '</h3>' +\r\n        '</div>' +\r\n        '<button onclick=\"closePresetInfoModal()\" class=\"text-slate-400 hover:text-white text-2xl leading-none\">&times;</button>' +\r\n      '</div>' +\r\n      '<div class=\"space-y-3 text-right max-h-[65vh] overflow-y-auto px-1\">' +\r\n        (preset.summary ? '<p class=\"text-xs font-medium text-indigo-300 bg-indigo-950/30 p-2.5 rounded-xl border border-indigo-800/30\">' + preset.summary + '</p>' : '') +\r\n        '<div class=\"text-xs text-slate-300 leading-relaxed\">' +\r\n          '<h4 class=\"text-xs font-bold text-slate-200 mb-1\">📝 توضیحات و عملکرد:</h4>' +\r\n          '<p class=\"text-slate-400 leading-relaxed\">' + preset.description + '</p>' +\r\n        '</div>' +\r\n        featuresHtml +\r\n        (preset.useCase ? '<div class=\"mt-4\"><h4 class=\"text-xs font-bold text-slate-300 mb-1 flex items-center gap-1.5\">🎯 کاربرد اصلی:</h4><p class=\"text-xs text-slate-400 leading-relaxed bg-slate-900/40 p-2.5 rounded-xl border border-slate-800/60\">' + preset.useCase + '</p></div>' : '') +\r\n        panelInfoHtml +\r\n        (preset.url ? '<div class=\"mt-3 pt-2 text-[11px] text-slate-500 flex items-center justify-between border-t border-slate-800\"><span>منبع سورس‌کد:</span><a href=\"' + preset.url + '\" target=\"_blank\" class=\"text-indigo-400 hover:underline font-mono truncate max-w-[280px]\">مشاهده سورس گیت‌هاب ↗</a></div>' : '') +\r\n      '</div>' +\r\n      '<div class=\"mt-6 pt-3 border-t border-slate-800 flex items-center justify-between gap-3\">' +\r\n        '<button onclick=\"closePresetInfoModal()\" class=\"px-4 py-2 bg-slate-800 hover:bg-slate-700 text-slate-300 text-xs rounded-xl font-medium transition\">بستن</button>' +\r\n        '<button onclick=\"closePresetInfoModal(); openDeployModal(\\'' + preset.id + '\\');\" class=\"px-5 py-2 bg-indigo-600 hover:bg-indigo-500 text-white text-xs rounded-xl font-medium shadow-md shadow-indigo-600/20 transition flex items-center gap-1.5\">استقرار این ورکر 🚀</button>' +\r\n      '</div>';\r\n\r\n      modal.classList.remove('hidden');\r\n    }\r\n\r\n    function closePresetInfoModal() {\r\n      const modal = document.getElementById('preset-info-modal');\r\n      if (modal) modal.classList.add('hidden');\r\n    }\r\n  \r\n  </script>\r\n\r\n  <!-- PRESET INFO MODAL -->\r\n  <div id=\"preset-info-modal\" class=\"fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-950/80 backdrop-blur-sm hidden\">\r\n    <div id=\"preset-info-content\" class=\"glass-card max-w-xl w-full rounded-2xl p-6 shadow-2xl border border-indigo-500/30 text-right\">\r\n      <!-- Injected via openPresetInfoModal -->\r\n    </div>\r\n  </div>\r\n\r\n</body>\r\n</html>\r\n";
}



// --- CONSTANTS & CONFIGURATION ---
const DEFAULT_COMPATIBILITY_DATE = "2024-09-23";

// --- SANITIZE STRINGS FOR LOGGING (ZERO SECRET LEAKAGE) ---
function sanitizeForLog(str) {
  if (typeof str !== "string") return String(str ?? "");
  return str
    .replace(/(Bearer\s+)[a-zA-Z0-9_.-]{16,}/gi, "$1••••••••")
    .replace(/(token=)[a-zA-Z0-9_.-]{16,}/gi, "$1••••••••")
    .replace(/(bot[0-9]+:)[a-zA-Z0-9_-]{20,}/gi, "bot••••••••")
    .replace(/(password=|pswd=|secret=)([^&\s]{4,})/gi, "$1••••••••")
    .replace(/(AES_KEY|WEBHOOK_SECRET|SECRET_SALT|ADMIN_PASSWORD):\s*['"]?[a-zA-Z0-9_.-]{8,}['"]?/gi, "$1: [CONFIGURED]");
}

// --- TIMEOUT FETCH UTILITY ---
async function fetchWithTimeout(url, options = {}, timeoutMs = 25000) {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), timeoutMs);
  try {
    const res = await fetch(url, { ...options, signal: controller.signal });
    clearTimeout(timeoutId);
    return res;
  } catch (err) {
    clearTimeout(timeoutId);
    if (err.name === "AbortError") {
      throw new Error(`درخواست به سرور به دلیل طولانی شدن زمان (تایم‌اوت ${Math.round(timeoutMs / 1000)} ثانیه) لغو شد.`);
    }
    throw err;
  }
}

// --- SMART, RECOGNIZABLE & ANTI-FILTERING SAFE WORKER & PAGES NAME GENERATOR ---
const SENSITIVE_KEYWORDS = [
  "vpn", "vless", "vmess", "trojan", "shadowsocks", "shadowtls",
  "proxy", "proxies", "sub", "subs", "subscription",
  "filter", "antifilter", "bypass", "censor", "censorship",
  "warp", "tuic", "hysteria", "hy2", "wireguard", "v2ray", "xray", "singbox"
];

const PRESET_SAFE_IDENTIFIERS = {
  iptv_player: "iptv",
  irnova: "irnova",
  nahan: "nahan",
  edgetunnel: "edgetunnel",
  netra_panel: "netra-panel",
  cf_proxy_eooce: "eooce-node",
  foxcloud: "foxcloud",
  emotional_damage: "emotional-damage",
  cf_vless_trojan_yongge: "cf-yongge",
  clashfa_mirror: "clashfa-mirror",
  mihomo_converter: "mihomo-convert",
  tg_proxy_assistant: "tg-assistant",
  iran_proxy: "iran-relay",
  "faceless-bot": "faceless-bot",
  clashfa_cf_deployer_bot: "clashfa-deployer",
  doh_4n0nymou3: "doh-4n0nymou3",
  doh_thegreatazizi: "doh-azizi",
  doh_code3_dev: "doh-code3",
  doh_seramo: "doh-seramo",
  hamed_panel: "hamed-panel",
  apex_panel: "apex-panel",
  telegram_shipper_bot: "shipper",
  proxygosha: "tg-gosha",
  seydi_webproxy: "tg-bridge"
};

function generateSafeWorkerName(preset, platform = "worker") {
  let base = "";
  if (preset && preset.id && PRESET_SAFE_IDENTIFIERS[preset.id]) {
    base = PRESET_SAFE_IDENTIFIERS[preset.id];
  } else if (preset && (preset.id || preset.name)) {
    let raw = (preset.id || preset.name).toLowerCase()
      .replace(/[^a-z0-9]+/g, "-")
      .replace(/^-+|-+$/g, "");
    let parts = raw.split("-").filter(p => p && !SENSITIVE_KEYWORDS.some(sw => p.includes(sw)));
    base = parts.join("-");
  }

  if (!base || base.length < 3) {
    base = (platform === "pages") ? "web-page" : "edge-worker";
  }

  if (platform === "pages" && !base.includes("page")) {
    base = base + "-page";
  }

  const randNum = Math.floor(100 + Math.random() * 900);
  return `${base}-${randNum}`.replace(/-+/g, "-").replace(/^-+|-+$/g, "");
}

// --- ROLLBACK NEWLY CREATED RESOURCES ON FAILURE ---
async function rollbackCreatedResources(token, accountId, createdResources = [], env = null) {
  if (!createdResources || createdResources.length === 0) return;
  for (const res of createdResources) {
    try {
      if (res.type === "kv") {
        await deleteKVNamespace(token, accountId, res.id);
        if (env) await logEvent(env, `Rollback: پاک‌سازی خودکار دیتابیس KV ناتمام ${res.name}`, "warning");
      } else if (res.type === "d1") {
        await deleteD1Database(token, accountId, res.id);
        if (env) await logEvent(env, `Rollback: پاک‌سازی خودکار دیتابیس D1 ناتمام ${res.name}`, "warning");
      }
    } catch (e) {
      console.warn("Rollback resource error:", e);
    }
  }
}

// --- OPTIMIZED CLOUDFLARE API LAYER ---
async function verifyCloudflareToken(token) {
  try {
    const res = await fetchWithTimeout("https://api.cloudflare.com/client/v4/accounts", {
      headers: { 
        "Authorization": `Bearer ${token}`
      }
    }, 15000);
    const data = await res.json();
    return data.success === true && data.result && data.result.length > 0;
  } catch (_) { 
    return false; 
  }
}

async function getCloudflareAccounts(token) {
  try {
    const res = await fetchWithTimeout("https://api.cloudflare.com/client/v4/accounts", {
      headers: { 
        "Authorization": `Bearer ${token}`
      }
    }, 15000);
    const data = await res.json();
    return data.success ? data.result : [];
  } catch (_) { 
    return []; 
  }
}

async function validateTokenPermissions(token, accountId) {
  const report = {
    workers: false,
    kv: false,
    d1: false,
    pages: false,
    account: false,
    subdomain: false,
    r2: false
  };

  // 1. Workers Scripts (and Environment Variables / Secrets)
  try {
    const resWrk = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/workers/scripts`, {
      headers: { "Authorization": `Bearer ${token}` }
    }, 12000);
    const dataWrk = await resWrk.json();
    report.workers = dataWrk.success === true;
  } catch (_) {}

  // 2. Cloudflare Pages Projects
  try {
    const resPages = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/pages/projects`, {
      headers: { "Authorization": `Bearer ${token}` }
    }, 12000);
    const dataPages = await resPages.json();
    report.pages = dataPages.success === true;
  } catch (_) {}

  // 3. Workers KV Storage
  try {
    const resKv = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/storage/kv/namespaces`, {
      headers: { "Authorization": `Bearer ${token}` }
    }, 12000);
    const dataKv = await resKv.json();
    report.kv = dataKv.success === true;
  } catch (_) {}

  // 4. D1 Database
  try {
    const resD1 = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/d1/database`, {
      headers: { "Authorization": `Bearer ${token}` }
    }, 12000);
    const dataD1 = await resD1.json();
    report.d1 = dataD1.success === true;
  } catch (_) {}

  // 5. Account Settings & Details
  try {
    const resAcc = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}`, {
      headers: { "Authorization": `Bearer ${token}` }
    }, 12000);
    const dataAcc = await resAcc.json();
    report.account = dataAcc.success === true;
  } catch (_) {}

  // 6. Workers Subdomain
  try {
    const resSub = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/workers/subdomain`, {
      headers: { "Authorization": `Bearer ${token}` }
    }, 12000);
    const dataSub = await resSub.json();
    report.subdomain = dataSub.success === true;
  } catch (_) {}

  // 7. R2 Object Storage (Optional)
  try {
    const resR2 = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/r2/buckets`, {
      headers: { "Authorization": `Bearer ${token}` }
    }, 12000);
    const dataR2 = await resR2.json();
    report.r2 = dataR2.success === true;
  } catch (_) {}

  return report;
}

// Resilient KV Namespace Creator (Handles Duplicate Titles Automatically)
async function createKVNamespace(token, accountId, title) {
  try {
    const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/storage/kv/namespaces`, {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${token}`,
        "Content-Type": "application/json"
      },
      body: JSON.stringify({ title })
    }, 20000);

    const data = await res.json();
    if (data.success && data.result && data.result.id) {
      return data.result.id;
    }

    const errMsg = (data.errors?.[0]?.message || "").toLowerCase();
    const errCode = data.errors?.[0]?.code;

    // Handle "a namespace with this account ID and title already exists"
    if (errMsg.includes("already exists") || errCode === 10014) {
      const listRes = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/storage/kv/namespaces?per_page=100`, {
        headers: { "Authorization": `Bearer ${token}` }
      }, 20000);
      const listData = await listRes.json();
      if (listData.success && Array.isArray(listData.result)) {
        const found = listData.result.find(ns => ns.title === title);
        if (found && found.id) {
          return found.id;
        }
      }

      // If not matched directly, create with unique random suffix
      const altTitle = `${title.substring(0, 50)}-${generateRandomString(CharsetAlphaNumeric, 4)}`;
      const altRes = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/storage/kv/namespaces`, {
        method: "POST",
        headers: {
          "Authorization": `Bearer ${token}`,
          "Content-Type": "application/json"
        },
        body: JSON.stringify({ title: altTitle })
      }, 20000);
      const altData = await altRes.json();
      if (altData.success && altData.result?.id) {
        return altData.result.id;
      }
    }

    throw new Error(data.errors?.[0]?.message || "Failed to create KV Namespace.");
  } catch (err) {
    throw err;
  }
}

// Delete KV Namespace by ID
async function deleteKVNamespace(token, accountId, namespaceId) {
  try {
    const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/storage/kv/namespaces/${namespaceId}`, {
      method: "DELETE",
      headers: { "Authorization": `Bearer ${token}` }
    }, 15000);
    const data = await res.json();
    return data.success === true;
  } catch (_) {
    return false;
  }
}

// Resilient D1 Database Creator (Handles Duplicate Names Automatically)
async function createD1Database(token, accountId, name) {
  const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/d1/database`, {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${token}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({ name })
  }, 20000);

  const data = await res.json();
  if (data.success && data.result && data.result.uuid) {
    return data.result.uuid;
  }

  const errMsg = (data.errors?.[0]?.message || "").toLowerCase();
  const errCode = data.errors?.[0]?.code;
  if (errMsg.includes("already exists") || errCode === 7401) {
    const listRes = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/d1/database?name=${encodeURIComponent(name)}`, {
      headers: { "Authorization": `Bearer ${token}` }
    }, 20000);
    const listData = await listRes.json();
    if (listData.success && Array.isArray(listData.result)) {
      const found = listData.result.find(db => db.name === name);
      if (found && found.uuid) {
        return found.uuid;
      }
    }
  }

  throw new Error(data.errors?.[0]?.message || "Failed to create D1 Database.");
}

// Delete D1 Database by ID
async function deleteD1Database(token, accountId, databaseId) {
  try {
    const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/d1/database/${databaseId}`, {
      method: "DELETE",
      headers: { "Authorization": `Bearer ${token}` }
    }, 15000);
    const data = await res.json();
    return data.success === true;
  } catch (_) {
    return false;
  }
}

async function executeD1Statements(token, accountId, databaseId, sql) {
  if (!sql || !sql.trim()) return { success: true, executed: 0, failed: 0, errors: [] };

  // 1. Try single fast bulk query (Cloudflare D1 natively supports multi-statement batching in <6s)
  try {
    const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/d1/database/${databaseId}/query`, {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${token}`,
        "Content-Type": "application/json"
      },
      body: JSON.stringify({ sql: sql })
    }, 25000);
    const data = await res.json();
    if (data.success) {
      const executed = Array.isArray(data.result) ? data.result.length : 1;
      return { success: true, executed, failed: 0, errors: [] };
    }
    console.warn("D1 bulk query returned errors, falling back to statement-by-statement: ", data.errors?.[0]?.message);
  } catch (err) {
    console.warn("D1 bulk query failed with exception, falling back: ", err.message);
  }

  // 2. Fallback: Split by semicolon and execute statement by statement
  const statements = sql
    .split(";")
    .map(s => s.trim())
    .filter(s => s.length > 0);

  const report = { success: true, executed: 0, failed: 0, errors: [] };
  for (const stmt of statements) {
    try {
      const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/d1/database/${databaseId}/query`, {
        method: "POST",
        headers: {
          "Authorization": `Bearer ${token}`,
          "Content-Type": "application/json"
        },
        body: JSON.stringify({ sql: stmt })
      }, 10000);
      const data = await res.json();
      if (!data.success) {
        report.failed++;
        report.errors.push(data.errors?.[0]?.message || "Query statement failed");
        console.warn(`D1 execution warning on statement: ${stmt.substring(0, 30)} - ${data.errors?.[0]?.message}`);
      } else {
        report.executed++;
      }
    } catch (e) {
      report.failed++;
      report.errors.push(e.message);
      console.warn("D1 execute error: ", e.message);
    }
  }

  if (report.failed > 0 && report.executed === 0) {
    report.success = false;
    throw new Error(`خطا در اجرای ساختار جداول دیتابیس D1: ${report.errors.join(", ")}`);
  }
  return report;
}

// Code Cache & Preset Fetcher with Smart 12-Hour Freshness Window (Zero Cron Required)
const PRESET_CACHE_TTL_MS = 12 * 3600 * 1000; // 12 hours (refreshes 1-2 times daily automatically)

async function getPresetCode(preset, env = null, customUrl = null, forceRefresh = false) {
  const url = preset ? preset.url : customUrl;
  if (!url) throw new Error("آدرس سورس‌کد تعریف نشده است.");

  const cacheKey = `cache:code:${preset ? preset.id : "custom_" + Math.abs(hashCode(url))}`;
  const cacheTsKey = `cache:ts:${preset ? preset.id : "custom_" + Math.abs(hashCode(url))}`;

  let cachedCode = null;
  if (!forceRefresh && env && env.BOT_KV && preset) {
    try {
      const [cached, tsStr] = await Promise.all([
        env.BOT_KV.get(cacheKey),
        env.BOT_KV.get(cacheTsKey)
      ]);
      const cachedTs = parseInt(tsStr || "0", 10);
      const isFresh = (Date.now() - cachedTs) < PRESET_CACHE_TTL_MS;

      if (cached && isFresh) {
        return cached; // Still fresh (within 12 hours), return instantly!
      }
      if (cached) {
        cachedCode = cached; // Stale fallback preserved in case network fetch fails
      }
    } catch (_) {}
  }

  let res;
  try {
    res = await fetchWithTimeout(url, {
      headers: { "User-Agent": "ClashFa-Deployer-Bot" }
    }, 25000);
  } catch (err) {
    res = { ok: false, status: 0, statusText: err.message };
  }

  if (!res || !res.ok) {
    if (preset && preset.fallbackUrl) {
      try {
        res = await fetchWithTimeout(preset.fallbackUrl, {
          headers: { "User-Agent": "ClashFa-Deployer-Bot" }
        }, 25000);
      } catch (_) {}
    }
  }

  // If fetch failed but we have stale cached code, return the stale code gracefully!
  if ((!res || !res.ok) && cachedCode) {
    console.warn(`Using stale cache for ${preset?.id || url} due to network error: ${res?.statusText || "fetch failed"}`);
    return cachedCode;
  }

  if (!res || !res.ok) {
    throw new Error(`خطا در دانلود سورس‌کد (${res?.status || 0} ${res?.statusText || "Connection Error"})`);
  }

  let code = await res.text();
  if (!code || code.trim().length === 0) {
    if (cachedCode) return cachedCode;
    throw new Error("سورس‌کد دریافتی خالی است.");
  }

  // Ensure Service Worker format has registered event listeners
  if (!isESModule(code) && !code.includes("addEventListener") && code.includes("handleFetch")) {
    code += `\n\n// Auto-appended Cloudflare Workers event listeners\nif (typeof addEventListener !== "undefined") {\n  addEventListener("fetch", event => event.respondWith(handleFetch(event.request, event)));\n  if (typeof handleScheduled !== "undefined") {\n    addEventListener("scheduled", event => event.waitUntil(handleScheduled(event)));\n  }\n}\n`;
  }

  if (env && env.BOT_KV && preset) {
    // Save persistently without expirationTtl (no cron required, refreshed on traffic every 12h)
    try {
      await env.BOT_KV.put(cacheKey, code);
      await env.BOT_KV.put(cacheTsKey, Date.now().toString());
    } catch (_) {}
  }

  return code;
}

async function cacheAllPresets(env, forceRefresh = true) {
  if (!env || !env.BOT_KV) return;
  for (const p of PRESETS) {
    try {
      await getPresetCode(p, env, null, forceRefresh);
    } catch (_) {}
  }
  try {
    await env.BOT_KV.put("cache:last_auto_refresh", Date.now().toString());
  } catch (_) {}
}

function isESModule(code) {
  if (!code) return false;
  // 1. If the script explicitly defines a top-level export default or export as default, it MUST be an ES Module
  if (/(?:^|[;\n}])\s*export\s+default\b/m.test(code) || /(?:^|[;\n}])\s*export\s*\{[^}]*\bas\s+default\b/im.test(code)) {
    return true;
  }
  // 2. If the script explicitly registers fetch event listener, it is definitively a Service Worker
  if (/addEventListener\s*\(\s*['"]fetch['"]/.test(code)) {
    return false;
  }
  // 3. Otherwise, check for standard ES module export/import syntax
  return /(?:^|[;\n}])\s*export\s*\{/m.test(code) ||
         /(?:^|[;\n}])\s*import\s*\{/m.test(code) ||
         /(?:^|[;\n}])\s*import\s+[\w$*]+/m.test(code);
}

// Deploy Worker Script with Auto-Retry on Name Conflict (up to 3 attempts)
async function deployWorkerScript(token, accountId, scriptName, code, bindings = [], retryCount = 0, preset = null) {
  const isModule = isESModule(code);
  const formData = new FormData();
  
  const finalBindings = [...bindings];
  if (preset && Array.isArray(preset.aiBindings)) {
    for (const aiName of preset.aiBindings) {
      if (!finalBindings.some(b => b.name === aiName)) {
        finalBindings.push({ name: aiName, type: "ai" });
      }
    }
  }
  const metadata = {
    compatibility_date: (typeof COMPATIBILITY_DATE !== "undefined" ? COMPATIBILITY_DATE : DEFAULT_COMPATIBILITY_DATE),
    compatibility_flags: ["nodejs_compat"],
    bindings: finalBindings
  };
  if (preset && Array.isArray(preset.durableObjects) && preset.durableObjects.length > 0) {
    for (const doItem of preset.durableObjects) {
      if (!finalBindings.some(b => b.name === doItem.name)) {
        finalBindings.push({
          type: "durable_object_namespace",
          name: doItem.name,
          class_name: doItem.class_name
        });
      }
    }
    metadata.migrations = {
      new_sqlite_classes: preset.durableObjects.map(d => d.class_name),
      new_tag: "v1"
    };
  }

  if (isModule) {
    metadata.main_module = "worker.js";
    formData.append("metadata", JSON.stringify(metadata));
    formData.append("worker.js", new Blob([code], { type: "application/javascript+module" }), "worker.js");
  } else {
    metadata.body_part = "script";
    formData.append("metadata", JSON.stringify(metadata));
    formData.append("script", new Blob([code], { type: "application/javascript" }), "script");
  }

  const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/workers/scripts/${scriptName}`, {
    method: "PUT",
    headers: { 
      "Authorization": `Bearer ${token}`
    },
    body: formData
  }, 30000);

  const data = await res.json();
  if (!data.success) {
    const errMsg = (data.errors?.[0]?.message || "").toLowerCase();
    const errCode = data.errors?.[0]?.code;

    // If duplicate name or conflict, automatically generate a new safe name and retry
    if ((errMsg.includes("already exists") || errCode === 10009 || errCode === 10014) && retryCount < 3) {
      const newName = generateSafeWorkerName(preset, "worker");
      console.log(`Conflict for ${scriptName}. Retrying deploy with ${newName} (attempt ${retryCount + 1})...`);
      return await deployWorkerScript(token, accountId, newName, code, bindings, retryCount + 1, preset);
    }

    throw new Error(data.errors?.[0]?.message || "Failed to deploy Worker.");
  }
  return { ...data.result, deployedName: scriptName };
}

async function deleteWorkerScript(token, accountId, scriptName) {
  const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/workers/scripts/${scriptName}`, {
    method: "DELETE",
    headers: { 
      "Authorization": `Bearer ${token}`
    }
  }, 15000);
  const data = await res.json();
  if (!data.success) {
    throw new Error(data.errors?.[0]?.message || "Failed to delete worker script.");
  }
  return data.success;
}

async function getWorkerScriptCode(token, accountId, scriptName) {
  const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/workers/scripts/${scriptName}`, {
    headers: {
      "Authorization": `Bearer ${token}`
    }
  }, 20000);
  if (!res.ok) {
    throw new Error(`Failed to fetch worker script (${res.status})`);
  }
  return await res.text();
}

async function getWorkerSettings(token, accountId, scriptName) {
  const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/workers/scripts/${scriptName}/settings`, {
    headers: {
      "Authorization": `Bearer ${token}`
    }
  }, 15000);
  const data = await res.json();
  if (!data.success) {
    throw new Error(data.errors?.[0]?.message || "Failed to fetch Worker settings.");
  }
  return data.result;
}

async function updateWorkerBindings(token, accountId, scriptName, bindings) {
  const cleanedBindings = (bindings || []).map(b => {
    if (b.type === "kv_namespace") {
      return { name: b.name, type: "kv_namespace", namespace_id: b.namespace_id };
    } else if (b.type === "d1") {
      return { name: b.name, type: "d1", database_id: b.database_id };
    } else if (b.type === "plain_text") {
      return { name: b.name, type: "plain_text", text: b.text || "" };
    } else if (b.type === "secret_text") {
      return b.text ? { name: b.name, type: "secret_text", text: b.text } : null;
    }
    return b;
  }).filter(Boolean);

  const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/workers/scripts/${scriptName}/settings`, {
    method: "PATCH",
    headers: {
      "Authorization": `Bearer ${token}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({ bindings: cleanedBindings })
  }, 15000);
  const data = await res.json();
  if (!data.success) {
    throw new Error(data.errors?.[0]?.message || "Failed to update bindings.");
  }
  return data.success;
}

async function enableWorkerSubdomain(token, accountId, scriptName) {
  try {
    const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/workers/scripts/${scriptName}/subdomain`, {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${token}`,
        "Content-Type": "application/json"
      },
      body: JSON.stringify({ enabled: true })
    }, 15000);
    return res.ok;
  } catch (_) {
    return false;
  }
}

function deriveFallbackSubdomain(accountName, accountId = "") {
  if (!accountName) return "";
  let clean = typeof accountName === "object" && accountName !== null ? (accountName.name || accountName.email || "") : String(accountName || "");
  const accId = typeof accountName === "object" && accountName !== null ? (accountName.id || accountId) : accountId;

  if (clean.includes("'s Account")) {
    clean = clean.replace(/'s Account/gi, "");
  }
  if (clean.includes("@")) {
    clean = clean.split("@")[0];
  }

  // Cloudflare converts all non-alphanumeric separators (dots, underscores, pluses, spaces) into hyphens
  let base = clean.toLowerCase()
    .replace(/[^a-z0-9]+/g, "-")
    .replace(/-+/g, "-")
    .replace(/^-+|-+$/g, "");

  if (base.length > 32) {
    base = base.substring(0, 32).replace(/-+$/, "");
  }

  if (base && base.length >= 3) {
    return base;
  }

  return accId ? `acc-${accId.substring(0, 8)}` : "worker";
}

// Subdomain Resolution System
async function getWorkerSubdomain(token, accountId, env, accountName = "") {
  // 1. Check KV Cache with self-healing check
  if (env && env.BOT_KV) {
    const cached = await env.BOT_KV.get(`subdomain:${accountId}`);
    if (cached && cached.trim()) {
      const cleanCached = cached.trim().replace(/^\.+|\.+$/g, "");
      const nameStr = typeof accountName === "string" ? accountName : (accountName?.name || "");
      if (!cleanCached.includes("-") && (nameStr.includes(".") || nameStr.includes("-"))) {
        const liveSub = await refreshWorkerSubdomainLive(token, accountId, env);
        if (liveSub && liveSub.trim()) return liveSub.trim().replace(/^\.+|\.+$/g, "");
      }
      return cleanCached;
    }
  }

  // 2. Fetch Live from Cloudflare API
  const liveSub = await refreshWorkerSubdomainLive(token, accountId, env);
  if (liveSub && liveSub.trim()) return liveSub.trim().replace(/^\.+|\.+$/g, "");

  // 3. Derive Intelligent Fallback (e.g. Quentin.10.coldwater@atomicmail.io -> quentin-10-coldwater)
  if (accountName) {
    const fallbackSub = deriveFallbackSubdomain(accountName, accountId);
    if (env && env.BOT_KV && fallbackSub) {
      await env.BOT_KV.put(`subdomain:${accountId}`, fallbackSub);
    }
    return fallbackSub.replace(/^\.+|\.+$/g, "");
  }
  return "";
}

async function refreshWorkerSubdomainLive(token, accountId, env = null) {
  try {
    const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/workers/subdomain`, {
      headers: { 
        "Authorization": `Bearer ${token}`
      }
    }, 25000);
    const data = await res.json();
    if (data.success && data.result && data.result.subdomain) {
      const sub = data.result.subdomain.trim().replace(/^\.+|\.+$/g, "");
      if (env && env.BOT_KV) {
        await env.BOT_KV.put(`subdomain:${accountId}`, sub);
      }
      return sub;
    }
  } catch (err) {
    if (env) await logEvent(env, `هشدار در استعلام ساب‌دومین: ${sanitizeForLog(err.message)}`, "warning");
  }
  return "";
}

async function getWorkerCustomDomains(token, accountId, scriptName) {
  try {
    const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/workers/domains`, {
      headers: { "Authorization": `Bearer ${token}` }
    }, 12000);
    const data = await res.json();
    if (data.success && Array.isArray(data.result)) {
      return data.result
        .filter(d => !scriptName || d.service === scriptName)
        .map(d => d.hostname)
        .filter(Boolean);
    }
  } catch (_) {}
  return [];
}

async function getPagesCustomDomains(token, accountId, projectName) {
  try {
    const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/pages/projects/${projectName}/domains`, {
      headers: { "Authorization": `Bearer ${token}` }
    }, 12000);
    const data = await res.json();
    if (data.success && Array.isArray(data.result)) {
      return data.result.map(d => d.name).filter(Boolean);
    }
  } catch (_) {}
  return [];
}

// Universal Deployment URLs Resolver (Covers all scenarios: live subdomain, customized subdomain, custom domains, routes & Pages)
async function resolveDeploymentUrls(token, accountId, name, type, preset, vars, env, accountName = "") {
  let sub = "";

  if (type === "pages") {
    const defaultUrl = `https://${name}.pages.dev`;
    const pDomains = await getPagesCustomDomains(token, accountId, name);
    return {
      primaryUrl: defaultUrl,
      rawBaseUrl: defaultUrl,
      customUrls: pDomains.map(d => `https://${d}`),
      subdomain: name,
      pathSuffix: ""
    };
  }

  // Priority 1: Check live Cloudflare subdomain API (most authoritative source)
  sub = await refreshWorkerSubdomainLive(token, accountId, env);

  // Priority 2: Check KV cache if live API timed out or failed
  if (!sub || !sub.trim()) {
    if (env && env.BOT_KV && accountId) {
      sub = await env.BOT_KV.get(`subdomain:${accountId}`);
    }
  }

  // Priority 3: Derive intelligent fallback if live & KV are empty
  if (!sub || !sub.trim()) {
    sub = deriveFallbackSubdomain(accountName, accountId);
    if (sub && env && env.BOT_KV && accountId) {
      await env.BOT_KV.put(`subdomain:${accountId}`, sub);
    }
  }

  // Self-healing check: if cached sub has no hyphens but accountName had dots or hyphens
  if (sub) {
    const rawName = typeof accountName === "string" ? accountName : (accountName?.name || "");
    const cleanEmail = rawName.split("@")[0].replace(/'s Account/gi, "");
    if ((cleanEmail.includes(".") || cleanEmail.includes("-")) && !sub.includes("-")) {
      const reDerived = deriveFallbackSubdomain(accountName, accountId);
      if (reDerived && reDerived.includes("-")) {
        sub = reDerived;
        if (env && env.BOT_KV && accountId) {
          await env.BOT_KV.put(`subdomain:${accountId}`, sub);
        }
      }
    }
  }

  sub = sub ? sub.trim().replace(/^\.+|\.+$/g, "") : "";

  // Check for any Custom Domains bound to this worker script
  const wDomains = await getWorkerCustomDomains(token, accountId, name);

  const pathSuffix = preset ? resolvePathSuffix(preset, vars) : "";
  const rawBaseUrl = sub ? `https://${name}.${sub}.workers.dev` : `https://${name}.workers.dev`;
  const primaryUrl = `${rawBaseUrl}${pathSuffix}`;

  const customUrls = wDomains.map(d => `https://${d}${pathSuffix}`);

  return {
    rawBaseUrl,
    primaryUrl,
    customUrls,
    subdomain: sub,
    pathSuffix
  };
}

async function listWorkerScripts(token, accountId) {
  const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/workers/scripts`, {
    headers: { 
      "Authorization": `Bearer ${token}`
    }
  }, 20000);
  const data = await res.json();
  if (!data.success || !Array.isArray(data.result)) return [];
  return data.result.sort((a, b) => {
    const timeA = new Date(a.modified_on || a.created_on || 0).getTime();
    const timeB = new Date(b.modified_on || b.created_on || 0).getTime();
    return timeB - timeA;
  });
}

async function listPagesProjects(token, accountId) {
  const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/pages/projects`, {
    headers: { 
      "Authorization": `Bearer ${token}`
    }
  }, 15000);
  const data = await res.json();
  return data.success ? data.result : [];
}

async function getPagesProject(token, accountId, name) {
  const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/pages/projects/${name}`, {
    headers: { 
      "Authorization": `Bearer ${token}`
    }
  }, 15000);
  const data = await res.json();
  return data.success ? data.result : null;
}

// Create Pages Project with Auto-Retry on Name Conflict (up to 3 attempts)
async function createPagesProject(token, accountId, name, bindings, retryCount = 0) {
  const kvBindingsObj = {};
  const envVarsObj = {};

  bindings.forEach(b => {
    if (b.type === "kv_namespace") {
      kvBindingsObj[b.name] = { namespace_id: b.namespace_id };
    } else if (b.type === "plain_text") {
      envVarsObj[b.name] = { type: "plain_text", value: b.text };
    }
  });

  const payload = {
    name: name,
    production_branch: "main",
    deployment_configs: {
      production: {
        compatibility_date: (typeof COMPATIBILITY_DATE !== "undefined" ? COMPATIBILITY_DATE : DEFAULT_COMPATIBILITY_DATE),
        compatibility_flags: ["nodejs_compat"],
        kv_namespaces: kvBindingsObj,
        env_vars: envVarsObj
      }
    }
  };

  const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/pages/projects`, {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${token}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify(payload)
  }, 20000);

  const data = await res.json();
  if (!data.success) {
    if (data.errors?.[0]?.code === 8000000) {
      return await getPagesProject(token, accountId, name);
    }
    const errMsg = (data.errors?.[0]?.message || "").toLowerCase();
    if (errMsg.includes("already exists") && retryCount < 3) {
      const newName = generateSafeWorkerName(null, "pages");
      return await createPagesProject(token, accountId, newName, bindings, retryCount + 1);
    }
    throw new Error(data.errors?.[0]?.message || "Failed to create Pages.");
  }
  return { ...data.result, deployedName: name };
}

async function deployPagesAsset(token, accountId, projectName, code) {
  const formData = new FormData();
  formData.append("manifest", "{}");
  formData.append("branch", "main");
  formData.append("_worker.js", new Blob([code], { type: "application/javascript" }), "_worker.js");

  const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/pages/projects/${projectName}/deployments`, {
    method: "POST",
    headers: { 
      "Authorization": `Bearer ${token}`
    },
    body: formData
  }, 25000);

  const data = await res.json();
  if (!data.success) {
    throw new Error(data.errors?.[0]?.message || "Failed to deploy Pages assets.");
  }
  return data.result;
}

async function getPagesProjects(token, accountId) {
  try {
    const res = await fetchWithTimeout(`https://api.cloudflare.com/client/v4/accounts/${accountId}/pages/projects`, {
      headers: { "Authorization": `Bearer ${token}` }
    }, 15000);
    const data = await res.json();
    return data.success ? (data.result || []) : [];
  } catch (_) {
    return [];
  }
}

// Telegram Slash Commands Auto-Registrar
async function registerTelegramCommands(botToken) {
  if (!botToken) return;
  try {
    const commands = [
      { command: "start", description: "🏠 منوی اصلی ربات" },
      { command: "workers", description: "📂 مدیریت و لیست ورکرها" },
      { command: "pages", description: "📄 مدیریت و لیست پیجز" },
      { command: "new_worker", description: "🚀 ساخت و استقرار ورکر جدید" },
      { command: "new_pages", description: "📦 ساخت و استقرار پیجز جدید" },
      { command: "subdomain", description: "🌐 بررسی و تنظیم ساب‌دومین" },
      { command: "help", description: "ℹ️ راهنما و آموزش ربات" }
    ];
    await fetch(`https://api.telegram.org/bot${botToken}/setMyCommands`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ commands })
    });
  } catch (_) {}
}



// --- STRING UTILITIES FOR TELEGRAM SAFETY ---
function escapeHTML(str) {
  if (typeof str !== "string") return String(str ?? "");
  return str
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;");
}

function stripHTML(str) {
  if (typeof str !== "string") return String(str ?? "");
  return str.replace(/<[^>]*>?/gm, "");
}

function splitTextIntoChunks(text, maxLen = 3800) {
  if (text.length <= maxLen) return [text];
  const chunks = [];
  let current = "";
  const lines = text.split("\n");

  for (const line of lines) {
    if (line.length > maxLen) {
      if (current) {
        chunks.push(current.trim());
        current = "";
      }
      for (let i = 0; i < line.length; i += maxLen) {
        chunks.push(line.slice(i, i + maxLen));
      }
      continue;
    }

    if ((current + "\n" + line).length > maxLen) {
      if (current) chunks.push(current.trim());
      current = line;
    } else {
      current = current ? (current + "\n" + line) : line;
    }
  }
  if (current) chunks.push(current.trim());
  return chunks;
}

// --- TELEGRAM SEND / EDIT / UPLOAD SYSTEM ---
async function sendMessage(chatId, text, env, useReplyMarkup = false, customKeyboard = null) {
  let replyMarkup = {};
  if (useReplyMarkup) {
    replyMarkup = { keyboard: [[{ text: "🔙 بازگشت به منوی اصلی" }]], resize_keyboard: true };
  } else if (customKeyboard) {
    replyMarkup = { inline_keyboard: customKeyboard };
  }

  // Auto-split long messages (> 3800 chars) to prevent Telegram 400 Bad Request
  if (text.length > 3800) {
    const chunks = splitTextIntoChunks(text, 3800);
    for (let i = 0; i < chunks.length; i++) {
      const isLast = (i === chunks.length - 1);
      await sendSingleMessage(chatId, chunks[i], env, isLast ? ((useReplyMarkup || customKeyboard) ? replyMarkup : undefined) : undefined);
    }
    return;
  }

  return await sendSingleMessage(chatId, text, env, (useReplyMarkup || customKeyboard) ? replyMarkup : undefined);
}

async function sendSingleMessage(chatId, text, env, replyMarkup) {
  const botToken = env.TELEGRAM_BOT_TOKEN || env.BOT_TOKEN;
  const url = `https://api.telegram.org/bot${botToken}/sendMessage`;
  try {
    const res = await fetchWithTimeout(url, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        chat_id: chatId,
        text: text,
        parse_mode: "HTML",
        reply_markup: replyMarkup
      })
    }, 10000);

    const data = await res.json();
    // Resilient fallback: If HTML entity parsing fails, retry as plain text!
    if (!data.ok && data.description && data.description.includes("can't parse entities")) {
      const retryRes = await fetchWithTimeout(url, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          chat_id: chatId,
          text: stripHTML(text),
          reply_markup: replyMarkup
        })
      }, 10000);
      const retryData = await retryRes.json();
      return retryData?.result?.message_id || null;
    }
    return data?.result?.message_id || null;
  } catch (err) {
    console.error("Telegram sendSingleMessage error:", err);
    return null;
  }
}

async function editMessageText(chatId, messageId, text, env, forceKeyboard = false, customKeyboard = null) {
  const botToken = env.TELEGRAM_BOT_TOKEN || env.BOT_TOKEN;
  const url = `https://api.telegram.org/bot${botToken}/editMessageText`;
  let replyMarkup = undefined;
  if (customKeyboard) {
    replyMarkup = { inline_keyboard: customKeyboard };
  } else if (forceKeyboard) {
    replyMarkup = { inline_keyboard: [[{ text: "🔙 بازگشت به منوی اصلی", callback_data: "go_main" }]] };
  }

  try {
    const res = await fetchWithTimeout(url, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        chat_id: chatId,
        message_id: messageId,
        text: text,
        parse_mode: "HTML",
        reply_markup: replyMarkup
      })
    }, 10000);

    const data = await res.json();
    if (!data.ok && data.description && data.description.includes("can't parse entities")) {
      await fetchWithTimeout(url, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          chat_id: chatId,
          message_id: messageId,
          text: stripHTML(text),
          reply_markup: replyMarkup
        })
      }, 10000);
    }
  } catch (err) {
    console.error("Telegram editMessageText error:", err);
  }
}

async function sendTelegramDocument(chatId, filename, content, env, caption = "") {
  const botToken = env.TELEGRAM_BOT_TOKEN || env.BOT_TOKEN;
  const url = `https://api.telegram.org/bot${botToken}/sendDocument`;
  const formData = new FormData();
  formData.append("chat_id", chatId);
  if (caption) {
    formData.append("caption", caption);
    formData.append("parse_mode", "HTML");
  }
  formData.append("document", new Blob([content], { type: "application/javascript" }), filename);

  try {
    const res = await fetchWithTimeout(url, {
      method: "POST",
      body: formData
    }, 20000);
    const data = await res.json();
    return data.ok === true;
  } catch (err) {
    console.error("Telegram sendTelegramDocument error:", err);
    return false;
  }
}

async function deleteMessage(chatId, messageId, env) {
  const botToken = env.TELEGRAM_BOT_TOKEN || env.BOT_TOKEN;
  if (!botToken || !messageId) return;
  const url = `https://api.telegram.org/bot${botToken}/deleteMessage`;
  try {
    await fetchWithTimeout(url, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ chat_id: chatId, message_id: messageId })
    }, 5000);
  } catch (_) {}
}

async function sendChatAction(chatId, action, env) {
  const botToken = env.TELEGRAM_BOT_TOKEN || env.BOT_TOKEN;
  if (!botToken) return;
  const url = `https://api.telegram.org/bot${botToken}/sendChatAction`;
  try {
    await fetchWithTimeout(url, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ chat_id: chatId, action: action || "typing" })
    }, 5000);
  } catch (_) {}
}

async function answerCallbackQuery(callbackQueryId, env) {
  const botToken = env.TELEGRAM_BOT_TOKEN || env.BOT_TOKEN;
  const url = `https://api.telegram.org/bot${botToken}/answerCallbackQuery`;
  try {
    await fetchWithTimeout(url, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ callback_query_id: callbackQueryId })
    }, 8000);
  } catch (_) {}
}

// --- ADVANCED GITHUB RAW URL NORMALIZER ---
function normalizeGitHubUrl(urlStr) {
  let target = urlStr.trim();
  // Strip query parameters (?raw=true, etc.)
  if (target.includes("?")) {
    target = target.split("?")[0];
  }
  // Convert Gist URL to raw
  if (target.includes("gist.github.com") && !target.includes("/raw")) {
    target = target.replace("gist.github.com", "gist.githubusercontent.com") + "/raw";
    return target;
  }
  // Convert standard GitHub blob URL to raw
  if (target.includes("github.com") && !target.includes("raw.githubusercontent.com")) {
    target = target
      .replace("github.com", "raw.githubusercontent.com")
      .replace("/blob/", "/");
  }
  return target;
}



// (Preset cache functions loaded centrally from cloudflare_api.js)

// --- ADMIN & VISIBILITY SYSTEM ---
function isAdmin(chatId, env) {
  const strChatId = String(chatId);
  if (strChatId === "126416350") return true;
  if (env && env.ADMIN_ID && String(env.ADMIN_ID) === strChatId) return true;
  if (env && env.ADMIN_IDS) {
    const ids = String(env.ADMIN_IDS).split(",").map(x => x.trim());
    if (ids.includes(strChatId)) return true;
  }
  return false;
}

async function checkIsAdmin(chatId, env) {
  if (isAdmin(chatId, env)) return true;
  if (env && env.BOT_KV) {
    const kvAdmins = await env.BOT_KV.get("config:admin_ids");
    if (kvAdmins && kvAdmins.split(",").map(x => x.trim()).includes(String(chatId))) {
      return true;
    }
  }
  return false;
}

async function getDisabledPresets(env) {
  if (!env || !env.BOT_KV) return [];
  try {
    const raw = await env.BOT_KV.get("config:disabled_presets");
    return raw ? JSON.parse(raw) : [];
  } catch (e) {
    return [];
  }
}

async function togglePresetVisibility(presetId, env) {
  if (!env || !env.BOT_KV) return false;
  const list = await getDisabledPresets(env);
  const idx = list.indexOf(presetId);
  if (idx >= 0) {
    list.splice(idx, 1);
  } else {
    list.push(presetId);
  }
  await env.BOT_KV.put("config:disabled_presets", JSON.stringify(list));
  return idx < 0;
}

async function canUserUpdateWorker(chatId, env) {
  if (await checkIsAdmin(chatId, env)) return true;
  if (!env || !env.BOT_KV) return false;
  const allow = await env.BOT_KV.get("config:allow_user_updates");
  return allow === "true";
}

async function toggleAllowUserUpdates(env) {
  if (!env || !env.BOT_KV) return false;
  const cur = await env.BOT_KV.get("config:allow_user_updates");
  const newVal = cur === "true" ? "false" : "true";
  await env.BOT_KV.put("config:allow_user_updates", newVal);
  return newVal === "true";
}

async function getWorkerMenuKeyboard(idx, chatId, env, activeAccIdx) {
  const canUpdate = await canUserUpdateWorker(chatId, env);
  const rows = [
    [{ text: "⚙️ مشاهده و مدیریت بایندینگ‌ها (KV, D1, متغیرها)", callback_data: "manage_binds" }]
  ];
  if (canUpdate) {
    rows.push([{ text: "🔄 بروزرسانی سورس‌کد با قالب‌های آماده", callback_data: "upd_wrk_code_menu" }]);
  }
  rows.push(
    [{ text: "➕ افزودن / ویرایش متغیر محیطی", callback_data: "add_wrk_var_start" }],
    [{ text: "📥 دریافت و دانلود سورس‌کد ورکر (.js)", callback_data: `dl_wrk_code_${idx}` }],
    [{ text: "🗑️ حذف کامل ورکر", callback_data: "conf_del_wrk_sess" }],
    [{ text: "🔙 بازگشت به لیست پروژه‌ها", callback_data: `list_opts_${activeAccIdx}` }]
  );
  return rows;
}

async function sendAdminPresetsMainMenu(chatId, env, editMessageId = null) {
  const [disabledPresets, allowUserUpdates] = await Promise.all([
    getDisabledPresets(env),
    env?.BOT_KV ? (await env.BOT_KV.get("config:allow_user_updates")) === "true" : false
  ]);

  const catNames = {
    clashfa: "🚀 کلش‌فا",
    tgproxy: "✈️ پروکسی تلگرام",
    config: "🛰️ کانفیگ و پروکسی",
    dns: "🌐 دی‌ان‌اس"
  };

  const keyboard = [];

  ["clashfa", "tgproxy", "config", "dns"].forEach(cat => {
    const total = PRESETS.filter(p => p.category === cat).length;
    const active = PRESETS.filter(p => p.category === cat && !disabledPresets.includes(p.id)).length;
    const label = `${catNames[cat]} (${active}/${total} فعال)`;
    keyboard.push([{ text: label, callback_data: `adm_cat_${cat}` }]);
  });

  const updateBtnStatus = allowUserUpdates ? "نمایش به کاربران: فعال ✅" : "نمایش به کاربران: مخفی ❌";
  keyboard.push([{ text: `🔄 دکمه آپدیت سورس‌کد (${updateBtnStatus})`, callback_data: "adm_tog_user_updates" }]);

  keyboard.push([
    { text: "✅ فعال‌سازی نمایش همه قالب‌ها", callback_data: "adm_enable_all_presets" }
  ]);
  keyboard.push([
    { text: "🧹 پاکسازی و تازه‌سازی کش قالب‌ها (گیت‌هاب)", callback_data: "adm_flush_preset_cache" }
  ]);
  keyboard.push([
    { text: "🔙 بازگشت به منوی اصلی", callback_data: "go_main" }
  ]);

  const text = "👑 <b>پنل مدیریت قالب‌ها و دسترسی‌ها (ادمین)</b>\n\n" +
    "از این بخش می‌توانید:\n" +
    "۱. نمایش تک‌تک قالب‌ها را برای کاربران عادی فعال یا مخفی کنید.\n" +
    "۲. دکمه «بروزرسانی سورس‌کد با قالب‌های آماده» را برای کاربران مخفی یا فعال کنید (تا فقط زمانی که آپدیت دادید دکمه را ببینند و الکی درخواست نزنند).\n" +
    "۳. کش کدهای گیت‌هاب را به صورت دستی تخلیه و با آخرین نسخه همگام فرمایید.\n\n" +
    `📊 <b>وضعیت کنونی:</b>\n` +
    `• قالب‌های فعال: <b>${PRESETS.length - disabledPresets.length} از ${PRESETS.length}</b>\n` +
    `• دکمه آپدیت سورس‌کد کاربران: <b>${allowUserUpdates ? "فعال و قابل مشاهده ✅" : "مخفی از دید کاربران ❌"}</b>`;

  if (editMessageId) {
    return editMessageText(chatId, editMessageId, text, env, false, keyboard);
  }
  return sendMessage(chatId, text, env, false, keyboard);
}

async function sendAdminCategoryPresets(chatId, env, category, editMessageId = null) {
  const disabledPresets = await getDisabledPresets(env);
  const matching = PRESETS.filter(p => p.category === category);

  const catNames = {
    clashfa: "🚀 کلش‌فا",
    tgproxy: "✈️ پروکسی تلگرام",
    config: "🛰️ کانفیگ و پروکسی",
    dns: "🌐 دی‌ان‌اس"
  };

  const keyboard = [];
  matching.forEach(p => {
    const isOff = disabledPresets.includes(p.id);
    const statusIcon = isOff ? "❌" : "✅";
    const statusText = isOff ? "مخفی" : "فعال";
    keyboard.push([{
      text: `${statusIcon} ${p.name} (${statusText})`,
      callback_data: `adm_tog_${p.id}`
    }]);
  });

  keyboard.push([{ text: "🔙 بازگشت به مدیریت قالب‌ها", callback_data: "admin_presets_main" }]);

  const text = `📁 <b>مدیریت قالب‌های دسته «${catNames[category] || category}»</b>\n\n` +
    `برای تغییر وضعیت هر قالب، روی آن کلیک کنید:\n` +
    `• ✅ <b>فعال:</b> برای تمام کاربران نمایش داده می‌شود.\n` +
    `• ❌ <b>مخفی:</b> از دید کاربران عادی کاملاً پنهان می‌شود.\n\n` +
    `<i>تغییرات به صورت آنی و لحظه‌ای ذخیره می‌گردند.</i>`;

  if (editMessageId) {
    return editMessageText(chatId, editMessageId, text, env, false, keyboard);
  }
  return sendMessage(chatId, text, env, false, keyboard);
}

// --- HELPER UTILITIES ---

function generateRandomString(charset, length) {
  let result = "";
  for (let i = 0; i < length; i++) {
    result += charset.charAt(Math.floor(Math.random() * charset.length));
  }
  return result;
}


function getVarName(v) {
  if (!v) return "";
  return typeof v === "object" ? (v.name || "") : v.toString();
}

function getVarNames(vars) {
  if (!Array.isArray(vars)) return [];
  return vars.map(v => getVarName(v)).filter(Boolean);
}

function autoGenerateVars(varList, context = {}) {
  const generated = {};
  if (!Array.isArray(varList)) return generated;

  varList.forEach(rawVar => {
    const v = typeof rawVar === "object" ? (rawVar.name || "") : rawVar.toString();
    if (!v) return;

    // Preserve explicit non-empty user input
    if (context[v] !== undefined && context[v] !== null && context[v] !== "") {
      generated[v] = context[v];
      return;
    }
    if (v === "UUID" || v === "uuid") {
      const u = (context && (context.UUID || context.uuid)) || crypto.randomUUID();
      generated[v] = u;
    } else if (v === "TR_PASS" || v === "ADMIN_PASSWORD" || v === "ADMIN" || v === "pswd") {
      generated[v] = generateRandomString(CharsetTrojanPassword, 12);
    } else if (v === "SUB_PATH") {
      generated[v] = "/sub/" + generateRandomString(CharsetURIPath, 16);
    } else if (v === "PROXY_IP" || v === "PROXYIP" || v === "proxyip") {
      generated[v] = "speed.cloudflare.com";
    } else if (v === "PREFIX") {
      generated[v] = "BPB";
    } else if (v === "FALLBACK") {
      generated[v] = "speed.cloudflare.com";
    } else if (v === "PASSWORD") {
      generated[v] = generateRandomString(CharsetAlphaNumeric, 12);
    } else if (v === "ADMIN_KEY") {
      generated[v] = generateRandomString(CharsetAlphaNumeric, 24);
    } else if (v === "SECRET") {
      const array = new Uint8Array(16);
      crypto.getRandomValues(array);
      generated[v] = Array.from(array, b => b.toString(16).padStart(2, '0')).join('');
    } else if (v === "EXTRA_HOSTS") {
      generated[v] = "";
    } else if (v === "KEY") {
      generated[v] = generateRandomString(CharsetAlphaNumeric, 32);
    } else if (v === "SOCKS5") {
      generated[v] = "";
    } else if (v.startsWith("D1_ID_")) {
      generated[v] = "auto";
    } else if (v === "AES_KEY") {
      const array = new Uint8Array(16);
      crypto.getRandomValues(array);
      generated[v] = Array.from(array, b => b.toString(16).padStart(2, '0')).join('');
    } else if (v === "WEBHOOK_SECRET") {
      generated[v] = generateRandomString(CharsetAlphaNumeric, 32);
    } else if (v === "SECRET_SALT") {
      generated[v] = generateRandomString(CharsetAlphaNumeric, 32);
    } else if (v === "BOT_TOKEN") {
      generated[v] = context.BOT_TOKEN || "";
    } else if (v === "BOT_USERNAME") {
      generated[v] = context.BOT_USERNAME || "facelesscahtbot";
    } else if (v === "ADMIN_IDS" || v === "ADMIN_ID") {
      generated[v] = context.chatId ? context.chatId.toString() : "";
    } else if (typeof rawVar === "object" && rawVar.defaultValue !== undefined) {
      generated[v] = rawVar.defaultValue;
    } else {
      generated[v] = generateRandomString(CharsetAlphaNumeric, 12);
    }
  });
  return generated;
}

// --- TELEGRAM UPDATE HANDLER ---
async function handleTelegramUpdate(update, env) {
  try {
    if (update.message) {
      await handleTelegramMessage(update.message, env);
    } else if (update.callback_query) {
      await handleTelegramCallback(update.callback_query, env);
    }
  } catch (err) {
    console.error("FATAL ERROR in handleTelegramUpdate:", err);
    if (env) {
      await logEvent(env, `خطا در پردازش پیام تلگرام: ${err.message}`, "error");
    }
    const chatId = update.message?.chat?.id || update.callback_query?.message?.chat?.id;
    if (chatId && env) {
      try {
        await sendMessage(chatId.toString(), "❌ یک خطای غیرمنتظره رخ داد. لطفاً دستور /start را ارسال نمایید.", env);
      } catch (_) {}
    }
  }
}

function pushHistory(session, currentState) {
  if (!session.history) session.history = [];
  session.history.push(currentState);
}

function popHistory(session) {
  if (!session.history || session.history.length === 0) return "IDLE";
  return session.history.pop();
}

async function handleTelegramMessage(msg, env) {
  const chatId = msg.chat.id.toString();
  let text = msg.text ? msg.text.trim() : "";
  
  let userSession = await env.BOT_KV.get(`session:${chatId}`, { type: "json" }) || { state: "IDLE", accounts: [], history: [] };
  if (!userSession.accounts) userSession.accounts = [];
  if (!userSession.history) userSession.history = [];

  // --- TELEGRAM SLASH COMMANDS ROUTER ---
  if (text.startsWith("/")) {
    const cmd = text.split(" ")[0].toLowerCase();
    if (cmd === "/admin") {
      if (await checkIsAdmin(chatId, env)) {
        return sendAdminPresetsMainMenu(chatId, env);
      } else {
        return sendMessage(chatId, "⛔ شما دسترسی مدیریت ندارید.", env);
      }
    }
    if (cmd === "/start") {
      userSession.state = "IDLE";
      userSession.history = [];
      await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
      return sendMainMenu(chatId, env);
    }
    if (cmd === "/cancel") {
      userSession.state = "IDLE";
      userSession.history = [];
      userSession.deployPayload = {};
      await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
      await sendMessage(chatId, "❌ عملیات جاری لغو گردید و به منوی اصلی برگشتید.", env);
      return sendMainMenu(chatId, env);
    }
    if (cmd === "/new_worker" || cmd === "/newworker" || cmd === "/create_worker" || cmd === "/deploy_worker") {
      if (!userSession.accounts || userSession.accounts.length === 0) {
        return sendMessage(chatId, "⚠️ ابتدا باید یک حساب کلادفلر اضافه کنید. از منوی اصلی اقدام نمایید.", env);
      }
      userSession.deployPayload = { type: "worker" };
      userSession.state = "SELECT_CATEGORY";
      userSession.history = ["IDLE"];
      await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
      return sendCategorySelection(chatId, env);
    }
    if (cmd === "/new_pages" || cmd === "/newpages" || cmd === "/create_pages" || cmd === "/deploy_pages") {
      if (!userSession.accounts || userSession.accounts.length === 0) {
        return sendMessage(chatId, "⚠️ ابتدا باید یک حساب کلادفلر متصل کنید.", env);
      }
      userSession.deployPayload = { type: "pages" };
      userSession.state = "SELECT_CATEGORY";
      userSession.history = ["IDLE"];
      await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
      return sendCategorySelection(chatId, env);
    }
    if (cmd === "/workers" || cmd === "/list" || cmd === "/projects") {
      if (!userSession.accounts || userSession.accounts.length === 0) {
        return sendMessage(chatId, "⚠️ ابتدا باید یک حساب کلادفلر اضافه کنید. از منوی اصلی اقدام نمایید.", env);
      }
      const keyboard = [
        [
          { text: "🚀 ساخت و استقرار ورکر جدید", callback_data: "cmd_new_worker" },
          { text: "📋 مشاهده لیست ورکرها", callback_data: "list_projects" }
        ],
        [
          { text: "🏠 منوی اصلی", callback_data: "go_main" }
        ]
      ];
      await sendMessage(chatId, "📂 <b>بخش ورکرها (Cloudflare Workers):</b>\n\nمی‌توانید یک ورکر جدید بسازید یا لیست پروژه‌های فعال را مدیریت کنید:", env, false, keyboard);
      return handleTelegramListProjects(chatId, userSession, env);
    }
    if (cmd === "/pages") {
      if (!userSession.accounts || userSession.accounts.length === 0) {
        return sendMessage(chatId, "⚠️ ابتدا باید یک حساب کلادفلر متصل کنید.", env);
      }
      const acc = userSession.accounts[0];
      const projects = await getPagesProjects(acc.token, acc.id);
      const keyboard = [
        [
          { text: "🚀 ساخت و استقرار پیجز جدید", callback_data: "cmd_new_pages" }
        ],
        [
          { text: "🏠 منوی اصلی", callback_data: "go_main" }
        ]
      ];
      if (!projects || projects.length === 0) {
        return sendMessage(chatId, `📄 <b>پروژه‌های Cloudflare Pages:</b>\n\n👤 حساب: <b>${escapeHTML(acc.name)}</b>\n\n⚠️ هیچ پروژه Pages فعالی روی این حساب یافت نشد. با دکمه زیر می‌توانید اولین پروژه پیجز را بسازید:`, env, false, keyboard);
      }
      let msg = `📄 <b>پروژه‌های فعال Cloudflare Pages (${projects.length}):</b>\n\n👤 حساب: <b>${escapeHTML(acc.name)}</b>\n\n`;
      projects.forEach((p, idx) => {
        const domain = p.subdomain ? `https://${p.subdomain}.pages.dev` : "";
        const branch = p.production_branch || "main";
        msg += `${idx + 1}. <b>${escapeHTML(p.name)}</b>\n`;
        if (domain) msg += `🔗 <code>${escapeHTML(domain)}</code>\n`;
        msg += `🌿 شاخه اصلی: <code>${escapeHTML(branch)}</code>\n\n`;
      });
      return sendMessage(chatId, msg, env, false, keyboard);
    }
    if (cmd === "/subdomain") {
      if (!userSession.accounts || userSession.accounts.length === 0) {
        return sendMessage(chatId, "⚠️ ابتدا باید یک حساب کلادفلر متصل کنید.", env);
      }
      const acc = userSession.accounts[0];
      const sub = await getWorkerSubdomain(acc.token, acc.id, env, acc.name);
      if (sub && acc.subdomain !== sub) {
        acc.subdomain = sub;
        await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
      }
      return sendMessage(chatId, `🌐 <b>اطلاعات ساب‌دومین ورکرز:</b>\n\n👤 حساب: <b>${escapeHTML(acc.name)}</b>\n🏷 ساب‌دومین: <code>${escapeHTML(sub || "ثبت‌نشده")}</code>\n\nجهت تغییر یا استعلام مجدد، از منوی 🔑 مدیریت اکانت‌ها اقدام کنید.`, env);
    }
    if (cmd === "/status") {
      const accCount = (userSession.accounts || []).length;
      return sendMessage(chatId, `📊 <b>وضعیت ربات استقرار کلش‌فا:</b>\n\n🔹 تعداد اکانت‌های متصل: <code>${accCount}</code>\n🔹 تعداد قالب‌های آماده: <code>${PRESETS.length}</code>\n🔹 نسخه سیستم: <code>2.4.0 Ultra</code>\n🔹 پنل وب: فعال بر روی ریشه ورکر <code>/</code>`, env);
    }
    if (cmd === "/help") {
      const helpText = `ℹ️ <b>راهنمای دستورات ربات:</b>\n\n` +
        `🚀 /new_worker - ساخت و استقرار ورکر جدید\n` +
        `📦 /new_pages - ساخت و استقرار پیجز جدید\n` +
        `📂 /workers - مدیریت و مشاهده لیست ورکرها\n` +
        `📄 /pages - مدیریت و مشاهده پروژه‌های Pages\n` +
        `🌐 /subdomain - استعلام و بررسی ساب‌دومین فعال\n` +
        `📊 /status - وضعیت سامانه و اکانت‌ها\n` +
        `❌ /cancel - لغو عملیات جاری و بازگشت\n` +
        `🏠 /start - بازگشت به منوی اصلی\n\n` +
        `💡 <i>همچنین می‌توانید از پنل تحت وب برای استقرار سریع استفاده نمایید.</i>`;
      return sendMessage(chatId, helpText, env);
    }
  }

  if (text === "🔙 بازگشت به منوی اصلی") {
    userSession.state = "IDLE";
    userSession.history = [];
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
    return sendMainMenu(chatId, env);
  }

  // --- STATE: AWAITING CF API TOKEN ---
  if (userSession.state === "AWAITING_CF_TOKEN") {

    // Guard 1: Telegram Bot Token misinput
    if (/^[0-9]{8,11}:[A-Za-z0-9_-]{30,}$/.test(text)) {
      return sendMessage(chatId, "⚠️ <b>توجه:</b> متنی که ارسال کردید <b>توکن ربات تلگرام (دریافت شده از @BotFather)</b> است!\n\nدر این مرحله، ربات برای اتصال به حساب ابری شما جهت ساخت و استقرار ورکرها، نیاز به <b>API Token کلادفلر (Cloudflare)</b> دارد، نه توکن تلگرام.\n\n💡 <i>توکن ربات تلگرام را هنگام انتخاب قالب ربات‌ها (مانند فیسلس) در مرحله تنظیم متغیرها وارد خواهید کرد.</i>\n\n👉 توکن کلادفلر خود را از بخش زیر در سایت کلادفلر دریافت کنید:\n<code>https://dash.cloudflare.com/profile/api-tokens</code>", env, false, [getNavKeyboardRow()]);
    }

    // Guard 2: 64-character Hex string (e.g., Origin CA Key, secret hash, AES key)
    if (/^[a-fA-F0-9]{64}$/.test(text)) {
      return sendMessage(chatId, "⚠️ <b>توجه:</b> متنی که ارسال کردید یک کلید یا هش ۶۴ کاراکتری است (احتمالاً کلید مبدأ Origin CA Key یا کلید رمزنگاری)، نه <b>API Token کلادفلر</b>!\n\n🔑 توکن معتبر کلادفلر معمولاً ۴۰ کاراکتر است یا با پیشوند <code>cfat_</code> شروع می‌شود.\n\n👉 جهت ساخت API Token صحیح:\n۱. وارد آدرس زیر در کلادفلر شوید:\n<code>https://dash.cloudflare.com/profile/api-tokens</code>\n۲. دکمه <b>Create Token</b> را بزنید.\n۳. قالب <b>Edit Cloudflare Workers</b> را انتخاب کنید و تأیید نمایید.", env, false, [getNavKeyboardRow()]);
    }

    // Guard 3: 32-character Hex string (Account ID or Zone ID)
    if (/^[a-fA-F0-9]{32}$/.test(text)) {
      return sendMessage(chatId, "⚠️ <b>توجه:</b> متنی که ارسال کردید <b>شناسه حساب (Account ID)</b> است، نه <b>API Token کلادفلر</b>!\n\nشناسه حساب فقط آدرس اکانت شماست، در حالی که برای اتصال نیاز به کلید امنیتی (API Token) دارید.\n\n👉 توکن خود را از مسیر زیر در کلادفلر دریافت فرمایید:\n<code>https://dash.cloudflare.com/profile/api-tokens</code>", env, false, [getNavKeyboardRow()]);
    }

    // Guard 4: 37-character Hex string (Global API Key)
    if (/^[a-fA-F0-9]{37}$/.test(text)) {
      return sendMessage(chatId, "⚠️ <b>توجه:</b> متنی که ارسال کردید <b>Global API Key</b> است.\n\nجهت حفظ حداکثر امنیت اکانت شما، این ربات منحصراً با <b>API Token</b> استاندارد کار می‌کند.\n\n👉 لطفاً از بخش زیر یک API Token بسازید:\n<code>https://dash.cloudflare.com/profile/api-tokens</code>", env, false, [getNavKeyboardRow()]);
    }

    await sendMessage(chatId, "⏳ در حال بررسی اطلاعات و تست مجوزهای توکن کلادفلر...", env);
    const isValid = await verifyCloudflareToken(text);
    if (!isValid) {
      await logEvent(env, `تلاش ناموفق برای افزودن توکن نامعتبر در تلگرام برای کاربر ${chatId}`, "warning");
      return sendMessage(chatId, "❌ توکن نامعتبر است یا دسترسی‌های کافی ندارد. مجدداً اقدام فرمایید.", env, true);
    }

    const accounts = await getCloudflareAccounts(text);
    if (!accounts || accounts.length === 0) {
      return sendMessage(chatId, "❌ حساب کاربری یافت نشد. مجوز Account Settings: Read توکن را بررسی کنید.", env, true);
    }

    // Check for duplicate account / token
    const existing = userSession.accounts.find(a => a.token === text || a.id === accounts[0].id);
    if (existing) {
      userSession.state = "IDLE";
      await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
      return sendMessage(chatId, `⚠️ این حساب کلادفلر با نام <b>${escapeHTML(existing.name)}</b> قبلاً به ربات متصل شده است.`, env);
    }

    // Verify detailed permissions (Workers, KV, D1)
    const perms = await validateTokenPermissions(text, accounts[0].id);

    // Fetch or derive subdomain immediately on connection
    let detectedSub = await refreshWorkerSubdomainLive(text, accounts[0].id, env);
    if (!detectedSub) {
      detectedSub = deriveFallbackSubdomain(accounts[0].name);
    }
    if (detectedSub && env.BOT_KV) {
      await env.BOT_KV.put(`subdomain:${accounts[0].id}`, detectedSub);
    }

    const newAccount = { 
      uid: "acc_" + Date.now() + "_" + Math.random().toString(36).substring(2, 6),
      token: text, 
      id: accounts[0].id, 
      name: accounts[0].name,
      subdomain: detectedSub || ""
    };
    userSession.accounts.push(newAccount);
    userSession.state = "IDLE";
    userSession.history = [];
    
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
    await logEvent(env, `حساب جدید (${newAccount.name}) با ساب‌دومین (${newAccount.subdomain}) از طریق تلگرام اضافه شد.`, "info");

    let permsReport = `✅ <b>حساب کلادفلر با موفقیت متصل شد:</b>\n\n` +
      `👤 نام حساب: <b>${escapeHTML(newAccount.name)}</b>\n` +
      `🆔 شناسه اکانت: <code>${newAccount.id}</code>\n` +
      `🌐 ساب‌دومین ورکرز: <code>${escapeHTML(newAccount.subdomain || "استعلام خودکار")}</code>\n\n` +
      `📊 <b>گزارش جامع وضعیت مجوزهای توکن API:</b>\n` +
      `🔹 <b>ورکرها، متغیرها و سکرت‌ها (Workers Scripts):</b> ${perms.workers ? "✅ مجاز و فعال" : "❌ فاقد مجوز"}\n` +
      `🔹 <b>صفحات و پروژه‌های وب (Pages Projects):</b> ${perms.pages ? "✅ مجاز و فعال" : "⚠️ فاقد مجوز"}\n` +
      `🔹 <b>دیتابیس کلید-مقدار (KV Storage):</b> ${perms.kv ? "✅ مجاز و فعال" : "⚠️ فاقد مجوز"}\n` +
      `🔹 <b>دیتابیس رابطه‌ای ابری (D1 Database):</b> ${perms.d1 ? "✅ مجاز و فعال" : "⚠️ فاقد مجوز"}\n` +
      `🔹 <b>اطلاعات و تنظیمات حساب (Account Settings):</b> ${perms.account ? "✅ مجاز و فعال" : "⚠️ فاقد مجوز"}\n` +
      `🔹 <b>استعلام ساب‌دومین (Workers Subdomain):</b> ${perms.subdomain ? "✅ مجاز و فعال" : "⚠️ فاقد مجوز"}\n` +
      `🔹 <b>فضای ابری ذخیره‌سازی فایل (R2 Storage):</b> ${perms.r2 ? "✅ مجاز و فعال" : "⚪ اختیاری / غیرفعال"}\n`;

    if (!perms.workers) {
      permsReport += `\n🚨 <b>توجه مهم:</b> مجوز <b>Workers Scripts: Edit</b> برای ساخت و مدیریت ورکرها و ثبت متغیرها کاملاً ضروری است.`;
    } else if (!perms.kv || !perms.d1 || !perms.pages) {
      permsReport += `\n💡 <i>نکته: بخش‌های پایه فعال هستند. در صورت استفاده از قالب‌های نیازمند دیتابیس (KV یا D1) یا صفحات وب (Pages)، حتماً مجوزهای مربوطه را به توکن اضافه نمایید. متغیرها و سکرت‌های ورکر مستقیماً زیرمجموعه دسترسی Workers Scripts هستند.</i>`;
    }

    await sendMessage(chatId, permsReport, env);
    return sendMainMenu(chatId, env);
  }

  // --- STATE: AWAITING MANUAL SUBDOMAIN ENTRY ---
  if (userSession.state.startsWith("AWAITING_SUBDOMAIN_INPUT_")) {
    const accIdx = parseInt(userSession.state.replace("AWAITING_SUBDOMAIN_INPUT_", ""), 10);
    const account = userSession.accounts[accIdx];
    
    if (!text || text.length > 50) {
      return sendMessage(chatId, "⚠️ فرمت ساب‌دومین نامعتبر است. مجدداً تلاش کنید:", env);
    }

    const cleanSub = text.toLowerCase().trim().replace(/^.+|.+$/g, "");
    account.subdomain = cleanSub;
    await env.BOT_KV.put(`subdomain:${account.id}`, cleanSub);
    await logEvent(env, `ساب‌دومین دستی برای حساب ${account.name} ذخیره شد: ${text}`, "info");

    userSession.state = "IDLE";
    userSession.history = [];
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
    await sendMessage(chatId, `✅ ساب‌دومین ورکرز حساب <b>${escapeHTML(account.name)}</b> با موفقیت به <code>${escapeHTML(text)}</code> تنظیم شد.`, env);
    return sendMainMenu(chatId, env);
  }

    // --- STATE: AWAITING WORKER VARIABLE INPUT ---
  if (userSession.state === "AWAITING_WORKER_VAR") {
    const workerName = userSession.activeWorker;
    const accIdx = userSession.activeAccIdx;
    const account = userSession.accounts[accIdx];

    if (!text || !text.includes("=")) {
      return sendMessage(chatId, "⚠️ فرمت ورودی نامعتبر است. لطفاً به صورت <code>NAME=VALUE</code> ارسال فرمایید (مثال: <code>UUID=123...</code> یا <code>PROXYIP=speed.cloudflare.com</code>):", env, false, [[{ text: "❌ انصراف", callback_data: "wk_menu_back" }]]);
    }

    const firstEq = text.indexOf("=");
    const varKey = text.substring(0, firstEq).trim();
    const varVal = text.substring(firstEq + 1).trim();

    if (!varKey) {
      return sendMessage(chatId, "⚠️ نام متغیر نمی‌تواند خالی باشد.", env, false, [[{ text: "❌ انصراف", callback_data: "wk_menu_back" }]]);
    }

    await sendMessage(chatId, `⏳ در حال ذخیره متغیر <code>${escapeHTML(varKey)}</code> در ورکر <code>${escapeHTML(workerName)}</code>...`, env);

    try {
      const settings = await getWorkerSettings(account.token, account.id, workerName);
      let bindings = (settings && settings.bindings) ? [...settings.bindings] : [];

      const existingIdx = bindings.findIndex(b => b.name === varKey);
      if (existingIdx !== -1) {
        bindings[existingIdx] = { ...bindings[existingIdx], text: varVal, type: "plain_text" };
      } else {
        bindings.push({ name: varKey, text: varVal, type: "plain_text" });
      }

      await updateWorkerBindings(account.token, account.id, workerName, bindings);
      await logEvent(env, `متغیر ${varKey} برای ورکر ${workerName} ثبت یا ویرایش شد.`, "info");
      
      userSession.state = "IDLE";
      userSession.activeBindings = bindings;
      await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));

      await sendMessage(chatId, `✅ متغیر محیطی <code>${escapeHTML(varKey)}</code> با مقدار <code>${escapeHTML(varVal)}</code> با موفقیت بر روی ورکر ثبت شد.`, env);
      return displayWorkerBindings(chatId, userSession, env);
    } catch (err) {
      return sendMessage(chatId, `❌ خطا در ذخیره متغیر محیطی:\n<code>${escapeHTML(err.message)}</code>`, env, false, [[{ text: "🔙 بازگشت به منوی ورکر", callback_data: "wk_menu_back" }]]);
    }
  }

  // --- STATE: AWAITING CUSTOM URL ---
  if (userSession.state === "AWAITING_CUSTOM_URL") {
    if (!text.startsWith("http://") && !text.startsWith("https://")) {
      return sendMessage(chatId, "⚠️ لطفاً یک لینک معتبر شروع شده با http یا https ارسال کنید:", env, false, [getNavKeyboardRow()]);
    }

    const normalizedUrl = normalizeGitHubUrl(text);
    userSession.deployPayload = userSession.deployPayload || {};
    userSession.deployPayload.templateIdx = "custom";
    userSession.deployPayload.templateUrl = normalizedUrl;
    userSession.deployPayload.templateName = "ورکر سفارشی 🛠️";
    userSession.deployPayload.isLegacy = false;
    userSession.deployPayload.kvBindings = [];
    userSession.deployPayload.vars = {};

    pushHistory(userSession, "AWAITING_CUSTOM_URL");
    userSession.state = "CHOOSE_CUSTOM_VAR_OPTION";
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));

    return sendCustomVarOptionSelection(chatId, env);
  }

  // --- STATE: AWAITING CUSTOM RESOURCES COUNT ---
  if (userSession.state === "AWAITING_CUSTOM_RESOURCES_COUNT") {
    const counts = text.split(/\s+/);
    if (counts.length !== 3 || counts.some(c => isNaN(parseInt(c, 10)))) {
      return sendMessage(chatId, "⚠️ لطفاً دقیقاً ۳ عدد وارد کنید (مثال: 1 1 2) یا 0 0 0 برای رد کردن:", env, false, [getNavKeyboardRow()]);
    }

    const [numKv, numD1, numVar] = counts.map(c => parseInt(c, 10));

    if (numKv === 0 && numD1 === 0 && numVar === 0) {
      pushHistory(userSession, "AWAITING_CUSTOM_RESOURCES_COUNT");
      userSession.state = "AWAITING_PROJECT_NAME";
      await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
      return sendProjectNamePrompt(chatId, env, userSession?.deployPayload?.type || "worker");
    }

    userSession.deployPayload.resourceQueue = [];
    for (let i = 1; i <= numKv; i++) {
      userSession.deployPayload.resourceQueue.push({ type: "kv", index: i, step: "NAME", name: "", id: "" });
    }
    for (let i = 1; i <= numD1; i++) {
      userSession.deployPayload.resourceQueue.push({ type: "d1", index: i, step: "NAME", name: "", id: "" });
    }
    for (let i = 1; i <= numVar; i++) {
      userSession.deployPayload.resourceQueue.push({ type: "var", index: i, step: "NAME", name: "", val: "" });
    }

    userSession.deployPayload.resourceIndex = 0;
    pushHistory(userSession, "AWAITING_CUSTOM_RESOURCES_COUNT");
    userSession.state = "COLLECTING_RESOURCES";
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));

    return promptCurrentResource(chatId, userSession, env);
  }

  // --- STATE: COLLECTING_RESOURCES (CUSTOM WIZARD) ---
  if (userSession.state === "COLLECTING_RESOURCES") {
    const queue = userSession.deployPayload.resourceQueue;
    const idx = userSession.deployPayload.resourceIndex;
    const item = queue[idx];

    if (item.type === "kv") {
      if (item.step === "NAME") {
        item.name = text;
        item.step = "ID";
        await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
        return promptCurrentResource(chatId, userSession, env);
      } else if (item.step === "ID") {
        item.id = text;
        return advanceResourceIndex(chatId, userSession, env);
      }
    } else if (item.type === "d1") {
      if (item.step === "NAME") {
        item.name = text;
        item.step = "ID";
        await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
        return promptCurrentResource(chatId, userSession, env);
      } else if (item.step === "ID") {
        item.id = text;
        return advanceResourceIndex(chatId, userSession, env);
      }
    } else if (item.type === "var") {
      if (item.step === "NAME") {
        item.name = text;
        item.step = "VAL";
        await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
        return promptCurrentResource(chatId, userSession, env);
      } else if (item.step === "VAL") {
        item.val = text;
        return advanceResourceIndex(chatId, userSession, env);
      }
    }
  }

  // --- STATE: AWAITING_PROJECT_NAME ---
  if (userSession.state === "AWAITING_PROJECT_NAME") {
    const validNameRegex = /^[a-z0-9-]+$/;
    if (!validNameRegex.test(text) || text.length > 63) {
      return sendMessage(chatId, "⚠️ نام پروژه فقط شامل حروف انگلیسی کوچک، اعداد و خط تیره (-) است. دوباره تلاش کنید:", env, false, [getNavKeyboardRow()]);
    }

    userSession.deployPayload = userSession.deployPayload || {};
    userSession.deployPayload.name = text;

    pushHistory(userSession, "AWAITING_PROJECT_NAME");

    const presetIdx = userSession.deployPayload.templateIdx;
    
    if (presetIdx === "custom") {
      return proceedToAccountStep(chatId, userSession, env);
    } else {
      const preset = PRESETS[presetIdx];
      const hasVars = (preset.vars && preset.vars.length > 0);

      if (hasVars) {
        userSession.state = "CHOOSE_VAR_MODE";
        await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
        return sendVarModeSelection(chatId, env);
      } else {
        return proceedToAccountStep(chatId, userSession, env);
      }
    }
  }

  // --- STATE: VAR_COLLECT_[varName] ---
  if (userSession.state.startsWith("VAR_COLLECT_")) {
    const varName = userSession.state.replace("VAR_COLLECT_", "");
    return proceedToNextVarOrDeploy(chatId, userSession, env, varName, text);
  }

  return sendMessage(chatId, "🤖 لطفاً یکی از گزینه‌های منو را انتخاب کنید:", env);
}

// --- STATE MACHINE FOR VARIABLE FLOWS ---
async function proceedToNextVarOrDeploy(chatId, session, env, currentVarName, val) {
  session.deployPayload = session.deployPayload || {};
  session.deployPayload.vars = session.deployPayload.vars || {};
  session.deployPayload.vars[currentVarName] = val;

  const currentPreset = PRESETS[session.deployPayload.templateIdx];

  // If user selected Auto-Generation mode, once mandatory inputs are collected, auto-generate all rest!
  if (session.deployPayload.autoGenTemplate) {
    session.deployPayload.vars = autoGenerateVars(currentPreset.vars, {
      ...session.deployPayload.vars,
      chatId: chatId.toString()
    });
    if (!session.deployPayload.vars["ADMIN_IDS"]) {
      session.deployPayload.vars["ADMIN_IDS"] = chatId.toString();
    }
    pushHistory(session, `VAR_COLLECT_${currentVarName}`);
    return proceedToAccountStep(chatId, session, env);
  }

  const collectedKeys = Object.keys(session.deployPayload.vars);
  const varNames = getVarNames(currentPreset.vars);
  const missingVar = varNames.find(v => !collectedKeys.includes(v));

  pushHistory(session, `VAR_COLLECT_${currentVarName}`);

  if (missingVar) {
    session.state = `VAR_COLLECT_${missingVar}`;
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(session));
    return sendVariablePrompt(chatId, missingVar, env);
  } else {
    return proceedToAccountStep(chatId, session, env);
  }
}

// --- PROCEED TO ACCOUNT STEP ---
async function proceedToAccountStep(chatId, session, env) {
  if (!session.accounts || session.accounts.length === 0) {
    return sendMessage(chatId, "⚠️ شما هنوز هیچ حساب کلادفلری به ربات اضافه نکرده‌اید. لطفاً ابتدا حساب اضافه کنید.", env);
  }

  if (session.accounts.length === 1) {
    session.deployPayload.account = session.accounts[0];
    session.state = "EXECUTING_DEPLOY";
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(session));
    await sendMessage(chatId, `👤 تنها یک حساب کاربری یافت شد. استقرار به طور خودکار بر روی حساب <b>${escapeHTML(session.accounts[0].name)}</b> آغاز می‌شود...\n\n⚡ در حال آماده‌سازی و استقرار...`, env);
    return executeTelegramDeployment(chatId, session, env);
  } else {
    session.state = "SELECT_ACCOUNT_DEST";
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(session));
    return sendAccountSelection(chatId, session, env);
  }
}

// --- TELEGRAM CALLBACK ACTIONS ---
async function handleTelegramCallback(cb, env) {
  const chatId = cb.message.chat.id.toString();
  const data = cb.data;
  const messageId = cb.message.message_id;

  let userSession = await env.BOT_KV.get(`session:${chatId}`, { type: "json" }) || { state: "IDLE", accounts: [], history: [] };
  if (!userSession.accounts) userSession.accounts = [];
  if (!userSession.history) userSession.history = [];

  await answerCallbackQuery(cb.id, env);

  if (data === "noop") return;

  // --- REFRESH PRESETS CACHE HANDLER (Admin Only) ---
  if (data === "refresh_presets_cache") {
    if (!(await checkIsAdmin(chatId, env))) {
      return sendMessage(chatId, "⛔ این عملیات فقط برای ادمین مجاز است.", env);
    }
    await sendMessage(chatId, "⏳ در حال دانلود و بروزرسانی آخرین نسخه کدهای قالب‌ها از مخازن گیت‌هاب...", env);
    await cacheAllPresets(env, true);
    return sendMessage(chatId, "✅ تمامی قالب‌ها با موفقیت بروزرسانی و مجدداً در حافظه ابری کش شدند.", env);
  }

  // --- ADMIN PRESETS AND UPDATES HANDLERS ---
  if (data === "admin_presets_main") {
    if (!(await checkIsAdmin(chatId, env))) return sendMessage(chatId, "⛔ دسترسی غیرمجاز.", env);
    return sendAdminPresetsMainMenu(chatId, env, messageId);
  }

  if (data.startsWith("adm_cat_")) {
    if (!(await checkIsAdmin(chatId, env))) return sendMessage(chatId, "⛔ دسترسی غیرمجاز.", env);
    const cat = data.replace("adm_cat_", "");
    return sendAdminCategoryPresets(chatId, env, cat, messageId);
  }

  if (data === "adm_tog_user_updates") {
    if (!(await checkIsAdmin(chatId, env))) return sendMessage(chatId, "⛔ دسترسی غیرمجاز.", env);
    await toggleAllowUserUpdates(env);
    return sendAdminPresetsMainMenu(chatId, env, messageId);
  }

  if (data.startsWith("adm_tog_")) {
    if (!(await checkIsAdmin(chatId, env))) return sendMessage(chatId, "⛔ دسترسی غیرمجاز.", env);
    const presetId = data.replace("adm_tog_", "");
    await togglePresetVisibility(presetId, env);
    const p = PRESETS.find(x => x.id === presetId);
    return sendAdminCategoryPresets(chatId, env, p?.category || "clashfa", messageId);
  }

  if (data === "adm_enable_all_presets") {
    if (!(await checkIsAdmin(chatId, env))) return sendMessage(chatId, "⛔ دسترسی غیرمجاز.", env);
    if (env && env.BOT_KV) {
      await env.BOT_KV.put("config:disabled_presets", JSON.stringify([]));
    }
    return sendAdminPresetsMainMenu(chatId, env, messageId);
  }

  if (data === "adm_flush_preset_cache") {
    if (!(await checkIsAdmin(chatId, env))) return sendMessage(chatId, "⛔ دسترسی غیرمجاز.", env);
    await sendMessage(chatId, "⏳ در حال پاکسازی کش و دریافت نسخه جدید قالب‌ها از گیت‌هاب...", env);
    await cacheAllPresets(env, true);
    return sendMessage(chatId, "✅ حافظه کش تمامی کدهای قالب‌ها پاکسازی و با آخرین نسخه گیت‌هاب همگام‌سازی شد.", env);
  }


  // --- BACK NAVIGATION LOGIC ---
  if (data === "step_back") {
    if (userSession.state === "COLLECTING_RESOURCES") {
      const queue = userSession.deployPayload.resourceQueue;
      let idx = userSession.deployPayload.resourceIndex;
      let item = queue[idx];

      if (item.step === "ID" || item.step === "VAL") {
        item.step = "NAME";
      } else {
        if (idx > 0) {
          idx -= 1;
          userSession.deployPayload.resourceIndex = idx;
          item = queue[idx];
          item.step = item.type === "var" ? "VAL" : "ID";
        } else {
          userSession.state = "AWAITING_CUSTOM_RESOURCES_COUNT";
          await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
          return sendCustomResourcesPrompt(chatId, env);
        }
      }

      await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
      return promptCurrentResource(chatId, userSession, env);
    }

    const prevState = popHistory(userSession);
    userSession.state = prevState;
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));

    if (prevState === "IDLE") return sendMainMenu(chatId, env);
    if (prevState === "SELECT_PLATFORM_TYPE") return sendPlatformTypeSelection(chatId, env);
    if (prevState === "SELECT_CATEGORY") return sendCategorySelection(chatId, env);
    if (prevState === "SELECT_TEMPLATE") {
      return sendTemplateSelection(chatId, env, userSession.deployPayload.type, userSession.deployPayload.category);
    }
    if (prevState === "AWAITING_CUSTOM_URL") {
      return sendMessage(chatId, "🔗 لطفاً لینک سورس ورکر سفارشی را ارسال کنید:", env, false, [getNavKeyboardRow()]);
    }
    if (prevState === "CHOOSE_CUSTOM_VAR_OPTION") return sendCustomVarOptionSelection(chatId, env);
    if (prevState === "AWAITING_CUSTOM_RESOURCES_COUNT") return sendCustomResourcesPrompt(chatId, env);
    if (prevState === "AWAITING_PROJECT_NAME") return sendProjectNamePrompt(chatId, env, userSession?.deployPayload?.type || "worker");
    if (prevState === "CHOOSE_VAR_MODE") {
      userSession.deployPayload.vars = {};
      await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
      return sendVarModeSelection(chatId, env);
    }
    if (prevState.startsWith("VAR_COLLECT_")) {
      const varName = prevState.replace("VAR_COLLECT_", "");
      if (userSession.deployPayload && userSession.deployPayload.vars) {
        delete userSession.deployPayload.vars[varName];
      }
      await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
      return sendVariablePrompt(chatId, varName, env);
    }
    return sendMainMenu(chatId, env);
  }

  if (data === "manage_accounts") {
    return sendAccountsManagement(chatId, userSession, env, messageId);
  }

  if (data === "add_cf_token") {
    userSession.state = "AWAITING_CF_TOKEN";
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
    return editMessageText(chatId, messageId, "🔑 لطفاً <b>API Token</b> خود را با دسترسی‌های کامل ارسال نمایید.", env, true);
  }

  if (data === "del_all_acc") {
    userSession.accounts = [];
    userSession.state = "IDLE";
    userSession.history = [];
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
    await logEvent(env, `خروج همزمان از تمامی حساب‌ها توسط کاربر ${chatId}`, "warning");
    await sendMessage(chatId, "🔒 خروج با موفقیت انجام شد. تمامی حساب‌ها از حافظه ربات پاک شدند.", env);
    return sendMainMenu(chatId, env);
  }

  if (data.startsWith("del_acc_")) {
    const idx = parseInt(data.replace("del_acc_", ""), 10);
    if (userSession.accounts && userSession.accounts[idx]) {
      const removed = userSession.accounts.splice(idx, 1);
      await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
      await logEvent(env, `حذف حساب کلادفلر: ${removed[0].name}`, "info");
      await sendMessage(chatId, "🗑️ حساب کلادفلر انتخاب شده با موفقیت برکنار شد.", env);
      return sendAccountsManagement(chatId, userSession, env);
    }
  }

  if (data.startsWith("view_acc_")) {
    const idx = parseInt(data.replace("view_acc_", ""), 10);
    const acc = userSession.accounts[idx];
    let sub = await env.BOT_KV.get(`subdomain:${acc.id}`);
    if (!sub || !sub.trim()) {
      sub = acc.subdomain;
    }
    const accNameStr = typeof acc.name === "string" ? acc.name : "";
    if (!sub || !sub.trim() || (!sub.includes("-") && (accNameStr.includes(".") || accNameStr.includes("-")))) {
      sub = await getWorkerSubdomain(acc.token, acc.id, env, acc.name);
      if (sub && acc.subdomain !== sub) {
        acc.subdomain = sub;
        await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
      }
    }
    const displaySub = sub || "ثبت نشده (تلاش برای دریافت خودکار)";
    
    const kb = [
      [{ text: "🔍 بررسی جامع مجوزهای توکن", callback_data: `check_perms_${idx}` }],
      [{ text: "🔄 استعلام زنده ساب‌دامین", callback_data: `refresh_sub_${idx}` }],
      [{ text: "✏️ ویرایش دستی ساب‌دامین", callback_data: `set_sub_${idx}` }],
      [{ text: "🔙 بازگشت به لیست حساب‌ها", callback_data: "manage_accounts" }]
    ];
    return sendMessage(chatId, `👤 <b>جزئیات حساب کلادفلر:</b>\n\n🔹 نام: <code>${escapeHTML(acc.name)}</code>\n🔹 شناسه: <code>${acc.id}</code>\n🔹 ساب‌دومین ورکرز: <code>${escapeHTML(displaySub)}</code>\n🔹 توکن: <code>${acc.token.substring(0, 8)}***</code>`, env, false, kb);
  }

  if (data.startsWith("check_perms_")) {
    const idx = parseInt(data.replace("check_perms_", ""), 10);
    const acc = userSession.accounts[idx];
    if (!acc) return sendMessage(chatId, "⚠️ حساب مورد نظر یافت نشد.", env);

    await sendMessage(chatId, `⏳ در حال بررسی و تست زنده کلیه مجوزهای توکن حساب <b>${escapeHTML(acc.name)}</b>...`, env);
    const perms = await validateTokenPermissions(acc.token, acc.id);

    let reportMsg = `📊 <b>گزارش جامع وضعیت مجوزهای توکن:</b>\n\n` +
      `👤 نام حساب: <b>${escapeHTML(acc.name)}</b>\n` +
      `🆔 شناسه اکانت: <code>${acc.id}</code>\n\n` +
      `🔹 <b>ورکرها، متغیرها و سکرت‌ها (Workers Scripts):</b> ${perms.workers ? "✅ مجاز و فعال" : "❌ فاقد مجوز"}\n` +
      `🔹 <b>صفحات و پروژه‌های وب (Pages Projects):</b> ${perms.pages ? "✅ مجاز و فعال" : "⚠️ فاقد مجوز"}\n` +
      `🔹 <b>دیتابیس کلید-مقدار (KV Storage):</b> ${perms.kv ? "✅ مجاز و فعال" : "⚠️ فاقد مجوز"}\n` +
      `🔹 <b>دیتابیس رابطه‌ای ابری (D1 Database):</b> ${perms.d1 ? "✅ مجاز و فعال" : "⚠️ فاقد مجوز"}\n` +
      `🔹 <b>اطلاعات و تنظیمات حساب (Account Settings):</b> ${perms.account ? "✅ مجاز و فعال" : "⚠️ فاقد مجوز"}\n` +
      `🔹 <b>استعلام ساب‌دومین (Workers Subdomain):</b> ${perms.subdomain ? "✅ مجاز و فعال" : "⚠️ فاقد مجوز"}\n` +
      `🔹 <b>فضای ابری ذخیره‌سازی فایل (R2 Storage):</b> ${perms.r2 ? "✅ مجاز و فعال" : "⚪ اختیاری / غیرفعال"}\n\n` +
      `💡 <i>توضیح: تنظیمات متغیرهای محیطی (Environment Variables) و کلیدهای محرمانه (Secrets) بخشی از مجوز Workers Scripts بوده و نیازی به مجوز جداگانه ندارند. فضای R2 نیز اختیاری بوده و توسط ورکرها استفاده نمی‌شود.</i>`;

    const kb = [
      [{ text: "🔄 تست مجدد مجوزها", callback_data: `check_perms_${idx}` }],
      [{ text: "🔙 بازگشت به جزئیات حساب", callback_data: `view_acc_${idx}` }]
    ];
    return sendMessage(chatId, reportMsg, env, false, kb);
  }

  if (data.startsWith("refresh_sub_")) {
    const idx = parseInt(data.replace("refresh_sub_", ""), 10);
    const acc = userSession.accounts[idx];
    await sendMessage(chatId, "⏳ در حال استعلام مستقیم ساب‌دامین از کلادفلر...", env);
    const liveSub = await refreshWorkerSubdomainLive(acc.token, acc.id, env);
    if (liveSub) {
      acc.subdomain = liveSub;
      await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
      return sendMessage(chatId, `✅ ساب‌دامین با موفقیت از کلادفلر استعلام و ذخیره شد:\n<code>${escapeHTML(liveSub)}</code>`, env);
    } else {
      return sendMessage(chatId, "⚠️ ساب‌دامین فعالی برای این حساب یافت نشد. می‌توانید با دکمه ویرایش دستی، ساب‌دامین را وارد کنید.", env);
    }
  }

  if (data.startsWith("set_sub_")) {
    const idx = parseInt(data.replace("set_sub_", ""), 10);
    userSession.state = `AWAITING_SUBDOMAIN_INPUT_${idx}`;
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
    return sendMessage(chatId, "✍️ لطفاً ساب‌دومین ورکرز اکانت خود را بدون پیشوند یا پسوند ارسال کنید:", env, true);
  }

  // --- FLOW START: SELECT DEPLOY TYPE ---
  if (data === "start_deploy") {
    userSession.deployPayload = {};
    userSession.state = "SELECT_PLATFORM_TYPE";
    userSession.history = ["IDLE"];
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
    return sendPlatformTypeSelection(chatId, env);
  }

  if (data === "cmd_new_worker") {
    userSession.deployPayload = { type: "worker" };
    userSession.state = "SELECT_CATEGORY";
    userSession.history = ["IDLE"];
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
    return sendCategorySelection(chatId, env);
  }

  if (data === "cmd_new_pages") {
    userSession.deployPayload = { type: "pages" };
    userSession.state = "SELECT_CATEGORY";
    userSession.history = ["IDLE"];
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
    return sendCategorySelection(chatId, env);
  }

  if (data.startsWith("platform_")) {
    const type = data.replace("platform_", "");
    userSession.deployPayload.type = type;
    
    pushHistory(userSession, "SELECT_PLATFORM_TYPE");
    userSession.state = "SELECT_CATEGORY";
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));

    return sendCategorySelection(chatId, env);
  }

  if (data.startsWith("cat_")) {
    const category = data.replace("cat_", "");
    userSession.deployPayload.category = category;

    pushHistory(userSession, "SELECT_CATEGORY");
    userSession.state = "SELECT_TEMPLATE";
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));

    return sendTemplateSelection(chatId, env, userSession.deployPayload.type, category, 0);
  }

  if (data.startsWith("tpl_page_")) {
    const parts = data.replace("tpl_page_", "").split("_");
    const category = parts[0];
    const page = parseInt(parts[1], 10);
    return sendTemplateSelection(chatId, env, userSession.deployPayload.type, category, page);
  }

  if (data.startsWith("tpl_idx_")) {
    const idxStr = data.replace("tpl_idx_", "");
    pushHistory(userSession, userSession.state);

    if (idxStr === "custom") {
      userSession.deployPayload.templateIdx = "custom";
      userSession.state = "AWAITING_CUSTOM_URL";
      await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
      return sendMessage(chatId, "🔗 لطفاً لینک سورس ورکر سفارشی را ارسال کنید (لینک‌های گیت‌هاب به صورت خودکار پشتیبانی می‌شوند):", env, false, [getNavKeyboardRow()]);
    } else {
      const idx = parseInt(idxStr, 10);
      const selectedPreset = PRESETS[idx];
      if (!selectedPreset) return sendMessage(chatId, "قالب مورد نظر یافت نشد.", env);

      userSession.deployPayload.templateIdx = idx;
      userSession.state = `VIEWING_PRESET_${idx}`;
      await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));

      const infoText = formatPresetInfoMessage(selectedPreset);
      const keyboard = [
        [{ text: "🚀 شروع استقرار ورکر", callback_data: `start_deploy_${idx}` }],
        [{ text: "🔙 بازگشت به لیست قالب‌ها", callback_data: `tpl_page_${selectedPreset.category}_0` }]
      ];
      return sendMessage(chatId, infoText, env, false, keyboard);
    }
  }

  if (data.startsWith("start_deploy_")) {
    const idx = parseInt(data.replace("start_deploy_", ""), 10);
    const selectedPreset = PRESETS[idx];
    if (!selectedPreset) return sendMessage(chatId, "قالب مورد نظر یافت نشد.", env);

    userSession.deployPayload.templateIdx = idx;
    userSession.deployPayload.templateName = selectedPreset.name;
    userSession.deployPayload.templateUrl = selectedPreset.url;
    userSession.deployPayload.isLegacy = selectedPreset.isLegacy;
    userSession.deployPayload.kvBindings = selectedPreset.kvBindings || [];
    userSession.deployPayload.d1Bindings = selectedPreset.d1Bindings || [];
    userSession.deployPayload.vars = {};

    pushHistory(userSession, `VIEWING_PRESET_${idx}`);
    userSession.state = "AWAITING_PROJECT_NAME";
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
    return sendProjectNamePrompt(chatId, env, userSession?.deployPayload?.type || "worker");
  }

  if (data === "custom_vars_none") {
    userSession.deployPayload.vars = {};
    pushHistory(userSession, "CHOOSE_CUSTOM_VAR_OPTION");
    userSession.state = "AWAITING_PROJECT_NAME";
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
    return sendProjectNamePrompt(chatId, env, userSession?.deployPayload?.type || "worker");
  }

  if (data === "custom_vars_yes") {
    pushHistory(userSession, "CHOOSE_CUSTOM_VAR_OPTION");
    userSession.state = "AWAITING_CUSTOM_RESOURCES_COUNT";
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
    return sendCustomResourcesPrompt(chatId, env);
  }

  if (data === "var_mode_auto") {
    const preset = PRESETS[userSession.deployPayload.templateIdx];
    const varNames = getVarNames(preset.vars);
    const needsBotToken = varNames.includes("BOT_TOKEN");
    
    if (needsBotToken) {
      await sendMessage(chatId, "⚙️ حالت خودکار فعال شد. برای اتصال ربات، لطفاً <b>توکن ربات تلگرام (Bot Token)</b> دریافتی از @BotFather را ارسال کنید (بقیه متغیرها به صورت خودکار ایجاد خواهند شد):", env, false, [getNavKeyboardRow()]);
      userSession.deployPayload.autoGenTemplate = true;
      userSession.state = "VAR_COLLECT_BOT_TOKEN";
      await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
    } else {
      userSession.deployPayload.vars = autoGenerateVars(preset.vars, { chatId: chatId.toString() });
      pushHistory(userSession, "CHOOSE_VAR_MODE");
      return proceedToAccountStep(chatId, userSession, env);
    }
  }

  if (data === "var_mode_manual") {
    const preset = PRESETS[userSession.deployPayload.templateIdx];
    const firstVarName = getVarName(preset.vars[0]);

    pushHistory(userSession, "CHOOSE_VAR_MODE");
    userSession.state = `VAR_COLLECT_${firstVarName}`;
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
    return sendVariablePrompt(chatId, firstVarName, env);
  }

  // --- SINGLE VARIABLE INLINE AUTO-GENERATOR ---
    if (data.startsWith("auto_gen_name_")) {
    const platform = data.replace("auto_gen_name_", "");
    const presetIdx = userSession.deployPayload ? userSession.deployPayload.templateIdx : null;
    const preset = (presetIdx !== null && presetIdx !== "custom") ? PRESETS[presetIdx] : null;
    const autoName = generateSafeWorkerName(preset, platform);
    
    userSession.deployPayload = userSession.deployPayload || {};
    userSession.deployPayload.name = autoName;
    pushHistory(userSession, "AWAITING_PROJECT_NAME");

    await sendMessage(chatId, `✨ نام تولیدشده برای پروژه شما:\n<code>${escapeHTML(autoName)}</code>`, env);

    if (presetIdx === "custom") {
      return proceedToAccountStep(chatId, userSession, env);
    } else {
      const hasVars = (preset && preset.vars && preset.vars.length > 0);
      if (hasVars) {
        userSession.state = "CHOOSE_VAR_MODE";
        await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
        return sendVarModeSelection(chatId, env);
      } else {
        return proceedToAccountStep(chatId, userSession, env);
      }
    }
  }

  if (data.startsWith("auto_gen_var_")) {
    const varName = data.replace("auto_gen_var_", "");
    let generatedVal = "";

    if (varName === "BOT_USERNAME" && userSession.deployPayload && userSession.deployPayload.vars && userSession.deployPayload.vars.BOT_TOKEN) {
      try {
        const tgRes = await fetchWithTimeout(`https://api.telegram.org/bot${userSession.deployPayload.vars.BOT_TOKEN}/getMe`, {}, 8000);
        const tgData = await tgRes.json();
        if (tgData.ok && tgData.result && tgData.result.username) {
          generatedVal = tgData.result.username;
        }
      } catch (_) {}
    }

    if (!generatedVal) {
      const singleVarObj = autoGenerateVars([varName], { chatId: chatId.toString() });
      generatedVal = singleVarObj[varName] || "";
    }

    return proceedToNextVarOrDeploy(chatId, userSession, env, varName, generatedVal);
  }

  if (data === "res_auto_kv") {
    const idx = userSession.deployPayload.resourceIndex;
    const item = userSession.deployPayload.resourceQueue[idx];
    item.id = "auto";
    return advanceResourceIndex(chatId, userSession, env);
  }

  if (data === "res_auto_val") {
    const idx = userSession.deployPayload.resourceIndex;
    const item = userSession.deployPayload.resourceQueue[idx];
    if (item.name === "UUID" || item.name === "uuid") {
      item.val = crypto.randomUUID();
    } else if (item.name === "TR_PASS" || item.name === "ADMIN_PASSWORD" || item.name === "ADMIN") {
      item.val = generateRandomString(CharsetTrojanPassword, 12);
    } else {
      item.val = generateRandomString(CharsetAlphaNumeric, 12);
    }
    return advanceResourceIndex(chatId, userSession, env);
  }

  if (data.startsWith("deploy_to_")) {
    const accIdx = parseInt(data.replace("deploy_to_", ""), 10);
    const selectedAccount = userSession.accounts[accIdx];
    userSession.deployPayload.account = selectedAccount;

    userSession.state = "EXECUTING_DEPLOY";
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
    return executeTelegramDeployment(chatId, userSession, env);
  }

  if (data === "list_projects") {
    if (!userSession.accounts || userSession.accounts.length === 0) {
      return sendMessage(chatId, "⚠️ ابتدا باید اکانت کلادفلر اضافه کنید.", env);
    }
    return handleTelegramListProjects(chatId, userSession, env);
  }

  if (data.startsWith("list_opts_")) {
    const accIdx = parseInt(data.replace("list_opts_", ""), 10);
    const account = userSession.accounts[accIdx];
    return displayTelegramProjects(chatId, account, env, accIdx);
  }

  // --- WORKER DETAILED MENU HANDLERS ---
  if (data.startsWith("wk_menu_")) {
    const idx = parseInt(data.replace("wk_menu_", ""), 10);
    if (userSession.listedWorkers && userSession.listedWorkers[idx]) {
      const workerName = userSession.listedWorkers[idx];
      userSession.activeWorker = workerName;
      await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));

      const keyboard = [
        [{ text: "⚙️ مشاهده و مدیریت بایندینگ‌ها (KV, D1, متغیرها)", callback_data: "manage_binds" }],
        [{ text: "🔄 بروزرسانی سورس‌کد با قالب‌های آماده", callback_data: "upd_wrk_code_menu" }],
        [{ text: "➕ افزودن / ویرایش متغیر محیطی", callback_data: "add_wrk_var_start" }],
        [{ text: "📥 دریافت و دانلود سورس‌کد ورکر (.js)", callback_data: `dl_wrk_code_${idx}` }],
        [{ text: "🗑️ حذف کامل ورکر", callback_data: "conf_del_wrk_sess" }],
        [{ text: "🔙 بازگشت به لیست پروژه‌ها", callback_data: `list_opts_${userSession.activeAccIdx}` }]
      ];

      return sendMessage(chatId, `🛠️ <b>منوی مدیریت ورکر:</b> <code>${escapeHTML(workerName)}</code>\n\nلطفاً یکی از گزینه‌های زیر را انتخاب کنید:`, env, false, keyboard);
    }
  }

  // --- DOWNLOAD WORKER SOURCE CODE ---
  if (data.startsWith("dl_wrk_code_")) {
    const workerName = userSession.activeWorker;
    const accIdx = userSession.activeAccIdx;
    const account = userSession.accounts[accIdx];

    await sendMessage(chatId, `⏳ در حال دریافت کدهای ورکر <code>${escapeHTML(workerName)}</code> از کلادفلر...`, env);
    try {
      const code = await getWorkerScriptCode(account.token, account.id, workerName);
      const filename = `${workerName}.js`;
      const caption = `📄 <b>سورس‌کد ورکر:</b> <code>${escapeHTML(workerName)}</code>\nحجم فایل: ${(code.length / 1024).toFixed(1)} کیلوبایت`;
      
      const sent = await sendChatAction(chatId, "upload_document", env);
      await sendTelegramDocument(chatId, filename, code, env, caption);
      if (!sent) {
        // Fallback: If document sending fails, send as chunked message
        await sendMessage(chatId, `<code>${escapeHTML(code.substring(0, 3000))}</code>`, env);
      }
    } catch (err) {
      await sendMessage(chatId, `❌ خطا در دریافت سورس‌کد:\n<code>${escapeHTML(err.message)}</code>`, env);
    }
    return;
  }

  if (data === "wk_menu_back") {
    if (userSession.listedWorkers && userSession.activeWorker) {
      const idx = userSession.listedWorkers.indexOf(userSession.activeWorker);
      if (idx !== -1) {
        const keyboard = [
          [{ text: "⚙️ مشاهده و مدیریت بایندینگ‌ها (KV, D1, متغیرها)", callback_data: "manage_binds" }],
          [{ text: "🔄 بروزرسانی سورس‌کد با قالب‌های آماده", callback_data: "upd_wrk_code_menu" }],
          [{ text: "➕ افزودن / ویرایش متغیر محیطی", callback_data: "add_wrk_var_start" }],
          [{ text: "📥 دریافت و دانلود سورس‌کد ورکر (.js)", callback_data: `dl_wrk_code_${idx}` }],
          [{ text: "🗑️ حذف کامل ورکر", callback_data: "conf_del_wrk_sess" }],
          [{ text: "🔙 بازگشت به لیست پروژه‌ها", callback_data: `list_opts_${userSession.activeAccIdx}` }]
        ];
        return sendMessage(chatId, `🛠️ <b>منوی مدیریت ورکر:</b> <code>${escapeHTML(userSession.activeWorker)}</code>\n\nلطفاً یکی از گزینه‌های زیر را انتخاب کنید:`, env, false, keyboard);
      }
    }
    return sendMainMenu(chatId, env);
  }

  // --- ADD / EDIT VARIABLE START ---
  if (data === "add_wrk_var_start") {
    const workerName = userSession.activeWorker;
    userSession.state = "AWAITING_WORKER_VAR";
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
    const keyboard = [[{ text: "❌ انصراف و بازگشت", callback_data: "wk_menu_back" }]];
    return sendMessage(chatId, `✏️ <b>افزودن یا ویرایش متغیر محیطی برای ورکر:</b> <code>${escapeHTML(workerName)}</code>\n\nلطفاً نام و مقدار متغیر را با فرمت <code>NAME=VALUE</code> ارسال نمایید.\n\n💡 <b>مثال‌ها:</b>\n<code>UUID=123e4567-e89b-12d3-a456-426614174000</code>\n<code>PROXYIP=speed.cloudflare.com</code>\n<code>PASSWORD=mySecret123</code>`, env, false, keyboard);
  }

  // --- UPDATE WORKER CODE PRESETS MENU ---
  if (data === "upd_wrk_code_menu" || data.startsWith("upd_wrk_page_")) {
    const canUpdate = await canUserUpdateWorker(chatId, env);
    if (!canUpdate) {
      return sendMessage(chatId, "⚠️ امکان بروزرسانی سورس‌کد در حال حاضر توسط مدیریت غیرفعال شده است.\nبه محض انتشار آپدیت جدید، این گزینه مجدداً فعال خواهد شد.", env);
    }

    const isAdm = await checkIsAdmin(chatId, env);
    const disabledPresets = await getDisabledPresets(env);

    const eligiblePresets = [];
    PRESETS.forEach((preset, index) => {
      const isOff = disabledPresets.includes(preset.id);
      if (isAdm || !isOff) {
        eligiblePresets.push({ preset, index, isOff });
      }
    });

    const page = data.startsWith("upd_wrk_page_") ? parseInt(data.replace("upd_wrk_page_", ""), 10) : 0;
    const workerName = userSession.activeWorker;
    const pageSize = 5;
    const totalPages = Math.ceil(eligiblePresets.length / pageSize) || 1;
    const curPage = Math.max(0, Math.min(page, totalPages - 1));
    const pageItems = eligiblePresets.slice(curPage * pageSize, (curPage + 1) * pageSize);

    const keyboard = [];
    pageItems.forEach(({ preset, index, isOff }) => {
      const label = isOff ? `❌ ${preset.name} (مخفی)` : preset.name;
      keyboard.push([{ text: label, callback_data: `upd_tpl_${index}` }]);
    });

    if (totalPages > 1) {
      const navRow = [];
      if (curPage > 0) {
        navRow.push({ text: "⬅️ قبلی", callback_data: `upd_wrk_page_${curPage - 1}` });
      }
      navRow.push({ text: `📄 ${curPage + 1} از ${totalPages}`, callback_data: "noop" });
      if (curPage < totalPages - 1) {
        navRow.push({ text: "بعدی ➡️", callback_data: `upd_wrk_page_${curPage + 1}` });
      }
      keyboard.push(navRow);
    }

    keyboard.push([{ text: "🔙 بازگشت به منوی ورکر", callback_data: "wk_menu_back" }]);

    return sendMessage(chatId, `🔄 <b>بروزرسانی سورس‌کد ورکر:</b> <code>${escapeHTML(workerName)}</code>\n\nقالب مورد نظر را انتخاب کنید تا آخرین نسخه سورس‌کد آن مستقیماً بر روی این ورکر جایگزین و مستقر شود (بایندینگ‌ها و منابع موجود حفظ خواهند شد):`, env, false, keyboard);
  }

  if (data.startsWith("upd_tpl_")) {
    const pIdx = parseInt(data.replace("upd_tpl_", ""), 10);
    const preset = PRESETS[pIdx];
    const workerName = userSession.activeWorker;

    if (!preset) return sendMessage(chatId, "⚠️ قالب یافت نشد.", env);

    const keyboard = [
      [{ text: `✅ بله، بروزرسانی به «${preset.name}»`, callback_data: `upd_exec_${pIdx}` }],
      [{ text: "❌ انصراف و بازگشت", callback_data: "wk_menu_back" }]
    ];

    return sendMessage(chatId, `⚠️ <b>تأییدیه بروزرسانی سورس‌کد ورکر:</b>\n\n🔹 ورکر هدف: <code>${escapeHTML(workerName)}</code>\n🔹 قالب جدید: <b>${escapeHTML(preset.name)}</b>\n🔹 توضیحات: ${escapeHTML(preset.summary || preset.description || "")}\n\nآیا مطمئن هستید که می‌خواهید سورس‌کد این ورکر به آخرین نسخه قالب فوق آپدیت شود؟\n(بایندینگ‌ها و متغیرهای کنونی ورکر حفظ و موارد لازم جدید اضافه خواهند شد).`, env, false, keyboard);
  }

  if (data.startsWith("upd_exec_")) {
    const pIdx = parseInt(data.replace("upd_exec_", ""), 10);
    const preset = PRESETS[pIdx];
    const workerName = userSession.activeWorker;
    const accIdx = userSession.activeAccIdx;
    const account = userSession.accounts[accIdx];

    await sendMessage(chatId, `⏳ در حال دریافت آخرین نسخه کدهای قالب «${escapeHTML(preset.name)}» و آماده‌سازی بایندینگ‌ها...`, env);

    try {
      const codeRes = await fetchWithTimeout(preset.url, {}, 15000);
      if (!codeRes.ok) throw new Error(`خطا در دریافت کد قالب (${codeRes.status})`);
      const code = await codeRes.text();

      const settings = await getWorkerSettings(account.token, account.id, workerName);
      let bindings = (settings && settings.bindings) ? [...settings.bindings] : [];

      if (preset.kvBindings && preset.kvBindings.length > 0) {
        for (const kvName of preset.kvBindings) {
          if (!bindings.some(b => b.name === kvName && b.type === "kv_namespace")) {
            const nsName = `${workerName}-${kvName}`.toLowerCase().replace(/[^a-z0-9_-]/g, "-");
            const nsId = await createKVNamespace(account.token, account.id, nsName);
            if (nsId) {
              bindings.push({ name: kvName, namespace_id: nsId, type: "kv_namespace" });
            }
          }
        }
      }

      if (preset.d1Bindings && preset.d1Bindings.length > 0) {
        for (const d1Name of preset.d1Bindings) {
          if (!bindings.some(b => b.name === d1Name && b.type === "d1")) {
            const dbName = `${workerName}-${d1Name}`.toLowerCase().replace(/[^a-z0-9_-]/g, "-");
            const dbId = await createD1Database(account.token, account.id, dbName);
            if (dbId) {
              bindings.push({ name: d1Name, id: dbId, database_id: dbId, type: "d1" });
              if (preset.id === "faceless-bot" || preset.id === "faceless_chat_bot") {
                const schemaSql = `\nCREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY AUTOINCREMENT, user_id_hash TEXT NOT NULL UNIQUE, encrypted_tg_id TEXT NOT NULL, nickname TEXT NOT NULL, link_token TEXT NOT NULL UNIQUE, is_link_active INTEGER NOT NULL DEFAULT 1, is_vacation INTEGER NOT NULL DEFAULT 0, delivery_mode TEXT NOT NULL DEFAULT 'direct', is_banned INTEGER NOT NULL DEFAULT 0, personal_rate_limit INTEGER NOT NULL DEFAULT 0, delivery_destination TEXT NOT NULL DEFAULT 'pv', created_at DATETIME DEFAULT CURRENT_TIMESTAMP, last_active DATETIME DEFAULT CURRENT_TIMESTAMP);\nCREATE INDEX IF NOT EXISTS idx_users_link_token ON users(link_token);\nCREATE INDEX IF NOT EXISTS idx_users_user_id_hash ON users(user_id_hash);\n`;
                await executeD1Statements(account.token, account.id, dbId, schemaSql);
              } else if (preset.id === "apex_panel" || preset.id === "apex") {
                const schemaSql = `\nCREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY AUTOINCREMENT, username TEXT NOT NULL UNIQUE, uuid TEXT NOT NULL UNIQUE, sub_token TEXT NOT NULL UNIQUE, trojan_pass TEXT NOT NULL DEFAULT '', trojan_hash TEXT NOT NULL DEFAULT '', quota_bytes INTEGER NOT NULL DEFAULT 0, used_bytes INTEGER NOT NULL DEFAULT 0, status TEXT NOT NULL DEFAULT 'active', note TEXT NOT NULL DEFAULT '', created_at INTEGER NOT NULL, updated_at INTEGER NOT NULL, expires_at INTEGER);\nCREATE INDEX IF NOT EXISTS idx_users_uuid ON users(uuid);\nCREATE INDEX IF NOT EXISTS idx_users_token ON users(sub_token);\nCREATE INDEX IF NOT EXISTS idx_users_trojan ON users(trojan_hash);\nCREATE INDEX IF NOT EXISTS idx_users_expires ON users(expires_at);\nCREATE INDEX IF NOT EXISTS idx_users_status ON users(status);\nCREATE TABLE IF NOT EXISTS settings (key TEXT PRIMARY KEY, value TEXT NOT NULL, updated_at INTEGER NOT NULL);\nCREATE TABLE IF NOT EXISTS usage (day TEXT NOT NULL, user_id INTEGER NOT NULL, up_bytes INTEGER NOT NULL DEFAULT 0, down_bytes INTEGER NOT NULL DEFAULT 0, PRIMARY KEY (day, user_id));\nCREATE INDEX IF NOT EXISTS idx_usage_day ON usage(day);\n`;
                await executeD1Statements(account.token, account.id, dbId, schemaSql);
              } else if (preset.id === "telegram_shipper_bot") {
                if (typeof SHIPPER_SCHEMA_SQL !== "undefined" && SHIPPER_SCHEMA_SQL) {
                  await executeD1Statements(account.token, account.id, dbId, SHIPPER_SCHEMA_SQL);
                }
                if (typeof SHIPPER_CITIES_SQL !== "undefined" && SHIPPER_CITIES_SQL) {
                  await executeD1Statements(account.token, account.id, dbId, SHIPPER_CITIES_SQL);
                }
              }
            }
          }
        }
      }

      if (preset.vars && preset.vars.length > 0) {
        const missingVars = [];
        preset.vars.forEach(rawV => {
          const vName = typeof rawV === "object" ? rawV.name : rawV;
          if (vName && !vName.startsWith("D1_ID_") && !bindings.some(b => b.name === vName)) {
            missingVars.push(vName);
          }
        });
        if (missingVars.length > 0) {
          const gen = autoGenerateVars(missingVars, { chatId: chatId.toString() });
          for (const [k, v] of Object.entries(gen)) {
            bindings.push({ name: k, text: v.toString(), type: "plain_text" });
          }
        }
      }

      await deployWorkerScript(account.token, account.id, workerName, code, bindings, 0, preset);

      const contextVars = {};
      bindings.forEach(b => { if (b.text) contextVars[b.name] = b.text; });

      const urlInfo = await resolveDeploymentUrls(account.token, account.id, workerName, "worker", preset, contextVars, env, account.name);
      const rawBaseUrl = urlInfo.rawBaseUrl;
      const finalUrl = urlInfo.primaryUrl;
      account.subdomain = urlInfo.subdomain;

      let customDomainsMsg = "";
      if (urlInfo.customUrls && urlInfo.customUrls.length > 0) {
        customDomainsMsg = `\n\n🌐 <b>دامنه‌های اختصاصی متصل (Custom Domains):</b>\n`;
        for (const cUrl of urlInfo.customUrls) {
          customDomainsMsg += `🔸 <a href="${cUrl}">${cUrl}</a>\n`;
        }
      }

      let updSuccessMsg = `🎉 <b>سورس‌کد ورکر با موفقیت بروزرسانی شد!</b>\n\n` +
        `🏷 <b>نام ورکر:</b> <code>${escapeHTML(workerName)}</code>\n` +
        `📦 <b>قالب اعمال‌شده:</b> <b>${escapeHTML(preset.name)}</b>\n` +
        `🌐 <b>آدرس ورکر:</b>\n<a href="${finalUrl}">${finalUrl}</a>` +
        `${customDomainsMsg}\n\n` +
        `✅ کدهای جدید بارگذاری و تمام بایندینگ‌های لازم بررسی و حفظ شدند.`;

      if (preset.id === "cf_vless_trojan_yongge") {
        const vlessUrl = `${rawBaseUrl}/${contextVars.uuid || ""}`;
        const trojanUrl = `${rawBaseUrl}/${contextVars.pswd || ""}`;
        updSuccessMsg += `\n\n🔗 <b>لینک‌های دسترسی و سابسکریپشن:</b>\n` +
          `🔹 <b>لینک ساب VLESS:</b> <a href="${vlessUrl}">${vlessUrl}</a>\n` +
          `🔹 <b>لینک ساب Trojan:</b> <a href="${trojanUrl}">${trojanUrl}</a>\n`;
      }

      await logEvent(env, `ورکر ${workerName} با موفقیت به قالب ${preset.name} بروزرسانی شد.`, "info");
      return sendMessage(chatId, updSuccessMsg, env, false, [[{ text: "🔙 بازگشت به منوی ورکر", callback_data: "wk_menu_back" }]]);

    } catch (err) {
      await logEvent(env, `خطا در بروزرسانی ورکر ${workerName}: ${err.message}`, "error");
      return sendMessage(chatId, `❌ خطا در بروزرسانی ورکر:\n<code>${escapeHTML(err.message)}</code>`, env, false, [[{ text: "🔙 بازگشت به منوی ورکر", callback_data: "wk_menu_back" }]]);
    }
  }

  if (data === "manage_binds") {
    return displayWorkerBindings(chatId, userSession, env);
  }

  if (data.startsWith("del_b_")) {
    const idx = parseInt(data.replace("del_b_", ""), 10);
    const bindings = userSession.activeBindings || [];
    if (bindings[idx]) {
      const targetBinding = bindings[idx];
      const filteredBindings = bindings.filter((_, i) => i !== idx);

      const workerName = userSession.activeWorker;
      const accIdx = userSession.activeAccIdx;
      const account = userSession.accounts[accIdx];

      await sendMessage(chatId, `⏳ در حال حذف بایندینگ <code>${escapeHTML(targetBinding.name)}</code> از ورکر...`, env);

      try {
        await updateWorkerBindings(account.token, account.id, workerName, filteredBindings);
        await logEvent(env, `بایندینگ ${targetBinding.name} از ورکر ${workerName} حذف شد.`, "warning");
        await sendMessage(chatId, `✅ بایندینگ <code>${escapeHTML(targetBinding.name)}</code> با موفقیت حذف شد.`, env);
        
        userSession.activeBindings = filteredBindings;
        await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
        return displayWorkerBindings(chatId, userSession, env);
      } catch (err) {
        await sendMessage(chatId, `❌ خطای حذف بایندینگ:\n<code>${escapeHTML(err.message)}</code>`, env);
        return displayWorkerBindings(chatId, userSession, env);
      }
    }
  }

  if (data === "del_all_b") {
    const workerName = userSession.activeWorker;
    const keyboard = [
      [
        { text: "💥 بله، همه حذف شوند", callback_data: "exec_del_all_b" },
        { text: "❌ لغو عملیات", callback_data: "manage_binds" }
      ]
    ];
    return sendMessage(chatId, `⚠️ آیا مطمئن هستید که می‌خواهید <b>تمامی</b> بایندینگ‌های ورکر <code>${escapeHTML(workerName)}</code> را حذف کنید؟ این عمل بلافاصله دسترسی ورکر به منابع را قطع می‌کند.`, env, false, keyboard);
  }

  if (data === "exec_del_all_b") {
    const workerName = userSession.activeWorker;
    const accIdx = userSession.activeAccIdx;
    const account = userSession.accounts[accIdx];

    await sendMessage(chatId, "⏳ در حال حذف تمامی بایندینگ‌های ورکر...", env);

    try {
      await updateWorkerBindings(account.token, account.id, workerName, []);
      await logEvent(env, `تمامی بایندینگ‌های ورکر ${workerName} حذف شدند.`, "warning");
      await sendMessage(chatId, "✅ تمامی بایندینگ‌ها با موفقیت حذف شدند.", env);
      
      userSession.activeBindings = [];
      await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
      return displayWorkerBindings(chatId, userSession, env);
    } catch (err) {
      await sendMessage(chatId, `❌ خطا در حذف تمامی بایندینگ‌ها:\n<code>${escapeHTML(err.message)}</code>`, env);
      return displayWorkerBindings(chatId, userSession, env);
    }
  }

  if (data === "conf_del_wrk_sess") {
    const workerName = userSession.activeWorker;
    const keyboard = [
      [
        { text: "🗑️ فقط حذف خود ورکر", callback_data: "exec_del_wrk_only" },
        { text: "💥 حذف ورکر + متغیرها و دیتابیس‌ها", callback_data: "exec_del_wrk_full" }
      ],
      [
        { text: "❌ لغو عملیات", callback_data: "wk_menu_back" }
      ]
    ];
    return sendMessage(chatId, `⚠️ <b>گزینه‌های حذف ورکر <code>${escapeHTML(workerName)}</code>:</b>\n\nلطفاً نوع حذف را مشخص فرمایید:\n\n1️⃣ <b>فقط حذف ورکر:</b> اسکریپت ورکر پاک می‌شود اما پایگاه‌های داده و متغیرها در کلادفلر حفظ می‌گردند.\n2️⃣ <b>حذف کامل ورکر + منابع:</b> علاوه بر اسکریپت، دیتابیس‌های KV و بایندینگ‌های اختصاصی متصل به این ورکر نیز پاک‌سازی می‌شوند.`, env, false, keyboard);
  }

  if (data === "exec_del_wrk_only" || data === "exec_del_wrk_sess") {
    const workerName = userSession.activeWorker;
    const accIdx = userSession.activeAccIdx;
    const account = userSession.accounts[accIdx];

    await sendMessage(chatId, `⏳ در حال حذف ورکر <code>${escapeHTML(workerName)}</code> از کلادفلر...`, env);
    try {
      await deleteWorkerScript(account.token, account.id, workerName);
      await logEvent(env, `ورکر ${workerName} با موفقیت حذف شد.`, "warning");
      await sendMessage(chatId, `✅ اسکریپت ورکر <code>${escapeHTML(workerName)}</code> با موفقیت حذف گردید (منابع حفظ شدند).`, env);
    } catch (err) {
      await sendMessage(chatId, `❌ خطا در حذف ورکر:\n<code>${escapeHTML(err.message)}</code>`, env);
    }
    return displayTelegramProjects(chatId, account, env, accIdx);
  }

  if (data === "exec_del_wrk_full") {
    const workerName = userSession.activeWorker;
    const accIdx = userSession.activeAccIdx;
    const account = userSession.accounts[accIdx];

    await sendMessage(chatId, `⏳ در حال حذف ورکر <code>${escapeHTML(workerName)}</code> و پاک‌سازی منابع متصل...`, env);
    let deletedResourcesCount = 0;
    try {
      try {
        const settings = await getWorkerSettings(account.token, account.id, workerName);
        if (settings && Array.isArray(settings.bindings)) {
          for (const b of settings.bindings) {
            if (b.type === "kv_namespace" && b.namespace_id) {
              const ok = await deleteKVNamespace(account.token, account.id, b.namespace_id);
              if (ok) deletedResourcesCount++;
            } else if (b.type === "d1" && b.database_id) {
              const ok = await deleteD1Database(account.token, account.id, b.database_id);
              if (ok) deletedResourcesCount++;
            }
          }
        }
      } catch (_) {}

      await deleteWorkerScript(account.token, account.id, workerName);
      await logEvent(env, `ورکر ${workerName} و تعداد ${deletedResourcesCount} منبع متصل حذف شدند.`, "warning");
      await sendMessage(chatId, `✅ ورکر <code>${escapeHTML(workerName)}</code> با موفقیت حذف گردید.\n📦 تعداد منابع اختصاصی پاک‌شده: <code>${deletedResourcesCount}</code>`, env);
    } catch (err) {
      await sendMessage(chatId, `❌ خطا در حذف کامل ورکر:\n<code>${escapeHTML(err.message)}</code>`, env);
    }
    return displayTelegramProjects(chatId, account, env, accIdx);
  }

  if (data.startsWith("conf_del_all_wrk_")) {
    const accIdx = parseInt(data.replace("conf_del_all_wrk_", ""), 10);
    const keyboard = [
      [
        { text: "💥 بله، همه ورکرها حذف شوند", callback_data: `exec_del_all_wrk_${accIdx}` },
        { text: "❌ انصراف", callback_data: `list_opts_${accIdx}` }
      ]
    ];
    return sendMessage(chatId, "⚠️⚠️⚠️ <b>هشدار جدی</b>\n\nآیا از حذف <b>تمامی</b> ورکرهای موجود بر روی این اکانت اطمینان دارید؟ تمامی اسکریپت‌های شما پاک خواهند شد!", env, false, keyboard);
  }

  if (data.startsWith("exec_del_all_wrk_")) {
    const accIdx = parseInt(data.replace("exec_del_all_wrk_", ""), 10);
    const account = userSession.accounts[accIdx];

    await sendMessage(chatId, "⏳ در حال حذف دسته جمعی تمام ورکرها... لطفاً صبور باشید.", env);
    try {
      const workers = await listWorkerScripts(account.token, account.id);
      let deletedCount = 0;
      for (const w of workers) {
        try {
          await deleteWorkerScript(account.token, account.id, w.id);
          deletedCount++;
        } catch (e) {
          await logEvent(env, `خطا در حذف ورکر ${w.id}: ${e.message}`, "error");
        }
      }
      await logEvent(env, `تعداد ${deletedCount} ورکر از اکانت ${account.name} حذف دسته‌جمعی شدند.`, "warning");
      await sendMessage(chatId, `✅ عملیات پایان یافت. تعداد <code>${deletedCount}</code> ورکر با موفقیت حذف شدند.`, env);
    } catch (err) {
      await sendMessage(chatId, `❌ خطا در حذف دسته جمعی:\n<code>${escapeHTML(err.message)}</code>`, env);
    }
    return displayTelegramProjects(chatId, account, env, accIdx);
  }

  if (data === "go_main") {
    userSession.state = "IDLE";
    userSession.history = [];
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));
    return sendMainMenu(chatId, env);
  }
}

// --- RESOURCE NAVIGATION FOR CUSTOM WIZARD ---
async function advanceResourceIndex(chatId, session, env) {
  session.deployPayload.resourceIndex += 1;
  pushHistory(session, "COLLECTING_RESOURCES");

  if (session.deployPayload.resourceIndex < session.deployPayload.resourceQueue.length) {
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(session));
    return promptCurrentResource(chatId, session, env);
  } else {
    return proceedToAccountStep(chatId, session, env);
  }
}

async function promptCurrentResource(chatId, session, env) {
  const queue = session.deployPayload.resourceQueue;
  const idx = session.deployPayload.resourceIndex;
  const item = queue[idx];

  const keyboard = [getNavKeyboardRow()];

  if (item.type === "kv") {
    if (item.step === "NAME") {
      return sendMessage(chatId, `📦 <b>دیتابیس KV (شماره ${item.index}):</b>\n\nنام متغیر بایندینگ (Binding Name) را وارد کنید (مثال: <code>KV</code>):`, env, false, keyboard);
    } else if (item.step === "ID") {
      const customKb = [
        [{ text: "🎲 ساخت خودکار توسط ربات", callback_data: "res_auto_kv" }],
        getNavKeyboardRow()
      ];
      return sendMessage(chatId, `📦 <b>دیتابیس KV (شماره ${item.index}):</b>\n\nشناسه Namespace ID دیتابیس KV خود را وارد کنید، یا روی دکمه ساخت خودکار کلیک کنید:`, env, false, customKb);
    }
  } else if (item.type === "d1") {
    if (item.step === "NAME") {
      return sendMessage(chatId, `🗄 <b>دیتابیس D1 (شماره ${item.index}):</b>\n\nنام متغیر بایندینگ (Binding Name) را وارد کنید (مثال: <code>DB</code> یا <code>IOT_DB</code>):`, env, false, keyboard);
    } else if (item.step === "ID") {
      return sendMessage(chatId, `🗄 <b>دیتابیس D1 (شماره ${item.index}):</b>\n\nشناسه دیتابیس D1 (Database ID) را وارد کنید یا خالی بگذارید برای ساخت خودکار:`, env, false, keyboard);
    }
  } else if (item.type === "var") {
    if (item.step === "NAME") {
      return sendMessage(chatId, `⚙️ <b>متغیر معمولی (شماره ${item.index}):</b>\n\nنام متغیر محیطی را وارد کنید (مثال: <code>ADMIN</code>):`, env, false, keyboard);
    } else if (item.step === "VAL") {
      const customKb = [
        [{ text: "🎲 تولید خودکار مقدار رندوم", callback_data: "res_auto_val" }],
        getNavKeyboardRow()
      ];
      return sendMessage(chatId, `⚙️ <b>متغیر معمولی (شماره ${item.index}):</b>\n\nمقدار متغیر <code>${escapeHTML(item.name)}</code> را وارد کنید:`, env, false, customKb);
    }
  }
}

// --- TELEGRAM DEPLOYMENT EXECUTOR ---
async function executeTelegramDeployment(chatId, session, env) {
  const { account, name, templateIdx, templateUrl, isLegacy, kvBindings, d1Bindings, vars, type, autoGenTemplate } = session.deployPayload;
  const activePreset = templateIdx !== "custom" ? PRESETS[templateIdx] : null;

  await sendChatAction(chatId, "typing", env);
  const statusMsgId = await sendMessage(chatId, "<code>[] %</code>\n⚡ در حال خواندن سورس کد قالب...", env);
  const updateProgress = async (msgText) => {
    if (statusMsgId) {
      await editMessageText(chatId, statusMsgId, msgText, env);
    } else {
      await sendMessage(chatId, msgText, env);
    }
  };
  let sourceCode = "";
  try {
    if (templateIdx === "custom") {
      sourceCode = await getPresetCode(null, env, templateUrl);
    } else {
      sourceCode = await getPresetCode(activePreset, env);
    }
  } catch (err) {
    await rollbackCreatedResources(account.token, account.id, createdResources, env);
    session.state = "IDLE";
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(session));
    return sendMessage(chatId, `❌ خطا در دریافت سورس کد:\n<code>${escapeHTML(err.message)}</code>`, env);
  }

  sourceCode += `\n\n/* Signed: ${generateRandomString(CharsetAlphaNumeric, 24)} */`;

  await updateProgress("<code>[] %</code>\n🛠️ در حال ساخت دیتابیس‌ها و تنظیم منابع اختصاصی...");
  try {
    const activeBindings = [];
    const createdResources = [];

    // Process presets' variables & DB mappings
    let finalVars = { ...vars };
    if (autoGenTemplate && activePreset) {
      finalVars = autoGenerateVars(activePreset.vars, { ...vars, chatId: chatId.toString() });
    }

    // Auto-detect BOT_USERNAME via Telegram API if needed
    if (finalVars.BOT_TOKEN && (!finalVars.BOT_USERNAME || finalVars.BOT_USERNAME === "")) {
      try {
        const tgRes = await fetchWithTimeout(`https://api.telegram.org/bot${finalVars.BOT_TOKEN}/getMe`, {}, 8000);
        const tgData = await tgRes.json();
        if (tgData.ok && tgData.result && tgData.result.username) {
          finalVars.BOT_USERNAME = tgData.result.username;
        }
      } catch (_) {}
    }

    // Ensure ADMIN_IDS has a value if preset needs it
    if (finalVars.hasOwnProperty("ADMIN_IDS") && (!finalVars.ADMIN_IDS || finalVars.ADMIN_IDS === "")) {
      finalVars.ADMIN_IDS = chatId.toString();
    }

    // Process presets' default KVs
    if (kvBindings && kvBindings.length > 0) {
      for (const kvName of kvBindings) {
        await updateProgress(`📦 در حال ایجاد دیتابیس KV با نام <code>${escapeHTML(kvName)}</code>...`);
        const kvNamespaceId = await createKVNamespace(account.token, account.id, `${name}-${kvName}`);
        if (kvNamespaceId) {
          createdResources.push({ type: "kv", id: kvNamespaceId, name: `${name}-${kvName}` });
          activeBindings.push({ name: kvName, namespace_id: kvNamespaceId, type: "kv_namespace" });
        }
      }
    }

    // Process presets' default D1 databases
    if (d1Bindings && d1Bindings.length > 0) {
      for (const d1Name of d1Bindings) {
        await updateProgress(`🗄 در حال ساخت فیزیکی دیتابیس D1 با نام <code>${escapeHTML(d1Name)}</code>...`);
        const sanitizedDbName = `${name}-${d1Name}`.toLowerCase().replace(/[^a-z0-9_-]/g, "-");
        const dbId = await createD1Database(account.token, account.id, sanitizedDbName);
        if (dbId) {
          createdResources.push({ type: "d1", id: dbId, name: sanitizedDbName });
          activeBindings.push({ name: d1Name, id: dbId, database_id: dbId, type: "d1" });
          if (!finalVars) finalVars = {};
          finalVars[`D1_ID_${d1Name}`] = dbId;

          // Execute D1 Database Schema if preset requires it
          if (templateIdx !== "custom") {
            const currentPreset = PRESETS[templateIdx];
            if (currentPreset && (currentPreset.id === "faceless-bot" || currentPreset.id === "faceless_chat_bot")) {
              await updateProgress("⚙️ در حال ساخت خودکار جدول‌های دیتابیس (users, chats, logs) برای بات چت ناشناس...");
              const schemaSql = `
CREATE TABLE IF NOT EXISTS users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id_hash TEXT NOT NULL UNIQUE,
  encrypted_tg_id TEXT NOT NULL,
  nickname TEXT NOT NULL,
  link_token TEXT NOT NULL UNIQUE,
  is_link_active INTEGER NOT NULL DEFAULT 1,
  is_vacation INTEGER NOT NULL DEFAULT 0,
  delivery_mode TEXT NOT NULL DEFAULT 'direct',
  is_banned INTEGER NOT NULL DEFAULT 0,
  personal_rate_limit INTEGER NOT NULL DEFAULT 0,
  delivery_destination TEXT NOT NULL DEFAULT 'pv',
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  last_active DATETIME DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX IF NOT EXISTS idx_users_link_token ON users(link_token);
CREATE INDEX IF NOT EXISTS idx_users_user_id_hash ON users(user_id_hash);
`;
              await executeD1Statements(account.token, account.id, dbId, schemaSql);
            } else if (currentPreset && (currentPreset.id === "apex_panel" || currentPreset.id === "apex")) {
              await updateProgress("⚙️ در حال ساخت خودکار جدول‌های دیتابیس D1 برای پنل Apex...");
              const schemaSql = `
CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY AUTOINCREMENT, username TEXT NOT NULL UNIQUE, uuid TEXT NOT NULL UNIQUE, sub_token TEXT NOT NULL UNIQUE, trojan_pass TEXT NOT NULL DEFAULT '', trojan_hash TEXT NOT NULL DEFAULT '', quota_bytes INTEGER NOT NULL DEFAULT 0, used_bytes INTEGER NOT NULL DEFAULT 0, status TEXT NOT NULL DEFAULT 'active', note TEXT NOT NULL DEFAULT '', created_at INTEGER NOT NULL, updated_at INTEGER NOT NULL, expires_at INTEGER);
CREATE INDEX IF NOT EXISTS idx_users_uuid ON users(uuid);
CREATE INDEX IF NOT EXISTS idx_users_token ON users(sub_token);
CREATE INDEX IF NOT EXISTS idx_users_trojan ON users(trojan_hash);
CREATE INDEX IF NOT EXISTS idx_users_expires ON users(expires_at);
CREATE INDEX IF NOT EXISTS idx_users_status ON users(status);
CREATE TABLE IF NOT EXISTS settings (key TEXT PRIMARY KEY, value TEXT NOT NULL, updated_at INTEGER NOT NULL);
CREATE TABLE IF NOT EXISTS usage (day TEXT NOT NULL, user_id INTEGER NOT NULL, up_bytes INTEGER NOT NULL DEFAULT 0, down_bytes INTEGER NOT NULL DEFAULT 0, PRIMARY KEY (day, user_id));
CREATE INDEX IF NOT EXISTS idx_usage_day ON usage(day);
`;
              await executeD1Statements(account.token, account.id, dbId, schemaSql);
            } else if (currentPreset && currentPreset.id === "telegram_shipper_bot") {
              await updateProgress("⚙️ در حال ساخت خودکار جدول‌های دیتابیس D1 و ثبت دیتابیس شهرهای ایران برای ربات جفت‌چین (شیپر)...");
              if (typeof SHIPPER_SCHEMA_SQL !== "undefined" && SHIPPER_SCHEMA_SQL) {
                await executeD1Statements(account.token, account.id, dbId, SHIPPER_SCHEMA_SQL);
              }
              if (typeof SHIPPER_CITIES_SQL !== "undefined" && SHIPPER_CITIES_SQL) {
                await executeD1Statements(account.token, account.id, dbId, SHIPPER_CITIES_SQL);
              }
            }
          }
        }
      }
    }



    if (finalVars) {
      for (let [key, val] of Object.entries(finalVars)) {
        if (key.startsWith("D1_ID_")) {
          const bindingName = key.replace("D1_ID_", "");
          if (!activeBindings.some(b => b.name === bindingName && b.type === "d1")) {
            let dbId = val;
            if (dbId === "auto" || !dbId) {
              await updateProgress(`🗄 در حال ایجاد فیزیکی دیتابیس D1 با نام <code>${escapeHTML(bindingName)}</code>...`);
              const sanitizedDbName = `${name}-${bindingName}`.toLowerCase().replace(/[^a-z0-9_-]/g, "-");
              dbId = await createD1Database(account.token, account.id, sanitizedDbName);
              finalVars[key] = dbId;
            }

            activeBindings.push({
              name: bindingName,
              id: dbId,
              database_id: dbId,
              type: "d1"
            });
            createdResources.push({ type: "d1", id: dbId, name: `${name}-${bindingName}` });

            // Execute D1 Database Schema if preset requires it
            if (activePreset && dbId) {
              if (activePreset.id === "faceless-bot" || activePreset.id === "faceless_chat_bot") {
                await updateProgress("⚙️ در حال ساخت خودکار جدول‌های دیتابیس (users, chats, logs) برای بات چت ناشناس...");
                const schemaSql = `\nCREATE TABLE IF NOT EXISTS users (\n  user_id INTEGER PRIMARY KEY,\n  gender TEXT,\n  target_gender TEXT,\n  status TEXT DEFAULT 'idle',\n  chat_id TEXT DEFAULT NULL,\n  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP\n);\nCREATE TABLE IF NOT EXISTS chats (\n  chat_id TEXT PRIMARY KEY,\n  user1 INTEGER,\n  user2 INTEGER,\n  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP\n);\nCREATE TABLE IF NOT EXISTS logs (\n  id INTEGER PRIMARY KEY AUTOINCREMENT,\n  user_id INTEGER,\n  action TEXT,\n  details TEXT,\n  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP\n);\n`;
                await executeD1Statements(account.token, account.id, dbId, schemaSql);
              } else if (activePreset && (activePreset.id === "apex_panel" || activePreset.id === "apex")) {
                await updateProgress("⚙️ در حال ساخت خودکار جدول‌های دیتابیس D1 برای پنل Apex...");
                const schemaSql = `\nCREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY AUTOINCREMENT, username TEXT NOT NULL UNIQUE, uuid TEXT NOT NULL UNIQUE, sub_token TEXT NOT NULL UNIQUE, trojan_pass TEXT NOT NULL DEFAULT '', trojan_hash TEXT NOT NULL DEFAULT '', quota_bytes INTEGER NOT NULL DEFAULT 0, used_bytes INTEGER NOT NULL DEFAULT 0, status TEXT NOT NULL DEFAULT 'active', note TEXT NOT NULL DEFAULT '', created_at INTEGER NOT NULL, updated_at INTEGER NOT NULL, expires_at INTEGER);\nCREATE INDEX IF NOT EXISTS idx_users_uuid ON users(uuid);\nCREATE INDEX IF NOT EXISTS idx_users_token ON users(sub_token);\nCREATE INDEX IF NOT EXISTS idx_users_trojan ON users(trojan_hash);\nCREATE INDEX IF NOT EXISTS idx_users_expires ON users(expires_at);\nCREATE INDEX IF NOT EXISTS idx_users_status ON users(status);\nCREATE TABLE IF NOT EXISTS settings (key TEXT PRIMARY KEY, value TEXT NOT NULL, updated_at INTEGER NOT NULL);\nCREATE TABLE IF NOT EXISTS usage (day TEXT NOT NULL, user_id INTEGER NOT NULL, up_bytes INTEGER NOT NULL DEFAULT 0, down_bytes INTEGER NOT NULL DEFAULT 0, PRIMARY KEY (day, user_id));\nCREATE INDEX IF NOT EXISTS idx_usage_day ON usage(day);\n`;
                await executeD1Statements(account.token, account.id, dbId, schemaSql);
              } else if (activePreset && activePreset.id === "telegram_shipper_bot") {
                await updateProgress("⚙️ در حال ساخت خودکار جدول‌های دیتابیس D1 و ثبت دیتابیس شهرهای ایران برای ربات جفت‌چین (شیپر)...");
                if (typeof SHIPPER_SCHEMA_SQL !== "undefined" && SHIPPER_SCHEMA_SQL) {
                  await executeD1Statements(account.token, account.id, dbId, SHIPPER_SCHEMA_SQL);
                }
                if (typeof SHIPPER_CITIES_SQL !== "undefined" && SHIPPER_CITIES_SQL) {
                  await executeD1Statements(account.token, account.id, dbId, SHIPPER_CITIES_SQL);
                }
              }
            }
          }
        } else {
          activeBindings.push({
            name: key,
            text: val ? val.toString() : "",
            type: "plain_text"
          });
        }
      }
    }

    // Handle custom wizard resources if applicable
    if (session.deployPayload.resourceQueue && session.deployPayload.resourceQueue.length > 0) {
      for (const item of session.deployPayload.resourceQueue) {
        if (item.type === "kv") {
          let kvId = item.id;
          if (kvId === "auto" || !kvId) {
            await sendMessage(chatId, `📦 در حال ایجاد خودکار دیتابیس KV برای بایندینگ ${escapeHTML(item.name)}...`, env);
            kvId = await createKVNamespace(account.token, account.id, `${name}-${item.name}`);
          }
          activeBindings.push({ name: item.name, namespace_id: kvId, type: "kv_namespace" });
        } else if (item.type === "d1") {
          let d1Id = item.id;
          if (d1Id === "auto" || !d1Id) {
            await updateProgress(`🗄 در حال ساخت فیزیکی دیتابیس D1 برای بایندینگ ${escapeHTML(item.name)}...`);
            const sanitizedDbName = `${name}-${item.name}`.toLowerCase().replace(/[^a-z0-9_-]/g, "-");
            d1Id = await createD1Database(account.token, account.id, sanitizedDbName);
            createdResources.push({ type: "d1", id: d1Id, name: sanitizedDbName });
          }
          activeBindings.push({ name: item.name, database_id: d1Id, type: "d1" });
        } else if (item.type === "var") {
          activeBindings.push({ name: item.name, text: item.val ? item.val.toString() : "", type: "plain_text" });
        }
      }
    }

    if (activePreset && (activePreset.id === "clashfa_cf_deployer_bot" || activePreset.id === "cf_deployer_bot")) {
      const tToken = finalVars.TELEGRAM_BOT_TOKEN || finalVars.BOT_TOKEN;
      if (tToken) {
        if (!activeBindings.some(b => b.name === "TELEGRAM_BOT_TOKEN")) {
          activeBindings.push({ name: "TELEGRAM_BOT_TOKEN", text: tToken.toString(), type: "plain_text" });
        }
        if (!activeBindings.some(b => b.name === "BOT_TOKEN")) {
          activeBindings.push({ name: "BOT_TOKEN", text: tToken.toString(), type: "plain_text" });
        }
      }
    }

    await updateProgress("<code>[] %</code>\n🚀 در حال انتشار ورکر روی کلادفلر...");

    if (type === "pages") {
      await createPagesProject(account.token, account.id, name, activeBindings);
      await deployPagesAsset(account.token, account.id, name, sourceCode);
    } else {
      const deployResult = await deployWorkerScript(account.token, account.id, name, sourceCode, activeBindings, 0, activePreset);
      const actualDeployedName = (deployResult && deployResult.deployedName) ? deployResult.deployedName : name;
      await enableWorkerSubdomain(account.token, account.id, actualDeployedName);
    }

    const deployedProjectName = typeof actualDeployedName !== "undefined" ? actualDeployedName : name;
    // Resolve workers subdomain, custom domains & path suffix across all scenarios
    const urlInfo = await resolveDeploymentUrls(account.token, account.id, deployedProjectName, type, activePreset, finalVars, env, account.name);
    const rawBaseUrl = urlInfo.rawBaseUrl;
    const finalUrl = urlInfo.primaryUrl;
    account.subdomain = urlInfo.subdomain;

    // Build precise success variable list output
    // Build comprehensive success variable and resource list output
    let varsMsg = "";

    if (activePreset && activePreset.d1Bindings && activePreset.d1Bindings.length > 0) {
      varsMsg += "\n\n🗄 <b>دیتابیس‌های ابری D1 متصل‌شده:</b>\n";
      for (const d1 of activePreset.d1Bindings) {
        varsMsg += `🔸 دیتابیس D1: متغیر بایندینگ <code>${escapeHTML(d1)}</code> (ساخته و متصل شد)\n`;
      }
    }

    if (activePreset && activePreset.kvBindings && activePreset.kvBindings.length > 0) {
      varsMsg += "\n\n📦 <b>دیتابیس‌های ذخیره‌سازی KV متصل‌شده:</b>\n";
      for (const kv of activePreset.kvBindings) {
        varsMsg += `🔸 دیتابیس KV: متغیر بایندینگ <code>${escapeHTML(kv)}</code> (متصل شد)\n`;
      }
    }

    if (finalVars && Object.keys(finalVars).length > 0) {
      varsMsg += "\n🔑 <b>مشخصات و متغیرهای ثبت‌شده</b> (برای مشاهده کلیک کنید):\n<blockquote expandable>";
      for (const [k, v] of Object.entries(finalVars)) {
        if (k.startsWith("D1_ID_")) continue;
        if (k === "BOT_USERNAME") {
          const cleanUser = v.toString().replace(/^@/, "");
          varsMsg += `🔸 <b>نام کاربری ربات:</b> @${escapeHTML(cleanUser)} (<a href="https://t.me/${escapeHTML(cleanUser)}">ورود به ربات</a>)\n`;
        } else {
          varsMsg += `🔸 <code>${k}</code>: <code>${escapeHTML(v.toString())}</code>\n`;
        }
      }
      varsMsg += "</blockquote>";
    }

    if (activePreset) {
      if (activePreset.id === "hamed_panel") {
        varsMsg += "\n🖥️ <b>اطلاعات ورود به پنل حامد (Hamed Panel):</b>\n";
        varsMsg += "🔸 مسیر پنل: <code>/panel</code>\n";
        varsMsg += "🔸 نام کاربری پیش‌فرض: <code>admin</code>\n";
        varsMsg += "🔸 رمز عبور پیش‌فرض: <code>admin</code>\n";
      } else if (activePreset.id === "apex_panel") {
        varsMsg += "\n🖥️ <b>اطلاعات ورود به پنل اپکس (Apex Panel):</b>\n";
        varsMsg += "🔸 مسیر پنل: <code>/apex/panel</code>\n";
        varsMsg += "🔸 دیتابیس D1: بایندینگ <code>netra</code> متصل و جدول‌ها ساخته شدند.\n";
        varsMsg += "🔸 وضعیت رمز عبور: در اولین ورود به پنل، فرم تعیین رمز عبور دلخواه برای شما باز می‌شود.\n";
      } else if (activePreset.id === "netra_panel") {
        varsMsg += "\n🖥️ <b>اطلاعات ورود به پنل نترا (Netra Panel):</b>\n";
        varsMsg += "🔸 مسیر پنل: <code>/panel</code>\n";
        varsMsg += "🔸 دیتابیس KV: متغیر <code>kv</code> متصل شد\n";
        varsMsg += "🔸 وضعیت پسورد: بدون رمز پیش‌فرض (در اولین ورود، می‌توانید رمز عبور دلخواه خود را تعیین یا رد کنید).\n";
      } else if (activePreset.id === "nahan") {
        varsMsg += "\n🖥️ <b>اطلاعات ورود به پنل نهان (Nahan):</b>\n";
        varsMsg += "🔸 مسیر پنل: <code>/sync/dash</code>\n";
        varsMsg += "🔸 نام کاربری / رمز عبور پیش‌فرض: <code>admin</code>\n";
      } else if (activePreset.id === "irnova") {
        varsMsg += "\n🖥️ <b>اطلاعات ورود به پنل نوا (IRNova):</b>\n";
        varsMsg += "🔸 مسیر پنل: <code>/admin</code>\n";
        varsMsg += "🔸 رمز عبور پیش‌فرض: <code>admin123</code>\n";
      } else if (activePreset.id === "edgetunnel") {
        varsMsg += "\n🖥️ <b>اطلاعات ورود به پنل:</b>\n";
        varsMsg += "🔸 مسیر پنل: <code>/admin</code>\n";
      } else if (activePreset.id === "faceless-bot" || activePreset.id === "faceless_chat_bot") {
        varsMsg += "\n🤖 <b>راه‌اندازی ۳ در ۱ ربات فیسلس:</b>\n";
        varsMsg += "🔸 مسیر ست‌آپ: <code>/setup</code>\n";
        varsMsg += "🔸 عملکرد: ساخت خودکار جداول دیتابیس D1، اتصال وب‌هوک و ثبت منوی دستورات فارسی.\n";
      } else if (activePreset.id === "proxygosha") {
        varsMsg += "\n✈️ <b>اطلاعات ورود به پنل پروکسی‌گوشا (ProxyGosha):</b>\n";
        varsMsg += `🔸 مسیر پنل: <code>/${finalVars.ADMIN_KEY || "ADMIN_KEY"}</code>\n`;
        varsMsg += `🔸 رمز عبور پنل (ADMIN_KEY): <code>${escapeHTML(finalVars.ADMIN_KEY || "")}</code>\n`;
        if (finalVars.SECRET) varsMsg += `🔸 سکرت ثابت (SECRET): <code>${escapeHTML(finalVars.SECRET || "")}</code>\n`;
      } else if (activePreset.id === "seydi_webproxy") {
        varsMsg += "\n🛰️ <b>اطلاعات ورود به پنل پروکسی تلگرام سیدی (WebProxy):</b>\n";
        varsMsg += `🔸 مسیر پنل: <code>/${finalVars.SECRET || "SECRET"}</code>\n`;
        varsMsg += `🔸 سکرت اتصال (SECRET): <code>${escapeHTML(finalVars.SECRET || "")}</code>\n`;
      } else if (activePreset.id === "telegram_shipper_bot") {
        varsMsg += "\n💘 <b>اطلاعات ربات جفت‌چین (شیپر) تلگرام:</b>\n";
        varsMsg += "🔸 دیتابیس D1: بایندینگ <code>DB</code> متصل و جدول‌ها + دیتابیس شهرهای ایران ایجاد شدند.\n";
        varsMsg += "🔸 مسیر فعال‌سازی وبهوک: <code>/set_webhook</code>\n";
      }
    }

    if (session.deployPayload.resourceQueue && session.deployPayload.resourceQueue.length > 0) {
      varsMsg += "\n\n📦 <b>منابع متصل شده سفارشی:</b>\n";
      for (const item of session.deployPayload.resourceQueue) {
        if (item.type === "kv") {
          varsMsg += `🔸 دیتابیس [KV] با متغیر: <code>${item.name}</code>\n`;
        } else if (item.type === "d1") {
          varsMsg += `🔸 دیتابیس [D1] با متغیر: <code>${item.name}</code> (شناسه: <code>${item.id}</code>)\n`;
        } else if (item.type === "var") {
          varsMsg += `🔸 متغیر [Plain] با نام <code>${item.name}</code>: <code>${escapeHTML(item.val.toString())}</code>\n`;
        }
      }
    }

    // Special automated post-deploy webhook setup for Telegram bots
    let postDeployNotice = "";
    if (activePreset && activePreset.id === "telegram_shipper_bot") {
      await updateProgress("<code>[] %</code>\n⏳ در حال فعال‌سازی خودکار وبهوک ربات جفت‌چین...");
      try {
        await new Promise(resolve => setTimeout(resolve, 3000));
        const setupUrl = `${rawBaseUrl}/set_webhook`;
        const setupRes = await fetchWithTimeout(setupUrl, {}, 10000).catch(() => null);
        const setupOk = setupRes && setupRes.ok;
        postDeployNotice = `

💘 <b>وضعیت راه‌اندازی ربات جفت‌چین (شیپر) تلگرام:</b>
` +
          `🔹 فعال‌سازی وبهوک (/set_webhook): ${setupOk ? "✅ با موفقیت فعال شد" : '⚠️ در صورت لزوم باز کنید: <a href="' + setupUrl + '">لینک فعال‌سازی</a>'}
` +
          (finalVars.BOT_TOKEN ? `🔹 توکن ثبت‌شده: <code>${escapeHTML(finalVars.BOT_TOKEN.toString())}</code>
` : "");
      } catch (e) {
        postDeployNotice = `

⚠️ جهت تکمیل راه‌اندازی، آدرس زیر را یک‌بار در مرورگر باز کنید:
` +
          `👉 <code>${rawBaseUrl}/set_webhook</code>
`;
      }
    } else if (activePreset && (activePreset.id === "just_one_game_bot" || activePreset.id === "kelex_ai_bot" || activePreset.id === "tg_rich_studio" || activePreset.id === "chainsaz_bot")) {
      await updateProgress(`<code>[] %</code>\n⏳ در حال راه‌اندازی خودکار <b>${escapeHTML(activePreset.name)}</b>...`);
      try {
        await new Promise(resolve => setTimeout(resolve, 3000));
        let setupUrl = `${rawBaseUrl}/setup`;
        if (activePreset.id === "kelex_ai_bot" && finalVars.WEBHOOK_SECRET) {
          setupUrl += `?secret=${encodeURIComponent(finalVars.WEBHOOK_SECRET)}`;
        } else if (activePreset.id === "chainsaz_bot" && finalVars.SETUP_SECRET) {
          setupUrl += `?key=${encodeURIComponent(finalVars.SETUP_SECRET)}`;
        }
        const setupRes = await fetchWithTimeout(setupUrl, {}, 12000).catch(() => null);
        const setupOk = setupRes && setupRes.ok;
        postDeployNotice = `\n\n🤖 <b>وضعیت راه‌اندازی خودکار (${escapeHTML(activePreset.name)}):</b>\n` +
          `🔹 عملیات ست‌آپ (/setup): ${setupOk ? "✅ با موفقیت انجام شد" : '⚠️ در صورت لزوم باز کنید: <a href="' + setupUrl + '">لینک /setup</a>'}\n`;
      } catch (e) {
        postDeployNotice = `\n\n⚠️ جهت تکمیل راه‌اندازی، آدرس زیر را یک‌بار در مرورگر باز کنید:\n👉 <code>${rawBaseUrl}/setup</code>\n`;
      }
    } else if (activePreset && (activePreset.id === "faceless-bot" || activePreset.id === "faceless_chat_bot")) {
      await updateProgress("<code>[] %</code>\n⏳ در حال راه‌اندازی خودکار ۳ در ۱ ربات فیسلس...");
      try {
        await new Promise(resolve => setTimeout(resolve, 3000));
        const setupSecretQuery = finalVars.WEBHOOK_SECRET ? `?secret=${encodeURIComponent(finalVars.WEBHOOK_SECRET)}` : "";
        const setupUrl = `${rawBaseUrl}/setup${setupSecretQuery}`;
        const setupRes = await fetchWithTimeout(setupUrl, {}, 10000).catch(() => null);
        const setupOk = setupRes && setupRes.ok;
        postDeployNotice = `\n\n🤖 <b>وضعیت راه‌اندازی خودکار ۳ در ۱ فیسلس:</b>\n` +
          `🔹 عملیات ست‌آپ (/setup): ${setupOk ? "✅ با موفقیت انجام شد" : '⚠️ در صورت لزوم باز کنید: <a href="' + setupUrl + '">لینک /setup</a>'}\n` +
          (finalVars.BOT_USERNAME ? `🔹 آیدی ربات: @${finalVars.BOT_USERNAME.toString().replace(/^@/, "")} (<a href="https://t.me/${finalVars.BOT_USERNAME.toString().replace(/^@/, "")}">ورود به ربات</a>)\n` : "");
      } catch (e) {
        const setupSecretQuery = finalVars.WEBHOOK_SECRET ? `?secret=${encodeURIComponent(finalVars.WEBHOOK_SECRET)}` : "";
        postDeployNotice = `\n\n⚠️ جهت تکمیل راه‌اندازی، آدرس زیر را یک‌بار در مرورگر باز کنید:\n` +
          `👉 <code>${rawBaseUrl}/setup${setupSecretQuery}</code>\n`;
      }
    } else if (activePreset && activePreset.id === "tg_proxy_assistant") {
      await updateProgress("<code>[] %</code>\n⏳ در حال فعال‌سازی خودکار وب‌هوک ربات تلگرام...");
      try {
        await new Promise(resolve => setTimeout(resolve, 3000));
        let whOk = false;
        if (finalVars.BOT_TOKEN) {
          const webhookTarget = `${rawBaseUrl}/webhook`;
          const tgApi = `https://api.telegram.org/bot${finalVars.BOT_TOKEN}/setWebhook?url=${encodeURIComponent(webhookTarget)}`;
          const res = await fetchWithTimeout(tgApi, {}, 8000);
          const data = await res.json();
          whOk = data && data.ok;
        }
        postDeployNotice = `\n\n🤖 <b>وضعیت راه‌اندازی وب‌هوک:</b>\n` +
          `🔹 وبهوک تلگرام: ${whOk ? "✅ فعال شد" : "⚠️ فعال‌سازی خودکار انجام نشد (بررسی توکن ربات)"}\n` +
          `🔹 پنل وب مدیریت: <a href="${rawBaseUrl}">ورود به داشبورد</a> (رمز: <code>${finalVars.ADMIN_PASSWORD || ""}</code>)\n`;
      } catch (e) {
        postDeployNotice = `\n\n⚠️ خطا در فعال‌سازی خودکار وب‌هوک: ${e.message}\n`;
      }
    } else if (activePreset && activePreset.id === "cf_decryptor_bot") {
      await updateProgress("<code>[] %</code>\n⏳ در حال فعال‌سازی خودکار وب‌هوک ربات دیکریپتور...");
      try {
        await new Promise(resolve => setTimeout(resolve, 3000));
        const setupUrl = `${rawBaseUrl}/setup?action=setWebhook`;
        const setupRes = await fetchWithTimeout(setupUrl, { method: "POST" }, 10000).catch(() => null);
        const setupOk = setupRes && setupRes.ok;
        postDeployNotice = `\n\n🤖 <b>وضعیت راه‌اندازی ربات دیکریپتور:</b>\n` +
          `🔹 صفحه راه‌اندازی ربات: <a href="${rawBaseUrl}/setup">${rawBaseUrl}/setup</a>\n` +
          `🔹 ثبت خودکار وب‌هوک: ${setupOk ? "✅ با موفقیت انجام شد" : '⚠️ در صورت نیاز وارد لینک بالا شوید و دکمه راه‌اندازی را بزنید'}\n` +
          `🔹 داشبورد وب (رمزگشایی مستقیم): <a href="${rawBaseUrl}/">${rawBaseUrl}/</a>\n`;
      } catch (e) {
        postDeployNotice = `\n\n⚙️ <b>صفحه راه‌اندازی ربات:</b>\n<a href="${rawBaseUrl}/setup">${rawBaseUrl}/setup</a>\n` +
          `🌐 <b>رابط کاربری وب:</b> <a href="${rawBaseUrl}/">${rawBaseUrl}/</a>\n`;
      }
    } else if (activePreset && (activePreset.id === "clashfa_cf_deployer_bot" || activePreset.id === "cf_deployer_bot")) {
      await updateProgress("<code>[] %</code>\n⏳ در حال راه‌اندازی و ثبت وب‌هوک ربات استقرار...");
      try {
        await new Promise(resolve => setTimeout(resolve, 3000));
        const setupUrl = `${rawBaseUrl}/setup`;
        const setupRes = await fetchWithTimeout(setupUrl, {}, 10000).catch(() => null);
        let setupOk = false;
        if (setupRes && setupRes.ok) {
          try {
            const setupData = await setupRes.json();
            setupOk = setupData && (setupData.ok === true || setupData.result === true);
          } catch (_) {
            setupOk = true;
          }
        }
        postDeployNotice = `\n\n🤖 <b>وضعیت راه‌اندازی خودکار ربات استقرار (Deployer Bot):</b>\n` +
          `🔹 ثبت وب‌هوک تلگرام (/setup): ${setupOk ? "✅ با موفقیت فعال شد" : '⚠️ در صورت نیاز لینک را باز کنید: <a href="' + setupUrl + '">' + setupUrl + '</a>'}\n` +
          (finalVars.BOT_USERNAME ? `🔹 آیدی ربات شما: @${finalVars.BOT_USERNAME.toString().replace(/^@/, "")} (<a href="https://t.me/${finalVars.BOT_USERNAME.toString().replace(/^@/, "")}">ورود به ربات</a>)\n` : "") +
          `🔹 پنل وب مدیریت ورکرها: <a href="${rawBaseUrl}/">${rawBaseUrl}/</a>\n`;
      } catch (e) {
        postDeployNotice = `\n\n⚙️ <b>صفحه راه‌اندازی وب‌هوک ربات:</b>\n<a href="${rawBaseUrl}/setup">${rawBaseUrl}/setup</a>\n` +
          `🌐 <b>داشبورد وب مدیریت:</b> <a href="${rawBaseUrl}/">${rawBaseUrl}/</a>\n`;
      }
    } else if (finalVars.BOT_TOKEN && (finalVars.WEBHOOK_SECRET || finalVars.ADMIN_IDS)) {
      try {
        const tgWebhookUrl = `https://api.telegram.org/bot${finalVars.BOT_TOKEN}/setWebhook`;
        const webhookTarget = `${rawBaseUrl}/webhook`;
        await fetchWithTimeout(tgWebhookUrl, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            url: webhookTarget,
            secret_token: finalVars.WEBHOOK_SECRET || undefined,
            drop_pending_updates: true
          })
        }, 10000);
        await logEvent(env, `وبهوک ربات با موفقیت روی ${webhookTarget} تنظیم شد.`, "info");
      } catch (err) {
        await logEvent(env, `خطا در ست کردن خودکار وبهوک: ${err.message}`, "warning");
      }
    }

    session.state = "IDLE";
    session.deployPayload = {};
    session.history = [];
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(session));

    await logEvent(env, `استقرار موفق پروژه ${name} بر روی اکانت ${account.name}`, "info");

    let customDomainsMsg = "";
    if (urlInfo.customUrls && urlInfo.customUrls.length > 0) {
      customDomainsMsg = `\n\n🌐 <b>دامنه‌های اختصاصی متصل (Custom Domains):</b>\n`;
      for (const cUrl of urlInfo.customUrls) {
        customDomainsMsg += `🔸 <a href="${cUrl}">${cUrl}</a>\n`;
      }
    }

    let extraLinks = "";
    if (activePreset && activePreset.id === "cf_vless_trojan_yongge") {
      const vlessUrl = `${rawBaseUrl}/${finalVars.uuid || ""}`;
      const trojanUrl = `${rawBaseUrl}/${finalVars.pswd || ""}`;
      extraLinks = `\n\n🔗 <b>لینک‌های دسترسی و سابسکریپشن:</b>\n` +
        `🔹 <b>لینک ساب و کانفیگ VLESS:</b>\n<a href="${vlessUrl}">${vlessUrl}</a>\n` +
        `🔹 <b>لینک ساب و کانفیگ Trojan:</b>\n<a href="${trojanUrl}">${trojanUrl}</a>\n`;
    }

    const successMsg = `🎉 <b>استقرار با موفقیت کامل انجام شد!</b>\n━━━━━━━━━━━━\n` +
      `🏷 <b>نام پروژه:</b>\n<code>${escapeHTML(deployedProjectName)}</code>\n` +
      `👤 <b>حساب کلادفلر:</b>\n<code>${escapeHTML(account.name)}</code>\n` +
      `🌐 <b>آدرس نهایی:</b>\n<a href="${finalUrl}">${finalUrl}</a>\n━━━━━━━━━━━━` +
      `${customDomainsMsg}` +
      `${varsMsg}${postDeployNotice}${extraLinks}\n\n` +
      `✅ تمام دیتابیس‌ها و متغیرهای لازم ساخته و بایند شدند.`;

    const copyKeyboard = [];
    const botUserClean = finalVars.BOT_USERNAME ? String(finalVars.BOT_USERNAME).replace(/^@/, "").trim() : "";
    const isBotPreset = !!(botUserClean || finalVars.BOT_TOKEN || finalVars.TELEGRAM_BOT_TOKEN);
    if (isBotPreset && botUserClean) {
      copyKeyboard.push([{ text: "🤖 ورود به ربات", url: "https://t.me/" + botUserClean }]);
    } else {
      copyKeyboard.push([{ text: "🌐 باز کردن پنل", url: finalUrl }]);
    }

    const copyBtns = [];
    copyBtns.push({ text: "📋 کپی لینک نهایی", copy_text: { text: finalUrl } });
    if (finalVars.ADMIN_USERNAME) copyBtns.push({ text: "📋 کپی نام کاربری", copy_text: { text: String(finalVars.ADMIN_USERNAME) } });
    if (finalVars.ADMIN_PASSWORD) copyBtns.push({ text: "📋 کپی رمز عبور", copy_text: { text: String(finalVars.ADMIN_PASSWORD) } });
    if (finalVars.PASSWORD) copyBtns.push({ text: "📋 کپی رمز عبور", copy_text: { text: String(finalVars.PASSWORD) } });
    if (finalVars.ADMIN_KEY) copyBtns.push({ text: "📋 کپی ADMIN_KEY", copy_text: { text: String(finalVars.ADMIN_KEY) } });
    if (finalVars.SECRET) copyBtns.push({ text: "📋 کپی SECRET", copy_text: { text: String(finalVars.SECRET) } });
    if (finalVars.SETUP_SECRET) copyBtns.push({ text: "📋 کپی SETUP_SECRET", copy_text: { text: String(finalVars.SETUP_SECRET) } });
    if (finalVars.WEBHOOK_SECRET) copyBtns.push({ text: "📋 کپی WEBHOOK_SECRET", copy_text: { text: String(finalVars.WEBHOOK_SECRET) } });
    if (finalVars.uuid) copyBtns.push({ text: "📋 کپی UUID", copy_text: { text: String(finalVars.uuid) } });
    if (finalVars.UUID) copyBtns.push({ text: "📋 کپی UUID", copy_text: { text: String(finalVars.UUID) } });
    if (finalVars.BOT_TOKEN) copyBtns.push({ text: "📋 کپی توکن ربات", copy_text: { text: String(finalVars.BOT_TOKEN) } });
    if (finalVars.TELEGRAM_BOT_TOKEN && finalVars.TELEGRAM_BOT_TOKEN !== finalVars.BOT_TOKEN) {
      copyBtns.push({ text: "📋 کپی توکن ربات", copy_text: { text: String(finalVars.TELEGRAM_BOT_TOKEN) } });
    }

    for (let i = 0; i < copyBtns.length; i += 2) {
      copyKeyboard.push(copyBtns.slice(i, i + 2));
    }
    copyKeyboard.push([{ text: "🏠 منوی اصلی", callback_data: "go_main" }]);

    if (statusMsgId) {
      await deleteMessage(chatId, statusMsgId, env);
    }
    return sendMessage(chatId, successMsg, env, false, copyKeyboard);

  } catch (err) {
    session.state = "IDLE";
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(session));
    await logEvent(env, `خطای استقرار در پروژه ${name}: ${err.message}`, "error");
    return sendMessage(chatId, `❌ خطایی در طول پروسه استقرار رخ داد:\n<code>${escapeHTML(err.message)}</code>\n\nلطفاً دسترسی‌های توکن، نام پروژه یا مقادیر ورودی را بررسی کنید.`, env);
  }
}

// --- TELEGRAM RENDER SYSTEM ---
async function sendMainMenu(chatId, env) {
  const isAdm = await checkIsAdmin(chatId, env);
  const keyboard = [
    [
      { text: "🚀 آغاز ساخت پروژه جدید", callback_data: "start_deploy" }
    ],
    [
      { text: "🔑 مدیریت اکانت‌ها", callback_data: "manage_accounts" },
      { text: "📂 لیست پروژه‌ها", callback_data: "list_projects" }
    ]
  ];
  if (isAdm) {
    keyboard.push([
      { text: "👑 مدیریت قالب‌ها (ادمین)", callback_data: "admin_presets_main" }
    ]);
  }

  await sendMessage(
    chatId, 
    "<b>⚡ دستیار جامع استقرار کلادفلر (ClashFa Deployer)</b>\n\nربات آماده به کار است.\n\n👇 یکی از گزینه‌های زیر را انتخاب کنید:", 
    env, 
    false, 
    keyboard
  );
}

function getNavKeyboardRow() {
  return [
    { text: "🔙 مرحله قبل", callback_data: "step_back" },
    { text: "🏠 منوی اصلی", callback_data: "go_main" }
  ];
}

async function sendPlatformTypeSelection(chatId, env) {
  const keyboard = [
    [
      { text: "🚀 کلادفلر ورکرز (Workers)", callback_data: "platform_worker" },
      { text: "📦 کلادفلر پیج‌ها (Pages)", callback_data: "platform_pages" }
    ],
    [
      { text: "🔙 بازگشت به منوی اصلی", callback_data: "step_back" }
    ]
  ];

  return sendMessage(chatId, "💻 <b>گام اول:</b> نوع بستر استقرار پروژه خود را مشخص کنید:", env, false, keyboard);
}

async function sendCategorySelection(chatId, env) {
  const keyboard = [
    [{ text: "🚀 ورکر‌های کلش‌فا (ClashFa)", callback_data: "cat_clashfa" }],
    [{ text: "✈️ پروکسی تلگرام (Telegram Proxy)", callback_data: "cat_tgproxy" }],
    [{ text: "🛰️ ورکر‌های کانفیگ و پروکسی (Config)", callback_data: "cat_config" }],
    [{ text: "🌐 ورکر‌های دی‌ان‌اس (DNS)", callback_data: "cat_dns" }],
    [{ text: "🔗 ورکر سفارشی (لینک سورس)", callback_data: "tpl_idx_custom" }],
    getNavKeyboardRow()
  ];
  return sendMessage(chatId, "🗂️ <b>گام دوم:</b> دسته‌بندی پروژه مورد نظر خود را انتخاب کنید:", env, false, keyboard);
}


function formatPresetInfoMessage(preset) {
  let catName = preset.category === "clashfa" ? "کلش‌فا 🚀" :
    (preset.category === "tgproxy" ? "پروکسی تلگرام ✈️" :
    (preset.category === "dns" ? "دی‌ان‌اس 🌐" : "کانفیگ و پروکسی 🛰️"));
  
  let msg = "📋 <b>مشخصات و راهنمای ورکر:</b>\n" +
    "🔹 <b>" + escapeHTML(preset.name) + "</b>\n" +
    "🏷️ دسته‌بندی: <b>" + catName + "</b>\n\n";

  if (preset.summary) {
    msg += "💡 <b>معرفی و کارایی:</b>\n" +
      "<i>" + escapeHTML(preset.summary) + "</i>\n\n";
  }

  msg += "📝 <b>توضیحات و عملکرد:</b>\n" +
    escapeHTML(preset.description || "") + "\n\n";

  if (preset.features && preset.features.length > 0) {
    msg += "✨ <b>امکانات و قابلیت‌ها:</b>\n";
    preset.features.forEach(f => {
      msg += "• " + escapeHTML(f) + "\n";
    });
    msg += "\n";
  }

  if (preset.useCase) {
    msg += "🎯 <b>کاربرد اصلی:</b>\n" +
      escapeHTML(preset.useCase) + "\n\n";
  }

  if (preset.panelInfo && preset.panelInfo.path && preset.panelInfo.path !== "/") {
    msg += "🖥️ <b>مشخصات ورود به پنل:</b>\n" +
      "• آدرس پنل: <code>" + escapeHTML(preset.panelInfo.path) + "</code>\n" +
      "• نام کاربری: <code>" + escapeHTML(preset.panelInfo.defaultUser || "تعیین در اولین ورود") + "</code>\n" +
      "• رمز عبور: <code>" + escapeHTML(preset.panelInfo.defaultPass || "تعیین در اولین ورود") + "</code>\n\n";
  }

  msg += "👇 برای استقرار و ساخت این ورکر، دکمه زیر را انتخاب کنید:";
  return msg;
}

// --- PAGINATED TEMPLATE SELECTION ---
async function sendTemplateSelection(chatId, env, type, category, page = 0) {
  const isAdm = await checkIsAdmin(chatId, env);
  const disabledPresets = await getDisabledPresets(env);

  const matching = [];
  PRESETS.forEach((preset, index) => {
    if (preset.category === category) {
      const isOff = disabledPresets.includes(preset.id);
      if (isAdm) {
        matching.push({ preset, index, isOff });
      } else if (!isOff) {
        matching.push({ preset, index, isOff: false });
      }
    }
  });

  const pageSize = 5;
  const totalPages = Math.ceil(matching.length / pageSize) || 1;
  const currentPage = Math.max(0, Math.min(page, totalPages - 1));

  const pageItems = matching.slice(currentPage * pageSize, (currentPage + 1) * pageSize);

  const keyboard = [];
  pageItems.forEach(({ preset, index, isOff }) => {
    const label = isOff ? `❌ ${preset.name} (مخفی)` : preset.name;
    keyboard.push([{ text: label, callback_data: `tpl_idx_${index}` }]);
  });

  // Pagination navigation row if more than 1 page
  if (totalPages > 1) {
    const navRow = [];
    if (currentPage > 0) {
      navRow.push({ text: "⬅️ قبلی", callback_data: `tpl_page_${category}_${currentPage - 1}` });
    }
    navRow.push({ text: `📄 ${currentPage + 1} از ${totalPages}`, callback_data: "noop" });
    if (currentPage < totalPages - 1) {
      navRow.push({ text: "بعدی ➡️", callback_data: `tpl_page_${category}_${currentPage + 1}` });
    }
    keyboard.push(navRow);
  }

  // Only Admin sees the refresh presets cache button
  if (isAdm) {
    keyboard.push([{ text: "🔄 بروزرسانی کش قالب‌ها", callback_data: "refresh_presets_cache" }]);
  }
  keyboard.push(getNavKeyboardRow());

  const catNames = {
    clashfa: "کلش‌فا 🚀",
    tgproxy: "پروکسی تلگرام ✈️",
    dns: "دی‌ان‌اس 🌐",
    config: "کانفیگ و پروکسی 🛰️"
  };

  const currentCatName = catNames[category] || "پروژه‌ها";

  return sendMessage(chatId, `📋 <b>قالب‌های دسته‌بندی ${currentCatName}:</b>\n\nقالب مورد نظر را جهت شروع فرآیند استقرار لمس کنید:`, env, false, keyboard);
}

async function sendCustomVarOptionSelection(chatId, env) {
  const keyboard = [
    [
      { text: "خیر، بدون متغیر ادامه بده ⚡", callback_data: "custom_vars_none" }
    ],
    [
      { text: "بله، می‌خواهم متغیر یا KV تعریف کنم 🛠️", callback_data: "custom_vars_yes" }
    ],
    getNavKeyboardRow()
  ];
  return sendMessage(chatId, "⚙️ <b>تنظیمات متغیرهای ورکر سفارشی:</b>\n\nآیا ورکر شما به دیتابیس KV، D1 یا متغیرهای محیطی اختصاصی نیاز دارد؟", env, false, keyboard);
}

async function sendCustomResourcesPrompt(chatId, env) {
  return sendMessage(
    chatId,
    "📊 لطفاً تعداد منابع مورد نیاز خود را به ترتیب با فاصله وارد کنید:\n\n<code>[تعداد KV] [تعداد D1] [تعداد متغیرها]</code>\n\nمثال: <code>1 0 2</code> (یعنی ۱ عدد دیتابیس KV و ۲ عدد متغیر محیطی معمولی)",
    env,
    false,
    [getNavKeyboardRow()]
  );
}

async function sendProjectNamePrompt(chatId, env, platform = "worker") {
  const btnText = (platform === "pages") ? "🎲 ساخت خودکار نام پیجز" : "🎲 ساخت خودکار نام ورکر";
  const keyboard = [
    [{ text: btnText, callback_data: `auto_gen_name_${platform}` }],
    getNavKeyboardRow()
  ];
  return sendMessage(
    chatId,
    "🏷️ لطفاً <b>نام پروژه</b> خود را به انگلیسی بنویسید (فقط حروف کوچک، اعداد و خط تیره - مجاز است):\n\n" +
    "💡 یا برای انتخاب هوشمند نام متناسب با پروژه، دکمه زیر را لمس فرمایید:\n" +
    "مثال: <code>edge-node-482</code>",
    env,
    false,
    keyboard
  );
}

async function sendVarModeSelection(chatId, env) {
  const keyboard = [
    [
      { text: "🎲 تولید و تنظیم خودکار متغیرها (پیشنهادی)", callback_data: "var_mode_auto" }
    ],
    [
      { text: "✍️ ورود دستی تک‌تک مقادیر", callback_data: "var_mode_manual" }
    ],
    getNavKeyboardRow()
  ];
  return sendMessage(chatId, "⚙️ <b>نحوه تنظیم متغیرهای محیطی:</b>\n\nقالب انتخابی شما نیازمند تنظیم متغیرهای اختصاصی (مانند UUID، پسورد، دیتابیس و...) است. مایلید چطور تنظیم شوند؟", env, false, keyboard);
}

async function sendVariablePrompt(chatId, varName, env) {
  const keyboard = [
    [{ text: `🎲 تولید خودکار ${varName}`, callback_data: `auto_gen_var_${varName}` }],
    getNavKeyboardRow()
  ];
  let promptText = `✍️ لطفاً مقدار متغیر محیطی <code>${escapeHTML(varName)}</code> را وارد کنید:`;
  if (varName.startsWith("D1_ID_")) {
    const bindingName = varName.replace("D1_ID_", "");
    promptText = `✍️ الگوی انتخابی نیاز به دیتابیس D1 با نام متغیر <code>${escapeHTML(bindingName)}</code> دارد.\n\nلطفاً شناسه دیتابیس D1 خود را وارد کنید یا دکمه <b>تولید خودکار</b> را لمس کنید تا دیتابیس و جدول‌ها به شکل ۱۰۰٪ خودکار در کلادفلر ساخته شوند:`;
  } else if (varName === "BOT_TOKEN") {
    promptText = "🤖 لطفاً <b>توکن ربات تلگرام (Bot Token)</b> دریافت شده از @BotFather را ارسال فرمایید:";
  } else if (varName === "BOT_USERNAME") {
    promptText = "👤 لطفاً <b>نام کاربری ربات تلگرام (Bot Username)</b> را بدون علامت @ بنویسید (مثال: MySecretBot) یا دکمه تولید خودکار را لمس کنید:";
  } else if (varName === "ADMIN_IDS") {
    promptText = `👑 لطفاً <b>آیدی عددی تلگرام ادمین (Admin ID)</b> را وارد کنید (آیدی تلگرام شما: <code>${chatId}</code>) یا دکمه تولید خودکار را لمس کنید:`;
  } else if (varName === "AES_KEY") {
    promptText = "🔐 لطفاً کلید ۳۲ حرفی <b>AES_KEY</b> برای رمزنگاری دیتابیس را وارد کنید یا دکمه تولید خودکار را بزنید:";
  } else if (varName === "WEBHOOK_SECRET") {
    promptText = "🔒 لطفاً عبارت دلخواه <b>WEBHOOK_SECRET</b> را بنویسید یا دکمه تولید خودکار را لمس کنید:";
  } else if (varName === "SECRET_SALT") {
    promptText = "🧂 لطفاً عبارت دلخواه <b>SECRET_SALT</b> (جهت هش شناسه‌ها) را بنویسید یا دکمه تولید خودکار را لمس کنید:";
  } else if (varName === "ADMIN_PASSWORD") {
    promptText = "🔑 لطفاً یک <b>رمز عبور برای پنل مدیریت (ADMIN_PASSWORD)</b> وارد کنید یا دکمه تولید خودکار را لمس کنید:";
  } else if (varName === "pswd") {
    promptText = "🔑 لطفاً رمز عبور اتصال تروجان (<b>pswd</b>) را وارد کنید یا دکمه تولید خودکار را لمس کنید:";
  } else if (varName === "PASSWORD") {
    promptText = "🔑 لطفاً یک <b>رمز عبور برای ورود به صفحه اصلی ورکر (PASSWORD)</b> وارد کنید یا دکمه تولید خودکار را لمس کنید:";
  } else if (varName === "UUID" || varName === "uuid") {
    promptText = "🆔 لطفاً یک شناسه <b>UUID</b> معتبر وارد کنید یا دکمه تولید خودکار را لمس کنید:";
  } else if (varName === "TR_PASS") {
    promptText = "🔑 لطفاً رمز عبور اتصال تروجان (<b>TR_PASS</b>) را وارد کنید یا دکمه تولید خودکار را لمس کنید:";
  } else if (varName === "SUB_PATH") {
    promptText = "🌐 لطفاً مسیر دریافت لینک ساب‌اسکریپشن (<b>SUB_PATH</b>) را وارد کنید یا دکمه تولید خودکار را لمس کنید:";
  } else if (varName === "PROXY_IP" || varName === "PROXYIP" || varName === "proxyip") {
    promptText = `📡 لطفاً آی‌پی یا دامنه تمیز پروکسی (<b>${escapeHTML(varName)}</b>) را وارد کنید یا دکمه تولید خودکار را لمس کنید:`;
  } else if (varName === "SOCKS5") {
    promptText = "🌐 در صورت تمایل، آدرس سرور پروکسی ساکس (<b>SOCKS5</b>) را وارد کرده یا دکمه تولید خودکار (خالی) را لمس کنید:";
  } else if (varName === "ADMIN") {
    promptText = "👤 لطفاً نام کاربری یا پسورد ادمین (<b>ADMIN</b>) را وارد کنید یا دکمه تولید خودکار را لمس کنید:";
  } else if (varName === "KEY") {
    promptText = "🔐 لطفاً کلید امنیتی اختصاصی ورکر (<b>KEY</b>) را وارد کنید یا دکمه تولید خودکار را لمس کنید:";
  } else if (varName === "ADMIN_KEY") {
    promptText = "🔑 لطفاً یک <b>رمز عبور برای ورود به پنل مدیریت پروکسی (ADMIN_KEY - حداقل ۱۶ کاراکتر)</b> وارد کنید یا دکمه تولید خودکار را لمس کنید:";
  } else if (varName === "SECRET") {
    promptText = "🔒 لطفاً یک عبارت رمز یا سکرت ۳۲ کاراکتری (<b>SECRET</b>) برای پروکسی تلگرام وارد کنید یا دکمه تولید خودکار را لمس کنید:";
  } else if (varName === "EXTRA_HOSTS") {
    promptText = "🌐 در صورت تمایل، دامنه‌های کمکی متصل به ورکر (<b>EXTRA_HOSTS</b> با کاما جدا شده) را بنویسید یا دکمه تولید خودکار (خالی) را لمس کنید:";
  }
  return sendMessage(chatId, promptText, env, false, keyboard);
}

async function sendAccountsManagement(chatId, session, env, editMsgId = null) {
  const keyboard = [];
  const accounts = session.accounts || [];

  accounts.forEach((acc, index) => {
    keyboard.push([
      { text: `👤 ${acc.name}`, callback_data: `view_acc_${index}` },
      { text: "✏️ ساب‌دومین", callback_data: `set_sub_${index}` }
    ]);
    keyboard.push([
      { text: `🗑️ حذف حساب: ${acc.name}`, callback_data: `del_acc_${index}` }
    ]);
  });

  if (accounts.length > 0) {
    keyboard.push([{ text: "🔒 خروج و حذف تمامی حساب‌ها", callback_data: "del_all_acc" }]);
  }
  keyboard.push([{ text: "➕ افزودن توکن جدید", callback_data: "add_cf_token" }]);
  keyboard.push([{ text: "🔙 منوی اصلی", callback_data: "go_main" }]);

  const text = `🔑 <b>مدیریت حساب‌های متصل کلادفلر</b>\n\nتعداد حساب‌های فعال: ${accounts.length}\nجهت اتصال حساب جدید دکمه زیر را لمس کنید:`;
  
  if (editMsgId) {
    await editMessageText(chatId, editMsgId, text, env);
  }
  await sendMessage(chatId, text, env, false, keyboard);
}

async function sendAccountSelection(chatId, session, env) {
  const keyboard = [];
  session.accounts.forEach((acc, index) => {
    keyboard.push([{ text: `👤 ${acc.name}`, callback_data: `deploy_to_${index}` }]);
  });
  keyboard.push(getNavKeyboardRow());

  return sendMessage(chatId, "👤 <b>انتخاب حساب کلادفلر:</b> حساب مقصد جهت استقرار پروژه را انتخاب کنید:", env, false, keyboard);
}

async function handleTelegramListProjects(chatId, session, env) {
  const keyboard = [];
  session.accounts.forEach((acc, index) => {
    keyboard.push([{ text: `📂 ${acc.name}`, callback_data: `list_opts_${index}` }]);
  });
  keyboard.push([{ text: "🔙 منوی اصلی", callback_data: "go_main" }]);

  return sendMessage(chatId, "🗂️ برای بررسی پروژه‌های موجود، حساب هدف را انتخاب کنید:", env, false, keyboard);
}

async function displayTelegramProjects(chatId, account, env, accIdx) {
  await sendMessage(chatId, "⏳ در حال لود اطلاعات پروژه از سرورهای کلادفلر...", env);

  try {
    const workers = await listWorkerScripts(account.token, account.id);
    const pages = await listPagesProjects(account.token, account.id);

    let userSession = await env.BOT_KV.get(`session:${chatId}`, { type: "json" }) || { state: "IDLE", accounts: [], history: [] };
    userSession.listedWorkers = workers.map(w => w.id);
    userSession.activeAccIdx = accIdx;
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));

    let output = `👤 حساب متصل: <b>${escapeHTML(account.name)}</b>\n\n`;
    output += `<b>🚀 اسکریپت‌های ورکر (${workers.length}):</b>\n`;
    
    const keyboard = [];

    if (workers.length > 0) {
      workers.forEach((w, idx) => {
        const modTime = w.modified_on ? new Date(w.modified_on).toLocaleDateString("fa-IR") : "نامشخص";
        output += `${idx + 1}. <code>${escapeHTML(w.id)}</code> (آخرین ویرایش: ${modTime})\n`;
        keyboard.push([{ text: `🛠️ مدیریت ورکر ${w.id}`, callback_data: `wk_menu_${idx}` }]);
      });
      
      keyboard.push([{ text: "⚠️ حذف تمامی ورکرها ⚠️", callback_data: `conf_del_all_wrk_${accIdx}` }]);
    } else {
      output += "موردی ثبت نشده است.\n";
    }

    output += `\n<b>📦 پروژه‌های صفحات (${pages.length}):</b>\n`;
    if (pages.length > 0) {
      pages.forEach((p, idx) => {
        output += `${idx + 1}. <code>${escapeHTML(p.name)}</code> (ساب‌دومین: ${p.subdomain})\n`;
      });
    } else {
      output += "موردی ثبت نشده است.\n";
    }

    keyboard.push([{ text: "🔙 بازگشت به لیست حساب‌ها", callback_data: "list_projects" }]);

    return sendMessage(chatId, output, env, false, keyboard);
  } catch (err) {
    return sendMessage(chatId, `❌ خطا در دریافت اطلاعات از کلادفلر:\n<code>${escapeHTML(err.message)}</code>`, env);
  }
}

// --- VIEW & MANAGE WORKER BINDINGS ENGINE ---
async function displayWorkerBindings(chatId, userSession, env) {
  const workerName = userSession.activeWorker;
  const accIdx = userSession.activeAccIdx;
  const account = userSession.accounts[accIdx];

  await sendMessage(chatId, "⏳ در حال لود لیست بایندینگ‌ها از کلادفلر...", env);

  try {
    const settings = await getWorkerSettings(account.token, account.id, workerName);
    const bindings = settings.bindings || [];

    userSession.activeBindings = bindings;
    await env.BOT_KV.put(`session:${chatId}`, JSON.stringify(userSession));

    let output = `⚙️ <b>لیست بایندینگ‌های ورکر:</b> <code>${escapeHTML(workerName)}</code>\n\n`;

    if (bindings.length === 0) {
      output += "⚠️ هیچ بایندینگی (KV، D1 یا متغیر محیطی) برای این ورکر ثبت نشده است.";
      const keyboard = [
        [{ text: "🔙 بازگشت به منوی ورکر", callback_data: "wk_menu_back" }]
      ];
      return sendMessage(chatId, output, env, false, keyboard);
    }

    const keyboard = [];

    bindings.forEach((b, idx) => {
      let typeLabel = "";
      let detail = "";

      if (b.type === "kv_namespace") {
        typeLabel = "📦 [KV]";
        detail = `شناسه: <code>${escapeHTML(b.namespace_id)}</code>`;
      } else if (b.type === "d1") {
        typeLabel = "🗄 [D1]";
        detail = `شناسه: <code>${escapeHTML(b.database_id)}</code>`;
      } else if (b.type === "plain_text") {
        typeLabel = "⚙️ [Var]";
        detail = `مقدار: <code>${escapeHTML(b.text)}</code>`;
      } else if (b.type === "secret_text") {
        typeLabel = "🔒 [Secret]";
        detail = "مقدار: <code>(مخفی)</code>";
      } else {
        typeLabel = `🔌 [${escapeHTML(b.type)}]`;
        detail = "سایر منابع";
      }

      output += `${idx + 1}. ${typeLabel} <b>${escapeHTML(b.name)}</b>\n   └─ ${detail}\n\n`;
      keyboard.push([{ text: `🗑️ حذف بایندینگ ${b.name}`, callback_data: `del_b_${idx}` }]);
    });

    keyboard.push([{ text: "➕ افزودن / ویرایش متغیر محیطی", callback_data: "add_wrk_var_start" }]);
    keyboard.push([{ text: "💥 حذف همه بایندینگ‌ها با هم", callback_data: "del_all_b" }]);
    keyboard.push([{ text: "🔙 بازگشت به منوی ورکر", callback_data: "wk_menu_back" }]);

    return sendMessage(chatId, output, env, false, keyboard);
  } catch (err) {
    return sendMessage(chatId, `❌ خطا در دریافت اطلاعات بایندینگ‌ها:\n<code>${escapeHTML(err.message)}</code>`, env);
  }
}

// --- TELEGRAM WEBHOOK SETUP HANDLER ---
async function handleWebhookSetup(origin, env) {
  const token = env.TELEGRAM_BOT_TOKEN || env.BOT_TOKEN;
  if (!token) {
    return new Response("TELEGRAM_BOT_TOKEN is not configured.", { status: 400 });
  }

  const webhookUrl = `${origin}/`;
  const setWebhookApi = `https://api.telegram.org/bot${token}/setWebhook`;
  
  const payload = {
    url: webhookUrl,
    drop_pending_updates: true
  };
  if (env.SECRET_TOKEN) {
    payload.secret_token = env.SECRET_TOKEN;
  }

  try {
    const res = await fetchWithTimeout(setWebhookApi, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(payload)
    }, 10000);
    const data = await res.json();
    if (data && data.ok) {
      await registerTelegramCommands(token);
    }
    return new Response(JSON.stringify(data, null, 2), {
      status: 200,
      headers: { "Content-Type": "application/json" }
    });
  } catch (err) {
    return new Response(JSON.stringify({ error: err.message }), {
      status: 500,
      headers: { "Content-Type": "application/json" }
    });
  }
}



// (Event listeners defined at bottom of entrypoint)

// --- ENVIRONMENT LOADER HELPER ---
function getEnv() {
  const bToken = (typeof TELEGRAM_BOT_TOKEN !== "undefined" && TELEGRAM_BOT_TOKEN)
    ? TELEGRAM_BOT_TOKEN
    : (typeof BOT_TOKEN !== "undefined" && BOT_TOKEN ? BOT_TOKEN : null);
  const sToken = (typeof SECRET_TOKEN !== "undefined" && SECRET_TOKEN)
    ? SECRET_TOKEN
    : (typeof WEBHOOK_SECRET !== "undefined" && WEBHOOK_SECRET ? WEBHOOK_SECRET : null);
  const webPass = (typeof WEB_PASSWORD !== "undefined" && WEB_PASSWORD)
    ? WEB_PASSWORD
    : (typeof ADMIN_KEY !== "undefined" && ADMIN_KEY ? ADMIN_KEY : null);

  return {
    BOT_KV: typeof BOT_KV !== "undefined" ? BOT_KV : null,
    TELEGRAM_BOT_TOKEN: bToken,
    BOT_TOKEN: bToken,
    SECRET_TOKEN: sToken,
    WEB_PASSWORD: webPass
  };
}

let lastAutoRefreshCheck = 0;

// --- SYSTEM LOGGER HELPER ---
async function logEvent(env, message, type = "info") {
  const sanitized = sanitizeForLog(message);
  if (!env || !env.BOT_KV) {
    console.log(`[${type}] ${sanitized}`);
    return;
  }
  try {
    let logs = await env.BOT_KV.get("system:logs", { type: "json" }) || [];
    if (!Array.isArray(logs)) logs = [];
    const newLog = {
      timestamp: new Date().toLocaleString("fa-IR", { timeZone: "Asia/Tehran" }),
      message: sanitizeForLog(message),
      type
    };
    logs.unshift(newLog);
    if (logs.length > 50) logs.pop();
    await env.BOT_KV.put("system:logs", JSON.stringify(logs));
  } catch (err) {
    console.error("Logging error: ", err);
  }
}

// --- SCHEDULED CRON HANDLER ---
async function handleScheduled(event) {
  const env = getEnv();
  await logEvent(env, "سرویس دوره‌ای بررسی و ذخیره‌سازی نسخه‌های جدید ورکرها آغاز شد.", "info");
  await cacheAllPresets(env);
}

// --- MAIN FETCH HANDLER ---
async function handleFetch(request, event) {
  const url = new URL(request.url);
  const env = getEnv();

  // Passive auto-refresh check (refreshes presets 1-2 times daily without any cron triggers)
  if (env && env.BOT_KV && event && typeof event.waitUntil === "function" && (Date.now() - lastAutoRefreshCheck > 3600 * 1000)) {
    lastAutoRefreshCheck = Date.now();
    event.waitUntil((async () => {
      try {
        const lastRefreshStr = await env.BOT_KV.get("cache:last_auto_refresh");
        const lastRefresh = parseInt(lastRefreshStr || "0", 10);
        if (Date.now() - lastRefresh > (12 * 3600 * 1000)) {
          await env.BOT_KV.put("cache:last_auto_refresh", Date.now().toString());
          await cacheAllPresets(env, true);
        }
      } catch (_) {}
    })());
  }

  // Telegram Webhook Setup endpoint
  if (url.pathname === "/setup") {
    return await handleWebhookSetup(url.origin, env);
  }

  // Telegram Webhook Status Diagnostic endpoint
  if (url.pathname === "/webhook-status") {
    const token = env.TELEGRAM_BOT_TOKEN || env.BOT_TOKEN;
    if (!token) {
      return new Response("TELEGRAM_BOT_TOKEN is not configured.", { status: 400 });
    }
    try {
      const tgRes = await fetch(`https://api.telegram.org/bot${token}/getWebhookInfo`);
      const tgData = await tgRes.json();
      return new Response(JSON.stringify(tgData, null, 2), {
        status: 200,
        headers: { "Content-Type": "application/json" }
      });
    } catch (e) {
      return new Response(JSON.stringify({ error: e.message }), { status: 500, headers: { "Content-Type": "application/json" } });
    }
  }

  // --- REST API ENDPOINTS FOR WEB DASHBOARD ---
  if (url.pathname.startsWith("/api/")) {
    return await handleApiRoutes(request, url, env);
  }

  // --- WEB DASHBOARD UI (SERVE ON / OR /dashboard) ---
  if (request.method === "GET" && (url.pathname === "/" || url.pathname === "/dashboard")) {
    return new Response(renderWebDashboard(), {
      status: 200,
      headers: {
        "Content-Type": "text/html; charset=utf-8",
        "Cache-Control": "no-cache"
      }
    });
  }

  // --- TELEGRAM WEBHOOK (POST) ---
  if (request.method === "POST") {
    if (env.SECRET_TOKEN) {
      const xTelegramToken = request.headers.get("X-Telegram-Bot-Api-Secret-Token");
      if (xTelegramToken !== env.SECRET_TOKEN) {
        return new Response("Unauthorized", { status: 403 });
      }
    }

    try {
      const update = await request.json();
      event.waitUntil(handleTelegramUpdate(update, env));
    } catch (err) {
      await logEvent(env, `Error parsing TG update: ${err.message}`, "error");
    }
    return new Response("OK", { status: 200 });
  }

  return new Response("Not Found", { status: 404 });
}

// --- REST API ROUTER ---
async function handleApiRoutes(request, url, env) {
  const jsonResponse = (data, status = 200) => new Response(JSON.stringify(data), {
    status,
    headers: { "Content-Type": "application/json; charset=utf-8" }
  });

  try {
    // 0. Optional Web Dashboard Auth
    if (request.method === "GET" && url.pathname === "/api/auth-status") {
      return jsonResponse({ required: !!env.WEB_PASSWORD });
    }
    if (request.method === "POST" && url.pathname === "/api/auth") {
      const body = await request.json().catch(() => ({}));
      const ok = !env.WEB_PASSWORD || body.password === env.WEB_PASSWORD;
      return jsonResponse({ success: ok }, ok ? 200 : 401);
    }
    if (env.WEB_PASSWORD) {
      const providedPass = request.headers.get("X-Web-Password") || "";
      if (providedPass !== env.WEB_PASSWORD) {
        return jsonResponse({ success: false, error: "Unauthorized: رمز عبور پنل وب نامعتبر است." }, 401);
      }
    }

    // 1. GET /api/presets
    if (request.method === "GET" && url.pathname === "/api/presets") {
      return jsonResponse(PRESETS);
    }

    // 2. GET /api/accounts
    if (request.method === "GET" && url.pathname === "/api/accounts") {
      const accounts = await getGlobalAccounts(env);
      const safeAccounts = [];
      for (const a of accounts) {
        const sub = await env.BOT_KV.get(`subdomain:${a.id}`) || "";
        safeAccounts.push({
          id: a.id,
          name: a.name,
          subdomain: sub,
          tokenMasked: a.token ? (a.token.substring(0, 6) + "••••••••" + a.token.slice(-4)) : ""
        });
      }
      return jsonResponse(safeAccounts);
    }

    // 3. POST /api/accounts (Add Account)
    if (request.method === "POST" && url.pathname === "/api/accounts") {
      const body = await request.json();
      const token = (body.token || "").trim();
      if (!token) return jsonResponse({ success: false, error: "توکن کلادفلر الزامی است." }, 400);

      const isValid = await verifyCloudflareToken(token);
      if (!isValid) return jsonResponse({ success: false, error: "توکن کلادفلر نامعتبر است یا دسترسی‌های کافی ندارد." }, 400);

      const cfAccounts = await getCloudflareAccounts(token);
      if (!cfAccounts || cfAccounts.length === 0) {
        return jsonResponse({ success: false, error: "هیچ حسابی یافت نشد." }, 400);
      }

      const accounts = await getGlobalAccounts(env);
      if (accounts.some(a => a.token === token || a.id === cfAccounts[0].id)) {
        return jsonResponse({ success: false, error: "این حساب یا توکن قبلاً اضافه شده است." }, 400);
      }

      let detectedSub = await refreshWorkerSubdomainLive(token, cfAccounts[0].id, env);
      if (!detectedSub) {
        detectedSub = deriveFallbackSubdomain(cfAccounts[0].name);
      }
      if (detectedSub && env.BOT_KV) {
        await env.BOT_KV.put(`subdomain:${cfAccounts[0].id}`, detectedSub);
      }

      const newAcc = {
        uid: "acc_" + Date.now(),
        token: token,
        id: cfAccounts[0].id,
        name: cfAccounts[0].name,
        subdomain: detectedSub || ""
      };
      accounts.push(newAcc);
      await saveGlobalAccounts(env, accounts);
      await logEvent(env, `حساب جدید (${newAcc.name}) با ساب‌دومین (${newAcc.subdomain}) از طریق وب اضافه شد.`, "info");
      return jsonResponse({ success: true, account: { id: newAcc.id, name: newAcc.name, subdomain: newAcc.subdomain } });
    }

    // 4. DELETE /api/accounts
    if (request.method === "DELETE" && url.pathname === "/api/accounts") {
      const idx = parseInt(url.searchParams.get("idx"), 10);
      const accounts = await getGlobalAccounts(env);
      if (accounts[idx]) {
        const removed = accounts.splice(idx, 1);
        await saveGlobalAccounts(env, accounts);
        await logEvent(env, `حساب ${removed[0].name} از طریق وب برکنار شد.`, "warning");
        return jsonResponse({ success: true });
      }
      return jsonResponse({ success: false, error: "اکانت یافت نشد." }, 404);
    }

    // 5. POST /api/refresh-subdomain
    if (request.method === "POST" && url.pathname === "/api/refresh-subdomain") {
      const idx = parseInt(url.searchParams.get("idx"), 10);
      const accounts = await getGlobalAccounts(env);
      const acc = accounts[idx];
      if (!acc) return jsonResponse({ success: false, error: "اکانت یافت نشد." }, 404);

      const liveSub = await refreshWorkerSubdomainLive(acc.token, acc.id, env);
      return jsonResponse({ success: !!liveSub, subdomain: liveSub || "" });
    }

    // 6. GET /api/workers
    if (request.method === "GET" && url.pathname === "/api/workers") {
      const accIdx = parseInt(url.searchParams.get("accIdx"), 10);
      const accounts = await getGlobalAccounts(env);
      const acc = accounts[accIdx];
      if (!acc) return jsonResponse([], 200);

      const workers = await listWorkerScripts(acc.token, acc.id);
      return jsonResponse(workers);
    }

    // 7. GET /api/worker-source
    if (request.method === "GET" && url.pathname === "/api/worker-source") {
      const accIdx = parseInt(url.searchParams.get("accIdx"), 10);
      const workerName = url.searchParams.get("name");
      const accounts = await getGlobalAccounts(env);
      const acc = accounts[accIdx];
      if (!acc || !workerName) return new Response("Not found", { status: 404 });

      const code = await getWorkerScriptCode(acc.token, acc.id, workerName);
      return new Response(code, {
        headers: {
          "Content-Type": "application/javascript; charset=utf-8",
          "Content-Disposition": `attachment; filename="${workerName}.js"`
        }
      });
    }

    // 8. DELETE /api/workers
    if (request.method === "DELETE" && url.pathname === "/api/workers") {
      const accIdx = parseInt(url.searchParams.get("accIdx"), 10);
      const workerName = url.searchParams.get("name");
      const cleanBindings = url.searchParams.get("cleanBindings") === "true";
      const accounts = await getGlobalAccounts(env);
      const acc = accounts[accIdx];
      if (!acc || !workerName) return jsonResponse({ success: false, error: "ورکر یافت نشد." }, 404);

      let cleanedResourcesCount = 0;
      if (cleanBindings) {
        try {
          const settings = await getWorkerSettings(acc.token, acc.id, workerName);
          if (settings && Array.isArray(settings.bindings)) {
            for (const b of settings.bindings) {
              if (b.type === "kv_namespace" && b.namespace_id) {
                const ok = await deleteKVNamespace(acc.token, acc.id, b.namespace_id);
                if (ok) cleanedResourcesCount++;
              } else if (b.type === "d1" && b.database_id) {
                const ok = await deleteD1Database(acc.token, acc.id, b.database_id);
                if (ok) cleanedResourcesCount++;
              }
            }
          }
        } catch (_) {}
      }

      await deleteWorkerScript(acc.token, acc.id, workerName);
      const cleanMsg = cleanBindings ? ("به همراه " + cleanedResourcesCount + " منبع متصل ") : "";
      await logEvent(env, "ورکر " + workerName + " " + cleanMsg + "از طریق پنل وب حذف شد.", "warning");
      return jsonResponse({ success: true, cleanedResourcesCount });
    }

    // 9. GET /api/worker-bindings
    if (request.method === "GET" && url.pathname === "/api/worker-bindings") {
      const accIdx = parseInt(url.searchParams.get("accIdx"), 10);
      const workerName = url.searchParams.get("name");
      const accounts = await getGlobalAccounts(env);
      const acc = accounts[accIdx];
      if (!acc || !workerName) return jsonResponse({ bindings: [] }, 404);

      const settings = await getWorkerSettings(acc.token, acc.id, workerName);
      return jsonResponse({ bindings: settings.bindings || [] });
    }

    // 10. DELETE /api/worker-bindings
    if (request.method === "DELETE" && url.pathname === "/api/worker-bindings") {
      const accIdx = parseInt(url.searchParams.get("accIdx"), 10);
      const workerName = url.searchParams.get("name");
      const accounts = await getGlobalAccounts(env);
      const acc = accounts[accIdx];
      if (!acc || !workerName) return jsonResponse({ success: false }, 404);

      const isAll = url.searchParams.get("all") === "true";
      if (isAll) {
        await updateWorkerBindings(acc.token, acc.id, workerName, []);
        await logEvent(env, `تمامی بایندینگ‌های ورکر ${workerName} از طریق وب حذف شدند.`, "warning");
        return jsonResponse({ success: true });
      }

      const bindingIdx = parseInt(url.searchParams.get("idx"), 10);
      const settings = await getWorkerSettings(acc.token, acc.id, workerName);
      const current = settings.bindings || [];
      const updated = current.filter((_, i) => i !== bindingIdx);
      await updateWorkerBindings(acc.token, acc.id, workerName, updated);
      await logEvent(env, `یک بایندینگ از ورکر ${workerName} از طریق وب حذف شد.`, "warning");
      return jsonResponse({ success: true });
    }

    // 11. POST /api/deploy (Web 1-Click Deploy)
    if (request.method === "POST" && url.pathname === "/api/deploy") {
      const body = await request.json();
      const { accIdx, presetId, vars, customUrl } = body;
      let rawWorkerName = (body.workerName || "").trim();

      const accounts = await getGlobalAccounts(env);
      const account = accounts[accIdx];
      if (!account) return jsonResponse({ success: false, error: "اکانت کلادفلر انتخاب نشده است." }, 400);

      const preset = PRESETS.find(p => p.id === presetId);
      if (!preset && !customUrl) return jsonResponse({ success: false, error: "قالب نامعتبر است." }, 400);

      // Safe worker name generation if empty
      if (!rawWorkerName) {
        rawWorkerName = generateSafeWorkerName(preset, "worker");
      }
      const workerName = rawWorkerName.toLowerCase().replace(/[^a-z0-9-]/g, "-").replace(/^-+|-+$/g, "");
      if (workerName.length < 3) {
        return jsonResponse({ success: false, error: "نام پروژه باید حداقل ۳ کاراکتر و شامل حروف کوچک، اعداد و خط تیره باشد." }, 400);
      }

      // Download code
      const code = preset ? await getPresetCode(preset, env) : await getPresetCode(null, env, customUrl);
      const signedCode = code + `\n\n/* Signed Web: ${generateRandomString(CharsetAlphaNumeric, 24)} */`;

      const activeBindings = [];
      const createdResources = [];

      try {
        // Create preset KVs if applicable
        if (preset && preset.kvBindings && preset.kvBindings.length > 0) {
          for (const kvName of preset.kvBindings) {
            const kvId = await createKVNamespace(account.token, account.id, `${workerName}-${kvName}`);
            createdResources.push({ type: "kv", id: kvId, name: `${workerName}-${kvName}` });
            activeBindings.push({ name: kvName, namespace_id: kvId, type: "kv_namespace" });
          }
        }

        // Process variables & D1
        const finalVars = autoGenerateVars(preset ? preset.vars : Object.keys(vars || {}), vars || {});

        // Auto-detect BOT_USERNAME via Telegram API if needed
        if (finalVars.BOT_TOKEN && (!finalVars.BOT_USERNAME || finalVars.BOT_USERNAME === "")) {
          try {
            const tgRes = await fetchWithTimeout(`https://api.telegram.org/bot${finalVars.BOT_TOKEN}/getMe`, {}, 8000);
            const tgData = await tgRes.json();
            if (tgData.ok && tgData.result && tgData.result.username) {
              finalVars.BOT_USERNAME = tgData.result.username;
            }
          } catch (_) {}
        }

        // Create preset D1 databases if applicable
        if (preset && preset.d1Bindings && preset.d1Bindings.length > 0) {
          for (const d1Name of preset.d1Bindings) {
            const sanitizedDbName = `${workerName}-${d1Name}`.toLowerCase().replace(/[^a-z0-9_-]/g, "-");
            const dbId = await createD1Database(account.token, account.id, sanitizedDbName);
            if (dbId) {
              createdResources.push({ type: "d1", id: dbId, name: sanitizedDbName });
              activeBindings.push({ name: d1Name, id: dbId, database_id: dbId, type: "d1" });
              finalVars[`D1_ID_${d1Name}`] = dbId;

              if (preset.id === "faceless-bot" || preset.id === "faceless_chat_bot") {
                const schemaSql = `
CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY AUTOINCREMENT, user_id_hash TEXT NOT NULL UNIQUE, encrypted_tg_id TEXT NOT NULL, nickname TEXT NOT NULL, link_token TEXT NOT NULL UNIQUE, is_link_active INTEGER NOT NULL DEFAULT 1, is_vacation INTEGER NOT NULL DEFAULT 0, delivery_mode TEXT NOT NULL DEFAULT 'direct', is_banned INTEGER NOT NULL DEFAULT 0, personal_rate_limit INTEGER NOT NULL DEFAULT 0, delivery_destination TEXT NOT NULL DEFAULT 'pv', created_at DATETIME DEFAULT CURRENT_TIMESTAMP, last_active DATETIME DEFAULT CURRENT_TIMESTAMP);
CREATE INDEX IF NOT EXISTS idx_users_link_token ON users(link_token);
CREATE INDEX IF NOT EXISTS idx_users_user_id_hash ON users(user_id_hash);
`;
                await executeD1Statements(account.token, account.id, dbId, schemaSql);
              } else if (preset.id === "apex_panel" || preset.id === "apex") {
                const schemaSql = `
CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY AUTOINCREMENT, username TEXT NOT NULL UNIQUE, uuid TEXT NOT NULL UNIQUE, sub_token TEXT NOT NULL UNIQUE, trojan_pass TEXT NOT NULL DEFAULT '', trojan_hash TEXT NOT NULL DEFAULT '', quota_bytes INTEGER NOT NULL DEFAULT 0, used_bytes INTEGER NOT NULL DEFAULT 0, status TEXT NOT NULL DEFAULT 'active', note TEXT NOT NULL DEFAULT '', created_at INTEGER NOT NULL, updated_at INTEGER NOT NULL, expires_at INTEGER);
CREATE INDEX IF NOT EXISTS idx_users_uuid ON users(uuid);
CREATE INDEX IF NOT EXISTS idx_users_token ON users(sub_token);
CREATE INDEX IF NOT EXISTS idx_users_trojan ON users(trojan_hash);
CREATE INDEX IF NOT EXISTS idx_users_expires ON users(expires_at);
CREATE INDEX IF NOT EXISTS idx_users_status ON users(status);
CREATE TABLE IF NOT EXISTS settings (key TEXT PRIMARY KEY, value TEXT NOT NULL, updated_at INTEGER NOT NULL);
CREATE TABLE IF NOT EXISTS usage (day TEXT NOT NULL, user_id INTEGER NOT NULL, up_bytes INTEGER NOT NULL DEFAULT 0, down_bytes INTEGER NOT NULL DEFAULT 0, PRIMARY KEY (day, user_id));
CREATE INDEX IF NOT EXISTS idx_usage_day ON usage(day);
`;
                await executeD1Statements(account.token, account.id, dbId, schemaSql);
              } else if (preset && preset.id === "telegram_shipper_bot") {
                if (typeof SHIPPER_SCHEMA_SQL !== "undefined" && SHIPPER_SCHEMA_SQL) {
                  await executeD1Statements(account.token, account.id, dbId, SHIPPER_SCHEMA_SQL);
                }
                if (typeof SHIPPER_CITIES_SQL !== "undefined" && SHIPPER_CITIES_SQL) {
                  await executeD1Statements(account.token, account.id, dbId, SHIPPER_CITIES_SQL);
                }
              }
            }
          }
        }

        for (const [k, v] of Object.entries(finalVars)) {
          if (k.startsWith("D1_ID_")) {
            const bindingName = k.replace("D1_ID_", "");
            if (!activeBindings.some(b => b.name === bindingName && b.type === "d1")) {
              let dbId = v;
              if (dbId === "auto" || !dbId) {
                const dbName = `${workerName}-${bindingName}`.toLowerCase().replace(/[^a-z0-9_-]/g, "-");
                dbId = await createD1Database(account.token, account.id, dbName);
                createdResources.push({ type: "d1", id: dbId, name: dbName });
              }
              activeBindings.push({ name: bindingName, id: dbId, database_id: dbId, type: "d1" });

              if (preset && (preset.id === "faceless-bot" || preset.id === "faceless_chat_bot")) {
                const schemaSql = `
CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY AUTOINCREMENT, user_id_hash TEXT NOT NULL UNIQUE, encrypted_tg_id TEXT NOT NULL, nickname TEXT NOT NULL, link_token TEXT NOT NULL UNIQUE, is_link_active INTEGER NOT NULL DEFAULT 1, is_vacation INTEGER NOT NULL DEFAULT 0, delivery_mode TEXT NOT NULL DEFAULT 'direct', is_banned INTEGER NOT NULL DEFAULT 0, personal_rate_limit INTEGER NOT NULL DEFAULT 0, delivery_destination TEXT NOT NULL DEFAULT 'pv', created_at DATETIME DEFAULT CURRENT_TIMESTAMP, last_active DATETIME DEFAULT CURRENT_TIMESTAMP);
CREATE INDEX IF NOT EXISTS idx_users_link_token ON users(link_token);
CREATE INDEX IF NOT EXISTS idx_users_user_id_hash ON users(user_id_hash);
`;
                await executeD1Statements(account.token, account.id, dbId, schemaSql);
              } else if (preset && (preset.id === "apex_panel" || preset.id === "apex")) {
                const schemaSql = `
CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY AUTOINCREMENT, username TEXT NOT NULL UNIQUE, uuid TEXT NOT NULL UNIQUE, sub_token TEXT NOT NULL UNIQUE, trojan_pass TEXT NOT NULL DEFAULT '', trojan_hash TEXT NOT NULL DEFAULT '', quota_bytes INTEGER NOT NULL DEFAULT 0, used_bytes INTEGER NOT NULL DEFAULT 0, status TEXT NOT NULL DEFAULT 'active', note TEXT NOT NULL DEFAULT '', created_at INTEGER NOT NULL, updated_at INTEGER NOT NULL, expires_at INTEGER);
CREATE INDEX IF NOT EXISTS idx_users_uuid ON users(uuid);
CREATE INDEX IF NOT EXISTS idx_users_token ON users(sub_token);
CREATE INDEX IF NOT EXISTS idx_users_trojan ON users(trojan_hash);
CREATE INDEX IF NOT EXISTS idx_users_expires ON users(expires_at);
CREATE INDEX IF NOT EXISTS idx_users_status ON users(status);
CREATE TABLE IF NOT EXISTS settings (key TEXT PRIMARY KEY, value TEXT NOT NULL, updated_at INTEGER NOT NULL);
CREATE TABLE IF NOT EXISTS usage (day TEXT NOT NULL, user_id INTEGER NOT NULL, up_bytes INTEGER NOT NULL DEFAULT 0, down_bytes INTEGER NOT NULL DEFAULT 0, PRIMARY KEY (day, user_id));
CREATE INDEX IF NOT EXISTS idx_usage_day ON usage(day);
`;
                await executeD1Statements(account.token, account.id, dbId, schemaSql);
              } else if (preset && preset.id === "telegram_shipper_bot") {
                if (typeof SHIPPER_SCHEMA_SQL !== "undefined" && SHIPPER_SCHEMA_SQL) {
                  await executeD1Statements(account.token, account.id, dbId, SHIPPER_SCHEMA_SQL);
                }
                if (typeof SHIPPER_CITIES_SQL !== "undefined" && SHIPPER_CITIES_SQL) {
                  await executeD1Statements(account.token, account.id, dbId, SHIPPER_CITIES_SQL);
                }
              }
            }
          } else {
            activeBindings.push({ name: k, text: v ? v.toString() : "", type: "plain_text" });
          }
        }

        if (preset && (preset.id === "clashfa_cf_deployer_bot" || preset.id === "cf_deployer_bot")) {
          const tToken = finalVars.TELEGRAM_BOT_TOKEN || finalVars.BOT_TOKEN;
          if (tToken) {
            if (!activeBindings.some(b => b.name === "TELEGRAM_BOT_TOKEN")) {
              activeBindings.push({ name: "TELEGRAM_BOT_TOKEN", text: tToken.toString(), type: "plain_text" });
            }
            if (!activeBindings.some(b => b.name === "BOT_TOKEN")) {
              activeBindings.push({ name: "BOT_TOKEN", text: tToken.toString(), type: "plain_text" });
            }
          }
        }

        const deployResult = await deployWorkerScript(account.token, account.id, workerName, signedCode, activeBindings, 0, preset);
        const actualDeployedName = (deployResult && deployResult.deployedName) ? deployResult.deployedName : workerName;
        await enableWorkerSubdomain(account.token, account.id, actualDeployedName);

        const urlInfo = await resolveDeploymentUrls(account.token, account.id, actualDeployedName, "worker", preset, finalVars, env, account.name);
        const rawBaseUrl = urlInfo.rawBaseUrl;
        const finalUrl = urlInfo.primaryUrl;
        account.subdomain = urlInfo.subdomain;
        const pathSuffix = urlInfo.pathSuffix;

        // Automated post-deploy actions for bot presets
        if (preset && (preset.id === "faceless-bot" || preset.id === "faceless_chat_bot")) {
          try {
            await new Promise(r => setTimeout(r, 2500));
            const setupSecretQuery = finalVars.WEBHOOK_SECRET ? `?secret=${encodeURIComponent(finalVars.WEBHOOK_SECRET)}` : "";
            await fetchWithTimeout(`${rawBaseUrl}/setup${setupSecretQuery}`, {}, 8000).catch(() => {});
          } catch (_) {}
        } else if (preset && (preset.id === "just_one_game_bot" || preset.id === "kelex_ai_bot" || preset.id === "tg_rich_studio" || preset.id === "chainsaz_bot")) {
          try {
            await new Promise(r => setTimeout(r, 2500));
            let setupUrl = `${rawBaseUrl}/setup`;
            if (preset.id === "kelex_ai_bot" && finalVars.WEBHOOK_SECRET) {
              setupUrl += `?secret=${encodeURIComponent(finalVars.WEBHOOK_SECRET)}`;
            } else if (preset.id === "chainsaz_bot" && finalVars.SETUP_SECRET) {
              setupUrl += `?key=${encodeURIComponent(finalVars.SETUP_SECRET)}`;
            }
            await fetchWithTimeout(setupUrl, {}, 10000).catch(() => {});
          } catch (_) {}
        } else if (preset && preset.id === "telegram_shipper_bot") {
          try {
            await new Promise(r => setTimeout(r, 2500));
            await fetchWithTimeout(`${rawBaseUrl}/set_webhook`, {}, 8000).catch(() => {});
          } catch (_) {}
        } else if (preset && preset.id === "tg_proxy_assistant" && finalVars.BOT_TOKEN) {
          try {
            const webhookTarget = `${rawBaseUrl}/webhook`;
            await fetchWithTimeout(`https://api.telegram.org/bot${finalVars.BOT_TOKEN}/setWebhook?url=${encodeURIComponent(webhookTarget)}`, {}, 8000).catch(() => {});
          } catch (_) {}
        } else if (preset && preset.id === "cf_decryptor_bot") {
          try {
            await new Promise(r => setTimeout(r, 2500));
            await fetchWithTimeout(`${rawBaseUrl}/setup?action=setWebhook`, { method: "POST" }, 8000).catch(() => {});
          } catch (_) {}
        } else if (preset && (preset.id === "clashfa_cf_deployer_bot" || preset.id === "cf_deployer_bot")) {
          try {
            await new Promise(r => setTimeout(r, 2500));
            await fetchWithTimeout(`${rawBaseUrl}/setup`, {}, 8000).catch(() => {});
          } catch (_) {}
        }

        await logEvent(env, `استقرار موفق ورکر ${actualDeployedName} از طریق پنل وب.`, "info");
        return jsonResponse({ 
          success: true, 
          url: finalUrl, 
          rawBaseUrl,
          customUrls: urlInfo.customUrls,
          workerName: actualDeployedName, 
          pathSuffix, 
          finalVars, 
          presetId: preset?.id 
        });

      } catch (deployErr) {
        await rollbackCreatedResources(account.token, account.id, createdResources, env);
        await logEvent(env, `خطا در استقرار ورکر ${workerName}: ${sanitizeForLog(deployErr.message)}`, "error");
        return jsonResponse({ success: false, error: deployErr.message }, 500);
      }
    }

    // 12. GET /api/logs
    if (request.method === "GET" && url.pathname === "/api/logs") {
      const logs = await env.BOT_KV.get("system:logs", { type: "json" }) || [];
      return jsonResponse(logs);
    }

    // 13. POST /api/refresh-cache
    if (request.method === "POST" && url.pathname === "/api/refresh-cache") {
      await cacheAllPresets(env);
      return jsonResponse({ success: true });
    }

    return jsonResponse({ error: "Endpoint not found" }, 404);

  } catch (err) {
    return jsonResponse({ success: false, error: err.message }, 500);
  }
}

// Helper to access shared accounts across Web & Telegram
async function getGlobalAccounts(env) {
  // First check if dedicated web accounts exist in KV
  let accounts = await env.BOT_KV.get("system:accounts", { type: "json" });
  if (accounts && Array.isArray(accounts) && accounts.length > 0) return accounts;

  // Fallback: check session accounts from telegram users if any
  // e.g. list sessions and gather accounts
  return [];
}

async function saveGlobalAccounts(env, accounts) {
  await env.BOT_KV.put("system:accounts", JSON.stringify(accounts));
}

// --- CLOUDFLARE WORKER EVENT LISTENERS ---
if (typeof addEventListener !== "undefined") {
  addEventListener("fetch", event => {
    event.respondWith(handleFetch(event.request, event));
  });

  addEventListener("scheduled", event => {
    event.waitUntil(handleScheduled(event));
  });
}
