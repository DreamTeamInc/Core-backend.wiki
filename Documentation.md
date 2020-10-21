# Документация сервера к проекту Core:
Ссылка на репрезиторий https://github.com/DreamTeamInc/Core

## Запросы (адрес хоста: https://code-backend.herokuapp.com/)

### Получить всех пользователей - /users

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


Возращаемые данные:

| key      | type     |
|----------|----------|
| id | *int* |
| first_name | *string* |
| second_name | *string* |
| patronymic | *string* |
| birth_date | *date* (```YYYY```-```MM```-```DD```)|
| email | *string* |
| password | *string* |
| company | *string* |
| position | *string* |
| sex | *int* (```1``` - мужской, ```2``` - женский)|
| is_su | *date* (```YYYY```-```MM```-```DD```)|
| created_date | *date* |


---------------------------------

### Получить одного пользователя - /users/{id}

method: ```GET```

headers: ?

Возращаемые данные:

| key      | type     |
|----------|----------|
| id | *int* |
| first_name | *string* |
| second_name | *string* |
| patronymic | *string* |
| birth_date | *date* (```YYYY```-```MM```-```DD```)|
| email | *string* |
| password | *string* |
| company | *string* |
| position | *string* |
| sex | *int* (```1``` - мужской, ```2``` - женский)|
| is_su | *date* (```YYYY```-```MM```-```DD```)|
| created_date | *date* |


---------------------------------

### Изменить одного пользователя - /users/{id}

method: ```PUT```

headers: ?

body:

| key      | type     |
|----------|----------|
| id | *int* |
| first_name | *string* |
| second_name | *string* |
| patronymic | *string* |
| birth_date | *date* (```YYYY```-```MM```-```DD```)|
| email | *string* |
| password | *string* |
| company | *string* |
| position | *string* |
| sex | *int* (```1``` - мужской, ```2``` - женский)|
| is_su | *date* (```YYYY```-```MM```-```DD```)|
| created_date | *date* |

Возвращаемых данных нет

---------------------------------------------------------------------


### Создать одного пользователя - /users/{id}

method: ```POST```

headers: ?

body:

| key      | type     |
|----------|----------|
| id | *int* |
| first_name | *string* |
| second_name | *string* |
| patronymic | *string* |
| birth_date | *date* (```YYYY```-```MM```-```DD```)|
| email | *string* |
| password | *string* |
| company | *string* |
| position | *string* |
| sex | *int* (```1``` - мужской, ```2``` - женский)|
| is_su | *date* (```YYYY```-```MM```-```DD```)|
| created_date | *date* |

Возвращаемых данных нет

---------------------------------------------------------------------


### Удалить одного пользователя - /users/{id}

method: ```DELETE```

headers: ?

body: 

| key      | type     |
|----------|----------|
| id | *int* |

Возвращаемых данных нет

----------------------------------------------------------------------------------------

