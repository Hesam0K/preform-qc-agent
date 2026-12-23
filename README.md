# ایجنت کنترل کیفیت هوشمند پریفرم (Preform QC AI Agent)

سامانه چندوجهی (Multimodal) برای **اتوماسیون بررسی، تحلیل ریشه‌ای و گزارش‌دهی کنترل کیفیت پریفرم‌های بطری (PET)** در خط تولید، بر پایه ترکیب داده‌های جدولی سنسورها (Excel) و تصاویر دوربین خط تولید.

این مخزن فضای همکاری تیمی ۶ نفره ما برای طراحی، یادگیری مهارت‌ها، پیاده‌سازی و استقرار این پلتفرم است.

---

## لینک‌های مهم پروژه

- **ویکی مستندات (Wiki):** [صفحه اصلی ویکی](https://github.com/Hesam0K/preform-qc-agent/wiki)
  - [معماری و پایپ‌لاین سیستم](https://github.com/Hesam0K/preform-qc-agent/wiki/Architecture-and-Pipeline)
  - [نقشه راه پیاده‌سازی و MVP](https://github.com/Hesam0K/preform-qc-agent/wiki/Implementation-Roadmap)
  - [مهارت‌های مهندسی نرم‌افزار، داده و ایجنت](https://github.com/Hesam0K/preform-qc-agent/wiki/Skills-Software-Data-AI)
  - [مهارت‌های بینایی ماشین (CV)](https://github.com/Hesam0K/preform-qc-agent/wiki/Skills-Computer-Vision)
  - [سلسله‌مراتب مفاهیم هوش مصنوعی (ML / DL / LLM / SLM)](https://github.com/Hesam0K/preform-qc-agent/wiki/AI-Concepts-Hierarchy)
  - [منابع انسانی، داده‌ای و سخت‌افزاری](https://github.com/Hesam0K/preform-qc-agent/wiki/Resources-and-Requirements)
- **وظایف اولیه (Issues):** [مشاهده لیست ایشوها](https://github.com/Hesam0K/preform-qc-agent/issues)

> نسخه پشتیبان فایل‌های Markdown ویکی نیز در پوشه [`docs/wiki/`](./docs/wiki/) نگهداری می‌شود.

---

## معماری کلان (Hybrid: Deterministic + Agentic)

```mermaid
flowchart LR
    A["فایل Excel سنسورها"] --> B["موتور قطعی داده و SPC<br/>(Pandas + Pydantic)"]
    C["تصاویر پریفرم"] --> D["موتور بینایی ماشین<br/>(OpenCV + YOLO / Anomalib + VLM)"]
    B --> E["لایه ایجنت و ارکستراسیون<br/>(LangGraph)"]
    D --> E
    E --> F["تحلیل همبستگی زمانی<br/>و تولید گزارش HTML/PDF"]
    F --> G["داشبورد تایید متخصص<br/>(Human-in-the-Loop)"]
```

- **محاسبات عددی و آستانه‌ها (Thresholds):** به‌صورت قطعی با کد پایتون انجام می‌شود تا خطای توهم (Hallucination) به صفر برسد.
- **تشخیص عیوب بصری:** ترکیب مدل سبک صنعتی (YOLO / Anomalib) با VLM برای تفسیر موارد مبهم.
- **لایه ایجنت:** هماهنگ‌سازی ابزارها، پیدا کردن همبستگی زمانی بین داده‌های اکسل و عیوب عکس، و تولید گزارش نهایی.

---

## دامنه MVP پیشنهادی

برای کاهش ریسک، شروع کار روی یک حلقه کوچک متمرکز است:
- **۱ فایل Excel استاندارد** با Schema مشخص
- **۲ تا ۳ نوع عیب اصلی تصویر** (مانند حباب هوا، نقطه سیاه، رگه یا خطای دهانه)
- تولید گزارش ساده **HTML / PDF**
- اجرای **فاز سایه (Shadow Mode)** در کنار متخصص انسانی

---

## راهنمای همکاری تیمی (۶ نفر)

1. به بخش [Issues](https://github.com/Hesam0K/preform-qc-agent/issues) بروید و تسک‌های بدون `Assignee` را با توجه به نقش و مهارت خود بررسی کنید.
2. پیش از شروع هر تسک، روی یک **شاخه (Branch)** جداگانه کار کنید (مثلاً `feat/excel-validator` یا `feat/cv-preprocessing`).
3. برای ادغام تغییرات در شاخه `main`، حتماً **Pull Request** باز کنید و لینک ایشوی مربوطه را در توضیحات آن قرار دهید (مثلاً `Closes #2`).
4. دانش و تصمیمات فنی جدید را در [Wiki](https://github.com/Hesam0K/preform-qc-agent/wiki) به‌روزرسانی کنید.
