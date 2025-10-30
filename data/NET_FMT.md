[📋 Table of Contents](../toc.md)

---

# $NET_FMT

Specify the compression or conversion format of hit data returned from the server to the client.

$NET_FMT = HIT_DB | HIT_CDB | HIT_META

## Arguments

  * HIT_DBno compression or conversion. This is the default value if the $NET_FMT setting is omitted. It is best used where the network is not a bottleneck and is able to transfer large amounts of data efficiently.

  * HIT_CDBcompresses iobuf data. It uses a simple algorithm to remove duplicate bytes by inserting a repetition byte for each 127 bytes of data. It may use fewer resources on the server than HIT_META. This option is best used where the server and the network are both heavily used, and extra usage of either leads to performance degradation.

  * HIT_METAconverts the data to Uniface's internal format (which is Unicode), which removes trailing spaces. It may use more CPU time than HIT_CDB. It is best used on powerful servers to enable conversion of platform-specific data types on the server when conversion routines are not available on the client. 

## Defaults

Assignment file: |  client assignment files  
---|---  
Section: |  [SETTINGS]  
Default value: |  HIT_DB  
  
## Description

The $NET_FMT setting can enhance performance by compressing the data on database-format packages sent over the network. You can specify the format of the hit data that is returned from the server to the client.

It is intended for an acting client application, that is, a client or an ANY server acting as a client, and has no effect in an acting server application. 

It is probably best to experiment which setting produces the better performance in your situation.

**Related Information**  

Uniface Server