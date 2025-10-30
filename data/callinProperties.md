[📋 Table of Contents](../toc.md)

---

# Call-in Properties

Specify which call-in properties to update for a certain signature profile. 

Call-in is available for COM, Java, and TUXEDO.

You need to enter the call-in properties in a nested list format, with GOLD ; as the major delimitor and !; as the nested delimitor.

Implementation | Format of Call-in Properties | Properties  
---|---|---  
COM | COM=PROGID=ProgId!;CLSID=ClassId!;AUTOCLSID=T|F!;USPECID=USpecId ;  | ProgID CLSID [Automatic CLSID Handling](AutomaticCLSIDHandling.md "Indicate whether automatic CLSID handling is used") Identification  
Java | JAV=CLASS=ClassName ;  | Java Class Name  
TUXEDO | TUX=PRIO=Priority!;TIMEOUT=T|F ;  | Priority Timeout