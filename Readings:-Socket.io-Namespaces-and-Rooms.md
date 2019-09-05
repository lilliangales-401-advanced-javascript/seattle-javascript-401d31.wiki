# Namespaces 
allow you to assign different endpoints/paths to your sockets.

_server side:_
const nsp = io.of('/my-namespace');
nsp.on('connection', function(socket){
  console.log('someone connected');
});

_Connect on client side:_
nsp.emit('hi', 'everyone!');

# Rooms 
with each namespace, you can define channels that sockets can join and leave.
* upon disconnection sockets leave all channels they were part of automatically.
