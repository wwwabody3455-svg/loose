# 🏗️ أعمدة البيت — نظام إدارة الزبائن

> جميع أخشابك تحت سقف واحد

## 🚀 البدء السريع

### الوضع التجريبي (بدون Firebase)
1. افتح `index.html` مباشرة في المتصفح
2. سجّل حساباً جديداً — أول حساب يُصبح **مشرفاً** تلقائياً
3. ابدأ بإضافة الزبائن فوراً (البيانات تُحفظ محلياً)

### مع Firebase (للبيانات الحية على جميع الأجهزة)

#### خطوة 1: إنشاء مشروع Firebase
1. اذهب إلى [console.firebase.google.com](https://console.firebase.google.com)
2. أنشئ مشروعاً جديداً
3. فعّل **Authentication** → Email/Password
4. فعّل **Firestore Database** → ابدأ في وضع الاختبار
5. فعّل **Storage**
6. من Project Settings احصل على بيانات `firebaseConfig`

#### خطوة 2: إضافة Firebase للموقع
1. افتح الموقع → تسجيل الدخول → الإعدادات → Firebase
2. أدخل بيانات `firebaseConfig` (apiKey, authDomain, projectId...)
3. اضغط **حفظ وتطبيق**
4. ستظهر رسالة "🟢 متصل"

#### خطوة 3: قواعد Firestore (للأمان)
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth.uid == userId || 
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
    match /clients/{clientId} {
      allow read: if request.auth != null && 
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.status == 'approved';
      allow write: if request.auth != null && 
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role in ['admin','assistant'];
    }
  }
}
```

## 📱 الميزات

| الميزة | الوصف |
|--------|-------|
| 👥 إدارة الزبائن | إضافة، تعديل، حذف مع تفاصيل كاملة |
| 🔍 بحث متقدم | بحث فوري بالاسم، الهاتف، الموقع، الكلمات المفتاحية |
| 🗺️ خرائط جوجل | عرض موقع كل زبون على الخريطة |
| 👤 أدوار المستخدمين | مشرف، مساعد مشرف، مستخدم عادي |
| ✅ نظام الموافقة | المشرف يوافق على كل تسجيل جديد |
| 🌙 داكن/فاتح | تبديل المظهر مع حفظ التفضيل |
| 🎨 تخصيص كامل | ألوان، خطوط، شعار الشركة |
| 🔥 Firebase | مزامنة فورية على جميع الأجهزة |
| 📱 متجاوب | يعمل على الموبايل والكمبيوتر |

## 👑 صلاحيات المستخدمين

- **المشرف الرئيسي**: كل الصلاحيات + الإعدادات + إدارة المستخدمين
- **مساعد المشرف**: إضافة وتعديل الزبائن فقط  
- **مستخدم**: عرض وبحث فقط

## 🌐 الرفع على الإنترنت

### Netlify (مجاني)
1. اذهب إلى [netlify.com](https://netlify.com)
2. اسحب مجلد الملفات وأفلته
3. الموقع يعمل فوراً بدومين مجاني

### GitHub Pages (مجاني)
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main
```
ثم فعّل GitHub Pages من Settings → Pages

## 📁 الملفات

```
├── index.html      ← الموقع الكامل (ملف واحد)
├── manifest.json   ← إعدادات PWA
├── sw.js           ← Service Worker
└── README.md       ← هذا الملف
```

## ⌨️ اختصارات لوحة المفاتيح

- `Ctrl + K` — فتح البحث السريع
- `Escape` — إغلاق النوافذ المنبثقة

---
**أعمدة البيت** © 2024 — جميع الحقوق محفوظة
