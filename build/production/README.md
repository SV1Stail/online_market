# Сборка и развёртывание backend

Комплект поднимает PostgreSQL, Redis, миграции и gRPC API.

- `online-market-api` — gRPC API;
- `online-market-migrations` — go-migrate и SQL-миграции из репозитория.

PostgreSQL 17 и Redis 8.2 запускаются этим Compose-файлом. Данные лежат в томах
`postgres-data` и `redis-data`. Их порты опубликованы только на `127.0.0.1`.
Строки подключения собираются внутри Compose из `POSTGRES_PASSWORD`.

Gateway здесь не запускается. Compose создаёт внутреннюю сеть
`online-market-gateway` с подсетью `GATEWAY_NETWORK_SUBNET`. API доступен в ней
как `api:8080`. Процесс gateway подключается к этой сети и ходит на этот адрес.
`TRUSTED_PROXY_CIDRS` должен содержать ту же подсеть: API принимает
`x-forwarded-for` только от peer из неё.

## Сборка

```shell
./build/production/build.sh 1.0.0
```

Скрипт записывает имена образов в `build/production/.images.env`. По умолчанию
`TARGET_PLATFORM` равен `linux/amd64`. `PUSH=1` отправляет образы в registry,
заданный через `IMAGE_PREFIX`.

## Настройка

```shell
cp build/production/.env.example build/production/.env
```

Укажите пароль PostgreSQL и два независимых секрета токенов. Пароль базы
попадает в URL подключения, поэтому используйте в нём только буквы и цифры.
Файл в репозиторий не добавляйте.

## Первый администратор

Обычный `up` пользователя не создаёт. Пароль передаётся через окружение текущей
команды и в `build/production/.env` не записывается. Пароль должен быть не
короче 12 символов. Повторный запуск с тем же логином завершится ошибкой, если
пользователь уже есть.

```shell
export ADMIN_LOGIN='admin'
export ADMIN_PASSWORD='...'
export ADMIN_DISPLAY_NAME='Administrator'
export ADMIN_ROLES='admin'
make backend-production-admin
```

`ADMIN_ROLES` можно не задавать: тогда роль будет `admin`. Допустимые роли —
`admin` и `manager`.

## Запуск

```shell
docker compose \
  --env-file build/production/.env \
  --env-file build/production/.images.env \
  -f build/production/docker-compose.yml \
  up -d
```
