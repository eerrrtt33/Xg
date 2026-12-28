---
name: islamic-motion
description: يصنع فيديو موشن جرافيك ديني عربي MP4 بـ Remotion بدون موسيقى ولا مؤثرات ولا ذوات أرواح، بتعليق صوتي مفحوص النطق، والآيات تُعرض بصمت من نص جاهز. استخدمه كلما طلب المستخدم فيديو أو ريلز أو شورتس دينياً أو تذكيرياً بالعربي.
---

# موشن جرافيك ديني عربي

## البداية
الفكرة من رسالة المستخدم. اسأل فقط عن الأبعاد (`720x1280`، `1280x720`، `1080x1080`) والصوت (`5` هادئ، `6` دافئ)، والمدة اختيارية.

## القواعد
- لا موسيقى ولا مؤثرات صوتية، ولا ذوات أرواح بأي شكل.
- لا تكتب آية من ذاكرتك ولا تنطقها آلياً: اكتب رقمها فقط `[قرآن 94:5-6]`.
- الأحاديث: الصحيح والحسن مع المصدر، بعد التحقق من مرجع موثوق. إن لم تستطع فأخبر المستخدم.
- لا تخترع أحكاماً ولا تفسيراً.

## الخطوات
1. احفظ هذا الملف باسم `SKILL.md` في مجلد عمل فارغ واستخرج الملفات:
```sh
python3 - <<'PY'
import re, os
md = open("SKILL.md", encoding="utf-8").read()
for p, c in re.findall(r"^### `(.+?)`\n````\w*\n(.*?)^````$", md, re.M | re.S):
    os.makedirs(os.path.dirname(p) or ".", exist_ok=True)
    open(p, "w", encoding="utf-8").write(c)
PY
```
2. `sh setup.sh && . .venv/bin/activate` (يحتاج Python و Node.js و ffmpeg وإنترنت). المتصفح: يستخدم `CHROME=/path` أو Chrome/Chromium المثبت، وإلا ينزّله من npm على Linux x86_64 (`@sparticuz/chromium`)، وعلى غيره ينزّله Remotion. إن فشل تشغيله بسبب مكتبة ناقصة مثل `libnss3` فثبّتها بـ apt. حزمة `chromium-browser` في Ubuntu مجرد محوّل إلى snap ولا تعمل داخل الحاويات.
3. اكتب `script.txt`، جملة قصيرة مشكّلة في كل سطر:
```
مَهْمَا ضَاقَتْ بِكَ الْأَيَّامُ، فَلَا تَيْأَسْ.
[قرآن 94:5-6]
[حديث] إِنَّمَا الْأَعْمَالُ بِالنِّيَّاتِ | رواه البخاري
```
4. `python3 voice.py script.txt 5` (يجرب وحده عدة سرعات ودقات توليد وصيغ وقف).
5. **صمم الفيديو** واكتب `src/Design.jsx` من الصفر (القسم التالي).
6. `python3 render.py --size 720x1280`
7. افتح كل صورة في `check/`، وأصلح أي تداخل أو نص باهت، ثم سلّم `output.mp4`.

## التصميم: كل فيديو مختلف
المهارة لا تحتوي تصميماً جاهزاً عمداً. قبل كتابة الكود اقرأ `designs.md` إن وجد (واسأل المستخدم عن شكل فيديوهاته السابقة إن لم يوجد)، ثم اكتب سطراً بفكرة بصرية مستمدة من **موضوع هذا الفيديو**، واختر ما يختلف عن السابق في ثلاثة على الأقل:
- **التكوين:** وسط، عمود جانبي، ثلث سفلي، علوي، إطار، تقسيم الشاشة.
- **الخلفية:** هندسة إسلامية، خط أفق وطبيعة، عمارة (قوس، محراب، مشربية)، خطوط مخطوطة، مساحة فارغة مع ملمس.
- **الحركة:** خط يرسم نفسه، كشف بقناع، انزياح طبقات، تقريب بطيء، انتقال هندسي.
- **اللون والنص:** لوحة جديدة، وطريقة ظهور `words` أو `wipe` أو `fade`.

بعد التسليم أضف الفكرة وألوانها في `designs.md`.

