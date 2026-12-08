Zabbix 6.0 LTS в Docker (Debian 12, MariaDB)

Развёртывание Zabbix 6.0 LTS в Docker Compose с MariaDB, ежедневным бэкапом и инструкцией по миграции только конфигурации с Zabbix 5.0.

Состав
Структура репозитория
1. Установка Docker
2. Новая установка
3. Миграция конфигурации с Zabbix 5.0
4. Бэкап
5. Восстановление
6. Обслуживание
Чек-лист после миграции
Частые проблемы

Важно: Zabbix 6.0 LTS выходит из расширенной поддержки примерно в феврале 2027. Для новых установок рассмотрите 7.0 LTS: достаточно заменить тег 6.0 на 7.0 в docker-compose.yml. Для миграции с 5.0 прямой апгрейд поддерживается только до 6.0.

Состав
Сервис	Образ	Назначение
mariadb	mariadb:10.11	База данных (Zabbix 6.0 поддерживает MariaDB 10.5–10.11)
zabbix-server	zabbix/zabbix-server-mysql:alpine-6.0-latest	Сервер, порт 10051
zabbix-web	zabbix/zabbix-web-nginx-mysql:alpine-6.0-latest	Веб-интерфейс, порт 8080
zabbix-agent	zabbix/zabbix-agent2:alpine-6.0-latest	Мониторинг самого сервера

Для продакшена закрепите конкретный тег (alpine-6.0.XX) вместо latest, чтобы обновление не происходило само. Актуальные теги: Docker Hub, zabbix/zabbix-server-mysql.

Структура репозитория
.
├── README.md
├── docker-compose.yml
├── .env.example          # шаблон; реальный .env в git не коммитим
├── backup.sh
├── .gitignore
├── zbx-data/
│   ├── alertscripts/
│   └── externalscripts/
├── dbdata/               # данные MariaDB (в .gitignore)
└── backup/               # бэкапы (в .gitignore)

.gitignore:

gitignore
.env
dbdata/
backup/
1. Установка Docker
bash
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
2. Новая установка
bash
git clone <URL_РЕПОЗИТОРИЯ> /opt/zabbix && cd /opt/zabbix
mkdir -p backup dbdata zbx-data/{alertscripts,externalscripts}
cp .env.example .env && chmod 600 .env
nano .env                      # задать пароли
.env.example
env
MARIADB_ROOT_PASSWORD=CHANGE_ME_ROOT
MARIADB_USER=zabbix
MARIADB_PASSWORD=CHANGE_ME
MARIADB_DATABASE=zabbix
TZ=Europe/Prague
docker-compose.yml
yaml
services:
  mariadb:
    image: mariadb:10.11
    container_name: zbx-mariadb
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
Запуск
bash
docker compose up -d
docker compose logs -f zabbix-server     # дождаться создания схемы (1–3 мин)

Веб-интерфейс: http://<IP>:8080, логин Admin, пароль zabbix. Сразу смените пароль.

Если веб доступен снаружи, поставьте перед ним reverse proxy с TLS (nginx/Caddy/Traefik) и ограничьте порты через ufw/nftables. Порт MariaDB наружу не публикуется.

3. Миграция конфигурации с Zabbix 5.0

Переносится вся конфигурация (хосты, шаблоны, пользователи, медиа-типы, действия, макросы, настройки). История и тренды не переносятся: графики начнутся с нуля. Схема БД обновляется до 6.0 автоматически при первом старте сервера.

3.1. На старом сервере 5.0: подготовка
bash
mysql -V                                  # версия MariaDB
mysql -e "SELECT ROUND(SUM(data_length+index_length)/1024/1024) AS mb FROM information_schema.tables WHERE table_schema='zabbix';"
tar czf zbx5-files.tar.gz /etc/zabbix /usr/lib/zabbix/alertscripts \
  /usr/lib/zabbix/externalscripts /usr/share/zabbix/modules 2>/dev/null

Выпишите нестандартные параметры из zabbix_server.conf (CacheSize, StartPollers и др.): в контейнере они задаются переменными ZBX_CACHESIZE, ZBX_STARTPOLLERS и т.д.

3.2. Дамп только конфигурации

--single-transaction даёт консистентный снимок, сервер останавливать не обязательно.

bash
DB=zabbix
EXCL="history history_uint history_str history_text history_log trends trends_uint \
acknowledges alerts auditlog events event_recovery event_tag event_suppress problem problem_tag"
IGN=""; for t in $EXCL; do IGN="$IGN --ignore-table=$DB.$t"; done

# данные всех таблиц, кроме тяжёлых
mysqldump --single-transaction --routines --triggers $IGN $DB > zbx50-config.sql
# пустая структура исключённых таблиц
mysqldump --single-transaction --no-data $DB $EXCL > zbx50-empty-tables.sql

Если нужна история событий и алертов, уберите из EXCL таблицы acknowledges alerts events event_recovery event_tag event_suppress problem problem_tag auditlog. Они обычно небольшие по сравнению с history*.

Скопируйте zbx50-config.sql, zbx50-empty-tables.sql и zbx5-files.tar.gz на новый хост.

3.3. На новом хосте: восстановление и апгрейд
bash
cd /opt/zabbix
docker compose up -d mariadb
sleep 15                                  # инициализация БД

source .env
cat zbx50-config.sql       | docker exec -i zbx-mariadb mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" zabbix
cat zbx50-empty-tables.sql | docker exec -i zbx-mariadb mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" zabbix

