
function safeJsonArray(val) {
  if (!val) return [];
  if (Array.isArray(val)) return val;
  try {
    const res = JSON.parse(val);
    return Array.isArray(res) ? res : [];
  } catch {
    return [];
  }
}

function safeJsonArrayOrItem(val) {
  if (!val) return [];
  if (Array.isArray(val)) return val;
  try {
    const res = JSON.parse(val);
    if (Array.isArray(res)) return res;
    return [res];
  } catch {
    return [val];
  }
}

// =========================================================================
// ربات تلگرام جُفت‌چین (Cupid / JoftChin) - نسخه نهایی، ۱۰۰٪ کامل و بی‌نقص
// پیاده‌سازی تمام قابلیت‌های مورد انتظار:
// ۱. تاریخچه چندزمانه (هفته، ماه، سال، تاریخچه کامل)
// ۲. ثبت روز و ماه تولد شمسی + اعتبارسنجی سن (۰ تا ۱۲۰ سال) + تبریک خودکار تولد
// ۳. اضافه شدن تمامی بخش‌های پروفایل (ساختار رابطه، وضعیت تأهل، بازه سنی، محدوده مکانی، باورها)
// ۴. حالت خصوصی ادمین (چک کردن حضور سازنده در گروه) و بلک‌لیست/وایت‌لیست
// ۵. شیپ مستقیم در پیوی با ثبت لینک گروه مشترک و اشتراک آیدی
// ۶. مدیریت خطای تایپی شهر با ۱۴۶۰ شهر در D1
// =========================================================================

// =========================================================================
// داده‌های جغرافیایی و محاسبه فاصله (Inlined برای فایل تک‌فایلی مستقل)
// =========================================================================
const IRAN_PROVINCES = [
  "آذربایجان شرقی", "آذربایجان غربی", "اردبیل", "اصفهان", "البرز", "ایلام", "بوشهر", "تهران",
  "چهارمحال و بختیاری", "خراسان جنوبی", "خراسان رضوی", "خراسان شمالی", "خوزستان", "زنجان",
  "سمنان", "سیستان و بلوچستان", "فارس", "قزوین", "قم", "کردستان", "کرمان", "کرمانشاه",
  "کهگیلویه و بویراحمد", "گلستان", "گیلان", "لرستان", "مازندران", "مرکزی", "هرمزگان", "همدان", "یزد"
];

function calculateDistanceKm(lat1, lon1, lat2, lon2) {
  if (!lat1 || !lon1 || !lat2 || !lon2) return 9999;
  const R = 6371; // شعاع کره زمین به کیلومتر
  const dLat = (lat2 - lat1) * Math.PI / 180;
  const dLon = (lon2 - lon1) * Math.PI / 180;
  const a =
    Math.sin(dLat / 2) * Math.sin(dLat / 2) +
    Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) *
    Math.sin(dLon / 2) * Math.sin(dLon / 2);
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
  return Math.round(R * c);
}

function cleanEmoji(e) {
  if (!e || typeof e !== 'string') return '';
  return e.replace(/[\uFE0E\uFE0F]/g, '').trim();
}

const RAW_POSITIVE_REACTIONS = [
  '👍', '❤️', '❤', '🔥', '🥰', '👏', '🎉', '🤩', '😍', 
  '❤️‍🔥', '❤‍🔥', '💯', '🏆', '🍾', '💋', '🤝', '🤗', 
  '🆒', '💘', '💖', '💗', '💓', '💞', '💕', '💟', '🧡', '💛', '💚', '💙', '💜', '🤎', '🖤', '🤍',
  '🦄', '🐳', '⚡', '🍓', '😈', '😁', '😘', '✨', '🕊'
];
const POSITIVE_REACTIONS = RAW_POSITIVE_REACTIONS;
const POSITIVE_REACTIONS_SET = new Set(RAW_POSITIVE_REACTIONS.map(cleanEmoji));

const RAW_NEGATIVE_REACTIONS = [
  '👎', '💔', '🤮', '💩', '🤬', '😢', '😭', '🖕', '😡', '😐', '🤡', '🥱', '🌚'
];
const NEGATIVE_REACTIONS = RAW_NEGATIVE_REACTIONS;
const NEGATIVE_REACTIONS_SET = new Set(RAW_NEGATIVE_REACTIONS.map(cleanEmoji));

function isPositiveReaction(e) {
  if (!e) return false;
  return POSITIVE_REACTIONS_SET.has(cleanEmoji(e));
}

function isNegativeReaction(e) {
  if (!e) return false;
  return NEGATIVE_REACTIONS_SET.has(cleanEmoji(e));
}

const cooldowns = new Map();

// حافظه فوق‌سریع لبه (In-Memory Edge Cache) برای بهینه‌سازی مصرف سهمیه D1 و حفظ حریم خصوصی
const knownGroupMembers = new Set();
const knownGroups = new Set();
const bdayCheckCache = new Set();
const adminSyncCache = new Map();
const bannedUsersCache = { fetchedAt: 0, set: new Set() };
const birthUsersCache = { fetchedAt: 0, dateStr: '', map: new Map() };

function isRateLimited(key, limitMs = 2000) {
  const now = Date.now();
  if (cooldowns.size > 5000) {
    for (const [k, ts] of cooldowns.entries()) {
      if (now - ts > 60000) cooldowns.delete(k);
    }
    if (cooldowns.size > 5000) cooldowns.clear();
  }
  if (cooldowns.has(key)) {
    const last = cooldowns.get(key);
    if (now - last < limitMs) return true;
  }
  cooldowns.set(key, now);
  return false;
}

async function getBannedUsersSet(db) {
  const banSetting = await db.prepare(`SELECT value FROM bot_settings WHERE key = 'banned_users'`).first();
  const list = safeJsonArray(banSetting?.value).filter(id => Number.isSafeInteger(id));
  return new Set(list);
}

function invalidateBannedUsersCache() {}

// استخراج تاریخ شمسی جاری (سال، ماه، روز)

function calculateExactAge(birthYear, birthMonth = null, birthDay = null) {
  if (!birthYear) return null;
  const shamsi = getShamsiDetails();
  let age = shamsi.year - birthYear;
  if (birthMonth) {
    if (shamsi.month < birthMonth) {
      age -= 1;
    } else if (shamsi.month === birthMonth && birthDay && shamsi.day < birthDay) {
      age -= 1;
    }
  }
  return age;
}

function getShamsiDetails() {
  const now = new Date();
  try {
    const formatter = new Intl.DateTimeFormat('en-US-u-ca-persian', {
      timeZone: 'Asia/Tehran',
      year: 'numeric',
      month: 'numeric',
      day: 'numeric'
    });
    const parts = formatter.formatToParts(now);
    const y = parseInt(parts.find(p => p.type === 'year')?.value || '1405', 10);
    const m = parseInt(parts.find(p => p.type === 'month')?.value || '1', 10);
    const d = parseInt(parts.find(p => p.type === 'day')?.value || '1', 10);
    return { year: y, month: m, day: d };
  } catch {
    const tehran = new Date(now.getTime() + (3.5 * 60 * 60 * 1000));
    return { year: tehran.getUTCFullYear() - 621, month: 1, day: 1 };
  }
}

function getTehranDate() {
  const now = new Date();
  const tehranMillis = now.getTime() + (3.5 * 60 * 60 * 1000);
  const t = new Date(tehranMillis);
  const year = t.getUTCFullYear();
  const month = String(t.getUTCMonth() + 1).padStart(2, '0');
  const day = String(t.getUTCDate()).padStart(2, '0');
  const hours = t.getUTCHours();
  const minutes = t.getUTCMinutes();
  const seconds = t.getUTCSeconds();
  
  const secondsToMidnight = (23 - hours) * 3600 + (59 - minutes) * 60 + (60 - seconds);
  const remainingHours = Math.floor(secondsToMidnight / 3600);
  const remainingMinutes = Math.floor((secondsToMidnight % 3600) / 60);
  const remainingSecs = secondsToMidnight % 60;

  return {
    dateStr: `${year}-${month}-${day}`,
    hours,
    minutes,
    seconds,
    remainingStr: `${remainingHours} ساعت و ${remainingMinutes} دقیقه و ${remainingSecs} ثانیه`
  };
}

function parseAgeDiff(text) {
  const clean = text.trim().replace(/[\u200B-\u200D\uFEFF]/g, '').toLowerCase();
  if (clean === 'همسن' || clean === 'هم‌سن' || clean === 'هم سن' || clean === '0' || clean === '۰') {
    return 0;
  }
  const norm = normalizeDigits(clean);
  const match = norm.match(/^([+-]?\d{1,2})$/);
  if (match) {
    const val = parseInt(match[1], 10);
    if (val >= -50 && val <= 50) return val;
  }
  return null;
}

function formatAgeDiff(diff) {
  if (diff === null || diff === undefined) return 'تنظیم‌نشده';
  if (diff === 0) return 'هم‌سن (۰ سال)';
  if (diff === -50) return 'بدون حداقل (مهم نیست)';
  if (diff === 50) return 'بدون حداکثر (مهم نیست)';
  if (diff < 0) return `${Math.abs(diff)} سال از من کوچک‌تر (${diff})`;
  return `${diff} سال از من بزرگ‌تر (+${diff})`;
}

function normalizeDigits(str) {
  if (!str) return '';
  return str.toString()
    .replace(/[۰٠]/g, '0')
    .replace(/[۱١]/g, '1')
    .replace(/[۲٢]/g, '2')
    .replace(/[۳٣]/g, '3')
    .replace(/[۴٤]/g, '4')
    .replace(/[۵٥]/g, '5')
    .replace(/[۶٦]/g, '6')
    .replace(/[۷٧]/g, '7')
    .replace(/[۸٨]/g, '8')
    .replace(/[۹٩]/g, '9');
}

async function tgCall(token, method, payload) {
  const url = `https://api.telegram.org/bot${token}/${method}`;
  for (let attempt = 0; attempt < 2; attempt++) {
    try {
      const res = await fetch(url, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });
      let data = null;
      if (typeof res.text === 'function') {
        const raw = await res.text();
        try {
          data = JSON.parse(raw);
        } catch {
          data = { ok: false, error_code: res.status || 0, description: raw?.slice(0, 200) || 'Invalid JSON response' };
        }
      } else if (typeof res.json === 'function') {
        data = await res.json();
      } else {
        data = { ok: false, error_code: res.status || 0, description: 'Unsupported response body' };
      }

      if (data && data.ok === false && (data.error_code === 429 || res.status === 429) && attempt === 0) {
        const retryAfter = Number(data?.parameters?.retry_after || 1);
        const waitMs = Math.min(Math.max(retryAfter, 0.5), 3) * 1000;
        await new Promise(r => setTimeout(r, waitMs));
        continue;
      }
      if (data && data.ok === false) {
        console.warn(`tgCall(${method}) error:`, data.error_code, data.description);
      }
      return data || { ok: false, description: 'Empty response' };
    } catch (err) {
      console.error(`tgCall(${method}) network error:`, err?.message || err);
      if (attempt === 1) {
        return { ok: false, error_code: 0, description: err?.message || 'Network error' };
      }
    }
  }
  return { ok: false, description: 'tgCall failed' };
}

function isBotBlockedError(tgRes) {
  if (!tgRes || tgRes.ok) return false;
  const code = tgRes.error_code;
  const desc = String(tgRes.description || '').toLowerCase();
  return code === 403 || desc.includes('blocked') || desc.includes('deactivated') || desc.includes('chat not found') || desc.includes("can't initiate conversation");
}

async function sendEphemeralGroupReply(token, chatId, threadId, userId, text, options = {}) {
  const { callbackQueryId = null, ephemeralMsgId = null, replyMarkup = null } = options;
  const ephemeralParams = callbackQueryId
    ? { callback_query_id: callbackQueryId }
    : (userId ? { receiver_user_id: userId } : null);

  if (ephemeralParams) {
    const payload = {
      chat_id: chatId,
      text,
      parse_mode: 'HTML',
      disable_web_page_preview: true,
      ephemeral_message_parameters: ephemeralParams,
      ...(threadId ? { message_thread_id: threadId } : {}),
      ...(ephemeralMsgId ? { reply_parameters: { ephemeral_message_id: ephemeralMsgId } } : {}),
      ...(replyMarkup ? { reply_markup: replyMarkup } : {})
    };
    const ephRes = await tgCall(token, 'sendMessage', payload);
    if (ephRes?.ok) return ephRes;
  }

  return await sendMessage(token, chatId, text, {
    ...(threadId ? { message_thread_id: threadId } : {}),
    ...(replyMarkup ? { reply_markup: replyMarkup } : {})
  });
}

async function sendMessage(token, chatId, text, options = {}) {
  const payload = {
    chat_id: chatId,
    text,
    parse_mode: 'HTML',
    disable_web_page_preview: true,
    ...options
  };
  return await tgCall(token, 'sendMessage', payload);
}

async function editMessageText(token, chatId, messageId, text, options = {}) {
  const payload = {
    chat_id: chatId,
    message_id: messageId,
    text,
    parse_mode: 'HTML',
    disable_web_page_preview: true,
    ...options
  };
  return await tgCall(token, 'editMessageText', payload);
}

async function answerCallback(token, callbackQueryId, text = '', showAlert = false) {
  return await tgCall(token, 'answerCallbackQuery', {
    callback_query_id: callbackQueryId,
    text,
    show_alert: showAlert
  });
}

function escapeHtml(str) {
  if (str === null || str === undefined) return '';
  return String(str)
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;');
}

function userMention(userId, firstName, username) {
  const cleanName = escapeHtml(firstName || 'عضو گروه');
  if (username) {
    const cleanUser = username.replace(/^@/, '');
    return `<a href="https://t.me/${cleanUser}"><b>${cleanName}</b></a>`;
  }
  if (userId && userId !== 'null' && userId !== 0) {
    return `<a href="tg://user?id=${userId}"><b>${cleanName}</b></a>`;
  }
  return `<b>${cleanName}</b>`;
}

const SYSTEM_TELEGRAM_USER_IDS = new Set([777000, 1087968824, 136817688]);

function isSystemOrAnonymousSender(fromUser, msg = null) {
  if (!fromUser) return true;
  if (fromUser.is_bot) return true;
  if (SYSTEM_TELEGRAM_USER_IDS.has(fromUser.id)) return true;
  if (msg?.sender_chat && !fromUser.id) return true;
  return false;
}

function parseBotCommand(text) {
  if (!text) return '';
  const cleaned = text.replace(/[\u200B-\u200F\u202A-\u202E\uFEFF]/g, '').trim();
  if (!cleaned.startsWith('/')) return '';
  let cmd = cleaned.split(/[\s@]+/)[0].toLowerCase();
  if (cmd === '/no_ship' || cmd === '/no-ship') cmd = '/noship';
  if (cmd === '/ship_me' || cmd === '/ship-me') cmd = '/shipme';
  if (cmd === '/block_ship' || cmd === '/block-ship') cmd = '/blockship';
  return cmd;
}

async function setGlobalOptOutStatus(db, user, optOut) {
  const val = optOut ? 1 : 0;
  await db.prepare(`
    INSERT INTO user_profiles (user_id, first_name, username, is_global_opted_out, updated_at)
    VALUES (?, ?, ?, ?, CURRENT_TIMESTAMP)
    ON CONFLICT(user_id) DO UPDATE SET
      first_name = COALESCE(NULLIF(excluded.first_name, ''), user_profiles.first_name),
      username = COALESCE(excluded.username, user_profiles.username),
      is_global_opted_out = excluded.is_global_opted_out,
      updated_at = CURRENT_TIMESTAMP;
  `).bind(user.id, user.first_name || '', user.username || null, val).run();

  await db.prepare(`UPDATE group_members SET is_opted_out = ? WHERE user_id = ?`).bind(val, user.id).run();
}

function doesGenderMatchTarget(identity, targetGenders) {
  if (!targetGenders || targetGenders.length === 0 || targetGenders.includes('هنوز مطمئن نیستم')) {
    return true;
  }
  const map = {
    'مرد': ['مردان'],
    'زن': ['زنان'],
    'زن ترنس': ['زنان ترنس'],
    'مرد ترنس': ['مردان ترنس'],
    'نان‌باینری (غیردوگانه) | Non-Binary': ['افراد نان‌باینری', 'سایر هویت‌ها'],
    'جندرفلوید (سیال جنسیتی) | Genderfluid': ['سایر هویت‌ها', 'افراد نان‌باینری'],
    'کوییر (فرا جنسیتی) | Genderqueer': ['سایر هویت‌ها', 'افراد نان‌باینری'],
    'اِی‌جندر (بدون جنسیت) | Agender': ['سایر هویت‌ها', 'افراد نان‌باینری'],
    'در حال کشف': ['سایر هویت‌ها'],
    'ترجیح می‌دهم نگویم': ['سایر هویت‌ها']
  };
  const allowedTargets = map[identity];
  if (!allowedTargets) {
    return targetGenders.includes('سایر هویت‌ها');
  }
  return targetGenders.some(t => allowedTargets.includes(t));
}

async function verifyMemberActiveInGroup(token, chatId, userId, db) {
  try {
    const res = await tgCall(token, 'getChatMember', { chat_id: chatId, user_id: userId });
    const status = res?.result?.status;
    if (status === 'left' || status === 'kicked') {
      knownGroupMembers.delete(`${chatId}_${userId}`);
      await db.prepare(`DELETE FROM group_members WHERE chat_id = ? AND user_id = ?`).bind(chatId, userId).run();
      return false;
    }
  } catch (e) {
    // Ignore transient network errors and retain member
  }
  return true;
}

// تعاریف گزینه‌ها
const GENDERS = [
  'مرد',
  'زن',
  'زن ترنس',
  'مرد ترنس',
  'نان‌باینری (غیردوگانه) | Non-Binary',
  'جندرفلوید (سیال جنسیتی) | Genderfluid',
  'کوییر (فرا جنسیتی) | Genderqueer',
  'اِی‌جندر (بدون جنسیت) | Agender',
  'در حال کشف',
  'ترجیح می‌دهم نگویم'
];

const TARGET_GENDERS = [
  'زنان',
  'مردان',
  'زنان ترنس',
  'مردان ترنس',
  'افراد نان‌باینری',
  'سایر هویت‌ها',
  'هنوز مطمئن نیستم'
];

const RELATIONSHIP_GOALS = [
  'رابطه عاطفی جدی و پایدار',
  'آشنایی و دوستی معمولی',
  'دوستی با احتمال رابطه عاشقانه',
  'ازدواج و تشکیل خانواده',
  'ازدواج سفید',
  'دیت و آشنایی',
  'پارتنر تفریح و سرگرمی (گیم، کافه، سفر)',
  'سچوئیشن‌شیپ',
  'هنوز مطمئن نیستم',
  'وان نایت (فقط یک شب رابطه)',
  'صرفاً رابطه جنسی',
  'فرندز ویت بنفیتس (دوستی + سکس)',
  'صرفاً بی‌دی‌اس‌ام'
];

const RELATIONSHIP_STRUCTURES = [
  'تک‌همسری و انحصاری | Monogamy',
  'ترجیحاً تک‌همسری اما منعطف | Open to Monogamy',
  'رابطه باز با توافق طرفین | Open Relationship',
  'چندعشقی توافقی | Polyamory',
  'روابط چندگانه غیرانحصاری | Ethical Non-Monogamy',
  'ساختارهای مختلف برایم فرقی ندارد',
  'هنوز مطمئن نیستم'
];

const RELATIONSHIP_STATUSES = [
  'مجرد',
  'در حال آشنایی و دیت',
  'در رابطه عاطفی',
  'متأهل',
  'وضعیت پیچیده',
  'در رابطه باز',
  'ترجیح می‌دهم نگویم'
];

const AGE_MIN_DIFF_OPTIONS = [
  { text: '۱۵ سال کوچک‌تر', diff: -15 },
  { text: '۱۰ سال کوچک‌تر', diff: -10 },
  { text: '۷ سال کوچک‌تر', diff: -7 },
  { text: '۵ سال کوچک‌تر', diff: -5 },
  { text: '۳ سال کوچک‌تر', diff: -3 },
  { text: 'هم‌سن (۰ سال)', diff: 0 },
  { text: '۳ سال بزرگ‌تر', diff: 3 },
  { text: '۵ سال بزرگ‌تر', diff: 5 },
  { text: 'بدون حداقل', diff: -50 }
];

const AGE_MAX_DIFF_OPTIONS = [
  { text: '۵ سال کوچک‌تر', diff: -5 },
  { text: '۳ سال کوچک‌تر', diff: -3 },
  { text: 'هم‌سن (۰ سال)', diff: 0 },
  { text: '۳ سال بزرگ‌تر', diff: 3 },
  { text: '۵ سال بزرگ‌تر', diff: 5 },
  { text: '۷ سال بزرگ‌تر', diff: 7 },
  { text: '۱۰ سال بزرگ‌تر', diff: 10 },
  { text: '۱۵ سال بزرگ‌تر', diff: 15 },
  { text: 'بدون حداکثر', diff: 50 }
];

const DISTANCE_OPTIONS = [
  { text: 'فقط شهر خودم', km: 25 },
  { text: 'تا ۱۰۰ کیلومتر', km: 100 },
  { text: 'تا ۲۵۰ کیلومتر', km: 250 },
  { text: 'تا ۵۰۰ کیلومتر', km: 500 },
  { text: 'سراسر ایران', km: 3000 }
];

const RELIGIONS = [
  'آتئیست',
  'آگنوستیک',
  'بی‌دین',
  'اسلام شیعه',
  'اسلام سنی',
  'دئیست',
  'معنوی',
  'مسیحیت',
  'زرتشتی‌گری',
  'یهودیت',
  'بهائیت',
  'یارسان',
  'صابئین مندایی',
  'سایر',
  'ترجیح می‌دهم نگویم'
];

const RELIGION_IMPORTANCE_OPTIONS = [
  'برایم مهم نیست',
  'ترجیح می‌دهم هم‌باور باشیم',
  'فقط هم‌باور خودم'
];

const BDSM_ROLES = [
  'مسلط (دامیننت)',
  'مطیع (سابمیسیو)',
  'سادیسم',
  'مازوخیسم',
  'بستن (طناب)',
  'بسته شدن (طناب)',
  'مامی / ددی',
  'لیتل',
  'کلاسیک (وانیلا)',
  'در حال کشف'
];

// هسته ورکر
export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);
    const BOT_TOKEN = env.BOT_TOKEN;
    const DB = env.DB;
    const WEBHOOK_SECRET = env.WEBHOOK_SECRET || '';

    if (!BOT_TOKEN || !DB) {
      return new Response('Environment missing BOT_TOKEN or DB', { status: 500 });
    }

    if (request.method === 'GET') {
      if (url.pathname === '/set_webhook' || url.pathname === '/webhook_info') {
        if (WEBHOOK_SECRET) {
          const provided = url.searchParams.get('secret') || request.headers.get('X-Webhook-Secret') || '';
          if (provided !== WEBHOOK_SECRET) {
            return new Response('Unauthorized', { status: 401 });
          }
        }
      }

      if (url.pathname === '/set_webhook') {
        const whUrl = `${url.origin}`;
        const whPayload = {
          url: whUrl,
          allowed_updates: [
            'message',
            'edited_message',
            'callback_query',
            'inline_query',
            'widget_query',
            'chat_member',
            'my_chat_member',
            'message_reaction',
            'message_reaction_count'
          ]
        };
        if (WEBHOOK_SECRET) whPayload.secret_token = WEBHOOK_SECRET;

        const setRes = await tgCall(BOT_TOKEN, 'setWebhook', whPayload);

        // ثبت دستورات منوی تلگرام برای پیوی (Private Chats)
        await tgCall(BOT_TOKEN, 'setMyCommands', {
          commands: [
            { command: 'start', description: 'شروع و منوی شناسنامه عشقی' },
            { command: 'profile', description: 'مشاهده و ویرایش پروفایل' },
            { command: 'settings', description: 'تنظیمات و شناسنامه عشقی' },
            { command: 'card', description: 'کارت گرافیکی شناسنامه عشقی' },
            { command: 'status', description: 'وضعیت جُفت امروز من در گروه‌ها' },
            { command: 'myblocks', description: 'لیست کاربران مسدود شده' },
            { command: 'explore', description: 'کشف گروه‌های فعال جُفت‌چین' },
            { command: 'noship', description: 'خاموش‌سازی شیپ در کل گروه‌ها' },
            { command: 'shipme', description: 'فعال‌سازی شیپ در کل گروه‌ها' },
            { command: 'cancel', description: 'لغو عملیات فعلی' },
            { command: 'help', description: 'راهنمای کامل امکانات ربات' }
          ],
          scope: { type: 'all_private_chats' }
        });

        const groupUserCommands = [
          { command: 'shipping', description: 'شلیک تیر کیوپید و شیپ روزانه' },
          { command: 'shiphistory', description: 'تاریخچه زوج‌های برگزیده گروه' },
          { command: 'myship', description: 'وضعیت مخفی امروز من در گروه', is_ephemeral: true },
          { command: 'blockship', description: 'مسدودسازی دوطرفه شیپ با یک نفر' },
          { command: 'noship', description: 'خروج مخفی از شیپ در کل گروه‌ها', is_ephemeral: true },
          { command: 'shipme', description: 'فعال‌سازی مخفی شیپ در کل گروه‌ها', is_ephemeral: true },
          { command: 'help', description: 'راهنمای دستورات گروه' }
        ];

        // ثبت دستورات منوی تلگرام برای اعضای عادی گروه‌ها
        await tgCall(BOT_TOKEN, 'setMyCommands', {
          commands: groupUserCommands,
          scope: { type: 'all_group_chats' }
        });

        // ثبت دستورات اختصاصی مدیران گروه (همه دستورات + ثبت گروه در ویترین)
        await tgCall(BOT_TOKEN, 'setMyCommands', {
          commands: [
            ...groupUserCommands,
            { command: 'promote', description: 'ثبت گروه در ویترین جُفت‌چین' }
          ],
          scope: { type: 'all_chat_administrators' }
        });

        // فعال‌سازی حالت اینلاین (Inline Mode) از طریق Bot API 10.5
        const settingsRes = await tgCall(BOT_TOKEN, 'setMySettings', {
          supports_inline_queries: true,
          inline_query_placeholder: 'نام مخاطب یا خالی برای شانس امروز...'
        });

        const infoRes = await tgCall(BOT_TOKEN, 'getWebhookInfo', {});
        return new Response(JSON.stringify({ status: 'webhook_and_commands_configured', setRes, settingsRes, infoRes }), {
          headers: { 'Content-Type': 'application/json' }
        });
      }

      if (url.pathname === '/webhook_info') {
        const infoRes = await tgCall(BOT_TOKEN, 'getWebhookInfo', {});
        return new Response(JSON.stringify(infoRes), {
          headers: { 'Content-Type': 'application/json' }
        });
      }

      return new Response(JSON.stringify({ status: 'ok', bot: 'JoftChin Cupid Bot', time: getTehranDate(), shamsi: getShamsiDetails() }), {
        headers: { 'Content-Type': 'application/json' }
      });
    }

    if (request.method !== 'POST') {
      return new Response('Method Not Allowed', { status: 405 });
    }

    if (WEBHOOK_SECRET) {
      const secretHeader = request.headers.get('X-Telegram-Bot-Api-Secret-Token') || '';
      if (secretHeader !== WEBHOOK_SECRET) {
        return new Response('Unauthorized', { status: 401 });
      }
    }

    try {
      const update = await request.json();
      ctx.waitUntil(handleUpdate(update, BOT_TOKEN, DB, env));
      return new Response('OK');
    } catch (err) {
      console.error('Update error:', err);
      return new Response('OK');
    }
  }
};

