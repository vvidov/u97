[📋 Table of Contents](../toc.md)

---

# uxput

Copy field data from the specified program buffer to the I/O buffer. 

int uxput (unsigned char* buffer, short len);

## Parameters

  * bufferpointer to a program buffer containing the data to be copied to the I/O buffer

  * lennumber of bytes to be copied from buffer to the I/O buffer. Use a negative number to indicate that you want to copy more data. 

## Return Values

When used by a 3GL function that is performed from the Encrypt trigger, uxput and uxputc return the values shown in the table. Otherwise, these functions return zero. 

Table 1. Values returned by uxput and uxputc Value  |  Meaning   
---|---  
1  | There is more data in the buffer to be copied to the I/O buffer (returned when a negative length was specified).   
0  |  Successful. All data has been copied.   
<0  |  An error has occurred.   
  
## Use

Library yrtl

## Description

uxput copies the specified amount of field data from the specified program buffer to the I/O buffer. The data should be in DBMS-specific format. Use a negative length to indicate you intend to copy more data. In that case, the function will return 1, and you should call uxputc to provide additional data.

uxput and uxputc should be called only by code performed or activated from the ENCRYPT trigger, to provide newly encrypted data for the field in question. If called via another trigger, these functions will return zero, and perform no action.

![Note icon](../images/note_icon.gif)Note:  When processing data moving from and to Uniface components, keep in mind that the subfield separator and profile characters are represented by unique characters. For more information, see [Subfield Separator and Profile Characters](Subfield_separator_and_profile_characters_IS.md "Uniface uses part of the reserved area of each meta character set \(that is, the first 32 characters plus the last character\) to store characters with special meaning within Uniface."). 

The following example, performed by the Encrypt trigger of a 6-character string field, replaces the contents of that field by asterisks: 

    #include <h3gl.h>
    EXPORT void nullify ()
    {
    (void)uxput("******", 6);
    }

**Related Information**  

[uxputc](UXPUTC.md "Copy additional field data from the specified program buffer to the I/O buffer.")