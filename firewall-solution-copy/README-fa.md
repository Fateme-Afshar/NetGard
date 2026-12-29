# توضیح راهکار فایروال موجود در مخزن NetGard

این سند توضیح می‌دهد که مخزن `Fateme-Afshar/NetGard` (شاخه پایه `master`، کامیت `7879587`) برای محدودسازی دسترسی اپلیکیشن‌ها به اینترنت چه کاری انجام می‌دهد.

فایل‌های کپی‌شده در همین پوشه قرار دارند و **بدون هیچ تغییری** از مخزن برداشته شده‌اند. مسیر هر فایل، مسیر اصلی آن در مخزن را حفظ کرده است.

---

## ۱. معماری کلی

- فایروال روی Android با استفاده از `VpnService` پیاده‌سازی شده است (کلاس `ServiceSinkhole`). ترافیک شبکه از طریق یک interface مجازی (TUN) عبور داده می‌شود و تصمیم «مجاز / مسدود» برای هر بسته یا هر session گرفته می‌شود.
- بخش پردازش بسته‌ها در کد بومی C/JNI قرار دارد (`app/src/main/jni/netguard/`). این بخش برای هر بسته IP از Java می‌پرسد که آیا مجاز است یا نه.
- شناسایی اپلیکیشن مبدأ بسته با **UID** انجام می‌شود (با `getUidQ` در Android 10 به بالا، یا `get_uid` در نسخه‌های قدیمی‌تر).
- تمام قوانین در جدول `access` دیتابیس SQLite ذخیره می‌شوند (`DatabaseHelper.java`). کلید هر قانون ترکیب `uid`، `version` (IPv4/IPv6)، `protocol`، `daddr` (آدرس مقصد) و `dport` (پورت مقصد) است.

---

## ۲. محدودسازی بر اساس Wi-Fi و Mobile و Roaming (برای هر اپلیکیشن)

### منطق اصلی

تابع `getAllowedRules` در `ServiceSinkhole.java` (حدود خط ۱۸۸۰ تا ۱۹۵۸) وضعیت شبکه را می‌خواند و لیست اپلیکیشن‌های مجاز را می‌سازد:

| وضعیت شبکه | متغیر تصمیم‌گیری | فیلد قانون که استفاده می‌شود |
|---|---|---|
| Wi-Fi فعال است | `metered = false` (مگر اینکه گزینه `use_metered` فعال باشد) | `rule.wifi_blocked` |
| اینترنت موبایل (Mobile) | `metered = true` | `rule.other_blocked` |
| در حال roaming | `roaming = true` (در صورت نیاز با `eu_roaming` یا `national_roaming` کم‌تر می‌شود) | `rule.roaming` |

خط کلیدی شرط مجاز بودن:

```java
boolean blocked = (metered ? rule.other_blocked : rule.wifi_blocked);
...
if ((!blocked || (screen && last_interactive)) &&
        (!metered || !(rule.roaming && roaming)) &&
        (!lockdown || rule.lockdown))
    listAllowed.add(rule);
```

یعنی یک اپلیکیشن وقتی مجاز است که:
1. روی شبکه فعلی (Wi-Fi یا Mobile) مسدود نباشد، یا در حالت «روشن بودن صفحه» مجاز باشد؛
2. اگر شبکه metered است (موبایل)، و `rule.roaming` فعال باشد و دستگاه هم در roaming باشد، مسدود باشد؛
3. اگر حالت lockdown فعال است، فقط اپلیکیشن‌هایی که در lockdown مجازند باقی بمانند.

### نکته مهم درباره roaming

- قانون roaming به‌صورت جدا فقط وقتی اثر دارد که شبکه metered باشد (`!metered || ...`). یعنی روی Wi-Fi، تنظیم roaming اعمال نمی‌شود.
- هر اپلیکیشن سه تنظیم مستقل دارد: `wifi_blocked`، `other_blocked` و `roaming` (فایل‌های `Rule.java` و `AdapterRule.java`).
- بنابراین اگر فقط Wi-Fi یک اپلیکیشن مسدود شود و `other_blocked` آن مسدود نشود، آن اپلیکیشن در حالت موبایل (از جمله roaming) اجازه اتصال دارد. این همان رفتاری است که در مثال Chrome در صورت‌مسئله آمده است، اما باید این تنظیمات به‌صورت جداگانه در برنامه انجام شود.

