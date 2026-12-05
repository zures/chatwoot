# Chatwoot Lite — Kiến trúc & Thiết kế Chi tiết cho Cloudflare Workers Free

> Bản thiết kế hệ thống chăm sóc khách hàng đa kênh siêu nhẹ, lấy cảm hứng từ mô hình nghiệp vụ của Chatwoot nhưng được xây dựng mới hoàn toàn để **self-host miễn phí (\$0/tháng)** trên **Cloudflare Workers Free**.

---

## 1. Mục tiêu & Stack công nghệ

### 1.1. Stack công nghệ chốt

| Lớp | Công nghệ | Lý do chọn |
|---|---|---|
| **Runtime** | **Cloudflare Workers** (Free Tier) | Không tốn RAM khi idle, chạy tại edge, deploy 1 lệnh |
| **Ngôn ngữ & Web Framework** | **TypeScript** + **Hono** | Bundle cực nhẹ (~40–150 KB gzip), hỗ trợ native trên Workers, tích hợp sẵn JSX SSR |
| **Giao diện Dashboard** | **Hono JSX (SSR HTML)** + **HTMX** + **Tailwind CSS** | Không cần SPA Vue/React nặng nề, render HTML trực tiếp ở edge, tương tác mượt như app |
| **Live Chat Widget** | **Vanilla JS + Shadow DOM** (~10–15 KB gzip) | Nhúng 1 thẻ `<script>` vào mọi website, không xung đột CSS |
| **Cơ sở dữ liệu** | **Cloudflare D1** (SQLite + FTS5) | Miễn phí 5 GB, 5M reads/ngày, 100k writes/ngày, hỗ trợ tìm kiếm toàn văn FTS5 |
| **Realtime (WebSocket)** | **Cloudflare Durable Objects** (SQLite + WebSocket Hibernation) | Thay thế hoàn toàn ActionCable + Redis Pub/Sub, gần như miễn phí khi kết nối nhàn rỗi |
| **Lưu trữ File (Tùy chọn)** | **Cloudflare R2** | Miễn phí 10 GB/tháng, 0 phí egress (bật/tắt qua cấu hình để hỗ trợ cả chế độ 0-thẻ) |
| **Nhận / Gửi Email** | **Cloudflare Email Workers** + **Resend / Brevo / Mailgun API** | Nhận email miễn phí trực tiếp tại Worker, gửi đi qua HTTP API không cần SMTP |
| **Tác vụ định kỳ** | **Cloudflare Cron Triggers** | Thay thế Sidekiq Cron cho auto-resolve, mở lại snoozed và dọn session |
| **AI Hỗ trợ (Captain Lite)** | **Cloudflare Workers AI** | Hạn mức miễn phí 10.000 neurons/ngày, không cần API key bên ngoài |

### 1.2. Ngân sách tài nguyên trên Cloudflare Free Tier

| Tài nguyên | Giới hạn gói Free | Thiết kế dự kiến của Chatwoot Lite |
|---|---|---|
| Worker Requests | 100.000 req/ngày | Đủ cho ~2.000–5.000 phiên chat/ngày |
| CPU Time / Request | 10 ms | SSR HTML + query D1 chỉ tốn ~1–3 ms CPU |
| Bundle Size (gzip) | 3 MB | ~80–180 KB (TypeScript + Hono + i18n + templates) |
| Memory / Isolate | 128 MB | ~15–30 MB |
| D1 Storage / Quota | 5 GB, 5M reads, 100k writes/ngày | Single-account + 11 bảng gọn nhẹ, ít join |
| Durable Objects | Hỗ trợ gói Free (SQLite-backed) | Dùng WebSocket Hibernation để không tính duration lúc chờ tin nhắn |
| R2 Storage | 10 GB/tháng (cần gắn thẻ để kích hoạt) | Có cờ bật/tắt `ENABLE_R2_UPLOADS` nếu muốn chạy 100% không cần thẻ |

---

## 2. Phạm vi chức năng đã duyệt

### 2.1. Danh sách chức năng triển khai

