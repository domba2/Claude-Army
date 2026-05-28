# 🎙️ ElevenLabs Voice Selection — Cepi Voice Lock Guide

> **Goal**: Pilih 1 voice ElevenLabs yang match persona Cepi (bawel, ekspresif, young Indonesian female), LOCK selamanya, dokumentasikan settings.
> **Time required**: 45-60 menit (test 5 voice)
> **Budget**: Free trial (10K karakter free) atau Starter $5/bulan

---

## 1. Kenapa Voice Consistency = Foundation Brand

### Audio Recognition Rate
Penelitian menunjukkan **audio recognition** lebih cepat dari visual recognition di TikTok/Reels:
- Visual unik recognition: 1-2 detik
- **Voice unik recognition: 0.5 detik** ⚡
- Audience scroll cepat = voice harus instan dikenali

### Konsekuensi voice ga konsisten
- Audience ngerasa "kayaknya beda orang"
- Trust hancur (parasocial bond gagal)
- Algoritma TikTok track audio fingerprint — beda voice = beda channel signal

### Aturan emas
> **Pilih sekali, pakai 1000x.** Voice Cepi ga boleh berubah selama 60 hari minimum.

---

## 2. Voice Criteria untuk Cepi

Berdasarkan persona di [`01-character-bible.md`](./01-character-bible.md):

| Criteria | Spec | Why |
|---|---|---|
| **Gender** | Female | Persona cewek 25 tahun |
| **Age range** | 22-30 | Young adult vibe |
| **Pitch** | Slightly higher than median | Bawel persona = tinggi sedikit |
| **Speed range** | 1.10-1.15x natural | Cepat, banyak kata |
| **Tone** | Warm, expressive | Bawel-but-warm, bukan robotic |
| **Multilingual support** | Indonesian-capable | WAJIB pakai model `eleven_multilingual_v2` |
| **Energy level** | Medium-high | Match persona enerjik |
| **Accent** | Soft Jakarta-Bandung | Pas mass market |

---

## 3. Setup Akun ElevenLabs (10 menit)

### Step 3.1 — Sign Up