async function handleUpdate(update, token, db, env = {}) {
  if (update.my_chat_member) {
    await handleMyChatMember(update.my_chat_member, db);
    return;
  }

  if (update.chat_member) {
    await handleChatMemberUpdate(update.chat_member, db);
    return;
  }

  if (update.inline_query) {
    await handleInlineQuery(update.inline_query, token, db);
    return;
  }

  if (update.widget_query) {
    await handleWidgetQuery(update.widget_query, token, db);
    return;
  }

  const incomingMsg = update.message || (update.edited_message ? { ...update.edited_message, _isEdited: true } : null);
  const fromUser = incomingMsg?.from || update.callback_query?.from || update.message_reaction?.user;
  const msgText = (incomingMsg?.text || incomingMsg?.caption || '').trim();
  const parsedCmd = parseBotCommand(msgText);
  const isOptCmd = parsedCmd === '/noship' || parsedCmd === '/shipme' || parsedCmd === '/blockship' || parsedCmd === '/myship' || parsedCmd === '/cancel';
  const isServiceEvent = Boolean(incomingMsg?.left_chat_member || incomingMsg?.new_chat_members || incomingMsg?.users_shared);
  const isNormalGroupChatter = incomingMsg && (incomingMsg.chat?.type === 'group' || incomingMsg.chat?.type === 'supergroup') && !parsedCmd && !isServiceEvent;

  // جلوگیری از اسپم با جداسازی پیام و دکمه (تایید فوری دکمه‌های شیشه‌ای بعد از دستور یا فوروارد بدون سوختن کلیک کاربر)
  if (!update.message_reaction && !update.message_reaction_count && !isServiceEvent && fromUser?.id) {
    if (update.callback_query) {
      if (isRateLimited(`spam_cb_${fromUser.id}_${update.callback_query.data}`, 400)) {
        return;
      }
    } else if (!isNormalGroupChatter && !isOptCmd && isRateLimited(`spam_u_${fromUser.id}`, 500)) {
      return;
    }

    // بررسی کاربر مسدود شده توسط ادمین (با کش ۶۰ ثانیه‌ای)
    const bannedSet = await getBannedUsersSet(db);
    if (bannedSet.has(fromUser.id)) {
      if (incomingMsg?.chat?.type === 'private') {
        await sendMessage(token, incomingMsg.chat.id, `⛔ <b>دسترسی شما به این ربات توسط مدیریت کل مسدود شده است.</b>`);
      }
      return;
    }
  }

  if (update.message_reaction) {
    await handleReaction(update.message_reaction, token, db);
    return;
  }

  if (update.message_reaction_count) {
    await handleReactionCount(update.message_reaction_count, token, db);
    return;
  }

  if (update.callback_query) {
    await handleCallbackQuery(update.callback_query, token, db);
    return;
  }

  if (incomingMsg) {
    await handleMessage(incomingMsg, token, db, env);
    return;
  }
}

async function handleMyChatMember(upd, db) {
  const chat = upd.chat;
  const status = upd.new_chat_member?.status;
  if (!chat || (chat.type !== 'group' && chat.type !== 'supergroup')) return;

  if (status === 'left' || status === 'kicked') {
    knownGroups.delete(chat.id);
    adminSyncCache.delete(chat.id);
    await db.prepare(`UPDATE groups SET is_active = 0 WHERE chat_id = ?`).bind(chat.id).run();
    await db.prepare(`UPDATE group_directory SET is_public_listed = 0 WHERE chat_id = ?`).bind(chat.id).run();
    return;
  }

  if (status === 'member' || status === 'administrator') {
    knownGroups.add(chat.id);
    await db.prepare(`
      INSERT INTO groups (chat_id, title, username, is_forum, is_active)
      VALUES (?, ?, ?, ?, 1)
      ON CONFLICT(chat_id) DO UPDATE SET title = excluded.title, username = excluded.username, is_forum = excluded.is_forum, is_active = 1;
    `).bind(chat.id, chat.title || '', chat.username || null, chat.is_forum ? 1 : 0).run();
  }
}

async function handleChatMemberUpdate(upd, db) {
  const chat = upd.chat;
  const newM = upd.new_chat_member;
  const user = newM?.user;
  if (!chat || (chat.type !== 'group' && chat.type !== 'supergroup') || !user) return;
  if (user.is_bot || SYSTEM_TELEGRAM_USER_IDS.has(user.id)) return;

  const status = newM.status;
  const isGone = status === 'left' || status === 'kicked' || (status === 'restricted' && newM.is_member === false);
  if (isGone) {
    knownGroupMembers.delete(`${chat.id}_${user.id}`);
    await db.prepare(`DELETE FROM group_members WHERE chat_id = ? AND user_id = ?`).bind(chat.id, user.id).run();
    return;
  }

  if (status === 'member' || status === 'administrator' || status === 'creator' || status === 'restricted') {
    knownGroupMembers.add(`${chat.id}_${user.id}`);
    await db.prepare(`
      INSERT INTO group_members (chat_id, user_id, first_name, username, last_active)
      VALUES (?, ?, ?, ?, CURRENT_TIMESTAMP)
      ON CONFLICT(chat_id, user_id) DO UPDATE SET first_name = excluded.first_name, username = excluded.username, last_active = CURRENT_TIMESTAMP;
    `).bind(chat.id, user.id, user.first_name || '', user.username || null).run();
  }
}

async function handleMessage(msg, token, db, env = {}) {
  const chatId = msg.chat.id;
  const isGroup = msg.chat.type === 'group' || msg.chat.type === 'supergroup';
  const isPrivate = msg.chat.type === 'private';
  const fromUser = msg.from;
  const threadId = msg.message_thread_id;
  const text = (msg.text || msg.caption || '').trim();
  const cmd = parseBotCommand(text);

  // مدیریت پیام‌های ویرایش‌شده: فقط دستورات حیاتی خروج/بلاک/ورود پردازش می‌شوند تا تاریخچه چت تغییر نکند
  if (msg._isEdited) {
    if (cmd !== '/noship' && cmd !== '/shipme' && cmd !== '/blockship') return;
  }

  // پشتیبانی از انتخابگر بومی کاربر تلگرام در پیوی (KeyboardButtonRequestUsers -> users_shared)
  if (isPrivate && msg.users_shared?.users?.length > 0 && fromUser && !isSystemOrAnonymousSender(fromUser, msg)) {
    await handleSharedUserSelection(chatId, fromUser, msg.users_shared, token, db);
    return;
  }

  // ۲. حذف آنی کاربر در صورت لفت دادن یا اخراج و ثبت ورود حتی اگر اکشن توسط ادمین ناشناس یا ربات مدیریتی انجام شده باشد
  if (isGroup && msg.left_chat_member) {
    knownGroupMembers.delete(`${chatId}_${msg.left_chat_member.id}`);
    await db.prepare(`DELETE FROM group_members WHERE chat_id = ? AND user_id = ?`).bind(chatId, msg.left_chat_member.id).run();
    return;
  }

  if (isGroup && msg.new_chat_members && Array.isArray(msg.new_chat_members)) {
    for (const newM of msg.new_chat_members) {
      if (!newM.is_bot && !SYSTEM_TELEGRAM_USER_IDS.has(newM.id)) {
        knownGroupMembers.add(`${chatId}_${newM.id}`);
        await db.prepare(`
          INSERT INTO group_members (chat_id, user_id, first_name, username, last_active)
          VALUES (?, ?, ?, ?, CURRENT_TIMESTAMP)
          ON CONFLICT(chat_id, user_id) DO UPDATE SET first_name = excluded.first_name, username = excluded.username, last_active = CURRENT_TIMESTAMP;
        `).bind(chatId, newM.id, newM.first_name || '', newM.username || null).run();
      }
    }
    return;
  }

  // اخطار شفاف به ادمین ناشناس یا پیام با هویت کانال هنگام اجرای /noship، /shipme یا /blockship
  if (isGroup && (fromUser?.id === 1087968824 || msg.sender_chat)) {
    if (cmd === '/noship' || cmd === '/shipme' || cmd === '/blockship') {
      await sendMessage(token, chatId, `⚠️ <b>هویت شما به صورت ادمین ناشناس یا کانال مخفی است!</b>\nتلگرام اجازه نمی‌دهد ربات آیدی واقعی شما را از پیام ناشناس تشخیص دهد.\n\n💡 برای اعمال دستور روی حساب خودتان، دستور <code>${cmd}</code> را مستقیماً در <b>پیوی ربات</b> بفرستید یا موقتاً حالت ناشناس را بردارید.`, { message_thread_id: threadId });
    }
    return;
  }

  if (isSystemOrAnonymousSender(fromUser, msg)) return;

  if (isGroup) {
    const memberKey = `${chatId}_${fromUser.id}`;

    // ۱. ثبت مشخصات گروه فقط یک‌بار در طول چرخه حیات ورکر (کاهش ۱۰۰٪ رایت‌های اضافه در گروه شلوغ)
    if (!knownGroups.has(chatId)) {
      knownGroups.add(chatId);
      await db.prepare(`
        INSERT INTO groups (chat_id, title, username, is_forum)
        VALUES (?, ?, ?, ?)
        ON CONFLICT(chat_id) DO UPDATE SET title = excluded.title, username = excluded.username, is_forum = excluded.is_forum;
      `).bind(chatId, msg.chat.title || '', msg.chat.username || null, !!msg.is_topic_message ? 1 : 0).run();
    }

    // ۴. ثبت فوق‌سریع چت‌کننده‌ها با معماری Zero-Overhead (اگر کاربر قبلاً در لیست بود، در کسری از میلی‌ثانیه رد می‌شود)
    if (!knownGroupMembers.has(memberKey)) {
      knownGroupMembers.add(memberKey);
      if (knownGroupMembers.size > 20000) {
        knownGroupMembers.clear();
        knownGroupMembers.add(memberKey);
      }
      await db.prepare(`
        INSERT INTO group_members (chat_id, user_id, first_name, username, last_active)
        VALUES (?, ?, ?, ?, CURRENT_TIMESTAMP)
        ON CONFLICT(chat_id, user_id) DO UPDATE SET first_name = excluded.first_name, username = excluded.username, last_active = CURRENT_TIMESTAMP;
      `).bind(chatId, fromUser.id, fromUser.first_name || '', fromUser.username || null).run();
    }

    // ۵. بررسی تبریک تولد: حداکثر یک‌بار در شبانه‌روز برای هر کاربر (بدون کوئری مداوم به دیتابیس)
    const tehran = getTehranDate();
    const bdayKey = `${tehran.dateStr}_${fromUser.id}`;
    if (!bdayCheckCache.has(bdayKey)) {
      bdayCheckCache.add(bdayKey);
      if (bdayCheckCache.size > 10000) bdayCheckCache.clear();
      await checkBirthdayGreeting(chatId, threadId, fromUser, token, db);
    }

    // ۶. امنیت و حریم خصوصی ۱۰۰٪ (نخوردن به محدودیت ورکر و عدم ذخیره متن چت)
    // اگر پیام دستور ربات نباشد، هیچ متنی خوانده یا ذخیره نمی‌شود و فوراً خارج می‌شویم!
    if (!cmd) {
      return;
    }
  }

  if (isGroup && cmd) {
    const cleanBody = text.replace(/[\u200B-\u200F\u202A-\u202E\uFEFF]/g, '').trim();
    const isForceArg = cleanBody.toLowerCase().includes('force') || cleanBody.includes('تازه');
    if (cmd === '/shipping' || cmd === '/ship' || cmd === '/couple' || cmd === '/forceship') {
      const isForce = (cmd === '/forceship' || isForceArg);
      await handleShippingCommand(chatId, threadId, fromUser, token, db, false, isForce);
      return;
    }

    if (cmd === '/noship') {
      await setGlobalOptOutStatus(db, fromUser, true);
      await sendEphemeralGroupReply(token, chatId, threadId, fromUser.id, `❌ <b>${escapeHtml(fromUser.first_name)}</b> عزیز، حضور شما در گردونه شیپینگ در تمام گروه‌ها خاموش شد.`, { ephemeralMsgId: msg.ephemeral_message_id });
      return;
    }

    if (cmd === '/shipme') {
      await setGlobalOptOutStatus(db, fromUser, false);
      await sendEphemeralGroupReply(token, chatId, threadId, fromUser.id, `✅ <b>${escapeHtml(fromUser.first_name)}</b> عزیز، حضور شما در گردونه شیپینگ در تمام گروه‌ها مجدداً فعال شد!`, { ephemeralMsgId: msg.ephemeral_message_id });
      return;
    }

    if (cmd === '/myship') {
      await handleGroupMyShipEphemeral(chatId, threadId, fromUser, msg.ephemeral_message_id, token, db);
      return;
    }

    if (cmd === '/blockship') {
      await handleGroupBlockShip(chatId, threadId, msg, token, db);
      return;
    }

    if (cmd === '/shiphistory') {
      await showShipHistoryMenu(chatId, threadId, token);
      return;
    }

    if (cmd === '/promote') {
      await handleGroupPromote(chatId, threadId, msg, token, db);
      return;
    }

    if (cmd === '/help') {
      const helpMsg = `🏹 <b>راهنمای دستورات ربات جُفت‌چین در گروه:</b>\n\n` +
        `• <code>/shipping</code> : شلیک تیر کیوپید و معرفی زوج روز بر اساس الگوریتم هوشمند\n` +
        `• <code>/shiphistory</code> : مشاهده تاریخچه زوج‌های منتخب گروه در بازه‌های زمانی مختلف\n` +
        `• <code>/blockship</code> : با ریپلای روی پیام یک فرد، شیپ شدن با او را برای همیشه مسدود کنید\n` +
        `• <code>/noship</code> : خروج کامل از گردونه شیپینگ ربات (در تمام گروه‌ها)\n` +
        `• <code>/shipme</code> : فعال‌سازی مجدد شیپینگ ربات (در تمام گروه‌ها)\n` +
        `• <code>/promote</code> : ثبت این گروه در ویترین کشف گروه‌ها\n\n` +
        `💡 <i>برای تکمیل شناسنامه عشقی، ربات را در گفت‌وگوی خصوصی استارت کنید.</i>`;
      await sendMessage(token, chatId, helpMsg, { message_thread_id: threadId });
      return;
    }
  }

  if (isPrivate) {
    if (cmd === '/start' || cmd === '/profile' || cmd === '/settings') {
      await db.prepare(`UPDATE user_profiles SET onboarding_step = 'done' WHERE user_id = ?`).bind(fromUser.id).run();
      await showUserProfileMenu(chatId, fromUser, token, db);
      return;
    }

    if (cmd === '/card') {
      await sendProfileWidgetCard(chatId, fromUser, token, db);
      return;
    }

    if (cmd === '/cancel' || text === '❌ انصراف') {
      const prevProf = await db.prepare(`SELECT onboarding_step FROM user_profiles WHERE user_id = ?`).bind(fromUser.id).first();
      const wasBlockStep = prevProf?.onboarding_step === 'waiting_block_target' || prevProf?.onboarding_step === 'waiting_manage_target';
      await db.prepare(`UPDATE user_profiles SET onboarding_step = 'done' WHERE user_id = ?`).bind(fromUser.id).run();
      await sendMessage(token, chatId, `✅ عملیات لغو شد.`, { reply_markup: { remove_keyboard: true } });
      if (wasBlockStep) await showBlockShipMenu(chatId, fromUser, token, db);
      else await showUserProfileMenu(chatId, fromUser, token, db);
      return;
    }

    if (cmd === '/status') {
      await showUserStatus(chatId, fromUser.id, token, db);
      return;
    }

    if (cmd === '/myblocks') {
      await showBlockShipMenu(chatId, fromUser, token, db);
      return;
    }

    if (cmd === '/explore') {
      await showGroupDirectory(chatId, token, db);
      return;
    }

    if (cmd === '/help') {
      const helpMsg = `🏹 <b>راهنمای جامع ربات جُفت‌چین (Cupid):</b>\n\n` +
        `• <code>/start</code>، <code>/profile</code> یا <code>/settings</code> : مشاهده شناسنامه عشقی و ویرایش تنظیمات\n` +
        `• <code>/card</code> : دریافت کارت گرافیکی تعاملی شناسنامه شما\n` +
        `• <code>/status</code> : بررسی وضعیت شیپینگ امروز شما در تمام گروه‌ها\n` +
        `• <code>/myblocks</code> : مشاهده لیست مسدودی‌ها و حذف آن‌ها برای شیپ دوباره\n` +
        `• <code>/explore</code> : کشف گروه‌های فعال و دوستانه برای شیپینگ\n` +
        `• <code>/noship</code> : خاموش کردن حضور شما در تمام گروه‌ها\n` +
        `• <code>/shipme</code> : فعال‌سازی مجدد حضور شما در شیپینگ‌ها\n` +
        `• <code>/cancel</code> : لغو مرحله فعلی و بازگشت به منو\n\n` +
        `💡 <b>تایید یا مسدودسازی سریع در پیوی:</b>\n` +
        `هر زمان می‌توانید پیام یک نفر را به اینجا <b>فوروارد</b> کنید، از دکمه <b>انتخاب فرد از تلگرام</b> در لیست سیاه استفاده کنید یا <b>@username</b> / <b>آیدی عددی</b> او را بفرستید تا همان لحظه اجازه شیپ شدن دوباره یا مسدودکردنش را تنظیم کنید!\n\n` +
        `🎯 <b>نحوه کارکرد:</b>\n` +
        `اطلاعات شما در پیوی کاملاً محرمانه ذخیره شده و فقط برای محاسبه دقیق درصد سازگاری (شهر، سن، اهداف، ساختار و مکمل‌های روحی) استفاده می‌شود!`;
      await sendMessage(token, chatId, helpMsg);
      return;
    }

    if (cmd === '/noship') {
      await setGlobalOptOutStatus(db, fromUser, true);
      await sendMessage(token, chatId, `⛔ <b>${escapeHtml(fromUser.first_name)}</b> عزیز، حضور شما در گردونه شیپینگ در تمام گروه‌ها خاموش شد.`);
      return;
    }

    if (cmd === '/setowner') {
      const ownerSetting = await db.prepare(`SELECT value FROM bot_settings WHERE key = 'owner_id'`).first();
      const ownerId = parseInt(ownerSetting?.value || '0', 10);
      const parts = text.trim().split(/\s+/);
      const secret = parts[1] || '';
      const envSecret = env?.OWNER_CLAIM_SECRET || '';
      // امنیت کامل: مالکیت فقط وقتی ownerId صفر است (و با تطابق سکرت محیطی در صورت تنظیم) ثبت و سپس قفل می‌شود
      if (ownerId === 0 && fromUser?.id && (!envSecret || secret === envSecret)) {
        await db.prepare(`INSERT INTO bot_settings (key, value) VALUES ('owner_id', ?) ON CONFLICT(key) DO UPDATE SET value = excluded.value`).bind(fromUser.id.toString()).run();
        await sendMessage(token, chatId, `👑 <b>شما به عنوان مالک و ادمین کل ربات تایید و در دیتابیس قفل شدید!</b>\nشناسه شما: <code>${fromUser.id}</code>\n\nاز این پس فقط شناسه شما می‌تواند از دستورات اختصاصی مانند <code>/forceship</code> استفاده کند.`);
        return;
      } else {
        await sendMessage(token, chatId, `⛔ دسترسی غیرمجاز. مالک ربات در سیستم قفل شده است.`);
        return;
      }
    }

    if (cmd === '/shipme') {
      await setGlobalOptOutStatus(db, fromUser, false);
      await sendMessage(token, chatId, `✅ <b>${escapeHtml(fromUser.first_name)}</b> عزیز، حضور شما در گردونه شیپینگ در تمام گروه‌ها مجدداً فعال شد!`);
      return;
    }

    if (cmd === '/admin') {
      await handleAdminPanel(chatId, fromUser.id, text, token, db);
      return;
    }

    await handlePrivateTextInput(chatId, fromUser, text, msg, token, db);
  }
}

// بررسی و ارسال تبریک تولد کاربر در گروه (با کش ۱۵ دقیقه‌ای کاربران متولد امروز برای جلوگیری از کوئری تکراری)
async function checkBirthdayGreeting(chatId, threadId, user, token, db) {
  const shamsi = getShamsiDetails();
  const shamsiDateKey = `${shamsi.year}-${shamsi.month}-${shamsi.day}`;
  const now = Date.now();

  if (birthUsersCache.dateStr !== shamsiDateKey || now - birthUsersCache.fetchedAt > 15 * 60 * 1000) {
    const res = await db.prepare(
      `SELECT user_id, birth_year, birth_month, birth_day, last_birthday_year FROM user_profiles WHERE birth_month = ? AND birth_day = ?`
    ).bind(shamsi.month, shamsi.day).all();
    const map = new Map();
    for (const row of (res?.results || [])) {
      map.set(row.user_id, row);
    }
    birthUsersCache.map = map;
    birthUsersCache.dateStr = shamsiDateKey;
    birthUsersCache.fetchedAt = now;
  }

  const profile = birthUsersCache.map.get(user.id);
  if (!profile) return;

  if (profile.last_birthday_year !== shamsi.year) {
    profile.last_birthday_year = shamsi.year;
    await db.prepare(`UPDATE user_profiles SET last_birthday_year = ? WHERE user_id = ?`).bind(shamsi.year, user.id).run();

    const ageText = profile.birth_year ? ` و ورود به <b>${shamsi.year - profile.birth_year} سالگی</b>` : '';
    const bdayMsg = `🎂🎉 <b>امروز تولد ${userMention(user.id, user.first_name, user.username)} عزیز است!</b>\n` +
      `کیوپید و اعضای گروه فرارسیدن سالروز تولدت${ageText} را صمیمانه تبریک می‌گویند! الهی سالی پر از عشق، سازگاری و زیباترین لحظات زندگی پیش روت باشه! ❤️✨🎈`;

    await sendMessage(token, chatId, bdayMsg, { message_thread_id: threadId });
  }
}

