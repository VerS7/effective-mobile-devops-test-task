# Effective Mobile DevOps Test Task

Всё по ТЗ, проект поднимает два контейнера:

- `backend` c простым HTTP-сервером на **Python**
- `nginx` c **reverse proxy** до **backend**

## Структура проекта

```text
├── backend/
│   ├── app.py
│   └── Dockerfile
├── nginx/
│   └── nginx.conf
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md
```

## Стэк

- Docker
- Docker Compose
- Python 3.12
- Nginx 1.27

## Запуск

1. Убедиться в наличии **Docker** и **Docker Compose**.
2. Скопировать **.env**:

```bash
cp .env.example .env
```

3. Запустить сервисы:

```bash
docker compose up -d --build
```

## Результат

После запуска выполнить:

```bash
curl http://localhost
```

Ожидаемый ответ из ТЗ:

```text
Hello from Effective Mobile!
```

Проверка состояния docker-контейнеров:

```bash
docker compose ps
```

Остановка:

```bash
docker compose down
```

## Схема работы

```text
Client -> localhost:80 -> nginx -> backend:8080
```

Описание:

- `nginx` публикует наружу только порт `80`
- `backend` слушает порт `8080`, но доступен только внутри docker-сети
- запрос на `/` приходит в `nginx`, после чего проксируется на сервис `backend`
- backend возвращает строку из ТЗ `Hello from Effective Mobile!`

## Дополнительно (+ пожелания из ТЗ)

- backend не публикует порт на хост
- используется отдельная docker-сеть
- в backend настроен запуск не от `root`
- добавлены `EXPOSE` и `healthcheck`
- конфигурация `nginx` вынесена в отдельный файл
