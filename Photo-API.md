# Документация сервера к проекту Core:
Ссылка на репрезиторий https://github.com/DreamTeamInc/Core

## Запросы (адрес хоста: https://code-backend.herokuapp.com/)

# ИЗМЕНЕНО
Вместо ```photo_path``` теперь ```photo``` и в нём хранится фотка в виде байтовой строки

### Получить все фотки по 
1. Месторождению: - /photo/locations/{location}
2. Скважине /photo/wells/{well}

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


Возращаемые данные:
Список из фоток с меторождением {location} (или скважиной {well}) или пустой список, если таких нет

| key      | type     |
|----------|----------|
| id | *int* |
| photo | *string* |
| well | *string* |
| depth | *int* |
| location | *string* |
| kind | *int* (```1``` - дневной свет, ```2``` - ультрафиолет)|
| user | *int* (id юзера)|

---------------------------------


### Создать фотку - /photo/create

method: ```POST```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |
| photo | *string* |
| well | *string* |
| depth | *int* |
| location | *string* |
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
| photo | *string* |
| well | *string* |
| depth | *int* |
| location | *string* |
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
| photo | *string* |
| well | *string* |
| depth | *int* |
| location | *string* |
| kind | *int* (```1``` - дневной свет, ```2``` - ультрафиолет)|
| user | *int* (id юзера)|

(при удалении - статус  204 No Content)

---------------------------------