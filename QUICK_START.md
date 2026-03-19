# دليل سريع للتثبيت والنشر

## 🚀 البدء السريع

### 1. تحميل المشروع
```bash
# تثبيت المكتبات
bun install

# إعداد قاعدة البيانات
bun run db:push

# تشغيل التطبيق
bun run dev
```

### 2. الوصول للتطبيق
افتح المتصفح على المنفذ 3000

### 3. حسابات الاختبار
| الدور | اسم المستخدم | كلمة المرور |
|-------|-------------|-------------|
| المدير العام | admin | Admin@123 |

---

## 📱 نشر كتطبيق موبايل

### PWA (الأسهل)
التطبيق جاهز كـ PWA - يمكن تثبيته من المتصفح!

### Capacitor (للمتاجر)
```bash
# تثبيت Capacitor
bun add @capacitor/core @capacitor/cli
bun add @capacitor/android @capacitor/ios

# تهيئة
npx cap init "حراساتكم" "com.hurasatkum.attendance"

# بناء وإضافة المنصات
bun run build:static
npx cap add android
npx cap add ios

# فتح في Android Studio / Xcode
npx cap open android
npx cap open ios
```

---

## 📋 متطلبات النشر على المتاجر

### Google Play ($25 مرة واحدة)
- حساب Google
- ملف AAB موقع

### Apple App Store ($99/سنة)
- حساب Apple Developer
- جهاز Mac + Xcode

---

## 📞 للمساعدة
- راجع ملف DEPLOYMENT_GUIDE.md للتفاصيل الكاملة
- راجع ملف README.md للتعليمات التفصيلية

© 2024 مؤسسة حراساتكم للحراسات الأمنية
