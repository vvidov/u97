[📋 Table of Contents](../toc.md)

---

# $webrequesttype

Returns a value indicating the type of request from the browser. 

$webrequesttype

## Return Values

Returns a value indicating the type of request from the browser. The value determines the meaning of $webinfo("input") values.

Table 1. Valid Values Returned by $webrequesttype Value |  Meaning  
---|---  
"STATIC" |  The input is a normal get/post request.   
"DYNAMIC" |  The input is for an AJAX-type request, to be processed using the webload statement   
  
## Use

Use in dynamic server pages only

## Description

$webrequesttype is typically used in a Get State trigger to determine whether or not to invoke the webload statement. 

The default code of the DSP Get State trigger uses webload to load the data from the browser, only when $webrequesttype returns DYNAMIC.

     ;Get State trigger
    selectcase $webrequesttype
    case "DYNAMIC"
      webload                         ; Get Data
      if ($procerror < 0)
        webmessage/error "webload failed (Get State)%%^$procerror = %%$procerror%%%"
        return (0)
      endif
    
     ... <snip> ...
    endselectcase

Table 2. History Version |  Change  
---|---  
9.4.01 |  Introduced  

**Related Information**  

Get State