| Nhóm | Mã | Chức năng | Ghi chú triển khai |
|---|---|---|---|
| **1. Tài khoản & Auth** | `1.1` | Single-account (1 workspace duy nhất) | Bỏ hoàn toàn `account_id`, cấu hình lưu trong bảng `settings` |
| | `1.2` | Đăng nhập Email + Password | Hash `PBKDF2-SHA256` (Web Crypto API) + signed HTTP-only cookie |
| | `1.3` | Phân quyền & Trạng thái | Vai trò `administrator` / `agent`; trạng thái `online` / `offline` / `busy` |
| | `1.4` | Quản lý Agent | Admin tạo/mời agent mới (link đặt mật khẩu có hạn 24h), vô hiệu hóa agent |
| **2. Live Chat Widget** | `2.1` | Embed `<script>` siêu nhẹ | 1 file JS thuần (~10–15 KB gzip), Shadow DOM |
| | `2.2` | Lưu phiên khách vãng lai | Lưu `pubsub_token` trong `localStorage`, giữ lịch sử khi reload |
| | `2.3` | Pre-chat Form & Tùy biến | Hỏi Tên/Email trước khi chat, đổi màu, lời chào, vị trí trái/phải |
| | `2.4` | JS SDK `setUser(...)` | Gắn thông tin khách đã đăng nhập từ host website (hỗ trợ HMAC verification) |
| **3. Hội thoại & Realtime** | `3.1` | Realtime 2 chiều (DO WebSocket) | Gửi/nhận tin tức thì, báo đang gõ (`typing`), trạng thái online |
| | `3.2` | Vòng đời hội thoại | Trạng thái `open`, `pending`, `snoozed`, `resolved`; lọc theo trạng thái & kênh |
| | `3.4` | Private Notes | Ghi chú nội bộ chỉ agent nhìn thấy, không gửi ra khách / kênh ngoài |
| | `3.5` | Tin chưa đọc & Thông báo | Badge `unread_count` + âm thanh & Browser Notification API |
| | `3.6` | Tìm kiếm toàn văn | Dùng SQLite FTS5 trên `messages` và `contacts` |
| **4. CRM nhẹ** | `4.1` | Quản lý Contacts | Tên, email, SĐT, ghi chú, `custom_attributes` JSON, lịch sử hội thoại |
| **5. Đính kèm** | `5.1` | Upload ảnh & file qua R2 | Tối đa 5 MB/file; có feature flag tắt nếu chưa bật R2 |
| **6. Kênh ngoài** | `6.1` | Telegram Bot | Webhook nhận tin + Bot API gửi trả lời |
| | `6.2` | WhatsApp Cloud API (Meta) | Webhook HMAC-SHA256 + Graph API gửi trả lời |
| | `6.3` | Facebook Messenger / Instagram | Meta Webhook chung + Page Access Token |
| | `6.4` | Email Channel | Inbound qua Email Workers (`postal-mime`), outbound qua Resend/Brevo/Mailgun |
| | `6.5` | Custom API Inbox | REST API + Bearer token để hệ thống ngoài đẩy/nhận tin nhắn |
| **7. Tự động hóa & AI** | `7.1` | Outbound Webhooks | Bắn sự kiện HMAC-SHA256 sang n8n/Zapier/server ngoài |
| | `7.2` | Giờ làm việc & Auto-reply | Tự trả lời khi ngoài giờ làm việc hoặc không có agent `online` |
| | `7.3` | Auto-resolve & Snooze Cron | Cron mỗi giờ tự đóng hội thoại quá hạn và mở lại hội thoại hết `snoozed_until` |
| | `7.5` | Báo cáo cơ bản | Số hội thoại theo ngày/kênh, thời gian phản hồi đầu tiên (FRT), thống kê theo agent xử lý |
| | `7.6` | AI Captain Lite (Workers AI) | Gợi ý câu trả lời cho agent & auto-reply theo FAQ nội bộ (có giới hạn quota) |
| **8. Giao diện & Deploy** | `8.1` | Dashboard SSR HTML | Hono JSX + HTMX + Tailwind CSS, responsive mobile/desktop, Light/Dark mode |
| | `8.2` | Đa ngôn ngữ (i18n) | Tiếng Việt (`vi`) + Tiếng Anh (`en`) |
| | `8.3` | Deploy 1 lệnh | `wrangler.toml`, D1 SQL migrations, màn hình `/setup` tạo admin đầu tiên |

### 2.2. Các chức năng chủ động loại bỏ để giữ hệ thống gọn nhẹ

- ~~Multi-account / Multi-tenant~~ (chỉ dùng 1 workspace duy nhất)
- ~~`3.3` Phân công Agent (`assignee` / round-robin)~~ (tất cả agent cùng xem và xử lý trực tiếp trên danh sách hội thoại)
- ~~`4.2` Labels (nhãn màu)~~
- ~~`4.3` Canned Responses (trả lời mẫu)~~
- ~~`4.4` Teams (nhóm hỗ trợ)~~
- ~~`7.4` Khảo sát CSAT~~
- ~~Twilio Voice/VoIP, IMAP polling, OpenSearch, SAML SSO, Enterprise modules~~

---

## 3. Kiến trúc tổng thể

```mermaid
flowchart LR
    subgraph Clients["Khách hàng & Kênh ngoài"]
        W["Website Widget (Vanilla JS)"]
        TG["Telegram Bot"]
        WA["WhatsApp Cloud"]
        FB["Facebook / Instagram"]
        EM["Email (SMTP -> CF Email Routing)"]
        API["Custom API Client"]
    end

    subgraph AgentUI["Agent Browser"]
        DASH["Dashboard SSR HTML (HTMX + WS)"]
    end

    subgraph CF["Cloudflare Workers (1 Project duy nhất)"]
        HONO["Hono Router + SSR + Channel Adapters"]
        DO["Durable Object: ChatHub (WebSocket Hibernation)"]
        CRON["Cron Trigger (Auto-resolve / Snooze / Cleanup)"]
        EMAILW["Email Worker Handler"]
    end

    subgraph Storage["Cloudflare Native Services"]
        D1["Cloudflare D1 (SQLite + FTS5)"]
        R2["Cloudflare R2 (Tùy chọn Attachments)"]
        AI["Cloudflare Workers AI (Captain Lite)"]
    end

    EXT["External Webhooks (n8n / Zapier)"]

    W <-->|"HTTP + WebSocket"| HONO
    DASH <-->|"SSR HTML / HTMX + WS"| HONO
    TG & WA & FB & API <-->|"HTTPS Webhooks / REST"| HONO
    EM --> EMAILW --> HONO

    HONO <--> DO
    HONO <--> D1
    HONO <--> R2
    HONO <--> AI
    HONO -->|"ctx.waitUntil + HMAC"| EXT
    CRON --> D1
    CRON --> DO
```

---

## 4. Cấu trúc thư mục dự án

