[📋 Table of Contents](../toc.md)

---

# Proc: Statements

The Uniface Proc language consists of a series of Proc statements that cause Uniface to perform specified actions, such as running a form, retrieving data, locking an occurrence, calling another Proc module, and so on.

Descriptions of Proc statements include the following sections:

  * Syntaxdescribes how the statement is used, including any switches and parameters that can be specified 

  * Switchesexplains any switches that can be used with the statement

  * Parametersexplains any parameters that can be used with the statement

  * Return valuedescribes the values, if any, that the statement returns in $status, $procerror, and $result

  * Usedescribes any limitations placed on the use of an instruction, either in particular triggers or component types 

In service and report components, statements that can reference global objects are not allowed if the component property Self-Contained is selected. In addition, any reference to global and general variables (for example, as an argument or in an expression) is not allowed. If Self-Contained is cleared, warning messages are generated when these are compiled. 

![Note icon](../images/note_icon.gif)Note:  All statements are allowed in the Application Execute trigger of the startup shell. 

  * Description and Examplesprovide more details about the Proc statement and its use 

Components and Component Instances  
---  
[activate](activate.md)|  Starts an operation on a specified component.   
[deleteinstance](deleteinstance.md)|  Deletes an instance of a component.   
[newinstance](newinstance.md)| Creates a new instance of a component.   
setformfocus|  Set the focus to the specified component instance.   
show|  Display or refresh a form component, synchronizing the display and updating field and property values.   
Data Conversion and System Information  
[entitycopy](entitycopy.md)| Copy data from one DBMS or file to another.   
Data Manipulation  
[=](equals.md)| Assigns the value of an expression to a field, variable, or function.   
[addmonths](addmonths.md)|  Adds the specified number of months to the date, storing the result of the calculation in $result.   
[compare](compare.md)|  Compare fields of two adjacent occurrences.   
[displaylength](display_length.md)|  Return the display length of a String when displayed in the system character set.   
[length](length_1.md)|  Return the number of characters in the specified string.   
[lowercase](lowercase_1.md)|  Convert a string to lowercase.   
reset|  Reset the value of the specified Proc function to 0.   
[scan](scan.md)|  Scans a field or variable for a specified profile and returns the starting position of the profile.   
set|  Set the value of the specified Proc function to 1 (TRUE).   
stripattributes|  Remove character attributes, frames, and rulers from Source and put the result in Target.   
[uppercase](uppercase.md)|  Convert a string to uppercase.   
DBMS Path I/O  
[close](close.md)|  Log off from the specified path or from all paths.   
[commit](commit.md)| Commit a transaction to a DBMS or path.   
[open](open.md)|  Open the specified DBMS or path, or connect to the Uniface Router.   
rollback|  Undo the transaction (if supported by DBMS).   
sql|  Pass a DML statement to the specified DBMS path.   
Entities  
[clear](clear.md)|  Clear data from the component or entity.   
[creocc](creocc.md)| Creates an empty occurrence of the specified entity.   
[curoccvideo](curoccvideo_1.md)|  Set the video properties for fields of the current occurrence.   
[discard](discard.md)|  Remove one or more occurrences from the component and the hitlist.   
[erase](erase.md)|  Activate the Delete or Delete Up trigger for all occurrences in the component.   
[moveocc](moveocc.md)|  Move the field values of the current occurrence to another occurrence.   
release|  Release database controls.   
remocc|  Mark an occurrence of the specified entity for deletion at the next store.   
retrieve|  Activate the Read trigger for the first outermost entity and all related entities, or for a specific entity.   
retrieve/a| Retrieve multiple additional occurrences of the specified entity without discarding the hitlist.   
retrieve/o|  Attempt to locate an occurrence of an entity using the current primary key value.   
retrieve/x|  Retrieve an additional occurrence of the specified entity without discarding the hitlist.   
selectdb|  Calculate aggregate values for specified fields in the database.   
setocc|  Make a specific occurrence the current occurrence.   
sort|  Sort the occurrences in the hitlist for the specified entity.   
store|  Activate Validate triggers as required, then Write and Delete triggers for all occurrences marked as modified.   
u_condition|  Provide a DBMS-independent profile for selection.   
u_where|  Provide a DBMS-independent profile for selection with read and selectdb.   
validate|  Validate all data marked as modified.   
validatekey|  Validate a key of the current occurrence.   
validateocc|  Validate an occurrence.   
Fields  
[fieldsyntax](fieldsyntax_1.md)|  Set the syntax attributes of the specified field.   
[fieldvideo](fieldvideo_1.md)|  Sets the video attributes of the specified field.   
validatefield|  Validate a field of the current occurrence.   
File Management  
[dircreate](dircreate.md)|  Create the specified directory in the working directory.   
[dirdelete](dirdelete.md)|  Delete the specified directory.   
[dirrename](dirrename.md)|  Rename the specified directory.   
[filebox](filebox.md)| Displays a file selection box.   
[filecopy](filecopy.md)|  Copy the specified file to the target location.   
[filedelete](filedelete.md)|  Delete the specified file.   
[filemove](filemove.md)|  Move the specified file to the target location.   
[filerename](filerename.md)|  Rename the specified file within the same directory.   
[filedump](filedump.md)| Copy the contents of the source object to the specified file.   
[fileload](fileload.md)| Copy the contents of the specified file into the specified field or variable.   
[flush](flush.md)| Complete a file management transaction for the specified open zip archive or XML file, then close the file.   
[ldircreate](ldircreate.md)|  Create the specified directory in the working directory, ignoring redirections in the assignment file.   
[ldirdelete](ldirdelete.md)|  Delete the specified directory.   
[ldirrename](ldirrename.md)|  Rename the specified directory, ignoring redirections in the assignment file.   
[lfilecopy](lfilecopy.md)|  Copy the specified file to the target location, ignoring file redirections in the assignment file.   
[lfiledelete](lfiledelete.md)|  Delete the specified file, ignoring file redirections in the assignment file.   
[lfiledump](lfiledump.md)|  Copy the contents of the source object to the specified file on the local file system, ignoring file redirections that might occur in the assignment file.   
[lfileload](lfileload.md)|  Copy the contents of the specified file into the target object, ignoring any file indirections in the assignment file.   
[lfilemove](lfilemove.md)|  Move the specified file to the target location, ignoring any file redirections in the assignment file.   
[lfilerename](lfilerename.md)|  Rename the specified file within the same directory, ignoring any file redirections in the assignment file.   
[lflush](lflush.md)| Complete a file management transaction for the specified open zip archive or XML file, then close the file, ignoring any file redirections in the assignment file.   
Inter-Component Communication  
[postmessage](postmessage.md)|  Send a message from one component instance to another.   
List Processing  
[delitem](delitem.md)| Deletes an item from a list.   
[getitem](getitem.md)|  Copy an item from a list to a field or variable.   
[getlistitems](getlistitems.md)|  Copy items from a list into a field or variable.   
putitem|  Add or replace an item in a list.   
putlistitems|  Copy data from a specified source to the items of a list.   
[sort/list](sortlist.md)|  Sort an associative list, an indexed list, or an indexed list of sublists.   
Message Text and Display  
[askmess](askmess.md)| Display a message and wait for the user's response.   
[clrmess](clrmess.md)|  Clear all text from the message frame and message line.   
[message](message.md)|  Display the specified string in the message line of the startup shell.   
[putmess](putmess.md)|  Append text to the message frame.   
Occurrences  
[delete](delete.md)|  Deletes the current occurrence from the database.   
[findkey](findkey.md)|  Check if the key value of an entity exists.   
[lock](lock.md)|  Lock the current occurrence in the database.   
[lookup](lookup.md)|  Count the number of occurrences that match the current profile.   
read|  Fetch an occurrence of the hitlist.   
reload|  Reread and lock the current occurrence from the database.   
write|  Write the current occurrence to the database.   
Printing and Frames  
[eject](eject.md)|  Eject a page when printing.   
[print](print.md)|  Activate printing.   
[printbreak](printbreak.md)|  Print the specified break frame.   
skip|  Skip the specified number of lines when printing.   
Process Flow  
[apexit](apexit.md)|  Ends the application session immediately.   
[apstart](apstart.md)|  Pass control of the application to the component manager.   
[break](break.md)|  Unconditionally exit a loop initiated by for, forentity, forlist, repeat, or while, .   
[call](call.md)|  Execute the specified entry or global Proc.   
[case](case.md)| Defines a case in a selectcase block.   
[display](display_1.md)|  Presents the form on the screen as display-only.   
[done](done.md)|  Exit from the Proc module without changing $status.   
[edit](edit.md)|  Display the component in preparation for user input.   
[else](else.md)| Introduces a logical expression in an if/endif conditional block.   
[elsecase](elsecase.md)| Marks the Proc code to be executed if none of the case expressions match in a selectcase block   
[elseif](elseif.md)| Defines a condition to be evaluated in an if/endif conditional block.   
[end](end.md)|  Marks the end of a Proc module, operation, or trigger.   
[endfor](endfor.md)| Ends a loop processing block started by for, forentity, or forlist.   
[endif](endif.md)| Defines the en of an if conditional block   
[endselectcase](endselectcase.md)| Defines the end of a selectcase conditional block   
[endwhile](endwhile.md)| Ends a while loop.   
[exit](exit.md)|  Exits the current component instance and return to the previous or specified instance.   
[for](for.md)| Define a counter-based processing loop.   
[forentity](forentity.md)| Defines a loop that processes all the occurrences of an entity.   
[forlist](forlist.md)| Defines a loop that processes all items in an indexed list.   
[forlist /id](forlist_id.md)| Defines a loop that processes all items in an associative list of paired items.   
[goto](goto.md)|  Branch unconditionally to the specified label.   
[if](if.md)|  Define an if/endif conditional block.   
[macro](macro.md)|  Place structure editor input in the event input queue.   
[perform](perform.md)|  Call the specified 3GL function.   
pulldown|  Activate or load the specified menu bar.   
repeat|  Define a repeat/until loop.   
return|  Exit from the Proc module, optionally returning a value to $status.   
run|  Starts the specified form.   
selectcase|  Define a block of conditional case selections.   
spawn|  Pass the specified command to the operating system.   
trigger| Define an extended trigger to be executed on the server   
until| Clause in a repeat statement that must evaluate to TRUE before the repeat loop can complete.   
while|  Define a while/endwhile loop.   
Structs  
[componentToStruct](componentToStruct.md)| Place component data in a Struct.   
[jsonToStruct](jsonToStruct.md)| Convert a JSON text to a Struct.   
structToComponent| Converts data from a Struct or collection of Structs into the entities and occurrences in the component.   
structToJson| Convert a Struct to a JSON text, as an object or an array.   
structToXml| Convert a Struct to XML, without a schema.   
xmlToStruct| Convert an XML document to a Struct.   
Web Interaction  
[callfieldtrigger](calltrigger.md)| Explicitly calls a Detail, Help, Menu, or an extended trigger on a field.   
[endjavascript](endjavascript.md)| Defines the end of a JavaScript block.   
[endscope](endscope.md)| Declare the end of a scope block. See scope.   
[javascript](javascript.md)| Define a JavaScript block in a client-side trigger or operation.   
scope| Declares the scope block, which specifies the data that is to be included in a DSP request-response exchange.   
[web](web.md)|  Determines whether the trigger or operation in which the web keyword is used can be called from a web browser in a dynamic request-response exchange.   
webactivate| Sends an instruction to the browser to invoke an operation.   
webgen|  Generate an XHTML document from the layout definition and the component definition of a static server page.   
webget|  Load data from an HTML document into a server page and activate a Detail or On Error trigger if required.   
webdefinitions| Use the current component to load channels in the $webinfo.   
weblayout| Copies the Web layout of the dynamic server page instance and prepares to send it to Web browser.   
webload| Loads data from a JSON (Java Object Notation) stream into a component.   
webmessage| Displays a message in a dialog box in the browser.   
weboperation|  Define an operation that will be executed on the client browser.   
websave| Creates a JSON stream from the data in a component.   
websetocc| Get a list of entity name and occurrence id from httprequestparams channel of $webinfo, and set the current occurrence according this list.   
webtrigger| Define a trigger in a DSP that will be executed on the client browser.   
XML Processing  
reconnect|  Reconnect data loaded from a disconnected record set (XML, JSON, or Struct) with the occurrences in a database or component.   
retrieve/reconnect|  Reconnect data loaded from a disconnected records set (XML, JSON, or Struct) with the occurrences in a database or component.   
xmlload|  Load data from an XML stream into a component.   
xmlsave|  Places component data in an XML stream.   
xmlvalidate|  Validate an XML stream.   
Other  
[blockdata](blockdata.md)|  Defines a constant block of text.   
[colorbox](colorbox.md)| Start the Microsoft Windows Color dialog box   
[debug](debug.md)|  Start the interactive Debugger.   
[deletesetting](deletesetting.md)| Delete initialization settings.   
[endparams](endparams.md)| Defines the end of a params block.   
[endvariables](endvariables.md)| Defines the end of a variables block   
[entry](entry.md)| Label the start of a Proc entry   
[help](helpnative.md)| Display help information, either a Uniface help message or information from the native help system (HTML page or WinHelp).   
[nodebug](nodebug.md)|  Stop the character mode debugger, or, in the case of the interactive Debugger, return focus to the application.   
[numgen](numgen.md)|  Increment the value of the specified counter.   
[numset](numset.md)|  Initialize the value of the specified counter.   
[operation](operation.md)| Define an operation that will be executed on the server.   
[params](params.md)|  Define the parameter block for an operation, entry, or global Proc.   
[pragma](pragma.md)|  Interpret profile characters in the Proc module as 'maybe' characters.   
[proccompile](proccompile.md)|  Compile a piece of Proc at run time.   
public| Modifier for an operation, handle, or scope definition that indicates it is available for external use.   
refresh|  Redraw the screen.   
returns|  Define the returned data type of a Proc module.   
sleep| Set the current Uniface process in sleep mode for the specified amount of time.   
variables| Define the variables for an application, component, or Proc module.