_This API is used for get all based currency of Catex, Currently There are four based currencies. They are **BTC, ETH, USDT, DOGE**.  All of other currency are based on these currency, for example  LTC/**BTC**,    LTC/**ETH**,    LTC/**USDT**_
***


Request description: Acquire all based currency data (BTC, ETH, USDT, DOGE)

Request type: GET

Signature required: No

Request Url: https://www.catex.io/api/token/baseCurrency

Parameter: None

Example: 
```
# Request
GET https://www.catex.io/api/token/baseCurrency

# Response
{
    "code": 0, 
    "data": [
        "BTC", 
        "ETH", 
        "USDT", 
        "DOGE"
    ], 
    "message": null
} 