```text
chatwoot-lite/
├── wrangler.toml                  # Cấu hình Workers, D1, Durable Objects, R2, AI, Cron
├── package.json
├── tsconfig.json
├── tailwind.config.ts
├── migrations/
│   ├── 0001_initial_schema.sql    # 11 bảng cốt lõi + indexes
│   └── 0002_fts5_search.sql       # Bảng ảo FTS5 + triggers đồng bộ tìm kiếm
├── public/                        # Static Assets (miễn phí trên Workers Assets)
│   ├── styles.css                 # Tailwind CSS đã biên dịch & minify
│   ├── htmx.min.js                # HTMX (~14 KB gzip)
│   ├── dashboard.js               # Script nhẹ (~100 dòng): WS client, sound, notifications, theme
│   ├── widget.js                  # Bundle Live Chat Widget (~10–15 KB gzip)
│   └── notify.mp3                 # Âm thanh thông báo tin nhắn mới
└── src/
    ├── index.ts                   # Entry point: export fetch, email, scheduled, ChatHub DO
    ├── env.ts                     # TypeScript types cho Bindings (D1, DO, R2, AI, Secrets)
    ├── db/
    │   ├── client.ts              # Helper query D1 an toàn & typed
    │   ├── queries/               # Tách query theo domain
    │   │   ├── settings.ts
    │   │   ├── users.ts
    │   │   ├── inboxes.ts
    │   │   ├── contacts.ts
    │   │   ├── conversations.ts
    │   │   ├── messages.ts
    │   │   ├── reports.ts
    │   │   └── webhooks.ts
    │   └── search.ts              # Truy vấn FTS5 cho messages & contacts
    ├── durable-objects/
    │   └── chat-hub.ts            # ChatHub DO với WebSocket Hibernation & Presence
    ├── middleware/
    │   ├── auth.ts                # Kiểm tra session cookie, requireAuth, requireAdmin
    │   ├── csrf.ts                # Kiểm tra Origin/Referer & CSRF token cho POST/PATCH/DELETE
    │   └── i18n.ts                # Nhận diện ngôn ngữ VI/EN từ cookie / Accept-Language
    ├── services/
    │   ├── password.ts            # PBKDF2-SHA256 hash & verify bằng Web Crypto API
    │   ├── session.ts             # Tạo/xác thực/thu hồi session token
    │   ├── message-pipeline.ts    # Luồng chuẩn hóa tạo tin nhắn -> lưu D1 -> phát WS -> bắn Webhook -> gọi Channel
    │   ├── business-hours.ts      # Kiểm tra giờ làm việc & gửi auto-reply chống lặp
    │   ├── webhook-dispatcher.ts  # Ký HMAC-SHA256 & gửi outbound webhook qua ctx.waitUntil
    │   ├── r2-storage.ts          # Upload/download có kiểm tra flag ENABLE_R2_UPLOADS & MIME
    │   ├── ai-captain.ts          # Workers AI: gợi ý trả lời & FAQ auto-reply + rate limit
    │   └── cron-jobs.ts           # Auto-resolve, unsnooze, dọn session hết hạn
    ├── channels/
    │   ├── types.ts               # Interface ChannelAdapter chung
    │   ├── registry.ts            # Map channel_type -> adapter
    │   ├── telegram.ts            # Telegram Bot webhook & send API
    │   ├── whatsapp.ts            # WhatsApp Cloud API (Meta)
    │   ├── meta.ts                # Facebook Messenger & Instagram
    │   ├── email.ts               # Parse Email Worker (postal-mime) + gửi qua Resend/Brevo/Mailgun
    │   └── api-channel.ts         # Custom API Inbox
    ├── routes/
    │   ├── setup.tsx              # Màn hình cài đặt admin đầu tiên (/setup)
    │   ├── auth.tsx               # /login, /logout, /invite/:token
    │   ├── dashboard.tsx          # SSR danh sách hội thoại, khung chat, HTMX partials
    │   ├── contacts.tsx           # Quản lý & chi tiết Contacts
    │   ├── reports.tsx            # Trang thống kê cơ bản
    │   ├── settings.tsx           # Cài đặt Workspace, Agents, Inboxes, Webhooks, AI FAQ
    │   ├── files.ts               # Upload & phục vụ file R2 (/files/:id)
    │   ├── widget-api.ts          # REST API công khai cho Website Widget (/api/widget/*)
    │   ├── external-api.ts        # REST API cho Custom API Inbox (/api/v1/*)
    │   ├── webhooks-in.ts         # Nhận webhook từ Telegram/WhatsApp/Meta
    │   └── ws.ts                  # Nâng cấp WebSocket & chuyển tiếp vào ChatHub DO
    ├── views/                     # Hono JSX components (SSR HTML)
    │   ├── layout.tsx             # Base HTML layout (Tailwind, HTMX, Dark mode, Sidebar)
    │   ├── components/            # MessageBubble, ConversationItem, ContactDrawer, Nav...
    │   └── pages/                 # LoginPage, InboxPage, ContactsPage, ReportsPage, SettingsPage...
    ├── i18n/
    │   ├── index.ts               # Hàm t(locale, key, params)
    │   ├── vi.ts                  # Từ điển Tiếng Việt
    │   └── en.ts                  # Từ điển Tiếng Anh
    └── widget-src/                # Mã nguồn TypeScript của widget (build ra public/widget.js)
        └── widget.ts
```

---

## 5. Thiết kế Cơ sở dữ liệu Cloudflare D1 (SQLite)

Vì đã chốt **Single-account (`1.1`)** và loại bỏ `assignee`, `labels`, `canned_responses`, `teams`, `csat`, toàn bộ schema chỉ còn **11 bảng chính + 1 bảng ảo FTS5** — gọn hơn 10 lần so với 111 bảng của Chatwoot gốc.

### 5.1. `migrations/0001_initial_schema.sql`