Порядок важен: сначала основной дамп, потом пустые таблицы.

bash
docker compose up -d zabbix-server
docker compose logs -f zabbix-server      # ждать завершения automatic database upgrade
docker compose up -d zabbix-web zabbix-agent

Не прерывайте апгрейд схемы и не запускайте веб, пока сервер не стартовал. Старый сервер 5.0 оставьте нетронутым как путь отката минимум на пару недель.

Если старая БД в кодировке utf8, таблицы восстановятся как есть. Конвертацию в utf8mb4 можно сделать позже отдельным шагом.

4. Бэкап
backup.sh
bash
#!/bin/bash
set -euo pipefail
cd /opt/zabbix
source .env

DATE=$(date +%F_%H%M)
DEST=/opt/zabbix/backup
KEEP_DAYS=14
EXCL="history history_uint history_str history_text history_log trends trends_uint"
IGN=""; for t in $EXCL; do IGN="$IGN --ignore-table=zabbix.$t"; done
DUMP="docker exec zbx-mariadb mariadb-dump -uroot -p$MARIADB_ROOT_PASSWORD --single-transaction"

mkdir -p "$DEST"

# 1) Конфигурация (без history/trends): маленький и быстрый
$DUMP --routines --triggers $IGN zabbix | gzip > "$DEST/zbx-config_$DATE.sql.gz"
$DUMP --no-data zabbix $EXCL           | gzip > "$DEST/zbx-empty_$DATE.sql.gz"

# 2) Полный дамп по воскресеньям
if [ "$(date +%u)" = "7" ]; then
  $DUMP --routines --triggers zabbix | gzip > "$DEST/zbx-full_$DATE.sql.gz"
fi

# 3) Файлы: compose, .env, скрипты
tar czf "$DEST/zbx-files_$DATE.tar.gz" docker-compose.yml .env zbx-data

# 4) Ротация
find "$DEST" -type f -mtime +$KEEP_DAYS -delete

# 5) Копия на удалённый хост (раскомментировать и настроить)
# rsync -a "$DEST/" backup@remote:/backups/zabbix/
bash
chmod 700 backup.sh
./backup.sh && ls -lh backup/
echo '30 3 * * * root /opt/zabbix/backup.sh >> /var/log/zbx-backup.log 2>&1' > /etc/cron.d/zabbix-backup

Бэкап на том же диске не защищает от его отказа. Копируйте backup/ на другой хост, NAS или в S3 (rsync, restic, borg). Архив zbx-files_*.tar.gz содержит .env с паролями: храните его так же аккуратно, как сами пароли.

5. Восстановление
bash
cd /opt/zabbix && source .env
docker compose stop zabbix-server zabbix-web

docker exec zbx-mariadb mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" \
  -e "DROP DATABASE zabbix; CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin; GRANT ALL ON zabbix.* TO '${MARIADB_USER}'@'%';"

Из конфигурационного бэкапа (без истории):

bash
zcat backup/zbx-config_ДАТА.sql.gz | docker exec -i zbx-mariadb mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" zabbix
zcat backup/zbx-empty_ДАТА.sql.gz  | docker exec -i zbx-mariadb mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" zabbix

Из полного дампа:

bash
zcat backup/zbx-full_ДАТА.sql.gz | docker exec -i zbx-mariadb mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" zabbix
bash
docker compose start zabbix-server zabbix-web

Проверяйте восстановление хотя бы раз на тестовой машине. Непроверенный бэкап ничего не гарантирует.

6. Обслуживание
Обновление минорных версий: сначала ./backup.sh, затем docker compose pull && docker compose up -d.
Housekeeping: Administration → Housekeeping, настройте срок хранения history и trends, иначе БД будет быстро расти.
Мониторинг бэкапа: проверка свежести файла через vfs.file.time или UserParameter.
Логи: docker compose logs -f zabbix-server.
Чек-лист после миграции
[ ] Reports → System information: нет ошибок о версиях.
[ ] Отключить действия (Configuration → Actions) на время запуска, включить через несколько минут. Иначе повторно придут уведомления по всем актуальным проблемам.
[ ] Агенты: если IP сервера изменился, обновить Server= и ServerActive= (агенты 5.0 работают с сервером 6.0). Проще перенести IP или завести DNS-алиас.
[ ] Прокси обновить до 6.0 одновременно с сервером.
[ ] Скопировать alertscripts/externalscripts в zbx-data/. Зависимости (python, snmp-утилиты и т.п.) отсутствуют в alpine-образе, нужен свой образ.
[ ] Проверить кастомные триггеры и шаблоны, API-интеграции и frontend-модули (в 6.0 API и модули менялись).
[ ] PSK/сертификаты: примонтировать ключи в контейнеры.
[ ] Сменить пароль Admin.
[ ] Протестировать восстановление из бэкапа.
Частые проблемы
Симптом	Причина / решение
Сервер не подключается к БД	Не выданы права пользователю zabbix после ручного CREATE DATABASE: выполнить GRANT ALL ON zabbix.* ...
Веб показывает ошибку версии БД	Апгрейд схемы ещё не завершён: смотреть docker compose logs zabbix-server
Ошибки на функциях/триггерах БД при включённом binlog	Добавить --log-bin-trust-function-creators=1 в command сервиса mariadb
Пустые графики после миграции	Ожидаемо: история не переносилась
Скрипты оповещений не работают	В контейнере нет нужного интерпретатора или утилиты
Ссылки
Zabbix 6.0: Upgrade notes
Zabbix в Docker
Образы на Docker Hub
