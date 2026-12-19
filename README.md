# pnp-scan-cidr

Сервис сканирования сети (CIDR). Образ: `docker.io/madnikulin50/pnp-scan-cidr:<tag>` (порт :8089). Для работы нужны `NET_RAW`/`NET_ADMIN`.

## Отладка в IDE

Готовые конфигурации в репозитории: GoLand — `.run/scan-cidr.run.xml` (откройте каталог репозитория как проект, запустите «scan-cidr (debug)»), VSCode — `.vscode/launch.json` (F5, delve).

1. Скопируйте `.env.example` в `.env` (в git не попадает) и заполните: `AGENT_SHARED_SECRET`/`TOKEN` — из `.env` нужного стенда (`docker-conf/<стенд>/.env` монорепы), `LOWCODE_API` — origin платформы: GoLand `http://localhost:3333` или стенды test9 `:28083`, test11 `:28084`, test13 `:28088`, test14 `:28089`.
2. Запускайте под отладчиком — env подхватывается из `.env` (VSCode) или из конфигурации (GoLand).
Сканирование с хоста требует прав (root или NET_RAW/NET_ADMIN).
3. Отладка с правкой SDK: временный `replace github.com/madnikulin50/pnp-agent-sdk => ../pnp-agent-sdk` в `go.mod` (не коммитить; CI проверяет отсутствие replace).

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
