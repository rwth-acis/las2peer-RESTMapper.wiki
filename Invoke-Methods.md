To invoke a method, the RESTMapper needs pre-processed information about the HTTP request.
As a service developer you don't need to worry about this, since everything should be handled automatically by the server.

The static **parse** method expects:
* the mapping tree, from which to take all mapping information
* the HTTP-method of the request 
* the URI of the request (for path mapping)
* an array of query variables (names and values)
* the content body of the HTTP request (if it's not a POST request, it stays empty)
* the MIME-type of the content body
* the value of the Accept-header (if none is provided, all return MIME-types are accepted by default)
* an array of headers (names and values)

It returns an array of all suitable methods, which match the given request.
The most suitable method gets the lowest index (determined by the Accept header).

The server then can invoke the best method(s) and send the response back. The exact behavior depends on the server implementation.