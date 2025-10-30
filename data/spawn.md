[📋 Table of Contents](../toc.md)

---

# spawn

Pass the specified command to the operating system. 

spawn OSCommand

## Parameters

OSCommandoperating system command; can be a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. The string can be up to 255 bytes. 

## Return Values

Table 1. Values returned in $status  Value  |  Meaning   
---|---  
<0  |  An operating system error occurred.  
0  |  OSCommand was successfully spawned. $result is set to the value returned by OSCommand.  
  
## Use

Allowed in all Uniface component types.

## Description

The spawn statement clears the screen and passes the OSCommand to the operating system on which the application is running. In a client/server environment, this is the client machine. 

You may need to use the refresh statement to repaint the Uniface screen following spawn. 

The OSCommand is spawned as an asynchronous process, making it appropriate for interactive applications. To run a synchronous OS command and catch the result, implement an OS service and use activate to call the COMMAND operation on the service. For more information, see [Operating System Commands](OperatingSystemCommands.md "Uniface enables you to pass commands to the operating system and catch the returned output using the COMMAND and COMMANDOUT operations.").

## Windows

On Microsoft Windows platforms, you can spawn the command as a synchronous process by prefixing the command with a hash character (#). In the following example, the Uniface application is suspended until the program conv_val ends: 

     ; start conv_val to convert file specified in $1
    spawn "#conv_val.exe %%$1.raw"
    ; load processed values into $2
    fileload "%%$1.dat",$2

## Unix

Under Unix, a spawned process that detaches itself from the parent process can be used for interprocess communication. 

##  MS-DOS

  * To execute an MS-DOS command such as copy or del, you must invoke the MS-DOS command shell, command.com. For example: 
        
        ; delete the temporary file temp.dat
        spawn "dosprompt /c del temp.dat"

If the spawned command is found in your command path as an .exe or .com file, it is not necessary to include the command shell in OSCommand. 

  * To run a MS-DOS program, it is recommended that you use a .pif file. This gives you greater control over the environment in which it is run. For information on .pif files, see your Microsoft documentation. 

## Example: Getting OpenVMS Directory Listing

The following example uses the spawn statement to get a directory listing from the OpenVMS operating system: 

     ; trigger: Detail
    
    spawn "dir *.*"
    askmess "Press space bar to return."," ",-1
    refresh

## Example: Interactively Removing Print Files

The following example uses the spawn statement to interactively remove any print files (those ending in .p00 through .p99). This example uses the Unix rm command, which should be in the user's path (Unix systems only). 

     ; trigger: Detail
    spawn "rm -i *.p[0-9][0-9] "
    askmess "Press space bar to return."," ",-1
    refresh

For example, the form in the following figure uses the Detail triggers of the fields to spawn commands to the (Unix) operating system: 

![Graphical content.](../images/fig13_10.jpg)

The Proc code in the Detail triggers of each field in the form is: 

     ; trigger: Detail of Button "View Print Queue"
    spawn "lpq"
    refresh
    
    ; trigger: Detail of Button "Remove old print files"
    spawn "/bin/rm -i *.p[0-9][0-9]"
    refresh
    
    ; trigger: Detail of Button "View current directory"
    spawn "ls -l | /bin/pg"
    refresh
    
    ; trigger: Detail of Button "Print the selected files"
    if (print_files != "")
       spawn "lpr %%print_files%%%"
    else
       askmess "What do you want to print?","Continue"
    endif
    refresh

**Related Information**  

[refresh](refresh.md "Redraw the screen.")

[$result](result.md "Return the result of certain Proc statements and tree widget events.")

[Operating System Commands](OperatingSystemCommands.md "Uniface enables you to pass commands to the operating system and catch the returned output using the COMMAND and COMMANDOUT operations.")