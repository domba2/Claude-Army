# 🤖 n8n Tier 1 Setup — Partial Automation Pipeline

> **Goal**: Setup n8n self-host di Railway untuk automate produksi Cepi (voice gen, file management, schedule). Video generation tetap manual via Telegram bot karena API tutup.
> **Budget**: ~Rp 540K/bulan
> **Setup time**: 2 hari (5-7 jam total)
> **Time saved per video**: 40-50% (dari 65 min → 30-35 min)

---

## 1. Architecture Overview

```
┌──────────────────────────────────────────────────────────┐
│                    SCRIPT BANK                           │
│              (Google Sheet — Master)                     │
│   id | script | status | voice | video | scheduled       │
└────────────────┬─────────────────────────────────────────┘
                 ↓
       ┌─────────┴─────────┐
       ↓                   ↓
[MANUAL]              [AUTO via n8n]
Generate video        Workflow 1: Voice Gen
in Telegram bot       Workflow 2: Drive Watch
→ Save to Drive       Workflow 3: Schedule Post
       ↓                   ↓
       └─────────┬─────────┘
                 ↓
       ┌─────────┴─────────┐
       ↓                   ↓
  Google Drive          Buffer Queue
  /Cepi/Production/     → Auto post TT + IG
                 ↓
           Telegram Bot Personal
           (notif update ke kamu)
```

---

## 2. Pre-requisites Checklist

Sebelum mulai, siapkan ini:

