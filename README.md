# PINK LOVE — ليلى ♡ أدهم

تجربة رومانسية تفاعلية بالعربي (RTL) — رسالة حب من **ليلى** إلى **أدهم**.
الموقع مبني بـ HTML + CSS + JavaScript فقط، من غير أي build tools أو مكتبات خارجية، وسريع على الموبايل.

## الرابط المباشر

**<https://yougbhgfgi-beep.github.io/lovee2027/>**

الموقع منشور على GitHub Pages من فرع `main`، وصورة المعاينة في `assets/og-cover.jpg`.

---

## تشغيل الموقع

افتح `index.html` مباشرة في المتصفح، أو للتجربة الأدق:

```bash
python -m http.server 5173
```

وبعدها افتح: <http://127.0.0.1:5173/>

> كلمة السر: **love**

---

## البيانات الشخصية

كل الكلام موجود في `js/config.js`:
- **الأسماء:** ليلى وأدهم (`couple.first` / `couple.second`)
- **تاريخ التعارف:** 21 نوفمبر 2026 (`couple.relationshipStart`)
- **كلمة السر:** `love` (`password.value`)
- **الرسالة:** `letter.paragraphs`
- **الأغنية:** `assets/audio/tamally-maak.mp3` — «تملّي معاك»
- **الفيديو:** `assets/video/our-moment.mp4`
- **الصور:** `assets/img/memory-1.jpg` … `memory-4.jpg`

---

## الملفات

| الملف | الوظيفة |
|---|---|
| `index.html` | هيكل الصفحة وكل المشاهد |
| `js/config.js` | كل البيانات الشخصية والنصوص |
| `js/app.js` | المشاهد، العداد، الذكريات، الفيديو، اللعبة، الخاتمة |
| `js/audio.js` | مشغل الأغنية |
| `js/effects.js` | الفراشات، الورود، الجزيئات، الآلة الكاتبة |
| `css/base.css` | الألوان والخطوط والحركات |
| `css/stages.css` | شاشات التحميل / كلمة السر / الهدية / الرسالة |
| `css/site.css` | أقسام الموقع والريسبونسيف |

---

صنع بحب — **ليلى** لأدهم ♡
