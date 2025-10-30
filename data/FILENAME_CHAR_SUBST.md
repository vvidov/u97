[📋 Table of Contents](../toc.md)

---

# $FILENAME_CHAR_SUBST

On OpenVMS, replaces characters in file names. 

$FILENAME_CHAR_SUBST { = } "Characters" " Substitutions"

## Arguments

  * Charactersone or more characters to be replaced

  * Substitutionscharacters that should be used instead of Characters; the number of characters within must be the same as in Characters, and no character can occur in both of them.

## Defaults

Assignment file:  |  Any application assignment file on VMS  
---|---  
Section:  |  [SETTINGS]   
Default value:  |  None   
  
## Description

On an OpenVMS ODS-2 disk, some characters such as the @ symbol are illegal in file names. In situations where Uniface needs to write to an ODS-2, use $FILENAME_CHAR_SUBST to replace the illegal characters with legal characters of your choice.

The replacement characters are transparent for Uniface Proc. For example, if you use filedump to write a file with @ in its name, and you have used $FILENAME_CHAR_SUBST to replace the @ with a ~, then $dirlist returns the original name with @, not with the ~. This ensures that the URM can put the complete $RESOURCES_OUTPUT directory into an archive, in which @ is expected.

![Note icon](../images/note_icon.gif)Note:  To avoid problems, we recommend using only substitution characters that are not used in any existing filenames.

## Example: Substituting One Character

The following example replaces all at signs (@) with tildes (~):

     $filename_char_subst = "@" "~"   

## Example: Substituting Multiple Characters

The following example replaces all at signs (@) with tildes (~) and all exclamation marks (!) with dollar signs ($): 

     $filename_char_subst = "@!" "~$" 

**Related Information**  

File-Naming Considerations on OpenVMS