---
name: islamic-motion
description: يصنع فيديو موشن جرافيك ديني عربي MP4 جديد ومتنوع بصرياً بدون موسيقى وبدون مؤثرات صوتية وبدون رسم ذوات الأرواح، بتعليق صوتي نقي وهادئ عبر Supertonic 3 (sherpa-onnx، رخصة OpenRAIL-M). يستقبل فكرة الفيديو من المستخدم أولاً ثم يسأل عن الأبعاد والصوت (والمدة اختيارية)، ويعرض الآيات القرآنية على الشاشة بصمت بدل قراءتها آلياً، ويفحص المحتوى والنطق والمشاهد قبل التسليم.
---

# موشن جرافيك ديني عربي (صوت نقي فقط — MP4)

مهارة متخصصة لإنتاج فيديوهات موشن جرافيك دينية عربية بصيغة **MP4**، **متجددة بصرياً في كل مرة** (لا تكرر نفس القالب أو المشاهد أبداً)، مع الالتزام الصارم بالضوابط الشرعية، ومنع الموسيقى والمؤثرات الصوتية، ومنع رسم ذوات الأرواح، والفحص الكامل قبل التسليم.

---

## 1. سير البداية (الفكرة أولاً ثم الأسئلة المختصرة)
- **المستخدم يكتب فكرة الفيديو أو موضوعه في رسالته الأولى** مباشرةً — لا تسأله عن الفكرة إذا كتبها أصلاً.
- بعد قراءة الفكرة، **اسأله هذين السؤالين فقط** (والمدة اختيارية تماماً):
  1. **عرض وأبعاد الفيديو:**
     - **طولي (Reels / TikTok / Shorts):** `720×1280` أو `1080×1920`
     - **عرضي (YouTube):** `1280×720` أو `1920×1080`
     - **مربع (Posts):** `1080×1080`
  2. **اختيار الصوت (صوتان هادئان ومريحان للأذن):**
     - **الصوت الأول (`M1` — `sid=5`):** صوت رجالي هادئ ووقور، مناسب للقصص الدينية والتأملات.
     - **الصوت الثاني (`M2` — `sid=6`):** صوت رجالي دافئ وواضح، مناسب للشرح السلس والفوائد السريعة.
  3. **المدة (اختياري):** إن أراد مدة معينة يكتبها، وإلا تُحسب تلقائياً حسب طول النص.

*(إن طلب المستخدم البدء مباشرة بدون تحديد بعض الخيارات، استخدم الافتراضي: طولي `720×1280`، الصوت `M1` (`sid=5`)، والمدة تلقائية حسب النص.)*

---

## 2. القوانين الصارمة للصوت والقرآن (ممنوع كسرها)
1. **ممنوع الموسيقى منعاً باتاً:** لا موسيقى خلفية، لا نغمات، لا إيقاعات، لا أناشيد موسيقية.
2. **ممنوع المؤثرات الصوتية منعاً باتاً:** لا أصوات انتقالات (`whoosh` / `swoosh`)، لا نقرات، لا تنبيهات، لا أصوات طبيعة أو همهمات أو ضربات.
3. **القرآن الكريم يُعرض على الشاشة بصمت — ممنوع قراءته بالصوت الآلي:**
   - أي آية قرآنية تُكتب في `script.txt` مسبوقة بالوسم `[قرآن]` (مثلاً: `[قرآن] ﴿إِنَّ مَعَ الْعُسْرِ يُسْرًا﴾ — الشرح: 6`).
   - سكربت الصوت `voice.py` يتخطّى أي سطر يبدأ بـ `[قرآن]` تلقائياً ولا يرسله لمحرك `TTS` أبداً.
   - بدلاً من ذلك يضيف **فترة سكون هادئة** تُحسب حسب طول الآية (بحد أدنى 4 ثوانٍ) لتظهر الآية واضحة ومقروءة على الشاشة بكل وقار مع اسم السورة ورقم الآية.
4. **التعليق الصوتي النقي فقط:** الصوت في الفيديو هو القراءة العربية النقية لغير الآيات القرآنية مع وقفات سكون طبيعية.
5. **المحرك والصوت المعتمدان (GitHub + PyPI فقط — بدون Hugging Face وبدون سيرفرات مايكروسوفت):**
   - **النموذج:** `Supertonic 3` (`sherpa-onnx-supertonic-3-tts-int8-2026-05-11.tar.bz2`) يعمل أوفلاين على **CPU** عبر `sherpa-onnx`.
   - **الترخيص:** الكود بترخيص `MIT`، وأوزان النموذج بترخيص `OpenRAIL-M` (مسموح بالاستخدام المجاني والتجاري مع الالتزام بشروط الاستخدام المسؤول وذكر المصدر).
   - **الأصوات:** يحتوي `voice.bin` على 10 أصوات (`F1..F5` = `sid 0..4`، ثم `M1..M5` = `sid 5..9`). المهارة تعتمد الصوتين المريحين **`M1` (`sid=5`)** و**`M2` (`sid=6`)**.
   - **التشكيل:** اكتب النص العربي **مشكّلاً تشكيلاً صحيحاً** لضمان جودة النطق.

