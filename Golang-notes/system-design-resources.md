# منابع یادگیری سیستم دیزاین برای مهندس نرم‌افزار سینیور

---

## بخش ۱: کتاب‌ها و منابع

برای یک مهندس سینیور بهترین منبع یک کورس نیست. یک ترکیب چندتایی جواب می‌دهد که بستگی دارد هدفت **عمق واقعی** باشد یا **آمادگی برای مصاحبه**.

### ⭐ اگر فقط یک منبع انتخاب کنی

**Designing Data-Intensive Applications (DDIA)** نوشته‌ی Martin Kleppmann

"انجیل" سیستم دیزاین است. Replication، partitioning، consistency، تراکنش‌ها، stream processing و trade-offها را از ریشه توضیح می‌دهد. برای سطح سینیور هیچ منبعی جای آن را نمی‌گیرد. ویرایش دوم هم با همکاری Chris Riccomini منتشر شده یا در حال انتشار است. اگر در دسترس بود، همان را بخوان.

### 📚 مسیر پیشنهادی (به ترتیب)

**۱. پایه‌ی مفهومی (عمق)**
- **Understanding Distributed Systems** از Roberto Vitillo: کوتاه و فشرده است و قبل از DDIA شروع خیلی خوبی است.
- **DDIA**: همان کتاب اصلی بالا.
- **سخنرانی‌های Distributed Systems کیلپمن در دانشگاه کمبریج** روی یوتیوب: رایگان است و مکمل عالی DDIA.

**۲. عملی و دست‌به‌کد (برای کسی که Go کار می‌کند، طلایی است) 🔥**
- **MIT 6.5840 (همان 6.824 سابق) Distributed Systems**: لب‌هایش **به زبان Go** است. در آن Raft، MapReduce و یک key-value store شاردشده و fault-tolerant را خودت پیاده می‌کنی. ویدیوها و لب‌ها رایگان روی سایت درس هستند.

**۳. آمادگی مصاحبه**
- **System Design Interview** جلد ۱ و ۲ از Alex Xu، یا دوره‌ی **ByteByteGo** از همان نویسنده
- **Hello Interview**: محتوای رایگانش خیلی باکیفیت است و روی چارچوب جواب دادن در سطح سینیور و staff تمرکز دارد.
- کانال یوتیوب **Jordan has no life**: عمیق‌تر از بیشتر محتواهای مصاحبه‌ای است.

**۴. معماری و تصمیم‌گیری (نگاه سینیور به بالا)**
- **Fundamentals of Software Architecture** و **Software Architecture: The Hard Parts** از Mark Richards و Neal Ford
- **Database Internals** از Alex Petrov: این‌که storage engineها و consensus واقعاً چطور کار می‌کنند.

**۵. دنیای واقعی**
- **AWS Builders' Library**: مقاله‌هایی درباره‌ی timeout، retry، backoff و load shedding از تجربه‌ی واقعی آمازون
- پیپرهای کلاسیک: **Dynamo، Bigtable، Spanner، Raft، Kafka**
- بلاگ‌های مهندسی Discord، Uber، Netflix و Cloudflare
- کانال **Hussein Nasser** برای backend و پایگاه‌داده

### 🎯 جمع‌بندی

- **برای عمق:** اول Vitillo، بعد DDIA همراه لب‌های MIT 6.5840 به زبان Go
- **برای مصاحبه:** Alex Xu به‌علاوه‌ی Hello Interview، روی پایه‌ی DDIA
- **عادت دائمی:** هفته‌ای یک مقاله از AWS Builders' Library یا یک پیپر کلاسیک

> در سطح سینیور از تو انتظار ندارند الگوها را حفظ باشی. انتظار دارند **trade-offها را توضیح بدهی**، مثلاً چرا اینجا eventual consistency کافی است یا هزینه‌ی این تصمیم چیست.

---

## بخش ۲: کورس‌های آنلاین (پولی و رایگان)

### 🥇 بهترین‌ها

**۱. MIT 6.5840 Distributed Systems** (رایگان)
- ویدیوها، پیپرها و لب‌ها روی سایت درس هستند.
- **لب‌ها به زبان Go است**: Raft، MapReduce و یک KV store شاردشده.
- عمیق‌ترین و جدی‌ترین گزینه است.

**۲. System Design Masterclass از Arpit Bhayani** (پولی، به شکل cohort)
- مخاطبش مهندس‌های باتجربه است و تمرکزش روی **سیستم‌های واقعی** است، نه حفظ کردن جواب مصاحبه.
- کانال یوتیوب و بلاگش هم رایگان و خیلی خوب است.

**۳. Hello Interview** (بخش زیادی رایگان؛ mock interview پولی)
- برای **مصاحبه** فعلاً بهترین گزینه است.
- چارچوب جواب دادن در سطح سینیور و staff را خوب درمی‌آورد.

**۴. ByteByteGo از Alex Xu** (اشتراکی)
- نسخه‌ی آنلاین و به‌روز کتاب‌های System Design Interview با دیاگرام‌های عالی
- برای مرور و پوشش گسترده خوب است، ولی عمقش کمتر است.

### 🥈 مکمل‌های عالی

| کورس | نوع | برای چه |
|---|---|---|
| **CMU 15-445 Database Systems** از Andy Pavlo | رایگان (یوتیوب) | این‌که دیتابیس از داخل چطور کار می‌کند |
| **Distributed Systems** از Martin Kleppmann (کمبریج) | رایگان (یوتیوب) | همراه DDIA؛ کوتاه و دقیق |
| **Cloud Computing Concepts** (UIUC، روی Coursera) | رایگان برای audit | تئوری سیستم‌های توزیع‌شده: gossip، consensus، snapshot |
| **Jordan has no life** | رایگان (یوتیوب) | طراحی‌های مصاحبه‌ای با عمق زیاد |
| **InterviewReady** از Gaurav Sen | پولی | آمادگی مصاحبه؛ سطح متوسط |

### ⚠️ برای سینیور توصیه نمی‌شود
- **Grokking** (روی Educative یا DesignGurus): برای شروع بد نیست، ولی برای سینیور سطحی است.
- بیشتر کورس‌های عمومی Udemy درباره‌ی System Design: بحث trade-off در آن‌ها کم است.

### 🎯 ترکیب پیشنهادی
- **برای عمق واقعی:** MIT 6.5840 همراه CMU 15-445 (هر دو رایگان)
- **اگر می‌خواهی پول خرج کنی:** Arpit Bhayani Masterclass
- **برای مصاحبه:** Hello Interview، و در صورت تمایل ByteByteGo برای مرور

> 💡 کورس‌های پولی معمولاً پرداخت بین‌المللی می‌خواهند و بعضی پلتفرم‌ها برای کاربران ایرانی محدودیت دارند. گزینه‌های رایگان این لیست (MIT، CMU، کیلپمن، Hello Interview) از بهترین‌ها هم هستند.
