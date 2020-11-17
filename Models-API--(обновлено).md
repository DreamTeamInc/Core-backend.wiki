# Документация сервера к проекту Core:
Ссылка на репрезиторий https://github.com/DreamTeamInc/Core

## Запросы (адрес хоста: https://code-backend.herokuapp.com/)

Добавились поля:

```is_active``` - флажок показывающий в какую модель попадают понравившиеся модели при нажатии ```к себе```

```mask_set``` -  маски которые есть в этой модели


Возможно что-то ещё...


### Получить активную модель - user/{user_id}/get_active_model

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


Возращаемые данные: массив из активных моделей (ну по идее должно быть одна уф и одна дневная)

| key      | type     |
|----------|----------|
| id | *int* |
| is_default | *bool* |
| is_active | *bool* |
| name | *string* |
| user | *int* |
| kind | *int* (```1``` - дневной свет, ```2``` - ультрафиолет)|
| mask_set | *[mask_id_1, mask_id_2, ...]*   |



---------------------------------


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
| mask_set | *[mask_id_1, mask_id_2, ...]*   |



Возращаемые данные: (статус 201 или ошибка)


---------------------------------

### Получить все модели пользователя - users/{user_id}/model/all

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


Возращаемые данные: массив из моделей 

| key      | type     |
|----------|----------|
| id | *int* |
| is_default | *bool* |
| is_active | *bool* |
| name | *string* |
| user | *int* |
| kind | *int* (```1``` - дневной свет, ```2``` - ультрафиолет)|
| mask_set | *[mask_id_1, mask_id_2, ...]*   |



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
| mask_set | *[mask_id_1, mask_id_2, ...]*   |


(при удалении - статус  204 No Content)

---------------------------------