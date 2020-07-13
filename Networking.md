## Networking Stack

* Packet - A packet has 5 layers
  * Application - HTTP / SSH / FTP / SMTP ...
  * TCP - TCP/IP - creates environment for computers to communicate with one another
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