# Deadlock API Research

## App ID: 1422450 (кодовое имя "Citadel")

## Официальный Steam API
- НЕТ официального Valve API для матчей
- Есть только `ICitadelAdmin_1422450/GetReplayURL` — возвращает URL реплея по match_id (нужен Steam API key + salt)
- `IGCVersion_1422450` — версия Game Coordinator, бесполезно для данных

## Главный источник: api.deadlock-api.com

### Как работает
1. Игрок играет матч → Steam кеширует replay URL в `appcache/httpcache/`
2. Инструмент `deadlock-api-ingest` (open source, Rust) сканирует кеш, достаёт match_id + salt
3. Централизованный API через Steam GC + прокси-боты получает данные матча
4. Данные хранятся в ClickHouse + S3

### Важно: Valve в 2024-2025 жёстко урезал rate limit на GC до 10 запросов → покрытие матчей неполное

### Эндпоинты матчей
- `GET /v1/matches/{match_id}/metadata` — полные данные матча (4 req/s)
- `GET /v1/matches/active` — топ 200 активных матчей
- `GET /v1/matches/{match_id}/live/url` — URL для спектейта

### Эндпоинты игроков
- `GET /v1/players/{account_id}/match-history` — история матчей (32-bit Steam account ID)
- `GET /v1/players/{account_id}/hero-stats` — стата по героям
- `GET /v1/players/{account_id}/mmr-history` — история MMR
- `GET /v1/players/{account_id}/card` — карточка игрока

### Аналитика
- `/v1/analytics/hero-stats` — винрейт, KDA, нетворс по героям
- `/v1/analytics/hero-counter-stats` — контрпики
- `/v1/analytics/hero-synergy-stats` — синергии
- `/v1/analytics/item-stats` — статистика предметов
- `/v1/analytics/kill-death-stats` — тепловая карта убийств (100x100 grid)
- `/v1/analytics/badge-distribution` — распределение рангов

### Лидерборды
- `GET /v1/leaderboard/{region}` — регионы: Europe, Asia, NAmerica, SAmerica, Oceania
- `GET /v1/leaderboard/{region}/{hero_id}` — по герою

### Rate limits
- Большинство: 100 req/s
- Metadata: 4 req/s
- Без API ключа для чтения

## Статические данные: assets.deadlock-api.com
- `GET /v2/heroes` — все герои, способности, статы, картинки
- `GET /v2/heroes/{id}` — герой по ID
- `GET /v2/items` — все предметы
- `GET /v2/items/{id_or_class_name}` — предмет
- `GET /v2/ranks` — ранги

## Идентификаторы игроков
- account_id = Steam 64-bit SteamID64 - 76561197960265728 (32-bit account ID)

## Аналоги (конкуренты)
- tracklock.gg
- statlocker.gg
- deadlock.farm

## Полезные GitHub репозитории
- `deadlock-api/deadlock-api-rust` — исходник основного API (Axum, ClickHouse, PostgreSQL, Redis, S3)
- `deadlock-api/deadlock-api-ingest` — Rust, сканер Steam кеша
- `deadlock-api/haste` — Rust, парсер реплеев (31 мин матч за ~660ms)
- `deadlock-api/deadlock-api-assets` — статические данные
- `SteamDatabase/Protobufs` — protobuf определения, обновляются с каждым патчем
- `deadlock-wiki/deadbot` — Python, декомпилятор .vdata_c файлов игры → JSON
