[📋 Table of Contents](../toc.md)

---

# Uniface 9.5: Changes in Proc

New Proc instructions have been added and existing Proc has been enhanced. 

Table 1. New Proc Statements Proc |  Description  
---|---  
[for](for.md "Define a counter-based processing loop.") |  Defines a loop that repeatedly processes until a counter has reached a specified value.  
[forentity](forentity.md "Defines a loop that processes all the occurrences of an entity.") |  Defines a loop that processes all the occurrences of an entity.  
[forlist](forlist.md "Defines a loop that processes all items in an indexed list.") |  Defines a loop that processes all the items in an indexed list.  
[forlist /id](forlist_id.md "Defines a loop that processes all items in an associative list of paired items.") |  Defines a loop that processes all the items in an associative list.  
[javascript](javascript.md "Define a JavaScript block in a client-side trigger or operation.") / endjavascript |  Defines a block of JavaScript code.  
[componentToStruct](componentToStruct.md "Place component data in a Struct.") |  Convert data in a UNiface component into a Struct.  
[structToComponent](structToComponent.md "Converts data from a Struct or collection of Structs into the entities and occurrences in the component.") |  Load data from a Struct or Struct list into the entities and occurrences on the component.  
[structToXml](structToXml.md "Convert a Struct to XML, without a schema.") |  Load data from a Struct or Struct list into and XML stream.  
weboperation |  Defines an operation in a DSP that will be run on the client.   
webtrigger |  Defines a trigger (Detail or extended trigger) in a DSP that will be run on the client.   
webactivate |  Send an instruction to the browser to invoke an operation.   
xmlToStruct |  Convert an XML document into a Struct.  
  
Table 2. New Proc Functions Proc |  Description  
---|---  
[$columnsyntax](columnsyntax.md "Set or return the syntax attributes for the field displayed in a column of a grid or multi-occurrence list.") |  Set or retrieve field syntax attributes for all fields in a column of a grid or multi-occurrence list.   
[$CurEntProperties](CurEntProperties.md "Sets properties for an inner entity within the current occurrence of its parent entity.") |  Set or retrieve the entity widget properties for the current entity.  
[$newstruct](newstruct.md "Explicitly create a new Struct with no members") |  Create a new Struct with no members  
[$equalStructRefs](equalStructRefs.md "Checks whether two variables of type struct reference the same physical Struct.") |  Check whether two struct variables refer to the same physical Struct  
  
Uniface 9.5 introduces Struct functions, which enable you to get information about a Struct (such as the number of members it has), get or set Struct annotations, or perform actions such as inserting and moving Struct members. Struct function names always begin with a dollar sign $. Syntactically, they are treated as Struct members and are accessed using the dereference operator (->). They form an addition to the Proc language but are not Proc functions. For more information, see [Struct Functions](StructFunctions.md "Struct functions enable you to get information about a Struct \(such as the number of members it has\), get or set Struct annotations, or perform actions such as inserting and moving Struct members.").

Table 3. New Struct Functions  Proc  |  Description   
---|---  
[$collSize](collsize.md "Get the number of Struct nodes in the collection.") |  Get the number of Structs in the collection  
[$dbgString](dbgstring.md "Get a string that represents the Struct or Struct collection, including annotations.") |  Get a string that represents the Struct or Struct collection.   
[$dbgStringPlain](dbgStringPlain.md "Get a string that represents the Struct or Struct collection, without the annotations \($tags\).") |  Get a string that represents the Struct or Struct collection, but without annotations (as of Uniface 9.5 E101).  
[$index](index.md "Get or set the index \(position\) of a node in a Struct collection.") |  Get or set the index of the Struct in a Struct collection.  
[$isLeaf](isleaf.md "Checks whether a Struct member is an end point of the Struct tree.") |  Check whether a Struct is a Struct leaf (the logical end point in a Struct tree)  
[$isScalar](isscalar.md "Checks whether a Struct node is a scalar Struct.") |  Check whether a Struct is a scalar Struct.  
[$istags](istags.md "Checks whether the Struct is a $tags Struct containing annotations.") |  Check whether the Struct is a $tags Struct for another Struct   
[$memberCount](membercount.md "Get the number of members in a Struct.") |  Get the number of members in a Struct.   
[$name](name.md "Get or set the name of a Struct member, as it is known to its parent.") |  Get the name of a Struct  
[$parent](parent.md "Get or set the parent of the Struct node.") |  Get or set the parent of the Struct.   
[$scalar](scalar.md "Retrieve a collection of all scalar members of a Struct, or assign a scalar value to a Struct.") |  Get or set the scalar members of a Struct (as of Uniface 9.5 E101).  
[$tags](tags.md "Get or set annotations for a Struct.") |  Get or set annotations for a Struct.   
  
