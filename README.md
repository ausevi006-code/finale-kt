## Станция Север

Учебная статическая страница со сводкой погоды. Сервис `web` отдаёт HTML через Nginx, а `probe` выполняет HTTP-запрос к `web` и завершается с результатом проверки.

## Перед началом

На Windows запустите Docker Desktop, включите интеграцию с вашим дистрибутивом в **Settings → Resources → WSL Integration** и откройте Ubuntu в WSL.

### Если вы клонируете репозиторий

```bash
git clone https://github.com/ausevi006-code/finale-kt.git
cd finale-kt
```

В уже клонированном репозитории **не выполняйте** `git init` и `git remote add origin`: Git уже настроен, а удалённый репозиторий `origin` указывает на этот проект. Для повторного запуска достаточно выполнить в каталоге проекта:

```bash
docker compose up -d --build
```

Страница будет доступна по адресу http://127.0.0.1:8080/.

### Если вы распаковали архив

Перейдите в каталог, где находится `compose.yaml`. Docker-команды ниже можно выполнять и из распакованного архива. Архив не содержит Git-историю: для отправки изменений в GitHub рекомендуется клонировать репозиторий, а не инициализировать Git поверх архива.

Ниже приведены команды Bash по этапам отчёта. Выполняйте их построчно. Если Git при первом коммите просит имя и адрес, настройте `user.name` и `user.email`.

## 01 · Проверить среду

```bash
pwd
printenv WSL_DISTRO_NAME
git --version
docker version
docker compose version
```

Снимок каталога, версий инструментов и названия WSL.

## 02 · Собрать образ

```bash
docker build -t finale_kt:latest .
docker image ls finale_kt:latest
```

Снимок успешной сборки и списка образов.

## 03 · Проверить конфигурацию

```bash
docker compose config
```

Снимок результата `config` с обоими сервисами и портом.

## 04 · Запустить проект

```bash
docker compose up -d
docker compose wait probe
docker compose ps -a
```

Снимок состояний: `web` должен работать, `probe` — завершиться с кодом 0.

## 05 · Получить сводку с компьютера

```bash
curl -i http://127.0.0.1:8080/
```

Снимок адреса, статуса HTTP и сводки.

## 06 · Проверить внутренний запрос

```bash
docker compose run --rm probe wget -O - http://web:80/
```

Снимок запроса по имени `web` и полученной страницы.

## 07 · Остановить и восстановить web

```bash
docker compose logs --tail=10 web
docker compose stop web
docker compose ps -a
curl --max-time 3 -i http://127.0.0.1:8080/
docker compose start web
curl --retry 8 --retry-connrefused --retry-delay 1 -i http://127.0.0.1:8080/
```

Три снимка: лог GET, остановка с ошибкой запроса, восстановление с HTTP 200.

## 08 · Обновить страницу

При выполнении этого этапа на исходной версии страницы замените `v1` на `v2`. В текущей версии репозитория страница уже содержит `v2`, поэтому команда `sed` повторно ничего не изменит.

```bash
curl -sS http://127.0.0.1:8080/
sed -i "s/Версия сводки: v1/Версия сводки: v2/" index.html
git diff
docker compose up -d --build
curl --retry 8 --retry-connrefused -fsS http://127.0.0.1:8080/
```

Снимки старого ответа, пересборки и нового ответа v2. Если вы внесли изменения в клонированный репозиторий и хотите их сохранить, создайте коммит:

```bash
git add index.html
git commit -m "Обновить сводку станции до v2"
```

## 09 · Развернуть заново и отправить изменения

```bash
docker compose down
docker compose up -d --build
docker compose wait probe
docker compose ps -a
curl -i http://127.0.0.1:8080/
git log --oneline -3
```

Снимки повторного запуска, ответа страницы и истории коммитов.

Если вы клонировали репозиторий, `origin` уже настроен. После создания коммита отправьте изменения так:

```bash
git push -u origin main
```

Проверить адрес удалённого репозитория можно командой `git remote -v`. Для архива не используйте `git init` и не добавляйте `origin` поверх этой инструкции: сначала клонируйте репозиторий командой из раздела «Если вы клонируете репозиторий».
