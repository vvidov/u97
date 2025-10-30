[📋 Table of Contents](../toc.md)

---

# TCP/IP Settings for Improved Performance

The TCP/IP communication protocol is used to control network traffic. It is possible to adjust network loads by configuring the TCP connector. 

## Adjust Buffer Size

Use the ub option to configure the buffer size used to send data packets over TCP/IP. You might need to experiment with the size of the message buffer. A very large buffer, such as ub=8192, can reduce the number of times Uniface needs to send data. This can be helpful if you send large amounts of data and your network can cope with the traffic. This also helps to reduce the acknowledge-only packets which are normally sent after receiving a window full of data. The so-called window size is also bigger when the buffer size is larger. 

A very low value, such as ub=1024, could result in fewer packets being resent. Messages are broken into packets no larger than 1.5 KB. If one packet is lost, the whole message might be resent by TCP/IP. By specifying a smaller message size and, if a packet is lost, only that packet is resent.

## Group Requests

TCP/IP can use an algorithm called 'Nagling' to bundle small packages into a larger network package for sending. This can be switched on to limit the number of network packages using the [n](n_nagling.md "Determines whether the Nagle algorithm is used to bundle data packets into larger network packets before they are sent.") option. It is especially useful on overloaded networks. By default, Uniface uses the TCP_NODELAY option (n=0). Switch this off to turn Nagling on.