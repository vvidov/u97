[📋 Table of Contents](../toc.md)

---

# DDE Conversation Management

The 3GL functions uDdeStartConv() and uDdeStopConv() are available for managing a conversation in a DDE exchange.

## uDdeStartConv()

Starts DDE conversation mode. The conversation is kept open for subsequent DDE commands until the uDdeStartConv() command is issued. A maximum of 32 conversations can be open at any one time.

Table 1. Values returned by uDdeStartConv()Value | Meaning  
---|---  
0  | DDE conversation mode successfully started.  
-1  | Client not recognized.  
-2 |  Too many client conversations open.  
-3  | Client already in conversation mode.  
  
## uDdeStopConv()

Stops the DDE conversation mode previously opened with uDdeStartConv().

Table 2. Values returned by uDdeStopConvValue | Meaning  
---|---  
0  | DDE conversation mode successfully closed.  
-1  | Client not recognized.  
-4  | Client cannot be found in DDE engine, that is, the conversation does not exist.