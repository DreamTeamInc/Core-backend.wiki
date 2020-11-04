# Документация сервера к проекту Core:
Ссылка на репрезиторий https://github.com/DreamTeamInc/Core

## Запросы (адрес хоста: https://code-backend.herokuapp.com/)


# ГРЯДУТ ИЗМЕНЕНИЯ!!! 
В ```classification``` будет хранится ```json``` в виде строки что-то типа : '{"100" : "Отсутствует","200" : "Насыщенное","300" : "Карбонатное"}', числа 100 200 300 будут в маске (это просто массив равный по размерам фотке), которая будет хранится в поле ```mask``` тоже в виде ```текстовой строки``` (что-то типа "100,100,100,100,100,...\n200,200..." то есть надо будет как-то строку в массив переделывать и обратно, если есть идеи получше пужалуста скажити

### Получить все маски у фотки - /photo/{photo_id}/masks

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |

Возращаемые данные:

| key      | type     |
|----------|----------|
| masks  | *[mask1, mask2, ...]* (mask1: id, classification_path, path, likes, user, photo, model) |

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
| classification | *string* |
| mask | *string* |
| likes | *int* |
| user | *int* (id юзера) |
| photo | *int* (id фото) |
| model | *[model_id1, model_id2, ...]* (id моделей в которых есть эта маска)|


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

(при удалении - статус  204 No Content)

---------------------------------