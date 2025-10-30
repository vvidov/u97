[📋 Table of Contents](../toc.md)

---

# $LICENSE_OPTIONS

Set options for the Distributed License Manager (DLM).

$LICENSE_OPTIONS {=} {LM_LICENSE_FILE=LocationList} {,} {LM_NOTIFICATION=NumberOfDays} {,} {LM_TRANSCRIPT=NumberOfDays}{,} {LM_LOAD=uniface }

## Arguments

  * LM_LICENSE_FILEspecifies one or more locations, separated by semicolons (;), where the DLM is to check the Uniface licenses. These locations can include a local license file, license server, or both. 

The complete path to the file or DLM License Server must be provided. For a DLM License Server, the format is Port@Host, for example, 7188@DLMserver

![Note icon](../images/note_icon.gif)Note: The values for LocationList are case sensitive. If the path to a local license file contains embedded spaces, the path name must be surrounded by quotation marks.

  * LM_NOTIFICATIONwhen the application starts, displays a license expiration message in a dialog (which the user must confirm), starting the NumberOfDays before the date the license expires. 

  * LM_TRANSCRIPTwhen the application starts, displays a license expiration message in the transcript window (and log file), starting the NumberOfDays before the date the license expires. 

  * LM_LOADattempt to load the DLM DLLs from the specified location: 

    * unifaceload from the \common\bin directory in the Uniface installation 
    * dlmload from the DLM installation directory
  * NumberOfDaysany value from 0 (license expiration message is never displayed) through to 100. If omitted or set to a value less than 0, the default value of 30 is used. If set to a value greater than 100, the maximum value of 100 is used. Any other value generates an error message and informs the user that the value will be set to the default. 

## Defaults

Assignment file: |  application assignment files  
---|---  
Section: |  [SETTINGS]  
Default value: |  None  
  
## Description

If specified, this assignment file setting overrides the similar setting specified in the DLM. The DLM appends the setting to its license configuration file.

The implementation of DLM for Uniface does not support the following:

  * Remote license administration

  * Rolling trial license

For more information on functionality for redundant or multiple license servers, see the DLM License Installation Guide. 

## License Expiry Notification

By default, when a Uniface license will expire within 30 days, a dialog is displayed when the application starts, informing the user that the license will soon expire. The message is also displayed in the transcript window (and log file). You can control where and for how long this notification is displayed using the LM_NOTIFICATION and LM_TRANSCRIPT options.

To turn off the notification entirely, set both LM_NOTIFICATION and LM_TRANSCRIPT to 0. For example:

     $LICENSE_OPTIONS=LM_LICENSE_FILE=7188@DLMserver, LM_NOTIFICATION=0, LM_TRANSCRIPT=0

## Example: $LICENSE_OPTIONS

In the following example, both a local license file and a license server are specified. In addition, the default license expiry notification (in a dialog) is turned off and the message is added to the transcript window, starting 15 days before the license expires.

     $LICENSE_OPTIONS=LM_LICENSE_FILE="c:\DLM\license.xml";7188@DLMserver, LM_NOTIFICATION=0, LM_TRANSCRIPT=15