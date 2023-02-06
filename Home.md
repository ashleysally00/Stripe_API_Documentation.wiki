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

Note: You will end up inside your Stripe profile. 
1. Press the button to reveal your secret key. 
2. Click on the text to copy the key. 

## Authentication?

The Stripe API uses these secret API keys for authentication. Your API key is private and should not be shared with anyone in places like Github or when using client-side code. You can use your API key by putting it into the initial setup of Stripe. You paste your copied API key into the box. The NodeJS library will automatically send your key in each request. 

## Requests and Responses of the Stripe API

The Stripe API lets you send form-encoded request bodies. The Stripe API sends POST requests from the web form element using key-value pairs. It returns JSON-encoded responses. Some responses you might get are 


To create a new product, you can start by making a single API request in the Command Line:

stripe products create \
--name="My First Product" \
--description="Created with the Stripe CLI"

You should see this response:

{
  "id": "prod_LTenIrmp8Q67sa",
  "object": "product",

## Functionality 

What can one do using the Stripe API?

As a developer using the Stripe API, you can:

 * Check the balance on a credit card
 * Settle disputes

## Balance

You can use the balance request to check the available amount on a customer's credit card to make sure it can cover the price of a charge before it goes through. 

## Responses

Responses will return standard codes.

Response Code 200: OK

Parameters: 

parameter1 - 



