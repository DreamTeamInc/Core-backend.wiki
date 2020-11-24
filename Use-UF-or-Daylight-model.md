# Документация сервера к проекту Core:
Ссылка на репрезиторий https://github.com/DreamTeamInc/Core

## Запросы (адрес хоста: https://code-backend.herokuapp.com/)

### Разметить фотку с помощью ультрафиолетовой модели - user/{user_id}/photo/{photo_id}/use_uf_model/{model_id}

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |

Возращаемые данные:

| key      | type     |
|----------|----------|
| classification | *string* (json в виде строки)|
| mask | *string* (фотка маски в .png формате) )|
| likes | *int* |
| user | *int* (id юзера) |
| photo | *int* (id фото) |
| model | *[model_id_1, model_id_2, ...]* (id моделей в которых есть эта маска)|
| users_who_like | *[user_id_1, user_id_2, ...]* (id юзеров которые лайкнули эту маску)|

---------------------------------


### Разметить фотку с помощью дневной модели - /user/{user_id}/photo/{photo_id}/use_day_model/{model_id}

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |

Возращаемые данные: пока что просто json с сообщением об успехе, потом будет так же как в ультрафиолетовой

---------------------------------

### Получить маску из запроса выше - /user/{user_id}/photo/{photo_id}/get_mask_from_daylight_model/{model_id}/

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |

Возращаемые данные:

| key      | type     |
|----------|----------|
| classification | *string* (json в виде строки)|
| mask | *string* (фотка маски в .png формате) )|
| likes | *int* |
| user | *int* (id юзера) |
| photo | *int* (id фото) |
| model | *[model_id_1, model_id_2, ...]* (id моделей в которых есть эта маска)|
| users_who_like | *[user_id_1, user_id_2, ...]* (id юзеров которые лайкнули эту маску)|

ИЛИ, если маски ещё нет: {"error":"no mask yet"}, статус - HTTP 500 INTERNAL SERVER ERROR

---------------------------------
