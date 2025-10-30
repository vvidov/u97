[📋 Table of Contents](../toc.md)

---

# loadError

Use this trigger to notify the user about an invalid URL or other error returned by the embedded browser in the HTML widget. 

trigger loadError  
params  
    numeric ErrorCode : IN  
    string  ErrorText : IN  
endparams  
; Enter your code here ...  
end

## Parameters

Parameter  |  Meaning   
---|---  
ErrorCode |  Error code returned by the embedded browser, such as 404 for an invalid URL  
ErrorText |  Text of the error returned by the embedded browser  
  
## Description

By default, when a problem is encountered when loading a web page in the HTML widget, such as an invalid URL or a server timeout, an empty page is displayed. This is not very useful to the user, so you can use the loadError trigger to notify the user of the error by displaying an error page or message with the details. 

## Trigger Activation

The loadError trigger is activated when a problem is encountered in loading a URL into the HTML widget. The error code and error text are returned by the browser embedded in the HTML widget (the Chromium Embedded Framework (CEF)). 

## Applies To

[HTML Widget](HtmlWidget.md "The HTML widget renders HTML code \(including HTML, CSS, and JavaScript\) or a web page \(when the field value is a URL prefixed by an ampersand \(&).")

## Example: Using loadError 

     trigger loadError 
    params
        numeric errorcode : in
        string  errortext : in
    endparams
    message/info "%%errorcode%%%: %%errortext%%%"
    end