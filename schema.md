# Схема данных QuoteSpring

## Крипто (`crypto.jsonl`)

| Поле | Тип | Описание |
|---|---|---|
| ts | ISO 8601 | момент сбора |
| asset | string | пара (WETH/USDC, WBTC/USDC) |
| price | float | цена в единицах валюты котировки |
| pool | string | адрес пула, обязателен в новых выпусках |
| block | int | номер блока, обязателен в новых выпусках |
| source | string | `ethereum_uniswap_v3` |
| license | string | `public blockchain data` |
| status | string | `RESEARCH_ONLY` |

## Акции США (`us_insiders.jsonl`)

| Поле | Тип | Описание |
|---|---|---|
| symbol | string | тикер (AAPL) |
| insider | string | имя инсайдера |
| date | date | дата сделки |
| code | string | тип сделки (S=продажа, P=покупка, A=грант, M=опцион) |
| shares | int | количество акций |
| price_per_share | float | цена исполнения в USD |
| source | string | `sec_edgar_form4` |
| license | string | `public domain (US government work)` |
| status | string | `RESEARCH_ONLY` |

## Металлы (`metals.jsonl`)

| Поле | Тип | Описание |
|---|---|---|
| commodity | string | металл (Gold, Copper, Nickel…) |
| unit | string | единица ($/troy oz, $/mt) |
| date | string | месяц (2024M12) |
| price | float | цена |
| source | string | `worldbank_pinksheet` |
| license | string | `CC BY 4.0` |

В исторической версии у металлов отсутствуют поля источника и лицензии. В новых выгрузках к ним добавляется attribution с указанием World Bank Pink Sheet.

## Валюты и облигации

В fx.jsonl поля pair, rate, quote_direction, rate_day и release_date описывают пару, курс, направление котировки, день наблюдения и выпуск H.10. В bonds.jsonl поля date, tenor и yield_pct дают дату, срок и доходность в процентах. В обеих группах сохраняются source, license и attribution.

## Целостность

Новые файлы записывают в UTF-8 с LF. Оба манифеста должны ссылаться на одни и те же байты. [Ограничения исторического выпуска](START_HERE.md).


`manifest.json` содержит SHA-256 каждого файла:

```json
{
  "schema": "quotespring.data_manifest.v1",
  "files": [
    {"name": "crypto.jsonl", "records": 24, "sha256": "..."}
  ]
}
```
