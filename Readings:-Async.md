# Asynchronous programming

-uses parallel programming to take statements outside of the main program flow, and notifies the calling thread of its completion/failure/progress
-makes it possible for multiple things to happen at the same time, this allows code to take statements outside of the main program flow, so code after a promise etc can be executed immediately.

Node - relies on asynchronous code to stay fast so having a dependable callback pattern is crucial.

**Tools for async programming**
1. callbacks - functions that are called when the action is complete
1. promises - objects that represent actions that might complete in the future
1. async functions - allow you to write an asynchronous program as if it were synchronous
1. Ajax
1. Set timeout

# Event loop

JS is a single threaded language which means it has a single threaded callstack aka can do one thing at a time. However, it can use the browser to do more things outside of the stack ex. using setTimeout function uses the event loop to task queues. For example, if you use setTimeout 0, the even loop adds it to the task queue and it will run when the callstack is empty.


# Mock function
Goal is to replace something we don't control with something we do - replace dependencies with objects you can control and inspect 



