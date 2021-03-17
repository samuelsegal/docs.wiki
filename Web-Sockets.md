## Stomp  
* HTTP is the web protocol for TCP 
  * "HTTP layers a request-response model on top of TCP sockets"
* STOMP (Simple Text Oriented Messaging Protocol) is the web sockets protocol for TCP
  * "STOMP layers a frame-based wire format to define messaging semantics on top of WebSocket"
  * "STOMP frames are comprised of a command, one or more headers, and a payload"
```
SEND
destination:/app/marco
content-length:20
{\"message\":\"Marco!\"}
```
* This message uses SEND Command which will send the message through a Request Channel.
* The channel goes to configured broker endpoints (/topic, /queue, etc...)
* this is handled via AnnotationMethod MessageHandler
* Then goes to broker channel to a broker messageHandler
* To a response channel to the subscribed client as a message like so:
```
MESSAGE
destination:/topic/polo
```