- [ ] Akun **Google** (untuk Sheet + Drive)
- [ ] Akun **Railway.app** ([railway.app/login](https://railway.app)) — pakai GitHub auth
- [ ] Akun **ElevenLabs** + voice Cepi sudah dipilih (catat Voice ID)
- [ ] Akun **Buffer.com** (free tier) — connect TikTok + IG
- [ ] Akun **Telegram** + buat 1 bot pribadi via [@BotFather](https://t.me/BotFather) untuk notifikasi
- [ ] Master photo Cepi sudah di Drive
- [ ] Credit card untuk Railway ($5/bulan)

---

## 3. Phase 1 — Foundation Setup (Hari 1, ~3-4 jam)

### Step 1.1 — Setup Google Sheet "Cepi Script Bank"

Buat Google Sheet baru dengan kolom berikut:

| Col | Field | Type | Example |
|---|---|---|---|
| A | id | text | CEPI-W1-D1-S1 |
| B | week | number | 1 |
| C | day | number | 1 |
| D | slot_time | text | 06:30 |
| E | script_title | text | Origin Story PIN |
| F | script_text | text long | "6 bulan lalu hidup aku berantakan banget..." |
| G | status | dropdown | pending → script_ready → voice_ready → video_ready → edited → scheduled → posted |
| H | voice_url | URL | (auto-filled) |
| I | video_url | URL | (manual) |
| J | edited_url | URL | (auto-filled) |
| K | caption | text | "POV: aku cepak setelah putus 🥺 #KakCepi" |
| L | hashtags | text | "#KakCepi #fyp #anakkos" |
| M | scheduled_post_time | datetime | 2026-06-01 06:30 |
| N | platform | dropdown | tiktok / ig_reels / both |
| O | views | number | (manual update) |
| P | engagement | number | (manual update) |
| Q | notes | text | (free) |

**Setup dropdown validation** (Data → Data validation):
- Column G (status): `pending, script_ready, voice_ready, video_ready, edited, scheduled, posted, failed`
- Column N (platform): `tiktok, ig_reels, both`

---

### Step 1.2 — Setup Google Drive Folder Structure

```
📁 Cepi-Production/
├── 📁 00-Master-Assets/
│   ├── cepi-master-photo-v1.jpg
│   ├── cepi-voice-id.txt
│   └── cepi-brand-kit/
│
├── 📁 01-Voices/                      ← n8n auto-save
│
├── 📁 02-Videos-Raw/                  ← MANUAL upload dari bot Telegram
│
├── 📁 03-Videos-Edited/                ← n8n auto-output
│
├── 📁 04-Posted/                       ← arsip
│
└── 📁 05-Failed/                       ← retake queue
```

**Critical naming convention**:
- Video raw dari bot harus rename: `{id}.mp4` (e.g., `CEPI-W1-D1-S1.mp4`)
- n8n akan match filename ke kolom A (id) di Sheet

---

### Step 1.3 — Deploy n8n di Railway

1. Buka [railway.app](https://railway.app), login pakai GitHub
2. Click **"New Project"** → **"Deploy a Template"**
3. Search: **"n8n"**
4. Pilih template official **"n8n - Workflow Automation"**
5. Configure environment variables:

```
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD={pilih password kuat}
N8N_HOST={akan auto-fill}
N8N_PROTOCOL=https
WEBHOOK_URL={akan auto-fill}
GENERIC_TIMEZONE=Asia/Jakarta
```

6. Click **"Deploy"** — tunggu 3-5 menit
7. Setelah deploy, click **"Generate Domain"** untuk dapat URL public
8. Buka URL n8n kamu, login pakai user/password yang di-set
9. ✅ **n8n sudah running!**

**Cost**: $5/bulan starter plan (Rp 80K)

**Tips Railway**:
- Set sleep mode = OFF (biar workflow ga ke-pause)
- Backup workflow secara berkala (Export JSON)

---

### Step 1.4 — Connect Credentials di n8n

Masuk ke n8n → menu **"Credentials"** → **"Add Credential"**:

#### A. Google Sheets OAuth2

1. Click "Add Credential" → "Google Sheets OAuth2 API"
2. Setup OAuth di Google Cloud Console (n8n kasih instruksi)
3. Test: pilih Sheet "Cepi Script Bank" → harus bisa read

#### B. Google Drive OAuth2

1. Sama seperti di atas
2. Test: bisa list files di folder "Cepi-Production"

#### C. ElevenLabs API

1. Login [elevenlabs.io](https://elevenlabs.io) → Profile → API Keys
2. Generate API key
3. Di n8n: simpan dengan nama: `ElevenLabs-Cepi`
4. Header: `xi-api-key: {your-api-key}`

#### D. Buffer API

1. Login [buffer.com](https://buffer.com) → Settings → Integrations
2. Buat App → dapatkan Access Token
3. Di n8n: simpan sebagai `Buffer-API`

#### E. Telegram Bot (Personal Notifier)

1. Chat [@BotFather](https://t.me/BotFather) di Telegram
2. `/newbot` → kasih nama "Cepi Notif Bot"
3. Dapatkan Bot Token
4. Cari Chat ID kamu: chat ke bot baru, lalu buka `https://api.telegram.org/bot{TOKEN}/getUpdates`
5. Di n8n: "Telegram" credential, paste Bot Token

---

## 4. Phase 2 — Build 3 Core Workflows (Hari 2, ~3 jam)

### Workflow 1: Auto Voice Generation

**Tujuan**: Saat status di sheet = `script_ready`, otomatis generate voice ElevenLabs.

#### Visual Build Steps:

**Node 1: Schedule Trigger**
- Type: `Schedule Trigger`
- Mode: `Every 30 minutes`

**Node 2: Google Sheets - Get Rows**
- Type: `Google Sheets`
- Operation: `Lookup`
- Sheet: Cepi Script Bank
- Filter: `status = script_ready`

**Node 3: Loop Over Items**
- Type: `Split In Batches`
- Batch Size: 1

**Node 4: HTTP Request - ElevenLabs**
- Method: `POST`
- URL: `https://api.elevenlabs.io/v1/text-to-speech/{VOICE_ID_CEPI}`
- Headers:
  ```
  xi-api-key: {credential}
  Content-Type: application/json
  Accept: audio/mpeg
  ```
- Body (JSON):
  ```json
  {
    "text": "{{ $json.script_text }}",
    "model_id": "eleven_multilingual_v2",
    "voice_settings": {
      "stability": 0.45,
      "similarity_boost": 0.75,
      "style": 0.6,
      "use_speaker_boost": true
    }
  }
  ```
- Response: `Binary (File)`

**Node 5: Google Drive - Upload File**
- Operation: `Upload`
- Folder: `01-Voices`
- File Name: `{{ $('Google Sheets').item.json.id }}.mp3`

**Node 6: Google Sheets - Update Row**
- Operation: `Update Row`
- Match by: `id`
- Update fields:
  - `status`: `voice_ready`
  - `voice_url`: `{{ $('Google Drive').item.json.webViewLink }}`

**Node 7: Telegram - Send Notif**
- Chat ID: `{your_chat_id}`
- Text: `🎙️ Voice ready: {{ $('Google Sheets').item.json.id }}`

**Test**: Manual run, cek voice file masuk ke Drive folder & Sheet ter-update.

---

### Workflow 2: Drive Watch — Video Detection

**Tujuan**: Saat user manual upload video raw dari bot ke `/02-Videos-Raw/`, n8n auto-detect & matching ke sheet.

#### Visual Build Steps:

**Node 1: Google Drive Trigger**
- Trigger On: `File Created`
- Folder: `02-Videos-Raw`
- Polling: every 5 minutes

**Node 2: Code Node (extract id)**
```javascript
const filename = $json.name;
const id = filename.replace('.mp4', '');
return { id, filename, file_url: $json.webViewLink };
```

**Node 3: Google Sheets - Lookup Row**
- Match: `id` column = extracted id

**Node 4: Google Sheets - Update Row**
- Update field:
  - `status`: `video_ready`
  - `video_url`: `{{ $('Code').item.json.file_url }}`

**Node 5: Telegram Notif**
- Text: `🎬 Video {{ id }} masuk! Tinggal edit + schedule.`

---

### Workflow 3: Buffer Schedule Auto-Post

**Tujuan**: Saat status = `edited`, auto-schedule ke Buffer untuk TikTok + IG Reels.

#### Visual Build Steps:

**Node 1: Schedule Trigger**
- Every 1 hour

**Node 2: Google Sheets - Get Rows**
- Filter: `status = edited` AND `scheduled_post_time <= NOW + 24 hours`

**Node 3: Loop**
- Split in Batches: 1

**Node 4: Google Drive - Download Video**
- Get file from `edited_url`

**Node 5: HTTP Request - Buffer (TikTok)**
- Method: `POST`
- URL: `https://api.bufferapp.com/1/updates/create.json`
- Body:
  ```json
  {
    "profile_ids": ["{TIKTOK_BUFFER_PROFILE_ID}"],
    "text": "{{ caption }} {{ hashtags }}",
    "scheduled_at": "{{ scheduled_post_time }}",
    "media": { "video": "{{ video_binary }}" }
  }
  ```

**Node 6: HTTP Request - Buffer (IG Reels)**
- Same as Node 5 but with IG profile ID
- Schedule 24h delay (cross-post rule)

**Node 7: Update Sheet**
- `status`: `scheduled`

**Node 8: Telegram Notif**
- Text: `📅 Scheduled: {{ id }} untuk {{ scheduled_post_time }}`

---

## 5. Daily Operational Flow (Setelah Setup)

### Pagi (Pre-production) — 10 menit
1. Founder buka Google Sheet
2. Input 3-5 script baru (status: `pending` → manual ubah ke `script_ready`)
3. n8n Workflow 1 auto-trigger → voice files ready dalam 5-15 menit

### Siang (Video Generation) — 60 menit
4. Founder buka Telegram bot
5. Generate 3-5 video manual sesuai sheet
6. Save dengan filename `CEPI-W1-D1-S1.mp4` ke Drive folder `02-Videos-Raw`
7. n8n Workflow 2 auto-detect & notif

### Sore (Edit + Schedule) — 30 menit
8. Founder download video raw + voice dari Drive
9. Edit di CapCut Pro (sync, caption, sound) — 5-10 menit per video
10. Upload final ke folder `03-Videos-Edited` + update Sheet status `edited`
11. n8n Workflow 3 auto-schedule via Buffer

### Malam — 0 menit (auto)
12. Buffer post otomatis ke TikTok + IG Reels
13. Founder fokus engagement (reply komen real-time)

**Total time per video**: ~30-35 menit (dari 65 menit manual)

---

## 6. Workflow JSON Skeleton (Workflow 1)

> Import via n8n → Workflows → "+" → Import from File

```json
{
  "name": "Cepi - Auto Voice Generation",
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [{ "field": "minutes", "minutesInterval": 30 }]
        }
      },
      "name": "Schedule Trigger",
      "type": "n8n-nodes-base.scheduleTrigger",
      "position": [240, 300]
    },
    {
      "parameters": {
        "operation": "lookup",
        "documentId": "{{ $env.SHEET_ID }}",
        "sheetName": "Scripts",
        "lookupColumn": "status",
        "lookupValue": "script_ready"
      },
      "name": "Get Pending Scripts",
      "type": "n8n-nodes-base.googleSheets",
      "position": [440, 300]
    },
    {
      "parameters": {
        "method": "POST",
        "url": "=https://api.elevenlabs.io/v1/text-to-speech/{{ $env.VOICE_ID }}",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            { "name": "xi-api-key", "value": "={{ $credentials.elevenlabs.apiKey }}" },
            { "name": "Content-Type", "value": "application/json" }
          ]
        },
        "sendBody": true,
        "bodyParameters": {
          "parameters": [
            { "name": "text", "value": "={{ $json.script_text }}" },
            { "name": "model_id", "value": "eleven_multilingual_v2" }
          ]
        }
      },
      "name": "Generate Voice",
      "type": "n8n-nodes-base.httpRequest",
      "position": [640, 300]
    },
    {
      "parameters": {
        "operation": "upload",
        "name": "={{ $('Get Pending Scripts').item.json.id }}.mp3",
        "parents": ["{{ $env.VOICES_FOLDER_ID }}"]
      },
      "name": "Upload to Drive",
      "type": "n8n-nodes-base.googleDrive",
      "position": [840, 300]
    },
    {
      "parameters": {
        "operation": "update",
        "documentId": "{{ $env.SHEET_ID }}",
        "sheetName": "Scripts",
        "updateField": "id",
        "values": {
          "status": "voice_ready",
          "voice_url": "={{ $('Upload to Drive').item.json.webViewLink }}"
        }
      },
      "name": "Update Sheet Status",
      "type": "n8n-nodes-base.googleSheets",
      "position": [1040, 300]
    },
    {
      "parameters": {
        "chatId": "={{ $env.TELEGRAM_CHAT_ID }}",
        "text": "=🎙️ Voice ready: {{ $('Get Pending Scripts').item.json.id }}"
      },
      "name": "Send Notif",
      "type": "n8n-nodes-base.telegram",
      "position": [1240, 300]
    }
  ],
  "connections": {
    "Schedule Trigger": { "main": [[{ "node": "Get Pending Scripts", "type": "main", "index": 0 }]] },
    "Get Pending Scripts": { "main": [[{ "node": "Generate Voice", "type": "main", "index": 0 }]] },
    "Generate Voice": { "main": [[{ "node": "Upload to Drive", "type": "main", "index": 0 }]] },
    "Upload to Drive": { "main": [[{ "node": "Update Sheet Status", "type": "main", "index": 0 }]] },
    "Update Sheet Status": { "main": [[{ "node": "Send Notif", "type": "main", "index": 0 }]] }
  }
}
```

---

## 7. Environment Variables (Setup di Railway)

Set ini di Railway → Variables:

```bash
SHEET_ID={your-google-sheet-id}
VOICES_FOLDER_ID={drive-folder-01-voices-id}
RAW_VIDEOS_FOLDER_ID={drive-folder-02-raw-id}
EDITED_FOLDER_ID={drive-folder-03-edited-id}
VOICE_ID={elevenlabs-voice-id-cepi}
TELEGRAM_CHAT_ID={your-personal-chat-id}
TELEGRAM_BOT_TOKEN={notif-bot-token}
TIKTOK_BUFFER_PROFILE_ID={buffer-tiktok-id}
IG_BUFFER_PROFILE_ID={buffer-ig-id}
```

**How to get IDs**:
- **Sheet ID**: dari URL `docs.google.com/spreadsheets/d/{SHEET_ID}/edit`
- **Drive Folder ID**: dari URL folder `drive.google.com/drive/folders/{FOLDER_ID}`
- **Voice ID**: ElevenLabs → Voice → click voice → copy ID
- **Buffer Profile ID**: Buffer dashboard → API console
- **Telegram Chat ID**: kirim msg ke bot, buka `https://api.telegram.org/bot{TOKEN}/getUpdates`

---

## 8. Cost Breakdown Final

| Component | Cost/bulan |
|---|---|
| Railway (n8n hosting) | $5 (Rp 80K) |
| ElevenLabs Starter (10K char ~50 video) | $5 (Rp 80K) |
| Google Workspace | Free |
| Buffer Free (3 channel, 10 queue) | Free |
| Telegram Bot (notif) | Free |
| Telegram Bot (existing video gen) | Rp 250K |
| CapCut Pro (final edit) | Rp 130K |
| **TOTAL** | **~Rp 540K/bulan** |
| **Per 60 hari** | **~Rp 1.08jt** |

⚠️ Slightly over budget Rp 1jt by ~Rp 80K. Mitigation:
- **Option 1**: Skip CapCut Pro Bulan 1 → pakai CapCut Free (watermark, hapus manual)
- **Option 2**: Pakai ElevenLabs Free Tier 10K char/bulan (manual via website, ga otomasi voice di Bulan 1)

---

## 9. Troubleshooting Guide

### Issue: n8n Railway sleep / not running
**Fix**:
- Railway free tier sleep saat idle. Subscribe $5/bulan untuk always-on
- Atau setup external cron (cron-job.org free) untuk ping n8n setiap 5 menit

### Issue: Google API quota exceeded
**Fix**:
- Google Sheets API: 60 read/menit per user
- Solusi: tambah delay 5-10 detik di workflow, atau batch process

### Issue: ElevenLabs voice inkonsisten
**Fix**:
- Lock `voice_settings` parameters (stability, similarity_boost)
- Jangan ganti `model_id` antar generation
- Test 5 voice di awal, pilih 1, JANGAN GANTI

### Issue: Drive trigger telat detect file
**Fix**:
- Polling default 1 menit, tapi kadang lag 5 menit
- Solusi: pakai Drive webhook (advanced)
- Atau manual trigger via button di n8n

### Issue: Buffer auto-post gagal
**Fix**:
- Buffer Free limit: 10 posts queue per channel
- Solusi: upgrade Buffer Pro ($15/bulan) atau pakai TikTok native scheduler

### Issue: Workflow error tanpa notif
**Fix**:
- Tambah `Error Trigger` node di setiap workflow → kirim notif Telegram saat fail
- Setup error workflow centralized

---

## 10. Migration Path ke Tier 2 (Mgg 5+)

Saat siap upgrade ke full automation:

### Yang ditambah di Tier 2:
1. **Replicate API node** → ganti manual bot Telegram untuk video gen
2. **Sync.so node** → auto lip sync
3. **Creatomate node** → auto-edit dengan template
4. **Buffer Pro** → unlimited schedule

### Yang sudah jalan akan reused:
- ✅ n8n hosting (sudah di Railway)
- ✅ Google Sheet schema
- ✅ Drive folder structure
- ✅ ElevenLabs voice
- ✅ Telegram notif system

**Migration effort**: 2-3 hari (vs 5 hari kalau bangun dari nol)

---

## 11. Security & Backup

### Wajib dilakukan:
- [ ] **Backup workflow JSON** seminggu sekali (Export → simpan di GitHub private repo)
- [ ] **Rotate API keys** setiap 3 bulan
- [ ] **Enable 2FA** di semua akun (Google, ElevenLabs, Buffer, Railway)
- [ ] **Pakai password manager** (Bitwarden free)
- [ ] **Jangan commit credentials** ke Git public

### Disaster Recovery:
- Kalau Railway down → migrate ke Render.com / Hetzner ($5/bulan setara)
- Kalau Google API quota habis → pause workflow, cek logs
- Kalau ElevenLabs habis kredit → fallback ke voice manual sementara

---

## 12. Success Metrics (Monitor Mingguan)

| Metric | Target Mgg 2 | Target Mgg 4 | Target Mgg 8 |
|---|---|---|---|
| Avg time per video | <40 min | <35 min | <30 min |
| Workflow success rate | >85% | >90% | >95% |
| Voice gen failed rate | <10% | <5% | <2% |
| Schedule on-time rate | >95% | >98% | >99% |
| Founder hours saved/minggu | 10 jam | 15 jam | 20 jam |

---

## 13. ⚡ Quick Start Checklist (TL;DR)

### Day 1 (3-4 jam)
- [ ] Setup Google Sheet "Cepi Script Bank" dengan kolom A-Q
- [ ] Buat folder structure di Drive (`Cepi-Production/...`)
- [ ] Sign up Railway.app & deploy n8n template
- [ ] Set environment variables di Railway
- [ ] Setup credentials di n8n: Google, ElevenLabs, Buffer, Telegram

### Day 2 (3 jam)
- [ ] Build Workflow 1 (Voice Gen) — test dengan 1 script
- [ ] Build Workflow 2 (Drive Watch) — test upload manual
- [ ] Build Workflow 3 (Buffer Schedule) — test schedule 1 video
- [ ] End-to-end test: pending script → posted di TikTok

### Day 3 (production)
- [ ] Input 10 script Week 1 → batch process
- [ ] Generate 10 video di bot → upload ke `02-Videos-Raw`
- [ ] Edit di CapCut → upload ke `03-Videos-Edited`
- [ ] Cek auto-schedule jalan

---

## 14. Visual: End-to-End Flow Setelah Setup

```
[Founder]                          [n8n Auto]                       [Output]
   │                                   │                               │
   ▼                                   │                               │
Input script di Sheet                  │                               │
(status: pending → script_ready)       │                               │
                                       ▼                               │
                              ┌──── Workflow 1 ────┐                   │
                              │ Detect script_ready │                  │
                              │ → ElevenLabs API    │                  │
                              │ → Save voice Drive  │                  │
                              │ → Update sheet      │                  │
                              │ → Telegram notif    │                  │
                              └─────────────────────┘                  │
   │                                   │                               │
   ▼                                   │                               │
Generate video di bot                  │                               │
(manual chat, 10 menit)                │                               │
   │                                   │                               │
   ▼                                   │                               │
Save ke Drive /02-Videos-Raw/          │                               │
(filename: CEPI-W1-D1-S1.mp4)          │                               │
                                       ▼                               │
                              ┌──── Workflow 2 ────┐                   │
                              │ Detect new file    │                   │
                              │ → Match ke sheet    │                  │
                              │ → Update status     │                  │
                              │ → Telegram notif    │                  │
                              └─────────────────────┘                  │
   │                                   │                               │
   ▼                                   │                               │
Edit di CapCut                          │                              │
(sync voice + caption + sound)          │                              │
   │                                   │                               │
   ▼                                   │                               │
Save ke /03-Videos-Edited/              │                              │
Update status: edited                   │                              │
                                       ▼                               │
                              ┌──── Workflow 3 ────┐                   │
                              │ Detect edited      │                   │
                              │ → Buffer schedule  │                   │
                              │ → TikTok queue     │                   │
                              │ → IG Reels (24h)   │                   │
                              │ → Update sheet     │                   │
                              │ → Telegram notif   │                   │
                              └─────────────────────┘                  │
                                       │                               ▼
                                       │                       Posted di TT + IG
                                       │                               │
                                       │                               ▼
                                       │                    Founder reply komen
                                       │                       (real-time, manual)
```

---

> **Pro tip**: Jangan over-engineer di Day 1. Build minimal version dulu yang jalan end-to-end, lalu improve incremental. Workflow paling viable beats workflow paling sempurna.
