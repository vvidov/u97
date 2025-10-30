[📋 Table of Contents](../toc.md)

---

# ulistget

Get an item from an item list.

long ulistget (UHACT hList, int option, int index, UCHAR* Id, UCHAR** item);

## Parameters

  * hListhandle to the list, as returned by ulistnew

  * optiontype of item to be retrieved; possible values are:

    * UITEM_OPTION_NONEgets an item by index. You must supply a value for index; the value for Id is ignored.

    * UITEM_OPTION_IDgets an item by ID. You must supply a value for Id; the value for index is ignored.

    * UITEM_OPTION_ID_CASEas UITEM_OPTION_ID, except that the Id is handled in a case-sensitive manner (for example, getting an item with Id "a" does not get an item with Id "A"). 

  * indexindex of the item, if the item is indexed

  * IdID of the item, if the item is associative

  * item contents of the item (Output)

## Return Values

Table 1. Values returned by ulistgetValue | Meaning  
---|---  
0 | Success.   
-165 | The supplied handle hList is not valid.  
-1112 | The value of option is not valid.  
-1203 | The value of id is out of range.  
-1406 | Memory could not be allocated or freed.  
  
## Use

Library ulib

## Description

ulistget gets an item from the specified list. This function is very similar to the Proc command getitem. Because this function returns a pointer by reference, you must free the allocated data after use by calling unifree.

The variable option determines if the item is indexed or associative.

Note that there is no safeguard if you do not provide the expected parameters. For example, if you use UITEM_OPTION_NONE, but fail to supply a value for Id, your program is likely to crash.

It is allowed, although not recommended, to mix indexed and associative items in one list. For example, you can get an item by its index from a list that contains only associative items (but not the other way around).

## Example: ulistget and uuf2list

The following example shows how to retrieve and process a list that was returned as an OUT parameter by a 4GL operation. The operation GETLIST in service TESTSRV is defined as follows:

    operation getlist
    params
    string thelist : out;
    endparams
    
    putitem thelist, -1, "One"
    putitem thelist, -1, "Two"
    putitem thelist, -1, "Three"
    end

The following 3GL code activates service GETLIST, retrieves the indexed list, and loops through the items to print them out.

    #include <h3gl.h>
    #include <stdio.h>
    
    void get_itemlist ()
    {
    UHACT hEnv, hIn; /* Environment and instance handle */
    UHACT hOp; /* Operation handles for OP1 amd OP2 */
    long actStatus, procErr; /* Activation status and procerr */
    UHACT hList; /* Item list handle */
    int i; /* Loop variable */
    UCHAR *pItem;
    
    ueopen(&hEnv); /* Get environment handle */
    /* Instantiate service TESTSVC */
    uinstnew (hEnv, (UCHAR *)"TESTSVC", 0, 0,
    UDEFAULT_COMM_MODE, 0, &hIn, &procErr);
    
    /* Instantiate operation GETLIST */
    uinstopr (hIn, (UCHAR *)"GETLIST", 0, &hOp);
    uopract(hOp, &actStatus, &procErr); /* Activate the operation */
    
    ulistnew(hEnv, &hList); /* Create an item list */
    uuf2list(hOp, 1, hList); /* Get the list data */
    
    i=1;
    /* Loop through list items */
    while ( ulistget(hList, UITEM_OPTION_NONE,
    i, 0, &pItem) == UACT_SUCCESS )
    {
    printf("Item %d = '%s'\n", i, pItem); /* Print out item */
    unifree(hList, pItem); /* Free item data */
    i++;
    }
    
    uinstdel (hIn, 0); /* Destroy instance */
    ufreeh (&hList); /* Free list handle */
    ufreeh (&hOp); /* Free operation handle */
    ufreeh (&hIn); /* Free instance handle */
    ufreeh (&hEnv); /* Free environment handle */
    }

This code prints out:

    Item 1 = 'One'
    Item 2 = 'Two'
    Item 3 = 'Three'

**Related Information**  

ulistnew

uuf2list

[getitem](getitem.md "Copy an item from a list to a field or variable.")