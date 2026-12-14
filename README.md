Yatube — это платформа для блогов. Этот лог-сервис предлагает возможность зарегистрироваться, 
создать, отредактировать или удалить собственный пост, прокомментировать пост другого автора 
и подписаться на него.
Через этот интерфейс сможет работать мобильное приложение или чат-бот. 
Данные через этот API можно будет передавать и на фронтенд.

### Как запустить проект:

Cоздать и активировать виртуальное окружение:

```
python3 -m venv env
```

```
source env/bin/activate
```

```
python3 -m pip install --upgrade pip
```

Установить зависимости из файла requirements.txt:

```
pip install -r requirements.txt
```

Выполнить миграции:

```
python3 manage.py migrate
```

Запустить проект:

```
python3 manage.py runserver
```

### Как тестировать проект:
В Postman запросы вводить в поле Body -> row -> выбрать формат JSON

1. Создание, получение публикации
```
POST http://127.0.0.1:8000/api/v1/posts/
{
  "text": "string",
  "image": "string",
  "group": 0
}
```
```
GET  http://127.0.0.1:8000/api/v1/posts/
```

2. Получение, обновление, частичное обновление, удаление публикации
```
GET    http://127.0.0.1:8000/api/v1/posts/{id}/
PUT    http://127.0.0.1:8000/api/v1/posts/{id}/
PATCH  http://127.0.0.1:8000/api/v1/posts/{id}/
{
"text": "string",
"image": "string",
"group": 0
}
```
```
DELETE http://127.0.0.1:8000/api/v1/posts/{id}/
```

3. Добавление, получение комментариев
```
POST http://127.0.0.1:8000/api/v1/posts/{post_id}/comments/
{
  "text": "string"
}
```
```
GET  http://127.0.0.1:8000/api/v1/posts/{post_id}/comments/
```

4. Получение, обновление, частичное обновление, удаление комментария
```
GET    http://127.0.0.1:8000/api/v1/posts/{post_id}/comments/{id}/
PUT    http://127.0.0.1:8000/api/v1/posts/{post_id}/comments/{id}/
PATCH  http://127.0.0.1:8000/api/v1/posts/{post_id}/comments/{id}/
{
"text": "string"
}
```
```
DELETE http://127.0.0.1:8000/api/v1/posts/{post_id}/comments/{id}/
```

5. Список сообществ и информация о сообществе
```
GET http://127.0.0.1:8000/api/v1/groups/
GET http://127.0.0.1:8000/api/v1/groups/{id}/
```
6. Подписки
```
GET  http://127.0.0.1:8000/api/v1/follow/
POST http://127.0.0.1:8000/api/v1/follow/
```
```
{
"following": "string"
}
```
7. JWT-токен
```
POST http://127.0.0.1:8000/api/v1/jwt/create/
{
  "username": "string",
  "password": "string"
}
```
```
POST http://127.0.0.1:8000/api/v1/jwt/refresh/
POST http://127.0.0.1:8000/api/v1/jwt/verify/
```

### Авторизация в Postman:
В разделе Headers:
- в поле Key выбрать Authorization
- в поле Value написать Bearer <access_token>
