# phone_scanner

تطبيق Flutter يمسح أرقام الهاتف بالكاميرا (تعرّف ضوئي OCR على الجهاز عبر Google ML Kit، يعمل دون إنترنت) ويعرض إجراءات فورية: واتساب، تيليجرام، اتصال، حفظ في جهات الاتصال، أو نسخ الرقم.

A Flutter app that scans phone numbers with the camera (on-device OCR via Google ML Kit, works offline) and offers instant actions: WhatsApp, Telegram, call, save contact, or copy the number.

## إعداد مشروع "ماسح أرقام الهاتف"

## 1) خطوات الإنشاء
```bash
flutter create phone_number_scanner
cd phone_number_scanner
```
- استبدل ملف `pubspec.yaml` بالملف المرفق.
- استبدل محتوى `lib/main.dart` بالملف المرفق (main.dart).
- نفّذ:
```bash
flutter pub get
```

الحد الأدنى المطلوب: **Flutter 3.19+ / Dart 3.0+**.

---

## 2) إعداد أندرويد (Android)

### أ) `android/app/build.gradle`
```gradle
android {
    defaultConfig {
        minSdkVersion 21   // مطلوب لـ google_mlkit_text_recognition و camera
        targetSdkVersion 34
    }
}
```

### ب) `android/app/src/main/AndroidManifest.xml`
أضف الصلاحيات التالية **قبل** الوسم `<application>`:
```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.READ_CONTACTS" />
<uses-permission android:name="android.permission.WRITE_CONTACTS" />

<uses-feature android:name="android.hardware.camera" android:required="true" />
<uses-feature android:name="android.hardware.camera.autofocus" android:required="false" />

<!-- مطلوب على أندرويد 11+ (API 30+) حتى يستطيع التطبيق فتح واتساب/تيليجرام/الاتصال/جهات الاتصال -->
<queries>
    <intent>
        <action android:name="android.intent.action.VIEW" />
        <data android:scheme="tel" />
    </intent>
    <intent>
        <action android:name="android.intent.action.VIEW" />
        <data android:scheme="whatsapp" />
    </intent>
    <intent>
        <action android:name="android.intent.action.VIEW" />
        <data android:scheme="tg" />
    </intent>
    <intent>
        <action android:name="android.intent.action.INSERT" />
        <data android:mimeType="vnd.android.cursor.dir/contact" />
    </intent>
</queries>
```

> **ملاحظة:** استخدام `tel:` عبر `url_launcher` يفتح شاشة الاتصال (Dialer) مباشرة دون الحاجة لصلاحية `CALL_PHONE` (لأنه ACTION_DIAL وليس ACTION_CALL)، وهذا يطابق طلبك بإطلاق الطلاب الأصلي للاتصال.

---

## 3) إعداد iOS

### أ) `ios/Podfile`
تأكد من أن الحد الأدنى للإصدار 13 فأعلى:
```ruby
platform :ios, '13.0'
```

### ب) `ios/Runner/Info.plist`
أضف المفاتيح التالية:
```xml
<key>NSCameraUsageDescription</key>
<string>يحتاج التطبيق إلى الكاميرا لمسح أرقام الهاتف من الصور مباشرة.</string>

<key>NSContactsUsageDescription</key>
<string>يحتاج التطبيق إلى إذن جهات الاتصال لحفظ الأرقام الممسوحة ضوئيًا.</string>

<key>LSApplicationQueriesSchemes</key>
<array>
    <string>whatsapp</string>
    <string>tg</string>
    <string>tel</string>
</array>
```

ثم نفّذ:
```bash
cd ios
pod install
cd ..
```

---

## 4) التشغيل
```bash
flutter run
```

## 5) ملاحظات مهمة حول عمل التطبيق دون اتصال بالإنترنت
- التعرف الضوئي على النص (OCR) يتم بالكامل عبر **Google ML Kit on-device** (لا يوجد أي استدعاء شبكة).
- أول مرة يتم فيها استخدام `google_mlkit_text_recognition` على جهاز أندرويد، النظام قد يقوم تلقائيًا (عبر Google Play Services) بتنزيل نموذج التعرف على النص محليًا مرة واحدة فقط؛ بعدها يعمل التطبيق **بدون إنترنت نهائيًا**. لضمان تحميل النموذج مسبقًا يمكنك تشغيل التطبيق مرة واحدة وأنت متصل بالإنترنت.
- جميع الإجراءات (واتساب، تيليجرام، الاتصال، حفظ جهة الاتصال، النسخ) تعتمد على `Deep Links`/`Intents` نظامية محلية، ولا تستخدم أي API سحابي.

## 6) بنية الميزات المطابقة للطلب
| الميزة | التنفيذ |
|---|---|
| مسح مباشر بالكاميرا | `camera` + `startImageStream` |
| OCR غير متصل | `google_mlkit_text_recognition` |
| تنظيف الرقم | `_extractPhoneNumber` / `_cleanNumber` في `main.dart` |
| تجميد المعاينة عند الاكتشاف | إيقاف `startImageStream` عند اكتشاف رقم |
| قائمة الإجراءات (Bottom Sheet) | `PhoneActionSheet` |
| واتساب | `whatsapp://send?phone=<الرقم>` |
| اتصال مباشر | `tel:<الرقم>` |
| تيليجرام | `tg://resolve?phone=<الرقم>` |
| حفظ في جهات الاتصال | `FlutterContacts.openExternalInsert` |
| نسخ للحافظة | `Clipboard.setData` + `SnackBar` |
