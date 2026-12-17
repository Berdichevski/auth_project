# Аутентификация и роли в Django REST Framework

API для регистрации, входа и работы с профилем. Для входа используются JWT, пароли хранятся в виде хешей bcrypt. Пример с каталогом товаров показывает, как роль меняет доступ к одним и тем же данным.

| Роль | Доступ к товарам в примере |
| --- | --- |
| `admin` | Все товары |
| `manager` | Все товары |
| `user` | Товары, у которых `owner_id` совпадает с ID пользователя |

Права задаются через модели `Role`, `BusinessElement` и `AccessRoleRule`.

## Локальный запуск

Нужны Python и PostgreSQL. В корне проекта создай файл `.env` со значениями `DJANGO_SECRET_KEY`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST` и `DB_PORT`.

В PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Проверка прав на примере каталога

В отдельном терминале открой `python manage.py shell` и выполни код ниже в пустой локальной базе. Учётные записи предназначены для этого примера.

```python
from access.models import Role,BusinessElement,AccessRoleRule
from accounts.models import User

r_admin=Role.objects.create(name='admin')
r_manager=Role.objects.create(name='manager')
r_user=Role.objects.create(name='user')
r_guest=Role.objects.create(name='guest')

el_users=BusinessElement.objects.create(name='users')
el_products=BusinessElement.objects.create(name='products')
el_orders=BusinessElement.objects.create(name='orders')

for el in (el_users,el_products,el_orders):
    AccessRoleRule.objects.create(role=r_admin, element=el,
        read_permission=True, read_all_permission=True,
        create_permission=True,
        update_permission=True, update_all_permission=True,
        delete_permission=True, delete_all_permission=True)

AccessRoleRule.objects.create(role=r_user, element=el_users,
    read_permission=True, update_permission=True, delete_permission=True)
AccessRoleRule.objects.create(role=r_user, element=el_products,
    read_permission=True, create_permission=True, update_permission=True, delete_permission=True)
AccessRoleRule.objects.create(role=r_user, element=el_orders,
    read_permission=True, create_permission=True, update_permission=True, delete_permission=True)

AccessRoleRule.objects.create(role=r_manager, element=el_products,
    read_permission=True, read_all_permission=True, create_permission=True, update_permission=True, update_all_permission=True)
AccessRoleRule.objects.create(role=r_manager, element=el_orders,
    read_permission=True, read_all_permission=True)

User.objects.create_user(email='admin@example.com', password='admin123', first_name='Admin', last_name='Root', role=r_admin)
User.objects.create_user(email='user1@example.com', password='user12345', first_name='Ivan', last_name='Ivanov', role=r_user)
User.objects.create_user(email='user2@example.com', password='user12345', first_name='Petr', last_name='Petrov', role=r_user)
```

Отправь `GET http://127.0.0.1:8000/api/products/` без токена. Ожидается ответ `401`. Затем войди через `POST /api/login/` и повтори запрос с заголовком `Authorization: Bearer <token>`. Администратор увидит все демонстрационные товары. Для обычного пользователя сервер отфильтрует товары по его ID. Если у роли нет права на чтение каталога, сервер вернёт `403`.

## Маршруты

| Задача | Маршрут |
| --- | --- |
| Регистрация и вход | `POST /api/register/`, `POST /api/login/`, `POST /api/logout/` |
| Профиль | `GET`, `PUT`, `DELETE /api/profile/` |
| Каталог | `GET /api/products/` |
| Правила и роли | `/api/access-rules/`, `/api/roles/`, `/api/elements/` |

Тесты находятся в [accounts/tests](accounts/tests) и [access/tests](access/tests). Для запуска используй `python manage.py test` с локальным PostgreSQL.

