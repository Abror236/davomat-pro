# DavomatPro — talabalar davomati boshqarish tizimi

**DavomatPro** — talabalar, fanlar, darslar va davomat statistikasini yuritish uchun mo'ljallangan bir faylli web ilova. Ilova server, ma'lumotlar bazasi yoki tashqi kutubxonalarni talab qilmaydi: barcha ma'lumotlar brauzerning `localStorage` xotirasida saqlanadi va JSON fayl orqali zaxiralanadi.

[![Demo](https://img.shields.io/badge/demo-online-0e9f9a?style=flat-square)](https://abror236.github.io/davomat-pro/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-tayyor-0d1c32?style=flat-square)](https://github.com/Abror236/davomat-pro/deployments)
[![CI](https://img.shields.io/badge/CI-HTML%20tekshiruvi-2ea44f?style=flat-square)](https://github.com/Abror236/davomat-pro/actions)

**Demo:** https://abror236.github.io/davomat-pro/  
**Repozitoriy:** https://github.com/Abror236/davomat-pro

![DavomatPro boshqaruv paneli](assets/dashboard.png)

## Asosiy imkoniyatlar

- Talabalarni guruhlar bo'yicha yuritish: qidiruv, filtrlash, qo'shish, tahrirlash va o'chirish.
- Fanlar kartochkalari: fan kodi, o'qituvchi, kredit va davomat ko'rsatkichi.
- Dars jadvali: sana, vaqt, xona, dars turi va mavzu bo'yicha boshqaruv.
- Davomatni bir bosishda belgilash: **Keldi**, **Kechikdi**, **Sababli**, **Kelmadi**.
- Boshqaruv paneli: KPI ko'rsatkichlari, 7/14/30 kunlik dinamika, holatlar taqsimoti, fanlar kesimi.
- E'tibor talab qiladigan talabalar ro'yxati (davomat 82% dan past).
- Hisobotlar: talabalar va fanlar kesimida davomat, CSV eksport va chop etish.
- Ma'lumotlarni JSON formatida zaxiralash va tiklsh.
- Kunduzgi/tungi rejim, avtomatik mavzu va mobil qurilmalarga moslashuv.
- Demo ma'lumotlarni bir tugma bilan qayta yuklash.

## Texnologiyalar

| Qatlam | Texnologiya |
|---|---|
| Belgilash | HTML5, semantik teglar |
| Ko'rinish | CSS3: Grid, Flexbox, custom properties, media queries |
| Mantiq | JavaScript ES6+, DOM API, Intl, FileReader |
| Grafikalar | SVG (dinamik diagrammalar) |
| Saqlash | `localStorage` (versiyalangan JSON holat) |
| Hosting | GitHub Pages |
| CI | GitHub Actions |

## Tez ishga tushirish

```bash
git clone https://github.com/Abror236/davomat-pro.git
cd davomat-pro
python3 -m http.server 8080
```

Brauzerde `http://localhost:8080` manzilini oching. Ilovani to'g'ridan-to'g'ri `index.html` fayli orqali ham ochish mumkin.

---

## Texnik topshiriq

### 1. Umumiy ma'lumotlar

| Parametr | Qiymat |
|---|---|
| Loyiha nomi | DavomatPro — talabalar davomati boshqarish tizimi |
| Buyurtmachi | Urganch davlat universiteti, Kompyuter injiniring fakulteti |
| Ijrochi | Xabibullayev Abrorjon Azim o'g'li, masofaviy 236-guruh |
| Rahbar | Xusainov Shixnazar |
| Loyiha turi | O'quv-amaliy web loyiha |
| Amalga oshirish davri | 2026-yil noyabr — dekabr |
| Yetkazib berish shakli | Bir faylli `index.html` + GitHub repozitoriyasi + demo |

### 2. Tizimning maqsadi va vazifalari

Tizimning maqsadi — o'qituvchi va administrator uchun talabalar davomatini yuritish, darslarni rejalashtirish va statistik tahlil qilish jarayonini soddalashtirish. Tizim quyidagi vazifalarni hal qiladi:

1. Talabalar kontingenti va guruhlar haqidagi ma'lumotlarni yuritish.
2. Fanlar, o'qituvchilar va o'quv yuklamasini ro'yxatga olish.
3. Dars jadvalini shakllantirish va dars mavzularini saqlash.
4. Har bir dars uchun davomatni belgilash va izohlash.
5. Talaba, fan va guruh kesimida statistik hisobotlarni shakllantirish.
6. Ma'lumotlarni CSV/JSON formatida eksport qilish va zaxiralash.
7. Interfeysni kompyuter va mobil qurilmalarda bir xil qulaylik bilan ishlatish.

### 3. Funksional talablar

| ID | Talab | Ustuvorlik | Qabul mezoni |
|---|---|---|---|
| FR-01 | Talabalar ro'yxatini ko'rish, qidirish va filtrlash | Yuqori | Ism, ID, telefon yoki guruh bo'yicha natija 1 soniyada ko'rinadi |
| FR-02 | Talaba qo'shish, tahrirlash, o'chirish | Yuqori | Barcha maydonlar validatsiyadan o'tadi; ID takrorlanmaydi |
| FR-03 | Fanlar kartochkalarini yuritish | Yuqori | Fan kodi unikal; o'qituvchi va kredit saqlanadi |
| FR-04 | Dars jadvalini yuritish | Yuqori | Sana, vaqt, guruh, fan va mavzu majburiy |
| FR-05 | Bir guruhda bir vaqtda ikki dars bo'lmasligi | O'rta | Bir xil sana, vaqt va guruh uchun dars qo'shilmaydi |
| FR-06 | Davomatni to'rt holatda belgilash | Yuqori | Keldi, Kechikdi, Sababli, Kelmadi holatlari saqlanadi |
| FR-07 | «Barchasi keldi» tezkor amali | O'rta | Guruhdagi barcha talabalar uchun yozuv yaratiladi |
| FR-08 | Davomat foizini hisoblash | Yuqori | Keldi + Kechikdi / jami yozuvlar × 100 |
| FR-09 | Boshqaruv paneli KPI va diagrammalari | Yuqori | Ko'rsatkichlar real vaqtda yangilanadi |
| FR-10 | Hisobot va CSV eksport | Yuqori | Filtrlangan natija UTF-8 CSV sifatida yuklanadi |
| FR-11 | JSON zaxira va tiklash | O'rta | Fayl formati tekshiriladi; xato foydalanuvchiga ko'rsatiladi |
| FR-12 | Demo ma'lumotlar va tungi rejim | Past | Bir tugma bilan holat tiklanadi; tanlov saqlanadi |

### 4. Nofunksional talablar

| ID | Talab | Mezon |
|---|---|---|
| NFR-01 | Bir faylli arxitektura | Barcha HTML, CSS va JS `index.html` ichida; tashqi CDN yo'q |
| NFR-02 | Ishlash tezligi | 500+ davomat yozuvi bilan sahifa 2 soniyada yuklanadi |
| NFR-03 | Moslashuvchanlik | 360 px dan 1920 px gacha gorizontal scroll bo'lmaydi |
| NFR-04 | Ma'lumot yaxlitligi | O'chirishda bog'liq yozuvlar kaskad o'chiriladi |
| NFR-05 | Xavfsizlik | Foydalanuvchi kiritmalari HTML-escape qilinadi; tashqi so'rov yo'q |
| NFR-06 | Oflayn ish | Internet uzilganda ham barcha funksiyalar ishlaydi |
| NFR-07 | Brauzer qo'llab-quvvatlashi | Chrome, Edge, Firefox, Safari ning oxirgi versiyalari |
| NFR-08 | Kod sifati | CI HTML tekshiruvi; konsolda xatolik yo'q; izchil nomlash |

### 5. Ma'lumotlar modeli

| Entity | Asosiy maydonlar | Bog'lanish |
|---|---|---|
| `students` | id, firstName, lastName, groupId, studentNo, phone, email | groupId → groups |
| `groups` | id, name, code, program, course | 1:N students, lessons |
| `subjects` | id, code, name, teacher, credits, color | 1:N lessons |
| `lessons` | id, subjectId, groupId, date, time, room, type, topic | N:1 subject, group; 1:N attendance |
| `attendance` | id, lessonId, studentId, status, note, markedAt | N:1 lesson, student |
| `meta` | institution, faculty, semester, period | — |
| `settings` | theme, sidebarOpen, motion | — |

Hisoblash qoidalari:

- **Davomat darajasi** = (`present` + `late`) / jami yozuvlar × 100.
- **Dars davomati** = belgilangan yozuvlar / guruh talabalari soni.
- **Xavf guruhi** = kamida 3 yozuvga ega va davomati 82% dan past talabalar.
- **Semestr ko'rsatkichi** = barcha davomat yozuvlari bo'yicha o'rtacha.

### 6. Interfeys va navigatsiya

| Bo'lim | Vazifasi |
|---|---|
| Boshqaruv paneli | KPI, dinamika, holatlar, fanlar kesimi, so'nggi darslar, xavf guruhi |
| Davomat | Dars tanlash, ro'yxatni belgilash, tezkor statistika |
| Talabalar | Kontingent, qidiruv, filtr, profil va CRUD |
| Fanlar | O'quv rejasi kartochkalari |
| Darslar | Jadval, mavzu, davomat holati va CRUD |
| Hisobotlar | Talaba/fan kesimi, davr filtri, CSV, chop etish |
| Sozlamalar | Muassasa, mavzu, zaxira, demo ma'lumotlar, loyiha ma'lumoti |

### 7. Asosiy ish stsenariysi

1. Administrator tizimga kiradi va boshqaruv panelida bugungi darslarni ko'radi.
2. «Davomat» bo'limida darsni tanlaydi.
3. Talabalar ro'yxatida holatlarni belgilaydi yoki «Barchasi keldi» tugmasini bosadi.
4. Tizim davomat foizini avtomatik hisoblaydi va diagrammalarni yangilaydi.
5. Administrator «Hisobotlar» bo'limida guruh va davrni tanlab, CSV faylni yuklab oladi.
6. Semestr oxirida JSON zaxira nusxasi yaratiladi.

### 8. Qabul qilish mezonlari

- Ilova GitHub Pages'da ochiladi va tashqi resurslarsiz ishlaydi.
- 24 ta demo talaba, 4 ta fan, 34 ta dars va 384 ta davomat yozuvi bilan ishlaydi.
- Barcha CRUD amallari sahifani yangilamasdan bajariladi.
- Sahifa yangilanganda ma'lumotlar `localStorage`dan tiklanadi.
- Mobil ko'rinishda 390 px kenglikda gorizontal scroll bo'lmaydi.
- CSV fayl Excel'da to'g'ri ochiladi (UTF-8 BOM).
- GitHub Actions CI har bir push va pull request'da muvaffaqiyatli o'tadi.

### 9. Cheklovlar va farazlar

- Ma'lumotlar faqat bitta brauzerda saqlanadi; server sinxronizatsiyasi yo'q.
- Autentifikatsiya talab qilinmaydi (o'quv demo loyihasi).
- Fayl bir fayl bo'lgani uchun kod hajmi 200 KB dan oshmaydi.
- PDF/Word hisobot eksporti talab qilinmaydi; CSV va chop etish yetarli.
- Tizim offline rejimda ishlaydi, internet faqat dastlabki yuklash uchun kerak.

### 10. Topshiriladigan natijalar

1. `index.html` — to'liq ishlaydigan bir faylli ilova.
2. GitHub repozitoriyasi va GitHub Pages demo.
3. Ushbu texnik topshiriq va sprint rejasi.
4. 7 ta laboratoriya ishi hujjati.
5. CI workflow va test natijalari.

---

## Sprint 1 rejasi

**Sprint maqsadi:** davomat yadrosini ishga tushirish — talabalar, fanlar, darslar va davomatni yuritish hamda asosiy statistikani ko'rsatish.

**Sprint davri:** 2026-yil 16-noyabr — 29-noyabr (10 ish kuni).  
**Jamoa sig'imi:** 40 story point. **Rejalashtirilgan:** 37 story point.

| # | User story | SP | Ustuvorlik | Holat |
|---|---|---|---|---|
| 1 | Administrator talabalarni qo'shishi, tahrirlashi va o'chirishi mumkin | 5 | Yuqori | Bajarildi |
| 2 | Administrator fanlarni o'quv rejasiga qo'shishi mumkin | 3 | Yuqori | Bajarildi |
| 3 | Administrator dars jadvalini shakllantirishi mumkin | 5 | Yuqori | Bajarildi |
| 4 | O'qituvchi dars uchun davomatni belgilashi mumkin | 8 | Yuqori | Bajarildi |
| 5 | Tizim davomat foizini avtomatik hisoblaydi | 5 | Yuqori | Bajarildi |
| 6 | Administrator davomat hisobotini CSV yuklab oladi | 5 | O'rta | Bajarildi |
| 7 | Foydalanuvchi talabalarni qidirish va filtrlash imkoniga ega | 3 | O'rta | Bajarildi |
| 8 | Interfeys mobil qurilmalarda qulay ishlaydi | 3 | O'rta | Bajarildi |
| | **Jami** | **37** | | **34 SP yakunlandi** |

Sprint yakunida 34 story point yopildi, 3 story point (mobil interfeys sozlamalari) Sprint 2 ga o'tkazildi. Batafsil backlog GitHub Issues va milestone'lar orqali yuritiladi.

## Git va CI

- Asosiy tarmoq: `main`.
- Xususiyat tarmoqlari: `feature/<nom>`, hujjatlar uchun `docs/<nom>`, CI uchun `ci/<nom>`.
- Har bir o'zgarish Pull Request orqali `main` ga qo'shiladi.
- Commit xabarlari Conventional Commits uslubida: `feat:`, `fix:`, `docs:`, `ci:`.
- CI: `.github/workflows/ci.yml` — HTML sintaksisi, yagona fayl talabi va tashqi resurslar yo'qligini tekshiradi.


## Laboratoriya hujjatlari

Har bir hujjat Times New Roman 14 shriftida, 1,5 oraliqda, chapdan 2 sm va o'ngdan 3 sm hoshiya bilan tayyorlangan. Hujjatlarda nazariy qism, amaliy qadamlar, kod namunalari, screenshotlar va GitHub havolalari mavjud.

| № | Laboratoriya mavzusi | Hujjat |
|---|---|---|
| 1 | Loyiha xartiyasini tuzish. GitHub repozitoriyasini yaratish va sozlash | [01-loyiha-xartiyasi-va-github.docx](hujjatlar/01-loyiha-xartiyasi-va-github.docx) |
| 2 | User story yozish va baholash. Planning Poker bilan story point belgilash | [02-user-story-planning-poker.docx](hujjatlar/02-user-story-planning-poker.docx) |
| 3 | Jira'da sprint va backlog sozlash. Git branch va Pull Request amaliyoti | [03-jira-sprint-va-git-pr.docx](hujjatlar/03-jira-sprint-va-git-pr.docx) |
| 4 | Gantt diagrammasini qurish. Risk registrini tuzish | [04-gantt-va-risk-registri.docx](hujjatlar/04-gantt-va-risk-registri.docx) |
| 5 | GitHub'da Code Review. GitHub Actions bilan CI pipeline yaratish | [05-code-review-va-ci.docx](hujjatlar/05-code-review-va-ci.docx) |
| 6 | Sprint retrospektiv o'tkazish. Burndown chart tahlili | [06-sprint-retrospektiva-burndown.docx](hujjatlar/06-sprint-retrospektiva-burndown.docx) |
| 7 | COCOMO bilan loyiha hajmini baholash. MLOps rejasini tuzish. Yakuniy loyiha himoyasi | [07-cocomo-mlops-himoya.docx](hujjatlar/07-cocomo-mlops-himoya.docx) |

## Qo'shimcha ko'rinishlar

| Davomat sahifasi | Mobil ko'rinish |
|---|---|
| ![Davomat](assets/attendance.png) | ![Mobil](assets/mobile.png) |

## Muallif

**Xabibullayev Abrorjon Azim o'g'li**  
Urganch davlat universiteti, Kompyuter injiniring fakulteti, KIDT yo'nalishi, masofaviy 236-guruh.

Rahbar: **Xusainov Shixnazar**.
