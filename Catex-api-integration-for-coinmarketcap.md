This API is used for Catex integration api for coinmarketcap 
***
## 1. Market Summary API

Request description: The summary endpoint is to provide an overview of market data for all tickers and all market pairs on the exchange.

Request type: GET

Signature required: No

Parameter: No

Request Url: https://www.catex.io/api/cmc/summary

Response type: JSON Array

Response Description:

| Field  | Description |
| ------------- | ------------- |
| trading_pairs  | Identifier of a ticker with delimiter to separate base/quote, eg. BTC_USDT (Price of BTC is quoted in USDT) |
| last_price  | Last transacted price of base currency based on given quote currency |
| highest_price_24h  | Highest price of base currency based on given quote currency in the last 24-hrs |
| lowest_price_24h  | Lowest price of base currency based on given quote currency in the last 24-hrs |
| highest_bid  | Highest bid price of base currency based on given quote currency |
| lowest_ask  | Lowest Ask price of base currency based on given quote currency |
| price_change_percent_24h  | 24-hr % price change of market pair, for example, if this field value is 3.2, it means the change is 3.2% |
| quote_volume  | 24-hr volume of market pair denoted in QUOTE currency, Let's say if the pair is BTC_USDT, this filed means USDT volume |
| base_volume  | 24-hr volume of market pair denoted in BASE currency, Let's say if the pair is BTC_USDT, this filed means BTC volume|



Example: 
```
# Request
GET https://www.catex.io/api/cmc/summary

# Response
[
  
    {
        "trading_pairs":"ETH_BTC",
        "base_currency":"ETH",
        "lowest_price_24h":0.06513,
        "quote_volume":60.271177725,
        "base_volume":922.4878,
        "price_change_percent_24h":-0.28,
        "lowest_ask":0.06528,
        "highest_price_24h":0.06561,
        "quote_currency":"BTC",
        "highest_bid":0.06527,
        "last_price":0.06527
    },
    {
        "trading_pairs":"ETH_USDT",
        "base_currency":"ETH",
        "lowest_price_24h":1715.21,
        "quote_volume":1281160.396952,
        "base_volume":740.8255,
        "price_change_percent_24h":-0.53,
        "lowest_ask":1725.24,
        "highest_price_24h":1747.21,
        "quote_currency":"USDT",
        "highest_bid":1725.22,
        "last_price":1725.24
    },
    {
        "trading_pairs":"BTC_USDT",
        "base_currency":"BTC",
        "lowest_price_24h":26257.49,
        "quote_volume":1207843.23510995,
        "base_volume":45.625445,
        "price_change_percent_24h":-0.27,
        "lowest_ask":26429.27,
        "highest_price_24h":26688.3,
        "quote_currency":"USDT",
        "highest_bid":26429.24,
        "last_price":26429.25
    }
]
```

## 2. Assets API

Request description: The assets endpoint is to provide a detailed summary for each currency available on the exchange.

Request type: GET

Signature required: No

Parameter: No

Request Url: https://www.catex.io/api/cmc/assets

Response type: JSON Array

Response Description:

| Field  | Description |
| ------------- | ------------- |
| name  | Full name of cryptocurrency |
| unified_cryptoasset_id  | Unique ID of cryptocurrency assigned by Unified Cryptoasset ID |
| can_withdraw  | Identifies whether withdrawals are enabled or disabled |
| can_deposit  | Identifies whether deposits are enabled or disabled |
| maker_fee  | Fees applied when liquidity is added to the order book. |
| taker_fee  | Fees applied when liquidity is removed from the order book. |
| min_withdraw  | Identifies the single minimum withdrawal amount of a cryptocurrency. |
| max_withdraw  | Identifies the single maximum withdrawal amount of a cryptocurrency. |