```sql
-- 1. Cấu hình Workspace duy nhất (Single-account)
CREATE TABLE settings (
  key TEXT PRIMARY KEY,
  value TEXT NOT NULL,            -- JSON string
  updated_at INTEGER NOT NULL     -- Unix timestamp (ms)
);
-- Các key mặc định:
-- 'workspace':      {"name":"Support","locale":"vi","timezone":"Asia/Ho_Chi_Minh"}
-- 'business_hours': {"enabled":false,"schedule":{"mon":["08:30","17:30"],...},"ooo_message":"..."}
-- 'auto_resolve':   {"enabled":true,"after_days":7}
-- 'ai_config':      {"enabled":false,"auto_reply":false,"model":"@cf/meta/llama-3.1-8b-instruct","system_prompt":"...","daily_limit":200}

-- 2. Người dùng (Admin & Agents)
CREATE TABLE users (
  id TEXT PRIMARY KEY,            -- UUID / nanoid
  email TEXT NOT NULL UNIQUE,
  name TEXT NOT NULL,
  password_hash TEXT,             -- PBKDF2-SHA256 hex (NULL khi mới gửi invite)
  password_salt TEXT,
  role TEXT NOT NULL DEFAULT 'agent' CHECK (role IN ('administrator', 'agent')),
  availability TEXT NOT NULL DEFAULT 'offline' CHECK (availability IN ('online', 'offline', 'busy')),
  is_active INTEGER NOT NULL DEFAULT 1,
  invite_token_hash TEXT,
  invite_expires_at INTEGER,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);

-- 3. Phiên đăng nhập (Cookie Session)
CREATE TABLE sessions (
  id TEXT PRIMARY KEY,            -- SHA-256 hash của session cookie token
  user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  ip TEXT,
  user_agent TEXT,
  expires_at INTEGER NOT NULL,
  created_at INTEGER NOT NULL
);
CREATE INDEX idx_sessions_user ON sessions(user_id);
CREATE INDEX idx_sessions_expires ON sessions(expires_at);

-- 4. Kênh tiếp nhận (Inboxes)
CREATE TABLE inboxes (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  channel_type TEXT NOT NULL CHECK (
    channel_type IN ('web_widget', 'telegram', 'whatsapp', 'facebook', 'instagram', 'email', 'api')
  ),
  -- Cấu hình riêng theo từng kênh (màu widget, bot_token, meta_page_token, email_provider...)
  config_json TEXT NOT NULL DEFAULT '{}',
  greeting_enabled INTEGER NOT NULL DEFAULT 0,
  greeting_message TEXT,
  out_of_office_message TEXT,
  pre_chat_enabled INTEGER NOT NULL DEFAULT 0,
  pre_chat_fields_json TEXT NOT NULL DEFAULT '["name","email"]',
  widget_token TEXT UNIQUE,       -- Dùng cho web_widget & nhận diện inbox công khai
  webhook_secret TEXT,            -- Dùng xác thực webhook Telegram/Meta/API
  is_active INTEGER NOT NULL DEFAULT 1,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);

-- 5. Danh bạ khách hàng (Contacts)
CREATE TABLE contacts (
  id TEXT PRIMARY KEY,
  name TEXT,
  email TEXT,
  phone TEXT,
  avatar_url TEXT,
  notes TEXT,
  custom_attributes_json TEXT NOT NULL DEFAULT '{}',
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);
CREATE INDEX idx_contacts_email ON contacts(email);
CREATE INDEX idx_contacts_phone ON contacts(phone);

-- 6. Liên kết Contact <-> Inbox (1 khách có thể nhắn qua nhiều kênh)
CREATE TABLE contact_inboxes (
  id TEXT PRIMARY KEY,
  contact_id TEXT NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
  inbox_id TEXT NOT NULL REFERENCES inboxes(id) ON DELETE CASCADE,
  source_id TEXT NOT NULL,        -- visitor_id / telegram_chat_id / wa_phone / fb_psid / email_addr
  pubsub_token TEXT NOT NULL UNIQUE, -- Token WebSocket riêng cho khách (web_widget)
  created_at INTEGER NOT NULL,
  UNIQUE (inbox_id, source_id)
);
CREATE INDEX idx_contact_inboxes_contact ON contact_inboxes(contact_id);

-- 7. Hội thoại (Conversations — không có assignee_id / team_id)
CREATE TABLE conversations (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  inbox_id TEXT NOT NULL REFERENCES inboxes(id) ON DELETE CASCADE,
  contact_id TEXT NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
  contact_inbox_id TEXT NOT NULL REFERENCES contact_inboxes(id) ON DELETE CASCADE,
  status TEXT NOT NULL DEFAULT 'open' CHECK (status IN ('open', 'pending', 'snoozed', 'resolved')),
  snoozed_until INTEGER,
  unread_count INTEGER NOT NULL DEFAULT 0,
  last_message_preview TEXT,
  last_activity_at INTEGER NOT NULL,
  last_auto_reply_at INTEGER,     -- Chống gửi lặp auto-reply ngoài giờ
  first_reply_at INTEGER,         -- Dùng tính FRT (First Response Time) cho báo cáo 7.5
  resolved_at INTEGER,
  resolved_by_user_id TEXT REFERENCES users(id) ON DELETE SET NULL,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);
CREATE INDEX idx_conv_status_activity ON conversations(status, last_activity_at DESC);
CREATE INDEX idx_conv_inbox_status ON conversations(inbox_id, status, last_activity_at DESC);
CREATE INDEX idx_conv_contact ON conversations(contact_id, created_at DESC);
CREATE INDEX idx_conv_snoozed ON conversations(status, snoozed_until);

-- 8. Tin nhắn (Messages)
CREATE TABLE messages (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  conversation_id INTEGER NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
  inbox_id TEXT NOT NULL REFERENCES inboxes(id) ON DELETE CASCADE,
  sender_type TEXT NOT NULL CHECK (sender_type IN ('contact', 'user', 'system', 'ai')),
  sender_id TEXT,                 -- user.id hoặc contact.id (NULL nếu system/ai)
  message_type TEXT NOT NULL CHECK (message_type IN ('incoming', 'outgoing', 'activity')),
  is_private INTEGER NOT NULL DEFAULT 0, -- 1 = Private Note (chỉ agent thấy)
  content TEXT NOT NULL DEFAULT '',
  external_id TEXT,               -- message_id từ Telegram/WhatsApp/Meta/Email (chống trùng webhook)
  status TEXT NOT NULL DEFAULT 'sent' CHECK (status IN ('sent', 'delivered', 'read', 'failed')),
  meta_json TEXT NOT NULL DEFAULT '{}',  -- Lưu email subject, reply_to_message_id, error_detail...
  created_at INTEGER NOT NULL
);
CREATE INDEX idx_msg_conv_created ON messages(conversation_id, created_at ASC);
CREATE INDEX idx_msg_external ON messages(inbox_id, external_id);
CREATE INDEX idx_msg_sender_user ON messages(sender_type, sender_id, created_at);

-- 9. Tệp đính kèm (Attachments — tùy chọn R2)
CREATE TABLE attachments (
  id TEXT PRIMARY KEY,
  message_id INTEGER NOT NULL REFERENCES messages(id) ON DELETE CASCADE,
  file_type TEXT NOT NULL CHECK (file_type IN ('image', 'file', 'audio', 'video')),
  file_name TEXT NOT NULL,
  mime_type TEXT NOT NULL,
  file_size INTEGER NOT NULL,
  r2_key TEXT,                    -- Key lưu trên Cloudflare R2
  external_url TEXT,              -- Link ngoài nếu kênh ngoài trả URL hoặc tắt R2
  created_at INTEGER NOT NULL
);
CREATE INDEX idx_att_message ON attachments(message_id);

-- 10. Outbound Webhooks (7.1)
CREATE TABLE webhooks (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  url TEXT NOT NULL,
  secret TEXT NOT NULL,           -- Ký header X-Chatwoot-Lite-Signature (HMAC-SHA256)
  events_json TEXT NOT NULL DEFAULT '["conversation_created","message_created","conversation_resolved"]',
  is_active INTEGER NOT NULL DEFAULT 1,
  created_at INTEGER NOT NULL
);

-- 11. Kho tri thức FAQ ngắn cho AI Captain Lite (7.6)
CREATE TABLE ai_knowledge (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  content TEXT NOT NULL,
  is_active INTEGER NOT NULL DEFAULT 1,
  updated_at INTEGER NOT NULL
);
```

