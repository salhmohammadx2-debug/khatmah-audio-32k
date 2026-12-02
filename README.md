# صوت الحصري ٣٢ كيلوبت — ختمة | Husary 32kbps mono audio for Khatmah

ملفات صوتية آيةً آية بصوت الشيخ محمود خليل الحصري، معاد ترميزها إلى 32kbps أحادية (mono) لتقليل الحجم، لتنزيلها داخل تطبيق «ختمة» والاستماع أوفلاين.

Per-ayah MP3 audio of Sheikh Mahmoud Khalil Al-Husary, re-encoded to 32kbps mono to save space, for in-app offline download in the Khatmah app.

## المصدر | Source

- الأصل: مجلد `Husary_64kbps` من موقع EveryAyah (تسجيلات موزعة مجانًا).
- Original: EveryAyah `Husary_64kbps` folder (freely distributed recordings), re-encoded to 32kbps mono for the Iqra/Khatmah apps (same reciter, smaller size).
- لا توجد نسخة 32kbps للحصري على المصدر العام؛ هذا الترميز أُنتج خصيصًا لهذه التطبيقات.
- No public 32kbps Husary set exists upstream; this re-encode was produced for these apps.

## التسمية | File naming

- `SSSAAA.mp3`: رقم السورة (٣ أرقام) + رقم الآية (٣ أرقام)، مثال `002255.mp3` = سورة البقرة، الآية 255.
- `SSSAAA.mp3`: surah number (3 digits) + ayah number (3 digits), e.g. `002255.mp3` = Surah 2, ayah 255.
- عدد الملفات: 6236 ملفًا (كل آيات القرآن). لا يوجد ملف بسملة منفصل؛ تُستخدم `001001.mp3` كبسملة قبل السور (عدا التوبة).
- 6236 files (every ayah of the Quran). No separate basmala file; `001001.mp3` is reused as the basmala before surahs (except At-Tawbah).

## الاستخدام | Serving

تُقدَّم الملفات عبر jsDelivr للتنزيل داخل التطبيق، آيةً آية:

Served via jsDelivr for per-ayah in-app download:

```
https://cdn.jsdelivr.net/gh/salhmohammadx2-debug/khatmah-audio-32k@main/SSSAAA.mp3
```

مثال: https://cdn.jsdelivr.net/gh/salhmohammadx2-debug/khatmah-audio-32k@main/001001.mp3

## الحجم | Size

- حوالي 598 ميجابايت لكل الملفات (~598 MiB total).
- Total size: ~598 MiB for all files.

## الحقوق | Rights

التسجيلات عمل الشيخ محمود خليل الحصري ومن وزّعها أصلًا؛ هذا المستودع يعيد نشر الترميز المخفَّض فقط لخدمة التطبيق، بلا أي ادعاء ملكية.

The recordings are the work of Sheikh Mahmoud Khalil Al-Husary and their original distributors; this repo only republishes the smaller re-encode to serve the app, with no ownership claim.
