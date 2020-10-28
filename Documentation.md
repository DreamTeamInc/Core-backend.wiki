# Документация сервера к проекту Core:
Ссылка на репрезиторий https://github.com/DreamTeamInc/Core

## Запросы (адрес хоста: https://code-backend.herokuapp.com/)

### Авторизован ли - /auth

method: ```GET```

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


Возращаемые данные:

| key      | type     |
|----------|----------|
| isAuthorized  | *bool* |
| id | *int* |
| first_name | *string* |
| second_name | *string* |
| patronymic | *string* |
| birth_date | *date* (```YYYY```-```MM```-```DD```)|
| email | *string* |
| company | *string* |
| position | *string* |
| sex | *int* (```1``` - мужской, ```2``` - женский)|
| is_su | *bool* |
| created_date | *date* (```YYYY```-```MM```-```DD```) |

---------------------------------

### Вход - /auth

method: ```POST```

body: 

| key      | type     |
|----------|----------|
| email | *string* |
| password | *string* |

Возращаемые данные:

| key   | value            |
|-------|------------------|
| isAuthorized  | *bool* |
| id  | *int* |
| first_name | *string* |
| second_name | *string* |
| patronymic | *string* |
| birth_date | *date* (```YYYY```-```MM```-```DD```)|
| email | *string* |
| company | *string* |
| position | *string* |
| sex | *int* (```1``` - мужской, ```2``` - женский)|
| is_su | *bool* |
| created_date | *date* (```YYYY```-```MM```-```DD```) |


---------------------------------


### Выход - /auth

method: ```DELETE```

Возращаемые данные:

| key      | type     |
|----------|----------|
| isAuthorized  | *bool* |

---------------------------------

### Регистрация - users/create

method: ```POST```

body:

| key      | type     |
|----------|----------|
| first_name | *string* |
| second_name | *string* |
| patronymic | *string* |
| birth_date | *date* (```YYYY```-```MM```-```DD```)|
| email | *string* |
| password | *string* |
| company | *string* |
| position | *string* |
| sex | *int* (```1``` - мужской, ```2``` - женский)|

Возвращаемые данные:

| key   | value            |
|-------|------------------|
| id  | *int* |

-------------------------------------

### Поставить лайк маске - /photo/{photo_id}/like_mask/{mask_id}

method: ```PUT```

Возращаемые данные:

| key      | type     |
|----------|----------|
| likes  | *int* |

---------------------------------

### Убрать лайк у маски - /photo/{photo_id}/dislike_mask/{mask_id}

method: ```PUT```

Возращаемые данные:

| key      | type     |
|----------|----------|
| likes  | *int* |

---------------------------------

### Получить все маски у фотки - /photo/{photo_id}/masks

method: ```GET```

Возращаемые данные:

| key      | type     |
|----------|----------|
| masks  | *[mask1, mask2, ...]* (mask1: id, classification_path, path, likes, user, photo, model |

---------------------------------

### Получить все скважины - /wells/all

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


Возращаемые данные:

| key      | type     |
|----------|----------|
| wells | *[well1, well2, well3...]* |


---------------------------------

### Получить все месторождения - /locations/all

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


Возращаемые данные:

| key      | type     |
|----------|----------|
| locations | *[location1, location2, location3...]* |


---------------------------------

### Получить все скважины по месторождению - /wells/{location}

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


Возращаемые данные:

| key      | type     |
|----------|----------|
| wells_in_location | *[well1, well2, well3...]* |


---------------------------------


### Получить всех пользователей (без пароля) - /users/all

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


Возращаемые данные:

| key      | type     |
|----------|----------|
| id | *int* |
| first_name | *string* |
| second_name | *string* |
| patronymic | *string* |
| birth_date | *date* (```YYYY```-```MM```-```DD```)|
| email | *string* |
| password | *string* |
| company | *string* |
| position | *string* |
| sex | *int* (```1``` - мужской, ```2``` - женский)|
| is_su | *bool* |
| created_date | *date* (```YYYY```-```MM```-```DD```) |


---------------------------------

### Получить одного пользователя - /users/{id}

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


Возращаемые данные:

| key      | type     |
|----------|----------|
| id | *int* |
| first_name | *string* |
| second_name | *string* |
| patronymic | *string* |
| birth_date | *date* (```YYYY```-```MM```-```DD```)|
| email | *string* |
| password | *string* |
| company | *string* |
| position | *string* |
| sex | *int* (```1``` - мужской, ```2``` - женский)|
| is_su | *bool* |
| created_date | *date* (```YYYY```-```MM```-```DD```) |


---------------------------------

### Изменить одного пользователя - /users/{id}

method: ```PUT```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


body:

| key      | type     |
|----------|----------|
| id | *int* |
| first_name | *string* |
| second_name | *string* |
| patronymic | *string* |
| birth_date | *date* (```YYYY```-```MM```-```DD```)|
| email | *string* |
| password | *string* |
| company | *string* |
| position | *string* |
| sex | *int* (```1``` - мужской, ```2``` - женский)|
| is_su | *bool* |
| created_date | *date* (```YYYY```-```MM```-```DD```) |

Возвращаемых данных нет

---------------------------------------------------------------------


### Создать одного пользователя - /users/create

method: ```POST```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


body:

| key      | type     |
|----------|----------|
| id | *int* |
| first_name | *string* |
| second_name | *string* |
| patronymic | *string* |
| birth_date | *date* (```YYYY```-```MM```-```DD```)|
| email | *string* |
| password | *string* |
| company | *string* |
| position | *string* |
| sex | *int* (```1``` - мужской, ```2``` - женский)|
| is_su | *bool* |
| created_date | *date* (```YYYY```-```MM```-```DD```) |

Возвращаемых данных нет

---------------------------------------------------------------------


### Удалить одного пользователя - /users/{id}

method: ```DELETE```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Bearer ```token``` |


body: 

| key      | type     |
|----------|----------|
| id | *int* |

Возвращаемых данных нет

----------------------------------------------------------------------------------------

