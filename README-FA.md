# فروشگاه ویترین — راه‌اندازی با GitHub Pages

این پروژه شامل فروشگاه عمومی (`index.html`) و پنل مدیریت (`admin/index.html`) است. ظاهر و نمونه اولیه بدون بک‌اند هم اجرا می‌شود؛ برای اتصال واقعی محصولات، تصاویر و سفارش‌ها باید Supabase را تنظیم کنید.

## ۱) انتشار در GitHub Pages
1. در GitHub یک repository جدید بساز.
2. همه فایل‌ها و پوشه‌های این پروژه را در ریشه repository آپلود کن.
3. از مسیر **Settings → Pages**، گزینه Deploy from a branch را انتخاب کن؛ Branch را `main` و پوشه را `/ (root)` قرار بده.
4. پس از انتشار:
   - فروشگاه: `https://USERNAME.github.io/REPOSITORY/`
   - مدیریت: `https://USERNAME.github.io/REPOSITORY/admin/`

## ۲) ساخت دیتابیس
1. در Supabase یک پروژه بساز.
2. از SQL Editor محتوای `supabase-schema.sql` را اجرا کن.
3. از Project Settings → API، مقدار Project URL و کلید `anon` یا `publishable` را بردار.
4. این دو مقدار را در `config.js` قرار بده و فایل را در GitHub commit کن. کلید `service_role` را هرگز در فایل‌های سایت قرار نده.
5. در Supabase بخش Authentication → Users، کاربر مدیر را ایجاد کن.
6. در SQL Editor، ایمیل مدیر را در دستور زیر جایگزین و اجرا کن:
   `update public.profiles set role = 'admin' where id = (select id from auth.users where email = 'YOUR-ADMIN-EMAIL');`
7. برای ساخت bucket تصاویر، در Storage یک bucket عمومی به نام `product-images` بساز.

## ۳) ورود مدیر
به آدرس `/admin/` برو و با ایمیل و رمزی که در Supabase Authentication ساختی وارد شو. مدیر فقط پس از تنظیم نقش admin در جدول profiles اجازه مدیریت خواهد داشت.

## ۴) امکانات و محدودیت‌های نسخه فعلی
- افزودن، ویرایش و حذف محصول
- دسته‌بندی، قیمت، موجودی، توضیحات و عکس
- خواندن محصولات فعال در فروشگاه
- ثبت سفارش با نام، تلفن و نشانی
- نمایش سفارش‌ها در پنل
- سفارش‌ها در نسخه متصل به Supabase ذخیره می‌شوند
- پرداخت آنلاین هنوز پیاده‌سازی نشده؛ فعلاً ثبت سفارش بدون پرداخت است.
- حالت بدون Supabase فقط پیش‌نمایش محلی است و اطلاعاتش بین دستگاه‌ها همگام نمی‌شود.

## نکته امنیتی
کلید عمومی Supabase به‌تنهایی دسترسی مدیریتی نمی‌دهد؛ سیاست‌های RLS در فایل SQL دسترسی را کنترل می‌کنند. برای محیط واقعی، قبل از پذیرش سفارش و انتشار عمومی، تنظیمات را آزمایش کن.
