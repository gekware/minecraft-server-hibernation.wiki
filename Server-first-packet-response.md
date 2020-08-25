## Predefined motd and image:

### this is an example of captured data (after the client request server info (with packet ending with \x01 or \x01\x01\x00)):
`b'\xf8W\x00\xf5W{"description":{"text":"\xc2\xa7fServer status:\xc2\xa7r\\n \xc2\xa7b\xc2\xa7l\xc2\xa7oHIBERNATING"},"players":{"max":20,"online":0},"version":{"name":"1.16.2","protocol":751},"favicon":"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAABACAYAAACqaXHeAAAgK0lEQVR42uV7CViV55l2kqbpdJqmmWliXGJEURDZOez7DgcO+77KKgKKgvsSg1uioHFhURDTdNJOO1unaWI2474 ... }'`

There are 2 main parts in this message:
1. header
2. json data

### This is how the header is calculated:

#### **TXT** (for very short text, less than 255 of lenght):  
message = `b'{ciao}'`  
header = `\x08\x00\x06`  
**fullmex = `\x08\x00\x06{ciao}`**  
_this method is implemented for the client loading screen message when the server is "offline" or "starting"._


#### **INFO**:
message = messageOfLenght_11181  
header captured = `b'\xb0\x57\x00\xad\x57'`  
header theoretical = `b'\xb0\x2b\x00\xad\x2b'` _(bytes are in the "little" format) (b0 = ad + len(\x00\xad\x2b))_  

**forth and fifth bytes:**
|operator|  byte  |  byte  |      comment      | int |
|--------|--------|--------|-------------------|-----|
|        |00101011|10101101|real message lenght|11181|
|        |2b      |ad      |                   |     |
|+       |        |        |                   |     |
|        |00101100|00000000|added constant     |11264|
|        |2c      |00      |                   |     |
|=       |        |        |                   |     |
|        |01010111|10101101|working prefix     |22445|
|        |57      |ad      |                   |     |

**first and second bytes:**
|operator|  byte  |  byte  |      comment      | int |
|--------|--------|--------|-------------------|-----|
|        |00101011|10110000|real message lenght|11184|
|        |2b      |b0      |                   |     |
|+       |        |        |                   |     |
|        |00101100|00000000|added constant     |11264|
|        |2c      |00      |                   |     |
|=       |        |        |                   |     |
|        |01010111|10110000|working prefix     |22448|
|        |57      |b0      |                   |     |

**fullmex = `\xb0\x57\x00\xad\x57 + messageOfLenght_11181`**

***

## Ping response:

after the server has answered with the server info the client sends a packet similar to this:  
`\t\x01\x00\x00\x00\x00\x00\x06t\xfa` (_the last 3 bytes are random_)  
The server needs to take the whole packet and send it again to the client (the client will calculate the time of flight and display it)

### cases in which client packet terminates with `\x01` or `\x01\x01\x00`:

1. the server needs to read an additional packet (`\x01\x00`) before receiving the ping request  
2. the server needs to read the following packet to get the ping request packet)

**example 1:**
client: `\x10\x00\xc2\x04\t127.0.0.1c\xdd\x01`  
server: `sends info`  
client: `\x01\x00`  
client: `ping request`  
server: `ping response`  

**example 2:**
client: `\x10\x00\xc2\x04\t127.0.0.1c\xdd\x01\x01\x00`  
server: `sends info`  
client: `ping request `  
server `ping response `

***

issue: [link](https://github.com/gekigek99/minecraft-vanilla-server-hibernation/issues/23)  
Implemented in commit: [8ededa2](https://github.com/gekigek99/minecraft-vanilla-server-hibernation/commit/8ededa2c27548ee0dae00e32224c2536ab1e20e3) (release 6.9)