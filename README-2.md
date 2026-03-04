# 🌸 عيادة د. فاطمة صلاح عاشور
### موقع إلكتروني احترافي | أمراض النساء والتوليد — المنيا، مصر

---

## 📋 نظرة عامة

موقع إلكتروني متكامل ومتجاوب بالكامل لعيادة الدكتورة فاطمة صلاح عاشور، مصمم بأسلوب **دافئ ونسائي** يعكس روح العيادة وطبيعة جمهورها. يعتمد على HTML/CSS/JS خالص بدون أي framework أو backend.

---

## 🗂️ هيكل الملفات

```
/
├── index.html              ← الصفحة الرئيسية ✅
├── manifest.json           ← إعدادات PWA
├── styles.css              ← أنماط مشتركة
├── animations.css          ← أنيميشنات إضافية
├── main.js                 ← JavaScript مشترك
├── appointment.js          ← منطق نموذج الحجز
└── pages/
    ├── about.html          ← السيرة الذاتية التفصيلية
    ├── services.html       ← الخدمات الطبية
    ├── appointment.html    ← صفحة الحجز
    ├── blog.html           ← المقالات الطبية
    ├── faq.html            ← الأسئلة الشائعة
    └── contact.html        ← التواصل والخريطة
```

---

## 🎨 نظام التصميم — الدافئ النسائي

### لوحة الألوان

| الاسم | المتغير | الكود | الاستخدام |
|-------|---------|-------|-----------|
| Petal وردي غباري | `--petal` | `#e8a598` | اللون الرئيسي |
| Petal Deep | `--petal2` | `#d4857a` | الأزرار والتفاصيل |
| Petal Dark | `--petal3` | `#c26b5f` | التأكيد والـ hover |
| Blush بلاش | `--blush` | `#f5ddd8` | خلفيات فاتحة |
| Blush Light | `--blush2` | `#fceae6` | خلفيات ناعمة جداً |
| Cream كريمي | `--cream` | `#fdf8f3` | خلفية الصفحة |
| Sage زيتوني | `--sage` | `#8aab9a` | لمسات ثانوية |
| Warm Ink | `--ink` | `#3a2820` | footer والخلفيات الداكنة |

### الخطوط

| الخط | الاستخدام | الأوزان |
|------|-----------|---------|
| **Amiri** | العناوين h1–h4 | 400، 700 |
| **Cairo** | النصوص والأزرار | 300–900 |

> الجمع بين Amiri الكلاسيكي وCairo الحديث يعطي شخصية أنثوية راقية ومميزة

---

## 🧩 المكونات الرئيسية

### الأزرار
```html
<a class="btn btn-rose">وردي رئيسي</a>
<a class="btn btn-wa">واتساب أخضر</a>
<a class="btn btn-ghost">هادئ بإطار</a>

<!-- أحجام -->
<a class="btn btn-rose btn-lg">كبير</a>
<a class="btn btn-rose btn-sm">صغير</a>
<a class="btn btn-rose btn-full">عرض كامل</a>
```

### شريط عنوان القسم
```html
<div class="sh">
  <div class="sh-eyebrow"><i class="fas fa-star"></i> عنوان فرعي</div>
  <h2>العنوان الرئيسي</h2>
  <p>وصف القسم</p>
  <div class="sh-ornament">
    <div class="line"></div><div class="diamond"></div><div class="line r"></div>
  </div>
</div>
```

### ظهور عند التمرير
```html
<div class="rv">     <!-- ظهور من الأسفل -->
<div class="rv-r">   <!-- ظهور من اليسار -->
<div class="rv-l">   <!-- ظهور من اليمين -->
<div class="rv-s">   <!-- ظهور بتكبير -->

<!-- تأخير التسلسل -->
<div class="rv d1">  <!-- 70ms -->
<div class="rv d2">  <!-- 140ms -->
<div class="rv d3">  <!-- 220ms -->
```

### الإحصائيات المتحركة
```html
<span data-to="5000" data-sfx="+">٠</span>
<!-- data-to  = الرقم النهائي -->
<!-- data-sfx = اللاحقة مثل + أو ٪ -->
```

---

## 🖼️ الصور المستخدمة (Unsplash — مجانية تجارياً)

