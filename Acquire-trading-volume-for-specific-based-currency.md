_This API is used for get 24 hours total volume for a specific based currency. for example, if we want to get 24 hours total volume for BTC, We could use this API_
***

Request description: Acquire trading volume for specific based currency

Request type: GET

Signature required: No

Request Url: https://www.catex.io/api/volume?baseCurrency=BTC

Parameter: 

| Name  | Value (Example)  | Mandatory |
| ------------- | ------------- |------------- |
| baseCurrency  | BTC or ETH or USDT or DOGE | Yes  |

Response type: JSON Object

Response Description:

| Field  | Description |
| ------------- | ------------- |
| volume24HoursByBaseCurrency  | 24 hour volume in form of base currency |
| volume24HoursByUSD  | 24 hour volume in form of USD |
| baseCurrency  | The total volume for this based currency |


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
