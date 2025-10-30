[📋 Table of Contents](../toc.md)

---

# structToJson

Convert a Struct to a JSON text, as an object or an array.

structToJson {/bmp} {/whitespace}JsonTarget, StructSource

Example: structToJson /whitespace vOutput, vStruct

## Switches

  * /bmpspecify that all characters outside of the Unicode BMP range are escaped in the JSON way: \uXXXX\uYYYY, where XXXX and YYYY are the hexadecimal values of the surrogate pair for the Unicode character that is outside the BMP range. 

  * /whitespacewrite JSON string with additional whitespace for readability, using indentation to indicate levels of nesting. By default, the JSON string is written without extra whitespace; it is included only when inside double quotes. 

## Parameters

  * JsonTarget variable, parameter, or field of type string to hold the returned JSON data 

  * StructSourcevariable, parameter, or non-database field of type struct or any that references the Struct to transform 

## Return Values

If the conversion was successful, the JSON text is returned in JsonTarget. This can then be written to a file using filedump.

Table 2. Values returned in $status Value |  Meaning  
---|---  
0 |  Conversion was successful. However, the JSON produced may not be what is expected if non-fatal errors occurred during conversion. Warnings about such conditions are made available in $procReturnContext  
<0 |  Conversion failed. $procerror contains the exact error.  
  
Table 3. Values Commonly Returned by $procerror Error Number  |  Error Constant  |  Meaning   
---|---|---  
-1905 |  STRUCTERR_INPUT |  Input struct data is not valid. For example, the struct variable may have been declared, but not initialized.   
  
## Return Context

structToJson sets $procReturnContext when it encounters non-fatal errors encountered when transforming the Struct to JSON, such as:

  * Duplicate names of JSON object members

  * Elements of an array that have names. The names are ignored when writing the JSON text.

  * Members of an object that have no name. An empty string is given as a name.

  * jsonClass holds an unknown value

  * Non-scalar Structs that are annotated with jsonDataType

  * A scalar Struct that is tagged as number by cannot be converted to a JSON number. In this case, structToJson falls back to the Uniface data type 

## Use

Allowed in all components

## Description

Use structToJson to convert a Struct to a JSON text. The JsonTarget must be a variable, parameter, or field, so you should use filedump or lfiledump to write the JSON string to a file. 

The top-level Struct must represent a JSON object or array. 

If the root Struct has jsonClass annotation, the value determines whether structToJson transforms the root Struct to a JSON object or an array. It then recursively processes all members of the Struct. 

  * For a JSON object, any member without a name is given the name "", and a warning is placed in $procreturncontext).

  * For a JSON array, any member names are ignored and a warning is placed in $procreturncontext).

If the root Struct does not have a jsonClass tag, the presence of names is used to determine how members at the root level are handled: 

  * If _all_ the members have names, a JSON object is written and the named members are recursively processed. 

  * If at least one of the members at this level does not have a name, a JSON array is written, and the members are recursively processed; the names of members that have a name is ignored.

  * If there are no members, an empty object {} is written. (Only Struct members that are explicitly tagged as null are converted to JSON null).

## Converting Structs to JSON

When preparing a Struct for conversion to JSON, keep the following in mind:

  * You can use $tags to set the jsonClass and jsonDataType annotations for Struct members. For more information, see [Structs for JSON Data](structsForJson.md "You can use the jsonToStruct and structToJson Proc statements to convert complex data from and to JSON.").

  * If jsonClass or jsonDataType holds an unknown value, the Struct member is ignored and a warning is returned in $procReturnContext.

  * structToJson produces JSON escape sequences for GOLD characters, and for the double quote mark ", backslash \, and slash /. For example, GOLD ; is encoded as \u001B , and GOLD ! is encoded as \u0015. Text formatting characters (such as bold, italic, underline, and their combinations) are ignored.

  * The name of a JSON object member is a string, and a string is defined as being Unicode characters and a number of escaping mechanisms enclosed within double quotes. Therefore, object names are treated the same as the valuesin the generated JSON text they are enclosed in double quotes, and escaping is applied for the characters ", \, /, Uniface text formatting characters, and GOLD characters. 

  * Unicode characters outside the BMP region (higher than x10000) do not need to be escaped but 3rd party tools may be limited to UCS-2 (=BMP) and require these characters to be escaped. In this case, you can use the /bmp flag to ensure that all characters outside of the BMP range are correctly escaped

  * The generated JSON is formatted without whitespace and indentation. For example:
        
        {"My JSON text":[1,{"color":"blue"}]}

To generate extra whitespace to make the JSON more readable, use the /whitespace qualifier to produce:
        
        {
            "My JSON text" :
            [
                1,
                {
                    "color" : "blue"
                }
            ]
        }

Table 4. History Version |  Change  
---|---  
9.6.04 |  Introduced  

**Related Information**  

[Structs for JSON Data](structsForJson.md "You can use the jsonToStruct and structToJson Proc statements to convert complex data from and to JSON.")

[jsonToStruct](jsonToStruct.md "Convert a JSON text to a Struct.")

[Transforming Complex Data Using Structs](HandlingComplexDynamicData.md "You can dynamically transform complex data structures, such as XML, JSON, or Uniface component structures, into another format using in-memory data structures called Structs.")

[filedump](filedump.md "Copy the contents of the source object to the specified file.")