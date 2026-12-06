# Задание 6. Muammoni o‘lchanadigan qismlarga ajratish

## Gipoteza

**H4. «Dastlabki reyting haddan tashqari yuqori»** — barcha yangi foydalanuvchilar 1500 bilan boshlaydi va o‘zidan kuchliroq o‘yinchilar bilan juftlashtiriladi (`README.md`, 3-topshiriq).

3-topshiriqdagi hukm (`src/ex03.md`, bo‘lim H4): **bu ma’lumotlar bilan tekshirib bo‘lmaydi**. Sabab: `activity` va `newcomers` da reyting ham, raqib reytingi ham, har bir partiya natijasi ham alohida yo‘q.

**Nima tekshirilgan** (`src/ex03.md`, H4 so‘rovlari):

- yangilar 0-kunda partiyalarning **38.0%** ini yutadi (`SUM(wins0) / SUM(games0)`), iyuldan oldin ro‘yxatdan o‘tganlar sentabrda — **50.0%**;
- yangilar uchun kunlar bo‘yicha yutuq ulushi: 1–3-kun — **41.6%**, 4–7 — **42.1%**, 8–14 — **42.0%**, 15–30 — **42.4%**, ya’ni 50% ga bir oyda ham yetmaydi;
- 0-kunda hamma partiyani yutqazganlar 1–7-kunlarda **25.7%** qaytadi, kamida bitta yutganlar — **60.2%** (`ex03.md`, H1).

**Noaniqlik qayerda qoladi:** bu raqamlar «yangilar kuchliroq raqiblarga duch kelmoqda» degan xulosani bermaydi: yangilar oddiygina o‘rtacha 1500-chi o‘yinchidan kuchsizroq bo‘lishi mumkin; keyingi kunlardagi 42% ga faqat qolganlar ta’sir qiladi (tirik qolganlar tanlovi); reyting yo‘q, shuning uchun «reyting haddan tashqari yuqori» fikri to‘g‘ridan to‘g‘ri tekshirilmagan.

## Uch qism

«Reyting haddan tashqari yuqori» degan umumiy ta’rif ortida uchta mazmunan turli qiyinchilik yashirinishi mumkin. Bular tekshirish uchun ehtimoliy qismlar, ketishning aniqlangan sabablari emas.

| Qism | 1. Nima sodir bo‘layotgan bo‘lishi mumkin | 2. Qanday tekshirish | 3. Nima ma’lum va nima yetishmaydi |
|---|---|---|---|
| **A. Boshlang‘ich nomuvofiqlik** | Guruh: eng yangi o‘yinchilar, shaxmatni endi o‘rganayotganlar. Yo‘lning 3-qadami (birinchi partiyalar): sayt ularga o‘zi 1500 deb tanishtirilgan raqiblarni tanlaydi, bu raqiblar haqiqiy ko‘nikmasi o‘rtacha bo‘lgan odamlar; birinchi 1–5 partiyadagi raqiblar yangi o‘yinchining ko‘nikmasidan sezilarli kuchli. Tasdiqlanmaguncha — ehtimoliy izoh. | **Manba:** serverda mavjud reyting tarixi (yangi ma’lumot yig‘ilmaydi). **Ko‘rsatkich:** yangi o‘yinchining birinchi 5 partiyasida «raqib reytingi − o‘yinchining 10-partiyadan keyingi reytingi» ≥ 200 bo‘lgan partiyalar ulushi. **Surat:** shunday partiyalar soni; **maxraj:** birinchi 5 partiyaning jami soni (bir davr — 4 hafta yangilari, oddiy kunlar). Qo‘shimcha: shu partiyalardagi yutuq ulushi. | **Ma’lum:** 0-kunda yutuq ulushi 38.0% (50.0% ga qarshi, `ex03.md` H4). **Yetishmaydi:** reytinglar; shu sababli kuchsiz yangilar bilan «raqiblar o‘zidan kuchli» ni ajratib bo‘lmaydi. Bu natijaga qarab nimani tasdiqlab bo‘lmaydi: yutuq ulushi 50% dan past bo‘lishi — reyting emas, yangilarning ko‘nikmasi pastligi bilan ham izohlanadi. |
| **B. Davomli nomuvofiqlik** | Guruh: birinchi haftada qolgan yangilar. Yo‘lning 3–4-qadamlari (keyingi partiyalar va partiyadan keyingi ekran): reyting bir necha partiyada sezilarli o‘zgarsa ham, o‘ynayotgan yangi uzoq vaqt teng raqib topolmaydi: har partiyadan keyingi ekran yana kuchliroq raqibni taklif qiladi va yutqazish qatori davom etadi. | **Manba:** server reyting tarixi + partiya tartib raqami. **Ko‘rsatkich:** yangi o‘yinchining necha-partiyasida 5 partiyalik sirpanuvchi yutuq ulushi birinchi marta ≥ 45% ga yetadi. **Surat:** shunday partiyalar soni; **birlik:** partiya raqami; **maxraj:** tekshirilgan yangilar soni (10 va 20 partiyagacha). Davr: 4 hafta. | **Ma’lum:** yangilar uchun kunlar bo‘yicha yutuq 41.6 → 42.1 → 42.0 → 42.4% (`ex03.md` H4) — 50% ga yetmaydi, bu doimiy nomuvofiqlikka mos keladi; 0-kunda 38.0% dan 1–3-kunda 41.6% ga ko‘tariladi. **Yetishmaydi:** partiya tartibi va reyting; kunlar bo‘yicha raqamlar faqat qolganlarni ko‘rsatadi (tirik qolganlar tanlovi), ketganlar hisobga olinmagan. Shuning uchun «teng raqibni uzoq topolmaydi» ni tasdiqlab bo‘lmaydi. |
| **C. Reytingni tushunmaslik** | Guruh: yutqazgandan keyin reytingi tushganini ko‘rgan yangilar (masalan, 1500? → 1318?). Yo‘lning 4-qadami (partiyadan keyingi ekran): «?» belgisi nimani anglatishi (reyting hozircha taxminiy), nega aynan 1500 berilgani va u qanday o‘zgarishi tushunarsiz; odam raqamni «men shunchalik yomonman» deb o‘qiydi. Bu A va B dan farqli: raqiblar adolatli bo‘lishi mumkin, lekin raqamning ma’nosi noma’lum. | **Manba:** kichik foydalanish sinovi (usability): 6–8 ko‘ngilli yangi o‘yinchiga (rozilik bilan, anonim) «1500? → 1318?» ekrani ko‘rsatiladi va «Bu nimani anglatadi?» deb so‘raladi; yig‘ma ma’lumot — javoblar, shaxsiy ma’lumot saqlanmaydi. **Ko‘rsatkich:** «?» ning ma’nosini to‘g‘ri tushuntirganlar ulushi. **Surat:** to‘g‘ri tushuntirganlar; **maxraj:** sinovda qatnashganlar (6–8 kishi, bir davr — 1 hafta). Qo‘shimcha: qo‘llab-quvvatlashga «reyting» haqidagi savollar soni (mavjud xatlar). | **Ma’lum:** faqat 4-signal (`ex03.md`): «1500 reyting yangi uchun hech narsa anglatmaydi, o‘nta partiyadan keyin 1200 …»; so‘rovnomada «raqiblar juda kuchli» — 6 ta (23 tadan). **Yetishmaydi:** hamma narsa: ma’lumotlarda reyting ham, uni tushunish ham yo‘q. Bu qismni 3-topshiriq natijalari bilan tekshirib bo‘lmaydi — buni ochiq ko‘rsatamiz. |