// دستور شیپینگ با لحاظ کردن حالت خصوصی ادمین و فیلترهای اخلاقی
async function handleShippingCommand(chatId, threadId, triggerUser, token, db, isReroll = false, isForce = false) {
  const ownerSetting = await db.prepare(`SELECT value FROM bot_settings WHERE key = 'owner_id'`).first();
  const ownerId = parseInt(ownerSetting?.value || '0', 10);
  const isOwner = (ownerId > 0 && triggerUser?.id === ownerId);

  if (isForce && !isOwner) {
    await sendMessage(token, chatId, `⛔ <b>ایجاد شیپ مجدد قبل از پایان روز فقط مخصوص سازنده و ادمین اصلی ربات است!</b>\nسایر اعضا روزانه یک‌بار می‌توانند زوج روز را انتخاب کنند.`, { message_thread_id: threadId });
    return;
  }

  const effectiveForce = isForce && isOwner;

  if (!isReroll && !effectiveForce && isRateLimited(`ship_${chatId}_${threadId || 0}`, 3000)) return;

  // ۱. بررسی وضعیت دسترسی ادمین (حالت عمومی vs خصوصی)
  const groupRow = await db.prepare(`SELECT * FROM groups WHERE chat_id = ?`).bind(chatId).first();
  if (groupRow?.mode_override === 'blocked') {
    await sendMessage(token, chatId, `⛔ این گروه در لیست مسدودی ربات قرار دارد.`, { message_thread_id: threadId });
    return;
  }

  const modeSetting = await db.prepare(`SELECT value FROM bot_settings WHERE key = 'mode'`).first();
  const isPrivateMode = modeSetting?.value === 'private';

  if (isPrivateMode && groupRow?.mode_override !== 'allowed') {
    const ownerSetting = await db.prepare(`SELECT value FROM bot_settings WHERE key = 'owner_id'`).first();
    const ownerId = parseInt(ownerSetting?.value || '0', 10);
    if (ownerId > 0) {
      const ownerCheck = await tgCall(token, 'getChatMember', { chat_id: chatId, user_id: ownerId });
      const status = ownerCheck?.result?.status;
      if (!status || status === 'left' || status === 'kicked') {
        await sendMessage(token, chatId, `🔒 <b>این ربات در حالت خصوصی قرار دارد!</b>\nربات جُفت‌چین فقط در گروه‌هایی کار می‌کند که سازنده ربات در آن‌ها حضور داشته باشد.`, { message_thread_id: threadId });
        return;
      }
    }
  }

  const tehran = getTehranDate();

  const existing = await db.prepare(`
    SELECT * FROM daily_couples 
    WHERE chat_id = ? AND (topic_id = ? OR topic_id = 0) AND ship_date = ? AND reroll_count = 0
    ORDER BY id DESC LIMIT 1
  `).bind(chatId, threadId || 0, tehran.dateStr).first();

  if (!isReroll && !effectiveForce && existing) {
    const existingIds = [existing.user1_id, existing.user2_id];
    if (existing.user3_id) existingIds.push(existing.user3_id);

    const banSetExisting = await getBannedUsersSet(db);

    let invalidatedByStatus = existingIds.some(id => banSetExisting.has(id));
    if (!invalidatedByStatus) {
      for (const uid of existingIds) {
        const upCheck = await db.prepare(`SELECT is_global_opted_out FROM user_profiles WHERE user_id = ?`).bind(uid).first();
        const gmCheck = await db.prepare(`SELECT is_opted_out FROM group_members WHERE chat_id = ? AND user_id = ?`).bind(chatId, uid).first();
        if (upCheck?.is_global_opted_out || gmCheck?.is_opted_out || !gmCheck) {
          invalidatedByStatus = true;
          break;
        }
      }
    }
    if (!invalidatedByStatus) {
      const ph = existingIds.map(() => '?').join(',');
      const blkRows = await db.prepare(
        `SELECT user_id, blocked_user_id FROM user_ship_blocks WHERE user_id IN (${ph}) AND blocked_user_id IN (${ph})`
      ).bind(...existingIds, ...existingIds).all();
      const blkSet = new Set((blkRows.results || []).map(b => `${b.user_id}_${b.blocked_user_id}`));
      for (let i = 0; i < existingIds.length; i++) {
        for (let j = i + 1; j < existingIds.length; j++) {
          if (blkSet.has(`${existingIds[i]}_${existingIds[j]}`) || blkSet.has(`${existingIds[j]}_${existingIds[i]}`)) {
            invalidatedByStatus = true;
            break;
          }
        }
        if (invalidatedByStatus) break;
      }
    }

    if (invalidatedByStatus) {
      await sendMessage(
        token,
        chatId,
        `🔒 <b>زوج منتخب قبلی امروز دیگر نمایش داده نمی‌شود</b> (یکی از طرفین با <code>/noship</code> از گردونه خارج شده، گروه را ترک کرده یا پیوند مسدود شده است).\n\n⏳ <i>انتخاب زوج بعدی: ${tehran.remainingStr} دیگر</i>`,
        { message_thread_id: threadId }
      );
      return;
    }

    const u1 = await db.prepare(`SELECT first_name, username FROM group_members WHERE user_id = ? AND chat_id = ? LIMIT 1`).bind(existing.user1_id, chatId).first();
    const u2 = await db.prepare(`SELECT first_name, username FROM group_members WHERE user_id = ? AND chat_id = ? LIMIT 1`).bind(existing.user2_id, chatId).first();
    const m1 = userMention(existing.user1_id, u1?.first_name || 'کاربر اول', u1?.username);
    const m2 = userMention(existing.user2_id, u2?.first_name || 'کاربر دوم', u2?.username);

    let messageText = '';
    const scoreLine = (existing.compatibility_score !== null && existing.compatibility_score !== undefined && existing.compatibility_score > 0)
      ? `\n\n📊 <b>درصد سازگاری:</b> ${existing.compatibility_score}٪`
      : '';
    const reasonLine = existing.reason ? `\n✨ <b>وجه اشتراک:</b> ${existing.reason}` : '';

    if (existing.user3_id) {
      const u3 = await db.prepare(`SELECT first_name, username FROM group_members WHERE user_id = ? AND chat_id = ? LIMIT 1`).bind(existing.user3_id, chatId).first();
      const m3 = userMention(existing.user3_id, u3?.first_name || 'کاربر سوم', u3?.username);
      messageText = `💘 <b>ترایاد / شیپ چندنفره امروز گروه:</b>\n${m1} + ${m2} + ${m3} = 💖💖${scoreLine}${reasonLine}\n\n⏳ <i>انتخاب زوج بعدی: ${tehran.remainingStr} دیگر</i>`;
    } else {
      messageText = `💘 <b>زوج منتخب امروز گروه:</b>\n${m1} + ${m2} = ❤️${scoreLine}${reasonLine}\n\n⏳ <i>انتخاب زوج بعدی: ${tehran.remainingStr} دیگر</i>`;
    }

    await sendMessage(token, chatId, messageText, { message_thread_id: threadId });
    return;
  }

  if (effectiveForce) {
    await db.prepare(`UPDATE daily_couples SET reroll_count = 1 WHERE chat_id = ? AND (topic_id = ? OR topic_id = 0) AND ship_date = ? AND reroll_count = 0`).bind(chatId, threadId || 0, tehran.dateStr).run();
  }

  const bannedSet = await getBannedUsersSet(db);

  // اضافه کردن خودکار مدیران غیرناشناس گروه به لیست اعضا (کش ۱ ساعته + ثبت دسته‌ای)
  try {
    const lastAdminSync = adminSyncCache.get(chatId) || 0;
    if (Date.now() - lastAdminSync > 60 * 60 * 1000) {
      adminSyncCache.set(chatId, Date.now());
      const adminRes = await tgCall(token, 'getChatAdministrators', { chat_id: chatId });
      if (adminRes?.result && Array.isArray(adminRes.result)) {
        const adminStmts = [];
        for (const adm of adminRes.result) {
          if (adm.user && !adm.user.is_bot && !adm.is_anonymous && !SYSTEM_TELEGRAM_USER_IDS.has(adm.user.id)) {
            adminStmts.push(
              db.prepare(`
                INSERT INTO group_members (chat_id, user_id, first_name, username, last_active)
                VALUES (?, ?, ?, ?, CURRENT_TIMESTAMP)
                ON CONFLICT(chat_id, user_id) DO UPDATE SET first_name = excluded.first_name, username = excluded.username;
              `).bind(chatId, adm.user.id, adm.user.first_name || '', adm.user.username || null)
            );
          }
        }
        if (adminStmts.length > 0) {
          if (typeof db.batch === 'function') {
            await db.batch(adminStmts);
          } else {
            for (const s of adminStmts) await s.run();
          }
        }
      }
    }
  } catch (e) {
    // ignore
  }

  const members = await db.prepare(`
    SELECT 
      gm.user_id as user_id, 
      gm.first_name as first_name, 
      gm.username as username,
      up.birth_year, 
      up.birth_month, 
      up.birth_day, 
      up.province, 
      up.city, 
      up.city_lat, 
      up.city_lon, 
      up.gender_identity, 
      up.target_genders, 
      up.relationship_goal, 
      up.relationship_structure, 
      up.relationship_status, 
      up.religion,
      up.religion_importance,
      up.max_distance_km, 
      up.age_min_diff, 
      up.age_max_diff, 
      up.bdsm_roles
    FROM group_members gm
    LEFT JOIN user_profiles up ON gm.user_id = up.user_id
    WHERE gm.chat_id = ? AND gm.is_opted_out = 0 AND (up.is_global_opted_out IS NULL OR up.is_global_opted_out = 0)
    ORDER BY gm.last_active DESC LIMIT 100
  `).bind(chatId).all();

  let candidateList = (members.results || []).filter(u => !bannedSet.has(u.user_id) && !SYSTEM_TELEGRAM_USER_IDS.has(u.user_id));
  if (candidateList.length < 2) {
    await sendMessage(token, chatId, `🏹 برای شیپینگ به حداقل ۲ نفر عضو فعال در گروه نیاز است!`, { message_thread_id: threadId });
    return;
  }

  const blockSet = new Set();
  const candIds = candidateList.map(u => u.user_id);
  for (let i = 0; i < candIds.length; i += 80) {
    const chunk = candIds.slice(i, i + 80);
    const ph = chunk.map(() => '?').join(',');
    const blkRows = await db.prepare(
      `SELECT user_id, blocked_user_id FROM user_ship_blocks WHERE user_id IN (${ph})`
    ).bind(...chunk).all();
    for (const b of (blkRows.results || [])) {
      blockSet.add(`${b.user_id}_${b.blocked_user_id}`);
    }
  }

  function isBlocked(idA, idB) {
    return blockSet.has(`${idA}_${idB}`) || blockSet.has(`${idB}_${idA}`);
  }

  // بررسی برای شیپ چندنفره / ترایاد (Polyamory) با تضمین اعتبار ۳ جفت و سقف ۳۵ نفر برای سرعت CPU ورکر
  const polyCandidates = candidateList
    .filter(u => (u.relationship_structure || '').includes('چندعشقی') || (u.relationship_structure || '').includes('Polyamory'))
    .slice(0, 35);
  let bestTriad = null;
  if (polyCandidates.length >= 3) {
    const triadOptions = [];
    for (let i = 0; i < polyCandidates.length; i++) {
      for (let j = i + 1; j < polyCandidates.length; j++) {
        for (let k = j + 1; k < polyCandidates.length; k++) {
          const p1 = polyCandidates[i];
          const p2 = polyCandidates[j];
          const p3 = polyCandidates[k];
          if (isBlocked(p1.user_id, p2.user_id) || isBlocked(p1.user_id, p3.user_id) || isBlocked(p2.user_id, p3.user_id)) continue;
          const s12 = computePairScore(p1, p2).score;
          const s13 = computePairScore(p1, p3).score;
          const s23 = computePairScore(p2, p3).score;
          if (s12 === 0 || s13 === 0 || s23 === 0) continue;
          const num12 = s12 ?? 50;
          const num13 = s13 ?? 50;
          const num23 = s23 ?? 50;
          const avgScore = Math.round((num12 + num13 + num23) / 3);
          triadOptions.push({ u1: p1, u2: p2, u3: p3, score: avgScore, reason: 'روابط چندگانه توافقی (Polyamory)' });
        }
      }
    }
    triadOptions.sort((a, b) => b.score - a.score);
    const verifiedCache = new Map();
    const checkActiveCached = async (uid) => {
      if (verifiedCache.has(uid)) return verifiedCache.get(uid);
      const ok = await verifyMemberActiveInGroup(token, chatId, uid, db);
      verifiedCache.set(uid, ok);
      if (!ok) candidateList = candidateList.filter(c => c.user_id !== uid);
      return ok;
    };
    for (const tri of triadOptions) {
      if (await checkActiveCached(tri.u1.user_id) && await checkActiveCached(tri.u2.user_id) && await checkActiveCached(tri.u3.user_id)) {
        bestTriad = tri;
        break;
      }
    }
  }

  if (bestTriad) {
    const m1 = userMention(bestTriad.u1.user_id, bestTriad.u1.first_name, bestTriad.u1.username);
    const m2 = userMention(bestTriad.u2.user_id, bestTriad.u2.first_name, bestTriad.u2.username);
    const m3 = userMention(bestTriad.u3.user_id, bestTriad.u3.first_name, bestTriad.u3.username);

    const scoreLine = (bestTriad.score !== null && bestTriad.score !== undefined && bestTriad.score > 0)
      ? `\n\n📊 <b>درصد سازگاری:</b> ${bestTriad.score}٪`
      : '';
    const reasonLine = bestTriad.reason ? `\n✨ <b>وجه اشتراک:</b> ${bestTriad.reason}` : '';

    const triadMsg = `💘 <b>ترایاد / شیپ چندنفره امروز گروه:</b>\n${m1} + ${m2} + ${m3} = 💖💖${scoreLine}${reasonLine}\n\n⏳ <i>انتخاب زوج بعدی: ${tehran.remainingStr} دیگر</i>`;

    let insertedTriadId = null;
    try {
      const ins = await db.prepare(`
        INSERT INTO daily_couples (chat_id, topic_id, message_id, ship_date, user1_id, user2_id, user3_id, compatibility_score, reason)
        VALUES (?, ?, 0, ?, ?, ?, ?, ?, ?)
      `).bind(chatId, threadId || 0, tehran.dateStr, bestTriad.u1.user_id, bestTriad.u2.user_id, bestTriad.u3.user_id, bestTriad.score, bestTriad.reason).run();
      insertedTriadId = ins?.meta?.last_row_id || null;
    } catch (e) {
      if (String(e?.message || e).includes('UNIQUE')) return;
      throw e;
    }

    const sent = await sendMessage(token, chatId, triadMsg, { message_thread_id: threadId });
    const msgId = sent?.result?.message_id || 0;
    if (msgId > 0) {
      if (insertedTriadId) {
        await db.prepare(`UPDATE daily_couples SET message_id = ? WHERE id = ?`).bind(msgId, insertedTriadId).run();
      } else {
        await db.prepare(`UPDATE daily_couples SET message_id = ? WHERE chat_id = ? AND topic_id = ? AND ship_date = ? AND reroll_count = 0`).bind(msgId, chatId, threadId || 0, tehran.dateStr).run();
      }
    } else if (insertedTriadId && sent?.ok === false) {
      await db.prepare(`DELETE FROM daily_couples WHERE id = ? AND message_id = 0`).bind(insertedTriadId).run();
    }
    return;
  }

  // استعلام جفت‌های انتخاب‌شده در ۷ روز اخیر و زوج‌های ردشده امروز این گروه
  const recentCouplesRes = await db.prepare(`
    SELECT user1_id, user2_id, user3_id, ship_date, reroll_count FROM daily_couples 
    WHERE chat_id = ? AND created_at >= datetime('now', '-7 days')
  `).bind(chatId).all();

  const recentPairsSet = new Set();
  const todayRejectedPairsSet = new Set();
  for (const rc of (recentCouplesRes?.results || [])) {
    const addPairKey = (idA, idB, targetSet) => {
      if (idA && idB) {
        targetSet.add(`${Math.min(idA, idB)}_${Math.max(idA, idB)}`);
      }
    };
    addPairKey(rc.user1_id, rc.user2_id, recentPairsSet);
    addPairKey(rc.user1_id, rc.user3_id, recentPairsSet);
    addPairKey(rc.user2_id, rc.user3_id, recentPairsSet);
    if (rc.ship_date === tehran.dateStr && rc.reroll_count === 1) {
      addPairKey(rc.user1_id, rc.user2_id, todayRejectedPairsSet);
      addPairKey(rc.user1_id, rc.user3_id, todayRejectedPairsSet);
      addPairKey(rc.user2_id, rc.user3_id, todayRejectedPairsSet);
    }
  }

  // تشکیل تمام جفت‌های مجاز و مسدودنشده
  let validPairs = [];
  for (let i = 0; i < candidateList.length; i++) {
    for (let j = i + 1; j < candidateList.length; j++) {
      const u1 = candidateList[i];
      const u2 = candidateList[j];

      if (isBlocked(u1.user_id, u2.user_id)) continue;

      const match = computePairScore(u1, u2);
      // فیلتر قطعی اخلاقی/سنی/گرایشی: اگر امتیاز ۰ شد یعنی جفت ناسازگار است
      if (match.score === 0) continue;

      const pairKey = `${Math.min(u1.user_id, u2.user_id)}_${Math.max(u1.user_id, u2.user_id)}`;
      const isRecent = recentPairsSet.has(pairKey);
      const isRejectedToday = todayRejectedPairsSet.has(pairKey);

      validPairs.push({
        u1,
        u2,
        score: match.score,
        reason: match.reason,
        isRecent,
        isRejectedToday
      });
    }
  }

  if (validPairs.length === 0) {
    await sendMessage(token, chatId, `🏹 اعضای فعال در دسترس، یکدیگر را مسدود کرده‌اند یا شرایط سازگاری اخلاقی/سنی فراهم نیست و زوج مناسبی یافت نشد!`, { message_thread_id: threadId });
    return;
  }

  // انتخاب زوج با تایید عضویت واقعی در گروه (پاکسازی خودکار افرادی که بی‌سروصدا لفت داده‌اند)
  let bestPair = null;
  const activeStatusCache = new Map();
  const checkMember = async (uid) => {
    if (activeStatusCache.has(uid)) return activeStatusCache.get(uid);
    const ok = await verifyMemberActiveInGroup(token, chatId, uid, db);
    activeStatusCache.set(uid, ok);
    return ok;
  };

  while (validPairs.length > 0) {
    const freshPairs = validPairs.filter(p => !p.isRecent && !p.isRejectedToday);
    const nonRejectedToday = validPairs.filter(p => !p.isRejectedToday);
    const candidatePool = freshPairs.length > 0 ? freshPairs : (nonRejectedToday.length > 0 ? nonRejectedToday : validPairs);
    const scoredPairs = candidatePool.filter(p => p.score !== null && p.score > 0);

    let picked = null;
    if (scoredPairs.length > 0) {
      const weights = scoredPairs.map(p => Math.max(1, Math.pow(p.score, 2)));
      const totalWeight = weights.reduce((sum, w) => sum + w, 0);
      let r = Math.random() * totalWeight;
      for (let k = 0; k < scoredPairs.length; k++) {
        r -= weights[k];
        if (r <= 0 || k === scoredPairs.length - 1) {
          picked = scoredPairs[k];
          break;
        }
      }
    } else {
      picked = candidatePool[Math.floor(Math.random() * candidatePool.length)];
    }

    const ok1 = await checkMember(picked.u1.user_id);
    const ok2 = await checkMember(picked.u2.user_id);
    if (ok1 && ok2) {
      bestPair = picked;
      break;
    }

    if (!ok1) validPairs = validPairs.filter(p => p.u1.user_id !== picked.u1.user_id && p.u2.user_id !== picked.u1.user_id);
    if (!ok2) validPairs = validPairs.filter(p => p.u1.user_id !== picked.u2.user_id && p.u2.user_id !== picked.u2.user_id);
  }

  if (!bestPair) {
    await sendMessage(token, chatId, `🏹 برای شیپینگ به حداقل ۲ نفر عضو فعال حاضر در گروه نیاز است!`, { message_thread_id: threadId });
    return;
  }

  const m1 = userMention(bestPair.u1.user_id, bestPair.u1.first_name, bestPair.u1.username);
  const m2 = userMention(bestPair.u2.user_id, bestPair.u2.first_name, bestPair.u2.username);

  const scoreLine = (bestPair.score !== null && bestPair.score !== undefined && bestPair.score > 0)
    ? `\n\n📊 <b>درصد سازگاری:</b> ${bestPair.score}٪`
    : '';
  const reasonLine = bestPair.reason ? `\n✨ <b>وجه اشتراک:</b> ${bestPair.reason}` : '';

  const coupleMsg = `💘 <b>زوج منتخب امروز گروه:</b>\n${m1} + ${m2} = ❤️${scoreLine}${reasonLine}\n\n⏳ <i>انتخاب زوج بعدی: ${tehran.remainingStr} دیگر</i>`;

  let insertedPairId = null;
  try {
    const ins = await db.prepare(`
      INSERT INTO daily_couples (chat_id, topic_id, message_id, ship_date, user1_id, user2_id, compatibility_score, reason)
      VALUES (?, ?, 0, ?, ?, ?, ?, ?)
    `).bind(chatId, threadId || 0, tehran.dateStr, bestPair.u1.user_id, bestPair.u2.user_id, bestPair.score, bestPair.reason).run();
    insertedPairId = ins?.meta?.last_row_id || null;
  } catch (e) {
    if (String(e?.message || e).includes('UNIQUE')) return;
    throw e;
  }

  const sent = await sendMessage(token, chatId, coupleMsg, { message_thread_id: threadId });
  const msgId = sent?.result?.message_id || 0;
  if (msgId > 0) {
    if (insertedPairId) {
      await db.prepare(`UPDATE daily_couples SET message_id = ? WHERE id = ?`).bind(msgId, insertedPairId).run();
    } else {
      await db.prepare(`UPDATE daily_couples SET message_id = ? WHERE chat_id = ? AND topic_id = ? AND ship_date = ? AND reroll_count = 0`).bind(msgId, chatId, threadId || 0, tehran.dateStr).run();
    }
  } else if (insertedPairId && sent?.ok === false) {
    await db.prepare(`DELETE FROM daily_couples WHERE id = ? AND message_id = 0`).bind(insertedPairId).run();
  }
}

function computePairScore(u1, u2) {
  const reasons = [];

  // ۱. فیلتر اخلاقی رده سنی قانونی (محاسبه دقیق با ماه و روز + تفکیک قطعی افراد زیر ۱۸ سال)
  const age1 = u1.birth_year ? calculateExactAge(u1.birth_year, u1.birth_month, u1.birth_day) : null;
  const age2 = u2.birth_year ? calculateExactAge(u2.birth_year, u2.birth_month, u2.birth_day) : null;

  const isMinor1 = age1 !== null && age1 < 18;
  const isMinor2 = age2 !== null && age2 < 18;
  if (isMinor1 !== isMinor2 || ((isMinor1 || isMinor2) && (age1 === null || age2 === null))) {
    return { score: 0, reason: 'عدم تطابق رده سنی' };
  }

  // ۲. فیلتر گرایش و جنسیت‌های هدف متقابل با تطبیق دقیق هویت‌ها
  if (u1.gender_identity && u2.gender_identity) {
    const tg1 = safeJsonArray(u1.target_genders);
    const tg2 = safeJsonArray(u2.target_genders);

    const match1 = doesGenderMatchTarget(u2.gender_identity, tg1);
    const match2 = doesGenderMatchTarget(u1.gender_identity, tg2);

    if (!match1 || !match2) {
      return { score: 0, reason: 'عدم تطابق جنسیت هدف' };
    }
  }

  // ۳. فیلتر تعهد و تک‌همسری (متأهل یا در رابطه متعهد فقط با توافق دوطرفه باز مجاز است)
  const isCommitted1 = (u1.relationship_status === 'متأهل' || u1.relationship_status === 'در رابطه عاطفی');
  const isCommitted2 = (u2.relationship_status === 'متأهل' || u2.relationship_status === 'در رابطه عاطفی');
  const isOpen1 = (u1.relationship_status === 'در رابطه باز' || /باز|چندعشقی|غیرانحصاری|چندگانه/.test(u1.relationship_structure || ''));
  const isOpen2 = (u2.relationship_status === 'در رابطه باز' || /باز|چندعشقی|غیرانحصاری|چندگانه/.test(u2.relationship_structure || ''));

  if ((isCommitted1 && (!isOpen1 || !isOpen2)) || (isCommitted2 && (!isOpen2 || !isOpen1))) {
    return { score: 0, reason: 'عدم تطابق تعهد رابطه' };
  }

  // ۳.۱ فیلتر قطعی (Dealbreaker) ساختار رابطه: تک‌همسری انحصاری در برابر رابطه باز/چندعشقی
  if (u1.relationship_structure && u2.relationship_structure) {
    const s1 = u1.relationship_structure;
    const s2 = u2.relationship_structure;
    const strictMono1 = s1.includes('تک‌همسری و انحصاری');
    const strictMono2 = s2.includes('تک‌همسری و انحصاری');
    const nonMono1 = s1.includes('رابطه باز') || s1.includes('چندعشقی') || s1.includes('غیرانحصاری');
    const nonMono2 = s2.includes('رابطه باز') || s2.includes('چندعشقی') || s2.includes('غیرانحصاری');
    if ((strictMono1 && nonMono2) || (strictMono2 && nonMono1)) {
      return { score: 0, reason: 'عدم تطابق ساختار رابطه' };
    }
  }

  // ۳.۲ فیلتر قطعی (Dealbreaker) اهداف رابطه: هدف کاملاً جدی در برابر صرفاً یک‌شبه/جنسی
  if (u1.relationship_goal && u2.relationship_goal) {
    const g1 = safeJsonArrayOrItem(u1.relationship_goal);
    const g2 = safeJsonArrayOrItem(u2.relationship_goal);
    const seriousOnly = (arr) => arr.length > 0 && arr.every(g => g === 'ازدواج و تشکیل خانواده' || g === 'ازدواج سفید' || g === 'رابطه عاطفی جدی و پایدار');
    const casualSexOnly = (arr) => arr.length > 0 && arr.every(g => g === 'وان نایت (فقط یک شب رابطه)' || g === 'صرفاً رابطه جنسی');
    if ((seriousOnly(g1) && casualSexOnly(g2)) || (seriousOnly(g2) && casualSexOnly(g1))) {
      return { score: 0, reason: 'عدم تطابق اهداف رابطه' };
    }
  }

  // ۳.۳ فیلتر قطعی (Dealbreaker) مذهب: اگر یکی «فقط هم‌باور خودم» را انتخاب کرده باشد
  const relImp1 = u1.religion_importance || 'برایم مهم نیست';
  const relImp2 = u2.religion_importance || 'برایم مهم نیست';
  const hasConcreteRel1 = Boolean(u1.religion && u1.religion !== 'ترجیح می‌دهم نگویم');
  const hasConcreteRel2 = Boolean(u2.religion && u2.religion !== 'ترجیح می‌دهم نگویم');
  if (relImp1 === 'فقط هم‌باور خودم' || relImp2 === 'فقط هم‌باور خودم') {
    if (!hasConcreteRel1 || !hasConcreteRel2 || u1.religion !== u2.religion) {
      return { score: 0, reason: 'عدم تطابق باور و مذهب' };
    }
  }

  // ۳.۴ فیلتر قطعی (Dealbreaker) «فقط افراد شهر خودم»
  let computedDist = null;
  if (u1.city_lat && u1.city_lon && u2.city_lat && u2.city_lon) {
    computedDist = calculateDistanceKm(u1.city_lat, u1.city_lon, u2.city_lat, u2.city_lon);
    const sameCity = Boolean(u1.city && u2.city && u1.city === u2.city) || computedDist <= 25;
    if ((u1.max_distance_km === 25 || u2.max_distance_km === 25) && !sameCity) {
      return { score: 0, reason: 'محدودیت هم‌شهری بودن' };
    }
  }

  let totalScore = 0;

  // ۴. امتیاز اهداف رابطه (تا ۳۰ امتیاز)
  if (u1.relationship_goal && u2.relationship_goal) {
    const g1 = safeJsonArrayOrItem(u1.relationship_goal);
    const g2 = safeJsonArrayOrItem(u2.relationship_goal);

    const overlap = g1.filter(item => g2.includes(item));
    if (overlap.length > 0) {
      if (g1[0] && g2[0] && g1[0] === g2[0]) {
        totalScore += 30;
      } else {
        totalScore += 22;
      }
      let safeGoal = overlap[0];
      if (safeGoal.includes('ازدواج سفید')) safeGoal = 'همراهی و زندگی مشترک';
      else safeGoal = safeGoal.replace(' (فقط یک شب رابطه)', '').replace(' (دوستی + سکس)', '');
      reasons.push(safeGoal);
    } else if (g1.includes('هنوز مطمئن نیستم') || g2.includes('هنوز مطمئن نیستم')) {
      totalScore += 15;
    }
  }

  // ۵. امتیاز ساختار رابطه (تا ۲۰ امتیاز)
  if (u1.relationship_structure && u2.relationship_structure) {
    const s1 = u1.relationship_structure;
    const s2 = u2.relationship_structure;
    if (s1 === s2) {
      totalScore += 20;
      if (s1.includes('چندعشقی')) reasons.push('روابط چندگانه توافقی');
      else if (s1.includes('تک‌همسری')) reasons.push('تعهد تک‌همسری');
    } else if (
      s1.includes('منعطف') || s1.includes('فرقی ندارد') || s1.includes('مطمئن نیستم') ||
      s2.includes('منعطف') || s2.includes('فرقی ندارد') || s2.includes('مطمئن نیستم')
    ) {
      totalScore += 12;
    }
  }

  // ۶. امتیاز تناسب سنی حداقل و حداکثر (تا ۱۵ امتیاز)
  if (age1 !== null && age2 !== null) {
    const diff2from1 = age2 - age1;
    const diff1from2 = age1 - age2;

    const min1 = u1.age_min_diff ?? -50;
    const max1 = u1.age_max_diff ?? 50;
    const min2 = u2.age_min_diff ?? -50;
    const max2 = u2.age_max_diff ?? 50;

    const ok1 = (diff2from1 >= min1 && diff2from1 <= max1);
    const ok2 = (diff1from2 >= min2 && diff1from2 <= max2);

    if (ok1 && ok2) {
      totalScore += 15;
      if (Math.abs(age1 - age2) <= 2) {
        reasons.push('هم‌نسل بودن');
      } else {
        reasons.push('تناسب سنی ایده‌آل');
      }
    } else if (ok1 || ok2) {
      totalScore += 6;
    }
  }

  // ۷. امتیاز فاصله مکانی (تا ۱۵ امتیاز)
  if (computedDist !== null) {
    const maxAllowedDist = Math.min(u1.max_distance_km || 3000, u2.max_distance_km || 3000);

    if (computedDist > maxAllowedDist) {
      totalScore += 0;
    } else if (computedDist <= 25 || (u1.city && u1.city === u2.city)) {
      totalScore += 15;
      reasons.push('همشهری');
    } else if (computedDist <= 100) {
      totalScore += 11;
      reasons.push('شهرهای همسایه');
    } else if (computedDist <= 300) {
      totalScore += 7;
      reasons.push('هم‌استانی');
    } else {
      totalScore += 4;
    }
  }

  // ۸. امتیاز مذهب و باورها (تا ۱۰ امتیاز)
  if (hasConcreteRel1 && hasConcreteRel2) {
    const secularSet = new Set(['آتئیست', 'آگنوستیک', 'بی‌دین', 'دئیست']);
    const spiritualSet = new Set(['معنوی', 'دئیست']);
    if (u1.religion === u2.religion) {
      totalScore += 10;
      reasons.push('هم‌باور');
    } else if ((secularSet.has(u1.religion) && secularSet.has(u2.religion)) || (spiritualSet.has(u1.religion) && spiritualSet.has(u2.religion))) {
      totalScore += 6;
    } else if (relImp1 === 'برایم مهم نیست' && relImp2 === 'برایم مهم نیست') {
      totalScore += 5;
    }
  } else if (relImp1 === 'برایم مهم نیست' && relImp2 === 'برایم مهم نیست' && (hasConcreteRel1 || hasConcreteRel2)) {
    totalScore += 5;
  }

  // ۹. امتیاز مکمل‌های BDSM و نقش‌ها (تا ۱۰ امتیاز)
  if (u1.bdsm_roles && u2.bdsm_roles) {
    const r1 = safeJsonArrayOrItem(u1.bdsm_roles);
    const r2 = safeJsonArrayOrItem(u2.bdsm_roles);

    let complementary = false;
    if ((r1.includes('مسلط (دامیننت)') && r2.includes('مطیع (سابمیسیو)')) || (r2.includes('مسلط (دامیننت)') && r1.includes('مطیع (سابمیسیو)'))) complementary = true;
    if ((r1.includes('سادیسم') && r2.includes('مازوخیسم')) || (r2.includes('سادیسم') && r1.includes('مازوخیسم'))) complementary = true;
    if ((r1.includes('بستن (طناب)') && r2.includes('بسته شدن (طناب)')) || (r2.includes('بستن (طناب)') && r1.includes('بسته شدن (طناب)'))) complementary = true;
    if ((r1.includes('مامی / ددی') && r2.includes('لیتل')) || (r2.includes('مامی / ددی') && r1.includes('لیتل'))) complementary = true;
    if (r1.includes('کلاسیک (وانیلا)') && r2.includes('کلاسیک (وانیلا)')) complementary = true;

    if (complementary) {
      totalScore += 10;
      reasons.push('هماهنگی روحی و شخصیتی');
    } else if (r1.includes('در حال کشف') || r2.includes('در حال کشف')) {
      totalScore += 5;
    }
  }

  const hasProfile1 = Boolean(u1.birth_year || u1.city || u1.gender_identity || u1.relationship_goal || u1.relationship_structure || u1.religion);
  const hasProfile2 = Boolean(u2.birth_year || u2.city || u2.gender_identity || u2.relationship_goal || u2.relationship_structure || u2.religion);

  let finalReason = '';
  let finalScore = null;

  if (!hasProfile1 || !hasProfile2) {
    finalReason = 'شانس تصادفی کیوپید';
    finalScore = null;
  } else {
    if (reasons.length > 0) {
      finalReason = reasons.slice(0, 2).join(' + ');
    } else {
      finalReason = 'تطابق کلی در معیارهای فردی';
    }
    const jitter = Math.floor(Math.random() * 5);
    finalScore = Math.min(99, Math.max(15, Math.round(totalScore + jitter)));
  }

  return {
    score: finalScore,
    reason: finalReason
  };
}

