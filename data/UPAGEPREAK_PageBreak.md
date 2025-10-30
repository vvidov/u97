[📋 Table of Contents](../toc.md)

---

# Printing

Determines how Uniface handles page breaks if there is not enough room to print a complete frame or occurrence.

Attribute | Value  
---|---  
Physical Property Name| UPageBreak  
Property Type| choice  
Representation | Description  
---|---  
No Page Break Restrictions| Data is printed without taking into consideration where the page breaks occur. This can result in widows and orphans.   
Print Frame on Same Page| If there is not enough space left on the page to print the complete frame contents, Uniface issues an eject instruction before printing the frame. The eject is issued once only for a frame.  Using this frame protection method avoids using the $lines status request function.   
Print Occurrence on Same Page| If there is not enough space left on a page to print the occurrence, Uniface issues an eject instruction before printing the occurrence . The eject is issued once only before printing an occurrence.  Uniface does not take expansion of field or entity frames into consideration with this protection method. Use the $lines Proc status request function if expansion occurs and you need to protect occurrences or frames.   
Suppress Print if Empty| The entity or frame is not printed if it contains no data.   
  
**Applies To**  

[Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.")