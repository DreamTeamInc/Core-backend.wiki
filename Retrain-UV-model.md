# Документация сервера к проекту Core:
Ссылка на репрезиторий https://github.com/DreamTeamInc/Core

## Запросы (адрес хоста: https://code-backend.herokuapp.com/)

### Обучить ультрафиолетовую модель на наборе масок - retrain_uf_model/{model_id}

method: ```PUT```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


body:

| key           | value              |
|---------------|--------------------|
| masks | [mask_id_1, mask_id_2, ...] (id масок, на которых надо обучить модель)|

Возращаемые данные: {"message":"model has successfully retrained"}, status=HTTP_200_OK

---------------------------------
