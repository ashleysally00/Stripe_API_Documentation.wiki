This part of Ashley's technical writing portfolio. Ashley is not affiliated with Stripe. 

# Sample Stripe API Documentation

## Introduction

Stripe is an online payment processing and commerce solution for internet businesses. The Stripe API is designed for developers who want to integrate Stripe into their online stores or applications. Stripe is a REST or RESTful API. It uses a single object to track each step of a payment to see what happens next. 

## How to Connect to the Stripe API

To connect to the Stripe API, you need to connect to https://api.stripe.com base URL. You also need to register for an account at https://stripe.com/.

## How to Authenticate to the Stripe API

1. Log into your Stripe account.
2. Go to the dashboard. 
3. Type *API keys* into the search box.
4. Click on *Developers > API keys*. 
5. Press the button to reveal your secret key. 
6. Click on the text to copy the key. 

Your personal key authenticates you to Stripe so you can use the API. The Node.JS library will then automatically send this key in each request you make.

## Requests 

The Stripe API lets you send form-encoded request bodies. The Stripe API sends POST requests from the web form element using key-value pairs. 



## Functionality 

What can one do using the Stripe API?

As a developer using the Stripe API, you can:

 * Check the balance on a credit card
 * Keep track of your customers' charges

## Balance

You can use the balance request to find out what balance is available on a credit card.

Endpoints for this operation:

``GET /v1/balance``

Response: 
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
```
```
const stripe = require('stripe')('sk_test_51MY95dBV6003Txg4A5liOQBp9s4zGhcnTun0FzlTmjXAsoBbqb3Iq3jrVS0ZZNZmKtoZlJwTeV0IrP404GzLnyEG005QDXgJ8G');

const balance = await stripe.balance.retrieve();
```
## Customers

Create a customer allows you to keep track of charges belonging to the same customer. 

Endpoints for this operation:

``POST/v1/customers``

Response:
```
{
    "id": "cus_NN4KHkUGthPHUS",
    "object": "customer",
    "address": null,
    "balance": 0,
    "created": 1676602876,
    "currency": null,
    "default_source": null,
    "delinquent": false,
    "description": null,
    "discount": null,
    "email": null,
    "invoice_prefix": "D731A4A8",
    "invoice_settings": {
        "custom_fields": null,
        "default_payment_method": null,
        "footer": null,
        "rendering_options": null
    },
    "livemode": false,
    "metadata": {},
    "name": null,
    "next_invoice_sequence": 1,
    "phone": null,
    "preferred_locales": [],
    "shipping": null,
    "tax_exempt": "none",
    "test_clock": null
}
```
## Responses

The Stripe API returns JSON-encoded responses. Responses will return standard codes.


| HTTP Status Code Summary | |
 --- | ---
| 200 - OK | Everything worked as expected. |
| 400 - Bad Request | The request was unacceptable, often due to missing a required parameter |
| 401 - Unauthorized | No valid API key provided |

## Link to SwaggerUI

[https://app.swaggerhub.com/apis/ASHLEYSALLY00_1/Ashley/1.0.0](https://app.swaggerhub.com/apis/ASHLEYSALLY00_1/Ashley/1.0.0)



