# telegram-bot-api

## Структура Compose

Файлы Docker Compose находятся в `compose/`; основной файл — `compose/docker-compose.yml`.
Команды запускайте из корня проекта через Makefile: он задаёт `--project-directory`
на корень checkout. Build contexts, bind mounts, `env_file` и секреты остаются
относительными к этому корню; имена Compose project, сервисов, сетей и томов сохранены.
При явном вызове Docker используйте `docker compose --project-directory . -f compose/docker-compose.yml ...`.
Если в приватной `.env` или окружении задан `COMPOSE_FILE`, добавьте `compose/`
к прежним именам файлов, сохранив прежний набор overlays и порядок. Для плавного
перехода Make также распознаёт прежние короткие имена, если файлы уже перенесены.
Не меняйте project name и не удаляйте прежние тома для переноса файлов.


## Hostkey Russia: Telegram DC traffic through Finland

The shared API on Russia uses the same pinned Bot API 9.6 image as server,
with a redsocks TCP redirector in the same container. Container-local iptables
redirects only Telegram TCP/443 to SOCKS. NET_ADMIN belongs to this network
namespace; host routes/firewall do not change. A local default route enables
OUTPUT/NAT processing, while explicit OUTPUT filtering and internal Docker
networks prevent direct egress. The wrapper supervises both processes and
forwards termination to them.
`--proxy` in upstream Bot API controls outgoing webhooks, not MTProto.

The Russia overlay joins `telegram-net` (internal) and the existing internal
`vless-relay_vpn-ingress` network. Telegram TCP goes through the existing
password-protected `entry:10091` SOCKS endpoint and the established Reality
reverse tunnel to hostkey-finland. The endpoint allows only Telegram IPv4
ranges on TCP 443 and rejects everything else. It shares the existing Telemt
SOCKS transport credential: copy only `secrets/telemt/socks-password` from the
relay to this project's `secrets/socks-password` (0600). Update both copies
when rotating that transport credential. Do not copy other relay secrets.
There is no direct public route from the API container if the proxy fails.
The host itself, VPN devices, and other bots keep their existing routes.

Private `.env` on Russia selects
`COMPOSE_FILE=compose/docker-compose.yml:compose/compose.russia.yml:compose/compose.resources.yml` and holds
TELEGRAM_API_ID / TELEGRAM_API_HASH. Preserve the named volume
`telegram-bot-api-data`; other bots on Russia can join `telegram-net` and mount
that volume read-only when required for media. No API port is published on Russia; use the internal Docker network or image-compose exec for diagnostics.
The HTTP probe checks API liveness; verify a real bot's getMe/getUpdates
separately to confirm Telegram connectivity.

Image activation and `make image-compose` use the host's Compose selection
in order, including the resource overlay with a 60-second health interval.
The image build keeps its base and Russia files. Without a host selection,
activation keeps the original Russia image defaults.

Versions live in `makefiles/versions.mk`; `make check image-check` validates
Compose, shell and release lifecycle. `make image-build` builds the proxy-enabled
API image in CI, and `make image-publish` publishes that exact artifact. Russia
workflow uses RUSSIA_VM_HOST, RUSSIA_VM_USER, RUSSIA_VM_SSH_KEY,
RUSSIA_VM_PROJECT_PATH and requires RUSSIA_DEPLOY_ENABLED=true for delivery.
`make ci-deploy` checks clean main/revision under a host lock and activates the
published digest with `--no-build --wait`. `make image-compose IMAGE_ARGS=ps`
inspects the active artifact. Legacy server delivery requires explicit
SERVER_DEPLOY_ENABLED=true; do not target Russia with the server secrets.
Existing server runtime and all its bots remain untouched by Russia delivery.

For moving a bot without dropping queued updates: stop its old polling process,
call deleteWebhook (without drop_pending_updates), then close on the old API.
Archive only this bot's private session directory, preserve ownership, restore
it into the new volume, then start polling against the new API. Never run two
copies of that session/token. This follows the
[upstream migration procedure](https://github.com/tdlib/telegram-bot-api#moving-a-bot-from-one-local-server-to-another).
Keep a private off-VM copy before activation. Do not print session paths, which
may contain the bot token. Rollback after new updates needs the latest closed
session and latest application database transferred back first.


`make image-smoke` runs the exact built image with synthetic API credentials
on an isolated internal Docker network. It checks the HTTP listener, BusyBox
route detection, NAT/filter rules, survival of unrelated adopted children,
and shutdown when the SOCKS redirector stops. It uses no production sessions
or external Telegram connection and runs before image publication in CI.

The first migrated client is gym-bot. Its closed session archive and final
PostgreSQL dump are retained privately on both VMs and off-VM under the
operator's gym-bot-migration-20261019 backup directory. The old API continues
serving other bots on server; do not start the old gym-bot session there.

## Internal webhook delivery on Russia

For notes-bot webhooks, set `TELEGRAM_WEBHOOK_CIDR` in the private `.env` to
`docker network inspect telegram-net --format '{{(index .IPAM.Config 0).Subnet}}'`.
The Russia overlay passes it into the API image. At every startup the wrapper
allows TCP/8080 to that subnet before the final OUTPUT rejection. This keeps
working when Docker reassigns the bot's address; update the setting if the
network subnet changes. Empty disables this exception. Only trusted bot
containers should join this internal network. Other ports and direct internet
egress remain blocked. No host firewall rules or published ports are added.

The image smoke test verifies HTTP delivery to another container on the private
network, including after API restart. API liveness alone does not verify webhooks.

## Настройки наблюдаемости

`monitoring/observability.json` описывает только компоненты и ресурсы этого
проекта: правила разбора логов, targets метрик и дашборды. Стандартные JSON/logfmt
логи и метрики контейнеров собираются общими средствами; пустой список ресурсов
не отключает общий сбор.

`make observability-check` проверяет пакет без сети, Docker и соседних checkout
(Python 3.9+). `make observability-export` создаёт `.observability/package.tar`;
CI публикует его как artifact. Экспорт содержит явно перечисленные файлы,
ревизию и SHA-256. Незакоммиченные ресурсы помечаются `source_state=worktree`.
Приватные `.env`, credentials и карта инфраструктуры в экспорт не входят.

В ресурсах задаётся логическое размещение `local` (сбор метрик рядом с сервисом)
или `central` (центральные провайдеры). Физическое размещение и набор других
пакетов задаются закрытой конфигурацией доставки. Сборщик строит итоговый файл
из закреплённых экспортов; обычная сборка этого проекта не зависит от них.
Копия Python-инструмента закреплена SHA-256 в `monitoring/tool.lock.json`.