### ذخیره و بارگذاری قوانین

- تنظیمات هر اپلیکیشن در `SharedPreferences` با نام‌های `wifi`، `other`، `roaming`، `screen_wifi`، `screen_other`، `lockdown` ذخیره می‌شوند (`Rule.java`، `AdapterRule.java`).
- مقدار پیش‌فرض کلی از تنظیمات `whitelist_roaming`، `whitelist_wifi` و غیره خوانده می‌شود.

### کد بومی

- در `ip.c` (حدود خط ۳۰۰ تا ۳۴۵)، برای هر بسته ابتدا UID تعیین می‌شود، سپس `is_address_allowed` (در `netguard.c`) صدا زده می‌شود. اگر نتیجه `NULL` باشد، بسته مسدود می‌شود.
- در `session.c` (حدود خط ۲۹۰ تا ۳۷۰) اتصال‌های موجود (ICMP، UDP و TCP) دوباره بررسی می‌شوند. اگر دیگر مجاز نباشند، session قطع می‌شود (با `write_rst` برای TCP).

---

## ۳. محدودسازی بر اساس آدرس IP

### داده‌ها

- قوانین IP در جدول `access` ذخیره می‌شوند و هر ردیف به **یک UID مشخص** وصل است (فیلد `uid`). در مخزن، هیچ قانون «برای همه اپلیکیشن‌ها» (مثلاً UID صفر یا مقدار خاص به‌معنی همه) دیده نمی‌شود.
- تابع `getAccessDns` (`DatabaseHelper.java`، حدود خط ۹۴۶) ردیف‌های `access` را با جدول `dns` JOIN می‌کند تا اگر آدرس مقصد یک نام دامنه باشد، IP متناظر آن هم پیدا شود.

### ساخت فیلتر در حافظه

تابع `prepareUidIPFilters` در `ServiceSinkhole.java` (حدود خط ۱۷۴۸ تا ۱۸۲۰):
- کلید `IPKey` را از `version`، `protocol`، `dport` و `uid` می‌سازد.
- برای هر آدرس عددی (IP)، یک `IPRule` با وضعیت `block` یا `allow` و زمان انقضا (`ttl`) ثبت می‌کند.
- اگر قانون منقضی شده باشد، نادیده گرفته می‌شود (`isExpired`).
- اگر `dname` برابر `null` باشد (یعنی بارگذاری کامل) و خرید `SKU_FILTER` انجام نشده باشد، تابع بدون ساختن فیلتر برمی‌گردد (`IAB.isPurchased`). به‌روزرسانی‌های مربوط به یک دامنه مشخص (`dname` غیر `null`) این شرط را ندارند.
- تنظیم `filter` باید روشن باشد تا `isAddressAllowed` این فیلترها را اعمال کند (بخش ۳، مرحله ۱).

### تصمیم‌گیری برای هر بسته

در `isAddressAllowed` (`ServiceSinkhole.java`، حدود خط ۲۰۵۰ تا ۲۱۱۰):
1. اگر فیلتر `filter` خاموش باشد، همه بسته‌ها مجاز هستند.
2. UDP بدون `filter_udp` مجاز است.
3. ترافیک سیستم (UID کمتر از ۲۰۰۰) و اپلیکیشن خود برنامه مجازند.
4. برای سایر اپلیکیشن‌ها، ابتدا `mapUidIPFilters` با کلید `(version, protocol, dport, uid)` و آدرس مقصد بررسی می‌شود. اگر قانون IP پیدا شد، همان تصمیم گرفته می‌شود.
5. اگر قانون IP نبود، وضعیت کلی همان UID (`mapUidAllowed`) استفاده می‌شود.
6. اگر مجاز باشد، بررسی `forward` و سپس `is_domain_blocked` (فهرست hosts) هم انجام می‌شود.

### نکته مهم درباره IP

