# راهنمای نصب، اجرا و انتشار Taskzidio

دموی معرفی‌شدهٔ پروژه روی Vercel: **[task-zidio.vercel.app](https://task-zidio.vercel.app/)**.

ترتیب راه‌اندازی: دریافت مخزن، تنظیم محیط، نصب وابستگی‌ها، آماده‌سازی Supabase و URLهای Auth، سپس اجرای برنامه. دستورهای این سند راهنما هستند و هنگام ویرایش مستندات اجرا نشده‌اند.

## نسخه‌ها و ابزارهای موردنیاز

| ابزار | نسخه و مبنای انتخاب |
| --- | --- |
| Node.js | بازهٔ اعلام‌شده توسط Nuxt قفل‌شده: `^22.22.3 || ^24.15.0 || >=26.0.0`؛ مبنای پیشنهادی این راهنما آخرین patch از شاخهٔ `24.x`، حداقل `24.15.0` است |
| npm | نسخهٔ همراه Node انتخاب‌شده؛ برای نصب تکرارپذیر از `npm ci` و lockfile ثبت‌شده استفاده کنید |
| Supabase CLI | شاخهٔ `3.x` برای دستورهای `--remote` این سند؛ ابزار جداگانه است و با `npm ci` پروژه نصب نمی‌شود |
| Git | برای دریافت مخزن |

Nuxt در [package-lock.json](../package-lock.json) روی `4.6.4` قفل شده است؛ بازهٔ بالا از `engines.node` همان بسته استخراج شده، نه از فرض پشتیبانی همهٔ نسخه‌های Nuxt 4. نسخهٔ دقیق npm در مخزن pin نشده است. این اطلاعات سازگاری اعلام‌شدهٔ وابستگی‌هاست و به معنی اجرای موفق پروژه روی تمام این نسخه‌ها نیست. برای محیط تولید از شاخهٔ LTS استفاده کنید؛ [وضعیت نسخه‌های Node.js](https://nodejs.org/en/about/previous-releases) را ببینید.

## دریافت مخزن و تنظیم محیط محلی

```sh
git clone https://github.com/narges-karimian/task-zidio.git
cd task-zidio
```

در Clone تازه، فایل نمونه را کپی کنید؛ اگر `.env` موجود است، آن را بازنویسی نکنید.

PowerShell:

```powershell
Copy-Item .env.example .env
```

macOS / Linux:

```sh
cp .env.example .env
```

دو مقدار نمونه را با URL و کلید publishable **پروژهٔ Supabase خودتان** جایگزین کنید. استفاده از دموی عمومی نیاز به Clone یا دسترسی به دیتابیس آن ندارد؛ برای اجرای نسخهٔ شخصی از محیط خودتان استفاده کنید.

## نصب وابستگی‌ها

از ریشهٔ مخزن اجرا کنید:

```sh
npm ci
```

این دستور وابستگی‌ها را مطابق lockfile نصب می‌کند و اسکریپت `postinstall` یعنی `nuxt prepare` را نیز اجرا می‌کند؛ در نتیجه فایل‌های تولیدی `.nuxt/` آماده می‌شوند. نصب را با حذف devDependencies انجام ندهید، چون ابزارهای Build و ماژول Supabase در آن بخش قرار دارند. `node_modules/` و `.nuxt/` نباید Commit شوند.

## پیش‌نیازها و تنظیمات برنامه

- مقصد دموی این پروژه Vercel با آدرس `https://task-zidio.vercel.app` است. برنامه از SSR استفاده می‌کند؛ مسیر `/reset-password` در [تنظیمات Nuxt](../nuxt.config.ts) فقط در مرورگر رندر می‌شود.
- یک پروژه Supabase برای محیط مقصد و کلید **publishable** همان پروژه داشته باشید. این پروژه باید با پروژه‌ای که migration روی آن اعمال می‌شود یکی باشد.
- دو مقدار زیر را در تنظیمات محیط میزبان قرار دهید. نمونهٔ بدون کلید واقعی در [`.env.example`](../.env.example) است:

  | متغیر | مقدار |
  | --- | --- |
  | `NUXT_PUBLIC_SUPABASE_URL` | آدرس API پروژه، مانند `https://YOUR_PROJECT_REF.supabase.co` |
  | `NUXT_PUBLIC_SUPABASE_KEY` | کلید publishable با پیشوند `sb_publishable_` از همان پروژه |

متغیرهای `NUXT_PUBLIC_` به مرورگر می‌رسند. کلید `service_role`، کلید secret، رمز دیتابیس و توکن مدیریت Supabase را در این متغیرها، فایل‌های client یا مخزن قرار ندهید. فایل‌های `.env` در [`.gitignore`](../.gitignore) نادیده گرفته می‌شوند؛ مقادیر واقعی را فقط در محیط مقصد نگه دارید.

## تنظیم URLهای Supabase Auth

در Supabase Dashboard پروژهٔ مقصد، بخش **Authentication → URL Configuration** را باز کنید:

1. برای پروژهٔ Supabase متصل به دمو، **Site URL** را برابر `https://task-zidio.vercel.app` بگذارید. برای پروژهٔ مستقل توسعه، مقدار `http://localhost:3000` مناسب این راهنماست.
2. برای دمو، این آدرس‌ها را در **Redirect URLs** مجاز کنید:

   - `https://task-zidio.vercel.app/confirm`
   - `https://task-zidio.vercel.app/reset-password?recovery=1`

   برای اجرای محلی، `http://localhost:3000/confirm` و `http://localhost:3000/reset-password?recovery=1` را در پروژهٔ Supabase مورد استفادهٔ محیط محلی مجاز کنید. اگر پورت تغییر کرد، URLها را هم تغییر دهید.

   در تنظیمات فعلی کتابخانه، پارامتر اختیاری `sb_flow_id` به redirect افزوده نمی‌شود. اگر بعداً گزینهٔ `appendPkceFlowIdToRedirects` فعال شد، الگوهای محدود `https://task-zidio.vercel.app/confirm?sb_flow_id=*` و `https://task-zidio.vercel.app/reset-password?recovery=1&sb_flow_id=*` را نیز اضافه کنید. برای Preview، مبدأ همان Deployment را جداگانه مجاز کنید. از الگوی باز برای تمام دامنه‌ها در تولید استفاده نکنید.
3. **Confirm Email** را مطابق تصمیم محصول فعال نگه دارید. قالب ایمیل‌های تأیید و بازیابی را بررسی کنید تا لینک آن‌ها از redirect درخواستی استفاده کند؛ در کد، مقصد تأیید در [ثبت‌نام](../app/pages/signup.vue) و مقصد بازیابی در [درخواست بازیابی](../app/pages/forgot-password.vue) از `window.location.origin` ساخته می‌شود. به همین دلیل دامنه‌ای که کاربر با آن برنامه را باز می‌کند باید در فهرست مجاز باشد.

اگر لینک به Site URL برمی‌گردد یا به مسیر درست نمی‌رسد، ابتدا تطابق Redirect URLs و قالب ایمیل را بررسی کنید. [راهنمای رسمی Redirect URLs](https://supabase.com/docs/guides/auth/redirect-urls) جزئیات الگوها و تنظیم قالب ایمیل را توضیح می‌دهد.

## اعمال migration در پروژهٔ مقصد

فایل [migration وظایف](../supabase/migrations/20261106000000_create_tasks.sql) جدول `public.tasks`، قیود، دسترسی‌های ستونی و سیاست‌های RLS را ایجاد می‌کند. آن را پیش از استفاده از برنامه روی **همان پروژه Supabase مقصد** اعمال کنید. ابتدا [Supabase CLI](https://supabase.com/docs/guides/local-development/cli/getting-started) را نصب کنید. دستورهای زیر برای CLI نسخهٔ ۳ و یک پروژهٔ تازه هستند.

در Clone تازه، چون تنظیمات CLI در مخزن وجود ندارد، ابتدا `supabase init` را از ریشه اجرا کنید؛ اگر قبلاً تنظیمات ایجاد شده‌اند، این مرحله را رد کنید و از `--force` استفاده نکنید. سپس وارد حساب شوید و پروژهٔ خودتان را لینک کنید:

```sh
supabase init
supabase login
supabase link --project-ref YOUR_PROJECT_REF
supabase migration list --remote
supabase db push --dry-run --remote
supabase db push --remote
supabase migration list --remote
```

پیش از `db push`، خروجی `migration list` و `dry-run` را با پروژه و فایل مورد انتظار تطبیق دهید. `db push --remote` روی پایگاه دادهٔ میزبانی‌شده تغییر ایجاد می‌کند. در CLI نسخهٔ ۳، بدون `--remote` مقصد پیش‌فرض محلی است؛ گزینه‌های همان نسخه را با `supabase --help` و `supabase db push --help` بررسی کنید. اگر پروژهٔ مقصد از قبل جدول یا migration مشابه دارد، ابتدا تاریخچه و schema را تطبیق دهید و migration ایجاد جدول را کورکورانه دوباره اجرا نکنید. [راهنمای رسمی migration](https://supabase.com/docs/guides/deployment/database-migrations) روش بررسی اختلاف تاریخچه را شرح می‌دهد.

بعد از اعمال، در تنظیمات **Data API** پروژه بررسی کنید که API فعال و جدول `public.tasks` برای نقش `authenticated` قابل دسترس باشد. migration دسترسی‌های لازم را به همین نقش می‌دهد و RLS خواندن و نوشتن را به مالک محدود می‌کند. کلید publishable دسترسی مدیریتی نمی‌دهد. [راهنمای امنیت Data API](https://supabase.com/docs/guides/api/securing-your-api) تفاوت دسترسی جدول و RLS را توضیح می‌دهد.

## اجرای محلی و پیش‌نمایش Build

پس از آماده‌سازی دیتابیس و Auth:

```sh
npm run dev
```

برنامه را در `http://localhost:3000` باز کنید؛ اگر این پورت اشغال باشد، آدرس واقعی را از خروجی ترمینال بخوانید و Redirect URLهای Auth را مطابق آن تنظیم کنید.

برای ساخت خروجی و مشاهدهٔ محلی آن:

```sh
npm run build
npm run preview
```

`preview` برای مشاهدهٔ محلی خروجی Build است. پوشهٔ `.output/` خروجی تولیدی است و نباید وارد Git شود.

## تنظیم استقرار روی Vercel

این موارد تنظیمات موردنیاز برای بازتولید استقرار هستند؛ تنظیمات فعلی Dashboard در این بازبینی مشاهده نشده‌اند.

1. مخزن را در Vercel Import کنید و Framework Preset را **Nuxt** و Root Directory را ریشهٔ مخزن قرار دهید.
2. شاخهٔ Node.js را با نسخهٔ انتخاب‌شده در بخش پیش‌نیازها هماهنگ کنید؛ حداقل patch موردنیاز را در Build Log بررسی کنید.
3. Install Command را `npm ci` و Build Command را `npm run build` قرار دهید. Output Directory را روی پیش‌فرض تشخیص‌داده‌شدهٔ Nuxt نگه دارید.
4. دو متغیر `.env.example` را با مقادیر پروژهٔ مقصد در Environment Variables محیط **Production** تعریف کنید. برای Preview نیز مقادیر و URLهای همان محیط را جداگانه تنظیم کنید.
5. migration و Auth را مطابق بخش‌های قبل آماده کنید. سپس Deploy کنید؛ پس از تغییر متغیرهای محیطی، Deployment جدید ایجاد کنید.
6. آدرس دموی این مخزن `https://task-zidio.vercel.app` است. در Fork شخصی، دامنهٔ خودتان را در تنظیمات Auth جایگزین کنید.

جزئیات یکپارچه‌سازی در [راهنمای رسمی Nuxt روی Vercel](https://vercel.com/docs/frameworks/full-stack/nuxt) آمده است.

## وضعیت تأیید استقرار

| مورد | وضعیت ثبت‌شده |
| --- | --- |
| میزبان و آدرس دمو | Vercel؛ آدرس بالا توسط مالک پروژه اعلام شده است |
| دسترسی مستقل به دمو | ابزار وب در بازبینی ۲۰۲۶-۱۲-۱۸ نتوانست صفحهٔ اصلی یا `/login` را دریافت کند؛ این محدودیت به‌تنهایی نشانهٔ خرابی سایت نیست |
| تطابق Deployment با Commit مخزن و موفقیت Build | تأیید نشده؛ نیازمند مشاهدهٔ Deployment و Build Log در Vercel |
| متغیرهای محیطی، migration و URLهای Auth | تنظیمات لازم در این سند مشخص شده‌اند؛ وضعیت اعمال آن‌ها در Dashboard تأیید نشده است |
| Auth، CRUD، RLS و نمایش واکنش‌گرا | بررسی عملی در این بازبینی انجام نشده است |

برای تکمیل تأیید عملی `S10-04`، نتیجهٔ موارد زیر را همراه تاریخ، Commit مستقرشده و مرورگر/دستگاه ثبت کنید:

- [ ] Deployment تولید با Commit مورد انتظار و Build موفق تطبیق داده شود.
- [ ] URL و کلید publishable به همان پروژه‌ای اشاره کنند که migration روی آن اعمال شده است.
- [ ] Site URL و Redirect URLs با دامنهٔ نهایی و URLهای ساخته‌شده در برنامه یکسان باشند.
- [ ] ثبت‌نام، تأیید ایمیل، ورود، بازیابی رمز و خروج موفق باشند.
- [ ] ایجاد، خواندن، ویرایش و حذف وظیفه با دو حساب مستقل بررسی شود؛ دسترسی به دادهٔ حساب دیگر توسط RLS رد شود.
- [ ] نمایش موبایل، تبلت و دسکتاپ و معیارهای پذیرش [PRD](./PRD.md) بررسی شوند.

اعلام آدرس دمو جایگزین تأیید این موارد نیست؛ تا ثبت نتیجه، وضعیت آن‌ها تأییدنشده باقی می‌ماند.
