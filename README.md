# MIDNIGHT — موقع سيرفر FiveM

موقع عربي (RTL) يعرض معلومات السيرفر، القوانين، المميزات، و**عدد اللاعبين المباشر** من API الخاص بـ FiveM.

## التشغيل السريع

1. عدّل **`config.js`** (الاسم، الديسكورد، القوانين، وكود السيرفر).
2. افتح **`index.html`** في المتصفح، أو شغّل سيرفر محلي:

```bash
npx --yes serve .
```

ثم افتح الرابط الذي يظهر (مثلاً `http://localhost:3000`).

## إعداد عدد اللاعبين (مهم)

### الطريقة الموصى بها: كود cfx.re

1. من داخل اللعبة أو txAdmin، انسخ رابط الاتصال مثل: `https://cfx.re/join/abc12x`
2. ضع **`abc12x`** في `config.js`:

```js
cfxJoinCode: "abc12x",
```

3. ضبط زر الاتصال:

```js
connect: {
  primary: "cfx.re/join/abc12x",
},
```

الموقع يجلب البيانات من:

`https://servers-frontend.fivem.net/api/servers/single/{cfxJoinCode}`

### بديل: IP السيرفر مباشرة

```js
serverEndpoint: "YOUR_IP:30120",
```

قد لا يعمل من المتصفح بسبب **CORS**. إذا احتجت ذلك، شغّل البروكسي المحلي:

```bash
cd proxy
npm install
npm start
```

ثم في `config.js` استخدم `serverEndpoint` مع فتح الموقع عبر نفس الجهاز.

## ماذا تعدّل في config.js؟

| الحقل | الوصف |
|--------|--------|
| `name`, `tagline` | اسم السيرفر والوصف |
| `cfxJoinCode` | لعرض اللاعبين المباشر |
| `discord` | رابط الديسكورد |
| `about`, `features`, `rules`, `faq`, `team` | محتوى الصفحات |
| `gallery` | صور (اختياري) |
| `maxPlayers` | يظهر إذا السيرفر offline |

## النشر على الإنترنت

ارفع المجلد كاملاً إلى:

- **GitHub Pages** / **Netlify** / **Vercel** (مجاني)
- أو استضافة عادية (cPanel، إلخ)

لا تحتاج Node في الإنتاج إذا استخدمت `cfxJoinCode` فقط.

## هيكل المشروع

```
MIDNIGHT/
├── index.html
├── config.js      ← عدّل هنا فقط غالباً
├── css/style.css
├── js/app.js
├── proxy/         ← اختياري لـ IP مباشر
└── README.md
```

---

غيّر النصوص في `config.js` لتطابق سيرفرك الحقيقي (قوانين، وايت ليست، روابط).