### 5.2. `migrations/0002_fts5_search.sql` (Tìm kiếm toàn văn cho `3.6` & AI FAQ)

```sql
-- Tìm kiếm tin nhắn không phân biệt dấu/chữ hoa (unicode61)
CREATE VIRTUAL TABLE messages_fts USING fts5(
  content,
  conversation_id UNINDEXED,
  content='messages',
  content_rowid='id',
  tokenize='unicode61 remove_diacritics 2'
);

CREATE TRIGGER messages_ai AFTER INSERT ON messages BEGIN
  INSERT INTO messages_fts(rowid, content, conversation_id)
  VALUES (new.id, new.content, new.conversation_id);
END;

CREATE TRIGGER messages_ad AFTER DELETE ON messages BEGIN
  INSERT INTO messages_fts(messages_fts, rowid, content, conversation_id)
  VALUES ('delete', old.id, old.content, old.conversation_id);
END;

-- Tìm kiếm Contacts (tên, email, SĐT, ghi chú)
CREATE VIRTUAL TABLE contacts_fts USING fts5(
  contact_id UNINDEXED,
  name,
  email,
  phone,
  notes,
  tokenize='unicode61 remove_diacritics 2'
);

-- Tìm kiếm FAQ cho AI Captain Lite (tìm top 3 đoạn liên quan đưa vào prompt, không cần Vectorize)
CREATE VIRTUAL TABLE ai_knowledge_fts USING fts5(
  doc_id UNINDEXED,
  title,
  content,
  tokenize='unicode61 remove_diacritics 2'
);
```

---

## 6. Kiến trúc Realtime: Durable Objects + WebSocket Hibernation (`3.1`)

Để chạy mượt trên **Cloudflare Workers Free**, thay vì tạo hàng nghìn Durable Object nhỏ lẻ, ta sử dụng **1 Durable Object duy nhất mang tên `ChatHub`** (với ID cố định `idFromName('global')` do hệ thống là single-account).

### Cơ chế hoạt động

1. **Chấp nhận kết nối bằng Hibernation API**:
   - Agent kết nối `/ws?role=agent` (xác thực cookie session trước ở Worker) → `ChatHub` gọi:
     `this.ctx.acceptWebSocket(server, ['agent', 'user:' + userId])`
   - Khách từ Website Widget kết nối `/ws?token=<pubsub_token>` → `ChatHub` gọi:
     `this.ctx.acceptWebSocket(server, ['visitor', 'contact:' + contactId, 'conv:' + convId])`
   - Khi không có tin nhắn đi qua, Cloudflare tự **ngủ đông (hibernate)** Durable Object → **không tốn CPU/duration**, nhưng vẫn giữ nguyên hàng trăm/nghìn kết nối WebSocket mở.

2. **Phát sự kiện (Broadcast)**:
   - Khi Worker lưu xong tin nhắn vào D1, Worker gọi nội bộ `POST https://chat-hub/broadcast` tới `ChatHub` DO:
     - Nếu `is_private = 1` (Private Note): chỉ gửi cho `this.ctx.getWebSockets('agent')`.
     - Nếu tin nhắn thường: gửi cho cả `getWebSockets('agent')` và `getWebSockets('conv:' + conversationId)`.
   - Khi một bên đang gõ (`typing.on` / `typing.off`), gửi thẳng qua WebSocket vào `webSocketMessage()` của `ChatHub` (không ghi vào D1 để tiết kiệm write quota).

3. **Online Presence**:
   - Danh sách khách đang mở widget = tập hợp tag `contact:*` đang kết nối trong `this.ctx.getWebSockets('visitor')`.
   - Danh sách agent online = kết hợp kết nối `agent` đang mở và cột `users.availability`.

