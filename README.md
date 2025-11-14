# Todo App (Frontend + Backend)

## Как запустить

### Backend

1. Установи зависимости (создай venv рекомендовано):

cd backend
pip install -r requirements.txt

2. Запусти сервер:

python todo.py

Сервер будет доступен на `http://127.0.0.1:8333`.

### Frontend

Просто открой `frontend/index.html` в браузере (или через простой HTTP-сервер).
Пример через Python:

cd frontend
python -m http.server 5500

Открой `http://127.0.0.1:5500` в браузере.

## Примечания

- Для разработки CORS разрешён на все источники (`allow_origins=["*"]`). В продакшене поменяй на конкретный origin.
- Базы создаются автоматически при старте сервера.
