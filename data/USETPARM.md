[📋 Table of Contents](../toc.md)

---

# usetparm

Set the value of a Proc function. 

long usetparm (short code, unsigned char* value, unsigned char* param);

## Parameters

  * codenumeric code identifying the Proc function, as given in the table below

  * valuevalue, in string format, to be assigned to the Proc function

  * paramparameter to the Proc function. Specify zero or an empty string if the function has no parameter.

## Return Values

  * 0Success 

  * -1An error occurred, for example, the specified field or entity does not exist

## Use

Library yrtl

## Description

usetparm sets the Proc function identified by code to the value value. If the Proc function expects a numeric value, value should be the string representation of that value. If the Proc function requires a parameter (typically a field or entity name), that name should be passed in param in uppercase characters. 

The following table lists the Proc functions, in alphabetical order, that can be used with usetparm. These functions are a subset of those that can be accessed with usysparm. For a numerically sorted list of Proc functions, see the 3GL function usysparm tables.

Table 1. Functions Accessible via usetparm Function  |  Code  |  Param   
---|---|---  
$batch |  18  |   
$check |  4004  |   
$disable |  4003  |   
$fieldcheck |  3003  |  {Field{.Entity}}   
$fieldproperties |  3011  |  {Field{.Entity}}   
$fieldvalrep |  3010  |  {Field{.Entity}}   
$formmod |  1001  |   
$formtitle |  1006  |   
$hide |  4002  |   
$instancemod |  7005  |   
$ioprint |  3  |   
$keyboard |  4  |   
$language |  6  |   
$occcheck |  2010  |  {Entity}   
$prompt |  1004  |   
$properties |  3009  |  {Field{.Entity}}   
$valrep |  3008  |  {Field{.Entity}}   
$variation |  5  |   
  
For more information on Proc functions, see [Proc: Functions](Proc_functions_IS.md). 

The following code uses usetparm to set the value of $ioprint to 255, and to set the $fieldcheck function TRUE for the field CODE.LEDGER.

    #include <h3gl.h>
    EXPORT void setstuff ()
    {
    (void)usetparm(3,"255",0); /* Set $ioprint to 255 */
    (void)usetparm(3003,"1","CODE.LEDGER"); /* Set $fieldcheck TRUE */
    /* for field CODE.LEDGER */
    }

**Related Information**  

usysparm