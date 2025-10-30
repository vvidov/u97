[📋 Table of Contents](../toc.md)

---

# SOAP Error Handling

Uniface uses the SOAP protocol for web services call-in and call-out. If an error occurs during execution of a web service, the web service sends a SOAP fault as a response.

When an error occurs during web service call-in, Uniface generates a SOAP fault for some errors and and returns it to the caller of the web service. You can also generate your own SOAP faults in the SOAP callback operations. 

When an error occurs during web service call-out, Uniface generates error -150 and provides details about the error in $procerrorcontext. One type of error could be a SOAP Fault received from the remote web service provider.

**Subtopics**

  * SOAP Faults  
SOAP messages are XML-based, and the SOAP protocol defines a SOAP Fault element for returning remote errors to the caller.
  * SOAP Faults in Web Services Call-In  
SOAP error handling for call-in entails creating a SOAP fault message and returning it to the caller of the web service.
  * [Information Returned for Web Services Call-Out Errors](procerrorcontext_SOAPErrors.md)  
If an error occurs when calling out to a web service, Uniface generates error -150 and provides details in $procerrorcontext. One type of error could be a SOAP Fault received from the remote web service provider. Most of the information about the fault is provided as a Uniface list under the ADDITIONAL ID. 
  * Tracing Web Services Call-Out Problems  
If an error occurrs when calling out to a web service, Uniface generates error -150 and provides details about the SOAP error in $procerrorcontext.