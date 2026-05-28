# 🧪 Bot Validation Test Suite — 5 Critical Scenarios

> **Tujuan**: Validasi Telegram Bot AI Video sebelum commit subscription Rp 400K/bulan. Test ini cover 5 dimensi kritis untuk produksi konten Cepi.

---

## 📋 Pre-Test Setup

### Yang Harus Disiapkan
- ✅ **Master photo Cepi** (sudah ada) — full body atau medium shot
- ✅ Notebook / spreadsheet untuk scoring (template di bawah)
- ✅ Stopwatch untuk track queue time
- ✅ Folder Drive untuk save semua hasil test

### Aturan Testing
1. Jalankan **5 test berurutan** di hari yang sama (untuk konsistensi load server)
2. **Download semua hasil immediately** (jangan tinggalin di bot — kalau bot reset, hilang)
3. Test di **2 waktu berbeda**: peak hour (19.00-22.00 WIB) vs off-peak (06.00-09.00) untuk cek queue time
4. **Screenshot hasil + prompt** untuk dokumentasi

---

# TEST 1 — TALKING HEAD CLOSE-UP

> **Kenapa test ini**: 60% konten Cepi adalah talking head. Ini test paling kritis untuk lip sync & face consistency.

**Model**: 🎯 **Kling 3 Pro** (best untuk wajah Asia + lip sync)

**Setup di Bot**:
1. Kirim master photo Cepi
2. Pilih model: **Kling 3 Pro**
3. Pilih durasi: **5 detik**
4. Aspect ratio: **9:16 (vertical)**
5. Paste prompt di caption:

### 📝 Prompt (Copy-Paste)

```
Same woman in the photo, sitting in small Indonesian boarding room with floral bedsheet visible, warm afternoon sunlight from window, talking energetically to the camera, slight natural head movements, expressive eyes, mouth moves naturally as if saying a sentence, gesturing once with right hand toward camera. Keep face features 100% identical to reference photo. Signature bold black winged eyeliner stays sharp and consistent. Chunky gold hoop earrings visible. Wearing oversized white plain tee. Sawo matang skin tone. Candid talking expression, photorealistic, vertical 9:16 format.
```

### ✅ QC Checklist (Score __/8)

| # | Criteria | Pass? |
|---|---|---|
| 1 | Wajah identik dengan master photo (>95% match) | ⬜ |
| 2 | Eyeliner tetap sharp, ga blur saat moving | ⬜ |
| 3 | Earring tetap visible & ga distort | ⬜ |
| 4 | Lip movement natural (mulut buka-tutup wajar) | ⬜ |
| 5 | Skin tone sawo matang konsisten sepanjang clip | ⬜ |
| 6 | **NO watermark bot** di hasil | ⬜ |
| 7 | Aspect ratio 9:16 sesuai | ⬜ |
| 8 | Resolusi minimal 720p (ideal 1080p) | ⬜ |

**Score Test 1**: ___/8

---

# TEST 2 — HAND GESTURE / BAWEL MODE

> **Kenapa test ini**: Persona bawel Cepi = banyak gestur tangan. AI sering gagal di hand morphing (jari merger, multiply).

**Model**: 🎯 **Motion v3 Pro (Hailuo)** — best untuk natural movement

**Setup di Bot**:
1. Kirim master photo
2. Pilih model: **Motion v3 Pro**
3. Durasi: **5 detik**
4. Aspect ratio: **9:16**

### 📝 Prompt (Copy-Paste)

```
Same woman in the photo, standing in cozy boarding room with bed and fairy lights in soft background, gesturing animatedly with both hands while talking, expressive face transitioning from confused expression to mildly annoyed, raising right eyebrow naturally, both hands moving in expressive Indonesian conversational gestures, fingers stay 5 each hand throughout movement, no morphing or distortion. Sawo matang skin tone, signature bold winged eyeliner, statement gold hoop earrings visible. Casual oversized tee. Warm indoor lighting. Candid talking pose, photorealistic, vertical 9:16, smooth motion.
```

### ✅ QC Checklist (Score __/8)

| # | Criteria | Pass? |
|---|---|---|
| 1 | Tangan TIDAK morph aneh (no merger/multiply) | ⬜ |
| 2 | Jumlah jari konsisten 5 di tiap tangan | ⬜ |
| 3 | Movement smooth, ga jerky/lag | ⬜ |
| 4 | Wajah konsisten saat ekspresi berubah | ⬜ |
| 5 | Latar belakang stabil (ga warp/melted) | ⬜ |
| 6 | Earring & eyeliner tetap intact | ⬜ |
| 7 | NO watermark | ⬜ |
| 8 | Frame rate smooth (24-30fps minimum) | ⬜ |

**Score Test 2**: ___/8

---

# TEST 3 — SHOPEE UNBOXING ACTION

