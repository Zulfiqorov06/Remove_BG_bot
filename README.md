
# Telegram Premium Bot (Render Deployment)

## Files
- `main.py` — Bot kodingiz (polling ishlatadi)
- `requirements.txt` — Kutubxonalar
- `Procfile` — Render uchun worker start komandasi

## Deploy (Render)
1) Ushbu fayllarni GitHub repo'ga yuklang.
2) Render.com → New → *Background Worker* tanlang.
3) Repository'ni ulang, Python versiyasini tanlang.
4) Start Command avtomatik `worker: python main.py` bo'ladi (Procfile orqali).
5) Deploy qiling.

✅ Shu bilan bot avtomatik ishlaydi.