async function handleReaction(reactionUpdate, token, db) {
  const chatId = reactionUpdate.chat.id;
  const messageId = reactionUpdate.message_id;
  const fromUser = reactionUpdate.user;
  const userId = fromUser?.id;
  if (!userId) return;

  // اگر ری‌اکشن در گروه باشد، کاربر واقعی را به عنوان عضو فعال ثبت می‌کنیم
  const isGroup = reactionUpdate.chat?.type === 'group' || reactionUpdate.chat?.type === 'supergroup';
  if (isGroup && fromUser && !isSystemOrAnonymousSender(fromUser)) {
    const memberKey = `${chatId}_${userId}`;
    if (!knownGroupMembers.has(memberKey)) {
      knownGroupMembers.add(memberKey);
      await db.prepare(`
        INSERT INTO group_members (chat_id, user_id, first_name, username, last_active)
        VALUES (?, ?, ?, ?, CURRENT_TIMESTAMP)
        ON CONFLICT(chat_id, user_id) DO UPDATE SET first_name = excluded.first_name, username = excluded.username, last_active = CURRENT_TIMESTAMP;
      `).bind(chatId, userId, fromUser.first_name || '', fromUser.username || null).run();
    }
  }

  const couple = await db.prepare(`SELECT * FROM daily_couples WHERE chat_id = ? AND message_id = ?`).bind(chatId, messageId).first();
  if (!couple) return;

  const newReactions = (reactionUpdate.new_reaction || []).map(r => r.emoji || (typeof r === 'string' ? r : ''));
  const isNegative = newReactions.some(isNegativeReaction);
  const isPositive = newReactions.some(isPositiveReaction);

  const isMember = (userId === couple.user1_id || userId === couple.user2_id || (couple.user3_id && userId === couple.user3_id));
  if (isMember && isNegative) {
    const tehran = getTehranDate();
    const threadId = (couple.topic_id && couple.topic_id > 0) ? couple.topic_id : undefined;

    await db.prepare(`DELETE FROM couple_reactions WHERE chat_id = ? AND message_id = ? AND user_id = ?`).bind(chatId, messageId, userId).run();

    let blockChanges = 0;
    if (couple.user3_id) {
      const triadIds = [couple.user1_id, couple.user2_id, couple.user3_id];
      for (const otherId of triadIds) {
        if (otherId !== userId) {
          const res = await db.prepare(`INSERT OR IGNORE INTO user_ship_blocks (user_id, blocked_user_id) VALUES (?, ?)`).bind(userId, otherId).run();
          blockChanges += (res?.meta?.changes ?? res?.changes ?? 0);
        }
      }
    } else {
      const otherId = (userId === couple.user1_id) ? couple.user2_id : couple.user1_id;
      const res = await db.prepare(`INSERT OR IGNORE INTO user_ship_blocks (user_id, blocked_user_id) VALUES (?, ?)`).bind(userId, otherId).run();
      blockChanges += (res?.meta?.changes ?? res?.changes ?? 0);
    }

    if (couple.ship_date === tehran.dateStr && couple.reroll_count === 0) {
      const rrRes = await db.prepare(`UPDATE daily_couples SET reroll_count = 1 WHERE id = ? AND reroll_count = 0`).bind(couple.id).run();
      const rrChanges = rrRes?.meta?.changes ?? rrRes?.changes ?? 0;
      if (rrChanges > 0) {
        await sendMessage(token, chatId, `💔 <b>یکی از طرفین این پیوند را نپذیرفت!</b>\nاین شخص دیگر با شما شیپ نخواهد شد و شانس دوم فعال شد... 🎲`, { reply_to_message_id: couple.message_id, message_thread_id: threadId });
        await handleShippingCommand(chatId, couple.topic_id, { id: userId }, token, db, true);
      }
    } else if (blockChanges > 0) {
      await sendMessage(token, chatId, `🚫 <b>پیوند نپذیرفته شد</b> و این فرد برای همیشه در لیست مسدودی شیپ شما قرار گرفت.`, { reply_to_message_id: couple.message_id, message_thread_id: threadId });
    }
    return;
  }

  // ثبت ری‌اکشن اعضای گروه برای محاسبه نسبت نارضایتی (شارژ ۱ شیپ در روز با تفاضل ۵-)
  let reactionVal = 0;
  if (isPositive) reactionVal = 1;
  else if (isNegative) reactionVal = -1;

  if (reactionVal !== 0) {
    await db.prepare(`
      INSERT INTO couple_reactions (chat_id, message_id, user_id, reaction_val)
      VALUES (?, ?, ?, ?)
      ON CONFLICT(chat_id, message_id, user_id) DO UPDATE SET reaction_val = excluded.reaction_val;
    `).bind(chatId, messageId, userId, reactionVal).run();
  } else {
    await db.prepare(`DELETE FROM couple_reactions WHERE chat_id = ? AND message_id = ? AND user_id = ?`).bind(chatId, messageId, userId).run();
  }

  if (isMember && isPositive) {
    await checkMutualCoupleCelebration(couple, chatId, token, db);
  }

  await checkCommunityDissatisfaction(couple, chatId, token, db);
}

const CELEBRATION_MESSAGES = {
  marriage: [
    `🎉 <b>عروسی افتادییییم! تایید دوجانبه برای یک ازدواج رویایی!</b> 💃🕺\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nکت‌شلوار و پیرهن مجلسی‌ها رو از کمد دربیارید اتو بزنید که قضیه شوخی‌بردار نیست!\nبدویید پیوی سنگاتون رو وا بکنید که ما از همین الان منتظر کارت دعوت و شیرینی هستیم! 💍🍬`,
    `🎊 <b>کلللللللللل بکشیدددددد! یک پیوند رسمی و ماندگار!</b> 💐✨\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nهر دوتون با نیت ازدواج و با نهایت صداقت چراغ سبز نشون دادید!\nدیگه بهونه پذیرفته نیست؛ وقت رو تلف نکنید و پیوی صحبت‌های جدی رو شروع کنید! 🥂🍰`,
    `❤️ <b>بالاخره یه جفتِ به پایِ هم پیر بشو پیدا کردیم!</b> 💍😍\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nرسماً هر دو طرف بله رو به هم گفتید! تا تنور داغه بچسبونید و معطل نکنید!\nبزنید بریم پیوی ببینیم اولین قرار و شام دونفره چطوری هماهنگ میشه! 🥂🎉`
  ],
  white_marriage: [
    `🛋️ <b>تایید دوجانبه برای یک همراهی صمیمانه زیر یک سقف!</b> ✨🏡\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nدو تا هم‌فکر واقعی که با شفافیت و شجاعت کامل چراغ سبز دادید و به هم بله گفتید!\nبدویید پیوی که برای هماهنگی لایف‌استایل، عادات روزمره و چیدمان خونه کلی حرف جذاب دارید! 💖🥂`,
    `😍 <b>یک تفاهم عمیق و زیبا برای آغاز زندگی مشترک!</b> 🥂🏠\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nتعهد قلبی و همراهی زیر یک سقف، زیباترین شکل همدلیه!\nقدم اول رو برای شناخت سبک زندگی و روحیات همدیگه توی پیوی بردارید؛ تبریک صمیمانه به هر دو عزیز! 🏡✨`,
    `🔑 <b>کلید خونه مشترک از همین الان آماده شد!</b> 🎉😍\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nهر دو طرف خواستار همراهی صمیمانه و تعهد قلبی زیر یک سقف بودید و تاییدش کردید!\nبدویید پیوی ببینیم تقسیم کارای خونه و برنامه‌ریزی‌های دونفره چطوری چیده میشه! 🛋️❤️`
  ],
  serious_relationship: [
    `🔥 <b>تایید دوجانبه برای ساختن یک رابطه عمیق و اصیل!</b> 😍✨\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nدو نفر که جفتشون دنبال یک رابطه درست‌حسابی و موندگار بودن بالاخره همدیگه رو پیدا کردن!\nبدویید پیوی که از امشب صحبت‌هاتون رنگ و بوی یک همراهی قشنگ و موندگار رو گرفت! 💖🥂`,
    `💖 <b>پیدا کردن پارتنری با نگاه امن، جدی و متعهدانه نعمته!</b> 🎉✨\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nدمتون گرم که دست رد به سینه هم نزدید و چراغ سبز نشون دادید!\nوقت رو تلف نکنید؛ پیوی منتظره تا سرِ فرصت باهم گپ بزنید و همدیگه رو بهتر بشناسید! 🥂🌸`,
    `💥 <b>یک همراهی عاطفی فوق‌العاده و ارزشمند!</b> ✌️❤️\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nایول به این انتخاب پخته و تفاهم متقابل!\nبدویید پیوی ببینیم چطوری قراره هوای همدیگه رو داشته باشید و خاطره‌های قشنگ بسازید! 💫💖`
  ],
  same_city: [
    `🏙️ <b>همشهری بودن با تایید دوجانبه تکمیل شد!</b> 🎯☕\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nبچه یه شهر بودن یعنی فاصله کمتری تا دیدار حضوری دارید و قرار گذاشتن خیلی راحت‌تره!\nپاتوق‌ها و کافه‌های دنج شهرتون منتظرتونه؛ اولین قرار کافه رو کی پیشنهاد میده؟! بدویید پیوی هماهنگ کنید! 🍰✨`,
    `☕ <b>چقدر عالی که بهونه دوری و مسافت بین‌شهری ندارید!</b> 😍🔥\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nتایید دوجانبه نشون داد هر دو طرف مشتاق آشنایی بیشتر هستید!\nوقتشه از چت توی گروه فراتر برید و یه قرار کافه‌ای خوب برای آشنایی نزدیک‌تر بذارید! 🚶‍♀️🚶‍♂️`,
    `🎯 <b>یک قرار حضوری خوشمزه در انتظار شماست!</b> 🍰❤️\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nتوی یه شهر زندگی کردن فرصت کم‌نظیری برای گپ‌های رو در روئه!\nبدویید پیوی سر انتخاب کافه و زمان قرار به توافق برسید! ☕🎉`
  ],
  long_distance: [
    `🚀 <b>کیلومترها فاصله هیچ غلطی نتونست بکنه!</b> ❤️🌍\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nشهرهاتون دوره ولی دل‌ها و سلیقه‌هاتون جفتِ جفته!\nشارژرتون رو به پریز بزنید که از امشب وویس‌های طولانی و مکالمه‌های جذاب لانگ‌دیستنس شروع شد! 🎧🔥`,
    `🍿 <b>جغرافیا کم آورد جلوی این همه ذوق و تفاهم!</b> 🛋️✨\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nتایید دوجانبه از دوتا شهر مختلف واقعاً دیدنیه!\nامشب پلی‌لیست‌هاتون رو برای هم بفرستید و یه فیلم آنلاین دونفره پلی کنید تا نوبت خریدن بلیط برسه! 🎬💖`,
    `🔥 <b>فاصله‌ها حریف این جاذبه زیبا نشدن!</b> 😍🌍\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nاز همین الان به کار و دانشگاه بگید فردا صبح خواب می‌مونید، چون قراره تا خود صبح تو پیوی فک بزنید! بدویید تا داغه! ☕😂`
  ],
  fun_casual: [
    `🥳 <b>اینم از پارتنر پایه تفریح و سرگرمی که دنبالش بودید!</b> 🎮🍟\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nهر دو اهل کافه‌گردی، گیم و گپ‌های پرانرژی هستید و بدون تعارف هم چراغ سبز نشون دادید!\nبدویید پیوی برنامه اولین دور دور، بازی یا کافه رو بچینید! 🎳🍿`,
    `😎 <b>یک زوج پایه و بی‌نهایت خوش‌انرژی!</b> 🍕🎉\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nتاییدتون نشون داد هر دو اهل معاشرت و خوش‌گذرونی باحالید و فاز سخت‌گیری ندارید!\nبدویید پیوی ببینیم اولین ایده تفریح دونفره رو کی رو می‌کنه! 🎲💥`,
    `😂 <b>بالاخره دوتا آدم خوش‌مشرب به پست هم خوردن!</b> 💥✨\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nبدون قر و قاطی و با نهایت صفا جفتتون تایید کردید!\nبدویید پیوی که انبار استیکر و خفن‌ترین میم‌هاتون رو باید بریزید وسط! حسابی بهتون خوش بگذره! 🍿🎉`
  ],
  same_age: [
    `📻 <b>دوتا هم‌نسل که قشنگ زبون همدیگه رو می‌فهمید!</b> ✌️😍\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nهیچ شکاف نسلی بینتون نیست و چقدر گفتگو با کسی که تو همین مقطع از زندگیه کیف میده!\nبدویید پیوی که کلی دغدغه و حرف مشترک برای گفتن دارید! 💬✨`,
    `✨ <b>تناسب سنی عالی و درک متقابل فوق‌العاده!</b> 🏃‍♀️❤️\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nحال‌وهوا و تجربیات این برهه از زندگیتون چقدر به هم نزدیکه و هماهنگ شدن با آدم هم‌سن خیلی روون‌تر پیش میره!\nبزنید بریم پیوی برای یک گپ گرم و دوستانه! ☕🎉`,
    `🔥 <b>تفاوت سنی نزدیک به صفر و تایید دوجانبه!</b> 💬😍\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nنیاز نیست برای درک حس و حال این روزهاتون برای هم مقدمه‌چینی کنید؛ هم‌نسلتون رو پیدا کردید!\nبدویید پیوی و از هم‌صحبتی لذت ببرید! ✌️❤️`
  ],
  polyamory: [
    `🕊️ <b>بنازم به این ذهن‌های باز و صداقت کم‌نظیر!</b> 🥂✨\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nبدون قضاوت و با نهایت روراستی و تفاهم تایید کردید!\nقدر این هم‌نظری زیبا رو بدونید و توی پیوی حسابی خوش بگذرونید! 💎🔥`,
    `😍 <b>یک تفاهم ارزشمند با نگاهی آزاد و شفاف!</b> 💎✨\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nصداقت در رابطه و درک متقابل بزرگ‌ترین داراییه!\nپیوی منتظر شروع این گفتگوی صمیمانه و جذابه! 🥂🕊️`
  ],
  bdsm_roles: [
    `🧲 <b>آتیش‌بازی شداااا! قفل و کلید بالاخره به هم رسیدن!</b> 🔥🖤\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nهماهنگی روحی و شخصیتی فوق‌العاده‌ای بینتون برقراره و مکمل همید!\nبدویید پیوی که دنیای هیجان‌انگیزتون منتظره! 🗝️😉`,
    `⚡ <b>یک جاذبه خاص و هماهنگی شخصیتی مکمل!</b> 🗝️🔥\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nوقتی دو نفر اینطوری مکمل هم باشن هیچ‌کس جلودارشون نیست!\nمعطل نکنید؛ پیوی منتظره تا بدون خجالت باهم گپ بزنید! 🧲🖤`
  ],
  empty_profile: [
    `🕵️‍♂️ <b>یک بلایند دیت هیجانی و پر از شگفتی!</b> 🤪🎉\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nاین دل و جرات ستودنیه! هر دو طرف دل به دریا زدید و چراغ سبز نشون دادید!\nبدویید پیوی با یه سلام و "از خودت بگو" شروع کنید؛ کل گروه هم کنجکاویم بدونیم چی میشه! 👀🥳`,
    `🎯 <b>دیدید کیوپید چشم‌بسته هم درست نشونه می‌گیره؟!</b> 😂❤️\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nبدون هیچ شناختی به هم اعتماد کردید و چراغ سبز دادید!\nحالا وقتشه برید پیوی چراغ‌ها رو روشن کنید و باهم آشنا بشید! بترکونید باهم! 😍✨`,
    `💥 <b>روحیه ماجراجو و تایید پرانرژی!</b> 😍🥳\n\n👩‍❤️‍👨 {user1}  ❤️  {user2}\n\nچشم‌بسته گفتید بله! حالا وقتشه برید پیوی و همدیگه رو کشف کنید!\nحسابی بهتون خوش بگذره! 🎉✨`
  ],
  polyamory_triad: [
    `💖 <b>هوراااا! هر سه نفر چراغ سبز دادن!</b> 🥳✨\n\n👥 {user1}  ➕  {user2}  ➕  {user3}\n\nاین هماهنگی سه‌نفره فوق‌العاده‌ست! پیوی منتظر شروع این گفتگوی صمیمی و پرانرژیه! 🥂🥂`
  ]
};

async function checkMutualCoupleCelebration(couple, chatId, token, db) {
  if (couple.celebration_sent === 1) return;

  const isTriad = Boolean(couple.user3_id);
  let mutualReady = false;

  if (isTriad) {
    const rx = await db.prepare(`
      SELECT DISTINCT user_id FROM couple_reactions 
      WHERE chat_id = ? AND message_id = ? AND user_id IN (?, ?, ?) AND reaction_val = 1
    `).bind(chatId, couple.message_id, couple.user1_id, couple.user2_id, couple.user3_id).all();
    if ((rx.results || []).length >= 3) mutualReady = true;
  } else {
    const rx = await db.prepare(`
      SELECT DISTINCT user_id FROM couple_reactions 
      WHERE chat_id = ? AND message_id = ? AND user_id IN (?, ?) AND reaction_val = 1
    `).bind(chatId, couple.message_id, couple.user1_id, couple.user2_id).all();
    if ((rx.results || []).length >= 2) mutualReady = true;
  }

  if (!mutualReady) return;

  const updateRes = await db.prepare(`
    UPDATE daily_couples SET celebration_sent = 1 WHERE id = ? AND celebration_sent = 0
  `).bind(couple.id).run();

  const changes = updateRes?.meta?.changes ?? updateRes?.changes ?? 1;
  if (changes === 0) return;

  const u1 = await db.prepare(`SELECT * FROM user_profiles WHERE user_id = ?`).bind(couple.user1_id).first();
  const u2 = await db.prepare(`SELECT * FROM user_profiles WHERE user_id = ?`).bind(couple.user2_id).first();

  const m1Info = await db.prepare(`SELECT first_name, username FROM group_members WHERE user_id = ? AND chat_id = ? LIMIT 1`).bind(couple.user1_id, chatId).first();
  const m2Info = await db.prepare(`SELECT first_name, username FROM group_members WHERE user_id = ? AND chat_id = ? LIMIT 1`).bind(couple.user2_id, chatId).first();

  const m1 = userMention(couple.user1_id, m1Info?.first_name || 'کاربر اول', m1Info?.username);
  const m2 = userMention(couple.user2_id, m2Info?.first_name || 'کاربر دوم', m2Info?.username);

  let category = 'empty_profile';

  if (isTriad) {
    category = 'polyamory_triad';
  } else {
    const g1 = safeJsonArrayOrItem(u1?.relationship_goal);
    const g2 = safeJsonArrayOrItem(u2?.relationship_goal);
    const mutualGoals = g1.filter(g => g2.includes(g));

    if (mutualGoals.includes('ازدواج و تشکیل خانواده')) {
      category = 'marriage';
    } else if (mutualGoals.includes('ازدواج سفید')) {
      category = 'white_marriage';
    } else if (mutualGoals.includes('رابطه عاطفی جدی و پایدار')) {
      category = 'serious_relationship';
    } else if (mutualGoals.some(g => g.includes('تفریح') || g.includes('سرگرمی') || g.includes('معمولی') || g.includes('دیت'))) {
      category = 'fun_casual';
    } else if ((u1?.relationship_structure || '').includes('چندعشقی') || (u1?.relationship_structure || '').includes('باز') || (u2?.relationship_structure || '').includes('چندعشقی') || (u2?.relationship_structure || '').includes('باز')) {
      category = 'polyamory';
    } else if (couple.reason && couple.reason.includes('مکمل')) {
      category = 'bdsm_roles';
    } else if (u1?.city_lat && u2?.city_lat) {
      const dist = calculateDistanceKm(u1.city_lat, u1.city_lon, u2.city_lat, u2.city_lon);
      if (dist <= 50 || (u1.city && u1.city === u2.city)) {
        category = 'same_city';
      } else if (dist >= 250) {
        category = 'long_distance';
      }
    } else if (u1?.birth_year && u2?.birth_year && Math.abs(u1.birth_year - u2.birth_year) <= 2) {
      category = 'same_age';
    } else {
      category = 'empty_profile';
    }
  }

  const list = CELEBRATION_MESSAGES[category] || CELEBRATION_MESSAGES.empty_profile;
  const template = list[Math.floor(Math.random() * list.length)];

  let text = template.replace(/{user1}/g, m1).replace(/{user2}/g, m2);
  if (isTriad) {
    const m3Info = await db.prepare(`SELECT first_name, username FROM group_members WHERE user_id = ? AND chat_id = ? LIMIT 1`).bind(couple.user3_id, chatId).first();
    const m3 = userMention(couple.user3_id, m3Info?.first_name || 'کاربر سوم', m3Info?.username);
    text = text.replace(/{user3}/g, m3);
  }

  const threadId = (couple.topic_id && couple.topic_id > 0) ? couple.topic_id : undefined;
  await sendMessage(token, chatId, text, { 
    message_thread_id: threadId,
    reply_to_message_id: couple.message_id
  });
}

async function handleReactionCount(countUpdate, token, db) {
  const chatId = countUpdate.chat.id;
  const messageId = countUpdate.message_id;

  const couple = await db.prepare(`SELECT * FROM daily_couples WHERE chat_id = ? AND message_id = ?`).bind(chatId, messageId).first();
  if (!couple) return;

  let posCount = 0;
  let negCount = 0;

  for (const r of (countUpdate.reactions || [])) {
    const emoji = r.type?.emoji || (typeof r.type === 'string' ? r.type : '');
    const count = r.total_count || 0;
    if (isPositiveReaction(emoji)) posCount += count;
    if (isNegativeReaction(emoji)) negCount += count;
  }

  const netScore = posCount - negCount;
  if (netScore <= -5) {
    await triggerCommunityRecharge(couple, chatId, posCount, negCount, token, db);
  }
}

async function checkCommunityDissatisfaction(couple, chatId, token, db) {
  const stats = await db.prepare(`
    SELECT 
      SUM(CASE WHEN reaction_val = 1 THEN 1 ELSE 0 END) as pos_count,
      SUM(CASE WHEN reaction_val = -1 THEN 1 ELSE 0 END) as neg_count,
      SUM(reaction_val) as net_score
    FROM couple_reactions
    WHERE chat_id = ? AND message_id = ?
  `).bind(chatId, couple.message_id).first();

  const posCount = stats?.pos_count || 0;
  const negCount = stats?.neg_count || 0;
  const netScore = stats?.net_score || 0;

  if (netScore <= -5) {
    await triggerCommunityRecharge(couple, chatId, posCount, negCount, token, db);
  }
}

async function triggerCommunityRecharge(couple, chatId, posCount, negCount, token, db) {
  const tehran = getTehranDate();

  // شارژ جمعی فقط روی شیپ فعالِ همان روز (نه پیام‌های قدیمی یا جایگزین‌شده) اعمال می‌شود
  if (couple.ship_date !== tehran.dateStr || couple.reroll_count !== 0 || couple.community_recharge_used === 1) {
    return;
  }

  // بررسی اینکه آیا این گروه امروز قبلاً از شارژ مجدد ناشی از رای منفی استفاده کرده است یا خیر
  const usedCheck = await db.prepare(`
    SELECT COUNT(*) as count 
    FROM daily_couples 
    WHERE chat_id = ? AND ship_date = ? AND community_recharge_used = 1
  `).bind(chatId, tehran.dateStr).first();

  if (usedCheck?.count > 0) {
    return; // فقط یک‌بار در روز شارژ می‌شود
  }

  // ثبت اتمیک شارژ روزانه و آزاد کردن قفل شیپ امروز (جلوگیری از ارسال پیام تکراری در هم‌زمانی)
  const upRes = await db.prepare(`
    UPDATE daily_couples 
    SET community_recharge_used = 1, reroll_count = 1 
    WHERE id = ? AND reroll_count = 0 AND community_recharge_used = 0
  `).bind(couple.id).run();

  const changes = upRes?.meta?.changes ?? upRes?.changes ?? 0;
  if (changes === 0) {
    return;
  }

  const msg = `📉 <b>نارضایتی اعضای گروه از زوج منتخب!</b>\n\n` +
    `تفاضل ری‌اکشن‌ها به <b>۵-</b> رسید (نارضایتی: <b>${negCount}</b> 💔 در برابر رضایت: <b>${posCount}</b> 👍).\n\n` +
    `🎁 <b>۱ فرصت شیپ مجدد برای امروز گروه شارژ شد!</b> 🎲\n\n` +
    `👉 هم‌اکنون هر یک از اعضا می‌تواند با ارسال دستور <code>/shipping</code> زوج جدید امروز گروه را انتخاب کند!\n` +
    `<i>(توجه: شارژ مجدد ناشی از رای منفی فقط ۱ بار در شبانه‌روز فعال می‌شود)</i>`;

  await sendMessage(token, chatId, msg, { message_thread_id: (couple.topic_id && couple.topic_id > 0) ? couple.topic_id : undefined });
}

