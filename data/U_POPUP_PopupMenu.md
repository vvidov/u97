[📋 Table of Contents](../toc.md)

---

# Pop-up Menu

This property specifies a context (popup) menu that is displayed when the user clicks the mouse button on the field, entity, form, or application window. 

Expected Value: |  Menu name. String of up to 32 characters. Supports Unicode.  
---|---  
Default Value: |  None  
  
## Description

If no popup menu is specified for the current object, the popup menu of the parent object is used, if defined. Click the >> button to select the desired menu.

## Applies To

  * [Startup Shells for Client/Server Applications](apsForApplications.md "An application startup shell is the first object that is executed when a Windows or character mode application is started. It determines how the application is initialized and the first form component that is displayed.")
  * [Forms](formComponents.md "Form components provide the user interface for Windows applications. They are always executed on the local client system and can be modal \(form retains focus until it is closed\) or non-modal \(users can switch focus to other forms\). They can also be used for character-based applications.")
  * [Entities](entities.md "An entity defines a logical data aggregation. It usually represents a relational database table, although it is possible to define non-database entities for transient application data. If you define your model correctly, Uniface manages the data according to the relational model, regardless of the DBMS you use.")
  * [Fields](fields.md "Fields belong to entities and represent the columns of a database table. The field definitions enable you to define properties such as the data type and field length. In addition, you can define non-database requirements, such as the default user interface.")

**Related Information**  

[Menu Objects](MENUS_AND_MENU_BARS.md "Uniface provides several types of menu objects to construct menusthe menu bar, drop-down menu, and pop-up menu. Each type of menu contains menu items, which reference another menu or perform an action. Menu items can have icons preceding the menu text, and keyboard shortcuts for fast access.")