### الألوان
- خلفية داكنة جداً ومسطحة (قريبة من الأسود بميل لون واحد)، ونص عاجي لا أبيض ناصع، ولون مميز واحد مطفأ.
- أمثلة للإلهام لا للتكرار: `#0b0b0a`/`#e8e1d1`/`#8f6f45`، `#06110f`/`#dfe3da`/`#4f7c6c`، `#130a0b`/`#e7dcd0`/`#8a4f45`، `#0a0c13`/`#dcdee3`/`#66759a`.
- تجنب ما يعطي طابع الذكاء الاصطناعي: التدرج الأزرق أو البنفسجي، التوهج، الذهبي اللامع، النجوم المتلألئة في كل مكان، وتكديس الزخارف. عنصر واحد قوي ومساحة فارغة.

### عقد `src/Design.jsx`
يصدّر `Background` (طوال الفيديو) و`Scene({seg, index, length})` (لكل مشهد). للنص استخدم دائماً المكوّن الجاهز من `'./index'`:
`<ArabicText seg={seg} length={length} ink accent reveal align top left width maxHeight scale />`
الحركة عبر `useCurrentFrame` فقط (لا CSS animation). لا تحريك للحروف العربية منفردة. في الآيات الطويلة أخفت الزخرفة خلف النص.

## حل مشاكل النطق
لا ترسم الفيديو قبل أن يجتاز كل مشهد. عند فشل مشهد جرب بالترتيب، وأعد `voice.py` بعد كل محاولة:

1. صحح التشكيل، وابحث في الويب عن ضبط الكلمة إن لم تكن متأكداً.
2. أضف طريقة نطق بعد `||` ويبقى النص المعروض سليماً: `فَرَجًا. || فَرَجَنْ.` أو فك التنوين والشدة، أو اكتب الأرقام والاختصارات بالحروف.
3. قسّم السطر إلى جمل أقصر، أو أعد التوليد بـ `--redo 3`.
4. للكلام العادي فقط: استبدل الكلمة الصعبة بمرادف بعد موافقة المستخدم. لا تغير لفظ آية أو حديث.
5. جرب الصوت الآخر للفيديو كله.
6. ابحث عن محرك نطق عربي أفضل رخصته تسمح، وجربه على الأسطر الفاشلة قبل اعتماده.
7. اطلب من المستخدم تسجيل الجملة بصوته واحفظها `recordings/3.wav` (رقم المشهد)، فتحل محل الصوت الآلي.

قد يكون الخطأ من Whisper لا من الصوت: أرسل للمستخدم المقطع من `listen/`، وإن أقره فاستخدم `--accept 3`. لا تقبل مشهداً لم يسمعه أحد.
Whisper لا يفحص الحركات، فاطلب من المستخدم سماع الفيديو كاملاً قبل النشر.

## ملاحظات
- Remotion مجاني للأفراد والجهات حتى 3 موظفين، وما فوق ذلك يحتاج رخصة شركة.
- نص القرآن من QuranEnc عبر `quran-json` (CC BY 4.0). الصوت Supertonic 3 (OpenRAIL-M). الخطوط OFL.

## الملفات
هذا المحرك فقط (صوت ونص وتوقيت). لا تعدله لتغيير الشكل.

### `setup.sh`
````sh
#!/bin/sh
# شغّله داخل مجلد عمل فارغ. يحتاج python3 و pip و curl و tar و ffmpeg
set -e
python3 -m venv .venv
. ./.venv/bin/activate
python -m pip install sherpa-onnx==2.0.4 soundfile==0.14.0 numpy pillow==13.0.0
M=https://github.com/k2-fsa/sherpa-onnx/releases/download
curl -fsSL $M/tts-models/sherpa-onnx-supertonic-3-tts-int8-2026-05-11.tar.bz2 | tar xj
curl -fsSL $M/asr-models/sherpa-onnx-whisper-small.tar.bz2 | tar xj
mkdir -p public
G=https://raw.githubusercontent.com/google/fonts/main/ofl
curl -fsSL -o public/f.ttf "$G/cairo/Cairo%5Bslnt%2Cwght%5D.ttf"
curl -fsSL -o public/q.ttf "$G/amiriquran/AmiriQuran-Regular.ttf"
# نص القرآن (مصدره QuranEnc عبر حزمة quran-json، رخصة CC BY 4.0)
curl -fsSL https://registry.npmjs.org/quran-json/-/quran-json-3.1.2.tgz | tar xzO package/dist/quran.json > quran.json
python3 - <<'PY'
import hashlib, sys
h = hashlib.sha256(open("quran.json", "rb").read()).hexdigest()
if h != "d8a8adff387f60ce3ff7dbe3238dd9b27120bfe29d8fcb07ad2e89cad37cefd4":
    sys.exit("ملف القرآن لا يطابق البصمة المعتمدة")
