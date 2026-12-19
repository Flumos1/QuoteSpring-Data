# QuoteSpring Data — открытые рыночные котировки

**[Запуск и ограничения текущих данных](START_HERE.md)**

Компиляция помечена CC0 1.0. Проверяйте условия конкретного источника, включая атрибуцию World Bank.

> **Внимание:** корневые файлы `data/` — историческая версия и могут не проходить текущий манифест (LF/CRLF). Актуальный проверенный снимок: `snapshots/2026-12-17-r1/` (1241 запись). Не используйте корневой `data/` как текущий публичный фид.

## Что здесь

Котировки и рыночные данные, собранные **только из открытых источников**:

| Файл | Класс | Источник | Лицензия источника |
|---|---|---|---|
| `data/crypto.jsonl` | крипто (ETH, BTC) | публичный блокчейн (Uniswap DEX) | публичные данные |
| `data/us_insiders.jsonl` | акции США (сделки инсайдеров с ценами) | SEC EDGAR Form 4 | **public domain** (US government) |
| `data/metals.jsonl` | металлы (золото, медь, никель…) | World Bank Pink Sheet | CC BY 4.0 |
| `data/fx.jsonl` | валютные курсы | Federal Reserve H.10 | public domain, см. attribution |
| `data/bonds.jsonl` | доходности | US Treasury | public domain, см. attribution |

## Лицензия датасета

**CC0 1.0 Universal** — наша компиляция в общественном достоянии.
Сведения об источниках и атрибуцию сохраняйте при передаче данных.

## Формат

JSONL — одна запись на строку.

**Историческая запись криптокотировки** (без обязательных для новой версии pool и block)
```json
{"ts": "2026-12-07T15:21:44Z", "asset": "WETH/USDC", "price": 1459.47, "source": "ethereum_uniswap_v3", "license": "public blockchain data", "status": "RESEARCH_ONLY"}
```

**Акции США (SEC EDGAR Form 4):**
```json
{"symbol": "AAPL", "insider": "Khan Sabih", "date": "2026-11-25", "code": "S", "shares": 55000, "price_per_share": 349.38, "source": "sec_edgar_form4", "license": "public domain (US government work)", "status": "RESEARCH_ONLY"}
```

## Что означают записи SEC Form 4

Здесь приведены сведения об отдельных сделках из Form 4. Их нельзя использовать как замену дневным биржевым свечам OHLCV.

## Целостность

`data/manifest.json` содержит SHA-256 каждого файла. Проверка:

```bash
sha256sum data/*.jsonl
```

## Что НЕ включено и почему

- **Alpha Vantage (акции США OHLCV)** — research-only лицензия, нельзя перераспространять.
- **TradingView / Investing / Yahoo** — запрет на перераспределение.

## Схема

См. [schema.md](schema.md).

## Как это связано с проектами

- Сборщик: QuoteSpring (MIT, открытый код)
- Потребитель: DREAM (риск-платформа) — факторная модель на этих данных
- Связка: QuoteSpring → проверенный снимок → DREAM. Отдельный сценарный маршрут проходит от ИВМ через AMFE к DREAM.

## Статус

RESEARCH_ONLY — первые данные, сбор только начался. Датасет будет пополняться.
