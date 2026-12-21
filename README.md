# API Yatube

REST API социальной сети Yatube: посты, комментарии и сообщества.

Аутентификация по токену. Читать контент могут только авторизованные пользователи. Изменять и удалять пост или комментарий может только автор; при попытке изменить чужие данные API возвращает `403 Forbidden`.

## Стек

- Python 3
- Django 5.2
- Django REST Framework 3.17
- TokenAuthentication

## Запуск

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cd yatube_api
python manage.py migrate
python manage.py runserver
```

API будет доступно по адресу `http://127.0.0.1:8000/api/v1/`.

## Аутентификация

Получить токен:

```http
POST /api/v1/api-token-auth/
Content-Type: application/json

{"username": "user", "password": "password"}
```

Дальше передавать заголовок:

```http
Authorization: Token <токен>
```

## Эндпоинты

| Метод | URL | Описание |
| --- | --- | --- |
| POST | `/api/v1/api-token-auth/` | Получить токен |
| GET, POST | `/api/v1/posts/` | Список постов / создать пост |
| GET, PUT, PATCH, DELETE | `/api/v1/posts/{id}/` | Пост по id |
| GET, POST | `/api/v1/posts/{id}/comments/` | Комментарии поста / создать комментарий |
| GET, PUT, PATCH, DELETE | `/api/v1/posts/{id}/comments/{comment_id}/` | Комментарий по id |
| GET | `/api/v1/groups/` | Список сообществ |
| GET | `/api/v1/groups/{id}/` | Сообщество по id |

## Тесты

```bash
pytest
```

Коллекция Postman лежит в `postman_collection/`.