> **Kenapa test ini**: Unboxing = recurring format. Test apakah AI bisa handle **object interaction** + **multi-step action**.

**Model**: 🎯 **Seedance Pro (ByteDance)** — TikTok's parent, optimal untuk dynamic action

**Setup di Bot**:
1. Kirim master photo
2. Pilih model: **Seedance Pro**
3. Durasi: **6 detik** (kalau bisa)
4. Aspect ratio: **9:16**

### 📝 Prompt (Copy-Paste)

```
Same woman in the photo, sitting cross-legged on the floor of small messy bedroom with Shopee packages scattered around, dynamic action shot. She opens an orange Shopee package box with both hands, takes out a small product (chunky gold earring), shows surprised happy expression, holds the product up close to her face to show camera with a smile. Multiple smooth action steps in sequence. Sawo matang skin, bold black winged eyeliner stays consistent, oversized white tee. Natural daylight from window, photorealistic, dynamic camera-friendly action, vertical 9:16 format, 6 seconds.
```

### ✅ QC Checklist (Score __/8)

| # | Criteria | Pass? |
|---|---|---|
| 1 | Object (paket Shopee) ga warp/hilang midway | ⬜ |
| 2 | Tangan handle object dengan natural | ⬜ |
| 3 | Multiple action steps smooth (open → take → show) | ⬜ |
| 4 | Ekspresi natural saat reaction | ⬜ |
| 5 | Wajah stay konsisten lintas action | ⬜ |
| 6 | Background ga melted/morph | ⬜ |
| 7 | NO watermark | ⬜ |
| 8 | TikTok-ready (vertical, dynamic, eye-catching) | ⬜ |

**Score Test 3**: ___/8

---

# TEST 4 — CHARACTER CONSISTENCY (PALING KRITIS!)

> **Kenapa test ini**: 🚨 **DEAL BREAKER TEST**. Untuk produksi 200+ video, wajah Cepi harus **IDENTIK** lintas outfit/setting/pose. Kalau test ini fail, bot ini GA BISA DIPAKAI untuk produksi scale.

**Model**: 🎯 **Nano Banana Pro (Gemini 2.5 Flash Image)** — game changer untuk character editing

**Note**: Test ini image-to-image (bukan video). Tapi ini **foundation** untuk semua video — kalau identitas wajah ga konsisten, semua content akan berantakan.

**Setup di Bot**:
1. Kirim master photo
2. Pilih model: **Nano Banana Pro**
3. Output: foto (bukan video)

### 📝 Prompt Strategy — Generate 4 Variasi Berurutan

**Variasi 1**:
```
Same woman, identical face features 100% match to reference, only change outfit. Now wearing: oversized white plain tee with chunky gold hoop earrings, in small boarding room with floral bedsheet background, casual standing pose. Keep face, skin tone, hairstyle (very short cropped pixie ~1.5cm), eyes, nose, lips IDENTICAL to reference. Photorealistic, vertical portrait 9:16.
```

**Variasi 2**:
```
Same woman, identical face features 100% match to reference, only change outfit. Now wearing: floral pattern Indonesian house dress (daster) with pastel scrunchie on wrist, sitting on bed with laptop. Keep face, skin tone, hairstyle, eyes, nose, lips IDENTICAL. Photorealistic, vertical portrait.
```

**Variasi 3**:
```
Same woman, identical face features 100% match to reference, only change outfit. Now wearing: oversized denim jacket over black cropped tank top, with blue mom jeans, standing outdoors in Bandung street evening blurred background. Keep face, skin tone, hairstyle, eyes, nose, lips IDENTICAL. Photorealistic, vertical portrait.
```

**Variasi 4**:
```
Same woman, identical face features 100% match to reference, only change outfit. Now wearing: simple little black dress with red lipstick, in upscale cafe with wooden interior. Keep face, skin tone, hairstyle, eyes, nose, lips IDENTICAL (only lipstick changes to red). Photorealistic, vertical portrait.
```

### ✅ QC Checklist (Score __/8) — STRICT MODE

| # | Criteria | Pass? |
|---|---|---|
| 1 | Wajah IDENTIK di 4 variasi (>98% match) | ⬜ |
| 2 | Mata (bentuk, jarak, warna) SAMA PERSIS | ⬜ |
| 3 | Hidung & bibir SAMA PERSIS | ⬜ |
| 4 | Struktur tulang pipi & rahang SAMA | ⬜ |
| 5 | Skin tone sawo matang KONSISTEN | ⬜ |
| 6 | Rambut tetap cepak ±1.5cm di semua variasi | ⬜ |
| 7 | Hanya outfit yang berubah (sesuai instruksi) | ⬜ |
| 8 | Resolusi tinggi (untuk thumbnail & IG feed) | ⬜ |

