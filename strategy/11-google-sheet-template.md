# 📊 Google Sheet Template — Cepi Script Bank Week 1

> **Goal**: Pre-filled Google Sheet template untuk 30 video Week 1, langsung import & jalan.
> **Time to setup**: 15 menit (import + validation rules)

---

## 1. Quick Setup — 3 Cara Import

### Method A: Copy-Paste dari CSV File ⭐ RECOMMENDED (5 menit)

1. Download file [`cepi-script-bank-w1.csv`](./cepi-script-bank-w1.csv) dari folder ini
2. Buka Google Drive → New → Google Sheets
3. Beri nama: **"Cepi Script Bank"**
4. File → Import → Upload → pilih `cepi-script-bank-w1.csv`
5. Import location: **"Replace spreadsheet"**
6. Separator: **Comma**
7. Click **Import data**
8. Apply validation rules (section #4)

### Method B: Manual Build dari Markdown Table

1. Buat sheet kosong dengan kolom A-Q sesuai schema
2. Copy paste row by row dari section #3

---

## 2. Sheet Schema (Kolom A-Q)

| Col | Field | Type | Validation | Required |
|---|---|---|---|---|
| A | id | Text | - | Yes |
| B | week | Number | 1-8 | Yes |
| C | day | Number | 1-7 | Yes |
| D | slot_time | Text | HH:MM format | Yes |
| E | script_title | Text | - | Yes |
| F | script_text | Long Text | - | Yes |
| G | status | Dropdown | (lihat #4) | Yes |
| H | voice_url | URL | - | Auto |
| I | video_url | URL | - | Manual |
| J | edited_url | URL | - | Auto |
| K | caption | Text | max 150 char | Yes |
| L | hashtags | Text | - | Yes |
| M | scheduled_post_time | DateTime | YYYY-MM-DD HH:MM | Yes |
| N | platform | Dropdown | (lihat #4) | Yes |
| O | views | Number | - | Manual |
| P | engagement | Number | - | Manual |
| Q | notes | Text | - | Optional |

---

## 3. Pre-filled Data Summary (30 Scripts)

### Day 1 — Origin & Intro (3 scripts)

| ID | Slot | Title |
|---|---|---|
| CEPI-W1-D1-S1 | 06:30 | Kenapa Aku Cepak (PIN) ⭐ |
| CEPI-W1-D1-S2 | 12:15 | Tour Kamar Kos Cepi |
| CEPI-W1-D1-S3 | 19:00 | Reaksi Mama Liat Aku Cepak |

### Day 2 — Alasan & Persona (3 scripts)

| ID | Slot | Title |
|---|---|---|
| CEPI-W1-D2-S1 | 06:30 | 3 Alasan Aku Cepak |
| CEPI-W1-D2-S2 | 12:15 | Daily Makeup 30 Detik |
| CEPI-W1-D2-S3 | 19:00 | Drama Mbak Yuni |

### Day 3 — POV & Storytime (3 scripts)

| ID | Slot | Title |
|---|---|---|
| CEPI-W1-D3-S1 | 06:30 | POV Gebetan |
| CEPI-W1-D3-S2 | 12:15 | OOTD Anak Kos |
| CEPI-W1-D3-S3 | 19:00 | Curhat Cewek Ribet Rambut |

### Day 4 — Reaksi Netizen (3 scripts)

| ID | Slot | Title |
|---|---|---|
| CEPI-W1-D4-S1 | 06:30 | Stitch Reaksi Netizen |
| CEPI-W1-D4-S2 | 12:15 | Mie Instan Kreatif |
| CEPI-W1-D4-S3 | 19:00 | Ngomel Hari Ini Nyebelin |

### Day 5 — Reply & Tutorial (3 scripts)

| ID | Slot | Title |
|---|---|---|
| CEPI-W1-D5-S1 | 06:30 | Reply Kayak Cowok |
| CEPI-W1-D5-S2 | 12:15 | OOTD Daster Lucu |
| CEPI-W1-D5-S3 | 19:00 | Tour Dapur Sharing |

### Day 6 — POV & Tutorial (3 scripts)

| ID | Slot | Title |
|---|---|---|
| CEPI-W1-D6-S1 | 06:30 | POV Liat Mantan |
| CEPI-W1-D6-S2 | 12:15 | Tutorial Styling Cepak |
| CEPI-W1-D6-S3 | 19:00 | Kepo Mas Adit |

### Day 7 — Recap & Q&A (3 scripts)

| ID | Slot | Title |
|---|---|---|
| CEPI-W1-D7-S1 | 06:30 | Recap Minggu 1 |
| CEPI-W1-D7-S2 | 12:15 | Lazy Day Routine |
| CEPI-W1-D7-S3 | 19:00 | Q&A Pertama |

### BUFFER (9 scripts) — Untuk Replace Yang Flop

| ID | Title |
|---|---|
| CEPI-W1-BUF-1 | 5 Hal Cuma Cewek Cepak Ngerti |
| CEPI-W1-BUF-2 | POV Ibu-Ibu Komplek |
| CEPI-W1-BUF-3 | Tutorial Eyeliner Bold |
| CEPI-W1-BUF-4 | Cooking Nasi Goreng |
| CEPI-W1-BUF-5 | Reply Komen Savage |
| CEPI-W1-BUF-6 | Curhat Insecure |
| CEPI-W1-BUF-7 | Mood Food Anak Kos |
| CEPI-W1-BUF-8 | Drama Kos Eps 0 Teaser |
| CEPI-W1-BUF-9 | Stitch Trending (flexible) |

> Full script text dengan VO lengkap, caption, hashtag ada di file CSV.

---

## 4. Validation Rules (Setelah Import)

### A. Status Dropdown (Column G)

1. Select column G (G2:G1000)
2. Data → Data Validation → Add Rule
3. Criteria: **Dropdown from list**
4. List items (separator comma):
   ```
   pending, script_ready, voice_ready, video_ready, edited, scheduled, posted, failed
   ```

### B. Platform Dropdown (Column N)

1. Select column N (N2:N1000)
2. Data → Data Validation
3. List items:
   ```
   tiktok, ig_reels, both
   ```

### C. Conditional Formatting (Status Colors)

Apply colors per status untuk visual:

| Status | Color | Hex |
|---|---|---|
| pending | Light Red | #FFCDD2 |
| script_ready | Light Yellow | #FFF9C4 |
| voice_ready | Light Blue | #BBDEFB |
| video_ready | Light Purple | #E1BEE7 |
| edited | Light Green | #C8E6C9 |
| scheduled | Light Orange | #FFE0B2 |
| posted | Green | #A5D6A7 |
| failed | Red | #EF9A9A |

**How to apply**:
1. Select column G
2. Format → Conditional Formatting
3. Custom formula: `=$G2="pending"` → Color: #FFCDD2
4. Repeat untuk setiap status

### D. Auto-formula Helper (Column R, S — Optional)

#### Column R: Days Until Post
```
=IF(M2="", "", DATEDIF(NOW(), M2, "D") & " hari")
```

#### Column S: Production Health
```
=IF(G2="failed", "🚨 RETAKE", IF(AND(M2<NOW(), G2<>"posted"), "⚠️ TELAT", "✅"))
```

---

## 5. Tips Pakai Sheet untuk Workflow

### Pre-Production (Senin pagi)
1. Filter status = `pending`
2. Bulk change ke `script_ready` (highlight 7-10 row → ketik script_ready)
3. n8n Workflow 1 auto-trigger generate voice

### Production Day (Selasa-Jumat)
1. Filter status = `voice_ready`
2. Buka script → generate video di bot Telegram
3. Save video dengan filename = column A (id) → upload ke Drive
4. n8n Workflow 2 auto-update status ke `video_ready`

### Edit & Schedule (Sabtu)
1. Filter status = `video_ready`
2. Edit di CapCut (sync voice + video + caption)
3. Upload ke `/03-Videos-Edited/` → bulk change status ke `edited`
4. n8n Workflow 3 auto-schedule ke Buffer

### Review (Senin minggu berikutnya)
1. Filter status = `posted`
2. Update kolom O (views) dan P (engagement) dari TikTok Analytics
3. Identifikasi top 3 dan bottom 3
4. Apply learning ke Week 2

---

## 6. Power Features (Optional, Advanced)

### A. Pivot Table — Performance Analysis

Setelah Week 1 selesai:
1. Insert → Pivot Table
2. Rows: `slot_time` atau `script_title`
3. Values: `views` (sum), `engagement` (avg)
4. Insight: jam berapa yang paling perform?

### B. Chart — Daily Growth

1. Buat sheet baru "Analytics"
2. Track followers per hari
3. Insert → Chart → Line chart
4. Visual progress

### C. Auto-Sync ke n8n

Sheet bisa di-trigger via:
- **Native trigger**: Apps Script `onEdit` (free)
- **n8n trigger**: Watch Sheet untuk row update
- **Webhook**: Setup webhook di edit row

---

## 7. Backup Strategy

### Weekly Backup
- Setiap Senin: File → Make a copy → rename `Cepi Script Bank - Week X Backup`
- Save di folder `/Cepi-Production/00-Master-Assets/sheet-backups/`

### Disaster Recovery
- Kalau Sheet kehapus: restore dari backup terakhir
- Kalau salah edit: View → Version history → revert

---

## 8. Migration ke Notion / Airtable (Future)

Kalau Sheet sudah terlalu besar (>500 row, lambat):

| Tool | Pros | Cons | Cost |
|---|---|---|---|
| **Airtable** | View kanban, automation built-in | Limit free 1000 row | Free / $10 |
| **Notion** | Database + page combined | Slower API | Free / $8 |
| **NocoDB** | Self-host, like Airtable | Setup ribet | Free |

**Saran**: Stay di Sheet sampai Week 8. Migrate kalau butuh.

---

## 9. TL;DR Setup Checklist

```
1. Buat Google Sheet baru, nama "Cepi Script Bank" (1 min)
2. File → Import → cepi-script-bank-w1.csv (3 min)
3. Setup validation rules:
   - Status dropdown (3 min)
   - Platform dropdown (1 min)
4. Setup conditional formatting status colors (5 min)
5. Test: change 1 row status, cek warna berubah (1 min)
6. Share Sheet view-only ke tim (1 min)
7. Get Sheet ID dari URL, save di n8n env var SHEET_ID (1 min)

TOTAL: ~15 menit
RESULT: Sheet ready, n8n bisa connect, Week 1 production-ready
```

---

## 10. CSV File Reference

File `cepi-script-bank-w1.csv` di folder ini berisi 30 row data lengkap:
- Header (row 1)
- 21 main scripts (Day 1-7, 3 per hari)
- 9 buffer scripts untuk replace flop

Format: standard CSV dengan UTF-8 encoding, ready import ke Google Sheet.

---

> **Mantra**: Sheet adalah otak operasional. Konsistensi naming + status = workflow lancar. Setelah Sheet jalan, semua otomasi nyusul.
