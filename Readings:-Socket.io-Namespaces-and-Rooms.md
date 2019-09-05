# Namespaces 
allow you to assign different endpoints/paths to your sockets. The default namespace is / and is the one Socket.IO clients connect to by default.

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
