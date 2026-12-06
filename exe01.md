# Задание 1. Рекорд или проблема

Под каждым пунктом — строка «**Ответ:**» (числа и ответ на контрольный вопрос) и запрос в блоке ```sql. Проверка: `python3 src/run_sql.py src/ex01.md`.

Ta’riflar (`materials/metrics_eng.md`): DAU (daily active users) — kun davomida kirgan har xil odamlar soni; WAU (weekly active users) — dushanbadan yakshanbagacha hafta davomida; MAU (monthly active users) — kalendar oy davomida; yopishqoqlik (stickiness) = oyning o‘rtacha DAU si / shu oyning MAU si.

### 1. Период и пользователи

Контрольный вопрос: почему пользователей больше, чем зарегистрировалось за период, и кого из них ты будешь считать новичком?

**Ответ:** Davr — 2026-07-01 … 2026-09-28 (90 kun). `users` da 24907 kishi: 20907 tasi davr ichida ro‘yxatdan o‘tgan (24907 − 4000), 4000 tasi esa davrdan oldin (2026-01-01 … 2026-06-30) ro‘yxatdan o‘tgan va ularning 3999 tasi davrda saytga kirgan (activity da 24906 ta har xil user_id = 20907 + 3999). Shuning uchun foydalanuvchilar ro‘yxatdan o‘tganlardan ko‘p: eski foydalanuvchilar ham auditoriyaga kiradi. Yangi foydalanuvchi = 2026-07-01 va undan keyin ro‘yxatdan o‘tgan (20907 kishi, jadval `newcomers`); qolganlari — «eskilar» (4000).

```sql
SELECT COUNT(*) AS users, MIN(signup_date) AS first_signup, MAX(signup_date) AS last_signup FROM users;
SELECT COUNT(DISTINCT user_id) AS active_users, MIN(date) AS first_day, MAX(date) AS last_day, COUNT(DISTINCT date) AS days FROM activity;
SELECT SUM(signup_date < '2026-07-01') AS old_users, SUM(signup_date >= '2026-07-01') AS newcomers FROM users;
SELECT COUNT(DISTINCT user_id) AS old_active FROM act WHERE signup_date < '2026-07-01';
```

### 2. DAU по дням

Контрольный вопрос: что повторяется каждую неделю? Какие из выписанных дней — это повторение, а какие — событие, и как ты их отличил?

**Ответ:** DAU eng katta 3 kun: 2026-08-08 — 3901, 2026-08-09 — 3804, 2026-08-07 — 3429. Eng kichik kun: 2026-08-19 — 935. Har hafta takrorlanadigan narsa: dam olish kunlari (yakshanba o‘rtacha 2557, shanba 2579) ish kunlaridan baland (chorshanba 2042, eng past). Qaysi kun takrorlanish, qaysi biri hodisa: kunni o‘sha hafta kunining qo‘shni haftalardagi qiymati bilan solishtirdim: 08-08 (shanba) 3901 — qo‘shni shanbalarga (08-01: 2060, 08-15: 3050) nisbatan alohida, uning oldidan juma 08-07 ham 3429 (juma kunining o‘rtacha DAU si 2295) — demak bu dam olish kuni effekti emas, **hodisa** (3 kunlik oqim, keyin kamayib boradi: 08-10 — 3138, 08-12 — 2996). 08-19 (chorshanba) — 935, qo‘shni chorshanbalar 08-12 — 2996 va 08-26 — 2400: −69%, bu ham **hodisa** (uzilish). Yana ikkinchi oqim 08-28…08-30 (2998, 3340, 3174) — «top-8» ga kiradi.

```sql
SELECT date, COUNT(DISTINCT user_id) AS dau FROM act GROUP BY date ORDER BY dau DESC LIMIT 8;
SELECT date, COUNT(DISTINCT user_id) AS dau FROM act GROUP BY date ORDER BY dau ASC LIMIT 3;
-- haftaning kuni bo‘yicha o‘rtacha DAU (0 = yakshanba)
SELECT strftime('%w', date) AS weekday, ROUND(AVG(dau)) AS avg_dau
FROM (SELECT date, COUNT(DISTINCT user_id) AS dau FROM act GROUP BY date)
GROUP BY weekday ORDER BY weekday;
-- 08-19 va uning qo‘shni chorshanbalari
SELECT date, COUNT(DISTINCT user_id) AS dau FROM act WHERE date IN ('2026-08-12', '2026-08-19', '2026-08-26') GROUP BY date;
```

### 3. WAU по неделям

Контрольный вопрос: все ли недели в выгрузке полные? Каким запросом ты это проверил и что будет, если сравнить неполную неделю с полной?

**Ответ:** Hammasi to‘liq emas: 2026-06-29 haftasida faqat 5 kun (07-01 … 07-05) va 2026-09-28 haftasida faqat 1 kun (09-28) bor, qolgan 12 hafta — 7 kundan. Tekshiruv: `COUNT(DISTINCT date)` har hafta bo‘yicha. Agar to‘liqsizni to‘liq bilan solishtirsak, soxta o‘sish/tushish chiqadi: 06-29 hafta WAU 3445 → 07-06 hafta 4341 («+26%», aslida 5 kun va 7 kun), 09-28 hafta WAU 2661 vs 09-21 hafta 6549 («−59%», aslida 1 kun va 7 kun). To‘liq haftalar WAU: 07-06 haftasi — 4341, 08-03 haftasi — 9418 (eng yuqori), 08-17 haftasi — 6542, 09-21 haftasi — 6549.

```sql
SELECT week, COUNT(DISTINCT user_id) AS wau, COUNT(DISTINCT date) AS days_in_week FROM act GROUP BY week ORDER BY week;
```

### 4. MAU по месяцам

Контрольный вопрос: все ли месяцы полные? Почему MAU месяца не равен сумме DAU за этот месяц?

**Ответ:** Iyul va avgust to‘liq (31 va 31 kun), sentabr — to‘liq emas: 28 kun (09-01 … 09-28), 2 kun yetishmaydi. MAU: iyul 7917, avgust 17805, sentabr 10618 (sentabr biroz kam hisoblangan). MAU kunlik DAU yig‘indisiga teng emas, chunki bir kishi har kirgan kuni DAU da yana bir marta sanaladi, MAU da esa bir marta: iyulda DAU yig‘indisi 50148 = 7917 ta odam × o‘rtacha 6.3 kun (50148 / 7917 = 6.3).

```sql
SELECT month, COUNT(DISTINCT user_id) AS mau, COUNT(DISTINCT date) AS days_in_month, COUNT(*) AS sum_of_dau,
       ROUND(COUNT(*) * 1.0 / COUNT(DISTINCT user_id), 1) AS visit_days_per_person
