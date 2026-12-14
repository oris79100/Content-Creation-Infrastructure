# Audio: التعليق الصوتي، التنظيف، والتفريغ

من سكريبت مكتوب لملف صوتي نضيف، ولسه فاضي: كل الأدوات هنا مجانية وشغالة على الجهاز.

## التعليق الصوتي (TTS)

### 1) Piper: الأفضل للعربي
- **الترخيص**: GPL-3.0 · [المستودع](https://github.com/OHF-Voice/piper1-gpl)
- **بيتعمل بيه**: تحويل النص لكلام طبيعي بسرعة عالية على المعالج.
- **التسطيب**: `pip install piper-tts`
- **الأصوات**: فيه أصوات عربية (مثل `ar_JO-kareem`). نزّل صوت من صفحة الأصوات المرتبطة بالمستودع.
- **التشغيل**: `piper -m ar_JO-kareem-medium.onnx -f voice.wav < script.txt`
- **ليه هو**: أسرع وأخف حل للعربي، وبيشتغل من غير كارت شاشة.
- **ملاحظة**: النسخة القديمة `rhasspy/piper` اتأرشفت في 2025. المستودع الرسمي الحالي هو `OHF-Voice/piper1-gpl`.

### 2) Kokoro: جودة عالية للإنجليزي
- **الترخيص**: Apache-2.0 · [المستودع](https://github.com/hexgrad/kokoro)
- **بيتعمل بيه**: تعليق صوتي طبيعي جدًا في الإنجليزي.
- **التسطيب**: `pip install kokoro soundfile`
- **الخدمة المحلية**: [Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI) (Apache-2.0) بتخليه شغال كسيرفر محلي بنفس صيغة OpenAI، فأي كود شغال مع OpenAI يشتغل معاه من غير مفتاح.
- **بصراحة**: العربي في Kokoro أضعف من Piper. للعربي استخدم Piper.

## تفريغ الصوت لنص (STT)

### 3) faster-whisper: التفريغ السريع
- **الترخيص**: MIT · [المستودع](https://github.com/SYSTRAN/faster-whisper)
- **بيتعمل بيه**: تحويل أي تسجيل أو فيديو لنص، بالعربي والإنجليزي.
- **التسطيب**: `pip install faster-whisper`
- **مثال**:
```python
from faster_whisper import WhisperModel
model = WhisperModel("large-v3", device="cpu", compute_type="int8")
segments, info = model.transcribe("voice.wav", language="ar")
for s in segments:
    print(f"[{s.start:.2f} -> {s.end:.2f}] {s.text}")
```
- **حجم الموديل**: `large-v3` أدق، و`small` أسرع بكتير على لابتوب ضعيف.

### 4) WhisperX: توقيت كل كلمة
- **الترخيص**: BSD-2-Clause · [المستودع](https://github.com/m-bain/whisperX)
- **بيتعمل بيه**: تفريغ بتوقيت الكلمة نفسها، وده اللي بيخلي الترجمة تظهر في اللحظة الصح.
- **التسطيب**: `pip install whisperx`
- **التشغيل**: `whisperx audio.wav --language ar --output_format srt`

## تنظيف الصوت

### 5) DeepFilterNet: إزالة الضوضاء
- **الترخيص**: MIT / Apache-2.0 · [المستودع](https://github.com/Rikorose/DeepFilterNet)
- **بيتعمل بيه**: يشيل صوت المروحة والشارع والدوشة من التسجيل.
- **التسطيب**: `pip install deepfilternet`
- **التشغيل**: `deepFilter input.wav -o clean/`

### 6) audio-separator: فصل الصوت عن الموسيقى
- **الترخيص**: MIT · [المستودع](https://github.com/nomadkaraoke/python-audio-separator)
- **بيتعمل بيه**: تفصل الغنا (أو الكلام) عن الموسيقى، مفيد لو عايز موسيقى خلفية من غير كلام.
- **التسطيب**: `pip install "audio-separator[cpu]"`
- **التشغيل**: `audio-separator input.mp3 --output_dir stems/`
- **ملاحظة**: النسخة القديمة `facebookresearch/demucs` اتأرشفت. البديل الشغال هو `adefossez/demucs` (MIT) أو `audio-separator` اللي بيغلفه.

## مسار شغل مقترح

```
script.txt
  ↓ Piper  →  voice_raw.wav
  ↓ DeepFilterNet  →  voice_clean.wav
  ↓ faster-whisper / WhisperX  →  voice.srt  (للترجمة)
  ↓ FFmpeg  →  voice.mp3  (ملف خفيف للفيديو)
```

## نصائح توفير

- التفريغ مرة واحدة لكل ملف، والنتيجة بتتحفظ كـ `.srt` و`.txt` عشان ما نعيدهوش.
- موديل صغير للتفريغ الأولي، وكبير للمراجعة النهائية بس.
- الصوت بيتصدّر `wav 44.1kHz` للتنظيف، و`mp3 128kbps` للفيديو النهائي.
