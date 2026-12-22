<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# اختبار الخصائص

**الاختبار بالخصائص**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

بدل سرد الحالات يدويا، اذكر خاصية يجب أن تصح دائما. تجربها الحزمة على مدخلات مولدة كثيرة، فإذا أخفقت قلصت المدخل المخفق إلى مدخل صغير يسهل فهمه.

## الميزات

- مولدات للأعداد الصحيحة والقيم المنطقية والأعداد العائمة والبايتات ونصوص أسكي ومتجهات الأعداد
- تقليص تلقائي للمدخلات المخفقة، دون كود تكتبه
- يمكن إعادة كل تشغيل من بذرته
- نتيجة تفحصها، أو تأكيد يوقف الاختبار

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add proptest
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `اختبار_الخصائص.خصائص` | `proptest.property` | المولدات والمشغل والنتائج |

## ملاحظات

- يجب ألا تعتمد الخاصية إلا على القيم التي تسحبها، فالخاصية التي تقرأ ملفات أو الساعة لا يمكن إعادتها.

## الاعتماديات

تثبت تلقائيا: [prng](https://github.com/supax0/prng)

## الترخيص

[MIT](LICENSE)

</div>
