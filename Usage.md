# Construction

Construction of the Gossip instance requires a number of collaborators.  The three non standard collaborators are the UdpCommunications instance, the SystemView instance and the HMAC instance.

## Construction of the HMAC instance

The HMAC instance provides secure hash based message authentication within the system.  This is based on a shared key.  The HMAC uses SHA1 and allows the key to be dynamically changed while the system is operating.  The default constructor of the HMAC sets up a default key (which should not be used if you care about security).  The main constructor takes a secret key which is used to compute and validate the mac

    HMAC(SecretKey key)


## Construction of the UdpCommunications instance

The UdpCommunications instance is the underlying UDP communications system.  The class has several convienence constructors for defaulting values, but the terminal constructor is:

     UdpCommunications(DatagramSocket socket, ExecutorService executor,
                       int receiveBufferMultiplier,
                       int sendBufferMultiplier, HMAC mac)

The socket is the UDP datagram socket that will be used for communications, the executor is the thread pool used to dispatch received messages to the Gossip instance.  The receive and send buffer multipliers are used to configure these parameters on the datagram socket.  Under load, the OS will discard datagrams when the socket already has a datagram ready to receive, or one that it has not sent.  The default buffer multipliers are both 4 and this provides a good compromise to minimize the number of dropped datagrams due to high load.  The HMAC of the UdpCommunications is not optional and must not be null.
