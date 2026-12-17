# Techno Pharmacy — JavaScript Full Stack

المشروع مبني باستخدام JavaScript.

- Frontend: HTML + CSS + JavaScript داخل `public/index.html`.
- Backend: Node.js + Express داخل `server.js`.
- Database: SQLite باستخدام `better-sqlite3`.
- Authentication: تشفير كلمات المرور باستخدام bcryptjs وتوثيق JWT.

## التشغيل على Windows

1. ثبّت Node.js إصدار LTS.
2. افتح مجلد المشروع في VS Code.
3. نفّذ `npm install`.
4. انسخ `.env.example` إلى `.env`.
5. غيّر قيم `JWT_SECRET` و`ADMIN_API_KEY` إلى قيم سرية قوية.
6. نفّذ `npm start`.
7. افتح `http://localhost:3000`.

## API

- `GET /api/health`
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/me` (Bearer token)
- `POST /api/orders`
- `GET /api/orders/mine` (Bearer token)
- `GET /api/admin/orders` (x-admin-key)
- `PATCH /api/admin/orders/:id/status` (x-admin-key)

لا ترفع ملف `.env` أو أي مفاتيح سرية إلى GitHub.
