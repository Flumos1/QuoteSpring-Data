# QuoteSpring Data — открытые рыночные котировки

**Общественное достояние (CC0 1.0).** Свободно используйте, копируйте, продавайте — без ограничений и без атрибуции.

## Что здесь

Котировки и рыночные данные, собранные **только из открытых источников**:

| Файл | Класс | Источник | Лицензия источника |
|---|---|---|---|
| `data/crypto.jsonl` | крипто (ETH, BTC) | публичный блокчейн (Uniswap DEX) | публичные данные |
| `data/us_insiders.jsonl` | акции США (сделки инсайдеров с ценами) | SEC EDGAR Form 4 | **public domain** (US government) |
| `data/metals.jsonl` | металлы (золото, медь, никель…) | World Bank Pink Sheet | CC BY 4.0 |

## Лицензия датасета

**CC0 1.0 Universal** — наша компиляция в общественном достоянии.
Никаких ограничений на использование.

## Формат

JSONL — одна запись на строку.

**Крипто:**
```json
{"ts": "2026-12-07T15:21:44Z", "asset": "WETH/USDC", "price": 1459.47, "source": "ethereum_uniswap_v3", "license": "public blockchain data", "status": "RESEARCH_ONLY"}
```

**Акции США (SEC EDGAR Form 4):**
```json
{"symbol": "AAPL", "insider": "Khan Sabih", "date": "2026-11-25", "code": "S", "shares": 55000, "price_per_share": 349.38, "source": "sec_edgar_form4", "license": "public domain (US government work)", "status": "RESEARCH_ONLY"}
```

## Почему акции США здесь законны

Цены акций на NYSE/NASDAQ — собственность бирж, их OHLCV без лицензии не получить.
Но **инсайдерские сделки** (SEC EDGAR Form 4) — это публичные факты о реальных
сделках с указанием цены исполнения. Работа правительства США — **public domain**.
Их можно свободно распространять.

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

- Сборщик: QuoteSpring (приватный код)
- Потребитель: DREAM (риск-платформа) — факторная модель на этих данных
- Связка: ИВМ → AMFE → DREAM → QuoteSpring

## Статус

RESEARCH_ONLY — первые данные, сбор только начался. Датасет будет пополняться.
