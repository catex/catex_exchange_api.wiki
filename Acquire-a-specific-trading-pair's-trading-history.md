This API is used for get the trading history for a specific market. for example, if we want to get ETH/BTC trading history, We could use this API
***

Request description: Acquire a specific trading pair's trading history

Request type: GET

Signature required: No

Parameter: 

| Name  | Value (Example) | Mandatory | Descriptioin |
| ------------- | ------------- |------------- |------------- |
| market  | ETH/BTC | Yes  | The market you want to get trading history. |
| start  | 1558001101 | No  | Trading start timestamp, If set only trades created after the start time will be returned|
| end  |  1558001599 | No  | Trading end timestamp. If set only trades before the end time will be returned |
| limit  | 20 | No  | Limit the number of returned trades. Default to 20, max is 100 |
| orderby  | asc/desc | No  |  Default is desc order by time |

Request Url: https://www.catex.io/api/trading/history?market=ETH/BTC

Or Request Url with parameters: https://www.catex.io/api/trading/history?market=ETH/BTC&limit=100&orderby=asc

Response type: JSON Array

Example: 
```
# Request
GET https://www.catex.io/api/trading/history?market=ETH/BTC

# Response
{
    "code":0,
    "data":[
        {
            "id": "3fe25f54-0e30-4de9-ba63-abc2339b293b",
            "price":"0.03108560",
            "volume":"2.234",
            "market":"ETH/BTC",
            "time":"2019-05-16 10:00:05",
            "type":"BUY"
        },
        {
            "id": "3fe25f54-0e30-4de9-ba63-acc2311b26yc",
            "price":"0.03102360",
            "volume":"0.1234531",
            "market":"ETH/BTC",
            "time":"2019-05-16 10:01:05",
            "type":"SELL"
        }
    ]
}