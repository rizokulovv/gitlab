# Задание 4. Что делать первым

Проверка: `python3 src/run_sql.py src/ex04.md`. Таблица оценок — в `src/rice.csv`.

RICE (reach — qamrov, impact — ta’sir, confidence — ishonch, effort — mehnat sarfi) = reach × impact × confidence / 100 / effort (`materials/rice_eng.md`).

### 1. За какой месяц считаем охват

Какой месяц берёшь и почему: **2026-09 (sentabr)**.

Sabab: sentabr — eng so‘nggi oy va unda oqim (event) kunlari yo‘q (oqim 08-28…09-02 oralig‘ida boshlanib, 09-03 dan oddiy kunlar). Avgustni olmadim: unda ikkita oqim bor (08-07…08-17 va 08-28…08-31), 12675 yangi foydalanuvchi — oddiy oydan taxminan 3 baravar ko‘p; ishga tushirishdan keyin shunday oqimni kutib bo‘lmaydi. Iyul oddiy, lekin eng eski (4003 yangi). Sentabr 28 kunlik (09-01…09-28), ya’ni 2 kun yetishmaydi: qamrov biroz kam baholangan (4229 yangi, 28 kunda), bu konservativ yondashuv. Qamrov — faqat **muammosi bor** yangi foydalanuvchilar (o‘zgarishni hamma ko‘radi, lekin foyda faqat muammosi borlarga: masalan H1 uchun — hamma partiyani yutqazganlar).

Контрольный вопрос: почему именно этот месяц и как изменится охват, если взять другой? Кого ты считаешь затронутым: всех, кто увидит изменение, или только тех, у кого есть проблема?

**Ответ:** sentabr, yangilar 4229, shundan 0-kunda hammasini yutqazgan — 1157. Boshqa oy: iyul — 853 (4003 yangi), avgust — 5988 (12675 yangi): H1 uchun qamrov 1157 → 853 (−26%) yoki 5988 (×5.2); lekin avgust oqim hisobiga shishgan (avgustdagi hamma partiyani yutqazganlar ulushi 5988 / 12675 = 47.2% — oddiy oylardagi 20–27% dan ancha yuqori; 853 / 4003 = 21.3%, 1157 / 4229 = 27.4%). Yetakchi oylar o‘zgarganda ham o‘zgarmaydi (pastda 7-banddagi tekshiruv). Men «muammosi borlar»ni sanayman, hamma ko‘radiganlarni emas.

```sql
-- oylar bo‘yicha qamrov: barcha yangilar va H1 muammosi borlar (0-kunda hamma partiyani yutqazganlar)
SELECT signup_month, COUNT(*) AS newcomers, SUM(wins0 = 0) AS lost_all, ROUND(AVG(wins0 = 0) * 100, 1) AS lost_all_pct,
       COUNT(DISTINCT signup_date) AS days_in_export
FROM newcomers GROUP BY signup_month ORDER BY signup_month;
```

### 2. Охват H1

H1: 2026-09 da 0-kunda hamma partiyani yutqazgan yangilar.

**Ответ:** 1157 kishi / oy (sentabr). Manba: pastdagi so‘rov.

```sql
SELECT COUNT(*) AS reach_h1 FROM newcomers WHERE signup_month = '2026-09' AND wins0 = 0;
```

### 3. Охват H2

H2: ma’lumotlarda vaqt nazorati yo‘q (ex03.md, H2), shuning uchun qamrov so‘rov bilan hisoblanmaydi — **baho**. Asos: vaqtda yutqazishi mumkin bo‘lganlar — 0-kunda hammasini yutqazganlar (1157); haqiqatda ulardan qanchasi 1+0/2+1/3+0 tanlagani noma’lum, shuning uchun 1157 — yuqori chegara. Baho: 1157.

**Ответ:** ≈ 1157 kishi / oy (baho, yuqori chegara): 2026-09 da 0-kunda hammasini yutqazganlar; haqiqiy qamrov kamroq bo‘lishi mumkin.

