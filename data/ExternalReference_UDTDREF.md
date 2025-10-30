[📋 Table of Contents](../toc.md)

---

# External Reference

Uniform Resource Identifier (URI) for the DTD; optional 

Attribute | Value  
---|---  
Physical Property Name| UDTDREF  
Property Type| string  
  
Enter a URI to enable non-Uniface components to locate the DTD. Uniface can include this URI in XML streams based on the current DTD. 

Uniface components get DTD information from a resource file (\dtd\Entity@Model.dtd , usually in a UAR) or a URR file, and do not use the URI specified in this field to locate the DTD.