4. **Định dạng gói tin WebSocket (JSON)**:
   ```json
   { "event": "message.created", "data": { "conversation_id": 42, "message": { ... }, "html": "..." } }
   { "event": "conversation.updated", "data": { "conversation_id": 42, "status": "resolved", "unread_count": 0 } }
   { "event": "typing.on", "data": { "conversation_id": 42, "sender_type": "contact" } }
   { "event": "presence.update", "data": { "online_contacts": ["c_123"], "online_agents": ["u_1"] } }
   ```
   > Mẹo nhỏ cho HTMX: gửi kèm đoạn HTML đã render sẵn của bong bóng tin nhắn (hoặc kích hoạt `htmx.ajax`) giúp Dashboard chèn tin nhắn mới vào DOM tức thì không cần template engine phía client.

---

## 7. Chi tiết kỹ thuật các phân hệ

### 7.1. Xác thực, Phân quyền & Bảo mật (`1.1`–`1.4`)

- **Cài đặt lần đầu (`/setup`)**: Nếu bảng `users` trống, mọi request vào Dashboard tự chuyển hướng sang `/setup` để tạo tài khoản `administrator` đầu tiên. Sau khi có admin, `/setup` tự khóa vĩnh viễn (trả `404`).
- **Mật khẩu**: Dùng `crypto.subtle.deriveBits` (`PBKDF2`, `SHA-256`, `100.000` vòng lặp, salt 16 bytes ngẫu nhiên). Không dùng `bcrypt` vì chậm trên Workers Free (10 ms CPU).
- **Session Cookie**: Sinh token ngẫu nhiên 32 bytes, lưu `SHA-256(token)` vào bảng `sessions`, trả cookie `HttpOnly; Secure; SameSite=Lax; Path=/`. Thời hạn 14 ngày.
- **Mời Agent (`1.4`)**: Admin tạo user mới → sinh `invite_token` (hạn 24h), hiển thị link `/invite/<token>` để gửi cho agent (hoặc tự gửi qua Email provider nếu đã cấu hình) để agent tự đặt mật khẩu.
- **Chống CSRF & XSS**: Kiểm tra `Origin`/`Host` header trên mọi request ghi (`POST`/`PATCH`/`DELETE`), Hono JSX tự động escape HTML; nội dung tin nhắn hiển thị plain text + auto-link an toàn (không render HTML thô từ khách).

### 7.2. Website Live Chat Widget (`2.1`–`2.4`)

- Nhúng trên website khách chỉ bằng 2 dòng:
  ```html
  <script src="https://chat.domain.com/widget.js" data-token="wgt_abc123" async></script>
  ```
- **Cách ly giao diện**: Render nút chat & cửa sổ chat bên trong **Shadow DOM** để CSS của website chủ không làm vỡ giao diện widget.
- **Lưu phiên (`2.2`)**:
  - Lần đầu mở widget → gọi `POST /api/widget/init` với `widget_token` + `visitor_id` (tạo mới bằng `crypto.randomUUID()` và lưu `localStorage`).
  - Server trả về cấu hình màu sắc, lời chào, `pre_chat_enabled`, `pubsub_token` và 30 tin nhắn gần nhất.
- **Pre-chat Form (`2.3`)**: Nếu bật và contact chưa có tên/email, hiện form nhập Tên/Email trước khi mở ô soạn tin.
- **JS SDK (`2.4`)**:
  ```js
  window.chatwootLite?.setUser({
    identifier: 'user_123',
    name: 'Nguyễn Văn A',
    email: 'a@example.com',
    identifier_hash: 'hmac_sha256_optional'
  });
  ```
  Hỗ trợ xác thực tùy chọn bằng `identifier_hash` (HMAC-SHA256 ký bằng `webhook_secret` của inbox) để chống giả mạo user.

### 7.3. Upload Ảnh & File đính kèm qua R2 (`5.1`)

- Kiểm tra kép: tính năng chỉ bật khi `env.ENABLE_R2_UPLOADS === 'true'` **và** binding `env.ATTACHMENTS_BUCKET` tồn tại. Nếu tắt → ẩn nút upload trên giao diện (hệ thống vẫn chạy hoàn hảo 100% không cần thẻ thanh toán).
- Giới hạn kích thước mặc định: **5 MB/file**; whitelist MIME (`image/jpeg`, `image/png`, `image/webp`, `image/gif`, `application/pdf`, `text/plain`, `application/zip`).
- Phục vụ file qua route `/files/:id` với header `Content-Disposition`, `X-Content-Type-Options: nosniff` và cache control; xác thực session agent hoặc `pubsub_token` của cuộc hội thoại chứa file.

### 7.4. Kiến trúc Kênh ngoài (`6.1`–`6.5`)

Tất cả kênh ngoài đều triển khai chung 1 interface `ChannelAdapter`:

```ts
export interface ChannelAdapter {
  verifyWebhook(req: Request, inbox: Inbox): Promise<boolean>;
  parseIncoming(req: Request, inbox: Inbox): Promise<NormalizedIncoming | null>;
  sendOutgoing(inbox: Inbox, contactInbox: ContactInbox, message: Message, attachments: Attachment[]): Promise<{ externalId?: string }>;
}
```

