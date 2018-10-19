_This API is used for get price and volume for specific trading pair. for example, if we want to get LTC/BTC price and 24 hour volume. We could use this API (all trading pairs could be get by this api :)_
***

Request description: Acquire specific trading pair volume and price

Request type: GET

Signature required: No

Parameter: 

| Name  | Value (Example) | Mandatory |
| ------------- | ------------- |------------- |
| pair  | LTC/BTC | Yes  |

Request Url: https://www.catex.io/api/token?pair=ETH/BTC

Response type: JSON Object

Response Description:

| Field  | Description |
| ------------- | ------------- |
| volume24HoursByBaseCurrency  | 24 hour volume in form of base currency |
| volume24HoursByUSD  | 24 hour volume in form of USD |
| priceByUSD  | current price in form of USD |
| priceByBaseCurrency  | current price in form of base currency |
| currency  | current currency |
| baseCurrency  | base currency |
| pair  | current pair |
| percentageInTotalVolume  | the percentage of this pair 24 hours volume versus total volume  |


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