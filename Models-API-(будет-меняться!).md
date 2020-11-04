# Документация сервера к проекту Core:
Ссылка на репрезиторий https://github.com/DreamTeamInc/Core

## Запросы (адрес хоста: https://code-backend.herokuapp.com/)

# ГРЯДУТ ИЗМЕНЕНИЯ!!! 
Добавятся поля:
 ```is_active``` - флажок показывающий в какую модель попадают понравившиеся модели при нажатии ```к себе```
```kind``` - модель для ультрафиолета или дневного
Возможно что-то ещё...

### Создать модель - /model/create

method: ```POST```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |

body:

| key      | type     |
|----------|----------|
| is_default | *bool* |
| name | *string* |
| user | *int* (id юзера)|
| is_active | *bool* |
| kind | *int* (```1``` - дневной свет, ```2``` - ультрафиолет)|


Возращаемые данные: (статус 201 или ошибка)


---------------------------------

### Получить все модели - /model/all

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


Возращаемые данные:

| key      | type     |
|----------|----------|
| id | *int* |
| is_default | *bool* |
| name | *string* |
| user | *int* (id юзера)|
| is_active | *bool* |
| kind | *int* (```1``` - дневной свет, ```2``` - ультрафиолет)|

---------------------------------

### PUT GET DELETE одну модель - /model/{id}

method: ```GET```, ```PUT```, ```DELETE```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |

Возвращаемые данные:

| key      | type     |
|----------|----------|
| id | *int* |
| is_default | *bool* |
| name | *string* |
| user | *int* (id юзера)|
| is_active | *bool* |
| kind | *int* (```1``` - дневной свет, ```2``` - ультрафиолет)|

(при удалении - статус  204 No Content)

---------------------------------