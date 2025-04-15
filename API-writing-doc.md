Welcome to the API wiki!THis is technical writing portfolio.

## Introduction 
 ->what is this API, its use, for whome, expect from API.

## How to connect?
-> steps base url, login to account
## How to authenticate?
API key, authentication support types. examples

## what request and response user can expect

## functionality
what you ca do with this particular API

As developer, you can:......check balance
functionality description...

### Balance
YOu can use the balance requst to find out the what the amount available on a credit card.

perform GET operation
`Endpoint: {{baseUrl}}/v1/balance`

#### Response (explain what response will return)
Response code `200: OK`
`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "gbp",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "gbp",
            "source_types": {
                "card": 0
            }
        }
    ]
}`

#### Parameters

parameter 1