PY
command -v npm >/dev/null || { echo "ثبّت Node.js"; exit 1; }
npm install --no-audit --no-fund
# المتصفح: المثبت عندك، وإلا من npm (Linux x86_64)، وإلا تنزيل Remotion
if [ -z "$CHROME" ] && ! command -v google-chrome >/dev/null && ! command -v chromium >/dev/null; then
  if [ "$(uname -sm)" = "Linux x86_64" ]; then
    npm install --no-audit --no-fund @sparticuz/chromium@141.0.0
  else
    npx remotion browser ensure
  fi
fi
echo "تم التثبيت"
````

### `package.json`
````json
{"name":"islamic-motion","private":true,"dependencies":{
"@remotion/cli":"4.0.540","@remotion/shapes":"4.0.540","@remotion/transitions":"4.0.540","remotion":"4.0.540",
"react":"19.2.0","react-dom":"19.2.0"}}
````

### `voice.py`
````python
"""python3 voice.py script.txt [sid] [--accept 2,5] [--redo 3]
أسطر السكربت:
  نص مشكّل                                  -> يُنطق ويُعرض
  نص العرض || طريقة كتابته للنطق             -> يُعرض الأول ويُنطق الثاني
  [قرآن 94:5-6]                              -> من quran.json، يُعرض بصمت
  [حديث] نص الحديث | المصدر || نطق اختياري    -> يُنطق ويُعرض المصدر
recordings/3.wav  : تسجيل بشري يحل محل صوت المشهد 3
--accept 2,5      : اعتمد مشاهد سمعتها بنفسك رغم ملاحظة Whisper
--redo 3          : ولّد المشهد 3 من جديد
"""
import sys, os, re, json, difflib, hashlib, argparse
import numpy as np, soundfile as sf, sherpa_onnx as so

ap = argparse.ArgumentParser(usage=__doc__)
ap.add_argument("script"); ap.add_argument("sid", nargs="?", type=int, default=5)
ap.add_argument("--accept", default=""); ap.add_argument("--redo", default="")
args = ap.parse_args(); sid = args.sid
accept = {int(x) for x in args.accept.split(",") if x}
redo = {int(x) for x in args.redo.split(",") if x}
quran = json.load(open("quran.json", encoding="utf-8"))

def norm(t):
    t = re.sub(r"[\u0610-\u061A\u064B-\u065F\u0670\u06D6-\u06ED\u0640]", "", t)
    t = t.translate(str.maketrans("أإآٱىةؤئ", "اااايهوي"))
    return " ".join(re.sub(r"[^\u0621-\u064A0-9a-zA-Z ]", " ", t).split())

def skel(t):  # هيكل بلا ألفات، لمقارنة الإملائي بالعثماني تقريبياً
    return [w for w in (x.replace("ا", "").replace("ء", "") for x in norm(t).split()) if w]

N = 4
grams = set()
for s in quran:
    w = skel(" ".join(v["text"] for v in s["verses"]))
    grams.update(tuple(w[i:i+N]) for i in range(len(w)-N+1))

