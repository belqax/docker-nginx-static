# docker-nginx-static

Минимальный пример Docker-контейнера с Nginx, который отдает статическую HTML-страницу.

## Требования
- Docker 20+

## Структура
- `Dockerfile` — сборка контейнера
- `nginx.conf` — конфигурация Nginx
- `html/` — статические файлы

## Сборка образа
```bash
docker build -t docker-nginx-static .
