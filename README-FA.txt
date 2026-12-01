پروژه Cordova بازی بازمانده جنگل با اتصال تبلیغ ویدیویی جایزه‌دار تپسل

ساختار:
- www/index.html: بازی و اتصال تبلیغ تپسل
- config.xml: شناسه برنامه و تنظیمات Cordova
- package.json: وابستگی‌های Cordova و افزونه تپسل

نکات مهم:
1) شناسه برنامه فعلاً com.htmltoapk.app نگه داشته شده تا با ثبت پنل تپسل مطابق باشد.
2) Zone ID تبلیغ ویدیویی جایزه‌دار در کد قرار داده شده است.
3) جایزه جان اضافه فقط زمانی داده می‌شود که callback تپسل هر دو مقدار completed و rewarded را true برگرداند.
4) کلید برنامه تپسل داخل کد سمت کلاینت قرار می‌گیرد؛ آن را عمومی منتشر نکنید.
5) این پروژه هنوز APK ساخته‌شده نیست. برای ساخت، باید با Cordova و Android SDK کامپایل شود. نسخه افزونه رسمی مستندشده 3.0.45 است و سازگاری آن با محیط ساخت/نسخه اندروید باید هنگام build آزمایش شود.

ساخت در محیط دارای Node.js و Android SDK:
  npm install
  npx cordova platform add android
  npx cordova build android

مستندات رسمی افزونه:
https://github.com/tapsellorg/TapsellSDK-CordovaPlugin
