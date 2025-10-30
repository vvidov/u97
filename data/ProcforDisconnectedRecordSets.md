[📋 Table of Contents](../toc.md)

---

# Proc for Disconnected Record Sets

Uniface supports XML, JSON, and Uniface Structs for disconnected record sets and provides specialized Proc instructions for saving, loading, reconnecting and querying data from disconnected record sets.

Table 1. Proc for Disconnected Record Sets  Command  |  Purpose   
---|---  
XML: xmlsave and xmlload JSON: websave andwebload Struts: [componentToStruct](componentToStruct.md "Place component data in a Struct.") and structToComponent |  Save data to a disconnected data set, and load it into a component  
reconnect or retrieve/reconnect |  Reconnect data that has been loaded from a disconnected record set with the data already in the component,   
[$occstatus](occstatus.md "Return or set the reconnect status for each disconnected occurrence in a component.")  
[$occcrc](occcrc.md "Set or return the CRC checksum of an occurrence.")  
[$occdel](occdel.md "Return the removal status of an occurrence.")  
[$occmod](occmod.md "Return the modification status of an occurrence.")  
[$occproperties](occproperties.md "Return or set the properties of an occurrence.")  
[$storetype](storetype.md "Return the type of update for the current occurrence.") |  Set or query the value of reconnect properties