```sql
SELECT COUNT(*) AS reach_h2_estimate FROM newcomers WHERE signup_month = '2026-09' AND wins0 = 0;
```

### 4. Охват H3

H3: 2026-09 da 0-kunda na masala, na dars bilan shug‘ullanmagan yangilar («o‘qishni topmaganlar» — muammosi borlar).

**Ответ:** 2646 kishi / oy (sentabr).

```sql
SELECT COUNT(*) AS reach_h3 FROM newcomers WHERE signup_month = '2026-09' AND puzzles0 = 0 AND lessons0 = 0;
```

### 5. Охват H4

H4: reytinglar ma’lumotlarda yo‘q, shuning uchun qamrov — **baho** (proksi): kuchli raqiblardan aziyat chekayotganlar — 0-kunda hammasini yutqazganlar (1157; xuddi H1 dagi odamlar, sabab boshqa).

**Ответ:** ≈ 1157 kishi / oy (proksi, baho).

```sql
SELECT COUNT(*) AS reach_h4_proxy FROM newcomers WHERE signup_month = '2026-09' AND wins0 = 0;
```

### 6. Охват H5 (если есть)

H5: 2026-09 da hammasini yutqazgan va 0-kunda masala yechmagan yangilar.

**Ответ:** 883 kishi / oy (sentabr). H1 qamrovи (1157) bilan kesishadi: 883 ta odam ikkalasida ham bor.

```sql
SELECT COUNT(*) AS reach_h5 FROM newcomers WHERE signup_month = '2026-09' AND wins0 = 0 AND puzzles0 = 0;
```

### 7. Таблица RICE

Контрольный вопрос к таблице: как вердикт из задания 3 превратился в уверенность? На чём держится оценка влияния — на числах или на ощущении?

Контрольный вопрос к оценке: совпал ли лидер с тем, кого ты ждал до подсчёта? Если нет — что тебя удивило?

**Ответ:** Hukm → confidence: H1 «rad etilmagan, lekin boshqa izoh bor» → 80; H5 — shu hukm → 80; H3 «rad etilmagan, boshqa izoh bor, ammo «yashiringan» qismi tekshirilmaydi» → 50; H2 va H4 «tekshirib bo‘lmaydi» → 50 (100 emas, 50 dan past emas). Impact — **raqamlarga** tayanadi: `back_w1` farqi (p.p.): H1 — 60.2 − 25.7 = 34.5 → 2; H3 — 59.8 − 41.6 = 18.2 → 1; H5 — 34.5 − 24.1 = 10.4 → 0.5 (qoida: ≥ 30 p.p. → 2; 15–30 → 1; 5–15 → 0.5; < 5 → 0.25). Lekin H2 va H4 impact — **taxmin**: H4 uchun H1 dagi farqni proksi sifatida oldim (2), H2 uchun 0.5 — ma’lumot yo‘q. Reach — so‘rovlardan (H1, H3, H5) yoki baho (H2, H4). RICE: H1 = 1157 × 2 × 80 / 100 / 15 = 123; H3 = 2646 × 1 × 50 / 100 / 15 = 88; H4 = 1157 × 2 × 50 / 100 / 33 = 35; H2 = 1157 × 0.5 × 50 / 100 / 11.5 = 25; H5 = 883 × 0.5 × 80 / 100 / 15 = 24. Yetakchi — H1 (123): 3-topshiriqdagi eng kuchli gipoteza bilan mos keldi. Hayratga solgani: H1 va H3 orasidagi farq atigi 1.4 baravar (123 va 88; iyulning qamrovи bilan — 91 va 81), ya’ni ikki baho bir-biriga yaqin; H4 ning impact i yuqori (2) bo‘lsa ham effort 33 uni 35 ga tushirdi; H5 (24) va H2 (25) eng oxirida. Bu «tartib»ning H3 ning confidence iga sezgirligi 9-bandda.

```sql
SELECT id, name, reach, impact, confidence, effort, principles,
       ROUND(reach * impact * confidence / 100.0 / effort) AS rice
FROM rice
ORDER BY rice DESC;
```

### 8. Из чего сложились трудозатраты

