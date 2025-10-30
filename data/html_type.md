[📋 Table of Contents](../toc.md)

---

# html:type

Sets the type attribute of the HTML input element that is bound to the widget. Any type supported by the HTML standard is allowed. If a browser does not support a given type, the text type is used.

html:type=HtmlControlType

Example: "html:type=date"

## Values

HtmlControlTypevalid value for the type attribute of the HTML input element. Valid values include:

Used by DSP widgets  |  Other HTML5 Types   
---|---  
  
  * button
  * checkbox
  * date
  * image
  * password
  * radio
  * text
  * color

| 

  * datetime
  * datetime-local
  * email
  * file
  * hidden
  * month
  * number
  * range
  * reset
  * search
  * tel
  * time
  * url
  * week

For more information, refer to HTML reference information available on the web, such as that provided by MDN: input.

## Usage

Dynamic? |  Depends on browser  
---|---  
Dependencies: |  Supported types depend on the browser  
  
## Description

The html:type property determines the HTML control used to represent that data. For more information, see [Widgets for Dynamic Server Pages](dspWidgets.md "The Dynamic Server Page \(DSP\) features a rich set of widgets for presenting data in the browser.").

## Applies To

  * All DSP widgets