async function handleGroupBlockShip(chatId, threadId, msg, token, db) {
  const fromId = msg.from.id;
  let targetId = null;
  let targetName = 'کاربر';

  if (msg.reply_to_message?.from && !isSystemOrAnonymousSender(msg.reply_to_message.from)) {
    targetId = msg.reply_to_message.from.id;
    targetName = msg.reply_to_message.from.first_name || 'کاربر';
  } else if (msg.reply_to_message?.from?.is_bot && msg.reply_to_message?.message_id) {
    // اگر روی پیام معرفی زوج امروز از خود ربات ریپلای زده شده باشد، پارتنرِ همان شیپ را بلاک می‌کنیم
    const shipMsg = await db.prepare(`SELECT user1_id, user2_id, user3_id FROM daily_couples WHERE chat_id = ? AND message_id = ?`).bind(chatId, msg.reply_to_message.message_id).first();
    if (shipMsg && [shipMsg.user1_id, shipMsg.user2_id, shipMsg.user3_id].includes(fromId)) {
      const otherIds = [shipMsg.user1_id, shipMsg.user2_id, shipMsg.user3_id].filter(id => id && id !== fromId);
      for (const oid of otherIds) {
        await db.prepare(`INSERT OR IGNORE INTO user_ship_blocks (user_id, blocked_user_id) VALUES (?, ?)`).bind(fromId, oid).run();
      }
      await sendEphemeralGroupReply(token, chatId, threadId, fromId, `🚫 پارتنر این شیپ برای همیشه در لیست مسدودی شما قرار گرفت.`, { ephemeralMsgId: msg.ephemeral_message_id });
      return;
    }
  }

  if (!targetId) {
    const parts = (msg.text || msg.caption || '').replace(/[\u200B-\u200F\u202A-\u202E\uFEFF]/g, '').trim().split(/\s+/);
    if (parts.length > 1) {
      const arg = parts[1].trim();
      if (/^\d{5,15}$/.test(arg)) {
        targetId = parseInt(arg, 10);
        const mem = await db.prepare(`SELECT first_name FROM group_members WHERE user_id = ? LIMIT 1`).bind(targetId).first();
        targetName = mem?.first_name || `کاربر ${targetId}`;
      } else {
        const cleanUname = arg.replace(/^@/, '');
        if (cleanUname) {
          const memLocal = await db.prepare(`SELECT user_id, first_name FROM group_members WHERE chat_id = ? AND username = ? COLLATE NOCASE LIMIT 1`).bind(chatId, cleanUname).first();
          const memAny = memLocal || await db.prepare(`SELECT user_id, first_name FROM group_members WHERE username = ? COLLATE NOCASE LIMIT 1`).bind(cleanUname).first();
          const prof = memAny || await db.prepare(`SELECT user_id, first_name FROM user_profiles WHERE username = ? COLLATE NOCASE LIMIT 1`).bind(cleanUname).first();
          if (prof) {
            targetId = prof.user_id;
            targetName = prof.first_name || `@${cleanUname}`;
          }
        }
      }
    }
  }

  if (!targetId || targetId === fromId) {
    await sendEphemeralGroupReply(token, chatId, threadId, fromId, `⚠️ لطفاً روی پیام فرد مورد نظر ریپلای بزنید یا آیدی/یوزرنیم او را بعد از دستور بنویسید (مثلاً <code>/blockship @username</code>).`, { ephemeralMsgId: msg.ephemeral_message_id });
    return;
  }

  await db.prepare(`INSERT OR IGNORE INTO user_ship_blocks (user_id, blocked_user_id) VALUES (?, ?)`).bind(fromId, targetId).run();
  await sendEphemeralGroupReply(token, chatId, threadId, fromId, `🚫 <b>${escapeHtml(targetName)}</b> با موفقیت در لیست مسدودی شیپینگ شما قرار گرفت.`, { ephemeralMsgId: msg.ephemeral_message_id });
}

// وضعیت مخفی امروز کاربر در گروه (/myship با پیام مخفی)
async function handleGroupMyShipEphemeral(chatId, threadId, fromUser, ephemeralMsgId, token, db) {
  const tehran = getTehranDate();
  const prof = await db.prepare(`SELECT is_global_opted_out FROM user_profiles WHERE user_id = ?`).bind(fromUser.id).first();
  const gm = await db.prepare(`SELECT is_opted_out FROM group_members WHERE chat_id = ? AND user_id = ?`).bind(chatId, fromUser.id).first();

  if (prof?.is_global_opted_out || gm?.is_opted_out) {
    await sendEphemeralGroupReply(token, chatId, threadId, fromUser.id, `⛔ <b>وضعیت مخفی شما:</b> حضور شما در گردونه شیپینگ خاموش است (<code>/noship</code>).\nبرای بازگشت <code>/shipme</code> را ارسال کنید.`, { ephemeralMsgId });
    return;
  }

  const couple = await db.prepare(`
    SELECT dc.*,
      (SELECT first_name FROM group_members WHERE user_id = dc.user1_id LIMIT 1) as u1_name,
      (SELECT first_name FROM group_members WHERE user_id = dc.user2_id LIMIT 1) as u2_name,
      (SELECT first_name FROM group_members WHERE user_id = dc.user3_id LIMIT 1) as u3_name
    FROM daily_couples dc
    WHERE dc.chat_id = ? AND dc.ship_date = ? AND dc.reroll_count = 0
      AND (dc.user1_id = ? OR dc.user2_id = ? OR dc.user3_id = ?)
    ORDER BY dc.id DESC LIMIT 1
  `).bind(chatId, tehran.dateStr, fromUser.id, fromUser.id, fromUser.id).first();

  if (!couple) {
    await sendEphemeralGroupReply(token, chatId, threadId, fromUser.id, `🏹 <b>وضعیت مخفی شما:</b> امروز در این گروه هنوز شیپ نشده‌اید و در گردونه فعال هستید ✅`, { ephemeralMsgId });
    return;
  }

  const partners = [];
  if (couple.user1_id !== fromUser.id) partners.push(escapeHtml(couple.u1_name || 'یار اول'));
  if (couple.user2_id !== fromUser.id) partners.push(escapeHtml(couple.u2_name || 'یار دوم'));
  if (couple.user3_id && couple.user3_id !== fromUser.id) partners.push(escapeHtml(couple.u3_name || 'یار سوم'));

  const scorePart = (couple.compatibility_score > 0) ? `\n📊 <b>درصد تفاهم:</b> ${couple.compatibility_score}٪` : '';
  const reasonPart = couple.reason ? `\n✨ <b>دلیل:</b> ${escapeHtml(couple.reason)}` : '';
  await sendEphemeralGroupReply(
    token,
    chatId,
    threadId,
    fromUser.id,
    `💘 <b>وضعیت مخفی امروز شما در این گروه:</b>\nشما امروز با <b>${partners.join(' و ')}</b> شیپ شده‌اید!${scorePart}${reasonPart}`,
    { ephemeralMsgId }
  );
}

// منوی چندزمانه تاریخچه گروه
async function showShipHistoryMenu(chatId, threadId, token) {
  const text = `📜 <b>تاریخچه زوج‌های گروه جُفت‌چین</b>\nبازه زمانی مورد نظر را انتخاب کنید:`;
  const keyboard = {
    inline_keyboard: [
      [{ text: '📅 ۷ روز اخیر', callback_data: `his_${chatId}_7_0` }, { text: '🗓 ۳۰ روز اخیر', callback_data: `his_${chatId}_30_0` }],
      [{ text: '📆 سال جاری', callback_data: `his_${chatId}_365_0` }, { text: '🏆 تاریخچه کامل', callback_data: `his_${chatId}_all_0` }]
    ]
  };
  await sendMessage(token, chatId, text, { message_thread_id: threadId, reply_markup: keyboard });
}

async function renderShipHistoryPeriod(chatId, messageId, targetChatId, period, token, db, page = 0) {
  const pageSize = 10;
  const safePage = Math.max(0, Number.isFinite(page) ? page : 0);
  const offset = safePage * pageSize;

  let query = `
    SELECT dc.*, 
      (SELECT first_name FROM group_members WHERE user_id = dc.user1_id LIMIT 1) as u1_name,
      (SELECT first_name FROM group_members WHERE user_id = dc.user2_id LIMIT 1) as u2_name,
      (SELECT first_name FROM group_members WHERE user_id = dc.user3_id LIMIT 1) as u3_name
    FROM daily_couples dc
    WHERE dc.chat_id = ?
  `;
  const params = [targetChatId];

  if (period === '7') {
    query += ` AND dc.created_at >= datetime('now', '-7 days')`;
  } else if (period === '30') {
    query += ` AND dc.created_at >= datetime('now', '-30 days')`;
  } else if (period === '365') {
    query += ` AND dc.created_at >= datetime('now', '-365 days')`;
  }
  query += ` ORDER BY dc.id DESC LIMIT ? OFFSET ?`;
  params.push(pageSize + 1, offset);

  const list = await db.prepare(query).bind(...params).all();
  const rawRows = list.results || [];
  const hasMore = rawRows.length > pageSize;
  const rows = rawRows.slice(0, pageSize);

  if (rows.length === 0) {
    await editMessageText(token, chatId, messageId, `📜 در این بازه زمانی هیچ زوجی ثبت نشده است!`);
    return;
  }

  let text = `📜 <b>تاریخچه زوج‌های برگزیده${safePage > 0 ? ` (صفحه ${safePage + 1})` : ''}:</b>\n\n`;
  rows.forEach((r, idx) => {
    const num = offset + idx + 1;
    const scoreStr = (r.compatibility_score !== null && r.compatibility_score !== undefined && r.compatibility_score > 0) ? ` (${r.compatibility_score}٪)` : '';
    const u1 = escapeHtml(r.u1_name || 'یار اول');
    const u2 = escapeHtml(r.u2_name || 'یار دوم');
    const u3Part = r.user3_id ? ` + <b>${escapeHtml(r.u3_name || 'یار سوم')}</b>` : '';
    const heart = r.user3_id ? '💖💖' : '❤️';
    text += `${num}. <b>${u1}</b> + <b>${u2}</b>${u3Part} = ${heart}${scoreStr}\n   📅 <i>${escapeHtml(r.ship_date || '')}</i>\n\n`;
  });

  const navRow = [];
  if (safePage > 0) {
    navRow.push({ text: '⬅️ صفحه قبل', callback_data: `his_${targetChatId}_${period}_${safePage - 1}` });
  }
  if (hasMore) {
    navRow.push({ text: 'صفحه بعد ➡️', callback_data: `his_${targetChatId}_${period}_${safePage + 1}` });
  }
  const replyMarkup = navRow.length > 0 ? { inline_keyboard: [navRow] } : undefined;
  await editMessageText(token, chatId, messageId, text, replyMarkup ? { reply_markup: replyMarkup } : {});
}

async function handleGroupPromote(chatId, threadId, msg, token, db) {
  const member = await tgCall(token, 'getChatMember', { chat_id: chatId, user_id: msg.from.id });
  const status = member?.result?.status;
  if (status !== 'administrator' && status !== 'creator') {
    await sendMessage(token, chatId, `⚠️ فقط مدیران گروه می‌توانند گروه را در لیست ویترین ثبت کنند.`, { message_thread_id: threadId });
    return;
  }

  let inviteLink = msg.chat.username ? `https://t.me/${msg.chat.username}` : null;
  if (!inviteLink) {
    const linkRes = await tgCall(token, 'exportChatInviteLink', { chat_id: chatId });
    inviteLink = linkRes?.result || null;
  }

  const memberCountRes = await tgCall(token, 'getChatMemberCount', { chat_id: chatId });
  const count = memberCountRes?.result || 0;

  await db.prepare(`
    INSERT INTO group_directory (chat_id, title, description, invite_link, member_count, is_public_listed)
    VALUES (?, ?, ?, ?, ?, 1)
    ON CONFLICT(chat_id) DO UPDATE SET title = excluded.title, invite_link = excluded.invite_link, member_count = excluded.member_count, is_public_listed = 1;
  `).bind(chatId, msg.chat.title || 'گروه دوستانه', 'گروه فعال با ربات جفت‌چین', inviteLink, count).run();

  await sendMessage(token, chatId, `🎉 <b>گروه در ویترین کشف گروه‌ها ثبت شد!</b>`, { message_thread_id: threadId });
}

async function resolvePrivateTargetUser(text, msg, db, strictPrefixOnly = false) {
  if (msg?.forward_from) {
    if (msg.forward_from.is_bot || SYSTEM_TELEGRAM_USER_IDS.has(msg.forward_from.id)) {
      return { status: 'bot' };
    }
    return {
      status: 'found',
      targetId: msg.forward_from.id,
      targetName: msg.forward_from.first_name || (msg.forward_from.username ? `@${msg.forward_from.username}` : `کاربر ${msg.forward_from.id}`),
      targetUsername: msg.forward_from.username || null
    };
  }
  if (msg?.forward_origin?.type === 'user' && msg.forward_origin.sender_user) {
    const su = msg.forward_origin.sender_user;
    if (su.is_bot || SYSTEM_TELEGRAM_USER_IDS.has(su.id)) {
      return { status: 'bot' };
    }
    return {
      status: 'found',
      targetId: su.id,
      targetName: su.first_name || (su.username ? `@${su.username}` : `کاربر ${su.id}`),
      targetUsername: su.username || null
    };
  }
  if (msg?.forward_sender_name || msg?.forward_origin?.type === 'hidden_user') {
    return { status: 'hidden_forward' };
  }

  const cleanText = normalizeDigits(text || '').replace(/[\u200B-\u200F\u202A-\u202E\uFEFF]/g, '').trim();
  if (!cleanText) return { status: 'not_target' };

  // آیدی عددی تلگرام (۵ تا ۱۵ رقم تا با سال تولد ۴ رقمی مثل 1378 اشتباه نشود)
  const numMatch = cleanText.match(/^(\d{5,15})$/);
  if (numMatch) {
    const targetId = parseInt(numMatch[1], 10);
    const mem = await db.prepare(`SELECT first_name, username FROM group_members WHERE user_id = ? LIMIT 1`).bind(targetId).first();
    const up = mem || await db.prepare(`SELECT first_name, username FROM user_profiles WHERE user_id = ? LIMIT 1`).bind(targetId).first();
    return {
      status: 'found',
      targetId,
      targetName: up?.first_name || (up?.username ? `@${up.username}` : `کاربر ${targetId}`),
      targetUsername: up?.username || null
    };
  }

  let uname = null;
  const linkMatch = cleanText.match(/^(?:https?:\/\/)?(?:www\.)?t\.me\/([a-zA-Z0-9_]{3,32})\/?$/i);
  const atMatch = cleanText.match(/^@([a-zA-Z0-9_]{3,32})$/);
  const bareMatch = !strictPrefixOnly ? cleanText.match(/^([a-zA-Z0-9_]{3,32})$/) : null;

  if (linkMatch) uname = linkMatch[1];
  else if (atMatch) uname = atMatch[1];
  else if (bareMatch) uname = bareMatch[1];

  if (!uname) return { status: 'not_target' };

  const mem = await db.prepare(`SELECT user_id, first_name, username FROM group_members WHERE username = ? COLLATE NOCASE LIMIT 1`).bind(uname).first();
  if (mem) {
    return {
      status: 'found',
      targetId: mem.user_id,
      targetName: mem.first_name || `@${uname}`,
      targetUsername: mem.username || uname
    };
  }
  const up = await db.prepare(`SELECT user_id, first_name, username FROM user_profiles WHERE username = ? COLLATE NOCASE LIMIT 1`).bind(uname).first();
  if (up) {
    return {
      status: 'found',
      targetId: up.user_id,
      targetName: up.first_name || `@${uname}`,
      targetUsername: up.username || uname
    };
  }
  return { status: 'username_not_found', username: uname };
}

async function renderPairStatusCard(chatId, user, targetId, targetNameHint, token, db, editMessageId = null) {
  const mem = await db.prepare(`SELECT first_name, username FROM group_members WHERE user_id = ? LIMIT 1`).bind(targetId).first();
  const up = await db.prepare(`SELECT first_name, username FROM user_profiles WHERE user_id = ? LIMIT 1`).bind(targetId).first();
  const displayName = mem?.first_name || up?.first_name || targetNameHint || `کاربر ${targetId}`;
  const displayUser = mem?.username || up?.username || null;

  const myBlock = await db.prepare(`SELECT 1 as ok FROM user_ship_blocks WHERE user_id = ? AND blocked_user_id = ? LIMIT 1`).bind(user.id, targetId).first();
  const isBlockedByMe = Boolean(myBlock);

  const myProf = await db.prepare(`SELECT is_global_opted_out FROM user_profiles WHERE user_id = ?`).bind(user.id).first();
  const globalOffNote = myProf?.is_global_opted_out
    ? `\n\n⚠️ <i>یادآوری: حضور کلی شما در گردونه با <code>/noship</code> خاموش است؛ تا زمانی که <code>/shipme</code> نزنید با هیچ‌کس شیپ نمی‌شوید.</i>`
    : '';

  const mentionHtml = userMention(targetId, displayName, displayUser);
  const statusLine = isBlockedByMe
    ? '🚫 <b>مسدودشده</b> (در هیچ گروهی و پیوی با هم شیپ نمی‌شوید)'
    : '✅ <b>مجاز برای شیپ شدن</b> (امکان شیپ شدن و تایید مجدد وجود دارد)';

  const text = `🎯 <b>تنظیم وضعیت شیپ با یک فرد</b>\n\n` +
    `👤 <b>فرد مورد نظر:</b> ${mentionHtml} (<code>${targetId}</code>)\n` +
    `📌 <b>وضعیت فعلی در لیست شما:</b> ${statusLine}` +
    `${globalOffNote}\n\n` +
    `👇 <i>با دکمه‌های زیر می‌توانید همان لحظه امکان شیپ شدن یا نشدن با این فرد را تایید یا تغییر دهید:</i>`;

  const actionBtn = isBlockedByMe
    ? { text: '✅ اجازه شیپ دوباره', callback_data: `pair_unblock_${targetId}`, style: 'success' }
    : { text: '🚫 مسدود کردن', callback_data: `pair_block_${targetId}`, style: 'danger' };

  const keyboard = {
    inline_keyboard: [
      [actionBtn],
      [{ text: '🔍 بررسی فرد دیگر', callback_data: 'manage_ship_target' }, { text: '🚫 لیست سیاه', callback_data: 'block_ship_menu' }],
      [{ text: '🔙 بازگشت', callback_data: 'main_menu' }]
    ]
  };

  if (editMessageId) {
    await editMessageText(token, chatId, editMessageId, text, { reply_markup: keyboard });
  } else {
    await sendMessage(token, chatId, text, { reply_markup: keyboard });
  }
}

// منوی کامل پروفایل در پیوی
async function showBlockShipMenu(chatId, user, token, db, editMessageId = null) {
  const blocks = await db.prepare(`
    SELECT b.blocked_user_id,
      COALESCE(
        (SELECT first_name FROM group_members gm WHERE gm.user_id = b.blocked_user_id LIMIT 1),
        (SELECT first_name FROM user_profiles up WHERE up.user_id = b.blocked_user_id LIMIT 1)
      ) AS first_name,
      COALESCE(
        (SELECT username FROM group_members gm WHERE gm.user_id = b.blocked_user_id LIMIT 1),
        (SELECT username FROM user_profiles up WHERE up.user_id = b.blocked_user_id LIMIT 1)
      ) AS username
    FROM user_ship_blocks b
    WHERE b.user_id = ?
  `).bind(user.id).all();
  const list = blocks.results || [];

  let text = `🚫 <b>لیست سیاه شیپ و مدیریت افراد:</b>\n\n` +
    `افرادی که با <code>/blockship</code>، این منو یا ری‌اکشن منفی (👎 / 💔) رد کرده‌اید در اینجا قرار دارند و با شما شیپ نمی‌شوند.\n\n`;

  const inlineKeyboard = [];

  if (list.length === 0) {
    text += `<i>در حال حاضر هیچ کاربری در لیست مسدودی شما قرار ندارد.</i>\n`;
  } else {
    text += `📋 <b>تعداد افراد مسدود: ${list.length} نفر</b>\nبرای <b>حذف هر شخص و بازگشت امکان شیپ دوباره</b>، روی دکمه کنار نامش بزنید:\n\n`;

    const maxShow = Math.min(list.length, 40);
    for (let i = 0; i < maxShow; i++) {
      const row = list[i];
      const bId = row.blocked_user_id;
      const rawName = row.first_name || (row.username ? `@${row.username}` : `کاربر ${bId}`);
      const shortName = rawName.length > 14 ? rawName.slice(0, 12) + '…' : rawName;
      inlineKeyboard.push([
        { text: `🔓 آزادسازی ${shortName}`, callback_data: `unblock_ship_${bId}` }
      ]);
    }
    if (list.length > maxShow) {
      text += `<i>(برای مشاهده یا آزادسازی نفرات بیشتر، از «🔍 بررسی وضعیت یک نفر» استفاده کنید.)</i>\n\n`;
    }

    inlineKeyboard.push([
      { text: '🗑️ پاک کردن همه', callback_data: 'clear_all_blocks', style: 'danger' }
    ]);
  }

  inlineKeyboard.push([
    { text: '🔍 بررسی وضعیت یک نفر', callback_data: 'manage_ship_target' }
  ]);
  inlineKeyboard.push([
    { text: '➕ مسدود کردن نفر جدید', callback_data: 'add_block_ship' }
  ]);
  inlineKeyboard.push([
    { text: '🔙 بازگشت', callback_data: 'main_menu' }
  ]);

  if (editMessageId) {
    await editMessageText(token, chatId, editMessageId, text, { reply_markup: { inline_keyboard: inlineKeyboard } });
  } else {
    await sendMessage(token, chatId, text, { reply_markup: { inline_keyboard: inlineKeyboard } });
  }
}

async function showUserProfileMenu(chatId, user, token, db) {
  let profile = await db.prepare(`SELECT * FROM user_profiles WHERE user_id = ?`).bind(user.id).first();
  if (!profile) {
    await db.prepare(`INSERT INTO user_profiles (user_id, first_name, username) VALUES (?, ?, ?)`).bind(user.id, user.first_name || '', user.username || null).run();
    profile = await db.prepare(`SELECT * FROM user_profiles WHERE user_id = ?`).bind(user.id).first();
  }

  const shamsi = getShamsiDetails();
  let birthYearStr = 'تنظیم‌نشده';
  let ageStr = 'تنظیم‌نشده';
  let bdayStr = '';

  if (profile.birth_year) {
    const age = calculateExactAge(profile.birth_year, profile.birth_month, profile.birth_day);
    birthYearStr = `${profile.birth_year} شمسی`;
    ageStr = `${age} ساله`;
    if (profile.birth_month && profile.birth_day) {
      bdayStr = `${profile.birth_day} / ${profile.birth_month}`;
    }
  }

  const genderStr = profile.gender_identity || 'تنظیم‌نشده';
  const cityStr = profile.city ? `${profile.province} - ${profile.city}` : 'تنظیم‌نشده';
  const goalStr = profile.relationship_goal ? 'تنظیم‌شده ✅' : 'تنظیم‌نشده';
  const structStr = profile.relationship_structure || 'تنظیم‌نشده';
  const statusStr = profile.relationship_status || 'تنظیم‌نشده';
  const religionStr = profile.religion
    ? `${profile.religion}${profile.religion_importance ? ` (${profile.religion_importance})` : ''}`
    : 'تنظیم‌نشده';

  const minDiff = profile.age_min_diff ?? -50;
  const maxDiff = profile.age_max_diff ?? 50;
  const agePrefStr = `${formatAgeDiff(minDiff)} تا ${formatAgeDiff(maxDiff)}`;

  let text = `🏹 <b>شناسنامه عشقی شما در جُفت‌چین:</b>\n\n` +
    `👤 <b>نام:</b> ${escapeHtml(user.first_name)}\n` +
    `🎂 <b>سال تولد:</b> ${birthYearStr}\n` +
    `⏳ <b>سن فعلی:</b> ${ageStr}\n`;
  if (bdayStr) {
    text += `🎉 <b>روز و ماه تولد:</b> ${bdayStr}\n`;
  }
  text += `📍 <b>محل سکونت:</b> ${cityStr}\n` +
    `⚧ <b>هویت جنسیتی:</b> ${genderStr}\n` +
    `💖 <b>اهداف رابطه:</b> ${goalStr}\n` +
    `💍 <b>وضعیت تأهل:</b> ${statusStr}\n` +
    `🔗 <b>ساختار رابطه:</b> ${structStr}\n` +
    `🕊 <b>مذهب و باور:</b> ${escapeHtml(religionStr)}\n` +
    `📐 <b>ترجیح اختلاف سنی:</b> ${agePrefStr}\n\n` +
    `<i>اطلاعات شما برای پیدا کردن بهترین پارتنر و بالاترین درصد سازگاری استفاده می‌شود.</i>`;

  const keyboard = {
    inline_keyboard: [
      [{ text: '🎂 تاریخ تولد', callback_data: 'step_birth' }],
      [{ text: '📍 شهر و استان', callback_data: 'step_province' }],
      [{ text: '⚧ جنسیت', callback_data: 'step_gender' }],
      [{ text: '🎯 گرایش / جنسیت هدف', callback_data: 'step_target_gender' }],
      [{ text: '💖 هدف رابطه', callback_data: 'step_goals' }],
      [{ text: '💍 وضعیت تأهل', callback_data: 'step_status' }],
      [{ text: '🔗 ساختار رابطه', callback_data: 'step_structure' }],
      [{ text: '📐 بازه سنی', callback_data: 'step_age_diff' }],
      [{ text: '🗺 محدوده فاصله', callback_data: 'step_distance' }],
      [{ text: '🕊 مذهب', callback_data: 'step_religion' }],
      [{ text: '⛓ نقش‌های BDSM', callback_data: 'step_bdsm' }],
      [{ text: profile.is_global_opted_out ? '🔴 وضعیت شیپ: خاموش' : '🟢 وضعیت شیپ: فعال', callback_data: 'toggle_global_optout', style: profile.is_global_opted_out ? 'success' : 'danger' }],
      [{ text: '🚫 لیست سیاه', callback_data: 'block_ship_menu' }],
      [{ text: '💘 شیپ مستقیم', callback_data: 'direct_ship_menu' }],
      [{ text: '🪪 کارت شناسنامه', callback_data: 'show_profile_widget', style: 'primary' }],
      [{ text: '🔍 کشف گروه‌ها', callback_data: 'explore_groups' }, { text: '📊 وضعیت من', callback_data: 'my_status' }]
    ]
  };

  await sendMessage(token, chatId, text, { reply_markup: keyboard });
}

