This API is used for Catex integration api for coinmarketcap 
***
## 1. Market Summary API

Request description: Acquire all trading pairs volume and price by list

Request type: GET

Signature required: No

Parameter: No

Request Url: https://www.catex.io/api/cmc/summary

Response type: JSON Array

Response Description:

| Field  | Description |
| ------------- | ------------- |
| tradingPairs  | The trading pair, such as BTC_USDT |
| LastPrice  | The current price of the pair |
| highestPrice24h  | The highest price in 24 hours |
| lowestPrice24h  | The lowest price in 24 hours |
| highestBid  | The current highest bid price |
| lowestAsk  | The current lowest bid price |
| priceChangePercent24h  | The price 24 hours change, for example, if this field value is 3.2, it means the change is 3.2% |
| quoteVolume24h  | Let's say if the pair is BTC_USDT, this filed means BTC volume |
| baseVolume24h  | Let's say if the pair is BTC_USDT, this filed means USDT volume|



Example: 
```
# Request
GET https://www.catex.io/api/cmc/summary

# Response
[
    {
        "highestBid":9243.62,
        "highestPrice24h":9371.17,
        "LastPrice":9245.07,
        "lowestAsk":9245.8,
        "priceChangePercent24h":0.55,
        "lowestPrice24h":9183.53,
        "tradingPairs":"BTC_USDT",
        "quoteVolume24h":477.52566645,
        "baseVolume24h":4430372.58728608
    },
    {
        "highestBid":236.34,
        "highestPrice24h":243.21,
        "LastPrice":236.43,
        "lowestAsk":236.43,
        "priceChangePercent24h":1.28,
        "lowestPrice24h":233,
        "tradingPairs":"ETH_USDT",
        "quoteVolume24h":6116.31383643,
        "baseVolume24h":1455552.94622819
    }
]
```

## 2. Assets API

Request description: Acquire all assets info which include asset max withdrawal, min withdrawal, and taker and maker fee

Request type: GET

Signature required: No

Parameter: No

Request Url: https://www.catex.io/api/cmc/assets

Response type: JSON Array

Response Description:

| Field  | Description |
| ------------- | ------------- |
| name  | The asset name |
| unified_cryptoasset_id  | The coinmarketcap cryptoasset_id |
| can_withdraw  | The asset can withdraw or not |
| can_deposit  | The asset can deposit or not |
| maker_fee  | The asset maker fee |
| taker_fee  | The asset taker fee |
| min_withdraw  | The asset min withdraw limitation |
| max_withdraw  | The asset max withdraw limitation |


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

Request description: Acquire all markets last price and volume info

Request type: GET

Signature required: No

Parameter: No

Request Url: https://www.catex.io/api/cmc/ticker

Response type: JSON Array

Response Description:

| Field  | Description |
| ------------- | ------------- |
| base_id  | The coinmarketcap cryptoasset_id |
| quote_id  | The quote pair Unified Cryptoasset ID. |
| last_price  | The asset can deposit or not |
| base_volume  | The asset maker fee |
| quote_volume  | The asset taker fee |
| isFrozen  | The asset min withdraw limitation |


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