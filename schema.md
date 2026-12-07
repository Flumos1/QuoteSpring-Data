# Схема данных QuoteSpring

## Крипто (`crypto.jsonl`)

| Поле | Тип | Описание |
|---|---|---|
| ts | ISO 8601 | момент сбора |
| asset | string | пара (WETH/USDC, WBTC/USDC) |
| price | float | цена в USD (quote) |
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

## Целостность

`manifest.json` содержит SHA-256 каждого файла:

```json
{
  "schema": "quotespring.data_manifest.v1",
  "files": [
    {"name": "crypto.jsonl", "records": 24, "sha256": "..."}
  ]
}
```
