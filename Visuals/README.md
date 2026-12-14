# Visuals: توليد الصور ومعالجتها

كل اللي بتحتاجه عشان تطلع صور المشروع: توليد، إزالة خلفية، تكبير، وقص وضغط. كله مجاني ومفتوح المصدر.

## توليد الصور

### 1) ComfyUI: المرونة الكاملة
- **الترخيص**: GPL-3.0 · [المستودع](https://github.com/Comfy-Org/ComfyUI)
- **بيتعمل بيه**: توليد صور وفيديو من نص، بسلسلة عُقد تقدر تحفظها وتعيد استخدامها.
- **التسطيب**:
```
git clone https://github.com/Comfy-Org/ComfyUI
cd ComfyUI
pip install -r requirements.txt
python main.py
```
- **ليه هو**: أقوى وأسرع أداة توليد مفتوحة المصدر، وبيشتغل على كارت شاشة 8 جيجا.

### 2) InvokeAI: نفس القوة بواجهة أسهل
- **الترخيص**: Apache-2.0 · [المستودع](https://github.com/invoke-ai/InvokeAI)
- **بيتعمل بيه**: توليد وتعديل صور بواجهة منظمة، أنسب لو مش عايز تشتغل بالعُقد.
- **التسطيب**: `pip install invokeai` ثم `invokeai-web`

### 3) Stable Diffusion WebUI: الواجهة الكلاسيكية
- **الترخيص**: AGPL-3.0 · [المستودع](https://github.com/AUTOMATIC1111/stable-diffusion-webui)
- **بيتعمل بيه**: توليد صور مع إضافات كتير، وشرح ودروس أكثر من غيره.
- **التسطيب**: `./webui.sh` على لينكس وماك، أو `webui-user.bat` على ويندوز.

> **مهم**: التوليد محتاج كارت شاشة كويس. من غير كارت شاشة، الصور بتطلع على المعالج بس بطيئة جدًا (دقايق للصورة). لو الجهاز ضعيف، الأفضل نستخدم صور من مصادر حرة (Unsplash / Pexels) أو رسومات بسيطة بـ Pillow.

## معالجة الصور

### 4) rembg: إزالة الخلفية
- **الترخيص**: MIT · [المستودع](https://github.com/danielgatis/rembg)
- **بيتعمل بيه**: تشيل خلفية أي صورة وتخليها PNG شفافة، مثالي لصور المنتجات والشخصيات.
- **التسطيب**: `pip install "rembg[cli]"`
- **التشغيل**: `rembg i input.jpg output.png`

### 5) Real-ESRGAN: تكبير من غير فقدان جودة
- **الترخيص**: BSD-3-Clause · [المستودع](https://github.com/xinntao/Real-ESRGAN)
- **بيتعمل بيه**: تكبير صورة صغيرة 4 أضعاف وتنضيفها.
- **التسطيب**: نزّل النسخة الجاهزة (portable) من صفحة الإصدارات، أو `pip install realesrgan`
- **التشغيل**: `realesrgan-ncnn-vulkan -i input.png -o output.png -n realesrgan-x4plus`

### 6) ImageMagick: أوامر سريعة لكل حاجة
- **الترخيص**: ImageMagick License · [المستودع](https://github.com/ImageMagick/ImageMagick)
- **بيتعمل بيه**: قص، تصغير، ضغط، وتحويل صيغ لمجموعة صور مرة واحدة.
- **التسطيب**: `apt install imagemagick` أو `brew install imagemagick`
- **التشغيل**: `magick input.jpg -resize 1280x -quality 85 output.jpg`

### 7) Pillow: تعديل الصور من بايثون
- **الترخيص**: MIT-CMU · [المستودع](https://github.com/python-pillow/Pillow)
- **بيتعمل بيه**: كتابة نص على صورة، تركيب شعار، توليد صور مصغّرة (thumbnails).
- **التسطيب**: `pip install pillow`
- **مثال**:
```python
from PIL import Image, ImageDraw, ImageFont
img = Image.open("bg.jpg")
d = ImageDraw.Draw(img)
d.text((60, 60), "عنوان الفيديو", fill="white", font=ImageFont.truetype("font.ttf", 64))
img.save("cover.jpg", quality=88)
```

## مسار شغل مقترح

```
نص المشهد
  ↓ ComfyUI / InvokeAI  →  image_01.png ...
  ↓ rembg (لو محتاج شفافية)  →  image_01_nobg.png
  ↓ Real-ESRGAN  →  image_01_4x.png
  ↓ ImageMagick / Pillow  →  1920x1080 مضغوط + غلاف
```

## نصائح توفير

- نولّد مرة واحدة بدقة معقولة (1024) ونكبّر بعدين بـ Real-ESRGAN بدل ما نعيد التوليد.
- نحفظ الـ prompt وseed جنب كل صورة عشان نقدر نعيد نفس الصورة أو نغيّر جزء منها.
- الغلاف بيتعمل مرة واحدة ويتعاد استخدامه.
