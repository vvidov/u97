[📋 Table of Contents](../toc.md)

---

# display

Presents the form on the screen as display-only. 

display{/menu}{LitFieldName} 

## Switches

/menuactivates the <Menu> trigger at field, entity, form, or application level (the one at the lowest level that contains Proc code) when the form appears.

## Parameters

LitFieldNameliteral name of the field in which to position the cursor; do not enclose the name in double quotation marks ("). The cursor is positioned in the field named.

If LitFieldName is omitted or is not painted on the form, the cursor is positioned on the first painted field (that is, in the field nearest the top left corner of the form). 

## Return Values

Table 1. Values Returned in $status Value  |  Meaning   
---|---  
10  |  The user used ^QUIT to leave the form that was started with display.   
9  |  The user used ^ACCEPT to leave the form that was started with display.   
0  |  Success.   
-16  |  The application is running in batch mode. Use a test on $batch to avoid this.   
  
Table 2. Values commonly returned by $procerror following $display Value  |  Error constant  |  Meaning   
---|---|---  
-33  |  <UGENERR_BATCH_ONLY> |  Statement not allowed in batch mode. Use a test on $batch to avoid this.   
-1401  |  <UPROCERR_PROMPT> |  Prompted field not valid.   
-1402  |  <UPROCERR_STATEMENT> |  Statement not allowed in this trigger. The display statement is not in an Execute trigger.   
  
## Use

Allowed only in the Execute trigger of form components. 

## Description

The display statement presents the current form as display-only. Data in the form cannot be modified. (You can also use newinstance with the instance property DISPLAY=TRUE or run/display to start a form in display-only mode.) 

The following example shows how to use the display statement: 

    ; trigger: Execute
    
    CUST_NBR = $1
    retrieve
    message "%%$hits customers match search profile"
    display CUSTNAME

**Related Information**  

edit

run

[$batch](batch.md "Return or set the batch mode indicator.")