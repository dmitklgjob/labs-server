# Развёртывание на Ubuntu из Git

Все команды выполняются на сервере по SSH. Используйте пользователя, у которого будет находиться каталог `~/www`. После настройки Docker запускайте `docker compose` и `make` под этим пользователем.

## 1. Установить инструменты

Установите Docker Engine, Buildx и плагин Compose по [инструкции Docker для Ubuntu](https://docs.docker.com/engine/install/ubuntu/). Затем выполните:

```sh
sudo apt update
sudo apt install -y git openssh-client make openssl rsync acl
sudo systemctl enable --now docker
sudo usermod -aG docker "$(id -un)"
```

Переподключитесь по SSH и проверьте, что `docker info` и `docker compose version` работают без `sudo`. Группа `docker` даёт права уровня root. [Документация Docker](https://docs.docker.com/engine/install/linux-postinstall/)

## 2. Настроить доступ к GitHub и клонировать проекты

Если репозитории приватные, настройте на сервере SSH-ключ с доступом на чтение ко всем трём репозиториям. Для нового ключа используйте `ssh-keygen -t ed25519` и добавьте **публичный** ключ в GitHub. Проверьте доступ командой `ssh -T git@github.com`. [Настройка SSH в GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

Клонируйте репозитории после того, как нужные изменения опубликованы в их ветках `main`:

```sh
mkdir -p "$HOME/www"
cd "$HOME/www"
git clone --branch main git@github.com:dmitklgjob/labs-server.git server
git clone --branch main git@github.com:dmitklgjob/labs-backend.git backend
git clone --branch main git@github.com:dmitklgjob/labs-frontend.git frontend-src
mkdir -p frontend/public
```

Compose лежит в `~/www/server`, Symfony — в `~/www/backend`, исходники Vue — в `~/www/frontend-src`. Nginx раздаёт результат сборки из `~/www/frontend/public`.

## 3. Настроить серверное окружение

Команда `ip -br -4 addr show scope global` покажет локальные IPv4-адреса. Подставьте IP сетевого интерфейса сервера в `LAN_IP`. Для входа Vue использует Web Crypto, поэтому в `SITE_URL` укажите HTTPS-адрес без завершающего слеша или `http://localhost:8888` для проверки через SSH-туннель. Режим HTTPS для локальной сети описан ниже.

Выполните этот блок один раз. Он остановится, если какой-либо из файлов уже существует:

```sh
(
  set -eu
  cd "$HOME/www/server"
  LAN_IP=192.168.1.10
  SITE_URL=http://localhost:8888

  if [ -e .env ] || [ -e ../backend/.env.local ]; then
    echo 'Файл .env или backend/.env.local уже существует. Проверьте их вручную.' >&2
    exit 1
  fi

  umask 077
  DB_PASSWORD=$(openssl rand -hex 24)
  APP_SECRET=$(openssl rand -hex 32)
  OAUTH_PASSPHRASE=$(openssl rand -hex 32)
  OAUTH_ENCRYPTION_KEY=$(openssl rand -hex 16)

  cat > .env <<EOF_ENV
POSTGRES_BIND_IP=$LAN_IP
POSTGRES_DB=app
POSTGRES_USER=app
POSTGRES_PASSWORD=$DB_PASSWORD
EOF_ENV

  cat > ../backend/.env.local <<EOF_BACKEND
APP_ENV=prod
APP_DEBUG=0
APP_SECRET=$APP_SECRET
DEFAULT_URI=$SITE_URL
DATABASE_URL="postgresql://app:$DB_PASSWORD@postgres:5432/app?serverVersion=17&charset=utf8"
OAUTH_PASSPHRASE=$OAUTH_PASSPHRASE
OAUTH_ENCRYPTION_KEY=$OAUTH_ENCRYPTION_KEY
EOF_BACKEND
)
```

Подготовьте права для PHP-FPM. В контейнере `www-data` имеет UID 33. ACL оставляет репозиторий во владении пользователя, который делает `git pull`.

```sh
(
  set -e
  cd "$HOME/www/backend"
  mkdir -p var vendor config/jwt storage/labs
  setfacl -m u:33:r .env.local
  setfacl -m u:33:rwx,d:u:33:rwx var vendor config/jwt storage/labs public
)
```

## 4. Собрать и опубликовать Vue

Используйте этот блок и для первой публикации, и после обновления `frontend-src`. Node.js запускается в контейнере. `npm ci` устанавливает зависимости по `package-lock.json`.

```sh
(
  set -eu
  cd "$HOME/www/frontend-src"
  docker run --rm --user "$(id -u):$(id -g)" \
    --mount "type=bind,source=$PWD,target=/app" --workdir /app \
    -e npm_config_cache=/tmp/npm-cache \
    -e "BUILD_SHA=$(git rev-parse --short HEAD)" \
    node:24-alpine sh -ec 'npm ci && npm run build'
  mkdir -p "$HOME/www/frontend/public"
  rsync -a --delay-updates dist/ "$HOME/www/frontend/public/"
)
```

Значения `VITE_PAYLOAD_KEY` во frontend и `PAYLOAD_KEY` в Symfony должны совпадать. При изменении ключа обновите обе стороны и пересоберите Vue.

## 5. Запустить приложение и создать базу

Укажите адрес сайта из `SITE_URL` с путём `/callback` и свой email:

```sh
cd "$HOME/www/server"
make init OAUTH_REDIRECT_URI=http://localhost:8888/callback ADMIN_EMAIL=admin@example.com
docker compose ps
```

При первом старте PostgreSQL 17 создаст базу в томе `postgres17_data`. `make init` установит зависимости PHP, создаст ключи OAuth, применит миграции, зарегистрирует клиент Vue и создаст администратора. Сохраните пароль из вывода команды и проверьте вход через браузер.

Nginx доступен на всех интерфейсах на порту `80`, PostgreSQL — на заданном LAN IP на порту `5432`. Symfony подключается к базе по имени `postgres`. Если меняется адрес сайта, обновите redirect URI существующего OAuth-клиента `frontend`.

Файлы лабораторных хранятся в `~/www/backend/storage/labs`. Дамп PostgreSQL содержит записи каталога, а сами файлы нужно перенести отдельно или загрузить архивы через интерфейс. Если в Symfony изменён `LABS_DIR`, укажите соответствующий абсолютный путь на хосте в `LABS_STORAGE_DIR` в файле Compose `.env`.

Для проверки через `localhost` выполните на компьютере с браузером и оставьте команду запущенной:

```sh
ssh -N -L 127.0.0.1:8888:127.0.0.1:80 admin_server@192.168.1.10
```

Подставьте пользователя и IP сервера, затем откройте `http://localhost:8888`. Если клиент OAuth уже создан, добавьте адрес туннеля из каталога `~/www/server` на сервере:

```sh
make restore-oauth-redirect OAUTH_REDIRECT_URI=http://localhost:8888/callback
```

### Если база уже была запущена на PostgreSQL 16

В `~/www/backend/.env.local` поменяйте `serverVersion=16` на `serverVersion=17`, сохранив реквизиты подключения. Из `~/www/server` остановите приложение и запустите PostgreSQL 17:

```sh
docker compose stop nginx php-fpm
docker compose up -d --wait postgres
```

Compose подключит новый том `postgres17_data`. Старый том `postgres_data` сохранится. Если есть дамп, восстановите его в пустую базу PostgreSQL 17 перед запуском `make init`. Если дампа нет и нужна чистая установка, выполните шаг 5.

После восстановления дампа в работающем развёртывании добавьте callback текущего сайта. Цель создаст клиента `frontend`, если его нет, или добавит адрес к существующему списку:

```sh
make restore-oauth-redirect OAUTH_REDIRECT_URI=https://physics.local/callback
```

## Включить HTTPS в локальной сети

Добавьте в локальный DNS или в файл hosts **на каждом клиентском компьютере**
запись `192.168.1.251 physics.local`. На Linux и macOS это `/etc/hosts`,
на Windows — `C:\Windows\System32\drivers\etc\hosts`. На сервере из
`~/www/server` выпустите сертификат с именем и IP:

```sh
sh Docker/nginx/create-lan-cert.sh 192.168.1.251 physics.local
```

Скрипт использует существующий локальный центр сертификации. В серверном
`.env` включите `docker-compose.https.yaml` сразу после `docker-compose.yaml`
в `COMPOSE_FILE`. В `~/www/backend/.env.local` задайте
`DEFAULT_URI=https://physics.local`. При переходе существующего сайта выполните:

```sh
cd "$HOME/www/server"
make restore-oauth-redirect OAUTH_REDIRECT_URI=https://physics.local/callback &&
docker compose up -d --no-deps nginx
```

При первой установке передайте тот же `OAUTH_REDIRECT_URI` в `make init`.
Импортируйте `~/www/server/tls/ca.crt` в доверенные центры сертификации на
клиентских компьютерах. Зайдите на `http://physics.local`: порт 80 перенаправит
браузер на `https://physics.local` через порт 443. Вход и Web Crypto работают
после того, как браузер доверяет сертификату. Закрытые ключи остаются на сервере.

Если публичное зеркало ходит на `https://192.168.1.251:8888`, при переключении
обновите его origin на `https://192.168.1.251` (порт 443). Сертификат включает
этот IP. Публичный OAuth callback остаётся
`https://labs.physics.netcraze.pro/callback`.

Сертификат действует год. Для продления повторите команду с IP и именем, затем
выполните `docker compose exec nginx nginx -s reload`.

## Запустить Cloudflare Tunnel

Добавьте `TUNNEL_TOKEN` в `~/www/server/.env`. Затем из каталога `~/www/server` выполните `make tunnel`. Контейнер подключится к Cloudflare по HTTP/2 и будет работать в текущем терминале. Для остановки нажмите Ctrl+C.

Для HTTPS с локальным сертификатом задайте в маршруте Cloudflare адрес `https://192.168.1.251` и **CA Pool** `/etc/cloudflared/labs-ca.crt`. Makefile подключает туда публичный сертификат `tls/ca.crt`, если он есть. Дайте контейнеру доступ на чтение этого файла командой `chmod a+r tls/ca.crt`. Проверка TLS остаётся включённой.

## Последующие обновления

Получите изменения из нужных репозиториев:

```sh
git -C "$HOME/www/server" pull --ff-only
git -C "$HOME/www/backend" pull --ff-only
git -C "$HOME/www/frontend-src" pull --ff-only
```

После изменений frontend повторите шаг 4. После изменений конфигурации сервера или backend выполните:

```sh
cd "$HOME/www/server"
make up && make composer-install && make migrations && docker compose restart php-fpm nginx
```

Файлы `.env` для Compose и `.env.local` для Symfony, ключи OAuth и данные PostgreSQL остаются на сервере. Для остановки используйте `make stop`. Для диагностики используйте `docker compose ps` и `docker compose logs --tail=80`.

## Мониторинг сайта

Для Grafana, Loki и Alloy добавьте `docker-compose.monitoring.yaml` в конец
`COMPOSE_FILE` в серверном `.env`. Для установки с HTTPS используйте:

```dotenv
COMPOSE_FILE=docker-compose.yaml:docker-compose.https.yaml:docker-compose.monitoring.yaml
GRAFANA_BIND_IP=192.168.1.251
GRAFANA_PORT=3000
GRAFANA_ADMIN_PASSWORD=<пароль администратора Grafana>
GRAFANA_POSTGRES_PASSWORD=<отдельный пароль пользователя grafana_monitor>
```

Укажите IP интерфейса локальной сети. Grafana использует HTTP на порту 3000.
Используйте доверенную локальную сеть и не включайте этот порт в публикацию
зеркала. Если нужен только SSH-туннель, оставьте `GRAFANA_BIND_IP=127.0.0.1`.
Оба пароля удобно сгенерировать отдельно командой `openssl rand -hex 24`.

Первое включение пересоздаст контейнеры PostgreSQL и Nginx. Запланируйте
короткий перерыв. PostgreSQL загрузит `pg_stat_statements` на существующем томе.

```sh
cd "$HOME/www/server"
docker compose up -d --wait postgres &&
docker compose exec postgres sh -ec 'psql -X -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

В открывшемся `psql` выполните:

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements WITH SCHEMA public;
SELECT 'CREATE ROLE grafana_monitor LOGIN'
WHERE NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'grafana_monitor')
\gexec
GRANT pg_read_all_stats TO grafana_monitor;
ALTER ROLE grafana_monitor SET default_transaction_read_only = on;
\password grafana_monitor
\q
```

При запросе пароля введите значение из `GRAFANA_POSTGRES_PASSWORD`. Этой
учётной записи достаточно роли `pg_read_all_stats`; выдавать ей доступ к
таблицам приложения не требуется.

```sh
docker compose up -d --wait
docker compose ps
```

Откройте `http://192.168.1.251:3000` и войдите как `admin` с паролем
`GRAFANA_ADMIN_PASSWORD`. В разделе **Dashboards** откройте
**Лабораторные · мониторинг сайта**. Живая лента доступна в **Explore → Loki → Live**
с запросом `{job="nginx"}`. Статистика SQL накапливается после включения
расширения, а панель текущих запросов показывает снимки с интервалом 5 секунд.
Тайминг PHP-FPM включает ожидание PostgreSQL и другие задержки приложения.

Loki хранит логи семь дней. Nginx также пишет исходный JSON-журнал в общий том,
из которого его читает Alloy. Для ротации этого файла запустите в каталоге
сервера следующую команду. Она сохраняет один предыдущий файл.

```sh
docker compose exec -T nginx sh -ec '
  cd /var/log/nginx-monitoring
  if test -f access.log; then
    mv -f access.log access.log.1
    nginx -s reopen
  fi
'
```

Панель **PostgreSQL · SQL-запросов за минуту** показывает оценку числа
выполненных запросов к базе приложения. Alloy снимает счётчики каждые 10 секунд
через существующую учётную запись `grafana_monitor` и исключает её собственные
запросы. Prometheus хранит замеры семь дней. История появляется после включения
сбора. При большом диапазоне Grafana может показывать минутные замеры с более
редким шагом.

Чтобы добавить эту панель к уже работающему мониторингу после обновления кода,
запустите Prometheus и пересоздайте Alloy и Grafana из `~/www/server`:

```sh
docker compose up -d prometheus &&
docker compose up -d --no-deps --force-recreate alloy grafana
```
