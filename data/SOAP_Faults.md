[📋 Table of Contents](../toc.md)

---

# SOAP Faults

SOAP messages are XML-based, and the SOAP protocol defines a SOAP Fault element for returning remote errors to the caller.

Table 1. SOAP Fault Child Elements  Element  |  Description   
---|---  
<faultcode> |  Code that identifies the fault   
<faultstring> |  A human readable explanation of the fault  
<faultactor> |  Information about where the error was detected  
<detail> |  Application-specific error information related to the execution of the requested web service  
  
For detailed descriptions of the SOAP Fault elements, consult the Simple Object Access Protocol (SOAP) 1.1.

If a SOAP fault is returned from a web service, the SOAP connector receives the fault and interprets it.

## Example: SOAP Fault

The following XML shows an example of a SOAP fault.:

     <soapenv:Envelope xmlns:soapenv="
    xmlns:xml="
     <soapenv:Body>
      <soapenv:Fault>
       <faultcode xmlns:fc="
       <faultstring xml:lang="en-GB">Bad error in server!</faultstring>
       <detail>
        <de1:detail1 xmlns:de1="
         <message>Application-specific error 1</message>
         <e:error xmlns:e=" />
        </de1:detail1>
        <de2:detail2 xmlns:de2="
         <message>
          <e:error xmlns:e="
            Application-specific error 2
          </e:error>
         </message>
        </de2:detail2>
       </detail>
      </soapenv:Fault>
     </soapenv:Body>
    </soapenv:Envelope>

As the example demonstrates, the structure of the detail element is application-specific.

**Related Information**  

[$procerrorcontext](procerrorcontext.md "Return the location of the error specified by $procerror.")