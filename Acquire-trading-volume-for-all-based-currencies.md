_This API is used for get 24 hours total volume for all based currencies. for example, if we want to get 24 hour total volume for all currencies, We could use this API_
***

Request description: Acquire trading volume for all based currencies

Request type: GET

Signature required: No

Parameter: None

Request Url: https://www.catex.io/api/volume

Response type: JSON Array

Response Description:

| Field  | Description |
| ------------- | ------------- |
| volume24HoursByBaseCurrency  | 24 hour volume in form of base currency |
| volume24HoursByUSD  | 24 hour volume in form of USD |
| baseCurrency  | The total volume for this based currency |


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