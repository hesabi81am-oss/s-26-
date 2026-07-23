# اصلاح نهایی Healthcheck نسخه SENTINEL 8.3.5 در Railway

## علت خطا

Railway برای فعال‌کردن Deployment مسیر `/readyz` را فراخوانی می‌کرد. این مسیر
عمداً فقط زمانی پاسخ ۲۰۰ می‌دهد که Heartbeat، Telegram، دیتابیس، Redis،
Migration، Job Queue و Receipt Storage همگی آماده باشند. در نتیجه اختلال یا
تأخیر یکی از این وابستگی‌ها باعث می‌شد Railway پس از حدود پنج دقیقه Deployment
را با `Network > Healthcheck failure` رد کند؛ حتی وقتی Build، Container و HTTP
Server سالم بودند.

## اصلاح

- Healthcheck استقرار Railway از `/readyz` به `/healthz` تغییر کرد.
- Docker Healthcheck نیز خود HTTP Server محلی را روی پورت واقعی برنامه کنترل
  می‌کند.
- `/readyz` حذف یا ضعیف نشده و همچنان برای تشخیص آمادگی کامل وابستگی‌ها پاسخ
  ۲۰۰ یا ۵۰۳ می‌دهد.
- حالت `runtime` در اسکریپت Healthcheck برای کنترل Heartbeat و PID باقی مانده
  است.
- هیچ قابلیت، Handler، ماژول، Mini App، پنل ادمین یا داده‌ای حذف نشده است.

## تنظیم Railway

- Health Check Path: `/healthz`
- Health Check Timeout: `300`
- Target Port: `8080`
- Start Command: خالی
- Replica: `1`
