[📋 Table of Contents](../toc.md)

---

# $NET_TIMEOUT

Specify the maximum length of time that one or more specified network activities can continue. Activities that can be timed out include establishing a connection to the Uniface Router. or an idle process. 

$NET_TIMEOUT {=} {Option=Duration{TimeUnit} }{,Option=Duration {TimeUnit}} N

## Arguments

  * Optionsetting that determines the activity for which a timeout is set. One of: 

    * cct=ClientConnectionTimeout
    * sct=ServerConnectionTimeout
    * idl= IdleTimeout
    * pmi=PostmessageTimeout
    * uec= UnifaceExistCheckTimeout | off
    * vfy=VerifyConnectionTimeout | off

See Table 1. $NET_TIMEOUT options.

  * Timeoutmaximum length of time that the network activity continues, expressed in seconds (the default unit), or TimeUnit. 

![Note icon](../images/note_icon.gif)Note: The actual times can vary by a number of seconds from those specified, because the timeout is checked with a 15 second interval.

  * TimeUnitoptional; one of the following: 

    * sfor seconds (the default, if TimeUnit is omitted) 
    * mfor minutes
    * hfor hours 
    * dfor days
    * wfor weeks 

![Note icon](../images/note_icon.gif)Note:  You cannot combine time units, such as $NET_TIMEOUT idl=4w2d. 

## Defaults

Assignment file: |  urouter.asn  
---|---  
Section: |  [SETTINGS]  
Default value: |  None  
  
## Description

Use the $NET_TIMEOUT assignment setting to control how long the Uniface Router waits before a client or server connects to the Router, how long the Router or Uniface Server is idle, and so on.

If an option is set in an inappropriate assignment file, it is ignored. 

Table 1. $NET_TIMEOUT options Option |  Use In |  Description  
---|---|---  
cct |  urouter.asn Client ASN file |  Client connection timeout. Specifies the time for a client to establish a connection with the Uniface Router, or to reconnect if the connection is lost. The default is 180 seconds. The setting does not include the time for a server to start and respond.  If you use the /gates command line switch, unless you are working in a WiFi environment or an environment with an unreliable network, it suggested that you set $NET_TIMEOUT cct= to a low value, such as 10.   
sct |  urouter.asn |  Server connect timeout. Specifies the maximum time that the Uniface Router will wait for a server to register with the Uniface Router after the server starts. The default is 60 seconds. Use only in a Uniface Router assignment file. It has no effect in a client or server assignment file.   
idl |  urouter.asn userver.asn |  Idle timeout. Specifies the maximum time that the Uniface Router or Uniface Server is allowed to be idle. If not specified, the default is -1 (unlimited time period). If specified, IdleTimeout must be a whole number.  If present in the Uniface Routers assignment file, the Uniface Router closes the socket and ends the thread to the client and the server after being idle for the specified time. After the socket is closed, the server stops processing.  If present in the servers assignment file, for either a shared or exclusive server, the server will stop processing after being idle for the specified time.   
pmi |  urouter.asn |  Postmessage timeout. Specifies the maximum length of time a special queue that has been created to handle postmessages can be inactive before it is released.  Applicable only when $USE_PMQ is used to create a queue in memory for each postmessage target application. For more information, see $USE_PMQ.  
uec |  urouter.asn |  Uniface existence check timeout. Specifies the maximum length of time that no communication is received from a client before the Uniface Router checks whether the client is still active. Use only if error -23 (Duplicate UST) is returned in a repeating loop. See Use of uec and vfy.  
vfy |  urouter.asn |  Verify connection timeout. Specifies the maximum length of time that a client connection thread blocks receive requests before it checks whether a connection is still required.  Use only if error -23 (Duplicate UST) is returned in a repeating loop. See Use of uec and vfy.  
  
## Use of uec and vfy

Use the vfy or uec options only if error -23 (Duplicate UST) repeatedly occurs when trying to reestablish a connection with the Uniface Router. This can happen when the Uniface Router does not know about a network connection failure on a channel that it thinks is open. In this case, a client will automatically try to re-register its $DNP path with the Uniface Router. Because the Uniface Router already considers the $DNP path to be in use, it repeatedly returnd error -23, until it is informed that the connection has been lost. 

To prevent such a reconnect loop from happening, you can set the uecor vfy timeout settings. Both of these settings affect the performance of the Uniface Router, so they should not be set unless you encounter the looping reconnect problem. 

  * Setting $NET_TIMEOUT uec=xxx pro-actively asks the client to confirm that the connection is still required. If the client is no longer active, the connection is closed. If it is still active, the check ensures that the connection remains open. This ensures that a broken connection is detected before the client attempts to re-register the UST and the -23 error will not be issued.

This is useful if your firewall automatically closes TCP channels that have been inactive for a specified period. By setting the uec timeout to a value that is shorter than the firewall timeout, you can ensure that the connection is not closed. 

  * Setting $NET_TIMEOUT vfy=xxx timeout is more reactive. It forces an open connection thread to stop blocking receive requests and check whether the connection must be verified. Verification is required only if a registration has been requested for an existing UST. If a broken connection is found, the registration is cleaned up so that the next reconnect request can succeed. 

Both options can affect the performance of the Uniface Router, so you must find a balance between the Uniface Router performance and the response time of the client after a client-side network failure. In general, you can set the uec setting to a longer interval than the vfy option.

When setting the vfy time, be aware that it takes at most twice the value of VerifyConnectionTimeout to re-register the $DNP path. Setting a long timeout causes less impact on Uniface Router performance, but will increase the response time of the client after this type of network failure. Determine a maximum acceptable client response time and use half of that value as your verify timeout.

When set in the Uniface Router's assignment file, the uec and vfy timeout options are applied to all clients connected with the Uniface Router. If the looping reconnect problem occurs on specific clients only, you can set the /uec or /vfy flags on the network path specified in the client's assignment file. To disable these flags in the client paths, you can set the $NET_TIMEOUT settings to off.

## Example: $NET_TIMEOUT

To specify a timeout of 100 seconds for both the cct and sct options in the Uniface Routers assignment file, use the following assignment: 

     [SETTINGS]
    $NET_TIMEOUT = cct=100, sct=100

**Related Information**  

/maxidle

/uec

/vfy

$USE_PMQ

urouter.asn

Uniface Router

Uniface Server