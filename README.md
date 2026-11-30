# caddy

Отдельный TLS-фронт для одного сервера на базе [Caddy](https://caddyserver.com). Сертификаты относятся ко всему серверу, а не к одному приложению, поэтому этот репозиторий не входит в compose-проекты приложений (userbot и другие). Приложение лишь слушает порт на `127.0.0.1`, а Caddy принимает 80/443, отдаёт сертификат и проксирует запросы.

Только Linux: контейнер работает в host-сети.

## Какой у вас случай

| Случай | Что делать |
| --- | --- |
| **A.** Новый сервер, сертификатов нет | Caddy сам получает Let's Encrypt. Шаблон `sites/userbot.acme.caddy.example` |
| **B.** Сертификат уже есть (certbot, wildcard, другой CA) | Caddy со своими файлами. Шаблон `sites/userbot.own-cert.caddy.example` |
| **C.** На сервере уже работает nginx с сертификатами | **Caddy не ставить.** Пример `nginx.example.conf` |
| **D.** Перенос на другой сервер | Выберите A, B или C для нового сервера, см. [Перенос](#перенос) |

Проверьте, что занимает порты, прежде чем выбирать:

```sh
sudo ss -ltnp | grep -E ':(80|443)\b'
```

Если 80/443 уже слушает nginx или другой прокси, это случай C: два сервиса не смогут занять одни и те же порты.

## Установка (случаи A и B)

```sh
git clone https://github.com/ant-Visor/caddy.git ~/caddy && cd ~/caddy
cp .env.example .env && vim .env

# тома для сертификатов, один раз (имена из .env; команда идемпотентна)
docker volume create "$(grep ^CADDY_DATA_VOLUME .env | cut -d= -f2)"
docker volume create "$(grep ^CADDY_CONFIG_VOLUME .env | cut -d= -f2)"

# описание сайта: скопируйте шаблон и впишите свой домен
cp sites/userbot.acme.caddy.example sites/userbot.caddy      # случай A
# cp sites/userbot.own-cert.caddy.example sites/userbot.caddy  # случай B
vim sites/userbot.caddy

docker compose run --rm --no-deps caddy caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
docker compose up -d
docker compose logs --tail=80 caddy
curl -fsS https://bot.example.com/health
```

До запуска приложения на `127.0.0.1:8080` ответ будет 502: это значит, что TLS работает и Caddy ждёт приложение.

Один домен на сайт: для каждого нового сервиса добавляйте свой файл `sites/<имя>.caddy`. Реальные `sites/*.caddy` в git не попадают, в репозитории лежат только шаблоны `*.example`.

### Что нужно для случая A

- DNS A-запись домена указывает на этот сервер (например, бесплатный домен на [DuckDNS](https://www.duckdns.org/domains)).
- Порты 80 и 443 доступны из интернета. Порт 80 нужен для проверки домена.
- Для проб используйте staging-центр сертификации (раскомментируйте блок `tls { ca ... }` в шаблоне), чтобы не упереться в лимиты Let's Encrypt. Сертификат при этом недоверенный, перед боевым запуском закомментируйте блок и перезапустите.

#### Открыть порты (Oracle Cloud)

Compute -> Instances -> ваша VM -> Attached VNICs -> Primary VNIC -> Subnet -> Security Lists -> Add Ingress Rules: два правила для TCP 80 и 443 (Source CIDR `0.0.0.0/0`, Stateless не отмечать, Source Port Range пустой).

```sh
sudo iptables -I INPUT 1 -p tcp -m multiport --dports 80,443 -j ACCEPT
sudo iptables -L INPUT -n -v --line-numbers
```

Контейнер в host-сети проходит цепочку INPUT, поэтому правила FORWARD и DOCKER-USER здесь не нужны. Для HTTP/3 откройте также UDP 443. Не отключайте firewall целиком.

### Что нужно для случая B

Положите файлы сертификата в `certs/` (`fullchain.pem`, `privkey.pem`) либо укажите `CERTS_DIR` на готовую папку.

**certbot (Let's Encrypt, уже выпущенные сертификаты).** В `/etc/letsencrypt/live/<домен>/` лежат символьные ссылки на `archive/`. Если примонтировать только `live/`, ссылки сломаются, поэтому монтируется вся папка:

```sh
# .env
CERTS_DIR=/etc/letsencrypt
# sites/userbot.caddy
tls /certs/live/bot.example.com/fullchain.pem /certs/live/bot.example.com/privkey.pem
```

**Продление.** Caddy читает файлы сертификатов при запуске и не следит за ними. После каждого продления выполняйте перезагрузку. Для certbot это deploy-hook:

```sh
sudo certbot renew --deploy-hook "docker exec caddy caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile"
```

Для постоянной настройки добавьте ту же строку как `--deploy-hook` при выпуске сертификата или в `/etc/letsencrypt/renewal/<домен>.conf` (`renew_hook`).

**Права.** Закрытый ключ должен читаться внутри контейнера. Контейнер Caddy работает от root, поэтому права `600` у root подходят.

## Случай C: уже работает nginx

Ничего не устанавливайте из этого репозитория. Добавьте в nginx сервер-блок по образцу `nginx.example.conf`: он проксирует домен на приложение на `127.0.0.1:8080`. Сертификаты остаются те же, что настроены в nginx.

## Обновление и изменения

Файлы `sites/*.caddy` смонтированы папкой, поэтому после правок достаточно перезагрузки без остановки сервиса:

```sh
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile
```

Файлы `Caddyfile`, `compose.yaml`, `.env` смонтированы или читаются при создании контейнера. Если вы их изменили, сделали `git pull` или заново клонировали репозиторий, пересоздайте контейнер (несколько секунд недоступности, сертификаты в томе сохраняются):

```sh
docker compose up -d --force-recreate
```

Образ `caddy:2-alpine` обновляется командой `docker compose pull && docker compose up -d`.

## Перенос

### На новый сервер без сертификатов (A)

Установите по инструкции выше с шаблоном A и переведите DNS домена на новый IP. Проверка домена (HTTP-01) проходит только когда домен указывает на этот сервер: пока DNS смотрит на старый, Caddy будет повторять неудачные попытки, а как только DNS переключится, выпустит сертификат сам. Следите за `docker compose logs caddy`. Если нельзя допустить паузу, перенесите тома старого сервера (см. ниже) и переключайте DNS после проверки.

### На сервер с готовыми сертификатами (B)

Скопируйте на новый сервер файлы сертификата (или настройте certbot там), используйте шаблон B и `CERTS_DIR`. Домен приложения может отличаться: в `sites/*.caddy` укажите домен нового сервера.

### На сервер с nginx (C)

Ничего не делать с этим репозиторием. Настройте nginx по `nginx.example.conf`.

### Перенос тех же сертификатов Caddy между серверами (тот же домен)

Тома Caddy можно перенести архивом. Это нужно, только если домен остаётся прежним и выпуск нового сертификата нежелателен:

```sh
# на старом сервере
docker run --rm -v caddy_data:/data -v "$PWD":/backup alpine tar czf /backup/caddy_data.tgz -C /data .
# на новом (том создать заранее: docker volume create caddy_data)
docker run --rm -v caddy_data:/data -v "$PWD":/backup alpine tar xzf /backup/caddy_data.tgz -C /data
```

Файл содержит закрытые ключи: передавайте по защищённому каналу и удалите после переноса.

### Когда Caddy раньше жил внутри compose сервера userbot

Старая схема держала Caddy в проекте `server` с томами `server_caddy_data` и `server_caddy_config`. Оставьте эти тома, и сертификат не будет выпущен заново:

```sh
docker volume ls | grep caddy        # ожидаем server_caddy_data и server_caddy_config
git clone https://github.com/ant-Visor/caddy.git ~/caddy && cd ~/caddy
cp .env.example .env
#   CADDY_DATA_VOLUME=server_caddy_data
#   CADDY_CONFIG_VOLUME=server_caddy_config
cp sites/userbot.acme.caddy.example sites/userbot.caddy   # домен тот же, что был в WEBAPP_DOMAIN
vim sites/userbot.caddy
docker rm -f server-caddy-1            # оба контейнера хотят 80/443, остановите старый ПЕРЕД запуском
docker compose up -d
```

Не удаляйте тома `server_caddy_*` командой `docker volume rm`.

## Контракт с приложением

Приложение публикует порт только на loopback (для userbot это `127.0.0.1:8080`), наружу порты приложения не открываются. Caddy и приложение не знают друг о друге, и перезапуск, пересборка или повторный клон приложения не затрагивают Caddy и сертификаты.
