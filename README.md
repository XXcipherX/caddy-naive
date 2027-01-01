# caddy-naive

[![Publish](https://github.com/XXcipherX/caddy-naive/actions/workflows/publish.yml/badge.svg)](https://github.com/XXcipherX/caddy-naive/actions/workflows/publish.yml)
[![GHCR](https://img.shields.io/badge/ghcr.io-caddy--naive-blue)](https://github.com/users/XXcipherX/packages/container/package/caddy-naive)

Docker-образ [Caddy](https://caddyserver.com/) с модулем
[`forward_proxy` от klzgrad](https://github.com/klzgrad/forwardproxy/tree/naive)
для серверной части [NaïveProxy](https://github.com/klzgrad/naiveproxy).

Независимая сборка на базе [официального образа Caddy](https://hub.docker.com/_/caddy).
Поддерживаемые платформы — `linux/amd64` и `linux/arm64`.

## Получение образа

```sh
docker pull ghcr.io/xxcipherx/caddy-naive:latest
```

## Docker Compose

Пример `compose.yaml` для HTTPS на стандартных портах с автоматическим управлением сертификатами.

```yaml
services:
  caddy:
    image: ghcr.io/xxcipherx/caddy-naive:latest
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config

volumes:
  caddy_data:
  caddy_config:
```

Для работы NaïveProxy требуется [Caddyfile с директивой `forward_proxy`](https://github.com/klzgrad/naiveproxy#server-setup).
В примере файл находится рядом с `compose.yaml`. Том `caddy_data` сохраняет сертификаты и ключи между пересозданиями контейнера.

## Сборка и публикация

[GitHub Actions](https://github.com/XXcipherX/caddy-naive/actions/workflows/publish.yml)
собирает и публикует образ с тегом `latest` при изменениях в `main`,
по понедельникам в 04:23 UTC и при ручном запуске.

[Dockerfile](Dockerfile) использует `xcaddy` из `caddy:builder` и ветку `naive` модуля.
Готовый бинарный файл заменяет стандартный `caddy` в образе `caddy:latest`.
