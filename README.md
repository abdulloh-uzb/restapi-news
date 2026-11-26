# News REST API

A REST API for a news site, built with Laravel 10. Anyone can read posts, categories and comments. Only admins can create, edit or delete posts and categories.

## Features

- Register, log in and log out with **Laravel Sanctum** tokens
- **Roles** with spatie/laravel-permission: admin-only routes are protected by the `role:admin` middleware
- CRUD for categories and posts
- Comments for a post, and the comments of the current user

## Endpoints

| Method | URL | Access |
|---|---|---|
| POST | `/api/register`, `/api/login` | public |
| POST | `/api/logout` | logged in |
| GET | `/api/user` | logged in |
| GET | `/api/categories`, `/api/categories/{id}` | public |
| POST / PUT / DELETE | `/api/categories` | admin |
| GET | `/api/posts`, `/api/posts/{id}` | public |
| POST / PUT / DELETE | `/api/posts` | admin |
| GET | `/api/comments/{post}` | public |
| GET | `/api/comments` | logged in (your comments) |

## Run locally

```bash
git clone https://github.com/abdulloh-uzb/restapi-news.git
cd restapi-news
composer install
cp .env.example .env && php artisan key:generate
php artisan migrate
php artisan serve
```
