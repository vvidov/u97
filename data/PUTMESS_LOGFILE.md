[📋 Table of Contents](../toc.md)

---

# $PUTMESS_LOG_FILE

Copy the message frame contents to one or more files. 

$PUTMESS_LOG_FILE | $PUTMESS_LOGFILE {=} Filename | {/append} 

$PUTMESS_LOG_FILE | $PUTMESS_LOGFILE {=} Filename {, totalsize=n} {, count=p}

$PUTMESS_LOG_FILE | $PUTMESS_LOGFILE {=} NONE

## Arguments

Argument |  Meaning  
---|---  
Filename |  Full path name to the output log file; can have a maximum length of 64 characters. The name can include one or more of the following identifiers, in any order, to differentiate individual log files. 

  * %pprocess ID of the started application. If specified, /append is ignored.
  * %ttime stamp. Using this adds an extra performance penalty, because the file names must also be saved.
  * %hhost name
  * %uuser name

totalsize=n |  Total disk space in kilobytes that can be used for all rotating log files together. This size will not be exceeded. If not specified, the default value is 10000 (10 MB).   
count=p |  Number of files used in rotating log files. See Rotating Log Files. The minimum value of count is 2. There is no maximum. However, there is a lower limit to the log file size of 3 KB. If the combination of totalsize and count produce a file size that is less than that, the count will be reduced to achieve the minimum file size.  ![Note icon](../images/note_icon.gif)Note: Rotating through a large number of files imposes a large overhead and performance penalty.  
/append |  Append any message frame information to the specified Filename. See Using /append  
NONE |  Do not create log files for Uniface Router or Uniface Server processes. If specified, use uppercase.   
  
## Defaults

Assignment file: |  Any application assignment file  
---|---  
Section: |  [SETTINGS]  
Default value: |  None  
  
## Description

![Note icon](../images/note_icon.gif)Note:  It is recommended that you use $PUTMESS_LOG_FILE only during development and testing. Using it in a production environment can result in many large log files that use up valuable disk resources. 

$PUTMESS_LOG_FILE directs a copy of the message frame information for the application to a log file Filename. The file contains a complete record of all output to the message frame, that is, the file is not cleared when the message frame is cleared. This means the log file can become very large if a large application is run. To control this, consider using rotating log files.

When a new file is created, a file banner is written to the file with information about the application. For rotating log files each banner line starts with the [logsegmentN]. For non-rotating files, the banner starts with [startup].

If the Filename already exists when the application starts using $PUTMESS_LOG_FILE, the file's contents are cleared, unless /append is used, in which case the logging information is added to the file. 

## Rotating Log Files

Adding the optional totalsize=n and count=p parameters enables you to use rotating log files. The first and most recent file always has the name specified in the assignment setting. 

When the file size reaches the maximum size, as determined by the totalsize divided by the count, the file is renamed, appending _1, and logging continues in a newly created file with the name specified in the assignment. When this file reaches the specified maximum size, the _1 file is renamed to _2, and the new file has _1 appended, and logging continues in a newly created file. This process is repeated until the number of log files matches the value of count, and then the oldest is deleted as new log files are created. As files are renamed, any existing file with that name is deleted. 

As the log proceeds through the rotation, the oldest part of the log is deleted. Make sure you have defined a totalsize large enough to maintain a reasonable history, otherwise error messages written earlier may be lost. 

If an error occurs during the rotation and it is no longer possible to guarantee that the total file size is below the totalsize argument, logging will stop. The error will be written to a uniface_app_type_%p.log in the working directory of the application, not in the directory specified for the $PUTMESS_LOG_FILE.

## Using /append

You can use /append for rotating files to continue the rotation. If files exist with the same name and sequence numbers they will continue to be used. 

![Note icon](../images/note_icon.gif)Note: Never share rotating log files over multiple concurrent sessions. The size calculations will not be accurate.

For non-rotating log files, /append can be useful when two sessions are started, either simultaneously or sequentially. The file will contain the logging information from both sessions. 

If /append is not defined, the file will contain only the logging information of the last session. 

## Log Files for Multiple Server Processes

For the Uniface Router or Uniface Server, there can be multiple server processes running concurrently, so the default behavior is always to create a unique log file for each Router and each Server instance, even if you do _not_ specify $PUTMESS_LOG_FILE. 

If you do _not_ want log files to be created, either for the Uniface Router or for the servers, use the NONE option of $PUTMESS_LOG_FILE in the appropriate assignment files to suppress their creation.

In this example, if 214 were the process ID of the running application, the log file name would be named myapp214.log. 

     $PUTMESS_LOG_FILE=myapp%p.log

**Related Information**  

$TRANSCRIPT_LOG_FILE

[$putmess](putmess.md "Return or set the contents of the message frame.")

[Messages and Log Files](LogFiles.md "All Uniface applications can be configured to create log files that document actions and events, as well as warning and error messages. You can use Proc instructions to generate messages and assignment settings to generate log files. You can also control the type of events that are logged.")