1. Buka [elevenlabs.io](https://elevenlabs.io)
2. Sign up dengan Google (lebih cepat)
3. Pilih plan:
   - **Free trial**: 10.000 karakter free (cukup ~15-20 video pendek)
   - **Starter $5/bulan**: 30.000 karakter (cukup ~50 video pendek)

**Saran**: Mulai dengan **Free** untuk testing 5 voice. Upgrade ke Starter setelah voice di-lock.

### Step 3.2 — Familiarize dengan UI

Menu yang akan dipakai:
- **VoiceLab** → Voice library + custom voice
- **Speech Synthesis** → Generate voice dari text
- **Voices** → Library default ElevenLabs
- **History** → Riwayat generation (download lagi gratis)

### Step 3.3 — Akses Voice Library

1. Click **"Voices"** di sidebar
2. Filter:
   - **Gender**: Female
   - **Age**: Young / Middle Aged
   - **Use case**: Conversational / Social Media
   - **Accent**: American (paling versatile untuk multilingual)
3. Sort by **Most Used** (proven popular)

---

## 4. 5 Voice Kandidat untuk Test

> **Disclaimer**: ElevenLabs voice library berubah sering. Voice di bawah ini per kondisi 2026. Kalau salah satu unavailable, pilih voice female sejenis dengan tag yang mirip.

### 🅰️ Kandidat 1: **Aria**
- **Tag**: American, young, expressive
- **Karakter**: Raspy young, slight edge
- **Cocok untuk Cepi**: Persona sassy/edgy variant
- **Pros**: Highly expressive, good emotional range
- **Cons**: Mungkin terlalu raspy untuk persona warm

### 🅱️ Kandidat 2: **Jessica**
- **Tag**: American, young, conversational
- **Karakter**: Confident, casual
- **Cocok untuk Cepi**: Persona daily life, casual bawel
- **Pros**: Sangat natural, mass market friendly
- **Cons**: Kadang kurang energi untuk hook

### 🅲 Kandidat 3: **Lily**
- **Tag**: British, warm
- **Karakter**: Sweet, soft, friendly
- **Cocok untuk Cepi**: Versi soft/genuine curhat
- **Pros**: Warm sangat suitable untuk emotional moment
- **Cons**: British accent mungkin kurang relate, slightly slow

### 🅳 Kandidat 4: **Matilda**
- **Tag**: American, warm, expressive
- **Karakter**: Warm storyteller
- **Cocok untuk Cepi**: All-rounder, balance
- **Pros**: Multilingual sangat baik, balance warm + energy
- **Cons**: -

### 🅴 Kandidat 5: **Bella**
- **Tag**: American, soft, young
- **Karakter**: Gentle, soft-spoken
- **Cocok untuk Cepi**: Versi sweet/innocent variant
- **Pros**: Sangat clear pronunciation di multilingual
- **Cons**: Mungkin terlalu lembut untuk persona bawel

---

## 5. Test Script — 3 Skenario Emosional

Test setiap voice dengan **3 script ini** (cover 70% emotional range Cepi):

### Test Script 1 — DEFAULT BAWEL (40% video)

```
Eh, dengerin dulu dong, bawel dikit boleh ya?
Hari ini drama kos aku tuh banyak banget. Anjir,
Mbak Yuni tetangga sebelah ngambil setrikaan aku
lagi, padahal udah yang ketiga kalinya!
Yaampun anak kos mah gini-gini aja drama nya.
```

**Karakter**: Cepat, ekspresif, slight gemes
**Yang dinilai**: Apakah voice bisa convey "bawel-warm"?

### Test Script 2 — GENUINE CURHAT (15% video)

```
Stop. Aku mau ngomel dulu sebentar...
Eh bukan ngomel sih. Curhat aja.
6 bulan lalu hidup aku berantakan banget.
Aku putus sama mantan toxic.
Tapi sekarang? Cepak gini juga cantik kok.
Aku jadi lebih cinta sama diri sendiri.
```

**Karakter**: Kalem, vulnerable, hangat
**Yang dinilai**: Apakah voice convey emotion subtle?

### Test Script 3 — SASSY ROAST (10% video)

```
Kamu bilang aku kayak cowok?
Pertama: gender bukan dari rambut.
Kedua: cowok juga lucu kok.
Ketiga: kamu ngeliat aku sambil scroll,
berarti dapet engagement, makasih ya.
Btw, earring aku 25 ribu dari Shopee.
Lebih murah dari hate kamu yang ga ada harganya.
```

**Karakter**: Confident, sassy, slight venom
**Yang dinilai**: Apakah voice bisa savage tapi tetap cute?

---

## 6. Voice Settings — Default Cepi Lock

Sebelum test, set parameter ini DULU di tiap voice candidate:

```
Model: eleven_multilingual_v2
Stability: 0.45        ← sedikit variasi natural
Similarity Boost: 0.75 ← konsistensi tinggi
Style Exaggeration: 0.60 ← untuk bawel feel
Use Speaker Boost: ON
Speed (di pre-processing): 1.10x
```

⚠️ **PENTING**: Speed setting ada di 2 tempat:
- **Setting native ElevenLabs**: 1.0 (default, jangan ubah)
- **Post-processing speed**: di CapCut atau audio editor → 1.10-1.15x

Atur speed di CapCut, BUKAN ElevenLabs (lebih stabil).

---

## 7. Scoring Rubric (Per Voice)

Setelah generate 3 test script per voice, score di bawah:

### Per Voice Scorecard

| Criteria | Bobot | Kandidat 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Bawel feel (cepat & ekspresif) | 25% | _/5 | _/5 | _/5 | _/5 | _/5 |
| Warmth (parasocial bond) | 20% | _/5 | _/5 | _/5 | _/5 | _/5 |
| Indonesian pronunciation jelas | 25% | _/5 | _/5 | _/5 | _/5 | _/5 |
| Emotional range (bisa curhat genuine) | 15% | _/5 | _/5 | _/5 | _/5 | _/5 |
| Sassy capability (Test 3) | 10% | _/5 | _/5 | _/5 | _/5 | _/5 |
| Stability across generations (test 3x same script) | 5% | _/5 | _/5 | _/5 | _/5 | _/5 |
| **TOTAL WEIGHTED** | | _/5 | _/5 | _/5 | _/5 | _/5 |

### Decision Rule
- **Tertinggi total** = WINNER → LOCK
- Tie? → Pilih yang **Indonesian pronunciation** lebih jelas (kriteria paling kritis untuk audience Indonesia)

---

## 8. Cara Test 1 Voice (Workflow Detail)

### Step 8.1 — Pilih Voice
1. Click voice di library → "Use"
2. Voice akan masuk ke "Speech Synthesis"

### Step 8.2 — Setup Settings
1. Klik gear icon di samping voice name
2. Set Stability: 0.45, Similarity: 0.75, Style: 0.60
3. Save settings

### Step 8.3 — Generate Test 1
1. Paste Test Script 1 (Bawel)
2. Click "Generate"
3. Listen 3x:
   - First listen: gut feeling
   - Second listen: cek pronunciation
   - Third listen: cek emotional fit
4. Score di rubric

### Step 8.4 — Generate Test 2 & 3
1. Repeat untuk Test Script 2 dan 3
2. Total 3 audio per voice

### Step 8.5 — Stability Test (PENTING)
1. Generate Test Script 1 lagi (3x dengan script sama)
2. Bandingkan: apakah suara konsisten antar generation?
3. Score "Stability across generations"

### Step 8.6 — Move to Next Voice
1. Repeat untuk 5 voice
2. Estimasi waktu: 8-10 menit per voice = total 40-50 menit

---

## 9. Pilihan Lain — Custom Voice Cloning (Advanced)

Kalau 5 default voice ga ada yang fit, ada 2 opsi advanced:

### Option A — Voice Design (Tier ElevenLabs Creator+)
- **Cost**: $22/bulan (Creator plan)
- **Capability**: Generate voice baru dari deskripsi text
- **Contoh prompt**: "Young Indonesian female, 25 years old, warm and expressive, slightly higher pitch, conversational tone, energetic"
- **Pro**: 100% custom Cepi
- **Con**: Lebih mahal

### Option B — Voice Cloning dari Sample Audio
- **Cost**: $22/bulan (Creator plan)
- **Capability**: Upload 1-3 menit sample audio → clone
- **Sumber sample**:
  - Voice actor freelance (Fastwork ~Rp 300-500K)
  - Atau public domain audiobook female Indonesian
  - **JANGAN**: clone selebriti tanpa consent (legal risk)
- **Pro**: Voice 100% punya kamu
- **Con**: Setup 1-2 jam, butuh Creator plan

### Saran untuk Fase 1
**Mulai dari default voice library DULU** (Free tier). Cukup viable untuk validasi 60 hari. Upgrade ke Voice Cloning saat:
- Followers >50K
- Earning >Rp 5jt/bulan
- Mau differentiate dari competitor

---

## 10. LOCK & Dokumentasi Voice Cepi

Setelah pilih winner, dokumentasikan WAJIB di file ini:

### Voice Lock Documentation Template

```
=== CEPI VOICE LOCK ===
Date locked: ___________
Voice Name: ___________
Voice ID: ___________   ← copy dari ElevenLabs URL atau voice settings
Source: Default Library / Custom / Cloned
Plan tier: Free / Starter / Creator

SETTINGS (NEVER CHANGE):
Model: eleven_multilingual_v2
Stability: 0.45
Similarity Boost: 0.75
Style Exaggeration: 0.60
Use Speaker Boost: ON

Sample Audio Reference:
  - Drive: /Cepi-Production/00-Master-Assets/cepi-voice-sample.mp3
  - Generated from: Test Script 1 (Bawel default)

Notes/Personality match:
[isi kenapa voice ini terpilih]
```

### Dimana Simpan Dokumentasi

1. **Drive**: `/Cepi-Production/00-Master-Assets/cepi-voice-id.txt`
2. **Notion / Sheet** master config
3. **Update** Character Bible section 8 ([`01-character-bible.md`](./01-character-bible.md))
4. **Update** environment variable n8n: `VOICE_ID={your-locked-voice-id}`

### Cara Dapat Voice ID

**Method 1 — Dari URL**:
- Click voice di library → URL akan jadi `elevenlabs.io/voice-lab/{VOICE_ID}`
- Copy bagian `{VOICE_ID}` (alphanumeric ~20 char)

**Method 2 — Dari API**:
- Buka [https://api.elevenlabs.io/v1/voices](https://api.elevenlabs.io/v1/voices)
- Login required
- List semua voice dengan ID

**Method 3 — Dari Voice Settings**:
- Buka voice → click gear/settings → Voice ID ditampilkan

---

## 11. Voice Settings Deep Dive

### Stability (0-1)
- **0.0-0.3**: Sangat ekspresif, banyak variasi (hampir over-acting)
- **0.4-0.5**: Balance — RECOMMENDED untuk Cepi
- **0.6-0.8**: Konsisten, monoton
- **0.9-1.0**: Robotic

### Similarity Boost (0-1)
- **0.0-0.3**: Voice bisa drift jauh dari original
- **0.5-0.7**: Slightly varied
- **0.75-0.85**: Konsisten dengan original — RECOMMENDED
- **0.9-1.0**: Sangat ketat (kurang natural variation)

### Style Exaggeration (0-1)
- **0.0-0.3**: Neutral, kurang ekspresi
- **0.4-0.6**: Natural ekspresi — RECOMMENDED untuk bawel
- **0.7-0.9**: Over-the-top expressive (kadang aneh)
- **1.0**: Cartoon-level

### Speaker Boost
- **ON**: Tingkatkan kemiripan dengan original speaker (default)
- **OFF**: Untuk voice yang sudah di-clone dengan baik

---

## 12. Common Pitfalls & Fix

| Pitfall | Fix |
|---|---|
| Voice "bagus" di library tapi ancur di Bahasa Indonesia | TEST WAJIB pakai script Bahasa Indonesia, JANGAN pakai sample English |
| Pronunciation kata serapan ancur ("anjir", "yaampun") | Tambah spell-out: "an-jiir", "ya-ampun" di prompt |
| Voice flat & monoton | Naikkan Style Exaggeration ke 0.65-0.70 |
| Voice over-acting kayak drama queen | Turunkan Style ke 0.50, naikkan Stability ke 0.55 |
| Antar generation suaranya beda | Naikkan Similarity Boost ke 0.85 |
| Logat berubah-ubah | Lock model ke `eleven_multilingual_v2`, jangan ganti |
| Karakter tertentu salah pronunciation | Pakai phonetic spelling: "Cepi" untuk "Tje-pi" |

---

## 13. Test Day — 60 Menit Checklist

### Menit 0-10: Setup
- [ ] Sign up ElevenLabs Free
- [ ] Browse Voices library, filter female young
- [ ] Bookmark 5 voice candidate

### Menit 10-50: Test 5 Voice (8 menit/voice)
- [ ] Voice Kandidat 1: Generate 3 test script + score
- [ ] Voice Kandidat 2: Generate 3 test script + score
- [ ] Voice Kandidat 3: Generate 3 test script + score
- [ ] Voice Kandidat 4: Generate 3 test script + score
- [ ] Voice Kandidat 5: Generate 3 test script + score

### Menit 50-55: Stability Check
- [ ] Pilih 2 voice tertinggi
- [ ] Generate Test Script 1 sebanyak 3x untuk masing-masing
- [ ] Compare consistency

### Menit 55-60: LOCK
- [ ] Pilih winner final
- [ ] Copy Voice ID
- [ ] Save sample audio ke Drive
- [ ] Update Character Bible
- [ ] Update n8n environment variable

---

## 14. Sample Listening Comparison (Pre-Decision)

Setelah generate 5 voice x 3 script = 15 audio, listen blind test:

### Blind Test Method
1. Rename audio file: `voice-A.mp3`, `voice-B.mp3`, dst (lupakan voice name)
2. Random shuffle order
3. Listen tanpa lihat label
4. Vote: "Mana yang paling Cepi?"
5. Reveal answer

**Bonus**: Minta 3-5 teman dengar juga, vote democratic. Crowdsource yang paling resonate.

---

## 15. Backup Plan: Kalau Free Tier Habis

10K karakter Free Tier biasanya cukup untuk 5 voice x 3 script = ~15 generation = ~5K karakter.

Kalau habis:
- **Option A**: Upgrade ke Starter $5/bulan (langsung 30K karakter)
- **Option B**: Pause 1 bulan, mulai bulan depan free tier reset
- **Option C**: Pakai voice cloning gratis tools (Tortoise TTS, Coqui) — kualitas rendah, skip

---

## 16. TL;DR Action Today

```
1. Sign up ElevenLabs (5 min)
2. Filter voice library: female, young, conversational (5 min)
3. Bookmark 5 candidate (5 min)
4. Test masing-masing dengan 3 script Cepi (40 min)
5. Score pakai rubric, pilih winner (5 min)
6. Copy Voice ID + save settings (2 min)
7. Update environment variable n8n (3 min)
8. Generate 1 sample voice untuk Origin Story Script #1 (5 min)
9. Test sample di sample video Cepi (10 min)

TOTAL: ~80 menit
RESULT: Voice Cepi LOCKED, ready untuk produksi
```

---

> **Mantra**: Voice yang "70% bagus tapi konsisten" lebih baik dari voice "90% bagus tapi inkonsisten." Lock cepat, eksekusi konsisten.
