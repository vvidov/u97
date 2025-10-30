[📋 Table of Contents](../toc.md)

---

# Defining Popup Forms

Use the Window Type and other component instance properties to define a popup form.

For more information, see Window Type and Popup Window.

  * To define a popup form, set the Window Type property to Popup. You can do this in the Window Properties of the form, or in Proc when creating the component instance.

For example, a form with the following code defines a popup form in the default position. (The Background Color of the popup form is Info.)
        
        ;DETAIL trigger of FLD1
        newinstance "DETAIL_FRM", "popup", "windowtype=popup"
        activate "popup"

By default, the popup form is positioned below the FLD1 field, starting from the bottom left corner. 

![Popup Form in Default position](../images/popupFormBasic.png)
  * To change the position of the popup form, set the Position window property. This can only be done in Proc.

For example, the following code changes the anchor point for the popup window to the bottom right corner, and displays to below and to the left of that corner:
        
        ;DETAIL trigger of FLD1
        newinstance DETAIL_FRM, "popup", "windowtype=popup;position=BOTTOMRIGHT_DOWNLEFT"
        activate "popup"

![Popup form with position bottomright_downleft](../images/popupFormPosition.png)
  * Optionally, set other properties of the popup window. You can do this in the Window Properties of the form, and in Proc when creating the component instance.

In this example, DETAIL_FRM is a normal form with the Caption and Close properties set to true. When displayed as a popup form, these properties are ignored by default. However, they are applied when InheritWinProps is true. 
        
        ;DETAIL trigger of FLD1
        newinstance DETAIL_FRM, "popup", "windowtype=popup;InheritWinProps=true;position=BOTTOMRIGHT_UPRIGHT"
        activate "popup"

![Popup form with inherited properties](../images/popupFormInheritWinProps.png)

For more information, see InheritWinProps and [Auto Close](AutoClose.md "Property of a popup form instance that determines what happens when it loses input focus. It may be automatically closed and the Quit or Accept trigger fired, or it may stay open and be explicitly closed.").

  * To refine the position of the popup form, so that it can be displayed from a specific point inside or outside the widget. set the PopupRect widget property. This can only be done in Proc using the $fieldproperties function.

For example, the following code defines a rectangle of 100 by 10 pixels, starting 4 characters to the right and 1 character down from the upper left corner of the field. 
        
        ;DETAIL trigger of FLD1
        newinstance DETAIL_FRM, "popup", "windowtype=popup"
        $fieldproperties(FLD1) = "popuprect=4,1,100px,10px"
        activate "popup"

![Popup form for popup rectangle](../images/popupRect.png)

**Related Information**  

Popup Forms