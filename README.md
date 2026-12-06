# D7 «Kirdi-yu, qaytmadi» — bajarilgan ishning batafsil hisoboti

> Bu fayl faqat sizning tushunishingiz uchun. U topshiriqlarning bir qismi emas — **commit qilmang** (README: «commit'larga faqat topshiriqlarda talab qilinganlarni qo‘sh»).
> Himoyada har bir son, so‘rov va bahoni o‘zingiz tushuntirishingiz shart (`rules_eng.md`: aks holda `CHEATING` belgisi). Shu hisobot — tayyorgarlik uchun xarita.

---

## 1. Vazifa nima edi (qisqacha)

Lichess (fantastik keys) yangi foydalanuvchilarni yaxshi saqlab qola olmayapti. Ma’lumotlar: `data/users.csv`, `activity.csv`, `cohort_report.csv`. Ketma-ket 5 savolga javob berish kerak:

| Topshiriq | Savol |
|---|---|
| 1 | Muammo bormi? (DAU / WAU / MAU / yopishqoqlik) |
| 2 | Kohort hisobotida nima ko‘zga tashlanadi, kim va qachon ketadi? |
| 3 | Nega ketishadi? (yo‘l, signallar, gipotezalar H1–H5) |
| 4 | Birinchi nimani qilish kerak? (RICE) |
| 5 | Bitta aniq o‘zgarish: karkas, smeta, metrika, xato mezoni |
| 6 | Muammoni 3 ta o‘lchanadigan qismga ajratish |
| 7 | Bonus: prototip |

Hamma narsa **Lichess tamoyillariga** sig‘ishi kerak (reklama, pullik funksiya, bosim, so‘ralmagan bildirishnoma, yopish qiyinligi, o‘yinda aldov — taqiqlangan, `FORBIDDEN_FUNCTION` belgisi).

---

## 2. Tuzilma: ish qanday ishlaydi

- `python3 src/db.py` — `data/` va `src/rice.csv` dan **xotirada SQLite** bazasi quradi. Jadvallar: `users`, `activity`, `act` (faollik + hafta/oy/kun raqami), `newcomers` (har bir yangi foydalanuvchi: 0-kundagi o‘yinlar va keyin qaytgan-qaytmagani), `cohorts` (hisobot), `rice` (sizning baholaringiz).
- `python3 src/run_sql.py src/exNN.md` — fayldagi barcha ```` ```sql ```` bloklarini ketma-ket bajaradi, sarlavha, `**Ответ:**` qatori va natijani yonma-yon chiqaradi. **Avtomatik baholamaydi** — tekshiruvchi siz yozgan son bilan chiqqan natijani solishtiradi.
- Shablon sarlavhalari (rus tilida) va `**Ответ:**` belgisi saqlangan, chunki `run_sql.py` aynan shuni qidiradi. Javoblar o‘zbek tilida.
- Fayllar: `src/ex01.md … ex05.md`, `src/rice.csv`, `src/wireframe.html`, `src/problem_decomposition.md`, `src/prototype/{index.html, lichess.png, prototype.png}`, `src/ex07.md`.
- Tegilmaganlar: `data/`, `src/db.py`, `src/run_sql.py`, `src/chart.py`, `src/only_UZB/`, barcha `*_eng` fayllar.

Terminlar: **DAU/WAU/MAU** — kun/hafta/oy davomida kirgan *har xil* odamlar soni. **Yopishqoqlik** = o‘rtacha DAU / MAU. **Day N retention** — kohortning ro‘yxatdan o‘tgandan keyin aynan N-kuni kirganlar ulushi. **`back_w1`** — 1–7-kunlar ichida kamida bir marta qaytgan (`newcomers` jadvalida). **`wins0 = 0`** — ro‘yxatdan o‘tgan kuni hamma partiyani yutqazgan.

---

## 3. Topshiriqlar bo‘yicha: nima qildim, nima chiqdi, nima uchun

### 3.1. `ex01.md` — Rekord yoki muammo

**Yondashuv:** davrni aniqlab, kunlik/haftalik/oylik auditoriyani sanadim, to‘liqsiz davrlarni topdim, yopishqoqlikni yangilar va eskilar bo‘yicha ajratdim.

| Natija | Qiymat | Manba |
|---|---|---|
| Davr | 2026-07-01 … 2026-09-28 (90 kun) | `activity` |
| Foydalanuvchilar | 24907 = 20907 yangi (davrda ro‘yxatdan o‘tgan) + 4000 eski | `users` |
| DAU maks / min | 08-08 — 3901, 08-09 — 3804, 08-07 — 3429 / **08-19 — 935** | `act` |
| To‘liqsiz hafta | 06-29 (5 kun), 09-28 (1 kun) | `COUNT(DISTINCT date)` |
| To‘liqsiz oy | sentabr (28 kun) | shu |
| MAU | iyul 7917, avgust 17805, sentabr 10618 | `act` |
| Yopishqoqlik | 20.4% → 14.9% → 25.4% | o‘rtacha DAU / MAU |
| Yangilar yopishqoqligi | 14.7% → **8.9%** → 14.7% (eskilar 26–33%) | `signup_month = month` bo‘yicha ajratish |
| Keyingi oyga qaytish | iyul → avgust 1219/4003 = **30.5%**; avgust → sentabr 1864/12675 = **14.7%** | `activity` |
| «Yetishmaydi» | 12675 × 1219 / 4003 − 1864 = **1996** kishi | arifmetika |

**Xulosa:** muammo bor. Rekord MAU (17805) uni rad etmaydi: uning 71% i (12675) shu oy kelgan yangilar, ular oyning atigi 8.9% kunida kirgan. Avgust yangilarining «oqim» kunlaridagilari sentabrda 12.4%, oddiy kunlardagilari 24.6% qaytgan.

**Nozik joylar (so‘rashlari mumkin):** (1) to‘liqsiz haftani to‘liq bilan solishtirsa soxta o‘sish/tushish chiqadi (06-29: «+26%»); (2) MAU ≠ DAU yig‘indisi (bir odam har kirgan kunida DAU da sanaladi); (3) sentabr 28 kunlik, shu sababli 14.7% biroz past bo‘lishi mumkin, lekin farq ikki barobar.

### 3.2. `ex02.md` — Kohort hisoboti

**Topilmalar (6 ta, manzillari bilan):**
1. `2026-08-07…08-10`, `d0` = 1591, 1624, 1291, 749 (oddiy kun ≈ 129) — oqim (hodisa).
2. `2026-08-28…08-30`, `d0` = 725, 674, 545 — ikkinchi oqim.
3. Oqim kohortalari donada eng katta (`2026-08-08`: d1 351), lekin foizda ikki barobar kam (21.6% vs 42.3%).
4. **Diagonal:** `08-18/d1`=19, `08-17/d2`=20, … `08-09/d10`=26, `07-20/d30`=6, `07-21/d29`=4 — hammasi **kalendar sana 2026-08-19**. `act` dan tasdiq: bu kuni hamma qaytuvchilar −66…−69% (eskilar 341 vs ≈1000, qaytgan yangilar 408 vs ≈1310), ro‘yxatdan o‘tish esa normal (186). Demak sayt/ma’lumot nosozligi, yangilar xulqi emas. (Sababi — taxmin.)
5. Shanba/yakshanba kohortalari kattaroq (150–154 vs 119–125).
6. Bo‘sh kataklar — «hali kelmagan», «ketgan» emas.

**Davrlar** (chegaralar `d0` bo‘yicha): A 07-01…08-06 (oddiy), B 08-07…08-17 (1-oqim), C 08-18…08-27, D 08-28…09-02 (2-oqim), E 09-03…09-28.

| Davr | Kohort | Yangi | d1 | d7 | d30 |
|---|---|---|---|---|---|
| A | 37 | 4788 | 42.3% | 23.3% | 11.7% |
| B | 11 | 8010 | 21.8% | 9.4% | 3.5% |
| C | 10 | 1579 | 32.5% | 20.7% | 8.8% |
| D | 6 | 2822 | 23.2% | 11.0% | 4.2% (2 kohort) |
| E | 26 | 3708 | 40.0% (25) | 23.6% (19) | — |

**Usul tanlovi:** yig‘indilar bo‘yicha (`SUM(dN)/SUM(d0)`, faqat dN to‘ldirilgan kohortalar uchun), kohort foizlarining o‘rtachasi bo‘yicha emas — chunki 200 kishilik kohort 1624 kishilik bilan teng og‘irlikda bo‘lib qolardi (B davrida d1: 21.8% vs 23.9%). **19-avgust ta’siri:** 3 katak (`08-18/d1`, `08-12/d7`, `07-20/d30`) — ularsiz C d1 = 35.1%, B d7 = 9.8%, A d30 = 11.9%.

**Xulosa:** ketadiganlar — oqim bilan kelgan yangilar (1-kunda 21.8% qaytadi, oddiylar 42.3%); oqimdan keyin (E) saqlash oddiy darajaga qaytadi.

### 3.3. `ex03.md` — Nega ketishadi

**Yangi foydalanuvchi yo‘li (7 qadam):** skrinshotlardan (`Main_eng`, `registration_eng`, `game_analysis_eng`, `chess_education_eng`) va tavsifdan; tavsif bo‘yicha yozilganlari **(tavsif)** deb belgilangan. Eng oson ketish joyi — 4-qadam, partiyadan keyingi ekran (faqat «Rematch», «New opponent», «Analysis board»; xatolardan o‘rganishga ≥ 3 klik).

**12 ta signal** gipotezaga bog‘landi va ishonch darajasi yozildi. Eng «baland» — 5 (kunlik seriya + push: **xavfli**, `FORBIDDEN_FUNCTION`: bosim, so‘ralmagan bildirishnoma) va 1 (forum); eng ishonchli — 6 (so‘rovnoma; ammo 1.9% javob).

**Gipotezalar va hukmlar:**

| Gipoteza | Asosiy son | Hukm |
|---|---|---|
| **H1** mag‘lubiyatdan keyin boshi berk ko‘cha | hamma partiyani yutqazganlar `back_w1` **25.7%**, yutganlar **60.2%** (+34.5 p.p.); partiyalar soni bir xil bo‘lganda ham (1→24.6 vs 53.8 … 4→28.4 vs 63.7) | rad etilmagan, lekin boshqa izoh bor |
| **H2** tezkor o‘yin juda tez | `activity` da vaqt nazorati yo‘q | bu ma’lumotlar bilan tekshirib bo‘lmaydi |
| **H3** o‘qish yashirin | 0-kunda 29.0% o‘qish/masala qilgan; qaytish 59.8% vs 41.6% | rad etilmagan, boshqa izoh bor; «yashirinligi» tekshirilmaydi |
| **H4** reyting juda yuqori | yutuq ulushi 38.0% (0-kun) vs 50.0% (eskilar); 1–30-kunlarda 41.6–42.4% | tekshirib bo‘lmaydi (reyting yo‘q), faqat bilvosita |
| **H5** (o‘zimning) masala — tez muvaffaqiyat | partiyalar soni bir xil bo‘lganda masala yechganlar +14.5…17.1 p.p.; yutqazganlar ichida 34.5% vs 24.1% | rad etilmagan, boshqa izoh (o‘z-o‘zidan tanlanish) |

**Halollik tekshiruvi** (eng kuchli H1 ni har bir davr ichida takrorladim): farq A 31.5, B 26.4, C 33.7, D 29.1, E 32.8 p.p. — saqlanadi. Lekin oqim davrlarida hammasini yutqazganlar ulushi 50% atrofida (A da 21.6%), shuning uchun umumiy 34.5 biroz «shishgan». Bu Simpson effektidan himoya.

**Nega H5:** signal 9 (murabbiy) ga tayanadi, ma’lumot bilan tekshiriladi, Lichess mexanikasi (Puzzles) haqida.

### 3.4. `ex04.md` + `rice.csv` — Nimani birinchi qilish

- **Qamrov oyi — sentabr** (eng yangi, oqimsiz; avgust ≈ 3 baravar shishgan, iyul eskirgan). 28 kunlik ekanini hisobga olib, konservativ deb belgilandi. «Muammosi borlar» sanaladi (hammasini ko‘radiganlar emas).
- Qamrov: H1 = 1157, H3 = 2646, H5 = 883 (so‘rovlar); **H2 va H4 — baho** (1157, proksi), ma’lumot yo‘q.
- **Ta’sir (impact)** `back_w1` farqidan: ≥30 p.p. → 2; 15–30 → 1; 5–15 → 0.5. H1: 34.5 → 2; H3: 18.2 → 1; H5: 10.4 → 0.5. H4 (proksi, 2) va H2 (0.5) — taxmin.
- **Ishonch:** H1, H5 → 80; H3, H2, H4 → 50.
- **Mehnat:** har bir yechimga bir xil eksperiment (frontend 1 + backend 2 + analitik 3) va moderator (4 kun) kiritilgan.

| id | RICE | Mehnat (kun) | Narx | Limitga |
|---|---|---|---|---|
| **H1** | **123** | 15 | 232 000 ₽ | sig‘adi |
| H3 | 88 | 15 | 232 000 ₽ | sig‘adi |
| H4 | 35 | 33 | 676 000 ₽ | **sig‘maydi** (600 000 ₽ va 20 kunlik ishlab chiqishdan oshadi) |
| H2 | 25 | 11.5 | 168 000 ₽ | sig‘adi |
| H5 | 24 | 15 | 232 000 ₽ | sig‘adi |

**Barqarorlik:** yetakchini almashtirish uchun H3 ning ishonchi 50 → 70 bo‘lishi yetadi (RICE 123 = teng), 80 da 141. Yoki H1 ning impact i 2 → 1. Iyul qamrovi bilan ham H1 > H3 (91 vs 81). **Tanlov: H1.** H5 alohida emas, H1 bloki ichidagi tugma.

### 3.5. `ex05.md` + `wireframe.html` — Yechim (H1)

**O‘zgarish:** partiyadan keyingi ekranda, yutqazgan yangi foydalanuvchiga «Learn from this game» bloki: **«Show my mistake»** (bir klikda tahlil + «Learn from your mistakes»), **«Try a puzzle»**, **«Hide»**. Boshqa tugmalar o‘zgarmaydi.

- **Kim ko‘radi:** hisobi ≤ 7 kunlik, hozir yutqazgan yangi (mavjud ma’lumotlardan aniqlanadi). Sentabrda 3624 kishi/oy (0-kunning o‘zida), shundan 1157 — hammasini yutqazgan.
- **Smeta:** dizayn 2 (32 000) + frontend 4 (80 000) + backend 2 (48 000) + analitik 3 (48 000) + moderator 4 (24 000) = **232 000 ₽, 15 kun**; ishlab chiqish 6 kun ≤ 20; muddat ≈ 3 hafta ≤ 6; server ≤ 1812 ₽/oy (3624 × 0.5).
- **Asosiy metrika:** `back_w1` hammasini yutqazgan yangilar orasida — **hozir 34.4%** (n = 940). **Ограничитель:** barcha yangilarning `back_w1` si — **hozir 58.0%** (n = 3299).
- **Maqsad:** test − nazorat ≥ **+4 p.p.**, 8 hafta, bir vaqtdagi nazorat guruhi (A/B). Namuna: ≈1157 tadan guruhda farq xatosi ≈ 2.0 p.p. (arifmetikasi faylda).
- **Xato mezoni:** 8-haftada farq < +2 p.p. yoki ограничитель nazoratdan > 2 p.p. past → blokni o‘chiramiz (feature flag), H3 ga o‘tamiz.
- **Tamoyillar:** neytral matn, «Hide» bir klik, bildirishnoma yo‘q, qo‘shimcha ma’lumot yo‘q, reyting/juftlashtirishga tegilmaydi.
- **Karkas:** `h1_after_game_eng.html` shablonidan nusxa; «Keyin» ga yangi blok (`new` sinfi, 1–4 belgilar) va 5-belgi (o‘zgarmagan tugmalar). Headless Chrome bilan ochib ko‘rildi, tashqi havola yo‘q.

### 3.6. `problem_decomposition.md` — H4 ni 3 qismga ajratish

H4 tanlandi (ma’lumotlar bilan to‘liq tekshirib bo‘lmaydi). Qismlar:
- **A. Boshlang‘ich nomuvofiqlik** — birinchi 1–5 partiyadagi raqiblar kuchliroq; tekshirish: serverdagi reyting tarixi, «raqib − o‘yinchining 10-partiyadan keyingi reytingi ≥ 200» ulushi.
- **B. Davomli nomuvofiqlik** — teng raqibni uzoq topolmaydi; tekshirish: nechanchi partiyada 5-partiyalik yutuq ulushi ≥ 45% ga yetadi.
- **C. Reytingni tushunmaslik** — «1500? → 1318?» nima ekani noma’lum; tekshirish: kichik foydalanish sinovi (6–8 kishi, rozilik bilan).

Yakun: avval B (+A) — mavjud ma’lumotdan, yangi yig‘ish shart emas. Natijaga qarab 3 xil harakat yozilgan.

### 3.7. Bonus — `prototype/` + `ex07.md`

`index.html` — bitta fayl (CSS, JS, SVG taxta Scholar’s mate pozitsiyasi bilan), internetsiz ochiladi, «Training prototype, not Lichess» yozuvi bor, logotip nusxalanmagan, login/to‘lov shakllari yo‘q. `lichess.png` — `materials/screens/game_analysis_eng.png` nusxasi; `prototype.png` — headless Chrome skrinshoti.

`ex07.md` dagi «SI xatolari» — rostdan ham skrinshotlarda topib tuzatilganlar: (1) «Hide» kichik kulrang havola edi → bordered tugma; (2) tor ekranda blok juda pastda edi → `order` bilan taxtadan keyin; (3) tor ekranda yozuv menyuni yopardi → `flex-wrap`/`static`. (Dastlab «gorizontal toshib ketish» deb o‘ylagan edim, lekin bu headless Chrome ning minimal oyna kengligi artefakti ekani aniqlandi — shuning uchun faylga kiritilmagan.)

---

## 4. Tekshiruv natijalari (hozirgina bajarildi)

| Tekshiruv | Natija |
|---|---|
| `python3 src/db.py` | users 24907, activity 207640, act 207640, newcomers 20907, cohorts 90, rice 5 — kutilganiga mos |
| 1-iyul uchun DAU | **1109** (README kutgan qiymat) |
| `run_sql.py` ex01…ex05, har biri alohida | xato = 0, bo‘sh blok = 0 (ex01: 7 blok, ex02: 4, ex03: 7, ex04: 8, ex05: 3) |
| Zanjirli ishga tushirish `ex01 … ex05` (bitta bazada) | xato = 0 |
| `rice.csv` bazaga to‘liq o‘qildi | 5 qator, hamma son ustunlari to‘ldirilgan; RICE tartibi: H1 123, H3 88, H4 35, H2 25, H5 24 |
| `wireframe.html` va `prototype/index.html` | tashqi `http(s)://`, `<script src>`, `<link>` yo‘q; teglar yopilgan; brauzerda ko‘rildi |
| PNG fayllar | `lichess.png` 1919×937, `prototype.png` 1280×720 — haqiqiy PNG |
| `git status` | faqat kutilgan fayllar o‘zgargan/yangi; `.db` yoki `src/charts/` yo‘q |
| Qo‘lda tekshirilgan arifmetika | 60.2−25.7=34.5; 59.8−41.6=18.2; 34.5−24.1=10.4; 12675×1219/4003=3860; 3860−1864=1996; 232 000 va 676 000 ₽ yig‘indilari; 1157 uchun SE ≈ 2.0 p.p. |

**Eslatmalar (tekshiruvda ko‘rsatilmagan, lekin bilish kerak):**
- `ex02.md` 1-bo‘lim va `ex03.md` «Сигналы» bo‘limida `**Ответ:**` qatori yo‘q — shablonda ham yo‘q (jadval ko‘rinishidagi bo‘limlar), bu xato emas.
- Tekshiruvchi `src/chart.py` va `db.py` ni o‘zgartirmagan holda talab qiladi — ularga tegilmagan.
- Men o‘zim «to‘g‘ri/noto‘g‘ri» ni tekshiruvchi bilan solishtira olmayman: tekshiruv faqat texnik (ishlaydi, sonlar so‘rovlarga mos). Mazmun (masalan, impact/confidence tanlovi) — sizning himoyangizda baholanadi.

---

## 5. Taxminlar va cheklovlar (halol ro‘yxat)

1. **Impact chegaralari** (≥30 → 2, 15–30 → 1, 5–15 → 0.5) — mening qoidam, `rice_eng.md` aniq bermagan.
2. **H4 impact = 2** va **H2 impact = 0.5** — ma’lumot yo‘q, taxmin.
3. **H2/H4 qamrovi** — baho (1157 = «hammasini yutqazganlar»).
4. **Mehnatga eksperiment va moderator kiritilgan** hamma gipoteza uchun bir xil — adolatli taqqoslash uchun; ularsiz narxlar past bo‘lardi.
5. **+4 p.p. maqsadi** — haqiqiy ta’sir taxminiga (yutqazganlarning ~yarmi blokdan foydalanadi) asoslangan taxmin; 3-topshiriqdagi +10.9 p.p. o‘z-o‘zidan tanlanishni o‘z ichiga oladi.
6. **Aloqa ≠ sabab:** H1, H3, H5 — kuzatuv ma’lumotlari; shuning uchun «boshqa izoh bor» hukmi va A/B eksperiment rejasi.
7. **Sentabr 28 kunlik** — retention va qamrov biroz past baholangan.
8. **19-avgust sababi** noma’lum (nosozlik, log yo‘qotish va h.k. — taxmin).
9. Jonli Lichess saytiga kirmadim; yo‘l skrinshotlar va tavsif bo‘yicha.
10. Prototip faqat 500–560 px va 1280 px kenglikda ko‘rilgan.

---

## 6. Himoyaga tayyorgarlik

**Hikoya (3 daqiqa):** «Avgust yangilarining 14.7% i sentabrda qaytdi (iyulniki 30.5%), rekord MAU ularni yashiradi → H1: yutqazganlar 25.7% qaytadi, yutganlar 60.2% (har davrda saqlanadi) → partiyadan keyin yutqazganga 1 kliklik «xatoni ko‘r / masala yech» bloki, 232 000 ₽ → o‘lchov: hammasini yutqazgan yangilarning `back_w1` si 34.4% → test−nazorat ≥ +4 p.p. 8 haftada → xato: < +2 p.p. yoki ограничитель −2 p.p. dan ko‘p».

**Eng ehtimolli savollar:**
- *«Ushbu sonning manbasi?»* — har bir son yonidagi so‘rovni ko‘rsating (`run_sql.py src/exNN.md "<sarlavha>"`).
- *`rice.csv` da bitta bahoni o‘zgartirsa?* — H1 ning impact i 2 → 1 bo‘lsa, RICE 62 va H3 (88) oldinga chiqadi; H3 ishonchi 70 ga ko‘tarilsa teng bo‘ladi.
- *H1 sababmi?* — yo‘q, aloqa; shuning uchun A/B va xato mezoni.
- *Nega sentabr?* — avgust oqimlar bilan shishgan, iyul eski.
- *Byudjet yarmiga qisqarsa* (`acceptance_eng.md`, savol 0) — eksperiment (frontend 1 + backend 2 + analitik 3 = 116 000 ₽) olib tashlanadi, blok o‘zi (dizayn 2 + frontend 3 = 92 000 ₽) va moderator (24 000 ₽) qoladi — jami 116 000 ₽, ya’ni 232 000 ₽ ning yarmi; o‘lchov A/B siz qoladi (oldin–keyin taqqoslash); metrika maqsadini qayta ko‘rib chiqamiz.
- *Seriya + push* (savol 2) — bosim va so‘ralmagan bildirishnoma; bizning blok odamga so‘ralganda yordam beradi, qaytishga majburlamaydi.
- *Tajribali o‘yinchilarga xalaqit beradimi* (savol 4) — blok ularga ko‘rinmaydi (hisob > 7 kun).
- *Hamma tillarda bir kunda* (savol 6) — faqat 4 ta qisqa yozuv, tarjima 1–2 hafta.

---

## 7. Keyingi qadamlar (sizdan)

1. Barcha `ex0N.md` ni o‘qib chiqing, har bir sonni `run_sql.py` bilan qayta ko‘ring.
2. **Commit tartibi:** avval `src/rice.csv` + `src/ex04.md` → xabari `rice`; keyin `src/ex05.md`, `src/wireframe.html` va qolganlari. (`ex01–ex03` oldin ham commit qilinishi mumkin.)
3. `develop` tarmog‘iga o‘ting (README: barcha ish `develop` da) va GitLab’ga yuboring.
4. `WORK_REPORT_UZB.md` ni commit qilmang.
5. «D8T2_MCPcore» uchun jamoani Platformada yig‘ishni unutmang (README oxirida).