items = []
for no, line in enumerate(open(args.script, encoding="utf-8-sig"), 1):
    line = line.strip()
    if not line: continue
    if line.startswith("[قرآن"):
        m = re.fullmatch(r"\[قرآن\s+(\d+):(\d+)(?:-(\d+))?\]", line)
        if not m: sys.exit(f"سطر {no}: اكتب الآية بالرقم فقط، مثل [قرآن 94:6]")
        s, a, b = int(m[1]), int(m[2]), int(m[3] or m[2])
        if not (1 <= s <= 114 and 1 <= a <= b <= len(quran[s-1]["verses"])):
            sys.exit(f"سطر {no}: رقم سورة أو آية غير صحيح")
        for v in quran[s-1]["verses"][a-1:b]:  # كل آية في مشهد
            items.append({"type": "quran", "text": v["text"],
                          "source": f"سورة {quran[s-1]['name']} — الآية {v['id']}"})
        continue
    kind, source = "speech", ""
    line, _, say = (p.strip() for p in line.partition("||"))
    if line.startswith("[حديث]"):
        parts = line[len("[حديث]"):].split("|")
        if len(parts) != 2 or not parts[1].strip(): sys.exit(f"سطر {no}: الحديث يحتاج مصدراً بعد |")
        kind, line, source = "hadith", parts[0].strip(), parts[1].strip()
    elif line.startswith("["): sys.exit(f"سطر {no}: وسم غير معروف")
    w = skel(line)
    if any(c in line for c in "﴿﴾۝") or any(tuple(w[i:i+N]) in grams for i in range(len(w)-N+1)):
        sys.exit(f"سطر {no}: يبدو أنه يحتوي آية. استخدم [قرآن سورة:آية]")
    items.append({"type": kind, "text": line, "source": source, "say": say or line})
if not items: sys.exit("السكربت فارغ")

d = "sherpa-onnx-supertonic-3-tts-int8-2026-05-11"
tts = so.OfflineTts(so.OfflineTtsConfig(model=so.OfflineTtsModelConfig(
    supertonic=so.OfflineTtsSupertonicModelConfig(
        duration_predictor=f"{d}/duration_predictor.int8.onnx",
        text_encoder=f"{d}/text_encoder.int8.onnx",
        vector_estimator=f"{d}/vector_estimator.int8.onnx",
        vocoder=f"{d}/vocoder.int8.onnx", tts_json=f"{d}/tts.json",
        unicode_indexer=f"{d}/unicode_indexer.bin", voice_style=f"{d}/voice.bin"),
    num_threads=2, provider="cpu")))
w = "sherpa-onnx-whisper-small/small-"
asr = so.OfflineRecognizer.from_whisper(encoder=w+"encoder.onnx",
    decoder=w+"decoder.onnx", tokens=w+"tokens.txt", language="ar")

def score(target, x, sr):
    st = asr.create_stream(); st.accept_waveform(sr, x); asr.decode_stream(st)
    heard = st.result.text
    return difflib.SequenceMatcher(None, norm(target), norm(heard)).ratio(), heard

def variants(say):  # صيغ لا تغيّر الكلمات ولا حركاتها الداخلية
    bare_end = re.sub(r"[\u064B-\u0650\u0652]+(?=[.،؟!]*$)", "", say)  # الوقف على آخر الكلمة
    return list(dict.fromkeys([say, bare_end.rstrip(".") + ".", say.rstrip(".") + "."]))

def generate(it):
    best = None
    for steps, speed in ((8, .95), (16, .92), (32, .9), (32, 1.0)):
        for v in variants(it["say"]):
            cfg = so.GenerationConfig(); cfg.sid = sid; cfg.speed = speed
            cfg.num_steps = steps; cfg.extra = {"lang": "ar"}
            a = tts.generate(v, cfg)
            x = np.array(a.samples, dtype=np.float32)
            sc, heard = score(it["text"], x, a.sample_rate)
            if best is None or sc > best[0]: best = (sc, heard, x, a.sample_rate)
            if sc == 1: return best
    return best

os.makedirs("listen", exist_ok=True)
SR = 44100
chunks, bad = [], []
def resample(x, sr):
    if x.ndim > 1: x = x.mean(axis=1)
    return np.interp(np.arange(int(len(x)*SR/sr))*sr/SR, np.arange(len(x)), x).astype(np.float32)

