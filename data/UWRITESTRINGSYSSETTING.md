[📋 Table of Contents](../toc.md)

---

# uwritestringsyssetting

Copies a string to a specified section of a specified ini file. 

int uwritestringsyssetting ( char* section, char* key, char* value, char* iniFile);

## Parameters

  * sectionname of the section to which the string will be copied. If the section does not exist, it will be created. 

  * keyname of the key to be associated with the string. If the key does not exist in section, it will be created. If key is NULL, the entire section is deleted, including _all_ keys within the section. 

  * valuestring to be written to the file. If NULL, the key pointed to by the key parameter is deleted. 

  * iniFilename of the initialization file 

## Return Values

Table 1. Values Returned by uwritestringsyssettingValue | Meaning  
---|---  
<>0 | Success. The string was copied to the initialization file.  
0  | The function failed. To get extended error information, call the Windows function GetLastError.   
  
## Use

Microsoft Windows platforms only, in library ulib

## Description

This function is a wrapper for the Windows API function WritePrivateProfileString and follows the same rules. For extensive information about this function, visit the MSDN on-line documentation Web site. 

    #include <h3gl.h>
    uwritestringsyssetting("mysection","mykey,"myvalue",ugetprofile());

**Related Information**  

[ugetprofile](UGETPROFILE.md "Return a pointer to the name of the current .ini file.")

[ureadstringsyssetting](UREADSTRINGSYSSETTING.md "Read a string from the specified section of a specified ini file.")

[Calling Windows GetLastError() Function](CallingWinApiFunctions.md "In a 3GL signature used to call Windows API functions, you can define a pseudo-operation with the name ULASTERROR rather than calling GetLastError\(\).")