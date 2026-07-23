# یادداشت انتشار SENTINEL 8.3.8-rc1

## اصلاح خطای شروع Railway بدون Redis

- نبود `REDIS_URL` دیگر سرویس تک‌Replica را هنگام Startup متوقف نمی‌کند.
- Rate Limit در تک‌Replica از حافظه محدود و دارای پاک‌سازی استفاده می‌کند.
- Replay Guard داده `initData` در تک‌Replica از محافظ محلی زمان‌دار استفاده می‌کند.
- Idempotency عملیات Mini App همچنان در تراکنش دیتابیس ثبت می‌شود.
- Connection Limitهای SSE در تک‌Replica مسیر محلی محدود دارند.
- در بیش از یک Replica، Redis همچنان اجباری است تا وضعیت میان Replicaها مشترک بماند.

## تنظیم Railway بدون Redis

```env
SENTINEL_REPLICA_COUNT=1
REDIS_URL=
REQUIRE_REDIS_FOR_PRODUCTION=false
ALLOW_LOCAL_RATE_LIMIT=true
```

این اصلاح هیچ‌یک از قابلیت‌های ربات، Mini App، حاکمیت عملیات یا کنترل ادمین را حذف نمی‌کند.
