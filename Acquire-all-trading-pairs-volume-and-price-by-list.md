_This API is used for get price and volume for all trading pairs. for example, if we want to get all pairs' price and 24 hours volume. We could use this API _
***

Request description: Acquire all trading pairs volume and price by list

Request type: GET

Signature required: No

Parameter: 

| Name  | Value (Example) | Mandatory | Descriptioin |
| ------------- | ------------- |------------- |------------- |
| baseCurrency  | BTC | No  | if this parameter is not existing, will return all trading paris' price and volume info|
| page  | 1 | No  | default is 1 |
| pageSize  | 20 | No  | default value is 10, max is 50 |

Request Url: https://www.catex.io/api/token/list?baseCurrency=BTC&page=1&pageSize=10

Response type: Json Array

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
GET https://www.catex.io/api/token/list?baseCurrency=BTC&page=1&pageSize=10

# Response
{
    "code": 0, 
    "data": [
        {
            "volume24HoursByBaseCurrency": 0, 
            "volume24HoursByUSD": 0, 
            "priceByUSD": 3.3, 
            "priceByBaseCurrency": 0.0005, 
            "currency": "CRPT", 
            "volume24HoursByCurrency": 0, 
            "baseCurrency": "BTC", 
            "pair": "CRPT/BTC", 
            "percentageInTotalVolume": 0
        }, 
        {
            "volume24HoursByBaseCurrency": 4.57392413, 
            "volume24HoursByUSD": 30266.38, 
            "priceByUSD": 57.53, 
            "priceByBaseCurrency": 0.0086941, 
            "currency": "LTC", 
            "volume24HoursByCurrency": 507.70469566, 
            "baseCurrency": "BTC", 
            "pair": "LTC/BTC", 
            "percentageInTotalVolume": 1.07
        }, 
        {
            "volume24HoursByBaseCurrency": 6.56088218, 
            "volume24HoursByUSD": 43414.4, 
            "priceByUSD": 3.8, 
            "priceByBaseCurrency": 0.000575, 
            "currency": "QTUM", 
            "volume24HoursByCurrency": 11309.0221389, 
            "baseCurrency": "BTC", 
            "pair": "QTUM/BTC", 
            "percentageInTotalVolume": 1.54
        }, 
        {
            "volume24HoursByBaseCurrency": 0.33343357, 
            "volume24HoursByUSD": 2206.38, 
            "priceByUSD": 516.53, 
            "priceByBaseCurrency": 0.0780601, 
            "currency": "BCH", 
            "volume24HoursByCurrency": 4.22241217, 
            "baseCurrency": "BTC", 
            "pair": "BCH/BTC", 
            "percentageInTotalVolume": 0.07
        }, 
        {
            "volume24HoursByBaseCurrency": 0.00000683, 
            "volume24HoursByUSD": 0.04, 
            "priceByUSD": 0, 
            "priceByBaseCurrency": 1.8e-7, 
            "currency": "UBEX", 
            "volume24HoursByCurrency": 60.01548431, 
            "baseCurrency": "BTC", 
            "pair": "UBEX/BTC", 
            "percentageInTotalVolume": 0
        }, 
        {
            "volume24HoursByBaseCurrency": 0.15866479, 
            "volume24HoursByUSD": 1049.91, 
            "priceByUSD": 0.01, 
            "priceByBaseCurrency": 0.0000025, 
            "currency": "IOST", 
            "volume24HoursByCurrency": 66615.08008325, 
            "baseCurrency": "BTC", 
            "pair": "IOST/BTC", 
            "percentageInTotalVolume": 0.03
        }, 
        {
            "volume24HoursByBaseCurrency": 0, 
            "volume24HoursByUSD": 0, 
            "priceByUSD": 0, 
            "priceByBaseCurrency": 0, 
            "currency": "ZCN", 
            "volume24HoursByCurrency": 0, 
            "baseCurrency": "BTC", 
            "pair": "ZCN/BTC", 
            "percentageInTotalVolume": 0
        }, 
        {
            "volume24HoursByBaseCurrency": 0, 
            "volume24HoursByUSD": 0, 
            "priceByUSD": 0, 
            "priceByBaseCurrency": 0, 
            "currency": "CEEK", 
            "volume24HoursByCurrency": 0, 
            "baseCurrency": "BTC", 
            "pair": "CEEK/BTC", 
            "percentageInTotalVolume": 0
        }, 
        {
            "volume24HoursByBaseCurrency": 13.55620622, 
            "volume24HoursByUSD": 89703.59, 
            "priceByUSD": 10.71, 
            "priceByBaseCurrency": 0.00162, 
            "currency": "ETC", 
            "volume24HoursByCurrency": 8286.82072366, 
            "baseCurrency": "BTC", 
            "pair": "ETC/BTC", 
            "percentageInTotalVolume": 3.18
        }, 
        {
            "volume24HoursByBaseCurrency": 0.16495666, 
            "volume24HoursByUSD": 1091.54, 
            "priceByUSD": 0, 
            "priceByBaseCurrency": 1e-7, 
            "currency": "JADE", 
            "volume24HoursByCurrency": 1682298.11413789, 
            "baseCurrency": "BTC", 
            "pair": "JADE/BTC", 
            "percentageInTotalVolume": 0.03
        }
    ], 
    "message": null
}