Request description: Acquire specific trading pair volume and price

Request type: GET

Signature required: No

Request Url: https://www.catex.io/api/token?pair=ETH/BTC

Example: 
```
# Request
GET https://www.catex.io/api/token?pair=ETH/BTC

# Response
{
    "code": 0, 
    "data": {
        "volume24HoursByBaseCurrency": 39.8050647, 
        "volume24HoursByUSD": 263396.49, 
        "priceByUSD": 225.24, 
        "priceByBaseCurrency": 0.03404, 
        "currency": "ETH", 
        "volume24HoursByCurrency": 1156.67674539, 
        "baseCurrency": "BTC", 
        "pair": "ETH/BTC", 
        "percentageInTotalVolume": 9.34
    }, 
    "message": null
}