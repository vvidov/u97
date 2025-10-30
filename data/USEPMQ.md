[📋 Table of Contents](../toc.md)

---

# $USE_PMQ

Specify that the Uniface Router is to create a postmessage queue for each postmessage target application and an apart thread to deliver the postmessages from the queue to the target application. 

$USE_PMQ

## Defaults

Assignment file: | urouter.asn  
---|---  
Section: | [SETTINGS]  
Default value: | None  
  
## Description

Use the assignment setting $USE_PMQ when a number of applications send many postmessages to the same target in a short interval of time. Sometimes, the Uniface Router may produce the message "Cannot start process message thread for ...". Using a postmessage queue will normally solve this problem.

Use the assignment setting $NET_TIMEOUT pmi=PostmessageTimeout to control the inactivity timeout period.

**Related Information**  

[$NET_TIMEOUT](NET_TIMEOUT.md "Specify the maximum length of time that one or more specified network activities can continue. Activities that can be timed out include establishing a connection to the Uniface Router. or an idle process.")