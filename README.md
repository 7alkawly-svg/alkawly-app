# تطبيق الأندرويد للنظام المحاسبي والمخزني الشامل ERP
**شركة توفيق علي الكولي وأولاده للصناعة والتجارة**

## محتويات الحزمة
- `www/index.html`: واجهة النظام المحاسبي والمخزني مهيأة للعمل كتطبيق أندرويد.
- `capacitor.config.json`: إعدادات تطبيق الأندرويد (`com.alkoli.erp` - الاسم: **الكولي ERP**).
- `package.json`: حزم Capacitor المطلوبة للبناء.
- `resources/icon.png`: أيقونة التطبيق الرسمية بالهوية الذهبية والكحلية.
- `.github/workflows/build-apk.yml`: ملف البناء التلقائي لاستخراج ملف **APK** سحابياً مجاناً.

## خطوات استخراج ملف APK عبر GitHub (بدون الحاجة لتثبيت Android Studio)
1. أنشئ مستودعاً جديداً (Repository) على حسابك في **GitHub** (مثلاً باسم `alkoli-erp-app`).
2. ارفع جميع الملفات والمجلدات الموجودة داخل هذه الحزمة (بما فيها المجلد المخفي `.github`) إلى المستودع.
3. انتقل إلى تبويب **Actions** في المستودع، ثم اختر **Build Alkoli ERP Android APK** واضغط **Run workflow** (أو سيعمل تلقائياً فور رفع الملفات).
4. بعد اكتمال البناء (حوالي دقيقتين)، انزل إلى قسم **Artifacts** في أسفل صفحة التشغيل وحمّل ملف **`Alkoli-ERP-Android-APK.zip`** الذي يحتوي على **`app-debug.apk`**.
5. انقل ملف `app-debug.apk` إلى هاتف الأندرويد وثبّته مباشرة.

## البناء المحلي عبر Android Studio (اختياري)
```bash
npm install
npx cap add android
npx cap copy android
npx cap open android
```
ثم من Android Studio اختر: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
