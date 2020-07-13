## Networking Stack

* Packet - A packet has 5 layers
  * Application - HTTP / SSH / FTP / SMTP ...
  * TCP - TCP/IP
    * Transport - UDP (user-datagram-protocol)
      * Transport layer creates 2^16 | 65000 ports to transport data - Data is transferred as a segment with a destination and source.
    * Networking -  IP      - TCP/IP
  * Link - Wifi | ethernet connections
  * Physical - Cables