FROM act GROUP BY month ORDER BY month;
```

### 5. Средний DAU и липкость

Контрольный вопрос: как менялась липкость, пока рос MAU, и что это говорит о тех, кто пришёл?

**Ответ:** O‘rtacha DAU: iyul 1618, avgust 2645, sentabr 2697. Yopishqoqlik (stickiness): iyul 1618 / 7917 = 20.4%, avgust 2645 / 17805 = 14.9%, sentabr 2697 / 10618 = 25.4%. MAU 7917 → 17805 (×2.2) o‘sganda yopishqoqlik 20.4% → 14.9% ga tushdi: kelganlar kamdan-kam kiradigan odamlar (1–2 marta kirib ketadiganlar) ekan; auditoriya kattalashdi, lekin «sodiq» bo‘lmadi. Sentabrda MAU qaytib tushganda (oqim ketgach) yopishqoqlik 25.4% ga ko‘tarildi — oqimdagi odamlar qolmagan.

```sql
SELECT month,
       ROUND(COUNT(*) * 1.0 / COUNT(DISTINCT date)) AS avg_dau,
       COUNT(DISTINCT user_id) AS mau,
       ROUND(COUNT(*) * 100.0 / COUNT(DISTINCT date) / COUNT(DISTINCT user_id), 1) AS stickiness_pct
FROM act GROUP BY month ORDER BY month;
```

### 6. Новички месяца в MAU

Контрольный вопрос: чья липкость изменилась, а чья осталась прежней?

**Ответ:** Iyul: yangilar 4003 (stickiness 14.7%), qolganlar 3914 (26.3%). Avgust: yangilar 12675 (8.9%), qolganlar 5130 (29.6%). Sentabr: yangilar 4229 (14.7%), qolganlar 6389 (32.5%). O‘zgargani — yangi foydalanuvchilarniki: 14.7% → 8.9% → 14.7%; «qolganlar» (eskilar + oldingi oylarning yangilari) yopishqoqligi 26–33% atrofida barqaror (o‘sib bormoqda). Ya’ni umumiy 20.4% → 14.9% tushish avgustdagi yangilar oqimi (12675 = avgust MAU ning 71%) hisobiga.

```sql
SELECT month,
       CASE WHEN signup_month = month THEN 'yangi (shu oyda ro‘yxatdan o‘tgan)' ELSE 'qolganlar' END AS grp,
       COUNT(DISTINCT user_id) AS mau,
       ROUND(COUNT(*) * 1.0 / COUNT(DISTINCT date)) AS avg_dau,
       ROUND(COUNT(*) * 100.0 / COUNT(DISTINCT date) / COUNT(DISTINCT user_id), 1) AS stickiness_pct
