# یادداشت انتشار SENTINEL 8.3.5 RC1

این نسخه هیچ قابلیت، ماژول، فایل Mini App، Asset، پنل ادمین یا مسیر اجرایی نسخه 8.3.4 را حذف نمی‌کند.

اصلاح اصلی، بازنویسی کامل زنجیره Build مخصوص Railway است:

- حذف وابستگی Docker Build به استخراج `sentinel_runtime.zip`
- کپی مستقیم تمام سورس Runtime و تشخیص فوری فایل مفقود
- حذف Quality Gate سنگین از Deploy عادی Railway
- نگهداری Quality Gate کامل در `Dockerfile.quality` و GitHub Actions
- کاهش Build Context با `.dockerignore` ایمن و Allow-list
- استفاده از `python:3.12-slim-bookworm` به‌جای Patch Tag شکننده
- نصب فقط Binary Wheelها با Retry و Timeout بیشتر
- Retry برای خطاهای موقت مخزن Debian
- حفظ اجرای Non-root با `gosu`
- حفظ Migration پیش از Deploy، Health Check و Mini App

فایل fallback داخلی همچنان برای تحویل کامل و بازیابی فایل‌های ناقص در بسته نهایی نگهداری می‌شود، اما در Build عادی Railway دانلود یا Extract نمی‌شود.
