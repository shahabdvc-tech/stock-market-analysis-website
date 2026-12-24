# کاتالوگ الگوریتم‌ها — نسخه تحقیقاتی 0.1
2026-12-22. مرجع بومی‌سازی: [IRAN-MARKET-LOCALIZATION](IRAN-MARKET-LOCALIZATION.md). این سند مشخصات پیشنهادی است نه کد اجرایی یا سیگنال. فرمول‌ها مستقل بازنویسی شده‌اند؛ مجوز و تست قبل از اقتباس کد الزامی است.
## منابع کد خوانده‌شده
FT = https://github.com/JerBouma/FinanceToolkit/blob/main/financetoolkit/
- models/valuation/intrinsic_model.py (blob 88acad7fbc9cdc83bd02dec032b14dc23d766962)
- models/valuation/wacc_model.py (8b7d8f25276c3373216503c7375c9b4dff8d9960)
- models/profitability/dupont_model.py (70d9f1713dc7619ff2e0d1d837fb2f82f916b0d6)
- models/distress/altman_model.py (9dbd5d51ac9f483d9f5bb344523bea56a4c2e55a)
- models/quality/piotroski_model.py (9814ea3235056a61dcfcceade9ec3cfb5907ae34)
- ratios/profitability_model.py (a0c1fd8e85848968e26158f82ca4432e77ddc6b5)
Q = https://github.com/microsoft/qlib/blob/main/
- qlib/contrib/data/loader.py (4d11f3a34cc1d12728723956c8e9324556eee8e3)
- qlib/contrib/strategy/signal_strategy.py (6ab9cd356c166e521037800158bebb971b23c270)
- qlib/backtest/exchange.py (69262fcbbadd79f5e252af7315f3a76b49e77dad)
- qlib/contrib/evaluate.py (d315622fcc67f8cee8c9f957c298285c16e22f6c)
TradingAgents: https://github.com/TauricResearch/TradingAgents/blob/main/src/data/capabilities.ts (e8f7b6ca81d99959ed79cbd30638adc1cb3ba37f): قرارداد داده و منشأ، نه موتور ارزش‌گذاری.
AI Hedge Fund: https://github.com/virattt/ai-hedge-fund/blob/main/README.md (9140bf2f9ec942650f6c0da92f9222813c56a8fd): فقط مستندات؛ مسیر قدیمی valuation.py خطای 404؛ کاربرد آموزشی. مجوز و محدودیت کاربرد بررسی حقوقی شود.
## بنیادی و ارزش‌گذاری
|شناسه|فرمول یا منطق|ورودی|منبع|محدودیت/کاربرد ایران|
|---|---|---|---|---|
|F01|حاشیه ناخالص=(فروش-بهای تمام‌شده)/فروش|فروش، بها|FT profitability|علامت هزینه و دوره|
|F02|حاشیه عملیاتی=EBIT/فروش؛ خالص=NI/فروش|سود، فروش|FT profitability|صفر و درآمد غیرعملیاتی|
|F03|ROA=NI/میانگین دارایی؛ ROE=NI/میانگین حقوق مالکانه|صورت مالی|FT profitability|حقوق منفی و تجدید ارزیابی|
|F04|Cash ROA=CFO/میانگین دارایی|جریان نقد|FT profitability|کیفیت سود|
|F05|ROIC=EBIT*(1-T)/(میانگین بدهی مالی+حقوق مالکانه)|مالیات و سرمایه|FT profitability|نرخ مؤثر و تعریف سرمایه|
|F06|DuPont=(NI/Sales)*(Sales/AvgAssets)*(AvgAssets/AvgEquity)|صورت مالی|FT dupont|مخرج معتبر|
|F07|DuPont پنج‌گانه=(NI/EBT)*(EBT/EBIT)*(EBIT/Sales)*(Sales/AvgAssets)*(AvgAssets/AvgEquity)|سود و مالیات|FT dupont|مخرج صفر یا منفی پرچم|
|F08|Piotroski جمع ۹ شرط: ROA مثبت، CFO مثبت، رشد ROA، CFO>NI با دارایی پایه مشترک، کاهش اهرم بلندمدت، رشد نسبت جاری، عدم انتشار نقدی سهام، رشد حاشیه ناخالص و گردش دارایی|دو دوره همسان و اقلام پایه|FT piotroski|داده ناقص امتیاز قطعی ندارد؛ بانک/بیمه جدا|
|F09|Altman original=1.2X1+1.4X2+3.3X3+0.6X4+X5|X1 سرمایه در گردش/دارایی، X2 سود انباشته/دارایی، X3 EBIT/دارایی، X4 ارزش بازار حقوق/بدهی کل، X5 فروش/دارایی|FT altman|تولیدی بورسی؛ آستانه 1.81/2.99 خارجی و نیازمند کالیبراسیون|
|F10|Altman emerging=3.25+6.56X1+3.26X2+6.72X3+1.05X4|X4 ارزش دفتری حقوق/بدهی کل|FT altman|بدون X5؛ آستانه خارجی 4.35/5.85؛ نه بانک/بیمه|
|F11|Altman private=.717X1+.847X2+3.107X3+.420X4+.998X5؛ nonmanufacturing=6.56X1+3.26X2+6.72X3+1.05X4|X4 دفتری|FT altman|نسخه متناسب صنعت؛ آزمون محلی|
|V01|FCFF=NOPAT+D&A-CapEx-ΔNWC|جریان نقد و سرمایه در گردش|FT intrinsic|علامت و تعریف سرمایه در گردش|
|V02|FCFE=NI+D&A-CapEx-ΔNWC+خالص استقراض|صورت مالی|FT intrinsic|تنزیل با Ke نه WACC|
|V03|Ke=Rf+beta*(Rm-Rf)|بازده مبنا و نرخ بدون ریسک|FT wacc (CAPM فراخوانی می‌شود)|نرخ داخلی، هم‌افق و هم‌واحد|
|V04|WACC=E/(E+D)*Ke+D/(E+D)*Kd*(1-T)|ارزش بازار حقوق، بدهی، مالیات|FT wacc|بدهی دفتری فقط تقریب؛ هزینه بدهی مفقود صفر نیست|
|V05|DCF: EV=sum(FCFF_t/(1+WACC)^t)+TV/(1+WACC)^n؛ TV=FCFF_n*(1+g)/(WACC-g)|پیش‌بینی و نرخ|FT intrinsic|WACC>g؛ سناریوهای اسمی/واقعی سازگار|
|V06|ارزش سهم=(EV+وجه نقد+سرمایه‌گذاری غیرعملیاتی کوتاه‌مدت-بدهی-منافع اقلیت-سهام ممتاز)/تعداد سهام|ترازنامه و سرمایه|FT intrinsic|عدم شمارش مضاعف؛ تعداد سهم معتبر|
|V07|Gordon=DPS*(1+g)/(Ke-g)|سود تقسیمی|FT intrinsic|Ke>g؛ زمان پرداخت و پایداری|
|V08|Graham=sqrt(22.5*EPS*BVPS)|EPS و BVPS مثبت|FT intrinsic|ضریب خارجی، صرفا معیار تحقیق|
|V09|Economic profit=NOPAT-WACC*سرمایه ابتدای دوره؛ EV=سرمایه+PV سود اقتصادی آینده|سرمایه و پیش‌بینی|FT intrinsic|ارزش پایانی و بازده سرمایه جدید|
|V10|NAV=(ارزش روز دارایی-بدهی)/سهام؛ P/E=قیمت/EPS؛ P/B=قیمت/BVPS|پرتفوی و صورت مالی|پیشنهاد بومی، کد ممیزی نشده|هلدینگ؛ مالیات و بدهی، EPS منفی نامعتبر|
## تکنیکال و تریگر
|شناسه|فرمول/منطق|ورودی|منبع|محدودیت|
|---|---|---|---|---|
|T01|ROC در Qlib=Close(t-n)/Close(t)؛ بازده متعارف=Close(t)/Close(t-n)-1|قیمت تعدیل|Q loader|جهت معکوس را اشتباه نگیریم|
|T02|MA=mean(Close,n)/Close؛ STD=std(Close,n)/Close|قیمت|Q loader|پنجره 5/10/20/30/60 نامزد|
|T03|KMID=(C-O)/O؛ KLEN=(H-L)/O|OHLC|Q loader|جلسه ناقص و صفر|
|T04|IMAX/IMIN=IdxMax(H,n)/n و IdxMin(L,n)/n|OHLC|Q loader|قرارداد اندیس آزمون شود|
|T05|CORR=corr(C,log(V+1),n)؛ CORD=corr(C/Cprev,log(V/Vprev+1),n)|قیمت حجم|Q loader|حجم صفر و بلوک|
|T06|CNTP/CNTN=میانگین شرط رشد/افت روزانه|قیمت|Q loader|توقف و تعدیل|
|T07|Alpha360: 60 جلسه OHLC/VWAP نرمال با C فعلی و حجم با V فعلی|تاریخچه|Q loader|ویژگی نه سیگنال؛ VWAP واقعی|
|T08|شکست: C_t>max(H_{t-n:t-1}) و حجم نسبی>آستانه|OHLCV|پیشنهاد بومی|صف، قیمت آخر/پایانی، تایید جلسه؛ آستانه نامشخص|
|T09|پولبک: بازآزمایی سطح شکست در تلورانس و بسته‌شدن بالای سطح|OHLC|پیشنهاد بومی|تعریف پنجره و تلورانس قبل از تست|
|T10|RSI=100-100/(1+RS) با هموارسازی Wilder؛ ATR=RMA(max(H-L,abs(H-Cprev),abs(L-Cprev)))|OHLC|فرمول متعارف؛ فایل FT تکنیکال 404|آزمون دوره و توقف|
|T11|خالص پول حقیقی=ارزش خرید حقیقی-ارزش فروش حقیقی؛ قدرت خریدار=(حجم خرید/تعداد خریدار)/(حجم فروش/تعداد فروشنده)|حقیقی حقوقی|پیشنهاد بومی|ارزش واقعی یا تقریب برچسب‌دار؛ صفر نامعتبر|
|T12|بازده/ریسک=(هدف-ورود)/(ورود-حد ابطال)|سطوح|پیشنهاد بومی|ریسک صف و شکاف، هزینه؛ تضمین اجرا نیست|
## بک‌تست
|شناسه|منطق|ورودی|منبع|بومی‌سازی|
|---|---|---|---|---|
|B01|TopkDropout رتبه سیگنال قبلی، انتخاب top-k و جایگزینی حداکثر n_drop|امتیاز و موقعیت|Q signal_strategy|فقط شبیه‌سازی، بدون فرض فروش استقراضی|
|B02|کنترل توقف، محدودیت خرید/فروش مستقل، حجم و هزینه|قیمت و وضعیت|Q exchange|قواعد نسخه‌دار؛ دفتر سفارش یا فرض محافظه‌کارانه؛ عدم جایگزینی قیمت مفقود بدون پرچم|
|B03|بازده مرکب=prod(1+r)-1؛ افت=equity/running_max-1؛ Sharpe=mean(excess)/std(excess)*sqrt(N)|بازده و نرخ مبنا|Q evaluate برای ریسک و انباشت؛ Sharpe مشخصات پیشنهادی|تقویم واقعی، بازده خالص، مبنای هم‌وزن/کل|
|B04|walk-forward، train/validation/test زمانی، purge متناسب افق برچسب|داده تاریخی point-in-time|پیشنهاد آزمون|بدون نگاه آینده، بقا و اصلاحیه آینده|
## پذیرش و شکاف
هر الگوریتم نسخه، منبع، فرمول، ورودی/واحد، زمان انتشار، وضعیت داده، صنعت، پارامتر، تست مرزی و خروجی قابل بازتولید داشته باشد. داده ناقص null نه صفر. آزمون دستی چند صنعت، تست مخرج صفر، تعدیل، تاریخ انتشار، عدم معامله و هزینه. داده 365 روزه فعلی ممکن است برای آزمون بلندمدت کافی نباشد؛ پوشش اولیه بررسی شده؛ ممیزی کامل در DATA-AUDIT.md. هیچ مدل یا آستانه تصویب نشده. هیچ کد اجرا نشده و ممیزی کامل چهار مخزن یا مجوزها انجام نشده. مرحله بعد تطبیق فیلدهای واقعی و تکمیل بررسی AI Hedge Fund و تکنیکال FT. هیچ تغییر در Supabase یا Gateway.


## هماهنگی نسخه 0.3
مرجع ترتیب اجرا و وضعیت جاری: [MASTER-ROADMAP](../MASTER-ROADMAP.md) و [PROJECT-STATUS](../PROJECT-STATUS.md). طرح تجاری قبلی محفوظ؛ معماری اجرایی پیشنهادی در EXECUTION-ARCHITECTURE.md، بودجه پایلوت در RESOURCE-BUDGET.md. هیچ استقرار یا هزینه تصویب نشده.
