# Stock Market Analysis Website

پروژه مستقل ساخت پلتفرم اشتراکی تحلیل بورس ایران با داشبورد، نمودارها، غربالگرهای تخصصی، اطلاعیه‌های کدال و دستیار تحلیل فارسی.

**وضعیت: طراحی و ممیزی اولیه SQL؛ توسعه موتور و استقرار آغاز نشده است.**

## از اینجا شروع کنید
- [نقشه راه مرجع](MASTER-ROADMAP.md)
- [وضعیت واقعی](PROJECT-STATUS.md)
- [تصمیم‌ها](DECISIONS.md)
- [تاریخچه](CHANGELOG.md)
- [نقطه توقف](docs/RESUME-NEXT-SESSION.md)
- [ممیزی](docs/DATA-AUDIT.md) و [آزمون‌ها](docs/TEST-RESULTS.md)
- [منابع](docs/RESOURCE-INVENTORY.md) و [استقرار](docs/DEPLOYMENT-STATUS.md)

اولویت اجرایی: موتور صنعت‌محور و پایلوت سیمان پیش از محصول تجاری؛ اولویت وب نسبت به MCP در فاز تجاری محفوظ است.

## تصمیم اصلی
- **اولویت نخست:** کاربران در سایت ما با فیلترهای عددی و دستیار AI تحلیل انجام دهند. هوش مصنوعی فقط خروجی موتور محاسباتی را تفسیر می‌کند و مصرفش سهمیه دارد.
- **فاز بعدی:** ارائه اتصال اختیاری به ChatGPT شخصی کاربران از مسیر MCP/App، منوط به شرایط فنی و تأیید انتشار و نوع حساب کاربر.
- هر دو تجربه از یک Analysis Gateway امن و فقط‌خواندنی استفاده می‌کنند.

## مجوزهای لازم
طبق توضیح کاربر، BrsApi واگذاری API به اشخاص ثالث را ممنوع می‌کند. قبل از عرضه عمومی، حتی درباره نمودار، داده ذخیره‌شده و تحلیل‌های مشتق‌شده باید **اجازه کتبی برای استفاده تجاری** اخذ شود. همچنین مقررات مربوط به خدمات تحلیل و مشاوره بازار سرمایه بررسی شود. هیچ دورزدنی از ممنوعیت‌ها مجاز نیست.

## معماری پیشنهادی
WordPress (سایت، عضویت، پرداخت، پنل) → Analysis Gateway (احراز هویت، سهمیه، کش) → موتور فیلترها → Supabase فقط‌خواندنی. دستیار سایت با OpenAI API روی نتایج خلاصه تحلیل کار می‌کند. اتصال MCP در فاز بعد به همان Gateway وصل می‌شود.

**پروژه گردآوری داده موجود نباید تغییر کند:** Supabase با شناسه `cpegszivvrziprirdfjp` و مخزن مرجع `shahabdvc-tech/iran-stock-market-system`. هیچ کرون، تابع دریافت، کلید، سهمیه یا داده اصلی بدون درخواست صریح تغییر داده نمی‌شود.

## قابلیت‌های MVP
- نمای بازار، جستجوی نماد و نمودار قیمت و حجم
- تاریخچه معاملات و حقیقی‌حقوقی و اطلاعیه‌های کدال
- فیلتر فیبوناچی ۰٫۶۱۸، RSI، میانگین متحرک، حجم مشکوک و ورود پول حقیقی
- پنل اشتراک، ثبت مصرف و اعتبار محدود AI
- نمایش تاریخ واقعی آخرین دریافت موفق و میزان پوشش داده

## اسناد برنامه‌ریزی
- [تعریف محصول](docs/PRODUCT.md)
- [معماری و امنیت](docs/ARCHITECTURE.md)
- [قرارداد داده و کنترل کیفیت](docs/DATA-CONTRACT.md)
- [برآورد اقتصادی و قیمت‌گذاری فرضی](docs/ECONOMICS.md)
- [مجوز BrsApi و تصمیم‌های باز](docs/LEGAL-AND-DECISIONS.md)
- [نقشه راه توسعه](docs/ROADMAP.md)
- [موتور تحلیل بنیادی، ارزش‌گذاری و تریگر ورود (مرحله تحقیق و توسعه پیشنهادی)](docs/FUNDAMENTAL-ANALYSIS-ENTRY-TRIGGERS.md)
- [راهنمای ادامه پروژه در جلسه بعد](docs/RESUME-NEXT-SESSION.md)

قیمت‌های محصول و هزینه‌های زیرساخت، فرضیات اولیه هستند و به مجوز داده، آزمون ظرفیت و هزینه واقعی مصرف وابسته‌اند.

**تاریخ ثبت برنامه: ۲۰۲۶-۱۱-۱۸.** هیچ کلید، توکن یا اطلاعات محرمانه نباید به مخزن افزوده شود.

## اسناد تحقیقاتی تکمیلی
- [الزامات بومی‌سازی بورس ایران](docs/IRAN-MARKET-LOCALIZATION.md)
- [کاتالوگ الگوریتم‌ها](docs/ALGORITHM-CATALOG.md)

## تحلیل صنعت‌محور، تریگر و گزارش مستند (طراحی 0.1)
- [INDUSTRY-CLASSIFICATION.md](docs/INDUSTRY-CLASSIFICATION.md)
- [SECTOR-FUNDAMENTAL-MODELS.md](docs/SECTOR-FUNDAMENTAL-MODELS.md)
- [INDUSTRY-STOCK-RANKING.md](docs/INDUSTRY-STOCK-RANKING.md)
- [FIBONACCI-PITCHFORK-ENGINE.md](docs/FIBONACCI-PITCHFORK-ENGINE.md)
- [INVESTMENT-EVIDENCE-REPORT.md](docs/INVESTMENT-EVIDENCE-REPORT.md)
- [PRIORITY-WATCHLIST.md](docs/PRIORITY-WATCHLIST.md)
- [SIGNAL-PERFORMANCE-TRACKING.md](docs/SIGNAL-PERFORMANCE-TRACKING.md)

ممیزی داده پیش از پیاده‌سازی؛ هیچ تغییر در پروژه گردآوری داده بدون مجوز جداگانه.

## طراحی اجرایی 0.2
- [EXECUTION-ARCHITECTURE.md](docs/EXECUTION-ARCHITECTURE.md)
- [RESULTS-DATA-MODEL.md](docs/RESULTS-DATA-MODEL.md)
- [PROCESSING-SCHEDULE.md](docs/PROCESSING-SCHEDULE.md)
- [RESOURCE-BUDGET.md](docs/RESOURCE-BUDGET.md)


## هماهنگی نسخه 0.3
مرجع ترتیب اجرا و وضعیت جاری: [MASTER-ROADMAP](MASTER-ROADMAP.md) و [PROJECT-STATUS](PROJECT-STATUS.md).
