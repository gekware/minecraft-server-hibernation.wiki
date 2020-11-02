version: 1.16.3  
protocol: 753

### client "server info" request:

* `b'\x10\x00\xc2\x04\t127.0.0.1c\xdd\x01'`  
or  
* `b'\x10\x00\xc2\x04\t127.0.0.1c\xdd\x01\x01\x00'`

when the first packet fails to arrive to the server, an other one will be sent that will terminate with: `\xd3`.  
In the script is not used since it may be also used in the client "try to join" request

***

### client "try to join" request:

* `b'\x10\x00\xc2\x04\t127.0.0.1c\xdd\x02'`

_`b'127.0.0.1'` is because I was using a local server_


***

issue: [link](https://github.com/gekigek99/minecraft-vanilla-server-hibernation/issues/4)  
implemented in the script: [3c06072](https://github.com/gekigek99/minecraft-vanilla-server-hibernation/commit/3c06072d48ce6474ea9aec4e84843d3e638c152c)
