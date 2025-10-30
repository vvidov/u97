[📋 Table of Contents](../toc.md)

---

# Defines

The Defines trigger is the placeholder for the definition of constants. 

Characteristic | Description  
---|---  
Trigger abbreviation| DEFN (component-level), DEFE (entity-level), DEFF (field-level)  
Default Proc| None  
Default action|  None   
Return values| None  
  
## Trigger Activation

The Defines trigger is a container for constants and is never activated. 

## Description

The Defines trigger at component level is where you can define component constants. 

The Defines trigger is the placeholder for the definition of constants, as the following examples demonstrate: 

    #define frmEntity = firstOuterMostEntity

    #comment Session Service for processing a request

    #define mySessionService =

    #comment DTD for defining the format of the XML data to be interchanged with the Session Service.

    #comment The DTD must be defined as dtdName.modelName, uppercased and fully qualified

    #comment for example:

    #define myDtd = CUSTOMERDTD.MYMODEL

**Related Information**  

[Constants](CONSTANTS.md "Use a constant to refer to a value or message in your Proc code to improve its readability.")