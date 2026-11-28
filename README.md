# API Yatube

REST API для публикаций, групп и комментариев Yatube на Django REST Framework.
Все ресурсы доступны после аутентификации по токену. Изменять и удалять
посты и комментарии может только их автор. Группы доступны через API
только для чтения; создавать и редактировать их можно в админке.

## Запуск

Требуется Python 3.10 или новее.

```bash
git clone https://github.com/dydyvany11-max/api-yatube.git
cd api-yatube
python -m venv venv
source venv/bin/activate
# Windows: venv\Scripts\activate
pip install -r requirements.txt
cd yatube_api
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Эндпоинты

- `POST /api/v1/api-token-auth/` — получить токен по username и password.
- `GET, POST /api/v1/posts/` — список публикаций и создание поста.
- `GET, PUT, PATCH, DELETE /api/v1/posts/{post_id}/` — работа с постом.
- `GET /api/v1/groups/` и `/api/v1/groups/{group_id}/` — группы.
- `GET, POST /api/v1/posts/{post_id}/comments/` — комментарии поста.
- `GET, PUT, PATCH, DELETE /api/v1/posts/{post_id}/comments/{comment_id}/`
  — работа с комментарием.

Передавайте заголовок `Authorization: Token <токен>` во всех запросах
к ресурсам. Пример JSON для создания поста:

```json
{"text": "Моя публикация", "group": 1}
```

Поле group необязательно. Для создания комментария достаточно поля text;
автор определяется по токену, а пост — по URL.
Запросы без токена возвращают 401, изменение чужого контента — 403,
несуществующие объекты — 404, некорректные данные — 400.

## Проверка

Из корня репозитория с активированным окружением:

```bash
pytest
```

В `postman_collection/` находится дополнительная коллекция запросов.
