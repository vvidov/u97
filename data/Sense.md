[📋 Table of Contents](../toc.md)

---

# Sense

Type of visual feedback provided when the cursor moves over an enabled polygon. 

Attribute | Value  
---|---  
Physical Property Name| Sense  
Property Type| choice  
Dynamic?| Yes  
Default | Pointer  
Value | Representation | Description  
---|---|---  
NONE| None|  No visual feedback is given during mouse movements.   
POINTER| Pointer|  Mouse pointer changes into a hand shape (Default).   
POLYGON| Polygon|  Polygons shown in outline.   
ROLLOVER| Rollover| Polygons shown using the glyph or file specified in the Rollover Image Name property. The rollover extended trigger is also called for post-processing.   
  
## Applies To

[Map](Map.md "The map widget defines areas of an image field that are potentially sensitive to mouse action.")

**Related Information**  

[rollover](rollover.md "The extended trigger rollover is fired when a user moves into a map polygon, if the Sense field has been set to rollover. When this happens, the rollover image demarcates the polygon.")