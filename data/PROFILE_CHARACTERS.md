[📋 Table of Contents](../toc.md)

---

# Retrieve Profile Characters

A retrieve profile is used to control the scope of the data to be retrieved from the database. It consists of one or more values for one or more fields in an entity, often containing profile characters. In essence, a retrieve profile is a search query.

This table lists the profile characters supported by Uniface.

Table 1. Profile characters Character  |  Meaning   
---|---  
GOLD *  |  Match 0 through n characters of a string, whether they are printable or not. Cannot be used to match numeric values.   
GOLD ?  |  Match any single character in a string, whether it is printable or not. Cannot be used to match numeric values.   
GOLD =  |  Equals (if used without a qualifier: "is null").   
GOLD < |  Less than   
GOLD > |  Greater than   
GOLD !  |  Logical NOT   
GOLD & |  Logical AND   
GOLD |  GOLD ; |  Logical OR  ![Note icon](../images/note_icon.gif)Note: When GOLD ; is used as a profile character, it is treated as a logical OR, not as a list separator.