| Kênh | Nhận tin (Inbound) | Gửi tin (Outbound) | Xác thực |
|---|---|---|---|
| **Telegram (`6.1`)** | `POST /webhooks/telegram/:inboxId` | `https://api.telegram.org/bot<token>/sendMessage` (+ `sendPhoto`/`sendDocument`) | Header `X-Telegram-Bot-Api-Secret-Token` |
| **WhatsApp (`6.2`)** | `GET/POST /webhooks/whatsapp/:inboxId` | Meta Graph API `POST /{phone_number_id}/messages` | `hub.verify_token` + HMAC `X-Hub-Signature-256` |
| **FB / IG (`6.3`)** | `GET/POST /webhooks/meta/:inboxId` | Meta Graph API `POST /me/messages` | `hub.verify_token` + HMAC `X-Hub-Signature-256` |
| **Email (`6.4`)** | Handler `email(message, env, ctx)` của **Cloudflare Email Workers** + `postal-mime` | HTTP API tới **Resend / Brevo / Mailgun** (có `In-Reply-To` & `References` để gom đúng thread) | Email Routing của Cloudflare |
| **Custom API (`6.5`)** | `POST /api/v1/inboxes/:inboxId/messages` | Gửi qua Outbound Webhook hoặc để client tự poll/WS | Header `Authorization: Bearer <secret>` |

> Mọi tin nhắn từ kênh ngoài đều kiểm tra chống trùng bằng `(inbox_id, external_id)` trước khi ghi vào D1.

### 7.5. Tự động hóa, Cron, Báo cáo & AI (`7.1`–`7.3`, `7.5`–`7.6`)

- **Outbound Webhooks (`7.1`)**: Khi xảy ra `conversation_created`, `message_created`, `conversation_resolved`, dùng `ctx.waitUntil()` để gửi `POST` JSON không chặn phản hồi người dùng, đính kèm chữ ký `X-Chatwoot-Lite-Signature: sha256=<hmac>`. Thử lại tối đa 1 lần nếu lỗi 5xx/timeout (timeout mỗi lần 4 giây).
- **Giờ làm việc & Auto-reply (`7.2`)**: Khi có tin nhắn `incoming` mới trên hội thoại:
  - Kiểm tra giờ hiện tại theo `settings.workspace.timezone` so với `settings.business_hours.schedule`, **hoặc** kiểm tra không có user nào đang `availability = 'online'`.
  - Nếu thỏa mãn và `(now - last_auto_reply_at) > 6 giờ` → tự động tạo tin nhắn `outgoing` (`sender_type = 'system'`) gửi nội dung `out_of_office_message` và cập nhật `last_auto_reply_at`.
- **Cron Trigger (`7.3`)** — chạy mỗi giờ (`0 * * * *`):
  1. Tự chuyển `status = 'resolved'` với các hội thoại `open`/`pending` có `last_activity_at < now - auto_resolve_days`.
  2. Tự chuyển `status = 'open'` với các hội thoại `snoozed` có `snoozed_until <= now`.
  3. Xóa các dòng `sessions` đã hết `expires_at`.
- **Báo cáo cơ bản (`7.5`)**: Truy vấn tổng hợp theo khoảng ngày (`7 ngày`, `30 ngày`, tùy chọn):
  - Tổng hội thoại mới theo ngày & phân bổ theo từng kênh (`inboxes`).
  - Thời gian phản hồi đầu tiên trung bình (`AVG(first_reply_at - created_at)`).
  - Số tin nhắn đã gửi và số hội thoại đã `resolved` theo từng agent (dựa vào `messages.sender_id` và `conversations.resolved_by_user_id`).
- **AI Captain Lite (`7.6`)** dùng **Cloudflare Workers AI**:
  - **Chế độ 1 — Gợi ý trả lời (Agent Assist)**: Trong khung chat có nút *"✨ Gợi ý AI"* → Worker lấy 8 tin nhắn gần nhất + tìm top 3 mục FAQ liên quan trong `ai_knowledge_fts` → gọi `env.AI.run('@cf/meta/llama-3.1-8b-instruct', ...)` → điền nháp vào ô nhập để agent duyệt rồi bấm gửi.
  - **Chế độ 2 — Auto-reply FAQ (tùy chọn tắt mặc định)**: Khi khách nhắn và không có agent online, AI trả lời dựa chặt trên `ai_knowledge`; nếu không chắc chắn sẽ trả lời lịch sự rằng sẽ chuyển nhân viên.
  - **Bảo vệ hạn mức Free (10.000 neurons/ngày)**: Đếm số lượt gọi AI mỗi ngày trong D1/DO và dừng khi chạm ngưỡng `ai_config.daily_limit` (mặc định 200 lượt/ngày).

### 7.6. Giao diện Dashboard SSR & i18n (`8.1`–`8.2`)

- **Bố cục 3 cột chuẩn Chatwoot** (tự gập thành 1 cột có nút back trên mobile):
  1. **Cột trái (Sidebar + Danh sách hội thoại)**: Bộ lọc trạng thái (`Open` / `Pending` / `Snoozed` / `Resolved`), lọc theo Inbox, ô tìm kiếm FTS5 (`hx-trigger="keyup changed delay:300ms"`).
  2. **Cột giữa (Khung chat)**: Lịch sử tin nhắn, chuyển chế độ *Trả lời khách* / *Private Note* (nền vàng nhạt), nút đổi trạng thái / Snooze, nút *"✨ Gợi ý AI"*, nút upload file (nếu bật R2).
  3. **Cột phải (Contact Drawer)**: Xem/sửa nhanh thông tin Contact, ghi chú, custom attributes, danh sách các hội thoại trước đây của khách.
- **Dark/Light Mode**: Lưu lựa chọn trong `localStorage` + class `dark` của Tailwind.
- **i18n (`vi` / `en`)**: Từ điển TypeScript compile thẳng vào bundle (~5 KB), đổi ngôn ngữ tức thì bằng cookie `lang`.

---

## 8. Bản đồ Routes & API (Hono)

### 8.1. Dashboard & HTMX Partials (yêu cầu đăng nhập)

