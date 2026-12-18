# Kittygram

## Описание проекта

Kittygram — веб-приложение для публикации фотографий
домашних котов и информации о них.

Пользователи могут регистрироваться, добавлять фотографии
своих питомцев, указывать их имена, год рождения, цвет
и достижения.

Цель проекта — создание контейнеризированного веб-приложения
с автоматизированным тестированием, сборкой и публикацией
Docker-образов с помощью GitHub Actions.

## Функциональные возможности

- Регистрация и авторизация пользователей.
- Добавление фотографий котов.
- Просмотр карточек питомцев.
- Редактирование и удаление собственных публикаций.
- Добавление достижений питомцев.
- Хранение данных в PostgreSQL.
- Хранение пользовательских изображений в Docker volumes.
- Автоматическое тестирование проекта.
- Автоматическая публикация образов на Docker Hub.
- Отправка уведомлений в Telegram.

## Стек технологий

### Backend

- Python 3.10
- Django 3.2.3
- Django REST Framework
- Djoser
- Gunicorn
- PostgreSQL 13

### Frontend

- JavaScript
- React
- Node.js
- npm

### Инфраструктура

- Docker
- Docker Compose
- Nginx
- GitHub Actions
- Docker Hub
- Telegram Bot API

### Тестирование

- Pytest
- Django TestCase
- Ruff
- Jest

## Архитектура проекта

Приложение состоит из четырёх контейнеров.

| Контейнер | Назначение |
|---|---|
| db | База данных PostgreSQL |
| backend | Сервер Django REST API |
| frontend | Копирование сборки React в общий том |
| gateway | Nginx и маршрутизация запросов |

Для хранения данных используются Docker volumes.

| Volume | Назначение |
|---|---|
| pg_data | Данные PostgreSQL |
| static | Статические файлы Django и React |
| media | Загруженные изображения |

## Установка и запуск

### 1. Предварительные требования

Для запуска проекта необходимо установить:

- Git
- Docker
- Docker Compose

Команды ниже предназначены для Linux или Ubuntu в WSL 2.

### 2. Клонирование репозитория

```bash
git clone https://github.com/serkapro/kittygram_final.git kittygram_serkapro
cd kittygram_serkapro
```

Для сетевых тестов укажите в tests.yml поля kittygram_domain и taski_domain. Нужны полные HTTPS-адреса двух приложений на одном IP. Для локального запуска эти поля не используются.

### 3. Настройка переменных окружения

Создайте файл .env на основе примера:

```bash
cp .env.example .env
```

Заполните его следующими переменными:

```env
POSTGRES_DB=kittygram
POSTGRES_USER=kittygram
POSTGRES_PASSWORD=your_database_password
DB_HOST=db
DB_PORT=5432
SECRET_KEY=your_django_secret_key
ALLOWED_HOSTS=localhost,127.0.0.1
DEBUG=False
DOCKER_USERNAME=serka36
```

Описание переменных:

| Переменная | Назначение |
|---|---|
| POSTGRES_DB | Имя базы данных |
| POSTGRES_USER | Пользователь PostgreSQL |
| POSTGRES_PASSWORD | Пароль базы данных |
| DB_HOST | Адрес сервера базы данных |
| DB_PORT | Порт PostgreSQL |
| SECRET_KEY | Секретный ключ Django |
| ALLOWED_HOSTS | Разрешённые адреса |
| DEBUG | Режим отладки |
| DOCKER_USERNAME | Имя пользователя Docker Hub |

Для генерации пароля и секретного ключа можно использовать:

```bash
openssl rand -hex 24
openssl rand -hex 40
```

Замените примеры пароля и секретного ключа
на собственные случайные значения.

Файл .env не должен публиковаться в репозитории.

### 4. Запуск проекта с локальной сборкой

```bash
docker compose up -d --build
```

### 5. Запуск готовых образов из Docker Hub

Для запуска опубликованных образов используйте:

```bash
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

Миграции базы данных и сбор статических файлов
выполняются автоматически при запуске backend.

### 6. Создание администратора

При использовании production-конфигурации:

```bash
docker compose -f docker-compose.production.yml exec backend python manage.py createsuperuser
```

### 7. Проверка состояния контейнеров

```bash
docker compose -f docker-compose.production.yml ps -a
```

Завершение контейнера frontend с кодом 0 является
штатным поведением после копирования статических файлов.

### 8. Остановка проекта

```bash
docker compose -f docker-compose.production.yml down
```

## Доступ к приложению

После запуска доступны следующие адреса:

- Главная страница: http://localhost:9001/
- Административная панель: http://localhost:9001/admin/
- API: http://localhost:9001/api/

## Docker Hub

Опубликованные образы проекта:

- https://hub.docker.com/r/serka36/kittygram_backend
- https://hub.docker.com/r/serka36/kittygram_frontend
- https://hub.docker.com/r/serka36/kittygram_gateway

## CI/CD

Автоматизация реализована с помощью GitHub Actions.

Конфигурация находится в файле:

.github/workflows/main.yml

При отправке изменений в любую ветку выполняются:

1. Проверка Python-кода с помощью Ruff.
2. Запуск тестов Backend.
3. Проверка структуры проекта.
4. Запуск тестов Frontend.

После успешной проверки при push в ветку main:

1. Собираются Docker-образы.
2. Образы публикуются на Docker Hub.
3. Отправляется уведомление в Telegram.

## Настройка GitHub Actions

Для работы автоматизации необходимо создать секреты
в разделе Settings → Secrets and variables → Actions.

| Секрет | Назначение |
|---|---|
| DOCKER_USERNAME | Имя пользователя Docker Hub |
| DOCKER_PASSWORD | Токен доступа Docker Hub |
| TELEGRAM_TOKEN | Токен Telegram-бота |
| TELEGRAM_TO | Идентификатор чата Telegram |

Секретные данные хранятся в GitHub Secrets.

## Автор

GitHub: https://github.com/serkapro
