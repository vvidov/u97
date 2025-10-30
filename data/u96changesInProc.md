[📋 Table of Contents](../toc.md)

---

# Uniface 9.6: Changes in Proc

New Proc instructions have been added and existing Proc has been enhanced. 

Table 1. New Proc Instructions Proc |  Description |  Introduced in  
---|---|---  
[jsonToStruct](jsonToStruct.md "Convert a JSON text to a Struct.") [structToJson](structToJson.md "Convert a Struct to a JSON text, as an object or an array.") |  The Struct functionality has been extended to support conversion to and from JSON streams. Two new Proc statements have been addedstructToJson and jsonToStruct |  9.6.04  
[structToXml /schema](structToXml_schema..md "Convert a Struct to XML using a schema.") |  Convert a Struct to XML using a schema |  9.6.01  
[$fieldhandle](fieldhandle.md "Return a partner handle to the widget that is currently bound to the specified field of the current occurrence.") |  Return the handle of the requested field.  |  9.6.01  
[$signatureproperties](signatureproperties.md "Dynamically set the signature properties \(also known as connector options\) for a Uniface URB connector, or retrieve those that have been dynamically set. Supported only by the SOAP U2.0 connector.") |  It is now possible to dynamically set the endpoint URL of a web service. The $signatureproperties enables you to set SOAP U2.0 connector options in Proc. A new svc connector option defines the endpoint for a SOAP web service. |  9.6.04  
[$widgetoperation](widgetoperation.md "Activates a widget operation of the references widget.") |  Execute the specified widget operation or JavaScript operation via the field handle. Only available for HTML widgets. |  9.6.01  
#pragma |  Provides a specific instruction to the compiler. Currently, the only supported instruction is fsyntaxoverride, which instructs the compiler to allow the field syntax in a subtype entity to override that defined in its supertype. |  9.6.05 X502  
  