---

## 3. قوانين المحتوى الديني والضوابط البصرية (الفحص الإلزامي)

### أ) منع ذوات الأرواح منعاً باتاً
- **ممنوع رسم أو إظهار أي ذوات أرواح بأي شكل** (لا إنسان، لا وجوه، لا أيادٍ، لا ظلال بشرية، لا حيوانات، لا طيور، لا فراشات، لا أسماك).
- **البدائل البصرية المسموحة والراقية:** مساجد ومآذن وقباب، محاريب، فوانيس، مصاحف مفتوحة على حامل، أهلة ونجوم، غيوم وشفق ومطر، زخارف هندسية إسلامية، مسارات ضوء هادئة، جبال وكثبان رملية، بحر وأمواج، أشجار وأوراق ونباتات بدون أي كائن حي.

### ب) التحقق الشرعي والعلمي
- **القرآن الكريم:** تأكد من صحة نص الآية حرفاً بحرف وتشكيلها واسم السورة ورقم الآية. لا تختصر أو تعيد صياغة آية وكأنها نص حرفي.
- **الأحاديث النبوية:** استخدم الأحاديث الصحيحة أو الحسنة فقط، واذكر المصدر (مثل: رواه البخاري / رواه مسلم). تجنب الأحاديث الضعيفة أو الموضوعة أو المنشرة بدون سند صحيح.
- **الأحكام والفتاوى:** لا تخترع أحكاماً شرعية أو تفسيرات من عندك؛ إن لم تكن متأكداً من معلومة دينية فتوقف واذكر ذلك أو اطلب مرجعاً موثوقاً من المستخدم.

### ج) التحقق التقني قبل التسليم
- **فحص النطق (Whisper small):** يُفرَّغ كل سطر صوتي عبر `sherpa-onnx` + `Whisper small` ويُقارن حرفياً بـ `script.txt`؛ إن ظهر خطأ نطق أو بتر كلمة، صحّح التشكيل أو أعد صياغة الكلمة وأعد توليد الصوت.
- **فحص الآيات القرآنية:** تأكد من عدم صدور أي صوت آلي أثناء ظهور الآيات (المسار الصوتي صامت تماماً في توقيت كل سطر `type: "quran"`).
- **فحص مسار الصوت النهائي:** تأكد أن ملف `MP4` النهائي يحتوي فقط على مسار `v.wav` النقي بدون أي طبقة صوتية إضافية.
- **فحص كل مشهد بصرياً:** استخرج لقطة من كل مشهد وتأكد من:
  - خلوّ الشاشة تماماً من أي ذوات أرواح.
  - صحة اتجاه الخط العربي (`direction="rtl"` عبر Pillow بدعم `raqm`) وعدم تقطّع الحروف.
  - عدم خروج النص عن الحواف أو تداخله مع الرسومات في الأبعاد المختارة.
  - مطابقة النص المعروض على الشاشة لما ينطقه الصوت (أو الآية القرآنية المعروضة بصمت).

---

## 4. منع التكرار البصري (كل فيديو له هويته الخاصة)
**ممنوع إنتاج نفس الفيديو بنفس الشكل في كل مرة.** لكل فيديو جديد غيّر **3 عناصر على الأقل** بما يناسب معنى الموضوع:

- **لوحة الألوان والخلفيات:** أزرق ليلي وذهبي للقيام والتأمل، أخضر زمردي وعاجي للرحمة والجنة، رملي دافئ ونحاسي للقصص والسيرة، كحلي هادئ وفضي للعلم والحكمة، سماوي فجري للفجر والذكر...
- **أحجام الخطوط وتوزيعها:** تتكيّف تلقائياً مع أبعاد الفيديو (طولي / عرضي / مربع) بتباين مريح للعين.
- **العناصر الرئيسية والظل السفلي (بدون ذوات أرواح):** ابتكر عنصراً جديداً لكل مشهد وبدّل بيئة الظل السفلي (مآذن وأفق مسجد، جبال، كثبان رملية، موج هادئ، أغصان زيتون، أقواس هندسية إسلامية، أو خلفية هندسية صافية).
- **الحركة والانتقالات:** نوّع بين التلاشي الهادئ (`fade`)، الانزلاق اللطيف (`ease-out slide`)، الكشف التدريجي من اليمين لليسار، والظهور الناعم (`scale-in`).

