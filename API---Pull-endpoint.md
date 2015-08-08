The pull endpoint allows us to define custom reports on the client side.

## What is it good for?

 * Create complex reports without any changes to the API server.
 * Avoid sending unnecessary data over the network by asking for exactly the data you need.
 * Avoid the overhead of multiple requests to the API server.
 * Front-end developers can make progress without depending on back-end developers.
   
## How does it work?

 * Send a `POST` request 
 * To an existing API URL.
 * The body of the request is a JSON object that describes the report you are asking for.

## Examples


#### Simple - Get specific properties

We would like to get the `name` and `email` properties of all users in our database.      

 * we will send a `POST` request to `is/user/pull`.
 * The request body will be the JSON array `["name", "email"]`

You can test it on your dev VM, using the XN command-line tool. For example:

```
✗ xn  --dev db01  post  is/user/pull  '["name", "email"]'
[ { name: 'Authenticator',
    email: 'auth.db01@xnlogic.com' },
  { name: 'App Admin',
    email: 'admin.db01@xnlogic.com' } ]
```


This example is not too impressive - Our report is so simple, and we could get the same data with `GET is/user/properties/name,email`.       

Let's take a look at a slightly more interesting example.


#### Follow relations

This time, in addition to the email and name, we would like to get the auth tokens of every user in our system.

Just like before, we send a `POST` request to `is/user`.      
We use the (one-to-many) `tokens` relation between users and tokens, and send the following request body:

```
["name", "email", {"tokens" : ["token_value", "created_at"]}]
```


The `{"tokens" : ["token_value", "created_at"]}` part tells the server that:
 * Each user (in the response) should have a `tokens` key.
 * The `tokens` key will contains an array of tokens.       
 * Each token is a JSON object with two keys, `token_value` and `created_at`.

Ex:

```
✗ xn  --dev db01  post  is/user/pull  '["name", "email", {"tokens" : ["token_value", "created_at"]}]'

[ 
  { 
    "name":   "Authenticator",
    "email":  "auth.db01@xnlogic.com",
    "tokens": [ 
      { "token_value": '-qy4gr2uB6Q1oyzs1azS',  "created_at": "2015-08-04T21:28:12Z" } 
    ] 
  },
  { 
    "name":   "App Admin",
    "email":  "admin.db01@xnlogic.com",
    "tokens": [ 
      { "token_value": "Y2ZTEaIMSzP1z7e7ymEi",  "created_at": "2015-08-04T21:41:58Z" },
      { "token_value": "qD42MFhj14342q2GXVJk",  "created_at": "2015-08-04T21:34:55Z" },
      { "token_value": "3xgP01M7Copihypw-Qxx4",  "created_at": "2015-08-04T21:28:12Z" } 
    ] 
  } 
]
```
