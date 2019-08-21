# router.param(name, callback) 

* Adds callback triggers to route parameters
* Param callbacks are local to the router on which they are defined
* Callback will only be called once in a request-response cycle even if the parameter is matched in multiple routes

# Middleware
* Also called pre and post hooks
* functions that are passed control during the execution of asynchronous functions