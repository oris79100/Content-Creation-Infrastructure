# Workflows: قوالب تشغيل جاهزة

كل قالب هنا جاهز للاستدعاء من غير بحث ولا تأسيس. القوالب مكتوبة بأوامر حقيقية من الأدوات اللي في المجلدات التانية.

## تنظيم مجلد المشروع

أي مشروع جديد بيبدأ بالشكل ده:

```
projects/اسم-المشروع/
  01_research/     المصادر والنصوص اللي اتجمعت
  02_script/       السكريبت النهائي (script.md)
  03_audio/        voice_raw.wav, voice_clean.wav, voice.mp3
  04_visuals/      img_01.png ...
  05_video/        draft.mp4, subs.srt, final.mp4
  notes.md         القرارات والمصادر
```

## القالب 1: من موضوع لسكريبت مدعوم بمصادر

الخطوات:

1. بحث حقيقي، ونجمع 5 مصادر على الأقل.
2. تحويل المصادر لنص: `markitdown source.pdf > 01_research/source.md`
3. توليد الأفكار: `ollama run <model-name>` بالطلب ده:

```
اقترح 10 أفكار فيديو عن [الموضوع]، كل فكرة في سطرين، واذكر لكل فكرة
الرقم أو المعلومة اللي هتكون محورها من المصادر دي: [المصادر].
ما تخترعش أي رقم مش موجود في المصادر.
```

4. كتابة السكريبت بعد اختيار الفكرة، بالطلب ده:

```
اكتب سكريبت فيديو مدته [المدة] عن [الفكرة]، بلهجة مصرية بسيطة،
مقدمة 15 ثانية، ثم 3 نقاط، ثم خاتمة بدعوة للمتابعة.
أي رقم أو اسم لازم يكون من المصادر المرفقة، وضع [مصدر] جنبه.
```

5. حفظ الناتج في `02_script/script.md`، ومراجعة كل رقم يدويًا.

## القالب 2: من سكريبت لتعليق صوتي نضيف

الأمر الأول: تعليق صوتي عربي بـ Piper.

```bash
piper -m ar_JO-kareem-medium.onnx -f 03_audio/voice_raw.wav < 02_script/script.txt
```

الأمر التاني: تنظيف الضوضاء.

```bash
deepFilter 03_audio/voice_raw.wav -o 03_audio/clean/
```

الأمر التالت: تصدير خفيف للفيديو.

```bash
ffmpeg -i 03_audio/clean/voice_raw.wav -codec:a libmp3lame -b:a 192k 03_audio/voice.mp3
```

الأمر الرابع: تفريغ بتوقيتات، للترجمة.

```bash
whisperx 03_audio/voice.mp3 --language ar --output_format srt --output_dir 05_video
```

## القالب 3: من نص لصور

1. لكل مشهد في السكريبت، اكتب وصف صورة في سطر: `scene_01` إلى `scene_NN`.
2. نولّد صورة لكل وصف بدقة 1024، بـ ComfyUI أو InvokeAI.
3. لو الصورة محتاجة خلفية شفافة: `rembg i 04_visuals/img_01.png 04_visuals/img_01_nobg.png`
4. توحيد المقاس على 1080x1920:

```bash
magick 04_visuals/img_01.png -resize 1080x1920^ -gravity center -extent 1080x1920 04_visuals/frame_01.jpg
```

5. نحفظ الـ prompt والـ seed جنب كل صورة في `04_visuals/prompts.txt`.

## القالب 4: تركيب الفيديو النهائي

الأمر الأول: فيديو من الصور مع الصوت، بعد ما تكتب أسماء الصور في `04_visuals/list.txt`.

```bash
ffmpeg -f concat -safe 0 -i 04_visuals/list.txt -i 03_audio/voice.mp3 \
  -c:v libx264 -pix_fmt yuv420p -c:a aac -b:a 192k -shortest 05_video/draft.mp4
```

الأمر التاني: قص السكوت.

```bash
auto-editor 05_video/draft.mp4 --output 05_video/draft_cut.mp4
```

الأمر التالت: مزامنة الترجمة.

```bash
ffs 05_video/draft_cut.mp4 -i 05_video/voice.srt -o 05_video/subs_synced.srt
```

الأمر الرابع: حرق الترجمة والتصدير النهائي.

```bash
ffmpeg -i 05_video/draft_cut.mp4 \
  -vf "subtitles=05_video/subs_synced.srt:force_style='FontName=Arial,FontSize=24'" \
  -c:a copy 05_video/final.mp4
```

## فحص الأدوات قبل أي مشروع

شغّل ده مرة واحدة على الجهاز، وبيقولك إيه المتسطب وإيه الناقص.

```bash
#!/usr/bin/env bash
check() { command -v "$1" >/dev/null 2>&1 && echo "OK    $1" || echo "MISS  $1"; }
for t in ffmpeg ffprobe python3 pip3 git ollama piper whisperx deepFilter auto-editor ffs magick rembg; do
  check "$t"
done
python3 - <<'PY'
mods = ["faster_whisper", "moviepy", "PIL", "rembg", "markitdown", "crawl4ai"]
for m in mods:
    try:
        __import__(m); print("OK    py:" + m)
    except Exception:
        print("MISS  py:" + m)
PY
```

## طريقة الاستدعاء في أي مهمة جاية

لما تطلب فيديو أو صوت أو صورة، الشغل بيبدأ من هنا بالترتيب ده:

1. نختار القالب المناسب من الأربعة فوق.
2. نشغّل فحص الأدوات، ونسطّب الناقص بأمر التسطيب اللي في صفحة الأداة.
3. ننفّذ خطوة خطوة، وكل مخرج بيتحفظ في مكانه في مجلد المشروع.
4. أي أداة جديدة محتاجة، تتضاف في مجلدها الأول بترخيصها ورابطها، وبعدين تتستخدم.
