This API is used for get CATT total and circulating supply
***


Request description: Acquire CATT total and circulating supply (CATT)

Request type: GET

Signature required: No

Request Url: https://www.catex.io/api/token/supply

Parameter: None

Example: 
```
# Request
GET https://www.catex.io/api/token/supply

# Response
{
	"code": 0,
	"data": {
		"totalSupply": "1975516624",
		"circulatingSupply": 818597630.24358695
	},
	"message": null
}

code "0" means the request is success