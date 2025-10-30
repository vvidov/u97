[📋 Table of Contents](../toc.md)

---

# Message Level 128: All Calls to Global Objects and Descriptors

These messages record all calls for global objects and descriptors, whether thay are stored in UAR files, URR and DOL files, or in database tables UOBJ, ULANA, and USYSANA. 

![Note icon](../images/note_icon.gif)Note:  This message level quickly builds a very large message frame. 

## Calls to UARs

When calling for objects in a UAR, the messages show which UAR file is opened, which objects are obtained from which source, and which objects could not be found. 

## Calls to Global Objects

When calling for global objects, the message identifies the target object and shows where it was located: 

Object: type = Code, lang = Language, lib = Library, id = Name;Location. 

Table 1. Object Type Codes  Code  |  Object type   
---|---  
C |  Panel.   
D |  Device translation table.   
I |  Glyph.   
M |  Message, help text, or language setup.   
P |  Global Proc or global variable.   
T |  Keyboard translation table.   
U |  Menu bar or menu item.   
  
## Calls to URR Files (Classic Deployment Only)

These messages are issued by both the URR build utility and by calls to URR files. 

  * For calls to a URR file, the messages show which URR file is opened, which descriptors are obtained from which source, and which descriptors could not be found. 

  * For the results of the URR file building utility (/urr for classic deployment). /urr messages show which component descriptors are placed into the URR file, and from where they were retrieved.