## Qisqa yakun

**Birinchi nimani tekshirish kerak: B qismini (davomli nomuvofiqlik), A bilan birga bitta so‘rovda.** Sabab: ikkalasi ham serverda allaqachon mavjud reyting tarixidan olinadi — yangi ma’lumot yig‘ish va foydalanuvchi bilan ishlash kerak emas, analitik uchun 1–2 kunlik ish (`budget_eng.md`: analitik 16 000 ₽/kun); C ni esa kichik foydalanish sinovi bilan alohida tekshiramiz, u arzon (1 kun), lekin boshqa savolga javob beradi.

**Natijaga qarab harakat:**

- Agar A va B tasdiqlansa (birinchi 5 partiyaning ko‘pchiligida ≥ 200 farq; yutuq ulushi 45% ga 15 partiyadan keyin yetsa) — H4 haqiqiy nomzod bo‘ladi: u yagona yechim sifatida pul va ish limitidan chiqib ketadi (`ex04.md`: 676 000 ₽ > 600 000 ₽), shuning uchun avval arzon harakat: yutqazgan yangilarga «?» belgisining ma’nosini qisqa yozuv bilan ko‘rsatish (C qismi) va ko‘rinadigan «Play against computer» taklifi (raqib ochiq ko‘rsatiladi); keyin jamoat muhokamasi bilan juftlashtirish o‘zgarishini ko‘rib chiqish.
- Agar A bo‘yicha farq kichik (< 100) va yutuq ulushi 5 partiyadan keyin ≈ 45–50% ga yetsa — H4 «reyting yuqori» sifatida rad etiladi: yangilar oddiygina kuchsiz, past yutuq ulushi (38.0%) shundan; juftlashtirishga tegmaymiz, tanlov H1 da qoladi (`ex05.md`).
- Agar nomuvofiqlik faqat 1–3-partiyada bo‘lsa va tez yo‘qolsa — muammo reyting emas, uning ko‘rinishi: C qismini tekshirib, «?» tushuntirishini H1 bloki bilan birga ko‘rib chiqamiz.

Yangi tadqiqot o‘tkazilmadi va tayyor yechim (`ex05.md`, H1) o‘zgartirilmadi: faqat tekshirish usullari, ma’lum narsa va taxmin ajratildi, harakat qilishdan oldin nimani aniqlash kerakligi ko‘rsatildi.
