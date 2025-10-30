[📋 Table of Contents](../toc.md)

---

# Binding Web Layout to Component Structure

Binding refers to the way in which layout elements are connected to data structures and triggers in the component structure.

Edit boxes, buttons, and so on must be linked to the appropriate entity, field, occurrence, and trigger. Uniface Web applications make use of late binding, meaning the connection between component structure and server page element is only established at runtime.

For both static and dynamic server pages, the component structure and the Web layout definitions need to be kept synchronized. This does not happen automatically. The integrated Server Page Layout Editor has facilities to help you keep the component structure and the internal web layout synchronized, but only limited binding facilities are available to keep synchronized with externally maintained layouts.

In static server pages, binding is achieved through the use of Uniface-specific XHTML tags such as <x-subst> and <x-occurrence>. The use of Uniface-specific tags makes it more difficult to use a standard XHTML editor, because it will not recognize these tags.

In dynamic server pages, binding is done through the use of the element IDs of standard elements such as <div> or <tr> in the web layout. The ID attribute is completely standards compliant, so it does not pose a problem for XHTML editors. Occurrences can be bound to a single element, or they can be bound to a range of elements. This can be useful in an HTML table where each occurrence occupies a fixed number of rows. The first of these rows would be a <tr> element bound using the uocs: prefix, and the last of them using the uoce: prefix.

Table 1. Server Page Binding Component Object |  Binding Attribute Syntax  
---|---  
Static Server Page |  Dynamic Server Page  
Entity |  <x-entity name="Entity.Model"> |  id="uent:Entity.Model"  
Occurrence |  <x-occurrence name="Entity.Model"> |  id="uocc:Entity.Model" Or: id="uocs:Entity.Model" id="uoce:Entity.Model"  
Field |  <x-subst type="text" name="Field.Entity.Model" sync="1"> <input name="Field.Entity.Model" value="Input" type="text" /> </x-subst> |  id="ufld:Field.Entity.Model"  
Label |  <x-subst type="label" name="Field.Entity.Model"> <label>Label</label> </x-subst> |  id="ulbl:Field.Entity.Model"   
  
## Example: Dynamic Server Page

Figure 1. DSP XHTML  
![Graphical content.](../images/dsp_htmlCode.png)

## Example: Static Server Page 

Figure 2. USP XHTML  
![Graphical content.](../images/usp_htmlCode.png)