Контрольный вопрос: укладывается ли каждое решение в лимиты квартала? Что станет с оценкой, если решить ту же гипотезу дешевле или дороже?

Stavkalar (`budget_eng.md`): dizayner 16 000 ₽, frontend 20 000 ₽, backend 24 000 ₽, analitik 16 000 ₽, moderator 6 000 ₽. Limitlar: 600 000 ₽, ishlab chiqish (frontend + backend) ≤ 20 kishi-kun, muddat ≤ 6 hafta. Har bir yechimga bir xil «umumiy» qismlar kiritilgan, taqqoslash adolatli bo‘lishi uchun: eksperiment (o‘zgarishni yangilarning bir qismiga ko‘rsatib, qolganlari bilan solishtirish: frontend 1, backend 2, analitik 3) va moderator (birinchi oyda haftasiga 1 kun = 4 kun).

| id | Решение, которое оценивал | Роли и человеко-дни | Итого |
|---|---|---|---|
| H1 | Partiyadan keyingi ekranda yutqazgan yangi foydalanuvchi uchun yangi blok: «Show my mistake» (mavjud tahlilga olib boradi) va «Try a puzzle»; blok uchun ma’lumot allaqachon bor (benchmark «mavjud ekranda yangi blok, ma’lumotlar bor») | dizayn 2, frontend 3 + 1 (eksperiment), backend 2 (eksperiment), analitik 3, moderator 4 | 15 kun; 2×16 000 + 4×20 000 + 2×24 000 + 3×16 000 + 4×6 000 = **232 000 ₽**; ishlab chiqish 6 kun — limitda |
| H2 | Tezkor o‘yin plitkalari yozuvlarini qayta yozish («1+0 — butun partiya uchun 1 daqiqa») va plitkalar tartibini o‘zgartirish; faqat qisqa satrlar (tarjima 1–2 hafta) | dizayn 0.5, frontend 1 + 1, backend 2, analitik 3, moderator 4 | 11.5 kun; 0.5×16 000 + 2×20 000 + 2×24 000 + 3×16 000 + 4×6 000 = **168 000 ₽**; ishlab chiqish 4 kun — limitda |
| H3 | Bosh sahifada yangilar uchun yangi blok «Learn to play»: «The rook» darsiga va masalalarga tugmalar; ma’lumotlar bor | dizayn 2, frontend 3 + 1, backend 2, analitik 3, moderator 4 | 15 kun; **232 000 ₽**; ishlab chiqish 6 kun — limitda |
| H4 | Yangilar uchun raqib tanlash va boshlang‘ich reytingni o‘zgartirish (reyting yadrosi): backend 15–25, hisobda — o‘rtasi 20; shuningdek hamjamiyat bilan muhokama 2–4 hafta | dizayn 1, frontend 2 + 1, backend 20 + 2, analitik 3, moderator 4 | 33 kun (backend 15 bo‘lsa — 28); 1×16 000 + 3×20 000 + 22×24 000 + 3×16 000 + 4×6 000 = **676 000 ₽ > 600 000 ₽**; ishlab chiqish 3 + 22 = 25 kun > 20 → **sig‘maydi** (backend 15 bo‘lganda ham: 556 000 ₽, ishlab chiqish 20 kun — chegarada, muhokama sababli 6 haftalik muddat shubhali) |
| H5 | Mag‘lubiyatdan keyin «Try a puzzle» tugmasi (H1 dan alohida qilinsa) | dizayn 2, frontend 3 + 1, backend 2, analitik 3, moderator 4 | 15 kun; **232 000 ₽**; ishlab chiqish 6 kun — limitda. H1 bilan birga qilinsa — o‘sha blokdagi bitta tugma, qo‘shimcha ≈ 0 |

