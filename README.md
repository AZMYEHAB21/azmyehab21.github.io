<div align="center">

# AZMY EHAB — Official Website
### عزمي إيهاب · كل حساباتي في مكان واحد

**[azmyehab21.github.io/Social-media](https://azmyehab21.github.io/)**

<img src="docs/preview-mobile.jpg" alt="Mobile preview" width="260"> &nbsp; <img src="docs/preview-desktop.jpg" alt="Desktop preview" width="560">

</div>

---

## ✨ الفكرة | The idea

صفحة واحدة تجمع كل حساباتي، لكن بدل قائمة روابط عادية: **أيقونات التطبيقات الحقيقية بتدور حوالين صورتي في مدارين ثلاثي الأبعاد**، وتحتها كروت بإضاءة بتتبع الماوس.

One page for every account I have — but instead of a plain list, the **real app icons orbit my photo in two 3D-style rings**, with spotlight cards underneath.

## 🎯 المميزات | Features

| | |
|---|---|
| 🪐 **Orbit hero** | 13 أيقونة تدور حول الصورة بعمق (الأقرب أكبر وأوضح)، تبطّأ لما تقف عليها بالماوس، وتقدر تضغط عليها مباشرة. |
| 🎨 **أيقونات حقيقية** | Instagram · Facebook · TikTok · YouTube · X · Snapchat · WhatsApp · Telegram · GitHub · LinkedIn · Spotify بألوان وشكل التطبيق الأصلي، ولوجو **Instapay** و**Vodafone Cash** الرسمي. |
| 🔦 **Spotlight cards** | إضاءة وحدود بلون كل براند بتتبع المؤشر + ميل خفيف ثلاثي الأبعاد. |
| 🌌 **Aurora background** | خلفية حيّة بألوان مأخوذة من الصورة (أزرق فولاذي + رملي دافئ) مع grain وإضاءة تتبع الماوس. |
| 🕒 **Live Cairo time** | ساعة القاهرة الحية بتوقيت `Africa/Cairo`. |
| 📱 **Responsive** | موبايل أولًا، شاشتين على الديسكتوب (الصورة ثابتة والروابط بتتحرك)، ومجرّب من 320px. |
| ♿ **Accessible** | `aria-label` لكل رابط، `:focus-visible`، ودعم `prefers-reduced-motion`. |
| 🔎 **SEO جاهز** | Open Graph + Twitter Card + JSON-LD + sitemap + robots + canonical (نفس الرابط، فمفيش فقدان أرشفة). |
| 🪶 **خفيف** | HTML + CSS + JavaScript عادي. بدون Framework وبدون Build، والأيقونات SVG مدمجة في الصفحة. |

## 🗂️ الهيكل | Structure

```
├── index.html              # الصفحة كاملة (HTML + CSS + JS)
├── assets/
│   ├── avatar.jpg          # الصورة الشخصية (640px) + avatar-sm.jpg (320px)
│   ├── instapay.png        # لوجو Instapay
│   └── vodafone.png        # لوجو Vodafone Cash
├── og-image.jpg            # صورة المعاينة عند المشاركة (1200×630)
├── image.jpg               # الصورة الأصلية (مستخدمة في JSON-LD)
├── favicon*.png / .ico / .svg · apple-touch-icon.png · site.webmanifest
├── sitemap.xml · robots.txt · google6c02d213809e62ef.html
└── docs/                   # لقطات الشاشة اللي فوق
```

## 🛠️ التعديل | Editing

كل رابط هو كارت واحد في `index.html`، وأيقونات المدار بتتولّد منه تلقائيًا:

```html
<a class="card" data-ring="in" style="--c:225 48 108" href="https://instagram.com/USERNAME" ...>
```

- `href` → الرابط.
- `--c` → لون التوهج (R G B).
- `data-ring` → `in` للمدار الداخلي أو `out` للخارجي. احذف الخاصية لو عايز الكارت بدون أيقونة في المدار.

لتجربة الموقع محليًا افتح `index.html` في المتصفح مباشرة، أو شغّل `python3 -m http.server`.

## 🚀 النشر | Deploy

GitHub Pages → *Settings → Pages → Deploy from branch → `main` / root*.
الرابط: https://azmyehab21.github.io/

## 📝 ملاحظة على الخطوط

الخطوط (Syne + Tajawal) بتتحمّل من Google Fonts، ولو مفيش إنترنت الصفحة بتشتغل بخطوط النظام بدون أي مشكلة.

## 🙏 Credits

- Brand glyphs: [Font Awesome Free](https://fontawesome.com/license/free) 7 — icons under **CC BY 4.0**.
- Instapay and Vodafone logos, and all other brand names/marks, are trademarks of their respective owners and are used only to link to my own accounts.

<div align="center">

© 2026 **AZMY EHAB** — صُنع بـ ❤️ في مصر

</div>