| المقطع | الرابط المختصر |
|--------|---------------|
| Hero — صورة الطبيبة | `photo-1559839734-2b71ea197ec2` |
| About — بورتريه | `photo-1622253692010-333f2da6031d` |
| متابعة الحمل | `photo-1584820927498-cfe5211fd8bf` |
| علاج العقم | `photo-1576091160550-2173dba999ef` |
| أمراض النساء | `photo-1631815589968-fdb09a223b1e` |
| الولادة | `photo-1530026405186-ed1f139313f3` |
| فحص قبل الزواج | `photo-1607619056574-7b8d3ee536b2` |
| سن اليأس | `photo-1576091160399-112ba8d25d1d` |
| صورة مريضة 1 | `photo-1508214751196-bcfd4ca60f91` |
| صورة مريضة 2 | `photo-1489424731084-a5d8b219a5bb` |
| صورة مريضة 3 | `photo-1544005313-94ddf0286df2` |

> لاستبدال أي صورة بصورة حقيقية، ضع الصورة في مجلد `images/` وحدّث الـ `src`:
> ```html
> <img src="images/dr-fatima.jpg" alt="د. فاطمة صلاح عاشور">
> ```

---

## ⚙️ وظائف JavaScript

```javascript
// ظهور الـ Navbar عند التمرير
nav.classList.toggle('up', scrollY > 30);

// قائمة الموبايل (Hamburger)
nbl.classList.toggle('open');

// Scroll Reveal
IntersectionObserver → يضيف .show على .rv

// عدّادات متحركة
data-to="5000" data-sfx="+"

// Toast — إشعارات
window.toast('رسالة نجاح', 'ok');
window.toast('رسالة خطأ', 'err');

// نموذج الحجز السريع ← واتساب
window.open('https://wa.me/201033910907?text=...');
```

---

## 📱 التجاوب مع الشاشات

| الجهاز | العرض | أبرز التغييرات |
|--------|-------|---------------|
| Desktop | > 1060px | تخطيط عمودين كامل، badges عائمة |
| Tablet | 768–1060px | عمود واحد، hamburger menu |
| Mobile | < 768px | بطاقات خدمة ٢ عمود، testimonials عمود |
| Small | < 520px | بطاقات خدمة عمود واحد |

---

## 🔗 بيانات التواصل

| القناة | التفاصيل |
|--------|----------|
| 📱 واتساب | +201033910907 |
| 📞 هاتف | +201033910907 |
| 📍 العنوان | جريس أبو قرقاص، المنيا، مصر |
| 🕐 المواعيد | السبت – الخميس: ٥م – ١٠م |
| 🔴 إجازة | الجمعة |

> لتغيير رقم الهاتف: ابحث عن `201033910907` في جميع ملفات HTML واستبدله برقمك.

---

## 🚀 طريقة النشر

### GitHub Pages (مجاني)
```bash
git init
git add .
git commit -m "launch clinic website"
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main
# فعّل من: Settings → Pages → Branch: main
```

### Netlify (أسهل طريقة)
1. اذهب إلى [netlify.com/drop](https://app.netlify.com/drop)
2. اسحب مجلد الموقع وأسقطه
3. رابط فوري مع HTTPS مجاناً

### اختبار محلي
```bash
# Python 3
python -m http.server 8080
# ثم: http://localhost:8080
```

---

## 🛠️ أشيع التعديلات

### تغيير الألوان الرئيسية
في قسم `:root` بداية `index.html`:
```css
--petal:  #e8a598;  /* اللون الوردي الرئيسي */
--petal2: #d4857a;  /* الوردي الأعمق */
--cream:  #fdf8f3;  /* خلفية الصفحة */
```

### إضافة صفحة جديدة
1. انسخ `pages/contact.html` كنقطة بداية
2. عدّل المحتوى مع الاحتفاظ بالـ navbar والـ footer
3. أضف رابطها في قائمة التنقل في كل الصفحات

### تفعيل Google Analytics
أضف قبل إغلاق `</head>`:
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date()); gtag('config', 'G-XXXXXXXXXX');
</script>
```

---

## ✅ قائمة مراجعة قبل الإطلاق

- [ ] استبدال صور Unsplash بصور حقيقية للدكتورة والعيادة
- [ ] تحديث رقم الواتساب في جميع الملفات
- [ ] التحقق من عنوان العيادة في خريطة Google
- [ ] اختبار نموذج الحجز على الموبايل
- [ ] مراجعة النصوص الطبية مع الدكتورة
- [ ] رفع الموقع والتأكد من HTTPS
- [ ] اختبار سرعة التحميل على Google PageSpeed

---

*© ٢٠٢٦ عيادة الدكتورة فاطمة صلاح عاشور — جميع الحقوق محفوظة · المنيا، مصر*
