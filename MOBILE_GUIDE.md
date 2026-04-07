# Teacher_texno - Mobil Qurilmalar Uchun O'rnatish va Foydalanish

## 📱 Android Qurilmada O'rnatish

### Variant 1: Chrome Orqali (Tafsiya Etilgan)
1. **Chrome tiladirilmasini oching**
2. **Saytga kiring**: `open index.html` yoki web serverdan oching
3. **Tag tugmachasini bosing** (⋮) - yuqori o'ng burchakda
4. **"Qurilmaga o'rnatish"** yoki **"Install app"** ni tanlang
5. **"O'rnatish"** tugmachasini bosing
6. Ilova avtomat ravishda o'rnatiladi va ekran asosiga ilova belgisi qo'shiladi

### Variant 2: Firefox Orqalipython -m http.server 8000
1. **Firefox tiladirilmasini oching**
2. **Saytga kiring**
3. **Menyuni oching** (⋮ - o'ng tomondan)
4. **"Ilova"** va **"Bosh ekranga qo'shish"** ni tanlang
5. Tasdiqlab mamlakatlang

## 🍎 iPhone/iPad Uchun O'rnatish (iOS)

### Variant 1: Safari Orqali (Tafsiya Etilgan)
1. **Safari tiladirilmasini oching**
2. **Saytga kiring**
3. **Ulushi tugmachasini bosing** (kotak strelka ⬆️) - pastki o'ng burchakda
4. **"Bosh ekranga qo'shish"** ni tanlang
5. **Nomi**: "Teacher_texno" (avtomat to'ldiriladi)
6. **"Qo'shish"** tugmachasini bosing

Ilova iPhone yoki iPad'ning bosh ekraniga qo'shiladi va o'zining app sifatida ishlaydi.

## ✨ Asosiy Xususiyatlar

### ✅ Offline Ishlash
- Ilova internet ulanmasdan ham ishlaydi
- Barcha ma'lumotlar lokal saqlashda saqlanadi
- Internet qaytganda avtomatik sinxronizatsiya

### 🚀 Vaqtli O'rnatish
- Qurilmada daimiy ishlab turadi
- Chrome/Safari-ni ochishning kerak yo'q
- Bosh ekrandagi belgisini bosib ochiladi

### 💾 Ma'lumot Xavfsizligi
- Hamma ma'lumot qurilmangizda saqlanadi
- Serverga yuborilmaydi
- Parollar shifrlangan shaklda saqlanaadi

## 🔧 Texnik Tafsilotlar

### PWA (Progressive Web App) Qo'llab-quvvatlash
- **Manifest.json**: Ilova metama'lumotlari
- **Service Worker**: Offline va kesh qo'llab-quvvatlash
- **Meta Tags**: Apple iOS va Android uchun optimizatsiya

### Mobil Optimizatsiyalar
- ✅ Responsive dizayn - hamma ekran o'lchamiga moslashadi
- ✅ Touch-friendly UI - katta tugmalar va spacious layout
- ✅ Notch va Safe Area qo'llab-quvvatlash
- ✅ Mobil uchun optimallashtirilgan shakl
- ✅ Vertical va horizontal rejimlar qo'llab-quvvatlashi

## 📊 Foydalanuvchi Panellari (Screens)

### O'quvchi Paneli
```
📊 Statistika Kartochkalari
  ├─ 🪙 Tangalar (Coins)
  ├─ 🏆 Daraja (Level)
  ├─ 🔥 Streyk (Streak)
  └─ 🎖️ Nishon (Badge)

🏆 TOP 10 Reyting
  ├─ Haftalik (Weekly)
  ├─ Umumiy (Overall)
  └─ Oylik (Monthly)

📜 Aktivlik Tarixi
📈 Haftalik Dinamika Chart

🎁 Referral Kod
```

### O'qituvchi / Admin Paneli
```
📊 Statistika
  ├─ Jami o'quvchilar
  ├─ Jami berilgan tangalar
  ├─ Faol o'quvchilar (7 kun)
  └─ Jami referral

💰 Tanga Berish Tizimi
  ├─ 📖 Davomat
  ├─ 📚 Uy vazifasi
  ├─ 🎤 Faollik
  ├─ 👥 Referral
  └─ 🎁 Qo'lda ixtiyoriy

👥 O'quvchilar Ro'yxati
👤 Yangi O'quvchi Qo'shish
🎁 Oylik TOP Sovg'a
```

## 🔐 Parollar

### Default Parollar (O'rnatganda)
- **O'qituvchi Paroli**: `teacher123`
- **O'quvchilar**: Avtomatik yaratiladi (Ism + raqam)

### Parolni O'zgartirish
- O'quvchi: "Parol o'zgartirish" tugmachasini bosing
- O'qituvchi: "Parol o'zgartirish" tugmachasini bosing (mavjud parol kerak)

## 🌐 Web Serverda Joylashtirish

Agar onlayn foydalanish istasangiz:

```bash
# Barcha fayllarni serverga yuklang:
- index.html
- manifest.json
- service-worker.js

# Muhim: .htaccess faylini yarating (Apache uchun):
```

**.htaccess Fayli** (Apache serverlari uchun):
```apacheconf
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>

<FilesMatch "\.html$">
  <IfModule mod_headers.c>
    Header set Cache-Control "no-cache, no-store, must-revalidate"
  </IfModule>
</FilesMatch>

<FilesMatch "\.json$">
  Header set Content-Type "application/json"
</FilesMatch>

<FilesMatch "\.js$">
  Header set Content-Type "text/javascript"
</FilesMatch>
```

## 🐛 Muammolarni Bartaraf Etish

### Ilova o'rnatilmayotganida
1. Cache-ni o'chirib tashlang: Settings → Apps → [Talinadrilma] → Storage → Clear Cache
2. Service Workerni qayta yuklang: DevTools → Application → Service Workers → Unregister

### Offline ishlashida muammolar
1. Service Worker qayta qaydlang
2. Browser cache-ni o'chirib tashlang
3. Ilovani qayta o'tkazing (close va reopen)

### Data synxronizatsiyasida muammolar
1. Browser DevTools-ni oching (F12)
2. Application tab → Local Storage → Tekshiring ma'lumot borligini
3. Console-da xatolar borligini tekshiring

## 📞 Qo'llab-Quvvatlash

**Teacher_texno** ilovasi haqida:/
- Muallif: Valiyev Omadbek
- Dars: Texnik Bilim
- Lingua: Uzbek

---

**Nihoya**: Bu ilovani odamlarni o'qitish uchun ishlating! 🎓
