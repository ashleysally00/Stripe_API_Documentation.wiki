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
 * List all charges on a credit card
 * List all events that happen in an account

## Balance

You can use the balance request to find out what balance is available on a credit card.

Endpoints for this operation:

``GET/v1/balance``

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

You can use the create a customer request to keep track of all the charges belonging to the same customer. 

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

## Charges

You can use the charges request to list all charges on a credit card.

Endpoints for this operation:

``GET/v1/charges``

Response:

```
{
    "object": "list",
    "data": [
        {
            "id": "ch_3MYHK3BV6003Txg416J8Dycp",
            "object": "charge",
            "amount": 100,
            "amount_captured": 0,
            "amount_refunded": 0,
            "application": null,
            "application_fee": null,
            "application_fee_amount": null,
            "balance_transaction": null,
            "billing_details": {
                "address": {
                    "city": null,
                    "country": null,
                    "line1": null,
                    "line2": null,
                    "postal_code": null,
                    "state": null
                },
                "email": null,
                "name": null,
                "phone": null
            },
            "calculated_statement_descriptor": null,
            "captured": false,
            "created": 1675638515,
            "currency": "usd",
            "customer": null,
            "description": "My First Test Charge (created for API docs)",
            "destination": null,
            "dispute": null,
            "disputed": false,
            "failure_balance_transaction": null,
            "failure_code": null,
            "failure_message": null,
            "fraud_details": {},
            "invoice": null,
            "livemode": false,
            "metadata": {},
            "on_behalf_of": null,
            "order": null,
            "outcome": null,
            "paid": true,
            "payment_intent": null,
            "payment_method": "card_1MYHK3BV6003Txg4VFv6n5t7",
            "payment_method_details": {
                "card": {
                    "brand": "visa",
                    "checks": {
                        "address_line1_check": null,
                        "address_postal_code_check": null,
                        "cvc_check": "pass"
                    },
                    "country": "US",
                    "exp_month": 8,
                    "exp_year": 2024,
                    "fingerprint": "TNVOCT2JeHX8iGGQ",
                    "funding": "credit",
                    "installments": null,
                    "last4": "4242",
                    "mandate": null,
                    "network": "visa",
                    "three_d_secure": null,
                    "wallet": null
                },
                "type": "card"
            },
            "receipt_email": null,
            "receipt_number": null,
            "receipt_url": "https://pay.stripe.com/receipts/payment/CAcaFwoVYWNjdF8xTVk5NWRCVjYwMDNUeGc0KO3iu58GMgYNeffW0PY6LBbLwpXE8jZhFivMli6CvfUQ2kTdWWc_ifNi_0yRXxhPb8MRtWOLrFoPLSvm",
            "refunded": false,
            "review": null,
            "shipping": null,
            "source": {
                "id": "card_1MYHK3BV6003Txg4VFv6n5t7",
                "object": "card",
                "address_city": null,
                "address_country": null,
                "address_line1": null,
                "address_line1_check": null,
                "address_line2": null,
                "address_state": null,
                "address_zip": null,
                "address_zip_check": null,
                "brand": "Visa",
                "country": "US",
                "customer": null,
                "cvc_check": "pass",
                "dynamic_last4": null,
                "exp_month": 8,
                "exp_year": 2024,
                "fingerprint": "TNVOCT2JeHX8iGGQ",
                "funding": "credit",
                "last4": "4242",
                "metadata": {},
                "name": null,
                "tokenization_method": null
            },
            "source_transfer": null,
            "statement_descriptor": null,
            "statement_descriptor_suffix": null,
            "status": "succeeded",
            "transfer_data": null,
            "transfer_group": null
        }
    ],
    "has_more": false,
    "url": "/v1/charges"
}
```
## Events

You can use the events request to list all the events that happen in an account. An event is anything that occurs in the account, such as a charge or a failed invoice. 

Endpoints for this operation:

``GET/v1/events``
```
{
    "object": "list",
    "data": [
        {
            "id": "evt_1McKCGBV6003Txg4jQ5vEFkg",
            "object": "event",
            "api_version": "2022-11-15",
            "created": 1676602876,
            "data": {
                "object": {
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
            },
            "livemode": false,
            "pending_webhooks": 0,
            "request": {
                "id": "req_21ARxwnfM581nK",
                "idempotency_key": "4d43f1ac-9826-4cc1-86f6-d07108bde084"
            },
            "type": "customer.created"
        }
    ],
    "has_more": false,
    "url": "/v1/events"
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



