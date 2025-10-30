[📋 Table of Contents](../toc.md)

---

# DeleteAttributes

Delete the specified session attributes.

$webinfo("SESSIONCOMMANDS"), "DeleteAttributes", AttributeList

## Parameters

AttributeListUniface list of one or more session attribute names. The attribute names are user-defined and case-sensitive. If omitted, no attributes are deleted.

## Description

DeleteAttributes is executed on the current session. If the previous ChangeSession command was a CLOSE action, the DeleteAttributes command is ignored.

## Example: Deleting Session Attributes

     ; Create a list of Session attributes
    putitem vAttList, -1, "DATA1"
    putitem vAttList, -1, "Data2"
    
    putitem /id $webinfo ( "SESSIONCOMMANDS" ), "DeleteAttributes", "vAttList"