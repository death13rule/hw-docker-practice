## Выполненная работа

### Задача 1. Образ Python-приложения

- Добавлен multistage-файл `Dockerfile.python` на основе `python:3.12-slim`.
- В образ копируются файлы проекта с помощью `COPY . .`.
- Команда запуска приложения — `uvicorn main:app` на порту `5000`.
- Добавлен `.dockerignore`.
- Сборка образа `shvirtd-example-python:task1` завершилась успешно.

![alt text](https://github.com/death13rule/hw-docker-practice/blob/ad2b076611e12873cf1e742b74709add970f1cec/Screenshots/1.png)  
![alt text](https://github.com/death13rule/hw-docker-practice/blob/ad2b076611e12873cf1e742b74709add970f1cec/Screenshots/2.png)  

### Задача 3. Docker Compose

- Добавлен `compose.yaml`, подключающий существующий `proxy.yaml` через `include`.
- Описаны сервисы `web` и `db` в сети `backend`.
- Для приложения и MySQL заданы фиксированные IP-адреса `172.20.0.5` и `172.20.0.10`.
- Параметры подключения к БД передаются через переменные из `.env`.
- После запуска запрос к `http://127.0.0.1:8090` возвращает время и IP-адрес клиента.
- Подключение к MySQL и запись запросов в таблицу `requests` проверены SQL-запросом.

![alt text](https://github.com/death13rule/hw-docker-practice/blob/ad2b076611e12873cf1e742b74709add970f1cec/Screenshots/3.png)  
![alt text](https://github.com/death13rule/hw-docker-practice/blob/ad2b076611e12873cf1e742b74709add970f1cec/Screenshots/4.png)  

### Задача 4. Развёртывание в Yandex Cloud

- Создана Linux-ВМ с публичным IP-адресом `51.250.9.110`.
- Установлены Docker Engine и Docker Compose plugin.
- Скрипт `deploy.sh` клонирует репозиторий в `/opt/hw-docker-in-practice` и запускает проект.
- Приложение доступно по адресу `http://51.250.9.110:8090`.
- Внешний HTTP-запрос прошёл через Nginx и HAProxy к FastAPI; запросы записались в MySQL.
- Работа базы данных на ВМ проверена SQL-запросом к таблице `requests`.  

Репозиторий: [death13rule/hw-docker-in-practice](https://github.com/death13rule/hw-docker-in-practice)  

![alt text](https://github.com/death13rule/hw-docker-practice/blob/ad2b076611e12873cf1e742b74709add970f1cec/Screenshots/5.png)  
![alt text](https://github.com/death13rule/hw-docker-practice/blob/ad2b076611e12873cf1e742b74709add970f1cec/Screenshots/6.png)  
![alt text](https://github.com/death13rule/hw-docker-practice/blob/ad2b076611e12873cf1e742b74709add970f1cec/Screenshots/7.png)  

### Задача 6. Извлечение Terraform из Docker-образа
- Загружен образ `hashicorp/terraform:latest`.
- С помощью `dive` найден файл `/bin/terraform`.
- Образ сохранён командой `docker save`; бинарный файл извлечён из слоя образа на локальный компьютер.
- Проверка подтвердила, что это исполняемый бинарный файл Linux `x86-64`. Запуск показал Terraform `v1.17.2` для `linux_amd64`.

![alt text](https://github.com/death13rule/hw-docker-practice/blob/ad2b076611e12873cf1e742b74709add970f1cec/Screenshots/8.png)  
![alt text](https://github.com/death13rule/hw-docker-practice/blob/ad2b076611e12873cf1e742b74709add970f1cec/Screenshots/9.png)  
![alt text](https://github.com/death13rule/hw-docker-practice/blob/ad2b076611e12873cf1e742b74709add970f1cec/Screenshots/10.png)  
![alt text](https://github.com/death13rule/hw-docker-practice/blob/ad2b076611e12873cf1e742b74709add970f1cec/Screenshots/11.png)  

