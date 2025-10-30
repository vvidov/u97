[📋 Table of Contents](../toc.md)

---

# putmess

Append text to the message frame. 

putmess {MessageText} 

## Parameters

MessageTextstring, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. If MessageText is omitted, an empty line is added to the message frame. 

## Return Values

None

## Use

Allowed in all Uniface component types except static and dynamic server pages.

## Description

The putmess statement appends MessageText to the text already present (if any) in the message frame. (The contents of the message frame are available to the application with the function $putmess.) 

The putmess statement is ignored in an Asynchronous Interrupt trigger if the user is currently in the message frame when the Asynchronous Interrupt trigger is activated. 

You can dump the contents of the message frame to a file when you are in the Proc debugger. 

## Batch Mode

In batch mode, the putmess statement writes the message directly to the screen or batch log file, depending on your operating system settings. 

## Example: Putting Message Information in the Message Frame 

The following example shows how the putmess statement is used to put message information in the message frame: 

    ; trigger: Execute
    CUSTNAME.CUSTOMER = $1
    COUNTRY.CUSTOMER = $2
    retrieve
    if ($status < 0)
       putmess "Retrieve problem. No printout."
       apexit ; end application
    else
       print "SALESLASER","A"
       putmess "Printout sent to LaserJet II"
    endif

For an example of how to dump the contents of the message frame to a timestamped file, see the macro statement. 

**Related Information**  

$PUTMESS_LOG_FILE

[askmess](askmess.md "Display a message and wait for the user's response.")

[clrmess](clrmess.md "Clear all text from the message frame and message line.")

[filedump](filedump.md "Copy the contents of the source object to the specified file.")

[help](helpnative.md "Display help information, either a Uniface help message or information from the native help system \(HTML page or WinHelp\).")

[macro](macro.md "Place structure editor input in the event input queue.")

[message](message.md "Display the specified string in the message line of the startup shell.")

[$putmess](putmess.md "Return or set the contents of the message frame.")