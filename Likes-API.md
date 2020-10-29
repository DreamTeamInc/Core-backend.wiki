# Документация сервера к проекту Core:
Ссылка на репрезиторий https://github.com/DreamTeamInc/Core

## Запросы (адрес хоста: https://code-backend.herokuapp.com/)

### Поставить лайк маске - /photo/{photo_id}/like_mask/{mask_id}

method: ```PUT```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |

Возращаемые данные:

| key      | type     |
|----------|----------|
| likes  | *int* |

---------------------------------

### Убрать лайк у маски - /photo/{photo_id}/dislike_mask/{mask_id}

method: ```PUT```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |

Возращаемые данные:

| key      | type     |
|----------|----------|
| likes  | *int* |

---------------------------------