---
name: karim-motion
description: يصنع فيديو موشن جرافيك عربي جديد لأي موضوع، بتعليق صوت كريم (Piper) وبستايل ثابت. استخدمها كلما طلب المستخدم فيديو قصير أو موشن جرافيك عربي بصوت.
---

# موشن جرافيك عربي بستايل كريم

الثابت هو الصوت والستايل. النص والمشاهد والرسومات تُصمم من جديد لكل موضوع، ولا تكرر مشاهد فيديو سابق.

## الصوت (إلزامي)
استخدم **كريم** تحديداً: `ar_JO-kareem-medium` (Piper، عربي أردني). لا تبدّله إلا إذا طلب المستخدم.
- تحميل: https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-piper-ar_JO-kareem-medium.tar.bz2
- السرعة الافتراضية، والنص مشكّل ليتحسن النطق.
- رخصة بيانات الصوت في مصدرها، راجعها قبل الاستخدام التجاري: https://github.com/AliMokhammad/arabicttstrain

## روابط التحميل
- piper-tts 1.9.2: https://pypi.org/project/piper-tts/1.9.2/
- sherpa-onnx 2.0.4: https://pypi.org/project/sherpa-onnx/2.0.4/
- soundfile 0.14.0: https://pypi.org/project/soundfile/0.14.0/
- numpy 2.5.4: https://pypi.org/project/numpy/2.5.4/
- pillow 13.0.0.post1: https://pypi.org/project/pillow/13.0.0.post1/
- Whisper small (للتفريغ): https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-whisper-small.tar.bz2
- خط Cairo: https://raw.githubusercontent.com/google/fonts/main/ofl/cairo/Cairo%5Bslnt%2Cwght%5D.ttf
- FFmpeg: https://ffmpeg.org/download.html

## الخطوات
نفّذ من مجلد عمل فارغ:
1. احفظ سكربت التثبيت أدناه باسم `setup.sh` وشغّله: `sh setup.sh`
2. اكتب نصاً أصلياً للموضوع، مشكّلاً، جملة في كل سطر داخل `script.txt`. عدد الجمل حسب المدة المطلوبة (تقريباً 4 جمل لكل 20 ثانية).
3. احفظ سكربت الصوت أدناه باسم `voice.py` وشغّل `python3 voice.py script.txt` يولّد `v.wav` و`t.json`. قارن تفريغ Whisper بالنص، واضبط طول النص على المدة المطلوبة.
4. اكتب كود رسم جديداً (Pillow + FFmpeg) يناسب الموضوع ويتزامن مع `t.json`.
5. افحص لقطة من كل مشهد قبل التسليم.

## الفيديوهات الطويلة
- أكثر من دقيقتين: قسّم النص إلى أجزاء (دقيقة تقريباً لكل جزء)، ولّد كل جزء صوتاً وفيديو لوحده، ثم ادمجها بـ `ffmpeg -f concat`.
- احفظ كل جزء فور انتهائه حتى يمكن الإكمال من حيث توقف العمل.
- إذا كانت المدة أكبر من قدرة الجهاز (وقت أو مساحة)، أخبر المستخدم قبل البدء واقترح تقسيمها على دفعات.

## الستايل
- طولي 720×1280، 24 إطاراً، المدة: أي مدة يطلبها المستخدم. إذا لم يحددها فاجعلها حسب طول النص.
- خط Cairo: العنوان 62 بوزن 800 ذهبي (232,190,105)، والسطر الثاني 40 بوزن 700 أبيض دافئ (248,244,232).
- خلفية متدرجة داكنة أو دافئة، ولون مختلف لكل مشهد يعبّر عن معناه.
- رسومات مسطحة بسيطة ذهبية وبيضاء بتوهج ناعم، عنصر رئيسي واحد لكل مشهد في النصف العلوي.
- ظل (silhouette) أسفل الشاشة من بيئة الموضوع.
- النص في الثلث السفلي فوق الظل بلا تداخل، وينكشف من اليمين لليسار مع الصوت.
- حركة سلسة (ease-out)، وانتقال تلاشٍ نصف ثانية.
- العربية تحتاج Pillow بدعم raqm (`direction="rtl"`).

## سكربت التثبيت (`setup.sh`)
```sh
#!/bin/sh
set -e
pip install piper-tts==1.9.2 sherpa-onnx==2.0.4 soundfile==0.14.0 numpy==2.5.4 pillow==13.0.0.post1
curl -fsSL https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-piper-ar_JO-kareem-medium.tar.bz2 | tar xj
curl -fsSL https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-whisper-small.tar.bz2 | tar xj
curl -fsSL -o f.ttf "https://raw.githubusercontent.com/google/fonts/main/ofl/cairo/Cairo%5Bslnt%2Cwght%5D.ttf"
```

## سكربت الصوت (`voice.py`)
```python
# usage: python3 voice.py script.txt   (one sentence per line)
import sys, json, numpy as np, soundfile as sf, sherpa_onnx as so
from piper import PiperVoice
m="vits-piper-ar_JO-kareem-medium/ar_JO-kareem-medium.onnx"
v=PiperVoice.load(m,config_path=m+".json")
T=[l.strip() for l in open(sys.argv[1],encoding="utf-8") if l.strip()]
R=[list(v.synthesize(t)) for t in T]; sr=R[0][0].sample_rate
C=[np.concatenate([x.audio_float_array for x in r]) for r in R]
w="sherpa-onnx-whisper-small/small-"
asr=so.OfflineRecognizer.from_whisper(encoder=w+"encoder.int8.onnx",decoder=w+"decoder.int8.onnx",tokens=w+"tokens.txt",language="ar")
out=[np.zeros(int(.5*sr))]; times=[]; n=len(out[0]); gap=np.zeros(int(.8*sr))
for c in C:
    times.append([n/sr,(n+len(c))/sr]); out+=[c,gap]; n+=len(c)+len(gap)
    s=asr.create_stream(); s.accept_waveform(sr,c.astype("float32")); asr.decode_stream(s); print(s.result.text)
a=np.concatenate(out); sf.write("v.wav",a,sr); json.dump([times,len(a)/sr],open("t.json","w")); print("seconds:",len(a)/sr)
```
