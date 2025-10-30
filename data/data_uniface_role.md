[📋 Table of Contents](../toc.md)

---

# data-uniface-role

Layout property that defines an HTML element as a header, footer, or content in the page layout.

data-uniface-role="header" | "content" | "footer" | 

Example: <div data-uniface-role="header" id="ufld:HEADER.NME.NM">DspContainer</div>

Value  |  Description  
---|---  
header |  Identifies an element to be displayed at the top of the mobile app and that always remains visible.   
content |  Identifies an element to be displayed in the central application viewport. Its content may be scrolled  
footer |  Identifies an element to be displayed at the bottom of the mobile app and that always remains visible.   
  
## Usage

Only for use in dynamic server pages.

## Description

The data-uniface-role property is a custom HTML attribute that is applied to an element in the HTML layout of a Dynamic Server Page component to bind it to a definition in the Mobile App Layout framework.

Elements bound to the mobile app layout must be direct child elements of the <body> HTML element. Otherwise the element is added to the Content in the generated DSP.

It is possible to define multiple HTML elements with the same type of data-uniface-role value. For example, you can have multiple Header elements or multiple Footer elements. In the generated HTML page, elements of the same type are grouped together and displayed at the appropriate locations in the layout.

Figure 1. DSP for Basic Model App  
![HTML Layout and resulting mobile web page](../images/BasicMobileDspStyledDetail.png)

Version |  Change  
---|---  
9.7.01 |  Introduced  
  
**Related Information**  

Mobile App Layout