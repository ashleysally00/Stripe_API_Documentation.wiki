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

## What Types of Authentication?

The Stripe API accepts several different types of authentication. If you want to use "bearer token", start typing "bearer token" into the authentication box. 

Create a new variable called secret_key. Paste your secret key that you copied in and use it as the value for the new variable secret_key. For authorization, choose "Bearer Token." As the token, type: {{secret_key}}.

## Requests and Responses of the Stripe API

The Stripe API lets you send form-encoded request bodies. The Stripe API sends POST requests from the web form element using key-value pairs. It returns JSON-encoded responses.

To create a new product, you can start by making a single API request in the Command Line:

stripe products create \
--name="My First Product" \
--description="Created with the Stripe CLI"

You should see this response:

{
  "id": "prod_LTenIrmp8Q67sa",
  "object": "product",

## Functionality 

### What Can You Do with the Stripe API?

You can use the Stripe API to create and check transactions. If you have an online store and a customer tries to make a purchase using a credit card, you can use the Stripe API to check the credit card to see if it will cover the price of the purchase. If not, the Stripe API will reject the charge before the purchase is completed.



