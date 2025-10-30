[📋 Table of Contents](../toc.md)

---

# single channel

Use one channel per connection (default). 

USYS$RDB_PARAMS = single channel

USYS$RDB_PARAMS = B

## Use

The single channel (B) and dual channels (G) options are mutually exclusive. 

## Description

By default, the connector starts a READ ONLY transaction on a single channel. The dual channels connector option allows you to specify that the connector should open two channels on a connection; one for READ ONLY actions and one for READ WRITE actions. 

**Related Information**  

[Transaction Control on Rdb](RdB_TRANS_CTL_CONSID.md)

[dual channels](dual_channels.md "Use dual channels per connection.")