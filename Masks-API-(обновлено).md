# Документация сервера к проекту Core:
Ссылка на репрезиторий https://github.com/DreamTeamInc/Core

## Запросы (адрес хоста: https://code-backend.herokuapp.com/)

## ИЗМЕНЕНИЯ

Можно получить все маски активной модели

mask/create добавляет созданную uv маску в активную uv модель

Можно удалить все маски активной модели


### Удалить все маски активной модели (ультрафиолетовой) - /user/{user_id}/delete_active_model_masks/

method: ```DELETE```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |

Возращаемые данные: {"message":"masks successfully deleted"}, статус 204 NO CONTENT

---------------------------------


### Получить все маски активной модели (ультрафиолетовой) - /user/{user_id}/active_model/masks

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |

Возращаемые данные: 

| key      | type     |
|----------|----------|
| classification | *string* (json в виде строки)|
| photo | *{"locaton": ..., "well": ..., "depth": ...}* |
| mask | *string* (фотка маски в .png формате) )|
| likes | *int* |
| user | *int* (id юзера) |
| model | *[model_id_1, model_id_2, ...]* (id моделей в которых есть эта маска)|
| users_who_like | *[user_id_1, user_id_2, ...]* (id юзеров которые лайкнули эту маску)|


---------------------------------


### Добавить маску к себе (в активную модель)/Убрать маску (из активной модели):

- /user/{user_id}/mask/{mask_id}/add

- /user/{user_id}/mask/{mask_id}/remove

method: ```PUT```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


Возращаемые данные (возвращаю активную модель, она должна быть единственная у каждого юзера, то есть он должен выбрать какую-то одну модель и сделать её активной, после чего в неё будут прилетать все маски, при нажатии "к себе"

| key      | type     |
|----------|----------|
| id | *int* |
| is_default | *bool* |
| mask_set | *[mask_id_1, mask_id_2, ...]*   |
| name | *string* |
| user | *int* (id юзера)|
| is_active | *bool* (всегда будет true!) |
| kind | *int* (```1``` - дневной свет, ```2``` - ультрафиолет)|

---------------------------------

### Создать маску - /mask/create

method: ```POST```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |

body:

| key      | type     |
|----------|----------|
| classification | *string* (json в виде строки)|
| mask | *string* (фотка маски в .png формате) )|
| likes | *int* |
| user | *int* (id юзера) |
| photo | *int* (id фото) |
| model | *[model_id_1, model_id_2, ...]* (id моделей в которых есть эта маска)|
| users_who_like | *[user_id_1, user_id_2, ...]* (id юзеров которые лайкнули эту маску)|


Возращаемые данные: (статус 201 или ошибка)


---------------------------------

### Получить все маски - /mask/all

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


Возращаемые данные:

| key      | type     |
|----------|----------|
| id | *int* |
| classification | *string* |
| mask | *string* |
| likes | *int* |
| user | *int* (id юзера) |
| photo | *int* (id фото) |
| model | *[model_id1, model_id2, ...]* (id моделей в которых есть эта маска)|
| users_who_like | *[user_id_1, user_id_2, ...]* (id юзеров которые лайкнули эту маску)|


---------------------------------

### PUT GET DELETE одну маску - /mask/{id}

method: ```GET```, ```PUT```, ```DELETE```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |

Возвращаемые данные:

| key      | type     |
|----------|----------|
| id | *int* |
| classification | *string* |
| mask | *string* |
| likes | *int* |
| user | *int* (id юзера) |
| photo | *int* (id фото) |
| model | *[model_id1, model_id2, ...]* (id моделей в которых есть эта маска)|
| users_who_like | *[user_id_1, user_id_2, ...]* (id юзеров которые лайкнули эту маску)|


(при удалении - статус  204 No Content)

---------------------------------