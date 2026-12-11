# API Yatube

REST API для бэкенда Yatube: посты, группы и комментарии. Аутентификация по токену (TokenAuthentication).

**Автор:** RechkalovAA  
**Репозиторий:** [https://github.com/RechkalovAA/api-yatube](https://github.com/RechkalovAA/api-yatube)

## Стек

- Python 3.12+
- Django 5.1
- Django REST Framework 3.15

## Установка и запуск

```bash
python3.12 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python yatube_api/manage.py migrate
python yatube_api/manage.py runserver
```

API доступен по адресу `http://127.0.0.1:8000/api/v1/`.

## Аутентификация

Получение токена:

```http
POST /api/v1/api-token-auth/
Content-Type: application/json

{"username": "...", "password": "..."}
```

В дальнейших запросах передавайте заголовок:

```http
Authorization: Token <ваш_токен>
```

Доступ к API только для аутентифицированных пользователей. Изменять и удалять посты и комментарии может только их автор.

## Эндпоинты

| Метод | URL | Описание |
|-------|-----|----------|
| POST | `/api/v1/api-token-auth/` | Получить токен |
| GET, POST | `/api/v1/posts/` | Список постов / создать пост |
| GET, PUT, PATCH, DELETE | `/api/v1/posts/{id}/` | Операции с постом |
| GET | `/api/v1/groups/` | Список групп |
| GET | `/api/v1/groups/{id}/` | Группа по id |
| GET, POST | `/api/v1/posts/{post_id}/comments/` | Комментарии поста |
| GET, PUT, PATCH, DELETE | `/api/v1/posts/{post_id}/comments/{id}/` | Операции с комментарием |

## Тесты

```bash
pytest
flake8 yatube_api/
```

## Postman

В каталоге `postman_collection/` есть коллекция запросов и скрипт `set_up_data.sh` для подготовки тестовых данных (скрипт очищает БД).
