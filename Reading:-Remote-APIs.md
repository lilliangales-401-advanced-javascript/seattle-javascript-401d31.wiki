# Actions 
* By default action in redux are dispatched synchronously, however Redux allows for middleware that sits between an action being dispatched and the action reaching the reducers.

* Redux thunk is a middleware that lets you call action creators that return a function instead of an action object.

* Suspense is a new React feature that is aimed at handling async operations in regard to CPU power and data fetching.

Usually for an API request you'll want to dispatch at least three different kinds of actions:
1. An action informing the reducers that the request began
1. An action informing the reducers that the request finished successfully
1. An action informing the reducers that the request failed