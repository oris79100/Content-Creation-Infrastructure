# البنية التحتية لصناعة المحتوى

مستودع واحد ثابت فيه كل الأدوات اللي بنصنع بيها المحتوى: أفكار، بحث، سكريبت، تعليق صوتي، صور، مونتاج، وترجمة.
كل الأدوات هنا **مجانية ومفتوحة المصدر**، وتشتغل على جهازك، من غير اشتراك ولا API مدفوع ولا مفاتيح.

آخر تحقق من كل أداة وترخيصها: **14 ديسمبر 2026**.

## القواعد الأربعة

1. **مجاني ومفتوح المصدر فقط**: MIT / Apache-2.0 / GPL. مفيش أداة مدفوعة ولا اشتراك ولا API بمفتاح.
2. **مفيش أسرار في المستودع**: أي مفتاح أو توكن أو كلمة سر بتتخزن في مدير أسرار على الجهاز، مش في أي ملف هنا.
3. **أقل استهلاك ممكن**: كل خطوة بتتنفذ مرة واحدة، والملفات الوسيطة بتتحفظ عشان ما نعيدش الشغل من الأول.
4. **صفر إنذارات**: مفيش طلبات آلية كتير على أي موقع. الشغل الحقيقي كله محلي على الجهاز.

## الأقسام

| المجلد | بيغطي إيه |
|---|---|
| [Scripts](Scripts/README.md) | توليد الأفكار، البحث، تحويل البحث لسكريبت |
| [Audio](Audio/README.md) | التعليق الصوتي، تنظيف الصوت، تفريغ الصوت لنص |
| [Visuals](Visuals/README.md) | توليد الصور، إزالة الخلفية، تحسين الجودة |
| [Video_Automation](Video_Automation/README.md) | المونتاج البرمجي، الترجمة، حرق الترجمة على الفيديو |
| [Workflows](Workflows/README.md) | مسارات جاهزة من الفكرة للفيديو النهائي |

## المسار الكامل: من فكرة لڤيديو

1. **فكرة**: موديل محلي على جهازك (Ollama) مع بحث حقيقي (SearXNG + Crawl4AI) يطلعلك أفكار مدعومة بمصادر.
2. **بحث ومصادر**: MarkItDown و Docling بيحولوا أي PDF أو مستند لنص نضيف الموديل يقدر يقراه.
3. **سكريبت**: نفس الموديل يكتب السكريبت بالطول اللي تحتاجه.
4. **تعليق صوتي**: Piper للعربي، Kokoro للإنجليزي، وDeepFilterNet ينضف أي ضوضاء.
5. **نص من الصوت**: faster-whisper أو WhisperX يطلع النص بتوقيت كل كلمة.
6. **صور**: ComfyUI أو InvokeAI لتوليد الصور، rembg يشيل الخلفية، Real-ESRGAN يرفع الجودة، ImageMagick و Pillow للتصغير والتسمية.
7. **فيديو**: FFmpeg و MoviePy يركبوا الصوت على الصور، auto-editor يقص السكوت، ffsubsync يظبط الترجمة، وFFmpeg يحرق الترجمة على الفيديو.

## كل الأدوات في جدول واحد

### Scripts (الأفكار والبحث والكتابة)

