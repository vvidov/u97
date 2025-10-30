[📋 Table of Contents](../toc.md)

---

# Security Driver Macros

The USEC_DRVINFO function sets a number of bits in the Flags1 member of the supplied structure uSecDrv. In the C language, these must be set and read using macros. 

For other languages, identify the bit value to use by examining the macro definitions in the zsecdrv.h include file.

Some flags apply only to client/server security drivers, others to SMTP, and some are reserved for future use. 

Table 1. Flags and MacrosFlag Name |  Macro  |  Description  | Client/Server | SMTP  
---|---|---|---|---  
SecCodeConnectFlag | USecSetConnectEnc(USecDrv *SecDrv) |  Security driver encodes the connect message. After using this macro, your security driver receives encoded and decoded requests.  | X |   
USecZeroConnectEnc(USecDrv *SecDrv) |  Security driver does not encode the connect message. The default driver implementation uses this macro.  | X |   
USecIsConnectEnc(USecDrv *SecDrv) |  Returns TRUE if the driver encodes the connect message, that is, if USecSetConnectEnc() has been called.  The initial setting in the structure is that no encoding takes place, so this macro returns FALSE.  | X |   
SecCodeMsgHdrFlag | USecSetMsgHdrEnc(USecDrv *SecDrv)  |  Security driver encodes message header information  | X |   
USecZeroMsgHdrEnc(USecDrv *SecDrv) |  Security driver does not encode message header information  | X |   
USecIsMsgHdrEnc(USecDrv *SecDrv) |  Returns TRUE if the driver encodes message header information  | X |   
SecAuthenticateFlag | USecSetUserPassVal(USecDrv *SecDrv)  |  Security driver authenticates the username and password combination  | X |   
USecZeroUserPassVal(USecDrv *SecDrv) |  Security driver does not authenticate the username and password combination  | X |   
USecIsUserPassVal(USecDrv *SecDrv) |  Returns TRUE if the driver authenticates the username and password combination  | X |   
SecUserPassInfoFlag | USecSetUserPassInfo(USecDrv *SecDrv)  |  Security driver provides authentication information about the username and password combination  | X |   
USecZeroUserPassInfo(USecDrv *SecDrv) |  Security driver does not provide authentication information  | X |   
USecIsUserPassInfo(USecDrv *SecDrv) |  Returns TRUE if the driver provides authentication information  | X |   
SecPassChngFlag | USecSetPassChng(USecDrv *SecDrv)  |  Security driver supports change of password  | X |   
USecZeroPassChng(USecDrv *SecDrv) |  Security driver does not support change of password  | X |   
USecIsPassChng(USecDrv *SecDrv) |  Returns TRUE if the driver supports change of password  | X |   
SecOpenMsgFlag | USecSetOpenMsg(USecDrv *SecDrv) | Security driver authenticates SMTP protocol messages |  | X  
USecZeroOpenMsg(USecDrv *SecDrv) | Security driver does not authenticate SMTP protocol messages |  | X  
USecIsOpenMsg(USecDrv *SecDrv) |  Returns TRUE if the driver authenticates SMTP protocol messages |  | X  
SecCodeMsgFlag | USecSetCodeMsg(USecDrv *SecDrv) | Security driver encodes complete email messages | X |   
USecZeroCodeMsg(USecDrv *SecDrv) | Security driver does not encode complete email messages | X |   
USecIsCodeMsg(USecDrv *SecDrv) |  Returns TRUE if the driver encodes complete email messages | X |   
SecCloseMsgFlag | USecSetCloseMsg(USecDrv *SecDrv) | Security driver ends authenticated session protocol messages |  | X  
USecZeroCloseMsg(USecDrv *SecDrv) | Security driver does not end authenticated session protocol messages |  | X  
USecIsCloseMsg(USecDrv *SecDrv) |  Returns TRUE if the driver ends authenticated session protocol messages |  | X  
SecRTInfoFlag | USecSetRTInfo(USecDrv *SecDrv) | Security driver provides runtime information |  | X  
USecZeroRTInfo(USecDrv *SecDrv) | Security driver does not provide runtime information |  | X  
USecIsRTInfo(USecDrv *SecDrv) |  Returns TRUE if the driver provides runtime information |  | X