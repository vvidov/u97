[📋 Table of Contents](../toc.md)

---

# webload

Loads data from a JSON (Java Object Notation) stream into a component.

webload

## Return Values

Table 1. Values returned in $status  Value  |  Meaning   
---|---  
-259 |  Mismatch between the security hash of a field and the field value. This occurs when the value of a NED field has been modified by the browser or other web user agent.   
<0  |  An error occurred. $procerror contains the exact error.   
0  |  JSON stream successfully loaded  
>0  |  JSON stream loaded, but could not find all the field and entity names specified in the default and local mappings. For each field not found, $status is incremented by 1. More information is available in the message frame if the assignment setting $TEST_MODE_COMPONENTS is set.   
  
## Use

Only for use in dynamic server pages.

## Description

The webload statement transfers data from a JSON stream into a component. The data is loaded from the $webinfo("data") channel directly into the component's data structure. 

webload does not interpret or initiate validation of data, so the data loaded by webload can include duplicates of occurrences already within the component, as well as occurrences marked for deletion. 

All occurrences loaded from a data stream (including occurrences marked for deletion) are available in the component structure and accessible in Proc. 

You can use the $JSON_INDENT and $JSON_SHOWNAMES assignment settings to make the JSON stream more human-readable for development and debugging purposes.

## Reconnect Loaded Data

The webload statement also sets state flags used by reconnect. After every webload statement, you should use a reconnect statement to reconnect the loaded data with the data in the component and the database (if connected). reconnect removes duplicates of occurrences, removes occurrences marked for deletion from the component, and sets the appropriate modification flags. For more information, see [Reconnect Process](Reconnect_process.md "The reconnect process merges data in disconnected occurrences with data in the component, and resolves the state information that is stored in the modification status attributes. It removes duplicates of occurrences, removes occurrences marked for deletion from the component, and sets the appropriate modification flags.").

## Triggers Fired by webload

The webload statement fires the following triggers that can be used to to customize how a JSON stream is loaded into a component: 

  * [Pre Load Occurrence](Pre_Load_Occurrence.md "Process an occurrence before it is loaded from an XML stream into a component.")fired immediately before an occurrence is loaded from a JSON stream into a component. The new occurrence is not yet available and cannot be accessed. 

This trigger tunes the execution of webload and websave. You can use this trigger to customize the process of loading a JSON stream into a component. 

  * [Post Load Occurrence](Post_Load_Occurrence.md "Process an occurrence after it is loaded from an XML stream into a component.")fired immediately after an occurrence is loaded from a JSON stream into a component and after all On Error triggers caused by validation errors. The new occurrence is available and can be accessed. For example, use this trigger if an occurrence can be discarded, or the value for a derived field can be calculated. 

## Example: Loading a JSON File

The following example loads a text file containing JSON-formatted data with Japanese characters and data for a non-modeled (dummy) entity. 

The component structure contains one database entity JAPAN.JAPAN and a non-modeled entity containing two buttons. 

![Graphical content.](../images/webloadExample.jpg)

The following JSON data loads the data for the database fields as well as for the dummy fields.

![Note icon](../images/note_icon.gif)Note: By default, fields and entities in JSON streams are identified by ID. Fully-qualified names for fields and entities are shown in the nm attribute only when you use the $JSON_SHOWNAMES assignment setting.

     { 
       "#2" : { 
        "nm" : "JAPAN.JAPAN",
        "type" : "entity",
        "occs" : [ 
         { 
          "id" : "BhJDMTIzNA==",
          "crc" : "00000021",
          "status" : "est",
          "#3" : { 
           "nm" : "ID.JAPAN.JAPAN",
           "value" : "1234"
          },
          "#4" : { 
           "nm" : "BRAND.JAPAN.JAPAN",
           "value" : "SONY"
          },
          "#5" : { 
           "nm" : "DESCRIPTION.JAPAN.JAPAN",
           "value" : "\u3044\u307E"
          }
         }
        ]
       },
       "#6" : { 
        "nm" : "DUM.JAPAN",
        "type" : "entity",
        "occs" : [ 
         { 
          "id" : "VE1QOjQ3ODM0M2RhXzFfYmJmNTAw",
          "crc" : "",
          "status" : "new",
          "#7" : { 
           "nm" : "PB1.DUM.JAPAN",
           "value" : "MickeyMouse"
          },
          "#8" : { 
           "nm" : "PB2.DUM.JAPAN",
           "value" : "DonaldDuck"
          }
         }
        ]
       }
      }

Table 2. History Version |  Change  
---|---  
9.4.01 |  Introduced  
  
**Proc**  

websave

[reconnect](reconnect.md "Reconnect data loaded from a disconnected record set \(XML, JSON, or Struct\) with the occurrences in a database or component.")

**Assignment Settings**  

[JSON](JSON.md "The JSON \(JavaScript Object Notation\) is a data-interchange format based on a subset of JavaScript. It provides an alternative to XML and is often used for serializing and transmitting structured data over a network connection, especially in web applications.")

[$JSON_INDENT](JSON_INDENT.md "Format JSON output with indents to make it more readable.")

[$JSON_SHOWNAMES](JSON_SHOWNAMES.md "Show fully qualified names in JSON streams as extra attributes of fields and entities.")

[$TEST_MODE_COMPONENTS](TESTMODE_COMPONENTS.md "Allow the most recently compiled component to be instantiated in a running application.")