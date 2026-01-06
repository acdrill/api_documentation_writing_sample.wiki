This is the technical writing portfolio of Angel Chan


# Samples Stripe API Documentation
## Introduction
 -> What is Stripel What's this API all about; Use this API for ... Finance Management of Online Stores (e.g.,)
## How to connect to the Stripe API
--- To connect to the Stripe API, you need touse the https://api.stripe.com base URL.
You also need to register for an account on stripe.com, to be able to get full access...

## How to Authenticate to the Stripe API
go there... do that... obtain the PAI Key.
Stripe API supports the following types of authentication 
 - bearer token...
give an example how it may look like:
"Authorization: Bearer: sk_test_...........-"

## Request and Responses of the Stripe API
What are the requests you can use...
What can you expect as a response...

## Functionality
What you can using the Stripe API

As a developer using thge Stripe API you can:
 - Check Balance on a credit card
 - Balance Transactions
 - etc

### Balance
You can use the balance request to find out what the amount on a credit card...

`GET `operation is possible only for this request!
End- point for this operation : 

`{{baseUrl}}/v1/balance`

#### Responses
Responses return standard codes.

Response Code `200: OK`

`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "sgd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "sgd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"refund_and_dispute_prefunding": {`
        `"available": [`
            `{`
                `"amount": 0,`
                `"currency": "sgd"`
            `}`
        `],`
        `"pending": [`
            `{`
                `"amount": 0,`
                `"currency": "sgd"`
            `}`
        `]`
    `}`
`}`

#### Parameters:

`parameter1` - This is when you should use it; type; optional/required; do we have prefixed values; enter an example




