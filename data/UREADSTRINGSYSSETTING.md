[📋 Table of Contents](../toc.md)

---

# ureadstringsyssetting

Read a string from the specified section of a specified ini file. 

int ureadstringsyssetting ( char* section, char* key,

    char* default, char* value, int max, char* iniFile);

## Parameters

  * sectionname of the section containing the specified key 

  * keyname of the key whose associated string is to be retrieved. 

  * defaultdefault value to be copied to value if key is not found in the initialization file. This parameter cannot be NULL. 

  * valuerequested value (Output) 

  * maxsize of the buffer pointed to by value. 

  * iniFilename of the initialization file. If this name is not fully qualified, Uniface uses the standard Windows search path for initialization files. 

## Return Values

The length of the string that was copied into value, not including the zero terminator. This function never returns an error. 

## Use

Microsoft Windows platforms only, in library ulib

## Description

This function is a wrapper for the Windows API function GetPrivateProfileString and follows the same rules. For extensive information about this function, visit the MSDN on-line documentation. 

    #include <h3gl.h>
    char val[200];
    ureadstringsyssetting("mysection", "mykey",
    "foobar", val, sizeof(val)-1, ugetprofile());

**Related Information**  

[ugetprofile](UGETPROFILE.md "Return a pointer to the name of the current .ini file.")

uwritestringsyssetting