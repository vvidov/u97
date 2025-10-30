[📋 Table of Contents](../toc.md)

---

# uniface.Field

The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.

## Arguments

Table 1. Data Addressing Functions Function |  Description  
---|---  
getLabel |  Returns a uniface.Label object representing the label of the field. For more information, see uniface.Label.  
getName |  Returns the fully-qualified name of the uniface.Field in the form FIELD.ENTITY.MODEL.  
getShortName |  Returns the unqualified name of the current uniface.Field in the form FIELD.   
getType |  Returns a constant string denoting the object type: uniface.TYPE_FIELD.  
getParent |  Returns a uniface.Instance object that represents the parent of the current uniface.Field. For more information, see uniface.Instance.  
getInstance |  Returns the uniface.Instance in which the uniface.Field resides.   
isEqualTo |  Checks whether the uniface.Field object is the same as another uniface.Field object.  
  
Table 2. Data Manipulation Functions Function |  Description  
---|---  
focus() |  Gives focus to the field. (HTML widgets only)  
hasFocus |  Returns true  if the has focus. (HTML widgets only)  
getValue |  Returns the field's value.  
setValue |  Sets the field value.  
getProperty |  Returns the value of one of the field's properties.  
setProperty |  Sets the value of one of the field's properties.  
[clearProperty](jsUniface_clearProperty.md "Restores the initial value of the specified property.") |  Restores the initial value of the specified property.   
getProperties |  Returns all of the field's properties as a JavaScript object.  
setProperties |  Sets several field properties.  
[clearProperties](jsUniface_clearProperties.md "Restores the initial widget properties of the Uniface data object.") |  Restores the initial widget properties of the field or occurrence.  
getValrep |  Returns the field's ValRep lis as a JavaScript object.  
setValrep |  Sets the field's ValRep list.  
getValrepArray |  Returns the field's ValRep lis as a JavaScript array  
setValrepArray |  Sets the field's ValRep list using a JavaScript array.  
getSyntaxProperty |  Returns the value of one of the field's syntax properties.  
setSyntaxProperty |  Sets the value of one of the field's syntax properties.  
[clearSyntaxProperty](jsUniface_clearSyntaxProperty.md "Restores the initial value of the specified syntax property.") |  Restores the initial value of the specified syntax property.  
getSyntaxProperties |  Returns all of the field's syntax properties as a JavaScript object.  
setSyntaxProperties |  Sets several field syntax properties.  
[clearSyntaxProperties](jsUniface_clearSyntaxProperties.md "Restores the initial values of a field's syntax properties.") |  Restores the initial values of a field's syntax properties.  
getDeclarativeSyntax |  Returns a Javascript object containing the declarative syntax of the field, with fields describing the syntax.  
getError |  Returns a uniface.SyntaxError object representing a field syntax error. For more information, see uniface.SyntaxError.  
  
## Example: Addressing and Manipulating a Field

The following example obtains a field object (AMOUNT), conditionally changes its value, and sets a display property. 

     var vInstance = uniface.getInstance("MUSICORDER");![Reference to callout number 1](../images/zzCallout1.png)
    if (vInstance != null) {
      var cartEnt = vInstance.getEntity("CART.MUSICSHOP");![Reference to callout number 2](../images/zzCallout2.png)
      if (cartEnt != null) {
        // Get the CART occurrence (there should be only one).
        var cartOcc = cartEnt.getOccurrence(0); ![Reference to callout number 3](../images/zzCallout3.png)
        if (cartOcc != null) {
          // Get the first item in the Cart
          var itemEnt = cartOcc.getEntity("CART_ITEM.MUSICSHOP"); ![Reference to callout number 4](../images/zzCallout4.png)
          if (itemEnt != null) {
            var itemOcc = itemEnt.getOccurrence(0); ![Reference to callout number 5](../images/zzCallout5.png)
            if (itemOcc != null) {
              var quantityFld = itemOcc.getField("AMOUNT.CART_ITEM.MUSICSHOP"); ![Reference to callout number 6](../images/zzCallout6.png)
              if (quantityFld != null) {
                var quantity = new Number(quantityFld.getValue());![Reference to callout number 8](../images/zzCallout8.png)
                if (quantity > 5) {
                  quantityFld.setValue("5");  // Five suffices...
                  quantityFld.setProperty("style:color", "red"); // To make the user aware ![Reference to callout number 9](../images/zzCallout9.png)
                }
              }
            }
          }
        }
      }
    }

![Callout number 1](../images/zzCallout1.png)|  Get an instance of the DSP MUSICORDER.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Get the top-level entity CART.MUSICSHOP.  
![Callout number 3](../images/zzCallout3.png)|  Get the occurrence of CART.MUSICSHOP.  
![Callout number 4](../images/zzCallout4.png)|  Get the child entity CART_ITEM.MUSICSHOP.  
![Callout number 5](../images/zzCallout5.png)|  Get the first occurrence of CART_ITEM.MUSICSHOP.  
![Callout number 6](../images/zzCallout6.png)|  Get the field AMOUNT.CART_ITEM  
![Callout number 7](../images/zzCallout7.png)|  Get the value of AMOUNT.CART_ITEM  
![Callout number 8](../images/zzCallout8.png)|  If the value is more than 5, change the value to 5.  
![Callout number 9](../images/zzCallout9.png)|  Set the color property to red to highlight the change.