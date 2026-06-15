# 🏥 MediRDV — منصة حجز المواعيد الطبية

منصة ويب متكاملة لحجز المواعيد الطبية، مبنية بـ Node.js + Express + MySQL في الخلفية و React + Vite في الواجهة.

---

## 📋 المحتويات

- [المتطلبات](#المتطلبات)
- [تثبيت المشروع محلياً](#تثبيت-المشروع-محلياً)
- [إعداد قاعدة البيانات](#إعداد-قاعدة-البيانات)
- [إعداد الإيميل (Gmail)](#إعداد-الإيميل)
- [تشغيل المشروع](#تشغيل-المشروع)
- [إضافة الأطباء (Seed)](#إضافة-الأطباء)
- [رفع المشروع مجاناً على الإنترنت](#رفع-المشروع-مجاناً)

---

## المتطلبات

قبل البدء، تأكد أن عندك مثبتاً على جهازك:

| الأداة | الإصدار المطلوب | رابط التحميل |
|--------|----------------|--------------|
| Node.js | 18+ | https://nodejs.org |
| MySQL أو MariaDB | 8+ / 10.4+ | https://dev.mysql.com/downloads/ |
| Git | أي إصدار | https://git-scm.com |

---

## تثبيت المشروع محلياً

### الخطوة 1 — تحميل المشروع

```bash
git clone https://github.com/YOUR_USERNAME/medirdv.git
cd medirdv
```

أو ببساطة إذا عندك المجلد مباشرة، انتقل إليه:

```bash
cd C:\Users\LENOVO\Desktop\memo\MediRDV
```

---

### الخطوة 2 — تثبيت حزم الخلفية (Backend)

```bash
npm install
```

---

### الخطوة 3 — تثبيت حزم الواجهة (Frontend)

```bash
cd frontend
npm install
cd ..
```

---

## إعداد قاعدة البيانات

### الخطوة 1 — إنشاء قاعدة البيانات في MySQL

افتح MySQL (أو phpMyAdmin) وشغّل:

```sql
CREATE DATABASE medirdv_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### الخطوة 2 — استيراد الجداول الأصلية

إذا عندك ملف SQL أصلي للمشروع (schema.sql)، شغّله:

```bash
mysql -u root -p medirdv_db < schema.sql
```

> **ملاحظة:** إذا لم يكن عندك schema.sql، ارجع لمن أعطاك المشروع أو تواصل معنا.

### الخطوة 3 — تطبيق التحديثات

```bash
mysql -u root -p medirdv_db < database_update.sql
```

هذا الملف يضيف الأعمدة الجديدة (email_verified، جداول التوكن...).

---

## إعداد ملف البيئة (.env)

### الخطوة 1 — نسخ ملف المثال

```bash
# Windows
copy .env.example .env

# Mac/Linux
cp .env.example .env
```

### الخطوة 2 — تعديل الملف

افتح ملف `.env` وعدّل القيم:

```env
# ─── Server ───────────────────────────────────────────────
PORT=3000
NODE_ENV=development

# ─── Database ─────────────────────────────────────────────
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=كلمة_سر_MySQL
DB_NAME=medirdv_db

# ─── JWT ──────────────────────────────────────────────────
# مفتاح سري قوي — شغّل هذا الأمر لتوليده:
# node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
JWT_SECRET=ضع_هنا_مفتاح_سري_طويل

# ─── App URL ──────────────────────────────────────────────
APP_URL=http://localhost:3000

# ─── CORS ─────────────────────────────────────────────────
CORS_ORIGIN=http://localhost:5173

# ─── SMTP (Email) ─────────────────────────────────────────
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=بريدك@gmail.com
SMTP_PASS=كلمة_سر_التطبيق_من_جوجل
SMTP_FROM="MediRDV" <بريدك@gmail.com>
```

---

## إعداد الإيميل

> الإيميل **يعمل بالكامل** في المشروع — يرسل 4 أنواع من الرسائل:
> - ✅ تفعيل الحساب بعد التسجيل
> - 🔑 إعادة تعيين كلمة المرور
> - 📅 تأكيد الموعد
> - ❌ إلغاء الموعد

### إعداد Gmail App Password (مطلوب!)

Gmail لا يقبل كلمة سرك المباشرة في التطبيقات. اتبع هذه الخطوات:

1. **افتح حسابك على Google:** https://myaccount.google.com
2. **Security** ← **2-Step Verification** ← فعّلها إذا لم تكن مفعّلة
3. ارجع إلى **Security** ← ابحث عن **App passwords**
4. اختر **Mail** و **Windows Computer**
5. اضغط **Generate**
6. انسخ الكلمة المؤلفة من 16 حرف وضعها في:

```env
SMTP_PASS=abcd efgh ijkl mnop
# (المسافات لا تهم، اكتبها كما هي)
```

---

## تشغيل المشروع

### تشغيل الخلفية (Backend)

```bash
# في مجلد MediRDV الرئيسي
npm run dev
```

ستظهر رسالة:
```
🚀 Server running on http://localhost:3000
✅ Database connected
```

### تشغيل الواجهة (Frontend)

افتح **terminal جديد** في نفس المجلد:

```bash
cd frontend
npm run dev
```

ستظهر رسالة:
```
  VITE v6.x.x  ready in 500 ms
  ➜  Local:   http://localhost:5173/
```

### افتح المتصفح

```
http://localhost:5173
```

---

## إضافة الأطباء

المشروع يحتوي على ملف seed يضيف **30 طبيباً حقيقياً من ولاية الأغواط**:

```bash
# في المجلد الرئيسي
node seed_doctors.js
```

ستظهر:
```
✅ Connected to database
🔑 Password hashed
  ✅ Inserted: Dr. نزيهة القشعي — nzih.lqchy@medirdv.dz
  ✅ Inserted: Dr. Omar Reffis — omar.reffis@medirdv.dz
  ...
📊 Done — 30 inserted, 0 skipped
🔐 Default password: Medecin2026!
```

كل الأطباء يمكنهم تسجيل الدخول بـ:
- **البريد:** مثلاً `omar.reffis@medirdv.dz`
- **كلمة السر:** `Medecin2026!`

---

## هيكل المشروع

```
MediRDV/
├── src/
│   ├── config/         # قاعدة البيانات والإيميل
│   ├── models/         # طبقة البيانات (SQL)
│   ├── services/       # منطق الأعمال
│   ├── controllers/    # معالجة الطلبات
│   ├── routes/v1/      # مسارات API
│   ├── middleware/     # Auth, Rate Limit, Error
│   └── app.js
├── frontend/
│   ├── src/
│   │   ├── api/        # Axios — طلبات للخادم
│   │   ├── components/ # مكونات قابلة للإعادة
│   │   ├── context/    # AuthContext
│   │   └── pages/      # الصفحات
│   └── package.json
├── database_update.sql
├── seed_doctors.js
├── .env.example
└── package.json
```

---

## API — ملخص المسارات

| المسار | الطريقة | الوصف |
|--------|---------|-------|
| `/api/v1/auth/register` | POST | تسجيل مستخدم جديد |
| `/api/v1/auth/login` | POST | تسجيل الدخول |
| `/api/v1/auth/verify-email/:token` | GET | تفعيل الحساب |
| `/api/v1/auth/forgot-password` | POST | طلب إعادة كلمة السر |
| `/api/v1/doctors` | GET | قائمة الأطباء |
| `/api/v1/doctors/:id` | GET | ملف طبيب + مواعيد |
| `/api/v1/doctors/me/dashboard` | GET | لوحة تحكم الطبيب |
| `/api/v1/appointments` | POST | حجز موعد |
| `/api/v1/appointments/:id/confirm` | PUT | تأكيد الموعد |
| `/api/v1/appointments/:id/cancel` | PUT | إلغاء الموعد |
| `/api/v1/notifications` | GET | إشعارات المستخدم |

---

## رفع المشروع مجاناً

### الخيار الأسهل: Railway (مجاني — بدون بطاقة)

Railway يستضيف الخلفية + قاعدة البيانات MySQL في مكان واحد.

#### الخطوة 1 — ارفع الكود على GitHub

```bash
git init
git add .
git commit -m "Initial commit — MediRDV"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/medirdv.git
git push -u origin main
```

#### الخطوة 2 — أنشئ مشروعاً على Railway

1. اذهب إلى: **https://railway.app**
2. سجّل بحساب GitHub
3. اضغط **New Project** → **Deploy from GitHub repo**
4. اختر المشروع

#### الخطوة 3 — أضف قاعدة بيانات MySQL

1. في المشروع اضغط **+ Add Service** → **Database** → **MySQL**
2. انسخ بيانات الاتصال من **Variables** تاع MySQL

#### الخطوة 4 — أضف المتغيرات

في **Variables** تاع الخادم أضف:
```
DB_HOST=...      (من Railway MySQL)
DB_PORT=...
DB_USER=...
DB_PASSWORD=...
DB_NAME=...
JWT_SECRET=...   (مفتاح قوي)
APP_URL=https://اسم-مشروعك.railway.app
NODE_ENV=production
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=بريدك@gmail.com
SMTP_PASS=كلمة_سر_التطبيق
```

#### الخطوة 5 — رفع الواجهة على Vercel (مجاني)

1. اذهب إلى: **https://vercel.com**
2. سجّل بـ GitHub
3. **New Project** → اختر المستودع
4. عدّل الإعدادات:
   - **Root Directory:** `frontend`
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
5. في **Environment Variables** أضف:
   ```
   VITE_API_URL=https://اسم-مشروعك.railway.app
   ```
6. اضغط **Deploy**

بعد النشر ستحصل على رابط مثل:
```
https://medirdv.vercel.app
```

---

### خيار بديل: Render (مجاني)

- **الخلفية:** https://render.com → New Web Service → اختر المستودع
- **قاعدة البيانات:** https://render.com → New PostgreSQL (أو استخدم PlanetScale للـ MySQL)
- **الواجهة:** https://vercel.com أو https://netlify.com

---

## ملاحظة مهمة بعد النشر

عند النشر، عدّل ملف `frontend/vite.config.js` لإزالة الـ proxy وتحديد الـ API URL:

```js
// vite.config.js — للإنتاج
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  // الـ proxy يعمل فقط في التطوير المحلي
})
```

وفي كل ملفات الـ API، تأكد أن `client.js` يقرأ URL الإنتاج:

```js
// src/api/client.js
const client = axios.create({
  baseURL: import.meta.env.VITE_API_URL
    ? `${import.meta.env.VITE_API_URL}/api/v1`
    : '/api/v1'
});
```

---

## التقنيات المستخدمة

**الخلفية:**
- Node.js + Express 5
- MySQL2 (connection pooling)
- JWT للمصادقة
- Bcrypt لتشفير كلمات السر
- Nodemailer للبريد الإلكتروني
- Helmet + Rate Limiter للأمان
- express-validator للتحقق من البيانات

**الواجهة:**
- React 18
- Vite 6
- React Router v6
- Axios
- CSS Design System مخصص

---

## المطوّر

**MediRDV** — منصة حجز المواعيد الطبية للجزائر  
بُني من الصفر — يونيو 2026
