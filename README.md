# EchoMind — Hissiy salomatlik platformasi

> Gen Z uchun AI asosidagi hissiy salomatlik hamrohi. CBT, DBT va IFS terapiya yondashuvlaridan ilhomlangan mashqlar orqali hissiyotlarni tartibga solish va o'z-o'ziga g'amxo'rlikka yordam beradi.
>
> **Bitiruv (diplom) ishi loyihasi** · `echomindai.me`

---

## 1. Imkoniyatlar

- **Echo — AI hamroh:** mehribon, hukmsiz suhbat. Tuyg'ularni aks ettiradi, ochiq savollar beradi, mos mashq taklif qiladi va **inqiroz holatini aniqlaydi** (xavfli so'zlarni sezsa, darhol SOS yordamga yo'naltiradi).
- **Kayfiyat kuzatuvi:** kunlik check-in (5 daraja + his teglari + kuch darajasi + izoh) va vaqt bo'yicha tendensiya grafigi.
- **Terapiya mashqlari:**
  - 🫁 **Nafas olish** — animatsion Box (4-4-4-4) va Tinchlik (4-7-8) mashqlari
  - 🧠 **CBT — Fikr kundaligi** — salbiy avtomatik fikrni bosqichma-bosqich tekshirish va muvozanatli fikrga aylantirish (oldin/keyin kuch darajasi bilan)
  - 💎 **DBT ko'nikmalari** — STOP, sekin nafas, mushaklarni bo'shatish, radikal qabul, sezgilar bilan diqqat
  - 🪞 **IFS — Qismlar bilan ishlash** — ichki "qismlar" bilan mehrli muloqot
  - 🌿 **Yerga qaytish** — 5-4-3-2-1 sezgilar mashqi
  - ✨ **Minnatdorlik** kundaligi
- **Shaxsiy kundalik** — kayfiyat va so'rovnoma yo'naltiruvchilari bilan.
- **Profil va statistika** — kunlik seriya, suhbatlar, mashqlar soni, insaytlar.
- **SOS / Tezkor yordam** — favqulodda raqamlar, tinchlantiruvchi mashqlar, qo'llab-quvvatlovchi matn.
- **PWA** — telefonga **o'rnatiladi**, **oflayn ishlaydi**, native ilova kabi ko'rinadi.
- **Maxfiylik** — barcha ma'lumotlar faqat foydalanuvchi qurilmasida (`localStorage`) saqlanadi, hech qaerga yuborilmaydi.

## 2. Texnologiyalar (diplom uchun)

| Qatlam | Texnologiya |
|---|---|
| Frontend | Sof **HTML5 + CSS3 + JavaScript (ES6+)** — freymvorksiz, qaramliksiz |
| Arxitektura | Bir sahifali ilova (SPA), holatga asoslangan renderlash |
| AI mexanizmi | Qoidaga asoslangan empatik suhbat dvigateli (mavzu va inqiroz aniqlash) |
| Saqlash | `localStorage` (xavfsiz, fallback bilan) |
| PWA | Web App Manifest + Service Worker (oflayn keshlash) |
| Dizayn | "Cozy Nocturne / Aurora" — glassmorphism, gradientlar, mikro-animatsiyalar; Fraunces + Plus Jakarta Sans shriftlari |

> **Eslatma:** ilova qaramliksiz (no dependencies), shuning uchun u har qanday brauzerda, build qilmasdan ishlaydi — bu uni barqaror va xatosiz qiladi.

## 3. Fayllar tuzilishi

```
echomind/
├── index.html              # Butun ilova (HTML + CSS + JS bitta faylda)
├── manifest.json           # PWA manifesti (ilova nomi, ikonkalar, ranglar)
├── service-worker.js       # Oflayn rejim uchun keshlash
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── icon-maskable-512.png
│   ├── apple-touch-icon.png
│   └── favicon-32.png
└── README.md               # Ushbu qo'llanma
```

## 4. Mahalliy ishga tushirish

**Eng oddiy yo'l:** `index.html` faylni brauzerda oching — ilova darhol ishlaydi.

**To'liq PWA sinovi** (o'rnatish + oflayn) uchun lokal server kerak, chunki Service Worker `file://` da ishlamaydi:

```bash
# Python bilan (eng oddiy):
cd echomind
python3 -m http.server 8000
# keyin brauzerda oching: http://localhost:8000
```