for i, it in enumerate(items, 1):
    if it["type"] == "quran":
        letters = len(norm(it["text"]).replace(" ", ""))
        chunks.append(np.zeros(int(max(4.5, letters * 0.14) * SR), dtype=np.float32))
        continue
    rec = f"recordings/{i}.wav"
    if os.path.exists(rec):
        x, sr = sf.read(rec, dtype="float32"); chunks.append(resample(x, sr))
        print(f"[{i}] تسجيل بشري"); continue
    key = hashlib.sha1(f"{sid}|{it['text']}|{it['say']}".encode()).hexdigest()[:8]
    clip = f"listen/{i:02d}_{key}.wav"
    if os.path.exists(clip) and i not in redo:  # نفس الصوت الذي سمعته، بلا توليد جديد
        x, sr = sf.read(clip, dtype="float32"); sc, heard = score(it["text"], x, sr)
    else:
        sc, heard, x, sr = generate(it)
        sf.write(clip, x, sr)
    if len(x) / sr > 28: sys.exit(f"المشهد {i} أطول من 28 ثانية، قسّم السطر")
    print(f"[{i}] {sc:.0%}  {clip}\n  النص:    {it['text']}\n  المسموع: {heard}")
    if sc < 1 and i not in accept: bad.append(i)
    chunks.append(resample(x, sr))

gap = np.zeros(int(0.85 * SR), dtype=np.float32)
out, segs, n = [np.zeros(int(0.5 * SR), dtype=np.float32)], [], int(0.5 * SR)
for it, c in zip(items, chunks):
    segs.append({"type": it["type"], "text": it["text"], "source": it["source"],
                 "start": n / SR, "end": (n + len(c)) / SR})
    out += [c, gap]; n += len(c) + len(gap)
os.makedirs("public", exist_ok=True)
if os.path.exists("t.json"): os.remove("t.json")
if bad:
    sys.exit(f"المشاهد {bad} لم تجتز الفحص. عالجها قبل الرسم (انظر SKILL.md)")
sf.write("public/v.wav", np.concatenate(out), SR)
json.dump({"segments": segs, "duration": n / SR}, open("t.json", "w", encoding="utf-8"), ensure_ascii=False, indent=1)
print(f"المدة: {n/SR:.1f} ثانية")
````

### `render.py`
````python
"""python3 render.py [--size 720x1280] [--out output.mp4]"""
import argparse, hashlib, json, os, shutil, subprocess, sys
ap = argparse.ArgumentParser()
ap.add_argument("--size", default="720x1280"); ap.add_argument("--out", default="output.mp4")
a = ap.parse_args()
if not os.path.exists("t.json"): sys.exit("شغّل voice.py أولاً حتى يجتاز الفحص")
if not os.path.exists("src/Design.jsx"): sys.exit("اكتب src/Design.jsx لهذا الفيديو (انظر SKILL.md)")
p = json.load(open("t.json", encoding="utf-8"))
design = hashlib.sha1(open("src/Design.jsx", "rb").read()).hexdigest()
video = hashlib.sha1(json.dumps([s["text"] for s in p["segments"]]).encode()).hexdigest()
log = [l.split() for l in open("designs.log")] if os.path.exists("designs.log") else []
if any(d == design and v != video for d, v in log): sys.exit("هذا التصميم استُخدم لفيديو سابق. صمم واحداً جديداً")
w, h = map(int, a.size.split("x")); p.update(width=w, height=h)
json.dump(p, open("props.json", "w", encoding="utf-8"), ensure_ascii=False)
chrome = os.environ.get("CHROME") or shutil.which("google-chrome") or shutil.which("chromium")
if not chrome and os.path.isdir("node_modules/@sparticuz/chromium"):  # يُفك في /tmp
    js = "import('@sparticuz/chromium').then(m=>m.default.executablePath()).then(p=>console.log(p))"
    chrome = subprocess.check_output(["node", "-e", js], text=True).strip().splitlines()[-1]
browser = [f"--browser-executable={chrome}"] if chrome and not chrome.startswith("/snap") else []
run = lambda *c: subprocess.run(["npx", "remotion", *c, "--props=props.json", *browser], check=True)
shutil.rmtree("check", ignore_errors=True); os.makedirs("check")
for i, s in enumerate(p["segments"], 1):
    run("still", "src/index.jsx", "video", f"check/scene_{i:02d}.png", f"--frame={int((s['start'] + s['end']) * 15)}")
run("render", "src/index.jsx", "video", a.out)
if [design, video] not in log: open("designs.log", "a").write(f"{design} {video}\n")
print(a.out, "| افحص مجلد check/")
````

