Welcome to the API-doc-sample wiki!

# Sample Stripe API Documentation

## Introduction
- What is Stripe
- What is the API all about
- What the API can be used for. For example, Financial Management for online stores

## How to connect to the API
To connect to the API and gain full access to the API, you need to register for a [Stripe](https://stripe.com/gb) and use the base URL.

```
https://api.stripe.com
```
## How to Authenticate to the API
- Show them how to set up and obtain the API key
- Show a list of types of authentication your API support. For example, the Bearer token
- Show a sample of how it may look like. For example, `"Authorization: Bearer sk_test_51NBZ1bAv2pYQHB1OG1DZirqX9GAFBptUr1N77DRmo2RSByzBSIDJp9jmsJHDWgNIb3giLuxwfU1FH6rTfwpmbDBZ00bs0bKNvZ"`

## Request and Reponses of the API
- What are the requests that can be used
- What responses are expected

## Functionality
- What can they do with the API? For example, As a developer, you use the API to check balance and transactions, get refunds, create an account, etc;

## Balance
You can use the balance request to find out what the amount available on a credit card

`GET` operation is possible only for this request!
Endpoint for this operation: 

``` {{baseUrl}}/v1/balance
```
#### Responses
The response will return the standard code.
Response Code `200: Ok`

```
{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ]
}
```
### Parameters

`parameter1`: show them when to use it and the type. For example
- type: optional/mandotary
- predefined value





