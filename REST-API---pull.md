The XN API allows us to easily define custom reports on the client side.

#### What is it good for?

Makes it easy to develop efficient front-end applications.     

One common use case are [dashboard applications](https://en.wikipedia.org/wiki/Dashboard_(business)). In this type of applications, a single page includes a summary of a (fairly large) part of your graph (i.e. your data).

Traditionally, front-end developers have the following options:

 1. Make multiple requests, each getting a different piece of the data.
 2. Ask the back-end developer to add a [custom report/document](DSL-intro#documents-and-reports).

Both options are not ideal - Option 1 will result in unnecessarily complicated front-end code and sub-optimal user experience (each request has an overhead). Option 2 requires us to deploy back-end code, which means that your front-end developers cannot work independently.

With its new pull API, XN provides front-end developers with a 3rd option:

 * Define a custom report on the client side.
 * The report is defined in a declarative fashion - Instead of introducing a new query language, the XN API lets you declare what the data (you expect to get from the server) looks like.
 * The server gets your declaration, constructs the custom data structure and sends it back to the client.

Notice that:
 * Front-end developers do not depend on back-end developers.
 * Front-end applications can get all of their required data with a single request (reduces request overhead).
 * Front-end applications can ask the server for exactly the data they need and avoid wasting bandwidth.


Let's see how it works


#### Basic example

Getting the name and email of all users in our system.

One way to do that is to send a `GET` request to `is/user/properties/name,email`.

Alternatively, you can use the pull API:
 * Send a `POST` request 
 * To `is/user/pull`
 * The body of the request is the following JSON array: `["name", "email"]`.

This doesn't seem too impressive, so let's take a look at a slightly more complicated example.

#### Accessing relations

This time, in addition to the email and name, we would like to get the auth tokens of every user in our system.

Just like before, we will send a `POST` request to `is/user`, but the request body will be

```
[
 "name", 
 "email", 
 {"tokens" : ["token_value", "created_at"]}
]
```

Here is an example of the server's response:

```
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
