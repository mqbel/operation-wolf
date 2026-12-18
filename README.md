# عملية الثعلب ١٩٤٢

لعبة شفرات جماعية: من لاعب واحد إلى ٤ وحدات. المضيف يعرض الشاشة، واللاعبين يدخلون بجوالاتهم عن طريق QR.

- شاشة المضيف: `index.html#host`
- اللاعبين: `index.html`
- تجربة محلية بدون Firebase (تبويبات بنفس المتصفح): `index.html?local#host` و `index.html?local`

## ربط Firebase (مرة وحدة)

1. ادخل https://console.firebase.google.com وسوّ مشروع جديد.
2. Build > Realtime Database > Create database (اختر أقرب منطقة، وابدأ بـ locked mode).
3. تبويب Rules: الصق محتوى `database.rules.json` واضغط Publish.
4. Project settings > Your apps > أيقونة الويب `</>` > سجّل تطبيق، وانسخ كائن `firebaseConfig`.
5. الصقه في `config.js` مكان `null`.

## الخطوط

- العربي: A Farhood (نسخة معدّلة لإصلاح بعض الحروف)، مستخدم بإذن صاحب الحقوق.
- الإنجليزي والأرقام: Veteran Typewriter من Cpr.Sparhelt، رخصته في `fonts/`.
- احتياطي: Arabic Pixel 2 من AlexClay، رخصة CC0.
