# 🎯 Sync.so-Compatible Prompts — Day 4-6 Batch + D3 Replacements

> **Discovery**: Old prompts (voiceover-optimized) menyebabkan artifacts saat di-process via Sync.so.
> **Validated**: 5/7 success rate dengan old prompts. Issue: D3-S2 (hand morph) & D3-S3 (face wobble).
> **Solution**: 6 Design Rules untuk Sync.so-compatible animation.

---

## 1. Root Cause Analysis

### Why D3-S2 & D3-S3 Failed?

| Video | Issue | Root Cause |
|---|---|---|
| **D3-S2 OOTD Daster** | Tangan hilang | Prompt: "twirl pose" → tangan masuk-keluar frame |
| **D3-S3 Curhat Rambut** | Muka goyang | Prompt: "slow head movement" → motion clash |

### How Sync.so Works

```
Sync.so process:
1. Take base video (Kling animation)
2. ANALYZE face/lip area di setiap frame
3. REPLACE mouth movement match dengan voice
4. PRESERVE rest of frame as-is

If base has stable face + locked hands → Perfect output
If base has wobbly face + moving hands → Artifacts
```

---

## 2. The 6 Sync.so Design Rules

1. **Face Stable** — max 5° head tilt
2. **Mouth Neutral** — closed/relaxed in base (Sync.so will animate)
3. **Hands Locked** — single position throughout
4. **Static Camera** — no motion
5. **Subtle Motion Only** — blinks, slight smile
6. **No Dramatic Actions** — no twirl/walk/cook/style

---

## 3. Replacement: BUF-3 (untuk D3-S2) — Tutorial Eyeliner

### Image Prompt (Rp 400)
```
A youthful 23-year-old Indonesian woman with very fresh young face, soft cheeks, looking 22-24 years old maximum (NOT 30+). Sawo matang warm tan skin. Short feminine pixie haircut about 4cm with soft layers. Bright almond doe eyes intent and focused. Bold black winged eyeliner. Soft pink glossy lips with subtle focused expression. Sitting at small vanity table in cozy boarding room, holding eyeliner pencil near eye in ONE HAND (locked grip), other hand resting on table surface (locked). Looking up at angle as if checking small mirror. Background: simple vanity setup with makeup products visible. Bright tutorial-style lighting. Static framing, hands LOCKED in position. Photorealistic vertical 9:16 portrait, beauty tutorial aesthetic.
```

### Video Animation (Kling v2.1 5s, Rp 1.200)
```
Woman in the photo holds eyeliner pencil near eye in fixed position throughout 5 seconds. Subtle natural blinks. Slight focused expression. Mouth closed neutral relaxed. Hand holding eyeliner stays locked, other hand stays locked on table. NO dramatic motion, NO styling actions. Static framing. Photorealistic vertical 9:16, 5 seconds.
```

### Voice Script (Sync.so input)
```
Tutorial eyeliner bold ala Cepi! Tarik garis tipis dari ujung mata, naik ke atas, tebalin sedikit, wing keluar 5 milimeter. Done! Eyeliner ini favorit aku 35 ribu di Shopee, murah tapi tahan lama!
```

---

## 4. Replacement: BUF-6 (untuk D3-S3) — Curhat Insecure

### Image Prompt (Rp 400)
```
A youthful 23-year-old Indonesian woman with very fresh young face, soft cheeks, looking 22-24 years old maximum. Sawo matang warm tan skin. Short feminine pixie haircut about 4cm with soft layers. Bright almond doe eyes with vulnerable but warm expression. Bold black winged eyeliner. Soft pink lips with subtle gentle smile. Sitting on edge of bed in dimly lit boarding room with floral bedsheet, ONE HAND resting gently on chest (locked, soft pose), other hand on lap (locked). Background: cozy bedroom with warm fairy lights creating bokeh. Soft warm intimate lighting at night. Static medium shot, hands LOCKED in soft positions. Photorealistic vertical 9:16, vulnerable emotional close-up.
```