---

## 5. روابط تحميل كل المكتبات والأدوات (PyPI + GitHub فقط)
لا تستخدم Hugging Face أو خدمات سحابية تتطلب مفاتيح API:

- **sherpa-onnx 2.0.4 (توليد الصوت + تفريغ Whisper):** https://pypi.org/project/sherpa-onnx/2.0.4/
- **soundfile 0.14.0 (قراءة وكتابة ملفات الصوت WAV):** https://pypi.org/project/soundfile/0.14.0/
- **numpy 2.5.4 (معالجة المصفوفات الصوتية):** https://pypi.org/project/numpy/2.5.4/
- **pillow 13.0.0.post1 (رسم الإطارات ودعم العربية `raqm`):** https://pypi.org/project/pillow/13.0.0.post1/
- **نموذج الصوت Supertonic 3 (GitHub Releases — رخصة OpenRAIL-M):**
  https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/sherpa-onnx-supertonic-3-tts-int8-2026-05-11.tar.bz2
- **نموذج تفريغ الصوت Whisper small (GitHub Releases — لفحص النطق):**
  https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-whisper-small.tar.bz2
- **خط Cairo (GitHub — Google Fonts OFL):**
  https://raw.githubusercontent.com/google/fonts/main/ofl/cairo/Cairo%5Bslnt%2Cwght%5D.ttf
- **FFmpeg (لإنتاج الفيديو النهائي بصيغة MP4 ودمج الصوت النقي):**
  https://ffmpeg.org/download.html
- **توثيق Supertonic 3:** https://supertonic3.github.io/
- **مستودع sherpa-onnx:** https://github.com/k2-fsa/sherpa-onnx

---

## 6. خطوات التنفيذ الكاملة (حتى إخراج MP4)
1. **اقرأ فكرة الفيديو** من رسالة المستخدم، ثم اسأله عن **عرض/أبعاد الفيديو** و**الصوت (`M1` أو `M2`)** (والمدة اختيارية).
2. **ثبّت الأدوات** من مجلد عمل فارغ بتشغيل `sh setup.sh`.
3. **اكتب النص وتحقّق منه شرعياً** واحفظه في `script.txt` (جملة في كل سطر؛ ضع `[قرآن]` قبل أي آية قرآنية حتى تُعرض بصمت على الشاشة ولا تُقرأ آلياً).
4. **ولّد الصوت النقي وتحقق من النطق بـ Whisper:**
   ```sh
   python3 voice.py script.txt 5   # للصوت الأول M1 (هادئ ووقور)
   python3 voice.py script.txt 6   # للصوت الثاني M2 (دافئ وواضح)
   ```
   ينتج الملفان `v.wav` (صوت نقي + صمت للآيات) و`t.json` (توقيت ونوع كل مشهد).
5. **ارسم إطارات المشاهد** عبر Pillow (بدون أي ذوات أرواح، مع تصميم مختلف عن الفيديوهات السابقة، وبأبعاد الفيديو المختارة) واحفظها في مجلد `frames/` (بمعدل `24` إطاراً/ثانية) أو مرّرها مباشرةً إلى **FFmpeg**.
6. **أخرج الفيديو النهائي بصيغة MP4 عبر FFmpeg (صوت نقي فقط):**
   ```sh
   ffmpeg -y -framerate 24 -i frames/frame_%05d.png -i v.wav \
     -c:v libx264 -pix_fmt yuv420p -crf 20 -preset medium \
     -c:a aac -b:a 192k -shortest -movflags +faststart \
     output.mp4
   ```
7. **الفيديوهات الطويلة (أكثر من دقيقتين):** قسّم النص إلى أجزاء (دقيقة تقريباً لكل جزء)، أنشئ `part_XX.mp4` لكل جزء واحفظه فور انتهائه، ثم ادمجها بـ:
   ```sh
   ffmpeg -y -f concat -safe 0 -i list.txt -c copy final_output.mp4
   ```
   *(حيث يحتوي `list.txt` على أسطر بصيغة `file 'part_01.mp4'`.)*
8. **نفّذ الفحص النهائي** (شرعي + صوتي + عدم وجود ذوات أرواح + لقطة من كل مشهد) ثم سلّم ملف `output.mp4`.

---

## 7. سكربت التثبيت (`setup.sh`)
```sh
#!/bin/sh
set -e
pip install sherpa-onnx==2.0.4 soundfile==0.14.0 numpy==2.5.4 pillow==13.0.0.post1
curl -fsSL https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/sherpa-onnx-supertonic-3-tts-int8-2026-05-11.tar.bz2 | tar xj
curl -fsSL https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-whisper-small.tar.bz2 | tar xj
curl -fsSL -o f.ttf "https://raw.githubusercontent.com/google/fonts/main/ofl/cairo/Cairo%5Bslnt%2Cwght%5D.ttf"
command -v ffmpeg >/dev/null 2>&1 || echo "تنبيه: ثبّت ffmpeg لإخراج ملف MP4 (https://ffmpeg.org/download.html)"
```

