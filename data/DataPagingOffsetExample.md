[📋 Table of Contents](../toc.md)

---

# Example: Using Database Data Paging 

This examples demonstrates the use of the read statement's offset option and other arguments to implement a data paging mechanism in a web application.

The example implements a data paging mechanism that allows the user to:

  * Navigate through the set of data using First, Previous, Next, and Last buttons. 

  * Specify the page size (in the PAGESIZE field). The page size is used to calculate the offset.

For simplicity, no user search profiles are includedthe data is retrieved using the ID field (the primary key), and ordered by ID in ascending order. 

## Detail Triggers

The Detail trigger of each navigation button sets the value of the PAGENUM.CONTROL field and calls the lpRetrieve Proc module. 

     ;Detail trigger of button First
    public web
    PAGENUM.CONTROL = 0 ![Reference to callout number 1](../images/zzCallout1.png)
    call lpRetrieve

     ;Detail trigger of button Next
    public web
    PAGENUM.CONTROL = PAGENUM.CONTROL+1 ![Reference to callout number 2](../images/zzCallout2.png)
    call lpRetrieve

     ;Detail trigger of button Prev
    public web
    PAGENUM.CONTROL = PAGENUM.CONTROL -1 ![Reference to callout number 3](../images/zzCallout3.png)
    call lpRetrieve

     ;Detail trigger of button Last
    public web
    PAGENUM.CONTROL = -1 ![Reference to callout number 4](../images/zzCallout4.png)
    retrieve/e "<$entname>

![Callout number 1](../images/zzCallout1.png)|  For the FIRST button, the page number is set to 0  
---|---  
![Callout number 2](../images/zzCallout2.png)|  For the NEXT button, the page number is incremented by 1  
![Callout number 3](../images/zzCallout3.png)|  For the PREV button, the page number is decreased by 1  
![Callout number 4](../images/zzCallout4.png)|  For the LAST button, the page number is set to -1. The total number of pages is unknown, so -1 indicates the last page.  
  
## lpRetrieve

The lpRetrieve module centralizes the retrieve action for all buttons, and provides extra processing for the last page.

     entry lRetrieve
    variables
      numeric vTotalRec
    endvariables
    
    ; If the last page is requested, calculate the page number
    if (PAGENUM.CONTROL = -1)  ![Reference to callout number 1](../images/zzCallout1.png)
      ;Calculate the total number of pages 
      selectdb count(ID) from "<$entname>"  to vTotalRec ![Reference to callout number 2](../images/zzCallout2.png)
      vTotalRec = vTotalRec / PAGESIZE.CONTROL ![Reference to callout number 3](../images/zzCallout3.png)
      ; Set the page number 
      vTotalRec -= 1
      PAGENUM.CONTROL = vTotalRec[trunc]
    endif
    ;retrieve the data, thereby executing the Read trigger
    clear/e "<$entname>"
    retrieve/e "<$entname>" ![Reference to callout number 5](../images/zzCallout5.png)
    
    end ;lRetrieve

![Callout number 1](../images/zzCallout1.png)|  If the last page has been requested ($vPageNum$ = -1),   
---|---  
![Callout number 2](../images/zzCallout2.png)|  use selectdb to count the number of records   
![Callout number 3](../images/zzCallout3.png)|  and calculate what the actual page number is. This is needed to go to the previous page. Rounding the number ensures that the number is an integer.  
![Callout number 4](../images/zzCallout4.png)|  but can result in a last page that is too high. If this is the case, decrease the page number by 1.   
![Callout number 5](../images/zzCallout5.png)|  Retrieve the data, thereby firing the Rear trigger of the entity.  
  
## Read trigger

The entity's Read trigger is fired by retrieve statement, located in the local Proc module lpRetrieve.

     ;READ trigger 
    variables
      numeric vOffset
    endvariables
    
     vOffset = $vPageNum$ * PAGESIZE.CONTROL ![Reference to callout number 1](../images/zzCallout1.png)
     read options "maxhits=%%PAGESIZE.CONTROL%%%;offset=%%vOffset%%%" order by ID ![Reference to callout number 2](../images/zzCallout2.png)

![Callout number 1](../images/zzCallout1.png)|  Calculate the required offset by multiplying the page number by the page size.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Read the data, ordering it in ascending order by ID.  

**Related Information**  

read

Example: Using Client State for Data Paging