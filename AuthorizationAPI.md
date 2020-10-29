# Документация сервера к проекту Core:
Ссылка на репрезиторий https://github.com/DreamTeamInc/Core

## Запросы (адрес хоста: https://code-backend.herokuapp.com/)

### Авторизован ли - /auth

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


Возращаемые данные:

| key      | type     |
|----------|----------|
| isAuthorized  | *bool* |
| id | *int* |
| first_name | *string* |
| second_name | *string* |
| patronymic | *string* |
| birth_date | *date* (```YYYY```-```MM```-```DD```)|
| email | *string* |
| company | *string* |
| position | *string* |
| sex | *int* (```1``` - мужской, ```2``` - женский)|
| is_su | *bool* |
| created_date | *date* (```YYYY```-```MM```-```DD```) |

---------------------------------

### Вход - /auth

method: ```POST```

body: 

| key      | type     |
|----------|----------|
| email | *string* |
| password | *string* |

Возращаемые данные:

| key   | value            |
|-------|------------------|
| isAuthorized  | *bool* |
| id  | *int* |
| first_name | *string* |
| second_name | *string* |
| patronymic | *string* |
| birth_date | *date* (```YYYY```-```MM```-```DD```)|
| email | *string* |
| company | *string* |
| position | *string* |
| sex | *int* (```1``` - мужской, ```2``` - женский)|
| is_su | *bool* |
| created_date | *date* (```YYYY```-```MM```-```DD```) |


---------------------------------


### Выход - /auth

method: ```DELETE```

Возращаемые данные:

| key      | type     |
|----------|----------|
| isAuthorized  | *bool* |

---------------------------------

### Регистрация - users/create

method: ```POST```

body:

| key      | type     |
|----------|----------|
| first_name | *string* |
| second_name | *string* |
| patronymic | *string* |
| birth_date | *date* (```YYYY```-```MM```-```DD```)|
| email | *string* |
| password | *string* |
| company | *string* |
| position | *string* |
| sex | *int* (```1``` - мужской, ```2``` - женский)|

Возвращаемые данные:

| key   | value            |
|-------|------------------|
| id  | *int* |

-------------------------------------