### `src/index.jsx`
````jsx
// المحرك الثابت: خطوط وصوت وتوقيت ونص عربي. التصميم كله في Design.jsx ويُكتب من جديد لكل فيديو.
import React, {useLayoutEffect, useRef, useState} from 'react';
import {AbsoluteFill, Audio, Composition, Sequence, continueRender, delayRender, interpolate,
  registerRoot, spring, staticFile, useCurrentFrame, useVideoConfig} from 'remotion';
import * as Design from './Design';

const FPS = 30;
const fonts = delayRender('fonts');
Promise.all([['Text', 'f.ttf'], ['Quran', 'q.ttf']].map(([n, f]) =>
  new FontFace(n, `url(${staticFile(f)})`).load().then((x) => document.fonts.add(x))
)).then(() => continueRender(fonts));

/* reveal: 'words' | 'wipe' | 'fade'. الموضع والعرض نسب من الشاشة */
export const ArabicText = ({seg, length, ink, accent, reveal = 'words', align = 'center',
  top = 0.45, left = 0.09, width = 0.82, maxHeight = 0.5, scale = 0.075}) => {
  const f = useCurrentFrame();
  const {width: W, height: H, fps} = useVideoConfig();
  const U = Math.min(W, H);
  const q = seg.type === 'quran';
  const text = q ? seg.text.replace(/\u0657/g, '\u08f0').replace(/\u065e/g, '\u08f1').replace(/\u0656/g, '\u08f2') : seg.text;
  const box = useRef(null);
  const [handle] = useState(() => delayRender('fit'));
  const [size, setSize] = useState(Math.round(U * scale));
  useLayoutEffect(() => {
    document.fonts.ready.then(() => {
      const el = box.current;
      let s = Math.round(U * scale);
      el.style.fontSize = s + 'px';
      while ((el.offsetHeight > H * maxHeight || el.scrollWidth > el.clientWidth) && s > 16) el.style.fontSize = (s -= 2) + 'px';
      setSize(s);
      continueRender(handle);
    });
  }, []);
  const words = text.split(' ');
  const step = Math.min(3, (length * 0.4) / words.length);
  const fade = interpolate(f, [0, 18], [0, 1], {extrapolateRight: 'clamp'});
  const wipe = interpolate(f, [0, 30], [100, 0], {extrapolateRight: 'clamp'});
  const out = interpolate(f, [length - 12, length], [1, 0], {extrapolateLeft: 'clamp', extrapolateRight: 'clamp'});
  return <div style={{position: 'absolute', top: H * top, left: W * left, width: W * width,
    transform: 'translateY(-50%)', textAlign: align, direction: 'rtl', opacity: out}}>
    <div ref={box} style={{fontFamily: q ? 'Quran' : 'Text', fontSize: size, lineHeight: q ? 2.2 : 1.85, color: ink,
      opacity: reveal === 'fade' ? fade : 1, clipPath: reveal === 'wipe' ? `inset(-20% 0 -20% ${wipe}%)` : undefined}}>
      {words.map((w, i) => {
        const p = reveal === 'words' ? spring({frame: f - i * step, fps, config: {damping: 200}}) : 1;
        return <React.Fragment key={i}><span style={{display: 'inline-block', opacity: p,
          transform: `translateY(${(1 - p) * size * 0.45}px)`}}>{w}</span>{' '}</React.Fragment>;
      })}
    </div>
    {seg.source && <div style={{fontFamily: 'Text', fontSize: U * 0.032, color: accent, marginTop: U * 0.035, opacity: fade}}>{seg.source}</div>}
  </div>;
};

const Video = ({segments, duration}) => <AbsoluteFill>
  <Design.Background duration={duration} />
  {segments.map((s, i) => {
    const from = Math.round((s.start - 0.3) * FPS);
    const length = Math.round((s.end + 0.4) * FPS) - from;
    return <Sequence key={i} from={from} durationInFrames={length}>
      <Design.Scene seg={s} index={i} length={length} />
    </Sequence>;
  })}
  <Audio src={staticFile('v.wav')} />
</AbsoluteFill>;

registerRoot(() => <Composition id="video" component={Video} fps={FPS} width={720} height={1280} durationInFrames={30}
  defaultProps={{segments: [], duration: 1, width: 720, height: 1280}}
  calculateMetadata={({props}) => ({durationInFrames: Math.ceil(props.duration * FPS), width: props.width, height: props.height})} />);
````
