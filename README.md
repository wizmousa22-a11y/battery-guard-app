# حارس البطارية الذكي — مشروع Android (Capacitor)

هذا المشروع يغلّف تطبيق **حارس البطارية الذكي** داخل تطبيق أندرويد جاهز للبناء كملف `.apk` أو `.aab` لرفعه إلى **Google Play Store**.

## خطوات بناء التطبيق (في جهازك عبر Android Studio)

1. تثبيت الحزم:
   ```bash
   npm install
   ```
2. إضافة منصة أندرويد:
   ```bash
   npx cap add android
   ```
3. مزامنة ملفات الويب مع مشروع أندرويد:
   ```bash
   npx cap sync android
   ```
4. فتح المشروع في **Android Studio**:
   ```bash
   npx cap open android
   ```
5. من داخل Android Studio:
   - لاختبار ملف `.apk`: اختر **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
   - لملف المتجر `.aab`: اختر **Build → Generate Signed Bundle / APK → Android App Bundle**، وأنشئ مفتاح توقيع (`keystore`) واحفظه في مكان آمن.

## ملاحظة حول `appId`
يمكنك تعديل `appId` في [capacitor.config.json](capacitor.config.json) قبل تنفيذ `npx cap add android` (مثلاً إلى اسم نطاقك الخاص).
