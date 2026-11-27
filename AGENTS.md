# AGENTS.md — AquaMind

> Автозагружаемый контекст для ИИ-агента. Читай этот файл первым, затем — `PROGRESS.md` (полная карта и статус).

## Что это
Дипломный проект (VK Education, трек «Микросервисы на Go»): автоматизация аквакультуры (УЗВ/аквариумы). Язык — **Go**. Команда: Антон (Edge, наша зона) + Роман (Backend).

## Архитектура
- **Edge** (`edge/`) — автономный контроллер на Raspberry Pi 3B+: датчики → правила → GPIO/светодиоды, локальный SQLite (outbox), веб-дашборд (`:8081`). **Наша зона ответственности.**
- **Backend** (`backend/`) — приём данных, PostgreSQL, Telegram-алерты. Задеплоен на VPS `5.63.153.76` (Docker + nginx). Зона Романа.
- **Frontend** — встроен в бинарник Backend (`//go:embed`).
- **Общий код** — `contract/syncv1/` (SyncBatch/Ack).

Слои (Clean Architecture): `delivery → usecase → adapter`; порты объявляет потребитель в `usecase/<сценарий>/ports.go`.

## Стек
- Go 1.26+ (на ноутбуке go1.27.3). `modernc.org/sqlite` (без CGO), `go-rpio` (GPIO), `yaml.v3`, `pgx/v5`.
- Проверки перед коммитом: `go build ./... && go vet ./... && go test ./...`.

## Статус (26.11.2026)
Этапы 1–10 готовы, проверены вживую. Данные с Pi доходят до Backend. **Ждём/дальше:** реле-модуль (реальные актуаторы), HTTPS (certbot), Telegram-токен, расписание кормления, API истории для Frontend.

## Как запускать (Windows / PowerShell, не bash)
```powershell
go build ./...; go test ./...; go vet ./...
$env:AQUAMIND_SCENARIO="edge/scenarios/no_flow.csv"; go run ./edge/cmd/edge
# Кросс-компиляция под Pi (ARMv7):
$env:GOOS="linux"; $env:GOARCH="arm"; $env:GOARM="7"; go build -o bin/edge-pi ./edge/cmd/edge
```
`make` НЕ обязателен (обёртки над go). Docker нужен только на сервере (там уже стоит). На ноутбуке Edge — `hardware: console` (симуляция CSV).

## Окружение DeepSeek Harness
Работаем через Web GUI DSH. Включены плагины: терминалы (фоновые задачи), git worktree, forge/GitHub, поиск по прошлым сессиям.
- Репозиторий для экспериментов/работы: `https://github.com/Anton-Babaev/AquaMindHarness.git`.
- Ветка/коммиты — по договорённости; реальные датчики не обязательны (CSV), исполнители — через реле (ждут модуль).