Example: 
```
# Request
GET https://www.catex.io/api/cmc/assets

# Response
{
    "BTC":{
        "max_withdraw":"2.00000000",
        "maker_fee":0.001,
        "name":"Bitcoin",
        "taker_fee":0.001,
        "can_withdraw":"true",
        "can_deposit":"true",
        "unified_cryptoasset_id":1,
        "min_withdraw":"0.00100000"
    },
    "ETH":{
        "max_withdraw":"20.00000000",
        "maker_fee":0.001,
        "name":"Ethereum",
        "taker_fee":0.001,
        "can_withdraw":"true",
        "can_deposit":"true",
        "unified_cryptoasset_id":1027,
        "min_withdraw":"0.02000000"
    },
    "XRP":{
        "max_withdraw":"5000000.00000000",
        "maker_fee":0.001,
        "name":"Ripple",
        "taker_fee":0.001,
        "can_withdraw":"true",
        "can_deposit":"true",
        "unified_cryptoasset_id":52,
        "min_withdraw":"5.00000000"
    }
}
```

## 3. Ticker info API

Request description: The ticker endpoint is to provide a 24-hour pricing and volume summary for each market pair available on the exchange.

Request type: GET

Signature required: No

Parameter: No

Request Url: https://www.catex.io/api/cmc/ticker

Response type: JSON Array

Response Description:

| Field  | Description |
| ------------- | ------------- |
| base_id  | The base pair Unified Cryptoasset ID |
| quote_id  | The quote pair Unified Cryptoasset ID. |
| last_price  | Last transacted price of base currency based on given quote currency |
| base_volume  | 24-hour trading volume denoted in BASE currency |
| quote_volume  | 24 hour trading volume denoted in QUOTE currency |
| isFrozen  | Indicates if the market is currently enabled (0) or disabled (1). |


Example: 
```
# Request
GET https://www.catex.io/api/cmc/ticker

# Response
{
    "BTC_USDT":{
        "base_id":1,
        "quote_volume":4479485.43027316,
        "quote_id":825,
        "base_volume":482.57292761,
        "isFrozen":"0",
        "last_price":9251.72
    },
    "ETH_USDT":{
        "base_id":1027,
        "quote_volume":1468093.10939447,
        "quote_id":825,
        "base_volume":6161.29712107,
        "isFrozen":"0",
        "last_price":237.17
    },
    "XRP_BTC":{
        "base_id":52,
        "quote_volume":21.72052701,
        "quote_id":1,
        "base_volume":1081534.96681199,
        "isFrozen":"0",
        "last_price":0.00001998
    }
}
```

## 4. OrderBook info API

Request description: The order book endpoint is to provide a complete level 2 order book (arranged by best asks/bids) with full depth returned for a given market pair.

Request type: GET

Signature required: No

Parameter: 
| Field  | Description |
| ------------- | ------------- |
| market_pair | A pair such as “BTC_USDT” |
| depth |  Orders depth quantity: [10,20,50,100] Not defined or 0 = full order book, Depth = 100 means 50 for each bid/ask side. |
| level |  Level 1 – Only the best bid and ask.  Level 3 – Complete order book, no aggregation, Default value is 3 |

Request Url: https://www.catex.io/api/cmc/orderbook/market_pair?market_pair=BTC_USDT

Response type: JSON Array

Response Description:

| Field  | Description |
| ------------- | ------------- |
| timestamp| Unix timestamp in milliseconds for when the last updated time occurred. |
| bids  | An array containing 2 elements. The offer price and quantity for each bid order. |
| asks| An array containing 2 elements. The ask price and quantity for each ask order. |


