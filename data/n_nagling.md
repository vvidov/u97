[📋 Table of Contents](../toc.md)

---

# n

Determines whether the Nagle algorithm is used to bundle data packets into larger network packets before they are sent. 

USYS$TCP_PARAMS {=} n=0 | 1

## Arguments

  * 0disables the Nagle algorithm, and sets the TCP_NODELAY parameter, so that data is transmitted immediately. On a heavily loaded network, this can add to performance problems. 

  * 1enables the Nagle algorithm. This is the default. 

## Use

Set to the same value in all assignment files. 

## Description

By default, TCP/IP uses the Nagle algorithm to bundle data packets into larger network packets. It delays transmission of some data for a short time until enough data is available for the optimal package, and limits the number of network packages. This is especially useful on overloaded networks, but it can be cause problems for applications with low-bandwidth or time-sensitive transmissions.