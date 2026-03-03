# Deadlock Tracker — Research

## Игра

- **App ID:** 1422450 (кодовое имя "Citadel")
- Статус: закрытая бета, полный релиз ожидается не раньше конца 2026
- Движок: Source 2

---

## Официальный Steam API

Valve не открыл публичный API для матчей. Из официального есть только:

| Эндпоинт | Что делает |
|---|---|
| `ICitadelAdmin_1422450/GetReplayURL` | Возвращает URL реплея по match_id + salt + cluster_id |
| `IGCVersion_1422450` | Версия Game Coordinator — бесполезно |

Стандартные `ISteamUserStats` и прочие для Deadlock не работают.

---

## Как реально работает экосистема

Все существующие трекеры (tracklock.gg, statlocker.gg) живут на костылях:

```
Игрок играет матч
  → Steam кеширует replay URL в appcache/httpcache/ (локально на диске)
  → Инструмент deadlock-api-ingest (Rust, open source)
    сканирует кеш → достаёт match_id + salt
  → Отправляет в api.deadlock-api.com
  → API через Steam GC + прокси-боты тянет данные матча
  → Хранит в ClickHouse + S3
```

**Проблема:** Valve в 2025 порезал rate limit на GC до 10 запросов → statlocker потерял 90% покрытия.

---

## Основной Community API: api.deadlock-api.com

Бесплатно, без API ключа, 100 req/s.

### Матчи
| Эндпоинт | Описание |
|---|---|
| `GET /v1/matches/{match_id}/metadata` | Полные данные матча (4 req/s) |
| `GET /v1/matches/active` | Топ 200 активных матчей |

### Игроки
| Эндпоинт | Описание |
|---|---|
| `GET /v1/players/{account_id}/match-history` | История матчей |
| `GET /v1/players/{account_id}/hero-stats` | Стата по героям |
| `GET /v1/players/{account_id}/mmr-history` | История MMR |
| `GET /v1/players/{account_id}/card` | Карточка игрока |

> `account_id` = SteamID64 − 76561197960265728

### Аналитика
| Эндпоинт | Описание |
|---|---|
| `/v1/analytics/hero-stats` | Winrate, KDA, нетворс по героям |
| `/v1/analytics/hero-counter-stats` | Контрпики |
| `/v1/analytics/hero-synergy-stats` | Синергии |
| `/v1/analytics/item-stats` | Стата предметов |
| `/v1/analytics/kill-death-stats` | Тепловая карта убийств (100×100) |
| `/v1/analytics/badge-distribution` | Распределение рангов |

### Лидерборды
`GET /v1/leaderboard/{region}` — регионы: `Europe`, `Asia`, `NAmerica`, `SAmerica`, `Oceania`

---

## Статические данные: assets.deadlock-api.com/v2/

| Эндпоинт | Описание |
|---|---|
| `/v2/heroes` | Все герои, способности, статы, картинки |
| `/v2/heroes/{id}` | Герой по ID |
| `/v2/items` | Все предметы |
| `/v2/ranks` | Ранги |

---

## Replay Pipeline

| Шаг | Официально? | Примечание |
|---|---|---|
| Получить `match_id` | Нет | Нет публичного API |
| Получить `salt` | Нет | Только из appcache или Steam GC (rate limit 10/req) |
| Вызвать `GetReplayURL` | **Да** | Официальный Steam API, нужен steam api key + salt |
| Скачать `.dem` с Valve CDN | **Да** | Публичный HTTP, авторизация не нужна |
| Парсить `.dem` | Серая зона | Формат не задокументирован, но Valve не блокирует (прецедент Dota 2 — 10+ лет) |

**Бутылочное горлышко — `salt`.** Без него нельзя получить URL реплея.

### Парсеры реплеев
- [haste](https://github.com/deadlock-api/haste) (Rust) — 31 мин матч за ~660ms
- [source2-demo](https://github.com/Rupas1k/source2-demo) (Rust)
- [clarity](https://github.com/skadistats/clarity) (Java)

### Что можно достать из реплея (чего нет в API)
- Поминутные тепловые карты позиций
- Точный timeline (способности, покупки, файты)
- Цепочки CC, кто инициировал тимфайты
- Детальная экономика по времени

---

## Стратегия сбора данных

### Слой 1 — api.deadlock-api.com (сразу работает)
Покрытие: ~30–50% матчей. Берём бесплатно.

### Слой 2 — Свой ingest endpoint
Каждый пользователь сайта = источник match_id+salt.

| Вариант | Сложность | Автоматизация |
|---|---|---|
| Форма "загрузи httpcache папку" | MVP | Ручная |
| Browser Extension + Native Messaging | Средне | Автоматическая при игре |
| Desktop companion app (Rust/Go/Electron) | Сложно | Фоновая, максимальная |

### Слой 3 — Реплей парсинг
Качаем `.dem` → парсим через haste → уникальные данные которых нет ни у кого.

---

## Конкуренты

- [tracklock.gg](https://tracklock.gg)
- [statlocker.gg](https://statlocker.gg)
- [deadlock.farm](https://deadlock.farm)

---

## Полезные репозитории

| Репо | Язык | Что делает |
|---|---|---|
| [deadlock-api/deadlock-api-rust](https://github.com/deadlock-api/deadlock-api-rust) | Rust | Основной community API |
| [deadlock-api/deadlock-api-ingest](https://github.com/deadlock-api/deadlock-api-ingest) | Rust | Сканер Steam appcache |
| [deadlock-api/haste](https://github.com/deadlock-api/haste) | Rust | Быстрый парсер реплеев |
| [deadlock-api/deadlock-api-assets](https://github.com/deadlock-api/deadlock-api-assets) | Python | Статические данные |
| [SteamDatabase/Protobufs](https://github.com/SteamDatabase/Protobufs) | — | Protobuf определения (обновляются с патчами) |
| [deadlock-wiki/deadbot](https://github.com/deadlock-wiki/deadbot) | Python | Декомпилятор .vdata_c → JSON |
| [Rupas1k/source2-demo](https://github.com/Rupas1k/source2-demo) | Rust | Парсер Source2 реплеев |
| [skadistats/clarity](https://github.com/skadistats/clarity) | Java | Парсер реплеев (Java) |
