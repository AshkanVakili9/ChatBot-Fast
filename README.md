<div dir="rtl">

<h1 align="center">ChatBot-Fast</h1>

<p align="center">
  <b>چت‌بات صوتی: صدا می‌گیرد، با ChatGPT جواب می‌سازد و جواب را با صدا برمی‌گرداند</b>
</p>

<p align="center">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
  <img alt="OpenAI" src="https://img.shields.io/badge/OpenAI-Whisper_+_GPT-412991?logo=openai&logoColor=white">
  <img alt="ElevenLabs" src="https://img.shields.io/badge/ElevenLabs-TTS-000000">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white">
</p>

---

## درباره‌ی پروژه

یک بک‌اند FastAPI برای گفت‌وگوی صوتی با هوش مصنوعی. بات یک نقش مشخص دارد؛ به‌طور پیش‌فرض نقش **مصاحبه‌گر استخدام** را بازی می‌کند و سؤال می‌پرسد.
تاریخچه‌ی گفت‌وگو ذخیره می‌شود تا بات زمینه‌ی صحبت را از دست ندهد.

## چطور کار می‌کند

```mermaid
flowchart LR
    A[فایل صوتی کاربر] --> B[OpenAI Whisper<br/>صدا به متن]
    B --> C[ChatGPT<br/>با نقش و تاریخچه]
    C --> D[ElevenLabs<br/>متن به صدا]
    D --> E[پاسخ صوتی]
    C --> H[(stored_data.json<br/>تاریخچه)]
```

## API

| مسیر | کار |
|---|---|
| `GET /health` | بررسی سالم بودن سرور |
| `GET /reset` | پاک کردن تاریخچه‌ی گفت‌وگو |
| `GET /post-audio-get/` | پردازش فایل صوتی نمونه و برگرداندن پاسخ صوتی |

## اجرا

### تنظیمات

یک فایل `.env` در ریشه‌ی پروژه بسازید:

```env
OPEN_AI_ORG=...
OPEN_AI_KEY=...
ELEVEN_LABS_API_KEY=...
PLAY_HT_API_KEY=...
```

### اجرا

```bash
pipenv install
pipenv shell
uvicorn main:app --reload
```

مستندات تعاملی API روی `http://127.0.0.1:8000/docs` در دسترس است.

> ElevenLabs از داخل ایران مستقیم در دسترس نیست.

## ساختار پروژه

| فایل | کار |
|---|---|
| `main.py` | اپ FastAPI و مسیرها |
| `functions/openai_request.py` | تبدیل صدا به متن و گرفتن جواب از ChatGPT |
| `functions/text_to_speeeh.py` | تبدیل متن به صدا |
| `functions/database.py` | نقش بات و ذخیره‌ی تاریخچه |

</div>
