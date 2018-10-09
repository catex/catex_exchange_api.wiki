Request description: Acquire trading volume for all based currencies

Request type: GET

Signature required: No

Request Url: https://www.catex.io/api/volume

Example: 
```
# Request
GET https://www.catex.io/api/volume

# Response
{
    "code": 0, 
    "data": [
        {
            "volume24HoursByBaseCurrency": 108.49281501, 
            "volume24HoursByUSD": 717451.79, 
            "baseCurrency": "BTC"
        }, 
        {
            "volume24HoursByBaseCurrency": 2683.90346005, 
            "volume24HoursByUSD": 608987.9, 
            "baseCurrency": "ETH"
        }, 
        {
            "volume24HoursByBaseCurrency": 1504375.12362928, 
            "volume24HoursByUSD": 1495331.15, 
            "baseCurrency": "USDT"
        }, 
        {
            "volume24HoursByBaseCurrency": 29756.53766067, 
            "volume24HoursByUSD": 166.71, 
            "baseCurrency": "DOGE"
        }
    ], 
    "message": null
}