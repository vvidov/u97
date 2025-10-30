[📋 Table of Contents](../toc.md)

---

# Proc: Functions

Each Proc function description includes the following sections: 

  * SyntaxSyntax of the function and how to use it in an expression. 

  * ArgumentsDescriptions of parameters, if any

  * Return valueValues that the function returns, including values returned in $status and $procerror. If you are uncertain about the validity of the return value of a particular function, check the current value of $procerror. 

  * UseLimitations placed on the use of a function, either in particular triggers or component types. All functions are allowed in the Application Execute trigger of the startup shell, unless otherwise stated. 

In service and report components, functions that can reference global objects are not allowed if the component Self-Contained property is True. References to global and general variables (for example, as an argument or in an expression) are not allowed. 

  * Description and ExamplesProvide more details about the function and its use. 

Applications  
---  
[$applname](applname.md)|  Return the name of the startup shell.   
[$applproperties](applproperties.md)| Set the representation properties of the startup shell.   
[$appltitle](appltitle.md)|  Return or set the window title bar text of an application.   
[$batch](batch.md)|  Return or set the batch mode indicator.   
[$detachedinstances](detachedinstances.md)|  Return a list of detached instances.   
[$display](display.md)|  Return the name of the current display device translation table.   
[$gui](gui.md)|  Return the mnemonic for the user interface.   
[$ioprint](ioprint.md)|  Return or set the message level in the message frame.   
[$keyboard](keyboard.md)|  Return or set the current keyboard translation table.   
[$language](language.md)|  Return or set the current language code.   
[$logical](logical.md)|  Return a logical value defined in the assignment file.   
[$nmforms](nmforms.md)|  Return a list of all non-modal form instances in the component pool.   
[$password](password.md)| Return the password used to log on to the path.   
[$proc_tracing](proc_tracing.md)| Return the current status of Proc tracing, or activate or deactivate Proc tracing.   
[$proc_tracing_addition](proc_tracing_addition.md)| Return the current value of $proc_tracing_addition, or add a prefix, which can contain a string or expression, to each line of Proc tracing information.   
[$putmess](putmess.md)|  Return or set the contents of the message frame.   
[$result](result.md)|  Return the result of certain Proc statements and tree widget events.   
[$setting](setting.md)| Retrieve, add, or change configuration settings. Depending on the platform, settings may be stored initialization files, assignment files, environment variables, logicals, data areas, or the Windows Registry.   
[$text](text.md)|  Return the text of a message or help text.   
[$textexist](textexist.md)|  Return an indication of whether the specified message or help text exists.   
[$user](user.md)|  Return the user name used to log on to a path.   
[$variation](variation.md)|  Return or set the name of the library to use for the application or component.   
Components and Component Instances  
[$componentinfo](componentinfo.md)|  Return information about a component instance.   
[$componentname](componentname.md)|  Return the name of the component from which the specified instance was created.   
[$componenttype](componenttype.md)|  Return the type of the specified component instance.   
[$entname](entname.md)|  Return the name of the current entity or check for the existence of an entity in the component.   
[$instancechildren](instancechildren.md)|  Return a list of instances attached to an instance.   
[$instancedb](instancedb.md)|  Return an indication whether data in the current instance has been retrieved from a database.   
[$instancedbmod](instancedbmod.md)|  Return the modification status of database fields in the current component instance.   
[$instancehandle](instancehandle.md)|  Return the handle of the requested instance.   
[$instancemod](instancemod.md)|  Return the modification status of data in the current component instance.   
[$instancename](instancename.md)|  Return the name of the current component instance.   
[$instanceparent](instanceparent.md)|  Return the name of the parent instance of the requested instance.   
[$instances](instances.md)|  Return a list of instances that belong to a specified component.   
[$instancevalidation](instancevalidation.md)|  Identify whether data in the component instance requires validation.   
[$modelname](modelname.md)| Return the name of the current model   
Data Conversion and System Information  
[$bold](bold.md)| Return the result of applying the bold character attribute to a string.   
[$clock](clock.md)| Return the system time or convert the argument to the Time data type.   
[$condition](condition.md)|  Return the result of evaluating a conditional expression.   
[$date](date.md)|  Return the current date or convert the argument to the Date data type.   
[$datim](datim.md)| Return the system date and time or convert the argument to the Datetime data type.   
[$decode](decode.md)| Decrypt or decode data, or verify a message by means of a digital signature.   
[$encode](encode.md)|  Encrypt data, sign messages with digital signatures, or convert data from one encoding scheme to another.   
[$expression](expression.md)|  Return the result of evaluating a nonconditional expression.   
[$italic](italic.md)| Apply the italic character attribute to a string.   
[$oprsys](oprsys.md)|  Return a mnemonic for the operating system used by Uniface.   
[$string](string.md)| Return a string containing the replacement of each named XML entity in the input parameter string by the character represented by the entity. (XML entities are character mappings; they are not the same as Uniface entities.)   
[$stripattributes](stripattributes.md)| Return the result of removing character attributes, frames, and rulers from String.   
[$syntax](syntax.md)|  Convert a string to a syntax string.   
$typed|  Explicitly convert data to a specified data type.   
[$ude](ude.md)| Perform actions on Repository data, including compiling, exporting, importing, and converting.   
[$ude compile](ude_compile.md)| Compile development objects in the Repository.   
[$ude copy](ude_copy.md)| Copy or convert data from one format to another.   
[$ude delete](ude_delete.md)| Delete a symbol table or Proc listing, or a runtime object on the $RSO path.   
[$ude exist](ude_exist.md)| Check whether a runtime object, symbol table, or Proc listing exists.   
[$ude export](ude_export.md)| Export data from the Repository.   
[$ude import](ude_import.md)| Import data into the Repository   
[$ude import symboltable](ude_import_symboltable.md)| Import symbol table files into the UXCROSS repository table   
[$underline](underline.md)| Return the result of applying the underline character attribute to a string.   
[$uuid](uuid.md)|  Generate a globally unique identifier.   
Data Manipulation  
[$concat](concat.md)|  Concatenate up to 5 strings.   
[$displaylength](displaylength.md)|  Return the display length of a String when displayed in the system character set.   
[$length](length.md)| Return the length of the specified argument.   
[$lowercase](lowercase.md)| Convert a string to lowercase.   
[$ltrim](ltrim.md)| Left trim a string following a pattern.   
[$newstruct](newstruct.md)| Explicitly create a new Struct with no members   
[$nlslocalelist](nlslocalelist.md)| Return a list of valid locales or the system locale.   
[$nlstimezonelist](nlstimezonelist.md)| Returns a list of time zones.   
[$number](number.md)|  Return the value of the numeric part of a string.   
[$replace](replace.md)|  Search and replace a substring of a string. The search and replace is case-sensitive.   
[$rscan](rscan.md)|  Find a substring within a string, starting from the end of the string.   
[$rtrim](rtirm.md)| Right trim a string following a pattern.   
[$scan](scan.md)|  Find a substring within a string.   
[$split](split.md)|  Split a string.   
[$uppercase](uppercase.md)| Convert a string to uppercase.   
DBMS Path I/O  
[$def_charset](def_charset.md)| Set or return the value of $DEF_CHARSET, which defines the character set used for storing data in String fields with C packing code.   
Entities  
[$collhandle](collhandle.md)| Return the handle of the specified entity.   
[$CurEntProperties](CurEntProperties.md)| Sets properties for an inner entity within the current occurrence of its parent entity.   
[$curhits](curhits.md)|  Return the number of occurrences currently in the hitlist.   
[$curkey](curkey.md)|  Return the number of the current key in a Validate Key or Leave Modified Key trigger.   
[$curocc](curocc.md)|  Return the sequence number of the current occurrence in the hitlist.   
[$curoccvideo](curoccvideo.md)|  Set or return the video properties for fields of the current occurrence.   
[$dbocc](dbocc.md)| Return the sequence number of the current occurrence within the set of occurrences retrieved from the database.   
[$entinfo](entinfo.md)|  Return information about an entity.   
[$entityproperties](entityproperties.md)|  Return or set the current widget properties of an entity.   
[$foreign](foreign.md)|  Return a value that indicates whether the entity is painted as an up entity.   
[$hits](hits.md)|  Return the number of occurrences in the hitlist.   
[$keycheck](keycheck.md)|  Return or set the requirement for checking a key.   
[$keyfields](keyfields.md)|  Return a list of the fields that make up a key or index.   
[$keymod](keymod.md)|  Return an indication if the specified key has been modified.   
[$keytype](keytype.md)|  Return the type of the specified key.   
[$keyvalidation](keyvalidation.md)|  Identify whether a key requires validation.   
[$occcheck](occcheck.md)|  Return or set the requirement for checking an occurrence.   
[$occcrc](occcrc.md)|  Set or return the CRC checksum of an occurrence.   
[$occdbmod](occdbmod.md)|  Return the modification status of a database occurrence.   
[$occdel](occdel.md)|  Return the removal status of an occurrence.   
[$occhandle](occhandle.md)|  Return the handle of the current occurrence of the requested entity.   
[$occmod](occmod.md)|  Return the modification status of an occurrence.   
[$occproperties ](occproperties.md)|  Return or set the properties of an occurrence.   
[$occstatus](occstatus.md)|  Return or set the reconnect status for each disconnected occurrence in a component.   
[$occvalidation](occvalidation.md)|  Identify whether an occurrence requires validation.   
[$paintedocc](paintedocc.md)|  Return the number of occurrences painted for the specified entity.   
[$relation](relation.md)|  Return the related key field.   
[$rettype](rettype.md)|  Return the retrieval mode of the outermost entity.   
[$selectlist](selectlist.md)|  Return or set the select list for an entity.   
[$storetype](storetype.md)|  Return the type of update for the current occurrence.   
[$subsetreturn](subsetreturn.md)|  Return only the most recently retrieved occurrences of an entity to its operation entity parameter.   
[$totdbocc](totdbocc.md)|  Return the number of occurrences of the entity that have been retrieved from a database.   
[$totkeys](totkeys.md)|  Return the total number of keys for an entity.   
[$totocc](totocc.md)|  Return the number of occurrences of an entity in the component.   
Error Handling  
[$dataerrorcontext](dataerrorcontext.md)|  Return the context of the last validation error.   
[$dberror](dberror.md)|  Return the error code reported by the DBMS.   
[$dberrortext](dberrortext.md)| Return the text of an error reported by the DBMS.   
[$error](error.md)| Return the Uniface message number for the error.   
[$proc_profiling](proc_profiling.md)| Activate Uniface profiling, or check whether it is already enabled.   
[$processinfo](processinfo.md)| Returns information about a process. The returned information depends on the operating system.   
[$procerror](procerror.md)|  Return the reason for an error in Proc execution.   
[$procerrorcontext](procerrorcontext.md)|  Return the location of the error specified by $procerror.   
[$procReturnContext](procReturnContext.md)| Get context information about the value returned by the Proc instruction that last set $procReturnContext.   
[$status](status.md)|  Return or set the current condition code.   
Fields  
[ $columnsyntax](columnsyntax.md)|  Set or return the syntax attributes for the field displayed in a column of a grid or multi-occurrence list.   
[$curline](curline.md)|  Return the line on which the cursor is positioned in the current field.   
[$curword](curword.md)|  Return the word on which the cursor is positioned in the current field.   
[$fieldcheck](fieldcheck.md)|  Return or set the requirement for field checking.   
[$fielddbmod](fielddbmod.md)|  Return the modification status of a database field.   
[$fielddbvalue](fielddbvalue.md)|  Return the original value of a field as it was retrieved from the database.   
[$fieldendmod](fieldendmod.md)|  Return the modification status of a field when the field is exited.   
[$fieldindb](fieldindb.md)|  Return an indication if a field is a database field.   
[$fieldinfo](fieldinfo.md)|  Return information about a field.   
[$fieldmod](fieldmod.md)|  Return the modification status of a field.   
[$fieldname](fieldname.md)| Return the name of the current field or check for the presence of a specified field in the component.   
[$fieldprofile](fieldprofile.md)|  Return a value that indicates whether the user has entered a profile character in a field.   
[$fieldproperties](fieldproperties.md)|  Return or set the current widget properties of an instance of a field.   
[$fieldsyntax](fieldsyntax.md)|  Set or return the syntax attributes of the specified field.   
[$fieldvalidation](fieldvalidation.md)|  Identify whether a field requires validation.   
[$fieldvalrep](fieldvalrep.md)|  Return or set the associative (ValRep) list for an instance of a field.   
[$fieldvideo](fieldvideo.md)| Return or set the video attributes of the specified field.   
[$format](format.md)|  Return or set data for formatting.   
[$next](next.md)|  Return the value of the next occurrence of a field.   
[$paintedfieldproperties](paintedfieldproperties.md)| Return or set the position and size for a specific instance of a field widget.   
[$previous](previous.md)|  Return the value of the field in the previous occurrence.   
[$properties](properties.md)|  Return or set the current widget properties of a field.   
[$valrep](valrep.md)|  Return or set the ValRep used by a widget for a field.   
File Management  
[$dirlist](dirlist.md)|  Return the contents of the specified directory.   
[$fileexists](fileexists.md)|  Returns a value that indicates whether the specified file or directory exists.   
[$fileproperties](fileproperties.md)|  Return the properties of the specified file, directory, or zip archive, taking file redirections in the assignment file into account.   
[$ldir](ldir.md)|  Return the name of the working directory.   
[$ldirlist](ldirlist.md)|  Return the contents of the specified directory.   
[$lfileexists](lfileexists.md)|  Returns a value that indicates whether the specified file or directory exists.   
[$lfileproperties](lfileproperties.md)|  Return the properties of the specified file, directory, or zip archive, ignoring any file redirections in the assignment file.   
[$ude load](ude_load.md)| Load a symbol table or Proc listing from a file into a field or variable.   
Forms  
[$cellinfo](cellinfo.md)| Get an associative list with the dimensions of a character cell in pixels.   
[$char](char.md)|  In a unifield, return the Uniface character code for the key that activated a trigger.   
[$direction](direction.md)|  Return the structure editor mode (Next or Previous).   
[$editmode](editmode.md)|  Return or set the edit mode of a form component.   
[$formdb](formdb.md)|  Return a value that indicates whether data in the current form has been retrieved from a database.   
[$formdbmod](formdbmod.md)|  Return the modification status of database fields in the current form.   
[$formfocus](formfocus.md)|  Return the name of the form instance that has focus.   
[$formmod](formmod.md)|  Return the modification status of data in the current form.   
[$formmodality](formmodality.md)|  Return an indication of the form modality for the requested form instance.   
[$formname](formname.md)|  Return the name of the current form.   
[$formtitle](formtitle.md)|  Return or set the window title bar of a form.   
[$interactive](interactive.md)|  Return a status indicating whether the current form component is in interactive state.   
[$labelproperties](labelproperties.md)| Get and set the text of an attached label.   
[$printing](printing.md)|  Return a status indicating whether the current component is printing.   
[$prompt](prompt.md)|  Return or set the position for the cursor when the current Proc module ends.   
[$runmode](runmode.md)|  Return an indication of how the form was started.   
[$selblk](selblk.md)|  Return or set the contents of the select buffer.   
[$windowproperties](windowproperties.md)| Set or return the current window properties of a form instance.   
Inter-Component Communication  
[ $fieldhandle](fieldhandle.md)| Return a partner handle to the widget that is currently bound to the specified field of the current occurrence.   
[$instancepath](instancepath.md)|  Return the path with which the current instance is registered.   
[$msgdata](msgdata.md)|  Return the message data.   
[$msgdst](msgdst.md)|  Return the name of the component instance to which a message was addressed.   
[$msgid](msgid.md)|  Return the message identifier for the message.   
[$msginfo](msginfo.md)|  Return the requested information about the latest message.   
[$msgsrc](msgsrc.md)|  Return the name of the component instance that sent the message.   
[$ocxhandle](ocxhandle.md)| Return the handle of the requested OCX object.   
[$sys_charset](sys_charset.md)| Set or return the value of $SYS_CHARSET, which defines the character set used to communicate with components that are not Unicode-based, such as C call-in and call-out.   
List Processing  
[$idpart](idpart.md)| Return the ID part of an associative list item.   
[$item](item.md)|  Return the value that corresponds to a given ID in an associative list.   
[$itemcount](itemcount.md)| Return the number of items in a list.   
[$itemnr](itemnr.md)|  Return the list item that corresponds to a given sequence number in a list.   
[$sortlist](sortlist.md)| Sort an associative list, an indexed list, or an indexed list of sublists.   
[$sortlistid](sortlistid.md)| Sort an associative list in which the value part of each list item is an indexed list.   
$valuepart|  Return the value part of an associative list item.   
Math Functions  
[$abs](abs.md)|  Return the absolute value of X (|X|).   
[$acos](acos.md)|  Return the arc cosine of X.   
[$asin](asin.md)|  Return the arc sine of X.   
[$atan](atan.md)|  Return the arc tangent of X.   
[$cos](cos.md)|  Return the cosine of X.   
[$e](e.md)|  Return the value of e.   
[$exp](exp.md)|  Return the exponential of X (e X ).   
[$exp10](exp10.md)| Return the base 10 exponential of X (10X).   
[$fact](fact.md)|  Calculate the factorial of X (X!).   
[$frac](frac.md)|  Return the fractional part of X.   
[$int](int.md)|  Return the integer part of X.   
[$log](log_1.md)|  Return the natural logarithm of X (log e X).   
[$log10](log10.md)|  Return the base 10 logarithm of X (log10X).   
[$pi](pi.md)|  Return the value of pi.   
[$power](power.md)|  Calculate the value of X raised to the power of Y (XY).   
$sin| Return the sine of X.   
$sqrt|  Calculate the square root of X.   
$tan|  Return the tangent of X.   
Menu Items  
[$check](check.md)|  Return or set the checked status of a menu item.   
[$disable](disable.md)|  Return or set the _selectable_ status of a menu item.   
[$hide](hide.md)|  Return or set the display status of a menu item.   
[$inlinemenu](inlinemenu.md)| Insert or retrieve one or more menu items at the location of a dynamic menu placeholder   
Message Text and Display  
[$about](about.md)| Returns information about the current Uniface installation, version, and platform.   
Printing and Frames  
[$empty](empty.md)|  Check whether an entity or a named area frame is empty.   
[$framedepth](framedepth.md)|  Return the number of lines needed to print a frame as drawn on the component, without allowing for expansion   
[$lines](lines.md)|  Return the number of lines remaining on the current page.   
[$occdepth](occdepth.md)|  Return the depth of the painted occurrence.   
[$page](page.md)|  Return the current page number.   
[$totlines](totlines.md)|  Return the total number of lines available on the page for printing.   
Structs  
[ $equalStructRefs](equalStructRefs.md)| Checks whether two variables of type struct reference the same physical Struct.   
Web Interaction  
[$web](web.md)| Return an indication of whether the current application was started by the Web Request Dispatcher or JTi.   
[$webinfo](webinfo.md)| Return or set information about the current web request.   
[$webrequesttype](webrequesttype.md)| Returns a value indicating the type of request from the browser.   
[$webresponsetype](webresponsetype.md)| Returns a value indicating the response expected by the browser for the current DSP component instance.   
Other  
[$callup](callup.md)|  For the current trigger, call the same trigger one level up in the call-up hierarchy. If the trigger is not defined one level up, then the next available level up is called (if applicable).   
[$nlscase](nlscase.md)| Return the current value of the NLS case setting, or set it to a new value to apply or ignore locale-based case conversion rules.   
[$nlsformat](nlsformat.md)| Set or return the current NLS format value, which determines how locale-sensitive data is displayed.   
[$nlsinternaltime](nlsinternaltime.md)| Specify whether to use Coordinated Universal Time (UTC+00:00) as the internal time zone.   
[$nlslocale](nlslocale.md)| Set or return the current locale (language and country), or locale setting.   
[$nlssortorder](nlssortorder.md)| Set or return the current sequencing rules to apply when sorting strings in entities and lists, or reading occurrences from the hitlist.   
[$nlstimezone](nlstimezone.md)| Return the current external time zone setting, or set it to a new value.   
[$ude getReferenceList](ude_getReferenceList.md)| Retrieve a list of all runtime objects referenced by a specified object.   
  
**Related Information**  

[Functions](Functions_1.md "The Proc programming language provides many functions to access or manipulate data or return information about the status of the structure editor.")