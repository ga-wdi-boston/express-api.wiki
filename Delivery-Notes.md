## BDD

This lesson should be taught using BDD.
These steps should be written on the board before the first lab.

### Framing
It may feel like it takes longer to write code when following these steps, but
as developers, we try to create systems that minimize our mistakes. Writing code in this way both minimizes the
number of errors we make, and aids debugging because we know **exactly** where the mistake lies.

So, for the GET Code-Along:

1. Make curl request for `GET /books`
1. See the error, write a route
1. Run curl request again
1. See the error, write the controller
1. Run curl request again
1. See the error, write the model


## Middleware

Diagram how the request goes through middleware to the controller, the controller talks to the database and then sends a response to the client.
