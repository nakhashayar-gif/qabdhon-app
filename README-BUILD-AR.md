# قابضون — مشروع أندرويد APK جاهز للبناء

- **معرّف الحزمة (Package ID):** `com.qabidun.messenger`
- **الإصدار:** `1.2.0` (12)
- **مسار صفحة الويب المدمجة:** `app/src/main/assets/www/index.html`

## الطريقة الأولى: بناء APK تلقائياً عبر GitHub (بدون تثبيت Android Studio)

1. أنشئ مستودعاً جديداً على GitHub.
2. ارفع جميع ملفات هذا المجلد (بما فيها مجلد `.github/workflows/build-apk.yml`).
3. انتقل إلى تبويب **Actions** ثم اختر **Build Android APK** واضغط **Run workflow**.
4. خلال دقيقتين ستجد ملف `app-debug.apk` جاهزاً للتحميل في قسم **Artifacts** بالأسفل.

## الطريقة الثانية: البناء محلياً عبر Android Studio

1. افتح هذا المجلد داخل **Android Studio**.
2. انتظر انتهاء Gradle Sync.
3. من القائمة العلوية اختر **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. لتوقيع نسخة المتجر، اختر **Build > Generate Signed Bundle / APK**.
