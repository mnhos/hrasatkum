# نظام الحضور والانصراف - مؤسسة حراساتكم للحراسات الأمنية
## Hurasatkum Security Guards Attendance System

نظام متكامل لإدارة الحضور والانصراف مع البصمة وإدارة المواقع والجداول الأسبوعية.

---

## 📱 المميزات الرئيسية

- ✅ تسجيل الحضور والانصراف بالبصمة (Fingerprint)
- ✅ تحديد الموقع الجغرافي (Geofencing)
- ✅ إدارة الجداول الأسبوعية
- ✅ نظام طلبات الإجازات
- ✅ تقارير وإحصائيات شاملة
- ✅ أدوار متعددة (موظف، رئيس قسم، مدير مشروع، مدير موارد بشرية، قسم HR، قسم IT، المدير العام)
- ✅ أمان متقدم (تشفير كلمات المرور، JWT، قفل الحساب)

---

## 🛠️ متطلبات التشغيل

### متطلبات الخادم (Server)
- Node.js 18 أو أحدث
- npm أو bun
- قاعدة بيانات SQLite (مضمنة)

### متطلبات تطوير الموبايل
- **Android**: Android Studio, JDK 17+, Android SDK
- **iOS**: Xcode 15+, macOS, CocoaPods

---

## 📥 تحميل وتثبيت المشروع

### الطريقة الأولى: تحميل كملف ZIP

```bash
# 1. تحميل المشروع كملف مضغوط
# 2. فك الضغط في المجلد المطلوب
# 3. فتح terminal في المجلد
cd نظام-الحضور

# 4. تثبيت المكتبات
bun install
# أو
npm install

# 5. إعداد قاعدة البيانات
bun run db:push

# 6. تشغيل التطبيق
bun run dev
```

### الطريقة الثانية: من GitHub

```bash
# استنساخ المشروع
git clone https://github.com/your-repo/hurasatkum-attendance.git

# الدخول للمجلد
cd hurasatkum-attendance

# تثبيت المكتبات
bun install

# إعداد قاعدة البيانات
bun run db:push

# تشغيل التطبيق
bun run dev
```

---

## 🚀 تشغيل التطبيق

### في بيئة التطوير
```bash
bun run dev
# أو
npm run dev
```
ثم افتح المتصفح على: `http://localhost:3000`

### في بيئة الإنتاج
```bash
# بناء التطبيق
bun run build

# تشغيل التطبيق
bun run start
```

---

## 👤 حسابات المستخدمين الافتراضية

| الدور | اسم المستخدم | كلمة المرور |
|-------|--------------|-------------|
| المدير العام | admin | Admin@123 |
| مدير HR | hr_manager | HrManager@123 |
| قسم HR | hr_dept | HrDept@123 |
| قسم IT | it_dept | ItDept@123 |
| رئيس قسم | dept_head | DeptHead@123 |
| مدير مشروع | project_mgr | ProjectMgr@123 |
| موظف | employee | Employee@123 |

---

## 📱 نشر التطبيق على متجر Google Play و App Store

### الخيار الأول: PWA (تطبيق ويب تقدمي) - الأسهل والأسرع

PWA يتيح للمستخدمين تثبيت التطبيق من المتصفح مباشرة!

#### مميزات PWA:
- ✅ لا يحتاج موافقة المتجر
- ✅ يعمل على Android و iOS
- ✅ تحديثات فورية
- ✅ يعمل بدون اتصال

#### تثبيت PWA:
```bash
# PWA مُعد مسبقاً في المشروع
# بعد تشغيل التطبيق، يمكن للمستخدم:
# Android: الضغط على "إضافة إلى الشاشة الرئيسية"
# iOS: الضغط على "Share" ثم "Add to Home Screen"
```

---

### الخيار الثاني: Capacitor (تطبيق أصلي)

Capacitor يحول تطبيق الويب إلى تطبيق موبايل أصلي.

#### 1. تثبيت Capacitor
```bash
bun add @capacitor/core @capacitor/cli
bun add @capacitor/android @capacitor/ios

# تهيئة Capacitor
npx cap init "حراساتكم" "com.hurasatkum.attendance"
```

#### 2. بناء التطبيق
```bash
# بناء Next.js
bun run build

# إضافة المنصات
npx cap add android
npx cap add ios

# نسخ الملفات
npx cap sync
```

#### 3. فتح في Android Studio
```bash
npx cap open android
```

#### 4. فتح في Xcode (macOS فقط)
```bash
npx cap open ios
```

---

### نشر على Google Play Store

#### المتطلبات:
1. حساب مطور Google Play (25$ مرة واحدة)
2. تطبيق موقع بإسم حزمة فريد

#### الخطوات:
```bash
# 1. إنشاء ملف APK أو AAB موقّع
cd android
./gradlew bundleRelease

# 2. الملفات الناتجة في:
# android/app/build/outputs/bundle/release/app-release.aab
```

#### رفع على Google Play:
1. الدخول إلى [Google Play Console](https://play.google.com/console)
2. إنشاء تطبيق جديد
3. رفع ملف AAB
4. ملء معلومات التطبيق (الوصف، الصور، إلخ)
5. إرسال للمراجعة

---

### نشر على Apple App Store

#### المتطلبات:
1. حساب مطور Apple (99$ سنوياً)
2. جهاز macOS
3. Xcode

#### الخطوات:
```bash
# 1. فتح المشروع في Xcode
npx cap open ios

# 2. في Xcode:
# - تحديد Signing & Capabilities
# - اختيار فريق المطور
# - تعديل Bundle Identifier

# 3. بناء للأرشيف
# Product > Archive

# 4. رفع إلى App Store Connect
# Window > Organizer > Distribute App
```

#### رفع على App Store:
1. الدخول إلى [App Store Connect](https://appstoreconnect.apple.com)
2. إنشاء تطبيق جديد
3. ملء معلومات التطبيق
4. رفع البنية من Xcode
5. إرسال للمراجعة

---

## 📋 قائمة التحقق قبل النشر

### ✅ للتصميم
- [ ] شعار التطبيق (1024x1024 px)
- [ ] أيقونات التطبيق (مختلف الأحجام)
- [ ] لقطات شاشة (Phone, Tablet)
- [ ] صور ترويجية

### ✅ للمعلومات
- [ ] اسم التطبيق
- [ ] وصف مختصر (80 حرف)
- [ ] وصف كامل (4000 حرف)
- [ ] الكلمات المفتاحية
- [ ] رابط سياسة الخصوصية
- [ ] معلومات الاتصال

### ✅ للتقنية
- [ ] اختبار على أجهزة مختلفة
- [ ] التأكد من عمل البصمة
- [ ] التأكد من عمل الموقع الجغرافي
- [ ] اختبار الإشعارات

---

## 🔐 سياسة الخصوصية

يجب إنشاء صفحة سياسة الخصوصية قبل النشر على المتاجر:

```
سياسة الخصوصية - مؤسسة حراساتكم للحراسات الأمنية

نجمع البيانات التالية:
- معلومات الحضور والانصراف
- الموقع الجغرافي (لتسجيل الحضور)
- بيانات البصمة (للمصادقة)

لا نشارك بياناتك مع أطراف خارجية.
```

---

## 📞 الدعم الفني

للمساعدة أو الاستفسارات:
- البريد الإلكتروني: support@hurasatkum.com
- الهاتف: +966 XX XXX XXXX

---

## 📄 الترخيص

جميع الحقوق محفوظة © 2024 مؤسسة حراساتكم للحراسات الأمنية
