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
| tradingPairs  | Identifier of a ticker with delimiter to separate base/quote, eg. BTC_USDT (Price of BTC is quoted in USDT) |
| LastPrice  | Last transacted price of base currency based on given quote currency |
| highestPrice24h  | Highest price of base currency based on given quote currency in the last 24-hrs |
| lowestPrice24h  | Lowest price of base currency based on given quote currency in the last 24-hrs |
| highestBid  | Highest bid price of base currency based on given quote currency |
| lowestAsk  | Lowest Ask price of base currency based on given quote currency |
| priceChangePercent24h  | 24-hr % price change of market pair, for example, if this field value is 3.2, it means the change is 3.2% |
| quoteVolume24h  | 24-hr volume of market pair denoted in QUOTE currency, Let's say if the pair is BTC_USDT, this filed means USDT volume |
| baseVolume24h  | 24-hr volume of market pair denoted in BASE currency, Let's say if the pair is BTC_USDT, this filed means BTC volume|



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
        "quoteVolume24h":4430372.58728608,
        "baseVolume24h":477.52566645
    },
    {
        "highestBid":236.34,
        "highestPrice24h":243.21,
        "LastPrice":236.43,
        "lowestAsk":236.43,
        "priceChangePercent24h":1.28,
        "lowestPrice24h":233,
        "tradingPairs":"ETH_USDT",
        "quoteVolume24h":1455552.94622819,
        "baseVolume24h":6116.31383643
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

Request description: Acquire all markets last price and volume info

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