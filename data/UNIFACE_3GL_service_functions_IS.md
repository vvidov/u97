[📋 Table of Contents](../toc.md)

---

# APIs: 3GL Functions

Unless otherwise indicated, all 3GL functions are available on all platforms.

In the 3GL function descriptions, note the following:

  * All Uniface 3GL functions have lowercase names, as do _most_ of the symbols in the shared libraries (there are some exceptions). 

The include file h3gl.hmaps the lowercase names to uppercase or to mixed-case, if necessary. We recommend that you always include h3gl.h, and call functions using only their lowercase names. If you do not include h3gl.h, you might get unresolved externals when you link in the shared library.

  * String parameters for the functions, whether they be input or output, are always zero-terminated, C style, and are passed by reference as a pointer, unless otherwise noted. So instead of saying the precisely correct:

formata pointer to a zero-terminated character string containing the format

we simply say:

formata string containing the format, or merely _The format_

  * For brevity, most of the examples shown omit the checking of return codes. You should always check against all possible documented values, and take appropriate action. This is a good programming practice, which we strongly endorse.

![Note icon](../images/note_icon.gif)Note: Functions that are not mentioned in this reference material are not supported and should not be used.

A number of Uniface 3GL functions were documented in previous versions of Uniface, but have been made obsolete. These are listed in the [Obsolete 3GL Functions](Obsolete_3GL_functions_Intro.md "Some Uniface 3GL functions that were previously available or documented are obsolete."). You might find that some of these functions are mentioned in the include files that we distribute in the include directory of your Uniface installation. However, this does not imply that you can use them.