FROM act GROUP BY month, signup_month = month ORDER BY month, grp DESC;
```

### 7. Кто остался

Контрольный вопрос: если бы новички августа удерживались так же, как новички июля, сколько из них заходило бы в сентябре? Сколько людей мы недосчитались?

**Ответ:** Iyul yangilari 4003 kishidan avgustda 1219 tasi kirgan: 1219 / 4003 = 30.5%. Avgust yangilari 12675 kishidan sentabrda 1864 tasi kirgan: 1864 / 12675 = 14.7%. Agar avgustdagilar iyuldagilardek qolganida: 12675 × 1219 / 4003 = 3860 kishi sentabrda kirgan bo‘lardi; haqiqatda 1864 → yetishmaydi 3860 − 1864 = 1996 kishi (≈ 2000). Eslatma: sentabr 28 kunlik (iyul→avgust 31 kunlik oyga qarshi) — bu 14.7% ni biroz pasaytirishi mumkin, lekin farq ikki barobar, shuning uchun xulosa o‘zgarmaydi. Qo‘shimcha: avgustning «oqim» kunlari (08-07…08-17 va 08-28…08-31) yangilaridan sentabrda 1282 / 10311 = 12.4% qaytgan, qolgan avgust kunlari yangilaridan 582 / 2364 = 24.6%.

```sql
-- iyul yangilari avgustda, avgust yangilari sentabrda
SELECT signup_month, COUNT(*) AS newcomers,
       SUM(EXISTS (SELECT 1 FROM activity a WHERE a.user_id = newcomers.user_id AND a.date LIKE
           CASE signup_month WHEN '2026-07' THEN '2026-08%' ELSE '2026-09%' END)) AS came_next_month,
       ROUND(AVG(EXISTS (SELECT 1 FROM activity a WHERE a.user_id = newcomers.user_id AND a.date LIKE
           CASE signup_month WHEN '2026-07' THEN '2026-08%' ELSE '2026-09%' END)) * 100, 1) AS pct
FROM newcomers WHERE signup_month IN ('2026-07', '2026-08') GROUP BY signup_month;
-- yetishmaydi: 12675 * 1219 / 4003 - 1864
SELECT ROUND(12675 * 1219.0 / 4003) AS expected_if_like_july, ROUND(12675 * 1219.0 / 4003) - 1864 AS missing;
-- avgust yangilari: «oqim» kunlari va oddiy kunlar
SELECT CASE WHEN signup_date BETWEEN '2026-08-07' AND '2026-08-17' OR signup_date BETWEEN '2026-08-28' AND '2026-08-31' THEN 'oqim' ELSE 'oddiy' END AS kind,
       COUNT(*) AS newcomers,
       SUM(EXISTS (SELECT 1 FROM activity a WHERE a.user_id = newcomers.user_id AND a.date LIKE '2026-09%')) AS came_in_sep
FROM newcomers WHERE signup_month = '2026-08' GROUP BY kind;
```

## Вывод

Muammo bor. Muammoni ko‘rsatadigan bitta son: avgust yangi foydalanuvchilarining atigi 14.7% i (1864 / 12675) sentabrda qaytdi, iyul yangilarining esa 30.5% i (1219 / 4003) avgustda qaytgan — yangilarning yopishqoqligi 14.7% → 8.9% ga tushdi (6-band). Rekord MAU (avgust: 17805) buni rad etmaydi, chunki MAU «bir marta kirib ketgan» odamni ham sanaydi: avgust MAU ning 12675 / 17805 = 71% i shu oyda kelgan yangilar, ularning o‘rtacha kunlar ulushi atigi 8.9% (eskilarniki 29.6%). Auditoriya o‘sishi — 08-07…08-10 va 08-28…08-30 dagi ikki oqim (hodisa) hisobiga, saqlab qolish esa yomonlashdi: ≈ 2000 kishi «yetishmaydi».
