# E-Commerce Backend

Express + MongoDB backend for an e-commerce application. Проект содержит аутентификацию, каталог товаров, корзину, избранное, скидки, настройки пользователя и email-рассылки.

## Возможности

- Регистрация, вход, выход, подтверждение email, восстановление пароля.
- JWT-аутентификация через cookie или заголовок `Authorization`.
- Каталог товаров с публичным просмотром и админским CRUD.
- Корзина пользователя и список избранного.
- Скидки и промо-логика.
- Подписка на newsletter и отправка писем через SMTP.
- Настройки языка и темы.
- Защита через `helmet`, CORS, rate limiting, валидацию и централизованный обработчик ошибок.

## Технологии

- Node.js 18+
- Express
- MongoDB / Mongoose
- JSON Web Token
- Nodemailer
- Multer
- Pug для email-шаблонов
- Winston для логирования

## Структура проекта

- `server.js` — точка входа, проверка env, подключение к БД и запуск сервера.
- `app.js` — конфигурация Express, middleware и маршрутов.
- `config/` — подключение к MongoDB, JWT, логгер, rate limit и проверка env.
- `controllers/` — бизнес-логика API.
- `middleware/` — auth, admin, upload, language/theme, validation и обработка ошибок.
- `models/` — схемы MongoDB.
- `routes/` — маршруты API.
- `services/` — email, скидки и работа с паролями.
- `views/emails/` — HTML/Pug шаблоны писем.

## Установка

```bash
npm install
```

## Запуск

Разработка:

```bash
npm run dev
```

Продакшен:

```bash
npm start
```

Тесты:

```bash
npm test
```

Линтинг:

```bash
npm run lint
```

Форматирование:

```bash
npm run format
```

## Переменные окружения

Проект загружает `.env` через `dotenv` и валидирует обязательные переменные при старте. Минимально нужны:

- `MONGODB_URI`
- `JWT_ACCESS_SECRET`
- `JWT_REFRESH_SECRET`
- `EMAIL_HOST`
- `EMAIL_PORT`
- `EMAIL_USER`
- `EMAIL_PASS`

Рекомендуемые дополнительные переменные:

- `NODE_ENV`
- `PORT` (по умолчанию `5001`)
- `FRONTEND_URL`
- `CORS_ORIGIN`
- `COOKIE_DOMAIN`
- `COOKIE_SECURE`
- `COOKIE_SAME_SITE`
- `JWT_ACCESS_EXPIRE`
- `JWT_REFRESH_EXPIRE`
- `DEFAULT_LANGUAGE`
- `DEFAULT_THEME`
- `RATE_LIMIT_MAX`
- `AUTH_RATE_LIMIT_MAX`
- `LOG_LEVEL`
- `EMAIL_SECURE`
- `EMAIL_FROM`
- `EMAIL_FROM_NAME`

Подробное описание параметров есть в `envGuide.txt`.

## API

Базовый префикс: `/api`

### Auth

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `POST /api/auth/forgot-password`
- `POST /api/auth/reset-password/:token`
- `GET /api/auth/verify-email/:token`
- `POST /api/auth/resend-verification`
- `GET /api/auth/test`

### Products

- `GET /api/products`
- `GET /api/products/:id`
- `POST /api/products` — только admin, multipart form-data, поле `image`
- `PUT /api/products/:id` — только admin, multipart form-data, поле `image`
- `DELETE /api/products/:id` — только admin
- `POST /api/products/:id/restore` — только admin

### Cart

- `GET /api/cart`
- `POST /api/cart/add`
- `PUT /api/cart/update/:itemId`
- `DELETE /api/cart/remove/:itemId`
- `DELETE /api/cart/clear`

### Favorites

- `GET /api/favorites`
- `POST /api/favorites/add`
- `DELETE /api/favorites/remove/:productId`
- `GET /api/favorites/check/:productId`

### Newsletter

- `POST /api/newsletter/subscribe`
- `POST /api/newsletter/unsubscribe`
- `POST /api/newsletter/send` — только admin
- `GET /api/newsletter/subscribers` — только admin

### Discounts

- `GET /api/discounts`
- `GET /api/discounts/:id`
- `GET /api/discounts/product/:productId`
- `POST /api/discounts` — только admin
- `PUT /api/discounts/:id` — только admin
- `DELETE /api/discounts/:id` — только admin

### Settings

- `GET /api/settings`
- `POST /api/settings/language`
- `POST /api/settings/theme`
- `GET /api/settings/languages`
- `GET /api/settings/themes`

## Дополнительно

- `GET /health` — проверка статуса сервера и подключения к базе данных.
- Загружаемые изображения сохраняются в `public/uploads`.
- Авторизация принимает access token из cookie `accessToken` или из заголовка `Authorization: Bearer ...`.

## Примечания по запуску

- Сервер не стартует без обязательных env-переменных.
- Для production желательно задать корректные значения `CORS_ORIGIN`, `COOKIE_DOMAIN` и `EMAIL_SECURE`.
- Для работы с защищёнными маршрутами нужно получить токен через `/api/auth/login` или подтверждение email.