Example: 
```
# Request
GET https://www.catex.io/api/cmc/orderbook/market_pair?market_pair=BTC_USDT

# Response
{
    "asks":[
        [
            "9248.83000000",
            "0.07100000"
        ],
        [
            "9249.56000000",
            "0.17439538"
        ],
        [
            "9249.84000000",
            "0.03269500"
        ],
        [
            "9250.00000000",
            "0.06392877"
        ],
        [
            "9250.39000000",
            "0.01774740"
        ],
        [
            "9253.53",
            "0.051371"
        ]
    ],
    "bids":[
        [
            "9250.00000000",
            "0.06392877"
        ],
        [
            "9249.56000000",
            "0.16580000"
        ],
        [
            "9249.52000000",
            "0.01782400"
        ],
        [
            "9249.35000000",
            "0.03214200"
        ],
        [
            "9248.83000000",
            "0.07120000"
        ],
        [
            "9248.42",
            "0.014375"
        ]
    ],
    "timestamp":1594134689918
}
```

## 5. Trades info API

Request description: The trades endpoint is to return data on all recently completed trades for a given market pair.

Request type: GET

Signature required: No

Parameter: 
| Field  | Description |
| ------------- | ------------- |
| market_pair | A pair such as “BTC_USDT” |

Request Url: https://www.catex.io/api/cmc/trades/market_pair?market_pair=BTC_USDT

Response type: JSON Array

Response Description:

| Field  | Description |
| ------------- | ------------- |
| trade_id | A unique ID associated with the trade for the currency pair transaction |
| price | Last transacted price of base currency based on given quote currency |
| base_volume | Transaction amount in BASE currency.|
| quote_volume  | Transaction amount in QUOTE currency. |
| timestamp | Unix timestamp in milliseconds for when the transaction occurred. |
| type| Used to determine whether or not the transaction originated as a buy or sell. buy – Identifies an ask was removed from the order book. sell – Identifies a bid was removed from the order book. |

