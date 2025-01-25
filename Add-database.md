## Построение минимального микросервиса с FastApi и тесты  
Применяемые механики:  
- загрузка файла `users.json` в память сервера
- валидация данных файла при запуске сервера `uvicorn`
- обработка исключений с помощью `HTTPException`
- обработка разных типов исключений с помощью `HTTPException`
- вынос чувствительных данных в файл `.env`
- параметризация тестов `@pytest.mark.parametrize()`  
- тестирование доступности сервера через модель `AppStatus` - установка простого флага, что база существует
- Использование библиотеки `fastapi-pagination` для базовой пагинации в эндпоинтах  
[fastapi-pagination](https://github.com/uriyyo/fastapi-pagination)  

## Доработаем микросервис - добавим базу данных  
1. Добавим реализацию базы данных (docker + postgres)
2. Обновим тесты  
Новые библиотеки в проекте:  
- `psycopg2-binary` - драйвер для работы с базой данных postgres  
- `sqlalchemy` 
- `sqlmodel` - позволяет использовать стандартные модели pydantic для описания моделей из базы данных

[SQLmodel](https://sqlmodel.tiangolo.com/)  

3. Получим с `docker hub` необходимый конфигурационный файл  `docker-compose.yml` и поместим в проект  
[docker hub](https://hub.docker.com/_/postgres)
4. Запустить Docker локально `C:\Program Files\Docker\Docker\Docker Desktop.exe`  
Docker container local

![Docker container local](https://github.com/MDN78/qaguru_advanced_1_2/blob/3_database/assets/docker_container.PNG)


5. Запуск командой 
```commandline
docker compose up -d
```

и перейти по адресу порта `http://localhost:8080/` и убедится что админка из файла `docker-compose.yml` активна  

Adminer

![Adminer](https://github.com/MDN78/qaguru_advanced_1_2/blob/3_database/assets/adminer.PNG)


Можем войти используя имя/пароль из docker файла: `Use postgres/example user/password credentials`  
Database
![Database](https://github.com/MDN78/qaguru_advanced_1_2/blob/3_database/assets/database.PNG)  

6. Остановка удаление запущенного контейнера Docker коммандой
```commandline
docker compose down
```
7. Добавить возможность доступа к базе данных извне, добавив в файл `docker-compose.yml` необходимую информацию  
```html
    ports:
      - 5432:5432
```
Данные будут храниться:
```html
volumes:
  db-data:
```
8. Прописать строку для доступа к базе данные sqlalchemy в env файле:  
`DATABASE_ENGINE=postgresql+psycopg2://postgres:example@localhost:5432/postgres`
9. 

