# Станция Север
Учебная статическая страница со сводкой погоды. web обслуживает HTML через Nginx. probe выполняет HTTP-запрос и завершает работу. Страница подготовлена для проекта. Базовые образы — nginx и busybox из Docker Hub.

## Перед началом
На Windows запустите Docker Desktop, включите интеграцию с вашим дистрибутивом в Settings → Resources → WSL Integration и откройте Ubuntu. Понадобятся Git, curl, Docker с Compose v2 и свободный порт 8080. Для первой сборки нужен доступ к Docker Hub. Секреты и переменные окружения проекту не нужны.

Распакуйте архив в Загрузки. В терминале WSL перейдите в каталог с compose.yaml. Например, если файл лежит в Downloads/finale-kt пользователя Windows alex, команда будет `cd /mnt/c/Users/alex/Downloads/finale-kt`. Проверьте каталог командой `ls`. Создайте на GitHub пустой репозиторий без README и лицензии. У преподавателя должен быть доступ.

Ниже — команды Bash по этапам отчёта. Выполняйте построчно. Если Git при первом коммите просит имя и адрес, задайте их внутри репозитория командами `git config user.name "Ваше имя"` и `git config user.email "Ваш адрес no-reply с GitHub"`, затем повторите команду commit. На этапе 09 подставьте HTTPS-адрес своего репозитория. При запросе авторизации используйте настроенный менеджер учётных данных или вход через GitHub CLI. Данные входа в кадр не включайте.

Для повторного запуска готовой версии после клонирования достаточно `docker compose up -d --build` в корне проекта. Адрес страницы — http://127.0.0.1:8080/. Остановка проекта — `docker compose down`. Этапы с git init и сменой версии выполняются один раз при подготовке работы.

## 01 · Проверить среду

```bash
pwd
printenv WSL_DISTRO_NAME
git --version
docker version
docker compose version
git init -b main
git add index.html
git commit -m "Добавить страницу станции Север"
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
git add Dockerfile .dockerignore compose.yaml README.md
git commit -m "Настроить сборку, сеть и проверку HTTP"
```

Снимок результата config с обоими сервисами и портом.

## 04 · Запустить проект

```bash
docker compose up -d
docker compose wait probe
docker compose ps -a
```

Снимок состояний: web должен работать, probe завершиться с кодом 0.

## 05 · Получить сводку с компьютера

```bash
curl -i http://127.0.0.1:8080/
```

Снимок адреса, статуса HTTP и сводки v1.

## 06 · Проверить внутренний запрос

```bash
docker compose run --rm probe wget -O - http://web:80/
```

Снимок запроса по имени web и полученной страницы.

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

```bash
curl -sS http://127.0.0.1:8080/
sed -i "s/Версия сводки: v1/Версия сводки: v2/" index.html
git diff
docker compose up -d --build
curl --retry 8 --retry-connrefused -fsS http://127.0.0.1:8080/
git add index.html
git commit -m "Обновить сводку станции до v2"
```

Снимки старого ответа, пересборки и нового ответа v2.

## 09 · Развернуть заново и отправить

```bash
docker compose down
docker compose up -d --build
docker compose wait probe
docker compose ps -a
curl -i http://127.0.0.1:8080/
git log --oneline -3
git remote add origin https://github.com/ВАШ-ЛОГИН/ВАШ-РЕПОЗИТОРИЙ.git
git push -u origin main
```

Снимки повторного запуска, ответа v2, трёх коммитов и успешного push.
