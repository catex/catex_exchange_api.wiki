Request description: Acquire trading volume for specific based currency

Request type: GET

Signature required: No

Request Url: https://www.catex.io/api/volume?baseCurrency=BTC

Example: 
```
# Request
GET https://www.catex.io/api/volume?baseCurrency=BTC

# Response
{
    "code": 0, 
    "data": [
        {
            "volume24HoursByBaseCurrency": 108.36322481, 
            "volume24HoursByUSD": 716594.82, 
            "baseCurrency": "BTC"
        }
    ], 
    "message": null
}
