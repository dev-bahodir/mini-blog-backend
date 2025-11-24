# MINI-BLOG BACKEND (Laravel API)

Bu loyiha Mini Blog platformasining **backend qismi** bo‘lib, Laravel 10 yordamida yaratilgan REST API.  
Frontend bilan bog‘lanish token autentifikatsiya (Sanctum) orqali amalga oshadi.

---

## 🚀 Texnologiyalar

- Laravel 10
- Laravel Sanctum
- MySQL
- Eloquent ORM
- Storage (image upload)

---

## 📦 O‘rnatish

Repository’ni klon qiling:

```bash
git clone https://github.com/dev_bahodir/mini-blog-backend.git
```

Backend papkaga o‘ting:

```bash
cd mini-blog-backend
```

Paketlarni o‘rnating:

```bash
composer install
npm install
```

`.env` fayl yaratish:

```bash
cp .env.example .env
php artisan key:generate
```

Database sozlash (`.env` ichida):

```
DB_DATABASE=blog
DB_USERNAME=root
DB_PASSWORD=
```

Migratsiya:

```bash
php artisan migrate
```

Storage link yaratish (rasmlar uchun):

```bash
php artisan storage:link
```

Serverni ishga tushirish:

```bash
php artisan serve
```

Backend manzili:

```
http://127.0.0.1:8000
```

API prefiks:

```
http://127.0.0.1:8000/api
```

---

## 🔐 Auth API

| Method | URL | Tavsif |
|--------|------|---------|
| POST | /api/register | Ro‘yxatdan o‘tish |
| POST | /api/login | Login |
| POST | /api/logout | Logout (token kerak) |

---

## 📝 Post API

| Method | URL | Tavsif |
|--------|------|---------|
| GET | /api/posts | Ro‘yxat (pagination + search + filter) |
| GET | /api/posts/{id} | Post detali |
| POST | /api/posts | Yaratish |
| PUT | /api/posts/{id} | Tahrirlash |
| DELETE | /api/posts/{id} | O‘chirish |

---

## 💬 Comment API

| Method | URL | Tavsif |
|--------|------|---------|
| GET | /api/posts/{id}/comments | Commentlar |
| POST | /api/posts/{id}/comments | Qo‘shish |
| DELETE | /api/comments/{id} | O‘chirish |

---

## 🛡 Policy

PostPolicy → faqat post egasi tahrir/qila yoki o‘chira oladi.

---

## 👤 Muallif

Bahodir 