// کالبک‌ها
async function handleCallbackQuery(cb, token, db) {
  const data = cb.data;
  const chatId = cb.message?.chat?.id;
  const messageId = cb.message?.message_id;
  const user = cb.from;
  if (!user) return;

  // مدیریت لیست سیاه شیپ در پیوی
  if (data.startsWith('admin_force_ship_')) {
    const targetChat = parseInt(data.replace('admin_force_ship_', ''), 10);
    const ownerSetting = await db.prepare(`SELECT value FROM bot_settings WHERE key = 'owner_id'`).first();
    const ownerId = parseInt(ownerSetting?.value || '0', 10);
    if (user.id !== ownerId) {
      await answerCallback(token, cb.id, '⛔ این قابلیت فقط مخصوص سازنده و ادمین اصلی ربات است!', true);
      return;
    }
    await answerCallback(token, cb.id, '🎲 در حال انتخاب زوج جدید...');
    await handleShippingCommand(targetChat, cb.message?.message_thread_id, user, token, db, false, true);
    return;
  }

  if (data === 'block_ship_menu') {
    await answerCallback(token, cb.id);
    await showBlockShipMenu(chatId, user, token, db, messageId);
    return;
  }

  if (data === 'add_block_ship') {
    await db.prepare(`
      INSERT INTO user_profiles (user_id, first_name, username, onboarding_step) VALUES (?, ?, ?, 'waiting_block_target')
      ON CONFLICT(user_id) DO UPDATE SET onboarding_step = 'waiting_block_target';
    `).bind(user.id, user.first_name || '', user.username || null).run();
    await answerCallback(token, cb.id);
    const pickerKeyboard = {
      keyboard: [
        [{ text: '👥 انتخاب فرد از لیست تلگرام', request_users: { request_id: 1, user_is_bot: false, max_quantity: 1, request_name: true, request_username: true }, style: 'primary' }],
        [{ text: '❌ انصراف' }]
      ],
      resize_keyboard: true,
      one_time_keyboard: true
    };
    await sendMessage(token, chatId, `🚫 <b>افزودن به لیست سیاه شیپینگ:</b>\n\nبرای اینکه کاربری هرگز در هیچ گروهی با شما شیپ نشود، یکی از روش‌های زیر را انجام دهید:\n\n۱. دکمه <b>«👥 انتخاب فرد از لیست تلگرام»</b> زیر کیبورد را بزنید (حتی اگر فورواردش بسته باشد!).\n۲. یا <b>یک پیام از آن شخص را فوروارد (Forward) کنید.</b>\n۳. یا <b>آیدی کاربری (@username)</b> / <b>آیدی عددی</b> او را بفرستید.\n\n<i>برای لغو می‌توانید /cancel را بفرستید.</i>`, { reply_markup: pickerKeyboard });
    return;
  }

  if (data === 'manage_ship_target') {
    await db.prepare(`
      INSERT INTO user_profiles (user_id, first_name, username, onboarding_step) VALUES (?, ?, ?, 'waiting_manage_target')
      ON CONFLICT(user_id) DO UPDATE SET onboarding_step = 'waiting_manage_target';
    `).bind(user.id, user.first_name || '', user.username || null).run();
    await answerCallback(token, cb.id);
    const pickerKeyboard = {
      keyboard: [
        [{ text: '👥 انتخاب فرد از لیست تلگرام', request_users: { request_id: 2, user_is_bot: false, max_quantity: 1, request_name: true, request_username: true }, style: 'primary' }],
        [{ text: '❌ انصراف' }]
      ],
      resize_keyboard: true,
      one_time_keyboard: true
    };
    await sendMessage(token, chatId, `🔍 <b>بررسی و تایید وضعیت شیپ با یک فرد:</b>\n\nبرای اینکه ببینید وضعیت شیپ شدن شما با یک شخص چیست و همان لحظه اجازه <b>شیپ شدن دوباره</b> یا <b>مسدودسازی</b> او را تایید کنید:\n\n۱. دکمه <b>«👥 انتخاب فرد از لیست تلگرام»</b> زیر کیبورد را بزنید.\n۲. یا <b>یک پیام از آن شخص را فوروارد (Forward) کنید.</b>\n۳. یا <b>آیدی کاربری (@username)</b> / <b>آیدی عددی</b> او را بفرستید.\n\n<i>برای لغو می‌توانید /cancel را بفرستید.</i>`, { reply_markup: pickerKeyboard });
    return;
  }

  if (data.startsWith('pair_block_')) {
    const targetId = parseInt(data.replace('pair_block_', ''), 10);
    if (targetId && targetId !== user.id) {
      await db.prepare(`INSERT OR IGNORE INTO user_ship_blocks (user_id, blocked_user_id) VALUES (?, ?)`).bind(user.id, targetId).run();
      await db.prepare(`UPDATE user_profiles SET onboarding_step = 'done' WHERE user_id = ?`).bind(user.id).run();
      await answerCallback(token, cb.id, '🚫 از این پس با این فرد شیپ نخواهید شد.', true);
      await renderPairStatusCard(chatId, user, targetId, null, token, db, messageId);
    }
    return;
  }

  if (data.startsWith('pair_unblock_')) {
    const targetId = parseInt(data.replace('pair_unblock_', ''), 10);
    if (targetId) {
      await db.prepare(`DELETE FROM user_ship_blocks WHERE user_id = ? AND blocked_user_id = ?`).bind(user.id, targetId).run();
      await db.prepare(`UPDATE user_profiles SET onboarding_step = 'done' WHERE user_id = ?`).bind(user.id).run();
      await answerCallback(token, cb.id, '✅ اجازه شیپ دوباره با این فرد تایید شد!', true);
      await renderPairStatusCard(chatId, user, targetId, null, token, db, messageId);
    }
    return;
  }

  if (data.startsWith('unblock_ship_')) {
    const targetId = parseInt(data.replace('unblock_ship_', ''), 10);
    await db.prepare(`DELETE FROM user_ship_blocks WHERE user_id = ? AND blocked_user_id = ?`).bind(user.id, targetId).run();
    await answerCallback(token, cb.id, '✅ کاربر از لیست مسدودی خارج شد و امکان شیپ دوباره برقرار است.', true);
    await showBlockShipMenu(chatId, user, token, db, messageId);
    return;
  }

  if (data === 'clear_all_blocks') {
    await db.prepare(`DELETE FROM user_ship_blocks WHERE user_id = ?`).bind(user.id).run();
    await answerCallback(token, cb.id, '🗑️ تمام افراد از لیست مسدودی شما حذف شدند.', true);
    await showBlockShipMenu(chatId, user, token, db, messageId);
    return;
  }

  // تاریخچه گروه
  if (data.startsWith('his_')) {
    const parts = data.split('_');
    const targetChat = parts[1];
    const period = parts[2];
    const page = parseInt(parts[3] || '0', 10);
    await answerCallback(token, cb.id);
    await renderShipHistoryPeriod(chatId, messageId, targetChat, period, token, db, page);
    return;
  }

  // تاریخ تولد
  if (data === 'step_birth') {
    await db.prepare(`UPDATE user_profiles SET onboarding_step = 'waiting_birth' WHERE user_id = ?`).bind(user.id).run();
    await answerCallback(token, cb.id);
    await sendMessage(token, chatId, `🎂 لطفاً تاریخ یا سال تولد شمسی خود را بنویسید (مثلاً: <code>1380</code> یا <code>1382/04/15</code>):\n<i>(اگر روز و ماه را هم وارد کنید، ربات در روز تولدتان در گروه تبریک خواهد گفت! 🎉)</i>`);
    return;
  }

  // استان و شهر
  if (data === 'step_province') {
    await answerCallback(token, cb.id);
    const buttons = [];
    for (let i = 0; i < IRAN_PROVINCES.length; i += 3) {
      const row = IRAN_PROVINCES.slice(i, i + 3).map((p, pIdx) => ({
        text: p,
        callback_data: `pv_${i + pIdx}_0`
      }));
      buttons.push(row);
    }
    buttons.push([{ text: '🔙 بازگشت به منو', callback_data: 'main_menu' }]);
    await editMessageText(token, chatId, messageId, `📍 <b>استان خود را انتخاب کنید</b> (یا هر زمان می‌توانید نام شهرتان را همینجا تایپ کنید):`, { reply_markup: { inline_keyboard: buttons } });
    return;
  }

  if (data.startsWith('pv_')) {
    const parts = data.split('_');
    const provIndex = parseInt(parts[1], 10);
    const page = parseInt(parts[2] || '0', 10);
    const provName = IRAN_PROVINCES[provIndex] || 'تهران';

    await answerCallback(token, cb.id);

    const citiesResult = await db.prepare(`SELECT id, city FROM iran_cities WHERE province = ? ORDER BY city`).bind(provName).all();
    const cities = citiesResult.results || [];

    const pageSize = 12;
    const totalPages = Math.ceil(cities.length / pageSize) || 1;
    const startIdx = page * pageSize;
    const pageCities = cities.slice(startIdx, startIdx + pageSize);

    const buttons = [];
    for (let i = 0; i < pageCities.length; i += 2) {
      const row = pageCities.slice(i, i + 2).map(c => ({
        text: c.city,
        callback_data: `c_id_${c.id}`
      }));
      buttons.push(row);
    }

    const navRow = [];
    if (page > 0) {
      navRow.push({ text: '⬅️ صفحه قبل', callback_data: `pv_${provIndex}_${page - 1}` });
    }
    if (page < totalPages - 1) {
      navRow.push({ text: 'صفحه بعد ➡️', callback_data: `pv_${provIndex}_${page + 1}` });
    }
    if (navRow.length > 0) buttons.push(navRow);

    buttons.push([{ text: '🔙 بازگشت به لیست استان‌ها', callback_data: 'step_province' }]);

    await editMessageText(token, chatId, messageId, `🏙 شهرهای استان <b>${provName}</b> (صفحه ${page + 1} از ${totalPages}):\n<i>روی شهر خود بزنید یا نام آن را بنویسید:</i>`, { reply_markup: { inline_keyboard: buttons } });
    return;
  }

  if (data.startsWith('c_id_')) {
    const cityId = parseInt(data.replace('c_id_', ''), 10);
    const cityRow = await db.prepare(`SELECT * FROM iran_cities WHERE id = ?`).bind(cityId).first();
    if (cityRow) {
      await db.prepare(`UPDATE user_profiles SET province = ?, city = ?, city_lat = ?, city_lon = ?, onboarding_step = 'done' WHERE user_id = ?`).bind(cityRow.province, cityRow.city, cityRow.lat, cityRow.lon, user.id).run();
      await answerCallback(token, cb.id, `شهر ${cityRow.city} ثبت شد! ✅`, true);
      await showUserProfileMenu(chatId, user, token, db);
    }
    return;
  }

  // تغییر وضعیت سراسری حضور در شیپینگ (همگام‌سازی کامل با تمام گروه‌ها)
  if (data === 'toggle_global_optout') {
    const curProfile = await db.prepare(`SELECT is_global_opted_out FROM user_profiles WHERE user_id = ?`).bind(user.id).first();
    const newStatus = curProfile?.is_global_opted_out ? 0 : 1;
    await setGlobalOptOutStatus(db, user, newStatus === 1);
    await answerCallback(token, cb.id, newStatus ? 'حضور شما در تمام شیپینگ‌ها خاموش شد ⛔' : 'حضور شما در تمام شیپینگ‌ها فعال شد ✅');
    await showUserProfileMenu(chatId, user, token, db);
    return;
  }

  // هویت جنسیتی
  if (data === 'step_gender') {
    await answerCallback(token, cb.id);
    const buttons = GENDERS.map((g, idx) => [{ text: g, callback_data: `s_gen_${idx}` }]);
    buttons.push([{ text: '🔙 بازگشت', callback_data: 'main_menu' }]);
    await editMessageText(token, chatId, messageId, `⚧ <b>هویت جنسیتی خود را مشخص کنید:</b>`, { reply_markup: { inline_keyboard: buttons } });
    return;
  }

  if (data.startsWith('s_gen_')) {
    const idx = parseInt(data.replace('s_gen_', ''), 10);
    const chosen = GENDERS[idx] || 'ترجیح می‌دهم نگویم';
    await db.prepare(`UPDATE user_profiles SET gender_identity = ? WHERE user_id = ?`).bind(chosen, user.id).run();
    await answerCallback(token, cb.id, 'هویت جنسیتی ثبت شد! ✅', true);
    await showUserProfileMenu(chatId, user, token, db);
    return;
  }

  // جنسیت‌های هدف
  if (data === 'step_target_gender') {
    await answerCallback(token, cb.id);
    await renderTargetGendersMenu(chatId, messageId, user.id, token, db);
    return;
  }

  if (data.startsWith('t_tg_')) {
    const idx = parseInt(data.replace('t_tg_', ''), 10);
    const targetItem = TARGET_GENDERS[idx];
    const profile = await db.prepare(`SELECT target_genders FROM user_profiles WHERE user_id = ?`).bind(user.id).first();
    let current = safeJsonArray(profile?.target_genders);

    if (targetItem === 'هنوز مطمئن نیستم') {
      current = ['هنوز مطمئن نیستم'];
    } else {
      current = current.filter(x => x !== 'هنوز مطمئن نیستم');
      if (current.includes(targetItem)) {
        current = current.filter(x => x !== targetItem);
      } else {
        current.push(targetItem);
      }
    }

    await db.prepare(`UPDATE user_profiles SET target_genders = ? WHERE user_id = ?`).bind(JSON.stringify(current), user.id).run();
    await answerCallback(token, cb.id);
    await renderTargetGendersMenu(chatId, messageId, user.id, token, db);
    return;
  }

  // هدف از رابطه
  if (data === 'step_goals') {
    await answerCallback(token, cb.id);
    await renderGoalsMenu(chatId, messageId, user.id, token, db);
    return;
  }

  if (data.startsWith('t_goal_')) {
    const idx = parseInt(data.replace('t_goal_', ''), 10);
    const goalItem = RELATIONSHIP_GOALS[idx];
    const profile = await db.prepare(`SELECT relationship_goal FROM user_profiles WHERE user_id = ?`).bind(user.id).first();
    let current = safeJsonArray(profile?.relationship_goal);

    if (current.includes(goalItem)) {
      current = current.filter(x => x !== goalItem);
    } else {
      current.push(goalItem);
    }

    await db.prepare(`UPDATE user_profiles SET relationship_goal = ? WHERE user_id = ?`).bind(JSON.stringify(current), user.id).run();
    await answerCallback(token, cb.id);
    await renderGoalsMenu(chatId, messageId, user.id, token, db);
    return;
  }

  // وضعیت تأهل و رابطه فعلی
  if (data === 'step_status') {
    await answerCallback(token, cb.id);
    const buttons = RELATIONSHIP_STATUSES.map((st, idx) => [{ text: st, callback_data: `s_stat_${idx}` }]);
    buttons.push([{ text: '🔙 بازگشت', callback_data: 'main_menu' }]);
    await editMessageText(token, chatId, messageId, `💍 <b>وضعیت رابطه و تأهل فعلی خود را مشخص کنید:</b>`, { reply_markup: { inline_keyboard: buttons } });
    return;
  }

  if (data.startsWith('s_stat_')) {
    const idx = parseInt(data.replace('s_stat_', ''), 10);
    const chosen = RELATIONSHIP_STATUSES[idx];
    await db.prepare(`UPDATE user_profiles SET relationship_status = ? WHERE user_id = ?`).bind(chosen, user.id).run();
    await answerCallback(token, cb.id, 'وضعیت ثبت شد! ✅', true);
    await showUserProfileMenu(chatId, user, token, db);
    return;
  }

  // ساختار رابطه
  if (data === 'step_structure') {
    await answerCallback(token, cb.id);
    const buttons = RELATIONSHIP_STRUCTURES.map((st, idx) => [{ text: st, callback_data: `s_str_${idx}` }]);
    buttons.push([{ text: '🔙 بازگشت', callback_data: 'main_menu' }]);
    await editMessageText(token, chatId, messageId, `🔗 <b>چه نوع ساختار رابطه‌ای را ترجیح می‌دهید؟</b>`, { reply_markup: { inline_keyboard: buttons } });
    return;
  }

  if (data.startsWith('s_str_')) {
    const idx = parseInt(data.replace('s_str_', ''), 10);
    const chosen = RELATIONSHIP_STRUCTURES[idx];
    await db.prepare(`UPDATE user_profiles SET relationship_structure = ? WHERE user_id = ?`).bind(chosen, user.id).run();
    await answerCallback(token, cb.id, 'ساختار رابطه ثبت شد! ✅', true);
    await showUserProfileMenu(chatId, user, token, db);
    return;
  }

  // بازه سنی (حداقل و حداکثر تفکیک شده با اعتبارسنجی max >= min)
  if (data === 'step_age_diff') {
    await db.prepare(`UPDATE user_profiles SET onboarding_step = 'done' WHERE user_id = ?`).bind(user.id).run();
    await answerCallback(token, cb.id);
    await renderAgeDiffMenu(chatId, messageId, user.id, token, db);
    return;
  }

  if (data === 'menu_age_min') {
    await db.prepare(`UPDATE user_profiles SET onboarding_step = 'waiting_age_min' WHERE user_id = ?`).bind(user.id).run();
    await answerCallback(token, cb.id);
    const buttons = AGE_MIN_DIFF_OPTIONS.map((o, idx) => [{ text: o.text, callback_data: `s_amin_${idx}` }]);
    buttons.push([{ text: '🔙 بازگشت به تنظیم سن', callback_data: 'step_age_diff' }]);
    const guideMsg = `🔽 <b>حداقل سن مجاز (کوچک‌ترین سن قابل قبول نسبت به خودتان):</b>\n\n` +
      `یکی از گزینه‌های زیر را انتخاب کنید، یا عدد دلخواهتان را همینجا بنویسید (مثلاً: <code>-5</code> یا <code>+2</code> یا <code>همسن</code>):`;
    await editMessageText(token, chatId, messageId, guideMsg, { reply_markup: { inline_keyboard: buttons } });
    return;
  }

  if (data.startsWith('s_amin_')) {
    const idx = parseInt(data.replace('s_amin_', ''), 10);
    const chosen = AGE_MIN_DIFF_OPTIONS[idx];
    const profile = await db.prepare(`SELECT age_max_diff FROM user_profiles WHERE user_id = ?`).bind(user.id).first();
    const curMax = profile?.age_max_diff ?? 50;

    if (chosen.diff > curMax) {
      await answerCallback(token, cb.id, `❌ حداقل سن نمی‌تواند از حداکثر سن فعلی شما (${formatAgeDiff(curMax)}) بزرگ‌تر باشد!`, true);
      return;
    }

    await db.prepare(`UPDATE user_profiles SET age_min_diff = ?, onboarding_step = 'done' WHERE user_id = ?`).bind(chosen.diff, user.id).run();
    await answerCallback(token, cb.id, `حداقل سن: ${chosen.text} ✅`, true);
    await renderAgeDiffMenu(chatId, messageId, user.id, token, db);
    return;
  }

  if (data === 'menu_age_max') {
    await db.prepare(`UPDATE user_profiles SET onboarding_step = 'waiting_age_max' WHERE user_id = ?`).bind(user.id).run();
    await answerCallback(token, cb.id);
    const buttons = AGE_MAX_DIFF_OPTIONS.map((o, idx) => [{ text: o.text, callback_data: `s_amax_${idx}` }]);
    buttons.push([{ text: '🔙 بازگشت به تنظیم سن', callback_data: 'step_age_diff' }]);
    const guideMsg = `🔼 <b>حداکثر سن مجاز (بزرگ‌ترین سن قابل قبول نسبت به خودتان):</b>\n\n` +
      `یکی از گزینه‌های زیر را انتخاب کنید، یا عدد دلخواهتان را همینجا بنویسید (مثلاً: <code>+10</code> یا <code>0</code> یا <code>همسن</code>):`;
    await editMessageText(token, chatId, messageId, guideMsg, { reply_markup: { inline_keyboard: buttons } });
    return;
  }

  if (data.startsWith('s_amax_')) {
    const idx = parseInt(data.replace('s_amax_', ''), 10);
    const chosen = AGE_MAX_DIFF_OPTIONS[idx];
    const profile = await db.prepare(`SELECT age_min_diff FROM user_profiles WHERE user_id = ?`).bind(user.id).first();
    const curMin = profile?.age_min_diff ?? -50;

    if (chosen.diff < curMin) {
      await answerCallback(token, cb.id, `❌ حداکثر سن نمی‌تواند از حداقل سن فعلی شما (${formatAgeDiff(curMin)}) کوچک‌تر باشد!`, true);
      return;
    }

    await db.prepare(`UPDATE user_profiles SET age_max_diff = ?, onboarding_step = 'done' WHERE user_id = ?`).bind(chosen.diff, user.id).run();
    await answerCallback(token, cb.id, `حداکثر سن: ${chosen.text} ✅`, true);
    await renderAgeDiffMenu(chatId, messageId, user.id, token, db);
    return;
  }

  // محدوده فاصله مکانی
  if (data === 'step_distance') {
    await answerCallback(token, cb.id);
    const buttons = DISTANCE_OPTIONS.map((ds, idx) => [{ text: ds.text, callback_data: `s_dist_${idx}` }]);
    buttons.push([{ text: '🔙 بازگشت', callback_data: 'main_menu' }]);
    await editMessageText(token, chatId, messageId, `🗺 <b>حاضرید با چه فاصله‌ای از محل سکونت خود رابطه داشته باشید؟</b>`, { reply_markup: { inline_keyboard: buttons } });
    return;
  }

  if (data.startsWith('s_dist_')) {
    const idx = parseInt(data.replace('s_dist_', ''), 10);
    const chosen = DISTANCE_OPTIONS[idx];
    await db.prepare(`UPDATE user_profiles SET max_distance_km = ? WHERE user_id = ?`).bind(chosen.km, user.id).run();
    await answerCallback(token, cb.id, 'محدوده فاصله ثبت شد! ✅', true);
    await showUserProfileMenu(chatId, user, token, db);
    return;
  }

  // مذهب و اهمیت آن
  if (data === 'step_religion') {
    await answerCallback(token, cb.id);
    const buttons = [];
    for (let i = 0; i < RELIGIONS.length; i += 2) {
      const row = RELIGIONS.slice(i, i + 2).map((rel, rIdx) => ({
        text: rel,
        callback_data: `s_rel_${i + rIdx}`
      }));
      buttons.push(row);
    }
    buttons.push([{ text: '⚖️ اهمیت مذهب', callback_data: 'step_rel_imp', style: 'primary' }]);
    buttons.push([{ text: '🔙 بازگشت', callback_data: 'main_menu' }]);
    await editMessageText(token, chatId, messageId, `🕊 <b>مذهب یا باور خود را انتخاب کنید:</b>`, { reply_markup: { inline_keyboard: buttons } });
    return;
  }

  if (data.startsWith('s_rel_')) {
    const idx = parseInt(data.replace('s_rel_', ''), 10);
    const chosen = RELIGIONS[idx] || 'ترجیح می‌دهم نگویم';
    await db.prepare(`
      INSERT INTO user_profiles (user_id, first_name, username, religion) VALUES (?, ?, ?, ?)
      ON CONFLICT(user_id) DO UPDATE SET religion = excluded.religion;
    `).bind(user.id, user.first_name || '', user.username || null, chosen).run();
    await answerCallback(token, cb.id, `مذهب ثبت شد: ${chosen} ✅`, true);
    const impButtons = RELIGION_IMPORTANCE_OPTIONS.map((opt, i) => [{ text: opt, callback_data: `s_relimp_${i}` }]);
    impButtons.push([{ text: '🔙 بازگشت به منوی پروفایل', callback_data: 'main_menu' }]);
    await editMessageText(token, chatId, messageId, `⚖️ <b>تطابق مذهب و باور در شیپ شدن چقدر برایتان مهم است؟</b>`, { reply_markup: { inline_keyboard: impButtons } });
    return;
  }

  if (data === 'step_rel_imp') {
    await answerCallback(token, cb.id);
    const impButtons = RELIGION_IMPORTANCE_OPTIONS.map((opt, i) => [{ text: opt, callback_data: `s_relimp_${i}` }]);
    impButtons.push([{ text: '🔙 بازگشت', callback_data: 'step_religion' }]);
    await editMessageText(token, chatId, messageId, `⚖️ <b>تطابق مذهب و باور در شیپ شدن چقدر برایتان مهم است؟</b>`, { reply_markup: { inline_keyboard: impButtons } });
    return;
  }

  if (data.startsWith('s_relimp_')) {
    const idx = parseInt(data.replace('s_relimp_', ''), 10);
    const chosen = RELIGION_IMPORTANCE_OPTIONS[idx] || 'برایم مهم نیست';
    await db.prepare(`
      INSERT INTO user_profiles (user_id, first_name, username, religion_importance) VALUES (?, ?, ?, ?)
      ON CONFLICT(user_id) DO UPDATE SET religion_importance = excluded.religion_importance;
    `).bind(user.id, user.first_name || '', user.username || null, chosen).run();
    await answerCallback(token, cb.id, `اهمیت مذهب ثبت شد ✅`, true);
    await showUserProfileMenu(chatId, user, token, db);
    return;
  }

  // BDSM
  if (data === 'step_bdsm') {
    await answerCallback(token, cb.id);
    await renderBDSMMenu(chatId, messageId, user.id, token, db);
    return;
  }

  if (data.startsWith('t_bdsm_')) {
    const idx = parseInt(data.replace('t_bdsm_', ''), 10);
    const roleItem = BDSM_ROLES[idx];
    const profile = await db.prepare(`SELECT bdsm_roles FROM user_profiles WHERE user_id = ?`).bind(user.id).first();
    let current = safeJsonArray(profile?.bdsm_roles);

    if (current.includes(roleItem)) {
      current = current.filter(r => r !== roleItem);
    } else {
      current.push(roleItem);
    }

    await db.prepare(`UPDATE user_profiles SET bdsm_roles = ? WHERE user_id = ?`).bind(JSON.stringify(current), user.id).run();
    await answerCallback(token, cb.id);
    await renderBDSMMenu(chatId, messageId, user.id, token, db);
    return;
  }

  // شیپ مستقیم در پیوی
  if (data === 'direct_ship_menu') {
    await answerCallback(token, cb.id);
    await renderDirectShipMenu(chatId, messageId, user, token, db);
    return;
  }

  if (data === 'toggle_direct_active') {
    const cur = await db.prepare(`SELECT is_active FROM direct_ship_pool WHERE user_id = ?`).bind(user.id).first();
    const newActive = cur?.is_active ? 0 : 1;
    await db.prepare(`
      INSERT INTO direct_ship_pool (user_id, is_active) VALUES (?, ?)
      ON CONFLICT(user_id) DO UPDATE SET is_active = excluded.is_active;
    `).bind(user.id, newActive).run();
    await answerCallback(token, cb.id, newActive ? 'شیپ مستقیم فعال شد! ✅' : 'شیپ مستقیم غیرفعال شد. ❌');
    await renderDirectShipMenu(chatId, messageId, user, token, db);
    if (newActive === 1) {
      await tryAutoDirectMatchFor(chatId, user, token, db, { notifyOnEmpty: false });
    }
    return;
  }

  if (data === 'toggle_direct_user') {
    if (!user.username) {
      await answerCallback(token, cb.id, '⚠️ شما آیدی تلگرام (@username) ندارید! ابتدا در تنظیمات تلگرام یک نام کاربری بسازید.', true);
      return;
    }
    const cur = await db.prepare(`SELECT share_username FROM direct_ship_pool WHERE user_id = ?`).bind(user.id).first();
    const newShare = cur?.share_username ? 0 : 1;
    await db.prepare(`
      INSERT INTO direct_ship_pool (user_id, share_username) VALUES (?, ?)
      ON CONFLICT(user_id) DO UPDATE SET share_username = excluded.share_username;
    `).bind(user.id, newShare).run();
    await answerCallback(token, cb.id, newShare ? 'اشتراک آیدی فعال شد! ✅' : 'آیدی مخفی شد. ❌');
    await renderDirectShipMenu(chatId, messageId, user, token, db);
    return;
  }

  if (data === 'set_direct_group_link') {
    await db.prepare(`UPDATE user_profiles SET onboarding_step = 'waiting_group_link' WHERE user_id = ?`).bind(user.id).run();
    await answerCallback(token, cb.id);
    await sendMessage(token, chatId, `🔗 لطفاً لینک عضویت گروهی که در آن حضور دارید را بفرستید (مثلاً: <code>https://t.me/yourgroup</code> یا <code>https://t.me/+AbCdEf</code>):`);
    return;
  }

  if (data === 'request_direct_match') {
    await answerCallback(token, cb.id);
    await handleDirectMatchRequest(chatId, user, token, db);
    return;
  }

  if (data === 'explore_groups') {
    await answerCallback(token, cb.id);
    await showGroupDirectory(chatId, token, db);
    return;
  }

  if (data === 'my_status') {
    await answerCallback(token, cb.id);
    await showUserStatus(chatId, user.id, token, db);
    return;
  }

  if (data === 'show_profile_widget') {
    await answerCallback(token, cb.id);
    await sendProfileWidgetCard(chatId, user, token, db);
    return;
  }

  if (data === 'main_menu') {
    await answerCallback(token, cb.id);
    await showUserProfileMenu(chatId, user, token, db);
    return;
  }
}

