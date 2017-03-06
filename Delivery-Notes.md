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

### Copying code demo
Using a working example can be a great way to get what you want. I made sure everyone had their Atom search set to case-sensitive, and then demoed copying code and changing `Example` to `Book` using search and changing `example` to `book`. When doing copying for the model, I showed looking through the code I had copied, and removing anything that wasn't relevant to the book model that I was making. I think the focus on this made it clear that we have to be methodical everywhere, including in copying. 

## Middleware

Diagram how the request goes through middleware to the controller, the controller talks to the database and then sends a response to the client.
