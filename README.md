# pnp-scan-cidr

Сервис сканирования сети (CIDR). Образ: `docker.io/madnikulin50/pnp-scan-cidr:<tag>` (порт :8089). Для работы нужны `NET_RAW`/`NET_ADMIN`.

## Сборка и тесты

```bash
make test
make build-linux
make ddebug
```

## Локальный запуск

```bash
docker run --rm --cap-add NET_RAW --cap-add NET_ADMIN -p 8089:8089 pnp-scan-cidr:dev
```

## Релиз

Пуш тега `vX.Y.Z` → GitHub Actions публикует образ в Docker Hub.
