[📋 Table of Contents](../toc.md)

---

# xmlload

Load data from an XML stream into a component. 

xmlload{/incldefmap}{/noprofile} XmlSource, DTDName{, DTDMapping} 

## Switches

  * /incldefmapinstructs xmlload to use the default DTD mapping defined in the DTD Editor. 

  * /noprofileescape sequences for profile characters and subfield separators are not converted to the corresponding profile character of subfield separator during xmlload. 

## Parameters

  * XmlSourcefield, variable, or parameter containing the XML stream. 

  * DTDNameDTD used to validate the XML stream. 

DTDName literal string, variable, or constant using the following format: 

{DTD:}Name.Model

    * DTD:specifies that the XML stream is defined using a DTD (this is to ensure compatibility with future developments in the XML standard). 

    * Namename of the DTD as specified in the application model. 

    * Modelname of the DTD's application model. 

  * DTDMappingUniface list mapping elements to field names. 

For more information, see [Mapping Between Uniface and XML Streams](Default_DTD_mapping_and_mapping_defined_on_a_component.md "Uniface field and entity names can be mapped to elements in XML streams. This enables Uniface to transport values between XML streams and component fields. Default mappings can be defined for the application model and local mappings can be made for component data."). 

## Return Values

Table 1. Values returned in $status  Value  |  Meaning   
---|---  
<0  |  An error occurred. $procerror contains the exact error.   
0  |  XML stream successfully loaded  
>0  |  XML stream loaded, but could not find all the field and entity names specified in the default and local mappings. For each field not found, $status is incremented by 1. More information is available in the message frame if the assignment setting $TEST_MODE_COMPONENTS is set.   
  
Table 2. Values commonly returned by $procerror for xmlload Value  |  Error constant  |  Meaning   
---|---|---  
-1500  |  <UXMLERR_DTD_NOTFOUND> |  A DTD could not be located.   
-1501  |  <UXMLERR_DTD_INVALID> |  There is a syntax error in the DTD.   
-1502  |  <UXMLERR_GENERATION> |  An error occurred during generation of an XML stream.   
-1503  |  <UXMLERR_PARSE> |  An error occurred during parsing of an XML stream.   
  
## Use

Allowed in all Uniface component types.

## Description

xmlload transfers data from an XML stream into a component. The data is loaded directly into the component's data structure. xmlload does not interpret or initiate validation of data, so the data loaded by xmlload can include duplicates of occurrences already within the component, as well as occurrences marked for deletion. 

All occurrences loaded from an XML stream (including occurrences marked for deletion) are displayed on forms and accessible in Proc. 

![Note icon](../images/note_icon.gif)Note: The value of a boilerplate or control field cannot be loaded when using XMLLOAD. Only fields of the type database or non-database are allowed in XML streams.

## Reconnect Loaded Data

After every xmlload statement, you should use a reconnect statement to reconnect the loaded data with the data in the component and the database (if connected). reconnect removes duplicates of occurrences, removes occurrences marked for deletion from the component, and sets the appropriate modification flags. For more information, see [Reconnect Process](Reconnect_process.md "The reconnect process merges data in disconnected occurrences with data in the component, and resolves the state information that is stored in the modification status attributes. It removes duplicates of occurrences, removes occurrences marked for deletion from the component, and sets the appropriate modification flags.").

![Note icon](../images/note_icon.gif)Note:  Use clear before data retrieved from a database is uploaded on the client, so all occurrences have the required initial (unmodified) state.

## Triggers Fired by xmlload

The xmlload statement fires the following triggers that can be used to to customize how an XML stream is loaded into a component: 

  * [Pre Load Occurrence](Pre_Load_Occurrence.md "Process an occurrence before it is loaded from an XML stream into a component.")fired immediately before an occurrence is loaded from an XML stream into a component. The new occurrence is not yet available and cannot be accessed. 

This trigger tunes the execution of xmlload and xmlsave. You can use this trigger to customize the process of loading an XML stream into a component. 

  * [Post Load Occurrence](Post_Load_Occurrence.md "Process an occurrence after it is loaded from an XML stream into a component.")fired immediately after an occurrence is loaded from an XML stream into a component and after all On Error triggers caused by validation errors. The new occurrence is available and can be accessed. For example, use this trigger if an occurrence can be discarded, or the value for a derived field can be calculated. 

The xmlload statement fires the following triggers that can be used to display errors: 

  * [On Error (Entity)](OnError.md "Location for handling entity-level errors.")fired immediately after the occurrence is loaded if the valerr attribute is present in an occurrence element of the XML stream. The new occurrence is available and can be accessed. 

$occproperties returns an associated list of occurrence properties, including the property with id errormsg which contains the the validation error. The validation error can be used to display the error.

  * [On Error (Field)](OnError2.md "Location for handling field-level errors.")fired if the valerr attribute is present in a field element of the XML stream. Is is fired after the occurrence is loaded from the XML stream into the component and after any occurrence-level errors. The data of the field is available and can be accessed. 

$fieldproperties returns an associated list of field instance properties, including the property with id errormsg which contains the the validation error. The validation error can be used to display the error.

## Example: Receiving an XML Stream

The following code shows an operation that receives an XML stream, and loads the data from the XML into the components data structure. 

    operation XMLIN
    ; This operation receives and
    ; reconnects an XML stream.
    
    params
       xmlstream [DTD:ABCDTD.ABC] MYSTREAM : IN
    endparams
    
    clear
    xmlload MYSTREAM, "DTD:ABCDTD.ABC"
    retrieve/reconnect
    ...

**Related Information**  

[Saving and Loading XML Streams](Create_and_send_an_XML_stream.md "You can exchange data between components using XML streams, and reconnect disconnected record sets held in XML streams. The structure of an XML stream is defined by the rules specified in a DTD. The XML stream parameter type allows you to send disconnected record sets between components.")

[Uniface XML Stream Processing](UNIFACE_processing_of_XML_streams.md "Uniface uses the xmlsave and xmlload Proc statements to transfer and convert data \(including validation and modification state\) between Uniface component and XML streams. Attributes determine the state of data in an XML stream. These are defined in the DTD for the XML stream.")

xmlsave

[$occproperties](occproperties.md "Return or set the properties of an occurrence.")