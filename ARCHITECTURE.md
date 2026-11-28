# Архітектура масштабування

## Поточні межі

- `app.py` — 8-рядковий сумісний WSGI-вхід; він не містить маршрутів, SQL або бізнес-правил.
- `quiz_app/bootstrap.py` — composition root: створює Flask і Socket.IO та підключає URL-контролери.
- `quiz_app/routes.py` — перехідний HTTP-adapter для решти наявних URL. Публічний гайд (`guide.py`) і Малювалка (`drawing.py`) винесені в Blueprint-контролери; нові контролери мають розміщуватися в тематичних Blueprint-модулях, а не тут.
- `quiz_app/config.py` — конфігурація лише через змінні середовища.
- `quiz_app/database.py` — єдиний адаптер до SQLite та PostgreSQL, ініціалізація схеми й різниця між `?` та `%s` у SQL.
- `quiz_app/services/quiz_content.py` — завантаження, валідація та безпечне подання питань.
- `quiz_app/services/room_runtime.py` — стан поточної activity, quiz attempts і правила відновлення квіза.
- `quiz_app/services/participants.py` — reconnect identity, зовнішній вигляд, presence та lobby boost.
- `quiz_app/repositories/quizzes.py` — SQL-запити до вибраного в room квіза; repository не залежить від Flask.
- `templates/` і `static/` — лише інтерфейс; вони не містять правил збереження даних.

Локальний запуск без `DATABASE_URL` використовує SQLite у WAL-режимі. Для Docker і будь-якого багатокористувацького запуску обов'язковий PostgreSQL через `DATABASE_URL`.

## Контури в Docker

`web` — Flask/Gunicorn, stateless HTTP-процеси.

`db` — PostgreSQL з іменованим volume `postgres_data`.

`redis` — Socket.IO pub/sub для room events; не зберігає quiz results.

Запуск:

```bash
copy .env.example .env
# замінити SECRET_KEY, ADMIN_PASSWORD і POSTGRES_PASSWORD у .env
docker compose up --build
```

## Realtime: Socket.IO

WebSocket вже працює через Flask-SocketIO. Браузер підключається лише до своєї room, а сервер публікує `room:state`, `room:presence`, `room:results_updated` та `room:duel_updated`. PostgreSQL залишається джерелом істини, Redis — лише transport/pub-sub.

Поточний Docker node навмисно має один Gunicorn worker і 100 threads: Socket.IO для Gunicorn потребує sticky sessions для horizontal scaling. Для кількох `web` instances load balancer має забезпечувати sticky sessions, а Redis синхронізує події між ними.

Наступні технічні кроки для подальшого масштабування:

1. Винесення правил квіза, runtime та participant lifecycle у `quiz_app/services/` — виконано; наступними переносяться правила ДВИЖ-ДУЕЛЮ та Flash Question.
2. Додати load balancer зі sticky sessions перед кількома `web` instances.
3. Винести Socket.IO client з CDN у versioned локальний asset під час production packaging.
4. Додати персональні канали на кшталт `participant:{participant_id}` для приватних оновлень.
5. Залишити HTTP endpoints для команд і одноразового initial data load, а room changes доставляти через Socket.IO events.

PostgreSQL лишається джерелом істини; Redis не зберігає результати тесту.

## Мова домену: Rooms

Платформа не обмежується школою, тому в новій room-моделі не використовуємо
терміни `teacher` і `student` у назвах таблиць, API, сервісів або UI.

- **Room host** — людина, що створює кімнату; вона отримує право керувати
  кімнатою та запускати activity. У шкільному сценарії це може бути викладач,
  але це не системна роль «викладач».
- **Participant** — людина, що приєдналася до кімнати за кодом. У шкільному
  сценарії це може бути учень, але модель не обмежується учнями.
- **Room** — ізольований live-контекст для participants, activities, результатів
  і подій.

Майбутня схема використовує `rooms`, `room_hosts` (або host session) та
`participants`. Наявні `students` і глобальні roulette/results є legacy-шаром,
який буде поступово перенесений у межі конкретної room без зламу поточного quiz.
