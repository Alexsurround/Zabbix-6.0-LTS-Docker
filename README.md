# Zabbix 6.0 LTS в Docker (Debian 12): MariaDB или PostgreSQL

Развёртывание Zabbix 6.0 LTS через Docker Compose, ежедневный бэкап и миграция **только конфигурации** с Zabbix 5.0. Поддерживаются два варианта БД, выбираются одной строкой в `.env`.

- [Выбор БД](#выбор-бд)
- [Структура репозитория](#структура-репозитория)
- [1. Установка Docker](#1-установка-docker)
- [2. Новая установка](#2-новая-установка)
- [3. Миграция конфигурации с Zabbix 5.0](#3-миграция-конфигурации-с-zabbix-50)
- [4. Бэкап](#4-бэкап)
- [5. Восстановление](#5-восстановление)
- [6. Обслуживание](#6-обслуживание)
- [Чек-лист после миграции](#чек-лист-после-миграции)
- [Частые проблемы](#частые-проблемы)

> **Важно:** Zabbix 6.0 LTS выходит из расширенной поддержки примерно в феврале 2027. Для новых установок рассмотрите 7.0 LTS: замените тег `6.0` на `7.0` в compose-файлах. Для миграции с 5.0 прямой апгрейд поддерживается только до 6.0.

## Выбор БД

| | MariaDB | PostgreSQL |
|---|---|---|
| Образ БД | `mariadb:10.11` | `postgres:15-alpine` |
| Compose-файл | `docker-compose.mariadb.yml` | `docker-compose.postgres.yml` |
| Шаблон `.env` | `.env.mariadb.example` | `.env.postgres.example` |
| Скрипт бэкапа | `backup-mariadb.sh` | `backup-postgres.sh` |
| Каталог данных | `./dbdata` | `./pgdata` |

**При миграции с 5.0 тип БД должен совпадать со старой установкой.** Перенос между MariaDB и PostgreSQL этой инструкцией не покрывается (только через экспорт/импорт хостов и шаблонов в XML, без пользователей, действий и медиа-типов).

Образы Zabbix: `zabbix/zabbix-server-{mysql|pgsql}`, `zabbix/zabbix-web-nginx-{mysql|pgsql}`, `zabbix/zabbix-agent2`, все с тегом `alpine-6.0-latest`. Для продакшена закрепите конкретный `alpine-6.0.XX` вместо `latest`, чтобы обновление не происходило само (теги на Docker Hub).

## Структура репозитория

```
.
├── README.md
├── docker-compose.mariadb.yml
├── docker-compose.postgres.yml
├── .env.mariadb.example
├── .env.postgres.example
├── backup-mariadb.sh
├── backup-postgres.sh
├── .gitignore
├── zbx-data/
│   ├── alertscripts/
│   └── externalscripts/
├── dbdata/ или pgdata/   # данные БД (в .gitignore)
└── backup/               # бэкапы (в .gitignore)
```

`.gitignore`:

```gitignore
.env
dbdata/
pgdata/
backup/
```

## 1. Установка Docker

```bash
apt update && apt install -y ca-certificates curl gnupg
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/debian $(. /etc/os-release && echo $VERSION_CODENAME) stable" \
 > /etc/apt/sources.list.d/docker.list
apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker
```

## 2. Новая установка

```bash
git clone <URL_РЕПОЗИТОРИЯ> /opt/zabbix && cd /opt/zabbix
mkdir -p backup zbx-data/{alertscripts,externalscripts}

# выбрать ОДИН вариант:
cp .env.mariadb.example .env      # MariaDB
cp .env.postgres.example .env     # PostgreSQL

chmod 600 .env
nano .env                         # задать пароли
```

Переменная `COMPOSE_FILE` в `.env` указывает, какой compose-файл использовать, поэтому дальше везде работает обычный `docker compose ...` без `-f`.

> Пароли в `.env` не должны содержать пробелов, кавычек и символа `$`: файл подключается в скриптах через `source`.

<details>
<summary><b>MariaDB: .env.mariadb.example и docker-compose.mariadb.yml</b></summary>

`.env.mariadb.example`:

```env
COMPOSE_FILE=docker-compose.mariadb.yml
MARIADB_ROOT_PASSWORD=CHANGE_ME_ROOT
MARIADB_USER=zabbix
MARIADB_PASSWORD=CHANGE_ME
MARIADB_DATABASE=zabbix
TZ=Europe/Prague
```

`docker-compose.mariadb.yml`:

```yaml
services:
  mariadb:
    image: mariadb:10.11
    container_name: zbx-db
    restart: unless-stopped
    env_file: .env
    command: --character-set-server=utf8mb4 --collation-server=utf8mb4_bin
    volumes:
      - ./dbdata:/var/lib/mysql
    networks: [zbx]

  zabbix-server:
    image: zabbix/zabbix-server-mysql:alpine-6.0-latest
    container_name: zbx-server
    restart: unless-stopped
    depends_on: [mariadb]
    environment:
      DB_SERVER_HOST: mariadb
      MYSQL_USER: ${MARIADB_USER}
      MYSQL_PASSWORD: ${MARIADB_PASSWORD}
      MYSQL_DATABASE: ${MARIADB_DATABASE}
    ports:
      - "10051:10051"
    volumes:
      - ./zbx-data/alertscripts:/usr/lib/zabbix/alertscripts
      - ./zbx-data/externalscripts:/usr/lib/zabbix/externalscripts
    networks: [zbx]

  zabbix-web:
    image: zabbix/zabbix-web-nginx-mysql:alpine-6.0-latest
    container_name: zbx-web
    restart: unless-stopped
    depends_on: [mariadb, zabbix-server]
    environment:
      ZBX_SERVER_HOST: zabbix-server
      DB_SERVER_HOST: mariadb
      MYSQL_USER: ${MARIADB_USER}
      MYSQL_PASSWORD: ${MARIADB_PASSWORD}
      MYSQL_DATABASE: ${MARIADB_DATABASE}
      PHP_TZ: ${TZ}
    ports:
      - "8080:8080"
    networks: [zbx]

  zabbix-agent:
    image: zabbix/zabbix-agent2:alpine-6.0-latest
    container_name: zbx-agent
    restart: unless-stopped
    environment:
      ZBX_SERVER_HOST: zabbix-server
      ZBX_HOSTNAME: "Zabbix server"
    networks: [zbx]

networks:
  zbx:
```

</details>

<details>
<summary><b>PostgreSQL: .env.postgres.example и docker-compose.postgres.yml</b></summary>

`.env.postgres.example`:

```env
COMPOSE_FILE=docker-compose.postgres.yml
POSTGRES_USER=zabbix
POSTGRES_PASSWORD=CHANGE_ME
POSTGRES_DB=zabbix
TZ=Europe/Prague
```

`docker-compose.postgres.yml`:

```yaml
services:
  postgres:
    image: postgres:15-alpine
    container_name: zbx-db
    restart: unless-stopped
    env_file: .env
    volumes:
      - ./pgdata:/var/lib/postgresql/data
    networks: [zbx]

  zabbix-server:
    image: zabbix/zabbix-server-pgsql:alpine-6.0-latest
    container_name: zbx-server
    restart: unless-stopped
    depends_on: [postgres]
    environment:
      DB_SERVER_HOST: postgres
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    ports:
      - "10051:10051"
    volumes:
      - ./zbx-data/alertscripts:/usr/lib/zabbix/alertscripts
      - ./zbx-data/externalscripts:/usr/lib/zabbix/externalscripts
    networks: [zbx]

  zabbix-web:
    image: zabbix/zabbix-web-nginx-pgsql:alpine-6.0-latest
    container_name: zbx-web
    restart: unless-stopped
    depends_on: [postgres, zabbix-server]
    environment:
      ZBX_SERVER_HOST: zabbix-server
      DB_SERVER_HOST: postgres
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
      PHP_TZ: ${TZ}
    ports:
      - "8080:8080"
    networks: [zbx]

  zabbix-agent:
    image: zabbix/zabbix-agent2:alpine-6.0-latest
    container_name: zbx-agent
    restart: unless-stopped
    environment:
      ZBX_SERVER_HOST: zabbix-server
      ZBX_HOSTNAME: "Zabbix server"
    networks: [zbx]

networks:
  zbx:
```

PostgreSQL 15 выбран как заведомо поддерживаемая версия для 6.0. Если на старом сервере стоит TimescaleDB, образ `postgres` не подойдёт: нужен образ с расширением соответствующей версии, а при восстановлении добавляются шаги `timescaledb_pre_restore()` / `timescaledb_post_restore()`.

</details>

### Запуск

```bash
docker compose up -d
docker compose logs -f zabbix-server     # дождаться создания схемы (1–3 мин)
```

Веб-интерфейс: `http://<IP>:8080`, логин `Admin`, пароль `zabbix`. **Сразу смените пароль.**

Если веб доступен снаружи, поставьте перед ним reverse proxy с TLS (nginx/Caddy/Traefik) и ограничьте порты через `ufw`/nftables. Порт БД наружу не публикуется.

> Контейнер БД во всех вариантах называется `zbx-db`, поэтому команды ниже одинаковы по именам.

## 3. Миграция конфигурации с Zabbix 5.0

Переносится вся конфигурация: хосты, шаблоны, пользователи, медиа-типы, действия, макросы, настройки. **История, тренды и события не переносятся**, графики начнутся с нуля. Схема БД обновляется до 6.0 автоматически при первом старте сервера.

### 3.1. На старом сервере 5.0: подготовка

Выпишите версию и размер БД, сохраните конфиги и скрипты:

```bash
tar czf zbx5-files.tar.gz /etc/zabbix /usr/lib/zabbix/alertscripts \
  /usr/lib/zabbix/externalscripts /usr/share/zabbix/modules 2>/dev/null
```

Нестандартные параметры из `zabbix_server.conf` (`CacheSize`, `StartPollers` и др.) в контейнере задаются переменными `ZBX_CACHESIZE`, `ZBX_STARTPOLLERS` и т.д.

Версия БД и размер:

```bash
# MariaDB
mysql -V
mysql -e "SELECT ROUND(SUM(data_length+index_length)/1024/1024) AS mb FROM information_schema.tables WHERE table_schema='zabbix';"

# PostgreSQL
psql -V
sudo -u postgres psql -c "SELECT pg_size_pretty(pg_database_size('zabbix'));"
```

### 3.2. Дамп только конфигурации

Сервер останавливать не обязательно: оба дампа делаются в консистентной транзакции.

<details>
<summary><b>MariaDB</b></summary>

```bash
DB=zabbix
EXCL="history history_uint history_str history_text history_log trends trends_uint \
acknowledges alerts auditlog events event_recovery event_tag event_suppress problem problem_tag"
IGN=""; for t in $EXCL; do IGN="$IGN --ignore-table=$DB.$t"; done

# данные всех таблиц, кроме тяжёлых
mysqldump --single-transaction --routines --triggers $IGN $DB > zbx50-config.sql
# пустая структура исключённых таблиц
mysqldump --single-transaction --no-data $DB $EXCL > zbx50-empty-tables.sql
```

</details>

<details>
<summary><b>PostgreSQL</b></summary>

```bash
sudo -u postgres pg_dump -Fc zabbix \
  --exclude-table-data='history*' \
  --exclude-table-data='trends*' \
  --exclude-table-data=acknowledges \
  --exclude-table-data=alerts \
  --exclude-table-data=auditlog \
  --exclude-table-data=events \
  --exclude-table-data=event_recovery \
  --exclude-table-data=event_tag \
  --exclude-table-data=event_suppress \
  --exclude-table-data=problem \
  --exclude-table-data=problem_tag \
  > zbx50-config.dump
```

Схема исключённых таблиц остаётся в дампе, поэтому отдельный дамп структуры не нужен.

</details>

`event_suppress` включена в список, потому что у неё есть внешний ключ на `events`: без неё остаются «осиротевшие» строки.

Нужна история событий и алертов? Уберите из списка `acknowledges alerts auditlog events event_recovery event_tag event_suppress problem problem_tag`. Размер вырастет, но эти таблицы обычно небольшие по сравнению с `history*`.

Скопируйте дамп(ы) и `zbx5-files.tar.gz` на новый хост в `/opt/zabbix`. Старый сервер оставьте нетронутым как путь отката минимум на пару недель.

### 3.3. На новом хосте: восстановление и апгрейд

Сначала подготовьте `.env` и каталоги (раздел 2), но поднимайте **только БД**:

```bash
cd /opt/zabbix && source .env
docker compose up -d $(docker compose config --services | grep -E '^(mariadb|postgres)$')
sleep 15
```

<details>
<summary><b>MariaDB</b></summary>

Контейнер сам создаёт пустую БД и пользователя. Порядок важен: сначала основной дамп, потом пустые таблицы.

```bash
cat zbx50-config.sql       | docker exec -i zbx-db mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" "$MARIADB_DATABASE"
cat zbx50-empty-tables.sql | docker exec -i zbx-db mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" "$MARIADB_DATABASE"
```

Если старая БД в кодировке `utf8`, таблицы восстановятся как есть (кодировка записана в дампе). Для апгрейда 5.0 → 6.0 это работает, конвертацию в `utf8mb4` можно сделать позже отдельным шагом.

</details>

<details>
<summary><b>PostgreSQL</b></summary>

```bash
docker exec zbx-db psql -U "$POSTGRES_USER" -d postgres -c "DROP DATABASE $POSTGRES_DB;"
docker exec zbx-db psql -U "$POSTGRES_USER" -d postgres -c "CREATE DATABASE $POSTGRES_DB OWNER $POSTGRES_USER;"
cat zbx50-config.dump | docker exec -i zbx-db pg_restore -U "$POSTGRES_USER" -d "$POSTGRES_DB" --no-owner
```

`--no-owner` назначает владельцем объектов нового пользователя, даже если на старом сервере он назывался иначе.

</details>

Апгрейд схемы:

```bash
docker compose up -d zabbix-server
docker compose logs -f zabbix-server      # ждать завершения automatic database upgrade
docker compose up -d zabbix-web zabbix-agent
```

Не прерывайте апгрейд и не запускайте веб, пока сервер не стартовал. На урезанной БД апгрейд занимает секунды-минуты.

## 4. Бэкап

Для каждой БД свой скрипт. Оба делают одно и то же: ежедневный дамп конфигурации (без `history*`/`trends*`), полный дамп по воскресеньям, архив файлов (compose, `.env`, скрипты) и ротацию на 14 дней.

<details>
<summary><b>backup-mariadb.sh</b></summary>

```bash
#!/bin/bash
set -euo pipefail
cd /opt/zabbix
source .env

DATE=$(date +%F_%H%M)
DEST=/opt/zabbix/backup
KEEP_DAYS=14
EXCL="history history_uint history_str history_text history_log trends trends_uint"
IGN=""; for t in $EXCL; do IGN="$IGN --ignore-table=$MARIADB_DATABASE.$t"; done
DUMP="docker exec zbx-db mariadb-dump -uroot -p$MARIADB_ROOT_PASSWORD --single-transaction"

mkdir -p "$DEST"

# 1) Конфигурация (без history/trends) + пустая структура этих таблиц
$DUMP --routines --triggers $IGN "$MARIADB_DATABASE" | gzip > "$DEST/zbx-config_$DATE.sql.gz"
$DUMP --no-data "$MARIADB_DATABASE" $EXCL            | gzip > "$DEST/zbx-empty_$DATE.sql.gz"

# 2) Полный дамп по воскресеньям
if [ "$(date +%u)" = "7" ]; then
  $DUMP --routines --triggers "$MARIADB_DATABASE" | gzip > "$DEST/zbx-full_$DATE.sql.gz"
fi

# 3) Файлы: compose, .env, скрипты
tar czf "$DEST/zbx-files_$DATE.tar.gz" docker-compose.*.yml .env zbx-data

# 4) Ротация
find "$DEST" -type f -mtime +$KEEP_DAYS -delete

# 5) Копия на удалённый хост (раскомментировать и настроить)
# rsync -a "$DEST/" backup@remote:/backups/zabbix/
```

</details>

<details>
<summary><b>backup-postgres.sh</b></summary>

```bash
#!/bin/bash
set -euo pipefail
cd /opt/zabbix
source .env

DATE=$(date +%F_%H%M)
DEST=/opt/zabbix/backup
KEEP_DAYS=14
PGDUMP="docker exec zbx-db pg_dump -U $POSTGRES_USER -Fc"

mkdir -p "$DEST"

# 1) Конфигурация (без данных history/trends; схема этих таблиц сохраняется)
$PGDUMP --exclude-table-data='history*' --exclude-table-data='trends*' \
  "$POSTGRES_DB" > "$DEST/zbx-config_$DATE.dump"

# 2) Полный дамп по воскресеньям
if [ "$(date +%u)" = "7" ]; then
  $PGDUMP "$POSTGRES_DB" > "$DEST/zbx-full_$DATE.dump"
fi

# 3) Файлы: compose, .env, скрипты
tar czf "$DEST/zbx-files_$DATE.tar.gz" docker-compose.*.yml .env zbx-data

# 4) Ротация
find "$DEST" -type f -mtime +$KEEP_DAYS -delete

# 5) Копия на удалённый хост (раскомментировать и настроить)
# rsync -a "$DEST/" backup@remote:/backups/zabbix/
```

</details>

Установка (подставьте нужный скрипт) и cron на 03:30:

```bash
chmod 700 backup-mariadb.sh        # или backup-postgres.sh
./backup-mariadb.sh && ls -lh backup/
echo '30 3 * * * root /opt/zabbix/backup-mariadb.sh >> /var/log/zbx-backup.log 2>&1' > /etc/cron.d/zabbix-backup
```

Бэкап на том же диске не защищает от его отказа: копируйте `backup/` на другой хост, NAS или в S3 (rsync, restic, borg). Архив `zbx-files_*.tar.gz` содержит `.env` с паролями, храните его так же аккуратно, как сами пароли.

## 5. Восстановление

```bash
cd /opt/zabbix && source .env
docker compose stop zabbix-server zabbix-web
```

<details>
<summary><b>MariaDB</b></summary>

```bash
docker exec zbx-db mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" -e \
  "DROP DATABASE $MARIADB_DATABASE; CREATE DATABASE $MARIADB_DATABASE CHARACTER SET utf8mb4 COLLATE utf8mb4_bin; GRANT ALL ON $MARIADB_DATABASE.* TO '$MARIADB_USER'@'%';"

# из конфигурационного бэкапа (без истории)
zcat backup/zbx-config_ДАТА.sql.gz | docker exec -i zbx-db mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" "$MARIADB_DATABASE"
zcat backup/zbx-empty_ДАТА.sql.gz  | docker exec -i zbx-db mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" "$MARIADB_DATABASE"

# ИЛИ из полного дампа (второй шаг не нужен)
zcat backup/zbx-full_ДАТА.sql.gz   | docker exec -i zbx-db mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" "$MARIADB_DATABASE"
```

</details>

<details>
<summary><b>PostgreSQL</b></summary>

```bash
docker exec zbx-db psql -U "$POSTGRES_USER" -d postgres -c "DROP DATABASE $POSTGRES_DB;"
docker exec zbx-db psql -U "$POSTGRES_USER" -d postgres -c "CREATE DATABASE $POSTGRES_DB OWNER $POSTGRES_USER;"

# из конфигурационного ИЛИ полного дампа (формат один и тот же)
cat backup/zbx-config_ДАТА.dump | docker exec -i zbx-db pg_restore -U "$POSTGRES_USER" -d "$POSTGRES_DB" --no-owner
```

</details>

```bash
docker compose start zabbix-server zabbix-web
```

Из конфигурационного бэкапа восстановятся все настройки, графики начнутся с нуля. **Проверяйте восстановление** хотя бы раз на тестовой машине: непроверенный бэкап ничего не гарантирует.

## 6. Обслуживание

- **Обновление минорных версий:** сначала запустить скрипт бэкапа, затем `docker compose pull && docker compose up -d`.
- **Housekeeping:** Administration → Housekeeping, настройте срок хранения history и trends, иначе БД будет быстро расти.
- **Мониторинг бэкапа:** проверка свежести файла через `vfs.file.time` или `UserParameter`.
- **Логи:** `docker compose logs -f zabbix-server`.

## Чек-лист после миграции

- [ ] Reports → System information: нет ошибок о версиях.
- [ ] На время запуска отключить действия (Configuration → Actions), включить через несколько минут. Иначе повторно придут уведомления по всем актуальным проблемам.
- [ ] Агенты: если IP сервера изменился, обновить `Server=` и `ServerActive=` (агенты 5.0 работают с сервером 6.0). Проще перенести IP или завести DNS-алиас.
- [ ] Прокси обновить до 6.0 одновременно с сервером.
- [ ] Скопировать alertscripts/externalscripts в `zbx-data/`. Зависимостей (python, snmp-утилиты и т.п.) в alpine-образе нет, нужен свой образ.
- [ ] Проверить кастомные триггеры и шаблоны, API-интеграции и frontend-модули (в 6.0 API и модули менялись).
- [ ] PSK/сертификаты: примонтировать ключи в контейнеры.
- [ ] Сменить пароль `Admin`.
- [ ] Протестировать восстановление из бэкапа.

## Частые проблемы

| Симптом | Причина / решение |
|---|---|
| Сервер не подключается к БД (MariaDB) | После ручного `CREATE DATABASE` не выданы права: `GRANT ALL ON zabbix.* TO 'zabbix'@'%';` |
| `DROP DATABASE` в PostgreSQL: database is being accessed | Сначала `docker compose stop zabbix-server zabbix-web` |
| Ошибка внешнего ключа при восстановлении конфигурационного дампа | В исключённых таблицах нет какой-то зависимой таблицы (например `escalations`): добавить её в список исключений дампа и в `EXCL` |
| Веб показывает ошибку версии БД | Апгрейд схемы не завершён: `docker compose logs zabbix-server` |
| Ошибки функций/триггеров БД при включённом binlog (MariaDB) | Добавить `--log-bin-trust-function-creators=1` в `command` сервиса `mariadb` |
| Пустые графики после миграции | Ожидаемо: история не переносилась |
| Скрипты оповещений не работают | В контейнере нет нужного интерпретатора или утилиты |

## Ссылки

- [Zabbix 6.0: Upgrade notes](https://www.zabbix.com/documentation/6.0/en/manual/installation/upgrade_notes_600)
- [Zabbix в Docker](https://www.zabbix.com/documentation/6.0/en/manual/installation/containers)
- [Образы на Docker Hub](https://hub.docker.com/u/zabbix)