Asynchronous Interupts  
---  
[uasymsg](UASYMSG.md)|  Send an asynchronous message to a local Uniface application.   
[uasync](UASYNC.md)|  Initialize the Uniface application to receive asynchronous messages.   
[ugetames](UGETAMES.md)|  Get the complete, unfiltered asynchronous message from the input queue.   
unoasync|  Disable the handling of asynchronous messages by the application.   
upostmessage| Post an asynchronous message to a Uniface component instance.   
uputames|  Put an asynchronous message in the input queue of the calling application.   
Callin API - Basic and Entity Parameter Functions  
uprmdir| Return the direction (in/out/inout) of the specified parameter.   
uprmgeth| Get the handle of the specified operation parameter or entity field. Or detach a parameter from an operation.   
uprmgets| Return Uniface-formatted data from a basic parameter or entity field.   
uprmputh| Attach a parameter to an operation.   
uprmputs| Fill a basic parameter or entity field with Uniface-formatted data.   
uprmtype| Return the data type of the specified parameter or entity field.   
Callin API - Entity Functions  
[uentcreo](uentcreo.md)| Create an occurrence of an entity parameter, and make it current.   
[uentflds](uentflds.md)| Return the number of fields in the specified entity parameter.   
[uentgeto](uentgeto.md)| Return the current occurrence number within an entity parameter.   
[uentoccs](uentoccs.md)| Return the number of occurrences in the specified entity parameter.   
[uentremo](uentremo.md)| Remove the specified occurrence from an entity parameter.   
[uentseto](uentseto.md)| Make an occurrence of an entity parameter current.   
Callin API - Initialization Functions  
[uecreate](uecreate.md)| Initialize the Uniface runtime for component call-in.   
[uedelete](uedelete.md)| Close down the Uniface environment that was created by uecreate.   
[ueopen](ueopen.md)| Return the current Uniface environment handle that can be used to instantiate services.   
Callin API - Instance Functions  
[uinstdel](uinstdel.md)| Delete a component instance.   
[uinstnew](uinstnew.md)| Create a new instance of a Uniface 4GL component.   
[uinstopn](uinstopn.md)| Get a handle to an existing component instance   
[uinstopr](uinstopr.md)| Return the handle to an operation.   
Callin API - Item List Functions  
[ulistdel](ulistdel.md)| Delete an item from an item list.   
[ulistget](ulistget.md)| Get an item from an item list.   
[ulistnew](ulistnew.md)| Create an item list.   
[ulistput](ulistput.md)| Insert an item into an item list.   
Callin API - Memory Functions  
[ufreeh](ufreeh.md)| Free (delete) a handle.   
unifree| Free the memory that was allocated by a call to uprmgets or uuf2str.   
Callin API - Miscellaneous Functions  
uniname| Return the name of a component, instance, operation, parameter, entity, or entity field.   
uversioninfo| Get Uniface version information.   
Callin API - Operation Functions  
uopract| Activate a component operation.   
uoprprms| Return the number of parameters in the specified operation.   
Callin API - Parameter Handling Functions  
[ubin2uf](ubin2uf.md)| Copy binary data to a basic parameter or entity field.   
[udbl2uf](udbl2uf.md)| Copy double floating point data to a basic parameter or entity field.   
[uinst2uf](uinst2uf.md)| Copy an instance handle to a parameter or entity field of type handle.   
[uint2uf](uint2uf.md)| Copy the specified integer value to a basic parameter or entity field.   
[ulist2uf](ulist2uf.md)| Copy item list data to a basic parameter or entity field.   
[ulong2uf](ulong2uf.md)| Copy long data from a program variable to a basic parameter or entity field.   
ustr2uf| Copy string data from a program buffer to a basic parameter or entity field.   
uuf2bin| Return a pointer to the binary data in a basic parameter or entity field.   
uuf2dbl| Copy a floating-point value from a basic parameter or entity field to a double program variable.   
uuf2inst| Copy a basic parameter or entity field of type handle to a program variable.   
uuf2int| Copy an integer value from a basic parameter or entity field to an int program variable.   
uuf2list| Copy list data from a basic parameter or entity field.   
uuf2long| Copy a long value from a basic parameter or entity field to a long program variable.   
uuf2str| Get a pointer to the string data in a basic parameter or entity field.   
Calling Uniface  
unifbeg|  Start an application, or initialize the Uniface environment, so forms can be executed.   
unifend| Shut down or suspend the Uniface environment started by unifbeg  
unifmes|  Get the text of a Uniface error message.   
Data Manipulation - Component Level  
[uglabdbm](UGLABDBM.md)|  Get a list of all the model entities in the component.   
DataManipulation - EntityLevel  
[uflabdbm](UFLABDBM.md)|  Get a list of the names of all database fields in an entity.   
[ugget](UGGET.md)|  Move data from the current occurrence of the specified entity or current entity into a program buffer.   
[uggetc](UGGETC.md)|  Move additional data from the current occurrence of the specified entity or current entity into a program buffer.   
[ugput](UGPUT.md)|  Initialize an occurrence of the specified entity for subsequent calls to ugputc.   
[ugputc](UGPUTC.md)| Copy data into an occurrence of the specified entity, which has been initialized by ugput  
upaddocc|  Create an empty occurrence of an entity.   
updelocc|  Remove an occurrence of the specified entity from the hitlist.   
updisocc|  Discard one or more occurrences of the specified entity from the hitlist.   
upsetocc|  Make the specified occurrence current.   
DataManipulation - FieldLevel  
[ufget](UFGET.md)|  Get data from a field displayed in a Uniface component.   
[ufgetc](UFGETC.md)|  Get additional data from a field displayed in a Uniface component.   
[ufput](UFPUT.md)|  Copy data from a program buffer into a Uniface field.   
[ufputext](ufputext.md)|  Copy data from a program buffer into a Uniface field, allowing the data to exceed the field length.   
[ufputc](UFPUTC.md)|  Copy additional data from a program buffer into a Uniface field.   
[ufputi](UFPUTI.md)|  Copy data from a program buffer into a Uniface field as if the switch /init were used.   
[ugetbind](UGETBIND.md)|  Get the internal bind name of a Uniface field.   
uxget|  Copy field data from the I/O buffer to the specified program buffer.   
uxgetc|  Get additional field data from the I/O buffer.   
uxput|  Copy field data from the specified program buffer to the I/O buffer.   
uxputc|  Copy additional field data from the specified program buffer to the I/O buffer.   
DataManipulation - for Variables  
[ugetreg](UGETREG.md)|  Get the integer value of a Uniface general variable ($1 ... $99)   
[ugetregf](UGETREGF.md)|  Get the double-precision value of a Uniface general variable ($1 ... $99)   
[ugetregs](UGETREGS.md)|  Get the string value of a Uniface general variable ($1 ... $99)   
uputreg|  Copy a long integer value into the specified general variable ($1 ... $99).   
uputregf|  Copy a double-precision floating-point value into the specified general variable ($1 ... $99).   
uputregs|  Copy a string value to the specified general variable ($1 ... $99).   
Oracle Environments  
[ugetulda](UGETULDA.md)|  Get the address of the Oracle logon data area (LDA) of the first Oracle logon path.   
[ugetuopenflag](UGETUOPENFLAG.md)|  Get the address of the flag that specifies the validity of the Oracle Logon Data Area (LDA).   
Other  
[ugetprofile](UGETPROFILE.md)|  Return a pointer to the name of the current .ini file.   
u_printf|  Print a formatted message to the Uniface transcript window.   
Proc-Like Functions  
[ugettxt](UGETTXT.md)|  Get the contents of a message or help text.   
[ugettxtc](UGETTXTC.md)|  Get additional data from a Uniface message or help text.   
uputmess|  Put a message in the Uniface message frame.   
urun|  Run a Uniface form, similar to using the run Proc statement.   
usetparm|  Set the value of a Proc function.   
usysparm|  Call a Proc function and return its value.   
Window Screen Management  
[udetailpos](UDETAILPOS.md)|  Return the coordinates of a double-click.   
[ugethwnd](UGETHWND.md)|  Return the window handle of the Uniface main application window.   
[ugetname](UGETNAME.md)|  Return the name of the Windows object associated with a window handle.   
Windows INI File Support  
ureadstringsyssetting|  Read a string from the specified section of a specified ini file.   
uwritestringsyssetting|  Copies a string to a specified section of a specified ini file.