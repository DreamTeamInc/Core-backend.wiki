# Документация сервера к проекту Core:
Ссылка на репрезиторий https://github.com/DreamTeamInc/Core

## Запросы (адрес хоста: https://code-backend.herokuapp.com/)

### Создать ультрафиолетовую модель на наборе масок из активной модели под именем name - user/{user_id}/create_non_default_UF_model/{name}

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


Возращаемые данные: {"message":"model has successfully retrained"}, status=HTTP_200_OK или же ошибки

---------------------------------