Table 4. Changed Proc  Proc |  Description  
---|---  
[call](call.md "Execute the specified entry or global Proc.") |  When calling an entry in a specified library, use a double-colon (::) rather than a single colon (:); for example call MyLib::MyEntry. The use of a single colon is no longer supported.  
[selectcase](selectcase.md "Define a block of conditional case selections.") |  It is possible to specify multiple expressions in a single case expression.  
[$encode](encode.md "Encrypt data, sign messages with digital signatures, or convert data from one encoding scheme to another.") |  As of Uniface 9.5 E101, $encode supports additional Hash Message Authentication Codes (HMAC): HMAC SHA224, SHA256, SHA384, SHA512  
[$procerrorcontext](procerrorcontext.md "Return the location of the error specified by $procerror.") |  Now returns SOAP fault information when errors occur during web services call-out. For more information, see [Information Returned for Web Services Call-Out Errors](procerrorcontext_SOAPErrors.md "If an error occurs when calling out to a web service, Uniface generates error -150 and provides details in $procerrorcontext. One type of error could be a SOAP Fault received from the remote web service provider. Most of the information about the fault is provided as a Uniface list under the ADDITIONAL ID.").  
[$procReturnContext](procReturnContext.md "Get context information about the value returned by the Proc instruction that last set $procReturnContext.") |  $procreturncontext is now set by structToComponent and structToXml, as well as by $ude, and entitycopy. For details on the information returned, see the documentation for these commands. ![Important icon](../images/caution_icon.jpg)Important: The contents of $procreturncontext have changed for $ude and entitycopy. $procreturncontext now includes a DETAILS section containing messages, warnings, and errors that occur during processing. This replaces the AdditionalInfo section, so the option prcadditional=true no longer has any effect.  
[$webinfo](webinfo.md "Return or set information about the current web request.") [$webinfo (SESSIONCOMMANDS)](webinfo_SESSIONCOMMANDS.md "Use the SESSIONCOMMANDS channel to invoke session management API calls.") [$webinfo (REQUESTCONTEXT)](webinfo_REQUESTCONTEXT.md "Get or set request context attributes.") |  New channels have been added to $webinfo to enable calls to the new session management API.  For more information, see [APIs: Session Management](apsSessionManagement.md "The session management API provides an interface to the Web Request Dispatcher \(WRD\) that enables you to change and control the HTTP session. You can invalidate the current session, or create a new session with \(or without\) the same state information and session attributes.").  
[Conditions](conditions.md "A condition is a logical expression that evaluates to a boolean value. It is typically used in conditional processing initiated by Proc statements such as if, repeat, selectcase, and while.") |  Parentheses are no longer required around conditions.  Prior to Uniface 9.5, the following construct would generate 2 errors, but it is now accepted without errors: 

     if  $STR$ != "&" & $NR$ 
       message/info "true"
    endif

**Related Information**  

Uniface 9.6: Changes in Proc

[Uniface 9.4: Changes in Proc](u94changesInProc.md "New Proc instructions have been added and existing Proc has been enhanced.")

[Uniface 9.3: Changes in Proc](u93changesInProc.md "New Proc instructions have been added and existing Proc has been enhanced.")

[Uniface 9.2: Changes in Proc](u9201changesInProc.md "New Proc instructions have been added, existing Proc has been enhanced, and some Proc has been deprecated.")

[Uniface 9.1: Changes in Proc](ChangesInProc9101.md "New Proc instructions have been added, existing Proc has been enhanced, and some Proc has been deprecated.")

[Uniface 9.1: Deprecated Proc](DeprecatedProc9101.md "Proc instructions that Uniface intends to discontinue are labeled Deprecated. Deprecated Proc is still supported, but the level of support depends on the reason it is deprecated. Proc can be deprecated if it is based on an obsolete concept or uses old syntax.")