Ответ на контрольный вопрос: H1, H2, H3 va H5 chorak limitlariga sig‘adi (≤ 232 000 ₽ < 600 000 ₽; ishlab chiqish 4–6 kun ≤ 20; muddat: dizayn + frontend ≈ 2–3 hafta, qisqa yozuvlar tarjimasi 1–2 hafta); H4 — sig‘maydi. Agar bir xil gipotezani arzonroq yechsak, baho ko‘tariladi: masalan H1 da eksperimentsiz (−6 kun) effort = 15 − 6 = 9 → RICE = 1157 × 2 × 0.8 / 9 = 206 (lekin natijani o‘lchab bo‘lmaydi); qimmatroq — H4 kabi: effort 33 bo‘lganda RICE 35 ga tushadi. H4 ni arzonroq yechsak (backend 15 → effort 28): 1157 × 2 × 0.5 / 28 = 41 — yetakchi o‘zgarmaydi.

### 9. Насколько устойчив лидер

Какое одно число в таблице достаточно поменять, чтобы лидер сменился, и на сколько?

Контрольный вопрос: насколько ты уверен в этом числе и чем его можно проверить?

**Ответ:** Yetakchi (H1, 123) ni almashtirish uchun eng kichik o‘zgarish: H3 ning confidence i 50 dan 70 ga (2646 × 1 × 70 / 100 / 15 = 123.5 ≈ 123.4 — teng; 80 bo‘lsa 2646 × 0.8 / 15 = 141 > 123). Yoki H1 ning impact i 2 dan 1 ga (1157 × 1 × 0.8 / 15 = 61.7 < 88 — H3 oldinga chiqadi); yoki H1 ning effort i 15 dan 21 dan oshsa (1157 × 2 × 0.8 / 21 = 88.2 — H3 bilan teng). Men eng kam ishonadigan son — H3 ning confidence i = 50: «yashiringan» qismi tekshirilmagan; shuning uchun ham H3 ni ikkinchi qo‘ydim. Tekshirish usuli: bosh sahifa va menyu bosishlarini yig‘ish (masalan, «LEARN» ni ochganlar ulushi) — foydalanuvchining shaxsiy ma’lumotlarisiz, yig‘ma sonlar bilan; H3 «yashiringan» bo‘lsa, ochish ulushi past bo‘ladi va confidence 80 ga ko‘tariladi. Tartibni ko‘rsatuvchi so‘rov — pastda: H3 confidence i 70 va 80 bo‘lganda RICE.

```sql
-- H3 ning ishonchi 70 yoki 80 bo‘lsa nima bo‘ladi (qolganlari rice jadvalidan)
SELECT id, confidence AS conf_used, ROUND(reach * impact * confidence / 100.0 / effort) AS rice FROM rice WHERE id = 'H1'
UNION ALL
SELECT id, c, ROUND(reach * impact * c / 100.0 / effort) FROM rice, (SELECT 50 AS c UNION SELECT 70 UNION SELECT 80) WHERE id = 'H3'
ORDER BY 1, 2;
-- H1 boshqa oylar bo‘yicha (iyul uchun qamrov 853, avgust uchun 5988) H3 ga qarshi o‘sha oylar bo‘yicha
SELECT signup_month,
       SUM(wins0 = 0) * 2 * 80 / 100.0 / 15 AS h1_rice,
       SUM(puzzles0 = 0 AND lessons0 = 0) * 1 * 50 / 100.0 / 15 AS h3_rice
FROM newcomers GROUP BY signup_month ORDER BY signup_month;
```

## Выбор

5-topshiriqqa **H1** ni olaman («Поражение — тупик»): RICE 123 — jadvalda yetakchi (H3 — 88); Lichess tamoyillariga sig‘adi (`principles = yes`): blok bepul, reklamasiz, bildirishnomasiz, yopish bir klik; chorak limitlariga sig‘adi (232 000 ₽ < 600 000 ₽, ishlab chiqish 6 kun ≤ 20, muddat ≤ 6 hafta); ma’lumotlar bilan eng yaxshi tasdiqlangan (farq 34.5 p.p. va 5 ta davrning hammasida saqlanadi). H5 ni alohida qilmayman: u H1 bloki ichidagi tugma sifatida ketadi. Yetakchi tamoyillarga sig‘masa — keyingi H3 (RICE 88, `risk`: faqat yangilarga ko‘rsatish va yopish imkoni) olinadi.