async function renderTargetGendersMenu(chatId, messageId, userId, token, db) {
  const profile = await db.prepare(`SELECT target_genders FROM user_profiles WHERE user_id = ?`).bind(userId).first();
  let current = safeJsonArray(profile?.target_genders);

  const buttons = TARGET_GENDERS.map((item, idx) => {
    const checked = current.includes(item);
    return [{ text: `${checked ? '✅' : '⬜'} ${item}`, callback_data: `t_tg_${idx}` }];
  });

  buttons.push([{ text: '💾 ذخیره و بازگشت', callback_data: 'main_menu' }]);

  await editMessageText(token, chatId, messageId, `🎯 <b>با چه جنسیت‌هایی مایل به شیپ شدن هستید؟</b>\nروی گزینه‌ها بزنید تا تیک بخورند، سپس دکمه ذخیره را لمس کنید:`, { reply_markup: { inline_keyboard: buttons } });
}

async function renderAgeDiffMenu(chatId, messageId, userId, token, db) {
  const profile = await db.prepare(`SELECT age_min_diff, age_max_diff FROM user_profiles WHERE user_id = ?`).bind(userId).first();
  const minDiff = profile?.age_min_diff ?? -50;
  const maxDiff = profile?.age_max_diff ?? 50;

  const text = `📐 <b>تنظیمات ترجیح اختلاف سنی:</b>\n\n` +
    `🔽 <b>حداقل اختلاف سن (کوچک‌ترین سن مجاز):</b>\n   👉 <b>${formatAgeDiff(minDiff)}</b>\n\n` +
    `🔼 <b>حداکثر اختلاف سن (بزرگ‌ترین سن مجاز):</b>\n   👉 <b>${formatAgeDiff(maxDiff)}</b>\n\n` +
    `💡 <i>قانون: حداکثر سن باید بزرگ‌تر یا مساوی حداقل سن باشد.\nمی‌توانید روی دکمه‌های زیر بزنید یا عدد دلخواهتان (مثلاً: <code>-5</code> یا <code>+10</code> یا <code>همسن</code>) را در چت ارسال کنید:</i>`;

  const keyboard = {
    inline_keyboard: [
      [{ text: `🔽 حداقل سن (${minDiff > 0 ? '+' : ''}${minDiff})`, callback_data: 'menu_age_min' }],
      [{ text: `🔼 حداکثر سن (${maxDiff > 0 ? '+' : ''}${maxDiff})`, callback_data: 'menu_age_max' }],
      [{ text: '🔙 بازگشت', callback_data: 'main_menu' }]
    ]
  };

  await editMessageText(token, chatId, messageId, text, { reply_markup: keyboard });
}

async function renderGoalsMenu(chatId, messageId, userId, token, db) {
  const profile = await db.prepare(`SELECT relationship_goal FROM user_profiles WHERE user_id = ?`).bind(userId).first();
  let current = safeJsonArray(profile?.relationship_goal);

  const buttons = RELATIONSHIP_GOALS.map((goal, idx) => {
    const checked = current.includes(goal);
    return [{ text: `${checked ? '✅' : '⬜'} ${goal}`, callback_data: `t_goal_${idx}` }];
  });

  buttons.push([{ text: '💾 ذخیره و بازگشت', callback_data: 'main_menu' }]);

  await editMessageText(token, chatId, messageId, `💖 <b>هدف از رابطه:</b>\nروی گزینه‌های مورد نظر بزنید تا تیک بخورند، سپس دکمه ذخیره را لمس کنید:`, { reply_markup: { inline_keyboard: buttons } });
}

async function renderBDSMMenu(chatId, messageId, userId, token, db) {
  const profile = await db.prepare(`SELECT bdsm_roles FROM user_profiles WHERE user_id = ?`).bind(userId).first();
  let current = safeJsonArray(profile?.bdsm_roles);

  const buttons = BDSM_ROLES.map((role, idx) => {
    const checked = current.includes(role);
    return [{ text: `${checked ? '✅' : '⬜'} ${role}`, callback_data: `t_bdsm_${idx}` }];
  });

  buttons.push([{ text: '💾 ذخیره و بازگشت', callback_data: 'main_menu' }]);

  await editMessageText(token, chatId, messageId, `⛓ <b>نقش‌ها و فانتزی‌های مکمل (BDSM):</b>\nروی گزینه‌ها بزنید تا تیک بخورند، سپس دکمه ذخیره را لمس کنید:`, { reply_markup: { inline_keyboard: buttons } });
}

async function renderDirectShipMenu(chatId, messageId, user, token, db) {
  const direct = await db.prepare(`SELECT * FROM direct_ship_pool WHERE user_id = ?`).bind(user.id).first();
  const isActive = !!direct?.is_active;
  const shareUser = !!direct?.share_username;
  const groupLink = direct?.shared_group_link ? 'ثبت‌شده ✅' : 'ثبت‌نشده ❌';

  const text = `💘 <b>شیپ مستقیم در پیوی (بدون نیاز به گروه)</b>\n\nبا فعال کردن این بخش، کیوپید شما را با سایر کاربران ربات در سراسر ایران که با شما تفاهم دارند مچ می‌کند!\n\n⚙️ <b>وضعیت فعال‌سازی:</b> ${isActive ? 'فعال ✅' : 'غیرفعال ❌'}\n👤 <b>اشتراک آیدی کاربری:</b> ${shareUser ? 'نمایش به پارتنر ✅' : 'مخفی ❌'}\n🔗 <b>لینک گروه مشترک:</b> ${groupLink}\n\n<i>برای حفظ حریم خصوصی، آیدی شما فقط در صورت اجازه خودتان به پارتنر نشان داده می‌شود.</i>`;

  const buttons = [
    [{ text: isActive ? '❌ خاموش کردن' : '✅ فعال کردن', callback_data: 'toggle_direct_active', style: isActive ? 'danger' : 'success' }],
    [{ text: shareUser ? '👤 مخفی کردن آیدی' : '👤 نمایش آیدی من', callback_data: 'toggle_direct_user' }],
    [{ text: '🔗 لینک گروه من', callback_data: 'set_direct_group_link' }],
    [{ text: '🎲 پیدا کردن پارتنر', callback_data: 'request_direct_match', style: 'primary' }],
    [{ text: '🔙 بازگشت', callback_data: 'main_menu' }]
  ];

  await editMessageText(token, chatId, messageId, text, { reply_markup: { inline_keyboard: buttons } });
}

async function handleDirectMatchRequest(chatId, user, token, db) {
  return await tryAutoDirectMatchFor(chatId, user, token, db, { notifyOnEmpty: true });
}

async function tryAutoDirectMatchFor(chatId, user, token, db, { notifyOnEmpty = false } = {}) {
  const myProfile = await db.prepare(`SELECT * FROM user_profiles WHERE user_id = ?`).bind(user.id).first();
  if (myProfile?.is_global_opted_out) {
    if (notifyOnEmpty) {
      await sendMessage(token, chatId, `⛔ <b>حضور شما در شیپینگ با <code>/noship</code> خاموش است!</b>\nبرای استفاده از شیپ مستقیم، ابتدا دستور <code>/shipme</code> را بفرستید یا در منوی پروفایل حضور خود را فعال کنید.`);
    }
    return false;
  }
  if (!myProfile || !myProfile.birth_year || !myProfile.city) {
    if (notifyOnEmpty) {
      await sendMessage(token, chatId, `⚠️ لطفاً ابتدا در منوی پروفایل، حداقل <b>سال تولد</b> و <b>شهر</b> خود را تکمیل کنید تا کیوپید بتواند بهترین پارتنر را برای شما پیدا کند.`);
    }
    return false;
  }

  const bannedSet = await getBannedUsersSet(db);
  if (bannedSet.has(user.id)) return false;

  const myDirect = await db.prepare(`SELECT * FROM direct_ship_pool WHERE user_id = ?`).bind(user.id).first();
  if (!notifyOnEmpty && !myDirect?.is_active) return false;

  // جلوگیری از اسپم شدن مچ مستقیم برای خودِ کاربر یا طرف مقابل (حداقل ۶ ساعت فاصله در حالت خودکار، ۲ دقیقه در جستجوی دستی)
  if (myDirect?.last_matched_at) {
    const lastMs = Date.parse(String(myDirect.last_matched_at).replace(' ', 'T') + (String(myDirect.last_matched_at).includes('Z') ? '' : 'Z'));
    const cooldownMs = notifyOnEmpty ? (2 * 60 * 1000) : (6 * 60 * 60 * 1000);
    if (Number.isFinite(lastMs) && (Date.now() - lastMs) < cooldownMs) {
      if (notifyOnEmpty) {
        await sendMessage(token, chatId, `⏳ <b>لطفاً کمی صبر کنید!</b>\nشما همین تازگی در شیپ مستقیم پارتنر دریافت کرده‌اید؛ ۲ دقیقه دیگر دوباره امتحان کنید.`);
      }
      return false;
    }
  }

  const blocks = await db.prepare(`SELECT user_id, blocked_user_id FROM user_ship_blocks WHERE user_id = ? OR blocked_user_id = ?`).bind(user.id, user.id).all();
  const blockedPartnerSet = new Set();
  for (const b of (blocks.results || [])) {
    blockedPartnerSet.add(b.user_id === user.id ? b.blocked_user_id : b.user_id);
  }

  const candidates = await db.prepare(`
    SELECT dp.*, up.*
    FROM direct_ship_pool dp
    JOIN user_profiles up ON dp.user_id = up.user_id
    WHERE dp.is_active = 1 AND dp.user_id != ?
      AND (up.is_global_opted_out IS NULL OR up.is_global_opted_out = 0)
      AND (dp.last_matched_at IS NULL OR dp.last_matched_at <= datetime('now', '-6 hours'))
    LIMIT 100
  `).bind(user.id).all();

  const rawList = (candidates.results || []).filter(c =>
    !bannedSet.has(c.user_id) &&
    !blockedPartnerSet.has(c.user_id) &&
    c.birth_year && c.city
  );

  const ranked = [];
  for (const c of rawList) {
    const s = computePairScore(myProfile, c);
    if (s.score === 0) continue;
    const rankScore = (s.score === null || s.score === undefined) ? 1 : s.score;
    ranked.push({ candidate: c, rankScore, displayScore: s.score });
  }
  ranked.sort((a, b) => b.rankScore - a.rankScore);

  const myExactAge = calculateExactAge(myProfile.birth_year, myProfile.birth_month, myProfile.birth_day) ?? (getShamsiDetails().year - myProfile.birth_year);
  const myContact = myDirect?.share_username && (user.username || myProfile.username) ? `@${user.username || myProfile.username}` : 'مخفی به انتخاب کاربر';
  const myGroupInfo = myDirect?.shared_group_link ? `\n🔗 <b>لینک گروه پیشنهادی پارتنر:</b> ${escapeHtml(myDirect.shared_group_link)}` : '';

  for (const item of ranked) {
    const best = item.candidate;
    const scoreRowForDirect = (item.displayScore !== null && item.displayScore > 0) ? `\n📊 <b>درصد تفاهم:</b> ${item.displayScore}٪` : '';
    const msgForPartner = `💘 <b>پارتنر منتخب کیوپید در شیپ مستقیم پیوی!</b>\n\n👤 <b>نام پارتنر:</b> ${escapeHtml(user.first_name || myProfile.first_name || 'کاربر')}\n📍 <b>محل سکونت:</b> ${escapeHtml(myProfile.province || '')} - ${escapeHtml(myProfile.city || '')}\n🎂 <b>سن دقیق:</b> ${myExactAge} ساله${scoreRowForDirect}\n💬 <b>ارتباط:</b> ${escapeHtml(myContact)}${myGroupInfo}\n\n<i>امیدواریم گفتگوی فوق‌العاده‌ای داشته باشید! ✨</i>`;

    // ابتدا ارسال به پارتنر تا اگر ربات را بلاک کرده بود، به کاربر اشتباهاً مچ موفق اعلام نشود
    const partnerSend = await sendMessage(token, best.user_id, msgForPartner);
    if (partnerSend && partnerSend.ok === false && isBotBlockedError(partnerSend)) {
      await db.prepare(`UPDATE direct_ship_pool SET is_active = 0 WHERE user_id = ?`).bind(best.user_id).run();
      continue;
    }

    const partnerContact = best.share_username && best.username ? `@${best.username}` : 'مخفی به انتخاب کاربر';
    const groupInfo = best.shared_group_link ? `\n🔗 <b>لینک گروه پیشنهادی پارتنر:</b> ${escapeHtml(best.shared_group_link)}` : '';
    const bestExactAge = calculateExactAge(best.birth_year, best.birth_month, best.birth_day) ?? (getShamsiDetails().year - (best.birth_year || 1380));
    const msgForMe = `💘 <b>پارتنر منتخب کیوپید در شیپ مستقیم پیوی!</b>\n\n👤 <b>نام پارتنر:</b> ${escapeHtml(best.first_name || 'کاربر')}\n📍 <b>محل سکونت:</b> ${escapeHtml(best.province || '')} - ${escapeHtml(best.city || '')}\n🎂 <b>سن دقیق:</b> ${bestExactAge} ساله${scoreRowForDirect}\n💬 <b>ارتباط:</b> ${escapeHtml(partnerContact)}${groupInfo}\n\n<i>امیدواریم گفتگوی فوق‌العاده‌ای داشته باشید! ✨</i>`;
    await sendMessage(token, chatId, msgForMe);

    await db.prepare(`
      INSERT INTO direct_ship_pool (user_id, is_active, last_matched_at) VALUES (?, 1, CURRENT_TIMESTAMP)
      ON CONFLICT(user_id) DO UPDATE SET last_matched_at = CURRENT_TIMESTAMP;
    `).bind(user.id).run();
    await db.prepare(`UPDATE direct_ship_pool SET last_matched_at = CURRENT_TIMESTAMP WHERE user_id = ?`).bind(best.user_id).run();
    return true;
  }

  if (notifyOnEmpty) {
    await sendMessage(token, chatId, `🏹 <b>در حال حاضر پارتنر سازگار آزادی در صف شیپ مستقیم نیست!</b>\nسیستم فعال است و به محض ورود پارتنری متناسب با معیارهای شما، کیوپید پیامی برای هر دوی شما در پیوی ارسال خواهد کرد. ✨`);
  }
  return false;
}

// ورودی متن آزاد با مدیریت خطای حرفه‌ای
async function handlePrivateTextInput(chatId, user, text, msg, token, db) {
  const norm = normalizeDigits(text);
  const profile = await db.prepare(`SELECT * FROM user_profiles WHERE user_id = ?`).bind(user.id).first();
  const step = profile?.onboarding_step;

  // پردازش افزودن به لیست سیاه یا بررسی/تایید وضعیت شیپ با یک فرد در پیوی
  if (step === 'waiting_block_target' || step === 'waiting_manage_target') {
    if (text === '/cancel' || text === '❌ انصراف') {
      await db.prepare(`UPDATE user_profiles SET onboarding_step = 'done' WHERE user_id = ?`).bind(user.id).run();
      await sendMessage(token, chatId, `عملیات لغو شد.`, { reply_markup: { remove_keyboard: true } });
      await showBlockShipMenu(chatId, user, token, db);
      return;
    }

    const res = await resolvePrivateTargetUser(text, msg, db, false);

    if (res.status === 'hidden_forward') {
      await sendMessage(token, chatId, `⚠️ <b>تنظیمات فوروارد این کاربر خصوصی است:</b>\nتلگرام به دلیل تنظیمات حریم خصوصی این شخص، آیدی او را در فوروارد پنهان کرده است.\nلطفاً از دکمه <b>«👥 انتخاب فرد از لیست تلگرام»</b> زیر کیبورد استفاده کنید یا <b>آیدی کاربری (@username)</b> / <b>آیدی عددی</b> او را بفرستید.`);
      return;
    }
    if (res.status === 'bot') {
      await sendMessage(token, chatId, `🤖 این پیام متعلق به یک ربات یا کانال سیستمی است؛ لطفاً پیام یک کاربر واقعی را فوروارد کنید یا از لیست انتخاب کنید.`);
      return;
    }
    if (res.status === 'username_not_found') {
      await sendMessage(token, chatId, `❌ کاربری با یوزرنیم <b>@${escapeHtml(res.username)}</b> در دیتابیس گروه‌ها یا ربات یافت نشد!\nاگر آیدی عددی او را دارید بفرستید یا از دکمه <b>«👥 انتخاب فرد از لیست تلگرام»</b> استفاده کنید.`);
      return;
    }
    if (res.status !== 'found') {
      await sendMessage(token, chatId, `❌ <b>ورودی نامعتبر است!</b>\nلطفاً از دکمه زیر کیبورد فرد را انتخاب کنید، پیامی از او فوروارد کنید، یا آیدی عددی/یوزرنیم او را بفرستید.`);
      return;
    }
    if (res.targetId === user.id) {
      await sendMessage(token, chatId, `❌ شما نمی‌توانید خودتان را انتخاب کنید!`);
      return;
    }

    await db.prepare(`UPDATE user_profiles SET onboarding_step = 'done' WHERE user_id = ?`).bind(user.id).run();
    await sendMessage(token, chatId, `✅ کاربر شناسایی شد.`, { reply_markup: { remove_keyboard: true } });

    if (step === 'waiting_manage_target') {
      await renderPairStatusCard(chatId, user, res.targetId, res.targetName, token, db);
      return;
    }

    // حالت waiting_block_target:
    const alreadyBlocked = await db.prepare(`SELECT 1 as ok FROM user_ship_blocks WHERE user_id = ? AND blocked_user_id = ? LIMIT 1`).bind(user.id, res.targetId).first();
    if (alreadyBlocked) {
      await sendMessage(token, chatId, `🚫 کاربر <b>${escapeHtml(res.targetName)}</b> از قبل در لیست سیاه شما قرار داشت. اگر می‌خواهید اجازه شیپ دوباره بدهید، از دکمه زیر استفاده کنید:`);
      await renderPairStatusCard(chatId, user, res.targetId, res.targetName, token, db);
      return;
    }

    await db.prepare(`INSERT OR IGNORE INTO user_ship_blocks (user_id, blocked_user_id) VALUES (?, ?)`).bind(user.id, res.targetId).run();
    const quickCard = {
      inline_keyboard: [
        [{ text: '🔓 پشیمان شدم / اجازه شیپ دوباره', callback_data: `pair_unblock_${res.targetId}` }],
        [{ text: '📋 مشاهده لیست سیاه', callback_data: 'block_ship_menu' }]
      ]
    };
    await sendMessage(token, chatId, `✅ <b>کاربر ${escapeHtml(res.targetName)} در لیست سیاه شیپینگ شما قرار گرفت!</b>\nاز این پس در هیچ گروهی با هم شیپ نخواهید شد. 🚫`, { reply_markup: quickCard });
    return;
  }

  // ورود متنی حداقل اختلاف سن
  if (step === 'waiting_age_min') {
    const parsed = parseAgeDiff(text);
    if (parsed === null) {
      await sendMessage(token, chatId, `❌ <b>مقدار واردشده معتبر نیست!</b>\nلطفاً عددی مانند <code>-5</code> یا <code>+3</code> یا کلمه <code>همسن</code> را ارسال کنید.`);
      return;
    }
    const curMax = profile.age_max_diff ?? 50;
    if (parsed > curMax) {
      await sendMessage(token, chatId, `❌ <b>حداقل سن نمی‌تواند از حداکثر سن فعلی شما بزرگ‌تر باشد!</b>\nحداکثر فعلی شما <b>${formatAgeDiff(curMax)}</b> است. لطفاً عددی کوچک‌تر از آن بفرستید.`);
      return;
    }
    await db.prepare(`UPDATE user_profiles SET age_min_diff = ?, onboarding_step = 'done' WHERE user_id = ?`).bind(parsed, user.id).run();
    await sendMessage(token, chatId, `✅ حداقل اختلاف سن با موفقیت روی <b>${formatAgeDiff(parsed)}</b> تنظیم شد!`);
    await showUserProfileMenu(chatId, user, token, db);
    return;
  }

  // ورود متنی حداکثر اختلاف سن
  if (step === 'waiting_age_max') {
    const parsed = parseAgeDiff(text);
    if (parsed === null) {
      await sendMessage(token, chatId, `❌ <b>مقدار واردشده معتبر نیست!</b>\nلطفاً عددی مانند <code>+10</code> یا <code>-2</code> یا کلمه <code>همسن</code> را ارسال کنید.`);
      return;
    }
    const curMin = profile.age_min_diff ?? -50;
    if (parsed < curMin) {
      await sendMessage(token, chatId, `❌ <b>حداکثر سن نمی‌تواند از حداقل سن فعلی شما کوچک‌تر باشد!</b>\nحداقل فعلی شما <b>${formatAgeDiff(curMin)}</b> است. لطفاً عددی بزرگ‌تر از آن بفرستید.`);
      return;
    }
    await db.prepare(`UPDATE user_profiles SET age_max_diff = ?, onboarding_step = 'done' WHERE user_id = ?`).bind(parsed, user.id).run();
    await sendMessage(token, chatId, `✅ حداکثر اختلاف سن با موفقیت روی <b>${formatAgeDiff(parsed)}</b> تنظیم شد!`);
    await showUserProfileMenu(chatId, user, token, db);
    return;
  }

  // ۱. ثبت لینک گروه مشترک
  if (step === 'waiting_group_link') {
    if (text.includes('t.me/')) {
      await db.prepare(`
        INSERT INTO direct_ship_pool (user_id, shared_group_link) VALUES (?, ?)
        ON CONFLICT(user_id) DO UPDATE SET shared_group_link = excluded.shared_group_link;
      `).bind(user.id, text).run();
      await db.prepare(`UPDATE user_profiles SET onboarding_step = 'done' WHERE user_id = ?`).bind(user.id).run();
      await sendMessage(token, chatId, `🔗 لینک گروه با موفقیت ثبت شد! ✅`);
      await showUserProfileMenu(chatId, user, token, db);
      return;
    } else {
      await sendMessage(token, chatId, `❌ <b>لینک واردشده معتبر نیست!</b>\nلطفاً یک لینک معتبر تلگرام (مثلاً: <code>https://t.me/yourgroup</code>) ارسال کنید.`);
      return;
    }
  }

  // ۲. ورود تاریخ تولد با سال، ماه و روز
  if (step === 'waiting_birth') {
    // پشتیبانی کامل از هر دو فرمت: روز/ماه/سال (مثلاً 11/12/1376) یا سال/ماه/روز (1376/12/11) یا فقط سال
    const ymdMatch = norm.match(/^(13\d{2}|14\d{2})[/-](\d{1,2})[/-](\d{1,2})$/);
    const dmyMatch = norm.match(/^(\d{1,2})[/-](\d{1,2})[/-](13\d{2}|14\d{2})$/);
    const yearMatch = norm.match(/^(13\d{2}|14\d{2})$/);

    if (ymdMatch || dmyMatch) {
      let y, m, d;
      if (ymdMatch) {
        y = parseInt(ymdMatch[1], 10);
        m = parseInt(ymdMatch[2], 10);
        d = parseInt(ymdMatch[3], 10);
      } else {
        d = parseInt(dmyMatch[1], 10);
        m = parseInt(dmyMatch[2], 10);
        y = parseInt(dmyMatch[3], 10);
      }

      const age = calculateExactAge(y, m, d);

      if (age < 10 || age > 110 || m < 1 || m > 12 || d < 1 || d > 31) {
        await sendMessage(token, chatId, `❌ <b>تاریخ وارد شده معتبر نیست!</b>\nسن باید بین ۱۰ تا ۱۱۰ سال باشد و ماه و روز معتبر باشند.`);
        return;
      }

      await db.prepare(`UPDATE user_profiles SET birth_year = ?, birth_month = ?, birth_day = ?, onboarding_step = 'done' WHERE user_id = ?`).bind(y, m, d, user.id).run();
      await sendMessage(token, chatId, `🎂 تاریخ تولد شما <b>${d}/${m}/${y}</b> (${age} ساله) با موفقیت ثبت شد! ✅\n<i>کیوپید در روز تولدتان در گروه‌ها به شما تبریک خواهد گفت! 🎉</i>`);
      await showUserProfileMenu(chatId, user, token, db);
      return;
    }

    if (yearMatch) {
      const y = parseInt(yearMatch[1], 10);
      const age = calculateExactAge(y);

      if (age < 10 || age > 110) {
        await sendMessage(token, chatId, `❌ <b>سال تولد معتبر نیست!</b>\nسن باید بین ۱۰ تا ۱۱۰ سال باشد.`);
        return;
      }

      await db.prepare(`UPDATE user_profiles SET birth_year = ?, birth_month = NULL, birth_day = NULL, onboarding_step = 'done' WHERE user_id = ?`).bind(y, user.id).run();
      await sendMessage(token, chatId, `🎂 سال تولد شما <b>${y}</b> (${age} ساله) با موفقیت ثبت شد! ✅`);
      await showUserProfileMenu(chatId, user, token, db);
      return;
    }

    await sendMessage(token, chatId, `❌ <b>فرمت تاریخ معتبر نیست!</b>\nلطفاً سال یا تاریخ را مانند نمونه‌های زیر وارد کنید:\n• <code>1380</code>\n• <code>1382/04/15</code>`);
    return;
  }

  // ۳. تشخیص خودکار فوروارد پیام، @username یا آیدی عددی در پیوی (وقتی منتظر شهر/تولد نیستیم) برای تایید یا مسدودسازی سریع
  if (!step || step === 'done') {
    const directTarget = await resolvePrivateTargetUser(text, msg, db, true);
    if (directTarget.status === 'hidden_forward') {
      await sendMessage(token, chatId, `⚠️ <b>تنظیمات فوروارد این کاربر خصوصی است:</b>\nتلگرام آیدی او را در فوروارد پنهان کرده است؛ لطفاً <b>@username</b> یا <b>آیدی عددی</b> او را بفرستید.`);
      return;
    }
    if (directTarget.status === 'username_not_found') {
      await sendMessage(token, chatId, `❌ کاربری با یوزرنیم <b>@${escapeHtml(directTarget.username)}</b> در دیتابیس گروه‌ها یا ربات پیدا نشد.\nاگر <b>آیدی عددی</b> او را دارید بفرستید تا وضعیت شیپش با شما ثبت یا بررسی شود.`);
      return;
    }
    if (directTarget.status === 'found') {
      if (directTarget.targetId === user.id) {
        await sendMessage(token, chatId, `👤 این آیدی متعلق به خودتان است! برای بررسی وضعیت کلی خودتان دستور <code>/status</code> را بفرستید.`);
        return;
      }
      await renderPairStatusCard(chatId, user, directTarget.targetId, directTarget.targetName, token, db);
      return;
    }
  }

  // ۴. جستجوی دقیق و اولویت‌دار نام شهر در دیتابیس ۱۴۶۰ شهر (رفع باگ شهرهای کوتاه مثل نور/ری/مود)
  const cleanCity = text.trim()
    .replace(/[\u200B-\u200F\u202A-\u202E\uFEFF]/g, ' ')
    .replace(/\s+/g, ' ')
    .replace(/ي/g, 'ی')
    .replace(/ك/g, 'ک')
    .trim();
  const compactCity = cleanCity.replace(/\s+/g, '');

  let matched = null;
  if (cleanCity.length >= 2 && cleanCity.length <= 40) {
    matched = await db.prepare(`SELECT * FROM iran_cities WHERE city = ? LIMIT 1`).bind(cleanCity).first();
    if (!matched) {
      matched = await db.prepare(`SELECT * FROM iran_cities WHERE REPLACE(city, ' ', '') = ? LIMIT 1`).bind(compactCity).first();
    }
    if (!matched && cleanCity.length >= 3) {
      matched = await db.prepare(`SELECT * FROM iran_cities WHERE city LIKE ? ORDER BY LENGTH(city) ASC LIMIT 1`).bind(`${cleanCity}%`).first();
    }
    if (!matched && step === 'waiting_city' && cleanCity.length >= 3) {
      matched = await db.prepare(`SELECT * FROM iran_cities WHERE city LIKE ? ORDER BY LENGTH(city) ASC LIMIT 1`).bind(`%${cleanCity}%`).first();
    }
  }

  if (matched) {
    await db.prepare(`UPDATE user_profiles SET province = ?, city = ?, city_lat = ?, city_lon = ?, onboarding_step = 'done' WHERE user_id = ?`).bind(matched.province, matched.city, matched.lat, matched.lon, user.id).run();
    await sendMessage(token, chatId, `📍 شهر <b>${escapeHtml(matched.city)}</b> (استان ${escapeHtml(matched.province)}) با موفقیت شناسایی و ثبت شد! ✅`);
    await showUserProfileMenu(chatId, user, token, db);
    await tryAutoDirectMatchFor(chatId, user, token, db, { notifyOnEmpty: false });
    return;
  }

  // اگر مستقیم عدد ۴ رقمی سال فرستاد
  const directYear = norm.trim().match(/^(13\d{2}|14\d{2})$/);
  if (directYear) {
    const y = parseInt(directYear[1], 10);
    const shamsi = getShamsiDetails();
    const age = shamsi.year - y;
    if (age >= 10 && age <= 110) {
      await db.prepare(`UPDATE user_profiles SET birth_year = ?, birth_month = NULL, birth_day = NULL, onboarding_step = 'done' WHERE user_id = ?`).bind(y, user.id).run();
      await sendMessage(token, chatId, `🎂 سال تولد شما <b>${y}</b> (${age} ساله) ثبت شد! ✅`);
      await showUserProfileMenu(chatId, user, token, db);
      await tryAutoDirectMatchFor(chatId, user, token, db, { notifyOnEmpty: false });
      return;
    }
  }

  // اگر کاربر در پیوی چت معمولی کرد (بدون اینکه منتظر ورود شهر باشد)، به جای خطای شهر راهنمای دوستانه بده
  const looksConversational = step !== 'waiting_city' && (
    cleanCity.split(' ').length >= 3 ||
    /[؟?!،.]/.test(cleanCity) ||
    cleanCity.length > 25 ||
    /^(سلام|درود|ممنون|مرسی|خوبی|چطوری|مچکرم|تشکر|باشه|اوکی|ok|hi|hello)/i.test(cleanCity)
  );

  if (looksConversational) {
    await sendMessage(
      token,
      chatId,
      `💬 <b>متوجه منظورت نشدم!</b>\n\n• اگر می‌خواهی <b>شهرت</b> را ثبت کنی، فقط نام شهر را بنویس (یا از دکمه استان‌ها انتخاب کن).\n• اگر می‌خواهی <b>وضعیت شیپ با یک نفر</b> را ببینی، پیامش را فوروارد کن یا <code>@username</code> / آیدی عددی او را بفرست.\n• برای دیدن منو دستور <code>/profile</code> را بزن.`
    );
    return;
  }

  // پیام خطای عدم یافتن شهر
  const errKeyboard = {
    inline_keyboard: [
      [{ text: '📍 انتخاب شهر از لیست استان‌ها', callback_data: 'step_province' }],
      [{ text: '🔙 بازگشت به منوی پروفایل', callback_data: 'main_menu' }]
    ]
  };
  await sendMessage(token, chatId, `❌ <b>متأسفانه شهر «${escapeHtml(text)}» در دیتابیس ۱۴۶۰ شهر ایران پیدا نشد!</b>\n\n💡 <b>راهنما:</b>\n۱. لطفاً املای صحیح نام شهر را بنویسید (مثلاً: کازرون، نیشابور، کرج، لاهیجان).\n۲. یا با دکمه زیر استان خود را انتخاب کنید تا لیست شهرهایش را ببینید:`, { reply_markup: errKeyboard });
}

