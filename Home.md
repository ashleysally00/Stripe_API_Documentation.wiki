This part of Ashley's technical writing portfolio. Ashley is not affiliated with Stripe. 

# Sample Stripe API Documentation

## Introduction

Stripe is an online payment processing and commerce solution for internet businesses. The Stripe API is designed for developers who want to integrate Stripe into their online stores or applications. Stripe is a REST or RESTful API. It uses a single object to track each step of a payment to see what happens next. 

## How to Connect to the Stripe API

To connect to the Stripe API, you need to connect to https://api.stripe.com base URL. You also need to register for an account at https://stripe.com/.

# How to Authenticate to the Stripe API

Log into your Stripe account to get your API key. Go to the top dashboard. In the search box, type in *API keys*. You will see the search result for *Developers > API keys*. Click on it. You will end up in your Stripe profile where you can find your secret key. When you are ready to use it, press the button to reveal your secret key. Then click on the text to copy the key. 

The Stripe API accepts several type of authentication. If you want to use "bearer token", start typing "bearer token" into the authentication box. Then choose it from the dropdown list. To use *bearer token* choose it from the list. Select it and then move down to the token itself. Choose the functions secret key. 

Create a new variable called secret_key.Paste your secret key that you copied in and use it as the value for the new variable secret_key. For authorization, choose "Bearer Token." As the token, type: {{secret_key}}.

## Requests and Responses of the Stripe API

what are the requests you can send and what responses you can expect?

## Functionality 

what you can do with this particular API

You can use the Stripe API to create and check transactions. You may have an online store where a customer can make charge using a credit card. You can use the Stripe API to check the balance on the credit card to make sure the card has a high enough for to successfully complete the purchase. If there is not enough money on the card, the Stripe API will  reject the charge before the purchase completes.



