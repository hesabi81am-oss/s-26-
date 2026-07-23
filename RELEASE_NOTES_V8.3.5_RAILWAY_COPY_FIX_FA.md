# اصلاح Build Context نسخه SENTINEL 8.3.5 برای Railway

این بازبسته‌بندی هیچ قابلیت، ماژول، Handler، فایل Mini App، Asset، سرویس،
Repository یا مسیر مدیریتی نسخه 8.3.5 را حذف نمی‌کند.

## اصلاح انجام‌شده

- دستورهای شکننده و جداگانه مانند `COPY modules ./modules` حذف شدند.
- کل Build Context با یک دستور `COPY . .` وارد Image می‌شود.
- `.dockerignore` از Allow-list ریشه‌ای به Deny-list امن تبدیل شد تا پوشه‌های
  قابلیت فعلی و پوشه‌های جدید به‌طور ناخواسته از Build Context حذف نشوند.
- فایل `sentinel_runtime.zip` به‌عنوان Fallback امضاشده در Build Context باقی
  می‌ماند و فقط فایل‌های واقعاً مفقود را بازیابی می‌کند.
- پس از اعتبارسنجی و Build Check، Runtime ZIP از Image نهایی حذف می‌شود تا حجم
  اجرای Container افزایش غیرضروری نداشته باشد.
- تست Regression اضافه شد تا تمام مبدأهای محلی `COPY` در هر دو Dockerfile
  موجود باشند و خطای مشابه دوباره وارد نسخه انتشار نشود.

## تنظیم Railway

- Builder: `Dockerfile`
- Dockerfile Path: `Dockerfile`
- Build Command: خالی
- Start Command: خالی
- Target Port: `8080`
- Health Check Path: `/healthz`
- Replica: `1`
