// src/telegram.ts
function escapeHtml(str) {
  if (!str)
    return "";
  return String(str).replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;").replace(/'/g, "&#039;");
}
function isUserBlockedBotError(err) {
  if (!err)
    return false;
  const msg = (err?.message || String(err || "")).toLowerCase();
  return msg.includes("bot was blocked by the user") || msg.includes("user is deactivated") || msg.includes("chat not found") || msg.includes("can't initiate conversation") || msg.includes("kicked from") || msg.includes("chat was deactivated") || msg.includes("have no rights to send a message");
}
var TelegramClient = class {
  constructor(botToken, fetchFn) {
    this.botToken = botToken;
    this.fetchFn = fetchFn;
    this.baseUrl = `https://api.telegram.org/bot${botToken}`;
  }
  baseUrl;
  async call(method, payload, attempt = 0) {
    const url = `${this.baseUrl}/${method}`;
    const controller = typeof AbortController !== "undefined" ? new AbortController() : null;
    const timeoutId = controller ? setTimeout(() => controller.abort(), 15e3) : null;
    try {
      const init = {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(payload),
        signal: controller?.signal
      };
      const response = this.fetchFn ? await this.fetchFn(url, init) : await fetch(url, init);
      const data = await response.json();
      if (!data.ok) {
        const retryAfter = data.parameters?.retry_after;
        if ((data.error_code === 429 || /Too Many Requests/i.test(data.description || "")) && retryAfter && retryAfter <= 6 && attempt < 2) {
          console.warn(`Telegram rate limit on [${method}], waiting ${retryAfter}s before auto-retry...`);
          await new Promise((resolve) => setTimeout(resolve, (retryAfter + 0.5) * 1e3));
          return await this.call(method, payload, attempt + 1);
        }
        console.error(`Telegram API error [${method}]:`, data.description, payload);
        throw new Error(`Telegram API [${method}] failed: ${data.description}`);
      }
      return data.result;
    } finally {
      if (timeoutId)
        clearTimeout(timeoutId);
    }
  }
  /**
   * دریافت مشخصات ربات (getMe)
   */
  async getMe() {
    return await this.call("getMe", {});
  }
  /**
   * ارسال پیام متنی
   */
  async sendMessage(chatId, text, options = {}) {
    const payload = {
      chat_id: chatId,
      text,
      parse_mode: options.parse_mode || "HTML",
      reply_markup: options.reply_markup,
      message_thread_id: options.message_thread_id
    };
    if (options.protect_content) {
      payload.protect_content = true;
    }
    const replyMid = options.reply_to_message_id || options.reply_parameters?.message_id;
    if (replyMid) {
      payload.reply_to_message_id = replyMid;
      payload.allow_sending_without_reply = true;
      payload.reply_parameters = {
        message_id: replyMid,
        allow_sending_without_reply: true
      };
    }
    if (options.disable_web_page_preview !== void 0) {
      payload.disable_web_page_preview = options.disable_web_page_preview;
      if (options.disable_web_page_preview) {
        payload.link_preview_options = { is_disabled: true };
      }
    }
    try {
      return await this.call("sendMessage", payload);
    } catch (err) {
      if ((payload.reply_to_message_id || payload.reply_parameters) && err?.message && /message to be replied not found/i.test(err.message)) {
        delete payload.reply_to_message_id;
        delete payload.reply_parameters;
        delete payload.allow_sending_without_reply;
        return await this.call("sendMessage", payload);
      }
      throw err;
    }
  }
  /**
   * کپی پیام (انتقال انواع مدیا، متن، ویس و... بدون هدر فوروارد)
   */
  async copyMessage(chatId, fromChatId, messageId, options = {}) {
    const payload = {
      chat_id: chatId,
      from_chat_id: fromChatId,
      message_id: messageId,
      caption: options.caption,
      parse_mode: options.parse_mode || "HTML",
      reply_markup: options.reply_markup,
      message_thread_id: options.message_thread_id
    };
    if (options.protect_content) {
      payload.protect_content = true;
    }
    const replyMid = options.reply_to_message_id || options.reply_parameters?.message_id;
    if (replyMid) {
      payload.reply_to_message_id = replyMid;
      payload.allow_sending_without_reply = true;
      payload.reply_parameters = {
        message_id: replyMid,
        allow_sending_without_reply: true
      };
    }
    try {
      return await this.call("copyMessage", payload);
    } catch (err) {
      if ((payload.reply_to_message_id || payload.reply_parameters) && err?.message && /message to be replied not found/i.test(err.message)) {
        delete payload.reply_to_message_id;
        delete payload.reply_parameters;
        delete payload.allow_sending_without_reply;
        return await this.call("copyMessage", payload);
      }
      throw err;
    }
  }
  /**
   * کپی گروهی پیام‌ها (ارسال آلبوم‌های چندرسانه‌ای اسلایدی - Telegram Bot API 7.0+)
   */
  async copyMessages(chatId, fromChatId, messageIds, options = {}) {
    const payload = {
      chat_id: chatId,
      from_chat_id: fromChatId,
      message_ids: messageIds,
      message_thread_id: options.message_thread_id
    };
    if (options.protect_content) {
      payload.protect_content = true;
    }
    const replyMid = options.reply_to_message_id || options.reply_parameters?.message_id;
    if (replyMid) {
      payload.reply_to_message_id = replyMid;
      payload.allow_sending_without_reply = true;
      payload.reply_parameters = {
        message_id: replyMid,
        allow_sending_without_reply: true
      };
    }
    try {
      return await this.call("copyMessages", payload);
    } catch (err) {
      if ((payload.reply_parameters || payload.reply_to_message_id) && err?.message && /message to be replied not found/i.test(err.message)) {
        delete payload.reply_parameters;
        delete payload.reply_to_message_id;
        delete payload.allow_sending_without_reply;
        return await this.call("copyMessages", payload);
      }
      throw err;
    }
  }
  /**
   * ویرایش متن پیام قبلی
   */
  async editMessageText(chatId, messageId, text, options = {}) {
    const payload = {
      chat_id: chatId,
      message_id: messageId,
      text,
      parse_mode: options.parse_mode || "HTML",
      reply_markup: options.reply_markup
    };
    if (options.disable_web_page_preview !== void 0) {
      payload.disable_web_page_preview = options.disable_web_page_preview;
      if (options.disable_web_page_preview) {
        payload.link_preview_options = { is_disabled: true };
      }
    }
    return await this.call("editMessageText", payload);
  }
  /**
   * ویرایش کپشن رسانه قبلی
   */
  async editMessageCaption(chatId, messageId, caption, options = {}) {
    return await this.call("editMessageCaption", {
      chat_id: chatId,
      message_id: messageId,
      caption,
      parse_mode: options.parse_mode || "HTML",
      reply_markup: options.reply_markup
    });
  }
  /**
   * ویرایش دکمه‌های شیشه‌ای یک پیام
   */
  async editMessageReplyMarkup(chatId, messageId, replyMarkup) {
    return await this.call("editMessageReplyMarkup", {
      chat_id: chatId,
      message_id: messageId,
      reply_markup: replyMarkup
    });
  }
  /**
   * حذف یک پیام
   */
  async deleteMessage(chatId, messageId) {
    try {
      return await this.call("deleteMessage", { chat_id: chatId, message_id: messageId });
    } catch (e) {
      console.warn("deleteMessage failed or already deleted", e);
      return false;
    }
  }
  /**
   * ثبت ری‌اکشن به پیام (Telegram Bot API 7.0+)
   */
  async setMessageReaction(chatId, messageId, reactions, isBig = false) {
    try {
      return await this.call("setMessageReaction", {
        chat_id: chatId,
        message_id: messageId,
        reaction: reactions,
        is_big: isBig
      });
    } catch (e) {
      console.warn("setMessageReaction failed:", e);
      return false;
    }
  }
  /**
   * پاسخ به دکمه‌های شیشه‌ای اینلاین
   */
  async answerCallbackQuery(callbackQueryId, text, showAlert = false) {
    return await this.call("answerCallbackQuery", {
      callback_query_id: callbackQueryId,
      text,
      show_alert: showAlert
    });
  }
  /**
   * ساخت تاپیک اختصاصی در سوپرگروه دارای Forum
   */
  async createForumTopic(chatId, name) {
    return await this.call("createForumTopic", {
      chat_id: chatId,
      name
    });
  }
  /**
   * ویرایش نام تاپیک در سوپرگروه دارای Forum
   */
  async editForumTopic(chatId, messageThreadId, name) {
    try {
      await this.call("editForumTopic", {
        chat_id: chatId,
        message_thread_id: messageThreadId,
        name: name.slice(0, 128)
      });
      return true;
    } catch (e) {
      console.warn("Failed to edit forum topic:", e);
      return false;
    }
  }
  /**
   * دریافت تعداد اعضای گروه (برای بررسی امنیت و تعداد اعضای غریبه)
   */
  async getChatMemberCount(chatId) {
    try {
      return await this.call("getChatMemberCount", { chat_id: chatId });
    } catch (e) {
      console.warn("getChatMemberCount failed:", e);
      return 2;
    }
  }
  /**
   * دریافت اطلاعات عضویت کاربر در گروه (جهت تایید ادمین/مالک بودن)
   */
  async getChatMember(chatId, userId) {
    return await this.call("getChatMember", { chat_id: chatId, user_id: userId });
  }
  /**
   * دریافت اطلاعات چت یا سوپرگروه (جهت بررسی وضعیت Forum و تاپیک‌ها)
   */
  async getChat(chatId) {
    return await this.call("getChat", { chat_id: chatId });
  }
  /**
   * تنظیم منوی دستورات رسمی تلگرام (setMyCommands)
   */
  async setMyCommands(commands, scope = { type: "default" }) {
    return await this.call("setMyCommands", {
      commands,
      scope
    });
  }
  /**
   * تنظیمات برنامه‌نویسی ربات (فعال‌سازی تاپیک در پی‌وی و نوار کناری - Bot API 10.5)
   */
  async setMySettings(settings) {
    try {
      return await this.call("setMySettings", settings);
    } catch (e) {
      console.warn("setMySettings failed:", e);
      return false;
    }
  }
  /**
   * پاسخ به جستجوی اینلاین (@bot) برای ارسال کارت لینک ناشناس
   */
  async answerInlineQuery(inlineQueryId, results, options = {}) {
    return await this.call("answerInlineQuery", {
      inline_query_id: inlineQueryId,
      results,
      cache_time: options.cache_time ?? 10,
      is_personal: options.is_personal ?? true
    });
  }
  /**
   * ثبت وبهوک در سرورهای تلگرام
   */
  async setWebhook(url, secretToken) {
    return await this.call("setWebhook", {
      url,
      secret_token: secretToken,
      allowed_updates: ["message", "edited_message", "callback_query", "message_reaction", "inline_query", "my_chat_member"]
    });
  }
};

// src/db.ts
var ALLOWED_MEDIA_FILTER_FIELDS = /* @__PURE__ */ new Set([
  "allow_photo",
  "allow_video",
  "allow_voice",
  "allow_video_note",
  "allow_audio",
  "allow_document",
  "allow_sticker",
  "allow_web_preview",
  "allow_links",
  "allow_forward"
]);
var Database = class {
  constructor(db) {
    this.db = db;
  }
  /**
   * ساخت خودکار تمام جداول و ایندکس‌های دیتابیس D1 همراه با اصلاح و ارتقای بدون تخریب
   */
  async initTables(forceReset = false) {
    const stmts = [
      `CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        user_id_hash TEXT NOT NULL UNIQUE,
        encrypted_tg_id TEXT NOT NULL,
        nickname TEXT NOT NULL,
        link_token TEXT NOT NULL UNIQUE,
        is_link_active INTEGER NOT NULL DEFAULT 1,
        is_vacation INTEGER NOT NULL DEFAULT 0,
        delivery_mode TEXT NOT NULL DEFAULT 'direct',
        is_banned INTEGER NOT NULL DEFAULT 0,
        is_bot_blocked INTEGER NOT NULL DEFAULT 0,
        protect_content INTEGER NOT NULL DEFAULT 0,
        private_topics_enabled INTEGER NOT NULL DEFAULT 0,
        personal_rate_limit INTEGER NOT NULL DEFAULT 0,
        delivery_destination TEXT NOT NULL DEFAULT 'pv',
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        last_active DATETIME DEFAULT CURRENT_TIMESTAMP
      )`,
      `CREATE INDEX IF NOT EXISTS idx_users_link_token ON users(link_token)`,
      `CREATE INDEX IF NOT EXISTS idx_users_user_id_hash ON users(user_id_hash)`,
      `CREATE TABLE IF NOT EXISTS media_filters (
        user_id_hash TEXT PRIMARY KEY,
        allow_photo INTEGER NOT NULL DEFAULT 1,
        allow_video INTEGER NOT NULL DEFAULT 1,
        allow_voice INTEGER NOT NULL DEFAULT 1,
        allow_video_note INTEGER NOT NULL DEFAULT 1,
        allow_audio INTEGER NOT NULL DEFAULT 1,
        allow_document INTEGER NOT NULL DEFAULT 1,
        allow_sticker INTEGER NOT NULL DEFAULT 1,
        allow_web_preview INTEGER NOT NULL DEFAULT 1,
        allow_links INTEGER NOT NULL DEFAULT 1,
        allow_forward INTEGER NOT NULL DEFAULT 1,
        FOREIGN KEY(user_id_hash) REFERENCES users(user_id_hash) ON DELETE CASCADE
      )`,
      `CREATE TABLE IF NOT EXISTS conversations (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        user1_hash TEXT NOT NULL,
        user2_hash TEXT NOT NULL,
        last_message_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        is_active_for_user1 INTEGER NOT NULL DEFAULT 1,
        is_active_for_user2 INTEGER NOT NULL DEFAULT 1,
        UNIQUE(user1_hash, user2_hash)
      )`,
      `CREATE INDEX IF NOT EXISTS idx_conv_u1 ON conversations(user1_hash)`,
      `CREATE INDEX IF NOT EXISTS idx_conv_u2 ON conversations(user2_hash)`,
      `CREATE TABLE IF NOT EXISTS user_notes (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        owner_hash TEXT NOT NULL,
        target_hash TEXT NOT NULL,
        note_text TEXT,
        admin_alias TEXT,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        UNIQUE(owner_hash, target_hash)
      )`,
      `CREATE TABLE IF NOT EXISTS blocks (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        blocker_hash TEXT NOT NULL,
        blocked_hash TEXT NOT NULL,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        UNIQUE(blocker_hash, blocked_hash)
      )`,
      `CREATE INDEX IF NOT EXISTS idx_blocks_pair ON blocks(blocker_hash, blocked_hash)`,
      `CREATE TABLE IF NOT EXISTS message_mappings (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        src_chat_hash TEXT NOT NULL,
        src_msg_id INTEGER NOT NULL,
        dest_chat_hash TEXT NOT NULL,
        dest_msg_id INTEGER NOT NULL,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP
      )`,
      `CREATE INDEX IF NOT EXISTS idx_msg_map_src ON message_mappings(src_chat_hash, src_msg_id)`,
      `CREATE INDEX IF NOT EXISTS idx_msg_map_dest ON message_mappings(dest_chat_hash, dest_msg_id)`,
      `CREATE TABLE IF NOT EXISTS message_mappings_v2 (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        src_chat_id INTEGER NOT NULL,
        src_msg_id INTEGER NOT NULL,
        dest_chat_id INTEGER NOT NULL,
        dest_msg_id INTEGER NOT NULL,
        context_type TEXT NOT NULL DEFAULT 'direct',
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP
      )`,
      `CREATE INDEX IF NOT EXISTS idx_mmv2_src ON message_mappings_v2(src_chat_id, src_msg_id)`,
      `CREATE INDEX IF NOT EXISTS idx_mmv2_dest ON message_mappings_v2(dest_chat_id, dest_msg_id)`,
      `CREATE TABLE IF NOT EXISTS processed_updates (
        update_id INTEGER PRIMARY KEY,
        processed_at DATETIME DEFAULT CURRENT_TIMESTAMP
      )`,
      `CREATE TABLE IF NOT EXISTS user_groups (
        user_hash TEXT PRIMARY KEY,
        group_id INTEGER NOT NULL,
        is_active INTEGER NOT NULL DEFAULT 1,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP
      )`,
      `CREATE TABLE IF NOT EXISTS forum_topics (
        recipient_hash TEXT NOT NULL,
        sender_hash TEXT NOT NULL,
        topic_id INTEGER NOT NULL,
        group_id INTEGER NOT NULL,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        PRIMARY KEY(recipient_hash, sender_hash, group_id)
      )`,
      `CREATE TABLE IF NOT EXISTS message_queue (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        recipient_hash TEXT NOT NULL,
        sender_hash TEXT NOT NULL,
        from_chat_id INTEGER NOT NULL,
        message_id INTEGER NOT NULL,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP
      )`,
      `CREATE TABLE IF NOT EXISTS pending_peek_messages (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        recipient_hash TEXT NOT NULL,
        sender_hash TEXT NOT NULL,
        sender_tg_id INTEGER NOT NULL,
        message_id INTEGER NOT NULL,
        sender_token TEXT NOT NULL,
        reply_to_msg_id INTEGER DEFAULT NULL,
        text_content TEXT DEFAULT NULL,
        caption_content TEXT DEFAULT NULL,
        status TEXT NOT NULL DEFAULT 'pending',
        claim_token TEXT DEFAULT NULL,
        claimed_at INTEGER DEFAULT NULL,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP
      )`,
      `CREATE INDEX IF NOT EXISTS idx_peek_target ON pending_peek_messages(recipient_hash, sender_hash)`,
      `CREATE INDEX IF NOT EXISTS idx_peek_token ON pending_peek_messages(recipient_hash, sender_token)`,
      `CREATE INDEX IF NOT EXISTS idx_peek_claim ON pending_peek_messages(recipient_hash, status, claimed_at)`,
      `CREATE TABLE IF NOT EXISTS system_settings (
        key TEXT PRIMARY KEY,
        value TEXT NOT NULL
      )`,
      `CREATE TABLE IF NOT EXISTS rate_limits (
        sender_hash TEXT NOT NULL,
        target_hash TEXT NOT NULL,
        window_minute INTEGER NOT NULL,
        count INTEGER NOT NULL DEFAULT 1,
        PRIMARY KEY(sender_hash, target_hash, window_minute)
      )`,
      `CREATE TABLE IF NOT EXISTS media_group_buffer (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        media_group_id TEXT NOT NULL,
        sender_hash TEXT NOT NULL,
        recipient_hash TEXT NOT NULL,
        from_chat_id INTEGER NOT NULL,
        message_id INTEGER NOT NULL,
        reply_to_msg_id INTEGER DEFAULT NULL,
        created_at INTEGER NOT NULL
      )`,
      `CREATE INDEX IF NOT EXISTS idx_mg_id ON media_group_buffer(media_group_id)`,
      `CREATE TABLE IF NOT EXISTS burst_message_buffer (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        sender_hash TEXT NOT NULL,
        recipient_hash TEXT NOT NULL,
        sender_tg_id INTEGER NOT NULL,
        message_id INTEGER NOT NULL,
        reply_to_msg_id INTEGER DEFAULT NULL,
        created_at INTEGER NOT NULL
      )`,
      `CREATE INDEX IF NOT EXISTS idx_burst_msg ON burst_message_buffer(sender_hash, recipient_hash, message_id)`,
      `CREATE TABLE IF NOT EXISTS user_locks (
        user_hash TEXT PRIMARY KEY,
        locked_until INTEGER NOT NULL
      )`,
      `CREATE TABLE IF NOT EXISTS random_chat_queue (
        user_hash TEXT PRIMARY KEY,
        created_at INTEGER NOT NULL
      )`,
      `CREATE TABLE IF NOT EXISTS random_chat_sessions (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        user1_hash TEXT NOT NULL,
        user2_hash TEXT NOT NULL,
        status TEXT NOT NULL DEFAULT 'active',
        created_at INTEGER NOT NULL,
        ended_at INTEGER DEFAULT NULL
      )`,
      `CREATE INDEX IF NOT EXISTS idx_rcs_u1 ON random_chat_sessions(user1_hash, status)`,
      `CREATE INDEX IF NOT EXISTS idx_rcs_u2 ON random_chat_sessions(user2_hash, status)`,
      `CREATE TABLE IF NOT EXISTS random_chat_blocks (
        blocker_hash TEXT NOT NULL,
        blocked_hash TEXT NOT NULL,
        created_at INTEGER NOT NULL,
        PRIMARY KEY(blocker_hash, blocked_hash)
      )`,
      `CREATE INDEX IF NOT EXISTS idx_rcb_pair ON random_chat_blocks(blocker_hash, blocked_hash)`
    ];
    for (const sql of stmts) {
      await this.db.prepare(sql).run();
    }
    try {
      await this.db.prepare("ALTER TABLE users ADD COLUMN delivery_destination TEXT NOT NULL DEFAULT 'pv'").run().catch(() => {
      });
      await this.db.prepare("ALTER TABLE users ADD COLUMN is_bot_blocked INTEGER NOT NULL DEFAULT 0").run().catch(() => {
      });
      await this.db.prepare("ALTER TABLE users ADD COLUMN protect_content INTEGER NOT NULL DEFAULT 0").run().catch(() => {
      });
      await this.db.prepare("ALTER TABLE users ADD COLUMN private_topics_enabled INTEGER NOT NULL DEFAULT 0").run().catch(() => {
      });
      await this.db.prepare("ALTER TABLE users ADD COLUMN topic_title_style TEXT NOT NULL DEFAULT 'default'").run().catch(() => {
      });
      await this.db.prepare("ALTER TABLE users ADD COLUMN custom_topic_template TEXT DEFAULT NULL").run().catch(() => {
      });
      await this.db.prepare("ALTER TABLE media_filters ADD COLUMN allow_links INTEGER NOT NULL DEFAULT 1").run().catch(() => {
      });
      await this.db.prepare("ALTER TABLE media_filters ADD COLUMN allow_forward INTEGER NOT NULL DEFAULT 1").run().catch(() => {
      });
      await this.db.prepare("ALTER TABLE pending_peek_messages ADD COLUMN reply_to_msg_id INTEGER DEFAULT NULL").run().catch(() => {
      });
      await this.db.prepare("ALTER TABLE pending_peek_messages ADD COLUMN text_content TEXT DEFAULT NULL").run().catch(() => {
      });
      await this.db.prepare("ALTER TABLE pending_peek_messages ADD COLUMN caption_content TEXT DEFAULT NULL").run().catch(() => {
      });
      await this.db.prepare("ALTER TABLE pending_peek_messages ADD COLUMN status TEXT NOT NULL DEFAULT 'pending'").run().catch(() => {
      });
      await this.db.prepare("ALTER TABLE pending_peek_messages ADD COLUMN claim_token TEXT DEFAULT NULL").run().catch(() => {
      });
      await this.db.prepare("ALTER TABLE pending_peek_messages ADD COLUMN claimed_at INTEGER DEFAULT NULL").run().catch(() => {
      });
    } catch (e) {
    }
    return await this.getExistingTables();
  }
  /**
   * دریافت لیست جدول‌های موجود در دیتابیس
   */
  async getExistingTables() {
    const res = await this.db.prepare("SELECT name FROM sqlite_master WHERE type='table' ORDER BY name").all();
    return (res.results || []).map((r) => r.name);
  }
  /**
   * دریافت اطلاعات کاربر با استفاده از هش شناسه
   */
  async getUserByHash(hash) {
    return await this.db.prepare("SELECT * FROM users WHERE user_id_hash = ?").bind(hash).first();
  }
  /**
   * دریافت اطلاعات کاربر با استفاده از شناسه عددی داخلی (برای دکمه‌های امن بدون افشای link_token)
   */
  async getUserById(id) {
    return await this.db.prepare("SELECT * FROM users WHERE id = ?").bind(id).first();
  }
  /**
   * بازیابی کاربر از مرجع دکمه (پشتیبانی همزمان از شناسه داخلی u<id> و توکن قدیمی)
   */
  async resolveTargetUser(ref) {
    if (!ref)
      return null;
    if (/^u\d+$/.test(ref)) {
      const id = parseInt(ref.slice(1), 10);
      if (!isNaN(id)) {
        const byId = await this.getUserById(id);
        if (byId)
          return byId;
      }
    }
    return await this.getUserByLinkToken(ref);
  }
  /**
   * دریافت اطلاعات کاربر با استفاده از توکن لینک اختصاصی (پشتیبانی از جستجوی حساس نبودن به حروف بزرگ/کوچک)
   */
  async getUserByLinkToken(token) {
    return await this.db.prepare("SELECT * FROM users WHERE link_token = ? COLLATE NOCASE").bind(token).first();
  }
  /**
   * بررسی یکتایی و در دسترس بودن توکن لینک دلخواه (حساس به حروف بزرگ و کوچک نباشد)
   */
  async isCustomTokenAvailable(token, excludeUserHash) {
    if (excludeUserHash) {
      const existing2 = await this.db.prepare("SELECT id FROM users WHERE link_token = ? COLLATE NOCASE AND user_id_hash != ?").bind(token, excludeUserHash).first();
      return !existing2;
    }
    const existing = await this.db.prepare("SELECT id FROM users WHERE link_token = ? COLLATE NOCASE").bind(token).first();
    return !existing;
  }
  /**
   * ثبت و تغییر لینک دلخواه اختصاصی برای کاربر
   */
  async updateCustomLinkToken(hash, newToken) {
    await this.db.prepare("UPDATE users SET link_token = ?, is_link_active = 1 WHERE user_id_hash = ?").bind(newToken, hash).run();
  }
  /**
   * ایجاد کاربر جدید به همراه فیلترهای رسانه پیش‌فرض
   */
  async createUser(hash, encryptedId, nickname, linkToken, deliveryMode = "direct", deliveryDestination = "pv") {
    const insertRes = await this.db.prepare(
      `INSERT INTO users (user_id_hash, encrypted_tg_id, nickname, link_token, delivery_mode, delivery_destination)
         VALUES (?, ?, ?, ?, ?, ?)`
    ).bind(hash, encryptedId, nickname, linkToken, deliveryMode, deliveryDestination).run();
    await this.db.prepare(
      `INSERT OR IGNORE INTO media_filters (user_id_hash, allow_photo, allow_video, allow_voice, allow_video_note, allow_audio, allow_document, allow_sticker, allow_web_preview, allow_links, allow_forward)
         VALUES (?, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1)`
    ).bind(hash).run();
    const createdUser = await this.getUserByHash(hash);
    if (createdUser) {
      if (!nickname || nickname.startsWith("#\u06A9\u0627\u0631\u0628\u0631_") || nickname.startsWith("\u06A9\u0627\u0631\u0628\u0631_")) {
        const uniqueId = createdUser.id > 0 ? createdUser.id : insertRes?.meta?.last_row_id || 1;
        const uniqueNickname = `#\u06A9\u0627\u0631\u0628\u0631_${1e3 + uniqueId}`;
        if (createdUser.nickname !== uniqueNickname) {
          await this.updateNickname(hash, uniqueNickname);
          createdUser.nickname = uniqueNickname;
        }
      }
      return createdUser;
    }
    return await this.getUserByHash(hash);
  }
  /**
   * تغییر لقب کاربر
   */
  async updateNickname(hash, newNickname) {
    await this.db.prepare("UPDATE users SET nickname = ?, last_active = CURRENT_TIMESTAMP WHERE user_id_hash = ?").bind(newNickname, hash).run();
  }
  /**
   * تغییر و بازتولید توکن لینک اختصاصی (لینک قبلی باطل می‌شود)
   */
  async regenerateLinkToken(hash, newToken) {
    await this.db.prepare("UPDATE users SET link_token = ?, is_link_active = 1 WHERE user_id_hash = ?").bind(newToken, hash).run();
  }
  /**
   * تغییر وضعیت فعال بودن لینک اختصاصی
   */
  async toggleLinkActive(hash, active) {
    await this.db.prepare("UPDATE users SET is_link_active = ? WHERE user_id_hash = ?").bind(active ? 1 : 0, hash).run();
  }
  /**
   * تغییر وضعیت حالت استراحت (Vacation Mode)
   */
  async toggleVacation(hash) {
    const user = await this.getUserByHash(hash);
    if (!user)
      return false;
    const nextState = user.is_vacation === 1 ? 0 : 1;
    await this.db.prepare("UPDATE users SET is_vacation = ? WHERE user_id_hash = ?").bind(nextState, hash).run();
    return nextState === 1;
  }
  /**
   * تغییر حالت تحویل پیام (مستقیم یا پیش‌نمایش با تایید خوانده شدن)
   */
  async setDeliveryMode(hash, mode) {
    await this.db.prepare("UPDATE users SET delivery_mode = ? WHERE user_id_hash = ?").bind(mode, hash).run();
  }
  /**
   * تعیین محدودیت پیام در دقیقه اختصاصی برای کاربر (0 = خاموش)
   */
  async setPersonalRateLimit(hash, limit) {
    await this.db.prepare("UPDATE users SET personal_rate_limit = ? WHERE user_id_hash = ?").bind(limit, hash).run();
  }
  /**
   * بن یا آنبن سراسری کاربر توسط ادمین
   */
  async setGlobalBan(hash, banned) {
    await this.db.prepare("UPDATE users SET is_banned = ? WHERE user_id_hash = ?").bind(banned ? 1 : 0, hash).run();
  }
  async setGlobalBanByToken(token, banned) {
    const user = await this.getUserByLinkToken(token);
    if (!user)
      return false;
    await this.setGlobalBan(user.user_id_hash, banned);
    return true;
  }
  async setDeliveryDestination(hash, destination) {
    await this.db.prepare("UPDATE users SET delivery_destination = ? WHERE user_id_hash = ?").bind(destination, hash).run();
  }
  async getDeliveryDestination(hash) {
    const user = await this.getUserByHash(hash);
    return user?.delivery_destination || "pv";
  }
  async getTopicTitleStyle(userHash) {
    const user = await this.getUserByHash(userHash);
    return user?.topic_title_style || "default";
  }
  async setTopicTitleStyle(userHash, style) {
    await this.db.prepare("UPDATE users SET topic_title_style = ? WHERE user_id_hash = ?").bind(style, userHash).run();
  }
  async getCustomTopicTemplate(userHash) {
    const user = await this.getUserByHash(userHash);
    return user?.custom_topic_template || null;
  }
  async setCustomTopicTemplate(userHash, template) {
    await this.db.prepare("UPDATE users SET custom_topic_template = ? WHERE user_id_hash = ?").bind(template, userHash).run();
  }
  async setUserBotBlocked(userHash, blocked) {
    await this.db.prepare("UPDATE users SET is_bot_blocked = ? WHERE user_id_hash = ?").bind(blocked ? 1 : 0, userHash).run();
  }
  async setProtectContent(userHash, enabled) {
    await this.db.prepare("UPDATE users SET protect_content = ? WHERE user_id_hash = ?").bind(enabled ? 1 : 0, userHash).run();
  }
  async setPrivateTopicsEnabled(userHash, enabled) {
    await this.db.prepare("UPDATE users SET private_topics_enabled = ? WHERE user_id_hash = ?").bind(enabled ? 1 : 0, userHash).run();
  }
  // ----------------- فیلترهای رسانه -----------------
  async getMediaFilters(hash) {
    const row = await this.db.prepare("SELECT * FROM media_filters WHERE user_id_hash = ?").bind(hash).first();
    if (!row) {
      await this.db.prepare("INSERT OR IGNORE INTO media_filters (user_id_hash) VALUES (?)").bind(hash).run();
      return {
        user_id_hash: hash,
        allow_photo: 1,
        allow_video: 1,
        allow_voice: 1,
        allow_video_note: 1,
        allow_audio: 1,
        allow_document: 1,
        allow_sticker: 1,
        allow_web_preview: 1,
        allow_links: 1,
        allow_forward: 1
      };
    }
    return row;
  }
  async toggleMediaFilter(hash, field) {
    if (!ALLOWED_MEDIA_FILTER_FIELDS.has(String(field))) {
      throw new Error(`Invalid media filter field: ${String(field)}`);
    }
    const filters = await this.getMediaFilters(hash);
    const currentValue = filters[field] ?? 1;
    const newValue = currentValue === 1 ? 0 : 1;
    await this.db.prepare(`UPDATE media_filters SET ${String(field)} = ? WHERE user_id_hash = ?`).bind(newValue, hash).run();
    return newValue === 1;
  }
  // ----------------- مسدودسازی (بلاک) -----------------
  async isBlocked(blockerHash, blockedHash) {
    const row = await this.db.prepare("SELECT 1 FROM blocks WHERE blocker_hash = ? AND blocked_hash = ?").bind(blockerHash, blockedHash).first();
    return !!row;
  }
  async addBlock(blockerHash, blockedHash) {
    await this.db.prepare("INSERT OR IGNORE INTO blocks (blocker_hash, blocked_hash) VALUES (?, ?)").bind(blockerHash, blockedHash).run();
  }
  async removeBlock(blockerHash, blockedHash) {
    await this.db.prepare("DELETE FROM blocks WHERE blocker_hash = ? AND blocked_hash = ?").bind(blockerHash, blockedHash).run();
  }
  // ----------------- یادداشت‌های خصوصی و نام‌گذاری ادمین -----------------
  async getNote(ownerHash, targetHash) {
    return await this.db.prepare("SELECT * FROM user_notes WHERE owner_hash = ? AND target_hash = ?").bind(ownerHash, targetHash).first();
  }
  async saveNote(ownerHash, targetHash, noteText) {
    await this.db.prepare(
      `INSERT INTO user_notes (owner_hash, target_hash, note_text, updated_at)
         VALUES (?, ?, ?, CURRENT_TIMESTAMP)
         ON CONFLICT(owner_hash, target_hash) DO UPDATE SET note_text = excluded.note_text, updated_at = CURRENT_TIMESTAMP`
    ).bind(ownerHash, targetHash, noteText).run();
  }
  async saveAdminAlias(ownerHash, targetHash, alias) {
    await this.db.prepare(
      `INSERT INTO user_notes (owner_hash, target_hash, admin_alias, updated_at)
         VALUES (?, ?, ?, CURRENT_TIMESTAMP)
         ON CONFLICT(owner_hash, target_hash) DO UPDATE SET admin_alias = excluded.admin_alias, updated_at = CURRENT_TIMESTAMP`
    ).bind(ownerHash, targetHash, alias).run();
  }
  async deleteNote(ownerHash, targetHash) {
    await this.db.prepare(
      `UPDATE user_notes
         SET note_text = NULL, updated_at = CURRENT_TIMESTAMP
         WHERE owner_hash = ? AND target_hash = ?`
    ).bind(ownerHash, targetHash).run();
    await this.db.prepare(
      `DELETE FROM user_notes
         WHERE owner_hash = ? AND target_hash = ? AND note_text IS NULL AND admin_alias IS NULL`
    ).bind(ownerHash, targetHash).run();
  }
  // ----------------- تاریخچه مکالمات و مخاطبین -----------------
  async recordConversation(u1, u2) {
    const [first, second] = u1 < u2 ? [u1, u2] : [u2, u1];
    await this.db.prepare(
      `INSERT INTO conversations (user1_hash, user2_hash, last_message_at, is_active_for_user1, is_active_for_user2)
         VALUES (?, ?, CURRENT_TIMESTAMP, 1, 1)
         ON CONFLICT(user1_hash, user2_hash) DO UPDATE SET last_message_at = CURRENT_TIMESTAMP, is_active_for_user1 = 1, is_active_for_user2 = 1`
    ).bind(first, second).run();
  }
  async getContactsForUser(userHash) {
    const rows = await this.db.prepare(
      `SELECT user1_hash, user2_hash FROM conversations
         WHERE (user1_hash = ? AND is_active_for_user1 = 1)
            OR (user2_hash = ? AND is_active_for_user2 = 1)
         ORDER BY last_message_at DESC LIMIT 30`
    ).bind(userHash, userHash).all();
    return (rows.results || []).map((r) => r.user1_hash === userHash ? r.user2_hash : r.user1_hash);
  }
  async addContactManual(ownerHash, targetHash) {
    await this.recordConversation(ownerHash, targetHash);
  }
  async deleteContact(userHash, targetHash) {
    const [first, second] = userHash < targetHash ? [userHash, targetHash] : [targetHash, userHash];
    if (userHash === first) {
      await this.db.prepare("UPDATE conversations SET is_active_for_user1 = 0 WHERE user1_hash = ? AND user2_hash = ?").bind(first, second).run();
    } else {
      await this.db.prepare("UPDATE conversations SET is_active_for_user2 = 0 WHERE user1_hash = ? AND user2_hash = ?").bind(first, second).run();
    }
  }
  async deleteContactByToken(userHash, targetToken) {
    const targetUser = await this.getUserByLinkToken(targetToken);
    if (!targetUser)
      return;
    await this.deleteContact(userHash, targetUser.user_id_hash);
  }
  async clearAllContacts(userHash) {
    await this.db.prepare("UPDATE conversations SET is_active_for_user1 = 0 WHERE user1_hash = ?").bind(userHash).run();
    await this.db.prepare("UPDATE conversations SET is_active_for_user2 = 0 WHERE user2_hash = ?").bind(userHash).run();
  }
  /**
   * مسدودسازی و بستن تمامی چت‌های باز قبلی مخاطبین با این کاربر
   * هنگام ابطال لینک با گزینه «بستن چت‌های قبلی»
   */
  async invalidateActiveChatsForUser(userHash) {
    const now = Date.now();
    await this.setSetting(`link_revoked_at:${userHash}`, String(now));
    await this.db.prepare("UPDATE conversations SET is_active_for_user1 = 0, is_active_for_user2 = 0 WHERE user1_hash = ? OR user2_hash = ?").bind(userHash, userHash).run();
  }
  // ----------------- نگاشت پیام‌ها جهت ویرایش، حذف و ری‌اکشن -----------------
  async saveMessageMapping(srcChatHash, srcMsgId, destChatHash, destMsgId) {
    await this.db.prepare(
      `INSERT INTO message_mappings (src_chat_hash, src_msg_id, dest_chat_hash, dest_msg_id)
         VALUES (?, ?, ?, ?)`
    ).bind(srcChatHash, srcMsgId, destChatHash, destMsgId).run();
  }
  async getMappingBySource(srcChatHash, srcMsgId) {
    return await this.db.prepare(
      "SELECT dest_chat_hash, dest_msg_id FROM message_mappings WHERE src_chat_hash = ? AND src_msg_id = ? ORDER BY id DESC LIMIT 1"
    ).bind(srcChatHash, srcMsgId).first();
  }
  async getMappingByDest(destChatHash, destMsgId) {
    return await this.db.prepare(
      "SELECT src_chat_hash, src_msg_id FROM message_mappings WHERE dest_chat_hash = ? AND dest_msg_id = ?"
    ).bind(destChatHash, destMsgId).first();
  }
  async getMappingByDestMsgId(destMsgId) {
    return await this.db.prepare(
      "SELECT src_chat_hash, src_msg_id, dest_chat_hash FROM message_mappings WHERE dest_msg_id = ?"
    ).bind(destMsgId).first();
  }
  async deleteMappingBySource(srcChatHash, srcMsgId) {
    const mapping = await this.getMappingBySource(srcChatHash, srcMsgId);
    if (mapping) {
      await this.db.prepare("DELETE FROM message_mappings WHERE src_chat_hash = ? AND src_msg_id = ?").bind(srcChatHash, srcMsgId).run();
    }
    return mapping;
  }
  /**
   * دریافت و حذف تمامی نگاشت‌های پیام‌های ارسالی فرستنده (هم پیام اصلی و هم عنوان و پیش‌نمایش)
   */
  async getAllMappingsBySource(srcChatHash, srcMsgId) {
    const res = await this.db.prepare(
      "SELECT dest_chat_hash, dest_msg_id FROM message_mappings WHERE src_chat_hash = ? AND src_msg_id = ?"
    ).bind(srcChatHash, srcMsgId).all();
    await this.db.prepare("DELETE FROM message_mappings WHERE src_chat_hash = ? AND src_msg_id = ?").bind(srcChatHash, srcMsgId).run();
    return res.results || [];
  }
  // ----------------- نگاشت پیام‌ها V2 (شناسه مستقیم چت و پیام تلگرام) -----------------
  async saveMessageMappingV2(srcChatId, srcMsgId, destChatId, destMsgId, contextType = "direct") {
    await this.db.prepare(
      `INSERT INTO message_mappings_v2 (src_chat_id, src_msg_id, dest_chat_id, dest_msg_id, context_type)
         VALUES (?, ?, ?, ?, ?)`
    ).bind(srcChatId, srcMsgId, destChatId, destMsgId, contextType).run();
  }
  async getMappingV2BySource(srcChatId, srcMsgId) {
    return await this.db.prepare(
      "SELECT * FROM message_mappings_v2 WHERE src_chat_id = ? AND src_msg_id = ? ORDER BY id DESC LIMIT 1"
    ).bind(srcChatId, srcMsgId).first();
  }
  async getMappingV2ByDest(destChatId, destMsgId) {
    return await this.db.prepare(
      "SELECT * FROM message_mappings_v2 WHERE dest_chat_id = ? AND dest_msg_id = ? ORDER BY id DESC LIMIT 1"
    ).bind(destChatId, destMsgId).first();
  }
  async getAllMappingsV2BySource(srcChatId, srcMsgId) {
    const res = await this.db.prepare("SELECT * FROM message_mappings_v2 WHERE src_chat_id = ? AND src_msg_id = ?").bind(srcChatId, srcMsgId).all();
    return res.results || [];
  }
  async deleteMappingV2BySource(srcChatId, srcMsgId) {
    await this.db.prepare("DELETE FROM message_mappings_v2 WHERE src_chat_id = ? AND src_msg_id = ?").bind(srcChatId, srcMsgId).run();
  }
  // ----------------- پیام‌های پیش‌نمایش (Peek Mode) -----------------
  async addPendingPeek(recipientHash, senderHash, senderTgId, messageId, senderToken, replyToMsgId, textContent, captionContent) {
    await this.db.prepare(
      `INSERT INTO pending_peek_messages (recipient_hash, sender_hash, sender_tg_id, message_id, sender_token, reply_to_msg_id, text_content, caption_content)
         VALUES (?, ?, ?, ?, ?, ?, ?, ?)`
    ).bind(
      recipientHash,
      senderHash,
      senderTgId,
      messageId,
      senderToken,
      replyToMsgId || null,
      textContent || null,
      captionContent || null
    ).run();
  }
  async getPendingPeeks(recipientHash, senderHash) {
    const rows = await this.db.prepare(
      "SELECT * FROM pending_peek_messages WHERE recipient_hash = ? AND sender_hash = ? ORDER BY id ASC"
    ).bind(recipientHash, senderHash).all();
    return rows.results || [];
  }
  async clearPendingPeeks(recipientHash, senderHash) {
    const peeks = await this.getPendingPeeks(recipientHash, senderHash);
    if (peeks.length > 0) {
      await this.db.prepare("DELETE FROM pending_peek_messages WHERE recipient_hash = ? AND sender_hash = ?").bind(recipientHash, senderHash).run();
    }
    return peeks;
  }
  async popNextPendingPeek(recipientHash, senderHash) {
    const row = await this.db.prepare("SELECT * FROM pending_peek_messages WHERE recipient_hash = ? AND sender_hash = ? ORDER BY id ASC LIMIT 1").bind(recipientHash, senderHash).first();
    if (row) {
      await this.db.prepare("DELETE FROM pending_peek_messages WHERE id = ?").bind(row.id).run();
    }
    return row;
  }
  async getPendingPeeksByToken(recipientHash, senderToken) {
    const now = Date.now();
    const expiry = now - 3e4;
    const rows = await this.db.prepare(
      `SELECT * FROM pending_peek_messages
         WHERE recipient_hash = ? AND sender_token = ?
           AND (status = 'pending' OR (status = 'claimed' AND (claimed_at IS NULL OR claimed_at < ?)))
         ORDER BY id ASC`
    ).bind(recipientHash, senderToken, expiry).all();
    return rows.results || [];
  }
  async clearPendingPeeksByToken(recipientHash, senderToken) {
    const peeks = await this.getPendingPeeksByToken(recipientHash, senderToken);
    if (peeks.length > 0) {
      await this.db.prepare("DELETE FROM pending_peek_messages WHERE recipient_hash = ? AND sender_token = ?").bind(recipientHash, senderToken).run();
    }
    return peeks;
  }
  async claimNextPendingPeekByToken(recipientHash, senderToken, claimTimeoutMs = 3e4) {
    const now = Date.now();
    const expiry = now - claimTimeoutMs;
    const candidate = await this.db.prepare(
      `SELECT * FROM pending_peek_messages
         WHERE recipient_hash = ? AND sender_token = ?
           AND (status = 'pending' OR (status = 'claimed' AND (claimed_at IS NULL OR claimed_at < ?)))
         ORDER BY id ASC LIMIT 1`
    ).bind(recipientHash, senderToken, expiry).first();
    if (!candidate)
      return null;
    const claimToken = Math.random().toString(36).slice(2) + Date.now().toString(36);
    const updateRes = await this.db.prepare(
      `UPDATE pending_peek_messages
         SET status = 'claimed', claim_token = ?, claimed_at = ?
         WHERE id = ? AND (status = 'pending' OR (status = 'claimed' AND (claimed_at IS NULL OR claimed_at < ?)))`
    ).bind(claimToken, now, candidate.id, expiry).run();
    if (!updateRes.meta || updateRes.meta.changes === 0) {
      return null;
    }
    return {
      row: { ...candidate, status: "claimed", claim_token: claimToken, claimed_at: now },
      claimToken
    };
  }
  async completePendingPeek(id, claimToken) {
    if (claimToken) {
      await this.db.prepare("DELETE FROM pending_peek_messages WHERE id = ? AND claim_token = ?").bind(id, claimToken).run();
    } else {
      await this.db.prepare("DELETE FROM pending_peek_messages WHERE id = ?").bind(id).run();
    }
  }
  async releasePendingPeekClaim(id, claimToken) {
    if (claimToken) {
      await this.db.prepare("UPDATE pending_peek_messages SET status = 'pending', claim_token = NULL, claimed_at = NULL WHERE id = ? AND claim_token = ?").bind(id, claimToken).run();
    } else {
      await this.db.prepare("UPDATE pending_peek_messages SET status = 'pending', claim_token = NULL, claimed_at = NULL WHERE id = ?").bind(id).run();
    }
  }
  async claimAllPendingPeeksByToken(recipientHash, senderToken, claimTimeoutMs = 3e4) {
    const now = Date.now();
    const expiry = now - claimTimeoutMs;
    const candidates = await this.db.prepare(
      `SELECT * FROM pending_peek_messages
         WHERE recipient_hash = ? AND sender_token = ?
           AND (status = 'pending' OR (status = 'claimed' AND (claimed_at IS NULL OR claimed_at < ?)))
         ORDER BY id ASC`
    ).bind(recipientHash, senderToken, expiry).all();
    const results = [];
    for (const c of candidates.results || []) {
      const claimToken = Math.random().toString(36).slice(2) + Date.now().toString(36);
      const updateRes = await this.db.prepare(
        `UPDATE pending_peek_messages
           SET status = 'claimed', claim_token = ?, claimed_at = ?
           WHERE id = ? AND (status = 'pending' OR (status = 'claimed' AND (claimed_at IS NULL OR claimed_at < ?)))`
      ).bind(claimToken, now, c.id, expiry).run();
      if (updateRes.meta && updateRes.meta.changes > 0) {
        results.push({
          row: { ...c, status: "claimed", claim_token: claimToken, claimed_at: now },
          claimToken
        });
      }
    }
    return results;
  }
  async popNextPendingPeekByToken(recipientHash, senderToken) {
    const claimed = await this.claimNextPendingPeekByToken(recipientHash, senderToken);
    if (!claimed)
      return null;
    await this.completePendingPeek(claimed.row.id, claimed.claimToken);
    return claimed.row;
  }
  async deletePendingPeekByMessageId(senderHash, messageId) {
    await this.db.prepare("DELETE FROM pending_peek_messages WHERE sender_hash = ? AND message_id = ?").bind(senderHash, messageId).run();
  }
  async isMessagePendingPeek(senderHash, messageId) {
    const row = await this.db.prepare("SELECT id FROM pending_peek_messages WHERE sender_hash = ? AND message_id = ? LIMIT 1").bind(senderHash, messageId).first();
    return !!row;
  }
  async updatePendingPeekContent(senderHash, messageId, textContent, captionContent) {
    await this.db.prepare(
      `UPDATE pending_peek_messages SET text_content = ?, caption_content = ?
         WHERE sender_hash = ? AND message_id = ?`
    ).bind(textContent || null, captionContent || null, senderHash, messageId).run();
  }
  // ----------------- گروه‌های متصل‌شده کاربران و تاپیک‌های فروم -----------------
  async connectUserGroup(userHash, groupId) {
    await this.db.prepare(
      `INSERT INTO user_groups (user_hash, group_id, is_active)
         VALUES (?, ?, 1)
         ON CONFLICT(user_hash) DO UPDATE SET group_id = excluded.group_id, is_active = 1`
    ).bind(userHash, groupId).run();
  }
  async getUserConnectedGroup(userHash) {
    return await this.db.prepare("SELECT group_id, is_active FROM user_groups WHERE user_hash = ?").bind(userHash).first();
  }
  async getUserByConnectedGroupId(groupId) {
    return await this.db.prepare("SELECT user_hash FROM user_groups WHERE group_id = ? AND is_active = 1").bind(groupId).first();
  }
  async disconnectUserGroup(userHash) {
    await this.db.prepare("UPDATE user_groups SET is_active = 0 WHERE user_hash = ?").bind(userHash).run();
  }
  async getForumTopic(recipientHash, senderHash, groupId) {
    const row = await this.db.prepare(
      "SELECT topic_id FROM forum_topics WHERE recipient_hash = ? AND sender_hash = ? AND group_id = ?"
    ).bind(recipientHash, senderHash, groupId).first();
    return row ? row.topic_id : null;
  }
  async saveForumTopic(recipientHash, senderHash, topicId, groupId) {
    await this.db.prepare(
      `INSERT INTO forum_topics (recipient_hash, sender_hash, topic_id, group_id)
         VALUES (?, ?, ?, ?)
         ON CONFLICT(recipient_hash, sender_hash, group_id) DO UPDATE SET topic_id = excluded.topic_id`
    ).bind(recipientHash, senderHash, topicId, groupId).run();
  }
  async getTopicMapping(groupId, topicId) {
    return await this.db.prepare(
      "SELECT recipient_hash, sender_hash FROM forum_topics WHERE group_id = ? AND topic_id = ?"
    ).bind(groupId, topicId).first();
  }
  /**
   * دریافت تمامی تاپیک‌هایی که یک کاربر خاص در آن‌ها به عنوان فرستنده پیام است (جهت تغییر نام تاپیک با تغییر لقب)
   */
  async getForumTopicsBySender(senderHash) {
    const res = await this.db.prepare("SELECT * FROM forum_topics WHERE sender_hash = ?").bind(senderHash).all();
    return res.results || [];
  }
  /**
   * دریافت تاپیک مرتبط با یک زوج گیرنده و فرستنده (جهت تغییر نام تاپیک با تنظیم نام دلخواه)
   */
  async getForumTopicForPair(recipientHash, senderHash) {
    return await this.db.prepare("SELECT * FROM forum_topics WHERE recipient_hash = ? AND sender_hash = ? LIMIT 1").bind(recipientHash, senderHash).first();
  }
  /**
   * دریافت تمامی تاپیک‌های فعال یک کاربر گیرنده (جهت تغییر دسته‌جمعی فرمت عناوین تاپیک‌ها)
   */
  async getForumTopicsByRecipient(recipientHash, groupId) {
    if (groupId) {
      const res2 = await this.db.prepare("SELECT * FROM forum_topics WHERE recipient_hash = ? AND group_id = ?").bind(recipientHash, groupId).all();
      return res2.results || [];
    }
    const res = await this.db.prepare("SELECT * FROM forum_topics WHERE recipient_hash = ?").bind(recipientHash).all();
    return res.results || [];
  }
  /**
   * حذف تاپیک ذخیره‌شده مرتبط با یک فرستنده و گیرنده
   */
  async deleteForumTopic(recipientHash, senderHash, groupId) {
    if (groupId) {
      await this.db.prepare("DELETE FROM forum_topics WHERE recipient_hash = ? AND sender_hash = ? AND group_id = ?").bind(recipientHash, senderHash, groupId).run();
    } else {
      await this.db.prepare("DELETE FROM forum_topics WHERE recipient_hash = ? AND sender_hash = ?").bind(recipientHash, senderHash).run();
    }
  }
  // ----------------- صف پیام‌های حالت استراحت -----------------
  async queueMessage(recipientHash, senderHash, fromChatId, messageId) {
    await this.db.prepare(
      `INSERT INTO message_queue (recipient_hash, sender_hash, from_chat_id, message_id)
         VALUES (?, ?, ?, ?)`
    ).bind(recipientHash, senderHash, fromChatId, messageId).run();
  }
  async getAndClearQueuedMessages(recipientHash) {
    const rows = await this.db.prepare("SELECT * FROM message_queue WHERE recipient_hash = ? ORDER BY id ASC").bind(recipientHash).all();
    if (rows.results && rows.results.length > 0) {
      await this.db.prepare("DELETE FROM message_queue WHERE recipient_hash = ?").bind(recipientHash).run();
    }
    return rows.results || [];
  }
  async getQueuedMessages(recipientHash) {
    const rows = await this.db.prepare("SELECT * FROM message_queue WHERE recipient_hash = ? ORDER BY id ASC").bind(recipientHash).all();
    return rows.results || [];
  }
  async deleteQueuedMessage(id) {
    await this.db.prepare("DELETE FROM message_queue WHERE id = ?").bind(id).run();
  }
  // ----------------- آمار و مدیریت ادمین -----------------
  async getAllUsersCount() {
    const res = await this.db.prepare("SELECT COUNT(*) as count FROM users").first();
    return res?.count || 0;
  }
  async getMessagesCount() {
    const res = await this.db.prepare("SELECT COUNT(*) as count FROM message_mappings").first();
    return res?.count || 0;
  }
  async getBannedUsersCount() {
    const res = await this.db.prepare("SELECT COUNT(*) as count FROM users WHERE is_banned = 1").first();
    return res?.count || 0;
  }
  async getBannedUsers(offset = 0, limit = 15) {
    const res = await this.db.prepare("SELECT * FROM users WHERE is_banned = 1 LIMIT ? OFFSET ?").bind(limit, offset).all();
    return res.results || [];
  }
  async getAllUsersEncryptedIds() {
    const res = await this.db.prepare("SELECT encrypted_tg_id FROM users WHERE is_banned = 0 AND (is_bot_blocked IS NULL OR is_bot_blocked = 0)").all();
    return (res.results || []).map((r) => r.encrypted_tg_id);
  }
  async getRandomChatStats() {
    const q = await this.db.prepare("SELECT COUNT(*) as count FROM random_chat_queue").first();
    const s = await this.db.prepare("SELECT COUNT(*) as count FROM random_chat_sessions WHERE status = 'active'").first();
    return {
      queueCount: q?.count || 0,
      activeSessionsCount: s?.count || 0
    };
  }
  /**
   * پاکسازی خودکار رکوردهای منقضی‌شده بدون دست زدن به اطلاعات کاربران
   */
  async cleanupExpiredRecords() {
    const minWindowToKeep = Math.floor((Date.now() - 2 * 60 * 60 * 1e3) / 6e4);
    await this.db.prepare("DELETE FROM processed_updates WHERE processed_at < datetime('now', '-2 days')").run().catch(() => {
    });
    await this.db.prepare("DELETE FROM rate_limits WHERE window_minute < ?").bind(minWindowToKeep).run().catch(() => {
    });
    await this.db.prepare("DELETE FROM user_locks WHERE locked_until < ?").bind(Date.now() - 6e4).run().catch(() => {
    });
  }
  // ----------------- تنظیمات سراسری سیستم -----------------
  async getSetting(key, defaultVal = "") {
    const row = await this.db.prepare("SELECT value FROM system_settings WHERE key = ?").bind(key).first();
    return row ? row.value : defaultVal;
  }
  async setSetting(key, value) {
    await this.db.prepare(
      `INSERT INTO system_settings (key, value) VALUES (?, ?)
         ON CONFLICT(key) DO UPDATE SET value = excluded.value`
    ).bind(key, value).run();
  }
  async getBotMode() {
    const mode = await this.getSetting("bot_mode", "public");
    return mode === "admin_only" ? "admin_only" : "public";
  }
  async setBotMode(mode) {
    await this.setSetting("bot_mode", mode);
  }
  // ----------------- سپر ضد اسپم و ریت لیمیت -----------------
  async checkRateLimit(senderHash, targetHash, maxPerMinute) {
    if (maxPerMinute <= 0)
      return true;
    const currentMinute = Math.floor(Date.now() / 6e4);
    const res = await this.db.prepare(
      `INSERT INTO rate_limits (sender_hash, target_hash, window_minute, count)
         VALUES (?, ?, ?, 1)
         ON CONFLICT(sender_hash, target_hash, window_minute) DO UPDATE SET count = count + 1
         RETURNING count`
    ).bind(senderHash, targetHash, currentMinute).first();
    const newCount = res?.count ?? 1;
    return newCount <= maxPerMinute;
  }
  // ----------------- یکتایی و جلوگیری از پردازش تکراری وب‌هوک‌ها -----------------
  async isUpdateProcessed(updateId) {
    const row = await this.db.prepare("SELECT 1 FROM processed_updates WHERE update_id = ?").bind(updateId).first();
    return !!row;
  }
  async markUpdateProcessed(updateId) {
    await this.db.prepare("INSERT OR IGNORE INTO processed_updates (update_id) VALUES (?)").bind(updateId).run();
  }
  async isUserBanned(userHash) {
    const user = await this.getUserByHash(userHash);
    return user ? user.is_banned === 1 : false;
  }
  async banUser(userHash) {
    await this.db.prepare("UPDATE users SET is_banned = 1 WHERE user_id_hash = ?").bind(userHash).run();
  }
  async unbanUser(userHash) {
    await this.db.prepare("UPDATE users SET is_banned = 0 WHERE user_id_hash = ?").bind(userHash).run();
  }
  // ----------------- بافر آلبوم‌های رسانه‌ای چندتایی (Media Group Albums) -----------------
  async addToMediaGroupBuffer(mediaGroupId, senderHash, recipientHash, fromChatId, messageId, replyToMsgId) {
    await this.db.prepare(
      `INSERT INTO media_group_buffer (media_group_id, sender_hash, recipient_hash, from_chat_id, message_id, reply_to_msg_id, created_at)
         VALUES (?, ?, ?, ?, ?, ?, ?)`
    ).bind(mediaGroupId, senderHash, recipientHash, fromChatId, messageId, replyToMsgId || null, Date.now()).run();
  }
  async getMediaGroupBuffer(mediaGroupId) {
    const res = await this.db.prepare("SELECT * FROM media_group_buffer WHERE media_group_id = ? ORDER BY message_id ASC").bind(mediaGroupId).all();
    return res.results || [];
  }
  async clearMediaGroupBuffer(mediaGroupId) {
    const items = await this.getMediaGroupBuffer(mediaGroupId);
    if (items.length > 0) {
      await this.db.prepare("DELETE FROM media_group_buffer WHERE media_group_id = ?").bind(mediaGroupId).run();
    }
    return items;
  }
  async getMediaGroupBufferCount(mediaGroupId) {
    const res = await this.db.prepare("SELECT COUNT(*) as count FROM media_group_buffer WHERE media_group_id = ?").bind(mediaGroupId).first();
    return res?.count || 0;
  }
  // ----------------- قفل توالی هوشمند پیام‌ها برای پردازش‌های متوالی -----------------
  async acquireUserLock(userHash, waitTimeoutMs = 1500) {
    const now = Date.now();
    const expiry = now + waitTimeoutMs;
    await this.db.prepare("DELETE FROM user_locks WHERE user_hash = ? AND locked_until < ?").bind(userHash, now).run().catch(() => {
    });
    try {
      await this.db.prepare("INSERT INTO user_locks (user_hash, locked_until) VALUES (?, ?)").bind(userHash, expiry).run();
      return true;
    } catch {
      return false;
    }
  }
  async releaseUserLock(userHash) {
    await this.db.prepare("DELETE FROM user_locks WHERE user_hash = ?").bind(userHash).run().catch(() => {
    });
  }
  // ----------------- تنظیمات قالب پیام‌های دریافتی -----------------
  async getMessageHeaderSettings(userHash) {
    const keys = [
      `hdr_alias:${userHash}`,
      `hdr_nick:${userHash}`,
      `hdr_date:${userHash}`
    ];
    const rows = await this.db.prepare("SELECT key, value FROM system_settings WHERE key IN (?, ?, ?)").bind(keys[0], keys[1], keys[2]).all();
    const map = /* @__PURE__ */ new Map();
    for (const r of rows.results || []) {
      map.set(r.key, r.value);
    }
    return {
      show_alias: (map.get(keys[0]) ?? "true") === "true",
      show_nickname: (map.get(keys[1]) ?? "true") === "true",
      show_note: true,
      show_date: (map.get(keys[2]) ?? "false") === "true"
    };
  }
  /**
   * دریافت لیست مخاطبین همراه با نام انتخابی به صورت یکجا (جلوگیری از کوئری‌های تکراری)
   */
  async getContactsWithNotes(userHash, limit = 20) {
    const contactHashes = (await this.getContactsForUser(userHash)).slice(0, limit);
    if (contactHashes.length === 0)
      return [];
    const [users, notes] = await Promise.all([
      Promise.all(contactHashes.map((h) => this.getUserByHash(h))),
      Promise.all(contactHashes.map((h) => this.getNote(userHash, h)))
    ]);
    const out = [];
    for (let i = 0; i < contactHashes.length; i++) {
      const u = users[i];
      if (!u)
        continue;
      out.push({ user: u, alias: notes[i]?.admin_alias || null });
    }
    return out;
  }
  async setMessageHeaderSetting(userHash, key, value) {
    await this.setSetting(`hdr_${key}:${userHash}`, value ? "true" : "false");
  }
  // ----------------- بافر هوشمند ارسال پیام‌های ترتیبی و فورواردی (Burst Delivery Queue) -----------------
  async addBurstMessage(senderHash, recipientHash, senderTgId, messageId, replyToMsgId) {
    await this.db.prepare(
      `INSERT INTO burst_message_buffer (sender_hash, recipient_hash, sender_tg_id, message_id, reply_to_msg_id, created_at)
         VALUES (?, ?, ?, ?, ?, ?)`
    ).bind(senderHash, recipientHash, senderTgId, messageId, replyToMsgId || null, Date.now()).run();
  }
  async getBurstMessages(senderHash, recipientHash) {
    const res = await this.db.prepare(
      "SELECT * FROM burst_message_buffer WHERE sender_hash = ? AND recipient_hash = ? ORDER BY message_id ASC"
    ).bind(senderHash, recipientHash).all();
    return res.results || [];
  }
  async clearBurstMessages(senderHash, recipientHash, maxMessageId) {
    if (maxMessageId !== void 0) {
      await this.db.prepare("DELETE FROM burst_message_buffer WHERE sender_hash = ? AND recipient_hash = ? AND message_id <= ?").bind(senderHash, recipientHash, maxMessageId).run();
    } else {
      await this.db.prepare("DELETE FROM burst_message_buffer WHERE sender_hash = ? AND recipient_hash = ?").bind(senderHash, recipientHash).run();
    }
  }
  async getBurstMessageCount(senderHash, recipientHash) {
    const res = await this.db.prepare(
      "SELECT COUNT(*) as count FROM burst_message_buffer WHERE sender_hash = ? AND recipient_hash = ?"
    ).bind(senderHash, recipientHash).first();
    return res?.count || 0;
  }
  /**
   * دریافت مدت‌زمان تاخیر صف ضد به‌هم‌ریختگی پیام‌های فورواردی (پیش‌فرض ۰ ثانیه = خاموش/ارسال فوری)
   */
  async getBurstDelaySetting(userHash) {
    const val = await this.getSetting(`burst_delay:${userHash}`, "0");
    const parsed = parseInt(val, 10);
    return isNaN(parsed) || parsed < 0 ? 0 : parsed;
  }
  /**
   * تنظیم مدت‌زمان تاخیر صف پیام‌های فورواردی برای کاربر
   */
  async setBurstDelaySetting(userHash, seconds) {
    await this.setSetting(`burst_delay:${userHash}`, String(Math.max(0, seconds)));
  }
  /**
   * بررسی فعال بودن قابلیت چت تصادفی در کل ربات توسط ادمین
   */
  async isGlobalRandomChatEnabled() {
    const val = await this.getSetting("global_random_chat_enabled", "1");
    return val === "1";
  }
  /**
   * تنظیم فعال/غیرفعال بودن سراسری چت تصادفی توسط ادمین
   */
  async setGlobalRandomChatEnabled(enabled) {
    await this.setSetting("global_random_chat_enabled", enabled ? "1" : "0");
  }
  /**
   * بررسی فعال بودن چت تصادفی برای کاربر مشخص (پیش‌فرض غیرفعال)
   */
  async isUserRandomChatEnabled(userHash) {
    const val = await this.getSetting(`random_chat_enabled:${userHash}`, "0");
    return val === "1";
  }
  /**
   * تغییر وضعیت فعال/غیرفعال بودن چت تصادفی برای کاربر
   */
  async setUserRandomChatEnabled(userHash, enabled) {
    await this.setSetting(`random_chat_enabled:${userHash}`, enabled ? "1" : "0");
    if (!enabled) {
      await this.removeFromRandomQueue(userHash);
      await this.endRandomSession(userHash);
    }
  }
  /**
   * اضافه کردن کاربر به صف انتظار چت تصادفی
   */
  async addToRandomQueue(userHash) {
    const now = Date.now();
    await this.db.prepare(
      `INSERT INTO random_chat_queue (user_hash, created_at)
         VALUES (?, ?)
         ON CONFLICT(user_hash) DO UPDATE SET created_at = ?`
    ).bind(userHash, now, now).run();
  }
  /**
   * حذف کاربر از صف انتظار چت تصادفی
   */
  async removeFromRandomQueue(userHash) {
    await this.db.prepare("DELETE FROM random_chat_queue WHERE user_hash = ?").bind(userHash).run();
  }
  /**
   * آیا کاربر در حال حاضر در صف چت تصادفی منتظر است؟
   */
  async isInRandomQueue(userHash) {
    const r = await this.db.prepare("SELECT 1 FROM random_chat_queue WHERE user_hash = ? LIMIT 1").bind(userHash).first();
    return !!r;
  }
  /**
   * جستجوی هم‌صحبت واجد شرایط از صف چت تصادفی
   */
  async findRandomPartner(userHash) {
    const res = await this.db.prepare(
      `SELECT q.user_hash
         FROM random_chat_queue q
         WHERE q.user_hash != ?
           AND NOT EXISTS (
             SELECT 1 FROM blocks b
             WHERE (b.blocker_hash = ? AND b.blocked_hash = q.user_hash)
                OR (b.blocker_hash = q.user_hash AND b.blocked_hash = ?)
           )
           AND NOT EXISTS (
             SELECT 1 FROM random_chat_blocks rcb
             WHERE (rcb.blocker_hash = ? AND rcb.blocked_hash = q.user_hash)
                OR (rcb.blocker_hash = q.user_hash AND rcb.blocked_hash = ?)
           )
         ORDER BY q.created_at ASC
         LIMIT 1`
    ).bind(userHash, userHash, userHash, userHash, userHash).first();
    return res?.user_hash || null;
  }
  /**
   * شروع و ایجاد سشن چت تصادفی بین دو کاربر
   */
  async startRandomSession(user1Hash, user2Hash) {
    const now = Date.now();
    await this.removeFromRandomQueue(user1Hash);
    await this.removeFromRandomQueue(user2Hash);
    const res = await this.db.prepare(
      `INSERT INTO random_chat_sessions (user1_hash, user2_hash, status, created_at)
         VALUES (?, ?, 'active', ?)`
    ).bind(user1Hash, user2Hash, now).run();
    await this.setSetting(`active_random_partner:${user1Hash}`, user2Hash);
    await this.setSetting(`active_random_partner:${user2Hash}`, user1Hash);
    await this.setSetting(`state:${user1Hash}`, `target:${user2Hash}`);
    await this.setSetting(`last_target:${user1Hash}`, user2Hash);
    await this.setSetting(`state:${user2Hash}`, `target:${user1Hash}`);
    await this.setSetting(`last_target:${user2Hash}`, user1Hash);
    await this.setSetting(`session_time:${user1Hash}:${user2Hash}`, String(now));
    await this.setSetting(`session_time:${user2Hash}:${user1Hash}`, String(now));
    return res.meta?.last_row_id || 1;
  }
  /**
   * دریافت هم‌صحبت فعال در چت تصادفی
   */
  async getActiveRandomPartner(userHash) {
    const partner = await this.getSetting(`active_random_partner:${userHash}`);
    return partner && partner.length > 0 ? partner : null;
  }
  /**
   * پایان دادن به چت تصادفی فعال
   */
  async endRandomSession(userHash) {
    const partnerHash = await this.getActiveRandomPartner(userHash);
    const now = Date.now();
    await this.db.prepare(
      `UPDATE random_chat_sessions
         SET status = 'ended', ended_at = ?
         WHERE (user1_hash = ? OR user2_hash = ?) AND status = 'active'`
    ).bind(now, userHash, userHash).run();
    await this.setSetting(`active_random_partner:${userHash}`, "");
    if (partnerHash) {
      await this.setSetting(`active_random_partner:${partnerHash}`, "");
      const [pState, pLast] = await Promise.all([
        this.getSetting(`state:${partnerHash}`),
        this.getSetting(`last_target:${partnerHash}`)
      ]);
      if (pState === `target:${userHash}`) {
        await this.setSetting(`state:${partnerHash}`, "");
      }
      if (pLast === userHash) {
        await this.setSetting(`last_target:${partnerHash}`, "");
      }
    }
    const [myState, myLast] = await Promise.all([
      this.getSetting(`state:${userHash}`),
      this.getSetting(`last_target:${userHash}`)
    ]);
    if (partnerHash && myState === `target:${partnerHash}`) {
      await this.setSetting(`state:${userHash}`, "");
    }
    if (partnerHash && myLast === partnerHash) {
      await this.setSetting(`last_target:${userHash}`, "");
    }
    return { partnerHash };
  }
  /**
   * مسدودسازی هم‌صحبت تصادفی (بلاک دائمی و عدم پیشنهاد مجدد)
   */
  async blockRandomPartner(userHash, partnerHash) {
    const now = Date.now();
    await this.db.prepare(
      `INSERT INTO random_chat_blocks (blocker_hash, blocked_hash, created_at)
         VALUES (?, ?, ?)
         ON CONFLICT(blocker_hash, blocked_hash) DO NOTHING`
    ).bind(userHash, partnerHash, now).run();
    await this.addBlock(userHash, partnerHash);
    await this.endRandomSession(userHash);
  }
};
function formatPersianDateTime(date = /* @__PURE__ */ new Date()) {
  try {
    const formatted = new Intl.DateTimeFormat("fa-IR-u-ca-persian", {
      timeZone: "Asia/Tehran",
      year: "numeric",
      month: "2-digit",
      day: "2-digit",
      hour: "2-digit",
      minute: "2-digit",
      hour12: false
    }).format(date);
    return formatted.replace(",", " -");
  } catch {
    return date.toISOString().replace("T", " ").slice(0, 16);
  }
}
function buildMessageHeader(senderNick, alias, settings, date = /* @__PURE__ */ new Date()) {
  const parts = [];
  const cleanAlias = escapeHtml((alias || "").trim());
  const cleanNick = escapeHtml((senderNick || "\u06A9\u0627\u0631\u0628\u0631").trim());
  const hasCustomAlias = settings.show_alias && !!cleanAlias;
  const hasNick = settings.show_nickname && !!cleanNick;
  const hasDate = settings.show_date;
  let identity = "";
  if (hasCustomAlias && hasNick) {
    identity = `\u{1F464} <b>${cleanAlias}</b> (${cleanNick})`;
  } else if (hasCustomAlias) {
    identity = `\u{1F464} <b>${cleanAlias}</b>`;
  } else if (hasNick) {
    identity = `\u{1F464} <b>${cleanNick}</b>`;
  }
  if (identity) {
    parts.push(identity);
  }
  if (hasDate) {
    parts.push(`\u23F0 <i>${formatPersianDateTime(date)}</i>`);
  }
  if (parts.length === 0) {
    return "";
  }
  return `<blockquote>${parts.join("\n")}</blockquote>`;
}
function formatTopicTitle(nickname, adminAlias, style = "default", customTemplate) {
  const cleanNick = (nickname || "\u06A9\u0627\u0631\u0628\u0631").trim();
  const cleanAlias = (adminAlias || "").trim();
  if (style === "custom" && customTemplate) {
    const res = customTemplate.replace(/\{nickname\}/gi, () => cleanNick).replace(/\{alias\}/gi, () => cleanAlias || cleanNick).replace(/\{name\}/gi, () => cleanAlias || cleanNick);
    return res.slice(0, 100);
  }
  if (!cleanAlias) {
    return cleanNick.slice(0, 100);
  }
  switch (style) {
    case "alias_only":
      return cleanAlias.slice(0, 100);
    case "nickname_only":
      return cleanNick.slice(0, 100);
    case "both":
      return `${cleanAlias} | ${cleanNick}`.slice(0, 100);
    case "default":
    default:
      return `${cleanAlias} (${cleanNick})`.slice(0, 100);
  }
}

// src/crypto.ts
function toUint8Array(str) {
  return new TextEncoder().encode(str);
}
function toHex(buffer) {
  return Array.from(new Uint8Array(buffer)).map((b) => b.toString(16).padStart(2, "0")).join("");
}
var hmacKeyCache = /* @__PURE__ */ new Map();
var aesKeyCache = /* @__PURE__ */ new Map();
async function hashUserId(userId, salt) {
  let key = hmacKeyCache.get(salt);
  if (!key) {
    key = await crypto.subtle.importKey(
      "raw",
      toUint8Array(salt),
      { name: "HMAC", hash: "SHA-256" },
      false,
      ["sign"]
    );
    hmacKeyCache.set(salt, key);
  }
  const signature = await crypto.subtle.sign("HMAC", key, toUint8Array(userId.toString()));
  return toHex(signature);
}
async function getAesKey(rawKeyString) {
  let key = aesKeyCache.get(rawKeyString);
  if (!key) {
    const keyBuffer = await crypto.subtle.digest("SHA-256", toUint8Array(rawKeyString));
    key = await crypto.subtle.importKey("raw", keyBuffer, { name: "AES-GCM" }, false, ["encrypt", "decrypt"]);
    aesKeyCache.set(rawKeyString, key);
  }
  return key;
}
async function encryptTgId(userId, secretKey) {
  const key = await getAesKey(secretKey);
  const iv = crypto.getRandomValues(new Uint8Array(12));
  const encrypted = await crypto.subtle.encrypt(
    { name: "AES-GCM", iv },
    key,
    toUint8Array(userId.toString())
  );
  const combined = new Uint8Array(iv.byteLength + encrypted.byteLength);
  combined.set(iv, 0);
  combined.set(new Uint8Array(encrypted), iv.byteLength);
  let binary = "";
  for (let i = 0; i < combined.byteLength; i++) {
    binary += String.fromCharCode(combined[i]);
  }
  return btoa(binary);
}
async function decryptTgId(encryptedBase64, secretKey) {
  const key = await getAesKey(secretKey);
  const binary = atob(encryptedBase64);
  const combined = new Uint8Array(binary.length);
  for (let i = 0; i < binary.length; i++) {
    combined[i] = binary.charCodeAt(i);
  }
  const iv = combined.slice(0, 12);
  const data = combined.slice(12);
  const decrypted = await crypto.subtle.decrypt(
    { name: "AES-GCM", iv },
    key,
    data
  );
  const decodedStr = new TextDecoder().decode(decrypted);
  const parsed = parseInt(decodedStr, 10);
  if (isNaN(parsed)) {
    throw new Error("\u0631\u0645\u0632\u06AF\u0634\u0627\u06CC\u06CC \u0622\u06CC\u062F\u06CC \u0646\u0627\u0645\u0648\u0641\u0642 \u0628\u0648\u062F.");
  }
  return parsed;
}
function generateRandomToken(length = 12) {
  const chars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
  const array = new Uint8Array(length);
  crypto.getRandomValues(array);
  let result = "";
  for (let i = 0; i < length; i++) {
    result += chars[array[i] % chars.length];
  }
  return result;
}
function generateRandomNickname(seedNumber) {
  if (seedNumber && seedNumber > 0) {
    return `#\u06A9\u0627\u0631\u0628\u0631_${1e3 + seedNumber}`;
  }
  const randNum = Math.floor(1e3 + Math.random() * 9e3);
  return `#\u06A9\u0627\u0631\u0628\u0631_${randNum}`;
}
function generateReportCaseId() {
  return "rep_" + generateRandomToken(8);
}
function toEnglishDigits(str) {
  if (!str)
    return "";
  const persianDigits = ["\u06F0", "\u06F1", "\u06F2", "\u06F3", "\u06F4", "\u06F5", "\u06F6", "\u06F7", "\u06F8", "\u06F9"];
  const arabicDigits = ["\u0660", "\u0661", "\u0662", "\u0663", "\u0664", "\u0665", "\u0666", "\u0667", "\u0668", "\u0669"];
  let res = str;
  for (let i = 0; i < 10; i++) {
    res = res.replaceAll(persianDigits[i], String(i)).replaceAll(arabicDigits[i], String(i));
  }
  return res;
}

// src/keyboards.ts
function mainMenuBar() {
  return {
    keyboard: [[{ text: "\u{1F3E0} \u0645\u0646\u0648" }]],
    resize_keyboard: true,
    is_persistent: false,
    input_field_placeholder: "\u067E\u06CC\u0627\u0645 \u062E\u0648\u062F \u0631\u0627 \u0628\u0646\u0648\u06CC\u0633\u06CC\u062F \u06CC\u0627 \u0645\u0646\u0648 \u0631\u0627 \u0628\u0627\u0632 \u06A9\u0646\u06CC\u062F\u2026"
  };
}
function cancelChatKeyboard(targetNickname, allowChangeNick = false) {
  const rows = [];
  if (allowChangeNick) {
    rows.push([{ text: "\u270F\uFE0F \u062A\u063A\u06CC\u06CC\u0631 \u0644\u0642\u0628", callback_data: "set:nickname" }]);
  }
  const label = targetNickname ? `\u274C \u067E\u0627\u06CC\u0627\u0646 \u0686\u062A \u0628\u0627 ${targetNickname}` : "\u274C \u067E\u0627\u06CC\u0627\u0646 \u0686\u062A";
  rows.push([{ text: label, callback_data: "chat:cancel", style: "danger" }]);
  return {
    inline_keyboard: rows
  };
}
function chatContinuationKeyboard(targetNickname) {
  return {
    inline_keyboard: [
      [{ text: `\u{1F4AC} \u0627\u062F\u0627\u0645\u0647 \u0686\u062A \u0628\u0627 ${targetNickname}`, callback_data: "chat:resume", style: "primary" }],
      [{ text: `\u274C \u067E\u0627\u06CC\u0627\u0646 \u0686\u062A`, callback_data: "chat:cancel", style: "danger" }]
    ]
  };
}
function mainMenuInlineKeyboard(user, botUsername, isAdmin = false, activeChatTarget, randomChatUserEnabled = false, randomChatGlobalEnabled = false) {
  const vacationText = user.is_vacation === 1 ? "\u25B6\uFE0F \u067E\u0627\u06CC\u0627\u0646 \u0627\u0633\u062A\u0631\u0627\u062D\u062A (\u0622\u0646\u0644\u0627\u06CC\u0646)" : "\u23F8 \u0634\u0631\u0648\u0639 \u0627\u0633\u062A\u0631\u0627\u062D\u062A (\u0622\u0641\u0644\u0627\u06CC\u0646)";
  const keyboard = [];
  if (activeChatTarget) {
    keyboard.push([
      { text: `\u{1F4AC} \u0627\u062F\u0627\u0645\u0647 \u0686\u062A \u0628\u0627 ${activeChatTarget.nickname}`, callback_data: "chat:resume", style: "primary" }
    ]);
  }
  if (randomChatGlobalEnabled && randomChatUserEnabled) {
    keyboard.push([
      { text: "\u{1F3B2} \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC", callback_data: "random:start", style: "success" }
    ]);
  }
  keyboard.push([
    { text: "\u{1F517} \u0644\u06CC\u0646\u06A9 \u0645\u0646", callback_data: "menu:link" },
    { text: "\u{1F465} \u0645\u062E\u0627\u0637\u0628\u06CC\u0646", callback_data: "menu:contacts" }
  ]);
  keyboard.push([
    { text: "\u2699\uFE0F \u062A\u0646\u0638\u06CC\u0645\u0627\u062A", callback_data: "menu:settings" },
    { text: user.is_vacation === 1 ? "\u25B6\uFE0F \u0622\u0646\u0644\u0627\u06CC\u0646 \u0634\u062F\u0646" : "\u23F8 \u062D\u0627\u0644\u062A \u0627\u0633\u062A\u0631\u0627\u062D\u062A", callback_data: "menu:vacation" }
  ]);
  keyboard.push([
    { text: "\u2753 \u0631\u0627\u0647\u0646\u0645\u0627", callback_data: "menu:help" },
    { text: "\u{1F4E2} \u06A9\u0627\u0646\u0627\u0644 \u0645\u0627", url: "https://t.me/vpnclashfa" }
  ]);
  if (isAdmin) {
    keyboard.push([{ text: "\u{1F6E1} \u067E\u0646\u0644 \u0627\u062F\u0645\u06CC\u0646", callback_data: "admin:panel", style: "primary" }]);
  }
  return { inline_keyboard: keyboard };
}
function linkManagementKeyboard(token, isActive, botUsername, isCustom = false) {
  const linkParam = isCustom ? token : token.startsWith("u_") ? token : `u_${token}`;
  const linkUrl = `https://t.me/${botUsername}?start=${linkParam}`;
  return {
    inline_keyboard: [
      [
        { text: "\u{1F4CB} \u06A9\u067E\u06CC \u0644\u06CC\u0646\u06A9", copy_text: { text: linkUrl }, style: "primary" },
        { text: "\u{1F4E4} \u0627\u0634\u062A\u0631\u0627\u06A9\u200C\u06AF\u0630\u0627\u0631\u06CC", url: `https://t.me/share/url?url=${encodeURIComponent(linkUrl)}&text=${encodeURIComponent("\u0628\u0647\u0645 \u067E\u06CC\u0627\u0645 \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0641\u0631\u0633\u062A!")}` }
      ],
      [
        { text: "\u270F\uFE0F \u0644\u06CC\u0646\u06A9 \u062F\u0644\u062E\u0648\u0627\u0647", callback_data: "link:custom" },
        { text: "\u{1F504} \u0644\u06CC\u0646\u06A9 \u062C\u062F\u06CC\u062F", callback_data: "link:regen" }
      ],
      [
        { text: isActive ? "\u274C \u063A\u06CC\u0631\u0641\u0639\u0627\u0644\u200C\u0633\u0627\u0632\u06CC" : "\u2705 \u0641\u0639\u0627\u0644\u200C\u0633\u0627\u0632\u06CC", callback_data: "link:toggle", style: isActive ? "danger" : "success" },
        { text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A", callback_data: "menu:main" }
      ]
    ]
  };
}
function linkRegenConfirmKeyboard() {
  return {
    inline_keyboard: [
      [{ text: "\u{1F6AA} \u0628\u0633\u062A\u0646 \u0686\u062A\u200C\u0647\u0627\u06CC \u0642\u0628\u0644\u06CC", callback_data: "link:regen:close" }],
      [{ text: "\u{1F4AC} \u0628\u0627\u0632 \u0645\u0627\u0646\u062F\u0646 \u0686\u062A\u200C\u0647\u0627\u06CC \u0642\u0628\u0644\u06CC", callback_data: "link:regen:keep" }],
      [{ text: "\u{1F519} \u0627\u0646\u0635\u0631\u0627\u0641", callback_data: "menu:link" }]
    ]
  };
}
function customLinkConfirmKeyboard() {
  return {
    inline_keyboard: [
      [{ text: "\u{1F6AA} \u0628\u0633\u062A\u0646 \u0686\u062A\u200C\u0647\u0627\u06CC \u0642\u0628\u0644\u06CC", callback_data: "link:custom:confirm:close" }],
      [{ text: "\u{1F4AC} \u0628\u0627\u0632 \u0645\u0627\u0646\u062F\u0646 \u0686\u062A\u200C\u0647\u0627\u06CC \u0642\u0628\u0644\u06CC", callback_data: "link:custom:confirm:keep" }],
      [{ text: "\u{1F519} \u0627\u0646\u0635\u0631\u0627\u0641", callback_data: "menu:link" }]
    ]
  };
}
function settingsKeyboard(user, filters, _hasConnectedGroup = false, _deliveryDest = "pv", _botUsername, burstDelaySec = 0, randomChatUserEnabled = false, randomChatGlobalEnabled = false) {
  const deliveryIcon = user.delivery_mode === "direct" ? "\u26A1\uFE0F \u0645\u0633\u062A\u0642\u06CC\u0645" : "\u{1F441} \u0628\u0627 \u0631\u0633\u06CC\u062F \u0633\u06CC\u0646";
  const statusIcon = (val) => val === 1 || val === void 0 ? "\u2705" : "\u274C";
  const protectEnabled = user.protect_content === 1;
  const privateTopicsEnabled = user.private_topics_enabled === 1;
  const rows = [
    [
      { text: `\u{1F3AD} \u0644\u0642\u0628: ${user.nickname}`, callback_data: "set:nickname" },
      { text: `\u{1F4E8} \u0627\u0631\u0633\u0627\u0644: ${deliveryIcon}`, callback_data: "set:delivery" }
    ],
    [
      { text: "\u{1F4CB} \u0633\u0631\u0628\u0631\u06AF \u067E\u06CC\u0627\u0645\u200C\u0647\u0627", callback_data: "set:msg_format" },
      { text: `\u{1F6E1} \u0636\u062F \u0641\u0648\u0631\u0648\u0627\u0631\u062F: ${protectEnabled ? "\u0631\u0648\u0634\u0646 \u2705" : "\u062E\u0627\u0645\u0648\u0634 \u274C"}`, callback_data: "set:protect_content" }
    ],
    [
      { text: `\u{1F5C2} \u062A\u0627\u067E\u06CC\u06A9\u200C\u0628\u0646\u062F\u06CC \u067E\u06CC\u200C\u0648\u06CC: ${privateTopicsEnabled ? "\u0631\u0648\u0634\u0646 \u2705" : "\u062E\u0627\u0645\u0648\u0634 \u274C"}`, callback_data: "set:private_topics" }
    ]
  ];
  if (privateTopicsEnabled) {
    rows.push([
      { text: "\u{1F3F7} \u0641\u0631\u0645\u062A \u0639\u0646\u0648\u0627\u0646 \u062A\u0627\u067E\u06CC\u06A9\u200C\u0647\u0627", callback_data: "set:topic_style" }
    ]);
  }
  rows.push(
    [
      { text: `\u{1F4F7} \u0639\u06A9\u0633: ${statusIcon(filters.allow_photo)}`, callback_data: "flt:allow_photo" },
      { text: `\u{1F3A5} \u0648\u06CC\u062F\u06CC\u0648: ${statusIcon(filters.allow_video)}`, callback_data: "flt:allow_video" }
    ],
    [
      { text: `\u{1F399} \u0648\u06CC\u0633: ${statusIcon(filters.allow_voice)}`, callback_data: "flt:allow_voice" },
      { text: `\u{1F4F9} \u0648\u06CC\u062F\u06CC\u0648\u0645\u0633\u06CC\u062C: ${statusIcon(filters.allow_video_note)}`, callback_data: "flt:allow_video_note" }
    ],
    [
      { text: `\u{1F3B5} \u0645\u0648\u0632\u06CC\u06A9: ${statusIcon(filters.allow_audio)}`, callback_data: "flt:allow_audio" },
      { text: `\u{1F4C1} \u0641\u0627\u06CC\u0644: ${statusIcon(filters.allow_document)}`, callback_data: "flt:allow_document" }
    ],
    [
      { text: `\u{1F3AD} \u0627\u0633\u062A\u06CC\u06A9\u0631 \u0648 \u06AF\u06CC\u0641: ${statusIcon(filters.allow_sticker)}`, callback_data: "flt:allow_sticker" },
      { text: `\u{1F517} \u067E\u06CC\u0634\u200C\u0646\u0645\u0627\u06CC\u0634 \u0648\u0628: ${statusIcon(filters.allow_web_preview)}`, callback_data: "flt:allow_web_preview" }
    ],
    [
      { text: `\u{1F310} \u0645\u062A\u0646 \u062D\u0627\u0648\u06CC \u0644\u06CC\u0646\u06A9: ${statusIcon(filters.allow_links)}`, callback_data: "flt:allow_links" },
      { text: `\u2197\uFE0F \u0641\u0648\u0631\u0648\u0627\u0631\u062F: ${statusIcon(filters.allow_forward)}`, callback_data: "flt:allow_forward" }
    ],
    [
      {
        text: `\u{1F6E1} \u0636\u062F \u0627\u0633\u067E\u0645 \u0634\u062E\u0635\u06CC: ${user.personal_rate_limit > 0 ? `${user.personal_rate_limit} \u067E\u06CC\u0627\u0645 \u062F\u0631 \u062F\u0642\u06CC\u0642\u0647` : "\u063A\u06CC\u0631\u0641\u0639\u0627\u0644 (\u062A\u0646\u0638\u06CC\u0645 \u0639\u062F\u062F\u06CC)"}`,
        callback_data: "set:rate_limit"
      }
    ],
    [
      {
        text: `\u{1F4E6} \u0635\u0641 \u0645\u0631\u062A\u0628\u200C\u0633\u0627\u0632\u06CC \u0641\u0648\u0631\u0648\u0627\u0631\u062F: ${burstDelaySec > 0 ? `${burstDelaySec} \u062B\u0627\u0646\u06CC\u0647` : "\u062E\u0627\u0645\u0648\u0634 (\u0622\u0646\u06CC \u26A1\uFE0F)"}`,
        callback_data: "menu:forward_buffer"
      }
    ]
  );
  if (randomChatGlobalEnabled) {
    rows.push([
      {
        text: `\u{1F3B2} \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC: ${randomChatUserEnabled ? "\u0631\u0648\u0634\u0646 \u2705" : "\u062E\u0627\u0645\u0648\u0634 \u274C"}`,
        callback_data: "toggle:random_chat"
      }
    ]);
  }
  rows.push([{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u0645\u0646\u0648", callback_data: "menu:main" }]);
  return { inline_keyboard: rows };
}
function forwardBufferSettingsKeyboard(currentDelaySec) {
  const check = (sec) => currentDelaySec === sec ? "\u2705 " : "";
  return {
    inline_keyboard: [
      [
        { text: `${check(0)}\u26A1\uFE0F \u0627\u0631\u0633\u0627\u0644 \u0641\u0648\u0631\u06CC (\u062E\u0627\u0645\u0648\u0634)`, callback_data: "set:fwd_delay:0" },
        { text: `${check(3)}\u23F1 \u06F3 \u062B\u0627\u0646\u06CC\u0647`, callback_data: "set:fwd_delay:3" }
      ],
      [
        { text: `${check(5)}\u2B50\uFE0F \u06F5 \u062B\u0627\u0646\u06CC\u0647 (\u067E\u06CC\u0634\u0646\u0647\u0627\u062F\u06CC)`, callback_data: "set:fwd_delay:5" },
        { text: `${check(7)}\u23F1 \u06F7 \u062B\u0627\u0646\u06CC\u0647`, callback_data: "set:fwd_delay:7" }
      ],
      [
        { text: "\u270F\uFE0F \u062A\u0646\u0638\u06CC\u0645 \u062B\u0627\u0646\u06CC\u0647 \u062F\u0644\u062E\u0648\u0627\u0647 (\u06F1 \u062A\u0627 \u06F1\u06F0 \u062B\u0627\u0646\u06CC\u0647)", callback_data: "set:fwd_delay:custom" }
      ],
      [
        { text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u062A\u0646\u0638\u06CC\u0645\u0627\u062A", callback_data: "menu:settings" }
      ]
    ]
  };
}
function topicStyleSettingsKeyboard(currentStyle = "default") {
  const check = (s) => currentStyle === s ? "\u{1F518}" : "\u26AA\uFE0F";
  return {
    inline_keyboard: [
      [{ text: `${check("default")} \u067E\u06CC\u0634\u200C\u0641\u0631\u0636: [\u0644\u0642\u0628] (\u062F\u0631 \u0635\u0648\u0631\u062A \u0646\u0627\u0645\u200C\u06AF\u0630\u0627\u0631\u06CC: \u0627\u0633\u0645 (\u0644\u0642\u0628))`, callback_data: "topic_style:set:default" }],
      [{ text: `${check("both")} \u0647\u0631 \u062F\u0648: [\u0627\u0633\u0645] | [\u0644\u0642\u0628]`, callback_data: "topic_style:set:both" }],
      [{ text: `${check("alias_only")} \u0641\u0642\u0637 \u0627\u0633\u0645 \u0627\u0646\u062A\u062E\u0627\u0628\u06CC (\u0627\u06AF\u0631 \u0646\u0628\u0648\u062F \u0644\u0642\u0628)`, callback_data: "topic_style:set:alias_only" }],
      [{ text: `${check("nickname_only")} \u0641\u0642\u0637 \u0644\u0642\u0628 \u0645\u062E\u0627\u0637\u0628`, callback_data: "topic_style:set:nickname_only" }],
      [{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u062A\u0646\u0638\u06CC\u0645\u0627\u062A", callback_data: "menu:settings" }]
    ]
  };
}
function messageActionsKeyboard(targetRef, messageId, options = {}) {
  const blockText = options.isBlocked ? "\u{1F513} \u0631\u0641\u0639 \u0645\u0633\u062F\u0648\u062F\u06CC" : "\u{1F6AB} \u0645\u0633\u062F\u0648\u062F\u0633\u0627\u0632\u06CC";
  const blockAction = options.isBlocked ? `unblock:${targetRef}` : `block:${targetRef}`;
  const noteText = "\u{1F4CC} \u06CC\u0627\u062F\u062F\u0627\u0634\u062A";
  const noteAction = `note_menu:${targetRef}`;
  const aliasText = options.hasAlias ? "\u{1F3F7} \u0648\u06CC\u0631\u0627\u06CC\u0634 \u0646\u0627\u0645" : "\u{1F3F7} \u0646\u0627\u0645\u200C\u06AF\u0630\u0627\u0631\u06CC";
  const replyText = options.senderDisplayName ? `\u2328\uFE0F \u067E\u0627\u0633\u062E \u0628\u0647 ${options.senderDisplayName.slice(0, 18)}` : "\u2328\uFE0F \u067E\u0627\u0633\u062E";
  return {
    inline_keyboard: [
      [{ text: replyText, callback_data: `reply:${targetRef}:${messageId}`, style: "primary" }],
      [
        { text: aliasText, callback_data: `alias:${targetRef}` },
        { text: noteText, callback_data: noteAction }
      ],
      [
        { text: blockText, callback_data: blockAction, style: options.isBlocked ? "success" : "danger" },
        { text: "\u{1F6A8} \u06AF\u0632\u0627\u0631\u0634", callback_data: `report:${targetRef}:${messageId}` }
      ]
    ]
  };
}
function noteDetailsKeyboard(targetToken) {
  return {
    inline_keyboard: [
      [
        { text: "\u270F\uFE0F \u0648\u06CC\u0631\u0627\u06CC\u0634 \u06CC\u0627\u062F\u062F\u0627\u0634\u062A", callback_data: `note_edit:${targetToken}` },
        { text: "\u{1F5D1} \u062D\u0630\u0641 \u06CC\u0627\u062F\u062F\u0627\u0634\u062A", callback_data: `note_del:${targetToken}` }
      ],
      [
        { text: "\u274C \u0628\u0633\u062A\u0646 \u067E\u06CC\u0627\u0645", callback_data: "close_msg" }
      ]
    ]
  };
}
function noteEmptyKeyboard(targetToken) {
  return {
    inline_keyboard: [
      [
        { text: "\u2795 \u0627\u0641\u0632\u0648\u062F\u0646 \u06CC\u0627\u062F\u062F\u0627\u0634\u062A", callback_data: `note_add:${targetToken}` }
      ],
      [
        { text: "\u274C \u0628\u0633\u062A\u0646 \u067E\u06CC\u0627\u0645", callback_data: "close_msg" }
      ]
    ]
  };
}
function noteDeletedKeyboard(targetToken) {
  return {
    inline_keyboard: [
      [
        { text: "\u2795 \u0627\u0641\u0632\u0648\u062F\u0646 \u0645\u062C\u062F\u062F \u06CC\u0627\u062F\u062F\u0627\u0634\u062A", callback_data: `note_add:${targetToken}` }
      ],
      [
        { text: "\u274C \u0628\u0633\u062A\u0646 \u067E\u06CC\u0627\u0645", callback_data: "close_msg" }
      ]
    ]
  };
}
function cancelActionKeyboard(cancelCallback = "cancel_state") {
  return {
    inline_keyboard: [
      [{ text: "\u274C \u0644\u063A\u0648 \u0639\u0645\u0644\u06CC\u0627\u062A", callback_data: cancelCallback }]
    ]
  };
}
function peekActionsKeyboard(senderToken, unopenedCount) {
  const rows = [
    [{ text: "\u{1F441} \u0645\u0634\u0627\u0647\u062F\u0647 \u0627\u06CC\u0646 \u067E\u06CC\u0627\u0645 (\u062A\u06A9\u06CC)", callback_data: `peek_one:${senderToken}` }]
  ];
  if (unopenedCount > 1) {
    rows.push([{ text: `\u{1F441}\u200D\u{1F5E8} \u0645\u0634\u0627\u0647\u062F\u0647 \u0647\u0645\u0647 (${unopenedCount} \u067E\u06CC\u0627\u0645 \u0627\u06CC\u0646 \u0634\u062E\u0635)`, callback_data: `peek_all:${senderToken}` }]);
  }
  return { inline_keyboard: rows };
}
function messageSentConfirmationKeyboard(srcMsgId, targetRef, targetNickname) {
  return {
    inline_keyboard: [
      [{ text: "\u{1F5D1} \u062D\u0630\u0641 \u0628\u0631\u0627\u06CC \u0637\u0631\u0641 \u0645\u0642\u0627\u0628\u0644", callback_data: `del:${srcMsgId}`, style: "danger" }],
      [{ text: `\u274C \u067E\u0627\u06CC\u0627\u0646 \u0686\u062A \u0628\u0627 ${targetNickname}`, callback_data: `chat:end:${targetRef}` }]
    ]
  };
}
function adminPanelKeyboard(shieldEnabled, shieldRate, botMode = "public", randomChatGlobalEnabled = false) {
  const modeText = botMode === "admin_only" ? "\u{1F512} \u062D\u0627\u0644\u062A \u0631\u0628\u0627\u062A: \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u0627\u062F\u0645\u06CC\u0646 (\u062A\u063A\u06CC\u06CC\u0631)" : "\u{1F310} \u062D\u0627\u0644\u062A \u0631\u0628\u0627\u062A: \u0639\u0645\u0648\u0645\u06CC \u0648 \u0647\u0645\u06AF\u0627\u0646\u06CC (\u062A\u063A\u06CC\u06CC\u0631)";
  return {
    inline_keyboard: [
      [
        { text: modeText, callback_data: "admin:toggle_bot_mode" }
      ],
      [
        { text: `\u{1F6E1} \u0633\u067E\u0631 \u0633\u0631\u0627\u0633\u0631\u06CC: ${shieldEnabled ? "\u0631\u0648\u0634\u0646 \u2705" : "\u062E\u0627\u0645\u0648\u0634 \u274C"}`, callback_data: "admin:toggle_shield" },
        { text: `\u23F1 \u0633\u0642\u0641 \u0633\u067E\u0631: ${shieldRate}/\u062F\u0642\u06CC\u0642\u0647 (\u062A\u063A\u06CC\u06CC\u0631)`, callback_data: "admin:rate_shield" }
      ],
      [
        { text: `\u{1F3B2} \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0633\u0631\u0627\u0633\u0631\u06CC: ${randomChatGlobalEnabled ? "\u0641\u0639\u0627\u0644 \u2705" : "\u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u274C"}`, callback_data: "admin:toggle_random_chat" }
      ],
      [
        { text: "\u{1F4CA} \u0622\u0645\u0627\u0631 \u06A9\u0644\u06CC \u0633\u06CC\u0633\u062A\u0645", callback_data: "admin:stats" },
        { text: "\u{1F4E2} \u0627\u0631\u0633\u0627\u0644 \u067E\u06CC\u0627\u0645 \u0647\u0645\u06AF\u0627\u0646\u06CC", callback_data: "admin:broadcast" }
      ],
      [
        { text: "\u{1F6AB} \u0644\u06CC\u0633\u062A \u06A9\u0627\u0631\u0628\u0631\u0627\u0646 \u0645\u0633\u062F\u0648\u062F", callback_data: "admin:bans" }
      ],
      [{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u0645\u0646\u0648", callback_data: "menu:main" }]
    ]
  };
}
function randomChatSearchKeyboard() {
  return {
    inline_keyboard: [
      [{ text: "\u274C \u0644\u063A\u0648 \u062C\u0633\u062A\u062C\u0648", callback_data: "random:cancel_search" }]
    ]
  };
}
function randomChatSessionKeyboard() {
  return {
    inline_keyboard: [
      [
        { text: "\u23F9 \u0642\u0637\u0639 \u0686\u062A", callback_data: "random:stop", style: "danger" },
        { text: "\u23ED \u0646\u0641\u0631 \u0628\u0639\u062F\u06CC", callback_data: "random:next", style: "primary" }
      ],
      [
        { text: "\u{1F6AB} \u0628\u0644\u0627\u06A9 \u0647\u0645\u200C\u0635\u062D\u0628\u062A", callback_data: "random:block", style: "danger" }
      ]
    ]
  };
}
function randomChatEndedKeyboard() {
  return {
    inline_keyboard: [
      [{ text: "\u{1F3B2} \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u062C\u062F\u06CC\u062F", callback_data: "random:start", style: "success" }],
      [{ text: "\u{1F3E0} \u0645\u0646\u0648\u06CC \u0627\u0635\u0644\u06CC", callback_data: "menu:main" }]
    ]
  };
}
function messageHeaderSettingsKeyboard(settings) {
  const icon = (val) => val ? "\u0631\u0648\u0634\u0646 \u2705" : "\u062E\u0627\u0645\u0648\u0634 \u274C";
  return {
    inline_keyboard: [
      [
        { text: `\u{1F3F7} \u0646\u0645\u0627\u06CC\u0634 \u0646\u0627\u0645 \u0627\u0646\u062A\u062E\u0627\u0628\u06CC (Alias): ${icon(settings.show_alias)}`, callback_data: "toggle_hdr:alias" }
      ],
      [
        { text: `\u{1F3AD} \u0646\u0645\u0627\u06CC\u0634 \u0644\u0642\u0628 \u0641\u0631\u0633\u062A\u0646\u062F\u0647: ${icon(settings.show_nickname)}`, callback_data: "toggle_hdr:nick" }
      ],
      [
        { text: `\u23F0 \u0646\u0645\u0627\u06CC\u0634 \u062A\u0627\u0631\u06CC\u062E \u0634\u0645\u0633\u06CC: ${icon(settings.show_date)}`, callback_data: "toggle_hdr:date" }
      ],
      [
        { text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u062A\u0646\u0638\u06CC\u0645\u0627\u062A", callback_data: "menu:settings" }
      ]
    ]
  };
}
function contactsListKeyboard(contacts, isGroupThread = false) {
  const rows = [];
  for (const c of contacts) {
    rows.push([
      { text: `\u{1F464} ${c.label}`, callback_data: `contact_manage:${c.token}` }
    ]);
  }
  rows.push([{ text: "\u{1F9F9} \u067E\u0627\u06A9\u0633\u0627\u0632\u06CC \u0647\u0645\u0647", callback_data: "contacts_clear", style: "danger" }]);
  if (!isGroupThread) {
    rows.push([{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A", callback_data: "menu:main" }]);
  }
  return { inline_keyboard: rows };
}
function contactManagementKeyboard(targetRef) {
  return {
    inline_keyboard: [
      [
        { text: "\u{1F4AC} \u0634\u0631\u0648\u0639 \u0686\u062A", callback_data: `contact_chat:${targetRef}`, style: "primary" },
        { text: "\u{1F3F7} \u0646\u0627\u0645\u200C\u06AF\u0630\u0627\u0631\u06CC", callback_data: `alias:${targetRef}` }
      ],
      [
        { text: "\u{1F4CC} \u06CC\u0627\u062F\u062F\u0627\u0634\u062A", callback_data: `note_menu:${targetRef}` },
        { text: "\u{1F5D1} \u062D\u0630\u0641 \u0645\u062E\u0627\u0637\u0628", callback_data: `contact_del:${targetRef}`, style: "danger" }
      ],
      [
        { text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A", callback_data: "menu:contacts" },
        { text: "\u274C \u0628\u0633\u062A\u0646", callback_data: "close_msg" }
      ]
    ]
  };
}

// src/handlers/message.ts
function escapeHtml2(str = "") {
  return str.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
}
async function ensureForumTopic(db, tg, recipientHash, senderHash, groupId, topicTitle) {
  let topicId = await db.getForumTopic(recipientHash, senderHash, groupId);
  if (topicId) {
    tg.editForumTopic(groupId, topicId, topicTitle).catch(() => {
    });
    return topicId;
  }
  const lockKey = `topic:create:${recipientHash}:${senderHash}`;
  const isLeader = await db.acquireUserLock(lockKey, 6e3);
  if (!isLeader) {
    await new Promise((resolve) => setTimeout(resolve, 500));
    topicId = await db.getForumTopic(recipientHash, senderHash, groupId);
    if (topicId) {
      return topicId;
    }
  }
  try {
    topicId = await db.getForumTopic(recipientHash, senderHash, groupId);
    if (!topicId) {
      const newTopic = await tg.createForumTopic(groupId, topicTitle);
      topicId = newTopic.message_thread_id;
      await db.saveForumTopic(recipientHash, senderHash, topicId, groupId);
    }
    return topicId;
  } finally {
    await db.releaseUserLock(lockKey);
  }
}
async function handleMessage(msg, env, db, tg) {
  const from = msg.from;
  if (!from || from.is_bot)
    return;
  const userHash = await hashUserId(from.id, env.SECRET_SALT);
  const text = (msg.text || "").trim();
  const rawCmd = text.split(/\s+/)[0] || "";
  const cleanCmd = rawCmd.split("@")[0].toLowerCase();
  const chatType = msg.chat.type;
  if (chatType !== "private") {
    return;
  }
  if (cleanCmd === "/cancel" || cleanCmd === "/stop" || cleanCmd === "/end" || cleanCmd === "/exit" || cleanCmd === "/close") {
    const activePartner = await db.getActiveRandomPartner(userHash);
    if (activePartner) {
      await db.endRandomSession(userHash);
      const partnerUser = await db.getUserByHash(activePartner);
      if (partnerUser) {
        try {
          const pTgId = await decryptTgId(partnerUser.encrypted_tg_id, env.AES_KEY);
          await tg.sendMessage(
            pTgId,
            "\u23F9 <b>\u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0631\u0627 \u067E\u0627\u06CC\u0627\u0646 \u062F\u0627\u062F.</b>",
            { reply_markup: randomChatEndedKeyboard() }
          );
        } catch (e) {
        }
      }
      await tg.sendMessage(
        from.id,
        "\u23F9 <b>\u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u067E\u0627\u06CC\u0627\u0646 \u06CC\u0627\u0641\u062A.</b>",
        { reply_markup: randomChatEndedKeyboard() }
      );
      return;
    }
    await db.setSetting(`state:${userHash}`, "");
    await db.setSetting(`last_target:${userHash}`, "");
    await tg.sendMessage(from.id, "\u274C \u0645\u06A9\u0627\u0644\u0645\u0647 \u06CC\u0627 \u0639\u0645\u0644\u06CC\u0627\u062A \u0644\u063A\u0648 \u0634\u062F \u0648 \u0628\u0647 \u0645\u0646\u0648\u06CC \u0627\u0635\u0644\u06CC \u0628\u0627\u0632\u06AF\u0634\u062A\u06CC\u062F.", {
      reply_markup: mainMenuBar()
    });
    return;
  }
  let user = null;
  let isNewUser = false;
  try {
    user = await db.getUserByHash(userHash);
  } catch (err) {
    if (err?.message && err.message.includes("no such table")) {
      console.log("Tables missing, auto-initializing D1 database...");
      await db.initTables();
      user = await db.getUserByHash(userHash);
    } else {
      throw err;
    }
  }
  if (!user) {
    isNewUser = true;
    const encryptedId = await encryptTgId(from.id, env.AES_KEY);
    const initialNickname = generateRandomNickname();
    const linkToken = generateRandomToken(12);
    user = await db.createUser(
      userHash,
      encryptedId,
      initialNickname,
      linkToken,
      env.DEFAULT_DELIVERY_MODE || "direct",
      "pv"
    );
  }
  if (user && user.is_banned === 1) {
    await tg.sendMessage(from.id, "\u26D4\uFE0F \u062D\u0633\u0627\u0628 \u06A9\u0627\u0631\u0628\u0631\u06CC \u0634\u0645\u0627 \u0628\u0647 \u062F\u0644\u06CC\u0644 \u0646\u0642\u0636 \u0642\u0648\u0627\u0646\u06CC\u0646 \u0645\u0633\u062F\u0648\u062F \u0634\u062F\u0647 \u0627\u0633\u062A.");
    return;
  }
  const adminIds = (env.ADMIN_IDS || "").split(",").map((s) => s.trim());
  const isAdmin = adminIds.includes(from.id.toString());
  let currentState = await db.getSetting(`state:${userHash}`);
  const isCancellingSetup = (currentState.startsWith("alias:set:") || currentState.startsWith("note:") || currentState.startsWith("report_desc:")) && (text === "/cancel" || text === "\u0627\u0646\u0635\u0631\u0627\u0641");
  if (currentState && !isCancellingSetup && (text.startsWith("/") || text === "\u{1F3E0} \u0645\u0646\u0648")) {
    if (currentState.startsWith("target:")) {
      await db.setSetting(`last_target:${userHash}`, currentState.replace("target:", ""));
    }
    await db.setSetting(`state:${userHash}`, "");
    currentState = "";
  }
  if (currentState === "nickname:set") {
    if (text.length < 2 || text.length > 30) {
      await tg.sendMessage(from.id, "\u274C \u0644\u0642\u0628 \u0628\u0627\u06CC\u062F \u0628\u06CC\u0646 \u06F2 \u062A\u0627 \u06F3\u06F0 \u06A9\u0627\u0631\u0627\u06A9\u062A\u0631 \u0628\u0627\u0634\u062F. \u0644\u0637\u0641\u0627\u064B \u0645\u062C\u062F\u062F\u0627\u064B \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F:");
      return;
    }
    await db.updateNickname(userHash, text);
    await db.setSetting(`state:${userHash}`, "");
    await tg.sendMessage(from.id, `\u2705 \u0644\u0642\u0628 \u0634\u0645\u0627 \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u0628\u0647 <b>${escapeHtml2(text)}</b> \u062A\u063A\u06CC\u06CC\u0631 \u06CC\u0627\u0641\u062A.`, {
      reply_markup: mainMenuBar()
    });
    try {
      const senderTopics = await db.getForumTopicsBySender(userHash);
      for (const st of senderTopics) {
        const recNote = await db.getNote(st.recipient_hash, userHash);
        const style = await db.getTopicTitleStyle(st.recipient_hash);
        const tpl = await db.getCustomTopicTemplate(st.recipient_hash);
        const updatedTitle = formatTopicTitle(text, recNote?.admin_alias, style, tpl);
        await tg.editForumTopic(st.group_id, st.topic_id, updatedTitle).catch(() => {
        });
      }
    } catch (topicErr) {
      console.warn("Failed to update private topics on nickname change:", topicErr);
    }
    return;
  }
  if (currentState && currentState.startsWith("alias:set:")) {
    const targetRef = currentState.replace("alias:set:", "");
    const targetUser = await db.resolveTargetUser(targetRef);
    await db.setSetting(`state:${userHash}`, "");
    if (text === "/cancel" || text === "\u0627\u0646\u0635\u0631\u0627\u0641") {
      await tg.sendMessage(from.id, "\u274C \u0639\u0645\u0644\u06CC\u0627\u062A \u062B\u0628\u062A \u0646\u0627\u0645 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u0644\u063A\u0648 \u0634\u062F.", {
        reply_markup: mainMenuBar()
      });
      return;
    }
    if (!targetUser) {
      await tg.sendMessage(from.id, "\u274C \u0645\u062E\u0627\u0637\u0628 \u0645\u0648\u0631\u062F\u0646\u0638\u0631 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F.");
      return;
    }
    if (text === "\u062D\u0630\u0641" || text === "/remove") {
      await db.saveAdminAlias(userHash, targetUser.user_id_hash, "");
      await tg.sendMessage(from.id, `\u2705 \u0646\u0627\u0645 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u062D\u0630\u0641 \u0634\u062F. \u0627\u0632 \u0627\u06CC\u0646 \u067E\u0633 \u0644\u0642\u0628 \u0627\u0635\u0644\u06CC \u06A9\u0627\u0631\u0628\u0631 (${targetUser.nickname}) \u0646\u0645\u0627\u06CC\u0634 \u062F\u0627\u062F\u0647 \u062E\u0648\u0627\u0647\u062F \u0634\u062F.
\u{1F512} <i>(\u0627\u06CC\u0646 \u067E\u06CC\u0627\u0645 \u0628\u0631\u0627\u06CC \u0637\u0631\u0641 \u0645\u0642\u0627\u0628\u0644 \u0627\u0631\u0633\u0627\u0644 \u0646\u0634\u062F)</i>`, {
        reply_markup: mainMenuBar()
      });
      const connGroup2 = await db.getUserConnectedGroup(userHash);
      if (connGroup2 && connGroup2.group_id) {
        const topic = await db.getForumTopicForPair(userHash, targetUser.user_id_hash);
        if (topic) {
          const style = await db.getTopicTitleStyle(userHash);
          const tpl = await db.getCustomTopicTemplate(userHash);
          const updatedTitle = formatTopicTitle(targetUser.nickname, null, style, tpl);
          await tg.editForumTopic(connGroup2.group_id, topic.topic_id, updatedTitle).catch(() => {
          });
        }
      }
      return;
    }
    const aliasName = text.slice(0, 30);
    await db.saveAdminAlias(userHash, targetUser.user_id_hash, aliasName);
    await tg.sendMessage(
      from.id,
      `\u2705 \u0646\u0627\u0645 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC <b>\xAB${aliasName}\xBB</b> \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u0628\u0631\u0627\u06CC \u0645\u062E\u0627\u0637\u0628 \u0628\u0627 \u0644\u0642\u0628 <b>${targetUser.nickname}</b> \u062B\u0628\u062A \u0634\u062F.
\u{1F512} <i>(\u0627\u06CC\u0646 \u0646\u0627\u0645 \u06A9\u0627\u0645\u0644\u0627\u064B \u062E\u0635\u0648\u0635\u06CC \u0627\u0633\u062A \u0648 \u0628\u0647 \u0647\u06CC\u0686 \u0639\u0646\u0648\u0627\u0646 \u0628\u0631\u0627\u06CC \u0637\u0631\u0641 \u0645\u0642\u0627\u0628\u0644 \u0627\u0631\u0633\u0627\u0644 \u0646\u0634\u062F)</i>`,
      { reply_markup: mainMenuBar() }
    );
    const connGroup = await db.getUserConnectedGroup(userHash);
    if (connGroup && connGroup.group_id) {
      const topic = await db.getForumTopicForPair(userHash, targetUser.user_id_hash);
      if (topic) {
        const style = await db.getTopicTitleStyle(userHash);
        const tpl = await db.getCustomTopicTemplate(userHash);
        const updatedTitle = formatTopicTitle(targetUser.nickname, aliasName, style, tpl);
        await tg.editForumTopic(connGroup.group_id, topic.topic_id, updatedTitle).catch(() => {
        });
      }
    }
    return;
  }
  if (currentState === "rate_limit:set") {
    const rateNum = parseInt(toEnglishDigits(text.trim()), 10);
    if (isNaN(rateNum) || rateNum < 0 || rateNum > 60) {
      await tg.sendMessage(from.id, "\u274C \u0644\u0637\u0641\u0627\u064B \u06CC\u06A9 \u0639\u062F\u062F \u0645\u0639\u062A\u0628\u0631 \u0628\u06CC\u0646 \u06F0 \u062A\u0627 \u06F6\u06F0 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F (\u06F0 \u06CC\u0639\u0646\u06CC \u062E\u0627\u0645\u0648\u0634):");
      return;
    }
    await db.setPersonalRateLimit(userHash, rateNum);
    await db.setSetting(`state:${userHash}`, "");
    const desc = rateNum === 0 ? "\u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u0634\u062F." : `\u0631\u0648\u06CC ${rateNum} \u067E\u06CC\u0627\u0645 \u062F\u0631 \u062F\u0642\u06CC\u0642\u0647 \u062A\u0646\u0638\u06CC\u0645 \u0634\u062F.`;
    await tg.sendMessage(from.id, `\u2705 \u0633\u067E\u0631 \u0636\u062F \u0627\u0633\u067E\u0645 \u0634\u062E\u0635\u06CC \u0634\u0645\u0627 ${desc}`, {
      reply_markup: mainMenuBar()
    });
    return;
  }
  if (currentState === "fwd_delay:custom:set") {
    if (text === "/cancel" || text === "\u0627\u0646\u0635\u0631\u0627\u0641") {
      await db.setSetting(`state:${userHash}`, "");
      await tg.sendMessage(from.id, "\u274C \u062A\u0646\u0638\u06CC\u0645 \u062A\u0627\u062E\u06CC\u0631 \u0644\u063A\u0648 \u0634\u062F.", { reply_markup: mainMenuBar() });
      return;
    }
    const secNum = parseInt(toEnglishDigits(text.trim()), 10);
    if (isNaN(secNum) || secNum < 1 || secNum > 10) {
      await tg.sendMessage(from.id, "\u274C \u0644\u0637\u0641\u0627\u064B \u06CC\u06A9 \u0639\u062F\u062F \u0645\u0639\u062A\u0628\u0631 \u0628\u06CC\u0646 \u06F1 \u062A\u0627 \u06F1\u06F0 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F (\u06CC\u0627 /cancel \u0628\u0631\u0627\u06CC \u0627\u0646\u0635\u0631\u0627\u0641):");
      return;
    }
    await db.setBurstDelaySetting(userHash, secNum);
    await db.setSetting(`state:${userHash}`, "");
    await tg.sendMessage(from.id, `\u2705 \u062A\u0627\u062E\u06CC\u0631 \u0635\u0641 \u0641\u0648\u0631\u0648\u0627\u0631\u062F \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u0631\u0648\u06CC ${secNum} \u062B\u0627\u0646\u06CC\u0647 \u062A\u0646\u0638\u06CC\u0645 \u0634\u062F.`, {
      reply_markup: mainMenuBar()
    });
    return;
  }
  if (currentState === "link:custom:set") {
    if (text === "/cancel" || text === "\u0627\u0646\u0635\u0631\u0627\u0641") {
      await db.setSetting(`state:${userHash}`, "");
      await tg.sendMessage(from.id, "\u274C \u062A\u0646\u0638\u06CC\u0645 \u0644\u06CC\u0646\u06A9 \u062F\u0644\u062E\u0648\u0627\u0647 \u0644\u063A\u0648 \u0634\u062F.", { reply_markup: mainMenuBar() });
      return;
    }
    const cleanSlug = toEnglishDigits(text.trim());
    if (!/^[a-zA-Z0-9_-]{3,32}$/.test(cleanSlug)) {
      await tg.sendMessage(
        from.id,
        "\u274C \u0641\u0631\u0645\u062A \u0634\u0646\u0627\u0633\u0647 \u0646\u0627\u0645\u0639\u062A\u0628\u0631 \u0627\u0633\u062A.\n\u0634\u0646\u0627\u0633\u0647 \u0628\u0627\u06CC\u062F \u0628\u06CC\u0646 \u06F3 \u062A\u0627 \u06F3\u06F2 \u06A9\u0627\u0631\u0627\u06A9\u062A\u0631 \u0648 \u0641\u0642\u0637 \u0634\u0627\u0645\u0644 \u062D\u0631\u0648\u0641 \u0627\u0646\u06AF\u0644\u06CC\u0633\u06CC (a-z)\u060C \u0627\u0639\u062F\u0627\u062F (0-9)\u060C \u062E\u0637\u200C\u062A\u06CC\u0631\u0647 (-) \u06CC\u0627 \u0632\u06CC\u0631\u062E\u0637 (_) \u0628\u0627\u0634\u062F.\n\u0644\u0637\u0641\u0627\u064B \u0645\u062C\u062F\u062F\u0627\u064B \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F (\u06CC\u0627 /cancel \u0628\u0631\u0627\u06CC \u0627\u0646\u0635\u0631\u0627\u0641):"
      );
      return;
    }
    const reservedWords = ["start", "help", "menu", "admin", "connect", "settings", "contacts", "cancel", "ping", "report"];
    if (reservedWords.includes(cleanSlug.toLowerCase())) {
      await tg.sendMessage(
        from.id,
        "\u274C \u0627\u06CC\u0646 \u0634\u0646\u0627\u0633\u0647 \u06CC\u06A9 \u06A9\u0644\u0645\u0647 \u0631\u0632\u0631\u0648 \u0634\u062F\u0647 \u062F\u0631 \u0633\u06CC\u0633\u062A\u0645 \u0627\u0633\u062A \u0648 \u0642\u0627\u0628\u0644 \u0627\u0633\u062A\u0641\u0627\u062F\u0647 \u0646\u0645\u06CC\u200C\u0628\u0627\u0634\u062F.\n\u0644\u0637\u0641\u0627\u064B \u0634\u0646\u0627\u0633\u0647 \u062F\u06CC\u06AF\u0631\u06CC \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F:"
      );
      return;
    }
    const isAvailable = await db.isCustomTokenAvailable(cleanSlug, userHash);
    if (!isAvailable) {
      await tg.sendMessage(
        from.id,
        "\u274C \u0627\u06CC\u0646 \u0634\u0646\u0627\u0633\u0647 \u0642\u0628\u0644\u0627\u064B \u062A\u0648\u0633\u0637 \u0634\u062E\u0635 \u062F\u06CC\u06AF\u0631\u06CC \u0627\u0646\u062A\u062E\u0627\u0628 \u0634\u062F\u0647 \u0627\u0633\u062A.\n\u0644\u0637\u0641\u0627\u064B \u0634\u0646\u0627\u0633\u0647 \u062F\u06CC\u06AF\u0631\u06CC \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F:"
      );
      return;
    }
    await db.setSetting(`pending_custom_slug:${userHash}`, cleanSlug);
    await db.setSetting(`state:${userHash}`, "");
    const linkUrl = `https://t.me/${env.BOT_USERNAME}?start=${cleanSlug}`;
    const txt = `\u{1F504} <b>\u062A\u0646\u0638\u06CC\u0645 \u0644\u06CC\u0646\u06A9 \u062F\u0644\u062E\u0648\u0627\u0647 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC:</b>

\u0634\u0646\u0627\u0633\u0647 \u0627\u0646\u062A\u062E\u0627\u0628\u06CC \u0634\u0645\u0627: <code>${cleanSlug}</code>
\u0644\u06CC\u0646\u06A9 \u0634\u0645\u0627: <code>${linkUrl}</code>

\u0622\u06CC\u0627 \u0645\u0627\u06CC\u0644\u06CC\u062F \u0628\u0627 \u062A\u063A\u06CC\u06CC\u0631 \u0644\u06CC\u0646\u06A9\u060C \u0686\u062A\u200C\u0647\u0627\u06CC \u0645\u062E\u0627\u0637\u0628\u06CC\u0646\u06CC \u06A9\u0647 \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0628\u0627 \u0634\u0645\u0627 \u062F\u0631 \u062D\u0627\u0644 \u06AF\u0641\u062A\u06AF\u0648 \u0647\u0633\u062A\u0646\u062F \u0646\u06CC\u0632 <b>\u0628\u0633\u062A\u0647 \u0634\u0648\u0646\u062F</b>\u061F

\u2022 <b>\u{1F6AA} \u0628\u0633\u062A\u0646 \u0686\u062A\u200C\u0647\u0627\u06CC \u0642\u0628\u0644\u06CC:</b> \u0627\u0631\u062A\u0628\u0627\u0637 \u062A\u0645\u0627\u0645 \u0627\u0641\u0631\u0627\u062F\u06CC \u06A9\u0647 \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0628\u0627 \u0634\u0645\u0627 \u0686\u062A \u0628\u0627\u0632 \u062F\u0627\u0631\u0646\u062F \u0642\u0637\u0639 \u0645\u06CC\u200C\u0634\u0648\u062F \u0648 \u062F\u06CC\u06AF\u0631 \u0646\u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u0646\u062F \u0628\u0647 \u0634\u0645\u0627 \u067E\u06CC\u0627\u0645 \u0628\u0641\u0631\u0633\u062A\u0646\u062F \u0645\u06AF\u0631 \u0627\u06CC\u0646\u06A9\u0647 \u0631\u0648\u06CC \u0644\u06CC\u0646\u06A9 \u062C\u062F\u06CC\u062F \u0634\u0645\u0627 \u0628\u0632\u0646\u0646\u062F.

\u2022 <b>\u{1F4AC} \u0628\u0627\u0632 \u0645\u0627\u0646\u062F\u0646 \u0686\u062A\u200C\u0647\u0627\u06CC \u0642\u0628\u0644\u06CC:</b> \u0627\u0641\u0631\u0627\u062F\u06CC \u06A9\u0647 \u0627\u0632 \u0642\u0628\u0644 \u0628\u0627 \u0634\u0645\u0627 \u062F\u0631 \u062D\u0627\u0644 \u06AF\u0641\u062A\u06AF\u0648 \u0628\u0648\u062F\u0646\u062F \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u0646\u062F \u0628\u0647 \u0686\u062A \u062E\u0648\u062F \u0627\u062F\u0627\u0645\u0647 \u062F\u0647\u0646\u062F\u060C \u0627\u0645\u0627 \u0644\u06CC\u0646\u06A9 \u0642\u0628\u0644\u06CC \u0628\u0631\u0627\u06CC \u0627\u0641\u0631\u0627\u062F \u062C\u062F\u06CC\u062F \u0628\u0627\u0637\u0644 \u062E\u0648\u0627\u0647\u062F \u0634\u062F.`;
    await tg.sendMessage(from.id, txt, {
      reply_markup: customLinkConfirmKeyboard()
    });
    return;
  }
  if (currentState === "admin:rate_shield" && isAdmin) {
    const rateNum = parseInt(toEnglishDigits(text.trim()), 10);
    if (isNaN(rateNum) || rateNum < 0 || rateNum > 100) {
      await tg.sendMessage(from.id, "\u274C \u0644\u0637\u0641\u0627\u064B \u06CC\u06A9 \u0639\u062F\u062F \u0628\u06CC\u0646 \u06F0 \u062A\u0627 \u06F1\u06F0\u06F0 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F (\u06F0 \u06CC\u0639\u0646\u06CC \u062E\u0627\u0645\u0648\u0634):");
      return;
    }
    await db.setSetting("shield_rate", rateNum.toString());
    await db.setSetting(`state:${userHash}`, "");
    await tg.sendMessage(from.id, `\u2705 \u0633\u0642\u0641 \u0633\u067E\u0631 \u0633\u0631\u0627\u0633\u0631\u06CC \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u0631\u0648\u06CC ${rateNum} \u067E\u06CC\u0627\u0645 \u062F\u0631 \u062F\u0642\u06CC\u0642\u0647 \u062A\u0646\u0638\u06CC\u0645 \u0634\u062F.`);
    return;
  }
  if (currentState === "admin:broadcast" && isAdmin) {
    await db.setSetting(`state:${userHash}`, "");
    await tg.sendMessage(from.id, "\u23F3 \u062F\u0631 \u062D\u0627\u0644 \u0627\u0631\u0633\u0627\u0644 \u067E\u06CC\u0627\u0645 \u0647\u0645\u06AF\u0627\u0646\u06CC \u0628\u0647 \u06A9\u0627\u0631\u0628\u0631\u0627\u0646 \u0641\u0639\u0627\u0644...");
    const allEncryptedIds = await db.getAllUsersEncryptedIds();
    let sentCount = 0;
    let blockedCount = 0;
    const batchSize = 25;
    for (let i = 0; i < allEncryptedIds.length; i += batchSize) {
      const batch = allEncryptedIds.slice(i, i + batchSize);
      await Promise.all(
        batch.map(async (encId) => {
          try {
            const destId = await decryptTgId(encId, env.AES_KEY);
            await tg.copyMessage(destId, from.id, msg.message_id);
            sentCount++;
          } catch (e) {
            if (isUserBlockedBotError(e)) {
              blockedCount++;
              const blockedHash = await hashUserId(await decryptTgId(encId, env.AES_KEY), env.SECRET_SALT).catch(() => "");
              if (blockedHash)
                await db.setUserBotBlocked(blockedHash, true).catch(() => {
                });
            }
          }
        })
      );
      if (i + batchSize < allEncryptedIds.length) {
        await new Promise((r) => setTimeout(r, 250));
      }
    }
    await tg.sendMessage(
      from.id,
      `\u{1F4E2} \u067E\u06CC\u0627\u0645 \u0647\u0645\u06AF\u0627\u0646\u06CC \u0628\u0647 <b>${sentCount}</b> \u06A9\u0627\u0631\u0628\u0631 \u0627\u0631\u0633\u0627\u0644 \u0634\u062F.` + (blockedCount > 0 ? `
\u{1F6AB} (${blockedCount} \u06A9\u0627\u0631\u0628\u0631 \u0631\u0628\u0627\u062A \u0631\u0627 \u0645\u0633\u062F\u0648\u062F \u06A9\u0631\u062F\u0647 \u0628\u0648\u062F\u0646\u062F \u0648 \u0627\u0632 \u0644\u06CC\u0633\u062A \u0641\u0639\u0627\u0644 \u062E\u0627\u0631\u062C \u0634\u062F\u0646\u062F)` : "")
    );
    return;
  }
  if (currentState && currentState.startsWith("report_desc:")) {
    const [, targetToken, reportedMidStr] = currentState.split(":");
    await db.setSetting(`state:${userHash}`, "");
    const targetUser = await db.resolveTargetUser(targetToken);
    const caseId = generateReportCaseId();
    await tg.sendMessage(from.id, `\u{1F6A8} \u06AF\u0632\u0627\u0631\u0634 \u0634\u0645\u0627 \u0628\u0627 \u0634\u0646\u0627\u0633\u0647 \u067E\u06CC\u06AF\u06CC\u0631\u06CC <code>${caseId}</code> \u0628\u0631\u0627\u06CC \u0645\u062F\u06CC\u0631\u06CC\u062A \u0627\u0631\u0633\u0627\u0644 \u0634\u062F.`);
    const primaryAdminId = adminIds[0];
    if (primaryAdminId && targetUser) {
      const reportTxt = `\u{1F6A8} <b>\u06AF\u0632\u0627\u0631\u0634 \u062A\u062E\u0644\u0641 \u062C\u062F\u06CC\u062F (#${caseId})</b>

\u0644\u0642\u0628 \u0641\u0631\u062F \u06AF\u0632\u0627\u0631\u0634\u200C\u0634\u062F\u0647: <b>${escapeHtml2(targetUser.nickname)}</b>
\u062A\u0648\u0636\u06CC\u062D\u0627\u062A \u0634\u0627\u06A9\u06CC: <i>${escapeHtml2(text)}</i>
\u0634\u0646\u0627\u0633\u0647 \u0647\u0634 \u0634\u0627\u06A9\u06CC: <code>${userHash.slice(0, 10)}...</code>

\u067E\u06CC\u0627\u0645 \u0631\u06CC\u067E\u0648\u0631\u062A\u200C\u0634\u062F\u0647 \u062F\u0631 \u0627\u062F\u0627\u0645\u0647 \u0622\u0645\u062F\u0647 \u0627\u0633\u062A:`;
      const adminReportKb = {
        inline_keyboard: [
          [{ text: "\u{1F6AB} \u0628\u0646 \u0633\u0631\u0627\u0633\u0631\u06CC \u06A9\u0627\u0631\u0628\u0631 (Global Ban)", callback_data: `admin:ban:${targetUser.link_token}` }]
        ]
      };
      await tg.sendMessage(primaryAdminId, reportTxt, { reply_markup: adminReportKb });
      try {
        await tg.copyMessage(primaryAdminId, from.id, parseInt(reportedMidStr, 10));
      } catch (copyErr) {
        console.warn("Could not copy reported message to admin:", copyErr);
      }
    }
    return;
  }
  if (currentState && currentState.startsWith("note:")) {
    const targetRef = currentState.replace("note:", "");
    const targetUser = await db.resolveTargetUser(targetRef);
    await db.setSetting(`state:${userHash}`, "");
    if (text === "/cancel" || text === "\u0627\u0646\u0635\u0631\u0627\u0641") {
      await tg.sendMessage(from.id, "\u274C \u0639\u0645\u0644\u06CC\u0627\u062A \u062B\u0628\u062A \u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0644\u063A\u0648 \u0634\u062F.", {
        reply_markup: mainMenuBar()
      });
      return;
    }
    if (targetUser) {
      await db.saveNote(userHash, targetUser.user_id_hash, text);
      const confirmText = `\u2705 <b>\u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u0628\u0631\u0627\u06CC \xAB${targetUser.nickname}\xBB \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u0630\u062E\u06CC\u0631\u0647 \u0634\u062F:</b>

<blockquote>${escapeHtml2(text)}</blockquote>

\u{1F512} <i>(\u0627\u06CC\u0646 \u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u06A9\u0627\u0645\u0644\u0627\u064B \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u0627\u0633\u062A \u0648 \u0628\u0647 \u0647\u06CC\u0686 \u0639\u0646\u0648\u0627\u0646 \u0628\u0631\u0627\u06CC \u0637\u0631\u0641 \u0645\u0642\u0627\u0628\u0644 \u0627\u0631\u0633\u0627\u0644 \u0646\u0634\u062F)</i>`;
      await tg.sendMessage(from.id, confirmText, {
        reply_markup: noteDetailsKeyboard(targetRef)
      });
    } else {
      await tg.sendMessage(from.id, "\u274C \u0645\u062E\u0627\u0637\u0628 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F.", { reply_markup: mainMenuBar() });
    }
    return;
  }
  if (cleanCmd === "/start" || text.startsWith("/start")) {
    const parts = text.split(" ");
    if (parts.length > 1 && parts[1].trim().length > 0) {
      const rawParam = parts[1].trim();
      const cleanParam = rawParam.startsWith("u_") ? rawParam.substring(2) : rawParam;
      let targetUser = await db.getUserByLinkToken(cleanParam);
      if (!targetUser && !rawParam.startsWith("u_")) {
        targetUser = await db.getUserByLinkToken(rawParam);
      }
      if (targetUser) {
        await setupAnonymousChat(from.id, user, targetUser.link_token, db, tg, env, isNewUser);
        return;
      }
    }
    const botMode = await db.getBotMode();
    const primaryAdminId = adminIds[0];
    if (botMode === "admin_only" && !isAdmin && primaryAdminId) {
      const adminHash = await hashUserId(parseInt(primaryAdminId, 10), env.SECRET_SALT);
      let adminUser = await db.getUserByHash(adminHash);
      if (!adminUser) {
        const encAdminId = await encryptTgId(parseInt(primaryAdminId, 10), env.AES_KEY);
        adminUser = await db.createUser(
          adminHash,
          encAdminId,
          "\u0645\u062F\u06CC\u0631\u06CC\u062A",
          generateRandomToken(12),
          "direct",
          "pv"
        );
      }
      await db.setSetting(`state:${userHash}`, `target:${adminHash}`);
      await db.setSetting(`last_target:${userHash}`, adminHash);
      await tg.sendMessage(
        from.id,
        `\u{1F512} <b>\u0627\u0631\u062A\u0628\u0627\u0637 \u0645\u0633\u062A\u0642\u06CC\u0645 \u0648 \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0627 \u0645\u062F\u06CC\u0631\u06CC\u062A</b>

\u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0627\u06CC\u0646 \u0631\u0628\u0627\u062A \u0628\u0647 \u0635\u0648\u0631\u062A \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u0628\u0631\u0627\u06CC \u0627\u0631\u0633\u0627\u0644 \u067E\u06CC\u0627\u0645 \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0647 <b>\u0645\u062F\u06CC\u0631\u06CC\u062A</b> \u062A\u0646\u0638\u06CC\u0645 \u0634\u062F\u0647 \u0627\u0633\u062A.
\u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC (\u0645\u062A\u0646\u060C \u0639\u06A9\u0633\u060C \u0648\u06CC\u0633\u060C \u0648\u06CC\u062F\u06CC\u0648 \u06CC\u0627 \u0641\u0627\u06CC\u0644) \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F\u060C \u0628\u0647 \u0635\u0648\u0631\u062A \u06A9\u0627\u0645\u0644\u0627\u064B \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u0628\u0647 \u062F\u0633\u062A \u0645\u062F\u06CC\u0631\u06CC\u062A \u062E\u0648\u0627\u0647\u062F \u0631\u0633\u06CC\u062F:`,
        { reply_markup: cancelChatKeyboard("\u0645\u062F\u06CC\u0631\u06CC\u062A") }
      );
      return;
    }
    if (isNewUser) {
      await db.setSetting(`state:${userHash}`, "nickname:set");
    }
    const nicknameNotice = isNewUser ? `
\u{1F3AD} \u0644\u0642\u0628 \u062A\u0635\u0627\u062F\u0641\u06CC \u0634\u0645\u0627: <b>${user.nickname}</b>
(\u0627\u06AF\u0631 \u0645\u0627\u06CC\u0644\u06CC\u062F \u0647\u0645\u06CC\u0646 \u0627\u0644\u0627\u0646 \u0644\u0642\u0628 \u062F\u0644\u062E\u0648\u0627\u0647 \u062E\u0648\u062F \u0631\u0627 \u062A\u0627\u06CC\u067E \u0648 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F \u062A\u0627 \u062B\u0628\u062A \u0634\u0648\u062F\u060C \u06CC\u0627 \u0628\u0639\u062F\u0627\u064B \u062F\u0631 \u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u062A\u063A\u06CC\u06CC\u0631 \u062F\u0647\u06CC\u062F)` : `
\u0644\u0642\u0628 \u0641\u0639\u0644\u06CC \u0634\u0645\u0627: <b>${user.nickname}</b>`;
    const welcome = `\u{1F3AD} \u0628\u0647 \u0631\u0628\u0627\u062A \u067E\u06CC\u0627\u0645 \u0646\u0627\u0634\u0646\u0627\u0633 <b>Faceless</b> \u062E\u0648\u0634 \u0622\u0645\u062F\u06CC\u062F!

\u0627\u06CC\u0646\u062C\u0627 \u0647\u06CC\u0686 \u067E\u06CC\u0627\u0645\u06CC \u062F\u0631 \u0633\u0631\u0648\u0631 \u0630\u062E\u06CC\u0631\u0647 \u0646\u0645\u06CC\u200C\u0634\u0648\u062F \u0648 \u0647\u0648\u06CC\u062A \u0634\u0645\u0627 \u06A9\u0627\u0645\u0644\u0627\u064B \u0631\u0645\u0632\u0646\u06AF\u0627\u0631\u06CC \u0634\u062F\u0647 \u0648 \u0627\u0645\u0646 \u0627\u0633\u062A.${nicknameNotice}

\u{1F4E2} <b>\u06A9\u0627\u0646\u0627\u0644 \u0631\u0633\u0645\u06CC \u0627\u0637\u0644\u0627\u0639\u200C\u0631\u0633\u0627\u0646\u06CC:</b> @vpnclashfa
\u0627\u0632 \u0645\u0646\u0648\u06CC \u0632\u06CC\u0631 \u0628\u0631\u0627\u06CC \u0645\u062F\u06CC\u0631\u06CC\u062A \u0648 \u062F\u0631\u06CC\u0627\u0641\u062A \u0644\u06CC\u0646\u06A9 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u0627\u0633\u062A\u0641\u0627\u062F\u0647 \u06A9\u0646\u06CC\u062F:`;
    const lastTargetHash = await db.getSetting(`last_target:${userHash}`);
    let activeChatTarget = null;
    if (lastTargetHash) {
      const ltUser = await db.getUserByHash(lastTargetHash);
      if (ltUser && ltUser.is_link_active === 1) {
        activeChatTarget = { nickname: ltUser.nickname, token: ltUser.link_token };
      }
    }
    const isGlobalRandom = await db.isGlobalRandomChatEnabled();
    const isUserRandom = await db.isUserRandomChatEnabled(userHash);
    await tg.sendMessage(from.id, welcome, {
      reply_markup: mainMenuBar()
    });
    await tg.sendMessage(from.id, "\u{1F3E0} <b>\u0645\u0646\u0648\u06CC \u0627\u0635\u0644\u06CC:</b>", {
      reply_markup: mainMenuInlineKeyboard(user, env.BOT_USERNAME, isAdmin, activeChatTarget, isUserRandom, isGlobalRandom)
    });
    return;
  }
  if (text === "\u{1F3E0} \u0645\u0646\u0648" || cleanCmd === "/menu") {
    const lastTargetHash = await db.getSetting(`last_target:${userHash}`);
    let activeChatTarget = null;
    if (lastTargetHash) {
      const ltUser = await db.getUserByHash(lastTargetHash);
      if (ltUser && ltUser.is_link_active === 1) {
        activeChatTarget = { nickname: ltUser.nickname, token: ltUser.link_token };
      }
    }
    const isGlobalRandom = await db.isGlobalRandomChatEnabled();
    const isUserRandom = await db.isUserRandomChatEnabled(userHash);
    await tg.sendMessage(from.id, "\u{1F3E0} <b>\u0645\u0646\u0648\u06CC \u0627\u0635\u0644\u06CC:</b>", {
      reply_markup: mainMenuInlineKeyboard(user, env.BOT_USERNAME, isAdmin, activeChatTarget, isUserRandom, isGlobalRandom)
    });
    return;
  }
  if (cleanCmd === "/resume" || cleanCmd === "/chat") {
    const lastTargetHash = await db.getSetting(`last_target:${userHash}`);
    if (lastTargetHash) {
      const targetUser = await db.getUserByHash(lastTargetHash);
      if (targetUser && targetUser.is_link_active === 1) {
        if (targetUser.is_bot_blocked === 1) {
          await tg.sendMessage(from.id, "\u274C <b>\u0627\u0631\u0633\u0627\u0644 \u067E\u06CC\u0627\u0645 \u0627\u0645\u06A9\u0627\u0646\u200C\u067E\u0630\u06CC\u0631 \u0646\u06CC\u0633\u062A:</b>\n\u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u0631\u0628\u0627\u062A \u0631\u0627 \u0645\u062A\u0648\u0642\u0641 \u06CC\u0627 \u0645\u0633\u062F\u0648\u062F \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A.");
          return;
        }
        await db.setSetting(`state:${userHash}`, `target:${lastTargetHash}`);
        await tg.sendMessage(
          from.id,
          `\u{1F48C} \u062F\u0631 \u062D\u0627\u0644 \u0627\u062F\u0627\u0645\u0647 \u06AF\u0641\u062A\u06AF\u0648 \u0628\u0627 <b>${targetUser.nickname}</b> \u0647\u0633\u062A\u06CC\u062F...
\u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC \u0628\u0641\u0631\u0633\u062A\u06CC\u062F \u0628\u0631\u0627\u06CC \u0627\u06CC\u0634\u0627\u0646 \u0627\u0631\u0633\u0627\u0644 \u062E\u0648\u0627\u0647\u062F \u0634\u062F.`,
          { reply_markup: cancelChatKeyboard(targetUser.nickname) }
        );
        return;
      }
    }
    await tg.sendMessage(from.id, "\u274C \u06AF\u0641\u062A\u06AF\u0648\u06CC \u0641\u0639\u0627\u0644\u06CC \u0628\u0631\u0627\u06CC \u0628\u0627\u0632\u06AF\u0634\u062A \u0648\u062C\u0648\u062F \u0646\u062F\u0627\u0631\u062F. \u0644\u0637\u0641\u0627\u064B \u0627\u0628\u062A\u062F\u0627 \u0631\u0648\u06CC \u0644\u06CC\u0646\u06A9 \u06CC\u06A9 \u0645\u062E\u0627\u0637\u0628 \u06A9\u0644\u06CC\u06A9 \u06A9\u0646\u06CC\u062F.");
    return;
  }
  if (cleanCmd === "/group") {
    const connectedGroup = await db.getUserConnectedGroup(userHash);
    const deliveryDest = await db.getDeliveryDestination(userHash);
    if (connectedGroup && connectedGroup.is_active === 1) {
      const destLabel = deliveryDest === "group" ? "\u{1F465} \u06AF\u0631\u0648\u0647 \u062A\u0627\u067E\u06CC\u06A9\u200C\u062F\u0627\u0631" : "\u{1F916} \u067E\u06CC\u200C\u0648\u06CC \u0631\u0628\u0627\u062A";
      await tg.sendMessage(
        from.id,
        `\u{1F465} <b>\u0648\u0636\u0639\u06CC\u062A \u0627\u062A\u0635\u0627\u0644 \u0628\u0647 \u06AF\u0631\u0648\u0647:</b>
\u0648\u0636\u0639\u06CC\u062A: \u0645\u062A\u0635\u0644 \u2705
\u0645\u0642\u0635\u062F \u0641\u0639\u0644\u06CC \u062A\u062D\u0648\u06CC\u0644 \u067E\u06CC\u0627\u0645\u200C\u0647\u0627: <b>${destLabel}</b>

\u0628\u0631\u0627\u06CC \u062A\u063A\u06CC\u06CC\u0631 \u0645\u0642\u0635\u062F \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u06CC\u062F \u0627\u0632 \u062F\u06A9\u0645\u0647 \u0632\u06CC\u0631 \u06CC\u0627 \u0628\u062E\u0634 \u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u0627\u0633\u062A\u0641\u0627\u062F\u0647 \u06A9\u0646\u06CC\u062F:`,
        {
          reply_markup: {
            inline_keyboard: [
              [{ text: `\u{1F4CD} \u062A\u063A\u06CC\u06CC\u0631 \u0645\u0642\u0635\u062F \u0628\u0647 ${deliveryDest === "group" ? "\u{1F916} \u067E\u06CC\u200C\u0648\u06CC" : "\u{1F465} \u06AF\u0631\u0648\u0647"}`, callback_data: "set:toggle_dest" }],
              [{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u0645\u0646\u0648", callback_data: "menu:main" }]
            ]
          }
        }
      );
    } else {
      await tg.sendMessage(
        from.id,
        `\u{1F465} <b>\u0627\u062A\u0635\u0627\u0644 \u067E\u06CC\u0627\u0645\u200C\u0647\u0627\u06CC \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0647 \u06AF\u0631\u0648\u0647 \u062A\u0627\u067E\u06CC\u06A9\u200C\u062F\u0627\u0631:</b>

\u0634\u0645\u0627 \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u06CC\u062F \u06CC\u06A9 \u0633\u0648\u067E\u0631\u06AF\u0631\u0648\u0647 \u0628\u0627 \u0642\u0627\u0628\u0644\u06CC\u062A \u062A\u0627\u067E\u06CC\u06A9 (Topics) \u0628\u0633\u0627\u0632\u06CC\u062F\u060C \u0631\u0628\u0627\u062A \u0631\u0627 \u0628\u0647 \u0622\u0646 \u0627\u0636\u0627\u0641\u0647 \u06A9\u0631\u062F\u0647 \u0648 \u0627\u062F\u0645\u06CC\u0646 \u06A9\u0646\u06CC\u062F\u060C \u0633\u067E\u0633 \u062F\u0631 \u06AF\u0631\u0648\u0647 \u062F\u0633\u062A\u0648\u0631 <code>/connect</code> \u0631\u0627 \u0628\u0641\u0631\u0633\u062A\u06CC\u062F.
\u0627\u0632 \u0622\u0646 \u067E\u0633 \u067E\u06CC\u0627\u0645\u200C\u0647\u0627\u06CC \u0647\u0631 \u0641\u0631\u062F \u0646\u0627\u0634\u0646\u0627\u0633 \u062F\u0631 \u06CC\u06A9 \u062A\u0627\u067E\u06CC\u06A9 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u062F\u0631 \u06AF\u0631\u0648\u0647 \u0634\u0645\u0627 \u0642\u0631\u0627\u0631 \u0645\u06CC\u200C\u06AF\u06CC\u0631\u062F \u0648 \u0647\u0631 \u067E\u0627\u0633\u062E\u06CC \u062F\u0627\u062E\u0644 \u0622\u0646 \u062A\u0627\u067E\u06CC\u06A9 \u0628\u062F\u0647\u06CC\u062F\u060C \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0647 \u067E\u06CC\u200C\u0648\u06CC \u0627\u0648 \u0641\u0631\u0633\u062A\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F!`
      );
    }
    return;
  }
  if (text === "\u{1F465} \u0645\u062E\u0627\u0637\u0628\u06CC\u0646 \u0645\u0646" || cleanCmd === "/contacts") {
    await showContactsList(from.id, userHash, db, tg);
    return;
  }
  if (text === "\u{1F517} \u0644\u06CC\u0646\u06A9 \u0645\u0646" || cleanCmd === "/mylink") {
    const botMode = await db.getBotMode();
    if (botMode === "admin_only" && !isAdmin) {
      await tg.sendMessage(
        from.id,
        "\u26A0\uFE0F \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0631\u0628\u0627\u062A \u062F\u0631 \u062D\u0627\u0644\u062A \u0627\u0631\u062A\u0628\u0627\u0637 \u0645\u0633\u062A\u0642\u06CC\u0645 \u0628\u0627 \u0645\u062F\u06CC\u0631\u06CC\u062A \u0642\u0631\u0627\u0631 \u062F\u0627\u0631\u062F \u0648 \u0627\u0645\u06A9\u0627\u0646 \u0627\u06CC\u062C\u0627\u062F \u0644\u06CC\u0646\u06A9 \u0634\u062E\u0635\u06CC \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u0627\u0633\u062A."
      );
      return;
    }
    const isCustom = await db.getSetting(`custom_link:${userHash}`) === "1";
    const linkParam = isCustom ? user.link_token : `u_${user.link_token}`;
    const linkUrl = `https://t.me/${env.BOT_USERNAME}?start=${linkParam}`;
    const txt = `\u{1F517} <b>\u0644\u06CC\u0646\u06A9 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u067E\u06CC\u0627\u0645 \u0646\u0627\u0634\u0646\u0627\u0633 \u0634\u0645\u0627:</b>

<code>${linkUrl}</code>

\u0627\u06CC\u0646 \u0644\u06CC\u0646\u06A9 \u0631\u0627 \u062F\u0631 \u0628\u06CC\u0648 \u06CC\u0627 \u06A9\u0627\u0646\u0627\u0644 \u062E\u0648\u062F \u0642\u0631\u0627\u0631 \u062F\u0647\u06CC\u062F \u062A\u0627 \u0628\u0642\u06CC\u0647 \u0628\u062A\u0648\u0627\u0646\u0646\u062F \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0647 \u0634\u0645\u0627 \u067E\u06CC\u0627\u0645 \u0628\u0641\u0631\u0633\u062A\u0646\u062F.`;
    await tg.sendMessage(from.id, txt, {
      reply_markup: linkManagementKeyboard(user.link_token, user.is_link_active === 1, env.BOT_USERNAME, isCustom)
    });
    return;
  }
  if (text === "\u2699\uFE0F \u062A\u0646\u0638\u06CC\u0645\u0627\u062A" || cleanCmd === "/settings") {
    const filters = await db.getMediaFilters(userHash);
    const connectedGroup = await db.getUserConnectedGroup(userHash);
    const deliveryDest = await db.getDeliveryDestination(userHash);
    const burstDelay = await db.getBurstDelaySetting(userHash);
    const isGlobalRandom = await db.isGlobalRandomChatEnabled();
    const isUserRandom = await db.isUserRandomChatEnabled(userHash);
    await tg.sendMessage(from.id, "\u2699\uFE0F <b>\u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u062D\u0633\u0627\u0628 \u06A9\u0627\u0631\u0628\u0631\u06CC \u0648 \u0641\u06CC\u0644\u062A\u0631 \u0631\u0633\u0627\u0646\u0647\u200C\u0647\u0627:</b>", {
      reply_markup: settingsKeyboard(
        user,
        filters,
        !!(connectedGroup && connectedGroup.is_active === 1),
        deliveryDest,
        env.BOT_USERNAME,
        burstDelay,
        isUserRandom,
        isGlobalRandom
      )
    });
    return;
  }
  if (text === "\u{1F4D6} \u0631\u0627\u0647\u0646\u0645\u0627 \u0648 \u0627\u0645\u0646\u06CC\u062A" || cleanCmd === "/help") {
    await showHelpMessage(from.id, tg);
    return;
  }
  if (cleanCmd === "/admin" && isAdmin) {
    const shieldEnabled = await db.getSetting("shield_enabled", env.DEFAULT_SHIELD_ENABLED || "false") === "true";
    const shieldRate = await db.getSetting("shield_rate", env.DEFAULT_RATE_LIMIT_PER_MINUTE || "5");
    const botMode = await db.getBotMode();
    const isGlobalRandom = await db.isGlobalRandomChatEnabled();
    await tg.sendMessage(from.id, "\u{1F6E1} <b>\u067E\u0646\u0644 \u0645\u062F\u06CC\u0631\u06CC\u062A \u0627\u062F\u0645\u06CC\u0646 Faceless:</b>", {
      reply_markup: adminPanelKeyboard(shieldEnabled, shieldRate, botMode, isGlobalRandom)
    });
    return;
  }
  if (text === "\u{1F3B2} \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC" || cleanCmd === "/random") {
    const isGlobal = await db.isGlobalRandomChatEnabled();
    if (!isGlobal) {
      await tg.sendMessage(
        from.id,
        "\u26A0\uFE0F \u0642\u0627\u0628\u0644\u06CC\u062A \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u062A\u0648\u0633\u0637 \u0645\u062F\u06CC\u0631\u06CC\u062A \u0631\u0628\u0627\u062A \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u0634\u062F\u0647 \u0627\u0633\u062A.",
        { reply_markup: mainMenuBar() }
      );
      return;
    }
    const isUserEnabled = await db.isUserRandomChatEnabled(userHash);
    if (!isUserEnabled) {
      await tg.sendMessage(
        from.id,
        "\u{1F3B2} <b>\u0642\u0627\u0628\u0644\u06CC\u062A \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC (Random Chat) \u062F\u0631 \u062D\u0633\u0627\u0628 \u0634\u0645\u0627 \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u0627\u0633\u062A!</b>\n\n\u0628\u0627 \u0641\u0639\u0627\u0644\u200C\u0633\u0627\u0632\u06CC \u0627\u06CC\u0646 \u0642\u0627\u0628\u0644\u06CC\u062A\u060C \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u06CC\u062F \u0628\u0647 \u0635\u0648\u0631\u062A \u06A9\u0627\u0645\u0644\u0627\u064B \u0646\u0627\u0634\u0646\u0627\u0633 \u0648 \u062A\u0635\u0627\u062F\u0641\u06CC \u0628\u0627 \u0633\u0627\u06CC\u0631 \u06A9\u0627\u0631\u0628\u0631\u0627\u0646 \u0631\u0628\u0627\u062A \u06A9\u0647 \u0627\u06CC\u0646 \u06AF\u0632\u06CC\u0646\u0647 \u0631\u0627 \u0631\u0648\u0634\u0646 \u06A9\u0631\u062F\u0647\u200C\u0627\u0646\u062F \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0648\u06CC\u062F.\n\n\u0622\u06CC\u0627 \u0645\u0627\u06CC\u0644\u06CC\u062F \u0647\u0645\u200C\u0627\u06A9\u0646\u0648\u0646 \u0627\u06CC\u0646 \u0642\u0627\u0628\u0644\u06CC\u062A \u0631\u0627 \u0641\u0639\u0627\u0644 \u06A9\u0646\u06CC\u062F\u061F",
        {
          reply_markup: {
            inline_keyboard: [
              [{ text: "\u26A1\uFE0F \u0641\u0639\u0627\u0644\u200C\u0633\u0627\u0632\u06CC \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC", callback_data: "toggle:random_chat:enable" }],
              [{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u0645\u0646\u0648", callback_data: "menu:main" }]
            ]
          }
        }
      );
      return;
    }
    const activePartner = await db.getActiveRandomPartner(userHash);
    if (activePartner) {
      await tg.sendMessage(
        from.id,
        "\u{1F4AC} \u0634\u0645\u0627 \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u062F\u0631 \u06CC\u06A9 \u06AF\u0641\u062A\u06AF\u0648\u06CC \u062A\u0635\u0627\u062F\u0641\u06CC \u0641\u0639\u0627\u0644 \u0647\u0633\u062A\u06CC\u062F.\n\u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F \u0628\u0631\u0627\u06CC \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0641\u0631\u0633\u062A\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F:",
        { reply_markup: randomChatSessionKeyboard() }
      );
      return;
    }
    const inQueue = await db.isInRandomQueue(userHash);
    if (inQueue) {
      await tg.sendMessage(
        from.id,
        "\u{1F50D} \u0634\u0645\u0627 \u0647\u0645\u200C\u0627\u06A9\u0646\u0648\u0646 \u062F\u0631 \u0635\u0641 \u062C\u0633\u062A\u062C\u0648\u06CC \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0642\u0631\u0627\u0631 \u062F\u0627\u0631\u06CC\u062F.\n\u0628\u0647 \u0645\u062D\u0636 \u0648\u0631\u0648\u062F \u06A9\u0627\u0631\u0628\u0631 \u062F\u06CC\u06AF\u0631\u060C \u0627\u062A\u0635\u0627\u0644 \u0628\u0631\u0642\u0631\u0627\u0631 \u062E\u0648\u0627\u0647\u062F \u0634\u062F...",
        { reply_markup: randomChatSearchKeyboard() }
      );
      return;
    }
    const partnerHash = await db.findRandomPartner(userHash);
    if (partnerHash) {
      await db.startRandomSession(userHash, partnerHash);
      const partnerUser = await db.getUserByHash(partnerHash);
      if (partnerUser) {
        try {
          const partnerTgId = await decryptTgId(partnerUser.encrypted_tg_id, env.AES_KEY);
          await tg.sendMessage(
            partnerTgId,
            "\u{1F389} <b>\u06CC\u06A9 \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u067E\u06CC\u062F\u0627 \u0634\u062F!</b>\n\n\u0633\u0644\u0627\u0645 \u06A9\u0646\u06CC\u062F! \u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F \u0628\u0647 \u0635\u0648\u0631\u062A \u06A9\u0627\u0645\u0644\u0627\u064B \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0631\u0627\u06CC \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0641\u0631\u0633\u062A\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F.\n\n\u{1F4A1} \u0628\u0631\u0627\u06CC \u067E\u0627\u06CC\u0627\u0646 \u0686\u062A\u060C \u0631\u0641\u062A\u0646 \u0628\u0647 \u0646\u0641\u0631 \u0628\u0639\u062F\u06CC \u06CC\u0627 \u0645\u0633\u062F\u0648\u062F\u0633\u0627\u0632\u06CC \u0627\u0632 \u062F\u06A9\u0645\u0647\u200C\u0647\u0627\u06CC \u0632\u06CC\u0631 \u0627\u0633\u062A\u0641\u0627\u062F\u0647 \u06A9\u0646\u06CC\u062F:",
            { reply_markup: randomChatSessionKeyboard() }
          );
        } catch (e) {
          if (isUserBlockedBotError(e)) {
            await db.endRandomSession(userHash);
            await db.removeFromRandomQueue(partnerHash);
            await db.setUserRandomChatEnabled(partnerHash, false);
            await db.addToRandomQueue(userHash);
            await tg.sendMessage(
              from.id,
              "\u{1F50D} <b>\u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0647\u0645\u200C\u0635\u062D\u0628\u062A\u06CC \u0622\u0646\u0644\u0627\u06CC\u0646 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F!</b>\n\n\u0634\u0645\u0627 \u062F\u0631 \u0635\u0641 \u0627\u0646\u062A\u0638\u0627\u0631 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0642\u0631\u0627\u0631 \u06AF\u0631\u0641\u062A\u06CC\u062F. \u0628\u0647 \u0645\u062D\u0636 \u0627\u06CC\u0646\u06A9\u0647 \u06A9\u0627\u0631\u0628\u0631 \u062F\u06CC\u06AF\u0631\u06CC \u0648\u0627\u0631\u062F \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0634\u0648\u062F\u060C \u0628\u0647 \u0635\u0648\u0631\u062A \u062E\u0648\u062F\u06A9\u0627\u0631 \u0628\u0647 \u0634\u0645\u0627 \u0645\u062A\u0635\u0644 \u062E\u0648\u0627\u0647\u062F \u0634\u062F.\n\n<i>\u0644\u0637\u0641\u0627\u064B \u0645\u0646\u062A\u0638\u0631 \u0628\u0645\u0627\u0646\u06CC\u062F...</i>",
              { reply_markup: randomChatSearchKeyboard() }
            );
            return;
          }
        }
      }
      await tg.sendMessage(
        from.id,
        "\u{1F389} <b>\u06CC\u06A9 \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u067E\u06CC\u062F\u0627 \u0634\u062F!</b>\n\n\u0633\u0644\u0627\u0645 \u06A9\u0646\u06CC\u062F! \u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F \u0628\u0647 \u0635\u0648\u0631\u062A \u06A9\u0627\u0645\u0644\u0627\u064B \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0631\u0627\u06CC \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0641\u0631\u0633\u062A\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F.\n\n\u{1F4A1} \u0628\u0631\u0627\u06CC \u067E\u0627\u06CC\u0627\u0646 \u0686\u062A\u060C \u0631\u0641\u062A\u0646 \u0628\u0647 \u0646\u0641\u0631 \u0628\u0639\u062F\u06CC \u06CC\u0627 \u0645\u0633\u062F\u0648\u062F\u0633\u0627\u0632\u06CC \u0627\u0632 \u062F\u06A9\u0645\u0647\u200C\u0647\u0627\u06CC \u0632\u06CC\u0631 \u0627\u0633\u062A\u0641\u0627\u062F\u0647 \u06A9\u0646\u06CC\u062F:",
        { reply_markup: randomChatSessionKeyboard() }
      );
      return;
    }
    await db.addToRandomQueue(userHash);
    await tg.sendMessage(
      from.id,
      "\u{1F50D} <b>\u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0647\u0645\u200C\u0635\u062D\u0628\u062A\u06CC \u0622\u0646\u0644\u0627\u06CC\u0646 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F!</b>\n\n\u0634\u0645\u0627 \u062F\u0631 \u0635\u0641 \u0627\u0646\u062A\u0638\u0627\u0631 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0642\u0631\u0627\u0631 \u06AF\u0631\u0641\u062A\u06CC\u062F. \u0628\u0647 \u0645\u062D\u0636 \u0627\u06CC\u0646\u06A9\u0647 \u06A9\u0627\u0631\u0628\u0631 \u062F\u06CC\u06AF\u0631\u06CC \u0648\u0627\u0631\u062F \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0634\u0648\u062F\u060C \u0628\u0647 \u0635\u0648\u0631\u062A \u062E\u0648\u062F\u06A9\u0627\u0631 \u0628\u0647 \u0634\u0645\u0627 \u0645\u062A\u0635\u0644 \u062E\u0648\u0627\u0647\u062F \u0634\u062F.\n\n<i>\u0644\u0637\u0641\u0627\u064B \u0645\u0646\u062A\u0638\u0631 \u0628\u0645\u0627\u0646\u06CC\u062F...</i>",
      { reply_markup: randomChatSearchKeyboard() }
    );
    return;
  }
  if (cleanCmd === "/stop" || cleanCmd === "/end") {
    const activePartner = await db.getActiveRandomPartner(userHash);
    if (activePartner) {
      await db.endRandomSession(userHash);
      const partnerUser = await db.getUserByHash(activePartner);
      if (partnerUser) {
        try {
          const pTgId = await decryptTgId(partnerUser.encrypted_tg_id, env.AES_KEY);
          await tg.sendMessage(
            pTgId,
            "\u23F9 <b>\u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0631\u0627 \u067E\u0627\u06CC\u0627\u0646 \u062F\u0627\u062F.</b>",
            { reply_markup: randomChatEndedKeyboard() }
          );
        } catch (e) {
        }
      }
      await tg.sendMessage(
        from.id,
        "\u23F9 <b>\u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u067E\u0627\u06CC\u0627\u0646 \u06CC\u0627\u0641\u062A.</b>",
        { reply_markup: randomChatEndedKeyboard() }
      );
      return;
    }
  }
  if (cleanCmd === "/next") {
    const activePartner = await db.getActiveRandomPartner(userHash);
    if (activePartner) {
      await db.endRandomSession(userHash);
      const partnerUser = await db.getUserByHash(activePartner);
      if (partnerUser) {
        try {
          const pTgId = await decryptTgId(partnerUser.encrypted_tg_id, env.AES_KEY);
          await tg.sendMessage(
            pTgId,
            "\u23F9 <b>\u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0686\u062A \u0631\u0627 \u062A\u0631\u06A9 \u06A9\u0631\u062F.</b>",
            { reply_markup: randomChatEndedKeyboard() }
          );
        } catch (e) {
        }
      }
    }
    const partnerHash = await db.findRandomPartner(userHash);
    if (partnerHash) {
      await db.startRandomSession(userHash, partnerHash);
      const nextUser = await db.getUserByHash(partnerHash);
      if (nextUser) {
        try {
          const nTgId = await decryptTgId(nextUser.encrypted_tg_id, env.AES_KEY);
          await tg.sendMessage(
            nTgId,
            "\u{1F389} <b>\u06CC\u06A9 \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u067E\u06CC\u062F\u0627 \u0634\u062F!</b>\n\n\u0633\u0644\u0627\u0645 \u06A9\u0646\u06CC\u062F! \u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F \u0628\u0647 \u0635\u0648\u0631\u062A \u06A9\u0627\u0645\u0644\u0627\u064B \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0631\u0627\u06CC \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0641\u0631\u0633\u062A\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F.",
            { reply_markup: randomChatSessionKeyboard() }
          );
        } catch (e) {
          if (isUserBlockedBotError(e)) {
            await db.endRandomSession(userHash);
            await db.removeFromRandomQueue(partnerHash);
            await db.setUserRandomChatEnabled(partnerHash, false);
            await db.addToRandomQueue(userHash);
            await tg.sendMessage(
              from.id,
              "\u{1F50D} <b>\u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0647\u0645\u200C\u0635\u062D\u0628\u062A\u06CC \u0622\u0646\u0644\u0627\u06CC\u0646 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F!</b>\n\n\u0634\u0645\u0627 \u062F\u0631 \u0635\u0641 \u0627\u0646\u062A\u0638\u0627\u0631 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0642\u0631\u0627\u0631 \u06AF\u0631\u0641\u062A\u06CC\u062F. \u0628\u0647 \u0645\u062D\u0636 \u0648\u0631\u0648\u062F \u06A9\u0627\u0631\u0628\u0631 \u062F\u06CC\u06AF\u0631\u060C \u0627\u062A\u0635\u0627\u0644 \u0628\u0631\u0642\u0631\u0627\u0631 \u062E\u0648\u0627\u0647\u062F \u0634\u062F.",
              { reply_markup: randomChatSearchKeyboard() }
            );
            return;
          }
        }
      }
      await tg.sendMessage(
        from.id,
        "\u{1F389} <b>\u06CC\u06A9 \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u062C\u062F\u06CC\u062F \u067E\u06CC\u062F\u0627 \u0634\u062F!</b>\n\n\u0633\u0644\u0627\u0645 \u06A9\u0646\u06CC\u062F! \u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F \u0628\u0647 \u0635\u0648\u0631\u062A \u06A9\u0627\u0645\u0644\u0627\u064B \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0631\u0627\u06CC \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0641\u0631\u0633\u062A\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F.",
        { reply_markup: randomChatSessionKeyboard() }
      );
      return;
    }
    await db.addToRandomQueue(userHash);
    await tg.sendMessage(
      from.id,
      "\u{1F50D} <b>\u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0647\u0645\u200C\u0635\u062D\u0628\u062A\u06CC \u0622\u0646\u0644\u0627\u06CC\u0646 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F!</b>\n\n\u0634\u0645\u0627 \u062F\u0631 \u0635\u0641 \u0627\u0646\u062A\u0638\u0627\u0631 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0642\u0631\u0627\u0631 \u06AF\u0631\u0641\u062A\u06CC\u062F. \u0628\u0647 \u0645\u062D\u0636 \u0648\u0631\u0648\u062F \u06A9\u0627\u0631\u0628\u0631 \u062F\u06CC\u06AF\u0631\u060C \u0627\u062A\u0635\u0627\u0644 \u0628\u0631\u0642\u0631\u0627\u0631 \u062E\u0648\u0627\u0647\u062F \u0634\u062F.",
      { reply_markup: randomChatSearchKeyboard() }
    );
    return;
  }
  if (text.startsWith("/")) {
    let targetHashForCmd = await db.getSetting(`last_target:${userHash}`);
    if (msg.message_thread_id) {
      const topicMapping = await db.getTopicMapping(from.id, msg.message_thread_id);
      if (topicMapping) {
        targetHashForCmd = topicMapping.sender_hash;
      }
    }
    let activeTargetUser = null;
    if (targetHashForCmd) {
      activeTargetUser = await db.getUserByHash(targetHashForCmd);
    }
    if (cleanCmd === "/connect" || cleanCmd === "/setgroup") {
      const conn = await db.getUserConnectedGroup(userHash);
      if (conn && conn.is_active === 1) {
        await tg.sendMessage(
          from.id,
          "\u{1F465} <b>\u0648\u0636\u0639\u06CC\u062A \u0627\u062A\u0635\u0627\u0644 \u0628\u0647 \u06AF\u0631\u0648\u0647:</b>\n\u062D\u0633\u0627\u0628 \u0634\u0645\u0627 \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0628\u0647 \u06CC\u06A9 \u06AF\u0631\u0648\u0647 \u062A\u0627\u067E\u06CC\u06A9\u200C\u062F\u0627\u0631 \u0645\u062A\u0635\u0644 \u0627\u0633\u062A.\n\u0628\u0631\u0627\u06CC \u0642\u0637\u0639 \u0627\u062A\u0635\u0627\u0644 \u062F\u0633\u062A\u0648\u0631 /disconnect \u0631\u0627 \u0627\u0631\u0633\u0627\u0644 \u0641\u0631\u0645\u0627\u06CC\u06CC\u062F.",
          {
            reply_markup: activeTargetUser ? chatContinuationKeyboard(activeTargetUser.nickname) : void 0
          }
        );
      } else {
        await tg.sendMessage(
          from.id,
          `\u{1F465} <b>\u0631\u0627\u0647\u0646\u0645\u0627\u06CC \u0627\u062A\u0635\u0627\u0644 \u0631\u0628\u0627\u062A \u0628\u0647 \u06AF\u0631\u0648\u0647 \u062A\u0627\u067E\u06CC\u06A9\u200C\u062F\u0627\u0631:</b>

\u06F1. \u06CC\u06A9 \u0633\u0648\u067E\u0631\u06AF\u0631\u0648\u0647 \u0628\u0627 \u0642\u0627\u0628\u0644\u06CC\u062A \u062A\u0627\u067E\u06CC\u06A9 (Topics) \u0628\u0633\u0627\u0632\u06CC\u062F \u06CC\u0627 \u0648\u0627\u0631\u062F \u06AF\u0631\u0648\u0647 \u062E\u0648\u062F \u0634\u0648\u06CC\u062F.
\u06F2. \u0631\u0628\u0627\u062A \u0631\u0627 \u0628\u0647 \u0639\u0646\u0648\u0627\u0646 \u0627\u062F\u0645\u06CC\u0646 (\u0628\u0627 \u062F\u0633\u062A\u0631\u0633\u06CC Manage Topics) \u0628\u0647 \u06AF\u0631\u0648\u0647 \u0627\u0636\u0627\u0641\u0647 \u06A9\u0646\u06CC\u062F.
\u06F3. \u062F\u0633\u062A\u0648\u0631 <code>/connect</code> \u0631\u0627 <b>\u062F\u0627\u062E\u0644 \u0647\u0645\u0627\u0646 \u06AF\u0631\u0648\u0647</b> \u0627\u0631\u0633\u0627\u0644 \u0641\u0631\u0645\u0627\u06CC\u06CC\u062F \u062A\u0627 \u0627\u062A\u0635\u0627\u0644 \u0628\u0631\u0642\u0631\u0627\u0631 \u0634\u0648\u062F.`,
          {
            reply_markup: {
              inline_keyboard: [
                [{ text: "\u2795 \u0627\u0641\u0632\u0648\u062F\u0646 \u0631\u0628\u0627\u062A \u0628\u0647 \u06AF\u0631\u0648\u0647", url: `https://t.me/${env.BOT_USERNAME}?startgroup=connect` }],
                ...activeTargetUser ? [[{ text: `\u{1F4AC} \u0627\u062F\u0627\u0645\u0647 \u0686\u062A \u0628\u0627 ${activeTargetUser.nickname}`, callback_data: "chat:resume" }]] : []
              ]
            }
          }
        );
      }
      return;
    }
    if (cleanCmd === "/disconnect") {
      await db.disconnectUserGroup(userHash);
      await db.setDeliveryDestination(userHash, "pv");
      await tg.sendMessage(from.id, "\u2705 \u0627\u062A\u0635\u0627\u0644 \u06AF\u0631\u0648\u0647 \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u0642\u0637\u0639 \u0634\u062F \u0648 \u062F\u0631\u06CC\u0627\u0641\u062A \u067E\u06CC\u0627\u0645\u200C\u0647\u0627 \u0628\u0647 \u067E\u06CC\u200C\u0648\u06CC \u0628\u0631\u06AF\u0634\u062A.", {
        reply_markup: activeTargetUser ? chatContinuationKeyboard(activeTargetUser.nickname) : void 0
      });
      return;
    }
    if (cleanCmd === "/status") {
      const conn = await db.getUserConnectedGroup(userHash);
      const isConn = conn && conn.is_active === 1;
      const deliveryDest = await db.getDeliveryDestination(userHash);
      await tg.sendMessage(
        from.id,
        `\u{1F4CA} <b>\u0648\u0636\u0639\u06CC\u062A \u062D\u0633\u0627\u0628 \u06A9\u0627\u0631\u0628\u0631\u06CC \u0634\u0645\u0627:</b>

\u{1F464} \u0634\u0646\u0627\u0633\u0647 \u0634\u0645\u0627: <code>${user.nickname}</code>
\u{1F465} \u0627\u062A\u0635\u0627\u0644 \u0628\u0647 \u06AF\u0631\u0648\u0647: ${isConn ? "\u0645\u062A\u0635\u0644 \u2705" : "\u063A\u06CC\u0631\u0645\u062A\u0635\u0644 \u274C"}
\u{1F4CD} \u0645\u0642\u0635\u062F \u062F\u0631\u06CC\u0627\u0641\u062A \u067E\u06CC\u0627\u0645: <b>${deliveryDest === "group" ? "\u06AF\u0631\u0648\u0647 \u062A\u0627\u067E\u06CC\u06A9\u200C\u062F\u0627\u0631" : "\u067E\u06CC\u200C\u0648\u06CC \u0631\u0628\u0627\u062A"}</b>
\u{1F517} \u0648\u0636\u0639\u06CC\u062A \u0644\u06CC\u0646\u06A9 \u0646\u0627\u0634\u0646\u0627\u0633: ${user.is_link_active === 1 ? "\u0641\u0639\u0627\u0644 \u{1F7E2}" : "\u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u{1F534}"}`,
        {
          reply_markup: activeTargetUser ? chatContinuationKeyboard(activeTargetUser.nickname) : void 0
        }
      );
      return;
    }
    if (cleanCmd === "/nickname" || cleanCmd === "/nick") {
      const parts = text.split(/\s+/).slice(1);
      const newNick = parts.join(" ").trim();
      if (newNick) {
        if (newNick.length < 2 || newNick.length > 30) {
          await tg.sendMessage(from.id, "\u274C \u0644\u0642\u0628 \u0628\u0627\u06CC\u062F \u0628\u06CC\u0646 \u06F2 \u062A\u0627 \u06F3\u06F0 \u06A9\u0627\u0631\u0627\u06A9\u062A\u0631 \u0628\u0627\u0634\u062F.");
          return;
        }
        await db.updateNickname(userHash, newNick);
        await tg.sendMessage(from.id, `\u2705 \u0646\u0627\u0645 \u0634\u0645\u0627 \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u0628\u0647 <b>${escapeHtml2(newNick)}</b> \u062A\u063A\u06CC\u06CC\u0631 \u06CC\u0627\u0641\u062A.`, {
          reply_markup: activeTargetUser ? chatContinuationKeyboard(activeTargetUser.nickname) : mainMenuBar()
        });
      } else {
        await db.setSetting(`state:${userHash}`, "nickname:set");
        await tg.sendMessage(from.id, "\u270F\uFE0F \u0644\u0637\u0641\u0627\u064B \u0646\u0627\u0645 \u06CC\u0627 \u0644\u0642\u0628 \u062F\u0644\u062E\u0648\u0627\u0647 \u062E\u0648\u062F \u0631\u0627 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F:");
      }
      return;
    }
    if (cleanCmd === "/note") {
      if (!activeTargetUser) {
        await tg.sendMessage(
          from.id,
          "\u26A0\uFE0F \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u062F\u0631 \u062D\u0627\u0644 \u06AF\u0641\u062A\u06AF\u0648 \u0628\u0627 \u0645\u062E\u0627\u0637\u0628\u06CC \u0646\u06CC\u0633\u062A\u06CC\u062F.\n\u0628\u0631\u0627\u06CC \u062B\u0628\u062A \u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u06CC\u062F \u0627\u0632 \u062F\u06A9\u0645\u0647 \xAB\u{1F4CC} \u06CC\u0627\u062F\u062F\u0627\u0634\u062A\xBB \u0632\u06CC\u0631 \u067E\u06CC\u0627\u0645\u200C\u0647\u0627\u06CC \u062F\u0631\u06CC\u0627\u0641\u062A\u06CC \u06CC\u0627 \u0628\u062E\u0634 \xAB\u{1F465} \u0645\u062E\u0627\u0637\u0628\u06CC\u0646 \u0645\u0646\xBB \u0627\u0633\u062A\u0641\u0627\u062F\u0647 \u0641\u0631\u0645\u0627\u06CC\u06CC\u062F.",
          { reply_markup: mainMenuBar() }
        );
        return;
      }
      const noteContent = text.split(/\s+/).slice(1).join(" ").trim();
      if (!noteContent) {
        const currentNote = await db.getNote(userHash, activeTargetUser.user_id_hash);
        if (currentNote?.note_text) {
          await tg.sendMessage(
            from.id,
            `\u{1F4CC} <b>\u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u0634\u0645\u0627 \u0628\u0631\u0627\u06CC \xAB${activeTargetUser.nickname}\xBB:</b>

<blockquote>${escapeHtml2(currentNote.note_text)}</blockquote>

\u{1F512} <i>(\u0627\u06CC\u0646 \u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u06A9\u0627\u0645\u0644\u0627\u064B \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u0627\u0633\u062A \u0648 \u0628\u0631\u0627\u06CC \u0637\u0631\u0641 \u0645\u0642\u0627\u0628\u0644 \u0627\u0631\u0633\u0627\u0644 \u0646\u0634\u062F)</i>`,
            { reply_markup: noteDetailsKeyboard(activeTargetUser.link_token) }
          );
        } else {
          await tg.sendMessage(
            from.id,
            `\u{1F4CC} <b>\u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u0628\u0631\u0627\u06CC \xAB${activeTargetUser.nickname}\xBB:</b>

\u0647\u0646\u0648\u0632 \u06CC\u0627\u062F\u062F\u0627\u0634\u062A\u06CC \u0628\u0631\u0627\u06CC \u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u062B\u0628\u062A \u0646\u06A9\u0631\u062F\u0647\u200C\u0627\u06CC\u062F. \u0628\u0627 \u062F\u06A9\u0645\u0647 \u0632\u06CC\u0631 \u06CC\u0627 \u0627\u0631\u0633\u0627\u0644 \u062F\u0633\u062A\u0648\u0631 \u0632\u06CC\u0631 \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u06CC\u062F \u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0628\u0646\u0648\u06CC\u0633\u06CC\u062F:
<code>/note \u0645\u062A\u0646_\u06CC\u0627\u062F\u062F\u0627\u0634\u062A</code>

\u{1F512} <i>(\u0627\u06CC\u0646 \u067E\u06CC\u0627\u0645 \u0628\u0631\u0627\u06CC \u0637\u0631\u0641 \u0645\u0642\u0627\u0628\u0644 \u0627\u0631\u0633\u0627\u0644 \u0646\u0634\u062F)</i>`,
            { reply_markup: noteEmptyKeyboard(activeTargetUser.link_token) }
          );
        }
        return;
      }
      if (noteContent === "\u062D\u0630\u0641" || noteContent.toLowerCase() === "clear") {
        await db.deleteNote(userHash, activeTargetUser.user_id_hash);
        await tg.sendMessage(
          from.id,
          `\u{1F5D1} \u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u0628\u0631\u0627\u06CC \xAB${activeTargetUser.nickname}\xBB \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u062D\u0630\u0641 \u0634\u062F.
\u{1F512} <i>(\u0627\u06CC\u0646 \u067E\u06CC\u0627\u0645 \u0628\u0631\u0627\u06CC \u0637\u0631\u0641 \u0645\u0642\u0627\u0628\u0644 \u0627\u0631\u0633\u0627\u0644 \u0646\u0634\u062F)</i>`,
          { reply_markup: noteDeletedKeyboard(activeTargetUser.link_token) }
        );
        return;
      }
      await db.saveNote(userHash, activeTargetUser.user_id_hash, noteContent);
      await tg.sendMessage(
        from.id,
        `\u2705 <b>\u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u0628\u0631\u0627\u06CC \xAB${activeTargetUser.nickname}\xBB \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u0630\u062E\u06CC\u0631\u0647 \u0634\u062F:</b>

<blockquote>${escapeHtml2(noteContent)}</blockquote>

\u{1F512} <i>(\u0627\u06CC\u0646 \u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u06A9\u0627\u0645\u0644\u0627\u064B \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u0627\u0633\u062A \u0648 \u0628\u0647 \u0647\u06CC\u0686 \u0639\u0646\u0648\u0627\u0646 \u0628\u0631\u0627\u06CC \u0637\u0631\u0641 \u0645\u0642\u0627\u0628\u0644 \u0627\u0631\u0633\u0627\u0644 \u0646\u0634\u062F)</i>`,
        { reply_markup: noteDetailsKeyboard(activeTargetUser.link_token) }
      );
      return;
    }
    if (cleanCmd === "/alias" || cleanCmd === "/name") {
      if (!activeTargetUser) {
        await tg.sendMessage(
          from.id,
          "\u26A0\uFE0F \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u062F\u0631 \u062D\u0627\u0644 \u06AF\u0641\u062A\u06AF\u0648 \u0628\u0627 \u0645\u062E\u0627\u0637\u0628\u06CC \u0646\u06CC\u0633\u062A\u06CC\u062F.\n\u0628\u0631\u0627\u06CC \u062A\u0646\u0638\u06CC\u0645 \u0646\u0627\u0645 \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u06CC\u062F \u0627\u0632 \u062F\u06A9\u0645\u0647 \xAB\u{1F3F7} \u0646\u0627\u0645\u200C\u06AF\u0630\u0627\u0631\u06CC \u0645\u062E\u0627\u0637\u0628\xBB \u0632\u06CC\u0631 \u067E\u06CC\u0627\u0645\u200C\u0647\u0627\u06CC \u062F\u0631\u06CC\u0627\u0641\u062A\u06CC \u06CC\u0627 \u0628\u062E\u0634 \xAB\u{1F465} \u0645\u062E\u0627\u0637\u0628\u06CC\u0646 \u0645\u0646\xBB \u0627\u0633\u062A\u0641\u0627\u062F\u0647 \u0641\u0631\u0645\u0627\u06CC\u06CC\u062F.",
          { reply_markup: mainMenuBar() }
        );
        return;
      }
      const parts = text.split(/\s+/).slice(1);
      const newAlias = parts.join(" ").trim();
      if (!newAlias) {
        await db.setSetting(`state:${userHash}`, `alias:set:${activeTargetUser.link_token}`);
        await tg.sendMessage(
          from.id,
          `\u{1F3F7} <b>\u0646\u0627\u0645\u200C\u06AF\u0630\u0627\u0631\u06CC \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u0645\u062E\u0627\u0637\u0628:</b>

\u0644\u0637\u0641\u0627\u064B \u0646\u0627\u0645 \u06CC\u0627 \u0644\u0642\u0628\u06CC \u06A9\u0647 \u0645\u06CC\u200C\u062E\u0648\u0627\u0647\u06CC\u062F \u0628\u0631\u0627\u06CC <b>${activeTargetUser.nickname}</b> \u062A\u0646\u0638\u06CC\u0645 \u0634\u0648\u062F \u0631\u0627 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F:

\u{1F512} <b>\u0627\u0637\u0645\u06CC\u0646\u0627\u0646 \u062E\u0627\u0637\u0631:</b> \u0646\u0627\u0645 \u0627\u0631\u0633\u0627\u0644\u06CC \u0641\u0642\u0637 \u0628\u0631\u0627\u06CC \u062E\u0648\u062F\u062A\u0627\u0646 \u0646\u0645\u0627\u06CC\u0634 \u062F\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F \u0648 <b>\u0628\u0647 \u0647\u06CC\u0686 \u0648\u062C\u0647 \u0628\u0631\u0627\u06CC \u0637\u0631\u0641 \u0645\u0642\u0627\u0628\u0644 \u0627\u0631\u0633\u0627\u0644 \u0646\u062E\u0648\u0627\u0647\u062F \u0634\u062F.</b>
\u{1F4A1} <i>(\u0628\u0631\u0627\u06CC \u062D\u0630\u0641 \u0646\u0627\u0645 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u0639\u0628\u0627\u0631\u062A <code>\u062D\u0630\u0641</code> \u0648 \u0628\u0631\u0627\u06CC \u0627\u0646\u0635\u0631\u0627\u0641 \u062F\u0633\u062A\u0648\u0631 /cancel \u06CC\u0627 \u062F\u06A9\u0645\u0647 \u0632\u06CC\u0631 \u0631\u0627 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F)</i>`,
          { reply_markup: cancelActionKeyboard("cancel_state") }
        );
        return;
      }
      if (newAlias === "\u062D\u0630\u0641") {
        await db.saveAdminAlias(userHash, activeTargetUser.user_id_hash, "");
        await tg.sendMessage(
          from.id,
          `\u2705 \u0646\u0627\u0645 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u062D\u0630\u0641 \u0634\u062F. \u0627\u0632 \u0627\u06CC\u0646 \u067E\u0633 \u0644\u0642\u0628 \u0627\u0635\u0644\u06CC \u06A9\u0627\u0631\u0628\u0631 (${activeTargetUser.nickname}) \u0646\u0645\u0627\u06CC\u0634 \u062F\u0627\u062F\u0647 \u062E\u0648\u0627\u0647\u062F \u0634\u062F.
\u{1F512} <i>(\u0627\u06CC\u0646 \u067E\u06CC\u0627\u0645 \u0628\u0631\u0627\u06CC \u0637\u0631\u0641 \u0645\u0642\u0627\u0628\u0644 \u0627\u0631\u0633\u0627\u0644 \u0646\u0634\u062F)</i>`,
          { reply_markup: chatContinuationKeyboard(activeTargetUser.nickname) }
        );
        return;
      }
      const aliasName = newAlias.slice(0, 30);
      await db.saveAdminAlias(userHash, activeTargetUser.user_id_hash, aliasName);
      await tg.sendMessage(
        from.id,
        `\u2705 \u0646\u0627\u0645 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC <b>\xAB${aliasName}\xBB</b> \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u0628\u0631\u0627\u06CC \u0645\u062E\u0627\u0637\u0628 \u0628\u0627 \u0644\u0642\u0628 <b>${activeTargetUser.nickname}</b> \u062B\u0628\u062A \u0634\u062F.
\u{1F512} <i>(\u0627\u06CC\u0646 \u067E\u06CC\u0627\u0645 \u06A9\u0627\u0645\u0644\u0627\u064B \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u0627\u0633\u062A \u0648 \u0628\u0631\u0627\u06CC \u0637\u0631\u0641 \u0645\u0642\u0627\u0628\u0644 \u0627\u0631\u0633\u0627\u0644 \u0646\u0634\u062F)</i>`,
        { reply_markup: chatContinuationKeyboard(activeTargetUser.nickname) }
      );
      return;
    }
    if (cleanCmd === "/block" || cleanCmd === "/unblock") {
      if (!activeTargetUser) {
        await tg.sendMessage(from.id, "\u26A0\uFE0F \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0645\u062E\u0627\u0637\u0628 \u0641\u0639\u0627\u0644\u06CC \u0628\u0631\u0627\u06CC \u0645\u0633\u062F\u0648\u062F \u06A9\u0631\u062F\u0646 \u06CC\u0627 \u0631\u0641\u0639 \u0645\u0633\u062F\u0648\u062F\u06CC \u0627\u0646\u062A\u062E\u0627\u0628 \u0646\u0634\u062F\u0647 \u0627\u0633\u062A.", { reply_markup: mainMenuBar() });
        return;
      }
      const shouldBlock = cleanCmd === "/block";
      if (shouldBlock) {
        await db.addBlock(userHash, activeTargetUser.user_id_hash);
      } else {
        await db.removeBlock(userHash, activeTargetUser.user_id_hash);
      }
      await tg.sendMessage(
        from.id,
        shouldBlock ? `\u{1F512} \u0645\u062E\u0627\u0637\u0628 ${activeTargetUser.nickname} \u0645\u0633\u062F\u0648\u062F \u0634\u062F \u0648 \u062F\u06CC\u06AF\u0631 \u067E\u06CC\u0627\u0645\u200C\u0647\u0627\u06CC \u0627\u0648 \u0631\u0627 \u062F\u0631\u06CC\u0627\u0641\u062A \u0646\u062E\u0648\u0627\u0647\u06CC\u062F \u06A9\u0631\u062F.` : `\u{1F513} \u0645\u0633\u062F\u0648\u062F\u06CC \u0645\u062E\u0627\u0637\u0628 ${activeTargetUser.nickname} \u0631\u0641\u0639 \u0634\u062F.`,
        { reply_markup: mainMenuBar() }
      );
      return;
    }
    if (cleanCmd === "/info") {
      if (!activeTargetUser) {
        await tg.sendMessage(from.id, "\u26A0\uFE0F \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u062F\u0631 \u062D\u0627\u0644 \u06AF\u0641\u062A\u06AF\u0648 \u0628\u0627 \u0645\u062E\u0627\u0637\u0628\u06CC \u0646\u06CC\u0633\u062A\u06CC\u062F.", { reply_markup: mainMenuBar() });
        return;
      }
      const note = await db.getNote(userHash, activeTargetUser.user_id_hash);
      const isBlocked = await db.isBlocked(userHash, activeTargetUser.user_id_hash);
      const aliasStr = note?.admin_alias ? `<b>${note.admin_alias}</b>` : "<i>(\u062A\u0639\u06CC\u06CC\u0646 \u0646\u0634\u062F\u0647)</i>";
      const noteStr = note?.note_text ? `<b>${note.note_text}</b>` : "<i>(\u062B\u0628\u062A \u0646\u0634\u062F\u0647)</i>";
      const statusStr = isBlocked ? "\u{1F534} \u0645\u0633\u062F\u0648\u062F (\u0628\u0644\u0627\u06A9)" : "\u{1F7E2} \u0641\u0639\u0627\u0644 \u0648 \u0645\u062C\u0627\u0632";
      const infoTxt = `\u{1F464} <b>\u0627\u0637\u0644\u0627\u0639\u0627\u062A \u0645\u062E\u0627\u0637\u0628 \u0641\u0639\u0627\u0644:</b>

\u{1F3F7} <b>\u0644\u0642\u0628 \u06A9\u0627\u0631\u0628\u0631:</b> <code>${activeTargetUser.nickname}</code>
\u{1F4CC} <b>\u0646\u0627\u0645 \u0627\u0646\u062A\u062E\u0627\u0628\u06CC \u0634\u0645\u0627:</b> ${aliasStr}
\u{1F4DD} <b>\u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0645\u062D\u0631\u0645\u0627\u0646\u0647:</b> ${noteStr}
\u{1F512} <b>\u0648\u0636\u0639\u06CC\u062A:</b> ${statusStr}`;
      await tg.sendMessage(from.id, infoTxt, {
        reply_markup: messageActionsKeyboard(activeTargetUser.link_token, msg.message_id, {
          isBlocked,
          hasNote: !!note?.note_text,
          hasAlias: !!note?.admin_alias
        })
      });
      return;
    }
    let continuationPrompt = "";
    if (activeTargetUser) {
      continuationPrompt = `

\u{1F4A1} \u0628\u0631\u0627\u06CC \u0627\u062F\u0627\u0645\u0647 \u0627\u0631\u0633\u0627\u0644 \u067E\u06CC\u0627\u0645 \u0628\u0647 <b>${activeTargetUser.nickname}</b>\u060C \u067E\u06CC\u0627\u0645 \u062E\u0648\u062F \u0631\u0627 \u0628\u062F\u0648\u0646 \u06A9\u0627\u0631\u0627\u06A9\u062A\u0631 \u0627\u0633\u0644\u0634 (/) \u0628\u0646\u0648\u06CC\u0633\u06CC\u062F \u06CC\u0627 \u0627\u0632 \u062F\u06A9\u0645\u0647 \u0632\u06CC\u0631 \u0627\u0633\u062A\u0641\u0627\u062F\u0647 \u06A9\u0646\u06CC\u062F.`;
    }
    await tg.sendMessage(
      from.id,
      `\u26A0\uFE0F \u062F\u0633\u062A\u0648\u0631 <code>${escapeHtml2(cleanCmd)}</code> \u0634\u0646\u0627\u062E\u062A\u0647 \u0646\u0634\u062F.

\u0628\u0631\u0627\u06CC \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u0645\u0646\u0648: /menu
\u0628\u0631\u0627\u06CC \u067E\u0627\u06CC\u0627\u0646 \u062F\u0627\u062F\u0646 \u0628\u0647 \u0645\u06A9\u0627\u0644\u0645\u0647: /cancel${continuationPrompt}`,
      {
        reply_markup: activeTargetUser ? chatContinuationKeyboard(activeTargetUser.nickname) : mainMenuBar()
      }
    );
    return;
  }
  let targetUserHash = null;
  let replyToMsgId;
  if (msg.message_thread_id) {
    const topicMapping = await db.getTopicMapping(from.id, msg.message_thread_id);
    if (topicMapping) {
      targetUserHash = topicMapping.sender_hash;
    }
  }
  if (!targetUserHash && msg.reply_to_message) {
    const replyMid = msg.reply_to_message.message_id;
    const mappingDest = await db.getMappingByDest(userHash, replyMid);
    if (mappingDest) {
      targetUserHash = mappingDest.src_chat_hash;
      replyToMsgId = mappingDest.src_msg_id;
    } else {
      const mappingSrc = await db.getMappingBySource(userHash, replyMid);
      if (mappingSrc) {
        targetUserHash = mappingSrc.dest_chat_hash;
        replyToMsgId = mappingSrc.dest_msg_id;
      }
    }
    if (targetUserHash) {
      await db.setSetting(`state:${userHash}`, `target:${targetUserHash}`);
      await db.setSetting(`last_target:${userHash}`, targetUserHash);
    }
  }
  if (!targetUserHash) {
    const activeRandomPartner = await db.getActiveRandomPartner(userHash);
    if (activeRandomPartner) {
      targetUserHash = activeRandomPartner;
      await db.setSetting(`state:${userHash}`, `target:${activeRandomPartner}`);
      await db.setSetting(`last_target:${userHash}`, activeRandomPartner);
    }
  }
  if (!targetUserHash && currentState && currentState.startsWith("target:")) {
    targetUserHash = currentState.replace("target:", "");
  }
  if (!targetUserHash) {
    const lastTarget = await db.getSetting(`last_target:${userHash}`);
    if (lastTarget) {
      targetUserHash = lastTarget;
      await db.setSetting(`state:${userHash}`, `target:${lastTarget}`);
    }
  }
  if (!targetUserHash) {
    const botMode = await db.getBotMode();
    const primaryAdminId = adminIds[0];
    if (botMode === "admin_only" && !isAdmin && primaryAdminId) {
      const adminHash = await hashUserId(parseInt(primaryAdminId, 10), env.SECRET_SALT);
      let adminUser = await db.getUserByHash(adminHash);
      if (!adminUser) {
        const encAdminId = await encryptTgId(parseInt(primaryAdminId, 10), env.AES_KEY);
        adminUser = await db.createUser(
          adminHash,
          encAdminId,
          "\u0645\u062F\u06CC\u0631\u06CC\u062A",
          generateRandomToken(12),
          "direct",
          "pv"
        );
      }
      targetUserHash = adminHash;
      await db.setSetting(`state:${userHash}`, `target:${adminHash}`);
      await db.setSetting(`last_target:${userHash}`, adminHash);
    } else {
      await tg.sendMessage(
        from.id,
        "\u067E\u06CC\u0627\u0645 \u0634\u0645\u0627 \u0645\u062E\u0627\u0637\u0628\u06CC \u0646\u062F\u0627\u0631\u062F! \u0644\u0637\u0641\u0627\u064B \u0627\u0628\u062A\u062F\u0627 \u0631\u0648\u06CC \u0644\u06CC\u0646\u06A9 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u06CC\u06A9 \u0646\u0641\u0631 \u06A9\u0644\u06CC\u06A9 \u06A9\u0646\u06CC\u062F \u06CC\u0627 \u0631\u0648\u06CC \u067E\u06CC\u0627\u0645 \u0642\u0628\u0644\u06CC \u0627\u0648 \u0631\u06CC\u067E\u0644\u0627\u06CC \u0628\u0632\u0646\u06CC\u062F.",
        { reply_markup: mainMenuBar() }
      );
      return;
    }
  }
  try {
    await dispatchAnonymousMessage(from.id, user, targetUserHash, msg, db, tg, env, replyToMsgId);
  } catch (err) {
    if (isUserBlockedBotError(err)) {
      await notifySenderRecipientBlocked(from.id, user.user_id_hash, targetUserHash, false, db, tg);
      return;
    }
    throw err;
  }
}
async function setupAnonymousChat(userId, user, targetToken, db, tg, env, isNewUser = false) {
  const botMode = await db.getBotMode();
  const adminIds = (env.ADMIN_IDS || "").split(",").map((s) => s.trim());
  const isAdmin = adminIds.includes(userId.toString());
  const targetUser = await db.getUserByLinkToken(targetToken);
  if (!targetUser || targetUser.is_link_active === 0) {
    await tg.sendMessage(userId, "\u274C \u0627\u06CC\u0646 \u0644\u06CC\u0646\u06A9 \u0646\u0627\u0634\u0646\u0627\u0633 \u0645\u0646\u0642\u0636\u06CC \u06CC\u0627 \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u0634\u062F\u0647 \u0627\u0633\u062A.");
    return;
  }
  if (targetUser.user_id_hash === user.user_id_hash) {
    await tg.sendMessage(userId, "\u26A0\uFE0F \u0627\u06CC\u0646 \u0644\u06CC\u0646\u06A9 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u062E\u0648\u062F \u0634\u0645\u0627\u0633\u062A!");
    return;
  }
  if (targetUser.is_bot_blocked === 1) {
    await tg.sendMessage(
      userId,
      "\u274C <b>\u0627\u0631\u0633\u0627\u0644 \u067E\u06CC\u0627\u0645 \u0627\u0645\u06A9\u0627\u0646\u200C\u067E\u0630\u06CC\u0631 \u0646\u06CC\u0633\u062A:</b>\n\u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0631\u0628\u0627\u062A \u0631\u0627 \u0645\u062A\u0648\u0642\u0641 \u06CC\u0627 \u0645\u0633\u062F\u0648\u062F \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A."
    );
    return;
  }
  if (botMode === "admin_only" && !isAdmin) {
    const primaryAdminId = adminIds[0];
    const adminHash = primaryAdminId ? await hashUserId(parseInt(primaryAdminId, 10), env.SECRET_SALT) : "";
    if (targetUser.user_id_hash !== adminHash) {
      await tg.sendMessage(
        userId,
        "\u26A0\uFE0F \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0631\u0628\u0627\u062A \u062F\u0631 \u062D\u0627\u0644\u062A \u0627\u0631\u062A\u0628\u0627\u0637 \u0645\u0633\u062A\u0642\u06CC\u0645 \u0628\u0627 \u0645\u062F\u06CC\u0631\u06CC\u062A \u0642\u0631\u0627\u0631 \u062F\u0627\u0631\u062F \u0648 \u0627\u0645\u06A9\u0627\u0646 \u0627\u0631\u0633\u0627\u0644 \u067E\u06CC\u0627\u0645 \u0628\u0647 \u0633\u0627\u06CC\u0631 \u06A9\u0627\u0631\u0628\u0631\u0627\u0646 \u0645\u0648\u0642\u062A\u0627\u064B \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u0627\u0633\u062A."
      );
      return;
    }
  }
  await db.setSetting(`state:${user.user_id_hash}`, `target:${targetUser.user_id_hash}`);
  await db.setSetting(`last_target:${user.user_id_hash}`, targetUser.user_id_hash);
  await db.setSetting(`session_time:${user.user_id_hash}:${targetUser.user_id_hash}`, String(Date.now()));
  let groupSecurityNotice = "";
  const connectedGroup = await db.getUserConnectedGroup(targetUser.user_id_hash);
  const deliveryDest = await db.getDeliveryDestination(targetUser.user_id_hash);
  if (connectedGroup && connectedGroup.is_active === 1 && deliveryDest === "group") {
    try {
      const memberCount = await tg.getChatMemberCount(connectedGroup.group_id);
      if (memberCount > 2) {
        groupSecurityNotice = `

\u26A0\uFE0F <b>\u0647\u0634\u062F\u0627\u0631 \u0627\u0645\u0646\u06CC\u062A\u06CC \u0648 \u062D\u0631\u06CC\u0645 \u062E\u0635\u0648\u0635\u06CC:</b>
\u0645\u062E\u0627\u0637\u0628 \u0634\u0645\u0627 \u067E\u06CC\u0627\u0645\u200C\u0647\u0627\u06CC \u062F\u0631\u06CC\u0627\u0641\u062A\u06CC \u0631\u0627 \u0628\u0647 \u06CC\u06A9 \u06AF\u0631\u0648\u0647 \u0628\u0627 <b>${memberCount} \u0639\u0636\u0648</b> \u0645\u062A\u0635\u0644 \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A. \u0644\u0637\u0641\u0627\u064B \u0645\u0637\u0644\u0639 \u0628\u0627\u0634\u06CC\u062F \u06A9\u0647 \u0633\u0627\u06CC\u0631 \u0627\u0639\u0636\u0627\u06CC \u062D\u0627\u0636\u0631 \u062F\u0631 \u0622\u0646 \u06AF\u0631\u0648\u0647 \u0646\u06CC\u0632 \u067E\u06CC\u0627\u0645\u200C\u0647\u0627\u06CC \u0627\u0631\u0633\u0627\u0644\u06CC \u0634\u0645\u0627 \u0631\u0627 \u0645\u0634\u0627\u0647\u062F\u0647 \u062E\u0648\u0627\u0647\u0646\u062F \u06A9\u0631\u062F!`;
      }
    } catch (e) {
      console.warn("Could not check member count:", e);
    }
  }
  const newNotice = isNewUser ? `\u{1F3AD} \u0634\u0645\u0627 \u0628\u0627 \u0634\u0646\u0627\u0633\u0647 \u0646\u0627\u0634\u0646\u0627\u0633 <b>${user.nickname}</b> \u067E\u06CC\u0627\u0645 \u0627\u0631\u0633\u0627\u0644 \u0645\u06CC\u200C\u06A9\u0646\u06CC\u062F.
(\u0627\u06AF\u0631 \u0645\u0627\u06CC\u0644\u06CC\u062F \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u06CC\u062F \u0628\u0627 \u062F\u06A9\u0645\u0647 \u0632\u06CC\u0631 \u0646\u0627\u0645 \u062F\u0644\u062E\u0648\u0627\u0647 \u062E\u0648\u062F \u0631\u0627 \u062A\u0639\u06CC\u06CC\u0646 \u06A9\u0646\u06CC\u062F \u06CC\u0627 \u0628\u0639\u062F\u0627\u064B \u0627\u0632 \u0645\u0646\u0648\u06CC \u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u062A\u063A\u06CC\u06CC\u0631 \u062F\u0647\u06CC\u062F).

` : "";
  const prompt = `${newNotice}\u{1F48C} \u062F\u0631 \u062D\u0627\u0644 \u0627\u0631\u0633\u0627\u0644 \u067E\u06CC\u0627\u0645 \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0647 <b>${targetUser.nickname}</b> \u0647\u0633\u062A\u06CC\u062F...
\u0647\u0631 \u0645\u062A\u0646\u06CC\u060C \u0639\u06A9\u0633\u060C \u0648\u06CC\u0633\u060C \u0648\u06CC\u062F\u06CC\u0648 \u06CC\u0627 \u0641\u0627\u06CC\u0644\u06CC \u0628\u0641\u0631\u0633\u062A\u06CC\u062F \u06A9\u0627\u0645\u0644\u0627\u064B \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0631\u0627\u06CC \u0627\u06CC\u0634\u0627\u0646 \u0627\u0631\u0633\u0627\u0644 \u062E\u0648\u0627\u0647\u062F \u0634\u062F.${groupSecurityNotice}`;
  await tg.sendMessage(userId, prompt, {
    reply_markup: cancelChatKeyboard(targetUser.nickname, true)
  });
}
async function showContactsList(chatId, userHash, db, tg, messageThreadId) {
  const contacts = await db.getContactsWithNotes(userHash, 20);
  if (contacts.length === 0) {
    await tg.sendMessage(chatId, "\u{1F465} <b>\u0644\u06CC\u0633\u062A \u0645\u062E\u0627\u0637\u0628\u06CC\u0646 \u0634\u0645\u0627 \u062E\u0627\u0644\u06CC \u0627\u0633\u062A.</b>\n\u0647\u0646\u0648\u0632 \u0628\u0627 \u06A9\u0633\u06CC \u06AF\u0641\u062A\u06AF\u0648 \u0646\u06A9\u0631\u062F\u0647\u200C\u0627\u06CC\u062F.", {
      message_thread_id: messageThreadId,
      reply_markup: messageThreadId ? void 0 : {
        inline_keyboard: [[{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A", callback_data: "menu:main" }]]
      }
    });
    return;
  }
  const contactItems = contacts.map((c) => ({
    label: c.alias ? `${c.alias} (${c.user.nickname})` : c.user.nickname,
    token: `u${c.user.id}`
  }));
  await tg.sendMessage(chatId, "\u{1F465} <b>\u0645\u062E\u0627\u0637\u0628\u06CC\u0646 \u0634\u0645\u0627:</b>\n\u0628\u0631\u0627\u06CC \u0645\u062F\u06CC\u0631\u06CC\u062A \u06CC\u0627 \u0634\u0631\u0648\u0639 \u0686\u062A\u060C \u0631\u0648\u06CC \u0646\u0627\u0645 \u0645\u062E\u0627\u0637\u0628 \u0628\u0632\u0646\u06CC\u062F:", {
    message_thread_id: messageThreadId,
    reply_markup: contactsListKeyboard(contactItems, !!messageThreadId)
  });
}
function getComprehensiveHelpText() {
  return `\u{1F4D6} <b>\u0631\u0627\u0647\u0646\u0645\u0627\u06CC \u062C\u0627\u0645\u0639 \u06A9\u0627\u0631\u06A9\u0631\u062F \u0648 \u0627\u0645\u0646\u06CC\u062A \u067E\u06CC\u0634\u0631\u0641\u062A\u0647 Faceless</b>

\u{1F512} <b>\u06F1. \u0627\u0645\u0646\u06CC\u062A \u0628\u062F\u0648\u0646 \u0631\u062F\u067E\u0627 (Zero-Knowledge Privacy):</b>
\u2022 \u0647\u06CC\u0686 \u0645\u062A\u0646 \u067E\u06CC\u0627\u0645\u060C \u0639\u06A9\u0633\u060C \u0648\u0648\u06CC\u0633\u060C \u0648\u06CC\u062F\u06CC\u0648 \u06CC\u0627 \u0641\u0627\u06CC\u0644\u06CC \u062F\u0631 \u0633\u0631\u0648\u0631\u0647\u0627 \u06CC\u0627 \u062F\u06CC\u062A\u0627\u0628\u06CC\u0633 \u0631\u0628\u0627\u062A \u0630\u062E\u06CC\u0631\u0647 \u0646\u0645\u06CC\u200C\u0634\u0648\u062F.
\u2022 \u067E\u06CC\u0627\u0645\u200C\u0647\u0627 \u067E\u0633 \u0627\u0632 \u062A\u062D\u0648\u06CC\u0644 \u0622\u0646\u06CC \u0628\u0647 \u0645\u0642\u0635\u062F\u060C \u06A9\u0627\u0645\u0644\u0627\u064B \u0627\u0632 \u062D\u0627\u0641\u0638\u0647 \u0645\u0648\u0642\u062A \u062E\u0627\u0631\u062C \u0645\u06CC\u200C\u0634\u0648\u0646\u062F.
\u2022 \u0634\u0646\u0627\u0633\u0647 \u062A\u0644\u06AF\u0631\u0627\u0645 \u0634\u0645\u0627 \u0628\u0627 \u06A9\u0644\u06CC\u062F \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u0631\u0645\u0632\u0646\u06AF\u0627\u0631\u06CC (AES-GCM) \u0648 \u0647\u0634 \u06CC\u06A9\u200C\u0637\u0631\u0641\u0647 \u0645\u062D\u0627\u0641\u0638\u062A \u0645\u06CC\u200C\u0634\u0648\u062F\u061B \u0647\u06CC\u0686 \u06A9\u0627\u0631\u0628\u0631\u06CC \u0647\u0631\u06AF\u0632 \u0646\u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u062F \u0628\u0647 \u0647\u0648\u06CC\u062A\u060C \u0622\u06CC\u062F\u06CC \u06CC\u0627 \u0634\u0645\u0627\u0631\u0647 \u0634\u0645\u0627 \u067E\u06CC \u0628\u0628\u0631\u062F.

\u{1F4AC} <b>\u06F2. \u062A\u062F\u0627\u0648\u0645 \u0645\u06A9\u0627\u0644\u0645\u0647 \u0648 \u0686\u062A \u067E\u06CC\u0648\u0633\u062A\u0647:</b>
\u2022 \u0628\u0627 \u0628\u0627\u0632 \u06A9\u0631\u062F\u0646 \u0644\u06CC\u0646\u06A9 \u06CC\u0627 \u0631\u06CC\u067E\u0644\u0627\u06CC\u060C \u0648\u0627\u0631\u062F \u0645\u06A9\u0627\u0644\u0645\u0647 \u0645\u06CC\u200C\u0634\u0648\u06CC\u062F. \u062A\u0645\u0627\u0645\u06CC \u067E\u06CC\u0627\u0645\u200C\u0647\u0627\u06CC \u0628\u0639\u062F\u06CC \u0634\u0645\u0627 \u062E\u0648\u062F\u06A9\u0627\u0631 \u0628\u0631\u0627\u06CC \u0637\u0631\u0641 \u0645\u0642\u0627\u0628\u0644 \u0627\u0631\u0633\u0627\u0644 \u0645\u06CC\u200C\u0634\u0648\u0646\u062F \u062A\u0627 \u0646\u06CC\u0627\u0632\u06CC \u0628\u0647 \u0627\u0631\u0633\u0627\u0644 \u0645\u06A9\u0631\u0631 \u0644\u06CC\u0646\u06A9 \u0646\u0628\u0627\u0634\u062F.
\u2022 \u0647\u0631 \u0632\u0645\u0627\u0646 \u0645\u0627\u06CC\u0644 \u0628\u0648\u062F\u06CC\u062F\u060C \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u06CC\u062F \u0628\u0627 \u0632\u062F\u0646 \u062F\u06A9\u0645\u0647 <b>\xAB\u274C \u067E\u0627\u06CC\u0627\u0646 \u0686\u062A \u0628\u0627 ...\xBB</b> \u0632\u06CC\u0631 \u0647\u0631 \u067E\u06CC\u0627\u0645 \u06CC\u0627 \u062F\u06A9\u0645\u0647 <b>\xAB\u0627\u0646\u0635\u0631\u0627\u0641 / \u0628\u0633\u062A\u0646 \u0686\u062A\xBB</b> \u0645\u06A9\u0627\u0644\u0645\u0647 \u0631\u0627 \u0645\u062A\u0648\u0642\u0641 \u06A9\u0646\u06CC\u062F.
\u2022 \u0628\u0631\u0627\u06CC \u0628\u0627\u0632\u06AF\u0634\u062A \u0633\u0631\u06CC\u0639 \u0628\u0647 \u0622\u062E\u0631\u06CC\u0646 \u06AF\u0641\u062A\u06AF\u0648\u060C \u062F\u06A9\u0645\u0647 <b>\xAB\u{1F4AC} \u0627\u062F\u0627\u0645\u0647 \u0686\u062A \u0628\u0627 ...\xBB</b> \u062F\u0631 \u0645\u0646\u0648\u06CC \u0627\u0635\u0644\u06CC \u0647\u0645\u06CC\u0634\u0647 \u062F\u0631 \u062F\u0633\u062A\u0631\u0633 \u0634\u0645\u0627\u0633\u062A.

\u21A9\uFE0F <b>\u06F3. \u067E\u0627\u0633\u062E \u0648 \u0631\u06CC\u067E\u0644\u0627\u06CC \u0631\u0648\u06CC \u067E\u06CC\u0627\u0645\u200C\u0647\u0627:</b>
\u2022 \u062D\u062A\u06CC \u0627\u06AF\u0631 \u0686\u062A \u0628\u0633\u062A\u0647 \u0634\u062F\u0647 \u0628\u0627\u0634\u062F\u060C \u06A9\u0627\u0641\u06CC\u0633\u062A \u0631\u0648\u06CC \u0647\u0631 \u067E\u06CC\u0627\u0645 \u062F\u0631\u06CC\u0627\u0641\u062A\u06CC \u0633\u0648\u0627\u06CC\u067E \u06A9\u0631\u062F\u0647 \u0648 \u0631\u06CC\u067E\u0644\u0627\u06CC \u0628\u0632\u0646\u06CC\u062F\u061B \u0686\u062A \u0641\u0648\u0631\u0627\u064B \u0628\u0627 \u0647\u0645\u0627\u0646 \u0645\u062E\u0627\u0637\u0628 \u062F\u0648\u0628\u0627\u0631\u0647 \u0628\u0631\u0642\u0631\u0627\u0631 \u0645\u06CC\u200C\u0634\u0648\u062F.
\u2022 \u062F\u0631 \u0647\u0631 \u062F\u0648 \u062D\u0627\u0644\u062A \u0627\u0631\u0633\u0627\u0644 (\u0645\u0633\u062A\u0642\u06CC\u0645 \u06CC\u0627 \u067E\u06CC\u0634\u200C\u0646\u0645\u0627\u06CC\u0634)\u060C \u0627\u0631\u062A\u0628\u0627\u0637 \u067E\u0627\u0633\u062E \u0648 \u0631\u06CC\u067E\u0644\u0627\u06CC \u0628\u0647 \u0632\u06CC\u0628\u0627\u06CC\u06CC \u0648 \u0628\u0627 \u062F\u0642\u062A \u06A9\u0627\u0645\u0644 \u062D\u0641\u0638 \u0645\u06CC\u200C\u0634\u0648\u062F.

\u{1F441} <b>\u06F4. \u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u062D\u0627\u0644\u062A \u0627\u0631\u0633\u0627\u0644 (\u0645\u0633\u062A\u0642\u06CC\u0645 \u06CC\u0627 \u0628\u0627 \u062A\u0623\u06CC\u06CC\u062F \u0645\u0634\u0627\u0647\u062F\u0647):</b>
\u2022 <b>\u0627\u0631\u0633\u0627\u0644 \u0645\u0633\u062A\u0642\u06CC\u0645 (\u26A1\uFE0F):</b> \u067E\u06CC\u0627\u0645 \u0627\u0631\u0633\u0627\u0644\u06CC \u0634\u0645\u0627 \u0641\u0648\u0631\u0627\u064B \u062F\u0631 \u0686\u062A \u0645\u062E\u0627\u0637\u0628 \u0628\u0627\u0632 \u0648 \u0646\u0645\u0627\u06CC\u0634 \u062F\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F.
\u2022 <b>\u0627\u0631\u0633\u0627\u0644 \u0628\u0627 \u0631\u0633\u06CC\u062F \u0633\u06CC\u0646 (\u{1F441}):</b> \u067E\u06CC\u0627\u0645 \u0628\u0647 \u0635\u0648\u0631\u062A \u067E\u0627\u06A9\u062A \u0646\u0627\u0634\u0646\u0627\u0633 \u062A\u062D\u0648\u06CC\u0644 \u062F\u0627\u062F\u0647 \u0634\u062F\u0647 \u0648 \u0645\u062E\u0627\u0637\u0628 \u0628\u0627 \u0632\u062F\u0646 \u062F\u06A9\u0645\u0647 \u0622\u0646 \u0631\u0627 \u0628\u0627\u0632 \u0645\u06CC\u200C\u06A9\u0646\u062F. \u0628\u0647 \u0645\u062D\u0636 \u0628\u0627\u0632 \u0634\u062F\u0646 \u067E\u06CC\u0627\u0645\u060C \u062A\u06CC\u06A9 \u0648 \u0631\u0633\u06CC\u062F \u0633\u06CC\u0646 (\u062E\u0648\u0627\u0646\u062F\u0647 \u0634\u062F) \u0628\u0631\u0627\u06CC \u0634\u0645\u0627 \u0627\u0631\u0633\u0627\u0644 \u0645\u06CC\u200C\u06AF\u0631\u062F\u062F.

\u{1F5D1} <b>\u06F5. \u062D\u0630\u0641 \u062F\u0648\u0637\u0631\u0641\u0647 \u0628\u062F\u0648\u0646 \u0631\u062F\u067E\u0627:</b>
\u2022 \u0632\u06CC\u0631 \u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC \u06A9\u0647 \u0645\u06CC\u200C\u0641\u0631\u0633\u062A\u06CC\u062F\u060C \u062F\u06A9\u0645\u0647 <b>\xAB\u{1F5D1} \u062D\u0630\u0641 \u067E\u06CC\u0627\u0645\xBB</b> \u0642\u0631\u0627\u0631 \u062F\u0627\u0631\u062F.
\u2022 \u0628\u0627 \u0632\u062F\u0646 \u0622\u0646\u060C \u067E\u06CC\u0627\u0645 \u0647\u0645 \u0627\u0632 \u0686\u062A \u062E\u0648\u062F\u062A\u0627\u0646 \u0648 \u0647\u0645 \u0627\u0632 \u0686\u062A \u06AF\u06CC\u0631\u0646\u062F\u0647 (\u0648 \u062D\u062A\u06CC \u0627\u0632 \u06AF\u0631\u0648\u0647 \u0645\u062A\u0635\u0644 \u0627\u0648) \u067E\u0627\u06A9\u0633\u0627\u0632\u06CC \u06A9\u0627\u0645\u0644 \u0645\u06CC\u200C\u06AF\u0631\u062F\u062F.

\u{1F3F7} <b>\u06F6. \u0646\u0627\u0645\u200C\u06AF\u0630\u0627\u0631\u06CC \u0648 \u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u0628\u0631\u0627\u06CC \u0645\u062E\u0627\u0637\u0628\u06CC\u0646:</b>
\u2022 \u0639\u0644\u0627\u0648\u0647 \u0628\u0631 \u0644\u0642\u0628\u06CC \u06A9\u0647 \u0647\u0631 \u06A9\u0627\u0631\u0628\u0631 \u0628\u0631\u0627\u06CC \u062E\u0648\u062F\u0634 \u0627\u0646\u062A\u062E\u0627\u0628 \u0645\u06CC\u200C\u06A9\u0646\u062F\u060C \u0634\u0645\u0627 \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u06CC\u062F \u0628\u0627 \u0632\u062F\u0646 \u062F\u06A9\u0645\u0647 <b>\xAB\u{1F3F7} \u0646\u0627\u0645\u200C\u06AF\u0630\u0627\u0631\u06CC \u0645\u062E\u0627\u0637\u0628\xBB</b> \u06CC\u0627 \u062F\u0633\u062A\u0648\u0631 <code>/alias</code>\u060C \u06CC\u06A9 \u0627\u0633\u0645 \u062F\u0644\u062E\u0648\u0627\u0647 \u0648 \u06A9\u0627\u0645\u0644\u0627\u064B \u062E\u0635\u0648\u0635\u06CC \u0628\u0631\u0627\u06CC \u0637\u0631\u0641 \u0645\u0642\u0627\u0628\u0644 \u062A\u0639\u06CC\u06CC\u0646 \u06A9\u0646\u06CC\u062F (\u0645\u062B\u0644\u0627\u064B: <code>\u0647\u0645\u06A9\u0627\u0631 \u067E\u0631\u0648\u0698\u0647</code>) \u06A9\u0647 \u0641\u0642\u0637 \u0628\u0631\u0627\u06CC \u062E\u0648\u062F\u062A\u0627\u0646 \u0646\u0645\u0627\u06CC\u0634 \u062F\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F.
\u2022 \u0647\u0645\u0686\u0646\u06CC\u0646 \u0628\u0627 \u062F\u06A9\u0645\u0647 <b>\xAB\u{1F4DD} \u06CC\u0627\u062F\u062F\u0627\u0634\u062A\xBB</b> \u06CC\u0627 \u062F\u0633\u062A\u0648\u0631 <code>/note</code> \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u06CC\u062F \u06CC\u0627\u062F\u062F\u0627\u0634\u062A\u200C\u0647\u0627\u06CC \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u062B\u0628\u062A \u0646\u0645\u0627\u06CC\u06CC\u062F.

\u{1F465} <b>\u06F7. \u0627\u062A\u0635\u0627\u0644 \u0628\u0647 \u0633\u0648\u067E\u0631\u06AF\u0631\u0648\u0647 \u062A\u0627\u067E\u06CC\u06A9\u200C\u062F\u0627\u0631 (Forum Topics):</b>
\u2022 \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u06CC\u062F \u0628\u0627 \u0632\u062F\u0646 \u062F\u06A9\u0645\u0647 \u0627\u062A\u0635\u0627\u0644 \u06AF\u0631\u0648\u0647 \u062F\u0631 \u062A\u0646\u0638\u06CC\u0645\u0627\u062A\u060C \u0631\u0628\u0627\u062A \u0631\u0627 \u0628\u0647 \u06CC\u06A9 \u06AF\u0631\u0648\u0647 \u0628\u0627 \u062A\u0627\u067E\u06CC\u06A9\u200C\u0647\u0627\u06CC \u0641\u0639\u0627\u0644 \u0645\u062A\u0635\u0644 \u06A9\u0646\u06CC\u062F.
\u2022 \u0647\u0631 \u0641\u0631\u062F \u0646\u0627\u0634\u0646\u0627\u0633 \u06CC\u06A9 \u062A\u0627\u067E\u06CC\u06A9 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u062F\u0631 \u06AF\u0631\u0648\u0647 \u0634\u0645\u0627 \u062E\u0648\u0627\u0647\u062F \u062F\u0627\u0634\u062A \u0648 \u067E\u06CC\u0627\u0645\u200C\u0647\u0627 \u0628\u0627 \u062F\u06A9\u0645\u0647\u200C\u0647\u0627\u06CC \u06A9\u0627\u0645\u0644 \u062F\u0631 \u062A\u0627\u067E\u06CC\u06A9 \u0645\u0631\u0628\u0648\u0637\u0647 \u062A\u062D\u0648\u06CC\u0644 \u062F\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u0646\u062F.
\u2022 \u062F\u0627\u062E\u0644 \u062A\u0627\u067E\u06CC\u06A9\u200C\u0647\u0627 \u062F\u0633\u062A\u0648\u0631\u0627\u062A \u06A9\u0627\u0645\u0644\u06CC \u0645\u0627\u0646\u0646\u062F <code>/info</code>\u060C <code>/alias</code>\u060C <code>/note</code>\u060C <code>/block</code> \u0648 <code>/unblock</code> \u0641\u0639\u0627\u0644 \u0647\u0633\u062A\u0646\u062F.

\u{1F6E1} <b>\u06F8. \u0641\u06CC\u0644\u062A\u0631 \u0627\u0646\u0648\u0627\u0639 \u0631\u0633\u0627\u0646\u0647\u200C\u0647\u0627 \u0648 \u0633\u067E\u0631 \u0636\u062F \u0627\u0633\u067E\u0645:</b>
\u2022 \u062F\u0631 \u0628\u062E\u0634 \u062A\u0646\u0638\u06CC\u0645\u0627\u062A\u060C \u062F\u0631\u06CC\u0627\u0641\u062A \u0627\u0646\u0648\u0627\u0639 \u0631\u0633\u0627\u0646\u0647 (\u0639\u06A9\u0633\u060C \u0648\u0648\u06CC\u0633\u060C \u0648\u06CC\u062F\u06CC\u0648\u060C \u0641\u0627\u06CC\u0644\u060C \u0645\u0648\u0632\u06CC\u06A9\u060C \u0644\u06CC\u0646\u06A9 \u0627\u06CC\u0646\u062A\u0631\u0646\u062A\u06CC \u0648 \u0641\u0648\u0631\u0648\u0627\u0631\u062F) \u0631\u0627 \u0641\u0639\u0627\u0644 \u06CC\u0627 \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u06A9\u0646\u06CC\u062F.
\u2022 \u0647\u0645\u0686\u0646\u06CC\u0646 \u0628\u0627 \u062A\u0646\u0638\u06CC\u0645 \u0633\u067E\u0631 \u0636\u062F \u0627\u0633\u067E\u0645 \u0634\u062E\u0635\u06CC\u060C \u0633\u0642\u0641 \u062A\u0639\u062F\u0627\u062F \u067E\u06CC\u0627\u0645 \u062F\u0631 \u062F\u0642\u06CC\u0642\u0647 \u062A\u0639\u06CC\u06CC\u0646 \u0646\u0645\u0627\u06CC\u06CC\u062F.

\u{1F4E2} <b>\u06A9\u0627\u0646\u0627\u0644 \u0631\u0633\u0645\u06CC:</b> @vpnclashfa`;
}
async function showHelpMessage(chatId, tg, messageThreadId) {
  const helpTxt = getComprehensiveHelpText();
  const inline_keyboard = [
    [{ text: "\u{1F4E2} \u0639\u0636\u0648\u06CC\u062A \u062F\u0631 \u06A9\u0627\u0646\u0627\u0644 @vpnclashfa", url: "https://t.me/vpnclashfa" }]
  ];
  if (!messageThreadId) {
    inline_keyboard.push([{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u0645\u0646\u0648", callback_data: "menu:main" }]);
  }
  await tg.sendMessage(chatId, helpTxt, {
    message_thread_id: messageThreadId,
    reply_markup: { inline_keyboard }
  });
}
async function notifySenderRecipientBlocked(senderTgId, senderUserHash, recipientHash, isRandomSession, db, tg) {
  if (isRandomSession) {
    await db.endRandomSession(senderUserHash).catch(() => {
    });
    await db.removeFromRandomQueue(recipientHash).catch(() => {
    });
    await db.setUserRandomChatEnabled(recipientHash, false).catch(() => {
    });
    await tg.sendMessage(
      senderTgId,
      "\u274C <b>\u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0631\u0628\u0627\u062A \u0631\u0627 \u0645\u062A\u0648\u0642\u0641 \u06CC\u0627 \u0645\u0633\u062F\u0648\u062F \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A.</b>\n\u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u067E\u0627\u06CC\u0627\u0646 \u06CC\u0627\u0641\u062A.",
      { reply_markup: randomChatEndedKeyboard() }
    ).catch(() => {
    });
  } else {
    await db.setSetting(`state:${senderUserHash}`, "").catch(() => {
    });
    await db.setSetting(`last_target:${senderUserHash}`, "").catch(() => {
    });
    await tg.sendMessage(
      senderTgId,
      "\u274C <b>\u0627\u0631\u0633\u0627\u0644 \u067E\u06CC\u0627\u0645 \u0646\u0627\u0645\u0648\u0641\u0642 \u0628\u0648\u062F:</b>\n\u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u0631\u0628\u0627\u062A \u0631\u0627 \u0645\u062A\u0648\u0642\u0641 \u06CC\u0627 \u0645\u0633\u062F\u0648\u062F \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A \u0648 \u067E\u06CC\u0627\u0645 \u0634\u0645\u0627 \u062A\u062D\u0648\u06CC\u0644 \u062F\u0627\u062F\u0647 \u0646\u0634\u062F.",
      { reply_markup: mainMenuBar() }
    ).catch(() => {
    });
  }
}
async function dispatchAnonymousMessage(senderTgId, senderUser, recipientHash, msg, db, tg, env, replyToMsgId) {
  const recipient = await db.getUserByHash(recipientHash);
  if (!recipient) {
    await tg.sendMessage(senderTgId, "\u274C \u0645\u062E\u0627\u0637\u0628 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F \u06CC\u0627 \u062D\u0633\u0627\u0628 \u06A9\u0627\u0631\u0628\u0631\u06CC \u062E\u0648\u062F \u0631\u0627 \u062D\u0630\u0641 \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A.");
    return;
  }
  const activeRandom = await db.getActiveRandomPartner(senderUser.user_id_hash);
  const isRandomSession = activeRandom === recipientHash;
  if (recipient.is_bot_blocked === 1) {
    await notifySenderRecipientBlocked(senderTgId, senderUser.user_id_hash, recipientHash, isRandomSession, db, tg);
    return;
  }
  if (!isRandomSession) {
    const linkRevokedAt = Number(await db.getSetting(`link_revoked_at:${recipientHash}`, "0"));
    if (linkRevokedAt > 0) {
      const sessionTime = Number(await db.getSetting(`session_time:${senderUser.user_id_hash}:${recipientHash}`, "0"));
      if (sessionTime < linkRevokedAt) {
        await db.setSetting(`state:${senderUser.user_id_hash}`, "");
        await db.setSetting(`last_target:${senderUser.user_id_hash}`, "");
        await tg.sendMessage(
          senderTgId,
          "\u26A0\uFE0F \u0627\u0631\u062A\u0628\u0627\u0637 \u0627\u06CC\u0646 \u0645\u06A9\u0627\u0644\u0645\u0647 \u062A\u0648\u0633\u0637 \u0645\u062E\u0627\u0637\u0628 \u0628\u0633\u062A\u0647 \u0634\u062F\u0647 \u0627\u0633\u062A. \u0628\u0631\u0627\u06CC \u0627\u0631\u0633\u0627\u0644 \u067E\u06CC\u0627\u0645 \u062C\u062F\u06CC\u062F\u060C \u0628\u0627\u06CC\u062F \u0627\u0632 \u0644\u06CC\u0646\u06A9 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u062C\u062F\u06CC\u062F \u0627\u06CC\u0634\u0627\u0646 \u0627\u0633\u062A\u0641\u0627\u062F\u0647 \u06A9\u0646\u06CC\u062F.",
          { reply_markup: mainMenuBar() }
        );
        return;
      }
    }
  }
  const isBlocked = await db.isBlocked(recipientHash, senderUser.user_id_hash);
  if (isBlocked) {
    await tg.sendMessage(senderTgId, "\u26D4\uFE0F \u067E\u06CC\u0627\u0645 \u0627\u0631\u0633\u0627\u0644 \u0646\u0634\u062F (\u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u0634\u0645\u0627 \u0631\u0627 \u0645\u0633\u062F\u0648\u062F \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A).");
    return;
  }
  const filters = await db.getMediaFilters(recipientHash);
  const msgText = msg.text || msg.caption || "";
  const hasLink = /(https?:\/\/|t\.me\/|[a-zA-Z0-9-]+\.[a-zA-Z]{2,}\b)/i.test(msgText);
  if (hasLink && filters.allow_links === 0) {
    await tg.sendMessage(senderTgId, "\u274C \u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u062F\u0631\u06CC\u0627\u0641\u062A \u067E\u06CC\u0627\u0645\u200C\u0647\u0627\u06CC \u062D\u0627\u0648\u06CC \u0644\u06CC\u0646\u06A9 \u0627\u06CC\u0646\u062A\u0631\u0646\u062A\u06CC \u0631\u0627 \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A.");
    return;
  }
  if ((msg.forward_from || msg.forward_from_chat) && filters.allow_forward === 0) {
    await tg.sendMessage(senderTgId, "\u274C \u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u062F\u0631\u06CC\u0627\u0641\u062A \u067E\u06CC\u0627\u0645\u200C\u0647\u0627\u06CC \u0641\u0648\u0631\u0648\u0627\u0631\u062F \u0634\u062F\u0647 \u0631\u0627 \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A.");
    return;
  }
  if (msg.photo && filters.allow_photo === 0) {
    await tg.sendMessage(senderTgId, "\u274C \u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u062F\u0631\u06CC\u0627\u0641\u062A \u0639\u06A9\u0633 \u0631\u0627 \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A.");
    return;
  }
  if (msg.video && filters.allow_video === 0) {
    await tg.sendMessage(senderTgId, "\u274C \u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u062F\u0631\u06CC\u0627\u0641\u062A \u0648\u06CC\u062F\u06CC\u0648 \u0631\u0627 \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A.");
    return;
  }
  if (msg.voice && filters.allow_voice === 0) {
    await tg.sendMessage(senderTgId, "\u274C \u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u062F\u0631\u06CC\u0627\u0641\u062A \u0648\u06CC\u0633 (\u067E\u06CC\u0627\u0645 \u0635\u0648\u062A\u06CC) \u0631\u0627 \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A.");
    return;
  }
  if (msg.video_note && filters.allow_video_note === 0) {
    await tg.sendMessage(senderTgId, "\u274C \u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u062F\u0631\u06CC\u0627\u0641\u062A \u0648\u06CC\u062F\u06CC\u0648 \u0645\u0633\u06CC\u062C \u062F\u0627\u06CC\u0631\u0647\u200C\u0627\u06CC \u0631\u0627 \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A.");
    return;
  }
  if (msg.audio && filters.allow_audio === 0) {
    await tg.sendMessage(senderTgId, "\u274C \u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u062F\u0631\u06CC\u0627\u0641\u062A \u0645\u0648\u0632\u06CC\u06A9 \u0631\u0627 \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A.");
    return;
  }
  if (msg.document && filters.allow_document === 0) {
    await tg.sendMessage(senderTgId, "\u274C \u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u062F\u0631\u06CC\u0627\u0641\u062A \u0641\u0627\u06CC\u0644 \u0648 \u0627\u0633\u0646\u0627\u062F \u0631\u0627 \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A.");
    return;
  }
  if ((msg.sticker || msg.animation) && filters.allow_sticker === 0) {
    await tg.sendMessage(senderTgId, "\u274C \u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u062F\u0631\u06CC\u0627\u0641\u062A \u0627\u0633\u062A\u06CC\u06A9\u0631 \u0648 \u06AF\u06CC\u0641 \u0631\u0627 \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A.");
    return;
  }
  const shieldEnabled = await db.getSetting("shield_enabled", env.DEFAULT_SHIELD_ENABLED || "false") === "true";
  const defaultRate = parseInt(await db.getSetting("shield_rate", env.DEFAULT_RATE_LIMIT_PER_MINUTE || "5"), 10);
  const maxPerMinute = recipient.personal_rate_limit > 0 ? recipient.personal_rate_limit : shieldEnabled ? defaultRate : 0;
  if (maxPerMinute > 0) {
    const allowed = await db.checkRateLimit(senderUser.user_id_hash, recipientHash, maxPerMinute);
    if (!allowed) {
      await tg.sendMessage(
        senderTgId,
        `\u26A0\uFE0F \u0634\u0645\u0627 \u0628\u0647 \u0633\u0642\u0641 \u0627\u0631\u0633\u0627\u0644 \u067E\u06CC\u0627\u0645 \u0645\u062C\u0627\u0632 (${maxPerMinute} \u067E\u06CC\u0627\u0645 \u062F\u0631 \u062F\u0642\u06CC\u0642\u0647) \u0631\u0633\u06CC\u062F\u0647\u200C\u0627\u06CC\u062F. \u0644\u0637\u0641\u0627\u064B \u06A9\u0645\u06CC \u0635\u0628\u0631 \u06A9\u0646\u06CC\u062F.`
      );
      return;
    }
  }
  if (recipient.is_vacation === 1) {
    await db.queueMessage(recipientHash, senderUser.user_id_hash, senderTgId, msg.message_id);
    await tg.sendMessage(
      senderTgId,
      "\u23F8 \u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u062F\u0631\u06CC\u0627\u0641\u062A \u067E\u06CC\u0627\u0645 \u0631\u0627 \u0645\u0648\u0642\u062A\u0627\u064B \u0645\u062A\u0648\u0642\u0641 \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A. \u067E\u06CC\u0627\u0645 \u0634\u0645\u0627 \u062F\u0631 \u0635\u0641 \u0642\u0631\u0627\u0631 \u06AF\u0631\u0641\u062A \u0648 \u0628\u0647 \u0645\u062D\u0636 \u0622\u0646\u0644\u0627\u06CC\u0646 \u0634\u062F\u0646 \u0628\u0647 \u062F\u0633\u062A \u0627\u06CC\u0634\u0627\u0646 \u062E\u0648\u0627\u0647\u062F \u0631\u0633\u06CC\u062F."
    );
    return;
  }
  const [noteRow, headerSettings] = await Promise.all([
    db.getNote(recipientHash, senderUser.user_id_hash),
    db.getMessageHeaderSettings(recipientHash)
  ]);
  let senderDisplayName = senderUser.nickname;
  if (noteRow?.admin_alias) {
    senderDisplayName = `${noteRow.admin_alias} [${senderUser.nickname}]`;
  }
  const msgHeader = isRandomSession ? "" : buildMessageHeader(senderUser.nickname, noteRow?.admin_alias, headerSettings);
  const senderRef = `u${senderUser.id}`;
  const recipientRef = `u${recipient.id}`;
  const protectContent = senderUser.protect_content === 1;
  const actionsKeyboard = isRandomSession ? randomChatSessionKeyboard() : messageActionsKeyboard(senderRef, msg.message_id, {
    isBlocked,
    hasNote: !!noteRow?.note_text,
    hasAlias: !!noteRow?.admin_alias,
    senderDisplayName
  });
  const isPeekMode = !isRandomSession && senderUser.delivery_mode === "peek";
  const usePrivateTopic = !isRandomSession && recipient.private_topics_enabled === 1;
  if (msg.media_group_id) {
    await db.addToMediaGroupBuffer(
      msg.media_group_id,
      senderUser.user_id_hash,
      recipientHash,
      senderTgId,
      msg.message_id,
      replyToMsgId
    );
    const lockKey = `mg:${msg.media_group_id}`;
    const isLeader = await db.acquireUserLock(lockKey, 5e3);
    if (!isLeader) {
      return;
    }
    let lastCount = 0;
    let stableTicks = 0;
    const maxWait = 2500;
    const interval = 250;
    const startTime = Date.now();
    while (Date.now() - startTime < maxWait) {
      await new Promise((resolve) => setTimeout(resolve, interval));
      const currentCount = await db.getMediaGroupBufferCount(msg.media_group_id);
      if (currentCount > 0 && currentCount === lastCount) {
        stableTicks++;
        if (stableTicks >= 2) {
          break;
        }
      } else {
        stableTicks = 0;
        lastCount = currentCount;
      }
    }
    const albumItems = await db.clearMediaGroupBuffer(msg.media_group_id);
    await db.releaseUserLock(lockKey);
    if (albumItems.length === 0) {
      return;
    }
    const messageIds = albumItems.map((it) => it.message_id);
    const lastMid = messageIds[messageIds.length - 1];
    const recipientTgId = await decryptTgId(recipient.encrypted_tg_id, env.AES_KEY);
    let privateTopicId = void 0;
    if (usePrivateTopic) {
      try {
        const topicStyle = await db.getTopicTitleStyle(recipientHash);
        const customTpl = await db.getCustomTopicTemplate(recipientHash);
        const topicTitle = formatTopicTitle(senderUser.nickname, noteRow?.admin_alias, topicStyle, customTpl);
        privateTopicId = await ensureForumTopic(db, tg, recipientHash, senderUser.user_id_hash, recipientTgId, topicTitle);
      } catch (topicErr) {
        console.warn("Private topic creation failed for album, delivering to general PV:", topicErr);
      }
    }
    try {
      if (isPeekMode) {
        for (const it of albumItems) {
          await db.addPendingPeek(
            recipientHash,
            senderUser.user_id_hash,
            senderTgId,
            it.message_id,
            senderRef,
            it.reply_to_msg_id || replyToMsgId,
            void 0,
            it.message_id === msg.message_id ? msg.caption : void 0
          );
        }
        const unreadPeeks = await db.getPendingPeeksByToken(recipientHash, senderRef);
        const count = unreadPeeks.length;
        const peekPromptMsg = await tg.sendMessage(
          recipientTgId,
          `\u{1F4E9} <b>\u0622\u0644\u0628\u0648\u0645 \u062C\u062F\u06CC\u062F\u06CC \u0634\u0627\u0645\u0644 ${messageIds.length} \u0631\u0633\u0627\u0646\u0647 \u0627\u0632 \u0637\u0631\u0641 \xAB${escapeHtml2(senderDisplayName)}\xBB \u062F\u0627\u0631\u06CC\u062F!</b>

\u0628\u0631\u0627\u06CC \u0645\u0634\u0627\u0647\u062F\u0647 \u0622\u0644\u0628\u0648\u0645 \u0631\u0648\u06CC \u062F\u06A9\u0645\u0647 \u0632\u06CC\u0631 \u0628\u0632\u0646\u06CC\u062F:`,
          {
            message_thread_id: privateTopicId,
            reply_markup: peekActionsKeyboard(senderRef, count)
          }
        );
        for (const mid of messageIds) {
          await db.saveMessageMapping(senderUser.user_id_hash, mid, recipientHash, peekPromptMsg.message_id);
          await db.saveMessageMappingV2(senderTgId, mid, recipientTgId, peekPromptMsg.message_id, "peek");
        }
        if (messageIds.length > 1) {
          await db.setSetting(`album_items:${senderUser.user_id_hash}:${lastMid}`, messageIds.join(","));
        }
        await tg.sendMessage(senderTgId, "\u2705 \u0622\u0644\u0628\u0648\u0645 \u0634\u0645\u0627 \u0628\u0627 \u062D\u0627\u0644\u062A \u067E\u06CC\u0634\u200C\u0646\u0645\u0627\u06CC\u0634 \u0627\u0631\u0633\u0627\u0644 \u0634\u062F (\u0628\u0647 \u0645\u062D\u0636 \u0645\u0634\u0627\u0647\u062F\u0647 \u062A\u0648\u0633\u0637 \u0645\u062E\u0627\u0637\u0628\u060C \u0631\u0633\u06CC\u062F \u0633\u06CC\u0646 \u062F\u0631\u06CC\u0627\u0641\u062A \u062E\u0648\u0627\u0647\u06CC\u062F \u06A9\u0631\u062F).", {
          reply_markup: messageSentConfirmationKeyboard(lastMid, recipientRef, recipient.nickname),
          reply_to_message_id: lastMid
        });
        if (!isRandomSession) {
          await db.recordConversation(senderUser.user_id_hash, recipientHash);
        }
        return;
      }
      const copiedList = await tg.copyMessages(recipientTgId, senderTgId, messageIds, {
        message_thread_id: privateTopicId,
        reply_to_message_id: replyToMsgId,
        protect_content: protectContent
      });
      for (let i = 0; i < messageIds.length; i++) {
        const orig = messageIds[i];
        const cop = copiedList[i]?.message_id;
        if (cop) {
          await db.saveMessageMapping(senderUser.user_id_hash, orig, recipientHash, cop);
          await db.saveMessageMappingV2(senderTgId, orig, recipientTgId, cop, "direct");
        }
      }
      if (messageIds.length > 1) {
        await db.setSetting(`album_items:${senderUser.user_id_hash}:${lastMid}`, messageIds.join(","));
      }
      const albumAnnouncement = msgHeader ? `${msgHeader}

\u{1F4CE} <b>\u0622\u0644\u0628\u0648\u0645 \u0627\u0631\u0633\u0627\u0644\u06CC \u0627\u0632 \u0637\u0631\u0641 \xAB${escapeHtml2(senderDisplayName)}\xBB</b>` : `\u{1F4CE} <b>\u0622\u0644\u0628\u0648\u0645 \u0627\u0631\u0633\u0627\u0644\u06CC \u0627\u0632 \u0637\u0631\u0641 \xAB${escapeHtml2(senderDisplayName)}\xBB</b>`;
      await tg.sendMessage(recipientTgId, albumAnnouncement, {
        message_thread_id: privateTopicId,
        reply_markup: actionsKeyboard
      }).catch(() => {
      });
      await tg.sendMessage(senderTgId, "\u2705 \u0622\u0644\u0628\u0648\u0645 \u0634\u0645\u0627 \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u0627\u0631\u0633\u0627\u0644 \u0634\u062F.", {
        reply_markup: messageSentConfirmationKeyboard(lastMid, recipientRef, recipient.nickname),
        reply_to_message_id: lastMid
      });
      if (!isRandomSession) {
        await db.recordConversation(senderUser.user_id_hash, recipientHash);
      }
      return;
    } catch (albumPvErr) {
      if (isUserBlockedBotError(albumPvErr)) {
        await db.setUserBotBlocked(recipientHash, true).catch(() => {
        });
        await notifySenderRecipientBlocked(senderTgId, senderUser.user_id_hash, recipientHash, isRandomSession, db, tg);
        return;
      }
      throw albumPvErr;
    }
  }
  const burstDelaySec = await db.getBurstDelaySetting(senderUser.user_id_hash);
  const burstLockKey = `burst:${senderUser.user_id_hash}:${recipientHash}`;
  let burstLockAcquired = false;
  if (burstDelaySec > 0) {
    await db.addBurstMessage(
      senderUser.user_id_hash,
      recipientHash,
      senderTgId,
      msg.message_id,
      replyToMsgId
    );
    burstLockAcquired = await db.acquireUserLock(burstLockKey, (burstDelaySec + 6) * 1e3);
    if (!burstLockAcquired) {
      for (let r = 0; r < burstDelaySec * 5 + 5; r++) {
        await new Promise((resolve) => setTimeout(resolve, 200));
        const remaining = await db.getBurstMessageCount(senderUser.user_id_hash, recipientHash);
        if (remaining === 0)
          break;
        burstLockAcquired = await db.acquireUserLock(burstLockKey, (burstDelaySec + 6) * 1e3);
        if (burstLockAcquired)
          break;
      }
      if (!burstLockAcquired) {
        return;
      }
    }
  }
  try {
    let burstItems = [];
    if (burstDelaySec > 0) {
      let lastCount = 0;
      let stableTicks = 0;
      const maxBurstWait = burstDelaySec * 1e3;
      const burstInterval = 200;
      const burstStart = Date.now();
      while (Date.now() - burstStart < maxBurstWait) {
        await new Promise((resolve) => setTimeout(resolve, burstInterval));
        const currentCount = await db.getBurstMessageCount(senderUser.user_id_hash, recipientHash);
        if (currentCount > 0 && currentCount === lastCount) {
          stableTicks++;
          if (stableTicks >= 3 && Date.now() - burstStart >= 1e3) {
            break;
          }
        } else {
          stableTicks = 0;
          lastCount = currentCount;
        }
      }
      burstItems = await db.getBurstMessages(senderUser.user_id_hash, recipientHash);
      if (burstItems.length === 0) {
        return;
      }
      const maxMid = Math.max(...burstItems.map((b) => b.message_id));
      await db.clearBurstMessages(senderUser.user_id_hash, recipientHash, maxMid);
    } else {
      burstItems = [
        {
          sender_tg_id: senderTgId,
          message_id: msg.message_id,
          reply_to_msg_id: replyToMsgId || null
        }
      ];
    }
    const recipientTgId = await decryptTgId(recipient.encrypted_tg_id, env.AES_KEY);
    let privateTopicId = void 0;
    if (usePrivateTopic) {
      try {
        const topicStyle = await db.getTopicTitleStyle(recipientHash);
        const customTpl = await db.getCustomTopicTemplate(recipientHash);
        const topicTitle = formatTopicTitle(senderUser.nickname, noteRow?.admin_alias, topicStyle, customTpl);
        privateTopicId = await ensureForumTopic(db, tg, recipientHash, senderUser.user_id_hash, recipientTgId, topicTitle);
      } catch (topicErr) {
        console.warn("Failed to ensure private topic, delivering to general PV:", topicErr);
      }
    }
    for (const item of burstItems) {
      const isCurrentMsg = item.message_id === msg.message_id;
      const targetChatId = recipientTgId;
      const threadId = privateTopicId;
      const itemReplyTo = item.reply_to_msg_id || void 0;
      if (isPeekMode) {
        await db.addPendingPeek(
          recipientHash,
          senderUser.user_id_hash,
          item.sender_tg_id,
          item.message_id,
          senderRef,
          itemReplyTo,
          isCurrentMsg ? msg.text : void 0,
          isCurrentMsg ? msg.caption : void 0
        );
        const unreadPeeks = await db.getPendingPeeksByToken(recipientHash, senderRef);
        const count = unreadPeeks.length;
        const countText = count > 1 ? ` (\u0634\u0627\u0645\u0644 ${count} \u067E\u06CC\u0627\u0645 \u062C\u062F\u06CC\u062F)` : "";
        const peekPrompt = `\u{1F4E9} <b>\u067E\u06CC\u0627\u0645 \u0646\u0627\u0634\u0646\u0627\u0633 \u062C\u062F\u06CC\u062F\u06CC \u0627\u0632 \u0637\u0631\u0641 \xAB${escapeHtml2(senderDisplayName)}\xBB \u062F\u0627\u0631\u06CC\u062F!${countText}</b>

\u0628\u0631\u0627\u06CC \u0645\u0634\u0627\u0647\u062F\u0647 \u067E\u06CC\u0627\u0645 \u0631\u0648\u06CC \u062F\u06A9\u0645\u0647 \u0632\u06CC\u0631 \u0628\u0632\u0646\u06CC\u062F:`;
        let peekPromptMsg;
        try {
          peekPromptMsg = await tg.sendMessage(targetChatId, peekPrompt, {
            message_thread_id: threadId,
            reply_markup: peekActionsKeyboard(senderRef, count)
          });
        } catch (peekErr) {
          if (isUserBlockedBotError(peekErr)) {
            await db.setUserBotBlocked(recipientHash, true).catch(() => {
            });
            await notifySenderRecipientBlocked(
              item.sender_tg_id,
              senderUser.user_id_hash,
              recipientHash,
              isRandomSession,
              db,
              tg
            );
            return;
          }
          throw peekErr;
        }
        await db.saveMessageMapping(senderUser.user_id_hash, item.message_id, recipientHash, peekPromptMsg.message_id);
        await db.saveMessageMappingV2(
          item.sender_tg_id,
          item.message_id,
          targetChatId,
          peekPromptMsg.message_id,
          "peek"
        );
        await tg.sendMessage(
          item.sender_tg_id,
          "\u2705 \u067E\u06CC\u0627\u0645 \u0634\u0645\u0627 \u0628\u0627 \u062D\u0627\u0644\u062A \u067E\u06CC\u0634\u200C\u0646\u0645\u0627\u06CC\u0634 \u0627\u0631\u0633\u0627\u0644 \u0634\u062F (\u0628\u0647 \u0645\u062D\u0636 \u0645\u0634\u0627\u0647\u062F\u0647 \u062A\u0648\u0633\u0637 \u0645\u062E\u0627\u0637\u0628\u060C \u0631\u0633\u06CC\u062F \u0633\u06CC\u0646 \u062F\u0631\u06CC\u0627\u0641\u062A \u062E\u0648\u0627\u0647\u06CC\u062F \u06A9\u0631\u062F).",
          {
            reply_markup: messageSentConfirmationKeyboard(item.message_id, recipientRef, recipient.nickname),
            reply_to_message_id: item.message_id
          }
        ).catch(() => {
        });
      } else {
        let copied;
        const doCopyOrSend = async (chatId, tId) => {
          if (isCurrentMsg && filters.allow_web_preview === 0 && hasLink && msg.text) {
            const formattedText = msgHeader ? `${msgHeader}

${escapeHtml2(msg.text)}` : escapeHtml2(msg.text);
            return await tg.sendMessage(chatId, formattedText, {
              message_thread_id: tId,
              reply_markup: actionsKeyboard,
              reply_to_message_id: itemReplyTo,
              disable_web_page_preview: true,
              protect_content: protectContent
            });
          } else if (isCurrentMsg && msgHeader && msg.text && !msg.forward_from && !msg.forward_from_chat) {
            return await tg.sendMessage(chatId, `${msgHeader}

${escapeHtml2(msg.text)}`, {
              message_thread_id: tId,
              reply_markup: actionsKeyboard,
              reply_to_message_id: itemReplyTo,
              protect_content: protectContent
            });
          } else {
            const customCaption = isCurrentMsg && msgHeader ? msg.caption ? `${msgHeader}

${escapeHtml2(msg.caption)}` : msgHeader : void 0;
            try {
              return await tg.copyMessage(chatId, item.sender_tg_id, item.message_id, {
                message_thread_id: tId,
                reply_markup: actionsKeyboard,
                reply_to_message_id: itemReplyTo,
                caption: customCaption,
                protect_content: protectContent
              });
            } catch (copyErr) {
              if (/message to copy not found/i.test(copyErr?.message || "")) {
                throw copyErr;
              }
              return await tg.copyMessage(chatId, item.sender_tg_id, item.message_id, {
                message_thread_id: tId,
                reply_markup: actionsKeyboard,
                caption: customCaption,
                protect_content: protectContent
              });
            }
          }
        };
        try {
          copied = await doCopyOrSend(targetChatId, threadId);
        } catch (sendErr) {
          if (/message to copy not found/i.test(sendErr?.message || "")) {
            console.warn("Sender deleted message before copy:", item.message_id);
            continue;
          }
          if (isUserBlockedBotError(sendErr)) {
            await db.setUserBotBlocked(recipientHash, true).catch(() => {
            });
            await notifySenderRecipientBlocked(
              item.sender_tg_id,
              senderUser.user_id_hash,
              recipientHash,
              isRandomSession,
              db,
              tg
            );
            return;
          }
          throw sendErr;
        }
        await db.saveMessageMapping(senderUser.user_id_hash, item.message_id, recipientHash, copied.message_id);
        await db.saveMessageMappingV2(
          item.sender_tg_id,
          item.message_id,
          targetChatId,
          copied.message_id,
          "direct"
        );
        const confirmText = "\u2705 \u067E\u06CC\u0627\u0645 \u0634\u0645\u0627 \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u0627\u0631\u0633\u0627\u0644 \u0634\u062F.";
        const confirmKeyboard = isRandomSession ? randomChatSessionKeyboard() : messageSentConfirmationKeyboard(item.message_id, recipientRef, recipient.nickname);
        await tg.sendMessage(item.sender_tg_id, confirmText, {
          reply_markup: confirmKeyboard,
          reply_to_message_id: item.message_id
        }).catch(() => {
        });
      }
      if (!isRandomSession) {
        await db.recordConversation(senderUser.user_id_hash, recipientHash);
      }
    }
  } finally {
    if (burstLockAcquired) {
      await db.releaseUserLock(burstLockKey).catch(() => {
      });
    }
  }
}

// src/handlers/callback.ts
function escapeHtml3(str = "") {
  return str.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
}
async function handleCallbackQuery(cb, env, db, tg) {
  const data = cb.data;
  if (!data)
    return;
  const from = cb.from;
  const userHash = await hashUserId(from.id, env.SECRET_SALT);
  const user = await db.getUserByHash(userHash);
  if (!user)
    return;
  if (user.is_banned === 1) {
    await tg.answerCallbackQuery(cb.id, "\u26D4\uFE0F \u062D\u0633\u0627\u0628 \u06A9\u0627\u0631\u0628\u0631\u06CC \u0634\u0645\u0627 \u0645\u0633\u062F\u0648\u062F \u0634\u062F\u0647 \u0627\u0633\u062A.", true);
    return;
  }
  const adminIds = (env.ADMIN_IDS || "").split(",").map((s) => s.trim());
  const isAdmin = adminIds.includes(from.id.toString());
  const msgId = cb.message?.message_id || 0;
  if (data === "close_msg") {
    await tg.answerCallbackQuery(cb.id);
    if (cb.message?.message_id && cb.message?.chat?.id) {
      await tg.deleteMessage(cb.message.chat.id, cb.message.message_id).catch(() => {
      });
    }
    return;
  }
  if (data === "cancel_state") {
    await db.setSetting(`state:${userHash}`, "");
    await tg.answerCallbackQuery(cb.id, "\u0639\u0645\u0644\u06CC\u0627\u062A \u0644\u063A\u0648 \u0634\u062F.");
    if (cb.message?.message_id && cb.message?.chat?.id) {
      await tg.deleteMessage(cb.message.chat.id, cb.message.message_id).catch(() => {
      });
    }
    return;
  }
  if (data === "menu:main") {
    await tg.answerCallbackQuery(cb.id);
    const lastTargetHash = await db.getSetting(`last_target:${userHash}`);
    let activeChatTarget = null;
    if (lastTargetHash) {
      const ltUser = await db.getUserByHash(lastTargetHash);
      if (ltUser && ltUser.is_link_active === 1) {
        activeChatTarget = { nickname: ltUser.nickname, token: ltUser.link_token };
      }
    }
    const isGlobalRandom = await db.isGlobalRandomChatEnabled();
    const isUserRandom = await db.isUserRandomChatEnabled(userHash);
    await tg.editMessageText(from.id, msgId, "\u{1F3E0} <b>\u0645\u0646\u0648\u06CC \u0627\u0635\u0644\u06CC:</b>", {
      reply_markup: mainMenuInlineKeyboard(user, env.BOT_USERNAME, isAdmin, activeChatTarget, isUserRandom, isGlobalRandom)
    });
    return;
  }
  if (data === "chat:resume") {
    await tg.answerCallbackQuery(cb.id);
    const lastTargetHash = await db.getSetting(`last_target:${userHash}`);
    if (lastTargetHash) {
      const targetUser = await db.getUserByHash(lastTargetHash);
      if (targetUser && targetUser.is_link_active === 1) {
        if (targetUser.is_bot_blocked === 1) {
          await tg.sendMessage(from.id, "\u274C <b>\u0627\u0631\u0633\u0627\u0644 \u067E\u06CC\u0627\u0645 \u0627\u0645\u06A9\u0627\u0646\u200C\u067E\u0630\u06CC\u0631 \u0646\u06CC\u0633\u062A:</b>\n\u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u0631\u0628\u0627\u062A \u0631\u0627 \u0645\u062A\u0648\u0642\u0641 \u06CC\u0627 \u0645\u0633\u062F\u0648\u062F \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A.");
          return;
        }
        await db.setSetting(`state:${userHash}`, `target:${lastTargetHash}`);
        await tg.sendMessage(
          from.id,
          `\u{1F48C} \u062F\u0631 \u062D\u0627\u0644 \u0627\u062F\u0627\u0645\u0647 \u06AF\u0641\u062A\u06AF\u0648 \u0628\u0627 <b>${targetUser.nickname}</b> \u0647\u0633\u062A\u06CC\u062F...
\u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC \u0628\u0641\u0631\u0633\u062A\u06CC\u062F \u0628\u0631\u0627\u06CC \u0627\u06CC\u0634\u0627\u0646 \u0627\u0631\u0633\u0627\u0644 \u062E\u0648\u0627\u0647\u062F \u0634\u062F.`,
          { reply_markup: cancelChatKeyboard(targetUser.nickname) }
        );
        return;
      }
    }
    await tg.sendMessage(from.id, "\u274C \u06AF\u0641\u062A\u06AF\u0648\u06CC \u0641\u0639\u0627\u0644\u06CC \u0628\u0631\u0627\u06CC \u0628\u0627\u0632\u06AF\u0634\u062A \u0648\u062C\u0648\u062F \u0646\u062F\u0627\u0631\u062F.");
    return;
  }
  if (data === "menu:help") {
    await tg.answerCallbackQuery(cb.id);
    const helpTxt = getComprehensiveHelpText();
    await tg.editMessageText(from.id, msgId, helpTxt, {
      reply_markup: {
        inline_keyboard: [
          [{ text: "\u{1F4E2} \u0639\u0636\u0648\u06CC\u062A \u062F\u0631 \u06A9\u0627\u0646\u0627\u0644 @vpnclashfa", url: "https://t.me/vpnclashfa" }],
          [{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u0645\u0646\u0648", callback_data: "menu:main" }]
        ]
      }
    });
    return;
  }
  if (data === "chat:cancel") {
    await db.setSetting(`state:${userHash}`, "");
    await db.setSetting(`last_target:${userHash}`, "");
    await tg.answerCallbackQuery(cb.id, "\u0645\u06A9\u0627\u0644\u0645\u0647 \u067E\u0627\u06CC\u0627\u0646 \u06CC\u0627\u0641\u062A.");
    await tg.editMessageText(from.id, msgId, "\u274C \u0645\u06A9\u0627\u0644\u0645\u0647 \u067E\u0627\u06CC\u0627\u0646 \u06CC\u0627\u0641\u062A \u0648 \u0628\u0647 \u0645\u0646\u0648\u06CC \u0627\u0635\u0644\u06CC \u0628\u0627\u0632\u06AF\u0634\u062A\u06CC\u062F.", {
      reply_markup: {
        inline_keyboard: [[{ text: "\u{1F3E0} \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u0645\u0646\u0648\u06CC \u0627\u0635\u0644\u06CC", callback_data: "menu:main" }]]
      }
    });
    return;
  }
  if (data.startsWith("chat:end:")) {
    const targetRef = data.replace("chat:end:", "");
    const targetUser = await db.resolveTargetUser(targetRef);
    await db.setSetting(`state:${userHash}`, "");
    await db.setSetting(`last_target:${userHash}`, "");
    const name = targetUser ? targetUser.nickname : "\u0645\u062E\u0627\u0637\u0628";
    await tg.answerCallbackQuery(cb.id, `\u0645\u06A9\u0627\u0644\u0645\u0647 \u0628\u0627 ${name} \u067E\u0627\u06CC\u0627\u0646 \u06CC\u0627\u0641\u062A.`);
    await tg.sendMessage(from.id, `\u274C \u0686\u062A \u0628\u0627 <b>${name}</b> \u067E\u0627\u06CC\u0627\u0646 \u06CC\u0627\u0641\u062A \u0648 \u0628\u0633\u062A\u0647 \u0634\u062F.`, {
      reply_markup: {
        inline_keyboard: [[{ text: "\u{1F3E0} \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u0645\u0646\u0648\u06CC \u0627\u0635\u0644\u06CC", callback_data: "menu:main" }]]
      }
    });
    return;
  }
  if (data === "menu:link") {
    await tg.answerCallbackQuery(cb.id);
    const isCustom = await db.getSetting(`custom_link:${userHash}`) === "1";
    const linkParam = isCustom ? user.link_token : `u_${user.link_token}`;
    const linkUrl = `https://t.me/${env.BOT_USERNAME}?start=${linkParam}`;
    const txt = `\u{1F517} <b>\u0644\u06CC\u0646\u06A9 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u067E\u06CC\u0627\u0645 \u0646\u0627\u0634\u0646\u0627\u0633 \u0634\u0645\u0627:</b>

<code>${linkUrl}</code>

\u0647\u0631 \u06A9\u0633 \u0631\u0648\u06CC \u0627\u06CC\u0646 \u0644\u06CC\u0646\u06A9 \u06A9\u0644\u06CC\u06A9 \u06A9\u0646\u062F\u060C \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u062F \u0628\u062F\u0648\u0646 \u0627\u06CC\u0646\u06A9\u0647 \u0647\u0648\u06CC\u062A\u0634 \u0641\u0627\u0634 \u0634\u0648\u062F \u0628\u0647 \u0634\u0645\u0627 \u067E\u06CC\u0627\u0645 \u0628\u0641\u0631\u0633\u062A\u062F.`;
    await tg.editMessageText(from.id, msgId, txt, {
      reply_markup: linkManagementKeyboard(user.link_token, user.is_link_active === 1, env.BOT_USERNAME, isCustom)
    });
    return;
  }
  if (data === "link:custom") {
    await db.setSetting(`state:${userHash}`, "link:custom:set");
    await tg.answerCallbackQuery(cb.id);
    await tg.sendMessage(
      from.id,
      `\u270F\uFE0F <b>\u062A\u0646\u0638\u06CC\u0645 \u0644\u06CC\u0646\u06A9 \u062F\u0644\u062E\u0648\u0627\u0647 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC (Personalized Link):</b>

\u0644\u0637\u0641\u0627\u064B \u0634\u0646\u0627\u0633\u0647 \u062F\u0644\u062E\u0648\u0627\u0647 \u0627\u0646\u06AF\u0644\u06CC\u0633\u06CC \u062E\u0648\u062F \u0631\u0627 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F (\u0645\u062B\u0644\u0627\u064B: <code>Dream</code> \u06CC\u0627 <code>MyName</code>):

\u{1F517} \u0644\u06CC\u0646\u06A9 \u0634\u0645\u0627 \u0628\u0647 \u0627\u06CC\u0646 \u0635\u0648\u0631\u062A \u062E\u0648\u0627\u0647\u062F \u0634\u062F:
<code>https://t.me/${env.BOT_USERNAME}?start=\u0634\u0646\u0627\u0633\u0647_\u0634\u0645\u0627</code>

\u{1F4CC} <b>\u0642\u0648\u0627\u0646\u06CC\u0646 \u0634\u0646\u0627\u0633\u0647:</b>
\u2022 \u0641\u0642\u0637 \u062D\u0631\u0648\u0641 \u0627\u0646\u06AF\u0644\u06CC\u0633\u06CC (a-z, A-Z)\u060C \u0627\u0639\u062F\u0627\u062F (0-9)\u060C \u062E\u0637\u200C\u062A\u06CC\u0631\u0647 (-) \u0648 \u0632\u06CC\u0631\u062E\u0637 (_)
\u2022 \u0637\u0648\u0644 \u0628\u06CC\u0646 \u06F3 \u062A\u0627 \u06F3\u06F2 \u06A9\u0627\u0631\u0627\u06A9\u062A\u0631
\u2022 \u062A\u06A9\u0631\u0627\u0631\u06CC \u0646\u0628\u0627\u0634\u062F

\u{1F4A1} <i>(\u0628\u0631\u0627\u06CC \u0627\u0646\u0635\u0631\u0627\u0641 \u062F\u0633\u062A\u0648\u0631 /cancel \u0631\u0627 \u0628\u0641\u0631\u0633\u062A\u06CC\u062F)</i>`
    );
    return;
  }
  if (data === "link:regen") {
    await tg.answerCallbackQuery(cb.id);
    const txt = `\u{1F504} <b>\u0633\u0627\u062E\u062A \u0644\u06CC\u0646\u06A9 \u062C\u062F\u06CC\u062F \u0648 \u0627\u0628\u0637\u0627\u0644 \u0644\u06CC\u0646\u06A9 \u0642\u0628\u0644\u06CC:</b>

\u0622\u06CC\u0627 \u0645\u0627\u06CC\u0644\u06CC\u062F \u0628\u0627 \u0633\u0627\u062E\u062A \u0644\u06CC\u0646\u06A9 \u062C\u062F\u06CC\u062F\u060C \u0686\u062A\u200C\u0647\u0627\u06CC \u0645\u062E\u0627\u0637\u0628\u06CC\u0646\u06CC \u06A9\u0647 \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0628\u0627 \u0634\u0645\u0627 \u062F\u0631 \u062D\u0627\u0644 \u06AF\u0641\u062A\u06AF\u0648 \u0647\u0633\u062A\u0646\u062F \u0646\u06CC\u0632 <b>\u0628\u0633\u062A\u0647 \u0634\u0648\u0646\u062F</b>\u061F

\u2022 <b>\u{1F6AA} \u0628\u0633\u062A\u0646 \u0686\u062A\u200C\u0647\u0627\u06CC \u0642\u0628\u0644\u06CC:</b> \u0627\u0631\u062A\u0628\u0627\u0637 \u062A\u0645\u0627\u0645 \u0627\u0641\u0631\u0627\u062F\u06CC \u06A9\u0647 \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0628\u0627 \u0634\u0645\u0627 \u0686\u062A \u0628\u0627\u0632 \u062F\u0627\u0631\u0646\u062F \u0642\u0637\u0639 \u0645\u06CC\u200C\u0634\u0648\u062F \u0648 \u062F\u06CC\u06AF\u0631 \u0646\u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u0646\u062F \u0628\u0647 \u0634\u0645\u0627 \u067E\u06CC\u0627\u0645 \u0628\u062F\u0647\u0646\u062F \u0645\u06AF\u0631 \u0627\u06CC\u0646\u06A9\u0647 \u0631\u0648\u06CC \u0644\u06CC\u0646\u06A9 \u062C\u062F\u06CC\u062F\u062A\u0627\u0646 \u0628\u0632\u0646\u0646\u062F.

\u2022 <b>\u{1F4AC} \u0628\u0627\u0632 \u0645\u0627\u0646\u062F\u0646 \u0686\u062A\u200C\u0647\u0627\u06CC \u0642\u0628\u0644\u06CC:</b> \u0627\u0641\u0631\u0627\u062F\u06CC \u06A9\u0647 \u0627\u0632 \u0642\u0628\u0644 \u0628\u0627 \u0634\u0645\u0627 \u062F\u0631 \u062D\u0627\u0644 \u06AF\u0641\u062A\u06AF\u0648 \u0628\u0648\u062F\u0646\u062F \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u0646\u062F \u0628\u0647 \u0686\u062A \u062E\u0648\u062F \u0627\u062F\u0627\u0645\u0647 \u062F\u0647\u0646\u062F\u060C \u0627\u0645\u0627 \u0644\u06CC\u0646\u06A9 \u0639\u0645\u0648\u0645\u06CC \u0642\u0628\u0644\u06CC \u0628\u0627\u0637\u0644 \u0634\u062F\u0647 \u0648 \u0627\u0641\u0631\u0627\u062F \u062C\u062F\u06CC\u062F \u0641\u0642\u0637 \u0628\u0627 \u0644\u06CC\u0646\u06A9 \u062C\u062F\u06CC\u062F \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u0646\u062F \u0648\u0627\u0631\u062F \u0634\u0648\u0646\u062F.`;
    await tg.editMessageText(from.id, msgId, txt, {
      reply_markup: linkRegenConfirmKeyboard()
    });
    return;
  }
  if (data === "link:regen:close") {
    const newToken = generateRandomToken(12);
    await db.regenerateLinkToken(userHash, newToken);
    await db.setSetting(`custom_link:${userHash}`, "0");
    await db.invalidateActiveChatsForUser(userHash);
    await tg.answerCallbackQuery(cb.id, "\u2705 \u0644\u06CC\u0646\u06A9 \u062C\u062F\u06CC\u062F \u0633\u0627\u062E\u062A\u0647 \u0634\u062F \u0648 \u0686\u062A\u200C\u0647\u0627\u06CC \u0642\u0628\u0644\u06CC \u0628\u0633\u062A\u0647 \u0634\u062F\u0646\u062F.", true);
    const linkUrl = `https://t.me/${env.BOT_USERNAME}?start=u_${newToken}`;
    const txt = `\u{1F517} <b>\u0644\u06CC\u0646\u06A9 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u062C\u062F\u06CC\u062F \u0634\u0645\u0627:</b>

<code>${linkUrl}</code>

\u26A0\uFE0F \u0686\u062A\u200C\u0647\u0627\u06CC \u0628\u0627\u0632 \u0642\u0628\u0644\u06CC \u0628\u0633\u062A\u0647 \u0634\u062F\u0646\u062F \u0648 \u062F\u06CC\u06AF\u0631\u0627\u0646 \u0641\u0642\u0637 \u0628\u0627 \u0644\u06CC\u0646\u06A9 \u062C\u062F\u06CC\u062F \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u0646\u062F \u0628\u0647 \u0634\u0645\u0627 \u067E\u06CC\u0627\u0645 \u0628\u0641\u0631\u0633\u062A\u0646\u062F.`;
    await tg.editMessageText(from.id, msgId, txt, {
      reply_markup: linkManagementKeyboard(newToken, true, env.BOT_USERNAME)
    });
    return;
  }
  if (data === "link:regen:keep") {
    const newToken = generateRandomToken(12);
    await db.regenerateLinkToken(userHash, newToken);
    await db.setSetting(`custom_link:${userHash}`, "0");
    await tg.answerCallbackQuery(cb.id, "\u2705 \u0644\u06CC\u0646\u06A9 \u062C\u062F\u06CC\u062F \u0633\u0627\u062E\u062A\u0647 \u0634\u062F (\u0686\u062A\u200C\u0647\u0627\u06CC \u0628\u0627\u0632 \u0641\u0639\u0644\u06CC \u0628\u0631\u0642\u0631\u0627\u0631 \u0645\u0627\u0646\u062F\u0646\u062F).", true);
    const linkUrl = `https://t.me/${env.BOT_USERNAME}?start=u_${newToken}`;
    const txt = `\u{1F517} <b>\u0644\u06CC\u0646\u06A9 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u062C\u062F\u06CC\u062F \u0634\u0645\u0627:</b>

<code>${linkUrl}</code>

\u0686\u062A\u200C\u0647\u0627\u06CC \u0642\u0628\u0644\u06CC \u0634\u0645\u0627 \u0628\u0627 \u0645\u062E\u0627\u0637\u0628\u06CC\u0646 \u0641\u0639\u0644\u06CC \u0647\u0645\u0686\u0646\u0627\u0646 \u0628\u0627\u0632 \u0627\u0633\u062A\u060C \u0627\u0645\u0627 \u0627\u0641\u0631\u0627\u062F \u062C\u062F\u06CC\u062F \u0641\u0642\u0637 \u0628\u0627 \u0644\u06CC\u0646\u06A9 \u062C\u062F\u06CC\u062F \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u0646\u062F \u0628\u0647 \u0634\u0645\u0627 \u067E\u06CC\u0627\u0645 \u0628\u0641\u0631\u0633\u062A\u0646\u062F.`;
    await tg.editMessageText(from.id, msgId, txt, {
      reply_markup: linkManagementKeyboard(newToken, true, env.BOT_USERNAME)
    });
    return;
  }
  if (data === "link:custom:confirm:close") {
    const slug = await db.getSetting(`pending_custom_slug:${userHash}`);
    if (!slug) {
      await tg.answerCallbackQuery(cb.id, "\u274C \u0634\u0646\u0627\u0633\u0647 \u062F\u0644\u062E\u0648\u0627\u0647 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F \u06CC\u0627 \u0645\u0646\u0642\u0636\u06CC \u0634\u062F\u0647 \u0627\u0633\u062A.", true);
      return;
    }
    const isAvail = await db.isCustomTokenAvailable(slug, userHash);
    if (!isAvail) {
      await tg.answerCallbackQuery(cb.id, "\u274C \u0627\u06CC\u0646 \u0634\u0646\u0627\u0633\u0647 \u0642\u0628\u0644\u0627\u064B \u062A\u0648\u0633\u0637 \u0634\u062E\u0635 \u062F\u06CC\u06AF\u0631\u06CC \u062B\u0628\u062A \u0634\u062F\u0647 \u0627\u0633\u062A.", true);
      return;
    }
    await db.updateCustomLinkToken(userHash, slug);
    await db.setSetting(`custom_link:${userHash}`, "1");
    await db.invalidateActiveChatsForUser(userHash);
    await db.setSetting(`pending_custom_slug:${userHash}`, "");
    await tg.answerCallbackQuery(cb.id, "\u2705 \u0644\u06CC\u0646\u06A9 \u062F\u0644\u062E\u0648\u0627\u0647 \u062B\u0628\u062A \u0634\u062F \u0648 \u0686\u062A\u200C\u0647\u0627\u06CC \u0642\u0628\u0644\u06CC \u0628\u0633\u062A\u0647 \u0634\u062F\u0646\u062F.", true);
    const linkUrl = `https://t.me/${env.BOT_USERNAME}?start=${slug}`;
    const txt = `\u{1F517} <b>\u0644\u06CC\u0646\u06A9 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u062F\u0644\u062E\u0648\u0627\u0647 \u062C\u062F\u06CC\u062F \u0634\u0645\u0627:</b>

<code>${linkUrl}</code>

\u26A0\uFE0F \u0686\u062A\u200C\u0647\u0627\u06CC \u0628\u0627\u0632 \u0642\u0628\u0644\u06CC \u0628\u0633\u062A\u0647 \u0634\u062F\u0646\u062F \u0648 \u062F\u06CC\u06AF\u0631\u0627\u0646 \u0641\u0642\u0637 \u0628\u0627 \u0644\u06CC\u0646\u06A9 \u062C\u062F\u06CC\u062F \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u0646\u062F \u0628\u0647 \u0634\u0645\u0627 \u067E\u06CC\u0627\u0645 \u0628\u0641\u0631\u0633\u062A\u0646\u062F.`;
    await tg.editMessageText(from.id, msgId, txt, {
      reply_markup: linkManagementKeyboard(slug, true, env.BOT_USERNAME, true)
    });
    return;
  }
  if (data === "link:custom:confirm:keep") {
    const slug = await db.getSetting(`pending_custom_slug:${userHash}`);
    if (!slug) {
      await tg.answerCallbackQuery(cb.id, "\u274C \u0634\u0646\u0627\u0633\u0647 \u062F\u0644\u062E\u0648\u0627\u0647 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F \u06CC\u0627 \u0645\u0646\u0642\u0636\u06CC \u0634\u062F\u0647 \u0627\u0633\u062A.", true);
      return;
    }
    const isAvail = await db.isCustomTokenAvailable(slug, userHash);
    if (!isAvail) {
      await tg.answerCallbackQuery(cb.id, "\u274C \u0627\u06CC\u0646 \u0634\u0646\u0627\u0633\u0647 \u0642\u0628\u0644\u0627\u064B \u062A\u0648\u0633\u0637 \u0634\u062E\u0635 \u062F\u06CC\u06AF\u0631\u06CC \u062B\u0628\u062A \u0634\u062F\u0647 \u0627\u0633\u062A.", true);
      return;
    }
    await db.updateCustomLinkToken(userHash, slug);
    await db.setSetting(`custom_link:${userHash}`, "1");
    await db.setSetting(`pending_custom_slug:${userHash}`, "");
    await tg.answerCallbackQuery(cb.id, "\u2705 \u0644\u06CC\u0646\u06A9 \u062F\u0644\u062E\u0648\u0627\u0647 \u062B\u0628\u062A \u0634\u062F (\u0686\u062A\u200C\u0647\u0627\u06CC \u0628\u0627\u0632 \u0642\u0628\u0644\u06CC \u062D\u0641\u0638 \u0634\u062F\u0646\u062F).", true);
    const linkUrl = `https://t.me/${env.BOT_USERNAME}?start=${slug}`;
    const txt = `\u{1F517} <b>\u0644\u06CC\u0646\u06A9 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u062F\u0644\u062E\u0648\u0627\u0647 \u062C\u062F\u06CC\u062F \u0634\u0645\u0627:</b>

<code>${linkUrl}</code>

\u0686\u062A\u200C\u0647\u0627\u06CC \u0642\u0628\u0644\u06CC \u0634\u0645\u0627 \u0628\u0627 \u0645\u062E\u0627\u0637\u0628\u06CC\u0646 \u0641\u0639\u0644\u06CC \u0647\u0645\u0686\u0646\u0627\u0646 \u0628\u0631\u0642\u0631\u0627\u0631 \u0627\u0633\u062A\u060C \u0627\u0645\u0627 \u0627\u0641\u0631\u0627\u062F \u062C\u062F\u06CC\u062F \u0641\u0642\u0637 \u0628\u0627 \u0644\u06CC\u0646\u06A9 \u062C\u062F\u06CC\u062F \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u0646\u062F \u0628\u0647 \u0634\u0645\u0627 \u067E\u06CC\u0627\u0645 \u0628\u0641\u0631\u0633\u062A\u0646\u062F.`;
    await tg.editMessageText(from.id, msgId, txt, {
      reply_markup: linkManagementKeyboard(slug, true, env.BOT_USERNAME, true)
    });
    return;
  }
  if (data === "link:toggle") {
    const nextState = user.is_link_active === 1 ? false : true;
    await db.toggleLinkActive(userHash, nextState);
    await tg.answerCallbackQuery(
      cb.id,
      nextState ? "\u2705 \u0644\u06CC\u0646\u06A9 \u0634\u0645\u0627 \u0641\u0639\u0627\u0644 \u0634\u062F." : "\u274C \u0644\u06CC\u0646\u06A9 \u0634\u0645\u0627 \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u0634\u062F."
    );
    const isCustom = await db.getSetting(`custom_link:${userHash}`) === "1";
    const linkParam = isCustom ? user.link_token : `u_${user.link_token}`;
    const linkUrl = `https://t.me/${env.BOT_USERNAME}?start=${linkParam}`;
    const txt = `\u{1F517} <b>\u0648\u0636\u0639\u06CC\u062A \u0644\u06CC\u0646\u06A9 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC: ${nextState ? "\u0641\u0639\u0627\u0644 \u2705" : "\u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u274C"}</b>

<code>${linkUrl}</code>`;
    await tg.editMessageText(from.id, msgId, txt, {
      reply_markup: linkManagementKeyboard(user.link_token, nextState, env.BOT_USERNAME, isCustom)
    });
    return;
  }
  if (data === "menu:vacation") {
    const isNowVacation = await db.toggleVacation(userHash);
    const updatedUser = await db.getUserByHash(userHash);
    if (isNowVacation) {
      await tg.answerCallbackQuery(cb.id, "\u23F8 \u062D\u0627\u0644\u062A \u0627\u0633\u062A\u0631\u0627\u062D\u062A \u0641\u0639\u0627\u0644 \u0634\u062F. \u067E\u06CC\u0627\u0645\u200C\u0647\u0627\u06CC \u062C\u062F\u06CC\u062F \u062F\u0631 \u0635\u0641 \u0645\u06CC\u200C\u0645\u0627\u0646\u0646\u062F.", true);
    } else {
      await tg.answerCallbackQuery(cb.id, "\u25B6\uFE0F \u062D\u0627\u0644\u062A \u0627\u0633\u062A\u0631\u0627\u062D\u062A \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u0634\u062F \u0648 \u0622\u0646\u0644\u0627\u06CC\u0646 \u0634\u062F\u06CC\u062F.", true);
      const queue = await db.getQueuedMessages(userHash);
      if (queue.length > 0) {
        await tg.sendMessage(from.id, `\u{1F4EC} \u0634\u0645\u0627 <b>${queue.length}</b> \u067E\u06CC\u0627\u0645 \u062F\u0631 \u0635\u0641 \u062F\u0627\u0634\u062A\u06CC\u062F \u06A9\u0647 \u0627\u06A9\u0646\u0648\u0646 \u062A\u062D\u0648\u06CC\u0644 \u0645\u06CC\u200C\u0634\u0648\u0646\u062F:`);
        for (const qItem of queue) {
          try {
            await tg.copyMessage(from.id, qItem.from_chat_id, qItem.message_id);
            await db.deleteQueuedMessage(qItem.id);
          } catch (e) {
            console.error("Error flushing queue message:", e);
          }
        }
      }
    }
    const lastTargetHash = await db.getSetting(`last_target:${userHash}`);
    let activeChatTarget = null;
    if (lastTargetHash) {
      const ltUser = await db.getUserByHash(lastTargetHash);
      if (ltUser && ltUser.is_link_active === 1) {
        activeChatTarget = { nickname: ltUser.nickname, token: ltUser.link_token };
      }
    }
    const isGlobalRandom = await db.isGlobalRandomChatEnabled();
    const isUserRandom = await db.isUserRandomChatEnabled(userHash);
    await tg.editMessageText(from.id, msgId, "\u{1F3E0} <b>\u0645\u0646\u0648\u06CC \u0627\u0635\u0644\u06CC:</b>", {
      reply_markup: mainMenuInlineKeyboard(updatedUser, env.BOT_USERNAME, isAdmin, activeChatTarget, isUserRandom, isGlobalRandom)
    });
    return;
  }
  if (data === "menu:settings") {
    await tg.answerCallbackQuery(cb.id);
    const filters = await db.getMediaFilters(userHash);
    const connectedGroup = await db.getUserConnectedGroup(userHash);
    const deliveryDest = await db.getDeliveryDestination(userHash);
    const burstDelay = await db.getBurstDelaySetting(userHash);
    const isGlobalRandom = await db.isGlobalRandomChatEnabled();
    const isUserRandom = await db.isUserRandomChatEnabled(userHash);
    await tg.editMessageText(from.id, msgId, "\u2699\uFE0F <b>\u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u062D\u0633\u0627\u0628 \u06A9\u0627\u0631\u0628\u0631\u06CC \u0648 \u0641\u06CC\u0644\u062A\u0631 \u0631\u0633\u0627\u0646\u0647\u200C\u0647\u0627:</b>", {
      reply_markup: settingsKeyboard(user, filters, !!(connectedGroup && connectedGroup.is_active === 1), deliveryDest, env.BOT_USERNAME, burstDelay, isUserRandom, isGlobalRandom)
    });
    return;
  }
  if (data === "set:toggle_dest") {
    const currentDest = await db.getDeliveryDestination(userHash);
    const nextDest = currentDest === "group" ? "pv" : "group";
    await db.setDeliveryDestination(userHash, nextDest);
    await tg.answerCallbackQuery(
      cb.id,
      nextDest === "group" ? "\u2705 \u0645\u0642\u0635\u062F \u067E\u06CC\u0627\u0645\u200C\u0647\u0627 \u0631\u0648\u06CC \u06AF\u0631\u0648\u0647 \u062A\u0627\u067E\u06CC\u06A9\u200C\u062F\u0627\u0631 \u062A\u0646\u0638\u06CC\u0645 \u0634\u062F." : "\u2705 \u0645\u0642\u0635\u062F \u067E\u06CC\u0627\u0645\u200C\u0647\u0627 \u0631\u0648\u06CC \u067E\u06CC\u200C\u0648\u06CC \u0631\u0628\u0627\u062A \u062A\u0646\u0638\u06CC\u0645 \u0634\u062F.",
      true
    );
    const filters = await db.getMediaFilters(userHash);
    const connectedGroup = await db.getUserConnectedGroup(userHash);
    const burstDelay = await db.getBurstDelaySetting(userHash);
    const isGlobalRandom = await db.isGlobalRandomChatEnabled();
    const isUserRandom = await db.isUserRandomChatEnabled(userHash);
    await tg.editMessageText(from.id, msgId, "\u2699\uFE0F <b>\u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u062D\u0633\u0627\u0628 \u06A9\u0627\u0631\u0628\u0631\u06CC \u0648 \u0641\u06CC\u0644\u062A\u0631 \u0631\u0633\u0627\u0646\u0647\u200C\u0647\u0627:</b>", {
      reply_markup: settingsKeyboard(user, filters, !!(connectedGroup && connectedGroup.is_active === 1), nextDest, env.BOT_USERNAME, burstDelay, isUserRandom, isGlobalRandom)
    });
    return;
  }
  if (data === "set:protect_content") {
    const next = user.protect_content !== 1;
    await db.setProtectContent(userHash, next);
    await tg.answerCallbackQuery(
      cb.id,
      next ? "\u{1F6E1} \u0627\u0631\u0633\u0627\u0644 \u0636\u062F \u0641\u0648\u0631\u0648\u0627\u0631\u062F \u0641\u0639\u0627\u0644 \u0634\u062F." : "\u{1F6E1} \u0627\u0631\u0633\u0627\u0644 \u0636\u062F \u0641\u0648\u0631\u0648\u0627\u0631\u062F \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u0634\u062F."
    );
    const updatedUser = await db.getUserByHash(userHash);
    const [filters, burstDelay, isGlobalRandom, isUserRandom] = await Promise.all([
      db.getMediaFilters(userHash),
      db.getBurstDelaySetting(userHash),
      db.isGlobalRandomChatEnabled(),
      db.isUserRandomChatEnabled(userHash)
    ]);
    await tg.editMessageText(from.id, msgId, "\u2699\uFE0F <b>\u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u062D\u0633\u0627\u0628 \u06A9\u0627\u0631\u0628\u0631\u06CC \u0648 \u0641\u06CC\u0644\u062A\u0631 \u0631\u0633\u0627\u0646\u0647\u200C\u0647\u0627:</b>", {
      reply_markup: settingsKeyboard(updatedUser, filters, false, "pv", env.BOT_USERNAME, burstDelay, isUserRandom, isGlobalRandom)
    });
    return;
  }
  if (data === "set:private_topics") {
    const next = user.private_topics_enabled !== 1;
    await db.setPrivateTopicsEnabled(userHash, next);
    await tg.answerCallbackQuery(
      cb.id,
      next ? "\u{1F5C2} \u062A\u0627\u067E\u06CC\u06A9\u200C\u0628\u0646\u062F\u06CC \u062E\u0648\u062F\u06A9\u0627\u0631 \u062F\u0631 \u067E\u06CC\u200C\u0648\u06CC \u0641\u0639\u0627\u0644 \u0634\u062F. \u0627\u0632 \u0627\u06CC\u0646 \u067E\u0633 \u0628\u0631\u0627\u06CC \u0647\u0631 \u0641\u0631\u062F \u06CC\u06A9 \u062A\u0627\u067E\u06CC\u06A9 \u062C\u062F\u0627 \u0633\u0627\u062E\u062A\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F." : "\u{1F5C2} \u062A\u0627\u067E\u06CC\u06A9\u200C\u0628\u0646\u062F\u06CC \u062E\u0648\u062F\u06A9\u0627\u0631 \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u0634\u062F.",
      true
    );
    const updatedUser = await db.getUserByHash(userHash);
    const [filters, burstDelay, isGlobalRandom, isUserRandom] = await Promise.all([
      db.getMediaFilters(userHash),
      db.getBurstDelaySetting(userHash),
      db.isGlobalRandomChatEnabled(),
      db.isUserRandomChatEnabled(userHash)
    ]);
    await tg.editMessageText(from.id, msgId, "\u2699\uFE0F <b>\u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u062D\u0633\u0627\u0628 \u06A9\u0627\u0631\u0628\u0631\u06CC \u0648 \u0641\u06CC\u0644\u062A\u0631 \u0631\u0633\u0627\u0646\u0647\u200C\u0647\u0627:</b>", {
      reply_markup: settingsKeyboard(updatedUser, filters, false, "pv", env.BOT_USERNAME, burstDelay, isUserRandom, isGlobalRandom)
    });
    return;
  }
  if (data === "set:nickname") {
    await tg.answerCallbackQuery(cb.id);
    await db.setSetting(`state:${userHash}`, "nickname:set");
    await tg.sendMessage(from.id, "\u270F\uFE0F \u0644\u0637\u0641\u0627\u064B \u0644\u0642\u0628 \u062C\u062F\u06CC\u062F \u062E\u0648\u062F \u0631\u0627 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F (\u0628\u06CC\u0646 \u06F2 \u062A\u0627 \u06F3\u06F0 \u06A9\u0627\u0631\u0627\u06A9\u062A\u0631):");
    return;
  }
  if (data === "set:delivery") {
    const nextMode = user.delivery_mode === "direct" ? "peek" : "direct";
    await db.setDeliveryMode(userHash, nextMode);
    await tg.answerCallbackQuery(
      cb.id,
      nextMode === "direct" ? "\u26A1\uFE0F \u062D\u0627\u0644\u062A \u0627\u0631\u0633\u0627\u0644 \u0645\u0633\u062A\u0642\u06CC\u0645 \u0634\u062F (\u067E\u06CC\u0627\u0645\u200C\u0647\u0627\u06CC \u0627\u0631\u0633\u0627\u0644\u06CC \u0634\u0645\u0627 \u0641\u0648\u0631\u0627\u064B \u0628\u0647 \u0645\u062E\u0627\u0637\u0628 \u062A\u062D\u0648\u06CC\u0644 \u062F\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u0646\u062F)." : "\u{1F441} \u062D\u0627\u0644\u062A \u0627\u0631\u0633\u0627\u0644 \u0628\u0627 \u0631\u0633\u06CC\u062F \u0633\u06CC\u0646 \u0634\u062F (\u067E\u06CC\u0627\u0645\u200C\u0647\u0627\u06CC \u0627\u0631\u0633\u0627\u0644\u06CC \u0634\u0645\u0627 \u0628\u0627 \u062F\u06A9\u0645\u0647 \u0628\u0627\u0632\u06A9\u0631\u062F\u0646 \u0627\u0631\u0633\u0627\u0644 \u0634\u062F\u0647 \u0648 \u0628\u0647 \u0645\u062D\u0636 \u062F\u06CC\u062F\u0646\u060C \u062A\u06CC\u06A9 \u0633\u06CC\u0646 \u062F\u0631\u06CC\u0627\u0641\u062A \u0645\u06CC\u200C\u06A9\u0646\u06CC\u062F)."
    );
    const updatedUser = await db.getUserByHash(userHash);
    const filters = await db.getMediaFilters(userHash);
    const connectedGroup = await db.getUserConnectedGroup(userHash);
    const deliveryDest = await db.getDeliveryDestination(userHash);
    const burstDelay = await db.getBurstDelaySetting(userHash);
    const isGlobalRandom = await db.isGlobalRandomChatEnabled();
    const isUserRandom = await db.isUserRandomChatEnabled(userHash);
    await tg.editMessageText(from.id, msgId, "\u2699\uFE0F <b>\u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u062D\u0633\u0627\u0628 \u06A9\u0627\u0631\u0628\u0631\u06CC \u0648 \u0641\u06CC\u0644\u062A\u0631 \u0631\u0633\u0627\u0646\u0647\u200C\u0647\u0627:</b>", {
      reply_markup: settingsKeyboard(updatedUser, filters, !!(connectedGroup && connectedGroup.is_active === 1), deliveryDest, env.BOT_USERNAME, burstDelay, isUserRandom, isGlobalRandom)
    });
    return;
  }
  if (data.startsWith("flt:")) {
    const field = data.replace("flt:", "");
    await db.toggleMediaFilter(userHash, field);
    await tg.answerCallbackQuery(cb.id, "\u0648\u0636\u0639\u06CC\u062A \u0641\u06CC\u0644\u062A\u0631 \u062A\u063A\u06CC\u06CC\u0631 \u06A9\u0631\u062F.");
    const filters = await db.getMediaFilters(userHash);
    const connectedGroup = await db.getUserConnectedGroup(userHash);
    const deliveryDest = await db.getDeliveryDestination(userHash);
    const burstDelay = await db.getBurstDelaySetting(userHash);
    const isGlobalRandom = await db.isGlobalRandomChatEnabled();
    const isUserRandom = await db.isUserRandomChatEnabled(userHash);
    await tg.editMessageText(from.id, msgId, "\u2699\uFE0F <b>\u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u062D\u0633\u0627\u0628 \u06A9\u0627\u0631\u0628\u0631\u06CC \u0648 \u0641\u06CC\u0644\u062A\u0631 \u0631\u0633\u0627\u0646\u0647\u200C\u0647\u0627:</b>", {
      reply_markup: settingsKeyboard(user, filters, !!(connectedGroup && connectedGroup.is_active === 1), deliveryDest, env.BOT_USERNAME, burstDelay, isUserRandom, isGlobalRandom)
    });
    return;
  }
  if (data === "toggle:random_chat" || data === "toggle:random_chat:enable") {
    const isGlobal = await db.isGlobalRandomChatEnabled();
    if (!isGlobal) {
      await tg.answerCallbackQuery(cb.id, "\u26A0\uFE0F \u0642\u0627\u0628\u0644\u06CC\u062A \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u062A\u0648\u0633\u0637 \u0645\u062F\u06CC\u0631\u06CC\u062A \u0631\u0628\u0627\u062A \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u0634\u062F\u0647 \u0627\u0633\u062A.", true);
      return;
    }
    const current = await db.isUserRandomChatEnabled(userHash);
    const next = data === "toggle:random_chat:enable" ? true : !current;
    await db.setUserRandomChatEnabled(userHash, next);
    await tg.answerCallbackQuery(
      cb.id,
      next ? "\u2705 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0628\u0631\u0627\u06CC \u0634\u0645\u0627 \u0641\u0639\u0627\u0644 \u0634\u062F." : "\u274C \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0628\u0631\u0627\u06CC \u0634\u0645\u0627 \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u0634\u062F.",
      true
    );
    if (data === "toggle:random_chat:enable") {
      const inQueue = await db.isInRandomQueue(userHash);
      if (!inQueue) {
        const partnerHash = await db.findRandomPartner(userHash);
        if (partnerHash) {
          await db.startRandomSession(userHash, partnerHash);
          const partnerUser = await db.getUserByHash(partnerHash);
          if (partnerUser) {
            try {
              const partnerTgId = await decryptTgId(partnerUser.encrypted_tg_id, env.AES_KEY);
              await tg.sendMessage(
                partnerTgId,
                "\u{1F389} <b>\u06CC\u06A9 \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u067E\u06CC\u062F\u0627 \u0634\u062F!</b>\n\n\u0633\u0644\u0627\u0645 \u06A9\u0646\u06CC\u062F! \u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F \u0628\u0647 \u0635\u0648\u0631\u062A \u06A9\u0627\u0645\u0644\u0627\u064B \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0631\u0627\u06CC \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0641\u0631\u0633\u062A\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F.\n\n\u{1F4A1} \u0628\u0631\u0627\u06CC \u067E\u0627\u06CC\u0627\u0646 \u0686\u062A\u060C \u0631\u0641\u062A\u0646 \u0628\u0647 \u0646\u0641\u0631 \u0628\u0639\u062F\u06CC \u06CC\u0627 \u0645\u0633\u062F\u0648\u062F\u0633\u0627\u0632\u06CC \u0627\u0632 \u062F\u06A9\u0645\u0647\u200C\u0647\u0627\u06CC \u0632\u06CC\u0631 \u0627\u0633\u062A\u0641\u0627\u062F\u0647 \u06A9\u0646\u06CC\u062F:",
                { reply_markup: randomChatSessionKeyboard() }
              );
            } catch (e) {
              if (isUserBlockedBotError(e)) {
                await db.endRandomSession(userHash);
                await db.removeFromRandomQueue(partnerHash);
                await db.setUserRandomChatEnabled(partnerHash, false);
                await db.addToRandomQueue(userHash);
                await tg.sendMessage(
                  from.id,
                  "\u{1F50D} <b>\u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0647\u0645\u200C\u0635\u062D\u0628\u062A\u06CC \u0622\u0646\u0644\u0627\u06CC\u0646 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F!</b>\n\n\u0634\u0645\u0627 \u062F\u0631 \u0635\u0641 \u0627\u0646\u062A\u0638\u0627\u0631 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0642\u0631\u0627\u0631 \u06AF\u0631\u0641\u062A\u06CC\u062F. \u0628\u0647 \u0645\u062D\u0636 \u0648\u0631\u0648\u062F \u06A9\u0627\u0631\u0628\u0631 \u062F\u06CC\u06AF\u0631\u060C \u0627\u062A\u0635\u0627\u0644 \u0628\u0631\u0642\u0631\u0627\u0631 \u062E\u0648\u0627\u0647\u062F \u0634\u062F.",
                  { reply_markup: randomChatSearchKeyboard() }
                );
                return;
              }
            }
          }
          await tg.sendMessage(
            from.id,
            "\u{1F389} <b>\u06CC\u06A9 \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u067E\u06CC\u062F\u0627 \u0634\u062F!</b>\n\n\u0633\u0644\u0627\u0645 \u06A9\u0646\u06CC\u062F! \u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F \u0628\u0647 \u0635\u0648\u0631\u062A \u06A9\u0627\u0645\u0644\u0627\u064B \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0631\u0627\u06CC \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0641\u0631\u0633\u062A\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F.\n\n\u{1F4A1} \u0628\u0631\u0627\u06CC \u067E\u0627\u06CC\u0627\u0646 \u0686\u062A\u060C \u0631\u0641\u062A\u0646 \u0628\u0647 \u0646\u0641\u0631 \u0628\u0639\u062F\u06CC \u06CC\u0627 \u0645\u0633\u062F\u0648\u062F\u0633\u0627\u0632\u06CC \u0627\u0632 \u062F\u06A9\u0645\u0647\u200C\u0647\u0627\u06CC \u0632\u06CC\u0631 \u0627\u0633\u062A\u0641\u0627\u062F\u0647 \u06A9\u0646\u06CC\u062F:",
            { reply_markup: randomChatSessionKeyboard() }
          );
          return;
        } else {
          await db.addToRandomQueue(userHash);
          await tg.sendMessage(
            from.id,
            "\u{1F50D} <b>\u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0647\u0645\u200C\u0635\u062D\u0628\u062A\u06CC \u0622\u0646\u0644\u0627\u06CC\u0646 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F!</b>\n\n\u0634\u0645\u0627 \u062F\u0631 \u0635\u0641 \u0627\u0646\u062A\u0638\u0627\u0631 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0642\u0631\u0627\u0631 \u06AF\u0631\u0641\u062A\u06CC\u062F. \u0628\u0647 \u0645\u062D\u0636 \u0648\u0631\u0648\u062F \u06A9\u0627\u0631\u0628\u0631 \u062F\u06CC\u06AF\u0631\u060C \u0627\u062A\u0635\u0627\u0644 \u0628\u0631\u0642\u0631\u0627\u0631 \u062E\u0648\u0627\u0647\u062F \u0634\u062F.",
            { reply_markup: randomChatSearchKeyboard() }
          );
          return;
        }
      }
    }
    const filters = await db.getMediaFilters(userHash);
    const connectedGroup = await db.getUserConnectedGroup(userHash);
    const deliveryDest = await db.getDeliveryDestination(userHash);
    const burstDelay = await db.getBurstDelaySetting(userHash);
    await tg.editMessageText(from.id, msgId, "\u2699\uFE0F <b>\u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u062D\u0633\u0627\u0628 \u06A9\u0627\u0631\u0628\u0631\u06CC \u0648 \u0641\u06CC\u0644\u062A\u0631 \u0631\u0633\u0627\u0646\u0647\u200C\u0647\u0627:</b>", {
      reply_markup: settingsKeyboard(user, filters, !!(connectedGroup && connectedGroup.is_active === 1), deliveryDest, env.BOT_USERNAME, burstDelay, next, isGlobal)
    });
    return;
  }
  if (data === "random:start") {
    const isGlobal = await db.isGlobalRandomChatEnabled();
    if (!isGlobal) {
      await tg.answerCallbackQuery(cb.id, "\u26A0\uFE0F \u0642\u0627\u0628\u0644\u06CC\u062A \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u062A\u0648\u0633\u0637 \u0645\u062F\u06CC\u0631\u06CC\u062A \u0631\u0628\u0627\u062A \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u0627\u0633\u062A.", true);
      return;
    }
    const isUserEnabled = await db.isUserRandomChatEnabled(userHash);
    if (!isUserEnabled) {
      await tg.answerCallbackQuery(cb.id);
      await tg.sendMessage(
        from.id,
        "\u{1F3B2} <b>\u0642\u0627\u0628\u0644\u06CC\u062A \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC (Random Chat) \u062F\u0631 \u062D\u0633\u0627\u0628 \u0634\u0645\u0627 \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u0627\u0633\u062A!</b>\n\n\u0628\u0631\u0627\u06CC \u0627\u062A\u0635\u0627\u0644\u060C \u0627\u0628\u062A\u062F\u0627 \u062F\u06A9\u0645\u0647 \u0641\u0639\u0627\u0644\u200C\u0633\u0627\u0632\u06CC \u0632\u06CC\u0631 \u0631\u0627 \u0628\u0632\u0646\u06CC\u062F:",
        {
          reply_markup: {
            inline_keyboard: [
              [{ text: "\u26A1\uFE0F \u0641\u0639\u0627\u0644\u200C\u0633\u0627\u0632\u06CC \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC", callback_data: "toggle:random_chat:enable" }],
              [{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u0645\u0646\u0648", callback_data: "menu:main" }]
            ]
          }
        }
      );
      return;
    }
    const activePartner = await db.getActiveRandomPartner(userHash);
    if (activePartner) {
      await tg.answerCallbackQuery(cb.id, "\u0634\u0645\u0627 \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u062F\u0631 \u06CC\u06A9 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0641\u0639\u0627\u0644 \u0647\u0633\u062A\u06CC\u062F.");
      await tg.sendMessage(
        from.id,
        "\u{1F4AC} \u0634\u0645\u0627 \u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u062F\u0631 \u06CC\u06A9 \u06AF\u0641\u062A\u06AF\u0648\u06CC \u062A\u0635\u0627\u062F\u0641\u06CC \u0641\u0639\u0627\u0644 \u0647\u0633\u062A\u06CC\u062F.\n\u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F \u0628\u0631\u0627\u06CC \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0641\u0631\u0633\u062A\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F:",
        { reply_markup: randomChatSessionKeyboard() }
      );
      return;
    }
    const inQueue = await db.isInRandomQueue(userHash);
    if (inQueue) {
      await tg.answerCallbackQuery(cb.id, "\u0634\u0645\u0627 \u062F\u0631 \u0635\u0641 \u0627\u0646\u062A\u0638\u0627\u0631 \u0642\u0631\u0627\u0631 \u062F\u0627\u0631\u06CC\u062F.");
      await tg.sendMessage(
        from.id,
        "\u{1F50D} \u0634\u0645\u0627 \u0647\u0645\u200C\u0627\u06A9\u0646\u0648\u0646 \u062F\u0631 \u0635\u0641 \u062C\u0633\u062A\u062C\u0648\u06CC \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0642\u0631\u0627\u0631 \u062F\u0627\u0631\u06CC\u062F.\n\u0628\u0647 \u0645\u062D\u0636 \u0648\u0631\u0648\u062F \u06A9\u0627\u0631\u0628\u0631 \u062F\u06CC\u06AF\u0631\u060C \u0627\u062A\u0635\u0627\u0644 \u0628\u0631\u0642\u0631\u0627\u0631 \u062E\u0648\u0627\u0647\u062F \u0634\u062F...",
        { reply_markup: randomChatSearchKeyboard() }
      );
      return;
    }
    const partnerHash = await db.findRandomPartner(userHash);
    if (partnerHash) {
      await db.startRandomSession(userHash, partnerHash);
      await tg.answerCallbackQuery(cb.id, "\u{1F389} \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u067E\u06CC\u062F\u0627 \u0634\u062F!");
      const partnerUser = await db.getUserByHash(partnerHash);
      if (partnerUser) {
        try {
          const partnerTgId = await decryptTgId(partnerUser.encrypted_tg_id, env.AES_KEY);
          await tg.sendMessage(
            partnerTgId,
            "\u{1F389} <b>\u06CC\u06A9 \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u067E\u06CC\u062F\u0627 \u0634\u062F!</b>\n\n\u0633\u0644\u0627\u0645 \u06A9\u0646\u06CC\u062F! \u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F \u0628\u0647 \u0635\u0648\u0631\u062A \u06A9\u0627\u0645\u0644\u0627\u064B \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0631\u0627\u06CC \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0641\u0631\u0633\u062A\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F.\n\n\u{1F4A1} \u0628\u0631\u0627\u06CC \u067E\u0627\u06CC\u0627\u0646 \u0686\u062A\u060C \u0631\u0641\u062A\u0646 \u0628\u0647 \u0646\u0641\u0631 \u0628\u0639\u062F\u06CC \u06CC\u0627 \u0645\u0633\u062F\u0648\u062F\u0633\u0627\u0632\u06CC \u0627\u0632 \u062F\u06A9\u0645\u0647\u200C\u0647\u0627\u06CC \u0632\u06CC\u0631 \u0627\u0633\u062A\u0641\u0627\u062F\u0647 \u06A9\u0646\u06CC\u062F:",
            { reply_markup: randomChatSessionKeyboard() }
          );
        } catch (e) {
          if (isUserBlockedBotError(e)) {
            await db.endRandomSession(userHash);
            await db.removeFromRandomQueue(partnerHash);
            await db.setUserRandomChatEnabled(partnerHash, false);
            await db.addToRandomQueue(userHash);
            await tg.sendMessage(
              from.id,
              "\u{1F50D} <b>\u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0647\u0645\u200C\u0635\u062D\u0628\u062A\u06CC \u0622\u0646\u0644\u0627\u06CC\u0646 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F!</b>\n\n\u0634\u0645\u0627 \u062F\u0631 \u0635\u0641 \u0627\u0646\u062A\u0638\u0627\u0631 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0642\u0631\u0627\u0631 \u06AF\u0631\u0641\u062A\u06CC\u062F. \u0628\u0647 \u0645\u062D\u0636 \u0627\u06CC\u0646\u06A9\u0647 \u06A9\u0627\u0631\u0628\u0631 \u062F\u06CC\u06AF\u0631\u06CC \u0648\u0627\u0631\u062F \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0634\u0648\u062F\u060C \u0628\u0647 \u0635\u0648\u0631\u062A \u062E\u0648\u062F\u06A9\u0627\u0631 \u0628\u0647 \u0634\u0645\u0627 \u0645\u062A\u0635\u0644 \u062E\u0648\u0627\u0647\u062F \u0634\u062F.\n\n<i>\u0644\u0637\u0641\u0627\u064B \u0645\u0646\u062A\u0638\u0631 \u0628\u0645\u0627\u0646\u06CC\u062F...</i>",
              { reply_markup: randomChatSearchKeyboard() }
            );
            return;
          }
        }
      }
      await tg.sendMessage(
        from.id,
        "\u{1F389} <b>\u06CC\u06A9 \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u067E\u06CC\u062F\u0627 \u0634\u062F!</b>\n\n\u0633\u0644\u0627\u0645 \u06A9\u0646\u06CC\u062F! \u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F \u0628\u0647 \u0635\u0648\u0631\u062A \u06A9\u0627\u0645\u0644\u0627\u064B \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0631\u0627\u06CC \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0641\u0631\u0633\u062A\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F.\n\n\u{1F4A1} \u0628\u0631\u0627\u06CC \u067E\u0627\u06CC\u0627\u0646 \u0686\u062A\u060C \u0631\u0641\u062A\u0646 \u0628\u0647 \u0646\u0641\u0631 \u0628\u0639\u062F\u06CC \u06CC\u0627 \u0645\u0633\u062F\u0648\u062F\u0633\u0627\u0632\u06CC \u0627\u0632 \u062F\u06A9\u0645\u0647\u200C\u0647\u0627\u06CC \u0632\u06CC\u0631 \u0627\u0633\u062A\u0641\u0627\u062F\u0647 \u06A9\u0646\u06CC\u062F:",
        { reply_markup: randomChatSessionKeyboard() }
      );
      return;
    }
    await db.addToRandomQueue(userHash);
    await tg.answerCallbackQuery(cb.id);
    await tg.sendMessage(
      from.id,
      "\u{1F50D} <b>\u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0647\u0645\u200C\u0635\u062D\u0628\u062A\u06CC \u0622\u0646\u0644\u0627\u06CC\u0646 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F!</b>\n\n\u0634\u0645\u0627 \u062F\u0631 \u0635\u0641 \u0627\u0646\u062A\u0638\u0627\u0631 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0642\u0631\u0627\u0631 \u06AF\u0631\u0641\u062A\u06CC\u062F. \u0628\u0647 \u0645\u062D\u0636 \u0627\u06CC\u0646\u06A9\u0647 \u06A9\u0627\u0631\u0628\u0631 \u062F\u06CC\u06AF\u0631\u06CC \u0648\u0627\u0631\u062F \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0634\u0648\u062F\u060C \u0628\u0647 \u0635\u0648\u0631\u062A \u062E\u0648\u062F\u06A9\u0627\u0631 \u0628\u0647 \u0634\u0645\u0627 \u0645\u062A\u0635\u0644 \u062E\u0648\u0627\u0647\u062F \u0634\u062F.\n\n<i>\u0644\u0637\u0641\u0627\u064B \u0645\u0646\u062A\u0638\u0631 \u0628\u0645\u0627\u0646\u06CC\u062F...</i>",
      { reply_markup: randomChatSearchKeyboard() }
    );
    return;
  }
  if (data === "random:cancel_search") {
    await db.removeFromRandomQueue(userHash);
    await tg.answerCallbackQuery(cb.id, "\u274C \u062C\u0633\u062A\u062C\u0648 \u0644\u063A\u0648 \u0634\u062F.", true);
    if (cb.message?.message_id && cb.message?.chat?.id) {
      await tg.deleteMessage(cb.message.chat.id, cb.message.message_id).catch(() => {
      });
    }
    const isGlobal = await db.isGlobalRandomChatEnabled();
    const isUser = await db.isUserRandomChatEnabled(userHash);
    await tg.sendMessage(from.id, "\u{1F3E0} <b>\u0645\u0646\u0648\u06CC \u0627\u0635\u0644\u06CC:</b>", {
      reply_markup: mainMenuInlineKeyboard(user, env.BOT_USERNAME, isAdmin, null, isUser, isGlobal)
    });
    return;
  }
  if (data === "random:stop") {
    const { partnerHash } = await db.endRandomSession(userHash);
    await tg.answerCallbackQuery(cb.id, "\u23F9 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u067E\u0627\u06CC\u0627\u0646 \u06CC\u0627\u0641\u062A.", true);
    if (partnerHash) {
      const partnerUser = await db.getUserByHash(partnerHash);
      if (partnerUser) {
        try {
          const pTgId = await decryptTgId(partnerUser.encrypted_tg_id, env.AES_KEY);
          await tg.sendMessage(
            pTgId,
            "\u23F9 <b>\u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0631\u0627 \u067E\u0627\u06CC\u0627\u0646 \u062F\u0627\u062F.</b>",
            { reply_markup: randomChatEndedKeyboard() }
          );
        } catch (e) {
        }
      }
    }
    await tg.sendMessage(
      from.id,
      "\u23F9 <b>\u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u067E\u0627\u06CC\u0627\u0646 \u06CC\u0627\u0641\u062A.</b>",
      { reply_markup: randomChatEndedKeyboard() }
    );
    return;
  }
  if (data === "random:next") {
    const { partnerHash } = await db.endRandomSession(userHash);
    await tg.answerCallbackQuery(cb.id, "\u23ED \u062F\u0631 \u062D\u0627\u0644 \u062C\u0633\u062A\u062C\u0648\u06CC \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0628\u0639\u062F\u06CC...");
    if (partnerHash) {
      const partnerUser = await db.getUserByHash(partnerHash);
      if (partnerUser) {
        try {
          const pTgId = await decryptTgId(partnerUser.encrypted_tg_id, env.AES_KEY);
          await tg.sendMessage(
            pTgId,
            "\u23F9 <b>\u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0686\u062A \u0631\u0627 \u062A\u0631\u06A9 \u06A9\u0631\u062F.</b>",
            { reply_markup: randomChatEndedKeyboard() }
          );
        } catch (e) {
        }
      }
    }
    const nextPartner = await db.findRandomPartner(userHash);
    if (nextPartner) {
      await db.startRandomSession(userHash, nextPartner);
      const nextUser = await db.getUserByHash(nextPartner);
      if (nextUser) {
        try {
          const nTgId = await decryptTgId(nextUser.encrypted_tg_id, env.AES_KEY);
          await tg.sendMessage(
            nTgId,
            "\u{1F389} <b>\u06CC\u06A9 \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u067E\u06CC\u062F\u0627 \u0634\u062F!</b>\n\n\u0633\u0644\u0627\u0645 \u06A9\u0646\u06CC\u062F! \u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F \u0628\u0647 \u0635\u0648\u0631\u062A \u06A9\u0627\u0645\u0644\u0627\u064B \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0631\u0627\u06CC \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0641\u0631\u0633\u062A\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F.",
            { reply_markup: randomChatSessionKeyboard() }
          );
        } catch (e) {
          if (isUserBlockedBotError(e)) {
            await db.endRandomSession(userHash);
            await db.removeFromRandomQueue(nextPartner);
            await db.setUserRandomChatEnabled(nextPartner, false);
            await db.addToRandomQueue(userHash);
            await tg.sendMessage(
              from.id,
              "\u{1F50D} <b>\u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0647\u0645\u200C\u0635\u062D\u0628\u062A\u06CC \u0622\u0646\u0644\u0627\u06CC\u0646 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F!</b>\n\n\u0634\u0645\u0627 \u062F\u0631 \u0635\u0641 \u0627\u0646\u062A\u0638\u0627\u0631 \u0642\u0631\u0627\u0631 \u06AF\u0631\u0641\u062A\u06CC\u062F. \u0628\u0647 \u0645\u062D\u0636 \u0622\u0646\u0644\u0627\u06CC\u0646 \u0634\u062F\u0646 \u06A9\u0627\u0631\u0628\u0631 \u062F\u06CC\u06AF\u0631\u060C \u0628\u0647 \u0627\u0648 \u0645\u062A\u0635\u0644 \u062E\u0648\u0627\u0647\u06CC\u062F \u0634\u062F.",
              { reply_markup: randomChatSearchKeyboard() }
            );
            return;
          }
        }
      }
      await tg.sendMessage(
        from.id,
        "\u{1F389} <b>\u06CC\u06A9 \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u062C\u062F\u06CC\u062F \u067E\u06CC\u062F\u0627 \u0634\u062F!</b>\n\n\u0633\u0644\u0627\u0645 \u06A9\u0646\u06CC\u062F! \u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F \u0628\u0647 \u0635\u0648\u0631\u062A \u06A9\u0627\u0645\u0644\u0627\u064B \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0631\u0627\u06CC \u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0634\u0645\u0627 \u0641\u0631\u0633\u062A\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F.",
        { reply_markup: randomChatSessionKeyboard() }
      );
      return;
    }
    await db.addToRandomQueue(userHash);
    await tg.sendMessage(
      from.id,
      "\u{1F50D} <b>\u062F\u0631 \u062D\u0627\u0644 \u062D\u0627\u0636\u0631 \u0647\u0645\u200C\u0635\u062D\u0628\u062A\u06CC \u0622\u0646\u0644\u0627\u06CC\u0646 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F!</b>\n\n\u0634\u0645\u0627 \u062F\u0631 \u0635\u0641 \u0627\u0646\u062A\u0638\u0627\u0631 \u0642\u0631\u0627\u0631 \u06AF\u0631\u0641\u062A\u06CC\u062F. \u0628\u0647 \u0645\u062D\u0636 \u0622\u0646\u0644\u0627\u06CC\u0646 \u0634\u062F\u0646 \u06A9\u0627\u0631\u0628\u0631 \u062F\u06CC\u06AF\u0631\u060C \u0628\u0647 \u0627\u0648 \u0645\u062A\u0635\u0644 \u062E\u0648\u0627\u0647\u06CC\u062F \u0634\u062F.",
      { reply_markup: randomChatSearchKeyboard() }
    );
    return;
  }
  if (data === "random:block") {
    const partnerHash = await db.getActiveRandomPartner(userHash);
    if (!partnerHash) {
      await tg.answerCallbackQuery(cb.id, "\u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0641\u0639\u0627\u0644\u06CC \u0648\u062C\u0648\u062F \u0646\u062F\u0627\u0631\u062F.", true);
      return;
    }
    await db.blockRandomPartner(userHash, partnerHash);
    await tg.answerCallbackQuery(cb.id, "\u{1F6AB} \u0645\u062E\u0627\u0637\u0628 \u0645\u0633\u062F\u0648\u062F \u0634\u062F.", true);
    const partnerUser = await db.getUserByHash(partnerHash);
    if (partnerUser) {
      try {
        const pTgId = await decryptTgId(partnerUser.encrypted_tg_id, env.AES_KEY);
        await tg.sendMessage(
          pTgId,
          "\u23F9 <b>\u06AF\u0641\u062A\u06AF\u0648\u06CC \u062A\u0635\u0627\u062F\u0641\u06CC \u067E\u0627\u06CC\u0627\u0646 \u06CC\u0627\u0641\u062A.</b>",
          { reply_markup: randomChatEndedKeyboard() }
        );
      } catch (e) {
      }
    }
    await tg.sendMessage(
      from.id,
      "\u{1F6AB} <b>\u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u0645\u0633\u062F\u0648\u062F \u0634\u062F \u0648 \u062F\u06CC\u06AF\u0631 \u0647\u06CC\u0686\u200C\u06AF\u0627\u0647 \u062F\u0631 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0628\u0647 \u0634\u0645\u0627 \u067E\u06CC\u0634\u0646\u0647\u0627\u062F \u0648 \u0645\u062A\u0635\u0644 \u0646\u062E\u0648\u0627\u0647\u062F \u0634\u062F.</b>",
      { reply_markup: randomChatEndedKeyboard() }
    );
    return;
  }
  if (data === "set:rate_limit") {
    await db.setSetting(`state:${userHash}`, "rate_limit:set");
    await tg.answerCallbackQuery(cb.id);
    await tg.sendMessage(
      from.id,
      "\u{1F6E1} <b>\u062A\u0646\u0638\u06CC\u0645 \u0633\u067E\u0631 \u0636\u062F \u0627\u0633\u067E\u0645 \u0634\u062E\u0635\u06CC:</b>\n\n\u0644\u0637\u0641\u0627\u064B \u062D\u062F\u0627\u06A9\u062B\u0631 \u062A\u0639\u062F\u0627\u062F \u067E\u06CC\u0627\u0645 \u0645\u062C\u0627\u0632 \u062F\u0631 \u0647\u0631 \u062F\u0642\u06CC\u0642\u0647 \u0631\u0627 \u0628\u0647 \u0635\u0648\u0631\u062A \u06CC\u06A9 \u0639\u062F\u062F \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F (\u0645\u062B\u0644\u0627\u064B \u06F3\u060C \u06F5 \u06CC\u0627 \u06F1\u06F0 - \u0647\u0645 \u0627\u0646\u06AF\u0644\u06CC\u0633\u06CC \u0648 \u0647\u0645 \u0641\u0627\u0631\u0633\u06CC \u067E\u0630\u06CC\u0631\u0641\u062A\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F).\n\u0628\u0631\u0627\u06CC \u062E\u0627\u0645\u0648\u0634 \u06A9\u0631\u062F\u0646 \u0648 \u062F\u0631\u06CC\u0627\u0641\u062A \u0646\u0627\u0645\u062D\u062F\u0648\u062F\u060C \u0639\u062F\u062F \u06F0 \u0631\u0627 \u0628\u0641\u0631\u0633\u062A\u06CC\u062F."
    );
    return;
  }
  if (data === "menu:forward_buffer") {
    await tg.answerCallbackQuery(cb.id);
    const currentDelay = await db.getBurstDelaySetting(userHash);
    const txt = `\u{1F4E6} <b>\u062A\u0646\u0638\u06CC\u0645 \u0635\u0641 \u0636\u062F \u0628\u0647\u200C\u0647\u0645\u200C\u0631\u06CC\u062E\u062A\u06AF\u06CC \u067E\u06CC\u0627\u0645\u200C\u0647\u0627\u06CC \u0641\u0648\u0631\u0648\u0627\u0631\u062F\u06CC:</b>

\u0647\u0646\u06AF\u0627\u0645\u06CC \u06A9\u0647 \u0686\u0646\u062F \u067E\u06CC\u0627\u0645 \u0631\u0627 \u0628\u0627 \u0647\u0645 \u0627\u0632 \u06A9\u0627\u0646\u0627\u0644\u200C\u0647\u0627 \u06CC\u0627 \u0686\u062A\u200C\u0647\u0627\u06CC \u062F\u06CC\u06AF\u0631 \u0641\u0648\u0631\u0648\u0627\u0631\u062F \u0645\u06CC\u200C\u06A9\u0646\u06CC\u062F\u060C \u062A\u0644\u06AF\u0631\u0627\u0645 \u0645\u0645\u06A9\u0646 \u0627\u0633\u062A \u0622\u0646\u200C\u0647\u0627 \u0631\u0627 \u0628\u0627 \u062A\u0627\u062E\u06CC\u0631\u0647\u0627\u06CC \u0645\u062A\u063A\u06CC\u0631 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u062F.

\u2022 <b>\u26A1\uFE0F \u0627\u0631\u0633\u0627\u0644 \u0641\u0648\u0631\u06CC (\u062E\u0627\u0645\u0648\u0634):</b> \u067E\u06CC\u0627\u0645\u200C\u0647\u0627 \u0628\u062F\u0648\u0646 \u0647\u06CC\u0686 \u0645\u0639\u0637\u0644\u06CC \u0648 \u0641\u0648\u0631\u0627\u064B \u0627\u0631\u0633\u0627\u0644 \u0645\u06CC\u200C\u0634\u0648\u0646\u062F (\u067E\u06CC\u0634\u200C\u0641\u0631\u0636).
\u2022 <b>\u23F1 \u062A\u0627\u062E\u06CC\u0631 \u0647\u0648\u0634\u0645\u0646\u062F (\u06F3\u060C \u06F5 \u06CC\u0627 \u06F7 \u062B\u0627\u0646\u06CC\u0647):</b> \u0631\u0628\u0627\u062A \u0628\u0631\u0627\u06CC \u0627\u0631\u0633\u0627\u0644 \u062F\u0633\u062A\u0647\u200C\u062C\u0645\u0639\u06CC \u0686\u0646\u062F \u062B\u0627\u0646\u06CC\u0647 \u062A\u0627\u0645\u0644 \u0645\u06CC\u200C\u06A9\u0646\u062F \u062A\u0627 \u062A\u0645\u0627\u0645 \u067E\u06CC\u0627\u0645\u200C\u0647\u0627 \u062C\u0645\u0639 \u0634\u062F\u0647 \u0648 \u062F\u0642\u06CC\u0642\u0627\u064B \u0628\u0647 \u062A\u0631\u062A\u06CC\u0628 \u0627\u0631\u0633\u0627\u0644 \u062A\u062D\u0648\u06CC\u0644 \u06AF\u06CC\u0631\u0646\u062F\u0647 \u0634\u0648\u0646\u062F.

\u0648\u0636\u0639\u06CC\u062A \u0641\u0639\u0644\u06CC: <b>${currentDelay === 0 ? "\u062E\u0627\u0645\u0648\u0634 (\u0627\u0631\u0633\u0627\u0644 \u0641\u0648\u0631\u06CC \u26A1\uFE0F)" : `${currentDelay} \u062B\u0627\u0646\u06CC\u0647`}</b>`;
    await tg.editMessageText(from.id, msgId, txt, {
      reply_markup: forwardBufferSettingsKeyboard(currentDelay)
    });
    return;
  }
  if (data.startsWith("set:fwd_delay:")) {
    const valStr = data.replace("set:fwd_delay:", "");
    if (valStr === "custom") {
      await db.setSetting(`state:${userHash}`, "fwd_delay:custom:set");
      await tg.answerCallbackQuery(cb.id);
      await tg.sendMessage(
        from.id,
        `\u270F\uFE0F \u0644\u0637\u0641\u0627\u064B \u062A\u0639\u062F\u0627\u062F \u062B\u0627\u0646\u06CC\u0647 \u062A\u0627\u062E\u06CC\u0631 \u0645\u0648\u0631\u062F \u0646\u0638\u0631 \u0631\u0627 \u0628\u06CC\u0646 <b>\u06F1 \u062A\u0627 \u06F1\u06F0</b> \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F (\u0647\u0645 \u0627\u0639\u062F\u0627\u062F \u0627\u0646\u06AF\u0644\u06CC\u0633\u06CC \u0648 \u0647\u0645 \u0641\u0627\u0631\u0633\u06CC \u067E\u0630\u06CC\u0631\u0641\u062A\u0647 \u0645\u06CC\u200C\u0634\u0648\u0646\u062F):

\u{1F4A1} <i>(\u0628\u0631\u0627\u06CC \u0627\u0646\u0635\u0631\u0627\u0641 \u062F\u0633\u062A\u0648\u0631 /cancel \u0631\u0627 \u0628\u0641\u0631\u0633\u062A\u06CC\u062F)</i>`
      );
      return;
    }
    const sec = parseInt(valStr, 10);
    const validSec = isNaN(sec) || sec < 0 ? 0 : sec;
    await db.setBurstDelaySetting(userHash, validSec);
    await tg.answerCallbackQuery(
      cb.id,
      validSec === 0 ? "\u26A1\uFE0F \u062A\u0627\u062E\u06CC\u0631 \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u0634\u062F (\u0627\u0631\u0633\u0627\u0644 \u0641\u0648\u0631\u06CC)." : `\u2705 \u062A\u0627\u062E\u06CC\u0631 \u0631\u0648\u06CC ${validSec} \u062B\u0627\u0646\u06CC\u0647 \u062A\u0646\u0638\u06CC\u0645 \u0634\u062F.`
    );
    const txt = `\u{1F4E6} <b>\u062A\u0646\u0638\u06CC\u0645 \u0635\u0641 \u0636\u062F \u0628\u0647\u200C\u0647\u0645\u200C\u0631\u06CC\u062E\u062A\u06AF\u06CC \u067E\u06CC\u0627\u0645\u200C\u0647\u0627\u06CC \u0641\u0648\u0631\u0648\u0627\u0631\u062F\u06CC:</b>

\u0647\u0646\u06AF\u0627\u0645\u06CC \u06A9\u0647 \u0686\u0646\u062F \u067E\u06CC\u0627\u0645 \u0631\u0627 \u0628\u0627 \u0647\u0645 \u0627\u0632 \u06A9\u0627\u0646\u0627\u0644\u200C\u0647\u0627 \u06CC\u0627 \u0686\u062A\u200C\u0647\u0627\u06CC \u062F\u06CC\u06AF\u0631 \u0641\u0648\u0631\u0648\u0627\u0631\u062F \u0645\u06CC\u200C\u06A9\u0646\u06CC\u062F\u060C \u062A\u0644\u06AF\u0631\u0627\u0645 \u0645\u0645\u06A9\u0646 \u0627\u0633\u062A \u0622\u0646\u200C\u0647\u0627 \u0631\u0627 \u0628\u0627 \u062A\u0627\u062E\u06CC\u0631\u0647\u0627\u06CC \u0645\u062A\u063A\u06CC\u0631 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u062F.

\u2022 <b>\u26A1\uFE0F \u0627\u0631\u0633\u0627\u0644 \u0641\u0648\u0631\u06CC (\u062E\u0627\u0645\u0648\u0634):</b> \u067E\u06CC\u0627\u0645\u200C\u0647\u0627 \u0628\u062F\u0648\u0646 \u0647\u06CC\u0686 \u0645\u0639\u0637\u0644\u06CC \u0648 \u0641\u0648\u0631\u0627\u064B \u0627\u0631\u0633\u0627\u0644 \u0645\u06CC\u200C\u0634\u0648\u0646\u062F (\u067E\u06CC\u0634\u200C\u0641\u0631\u0636).
\u2022 <b>\u23F1 \u062A\u0627\u062E\u06CC\u0631 \u0647\u0648\u0634\u0645\u0646\u062F (\u06F3\u060C \u06F5 \u06CC\u0627 \u06F7 \u062B\u0627\u0646\u06CC\u0647):</b> \u0631\u0628\u0627\u062A \u0628\u0631\u0627\u06CC \u0627\u0631\u0633\u0627\u0644 \u062F\u0633\u062A\u0647\u200C\u062C\u0645\u0639\u06CC \u0686\u0646\u062F \u062B\u0627\u0646\u06CC\u0647 \u062A\u0627\u0645\u0644 \u0645\u06CC\u200C\u06A9\u0646\u062F \u062A\u0627 \u062A\u0645\u0627\u0645 \u067E\u06CC\u0627\u0645\u200C\u0647\u0627 \u062C\u0645\u0639 \u0634\u062F\u0647 \u0648 \u062F\u0642\u06CC\u0642\u0627\u064B \u0628\u0647 \u062A\u0631\u062A\u06CC\u0628 \u0627\u0631\u0633\u0627\u0644 \u062A\u062D\u0648\u06CC\u0644 \u06AF\u06CC\u0631\u0646\u062F\u0647 \u0634\u0648\u0646\u062F.

\u0648\u0636\u0639\u06CC\u062A \u0641\u0639\u0644\u06CC: <b>${validSec === 0 ? "\u062E\u0627\u0645\u0648\u0634 (\u0627\u0631\u0633\u0627\u0644 \u0641\u0648\u0631\u06CC \u26A1\uFE0F)" : `${validSec} \u062B\u0627\u0646\u06CC\u0647`}</b>`;
    await tg.editMessageText(from.id, msgId, txt, {
      reply_markup: forwardBufferSettingsKeyboard(validSec)
    });
    return;
  }
  if (data === "set:msg_format") {
    await tg.answerCallbackQuery(cb.id);
    const headerSettings = await db.getMessageHeaderSettings(userHash);
    await tg.editMessageText(
      from.id,
      msgId,
      "\u{1F4CB} <b>\u0634\u062E\u0635\u06CC\u200C\u0633\u0627\u0632\u06CC \u0633\u0631\u0628\u0631\u06AF \u067E\u06CC\u0627\u0645\u200C\u0647\u0627\u06CC \u062F\u0631\u06CC\u0627\u0641\u062A\u06CC:</b>\n\n\u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u06CC\u062F \u0645\u0634\u062E\u0635 \u06A9\u0646\u06CC\u062F \u062F\u0631 \u0628\u0627\u0644\u0627\u06CC \u0647\u0631 \u067E\u06CC\u0627\u0645 \u0686\u0647 \u0645\u0648\u0627\u0631\u062F\u06CC \u0646\u0645\u0627\u06CC\u0634 \u062F\u0627\u062F\u0647 \u0634\u0648\u0646\u062F:\n\n\u2022 <b>\u0646\u0627\u0645 \u0627\u0646\u062A\u062E\u0627\u0628\u06CC:</b> \u0646\u0627\u0645\u06CC \u06A9\u0647 \u0628\u0627 \u062F\u0633\u062A\u0648\u0631 /alias \u0628\u0647 \u0645\u062E\u0627\u0637\u0628 \u0627\u062E\u062A\u0635\u0627\u0635 \u062F\u0627\u062F\u0647\u200C\u0627\u06CC\u062F.\n\u2022 <b>\u0644\u0642\u0628 \u0641\u0631\u0633\u062A\u0646\u062F\u0647:</b> \u0644\u0642\u0628\u06CC \u06A9\u0647 \u062E\u0648\u062F \u0641\u0631\u0633\u062A\u0646\u062F\u0647 \u0628\u0631\u0627\u06CC \u067E\u0631\u0648\u0641\u0627\u06CC\u0644 \u062E\u0648\u062F \u0627\u0646\u062A\u062E\u0627\u0628 \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A.\n\u2022 <b>\u062A\u0627\u0631\u06CC\u062E \u0634\u0645\u0633\u06CC:</b> \u0646\u0645\u0627\u06CC\u0634 \u062A\u0627\u0631\u06CC\u062E \u0647\u062C\u0631\u06CC \u0634\u0645\u0633\u06CC \u0648 \u0633\u0627\u0639\u062A \u062F\u0642\u06CC\u0642 \u062F\u0631 \u0628\u0627\u0644\u0627\u06CC \u067E\u06CC\u0627\u0645.\n\n\u{1F4A1} <i>\u0646\u06A9\u062A\u0647: \u06CC\u0627\u062F\u062F\u0627\u0634\u062A\u200C\u0647\u0627\u06CC \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u0645\u0633\u062A\u0642\u06CC\u0645\u0627\u064B \u0627\u0632 \u0637\u0631\u06CC\u0642 \u062F\u06A9\u0645\u0647 \u0634\u06CC\u0634\u0647\u200C\u0627\u06CC \u0632\u06CC\u0631 \u067E\u06CC\u0627\u0645\u200C\u0647\u0627 \u0648 \u062F\u0631 \u067E\u0646\u062C\u0631\u0647 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u0646\u0645\u0627\u06CC\u0634 \u062F\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u0646\u062F.</i>",
      {
        reply_markup: messageHeaderSettingsKeyboard(headerSettings)
      }
    );
    return;
  }
  if (data.startsWith("toggle_hdr:")) {
    const key = data.replace("toggle_hdr:", "");
    const current = await db.getMessageHeaderSettings(userHash);
    let nextVal = true;
    if (key === "alias")
      nextVal = !current.show_alias;
    else if (key === "nick")
      nextVal = !current.show_nickname;
    else if (key === "note")
      nextVal = !current.show_note;
    else if (key === "date")
      nextVal = !current.show_date;
    await db.setMessageHeaderSetting(userHash, key, nextVal);
    await tg.answerCallbackQuery(cb.id, "\u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u0633\u0631\u0628\u0631\u06AF \u062A\u063A\u06CC\u06CC\u0631 \u06A9\u0631\u062F.");
    const updated = await db.getMessageHeaderSettings(userHash);
    await tg.editMessageReplyMarkup(from.id, msgId, messageHeaderSettingsKeyboard(updated));
    return;
  }
  if (data === "group:guide") {
    await tg.answerCallbackQuery(cb.id);
    const guideTxt = `\u{1F465} <b>\u0631\u0627\u0647\u0646\u0645\u0627\u06CC \u06AF\u0627\u0645\u200C\u0628\u0647\u200C\u06AF\u0627\u0645 \u0627\u062A\u0635\u0627\u0644 \u0631\u0628\u0627\u062A \u0628\u0647 \u0633\u0648\u067E\u0631\u06AF\u0631\u0648\u0647 \u062A\u0627\u067E\u06CC\u06A9\u200C\u062F\u0627\u0631:</b>

\u06F1. \u06CC\u06A9 \u0633\u0648\u067E\u0631\u06AF\u0631\u0648\u0647 \u062F\u0631 \u062A\u0644\u06AF\u0631\u0627\u0645 \u0628\u0633\u0627\u0632\u06CC\u062F (\u06CC\u0627 \u0648\u0627\u0631\u062F \u06AF\u0631\u0648\u0647 \u0641\u0639\u0644\u06CC \u062E\u0648\u062F \u0634\u0648\u06CC\u062F).
\u06F2. \u062F\u0631 \u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u06AF\u0631\u0648\u0647\u060C \u06AF\u0632\u06CC\u0646\u0647 <b>Topics (\u062A\u0627\u067E\u06CC\u06A9\u200C\u0647\u0627 / \u0627\u0646\u062C\u0645\u0646\u200C\u0647\u0627)</b> \u0631\u0627 \u0641\u0639\u0627\u0644 \u06A9\u0646\u06CC\u062F.
\u06F3. \u0628\u0627 \u062F\u06A9\u0645\u0647 \u0632\u06CC\u0631 \u06CC\u0627 \u0628\u0627 \u0622\u06CC\u062F\u06CC <code>@${env.BOT_USERNAME}</code>\u060C \u0631\u0628\u0627\u062A \u0631\u0627 \u0628\u0647 \u06AF\u0631\u0648\u0647 \u0627\u0636\u0627\u0641\u0647 \u06A9\u0646\u06CC\u062F.
\u06F4. \u0631\u0628\u0627\u062A \u0631\u0627 <b>\u0627\u062F\u0645\u06CC\u0646 (\u0645\u062F\u06CC\u0631)</b> \u06AF\u0631\u0648\u0647 \u06A9\u0646\u06CC\u062F \u0648 \u062F\u0633\u062A\u0631\u0633\u06CC\u200C\u0647\u0627\u06CC <b>Manage Topics (\u0645\u062F\u06CC\u0631\u06CC\u062A \u062A\u0627\u067E\u06CC\u06A9\u200C\u0647\u0627)</b> \u0648 <b>Delete Messages (\u062D\u0630\u0641 \u067E\u06CC\u0627\u0645\u200C\u0647\u0627)</b> \u0631\u0627 \u0628\u0647 \u0622\u0646 \u0628\u062F\u0647\u06CC\u062F.
\u06F5. \u0631\u0628\u0627\u062A \u0628\u0647 \u0635\u0648\u0631\u062A \u062E\u0648\u062F\u06A9\u0627\u0631 \u06AF\u0631\u0648\u0647 \u0631\u0627 \u0628\u0647 \u0644\u06CC\u0646\u06A9 \u0646\u0627\u0634\u0646\u0627\u0633 \u0634\u0645\u0627 \u0645\u062A\u0635\u0644 \u06A9\u0631\u062F\u0647 \u0648 \u067E\u06CC\u0627\u0645 \u062A\u0627\u06CC\u06CC\u062F \u0645\u06CC\u200C\u062F\u0647\u062F. (\u062F\u0631 \u0635\u0648\u0631\u062A \u0646\u06CC\u0627\u0632 \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u06CC\u062F \u062F\u0633\u062A\u0648\u0631 <code>/connect</code> \u0631\u0627 \u0646\u06CC\u0632 \u062F\u0631 \u06AF\u0631\u0648\u0647 \u0628\u0641\u0631\u0633\u062A\u06CC\u062F).

\u{1F4CC} <b>\u0627\u0645\u06A9\u0627\u0646\u0627\u062A \u0648\u06CC\u0698\u0647 \u062F\u0627\u062E\u0644 \u062A\u0627\u067E\u06CC\u06A9\u200C\u0647\u0627:</b>
\u2022 \u0628\u0631\u0627\u06CC \u0647\u0631 \u0641\u0631\u062F \u0646\u0627\u0634\u0646\u0627\u0633\u060C \u06CC\u06A9 \u062A\u0627\u067E\u06CC\u06A9 \u0645\u0633\u062A\u0642\u0644 \u0628\u0627\u0632 \u0645\u06CC\u200C\u0634\u0648\u062F.
\u2022 \u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC \u062F\u0627\u062E\u0644 \u062A\u0627\u067E\u06CC\u06A9 \u0628\u0641\u0631\u0633\u062A\u06CC\u062F\u060C \u0645\u0633\u062A\u0642\u06CC\u0645\u0627\u064B \u0648 \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0631\u0627\u06CC \u0647\u0645\u0627\u0646 \u0641\u0631\u062F \u0627\u0631\u0633\u0627\u0644 \u0645\u06CC\u200C\u0634\u0648\u062F.
\u2022 <code>/info</code> : \u0645\u0634\u062E\u0635\u0627\u062A\u060C \u0644\u0642\u0628\u060C \u0646\u0627\u0645 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u0648 \u0648\u0636\u0639\u06CC\u062A \u0628\u0644\u0627\u06A9 \u0645\u062E\u0627\u0637\u0628
\u2022 <code>/alias &lt;\u0646\u0627\u0645&gt;</code> : \u0646\u0627\u0645\u200C\u06AF\u0630\u0627\u0631\u06CC \u062E\u0635\u0648\u0635\u06CC \u0645\u062E\u0627\u0637\u0628 \u0648 \u062A\u063A\u06CC\u06CC\u0631 \u0639\u0646\u0648\u0627\u0646 \u062A\u0627\u067E\u06CC\u06A9
\u2022 <code>/note &lt;\u0645\u062A\u0646&gt;</code> : \u062B\u0628\u062A \u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0634\u062E\u0635\u06CC \u0628\u0631\u0627\u06CC \u0645\u062E\u0627\u0637\u0628 \u0627\u06CC\u0646 \u062A\u0627\u067E\u06CC\u06A9
\u2022 <code>/block</code> \u0648 <code>/unblock</code> : \u0645\u0633\u062F\u0648\u062F \u06CC\u0627 \u0631\u0641\u0639 \u0645\u0633\u062F\u0648\u062F\u06CC \u0645\u062E\u0627\u0637\u0628
\u2022 <code>/settings</code> \u0648 <code>/contacts</code> : \u062F\u0633\u062A\u0631\u0633\u06CC \u0628\u0647 \u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u0648 \u0645\u062E\u0627\u0637\u0628\u06CC\u0646`;
    await tg.sendMessage(from.id, guideTxt, {
      reply_markup: {
        inline_keyboard: [
          [{ text: "\u2795 \u0627\u0641\u0632\u0648\u062F\u0646 \u0648 \u0627\u062A\u0635\u0627\u0644 \u0631\u0628\u0627\u062A \u0628\u0647 \u06AF\u0631\u0648\u0647", url: `https://t.me/${env.BOT_USERNAME}?startgroup=connect` }],
          [{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u062A\u0646\u0638\u06CC\u0645\u0627\u062A", callback_data: "menu:settings" }]
        ]
      }
    });
    return;
  }
  if (data === "set:topic_style") {
    await tg.answerCallbackQuery(cb.id);
    const currentStyle = await db.getTopicTitleStyle(userHash);
    await tg.editMessageText(from.id, msgId, "\u{1F3F7} <b>\u062A\u0646\u0638\u06CC\u0645 \u0641\u0631\u0645\u062A \u0639\u0646\u0648\u0627\u0646 \u062A\u0627\u067E\u06CC\u06A9\u200C\u0647\u0627 \u062F\u0631 \u06AF\u0631\u0648\u0647:</b>\n\n\u0646\u062D\u0648\u0647 \u0646\u0645\u0627\u06CC\u0634 \u0639\u0646\u0648\u0627\u0646 \u062A\u0627\u067E\u06CC\u06A9 \u0628\u0631\u0627\u06CC \u0647\u0631 \u0645\u062E\u0627\u0637\u0628 \u0631\u0627 \u0627\u0646\u062A\u062E\u0627\u0628 \u06A9\u0646\u06CC\u062F:\n(\u062F\u0631 \u0635\u0648\u0631\u062A\u06CC \u06A9\u0647 \u0628\u0631\u0627\u06CC \u0634\u062E\u0635\u06CC \u0646\u0627\u0645 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u062A\u0639\u06CC\u06CC\u0646 \u0646\u06A9\u0631\u062F\u0647 \u0628\u0627\u0634\u06CC\u062F\u060C \u062A\u062D\u062A \u0647\u06CC\u0686 \u0634\u0631\u0627\u06CC\u0637\u06CC \u06A9\u0644\u0645\u0647 \xAB\u0646\u0627\u0634\u0646\u0627\u0633\xBB \u062F\u0631\u062C \u0646\u0645\u06CC\u200C\u0634\u0648\u062F \u0648 \u0635\u0631\u0641\u0627\u064B \u0644\u0642\u0628 \u0627\u0648 \u0646\u0645\u0627\u06CC\u0634 \u062E\u0648\u0627\u0647\u062F \u06CC\u0627\u0641\u062A)", {
      reply_markup: topicStyleSettingsKeyboard(currentStyle)
    });
    return;
  }
  if (data.startsWith("topic_style:set:")) {
    const newStyle = data.replace("topic_style:set:", "");
    await db.setTopicTitleStyle(userHash, newStyle);
    await tg.answerCallbackQuery(cb.id, "\u0641\u0631\u0645\u062A \u0639\u0646\u0648\u0627\u0646 \u062A\u0627\u067E\u06CC\u06A9\u200C\u0647\u0627 \u0628\u0631\u0648\u0632\u0631\u0633\u0627\u0646\u06CC \u0634\u062F \u2705");
    await tg.editMessageText(from.id, msgId, "\u{1F3F7} <b>\u062A\u0646\u0638\u06CC\u0645 \u0641\u0631\u0645\u062A \u0639\u0646\u0648\u0627\u0646 \u062A\u0627\u067E\u06CC\u06A9\u200C\u0647\u0627 \u062F\u0631 \u06AF\u0631\u0648\u0647:</b>\n\n\u0646\u062D\u0648\u0647 \u0646\u0645\u0627\u06CC\u0634 \u0639\u0646\u0648\u0627\u0646 \u062A\u0627\u067E\u06CC\u06A9 \u0628\u0631\u0627\u06CC \u0647\u0631 \u0645\u062E\u0627\u0637\u0628 \u0631\u0627 \u0627\u0646\u062A\u062E\u0627\u0628 \u06A9\u0646\u06CC\u062F:\n(\u062F\u0631 \u0635\u0648\u0631\u062A\u06CC \u06A9\u0647 \u0628\u0631\u0627\u06CC \u0634\u062E\u0635\u06CC \u0646\u0627\u0645 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u062A\u0639\u06CC\u06CC\u0646 \u0646\u06A9\u0631\u062F\u0647 \u0628\u0627\u0634\u06CC\u062F\u060C \u062A\u062D\u062A \u0647\u06CC\u0686 \u0634\u0631\u0627\u06CC\u0637\u06CC \u06A9\u0644\u0645\u0647 \xAB\u0646\u0627\u0634\u0646\u0627\u0633\xBB \u062F\u0631\u062C \u0646\u0645\u06CC\u200C\u0634\u0648\u062F \u0648 \u0635\u0631\u0641\u0627\u064B \u0644\u0642\u0628 \u0627\u0648 \u0646\u0645\u0627\u06CC\u0634 \u062E\u0648\u0627\u0647\u062F \u06CC\u0627\u0641\u062A)", {
      reply_markup: topicStyleSettingsKeyboard(newStyle)
    });
    try {
      const topics = await db.getForumTopicsByRecipient(userHash, from.id);
      const customTpl = await db.getCustomTopicTemplate(userHash);
      for (const t of topics) {
        const sUser = await db.getUserByHash(t.sender_hash);
        if (!sUser)
          continue;
        const note = await db.getNote(userHash, t.sender_hash);
        const updatedTitle = formatTopicTitle(sUser.nickname, note?.admin_alias, newStyle, customTpl);
        await tg.editForumTopic(from.id, t.topic_id, updatedTitle).catch(() => {
        });
      }
    } catch (e) {
      console.warn("Failed to update private topics on style change:", e);
    }
    return;
  }
  if (data.startsWith("peek_one:")) {
    const targetChatId = cb.message?.chat?.id || from.id;
    const threadId = cb.message?.message_thread_id || void 0;
    const senderToken = data.replace("peek_one:", "");
    const claim = await db.claimNextPendingPeekByToken(userHash, senderToken);
    if (!claim) {
      await tg.answerCallbackQuery(cb.id, "\u067E\u06CC\u0627\u0645 \u062F\u06CC\u06AF\u0631\u06CC \u0648\u062C\u0648\u062F \u0646\u062F\u0627\u0631\u062F.", true);
      await tg.deleteMessage(targetChatId, msgId).catch(() => {
      });
      return;
    }
    const nextMsg = claim.row;
    await tg.answerCallbackQuery(cb.id, "\u067E\u06CC\u0627\u0645 \u0628\u0627\u0632 \u0634\u062F.");
    const noteRow = await db.getNote(userHash, nextMsg.sender_hash);
    const headerSettings = await db.getMessageHeaderSettings(userHash);
    const isBlockedSender = await db.isBlocked(userHash, nextMsg.sender_hash);
    let senderDisplayName = "";
    const sUser = await db.getUserByHash(nextMsg.sender_hash);
    if (sUser) {
      senderDisplayName = noteRow?.admin_alias ? `${noteRow.admin_alias} [${sUser.nickname}]` : sUser.nickname;
    }
    const msgHeader = buildMessageHeader(sUser?.nickname || "", noteRow?.admin_alias, headerSettings);
    const actionsKeyboard = messageActionsKeyboard(sUser ? `u${sUser.id}` : nextMsg.sender_token, nextMsg.message_id, {
      isBlocked: isBlockedSender,
      hasNote: !!noteRow?.note_text,
      hasAlias: !!noteRow?.admin_alias,
      senderDisplayName
    });
    const protectContent = sUser?.protect_content === 1;
    let copied;
    const filters = await db.getMediaFilters(userHash);
    const hasLink = /(https?:\/\/|t\.me\/|[a-zA-Z0-9-]+\.[a-zA-Z]{2,}\b)/i.test(nextMsg.text_content || "");
    try {
      if (nextMsg.text_content) {
        if (filters.allow_web_preview === 0 && hasLink) {
          const formattedText = msgHeader ? `${msgHeader}

${escapeHtml3(nextMsg.text_content)}` : escapeHtml3(nextMsg.text_content);
          copied = await tg.sendMessage(targetChatId, formattedText, {
            message_thread_id: threadId,
            reply_markup: actionsKeyboard,
            reply_to_message_id: nextMsg.reply_to_msg_id || void 0,
            disable_web_page_preview: true,
            protect_content: protectContent
          });
        } else if (msgHeader) {
          copied = await tg.sendMessage(targetChatId, `${msgHeader}

${escapeHtml3(nextMsg.text_content)}`, {
            message_thread_id: threadId,
            reply_markup: actionsKeyboard,
            reply_to_message_id: nextMsg.reply_to_msg_id || void 0,
            protect_content: protectContent
          });
        } else {
          try {
            copied = await tg.copyMessage(targetChatId, nextMsg.sender_tg_id, nextMsg.message_id, {
              message_thread_id: threadId,
              reply_markup: actionsKeyboard,
              reply_to_message_id: nextMsg.reply_to_msg_id || void 0,
              protect_content: protectContent
            });
          } catch {
            copied = await tg.copyMessage(targetChatId, nextMsg.sender_tg_id, nextMsg.message_id, {
              message_thread_id: threadId,
              reply_markup: actionsKeyboard,
              protect_content: protectContent
            });
          }
        }
      } else {
        const customCaption = msgHeader ? nextMsg.caption_content ? `${msgHeader}

${escapeHtml3(nextMsg.caption_content)}` : msgHeader : nextMsg.caption_content || void 0;
        try {
          copied = await tg.copyMessage(targetChatId, nextMsg.sender_tg_id, nextMsg.message_id, {
            message_thread_id: threadId,
            reply_markup: actionsKeyboard,
            reply_to_message_id: nextMsg.reply_to_msg_id || void 0,
            caption: customCaption,
            protect_content: protectContent
          });
        } catch {
          copied = await tg.copyMessage(targetChatId, nextMsg.sender_tg_id, nextMsg.message_id, {
            message_thread_id: threadId,
            reply_markup: actionsKeyboard,
            caption: customCaption,
            protect_content: protectContent
          });
        }
      }
      await db.completePendingPeek(nextMsg.id, claim.claimToken);
      await db.saveMessageMapping(nextMsg.sender_hash, nextMsg.message_id, userHash, copied.message_id);
      await db.saveMessageMappingV2(nextMsg.sender_tg_id, nextMsg.message_id, targetChatId, copied.message_id, "direct");
    } catch (deliverErr) {
      console.error("Failed to deliver peek message, releasing claim:", deliverErr);
      await db.releasePendingPeekClaim(nextMsg.id, claim.claimToken);
      await tg.answerCallbackQuery(cb.id, "\u274C \u062E\u0637\u0627 \u062F\u0631 \u0628\u0627\u0632 \u06A9\u0631\u062F\u0646 \u067E\u06CC\u0627\u0645. \u0644\u0637\u0641\u0627\u064B \u0645\u062C\u062F\u062F\u0627\u064B \u0627\u0645\u062A\u062D\u0627\u0646 \u06A9\u0646\u06CC\u062F.", true);
      return;
    }
    let receiptThreadId = void 0;
    if (nextMsg.sender_tg_id < 0) {
      receiptThreadId = await db.getForumTopic(nextMsg.sender_hash, userHash, nextMsg.sender_tg_id) || void 0;
    }
    await tg.sendMessage(nextMsg.sender_tg_id, "\u2705 \u067E\u06CC\u0627\u0645 \u0634\u0645\u0627 \u062A\u0648\u0633\u0637 \u06AF\u06CC\u0631\u0646\u062F\u0647 \u062E\u0648\u0627\u0646\u062F\u0647 \u0634\u062F.", {
      reply_to_message_id: nextMsg.message_id,
      message_thread_id: receiptThreadId
    }).catch(() => {
    });
    const remaining = await db.getPendingPeeksByToken(userHash, senderToken);
    if (remaining.length > 0) {
      const count = remaining.length;
      await tg.editMessageText(
        targetChatId,
        msgId,
        `\u{1F4E9} <b>\u0634\u0645\u0627 \u0647\u0646\u0648\u0632 ${count} \u067E\u06CC\u0627\u0645 \u062E\u0648\u0627\u0646\u062F\u0647\u200C\u0646\u0634\u062F\u0647 \u062F\u06CC\u06AF\u0631 \u0627\u0632 \u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u062F\u0627\u0631\u06CC\u062F:</b>`,
        { reply_markup: peekActionsKeyboard(senderToken, count) }
      ).catch(() => {
      });
    } else {
      await tg.deleteMessage(targetChatId, msgId).catch(() => {
      });
    }
    return;
  }
  if (data.startsWith("peek_all:")) {
    const targetChatId = cb.message?.chat?.id || from.id;
    const threadId = cb.message?.message_thread_id || void 0;
    const senderToken = data.replace("peek_all:", "");
    const claimedPeeks = await db.claimAllPendingPeeksByToken(userHash, senderToken);
    if (claimedPeeks.length === 0) {
      await tg.answerCallbackQuery(cb.id, "\u067E\u06CC\u0627\u0645\u06CC \u0648\u062C\u0648\u062F \u0646\u062F\u0627\u0631\u062F.", true);
      await tg.deleteMessage(targetChatId, msgId).catch(() => {
      });
      return;
    }
    await tg.answerCallbackQuery(cb.id, `\u2705 \u062A\u0645\u0627\u0645 ${claimedPeeks.length} \u067E\u06CC\u0627\u0645 \u0628\u0627\u0632 \u0634\u062F\u0646\u062F.`, true);
    const headerSettings = await db.getMessageHeaderSettings(userHash);
    let noteSent = false;
    for (const claimItem of claimedPeeks) {
      const p = claimItem.row;
      const noteRow = await db.getNote(userHash, p.sender_hash);
      const isBlockedSender = await db.isBlocked(userHash, p.sender_hash);
      let senderDisplayName = "";
      const sUser = await db.getUserByHash(p.sender_hash);
      if (sUser) {
        senderDisplayName = noteRow?.admin_alias ? `${noteRow.admin_alias} [${sUser.nickname}]` : sUser.nickname;
      }
      const msgHeader = buildMessageHeader(sUser?.nickname || "", noteRow?.admin_alias, headerSettings);
      const actionsKeyboard = messageActionsKeyboard(sUser ? `u${sUser.id}` : p.sender_token, p.message_id, {
        isBlocked: isBlockedSender,
        hasNote: !!noteRow?.note_text,
        hasAlias: !!noteRow?.admin_alias,
        senderDisplayName
      });
      let copied;
      const filters = await db.getMediaFilters(userHash);
      const hasLink = /(https?:\/\/|t\.me\/|[a-zA-Z0-9-]+\.[a-zA-Z]{2,}\b)/i.test(p.text_content || "");
      const protectContent = sUser?.protect_content === 1;
      try {
        if (p.text_content) {
          if (filters.allow_web_preview === 0 && hasLink) {
            const formattedText = msgHeader ? `${msgHeader}

${escapeHtml3(p.text_content)}` : escapeHtml3(p.text_content);
            copied = await tg.sendMessage(targetChatId, formattedText, {
              message_thread_id: threadId,
              reply_markup: actionsKeyboard,
              reply_to_message_id: p.reply_to_msg_id || void 0,
              disable_web_page_preview: true,
              protect_content: protectContent
            });
          } else if (msgHeader) {
            copied = await tg.sendMessage(targetChatId, `${msgHeader}

${escapeHtml3(p.text_content)}`, {
              message_thread_id: threadId,
              reply_markup: actionsKeyboard,
              reply_to_message_id: p.reply_to_msg_id || void 0,
              protect_content: protectContent
            });
          } else {
            try {
              copied = await tg.copyMessage(targetChatId, p.sender_tg_id, p.message_id, {
                message_thread_id: threadId,
                reply_markup: actionsKeyboard,
                reply_to_message_id: p.reply_to_msg_id || void 0,
                protect_content: protectContent
              });
            } catch {
              copied = await tg.copyMessage(targetChatId, p.sender_tg_id, p.message_id, {
                message_thread_id: threadId,
                reply_markup: actionsKeyboard,
                protect_content: protectContent
              });
            }
          }
        } else {
          const customCaption = msgHeader ? p.caption_content ? `${msgHeader}

${escapeHtml3(p.caption_content)}` : msgHeader : p.caption_content || void 0;
          try {
            copied = await tg.copyMessage(targetChatId, p.sender_tg_id, p.message_id, {
              message_thread_id: threadId,
              reply_markup: actionsKeyboard,
              reply_to_message_id: p.reply_to_msg_id || void 0,
              caption: customCaption,
              protect_content: protectContent
            });
          } catch {
            copied = await tg.copyMessage(targetChatId, p.sender_tg_id, p.message_id, {
              message_thread_id: threadId,
              reply_markup: actionsKeyboard,
              caption: customCaption,
              protect_content: protectContent
            });
          }
        }
        await db.completePendingPeek(p.id, claimItem.claimToken);
        await db.saveMessageMapping(p.sender_hash, p.message_id, userHash, copied.message_id);
        await db.saveMessageMappingV2(p.sender_tg_id, p.message_id, targetChatId, copied.message_id, "direct");
        let receiptThreadId = void 0;
        if (p.sender_tg_id < 0) {
          receiptThreadId = await db.getForumTopic(p.sender_hash, userHash, p.sender_tg_id) || void 0;
        }
        await tg.sendMessage(p.sender_tg_id, "\u2705 \u067E\u06CC\u0627\u0645 \u0634\u0645\u0627 \u062A\u0648\u0633\u0637 \u06AF\u06CC\u0631\u0646\u062F\u0647 \u062E\u0648\u0627\u0646\u062F\u0647 \u0634\u062F.", {
          reply_to_message_id: p.message_id,
          message_thread_id: receiptThreadId
        }).catch(() => {
        });
      } catch (peekErr) {
        console.error("Failed to deliver peek in batch, releasing claim:", peekErr);
        await db.releasePendingPeekClaim(p.id, claimItem.claimToken);
      }
    }
    await tg.deleteMessage(targetChatId, msgId).catch(() => {
    });
    return;
  }
  if (data.startsWith("reply:")) {
    const [, targetRef, replyMidStr] = data.split(":");
    const targetUser = await db.resolveTargetUser(targetRef);
    if (!targetUser) {
      await tg.answerCallbackQuery(cb.id, "\u274C \u0645\u062E\u0627\u0637\u0628 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F \u06CC\u0627 \u062A\u063A\u06CC\u06CC\u0631 \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A.", true);
      return;
    }
    if (targetUser.is_bot_blocked === 1) {
      await tg.answerCallbackQuery(cb.id, "\u274C \u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u0631\u0628\u0627\u062A \u0631\u0627 \u0645\u062A\u0648\u0642\u0641 \u06CC\u0627 \u0645\u0633\u062F\u0648\u062F \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A.", true);
      return;
    }
    await db.setSetting(`state:${userHash}`, `target:${targetUser.user_id_hash}`);
    await db.setSetting(`last_target:${userHash}`, targetUser.user_id_hash);
    await tg.answerCallbackQuery(cb.id);
    await tg.sendMessage(
      from.id,
      `\u270D\uFE0F \u062F\u0631 \u062D\u0627\u0644 \u06AF\u0641\u062A\u06AF\u0648 \u0628\u0627 <b>${escapeHtml3(targetUser.nickname)}</b> \u0647\u0633\u062A\u06CC\u062F. \u067E\u06CC\u0627\u0645 \u062E\u0648\u062F \u0631\u0627 \u0628\u0646\u0648\u06CC\u0633\u06CC\u062F:`,
      {
        reply_markup: cancelChatKeyboard(targetUser.nickname),
        reply_to_message_id: parseInt(replyMidStr, 10)
      }
    );
    return;
  }
  if (data.startsWith("contact_add:")) {
    const targetToken = data.replace("contact_add:", "");
    const targetUser = await db.resolveTargetUser(targetToken);
    if (!targetUser) {
      await tg.answerCallbackQuery(cb.id, "\u274C \u0645\u062E\u0627\u0637\u0628 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F.", true);
      return;
    }
    await db.addContactManual(userHash, targetUser.user_id_hash);
    await tg.answerCallbackQuery(cb.id, `\u2705 \xAB${targetUser.nickname}\xBB \u0628\u0647 \u0645\u062E\u0627\u0637\u0628\u06CC\u0646 \u0634\u0645\u0627 \u0627\u0636\u0627\u0641\u0647 \u0634\u062F.`, true);
    return;
  }
  if (data.startsWith("block:")) {
    const targetRef = data.replace("block:", "");
    const targetUser = await db.resolveTargetUser(targetRef);
    if (!targetUser)
      return;
    await db.addBlock(userHash, targetUser.user_id_hash);
    await tg.answerCallbackQuery(cb.id, "\u{1F6AB} \u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u0645\u0633\u062F\u0648\u062F \u0634\u062F.", true);
    const newKb = messageActionsKeyboard(targetRef, msgId, { isBlocked: true });
    await tg.editMessageReplyMarkup(cb.message?.chat?.id || from.id, msgId, newKb).catch(() => {
    });
    return;
  }
  if (data.startsWith("unblock:")) {
    const targetRef = data.replace("unblock:", "");
    const targetUser = await db.resolveTargetUser(targetRef);
    if (!targetUser)
      return;
    await db.removeBlock(userHash, targetUser.user_id_hash);
    await tg.answerCallbackQuery(cb.id, "\u{1F513} \u0645\u062E\u0627\u0637\u0628 \u0631\u0641\u0639 \u0645\u0633\u062F\u0648\u062F\u06CC \u0634\u062F.", true);
    const newKb = messageActionsKeyboard(targetRef, msgId, { isBlocked: false });
    await tg.editMessageReplyMarkup(cb.message?.chat?.id || from.id, msgId, newKb).catch(() => {
    });
    return;
  }
  if (data.startsWith("note_menu:") || data.startsWith("view_note:")) {
    const targetToken = data.startsWith("note_menu:") ? data.replace("note_menu:", "") : data.replace("view_note:", "");
    const targetUser = await db.resolveTargetUser(targetToken);
    if (!targetUser) {
      await tg.answerCallbackQuery(cb.id, "\u274C \u0645\u062E\u0627\u0637\u0628 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F.", true);
      return;
    }
    await tg.answerCallbackQuery(cb.id);
    const note = await db.getNote(userHash, targetUser.user_id_hash);
    const targetChatId = cb.message?.chat?.id || from.id;
    const sendOpts = {};
    if (cb.message?.message_thread_id) {
      sendOpts.message_thread_id = cb.message.message_thread_id;
    }
    if (note?.note_text && note.note_text.trim().length > 0) {
      const text = `\u{1F4CC} <b>\u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u0634\u0645\u0627 \u0628\u0631\u0627\u06CC \xAB${targetUser.nickname}\xBB:</b>

<blockquote>${escapeHtml3(note.note_text)}</blockquote>

\u{1F512} <i>\u0627\u06CC\u0646 \u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u06A9\u0627\u0645\u0644\u0627\u064B \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u0627\u0633\u062A \u0648 \u0641\u0642\u0637 \u0628\u0631\u0627\u06CC \u062E\u0648\u062F\u062A\u0627\u0646 \u0646\u0645\u0627\u06CC\u0634 \u062F\u0627\u062F\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F.</i>`;
      await tg.sendMessage(targetChatId, text, {
        ...sendOpts,
        reply_markup: noteDetailsKeyboard(targetToken)
      });
    } else {
      const text = `\u{1F4CC} <b>\u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u0628\u0631\u0627\u06CC \xAB${targetUser.nickname}\xBB:</b>

\u0634\u0645\u0627 \u0647\u0646\u0648\u0632 \u0647\u06CC\u0686 \u06CC\u0627\u062F\u062F\u0627\u0634\u062A\u06CC \u0628\u0631\u0627\u06CC \u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u062B\u0628\u062A \u0646\u06A9\u0631\u062F\u0647\u200C\u0627\u06CC\u062F.
\u0628\u0627 \u062B\u0628\u062A \u06CC\u0627\u062F\u062F\u0627\u0634\u062A\u060C \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u06CC\u062F \u0627\u0637\u0644\u0627\u0639\u0627\u062A \u0648 \u0646\u06A9\u0627\u062A \u0645\u0647\u0645 \u062F\u0631\u0628\u0627\u0631\u0647 \u0627\u06CC\u0646 \u0634\u062E\u0635 \u0631\u0627 \u0628\u0631\u0627\u06CC \u062E\u0648\u062F\u062A\u0627\u0646 \u0630\u062E\u06CC\u0631\u0647 \u06A9\u0646\u06CC\u062F.`;
      await tg.sendMessage(targetChatId, text, {
        ...sendOpts,
        reply_markup: noteEmptyKeyboard(targetToken)
      });
    }
    return;
  }
  if (data.startsWith("note_add:") || data.startsWith("note_edit:")) {
    const targetToken = data.startsWith("note_add:") ? data.replace("note_add:", "") : data.replace("note_edit:", "");
    const targetUser = await db.resolveTargetUser(targetToken);
    if (!targetUser) {
      await tg.answerCallbackQuery(cb.id, "\u274C \u0645\u062E\u0627\u0637\u0628 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F.", true);
      return;
    }
    await db.setSetting(`state:${userHash}`, `note:${targetToken}`);
    await tg.answerCallbackQuery(cb.id);
    const targetChatId = cb.message?.chat?.id || from.id;
    const sendOpts = {};
    if (cb.message?.message_thread_id) {
      sendOpts.message_thread_id = cb.message.message_thread_id;
    }
    await tg.sendMessage(
      targetChatId,
      `\u{1F4DD} \u0644\u0637\u0641\u0627\u064B \u0645\u062A\u0646 \u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u062E\u0648\u062F \u0628\u0631\u0627\u06CC <b>${targetUser.nickname}</b> \u0631\u0627 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F:

\u{1F512} <b>\u0627\u0637\u0645\u06CC\u0646\u0627\u0646 \u062E\u0627\u0637\u0631:</b> \u067E\u06CC\u0627\u0645\u06CC \u06A9\u0647 \u0645\u06CC\u200C\u0646\u0648\u06CC\u0633\u06CC\u062F \u0641\u0642\u0637 \u0628\u0647 \u0639\u0646\u0648\u0627\u0646 \u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0628\u0631\u0627\u06CC \u062E\u0648\u062F\u062A\u0627\u0646 \u0630\u062E\u06CC\u0631\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F \u0648 <b>\u0628\u0647 \u0647\u06CC\u0686 \u0639\u0646\u0648\u0627\u0646 \u0628\u0631\u0627\u06CC \u0637\u0631\u0641 \u0645\u0642\u0627\u0628\u0644 \u0627\u0631\u0633\u0627\u0644 \u0646\u062E\u0648\u0627\u0647\u062F \u0634\u062F.</b>

\u{1F4A1} <i>(\u0628\u0631\u0627\u06CC \u0627\u0646\u0635\u0631\u0627\u0641\u060C \u062F\u0633\u062A\u0648\u0631 /cancel \u06CC\u0627 \u062F\u06A9\u0645\u0647 \u0632\u06CC\u0631 \u0631\u0627 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F)</i>`,
      {
        ...sendOpts,
        reply_markup: cancelActionKeyboard("cancel_state")
      }
    );
    return;
  }
  if (data.startsWith("note_del:")) {
    const targetToken = data.replace("note_del:", "");
    const targetUser = await db.resolveTargetUser(targetToken);
    if (!targetUser) {
      await tg.answerCallbackQuery(cb.id, "\u274C \u0645\u062E\u0627\u0637\u0628 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F.", true);
      return;
    }
    await db.deleteNote(userHash, targetUser.user_id_hash);
    await tg.answerCallbackQuery(cb.id, "\u{1F5D1} \u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u062D\u0630\u0641 \u0634\u062F.", false);
    const delText = `\u{1F5D1} <b>\u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0645\u062D\u0631\u0645\u0627\u0646\u0647 \u0628\u0631\u0627\u06CC \xAB${targetUser.nickname}\xBB \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u062D\u0630\u0641 \u0634\u062F.</b>`;
    if (cb.message?.message_id && cb.message?.chat?.id) {
      await tg.editMessageText(cb.message.chat.id, cb.message.message_id, delText, {
        reply_markup: noteDeletedKeyboard(targetToken)
      }).catch(async () => {
        const sendOpts = {};
        if (cb.message?.message_thread_id)
          sendOpts.message_thread_id = cb.message.message_thread_id;
        await tg.sendMessage(cb.message?.chat?.id || from.id, delText, {
          ...sendOpts,
          reply_markup: noteDeletedKeyboard(targetToken)
        });
      });
    }
    return;
  }
  if (data.startsWith("alias:")) {
    const targetToken = data.replace("alias:", "");
    const targetUser = await db.resolveTargetUser(targetToken);
    if (!targetUser) {
      await tg.answerCallbackQuery(cb.id, "\u274C \u0645\u062E\u0627\u0637\u0628 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F.", true);
      return;
    }
    await db.setSetting(`state:${userHash}`, `alias:set:${targetToken}`);
    await tg.answerCallbackQuery(cb.id);
    const targetChatId = cb.message?.chat?.id || from.id;
    const sendOpts = {};
    if (cb.message?.message_thread_id) {
      sendOpts.message_thread_id = cb.message.message_thread_id;
    }
    await tg.sendMessage(
      targetChatId,
      `\u{1F3F7} <b>\u0646\u0627\u0645\u200C\u06AF\u0630\u0627\u0631\u06CC \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u0645\u062E\u0627\u0637\u0628:</b>

\u0644\u0642\u0628 \u0641\u0639\u0644\u06CC \u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628: <b>${targetUser.nickname}</b>

\u0644\u0637\u0641\u0627\u064B \u0646\u0627\u0645 \u06CC\u0627 \u0644\u0642\u0628\u06CC \u06A9\u0647 \u0645\u06CC\u200C\u062E\u0648\u0627\u0647\u06CC\u062F <b>\u0641\u0642\u0637 \u0628\u0631\u0627\u06CC \u0634\u0645\u0627</b> \u0628\u0647 \u062C\u0627\u06CC \u0644\u0642\u0628 \u0627\u0648 \u0646\u0645\u0627\u06CC\u0634 \u062F\u0627\u062F\u0647 \u0634\u0648\u062F \u0631\u0627 \u0628\u0641\u0631\u0633\u062A\u06CC\u062F:

\u{1F512} <b>\u0627\u0637\u0645\u06CC\u0646\u0627\u0646 \u062E\u0627\u0637\u0631:</b> \u067E\u06CC\u0627\u0645\u06CC \u06A9\u0647 \u0645\u06CC\u200C\u0646\u0648\u06CC\u0633\u06CC\u062F \u0641\u0642\u0637 \u0628\u0647 \u0639\u0646\u0648\u0627\u0646 \u0646\u0627\u0645 \u0645\u062E\u0627\u0637\u0628 \u0630\u062E\u06CC\u0631\u0647 \u0645\u06CC\u200C\u0634\u0648\u062F \u0648 <b>\u0628\u0647 \u0647\u06CC\u0686 \u0648\u062C\u0647 \u0628\u0631\u0627\u06CC \u0637\u0631\u0641 \u0645\u0642\u0627\u0628\u0644 \u0627\u0631\u0633\u0627\u0644 \u0646\u062E\u0648\u0627\u0647\u062F \u0634\u062F.</b>

\u{1F4A1} <i>(\u0628\u0631\u0627\u06CC \u062D\u0630\u0641 \u0646\u0627\u0645 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u0639\u0628\u0627\u0631\u062A <code>\u062D\u0630\u0641</code> \u0648 \u0628\u0631\u0627\u06CC \u0627\u0646\u0635\u0631\u0627\u0641 \u062F\u0633\u062A\u0648\u0631 /cancel \u06CC\u0627 \u062F\u06A9\u0645\u0647 \u0632\u06CC\u0631 \u0631\u0627 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F)</i>`,
      {
        ...sendOpts,
        reply_markup: cancelActionKeyboard("cancel_state")
      }
    );
    return;
  }
  if (data.startsWith("report:")) {
    const [, targetToken] = data.split(":");
    const targetUser = await db.resolveTargetUser(targetToken);
    if (!targetUser) {
      await tg.answerCallbackQuery(cb.id, "\u274C \u0645\u062E\u0627\u0637\u0628 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F.", true);
      return;
    }
    const reportedMid = cb.message?.message_id || 0;
    await db.setSetting(`state:${userHash}`, `report_desc:${targetToken}:${reportedMid}`);
    await tg.answerCallbackQuery(cb.id);
    const reportPromptKb = {
      inline_keyboard: [
        [{ text: "\u26A1\uFE0F \u0627\u0631\u0633\u0627\u0644 \u06AF\u0632\u0627\u0631\u0634 \u0628\u062F\u0648\u0646 \u062A\u0648\u0636\u06CC\u062D", callback_data: `report_no_desc:${targetToken}:${reportedMid}` }],
        [{ text: "\u274C \u0627\u0646\u0635\u0631\u0627\u0641 \u0627\u0632 \u06AF\u0632\u0627\u0631\u0634", callback_data: "chat:cancel" }]
      ]
    };
    await tg.sendMessage(
      from.id,
      `\u{1F6A8} <b>\u06AF\u0632\u0627\u0631\u0634 \u062A\u062E\u0644\u0641 \u06A9\u0627\u0631\u0628\u0631 \xAB${targetUser.nickname}\xBB:</b>

\u0644\u0637\u0641\u0627\u064B \u062F\u0644\u06CC\u0644 \u06CC\u0627 \u062A\u0648\u0636\u06CC\u062D\u0627\u062A \u06AF\u0632\u0627\u0631\u0634 \u062E\u0648\u062F \u0631\u0627 \u062F\u0631 \u0642\u0627\u0644\u0628 \u06CC\u06A9 \u067E\u06CC\u0627\u0645 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F\u060C \u06CC\u0627 \u062F\u06A9\u0645\u0647 \u0632\u06CC\u0631 \u0631\u0627 \u0628\u0631\u0627\u06CC \u062B\u0628\u062A \u0633\u0631\u06CC\u0639 \u0628\u062F\u0648\u0646 \u062A\u0648\u0636\u06CC\u062D \u0627\u0646\u062A\u062E\u0627\u0628 \u0646\u0645\u0627\u06CC\u06CC\u062F:`,
      { reply_markup: reportPromptKb }
    );
    return;
  }
  if (data.startsWith("report_no_desc:")) {
    const [, targetToken, reportedMidStr] = data.split(":");
    await db.setSetting(`state:${userHash}`, "");
    const targetUser = await db.resolveTargetUser(targetToken);
    if (!targetUser) {
      await tg.answerCallbackQuery(cb.id, "\u274C \u0645\u062E\u0627\u0637\u0628 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F.", true);
      return;
    }
    const caseId = generateReportCaseId();
    await tg.answerCallbackQuery(cb.id, `\u{1F6A8} \u06AF\u0632\u0627\u0631\u0634 \u0628\u0627 \u0634\u0646\u0627\u0633\u0647 \u067E\u06CC\u06AF\u06CC\u0631\u06CC ${caseId} \u062B\u0628\u062A \u0634\u062F.`, true);
    await tg.sendMessage(from.id, `\u{1F6A8} \u06AF\u0632\u0627\u0631\u0634 \u0634\u0645\u0627 \u0628\u0627 \u0634\u0646\u0627\u0633\u0647 \u067E\u06CC\u06AF\u06CC\u0631\u06CC <code>${caseId}</code> \u0628\u0631\u0627\u06CC \u0645\u062F\u06CC\u0631\u06CC\u062A \u0627\u0631\u0633\u0627\u0644 \u0634\u062F.`);
    const primaryAdminId = adminIds[0];
    if (primaryAdminId) {
      const reportTxt = `\u{1F6A8} <b>\u06AF\u0632\u0627\u0631\u0634 \u062A\u062E\u0644\u0641 \u062C\u062F\u06CC\u062F (#${caseId})</b>

\u0644\u0642\u0628 \u0641\u0631\u062F \u06AF\u0632\u0627\u0631\u0634\u200C\u0634\u062F\u0647: <b>${targetUser.nickname}</b>
\u062A\u0648\u0636\u06CC\u062D\u0627\u062A \u0634\u0627\u06A9\u06CC: <i>(\u0628\u062F\u0648\u0646 \u062A\u0648\u0636\u06CC\u062D)</i>
\u0634\u0646\u0627\u0633\u0647 \u0647\u0634 \u0634\u0627\u06A9\u06CC: <code>${userHash.slice(0, 10)}...</code>

\u067E\u06CC\u0627\u0645 \u0631\u06CC\u067E\u0648\u0631\u062A\u200C\u0634\u062F\u0647 \u062F\u0631 \u0627\u062F\u0627\u0645\u0647 \u0647\u062F\u0627\u06CC\u062A \u0645\u06CC\u200C\u0634\u0648\u062F:`;
      const adminReportKb = {
        inline_keyboard: [
          [{ text: "\u{1F6AB} \u0628\u0646 \u0633\u0631\u0627\u0633\u0631\u06CC \u06A9\u0627\u0631\u0628\u0631 (Global Ban)", callback_data: `admin:ban:${targetUser.link_token}` }]
        ]
      };
      await tg.sendMessage(primaryAdminId, reportTxt, { reply_markup: adminReportKb });
      try {
        const midToCopy = parseInt(reportedMidStr, 10) || cb.message?.message_id || 0;
        await tg.copyMessage(primaryAdminId, from.id, midToCopy);
      } catch (err) {
        console.warn("Could not copy reported message to admin:", err);
      }
    }
    return;
  }
  if (data.startsWith("del:")) {
    const srcMsgId = parseInt(data.replace("del:", ""), 10);
    const albumMidsRaw = await db.getSetting(`album_items:${userHash}:${srcMsgId}`);
    const targetSrcIds = albumMidsRaw ? albumMidsRaw.split(",").map((s) => parseInt(s, 10)).filter((n) => !isNaN(n)) : [srcMsgId];
    if (albumMidsRaw) {
      await db.setSetting(`album_items:${userHash}:${srcMsgId}`, "");
    }
    for (const sid of targetSrcIds) {
      const mappings = await db.getAllMappingsBySource(userHash, sid);
      await db.deletePendingPeekByMessageId(userHash, sid);
      for (const mapping of mappings) {
        try {
          const recipientUser = await db.getUserByHash(mapping.dest_chat_hash);
          if (recipientUser) {
            const destChatId = await decryptTgId(recipientUser.encrypted_tg_id, env.AES_KEY);
            await tg.deleteMessage(destChatId, mapping.dest_msg_id).catch(() => {
            });
          }
        } catch (err) {
          console.warn("Error deleting mapped message in destination:", err);
        }
      }
      await tg.deleteMessage(from.id, sid).catch(() => {
      });
    }
    await tg.deleteMessage(from.id, msgId).catch(() => {
    });
    await tg.answerCallbackQuery(cb.id, "\u{1F5D1} \u067E\u06CC\u0627\u0645 \u0648 \u062A\u0645\u0627\u0645 \u0631\u062F\u067E\u0627\u06CC \u0622\u0646 \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u067E\u0627\u06A9 \u0634\u062F.", true);
    return;
  }
  if (data === "menu:contacts") {
    await tg.answerCallbackQuery(cb.id);
    const contacts = await db.getContactsWithNotes(userHash, 20);
    if (contacts.length === 0) {
      await tg.editMessageText(from.id, msgId, "\u{1F465} <b>\u0644\u06CC\u0633\u062A \u0645\u062E\u0627\u0637\u0628\u06CC\u0646 \u0634\u0645\u0627 \u062E\u0627\u0644\u06CC \u0627\u0633\u062A.</b>\n\u0647\u0646\u0648\u0632 \u0628\u0627 \u06A9\u0633\u06CC \u06AF\u0641\u062A\u06AF\u0648 \u0646\u06A9\u0631\u062F\u0647\u200C\u0627\u06CC\u062F.", {
        reply_markup: {
          inline_keyboard: [[{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A", callback_data: "menu:main" }]]
        }
      });
      return;
    }
    const contactItems = contacts.map((c) => ({
      label: c.alias ? `${c.alias} (${c.user.nickname})` : c.user.nickname,
      token: `u${c.user.id}`
    }));
    await tg.editMessageText(from.id, msgId, "\u{1F465} <b>\u0645\u062E\u0627\u0637\u0628\u06CC\u0646 \u0634\u0645\u0627:</b>\n\u0628\u0631\u0627\u06CC \u0645\u062F\u06CC\u0631\u06CC\u062A \u06CC\u0627 \u0634\u0631\u0648\u0639 \u0686\u062A\u060C \u0631\u0648\u06CC \u0646\u0627\u0645 \u0645\u062E\u0627\u0637\u0628 \u0628\u0632\u0646\u06CC\u062F:", {
      reply_markup: contactsListKeyboard(contactItems)
    });
    return;
  }
  if (data.startsWith("contact_manage:")) {
    const targetToken = data.replace("contact_manage:", "");
    const targetUser = await db.resolveTargetUser(targetToken);
    if (!targetUser) {
      await tg.answerCallbackQuery(cb.id, "\u274C \u0645\u062E\u0627\u0637\u0628 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F.", true);
      return;
    }
    await tg.answerCallbackQuery(cb.id);
    const note = await db.getNote(userHash, targetUser.user_id_hash);
    let displayName = targetUser.nickname;
    if (note?.admin_alias) {
      displayName = `${note.admin_alias} (${targetUser.nickname})`;
    }
    const notePreview = note?.note_text ? `

\u{1F4CC} <b>\u06CC\u0627\u062F\u062F\u0627\u0634\u062A \u0641\u0639\u0644\u06CC:</b> <i>${escapeHtml3(note.note_text.slice(0, 60))}</i>` : "";
    const text = `\u{1F464} <b>\u0645\u062F\u06CC\u0631\u06CC\u062A \u0645\u062E\u0627\u0637\u0628: \xAB${escapeHtml3(displayName)}\xBB</b>${notePreview}

\u0639\u0645\u0644\u06CC\u0627\u062A \u0645\u0648\u0631\u062F \u0646\u0638\u0631 \u062E\u0648\u062F \u0631\u0627 \u0627\u0646\u062A\u062E\u0627\u0628 \u06A9\u0646\u06CC\u062F:`;
    await tg.editMessageText(from.id, msgId, text, {
      reply_markup: contactManagementKeyboard(targetToken)
    });
    return;
  }
  if (data.startsWith("contact_del:")) {
    const targetRef = data.replace("contact_del:", "");
    const targetUser = await db.resolveTargetUser(targetRef);
    if (targetUser) {
      await db.deleteContact(userHash, targetUser.user_id_hash);
    }
    await tg.answerCallbackQuery(cb.id, "\u{1F5D1} \u0645\u062E\u0627\u0637\u0628 \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u0627\u0632 \u0644\u06CC\u0633\u062A \u0634\u0645\u0627 \u062D\u0630\u0641 \u0634\u062F.", true);
    const contacts = await db.getContactsWithNotes(userHash, 20);
    if (contacts.length === 0) {
      await tg.editMessageText(from.id, msgId, "\u{1F465} <b>\u0644\u06CC\u0633\u062A \u0645\u062E\u0627\u0637\u0628\u06CC\u0646 \u0634\u0645\u0627 \u062E\u0627\u0644\u06CC \u0634\u062F.</b>", {
        reply_markup: {
          inline_keyboard: [[{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A", callback_data: "menu:main" }]]
        }
      });
      return;
    }
    const contactItems = contacts.map((c) => ({
      label: c.alias ? `${c.alias} (${c.user.nickname})` : c.user.nickname,
      token: `u${c.user.id}`
    }));
    await tg.editMessageText(from.id, msgId, "\u{1F465} <b>\u0645\u062E\u0627\u0637\u0628\u06CC\u0646 \u0634\u0645\u0627:</b>\n\u0628\u0631\u0627\u06CC \u0645\u062F\u06CC\u0631\u06CC\u062A \u06CC\u0627 \u0634\u0631\u0648\u0639 \u0686\u062A\u060C \u0631\u0648\u06CC \u0646\u0627\u0645 \u0645\u062E\u0627\u0637\u0628 \u0628\u0632\u0646\u06CC\u062F:", {
      reply_markup: contactsListKeyboard(contactItems)
    });
    return;
  }
  if (data === "contacts_clear") {
    await db.clearAllContacts(userHash);
    await tg.answerCallbackQuery(cb.id, "\u0647\u0645\u0647 \u0645\u062E\u0627\u0637\u0628\u06CC\u0646 \u067E\u0627\u06A9\u0633\u0627\u0632\u06CC \u0634\u062F\u0646\u062F.", true);
    await tg.editMessageText(from.id, msgId, "\u{1F465} <b>\u0644\u06CC\u0633\u062A \u0645\u062E\u0627\u0637\u0628\u06CC\u0646 \u0634\u0645\u0627 \u06A9\u0627\u0645\u0644\u0627\u064B \u067E\u0627\u06A9\u0633\u0627\u0632\u06CC \u0634\u062F.</b>", {
      reply_markup: {
        inline_keyboard: [[{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u0645\u0646\u0648", callback_data: "menu:main" }]]
      }
    });
    return;
  }
  if (data.startsWith("contact_chat:")) {
    const targetRef = data.replace("contact_chat:", "");
    const targetUser = await db.resolveTargetUser(targetRef);
    if (!targetUser)
      return;
    if (targetUser.is_bot_blocked === 1) {
      await tg.answerCallbackQuery(cb.id, "\u274C \u0627\u06CC\u0646 \u0645\u062E\u0627\u0637\u0628 \u0631\u0628\u0627\u062A \u0631\u0627 \u0645\u062A\u0648\u0642\u0641 \u06CC\u0627 \u0645\u0633\u062F\u0648\u062F \u06A9\u0631\u062F\u0647 \u0627\u0633\u062A.", true);
      return;
    }
    await db.setSetting(`state:${userHash}`, `target:${targetUser.user_id_hash}`);
    await db.setSetting(`last_target:${userHash}`, targetUser.user_id_hash);
    await tg.answerCallbackQuery(cb.id);
    await tg.sendMessage(
      from.id,
      `\u270D\uFE0F \u062F\u0631 \u062D\u0627\u0644 \u0686\u062A \u0628\u0627 <b>${targetUser.nickname}</b> \u0647\u0633\u062A\u06CC\u062F. \u0647\u0631 \u067E\u06CC\u0627\u0645\u06CC \u0628\u0641\u0631\u0633\u062A\u06CC\u062F \u0646\u0627\u0634\u0646\u0627\u0633 \u0627\u0631\u0633\u0627\u0644 \u062E\u0648\u0627\u0647\u062F \u0634\u062F:`,
      { reply_markup: cancelChatKeyboard(targetUser.nickname) }
    );
    return;
  }
  if (data === "admin:panel" && isAdmin) {
    await tg.answerCallbackQuery(cb.id);
    const shieldEnabled = await db.getSetting("shield_enabled", env.DEFAULT_SHIELD_ENABLED || "false") === "true";
    const shieldRate = await db.getSetting("shield_rate", env.DEFAULT_RATE_LIMIT_PER_MINUTE || "5");
    const botMode = await db.getBotMode();
    const isGlobalRandom = await db.isGlobalRandomChatEnabled();
    await tg.editMessageText(from.id, msgId, "\u{1F6E1} <b>\u067E\u0646\u0644 \u0645\u062F\u06CC\u0631\u06CC\u062A \u0627\u062F\u0645\u06CC\u0646 Faceless:</b>", {
      reply_markup: adminPanelKeyboard(shieldEnabled, shieldRate, botMode, isGlobalRandom)
    });
    return;
  }
  if (data === "admin:toggle_shield" && isAdmin) {
    const current = await db.getSetting("shield_enabled", "false") === "true";
    const next = !current;
    await db.setSetting("shield_enabled", next ? "true" : "false");
    await tg.answerCallbackQuery(cb.id, next ? "\u0633\u067E\u0631 \u0633\u0631\u0627\u0633\u0631\u06CC \u0631\u0648\u0634\u0646 \u0634\u062F \u2705" : "\u0633\u067E\u0631 \u0633\u0631\u0627\u0633\u0631\u06CC \u062E\u0627\u0645\u0648\u0634 \u0634\u062F \u274C");
    const shieldRate = await db.getSetting("shield_rate", env.DEFAULT_RATE_LIMIT_PER_MINUTE || "5");
    const botMode = await db.getBotMode();
    const isGlobalRandom = await db.isGlobalRandomChatEnabled();
    await tg.editMessageText(from.id, msgId, "\u{1F6E1} <b>\u067E\u0646\u0644 \u0645\u062F\u06CC\u0631\u06CC\u062A \u0627\u062F\u0645\u06CC\u0646 Faceless:</b>", {
      reply_markup: adminPanelKeyboard(next, shieldRate, botMode, isGlobalRandom)
    });
    return;
  }
  if (data === "admin:toggle_random_chat" && isAdmin) {
    const current = await db.isGlobalRandomChatEnabled();
    const next = !current;
    await db.setGlobalRandomChatEnabled(next);
    await tg.answerCallbackQuery(
      cb.id,
      next ? "\u0633\u0627\u0645\u0627\u0646\u0647 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0633\u0631\u0627\u0633\u0631\u06CC \u0641\u0639\u0627\u0644 \u0634\u062F \u2705" : "\u0633\u0627\u0645\u0627\u0646\u0647 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0633\u0631\u0627\u0633\u0631\u06CC \u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u0634\u062F \u274C",
      true
    );
    const shieldEnabled = await db.getSetting("shield_enabled", env.DEFAULT_SHIELD_ENABLED || "false") === "true";
    const shieldRate = await db.getSetting("shield_rate", env.DEFAULT_RATE_LIMIT_PER_MINUTE || "5");
    const botMode = await db.getBotMode();
    await tg.editMessageText(from.id, msgId, "\u{1F6E1} <b>\u067E\u0646\u0644 \u0645\u062F\u06CC\u0631\u06CC\u062A \u0627\u062F\u0645\u06CC\u0646 Faceless:</b>", {
      reply_markup: adminPanelKeyboard(shieldEnabled, shieldRate, botMode, next)
    });
    return;
  }
  if (data === "admin:toggle_bot_mode" && isAdmin) {
    const currentMode = await db.getBotMode();
    const nextMode = currentMode === "admin_only" ? "public" : "admin_only";
    await db.setBotMode(nextMode);
    await tg.answerCallbackQuery(
      cb.id,
      nextMode === "admin_only" ? "\u062D\u0627\u0644\u062A \u0631\u0628\u0627\u062A \u0631\u0648\u06CC \u0627\u062E\u062A\u0635\u0627\u0635\u06CC \u0627\u062F\u0645\u06CC\u0646 \u062A\u0646\u0638\u06CC\u0645 \u0634\u062F \u{1F512}" : "\u062D\u0627\u0644\u062A \u0631\u0628\u0627\u062A \u0631\u0648\u06CC \u0639\u0645\u0648\u0645\u06CC (\u0647\u0645\u0647 \u06A9\u0627\u0631\u0628\u0631\u0627\u0646) \u062A\u0646\u0638\u06CC\u0645 \u0634\u062F \u{1F310}",
      true
    );
    const shieldEnabled = await db.getSetting("shield_enabled", env.DEFAULT_SHIELD_ENABLED || "false") === "true";
    const shieldRate = await db.getSetting("shield_rate", env.DEFAULT_RATE_LIMIT_PER_MINUTE || "5");
    const isGlobalRandom = await db.isGlobalRandomChatEnabled();
    await tg.editMessageText(from.id, msgId, "\u{1F6E1} <b>\u067E\u0646\u0644 \u0645\u062F\u06CC\u0631\u06CC\u062A \u0627\u062F\u0645\u06CC\u0646 Faceless:</b>", {
      reply_markup: adminPanelKeyboard(shieldEnabled, shieldRate, nextMode, isGlobalRandom)
    });
    return;
  }
  if (data === "admin:rate_shield" && isAdmin) {
    await db.setSetting(`state:${userHash}`, "admin:rate_shield");
    await tg.answerCallbackQuery(cb.id);
    await tg.sendMessage(
      from.id,
      "\u{1F6E1} <b>\u062A\u0646\u0638\u06CC\u0645 \u0633\u0642\u0641 \u0633\u067E\u0631 \u0633\u0631\u0627\u0633\u0631\u06CC \u0636\u062F \u0627\u0633\u067E\u0645:</b>\n\n\u0644\u0637\u0641\u0627\u064B \u062D\u062F\u0627\u06A9\u062B\u0631 \u062A\u0639\u062F\u0627\u062F \u0645\u062C\u0627\u0632 \u067E\u06CC\u0627\u0645 \u062F\u0631 \u062F\u0642\u06CC\u0642\u0647 \u0631\u0627 \u0628\u0647 \u0635\u0648\u0631\u062A \u06CC\u06A9 \u0639\u062F\u062F \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F (\u0645\u062B\u0644\u0627\u064B \u06F5 \u06CC\u0627 \u06F1\u06F0).\n\u0628\u0631\u0627\u06CC \u062E\u0627\u0645\u0648\u0634 \u06A9\u0631\u062F\u0646 \u0633\u067E\u0631\u060C \u0639\u062F\u062F \u06F0 \u0631\u0627 \u0628\u0641\u0631\u0633\u062A\u06CC\u062F."
    );
    return;
  }
  if (data === "admin:stats" && isAdmin) {
    await tg.answerCallbackQuery(cb.id);
    const [totalUsers, totalMessages, bannedCount, randomStats, shieldEnabled, shieldRate] = await Promise.all([
      db.getAllUsersCount(),
      db.getMessagesCount(),
      db.getBannedUsersCount(),
      db.getRandomChatStats(),
      db.getSetting("shield_enabled", env.DEFAULT_SHIELD_ENABLED || "false"),
      db.getSetting("shield_rate", env.DEFAULT_RATE_LIMIT_PER_MINUTE || "5")
    ]);
    const statsTxt = `\u{1F4CA} <b>\u0622\u0645\u0627\u0631 \u06A9\u0644\u06CC \u0633\u06CC\u0633\u062A\u0645 Faceless:</b>

\u{1F465} \u06A9\u0644 \u06A9\u0627\u0631\u0628\u0631\u0627\u0646: <b>${totalUsers}</b>
\u{1F4AC} \u06A9\u0644 \u067E\u06CC\u0627\u0645\u200C\u0647\u0627: <b>${totalMessages}</b>
\u{1F6AB} \u06A9\u0627\u0631\u0628\u0631\u0627\u0646 \u0645\u0633\u062F\u0648\u062F: <b>${bannedCount}</b>

\u{1F3B2} \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0641\u0639\u0627\u0644: <b>${randomStats.activeSessionsCount}</b>
\u{1F50D} \u062F\u0631 \u0635\u0641 \u0627\u0646\u062A\u0638\u0627\u0631: <b>${randomStats.queueCount}</b>

\u{1F6E1} \u0633\u067E\u0631 \u0633\u0631\u0627\u0633\u0631\u06CC: <b>${shieldEnabled === "true" ? "\u0641\u0639\u0627\u0644 \u2705" : "\u063A\u06CC\u0631\u0641\u0639\u0627\u0644 \u274C"}</b> (${shieldRate}/\u062F\u0642\u06CC\u0642\u0647)`;
    await tg.editMessageText(from.id, msgId, statsTxt, {
      reply_markup: {
        inline_keyboard: [[{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A", callback_data: "admin:panel" }]]
      }
    });
    return;
  }
  if (data === "admin:broadcast" && isAdmin) {
    await db.setSetting(`state:${userHash}`, "admin:broadcast");
    await tg.answerCallbackQuery(cb.id);
    await tg.sendMessage(
      from.id,
      "\u{1F4E2} <b>\u0627\u0631\u0633\u0627\u0644 \u067E\u06CC\u0627\u0645 \u0647\u0645\u06AF\u0627\u0646\u06CC \u0628\u0647 \u062A\u0645\u0627\u0645\u06CC \u06A9\u0627\u0631\u0628\u0631\u0627\u0646:</b>\n\n\u067E\u06CC\u0627\u0645 \u0645\u0648\u0631\u062F \u0646\u0638\u0631 \u062E\u0648\u062F \u0631\u0627 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F (\u0645\u062A\u0646\u060C \u0639\u06A9\u0633\u060C \u0648\u06CC\u062F\u06CC\u0648\u060C \u0648\u0648\u06CC\u0633 \u06CC\u0627 \u0641\u0627\u06CC\u0644 \u067E\u0634\u062A\u06CC\u0628\u0627\u0646\u06CC \u0645\u06CC\u200C\u0634\u0648\u062F):\n\u0628\u0631\u0627\u06CC \u0627\u0646\u0635\u0631\u0627\u0641 \u0627\u0632 \u0627\u0631\u0633\u0627\u0644\u060C \u062F\u0633\u062A\u0648\u0631 /cancel \u06CC\u0627 /menu \u0631\u0627 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F."
    );
    return;
  }
  if ((data === "admin:bans" || data.startsWith("admin:bans:page:")) && isAdmin) {
    await tg.answerCallbackQuery(cb.id);
    const page = data.startsWith("admin:bans:page:") ? Math.max(0, parseInt(data.replace("admin:bans:page:", ""), 10) || 0) : 0;
    const pageSize = 15;
    const bannedUsers = await db.getBannedUsers(page * pageSize, pageSize);
    if (bannedUsers.length === 0 && page === 0) {
      await tg.editMessageText(from.id, msgId, "\u{1F6AB} <b>\u0647\u06CC\u0686 \u06A9\u0627\u0631\u0628\u0631\u06CC \u062F\u0631 \u0644\u06CC\u0633\u062A \u0645\u0633\u062F\u0648\u062F\u0647\u0627\u06CC \u0633\u0631\u0627\u0633\u0631\u06CC \u0648\u062C\u0648\u062F \u0646\u062F\u0627\u0631\u062F.</b>", {
        reply_markup: {
          inline_keyboard: [[{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A", callback_data: "admin:panel" }]]
        }
      });
      return;
    }
    const kbRows = [];
    for (const bUser of bannedUsers) {
      kbRows.push([
        { text: `\u{1F464} ${bUser.nickname}`, callback_data: "admin:panel" },
        { text: "\u{1F513} \u0631\u0641\u0639 \u0645\u0633\u062F\u0648\u062F\u06CC", callback_data: `admin:unban:${bUser.link_token}`, style: "success" }
      ]);
    }
    const navRow = [];
    if (page > 0)
      navRow.push({ text: "\u25C0\uFE0F \u0642\u0628\u0644\u06CC", callback_data: `admin:bans:page:${page - 1}` });
    if (bannedUsers.length === pageSize)
      navRow.push({ text: "\u0628\u0639\u062F\u06CC \u25B6\uFE0F", callback_data: `admin:bans:page:${page + 1}` });
    if (navRow.length > 0)
      kbRows.push(navRow);
    kbRows.push([{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A", callback_data: "admin:panel" }]);
    await tg.editMessageText(from.id, msgId, `\u{1F6AB} <b>\u0644\u06CC\u0633\u062A \u06A9\u0627\u0631\u0628\u0631\u0627\u0646 \u0645\u0633\u062F\u0648\u062F (\u0635\u0641\u062D\u0647 ${page + 1}):</b>`, {
      reply_markup: { inline_keyboard: kbRows }
    });
    return;
  }
  if (data.startsWith("admin:ban:") && isAdmin) {
    const targetToken = data.replace("admin:ban:", "");
    await db.setGlobalBanByToken(targetToken, true);
    await tg.answerCallbackQuery(cb.id, "\u{1F6AB} \u06A9\u0627\u0631\u0628\u0631 \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u062F\u0631 \u0633\u0631\u0627\u0633\u0631 \u0631\u0628\u0627\u062A \u0645\u0633\u062F\u0648\u062F \u0634\u062F.", true);
    return;
  }
  if (data.startsWith("admin:unban:") && isAdmin) {
    const targetToken = data.replace("admin:unban:", "");
    await db.setGlobalBanByToken(targetToken, false);
    await tg.answerCallbackQuery(cb.id, "\u{1F513} \u06A9\u0627\u0631\u0628\u0631 \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u0631\u0641\u0639 \u0645\u0633\u062F\u0648\u062F\u06CC \u0634\u062F.", true);
    const bannedUsers = await db.getBannedUsers();
    if (bannedUsers.length === 0) {
      await tg.editMessageText(from.id, msgId, "\u{1F6AB} <b>\u0644\u06CC\u0633\u062A \u06A9\u0627\u0631\u0628\u0631\u0627\u0646 \u0645\u0633\u062F\u0648\u062F \u062E\u0627\u0644\u06CC \u0634\u062F.</b>", {
        reply_markup: {
          inline_keyboard: [[{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u067E\u0646\u0644 \u0627\u062F\u0645\u06CC\u0646", callback_data: "admin:panel" }]]
        }
      });
      return;
    }
    const kbRows = [];
    for (const bUser of bannedUsers) {
      kbRows.push([
        { text: `\u{1F464} ${bUser.nickname}`, callback_data: `admin:panel` },
        { text: "\u{1F513} \u0631\u0641\u0639 \u0645\u0633\u062F\u0648\u062F\u06CC", callback_data: `admin:unban:${bUser.link_token}` }
      ]);
    }
    kbRows.push([{ text: "\u{1F519} \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u067E\u0646\u0644 \u0627\u062F\u0645\u06CC\u0646", callback_data: "admin:panel" }]);
    await tg.editMessageText(from.id, msgId, `\u{1F6AB} <b>\u0644\u06CC\u0633\u062A \u06A9\u0627\u0631\u0628\u0631\u0627\u0646 \u0645\u0633\u062F\u0648\u062F \u0634\u062F\u0647 (${bannedUsers.length} \u0646\u0641\u0631):</b>`, {
      reply_markup: { inline_keyboard: kbRows }
    });
    return;
  }
}

// src/handlers/edit.ts
function escapeHtml4(str = "") {
  return str.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
}
async function handleEditedMessage(editedMsg, env, db, tg) {
  const from = editedMsg.from;
  if (!from)
    return;
  const senderHash = await hashUserId(from.id, env.SECRET_SALT);
  const isPendingPeek = await db.isMessagePendingPeek(senderHash, editedMsg.message_id);
  if (isPendingPeek) {
    await db.updatePendingPeekContent(senderHash, editedMsg.message_id, editedMsg.text, editedMsg.caption);
    return;
  }
  const mappingV2 = await db.getMappingV2BySource(from.id, editedMsg.message_id);
  const mapping = await db.getMappingBySource(senderHash, editedMsg.message_id);
  if (!mapping) {
    return;
  }
  const recipientUser = await db.getUserByHash(mapping.dest_chat_hash);
  if (!recipientUser)
    return;
  const senderUser = await db.getUserByHash(senderHash);
  const activeRandom = await db.getActiveRandomPartner(senderHash);
  const isRandomSession = activeRandom === mapping.dest_chat_hash;
  let actionsKeyboard;
  let msgHeader = "";
  if (isRandomSession) {
    actionsKeyboard = randomChatSessionKeyboard();
  } else {
    const senderRef = senderUser ? `u${senderUser.id}` : "";
    const noteRow = await db.getNote(mapping.dest_chat_hash, senderHash);
    const isBlockedSender = await db.isBlocked(mapping.dest_chat_hash, senderHash);
    let senderDisplayName = senderUser?.nickname || "";
    if (noteRow?.admin_alias) {
      senderDisplayName = `${noteRow.admin_alias} [${senderUser?.nickname}]`;
    }
    actionsKeyboard = messageActionsKeyboard(senderRef, editedMsg.message_id, {
      isBlocked: isBlockedSender,
      hasNote: !!noteRow?.note_text,
      hasAlias: !!noteRow?.admin_alias,
      senderDisplayName
    });
    const headerSettings = await db.getMessageHeaderSettings(mapping.dest_chat_hash);
    msgHeader = buildMessageHeader(senderUser?.nickname || "", noteRow?.admin_alias, headerSettings);
  }
  const newText = editedMsg.text || "";
  const newCaption = editedMsg.caption || "";
  const formattedNewText = msgHeader ? `${msgHeader}

${escapeHtml4(newText)}` : newText;
  const formattedNewCaption = msgHeader ? newCaption ? `${msgHeader}

${escapeHtml4(newCaption)}` : msgHeader : newCaption;
  if (mappingV2) {
    try {
      if (newText) {
        await tg.editMessageText(mappingV2.dest_chat_id, mappingV2.dest_msg_id, formattedNewText, {
          reply_markup: actionsKeyboard
        });
      } else if (newCaption) {
        await tg.editMessageCaption(mappingV2.dest_chat_id, mappingV2.dest_msg_id, formattedNewCaption, {
          reply_markup: actionsKeyboard
        });
      }
      return;
    } catch (e) {
      console.warn("Failed to edit using mapping V2, falling back to legacy:", e);
    }
  }
  try {
    const recipientTgId = await decryptTgId(recipientUser.encrypted_tg_id, env.AES_KEY);
    if (newText) {
      await tg.editMessageText(recipientTgId, mapping.dest_msg_id, formattedNewText, {
        reply_markup: actionsKeyboard
      });
    } else if (newCaption) {
      await tg.editMessageCaption(recipientTgId, mapping.dest_msg_id, formattedNewCaption, {
        reply_markup: actionsKeyboard
      });
    }
  } catch (pvErr) {
  }
  try {
    const connGroup = await db.getUserConnectedGroup(recipientUser.user_id_hash);
    if (connGroup && connGroup.group_id) {
      if (newText) {
        await tg.editMessageText(connGroup.group_id, mapping.dest_msg_id, formattedNewText, {
          reply_markup: actionsKeyboard
        });
      } else if (newCaption) {
        await tg.editMessageCaption(connGroup.group_id, mapping.dest_msg_id, formattedNewCaption, {
          reply_markup: actionsKeyboard
        });
      }
    }
  } catch (groupErr) {
  }
}

// src/handlers/reaction.ts
async function handleMessageReaction(reactionUpdate, env, db, tg) {
  const chatId = reactionUpdate.chat.id;
  const messageId = reactionUpdate.message_id;
  let targetChatId = null;
  let targetMsgId = null;
  const v2AsSource = await db.getMappingV2BySource(chatId, messageId);
  if (v2AsSource) {
    targetChatId = v2AsSource.dest_chat_id;
    targetMsgId = v2AsSource.dest_msg_id;
  } else {
    const v2AsDest = await db.getMappingV2ByDest(chatId, messageId);
    if (v2AsDest) {
      targetChatId = v2AsDest.src_chat_id;
      targetMsgId = v2AsDest.src_msg_id;
    }
  }
  if (!targetChatId || !targetMsgId) {
    if (chatId < 0) {
      const mapping = await db.getMappingByDestMsgId(messageId);
      if (mapping) {
        const srcUser = await db.getUserByHash(mapping.src_chat_hash);
        if (srcUser) {
          targetChatId = await decryptTgId(srcUser.encrypted_tg_id, env.AES_KEY);
          targetMsgId = mapping.src_msg_id;
        }
      }
    } else {
      const userHash = await hashUserId(chatId, env.SECRET_SALT);
      const mappingSrc = await db.getMappingBySource(userHash, messageId);
      if (mappingSrc) {
        const destUser = await db.getUserByHash(mappingSrc.dest_chat_hash);
        if (destUser) {
          if (destUser.delivery_destination === "group") {
            const connGroup = await db.getUserConnectedGroup(destUser.user_id_hash);
            if (connGroup && connGroup.is_active === 1) {
              targetChatId = connGroup.group_id;
            } else {
              targetChatId = await decryptTgId(destUser.encrypted_tg_id, env.AES_KEY);
            }
          } else {
            targetChatId = await decryptTgId(destUser.encrypted_tg_id, env.AES_KEY);
          }
          targetMsgId = mappingSrc.dest_msg_id;
        }
      } else {
        const mappingDest = await db.getMappingByDest(userHash, messageId);
        if (mappingDest) {
          const srcUser = await db.getUserByHash(mappingDest.src_chat_hash);
          if (srcUser) {
            targetChatId = await decryptTgId(srcUser.encrypted_tg_id, env.AES_KEY);
            targetMsgId = mappingDest.src_msg_id;
          }
        }
      }
    }
  }
  if (!targetChatId || !targetMsgId)
    return;
  try {
    await tg.setMessageReaction(targetChatId, targetMsgId, reactionUpdate.new_reaction);
  } catch (e) {
    console.warn("Failed to mirror message reaction:", e);
  }
}

// src/index.ts
async function reportSystemErrorToAdmin(env, tg, error, context) {
  const adminIds = (env.ADMIN_IDS || "").split(",").map((s) => s.trim()).filter(Boolean);
  const primaryAdminId = adminIds[0];
  if (!primaryAdminId)
    return;
  if (isUserBlockedBotError(error)) {
    return;
  }
  const errMsg = error?.message || String(error);
  const isTelegramApiError = errMsg.includes("Telegram API");
  const isCloudflareLimit = !isTelegramApiError && (errMsg.includes("D1_ERROR") || errMsg.includes("quota") || errMsg.includes("Worker exceeded resource limits") || errMsg.includes("memory") || errMsg.includes("subrequest") || errMsg.includes("rate limit") && !errMsg.toLowerCase().includes("telegram"));
  const isTelegramFlood = isTelegramApiError && /Too Many Requests/i.test(errMsg);
  const alertTitle = isCloudflareLimit ? "\u{1F6A8} <b>\u0647\u0634\u062F\u0627\u0631 \u0645\u0647\u0645: \u062E\u0637\u0627\u06CC \u0633\u0642\u0641/\u0645\u062D\u062F\u0648\u062F\u06CC\u062A \u06A9\u0644\u0627\u062F\u0641\u0644\u0631 \u06CC\u0627 \u062F\u06CC\u062A\u0627\u0628\u06CC\u0633 D1!</b>" : isTelegramFlood ? "\u26A0\uFE0F <b>\u0627\u062E\u0637\u0627\u0631 \u0633\u0642\u0641 \u0633\u0631\u0639\u062A \u0627\u0631\u0633\u0627\u0644 \u067E\u06CC\u0627\u0645 \u062F\u0631 \u062A\u0644\u06AF\u0631\u0627\u0645 (Telegram Flood Limit)</b>" : "\u26A0\uFE0F <b>\u06AF\u0632\u0627\u0631\u0634 \u062E\u0637\u0627\u06CC \u0633\u06CC\u0633\u062A\u0645\u06CC \u062F\u0631 \u0648\u0631\u06A9\u0631 \u062A\u0644\u06AF\u0631\u0627\u0645</b>";
  const timeStr = (/* @__PURE__ */ new Date()).toLocaleString("fa-IR", { timeZone: "Asia/Tehran" });
  const cleanSource = escapeHtml(context.source || "Unknown");
  const cleanChatId = context.chatId ? escapeHtml(String(context.chatId)) : "";
  const cleanErrMsg = escapeHtml(errMsg.slice(0, 700));
  const alertText = `${alertTitle}

\u{1F4CD} <b>\u0628\u062E\u0634 \u062F\u0631\u06AF\u06CC\u0631:</b> <code>${cleanSource}</code>
` + (cleanChatId ? `\u{1F4AC} <b>\u0634\u0646\u0627\u0633\u0647 \u0686\u062A:</b> <code>${cleanChatId}</code>
` : "") + `\u23F0 <b>\u0632\u0645\u0627\u0646 \u0631\u062E\u062F\u0627\u062F:</b> <code>${timeStr}</code>
\u274C <b>\u0645\u062A\u0646 \u062E\u0637\u0627:</b>
<code>${cleanErrMsg}</code>

` + (isCloudflareLimit ? "\u{1F4A1} <b>\u0631\u0627\u0647\u0646\u0645\u0627:</b> \u0627\u06CC\u0646 \u062E\u0637\u0627 \u0628\u0647 \u062F\u0644\u06CC\u0644 \u0631\u0633\u06CC\u062F\u0646 \u0628\u0647 \u0633\u0642\u0641 \u0645\u0646\u0627\u0628\u0639 \u0648\u0631\u06A9\u0631 \u06A9\u0644\u0627\u062F\u0641\u0644\u0631 \u0631\u062E \u062F\u0627\u062F\u0647 \u0627\u0633\u062A. \u062F\u0627\u0634\u0628\u0648\u0631\u062F \u06A9\u0644\u0627\u062F\u0641\u0644\u0631 \u062E\u0648\u062F \u0631\u0627 \u0628\u0631\u0631\u0633\u06CC \u06A9\u0646\u06CC\u062F." : isTelegramFlood ? "\u{1F4A1} <b>\u0631\u0627\u0647\u0646\u0645\u0627:</b> \u0627\u06CC\u0646 \u062E\u0637\u0627 \u0645\u0631\u0628\u0648\u0637 \u0628\u0647 \u0645\u062D\u062F\u0648\u062F\u06CC\u062A \u0645\u0648\u0642\u062A \u062A\u0639\u062F\u0627\u062F \u067E\u06CC\u0627\u0645\u200C\u0647\u0627\u06CC \u0627\u0631\u0633\u0627\u0644\u06CC \u062A\u0644\u06AF\u0631\u0627\u0645 \u062F\u0631 \u06AF\u0631\u0648\u0647 \u06CC\u0627 \u0686\u062A \u0627\u0633\u062A \u0648 \u0627\u0631\u062A\u0628\u0627\u0637\u06CC \u0628\u0627 \u062F\u06CC\u062A\u0627\u0628\u06CC\u0633 D1 \u06A9\u0644\u0627\u062F\u0641\u0644\u0631 \u0646\u062F\u0627\u0631\u062F." : "\u0628\u0631\u0627\u06CC \u0628\u0631\u0631\u0633\u06CC \u0633\u0644\u0627\u0645\u062A \u06A9\u0644\u06CC \u0633\u0631\u0648\u06CC\u0633 \u0645\u06CC\u200C\u062A\u0648\u0627\u0646\u06CC\u062F \u0627\u0632 \u062F\u0627\u0634\u0628\u0648\u0631\u062F \u0648\u0628 \u0627\u0633\u062A\u0641\u0627\u062F\u0647 \u06A9\u0646\u06CC\u062F.");
  try {
    await tg.sendMessage(primaryAdminId, alertText, { disable_web_page_preview: true });
  } catch (sendErr) {
    console.error("Failed to send error notification to admin:", sendErr);
  }
}
function renderDashboardHtml(url, env, d1Status, tablesCount, tables, tgStatus) {
  const isD1Ok = d1Status === "ready";
  const isTgOk = tgStatus.startsWith("ok");
  const botUsername = env.BOT_USERNAME || "facelesscahtbot";
  const channelUrl = "https://t.me/vpnclashfa";
  const badge = (status, textOk, textFail) => status ? `<span class="badge badge-success">\u{1F7E2} ${textOk}</span>` : `<span class="badge badge-danger">\u{1F534} ${textFail}</span>`;
  return `<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>\u062F\u0627\u0634\u0628\u0648\u0631\u062F \u0645\u062F\u06CC\u0631\u06CC\u062A \u0631\u0628\u0627\u062A \u067E\u06CC\u0627\u0645 \u0646\u0627\u0634\u0646\u0627\u0633 (Faceless)</title>
  <style>
    :root {
      --bg: #0d1117;
      --card-bg: rgba(22, 27, 34, 0.85);
      --border: #30363d;
      --primary: #2f81f7;
      --primary-hover: #388bfd;
      --success: #238636;
      --danger: #da3633;
      --warning: #d29922;
      --text: #c9d1d9;
      --text-bright: #f0f6fc;
      --code-bg: #161b22;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, 'Vazirmatn', 'Segoe UI', Roboto, Tahoma, sans-serif; }
    body { background: radial-gradient(circle at top right, #1f2937, #0d1117); color: var(--text); padding: 24px; min-height: 100vh; line-height: 1.6; }
    .container { max-width: 960px; margin: 0 auto; }
    header { text-align: center; margin-bottom: 32px; padding: 20px 0; border-bottom: 1px solid var(--border); }
    h1 { font-size: 1.9rem; color: var(--text-bright); margin-bottom: 8px; }
    p.subtitle { color: #8b949e; font-size: 1rem; }
    
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 18px; margin-bottom: 24px; }
    .card { background: var(--card-bg); border: 1px solid var(--border); border-radius: 12px; padding: 20px; backdrop-filter: blur(10px); box-shadow: 0 4px 12px rgba(0,0,0,0.2); }
    .card h2 { font-size: 1.15rem; color: var(--text-bright); margin-bottom: 14px; display: flex; align-items: center; gap: 8px; }
    
    .badge { display: inline-flex; align-items: center; gap: 4px; padding: 4px 10px; border-radius: 20px; font-size: 0.85rem; font-weight: bold; }
    .badge-success { background: rgba(35, 134, 54, 0.2); color: #3fb950; border: 1px solid #238636; }
    .badge-danger { background: rgba(218, 54, 51, 0.2); color: #f85149; border: 1px solid #da3633; }
    
    .btn { display: inline-flex; align-items: center; justify-content: center; gap: 8px; padding: 10px 16px; border-radius: 8px; text-decoration: none; font-size: 0.95rem; font-weight: 600; cursor: pointer; border: 1px solid transparent; transition: all 0.2s; text-align: center; width: 100%; margin-bottom: 10px; }
    .btn-primary { background: var(--primary); color: #fff; }
    .btn-primary:hover { background: var(--primary-hover); }
    .btn-success { background: #238636; color: #fff; }
    .btn-success:hover { background: #2ea043; }
    .btn-warning { background: #9e6a03; color: #fff; }
    .btn-warning:hover { background: #bb8009; }
    .btn-danger { background: #da3633; color: #fff; }
    .btn-danger:hover { background: #f85149; }
    .btn-outline { background: transparent; border-color: var(--border); color: var(--text); }
    .btn-outline:hover { background: #21262d; border-color: #8b949e; color: #fff; }
    
    table { width: 100%; border-collapse: collapse; margin-top: 10px; font-size: 0.9rem; }
    th, td { padding: 10px 12px; text-align: right; border-bottom: 1px solid var(--border); }
    th { color: #8b949e; font-weight: 600; }
    code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px; font-family: ui-monospace, monospace; color: #79c0ff; font-size: 0.85rem; }
    
    .channel-box { background: linear-gradient(135deg, rgba(47,129,247,0.15), rgba(35,134,54,0.15)); border: 1px solid #388bfd; border-radius: 12px; padding: 18px; text-align: center; margin-bottom: 24px; }
    .channel-box a { color: #58a6ff; font-weight: bold; text-decoration: none; font-size: 1.1rem; }
    
    footer { text-align: center; color: #6e7681; font-size: 0.85rem; margin-top: 36px; padding-top: 16px; border-top: 1px solid var(--border); }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>\u{1F916} \u06A9\u0646\u062A\u0631\u0644\u200C\u067E\u0646\u0644 \u0645\u062F\u06CC\u0631\u06CC\u062A \u0631\u0628\u0627\u062A \u062A\u0644\u06AF\u0631\u0627\u0645 Faceless</h1>
      <p class="subtitle">\u0645\u06CC\u0632\u0628\u0627\u0646\u06CC \u067E\u0627\u06CC\u062F\u0627\u0631 \u0628\u0631 \u0631\u0648\u06CC Cloudflare Workers \u0648 \u067E\u0627\u06CC\u06AF\u0627\u0647\u200C\u062F\u0627\u062F\u0647 \u062F\u0648\u0642\u0644\u0648\u06CC Cloudflare D1</p>
    </header>

    <div class="channel-box">
      <p style="margin-bottom: 8px;">\u{1F4E2} <b>\u06A9\u0627\u0646\u0627\u0644 \u0631\u0633\u0645\u06CC \u0648 \u0627\u0637\u0644\u0627\u0639\u200C\u0631\u0633\u0627\u0646\u06CC:</b></p>
      <a href="${channelUrl}" target="_blank">\u0639\u0636\u0648\u06CC\u062A \u062F\u0631 \u06A9\u0627\u0646\u0627\u0644 \u062A\u0644\u06AF\u0631\u0627\u0645 @vpnclashfa \u2197\uFE0F</a>
    </div>

    <div class="grid">
      <!-- \u06A9\u0627\u0631\u062A \u0648\u0636\u0639\u06CC\u062A \u0633\u06CC\u0633\u062A\u0645 -->
      <div class="card">
        <h2>\u{1F4CA} \u0648\u0636\u0639\u06CC\u062A \u0644\u062D\u0638\u0647\u200C\u0627\u06CC \u0633\u0631\u0648\u06CC\u0633\u200C\u0647\u0627</h2>
        <table style="margin-top: 0;">
          <tr>
            <td>\u0633\u0631\u0648\u0631 \u0648\u0631\u06A9\u0631:</td>
            <td>${badge(true, "\u0622\u0646\u0644\u0627\u06CC\u0646 \u0648 \u0641\u0639\u0627\u0644", "\u063A\u06CC\u0631\u0641\u0639\u0627\u0644")}</td>
          </tr>
          <tr>
            <td>\u067E\u0627\u06CC\u06AF\u0627\u0647\u200C\u062F\u0627\u062F\u0647 D1:</td>
            <td>${badge(isD1Ok, isD1Ok ? `\u0622\u0645\u0627\u062F\u0647 (${tablesCount} \u062C\u062F\u0648\u0644)` : d1Status, "\u0645\u062A\u0635\u0644 \u0646\u06CC\u0633\u062A")}</td>
          </tr>
          <tr>
            <td>\u06A9\u0644\u0627\u06CC\u0646\u062A \u062A\u0644\u06AF\u0631\u0627\u0645:</td>
            <td>${badge(isTgOk, tgStatus, "\u062E\u0637\u0627\u06CC \u0627\u0631\u062A\u0628\u0627\u0637")}</td>
          </tr>
          <tr>
            <td>\u0631\u0628\u0627\u062A \u0647\u062F\u0641:</td>
            <td><code>@${botUsername}</code></td>
          </tr>
        </table>
      </div>

      <!-- \u06A9\u0627\u0631\u062A \u0639\u0645\u0644\u06CC\u0627\u062A \u0633\u0631\u06CC\u0639 \u0631\u0627\u0647\u200C\u0627\u0646\u062F\u0627\u0632\u06CC -->
      <div class="card">
        <h2>\u26A1\uFE0F \u0627\u0642\u062F\u0627\u0645\u0627\u062A \u0633\u0631\u06CC\u0639 \u0645\u062F\u06CC\u0631\u06CC\u062A\u06CC</h2>
        <a class="btn btn-success" href="/setup" target="_blank" style="padding: 14px; font-size: 1.05rem;">\u{1F680} \u0631\u0627\u0647\u200C\u0627\u0646\u062F\u0627\u0632\u06CC \u06A9\u0627\u0645\u0644 \u0648 \u06CC\u06A9\u067E\u0627\u0631\u0686\u0647 \u0631\u0628\u0627\u062A (/setup)</a>
        <p style="font-size: 0.8rem; color: #8b949e; margin-top: -4px; margin-bottom: 12px; text-align: center;">\u0647\u0645\u06AF\u0627\u0645\u200C\u0633\u0627\u0632\u06CC \u062F\u06CC\u062A\u0627\u0628\u06CC\u0633 D1\u060C \u0641\u0639\u0627\u0644\u200C\u0633\u0627\u0632\u06CC \u0648\u0628\u200C\u0647\u0648\u06A9 \u0648 \u062B\u0628\u062A \u0645\u0646\u0648\u06CC \u062F\u0633\u062A\u0648\u0631\u0627\u062A \u062A\u0644\u06AF\u0631\u0627\u0645 \u0628\u0627 \u06CC\u06A9 \u06A9\u0644\u06CC\u06A9</p>
        <a class="btn btn-outline" href="/diagnose" target="_blank">\u{1FA7A} \u06AF\u0632\u0627\u0631\u0634 \u062A\u0634\u062E\u06CC\u0635\u06CC \u0648 \u0633\u0644\u0627\u0645\u062A (/diagnose)</a>
      </div>
    </div>

    <!-- \u0631\u0627\u0647\u0646\u0645\u0627\u06CC \u0645\u062A\u063A\u06CC\u0631\u0647\u0627\u06CC \u0645\u062D\u06CC\u0637\u06CC \u0628\u0631\u0627\u06CC \u062E\u0648\u062F\u06A9\u0627\u0631\u0633\u0627\u0632\u06CC -->
    <div class="card" style="margin-bottom: 24px;">
      <h2>\u{1F511} \u0631\u0627\u0647\u0646\u0645\u0627\u06CC \u0645\u062A\u063A\u06CC\u0631\u0647\u0627 \u0648 \u0628\u0627\u06CC\u0646\u062F\u06CC\u0646\u06AF\u200C\u0647\u0627\u06CC \u06A9\u0644\u0627\u062F\u0641\u0644\u0631 (Automation Reference)</h2>
      <p style="font-size: 0.9rem; color: #8b949e; margin-bottom: 12px;">
        \u0628\u0631\u0627\u06CC \u0627\u0633\u062A\u0642\u0631\u0627\u0631 \u062E\u0648\u062F\u06A9\u0627\u0631 \u06CC\u0627 \u0627\u0636\u0627\u0641\u0647 \u06A9\u0631\u062F\u0646 \u0645\u062A\u063A\u06CC\u0631\u0647\u0627 \u062F\u0631 \u067E\u0646\u0644 Cloudflare (\u0645\u0633\u06CC\u0631 <code>Workers & Pages &gt; faceless &gt; Settings &gt; Variables &amp; Secrets</code>) \u0627\u0632 \u062C\u062F\u0648\u0644 \u0632\u06CC\u0631 \u0627\u0633\u062A\u0641\u0627\u062F\u0647 \u06A9\u0646\u06CC\u062F:
      </p>
      <table>
        <thead>
          <tr>
            <th>\u0646\u0648\u0639 \u062A\u0646\u0638\u06CC\u0645</th>
            <th>\u0646\u0627\u0645 \u0645\u062A\u063A\u06CC\u0631 (Variable Name)</th>
            <th>\u0648\u0636\u0639\u06CC\u062A \u0641\u0639\u0644\u06CC</th>
            <th>\u062A\u0648\u0636\u06CC\u062D\u0627\u062A \u0648 \u06A9\u0627\u0631\u0628\u0631\u062F</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><b>D1 Database Binding</b></td>
            <td><code>DB</code> \u06CC\u0627 <code>D1_DATABASE_DB</code></td>
            <td>${badge(!!env.DB || !!env.D1_DATABASE_DB, "\u0628\u0627\u06CC\u0646\u062F \u0634\u062F\u0647", "\u0628\u0627\u06CC\u0646\u062F \u0646\u0634\u062F\u0647")}</td>
            <td>\u0627\u0631\u062A\u0628\u0627\u0637 \u0628\u0627 \u062F\u06CC\u062A\u0627\u0628\u06CC\u0633 SQLite \u06A9\u0644\u0627\u062F\u0641\u0644\u0631 \u0628\u0631\u0627\u06CC \u0630\u062E\u06CC\u0631\u0647 \u062D\u0633\u0627\u0628\u200C\u0647\u0627 \u0648 \u0646\u06AF\u0627\u0634\u062A \u067E\u06CC\u0627\u0645\u200C\u0647\u0627</td>
          </tr>
          <tr>
            <td><b>Secret</b></td>
            <td><code>BOT_TOKEN</code></td>
            <td>${badge(!!env.BOT_TOKEN, "\u062A\u0646\u0638\u06CC\u0645 \u0634\u062F\u0647", "\u062E\u0627\u0644\u06CC")}</td>
            <td>\u062A\u0648\u06A9\u0646 \u0631\u0633\u0645\u06CC \u062F\u0631\u06CC\u0627\u0641\u062A\u06CC \u0627\u0632 BotFather \u062A\u0644\u06AF\u0631\u0627\u0645</td>
          </tr>
          <tr>
            <td><b>Secret</b></td>
            <td><code>WEBHOOK_SECRET</code></td>
            <td>${badge(!!env.WEBHOOK_SECRET, "\u062A\u0646\u0638\u06CC\u0645 \u0634\u062F\u0647", "\u062E\u0627\u0644\u06CC")}</td>
            <td>\u06A9\u0644\u06CC\u062F \u0627\u0645\u0646\u06CC\u062A\u06CC \u0647\u062F\u0631 X-Telegram-Bot-Api-Secret-Token \u062C\u0647\u062A \u0645\u0642\u0627\u0628\u0644\u0647 \u0628\u0627 \u062D\u0645\u0644\u0627\u062A \u062C\u0639\u0644\u06CC</td>
          </tr>
          <tr>
            <td><b>Secret</b></td>
            <td><code>SECRET_SALT</code></td>
            <td>${badge(!!env.SECRET_SALT, "\u062A\u0646\u0638\u06CC\u0645 \u0634\u062F\u0647", "\u062E\u0627\u0644\u06CC")}</td>
            <td>\u0631\u0634\u062A\u0647 \u0647\u0634\u06CC\u0646\u06AF \u0631\u0645\u0632\u0646\u06AF\u0627\u0631\u06CC \u0628\u0631\u0627\u06CC \u063A\u06CC\u0631\u0642\u0627\u0628\u0644\u200C\u0631\u062F\u06CC\u0627\u0628\u06CC \u06A9\u0631\u062F\u0646 \u0622\u06CC\u062F\u06CC\u200C\u0647\u0627\u06CC \u0639\u062F\u062F\u06CC \u062A\u0644\u06AF\u0631\u0627\u0645</td>
          </tr>
          <tr>
            <td><b>Secret</b></td>
            <td><code>AES_KEY</code></td>
            <td>${badge(!!env.AES_KEY, "\u062A\u0646\u0638\u06CC\u0645 \u0634\u062F\u0647", "\u062E\u0627\u0644\u06CC")}</td>
            <td>\u06A9\u0644\u06CC\u062F \u0631\u0645\u0632\u0646\u06AF\u0627\u0631\u06CC \u062F\u0648\u0637\u0631\u0641\u0647 AES \u062C\u0647\u062A \u062D\u0641\u0638 \u0627\u0645\u0646\u06CC\u062A \u0622\u06CC\u062F\u06CC \u062A\u0644\u06AF\u0631\u0627\u0645 \u06A9\u0627\u0631\u0628\u0631\u0627\u0646</td>
          </tr>
          <tr>
            <td><b>Variable</b></td>
            <td><code>BOT_USERNAME</code></td>
            <td>${badge(!!env.BOT_USERNAME, env.BOT_USERNAME || "", "\u062E\u0627\u0644\u06CC")}</td>
            <td>\u0646\u0627\u0645 \u06A9\u0627\u0631\u0628\u0631\u06CC \u0631\u0628\u0627\u062A \u0628\u062F\u0648\u0646 @ (\u0645\u062B\u0644\u0627\u064B <code>${botUsername}</code>)</td>
          </tr>
          <tr>
            <td><b>Variable</b></td>
            <td><code>ADMIN_IDS</code></td>
            <td>${badge(!!env.ADMIN_IDS, env.ADMIN_IDS ? "\u062A\u0646\u0638\u06CC\u0645 \u0634\u062F\u0647" : "\u062E\u0627\u0644\u06CC", "\u062E\u0627\u0644\u06CC")}</td>
            <td>\u0634\u0646\u0627\u0633\u0647 \u0639\u062F\u062F\u06CC \u062A\u0644\u06AF\u0631\u0627\u0645 \u0627\u062F\u0645\u06CC\u0646 \u0627\u0635\u0644\u06CC \u062C\u0647\u062A \u062F\u0631\u06CC\u0627\u0641\u062A \u0631\u06CC\u067E\u0648\u0631\u062A\u200C\u0647\u0627 \u0648 \u0647\u0634\u062F\u0627\u0631\u0647\u0627\u06CC \u0633\u0642\u0641 \u06A9\u0644\u0627\u062F\u0641\u0644\u0631</td>
          </tr>
        </tbody>
      </table>
    </div>

    <div style="text-align: center;">
      <a class="btn btn-primary" style="max-width: 300px; display: inline-flex;" href="https://t.me/${botUsername}" target="_blank">\u{1F916} \u0648\u0631\u0648\u062F \u0648 \u0627\u0633\u062A\u0627\u0631\u062A \u0631\u0628\u0627\u062A \u062F\u0631 \u062A\u0644\u06AF\u0631\u0627\u0645</a>
    </div>

    <footer>
      \u0633\u06CC\u0633\u062A\u0645 \u067E\u06CC\u0627\u0645 \u0646\u0627\u0634\u0646\u0627\u0633 \u067E\u06CC\u0634\u0631\u0641\u062A\u0647 Faceless | \u0645\u062D\u0627\u0641\u0638\u062A \u06A9\u0627\u0645\u0644 \u0627\u0632 \u062D\u0631\u06CC\u0645 \u062E\u0635\u0648\u0635\u06CC
    </footer>
  </div>
</body>
</html>`;
}
function renderSetupSuccessHtml(url, botUsername, tablesCount, webhookStatus, commandsStatus) {
  return `<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>\u0631\u0627\u0647\u200C\u0627\u0646\u062F\u0627\u0632\u06CC \u06A9\u0627\u0645\u0644 \u0648 \u0645\u0648\u0641\u0642 \u0631\u0628\u0627\u062A Faceless</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, 'Vazirmatn', 'Segoe UI', Roboto, Tahoma, sans-serif; }
    body { background: radial-gradient(circle at top right, #1f2937, #0d1117); color: #c9d1d9; padding: 24px; min-height: 100vh; display: flex; align-items: center; justify-content: center; line-height: 1.6; }
    .card { background: rgba(22, 27, 34, 0.9); border: 1px solid #30363d; border-radius: 14px; padding: 32px; max-width: 580px; width: 100%; box-shadow: 0 8px 24px rgba(0,0,0,0.3); text-align: center; }
    h1 { color: #3fb950; font-size: 1.8rem; margin-bottom: 12px; }
    p.desc { color: #8b949e; font-size: 0.95rem; margin-bottom: 24px; }
    .status-list { background: #161b22; border: 1px solid #30363d; border-radius: 10px; padding: 18px; text-align: right; margin-bottom: 28px; }
    .status-item { display: flex; align-items: center; gap: 10px; margin-bottom: 10px; font-size: 0.95rem; }
    .status-item:last-child { margin-bottom: 0; }
    .btn { display: inline-flex; align-items: center; justify-content: center; gap: 8px; padding: 12px 20px; border-radius: 8px; text-decoration: none; font-size: 1rem; font-weight: 600; cursor: pointer; transition: all 0.2s; }
    .btn-primary { background: #2f81f7; color: #fff; }
    .btn-primary:hover { background: #388bfd; }
    .btn-outline { background: transparent; border: 1px solid #30363d; color: #c9d1d9; }
    .btn-outline:hover { background: #21262d; color: #fff; }
    .actions { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
    code { background: #21262d; padding: 2px 6px; border-radius: 4px; color: #79c0ff; font-size: 0.85rem; }
  </style>
</head>
<body>
  <div class="card">
    <h1>\u{1F389} \u0631\u0627\u0647\u200C\u0627\u0646\u062F\u0627\u0632\u06CC \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u06A9\u0627\u0645\u0644 \u0627\u0646\u062C\u0627\u0645 \u0634\u062F!</h1>
    <p class="desc">\u062A\u0645\u0627\u0645\u06CC \u067E\u06CC\u0634\u200C\u0646\u06CC\u0627\u0632\u0647\u0627\u06CC \u0631\u0628\u0627\u062A \u0641\u06CC\u0633\u0644\u0633 \u062F\u0631 \u06CC\u06A9 \u0645\u0631\u062D\u0644\u0647 \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u0641\u0639\u0627\u0644 \u0648 \u0647\u0645\u0627\u0647\u0646\u06AF \u0634\u062F\u0646\u062F.</p>
    
    <div class="status-list">
      <div class="status-item">
        <span>\u{1F7E2}</span>
        <div><b>\u067E\u0627\u06CC\u06AF\u0627\u0647\u200C\u062F\u0627\u062F\u0647 \u0627\u0628\u0631\u06CC Cloudflare D1:</b> \u062A\u0645\u0627\u0645\u06CC ${tablesCount} \u062C\u062F\u0648\u0644 \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u0627\u06CC\u062C\u0627\u062F \u0648 \u0622\u0645\u0627\u062F\u0647 \u0634\u062F\u0646\u062F.</div>
      </div>
      <div class="status-item">
        <span>\u{1F7E2}</span>
        <div><b>\u0648\u0628\u200C\u0647\u0648\u06A9 \u0631\u0633\u0645\u06CC \u062A\u0644\u06AF\u0631\u0627\u0645:</b> \u0641\u0639\u0627\u0644 \u0634\u062F (${webhookStatus === "ok" ? "\u0622\u0645\u0627\u062F\u0647 \u062F\u0631\u06CC\u0627\u0641\u062A \u067E\u06CC\u0627\u0645\u200C\u0647\u0627" : webhookStatus})</div>
      </div>
      <div class="status-item">
        <span>\u{1F7E2}</span>
        <div><b>\u0645\u0646\u0648\u06CC \u062F\u0633\u062A\u0648\u0631\u0627\u062A \u0641\u0627\u0631\u0633\u06CC:</b> \u062B\u0628\u062A \u0634\u062F (\u0634\u0627\u0645\u0644 \u062F\u0633\u062A\u0648\u0631 \u0627\u062A\u0635\u0627\u0644 \u0628\u0647 \u06AF\u0631\u0648\u0647 <code>/connect</code>).</div>
      </div>
    </div>

    <div class="actions">
      <a class="btn btn-primary" href="https://t.me/${botUsername}" target="_blank">\u{1F916} \u0628\u0627\u0632 \u06A9\u0631\u062F\u0646 \u0631\u0628\u0627\u062A \u062F\u0631 \u062A\u0644\u06AF\u0631\u0627\u0645</a>
      <a class="btn btn-outline" href="/">\u{1F3E0} \u0628\u0627\u0632\u06AF\u0634\u062A \u0628\u0647 \u062F\u0627\u0634\u0628\u0648\u0631\u062F</a>
    </div>
  </div>
</body>
</html>`;
}
function isAuthorized(request, url, env) {
  if (!env.WEBHOOK_SECRET)
    return true;
  const secretParam = url.searchParams.get("secret");
  if (secretParam && secretParam === env.WEBHOOK_SECRET)
    return true;
  const headerSecret = request.headers.get("X-Setup-Secret");
  if (headerSecret && headerSecret === env.WEBHOOK_SECRET)
    return true;
  const authHeader = request.headers.get("Authorization");
  if (authHeader && authHeader === `Bearer ${env.WEBHOOK_SECRET}`)
    return true;
  return false;
}
var src_default = {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);
    const d1 = env.DB || env.D1_DATABASE_DB;
    const tg = env.__mockTg || new TelegramClient(env.BOT_TOKEN);
    if (request.method === "GET" && url.pathname === "/health") {
      return new Response(
        JSON.stringify({
          status: "ok",
          service: "Faceless Anonymous Telegram Bot",
          runtime: "Cloudflare Workers + D1",
          uptime: "100%"
        }),
        { headers: { "Content-Type": "application/json" } }
      );
    }
    if (request.method === "GET" && url.pathname === "/") {
      let d1Status = "not_bound";
      let tables = [];
      if (d1) {
        try {
          const db = new Database(d1);
          tables = await db.getExistingTables();
          d1Status = tables.includes("users") ? "ready" : "tables_missing_open_/init-db";
        } catch (e) {
          d1Status = `error: ${e?.message}`;
        }
      }
      let tgStatus = "unknown";
      try {
        const me = await tg.getMe();
        tgStatus = `ok: @${me.username}`;
      } catch (e) {
        tgStatus = `error: ${e?.message}`;
      }
      const html = renderDashboardHtml(url, env, d1Status, tables.length, tables, tgStatus);
      return new Response(html, {
        headers: { "Content-Type": "text/html; charset=utf-8" }
      });
    }
    if (request.method === "GET" && (url.pathname === "/setup" || url.pathname === "/init" || url.pathname === "/init-db")) {
      if (env.WEBHOOK_SECRET && !isAuthorized(request, url, env)) {
        return new Response(
          JSON.stringify({
            ok: false,
            error: "\u062F\u0633\u062A\u0631\u0633\u06CC \u063A\u06CC\u0631\u0645\u062C\u0627\u0632! \u0644\u0637\u0641\u0627\u064B \u06A9\u0644\u06CC\u062F \u0627\u0645\u0646\u06CC\u062A\u06CC \u0648\u0628\u200C\u0647\u0648\u06A9 \u0631\u0627 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F: /setup?secret=YOUR_WEBHOOK_SECRET"
          }),
          { status: 401, headers: { "Content-Type": "application/json; charset=utf-8" } }
        );
      }
      if (!d1) {
        return new Response(
          JSON.stringify({
            ok: false,
            error: "\u062F\u06CC\u062A\u0627\u0628\u06CC\u0633 D1 \u0628\u0647 \u0648\u0631\u06A9\u0631 \u0645\u062A\u0635\u0644 \u0646\u0634\u062F\u0647 \u0627\u0633\u062A. \u0645\u0637\u0645\u0626\u0646 \u0634\u0648\u06CC\u062F \u062F\u0631 \u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u0648\u0631\u06A9\u0631 (Settings -> Bindings) \u0646\u0627\u0645 \u0645\u062A\u063A\u06CC\u0631 DB \u06CC\u0627 D1_DATABASE_DB \u062A\u0646\u0638\u06CC\u0645 \u0634\u062F\u0647 \u0628\u0627\u0634\u062F."
          }),
          { status: 500, headers: { "Content-Type": "application/json; charset=utf-8" } }
        );
      }
      try {
        const db = new Database(d1);
        const tables = await db.initTables(false);
        let webhookStatus = "ok";
        try {
          const webhookUrl = `${url.origin}/webhook`;
          await tg.setWebhook(webhookUrl, env.WEBHOOK_SECRET || "");
        } catch (whErr) {
          webhookStatus = `warning: ${whErr?.message || whErr}`;
        }
        let commandsStatus = "ok";
        try {
          await tg.setMySettings({
            has_topics_enabled: true,
            has_topic_sidebar: true,
            allows_users_to_create_topics: false
          });
          const userCommands = [
            { command: "start", description: "\u0634\u0631\u0648\u0639 \u0648 \u062F\u0631\u06CC\u0627\u0641\u062A \u0644\u06CC\u0646\u06A9 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC" },
            { command: "menu", description: "\u0628\u0627\u0632 \u06A9\u0631\u062F\u0646 \u0645\u0646\u0648\u06CC \u0627\u0635\u0644\u06CC" },
            { command: "mylink", description: "\u0645\u062F\u06CC\u0631\u06CC\u062A \u0648 \u062F\u0631\u06CC\u0627\u0641\u062A \u0644\u06CC\u0646\u06A9 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC" },
            { command: "random", description: "\u0634\u0631\u0648\u0639 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC \u0646\u0627\u0634\u0646\u0627\u0633" },
            { command: "next", description: "\u0647\u0645\u200C\u0635\u062D\u0628\u062A \u0628\u0639\u062F\u06CC \u062F\u0631 \u0686\u062A \u062A\u0635\u0627\u062F\u0641\u06CC" },
            { command: "resume", description: "\u0627\u062F\u0627\u0645\u0647 \u0622\u062E\u0631\u06CC\u0646 \u06AF\u0641\u062A\u06AF\u0648" },
            { command: "contacts", description: "\u0645\u0634\u0627\u0647\u062F\u0647 \u0648 \u0645\u062F\u06CC\u0631\u06CC\u062A \u0645\u062E\u0627\u0637\u0628\u06CC\u0646" },
            { command: "settings", description: "\u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u06A9\u0627\u0631\u0628\u0631\u06CC \u0648 \u0641\u06CC\u0644\u062A\u0631\u0647\u0627" },
            { command: "cancel", description: "\u0644\u063A\u0648 \u0639\u0645\u0644\u06CC\u0627\u062A \u06CC\u0627 \u067E\u0627\u06CC\u0627\u0646 \u0686\u062A" },
            { command: "help", description: "\u0631\u0627\u0647\u0646\u0645\u0627 \u0648 \u0627\u0635\u0648\u0644 \u0627\u0645\u0646\u06CC\u062A" }
          ];
          await tg.setMyCommands(userCommands, { type: "all_private_chats" });
          const adminIds = (env.ADMIN_IDS || "").split(",").map((s) => s.trim()).filter(Boolean);
          for (const aid of adminIds) {
            const numId = parseInt(aid, 10);
            if (!isNaN(numId)) {
              await tg.setMyCommands(
                [...userCommands, { command: "admin", description: "\u067E\u0646\u0644 \u0645\u062F\u06CC\u0631\u06CC\u062A \u0627\u062F\u0645\u06CC\u0646" }],
                { type: "chat", chat_id: numId }
              ).catch(() => {
              });
            }
          }
        } catch (cmdErr) {
          commandsStatus = `warning: ${cmdErr?.message || cmdErr}`;
        }
        const isJson = url.searchParams.get("format") === "json" || request.headers.get("Accept")?.includes("application/json");
        if (isJson) {
          return new Response(
            JSON.stringify(
              {
                ok: true,
                message: "\u062A\u0645\u0627\u0645\u06CC \u0628\u062E\u0634\u200C\u0647\u0627 (\u062F\u06CC\u062A\u0627\u0628\u06CC\u0633 D1\u060C \u0648\u0628\u200C\u0647\u0648\u06A9 \u0648 \u062F\u0633\u062A\u0648\u0631\u0627\u062A \u062A\u0644\u06AF\u0631\u0627\u0645) \u0628\u0627 \u0645\u0648\u0641\u0642\u06CC\u062A \u0631\u0627\u0647\u200C\u0627\u0646\u062F\u0627\u0632\u06CC \u0648 \u0647\u0645\u06AF\u0627\u0645 \u0634\u062F\u0646\u062F!",
                d1_tables_count: tables.length,
                webhook: webhookStatus,
                commands: commandsStatus
              },
              null,
              2
            ),
            { status: 200, headers: { "Content-Type": "application/json; charset=utf-8" } }
          );
        }
        let botUsername = env.BOT_USERNAME || "facelesscahtbot";
        try {
          const me = await tg.getMe();
          if (me.username)
            botUsername = me.username;
        } catch {
        }
        const setupHtml = renderSetupSuccessHtml(url, botUsername, tables.length, webhookStatus, commandsStatus);
        return new Response(setupHtml, {
          status: 200,
          headers: { "Content-Type": "text/html; charset=utf-8" }
        });
      } catch (e) {
        await reportSystemErrorToAdmin(env, tg, e, { source: "Unified Setup" });
        return new Response(
          JSON.stringify({ ok: false, error: e?.message || e }),
          { status: 500, headers: { "Content-Type": "application/json; charset=utf-8" } }
        );
      }
    }
    if (request.method === "GET" && url.pathname === "/diagnose") {
      const authorized = isAuthorized(request, url, env);
      let d1Status = "not_bound";
      let tables = [];
      if (d1) {
        try {
          const db = new Database(d1);
          tables = await db.getExistingTables();
          d1Status = tables.includes("users") ? "ready" : "tables_missing_open_/setup";
        } catch (e) {
          d1Status = `error: ${e?.message}`;
        }
      }
      let tgStatus = "unknown";
      try {
        const me = await tg.getMe();
        tgStatus = `ok: @${me.username}`;
      } catch (e) {
        tgStatus = `error: ${e?.message}`;
      }
      if (!authorized) {
        return new Response(
          JSON.stringify(
            {
              status: "ok",
              d1_status: d1Status,
              tables_count: tables.length,
              telegram_api: tgStatus,
              authenticated: false,
              hint: "\u0628\u0631\u0627\u06CC \u0645\u0634\u0627\u0647\u062F\u0647 \u0648\u0636\u0639\u06CC\u062A \u06A9\u0627\u0645\u0644 \u0645\u062A\u063A\u06CC\u0631\u0647\u0627\u060C \u067E\u0627\u0631\u0627\u0645\u062A\u0631 secret \u0631\u0627 \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646\u06CC\u062F: /diagnose?secret=YOUR_WEBHOOK_SECRET"
            },
            null,
            2
          ),
          { headers: { "Content-Type": "application/json; charset=utf-8" } }
        );
      }
      return new Response(
        JSON.stringify(
          {
            d1_binding: d1 ? env.DB ? "DB" : "D1_DATABASE_DB" : "MISSING",
            d1_status: d1Status,
            tables_count: tables.length,
            tables,
            bot_token: env.BOT_TOKEN ? "SET" : "MISSING",
            telegram_api: tgStatus,
            secret_salt: env.SECRET_SALT ? "SET" : "MISSING",
            aes_key: env.AES_KEY ? "SET" : "MISSING",
            webhook_secret: env.WEBHOOK_SECRET ? "SET" : "MISSING",
            admin_ids_count: (env.ADMIN_IDS || "").split(",").filter(Boolean).length,
            admin_ids_set: !!env.ADMIN_IDS,
            bot_username: env.BOT_USERNAME || "NOT_SET",
            authenticated: true
          },
          null,
          2
        ),
        { headers: { "Content-Type": "application/json; charset=utf-8" } }
      );
    }
    if (request.method === "GET" && url.pathname === "/init-commands") {
      if (env.WEBHOOK_SECRET && !isAuthorized(request, url, env)) {
        return new Response("Unauthorized", { status: 401 });
      }
      await tg.setMyCommands([
        { command: "start", description: "\u0634\u0631\u0648\u0639 \u0648 \u062F\u0631\u06CC\u0627\u0641\u062A \u0644\u06CC\u0646\u06A9 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC" },
        { command: "menu", description: "\u0628\u0627\u0632 \u06A9\u0631\u062F\u0646 \u0645\u0646\u0648\u06CC \u0627\u0635\u0644\u06CC" },
        { command: "mylink", description: "\u0645\u062F\u06CC\u0631\u06CC\u062A \u0648 \u062F\u0631\u06CC\u0627\u0641\u062A \u0644\u06CC\u0646\u06A9 \u0627\u062E\u062A\u0635\u0627\u0635\u06CC" },
        { command: "contacts", description: "\u0645\u0634\u0627\u0647\u062F\u0647 \u0648 \u0645\u062F\u06CC\u0631\u06CC\u062A \u0645\u062E\u0627\u0637\u0628\u06CC\u0646" },
        { command: "settings", description: "\u062A\u0646\u0638\u06CC\u0645\u0627\u062A \u0644\u0642\u0628\u060C \u0633\u0631\u0628\u0631\u06AF \u0648 \u0641\u06CC\u0644\u062A\u0631\u0647\u0627" },
        { command: "connect", description: "\u0627\u062A\u0635\u0627\u0644 \u0631\u0628\u0627\u062A \u0628\u0647 \u06AF\u0631\u0648\u0647 \u062A\u0627\u067E\u06CC\u06A9\u200C\u062F\u0627\u0631" },
        { command: "help", description: "\u0631\u0627\u0647\u0646\u0645\u0627 \u0648 \u0627\u0635\u0648\u0644 \u0627\u0645\u0646\u06CC\u062A" }
      ]);
      return new Response("Commands initialized successfully!", { status: 200 });
    }
    if (request.method === "GET" && url.pathname === "/setup-webhook") {
      if (env.WEBHOOK_SECRET && !isAuthorized(request, url, env)) {
        return new Response("Unauthorized", { status: 401 });
      }
      const webhookUrl = `${url.origin}/webhook`;
      const result = await tg.setWebhook(webhookUrl, env.WEBHOOK_SECRET || "");
      return new Response(JSON.stringify(result), { headers: { "Content-Type": "application/json" } });
    }
    if (request.method === "POST") {
      const isWebhookPath = url.pathname === "/webhook" || url.pathname === "/" || url.pathname === "";
      if (!isWebhookPath) {
        return new Response("Not Found", { status: 404 });
      }
      if (env.WEBHOOK_SECRET) {
        const receivedToken = request.headers.get("X-Telegram-Bot-Api-Secret-Token");
        if (!receivedToken || receivedToken !== env.WEBHOOK_SECRET) {
          console.warn("Unauthorized webhook request rejected.");
          return new Response("Unauthorized", { status: 403 });
        }
      }
      let update;
      try {
        update = await request.json();
      } catch (err) {
        return new Response("Bad Request", { status: 400 });
      }
      if (!d1) {
        console.error("Database D1 is not bound!");
        await reportSystemErrorToAdmin(env, tg, new Error("Database D1 binding is missing!"), {
          source: "Webhook DB Check",
          chatId: update.message?.chat?.id
        });
        return new Response("OK", { status: 200 });
      }
      const db = new Database(d1);
      if (update.update_id) {
        const alreadyDone = await db.isUpdateProcessed(update.update_id);
        if (alreadyDone) {
          return new Response("OK (duplicate)", { status: 200 });
        }
        await db.markUpdateProcessed(update.update_id);
      }
      const runner = (async () => {
        try {
          if (Math.random() < 0.02) {
            await db.cleanupExpiredRecords();
          }
          if (update.message) {
            if (update.message.chat.type === "private") {
              await handleMessage(update.message, env, db, tg);
            }
          } else if (update.callback_query) {
            await handleCallbackQuery(update.callback_query, env, db, tg);
          } else if (update.edited_message) {
            await handleEditedMessage(update.edited_message, env, db, tg);
          } else if (update.message_reaction) {
            await handleMessageReaction(update.message_reaction, env, db, tg);
          } else if (update.my_chat_member) {
            const mcm = update.my_chat_member;
            if (mcm.chat.type === "private") {
              const userHash = await hashUserId(mcm.from.id, env.SECRET_SALT);
              const newStatus = mcm.new_chat_member?.status;
              if (newStatus === "kicked" || newStatus === "left") {
                await db.setUserBotBlocked(userHash, true);
                await db.removeFromRandomQueue(userHash);
                await db.endRandomSession(userHash);
              } else if (newStatus === "member") {
                await db.setUserBotBlocked(userHash, false);
              }
            }
          } else if (update.inline_query) {
            const iq = update.inline_query;
            const userHash = await hashUserId(iq.from.id, env.SECRET_SALT);
            const user = await db.getUserByHash(userHash);
            const botUsername = env.BOT_USERNAME || "facelesscahtbot";
            if (user && user.is_banned === 0) {
              const isCustom = await db.getSetting(`custom_link:${userHash}`) === "1";
              const linkParam = isCustom ? user.link_token : `u_${user.link_token}`;
              const linkUrl = `https://t.me/${botUsername}?start=${linkParam}`;
              await tg.answerInlineQuery(iq.id, [
                {
                  type: "article",
                  id: `link_${user.id}`,
                  title: "\u{1F517} \u0627\u0631\u0633\u0627\u0644 \u0644\u06CC\u0646\u06A9 \u0646\u0627\u0634\u0646\u0627\u0633 \u0645\u0646",
                  description: "\u06A9\u0627\u0631\u062A \u062F\u0639\u0648\u062A \u067E\u06CC\u0627\u0645 \u0646\u0627\u0634\u0646\u0627\u0633 \u0631\u0627 \u062F\u0631 \u0627\u06CC\u0646 \u0686\u062A \u0627\u0631\u0633\u0627\u0644 \u06A9\u0646",
                  input_message_content: {
                    message_text: `\u{1F3AD} <b>\u0644\u06CC\u0646\u06A9 \u067E\u06CC\u0627\u0645 \u0646\u0627\u0634\u0646\u0627\u0633 \u0645\u0646 \u062F\u0631 Faceless</b>

\u0631\u0648\u06CC \u062F\u06A9\u0645\u0647 \u0632\u06CC\u0631 \u0628\u0632\u0646 \u0648 \u0647\u0631 \u062D\u0631\u0641\u06CC \u062F\u0627\u0631\u06CC \u06A9\u0627\u0645\u0644\u0627\u064B \u0646\u0627\u0634\u0646\u0627\u0633 \u0628\u0647\u0645 \u0628\u0641\u0631\u0633\u062A:`,
                    parse_mode: "HTML"
                  },
                  reply_markup: {
                    inline_keyboard: [[{ text: "\u{1F48C} \u0627\u0631\u0633\u0627\u0644 \u067E\u06CC\u0627\u0645 \u0646\u0627\u0634\u0646\u0627\u0633", url: linkUrl }]]
                  }
                }
              ]);
            } else {
              await tg.answerInlineQuery(iq.id, [], { cache_time: 5 });
            }
          }
        } catch (e) {
          console.error("Unhandled error in update processing:", e);
          await reportSystemErrorToAdmin(env, tg, e, {
            source: "Update Handler",
            chatId: update.message?.chat?.id || update.callback_query?.message?.chat?.id,
            userId: update.message?.from?.id || update.callback_query?.from?.id
          });
        }
      })();
      if (ctx && typeof ctx.waitUntil === "function") {
        ctx.waitUntil(runner);
      } else {
        await runner;
      }
      return new Response("OK", { status: 200 });
    }
    return new Response("Not Found", { status: 404 });
  }
};
export {
  src_default as default
};
