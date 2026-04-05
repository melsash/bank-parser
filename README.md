# Bank Ads Parser

Система мониторинга рекламных материалов с сайтов банков Казахстана.

## Стек
- Backend: Django + DRF + Celery + Redis
- Frontend: Nuxt 3 (Vue 3)
- БД: PostgreSQL
- Инфраструктура: Docker Compose

## Запуск
```bash
cp .env.example .env
docker compose up --build
```

## Функционал
- Парсинг Kaspi.kz и Halyk Bank
- Статусы NEW / UPDATED / DELETED
- Фильтрация по банку, статусу, дате, ключевым словам
- Экспорт в Excel
- Telegram уведомления
- Nuxt 3 фронтенд (localhost:3000)
- Django Admin (localhost:8000/admin)


## API

- GET /api/ads/ — список объявлений
- Фильтрация:
  - bank
  - status
  - date

## Demo

- Frontend: http://localhost:3000
- Backend: http://localhost:8000
- Admin: http://localhost:8000/admin