| الأداة | الترخيص | بتعمل إيه |
|---|---|---|
| [Ollama](https://github.com/ollama/ollama) | MIT | تشغيل موديلات ذكاء اصطناعي مفتوحة على جهازك |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | MIT | نفس الفكرة بمحرك أخف وأسرع على المعالج |
| [Open WebUI](https://github.com/open-webui/open-webui) | Open WebUI License | واجهة محادثة زي شات جي بي تي، بس محلية |
| [GPT4All](https://github.com/nomic-ai/gpt4all) | MIT | تطبيق سطح مكتب بسيط للموديلات المحلية |
| [SearXNG](https://github.com/searxng/searxng) | AGPL-3.0 | محرك بحث خاص بك، من غير تتبع |
| [Crawl4AI](https://github.com/unclecode/crawl4ai) | Apache-2.0 | تحويل صفحات الويب لنص مرتب للبحث |
| [MarkItDown](https://github.com/microsoft/markitdown) | MIT | تحويل PDF و Word و PowerPoint لنص Markdown |
| [Docling](https://github.com/docling-project/docling) | MIT | قراءة المستندات والجداول بدقة، ويدعم العربي |

### Audio (الصوت)

| الأداة | الترخيص | بتعمل إيه |
|---|---|---|
| [Piper](https://github.com/OHF-Voice/piper1-gpl) | GPL-3.0 | تعليق صوتي سريع على الجهاز، فيه أصوات عربية |
| [Kokoro](https://github.com/hexgrad/kokoro) | Apache-2.0 | تعليق صوتي بجودة عالية (الأقوى في الإنجليزي) |
| [Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI) | Apache-2.0 | خدمة محلية لـ Kokoro بنفس صيغة OpenAI |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | MIT | تفريغ الصوت لنص، أسرع 4 مرات من Whisper الأصلي |
| [WhisperX](https://github.com/m-bain/whisperX) | BSD-2-Clause | تفريغ بتوقيت كل كلمة، مناسب للترجمة |
| [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) | MIT / Apache-2.0 | إزالة ضوضاء الخلفية من التسجيل |
| [audio-separator](https://github.com/nomadkaraoke/python-audio-separator) | MIT | فصل الغنا عن الموسيقى (ستيمات) |

### Visuals (الصور)

| الأداة | الترخيص | بتعمل إيه |
|---|---|---|
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | GPL-3.0 | توليد صور وفيديو من نص، بعُقد مرنة |
| [InvokeAI](https://github.com/invoke-ai/InvokeAI) | Apache-2.0 | نفس الفكرة بواجهة أسهل للمبتدئ |
| [Stable Diffusion WebUI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | AGPL-3.0 | الواجهة الكلاسيكية لتوليد الصور |
| [rembg](https://github.com/danielgatis/rembg) | MIT | إزالة خلفية الصور بأمر واحد |
| [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) | BSD-3-Clause | تكبير الصور من غير ما تخسر الجودة |
| [ImageMagick](https://github.com/ImageMagick/ImageMagick) | ImageMagick License | قص وتصغير وضغط الصور بأوامر |
| [Pillow](https://github.com/python-pillow/Pillow) | MIT-CMU | تعديل الصور من داخل بايثون |

### Video_Automation (الفيديو والترجمة)

| الأداة | الترخيص | بتعمل إيه |
|---|---|---|
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) | LGPL-2.1+ / GPL-2.0+ | أساس كل شغل الفيديو: قص، دمج، ترجمة، تصدير |
| [MoviePy](https://github.com/Zulko/moviepy) | MIT | مونتاج بالكود: تركيب صوت على صور ومقاطع |
| [auto-editor](https://github.com/WyattBlue/auto-editor) | Unlicense | قص السكوت والأجزاء الهادية تلقائيًا |
| [pyVideoTrans](https://github.com/jianchang512/pyvideotrans) | GPL-3.0 | ترجمة الفيديو ودبلجته وحرق الترجمة بواجهة |
| [Subtitle Edit](https://github.com/SubtitleEdit/subtitleedit) | MIT | تحرير ومراجعة ملفات الترجمة |
| [ffsubsync](https://github.com/smacke/ffsubsync) | MIT | مزامنة الترجمة مع الصوت تلقائيًا |
| [LosslessCut](https://github.com/mifi/lossless-cut) | GPL-2.0 | قص سريع من غير إعادة ترميز |

## المتطلبات والحدود (بصراحة)

- **الصوت والتفريغ والقص**: بيشتغلوا على أي لابتوب عادي، على المعالج، من غير كارت شاشة.
- **توليد الصور**: محتاج كارت شاشة كويس (8 جيجا وأكثر) عشان يبقى مريح. من غير كارت شاشة بيشتغل على المعالج بس بطيء جدًا.
- **الموديلات المحلية**: موديل 7 إلى 8 مليار بارامتر بيشتغل على لابتوب حديث. الأكبر محتاج رام أكتر.
- **المونتاج**: FFmpeg وMoviePy مالهمش علاقة بكارت الشاشة، بيشتغلوا في أي مكان.
- كل ده مجاني، بس محتاج جهاز. لو الشغل على الموبايل، بنجهز الملفات على جهاز ونرفعها.

## بروتوكول التشغيل في أي مهمة جاية

في أي طلب لصناعة محتوى (فيديو، صوت، صورة، أو نص):

1. نبدأ من هنا، من غير بحث جديد عن أدوات: كل أداة ليها صفحة في مجلدها فيها أمر التسطيب والتشغيل.
2. نستخدم أقصر مسار: أقل عدد أدوات يوصل للنتيجة، والملفات الوسيطة بتتحفظ في مجلد المشروع.
3. مفيش أداة مدفوعة، ومفيش مفتاح في أي ملف، ومفيش طلبات آلية كتير على أي موقع.
4. أي أداة جديدة تتضاف هنا الأول (بترخيصها ورابطها وتاريخ التحقق) قبل ما نستخدمها في شغل.

## سجل التحديث

- **14 ديسمبر 2026**: إنشاء المستودع. تم التحقق من كل أداة (وجودها، ترخيصها، وآخر تحديث ليها) من GitHub API في نفس اليوم. الأدوات المؤرشفة (rhasspy/piper وfacebookresearch/demucs وSanster/IOPaint) اتشالوا واتبدلوا ببدائل شغالة.
