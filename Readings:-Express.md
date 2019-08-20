# Middleware 
Any number of functions that are invoked by the Express.js routing layer before your final request handler is made.
* Have access to the request object and the response object and can make changes
* Before sending the HTTP response you can include middlware to check for things like token authentication etc.
* All middleware carries next(); to pass along to then next function - the last function doesn't need this.

Express is a routing and middleware web framework which allows you to make a series of middleware function calls.