- کلید فیلتر IP شامل `uid` است. بنابراین قانون IP **فقط برای همان اپلیکیشن** اعمال می‌شود، نه برای همه اپلیکیشن‌ها.
- اگر بخواهید یک IP (مثل `8.8.8.8`) برای **همه** اپلیکیشن‌ها مسدود شود، در این مخزن مکانیزم مستقیمی برای آن دیده نشد. باید همان قانون را برای تک‌تک UIDها ثبت کرد.
- بر اساس README مخزن، این قابلیت (Allow/block individual addresses per application) جزو امکانات PRO است.

---

## ۴. خلاصه پاسخ به سناریوهای مطرح‌شده

| سناریو | آیا این مخزن این رفتار را دارد؟ | توضیح |
|---|---|---|
| Chrome روی Wi-Fi مسدود باشد؛ دستگاه روی Wi-Fi؛ بقیه اپ‌ها آزاد | **بله** | `wifi_blocked` برای Chrome فعال می‌شود و سایر اپ‌ها آزاد می‌مانند. |
| Chrome روی Wi-Fi مسدود باشد؛ دستگاه روی roaming (موبایل) | **بله، با تنظیم جدا** | شرط `other_blocked` و `roaming` جدا بررسی می‌شود. اگر `other_blocked` برای Chrome فعال نباشد، Chrome در موبایل/roaming مجاز است. |
| IP `8.8.8.8` برای **همه** اپ‌ها مسدود شود | **خیر (مستقیم)** | قانون IP در مخزن برای هر UID جداست. برای مسدودسازی همگانی، باید برای تک‌تک اپ‌ها قانون ثبت شود. |
| IP `8.8.8.8` فقط برای Chrome مسدود باشد، Chrome روی Wi-Fi و موبایل مجاز باشد | **بله** | قانون IP برای UID کروم ثبت می‌شود و قبل از وضعیت کلی اعمال می‌شود. |

---

## ۵. فایل‌های کپی‌شده در این پوشه

| فایل | کاربرد |
|---|---|
| `app/src/main/java/eu/faircode/netguard/ServiceSinkhole.java` | تصمیم‌گیری Wi-Fi/موبایل/roaming (`getAllowedRules`)، فیلتر IP (`prepareUidIPFilters`، `isAddressAllowed`)، کلاس‌های `IPKey` و `IPRule` |
| `app/src/main/java/eu/faircode/netguard/Rule.java` | ساخت قوانین هر اپلیکیشن و خواندن `wifi`، `other`، `roaming`، `lockdown` |
| `app/src/main/java/eu/faircode/netguard/Util.java` | `isWifiActive`، `isMeteredNetwork`، `isRoaming` |
| `app/src/main/java/eu/faircode/netguard/DatabaseHelper.java` | جدول `access`، `updateAccess`، `getAccessDns` |
| `app/src/main/java/eu/faircode/netguard/Allowed.java` | ساختار نتیجه (آدرس و پورت هدایت) |
| `app/src/main/java/eu/faircode/netguard/Packet.java` | ساختار بسته برای بررسی در Java |
| `app/src/main/java/eu/faircode/netguard/AdapterRule.java` | رابط کاربری تنظیم Wi-Fi/موبایل/roaming و ذخیره آن‌ها |
| `app/src/main/res/layout/rule.xml` | لایه نمایش کنترل‌های هر اپلیکیشن |
| `app/src/main/jni/netguard/netguard.c` | `is_address_allowed` (فراخوانی Java برای تصمیم IP) |
| `app/src/main/jni/netguard/netguard.h` | تعریف ساختارها و توابع کد بومی |
| `app/src/main/jni/netguard/ip.c` | پردازش بسته IP و تصمیم مجاز/مسدود |
| `app/src/main/jni/netguard/session.c` | قطع session های فعال وقتی قانون تغییر کند |

---

## ۶. محدودیت‌های این بررسی

- این سند فقط بر اساس کد موجود در مخزن نوشته شده است. کد جدیدی اضافه یا تغییر داده نشده است.
- مخزن فقط یک کامیت (`initial commit`) دارد و تاریخچه‌ای برای دیدن تغییرات خاص وجود ندارد.
- README مخزن، این پروژه را NetGuard معرفی می‌کند. ساخت کامل فیلتر IP در `prepareUidIPFilters` به خرید `SKU_FILTER` وابسته است (برای بارگذاری کامل فهرست). این موضوع در کد بررسی شده، اما رفتار دقیق نسخه‌های منتشرشده در این بررسی تست نشده است.