| Method | Path | Chức năng |
|---|---|---|
| `GET/POST` | `/setup` | Tạo tài khoản admin đầu tiên (chỉ mở khi DB chưa có user) |
| `GET/POST` | `/login`, `POST /logout` | Đăng nhập / Đăng xuất |
| `GET/POST` | `/invite/:token` | Agent mới đặt mật khẩu từ link mời |
| `GET` | `/` | Trang Inbox chính (SSR HTML) |
| `GET` | `/partials/conversations` | Trả HTML danh sách hội thoại (lọc/tìm kiếm qua HTMX) |
| `GET` | `/partials/conversations/:id` | Trả HTML khung chat + Contact Drawer |
| `POST` | `/conversations/:id/messages` | Agent gửi tin nhắn hoặc Private Note |
| `PATCH` | `/conversations/:id/status` | Đổi trạng thái `open`/`pending`/`snoozed`/`resolved` |
| `POST` | `/conversations/:id/ai-suggest` | Gọi Workers AI gợi ý câu trả lời (`7.6`) |
| `PATCH` | `/me/availability` | Đổi trạng thái agent (`online`/`offline`/`busy`) |
| `GET/POST/PATCH` | `/contacts`, `/contacts/:id` | Quản lý danh bạ khách hàng (`4.1`) |
| `GET` | `/reports` | Trang báo cáo thống kê (`7.5`) |
| `GET/POST/PATCH/DELETE` | `/settings/*` | Cài đặt Workspace, Agents, Inboxes, Webhooks, Business Hours, AI FAQ (chỉ `administrator`) |

### 8.2. Public Widget, Realtime, Files & Webhooks

| Method | Path | Chức năng |
|---|---|---|
| `GET` | `/widget.js` | File JS nhúng cho website (served từ Static Assets) |
| `POST` | `/api/widget/init` | Khởi tạo/khôi phục phiên khách, trả cấu hình + lịch sử tin nhắn |
| `POST` | `/api/widget/contact` | Cập nhật thông tin từ Pre-chat form hoặc `setUser(...)` |
| `POST` | `/api/widget/messages` | Khách gửi tin nhắn mới |
| `GET` | `/ws` | Kết nối WebSocket realtime (Agent & Widget) → `ChatHub` DO |
| `POST` | `/files/upload`, `GET /files/:id` | Upload & tải tệp đính kèm từ R2 (khi bật `5.1`) |
| `POST` | `/webhooks/telegram/:inboxId` | Webhook Telegram (`6.1`) |
| `GET/POST` | `/webhooks/whatsapp/:inboxId` | Webhook WhatsApp Cloud API (`6.2`) |
| `GET/POST` | `/webhooks/meta/:inboxId` | Webhook Facebook Messenger & Instagram (`6.3`) |
| `POST/GET` | `/api/v1/inboxes/:inboxId/messages` | Custom API Inbox (`6.5`) |

---

## 9. Cấu hình Triển khai 1-lệnh (`8.3`)

### 9.1. Mẫu `wrangler.toml`

```toml
name = "chatwoot-lite"
main = "src/index.ts"
compatibility_date = "2025-05-01"
compatibility_flags = ["nodejs_compat"]

[assets]
directory = "./public"
binding = "ASSETS"

[vars]
ENABLE_R2_UPLOADS = "false"       # Đổi thành "true" sau khi đã kích hoạt R2
MAX_UPLOAD_MB = "5"

[[d1_databases]]
binding = "DB"
database_name = "chatwoot-lite-db"
database_id = "<D1_DATABASE_ID>"

[[durable_objects.bindings]]
name = "CHAT_HUB"
class_name = "ChatHub"

[[migrations]]
tag = "v1"
new_sqlite_classes = ["ChatHub"]

# Bỏ comment khối dưới khi muốn bật upload file R2 (5.1)
# [[r2_buckets]]
# binding = "ATTACHMENTS_BUCKET"
# bucket_name = "chatwoot-lite-files"

[ai]
binding = "AI"

[triggers]
crons = ["0 * * * *"]             # Chạy mỗi giờ: auto-resolve, unsnooze, dọn session
```

### 9.2. Các bước Self-host từ đầu (< 5 phút)

```bash
# 1. Cài dependencies
npm install

# 2. Tạo database D1 và điền database_id vào wrangler.toml
npx wrangler d1 create chatwoot-lite-db

# 3. Chạy migrations lên D1
npx wrangler d1 migrations apply chatwoot-lite-db --remote

# 4. Đặt khóa bí mật ký cookie session (bắt buộc)
npx wrangler secret put APP_SECRET

# 5. Deploy lên Cloudflare Workers Free
npx wrangler deploy

# 6. Truy cập https://<your-worker>.workers.dev/setup để tạo tài khoản Admin đầu tiên
```

---

## 10. Lộ trình triển khai đề xuất

| Giai đoạn | Nội dung bàn giao | Kết quả đạt được |
|---|---|---|
| **Phase 1: Core Live Chat MVP** | Setup project, D1 migrations + FTS5, Auth (`1.1`–`1.4`), `ChatHub` DO WebSocket (`3.1`), Live Chat Widget (`2.1`–`2.4`), Dashboard SSR + HTMX (`3.2`, `3.4`–`3.6`, `8.1`, `8.2`), Contacts (`4.1`), Business Hours (`7.2`), Deploy (`8.3`) | Chạy được ngay hệ thống Live Chat thực tế trên Cloudflare Workers Free (\$0/tháng, không cần thẻ) |
| **Phase 2: Kênh ngoài & File đính kèm** | R2 Uploads (`5.1`), Telegram (`6.1`), WhatsApp (`6.2`), Facebook/Instagram (`6.3`), Email Workers (`6.4`), Custom API (`6.5`) | Trở thành hộp thư đa kênh (Omnichannel) gọn nhẹ |
| **Phase 3: Tự động hóa, Báo cáo & AI** | Outbound Webhooks (`7.1`), Cron Auto-resolve/Snooze (`7.3`), Báo cáo (`7.5`), Workers AI Captain Lite (`7.6`) | Hoàn thiện tự động hóa, theo dõi hiệu suất và AI hỗ trợ trả lời |