---

## 8. سكربت توليد الصوت النقي وتخطي الآيات والتحقق (`voice.py`)
```python
# usage: python3 voice.py script.txt [sid]
# sid=5 -> M1 (هادئ ووقور) | sid=6 -> M2 (دافئ وواضح)
# ضع [قرآن] في بداية أي سطر يحتوي آية قرآنية لتُعرض على الشاشة بصمت دون قراءة آلية.
import sys, json, numpy as np, soundfile as sf, sherpa_onnx as so

script_path = sys.argv[1]
sid = int(sys.argv[2]) if len(sys.argv) > 2 else 5  # الافتراضي: M1 (sid=5)
speed = 0.95  # سرعة هادئة ومريحة للأذن

d = "sherpa-onnx-supertonic-3-tts-int8-2026-05-11"
tts_config = so.OfflineTtsConfig(
    model=so.OfflineTtsModelConfig(
        supertonic=so.OfflineTtsSupertonicModelConfig(
            duration_predictor=f"{d}/duration_predictor.int8.onnx",
            text_encoder=f"{d}/text_encoder.int8.onnx",
            vector_estimator=f"{d}/vector_estimator.int8.onnx",
            vocoder=f"{d}/vocoder.int8.onnx",
            tts_json=f"{d}/tts.json",
            unicode_indexer=f"{d}/unicode_indexer.bin",
            voice_style=f"{d}/voice.bin",
        ),
        num_threads=2,
        provider="cpu",
    )
)
tts = so.OfflineTts(tts_config)

gen_cfg = so.GenerationConfig()
gen_cfg.sid = sid
gen_cfg.speed = speed
gen_cfg.extra = {"lang": "ar"}

w = "sherpa-onnx-whisper-small/small-"
asr = so.OfflineRecognizer.from_whisper(
    encoder=w + "encoder.int8.onnx",
    decoder=w + "decoder.int8.onnx",
    tokens=w + "tokens.txt",
    language="ar",
)

lines = [l.strip() for l in open(script_path, encoding="utf-8") if l.strip()]
sr = 24000
entries = []

for raw in lines:
    if raw.startswith("[قرآن]"):
        verse_text = raw.replace("[قرآن]", "", 1).strip()
        # مدة عرض هادئة وصامتة للآية (حد أدنى 4.5 ثوانٍ، تزيد حسب طول الآية)
        silent_sec = max(4.5, min(14.0, len(verse_text) * 0.12))
        entries.append(("quran", verse_text, None, silent_sec))
    else:
        audio = tts.generate(raw, gen_cfg)
        sr = audio.sample_rate
        entries.append(("speech", raw, np.array(audio.samples, dtype=np.float32), None))

out = [np.zeros(int(0.5 * sr), dtype=np.float32)]
gap = np.zeros(int(0.85 * sr), dtype=np.float32)  # وقفة طبيعية صامتة بدون أي مؤثرات
segments = []
n = len(out[0])

print("=== فحص الصوت والنطق (Whisper) ===")
for idx, (kind, text, samples, silent_sec) in enumerate(entries, 1):
    if kind == "quran":
        c = np.zeros(int(silent_sec * sr), dtype=np.float32)
        print(f"[{idx}] [قرآن — صمت للعرض على الشاشة ({silent_sec:.1f} ث)]: {text}")
    else:
        c = samples
        # Whisper يعمل على 16kHz
        if sr != 16000:
            x_old = np.linspace(0, 1, len(c))
            x_new = np.linspace(0, 1, int(len(c) * 16000 / sr))
            c16 = np.interp(x_new, x_old, c).astype(np.float32)
            sr_asr = 16000
        else:
            c16, sr_asr = c, sr
        s = asr.create_stream()
        s.accept_waveform(sr_asr, c16)
        asr.decode_stream(s)
        print(f"[{idx}] النص:    {text}")
        print(f"[{idx}] المسموع: {s.result.text}")

    segments.append({
        "type": kind,
        "text": text,
        "start": round(n / sr, 3),
        "end": round((n + len(c)) / sr, 3),
    })
    out.extend([c, gap])
    n += len(c) + len(gap)

final_audio = np.concatenate(out)
sf.write("v.wav", final_audio, sr)
json.dump({"segments": segments, "duration": round(len(final_audio) / sr, 3)}, open("t.json", "w", encoding="utf-8"), ensure_ascii=False, indent=2)
print("seconds:", round(len(final_audio) / sr, 2))
```
