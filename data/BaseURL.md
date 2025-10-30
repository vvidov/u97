[📋 Table of Contents](../toc.md)

---

# Base URL

Specify the base URL used to find the related resources of the HTML widget.

Attribute |  Value  
---|---  
Physical Property Name| BaseURL  
Property Type| String  
Dynamic?| Yes  
Default value| Working directory  
Value|  Absolute path; directory names must end in a slash, files should not. For example: D:\docs\index.html or http:\\\  
  
## Description

The Base URL is used to calculate the location of relative references to other resources, such as images, in the HTML content. For example, if Base URL is  and the widget contains the following image reference:

     <img src="../images/image1.png">

the complete image URL is 

If Base URL has no value, it uses the working directory as the base URL. 

The Base URL property works in the same way as the HTML <base> tag. Thus, if you set the property to  it has the same effect as the following tag in the HTML:

     <base href="

If the HTML content of the widget contains a <base> tag, the Base URL property is ignored.

## Applies To

HTML Widget