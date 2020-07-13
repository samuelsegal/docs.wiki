## [Networking Stack](https://microchipdeveloper.com/tcpip:tcp-ip-five-layer-model)
All layers come via packet with a header and body. These packets are nested in which the body is the next layers packet.  
Application ► Transport (TCP | UDP) ► Network (IP) ► Data Link Layer (MAC) ► Physical  
* Packet - 5 Layers - A packet has 5 or 7 layers depending ..
  * Application - HTTP / SSH / FTP / SMTP ...
    * In the 7 layer OSI (Open Systems Interconnection) thers are 2 layers here
      * Presentation
      * Session
  * TCP - TCP/IP - creates environment for computers to communicate with one another. A TCP Packet comes with a source port, destination port, sequences number, ACK (Acknowledgement) #
    * Transport 
      * UDP (user-datagram-protocol) - Fast - may be unreliable - good for live experience no latency
        * lightweight
        * connectionless
        * always sends packets no matter what happens at destination (error or not) - packets may show up out of order or not at all.
        * Transport layer creates 2^16 | 65000 ports to transport data - Data is transferred as a segment with a destination and source.
      * TCP - reliable - http uses tcp
        * connection based
        * reliable
        * retransmission
        * packets always show up in order
    * Networking - IP 
  * Link - Wifi | ethernet connections
  * Physical - Cables

### References
* https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API