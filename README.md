# caddy

HTTPS для сервера: Caddy принимает 80/443, сам получает сертификат Let's Encrypt и проксирует домен на сервис, который слушает порт на `127.0.0.1`. Не привязан к конкретному приложению и не входит в их compose-проекты, поэтому пересборка и переустановка приложений сертификат не затрагивают.

Только Linux (контейнер работает в host-сети).

## Установка

Нужно: DNS A-запись домена указывает на этот сервер, порты 80 и 443 открыты из интернета (80 нужен для проверки домена), Docker с compose.

```sh
git clone https://github.com/ant-Visor/caddy.git
cd caddy
cp .env.example .env
vim .env            # DOMAIN и при необходимости UPSTREAM
docker compose up -d
docker compose logs --tail=50 caddy
curl -fsS https://bot.example.com/health
```

Если приложение ещё не запущено, `curl` вернёт 502: TLS уже работает, Caddy ждёт приложение.

### Настройки `.env`

| Переменная | Обязательна | Значение |
| --- | --- | --- |
| `DOMAIN` | да | домен, например `bot.example.com` |
| `UPSTREAM` | нет | куда проксировать, по умолчанию `127.0.0.1:8080` |

Сертификаты и данные ACME лежат в `data/` и `config/` рядом с репозиторием. Не удаляйте эти папки: выпуск заново ограничен лимитами Let's Encrypt.

### Порты (Oracle Cloud)

Compute -> Instances -> ваша VM -> Attached VNICs -> Primary VNIC -> Subnet -> Security Lists -> Add Ingress Rules: TCP 80 и TCP 443, Source CIDR `0.0.0.0/0`. На самой машине:

```sh
sudo iptables -I INPUT 1 -p tcp -m multiport --dports 80,443 -j ACCEPT
```

Для HTTP/3 откройте ещё UDP 443.

### Обновление

После `git pull` или правки `.env` пересоздайте контейнер (несколько секунд недоступности, сертификаты сохраняются в `data/`):

```sh
docker compose up -d --force-recreate
```

---

## Если сертификаты уже есть

Выберите свой случай. Установка та же, добавляются одна-две строки в `.env`.

### Файлы сертификата (любой центр сертификации, wildcard)

Положите `fullchain.pem` и `privkey.pem` в папку `certs/` и добавьте в `.env`:

```sh
TLS=tls /certs/fullchain.pem /certs/privkey.pem
```

Затем `docker compose up -d`. Caddy не будет выпускать свой сертификат.

### certbot на этом же сервере

В `/etc/letsencrypt/live/<домен>/` лежат символьные ссылки на `archive/`, поэтому подключается вся папка `/etc/letsencrypt`, а не `live/`:

```sh
CERTS_DIR=/etc/letsencrypt
TLS=tls /certs/live/bot.example.com/fullchain.pem /certs/live/bot.example.com/privkey.pem
```

Caddy читает файлы только при запуске. После каждого продления нужна перезагрузка:

```sh
sudo certbot renew --deploy-hook "docker exec caddy caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile"
```

(Либо пропишите эту команду как `renew_hook` в `/etc/letsencrypt/renewal/<домен>.conf`.)

### Старый Caddy внутри compose проекта server

Раньше Caddy жил в compose сервера (тома `server_caddy_data` и `server_caddy_config`). Чтобы не выпускать сертификат заново, перенесите данные из томов и остановите старый контейнер, он занимает 80/443:

```sh
docker volume ls | grep caddy
docker rm -f server-caddy-1
mkdir -p data config
docker run --rm -v server_caddy_data:/from -v "$PWD/data":/to alpine cp -a /from/. /to/
docker run --rm -v server_caddy_config:/from -v "$PWD/config":/to alpine cp -a /from/. /to/
docker compose up -d
```

Тома `server_caddy_*` не удаляйте, пока не убедитесь, что новая схема работает.

### На сервере уже работает nginx со своими сертификатами

Caddy не нужен, и ставить его нельзя: порты 80/443 заняты. Проксируйте домен в nginx на сервис:

```nginx
server {
  listen 443 ssl;
  server_name bot.example.com;
  ssl_certificate     /etc/letsencrypt/live/bot.example.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/bot.example.com/privkey.pem;
  location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto https;
  }
}
```

### Перенос на другой сервер

Установите заново по инструкции выше (или по случаю выше, если на новом сервере уже есть сертификаты) и переключите DNS домена на новый IP. Чтобы сохранить уже выпущенный сертификат, скопируйте папки `data/` и `config/` на новый сервер (в них закрытые ключи: передавайте по защищённому каналу).
