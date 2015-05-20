## Regression Tests - TCPServer as source
These tests make sure that TCPServer continues to work as is without enabling duplex support.

* Single TCP client sending in data
* 5 TCP clients sending in data
* 100 TCP clients sending in data

### Data format
* rstring as data
* blob as data
* output srcIP and srcPort as output

### Test parameters
* address
* block size 
* connectionCap
* format 
* keepAlive
* threadPoolSize