_This page show the Websocket api currently are supported by Catex, which include: Orders, Trades and KLines  (All the Websocket API can be get by this url :https://github.com/catex/catex_exchange_api/wiki/Catex-Websocket-API)_
***

Websocket URL: **wss://www.catex.io/stream**


## 1. Get orders (buy or sell) for a specific trading pair

Topic/Destination:  /topic/order/{type}/{pair} 

```
For example: for BTC/USDT pair, and get the buy orders, the topic should be: /topic/order/buy/BTC/USDT


Response type: JSON Object

# Response if there is new data generated
[
    {
        "coinCode":"BTC",
        "baseCoinCode":"USDT",
        "type":"BUY",
        "price":28380.39,
        "amount":0.04616,
        "total":1310.0388024
    },
    {
        "coinCode":"BTC",
        "baseCoinCode":"USDT",
        "type":"BUY",
        "price":28377.19,
        "amount":0.06993,
        "total":1984.4168967
    },
    {
        "coinCode":"BTC",
        "baseCoinCode":"USDT",
        "type":"BUY",
        "price":28372.8,
        "amount":0.00731,
        "total":207.405168
    },
    {
        "coinCode":"BTC",
        "baseCoinCode":"USDT",
        "type":"BUY",
        "price":28371.34,
        "amount":0.01094,
        "total":310.3824596
    },
    {
        "coinCode":"BTC",
        "baseCoinCode":"USDT",
        "type":"BUY",
        "price":28369.13,
        "amount":0.0054,
        "total":153.193302
    },
    {
        "coinCode":"BTC",
        "baseCoinCode":"USDT",
        "type":"BUY",
        "price":28368.94,
        "amount":0.00309,
        "total":87.6600246
    },
    {
        "coinCode":"BTC",
        "baseCoinCode":"USDT",
        "type":"BUY",
        "price":28368.56,
        "amount":0.03331,
        "total":944.9567336
    }
]
```

## 2. Get latest trades for a specific trading pair

Topic/Destination:  /topic/trading/{pair} 

```
For example: for BTC/USDT pair, the topic should be: /topic/trading/BTC/USDT

Response type: JSON Object

# Response if there is new data generated

{
    "price":28499.1,
    "amount":0.0384,
    "type":"BUY",
    "createTime":"2023-10-17 08:05:50"
}
```

## 3. Get 24 hours quote info for a specific trading pair

Topic/Destination:  /topic/quote/{pair} 

```
For example: for BTC/USDT pair, the topic should be: /topic/quote/BTC/USDT

Response type: JSON Object

# Response if there is new data generated

{
	"coinCode": "BTC",
	"coinName": "Bitcoin",
	"baseCoinCode": "USDT",
	"price": 28499.100000000000,
	"dailyHighest": 29992.730000000000,
	"dailyLowest": 27646.860000000000,
	"dailyVolume": 327.392110000000,
	"dailyVolumeBase": 9247052.71838810,
	"dailyChange": 0.0235,
	"priceDecimal": 2,
	"amountDecimal": 5
}
```

## 4. Get Kline data for a specific trading pair

Topic/Destination:  /topic/quote-history/{pair}/{period}

Note: the period can be only one of the following data: 5MINUTE/15MINUTE/30MINUTE/HOUR/4HOUR/DAY

```
For example: for BTC/USDT pair and 15 minutes Kline data, the topic should be: /topic/quote-history/BTC/USDT/15MINUTE

Response type: JSON Object

# Response if there is new data generated

{
	"coinCode": "BTC",
	"baseCoinCode": "USDT",
	"lowPrice": 28400.900000000000,
	"highPrice": 28499.100000000000,
	"openPrice": 28421.660000000000,
	"closePrice": 28499.100000000000,
	"volume": 1.959200000000,
	"volumeBase": 55754.53083530,
	"createTime": "2023-10-17 08:00:00"
}
```