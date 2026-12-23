# Энергоимпульс — магазин техники с чат-ботом поддержки

Учебный проект: интернет-магазин гаджетов с онлайн-консультантом.
Сделан на FastAPI + SQLAlchemy + Alembic + JWT, фронтенд — один `index.html`
без сборки. Оформление — зелёно-розовая палитра, светлая и тёмная темы.

## Два способа посмотреть

**1. Только сайт (без сервера).** Откройте `index.html` в браузере.
Каталог, корзина, отзывы, вход и чат работают сразу: если API недоступен,
отвечает встроенный бот в браузере. Данные хранятся в `localStorage`.

**2. Полный стек.** Запустите API — он же отдаёт сайт по адресу
`http://127.0.0.1:8000`, сообщения чата сохраняются в базе.

## Установка

    python -m venv venv
    venv\Scripts\activate        # Windows
    source venv/bin/activate     # Linux / macOS
    pip install -r requirements.txt

## Миграции и запуск

    alembic upgrade head
    uvicorn app.main:app --reload

Сайт: http://127.0.0.1:8000
Swagger UI: http://127.0.0.1:8000/docs

База по умолчанию — SQLite-файл `energoimpuls.db` в корне проекта.
`DATABASE_URL` и `SECRET_KEY` можно переопределить переменными окружения.

## API

| Метод | Путь | Назначение |
|-------|------|------------|
| POST | `/auth/register` | Регистрация, возвращает JWT |
| POST | `/auth/login` | Вход, возвращает JWT |
| POST | `/chat/session` | Создать сессию чата (можно анонимно) |
| POST | `/chat/message` | Отправить сообщение, получить ответ бота |
| GET | `/chat/history/{session_id}` | История сессии (нужен JWT владельца) |

Примеры:

    curl -X POST http://127.0.0.1:8000/auth/register \
      -H "Content-Type: application/json" \
      -d '{"email":"user@mail.ru","password":"123456"}'

    curl -X POST http://127.0.0.1:8000/chat/session \
      -H "Authorization: Bearer <ТОКЕН>"

    curl -X POST http://127.0.0.1:8000/chat/message \
      -H "Content-Type: application/json" \
      -H "Authorization: Bearer <ТОКЕН>" \
      -d '{"session_id":1,"text":"Где мой заказ?"}'

    curl http://127.0.0.1:8000/chat/history/1 \
      -H "Authorization: Bearer <ТОКЕН>"

## Тесты

    pytest tests/ -v

## Структура

    app/
      main.py       — эндпоинты API, раздача сайта и статики
      bot.py        — правила бота (совпадение по ключевым словам)
      models.py     — таблицы users / sessions / messages
      schemas.py    — Pydantic-схемы
      security.py   — bcrypt и JWT
      config.py     — настройки из переменных окружения
      database.py   — движок SQLAlchemy и сессия
    alembic/        — миграции (0001_initial)
    tests/          — pytest: auth, сообщения, история, бот
    assets/         — изображения товаров
    index.html      — весь фронтенд: стили, разметка, скрипты
    products.json   — каталог для витрины

## Бот

`app/bot.py` отвечает по ключевым словам: приветствие, заказ/статус,
доставка, оплата, возврат, промокод `IMPULS15`, каталог, оператор,
благодарность, прощание. «Пока» срабатывает только как отдельное слово,
поэтому «покажи товары» уходит в правило про каталог. Те же правила
продублированы в `index.html` как запасной бот.

## Примечания

- Фронтендовая регистрация хранит пользователей в `localStorage`; при
  доступном API дополнительно запрашивает JWT, и сессии чата становятся
  привязанными к аккаунту.
- CORS открыт на `*`, `SECRET_KEY` по умолчанию учебный — для продакшена
  задайте свои значения и ограничьте источники.
- Оплата и оформление заказа — демонстрационные.
