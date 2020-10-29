# Документация сервера к проекту Core:
Ссылка на репрезиторий https://github.com/DreamTeamInc/Core

## Запросы (адрес хоста: https://code-backend.herokuapp.com/)

### Создать фотку - /photo/create

method: ```POST```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |

| id | *int* |
| photo_path | *string* |
| well | *string* |
| depth | *string* |
| location | *date* (```YYYY```-```MM```-```DD```)|
| kind | *int* (```1``` - дневной свет, ```2``` - ультрафиолет)|
| user | *int* (id юзера)|


Возращаемые данные: (статус 201 или ошибка)


---------------------------------


### Получить все фотки - /photo/all

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


Возращаемые данные:

| key      | type     |
|----------|----------|
| id | *int* |
| photo_path | *string* |
| well | *string* |
| depth | *string* |
| location | *date* (```YYYY```-```MM```-```DD```)|
| kind | *int* (```1``` - дневной свет, ```2``` - ультрафиолет)|
| user | *int* (id юзера)|

---------------------------------

### PUT GET DELETE одну фотку - /photo/{id}

method: ```GET```, ```PUT```, ```DELETE```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |

Возвращаемые данные:

| key      | type     |
|----------|----------|
| id | *int* |
| photo_path | *string* |
| well | *string* |
| depth | *string* |
| location | *date* (```YYYY```-```MM```-```DD```)|
| kind | *int* (```1``` - дневной свет, ```2``` - ультрафиолет)|
| user | *int* (id юзера)|

(при удалении - статус  204 No Content)

---------------------------------