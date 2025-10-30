[📋 Table of Contents](../toc.md)

---

# Cursor Video

Specify whether the field is highlighted when it is active. Not valid in character mode.

  * If selected, the active field is highlighted (Default). 

  * If cleared, the active field is not highlighted and the NAV field layout code is applied. 

The attributes used to highlight the field are defined by the $ACTIVE_FIELD assignment setting. For example, to highlight the active field with the system highlight color, use the HLT attribute: 

     $ACTIVE_FIELD = HLT

![Note icon](../images/note_icon.gif)Note: If $ACTIVE_FIELD is not present in the assignment file, the Cursor Video field layout property has no effect, and the field is not highlighted when it is active. 

**Related Information**  

[$ACTIVE_FIELD](ACTIVE_FIELD.md "Set the video attributes for the active field.")