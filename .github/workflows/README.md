# دستیار هوشمند — بسته به‌روزرسانی APK در GitHub Actions (v81)

این بسته به‌صورت مستقل تأیید و ساخته شده است و شامل:
- `index.html` (برگرفته از `index-v81.html` با پیش‌فرض `-1` روز برای قمری، حذف باکس راهنمای پایین تنظیمات، و دکمه نمایش همه برای تراکنش‌ها و قرض/بدهی)
- `icon-512.png` (آیکون ۵۱۲×۵۱۲ پیکسل)
- `.github/workflows/build-apk.yml` (ساخت خودکار APK و کپی آیکون در همه پوشه‌های `mipmap-*`)
- `README.md`

## نحوه جایگزینی در مخزن GitHub
1. از اپ فعلی روی گوشی یک بکاپ JSON بگیرید.
2. فایل ZIP را استخراج کنید و `index.html` و `icon-512.png` را در مخزن GitHub (تب `Code -> Add file -> Upload files`) جایگزین کنید.
3. در تب `Actions` روی **Build Android APK -> Run workflow** بزنید و پس از موفقیت، `app-debug.apk` را از `Artifacts` نصب کنید.
