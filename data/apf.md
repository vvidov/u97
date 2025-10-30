[📋 Table of Contents](../toc.md)

---

# /apf

Append to output file.

/apf

## Used With

[/cpy](cpy.md "Copy data from one DBMS to another.")

## Description

When the Target of /cpy is an XML file, use the /apf subswitch to append the current information to the file specified (instead of overwriting the file). 

![Caution icon](../images/caution_icon.jpg)Caution:

It is not possible to append data to a file that is larger than 2 GB.

![Note icon](../images/note_icon.gif)Note: Appending data to the end of an XML file can take considerable time.