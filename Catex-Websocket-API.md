_This page show the Websocket api currently are supported by Catex, which include: Orders, Trades and KLines  (All the Websocket API can be get by this url :https://github.com/catex/catex_exchange_api/wiki/Catex-Websocket-API)_
***


Request description: Acquire all currencies for specific based currency

Request type: GET

Signature required: No

Parameter: 

| Name  | Value (Example)  | Mandatory |
| ------------- | ------------- |------------- |
| baseCurrency  | BTC or ETH or USDT or DOGE | Yes  |


Request Url: https://www.catex.io/api/token/currency?baseCurrency=BTC

Example: 
```
# Request
GET https://www.catex.io/api/token/baseCurrency?baseCurrency=BTC

# Response
{
    "code": 0, 
    "data": [
        {
            "currency": "CRPT", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "LTC", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "QTUM", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "BCH", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "UBEX", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "IOST", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "ZCN", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "CEEK", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "ETC", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "JADE", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "MAN", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "SNTR", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "DASH", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "CATT", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "BTM", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "ZIL", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "ETH", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "DOGE", 
            "baseCurrency": "BTC"
        }, 
        {
            "currency": "OMG", 
            "baseCurrency": "BTC"
        }
    ], 
    "message": null
}