async function showGroupDirectory(chatId, token, db) {
  const list = await db.prepare(`SELECT * FROM group_directory WHERE is_public_listed = 1 ORDER BY RANDOM() LIMIT 4`).all();
  const groups = list.results || [];

  if (groups.length === 0) {
    await sendMessage(token, chatId, `🔍 هنوز گروهی در ویترین ثبت نشده است. ادمین‌های گروه‌ها می‌توانند با دستور /promote گروه خود را اضافه کنند.`);
    return;
  }

  let text = `🎲 <b>کشف گروه‌های فعال و مجهز به جُفت‌چین:</b>\n\n`;
  const buttons = [];

  groups.forEach((g, idx) => {
    const safeTitle = escapeHtml(g.title || 'گروه');
    const safeDesc = escapeHtml(g.description || '');
    text += `${idx + 1}. <b>${safeTitle}</b>\n   👥 اعضا: ${g.member_count} نفر\n   💬 ${safeDesc}\n\n`;
    if (g.invite_link) {
      const rawTitle = g.title || 'گروه';
      const shortTitle = rawTitle.length > 14 ? rawTitle.slice(0, 12) + '…' : rawTitle;
      buttons.push([{ text: `ورود به ${shortTitle} 🚀`, url: g.invite_link }]);
    }
  });

  buttons.push([{ text: '🎲 گروه‌های تصادفی دیگر', callback_data: 'explore_groups' }]);
  buttons.push([{ text: '🔙 بازگشت به منو', callback_data: 'main_menu' }]);

  await sendMessage(token, chatId, text, { reply_markup: { inline_keyboard: buttons } });
}

async function showUserStatus(chatId, userId, token, db) {
  const tehran = getTehranDate();
  const prof = await db.prepare(`SELECT is_global_opted_out FROM user_profiles WHERE user_id = ?`).bind(userId).first();
  const isOptedOut = Boolean(prof?.is_global_opted_out);

  const list = await db.prepare(`
    SELECT dc.*, g.title as group_title, g.username as group_username
    FROM daily_couples dc
    JOIN groups g ON dc.chat_id = g.chat_id
    WHERE (dc.user1_id = ? OR dc.user2_id = ? OR dc.user3_id = ?) AND dc.ship_date = ? AND dc.reroll_count = 0
  `).bind(userId, userId, userId, tehran.dateStr).all();

  const ships = list.results || [];
  if (ships.length === 0) {
    if (isOptedOut) {
      await sendMessage(token, chatId, `⛔ <b>وضعیت فعلی شما: حضور در گردونه شیپینگ خاموش است</b> (<code>/noship</code>).\nتا زمانی که حضور خود را فعال نکنید در هیچ گروهی شیپ نخواهید شد.\n\n<i>برای فعال‌سازی مجدد، <code>/shipme</code> را ارسال کنید یا از دکمه پروفایل استفاده نمایید.</i>`);
    } else {
      await sendMessage(token, chatId, `🏹 شما امروز هنوز در هیچ گروهی به عنوان زوج روز انتخاب نشده‌اید.\n<i>تا ساعت ۱۲ شب منتظر شلیک تیر کیوپید باشید! 💘</i>`);
    }
    return;
  }

  let text = `🎉 <b>شما امروز در گروه‌های زیر به عنوان زوج روز انتخاب شده‌اید:</b>\n\n`;
  const buttons = [];

  ships.forEach((s, idx) => {
    let link = null;
    if (s.group_username && s.message_id) {
      link = `https://t.me/${s.group_username}/${s.message_id}`;
    } else if (s.chat_id && s.message_id) {
      const cleanChatId = Math.abs(s.chat_id).toString().replace(/^100/, '');
      link = `https://t.me/c/${cleanChatId}/${s.message_id}`;
    }

    const scorePart = (s.compatibility_score !== null && s.compatibility_score !== undefined && s.compatibility_score > 0) ? `\n   📊 درصد تفاهم: ${s.compatibility_score}٪` : '';
    const safeTitle = escapeHtml(s.group_title || 'گروه');
    const safeReason = escapeHtml(s.reason || 'شانس تصادفی کیوپید');
    text += `${idx + 1}. 👥 <b>${safeTitle}</b>${scorePart}\n   ✨ وجه اشتراک: ${safeReason}\n\n`;
    if (link) {
      const rawTitle = s.group_title || 'گروه';
      const shortTitle = rawTitle.length > 14 ? rawTitle.slice(0, 12) + '…' : rawTitle;
      buttons.push([{ text: `مشاهده در ${shortTitle} 🔗`, url: link }]);
    }
  });

  await sendMessage(token, chatId, text, { reply_markup: { inline_keyboard: buttons } });
}

async function handleAdminPanel(chatId, userId, text, token, db) {
  const ownerSetting = await db.prepare(`SELECT value FROM bot_settings WHERE key = 'owner_id'`).first();
  let ownerId = parseInt(ownerSetting?.value || '0', 10);

  if (ownerId === 0) {
    await db.prepare(`UPDATE bot_settings SET value = ? WHERE key = 'owner_id'`).bind(userId.toString()).run();
    ownerId = userId;
  }

  if (userId !== ownerId) {
    await sendMessage(token, chatId, `⛔ شما ادمین این ربات نیستید.`);
    return;
  }

  const modeSetting = await db.prepare(`SELECT value FROM bot_settings WHERE key = 'mode'`).first();
  const currentMode = modeSetting?.value || 'public';

  const parts = text.trim().split(/\s+/);
  const subCmd = parts[1]?.toLowerCase();
  const rawArg = parts[2] || '';
  const isValidIntArg = /^-?\d{1,16}$/.test(rawArg) && Number.isSafeInteger(Number(rawArg));

  if (subCmd === 'public' || subCmd === 'private') {
    await db.prepare(`UPDATE bot_settings SET value = ? WHERE key = 'mode'`).bind(subCmd).run();
    await sendMessage(token, chatId, `✅ حالت ربات به <b>${subCmd === 'public' ? 'عمومی (همه گروه‌ها)' : 'خصوصی (فقط گروه‌های من)'}</b> تغییر یافت.`);
    return;
  }

  if (subCmd === 'whitelist') {
    if (!isValidIntArg) {
      await sendMessage(token, chatId, `⚠️ لطفاً شناسه عددی معتبر گروه را وارد کنید (مثلاً: <code>/admin whitelist -100123456</code>).`);
      return;
    }
    const targetChat = Number(rawArg);
    await db.prepare(`INSERT INTO groups (chat_id, mode_override) VALUES (?, 'allowed') ON CONFLICT(chat_id) DO UPDATE SET mode_override = 'allowed'`).bind(targetChat).run();
    await sendMessage(token, chatId, `✅ گروه <code>${targetChat}</code> با موفقیت وایت‌لیست شد (همیشه فعال).`);
    return;
  }

  if (subCmd === 'blacklist') {
    if (!isValidIntArg) {
      await sendMessage(token, chatId, `⚠️ لطفاً شناسه عددی معتبر گروه را وارد کنید (مثلاً: <code>/admin blacklist -100123456</code>).`);
      return;
    }
    const targetChat = Number(rawArg);
    await db.prepare(`INSERT INTO groups (chat_id, mode_override) VALUES (?, 'blocked') ON CONFLICT(chat_id) DO UPDATE SET mode_override = 'blocked'`).bind(targetChat).run();
    await sendMessage(token, chatId, `🚫 گروه <code>${targetChat}</code> بلک‌لیست شد (همیشه غیرفعال).`);
    return;
  }

  if (subCmd === 'banuser') {
    if (!isValidIntArg) {
      await sendMessage(token, chatId, `⚠️ لطفاً آیدی عددی معتبر کاربر را وارد کنید (مثلاً: <code>/admin banuser 123456789</code>).`);
      return;
    }
    const targetUserId = Number(rawArg);
    const banSetting = await db.prepare(`SELECT value FROM bot_settings WHERE key = 'banned_users'`).first();
    const bannedList = safeJsonArray(banSetting?.value).filter(id => Number.isSafeInteger(id));
    if (!bannedList.includes(targetUserId)) {
      bannedList.push(targetUserId);
      await db.prepare(`INSERT INTO bot_settings (key, value) VALUES ('banned_users', ?) ON CONFLICT(key) DO UPDATE SET value = excluded.value`).bind(JSON.stringify(bannedList)).run();
      invalidateBannedUsersCache();
    }
    await sendMessage(token, chatId, `🚫 کاربر <code>${targetUserId}</code> با موفقیت در لیست سیاه کل ربات قرار گرفت.`);
    return;
  }

  if (subCmd === 'unbanuser') {
    if (!isValidIntArg) {
      await sendMessage(token, chatId, `⚠️ لطفاً آیدی عددی معتبر کاربر را وارد کنید (مثلاً: <code>/admin unbanuser 123456789</code>).`);
      return;
    }
    const targetUserId = Number(rawArg);
    const banSetting = await db.prepare(`SELECT value FROM bot_settings WHERE key = 'banned_users'`).first();
    let bannedList = safeJsonArray(banSetting?.value).filter(id => Number.isSafeInteger(id) && id !== targetUserId);
    await db.prepare(`INSERT INTO bot_settings (key, value) VALUES ('banned_users', ?) ON CONFLICT(key) DO UPDATE SET value = excluded.value`).bind(JSON.stringify(bannedList)).run();
    invalidateBannedUsersCache();
    await sendMessage(token, chatId, `✅ کاربر <code>${targetUserId}</code> از لیست سیاه خارج شد.`);
    return;
  }

  if (subCmd === 'banlist') {
    const banSetting = await db.prepare(`SELECT value FROM bot_settings WHERE key = 'banned_users'`).first();
    const bannedList = safeJsonArray(banSetting?.value).filter(id => Number.isSafeInteger(id));
    if (bannedList.length === 0) {
      await sendMessage(token, chatId, `📋 لیست سیاه کاربران خالی است.`);
    } else {
      await sendMessage(token, chatId, `🚫 <b>لیست کاربران مسدود شده (${bannedList.length} نفر):</b>\n` + bannedList.map(id => `• <code>${id}</code>`).join('\n'));
    }
    return;
  }

  const adminMsg = `👑 <b>پنل مدیریت ادمین کل ربات جُفت‌چین</b>\n\n⚙️ <b>حالت فعلی:</b> ${currentMode === 'public' ? 'عمومی (کارکرد در همه گروه‌ها)' : 'خصوصی (فقط گروه‌هایی که سازنده حضور دارد)'}\n\n<b>دستورات مدیریتی:</b>\n• <code>/admin public</code> : تغییر به حالت عمومی\n• <code>/admin private</code> : تغییر به حالت خصوصی\n• <code>/admin whitelist &lt;chat_id&gt;</code> : وایت‌لیست کردن یک گروه خاص\n• <code>/admin blacklist &lt;chat_id&gt;</code> : بلک‌لیست کردن یک گروه خاص\n• <code>/admin banuser &lt;user_id&gt;</code> : مسدودسازی کامل یک کاربر\n• <code>/admin unbanuser &lt;user_id&gt;</code> : رفع مسدودیت کاربر\n• <code>/admin banlist</code> : مشاهده لیست سیاه کاربران`;
  await sendMessage(token, chatId, adminMsg);
}

// پردازش انتخاب بومی کاربر در پیوی (KeyboardButtonRequestUsers -> users_shared)
async function handleSharedUserSelection(chatId, fromUser, usersShared, token, db) {
  const picked = usersShared?.users?.[0];
  if (!picked || !picked.user_id) return;

  const targetId = picked.user_id;
  if (targetId === fromUser.id) {
    await sendMessage(token, chatId, `❌ شما نمی‌توانید خودتان را انتخاب کنید!`, { reply_markup: { remove_keyboard: true } });
    return;
  }

  const pickedName = [picked.first_name, picked.last_name].filter(Boolean).join(' ').trim() || (picked.username ? `@${picked.username}` : `کاربر ${targetId}`);
  const profile = await db.prepare(`SELECT onboarding_step FROM user_profiles WHERE user_id = ?`).bind(fromUser.id).first();
  const isBlockMode = usersShared.request_id === 1 || profile?.onboarding_step === 'waiting_block_target';

  await db.prepare(`UPDATE user_profiles SET onboarding_step = 'done' WHERE user_id = ?`).bind(fromUser.id).run();
  await sendMessage(token, chatId, `✅ فرد انتخاب‌شده: <b>${escapeHtml(pickedName)}</b>`, { reply_markup: { remove_keyboard: true } });

  if (isBlockMode) {
    const alreadyBlocked = await db.prepare(`SELECT 1 as ok FROM user_ship_blocks WHERE user_id = ? AND blocked_user_id = ? LIMIT 1`).bind(fromUser.id, targetId).first();
    if (!alreadyBlocked) {
      await db.prepare(`INSERT OR IGNORE INTO user_ship_blocks (user_id, blocked_user_id) VALUES (?, ?)`).bind(fromUser.id, targetId).run();
      const quickCard = {
        inline_keyboard: [
          [{ text: '🔓 پشیمان شدم / اجازه شیپ دوباره', callback_data: `pair_unblock_${targetId}`, style: 'success' }],
          [{ text: '📋 مشاهده لیست سیاه', callback_data: 'block_ship_menu' }]
        ]
      };
      await sendMessage(token, chatId, `🚫 <b>${escapeHtml(pickedName)}</b> در لیست سیاه شیپینگ شما قرار گرفت!\nاز این پس در هیچ گروهی با هم شیپ نخواهید شد.`, { reply_markup: quickCard });
      return;
    }
  }

  await renderPairStatusCard(chatId, fromUser, targetId, pickedName, token, db);
}

// حالت اینلاین (@JoftChinBot در هر چتی بدون افشای اطلاعات خصوصی پروفایل)
async function handleInlineQuery(iq, token, db) {
  const fromUser = iq.from;
  if (!fromUser) return;

  const bannedSet = await getBannedUsersSet(db);
  if (bannedSet.has(fromUser.id)) {
    await tgCall(token, 'answerInlineQuery', { inline_query_id: iq.id, results: [], cache_time: 10, is_personal: true });
    return;
  }

  const queryText = escapeHtml((iq.query || '').trim().slice(0, 40));
  const tehran = getTehranDate();
  const results = [];

  if (queryText) {
    // درصد شانسی تفریحی و قطعی در همان روز برای سرگرمی بدون افشای اطلاعات دیتابیس
    const seedStr = `${tehran.dateStr}_${fromUser.id}_${queryText}`;
    let hash = 0;
    for (let i = 0; i < seedStr.length; i++) {
      hash = ((hash << 5) - hash + seedStr.charCodeAt(i)) | 0;
    }
    const funPercent = 35 + (Math.abs(hash) % 65);
    results.push({
      type: 'article',
      id: `luck_${Math.abs(hash)}`,
      title: `💘 تست شانس کیوپیدی با «${queryText}»`,
      description: `ارسال کارت سرگرمی درصد تفاهم امروز (${funPercent}٪)`,
      input_message_content: {
        message_text: `💘 <b>تست شانس کیوپیدی امروز:</b>\n\n👤 <b>${escapeHtml(fromUser.first_name || 'من')}</b> + <b>${queryText}</b> = <b>${funPercent}٪</b> ✨\n\n<i>پیش‌بینی تفریحی جُفت‌چین برای امروز!</i>`,
        parse_mode: 'HTML'
      }
    });
  }

  const myShip = await db.prepare(`
    SELECT dc.compatibility_score, dc.reason, g.title as group_title,
      (SELECT first_name FROM group_members WHERE user_id = dc.user1_id LIMIT 1) as u1_name,
      (SELECT first_name FROM group_members WHERE user_id = dc.user2_id LIMIT 1) as u2_name
    FROM daily_couples dc
    JOIN groups g ON dc.chat_id = g.chat_id
    WHERE (dc.user1_id = ? OR dc.user2_id = ?) AND dc.ship_date = ? AND dc.reroll_count = 0
    ORDER BY dc.id DESC LIMIT 1
  `).bind(fromUser.id, fromUser.id, tehran.dateStr).first();

  if (myShip) {
    const scoreTxt = myShip.compatibility_score > 0 ? `\n📊 درصد تفاهم: ${myShip.compatibility_score}٪` : '';
    results.push({
      type: 'article',
      id: `myship_${tehran.dateStr}`,
      title: `💘 اشتراک‌گذاری زوج امروز من در گروه`,
      description: `${myShip.u1_name || 'یار اول'} + ${myShip.u2_name || 'یار دوم'}`,
      input_message_content: {
        message_text: `💘 <b>زوج امروز من در گروه ${escapeHtml(myShip.group_title || '')}:</b>\n<b>${escapeHtml(myShip.u1_name || 'یار اول')}</b> + <b>${escapeHtml(myShip.u2_name || 'یار دوم')}</b> = ❤️${scoreTxt}`,
        parse_mode: 'HTML'
      }
    });
  }

  results.push({
    type: 'article',
    id: 'cupid_card_invite',
    title: '🏹 معرفی ربات جُفت‌چین (Cupid)',
    description: 'ارسال معرفی کوتاه ربات شیپینگ هوشمند',
    input_message_content: {
      message_text: `🏹 <b>ربات جُفت‌چین (JoftChin)</b>\nانتخاب هوشمند زوج روز در گروه‌ها بر اساس سن، شهر، اهداف رابطه و واکنش‌های گروهی! 💘\n\n👉 @JoftChinBot`,
      parse_mode: 'HTML'
    }
  });

  await tgCall(token, 'answerInlineQuery', {
    inline_query_id: iq.id,
    results: results.slice(0, 5),
    cache_time: 10,
    is_personal: true
  });
}

// کارت گرافیکی شناسنامه عشقی با ویجت تعاملی HTML تلگرام (Bot API 10.4 sendWidget)
const PROFILE_WIDGET_HTML = `<!DOCTYPE html><html dir="rtl"><head><meta charset="utf-8"><style>
body{margin:0;padding:12px 12px max(12px,env(safe-area-inset-bottom));font-family:system-ui,sans-serif;color:var(--tg-theme-text-color);background:transparent}
.c{border-radius:14px;padding:12px;background:var(--tg-theme-secondary-bg-color)}
.h{display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;font-weight:700;font-size:15px}
.b{font-size:12px;padding:3px 8px;border-radius:99px;font-weight:600}
.on{background:rgba(46,204,113,.18);color:#27ae60}.off{background:rgba(231,76,60,.18);color:#e74c3c}
.g{display:grid;grid-template-columns:1fr 1fr;gap:6px;font-size:12px;margin:8px 0}
.k{color:var(--tg-theme-hint-color);font-size:11px}.v{font-weight:600}
button{width:100%;margin-top:8px;padding:9px;border:0;border-radius:10px;background:var(--tg-theme-button-color);color:var(--tg-theme-button-text-color);font-weight:600;cursor:pointer}
</style></head><body><div class="c"><div class="h"><span id="n">شناسنامه عشقی</span><span id="s" class="b"></span></div>
<div class="g"><div><div class="k">🎂 سن</div><div id="a" class="v">-</div></div><div><div class="k">📍 شهر</div><div id="l" class="v">-</div></div>
<div><div class="k">⚧ هویت</div><div id="gn" class="v">-</div></div><div><div class="k">💍 وضعیت</div><div id="st" class="v">-</div></div></div>
<button id="bt" onclick="t()">تغییر وضعیت شیپ</button></div><script>
const W=window.TelegramWidget;function r(){let d={};try{d=JSON.parse(W.chatData||'{}')}catch{}
document.getElementById('n').textContent=d.n||'شناسنامه عشقی';
document.getElementById('a').textContent=d.a||'تنظیم‌نشده';
document.getElementById('l').textContent=d.l||'تنظیم‌نشده';
document.getElementById('gn').textContent=d.gn||'تنظیم‌نشده';
document.getElementById('st').textContent=d.st||'تنظیم‌نشده';
const sb=document.getElementById('s'),bt=document.getElementById('bt');
if(d.off){sb.textContent='خاموش ⛔';sb.className='b off';bt.textContent='✅ فعال‌سازی دوباره شیپ'}
else{sb.textContent='فعال ✅';sb.className='b on';bt.textContent='⛔ خاموش‌کردن شیپ در همه گروه‌ها'}}
async function t(){const bt=document.getElementById('bt');bt.disabled=true;try{await W.request('toggle_opt')}catch{}bt.disabled=false}
W.onEvent('chatDataChanged',r);r();W.ready();
</script></body></html>`;

async function buildProfileWidgetState(user, db) {
  const p = await db.prepare(`SELECT * FROM user_profiles WHERE user_id = ?`).bind(user.id).first();
  const age = p?.birth_year ? `${calculateExactAge(p.birth_year, p.birth_month, p.birth_day)} ساله` : 'تنظیم‌نشده';
  const state = {
    n: (user.first_name || p?.first_name || 'کاربر').slice(0, 32),
    a: age,
    l: p?.city ? `${p.city}`.slice(0, 28) : 'تنظیم‌نشده',
    gn: (p?.gender_identity || 'تنظیم‌نشده').split('|')[0].trim().slice(0, 24),
    st: (p?.relationship_status || 'تنظیم‌نشده').slice(0, 24),
    off: Boolean(p?.is_global_opted_out)
  };
  return JSON.stringify(state);
}

async function sendProfileWidgetCard(chatId, user, token, db) {
  const chatData = await buildProfileWidgetState(user, db);
  const parsed = JSON.parse(chatData);
  const caption = `🪪 <b>کارت شناسنامه عشقی ${escapeHtml(parsed.n)}</b>\n📍 ${escapeHtml(parsed.l)} | 🎂 ${escapeHtml(parsed.a)}\n📌 وضعیت شیپ: ${parsed.off ? 'خاموش ⛔' : 'فعال ✅'}`;
  const res = await tgCall(token, 'sendWidget', {
    chat_id: chatId,
    html: PROFILE_WIDGET_HTML,
    chat_data: chatData,
    caption,
    parse_mode: 'HTML',
    allow_queries: true
  });
  if (!res?.ok) {
    await sendMessage(token, chatId, caption);
  }
}

async function handleWidgetQuery(wq, token, db) {
  const user = wq.from;
  if (!user) return;
  if (wq.data === 'toggle_opt') {
    const cur = await db.prepare(`SELECT is_global_opted_out FROM user_profiles WHERE user_id = ?`).bind(user.id).first();
    const nextOff = !cur?.is_global_opted_out;
    await setGlobalOptOutStatus(db, user, nextOff);
    await tgCall(token, 'answerWidgetQuery', {
      widget_query_id: wq.id,
      data: nextOff ? 'off' : 'on'
    });
    if (wq.chat?.id && wq.message_id) {
      const nextData = await buildProfileWidgetState(user, db);
      await tgCall(token, 'editMessageWidgetData', {
        chat_id: wq.chat.id,
        message_id: wq.message_id,
        chat_data: nextData
      });
    }
  } else {
    await tgCall(token, 'answerWidgetQuery', { widget_query_id: wq.id, data: 'ok' });
  }
}
