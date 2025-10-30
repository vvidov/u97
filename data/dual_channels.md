[📋 Table of Contents](../toc.md)

---

# dual channels

Use dual channels per connection. 

USYS$RDB_PARAMS = dual channels

USYS$RDB_PARAMS = G

## Use

The single channel (B) and dual channels (G) options are mutually exclusive. 

## Description

By default, the connector starts a READ ONLY transaction on a single channel. The dual channels connector option allows you to specify that the connector should open two channels on a connection; one for READ ONLY actions and one for READ WRITE actions. 

**Related Information**  

Transaction Control on Rdb

single channel