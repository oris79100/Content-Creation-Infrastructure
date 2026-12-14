# Video_Automation: المونتاج والترجمة بالكود

المجلد ده هو اللي بيحوّل الصوت والصور لفيديو نهائي، ويحط الترجمة في مكانها الصح.

## الأدوات

### 1) FFmpeg: الأساس
- **الترخيص**: LGPL-2.1+ / GPL-2.0+ · [المستودع](https://github.com/FFmpeg/FFmpeg)
- **بيتعمل بيه**: كل حاجة: قص، دمج، تحويل صيغ، تركيب صوت على صور، حرق الترجمة، ضغط.
- **التسطيب**: `apt install ffmpeg` أو `brew install ffmpeg` أو نزّل النسخة الجاهزة لويندوز.

**مثال 1**: صوت على صورة ثابتة، فيديو كامل بطول الصوت.

```bash
ffmpeg -loop 1 -i cover.jpg -i voice.mp3 -c:v libx264 -tune stillimage \
  -c:a aac -b:a 192k -pix_fmt yuv420p -shortest out.mp4
```

**مثال 2**: حرق ملف الترجمة على الفيديو.

```bash
ffmpeg -i out.mp4 -vf "subtitles=voice.srt:force_style='FontName=Arial,FontSize=24'" \
  -c:a copy final.mp4
```

**مثال 3**: ضغط الفيديو وتصغير حجمه.

```bash
ffmpeg -i input.mp4 -vcodec libx264 -crf 23 -preset veryfast -acodec aac output.mp4
```

### 2) MoviePy: مونتاج بايثون
- **الترخيص**: MIT · [المستودع](https://github.com/Zulko/moviepy)
- **بيتعمل بيه**: تركيب مقاطع وصور ونصوص، وإضافة موسيقى خلفية، بمنطق برمجي واضح.
- **التسطيب**: `pip install moviepy`

```python
from moviepy import ImageClip, AudioFileClip, concatenate_videoclips

clips = [ImageClip(f"img_{i}.png").with_duration(5) for i in range(1, 4)]
video = concatenate_videoclips(clips, method="compose")
video = video.with_audio(AudioFileClip("voice.mp3"))
video.write_videofile("draft.mp4", fps=30)
```

### 3) auto-editor: قص السكوت تلقائيًا
- **الترخيص**: Unlicense · [المستودع](https://github.com/WyattBlue/auto-editor)
- **بيتعمل بيه**: يشيل الفترات الهادية من التسجيل فتصبح المدة أقصر من غير تدخل يدوي.
- **التسطيب**: `pip install auto-editor`
- **التشغيل**: `auto-editor input.mp4`

### 4) pyVideoTrans: ترجمة ودبلجة بواجهة
- **الترخيص**: GPL-3.0 · [المستودع](https://github.com/jianchang512/pyvideotrans)
- **بيتعمل بيه**: يفرّغ الفيديو، يترجمه، يعمل دبلجة صوتية، ويحرق الترجمة. بيشتغل بموديلات محلية.
- **التسطيب**: النسخة الجاهزة من صفحة الإصدارات (ويندوز)، أو تشغيل من المصدر.

### 5) Subtitle Edit: تحرير الترجمة
- **الترخيص**: MIT · [المستودع](https://github.com/SubtitleEdit/subtitleedit)
- **بيتعمل بيه**: مراجعة ملف SRT: توقيتات، تقسيم السطور، تصحيح إملائي.
- **التسطيب**: النسخة المحمولة من صفحة الإصدارات (ويندوز، محتاج .NET).

### 6) ffsubsync: مزامنة الترجمة
- **الترخيص**: MIT · [المستودع](https://github.com/smacke/ffsubsync)
- **بيتعمل بيه**: لما الترجمة تبقى متقدمة أو متأخرة عن الصوت، بيظبطها تلقائيًا.
- **التسطيب**: `pip install ffsubsync`
- **التشغيل**: `ffs video.mp4 -i subs.srt -o subs_synced.srt`

### 7) LosslessCut: قص سريع
- **الترخيص**: GPL-2.0 · [المستودع](https://github.com/mifi/lossless-cut)
- **بيتعمل بيه**: تقطيع مقاطع كبيرة من غير إعادة ترميز (سريع جدًا، من غير فقدان جودة).

## مسار شغل مقترح

1. تركيب الصوت على الصور: MoviePy أو FFmpeg، والناتج `draft.mp4`.
2. قص السكوت: auto-editor، والناتج `draft_cut.mp4`.
3. تفريغ وترجمة: faster-whisper أو WhisperX، والناتج `subs.srt`.
4. مزامنة الترجمة: ffsubsync، والناتج `subs_synced.srt`.
5. الحرق والتصدير النهائي: FFmpeg، والناتج `final.mp4`.

## قواعد الجودة

- **دقة ثابتة**: 1080x1920 للريلز والشورتس، 1920x1080 لليوتيوب الأفقي. ما نغيّرهاش في نفس المشروع.
- **صوت**: 192kbps AAC، ومستوى الصوت مش أقل من -16 LUFS.
- **ترجمة**: خط كبير وواضح، سطرين بالكتير، ومكانها فوق شريط الأدوات في الشورتس.
- **نسخة احتياطية**: بنحفظ `final.mp4` و`subs.srt` و`voice.mp3` في مجلد المشروع، عشان أي تعديل بعدين ما يحتاجش إعادة كل حاجة.