Example: 
```
# Request
GET  https://www.catex.io/api/cmc/trades/market_pair?market_pair=BTC_USDT

# Response
[
    {
        "price":9259.81,
        "quote_volume":269.40139341,
        "base_volume":0.02909362,
        "type":"sell",
        "tradeID":"2c9f9f67731f65cd0173299edf4b04a5",
        "timestamp":1594131144523
    },
    {
        "price":9260,
        "quote_volume":256.9879648,
        "base_volume":0.02775248,
        "type":"sell",
        "tradeID":"2c9f9f67731f65cd0173299edd97049d",
        "timestamp":1594131144087
    },
    {
        "price":9260.148,
        "quote_volume":5754.2559672,
        "base_volume":0.6214,
        "type":"buy",
        "tradeID":"2c9f9f677323f5770173299edd235e1e",
        "timestamp":1594131143970
    },
    {
        "price":9260,
        "quote_volume":501.411869,
        "base_volume":0.05414815,
        "type":"buy",
        "tradeID":"2c9f9f67731f65cd0173299e84420474",
        "timestamp":1594131121218
    },
    {
        "price":9260.12,
        "quote_volume":185.2024,
        "base_volume":0.02,
        "type":"sell",
        "tradeID":"2c9f9f67731f65cd0173299e83620471",
        "timestamp":1594131120994
    },
    {
        "price":9260.5,
        "quote_volume":63.45155692,
        "base_volume":0.00685185,
        "type":"sell",
        "tradeID":"2c9f9f67731f65cd0173299e8231046d",
        "timestamp":1594131120688
    },
    {
        "price":9260.944,
        "quote_volume":1135.3917344,
        "base_volume":0.1226,
        "type":"sell",
        "tradeID":"2c9f9f677323f5770173299e80f25901",
        "timestamp":1594131120368
    },
    {
        "price":9260.3,
        "quote_volume":38.41311344,
        "base_volume":0.00414815,
        "type":"buy",
        "tradeID":"2c9f9f67731f65cd0173299d79e203ac",
        "timestamp":1594131053026
    },
    {
        "price":9260.3,
        "quote_volume":265.40399472,
        "base_volume":0.02866041,
        "type":"sell",
        "tradeID":"2c9f9f67731f65cd0173299c8e20034d",
        "timestamp":1594130992672
    },
    {
        "price":9260.3,
        "quote_volume":38.41311344,
        "base_volume":0.00414815,
        "type":"buy",
        "tradeID":"2c9f9f67731f65cd0173299c8ceb0348",
        "timestamp":1594130992363
    },
    {
        "price":9260.228,
        "quote_volume":4372.6796616,
        "base_volume":0.4722,
        "type":"buy",
        "tradeID":"2c9f9f677323f5770173299c8c4a4c88",
        "timestamp":1594130992201
    },
    {
        "price":9260.3,
        "quote_volume":463.015,
        "base_volume":0.05,
        "type":"buy",
        "tradeID":"2c9f9f67731f65cd0173299c343a02e4",
        "timestamp":1594130969658
    },
    {
        "price":9261.56,
        "quote_volume":2568.230588,
        "base_volume":0.2773,
        "type":"buy",
        "tradeID":"2c9f9f677323f5770173299c32114c09",
        "timestamp":1594130969100
    },
    {
        "price":9260.18,
        "quote_volume":212.39435913,
        "base_volume":0.02293631,
        "type":"sell",
        "tradeID":"2c9f9f67731f65cd0173299b8fbe0275",
        "timestamp":1594130927550
    },
    {
        "price":9262.045,
        "quote_volume":4203.116021,
        "base_volume":0.4538,
        "type":"sell",
        "tradeID":"2c9f9f677323f5770173299b8f194692",
        "timestamp":1594130927384
    },
    {
        "price":9260.5,
        "quote_volume":186.33579898,
        "base_volume":0.02012157,
        "type":"sell",
        "tradeID":"2c9f9f67731f65cd0173299ae3ae01e1",
        "timestamp":1594130883502
    },
    {
        "price":9261.21,
        "quote_volume":6.95396475,
        "base_volume":0.00075087,
        "type":"sell",
        "tradeID":"2c9f9f67731f65cd0173299ae08301dd",
        "timestamp":1594130882691
    },
    {
        "price":9264.67,
        "quote_volume":232.67051356,
        "base_volume":0.02511374,
        "type":"buy",
        "tradeID":"2c9f9f67731f65cd0173299a1c400124",
        "timestamp":1594130832447
    },
    {
        "price":9262.52,
        "quote_volume":693.63548097,
        "base_volume":0.07488626,
        "type":"buy",
        "tradeID":"2c9f9f67731f65cd0173299a0c80010c",
        "timestamp":1594130828416
    },
    {
        "price":9261.472,
        "quote_volume":2203.3041888,
        "base_volume":0.2379,
        "type":"sell",
        "tradeID":"2c9f9f677323f5770173299a0c2c3fb3",
        "timestamp":1594130828326
    },
    {
        "price":9261.25,
        "quote_volume":116.10829125,
        "base_volume":0.012537,
        "type":"buy",
        "tradeID":"2c9f9f67731f65cd0173299993b800bc",
        "timestamp":1594130797496
    },
    {
        "price":9261.25,
        "quote_volume":143.549375,
        "base_volume":0.0155,
        "type":"buy",
        "tradeID":"2c9f9f67731f65cd0173299917160074",
        "timestamp":1594130765590
    },
    {
        "price":9261.21,
        "quote_volume":853.87550474,
        "base_volume":0.09219913,
        "type":"buy",
        "tradeID":"2c9f9f67731f65cd01732998e5c90030",
        "timestamp":1594130752969
    },
    {
        "price":9261.21,
        "quote_volume":6.99147265,
        "base_volume":0.00075492,
        "type":"sell",
        "tradeID":"2c9f9f67731f65cd01732998e3de0029",
        "timestamp":1594130752478
    },
    {
        "price":9261.23,
        "quote_volume":1395.667361,
        "base_volume":0.1507,
        "type":"sell",
        "tradeID":"2c9f9f677323f57701732998e38934ee",
        "timestamp":1594130752391
    }
]
```