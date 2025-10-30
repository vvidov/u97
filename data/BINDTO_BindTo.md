[📋 Table of Contents](../toc.md)

---

# Bind To

Indicates how Uniface finds to the object classby ProgId or CLSID

Attribute | Value  
---|---  
Physical Property Name| BINDTO  
Property Type| choice  
Value | Representation | Description  
---|---|---  
0| ProgID| Binding to a ProgID is more flexible than binding to a CLSID, but the interfaces supported by the name may change.   
1| CLSID| Binding to a CLSID is absolute, but compatibility with new releases of third-party software may cause problems.