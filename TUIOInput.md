TouchScript supports devices which send touch data using [TUIO 1.1](http://tuio.org/?specification) and [TUIO 2.0](http://www.tuio.org/?tuio20) protocol.

To enable TUIO support you need to do the following:

1. Depending on your TUIO source or sender, add a TUIO input component to a gameobject in your scene.
[[/images/tuio_add_components.png]]

2. Configure the connection protocol (UDP or Websocket), port and IP-Address as needed.
[[/images/tuio_config.png]]

Be advised that TUIOInput doesn't work on platforms which don't support Sockets (WebGL).

Right now TouchScript supports Cursors/Objects (Tuio 1.1) and Pointers/Tokens (Tuio 2.0)