### Video Animation (Kling v2.1 10s, Rp 2.400)
```
Woman in the photo sits in static pose throughout 10 seconds. Hand on chest stays locked in soft position. Other hand stays locked on lap. ONLY subtle motion: natural slow blinks, gentle eye glance from down to camera, very subtle gentle smile slowly emerging in last 3 seconds. NO head turns, NO dramatic body movement. Mouth relaxed neutral closed. Static framing. Photorealistic vertical 9:16, intimate vulnerable mood, 10 seconds.
```

### Voice Script
```
Curhat ya, hari ini aku insecure. Lihat cewek cantik di TL, rambut panjang, kulit putih. Aku liat cermin, cepak, sawo matang. Sebentar aku sedih. Tapi lalu inget, cantik itu ga ada satu standar. Cantik itu confident sama diri sendiri. Sayang, yang nemu video ini, kalian juga cantik kok!
```

---

## 5. Day 4 Prompts

### D4-S1 — Stitch Reaksi Netizen (10s, Sassy)

**Image**:
```
A youthful 23-year-old Indonesian woman with very fresh young face. Sawo matang warm tan skin. Feminine pixie 4cm hair. Bright almond eyes with judgmental sassy expression, raised one eyebrow. Bold black winged eyeliner. RED LIPSTICK (savage mode) with subtle smirk. Sitting on bed leaning back relaxed, ONE ELBOW resting on raised knee (locked), other hand resting on bed surface (locked). Background: cozy boarding room. Indoor warm afternoon lighting. Static medium shot, both arms locked. Photorealistic vertical 9:16, sassy reply-comment aesthetic.
```

**Animation (Kling v2.1 10s)**:
```
Woman in the photo sits in static sassy pose throughout 10 seconds. Both hands LOCKED in position (elbow on knee, other on bed). Subtle eye roll once mid-clip, returning to camera with smirk. Slight raised eyebrow throughout. Mouth slight subtle smirk, otherwise relaxed neutral. NO head turns, NO body movement. Photorealistic vertical 9:16, 10 seconds.
```

**Voice**:
```
Yaampun, komen kayak gini lagi nih ya. Pertama, kayak cowok juga ga papa, cowok juga manusia. Kedua, jangan samain identitas sama panjang rambut. Ketiga, sotoy banget kamu! Tapi makasih ya udah kasih engagement, doain rezeki kamu lancar.
```

---

### D4-S2 — Mie Instan Kreatif (10s, NO cooking action)

**Image**:
```
A youthful 23-year-old Indonesian woman with very fresh young face. Sawo matang skin. Feminine pixie 4cm hair. Bold black winged eyeliner. Bright cheerful expression with excited smile, eyes sparkling. Standing in shared kos kitchen background, holding a steaming bowl of mie instan with BOTH HANDS at chest level (locked grip). Bowl visible with steam rising softly. Background: simple kitchen with tile walls. Bright daylight. Static framing, hands LOCKED on bowl. Photorealistic vertical 9:16, food showcase aesthetic.
```

**Animation (Kling v2.1 10s)**:
```
Woman in the photo holds steaming bowl with both hands LOCKED at chest level throughout 10 seconds. Subtle steam rising motion from bowl. Bright cheerful expression with subtle smile build-up. Natural blinks. Slight head nod once when explaining. NO body movement, NO cooking actions. Mouth relaxed neutral closed. Photorealistic vertical 9:16, 10 seconds.
```

**Voice**:
```
Mie instan biasa boring? Coba versi Cepi nih! Mie indomie biasa, tambah keju slice 1, telur orak-arik, sosis dipotong, daun bawang dikit. Mantul! Yaampun enak banget, estimasi total 8 ribu doang!
```

---

### D4-S3 — Ngomel Hari Ini Nyebelin (10s)

**Image**:
```
A youthful 23-year-old Indonesian woman with very fresh young face. Sawo matang skin. Feminine pixie 4cm hair. Bold black winged eyeliner. Soft pink lips slight pout (mild irritation). Standing with ARMS CROSSED in front of chest (LOCKED firmly), slightly annoyed playful expression. Background: cozy boarding room hallway, slightly out of focus. Static medium close-up. Indoor warm afternoon lighting. Arms crossed in fixed position. Photorealistic vertical 9:16, mock annoyed aesthetic.
```

