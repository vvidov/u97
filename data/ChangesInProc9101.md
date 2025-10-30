[📋 Table of Contents](../toc.md)

---

# Uniface 9.1: Changes in Proc

New Proc instructions have been added, existing Proc has been enhanced, and some Proc has been deprecated. 

Table 1. New Proc Statements Proc instruction |  Description  
---|---  
colorbox |  Starts the Microsoft Windows Color dialog box   
dircreate |  Creates the specified directory   
dirdelete |  Deletes the specified directory   
dirrename |  Renames the specified directory   
entitycopy |  Copies one or more occurrences from a source to a destination  
filecopy |  Copies the specified file to the target location  
filedelete |  Deletes the specified file  
filemove |  Moves the specified file to the target location  
filerename |  Renames the specified file within the same directory  
flush |  Flushes and closes the specified ZIP archive  
lflush |  Flushes and closes the specified ZIP archive, ignoring any assignment file redirections  
  
Table 2. New Proc Functions Proc instruction |  Description  
---|---  
[$curoccvideo](curoccvideo.md "Set or return the video properties for fields of the current occurrence.") |  Returns or sets the video properties for fields of the current occurrence   
[$fieldsyntax](fieldsyntax.md "Set or return the syntax attributes of the specified field.") |  Returns or sets the syntax attributes of the specified field  
[$fieldvideo](fieldvideo.md "Return or set the video attributes of the specified field.") |  Returns or sets the video attributes of the specified field  
[$paintedfieldproperties](paintedfieldproperties.md "Return or set the position and size for a specific instance of a field widget.") |  Returns or sets the position and size for a specific instance of a field widget drawn on a form  
[$procReturnContext](procReturnContext.md "Get context information about the value returned by the Proc instruction that last set $procReturnContext.") |  Returns context information about the return value of the previous Proc instruction  
[$inlinemenu](inlinemenu.md "Insert or retrieve one or more menu items at the location of a dynamic menu placeholder") |  Inserts or retrieves one or more menu items at the location of an inline menu placeholder   
[$itemcount](itemcount.md "Return the number of items in a list.") |  Returns the number of items in a list  
[$string](string.md "Return a string containing the replacement of each named XML entity in the input parameter string by the character represented by the entity. \(XML entities are character mappings; they are not the same as Uniface entities.\)") |  Returns a string that replaces each XML entity in the parameter string with the character represented by the entity  
[$ude](ude.md "Perform actions on Repository data, including compiling, exporting, importing, and converting.") |  Exports, imports or converts data within the context of the development environment, depending on the arguments  
  
Table 3. Changed Proc Instructions Proc instruction |  Description  
---|---  
[$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.") |  Dynamic form layout support. Can set and get the position and size of a _specific_ field in the hitlist.  
[$properties](properties.md "Return or set the current widget properties of a field.") |  Sets and gets the _default_ position and size of fields in the hitlist.   
[$stripattributes](stripattributes.md "Return the result of removing character attributes, frames, and rulers from String.") and stripattributes |  Uniface 9 does _not_ strip unknown characters from the string, unlike Uniface 8.   
File I/O:

  * filedump
  * fileload

Local directory management: 

  * ldircreate
  * ldirdelete
  * ldirrename
  * [$ldir](ldir.md "Return the name of the working directory.")
  * [$ldirlist](ldirlist.md "Return the contents of the specified directory.")

Local file management:

  * lfilecopy
  * lfiledelete
  * lfiledump
  * lfileload
  * lfilemove
  * lfilerename
  * [$lfileexists](lfileexists.md "Returns a value that indicates whether the specified file or directory exists.")
  * [$lfileproperties](lfileproperties.md "Return the properties of the specified file, directory, or zip archive, ignoring any file redirections in the assignment file.")

|  Zip support. These instructions can now create, read, and write zip files and directories. For more information, see Syntax of File and Directory Names.. Unicode encoding for fileload, filedump, lfileload, and lfiledump. These instructions have a parameter specifying the type of Unicode encoding.   

**Related Information**  

Uniface 9.1: Deprecated Proc

Uniface 9.6: Changes in Proc

Uniface 9.5: Changes in Proc

Uniface 9.4: Changes in Proc

Uniface 9.3: Changes in Proc

Uniface 9.2: Changes in Proc