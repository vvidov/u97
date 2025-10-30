[📋 Table of Contents](../toc.md)

---

#  GFPRendering 

Use this property to control whether the web page content is rendered in the Paint Tableau.

GFPRendering= | False | True

Value |  Description   
---|---  
False |  Do not render web page content in the Paint Tableau.  
True |  Render the content of the web page specified in the Base URL property.  ![Caution icon](../images/caution_icon.jpg)Caution: Not recommended. Rendering the content affects the performance of the Paint Tableau and poses a security risk if malicious JavaScript is executed.  
  
## Usage

Dynamic? |  No  
---|---  
Supported in Grid? |  No  
Dependencies: |  Base URL  
  
## Description

This property is provided for compatibility with versions of Uniface prior to Uniface 9.7.02.

## Applies To

  * HTML Widget

**Related Information**  

[Base URL](BaseURL.md "Specify the base URL used to find the related resources of the HTML widget.")