Yoki VS Code'da **Live Server** kengaytmasini ishlatishingiz mumkin.

## 5. Internetga joylash (echomindai.me)

Bu statik fayllar — istalgan hostingga yuklash kifoya. **HTTPS shart** (PWA va o'rnatish uchun).

- **GitHub Pages** (bepul): repozitoriyga yuklang → Settings → Pages → manbani tanlang.
- **Netlify** / **Vercel** (bepul): papkani sudrab tashlang (drag & drop) yoki repozitoriyni ulang.
- **Oddiy hosting / cPanel:** fayllarni `public_html` ichiga yuklang.

> Joylangach, telefonda URL'ni oching → brauzer menyusidan **"Bosh ekranga qo'shish"** → ilova o'rnatiladi va native ilova kabi ochiladi. Diplom himoyasi uchun ko'pincha shuning o'zi yetarli.

## 6. APK (Android ilovasi) yaratish

Ilova allaqachon **o'rnatiladigan PWA** sifatida tayyor (manifest, service worker, ikonkalar mavjud). Uni `.apk` ga aylantirishning eng oson yo'li:

### A) PWABuilder (tavsiya etiladi — eng oson, Android Studio shart emas)

1. Avval loyihani internetga joylang (5-bo'lim), masalan `https://echomindai.me`.
2. **https://www.pwabuilder.com** saytiga kiring.
3. Sayt manzilingizni kiriting va **Start** bosing — PWABuilder ilovani tekshiradi (manifest/SW/ikonkalar ✓).
4. **Package For Stores → Android → Generate Package** ni bosing.
5. **Signing key:** yangisini avtomatik yaratdiring (yoki o'zingiznikini yuklang). ⚠️ Yaratilgan kalit faylini saqlab qo'ying.
6. Yuklab olinadigan paket ichida:
   - `*.apk` — to'g'ridan-to'g'ri o'rnatish/sinov uchun
   - `*.aab` — Google Play'ga joylash uchun
7. `.apk` ni Android telefonga o'tkazing va o'rnating ("Noma'lum manbalar"ga ruxsat bering).

### B) Bubblewrap CLI (Google'ning TWA vositasi)

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://echomindai.me/manifest.json
bubblewrap build      # apk va aab hosil qiladi
```

### C) Capacitor (host qilmasdan, oflayn APK — Android Studio kerak)

```bash
npm init -y && npm i @capacitor/core @capacitor/cli @capacitor/android
npx cap init EchoMind me.echomindai.app --web-dir=.
npx cap add android
npx cap copy
npx cap open android   # Android Studio ochiladi → Build > Build APK(s)
```

> **Maslahat:** diplom uchun **A variant (PWABuilder)** eng tez va xatosiz — bir necha daqiqada `.apk` olasiz.

## 7. Moslashtirish

- **Inqiroz raqamlari:** `index.html` ichidagi `SOS()` funksiyasida favqulodda raqamlar berilgan (`112`, `103`). ⚠️ **Mahalliy ishonch/psixologik yordam telefonining joriy raqamini tekshirib, qo'shing.**
- **Haqiqiy AI ulash:** hozir suhbat dvigateli qurilmaning o'zida ishlaydi (oflayn, ishonchli demo). Haqiqiy LLM (masalan Claude API) ulash uchun `sendChat()` ichidagi `Echo.reply(text)` o'rniga o'z backend so'rovingizni qo'ying (API kalitni hech qachon frontendda ochmang — backend orqali ishlating).
- **Ranglar/dizayn:** `:root` dagi CSS o'zgaruvchilarini (`--lav`, `--rose`, `--mint` ...) tahrirlang.
- **Til:** matnlar o'zbekcha. Ingliz tili kerak bo'lsa, qatorlarni almashtirishingiz mumkin.

## 8. Muhim xavfsizlik eslatmasi

EchoMind — **o'z-o'ziga g'amxo'rlik va ta'lim vositasi**. U professional psixoterapiya, tashxis yoki tibbiy yordam **o'rnini bosmaydi**. Inqiroz holatida foydalanuvchilar malakali mutaxassisga yoki favqulodda xizmatga (112) murojaat qilishlari kerak. Ilova ushbu cheklovni aniq ko'rsatadi va inqiroz holatida yordam resurslariga yo'naltiradi.

---

*EchoMind v1.0 — sof veb-texnologiyalarda qurilgan, qaramliksiz, oflayn-birinchi PWA.*