**Animation (Kling v2.1 10s)**:
```
Woman in the photo stands with arms CROSSED LOCKED throughout 10 seconds. Subtle eye roll once mid-clip, returning to camera. Slight raised eyebrow with playful annoyed expression. Slight pout that softens to subtle smile in last 2 seconds. NO body movement, NO arm uncrossing. Mouth relaxed neutral. Photorealistic vertical 9:16, 10 seconds.
```

**Voice**:
```
Stop, aku mau ngomel dulu. Hari ini ada yang nyebelin! Tadi di Indomaret, kasir nya panggil aku MAS. MAS! Padahal aku pake earring chunky, pake lipstick. Yaampun ka. Tapi yaudah, cepak gini juga cantik kok. Yang ga liat, matanya yang bermasalah!
```

---

## 6. Day 5 Prompts

### D5-S1 — Reply Komen Kayak Cowok (10s, Savage)

**Image**:
```
A youthful 23-year-old Indonesian woman with very fresh young face. Sawo matang skin. Feminine pixie 4cm hair. Bold black winged eyeliner. RED LIPSTICK (savage mode) with confident smirk. Sitting cross-legged on bed, ONE HAND resting on knee in fixed position (LOCKED), other hand at side (LOCKED). Background: cozy boarding room with floral sheets. Static medium shot. Cozy warm afternoon lighting. Both hands LOCKED. Photorealistic vertical 9:16, confident savage reply aesthetic.
```

**Animation (Kling v2.1 10s)**:
```
Woman in the photo sits in static savage pose throughout 10 seconds. Both hands LOCKED. Subtle confident smirk throughout, slight raised eyebrow. Single eye glance up then back to camera mid-clip. NO body movement, NO arm gestures. Mouth subtle smirk, otherwise neutral relaxed. Photorealistic vertical 9:16, 10 seconds.
```

**Voice**:
```
Reply komen yang ini ya, bawel dikit boleh ya? Kamu bilang aku kayak cowok? Pertama, gender bukan dari rambut. Kedua, cowok juga lucu kok. Ketiga, kamu ngeliat aku sambil scroll, berarti dapet engagement, makasih ya. Btw, earring aku 25 ribu dari Shopee, lebih murah dari hate kamu yang ga ada harganya!
```

---

### D5-S2 — OOTD Daster Lucu (5s, NO twirl)

**Image**:
```
A youthful 23-year-old Indonesian woman with very fresh young face. Sawo matang skin. Feminine pixie 4cm hair. Bold black winged eyeliner. Soft pink glossy lips with subtle confident smile. Wearing FLORAL DASTER (Indonesian house dress in cute floral pattern). Standing in front of full-length mirror in cozy boarding room. ONE HAND resting on hip (LOCKED), other hand gently holding edge of daster fabric (LOCKED). Static front-facing pose, NO twirl, NO turning. Background: bedroom with floral bedsheet visible. Bright window lighting. Both hands LOCKED. Photorealistic vertical 9:16, OOTD daster aesthetic.
```

**Animation (Kling v2.1 5s)**:
```
Woman in the photo stands in static OOTD pose throughout 5 seconds. ONE hand on hip LOCKED, other hand holding daster fabric LOCKED. Subtle gentle smile build-up. Natural blink. NO twirl, NO turning, NO dramatic motion. Mouth relaxed neutral. Photorealistic vertical 9:16, 5 seconds.
```

**Voice**:
```
Daster lucu hari ini! Anak kos vibes maksimal! Daster ini 35 ribu di Shopee, adem, lucu, bisa dipake keluar warung pula! Cocok banget untuk WFH. Btw earring nya juga dari Shopee, link nanti ya!
```

---

### D5-S3 — Tour Dapur Sharing (10s, NO walking)

