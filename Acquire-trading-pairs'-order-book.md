This API is used for get the order book for all trading pairs. for example, if we want to get all pairs' order book or a specific trading pair's order book, We could use this API
***

Request description: Acquire all trading pairs or a specific trading pair's order book

Request type: GET

Signature required: No

Parameter: 

| Name  | Value (Example) | Mandatory | Descriptioin |
| ------------- | ------------- |------------- |------------- |
| market  | ETH/BTC | No  | The market you want to get order book. If this parameter is not existing, will return all trading paris' order books|
| limit  | 20 | No  | The order book level count, Default is 20, max is 100 |

Request Url: https://www.catex.io/api/order

Or Request Url with parameters: https://www.catex.io/api/order?market=ETH/BTC&limit=50

Response type: JSON Array

Example: 
```
# Request
GET https://www.catex.io/api/order

# Response
{
	"code": 0,
	"data": [{
		"market": "ETH/BTC",
		"timestamp": "2019-05-14 12:01:45",
		"asks": [
			["0.031085600", "1.2"],    //[price, amount(ETH)]
			["0.031075600", "3.560"],
			["0.031065600", "0.123445"],
			["0.031055600", "9.11"],
			["0.031045600", "2.45"]
		],
		"bids": [
			["0.030085600", "1.22"],    //[price, amount(ETH)]
			["0.030075600", "3.5678"],
			["0.030065600", "22.2222"],
			["0.030055600", "5.66"],
			["0.030045600", "9.1"]
		]
	}, {
		"market": "BTC/USDT",
		"timestamp": "2019-05-14 12:01:45",
		"asks": [
			["8795.01", "0.45"],    //[price, amount(BTC)]
			["8793.01", "0.533"],
			["8791.01", "0.514"],
			["8788.01", "0.1"],
			["8787.01", "1.55"]
		],
		"bids": [
			["8786.01", "0.55"],   //[price, amount(BTC)]
			["8782.01", "0.2547"],
			["8778.01", "0.3797"],
			["8777.01", "1.8537"],
			["8771.01", "1.8537"]
		]
	}]
}