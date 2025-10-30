[📋 Table of Contents](../toc.md)

---

# Example: Using Client State for Data Paging

This examples demonstrates one approach to implementing a data paging mechanism in a web application, when it is not possible to use the offset option of the read statement.

This example implements a data paging mechanism that allows the user to:

  * Navigate through the set of data using First, Previous, and Next buttons. There is no Last button, because there is no reasonable way to calculate this without retrieving the entire data set, which is undesirable.

  * Specify the page size (in the PAGESIZE field). The page size is used to calculate the offset.

Component variables are used to maintain the page state information needed to navigate through data pages. The following component variables are used to hold the retrieve profile, sort order, and direction used in constructing the read statement and ordering the results: 

  * $paging_direction$holds the navigation direction; "FIRST" | "NEXT" | "PREV"

  * $u_condition$retrieve profile for ID, which is the primary key

  * $order_by$sort order for ID; by default, it is ascending

  * $FirstOfPage$ and $LastOfPage$ID of the first and last records on the page, respectively

For simplicity, no user search profiles are includedthe data is retrieved using the ID field (the primary key), and ordered by ID in ascending order. The Proc code is also simplified.

## Detail Triggers of Navigation Buttons

The Detail trigger of each navigation button sets the calls the component variable $paging_direction$ and calls the lpRetrieve module. For example:

     ;Detail trigger of button FIRST
    public web
    $paging_direction$ = "FIRST"

## lpRetrieve Module

The lpRetrieve Proc module centralizes the processing required for retrieving each page of records. For each navigation button, it sets the retrieve profile, and ensures that the data is correctly ordered, before issuing the retrieve command which fires the Read trigger of the entity.

     entry lpRetrieve
      clear/e "<$entname>"
      selectcase $paging_direction$ ;"FIRST" | "NEXT" | "PREV"  
      case "FIRST"
        ; Retrieve first page of hits in ascending order
        $u_condition$ = ""              ![Reference to callout number 1](../images/zzCallout1.png)
        $order_by$ = "ITEMID"           ![Reference to callout number 2](../images/zzCallout2.png)
        retrieve/e "<$entname>"         ![Reference to callout number 3](../images/zzCallout3.png)
        setocc "<$entname>", -1         ![Reference to callout number 4](../images/zzCallout4.png)
      case "NEXT"
        ; Retrieve next page of hits after current page in ascending order
        setocc "<$entname>", -1         ![Reference to callout number 5](../images/zzCallout5.png)
        $LastOfPage$  = ITEMID          ![Reference to callout number 6](../images/zzCallout6.png)
        $u_condition$ = "(ITEMID > %%"%%$LastOfPage$%%%%%")" ![Reference to callout number 1](../images/zzCallout1.png)
        $order_by$    = "ITEMID"        ![Reference to callout number 2](../images/zzCallout2.png) 
        retrieve/e "<$entname>"         ![Reference to callout number 3](../images/zzCallout3.png)
        setocc "<$entname>", -1         ![Reference to callout number 4](../images/zzCallout4.png)
      case "PREV"
        ; Retrieve previous page of hits before current page in descending order 
        ; and then reverse order of hits
        setocc "<$entname>", 1          ![Reference to callout number 8](../images/zzCallout8.png)
        $FirstOfPage$ = ITEMID          ![Reference to callout number 9](../images/zzCallout9.png)
        $u_condition$ = "(ITEMID <  %%"%%$FirstOfPage$%%%%%")" ![Reference to callout number 1](../images/zzCallout1.png)
        $order_by$    = "ITEMID desc"   ![Reference to callout number 11](../images/zzCallout11.png)
        retrieve/e "<$entname>"         ![Reference to callout number 10](../images/zzCallout10.png)
        setocc "<$entname>", -1         ![Reference to callout number 4](../images/zzCallout4.png)
        sort/e "<$entname>", "ITEMID:a" ![Reference to callout number 12](../images/zzCallout12.png)
      endselectcase
      return 0
    end

![Callout number 1](../images/zzCallout1.png)|  Set the retrieve profile for retrieving data, ...  
---|---  
![Callout number 2](../images/zzCallout2.png)|  ...sorted in ascending order.  
![Callout number 3](../images/zzCallout3.png)|  Retrieve the matching results (see read trigger).  
![Callout number 4](../images/zzCallout4.png)|  Get all hits of page (see read trigger).  
![Callout number 5](../images/zzCallout5.png)|  Go to the last hit of the current page...  
![Callout number 6](../images/zzCallout6.png)|  ...remember it.  
![Callout number 7](../images/zzCallout7.png)|  Retrieve hits after the last hit of the current page...  
![Callout number 8](../images/zzCallout8.png)|  Go to the first hit of current page...  
![Callout number 9](../images/zzCallout9.png)|  ...remember it.  
![Callout number 10](../images/zzCallout10.png)|  Retrieve hits before the first hit of the current page  
![Callout number 11](../images/zzCallout11.png)|  ...in descending order  
![Callout number 12](../images/zzCallout12.png)|  Reverse the order of hits for presentation  
  
## Read Trigger

The Read trigger is fired in response to the retrieve and reconnect statements. In this example, the lpRetrieve Proc module contains the retrieve statements that fire the Read trigger. The $paging_direction$ variable is set by the Detail trigger of each navigation button, which then calls the lpRetrieve module.

     ;READ trigger ![Reference to callout number 1](../images/zzCallout1.png)
    selectcase $paging_direction$ ; set by the Detail trigger of navigation buttons
    case "FIRST", "NEXT", "PREV" 
      if ($u_condition$ = "") ![Reference to callout number 2](../images/zzCallout2.png)
        read options "maxhits=%%PAGESIZE%%%" order by $order_by$ ![Reference to callout number 3](../images/zzCallout3.png)
      else
        read options "maxhits=%%PAGESIZE%%%" u_condition ($u_condition$) order by $order_by$ ![Reference to callout number 4](../images/zzCallout4.png)
      endif
    
    elsecase
      read  ; Used by the reconnect
    
    endselectcase

![Callout number 1](../images/zzCallout1.png)|  The Read trigger is fired as a result of a navigation action  
---|---  
![Callout number 2](../images/zzCallout2.png)|  If retrieve profile is empty (for First page)   
![Callout number 3](../images/zzCallout3.png)|  read the data and order it by the specified Order by profile, in this case ID ascending.  
![Callout number 4](../images/zzCallout4.png)|  Otherwise, use the specified retrieve profile to read the data and sequence it according the Order by profile. In this case, the Order by profile may vary, depending on the paging direction.  

**Related Information**  

[Example: Using Database Data Paging](DataPagingOffsetExample.md "This examples demonstrates the use of the read statement's offset option and other arguments to implement a data paging mechanism in a web application.")