**Image**:
```
A youthful 23-year-old Indonesian woman with very fresh young face. Sawo matang skin. Feminine pixie 4cm hair. Bold black winged eyeliner. Soft pink lips with conspiratorial playful smirk. Standing in shared kos kitchen, ONE HAND gesturing pointing slightly toward off-frame area (locked at one fixed angle, NOT moving), other hand on hip (LOCKED). Looking at camera with sneaky expression, slight raised eyebrow. Background: simple kitchen with small stove visible, cluttered slightly. Static medium shot. Warm afternoon lighting. Both hands LOCKED. Photorealistic vertical 9:16, kepo tour vibe.
```

**Animation (Kling v2.1 10s)**:
```
Woman in the photo stands in static tour pose throughout 10 seconds. Pointing hand LOCKED at single position (NOT moving like tour guide), other hand on hip LOCKED. Subtle conspiratorial smirk throughout. Slight raised eyebrow. Single eye glance toward pointing direction then back to camera. NO walking, NO body movement. Mouth relaxed neutral. Photorealistic vertical 9:16, 10 seconds.
```

**Voice**:
```
Tour part 2, dapur sharing kos! Drama nya banyak loh. Ini kompor sharing 5 anak. Ini panci yang udah penyok. Ini kulkas yang ga ada yang berani buka tengah malam. Dan ini tempat Mbak Yuni suka taro mie instan diem-diem!
```

---

## 7. Day 6 Prompts

### D6-S1 — POV Liat Mantan (10s, Cool)

**Image**:
```
A youthful 23-year-old Indonesian woman with very fresh young face. Sawo matang skin. Feminine pixie 4cm hair. Bold black winged eyeliner. Soft pink lips with cool confident slight smirk. Sitting at outdoor cafe with wooden interior background, sunglasses pushed up to top of head (NOT moving), holding latte cup with BOTH HANDS at chest level (LOCKED grip). Cool confident expression looking directly at camera. Background: warm cafe atmosphere with bokeh. Golden hour warm lighting. Static medium shot. Hands LOCKED on cup. Photorealistic vertical 9:16, closure-era cool aesthetic.
```

**Animation (Kling v2.1 10s)**:
```
Woman in the photo sits in static cool pose throughout 10 seconds. Both hands LOCKED on latte cup. Subtle confident slight smirk that grows slightly more confident in last 3 seconds. Single eye glance away then back to camera mid-clip. NO body movement, NO turning. Mouth relaxed neutral with subtle smile. Photorealistic vertical 9:16, 10 seconds.
```

**Voice**:
```
POV ketemu mantan pertama kali setelah aku cepak. Cinta, kamu potong? Cepi, sekarang nama panggilanku Cepi. Dan dia cuma bisa diem doang, anjir lega banget!
```

---

### D6-S2 — Tutorial Styling Cepak (10s, NO styling action)

**Image**:
```
A youthful 23-year-old Indonesian woman with very fresh young face. Sawo matang skin. Feminine pixie 4cm hair (already styled). Bold black winged eyeliner. Bright cheerful expression looking at camera. Standing in front of bathroom mirror, holding small pomade tube in ONE HAND at chest level showing it (LOCKED), other hand resting near temple touching hair lightly (LOCKED, NOT actively styling). Background: simple bathroom mirror. Static medium shot. Bright window lighting. Both hands LOCKED. Photorealistic vertical 9:16, tutorial showcase aesthetic.
```

**Animation (Kling v2.1 10s)**:
```
Woman in the photo holds pomade tube in fixed showcase position throughout 10 seconds. Both hands LOCKED. Bright cheerful expression with subtle smile build-up. Natural blinks. Slight head nod once when explaining. NO styling motion, NO hair touching motion. Mouth relaxed neutral. Photorealistic vertical 9:16, 10 seconds.
```

**Voice**:
```
Tutorial styling cepak buat cewek, 1 menit kelar! Pomade dikit aja, jangan banyak. Usap merata, tarik ke atas biar ada texture. Jadi! Gampang banget. Pomade ini 30 ribu dari Shopee, awet 3 bulan!
```

---

### D6-S3 — Kepo Mas Adit (10s, Conspiratorial)

