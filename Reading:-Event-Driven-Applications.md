# Node.js event emitter 
* Node.js core API is based on asynchronous event-driven architecture where certain kinds of objects, emitters, periodically emit events that cause listener objects to be called.
* When the object emits an event, all of the functions attached to that specific event are called synchronously. 
* You can access the eventEmmitter class through requiring 'events'.
* Then you can use the EventEmmitters on method to set the listener  

const EventEmitter = require('events').EventEmitter;
const myEventEmitter = new EventEmitter;