**Score Test 4**: ___/8

🚨 **CRITICAL**: Kalau Test 4 score <6/8 → **JANGAN subscribe bot ini**. Pindah ke alternatif. Konsistensi wajah = non-negotiable.

---

# TEST 5 — EMOTIONAL / CINEMATIC CLOSE-UP

> **Kenapa test ini**: Untuk PIN video, origin story, hero content perlu cinematic quality. Test apakah bot bisa kasih premium output.

**Model**: 🎯 **Veo 3** (Google's flagship — jatah hemat, gunakan strategis)

**Setup di Bot**:
1. Kirim master photo
2. Pilih model: **Veo 3**
3. Durasi: **5 detik**
4. Aspect ratio: **9:16**

### 📝 Prompt (Copy-Paste)

```
Same woman in the photo, intimate emotional close-up shot, sitting alone in dimly lit boarding room with warm fairy lights creating bokeh in the background, soft genuine vulnerable smile, eyes slightly glistening with subtle emotion, tilting head slowly looking directly at camera with warmth and authenticity. Sawo matang skin glowing softly in warm light, signature subtle winged eyeliner, simple delicate gold hoop earrings, plain white oversized tee. Cinematic shallow depth of field, golden hour mood, professional film color grading, photorealistic high-end film quality. Vertical 9:16 format, 5 seconds.
```

### ✅ QC Checklist (Score __/8)

| # | Criteria | Pass? |
|---|---|---|
| 1 | Cinematic quality (no AI-artificial vibe) | ⬜ |
| 2 | Subtle facial expression natural | ⬜ |
| 3 | Eyes look alive (NOT dead-eye / uncanny valley) | ⬜ |
| 4 | Lighting cinematic, depth of field bagus | ⬜ |
| 5 | Mata berkaca-kaca natural (kalau ada) | ⬜ |
| 6 | Skin detail premium (pori, glow natural) | ⬜ |
| 7 | NO watermark | ⬜ |
| 8 | Apakah ada audio support? (Veo 3 strength) | ⬜ |

**Score Test 5**: ___/8

---

# 📊 OVERALL DECISION FRAMEWORK

## Total Scoring (Weighted)

| Test | Score | Bobot | Weighted |
|---|---|---|---|
| Test 1 — Talking Head | __/8 | 25% | __/2.0 |
| Test 2 — Hand Gesture | __/8 | 15% | __/1.2 |
| Test 3 — Object Interaction | __/8 | 15% | __/1.2 |
| **Test 4 — Character Consistency** ⭐ | __/8 | 35% | __/2.8 |
| Test 5 — Cinematic Quality | __/8 | 10% | __/0.8 |
| **TOTAL WEIGHTED** | | | **__/8** |

## Decision Tree

| Total Weighted Score | Decision |
|---|---|
| **7.0–8.0** ✅ | **EXCELLENT** — Subscribe Unlimited Rp 400K, gas full produksi |
| **5.5–6.9** 🟡 | **GOOD** — Subscribe VIP dulu (test 1 bulan), monitor weekly |
| **4.0–5.4** 🟠 | **MARGINAL** — Cari bot alternatif lain, atau direct subscription |
| **<4.0** 🔴 | **FAIL** — Skip, langsung direct subscription Kling/Hailuo |

## 🚨 Auto-Fail Conditions (apapun skornya)

JANGAN subscribe kalau salah satu dari ini terjadi:

- ❌ **Test 4 score <6/8** — Wajah Cepi ga konsisten = ga bisa dipakai
- ❌ **Watermark bot ga bisa dihapus** di output
- ❌ **Aspect ratio 9:16 ga didukung** semua model
- ❌ **Resolusi <720p** di hasil video
- ❌ **Queue waktu >2 jam** saat peak hour
- ❌ **Bot ga punya backup channel** kalau bot utama hilang

---

# ⏱️ Operational Tests (Cek Selain Quality)

Selain quality output, test operational ini di hari yang sama:

| Operational Test | Cara Cek | Pass Criteria |
|---|---|---|
| **Queue time peak** | Generate 1 video di 20.00 WIB | <30 menit |
| **Queue time off-peak** | Generate 1 video di 07.00 WIB | <10 menit |
| **Concurrent generation** | Submit 3 prompts berbeda sekaligus | Bot bisa handle? |
| **Customer support** | Chat admin dengan pertanyaan | Reply <2 jam |
| **Refund/replace policy** | Kalau output gagal/error | Free regenerate? |
| **Stability (1 minggu)** | Pakai paket trial/short term dulu | No down time |

---

# 💬 Pertanyaan untuk Admin Bot (Sebelum Bayar)

Copy-paste & tanya admin:

> "Halo kak, sebelum saya subscribe paket Unlimited, saya mau test dulu. Apakah:
> 1. Ada free trial atau test 1-2 video?
> 2. Resolusi output Kling 3 Pro & Veo 3 itu 1080p atau dikompres?
> 3. Apakah ada watermark bot di video hasil?
> 4. Aspect ratio 9:16 didukung semua model?
> 5. Durasi video maksimal per generation berapa detik?
> 6. Refund policy kalau bot down atau error?
> 7. Ada Telegram backup channel kalau bot utama suspend?
> 8. Kalau saya pakai untuk konten komersial (Shopee Affiliate, brand endorsement), ada masalah lisensi?
> 9. Berapa lama biasanya queue di jam peak (19.00-22.00 WIB)?
> 10. Bisa request batch processing kalau perlu generate 10 video sekaligus?"

---

# 🔄 Workflow Test Day (Step-by-Step)

## Pagi (07.00 - 09.00 WIB) — Off-Peak Test

1. Subscribe **paket terkecil** (kalau ada VIP harian) atau request free trial
2. Test 1: Talking Head dengan Kling 3 Pro → save + score
3. Test 4: Character Consistency dengan Nano Banana Pro → save + score
4. Note queue time di tiap test

## Siang (12.00 - 14.00 WIB) — Mid-Peak Test

5. Test 2: Hand Gesture dengan Motion v3 Pro → save + score
6. Test 3: Unboxing dengan Seedance Pro → save + score

## Malam (20.00 - 22.00 WIB) — Peak Test

7. Test 5: Cinematic dengan Veo 3 → save + score
8. **Resubmit Test 1 yang sama** untuk consistency check (apakah hasil sama tiap regenerate?)
9. Note queue time peak vs off-peak

## Hari ke-2

10. Calculate weighted total score
11. Decision based on framework
12. Action: Subscribe / Cari Alternatif / Direct

---

# 📝 Test Result Log Template

> Copy untuk dokumentasi.

```
=== BOT VALIDATION TEST RESULTS ===
Tanggal Test: ___________
Bot Name/Link: ___________
Paket: ___________

TEST 1 — Talking Head (Kling 3 Pro):
- Score: __/8
- Queue time: __ minutes
- Notes:

TEST 2 — Hand Gesture (Motion v3 Pro):
- Score: __/8
- Queue time: __ minutes
- Notes:

TEST 3 — Unboxing (Seedance Pro):
- Score: __/8
- Queue time: __ minutes
- Notes:

TEST 4 — Character Consistency (Nano Banana Pro):
- Score: __/8
- Notes:
- 🚨 CRITICAL: __/8 (must be ≥6)

TEST 5 — Cinematic (Veo 3):
- Score: __/8
- Audio support: Y/N
- Notes:

OPERATIONAL:
- Watermark? Y/N
- Resolution: ___p
- 9:16 support all models? Y/N
- Customer support response: __ hours

WEIGHTED TOTAL: __/8
DECISION: SUBSCRIBE / WAIT / SKIP
```

---

# 🎯 Tips Tambahan untuk Hasil Maksimal

## Format Prompt yang Optimal

**Anatomi prompt yang bagus untuk image-to-video bot**:
```
[Same woman in the photo]              ← Anchor ke reference
[Setting & background detail]          ← Lokasi spesifik
[Action / pose]                        ← Apa yang dilakukan
[Expression / emotion]                 ← Mood
[Outfit detail]                        ← Wardrobe
[Signature elements: eyeliner, earring] ← Lock identity
[Skin tone reminder]                   ← Sawo matang
[Lighting]                             ← Mood lighting
[Photorealistic, 9:16, X seconds]      ← Technical spec
```

## Common Pitfalls

| Mistake | Why Fails | Fix |
|---|---|---|
| Prompt terlalu panjang (>500 kata) | Model bingung, output tidak fokus | Pertahankan 80-150 kata |
| Tidak mention "same woman in photo" | AI bisa generate wajah random | Selalu anchor ke reference |
| Tidak specify outfit | AI random outfit, ga konsisten | Lock outfit eksplisit |
| Lupa "photorealistic" | Hasil bisa cartoony / 3D | Wajib include |
| Mention banyak character | Model bingung | Stick ke 1 character per prompt |

## Kalau Test 4 Borderline (5-6/8)

Kalau Character Consistency marginal:
1. Coba prompt lebih ketat — tambah "EXACTLY identical face, same person, do not change facial features"
2. Test 3 model berbeda untuk outfit variation (Nano Banana Pro vs Flux vs MJ via bot)
3. Kalau tetap fail = bot ini ga cocok, **wajib pindah** ke direct LoRA training

---

> **Reminder**: Investasi 1 hari testing = save Rp 4.8jt/tahun kalau bot ternyata jelek. Jangan terburu subscribe Unlimited Rp 400K tanpa test.