**Image**:
```
A youthful 23-year-old Indonesian woman with very fresh young face. Sawo matang skin. Feminine pixie 4cm hair. Bold black winged eyeliner. Soft pink lips slightly parted in conspiratorial whisper position. Peeking from inside boarding room door (only half face and one shoulder visible at door edge), other hand holding edge of door (LOCKED grip). Wide curious eyes with subtle raised eyebrow, conspiratorial expression. Background: hallway dimly lit visible behind. Indoor warm light contrast. Static framing showing peek pose. Hand on door LOCKED. Photorealistic vertical 9:16, kepo whisper aesthetic.
```

**Animation (Kling v2.1 10s)**:
```
Woman in the photo stays in static peek pose throughout 10 seconds. Hand on door edge LOCKED. Wide curious eyes with subtle raised eyebrow. Subtle eye glance to see something off-frame then back to camera. Slight conspiratorial smile build-up in last 3 seconds. NO body movement, NO door movement. Mouth slightly parted in whisper position throughout. Photorealistic vertical 9:16, 10 seconds.
```

**Voice**:
```
Sssst! Kalian harus tau soal Mas Adit, tetangga kos cowok aku. Tiap aku buka pintu, dia kebetulan lewat. Tiap aku masak di dapur, dia kebetulan minum air. KEBETULAN BANGET YA! Ini suka apa kebetulan beneran sih?
```

---

## 8. Cost Breakdown Updated

### Replacements (D3-S2 & D3-S3)
| Item | Cost |
|---|---|
| 2× Image (Nano Banana) | Rp 800 |
| 1× Kling 5s + 1× Kling 10s | Rp 3.600 |
| 2× Sync.so | Rp 4.000 |
| **Total Replacements** | **Rp 8.400** |

### Day 4-6 Batch (9 videos)
| Item | Cost |
|---|---|
| 9× Image (Nano Banana) | Rp 3.600 |
| 1× Kling 5s + 8× Kling 10s | Rp 20.400 |
| 9× Sync.so | Rp 18.000 |
| **Total Day 4-6** | **Rp 42.000** |

### Grand Total Batch 2: **Rp 50.400**

---

## 9. Sync.so Credits Tracker

```
Top up:                     $5 (Rp 97.800) = ~50 video credits
W1D1-D3 free tier:           ~7 credits used (kalau habis)
Replacement & Day 4-6:       11 credits needed
─────────────────────────────────────────────
Sisa estimasi:               ~32+ credits = cukup Day 7-10
```

---

## 10. Workflow Per Video (Updated)

```
1. Generate image (Nano Banana, Rp 400)        — 3 min
2. Animate Kling v2.1 (STATIC POSE prompt)     — 8-15 min
3. Sync.so (video + voice script)              — 3-5 min
4. CapCut (caption + sound + overlay)          — 15 min
5. Export 1080p                                 — 3 min
6. Schedule TikTok                              — 5 min
─────────────────────────────────────────────────
Total: ~35-45 min/video, Rp 4.200-4.600
```

---

## 11. Quality Checklist Per Video

### Pre-Sync.so
- [ ] Animation prompt mengikuti 6 Design Rules
- [ ] Pose static, hands locked
- [ ] Mouth neutral di Kling output
- [ ] Background stable

### Post-Sync.so
- [ ] Lip sync match >95%
- [ ] Wajah Cepi konsisten (no morphing)
- [ ] Hands intact (no disappear)
- [ ] No face wobble
- [ ] 1080p resolution

---

## 12. Lock In: 6 Design Rules untuk SEMUA Future Videos

```
🔒 LOCKED untuk semua video Cepi going forward:

✅ DO:
- Sitting/standing static pose
- Hands locked single position
- Subtle blinks & micro expressions
- Mouth relaxed neutral closed
- Background stable

❌ DON'T:
- Twirl, dance, walk
- Cooking/styling actions
- Hands entering/exiting frame
- Head turns >5°
- Camera dolly/zoom/pan

📌 Mantra: "Static base, dynamic post-processing."
```

---

> **Status**: LOCKED 2026-05-28. Apply 6 Design Rules untuk semua produksi Day 4+.