Table 2. Changed Proc Instructions  Proc  |  Description  |    
---|---|---  
[componentToStruct](componentToStruct.md "Place component data in a Struct.") and [structToComponent](structToComponent.md "Converts data from a Struct or collection of Structs into the entities and occurrences in the component.") |  Structs can now be used in the reconnect process.  componentToStruct features new switches (/notags, /reconnectTags, and /firetriggers) that enable you to fine-tune the tags that are generated and to fire pre- and post-processing triggers.  structToComponent now recognizes occurrence metadata tags, and the new /firetriggers switch enables you to fire pre- and post-processing triggers.  |  9.6.06  
[filedump](filedump.md "Copy the contents of the source object to the specified file.") and [lfiledump](lfiledump.md "Copy the contents of the source object to the specified file on the local file system, ignoring file redirections that might occur in the assignment file.") |  The filedump and lfiledump have been enhanced with a /nobom qualifier so that Unicode files can be written without a Unicode byte order mark (BOM) |  9.6.04  
[scope](scope.md "Declares the scope block, which specifies the data that is to be included in a DSP request-response exchange.") |  The scope block now supports dynamic scoping, enabling DSP instances that are dynamically created to be included in the scope of an operation or trigger.  |  9.6.01  
[newinstance](newinstance.md "Creates a new instance of a component.") |  The InstanceProperties argument of newinstance can now include properties for the new popup window |  9.6.01  
[params](params.md "Define the parameter block for an operation, entry, or global Proc.") |  Struct parameters can now be passed to public operations. The default behavior is to pass Struct parameters _by reference_ in partner operations and entries, and to pass them _by value_ in public operations. It is possible to override this behavior when declaring the parameters using the byRef or byVal qualifier. |  9.6.02  
[read](read_1.md "Fetch an occurrence of the hitlist.") |  The read statement now supports the offset option, specifying the number of records to be skipped before data reading starts. The offset option can only be used when the database has a data paging mechanism and the Uniface database connector supports it.  |  9.6.01  
[reconnect](reconnect.md "Reconnect data loaded from a disconnected record set \(XML, JSON, or Struct\) with the occurrences in a database or component.") and [retrieve/reconnect](retrieve_reconnect.md "Reconnect data loaded from a disconnected records set \(XML, JSON, or Struct\) with the occurrences in a database or component.") |  The reconnect and retrieve/reconnect commands can now reconnect data in Structs.  |  9.6.06  
[return](return.md "Exit from the Proc module, optionally returning a value to $status.") |  If the return statement specifies an expression, it can evaluate to any data type, not just numeric. ![Note icon](../images/note_icon.gif)Note: To make use of this change in behavior, you must recompile your Proc code.  |  9.6.02  
[$collSize](collsize.md "Get the number of Struct nodes in the collection.") |  The $collsize Struct function can now return a value of 0. |  9.6.02  
[$encode](encode.md "Encrypt data, sign messages with digital signatures, or convert data from one encoding scheme to another.") and [$decode](decode.md "Decrypt or decode data, or verify a message by means of a digital signature.") |  The $encode and $decode Proc functions are now supported on the Alpha VMS.  |  9.6.02, X201  
[$entityproperties](entityproperties.md "Return or set the current widget properties of an entity."), [$CurEntProperties](CurEntProperties.md "Sets properties for an inner entity within the current occurrence of its parent entity."), and [$occproperties](occproperties.md "Return or set the properties of an occurrence.") |  You can now use $entityproperties, $CurEntProperties, $occproperties to get and set the widget properties of entities and occurrences in Dynamic Server Pages. Entities and occurrences support the same properties as the AttributesOnly widget. |  9.6.06  
[$number](number.md "Return the value of the numeric part of a string.") |  If the input is a Numeric or Float with value "", $number returns "". |  9.6.01, X012  
[$occproperties](occproperties.md "Return or set the properties of an occurrence.") |  Dynamically controls the appearance of occurrences in the DSP.  |  9.6.01  
[$oprsys](oprsys.md "Return a mnemonic for the operating system used by Uniface.") |  New OS codes added: M for Windows 8, and N for Windows Server 2012 |  9.6.01, X102  
[$paintedfieldproperties](paintedfieldproperties.md "Return or set the position and size for a specific instance of a field widget.") |  Changes made by $paintedfieldproperties remain in effect until the form is reopened. |  9.6.01, X104  
[$setting](setting.md "Retrieve, add, or change configuration settings. Depending on the platform, settings may be stored initialization files, assignment files, environment variables, logicals, data areas, or the Windows Registry.") |  The $setting function can also be used to address settings in the assignment file. |  9.6.03, X301  
[$widgetoperation](widgetoperation.md "Activates a widget operation of the references widget.") |  When calling a JavaScript function in the HTML widget with parameters, the data is mapped and translated to a JavaScript data type.  When called with an empty string, error -1113 is returned instead of -1122.  |  9.6.02  

**Related Information**  

[Uniface 9.5: Changes in Proc](u95changesInProc.md "New Proc instructions have been added and existing Proc has been enhanced.")

[Uniface 9.4: Changes in Proc](u94changesInProc.md "New Proc instructions have been added and existing Proc has been enhanced.")

[Uniface 9.3: Changes in Proc](u93changesInProc.md "New Proc instructions have been added and existing Proc has been enhanced.")

[Uniface 9.2: Changes in Proc](u9201changesInProc.md "New Proc instructions have been added, existing Proc has been enhanced, and some Proc has been deprecated.")

[Uniface 9.1: Changes in Proc](ChangesInProc9101.md "New Proc instructions have been added, existing Proc has been enhanced, and some Proc has been deprecated.")

[Uniface 9.1: Deprecated Proc](DeprecatedProc9101.md "Proc instructions that Uniface intends to discontinue are labeled Deprecated. Deprecated Proc is still supported, but the level of support depends on the reason it is deprecated. Proc can be deprecated if it is based on an obsolete concept or uses old syntax.")