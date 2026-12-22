# Станция Север

Учебная HTML-страница со сводкой погоды.

- `web` — Nginx раздаёт `index.html`. Сайт доступен на компьютере по адресу http://127.0.0.1:8080/.
- `probe` — BusyBox запускает `wget`, получает страницу по адресу `http://web:80/` внутри сети Compose и завершает работу.

## Запуск

Нужны Git, запущенный Docker с Compose, curl и свободный порт 8080. Команды рассчитаны на Bash в Ubuntu или WSL. Пароли и файл `.env` не требуются.

При первом запуске скачайте проект и откройте его папку. Если проект уже скачан, откройте папку с `compose.yaml`.

```bash
git clone https://github.com/ausevi006-code/finale-kt.git
cd finale-kt
```

Проверьте конфигурацию, соберите образ и запустите сервисы.

```bash
docker compose config
docker compose up -d --build
docker image ls finale_kt:latest
docker compose ps -a
```

Ожидаемые статусы — `healthy` у web и `Exited (0)` у probe. Код 0 означает, что запрос прошёл успешно.

## Проверка сайта и связи контейнеров

Первая команда запрашивает страницу с компьютера, вторая — из контейнера probe. Адрес внутреннего запроса задан в `compose.yaml`.

```bash
curl -i localhost:8080
docker compose run --rm probe
docker compose logs --tail=10 web
```

В обоих ответах найдите «Станция Север», а в логах — запрос GET с кодом 200.

## Остановка и восстановление

Выполняйте по одной строке. После остановки ожидается ошибка соединения, после запуска — ответ 200 OK.

```bash
docker compose stop web
curl -i localhost:8080
docker compose start web
curl -i localhost:8080
```

## Обновление страницы

В редакторе измените версию в `index.html`, например с v2 на v3, и сохраните файл. Пересоберите образ и проверьте новую версию в ответе.

```bash
docker compose up -d --build
curl -i localhost:8080
```

## Повторное развёртывание

Удалите контейнеры проекта и создайте их заново. Убедитесь, что сайт отдаёт обновлённую страницу.

```bash
docker compose down
docker compose up -d --build
docker compose ps -a
curl -i localhost:8080
```

## История изменений

```bash
git log --oneline
```

Страница подготовлена для учебного проекта. Использованы образы `nginx:stable-alpine` и `busybox:1.36`.
