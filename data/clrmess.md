[📋 Table of Contents](../toc.md)

---

# clrmess

Clear all text from the message frame and message line. 

clrmess

## Return Values

None

## Use

Allowed in all Uniface component types.

## Description

The clrmess statement clears all text from the message frame. The store and erase statements also clear the message frame. 

![Note icon](../images/note_icon.gif)Note: In the Debugger, clrmess is disabled by default. To enable it, choose View ► Settings ► Message frame.

The following example shows the use of the clrmess statement: 

    ; trigger: Execute
    
    clrmess
    putmess "Form %%$formname loaded at %%$time."
    edit

**Related Information**  

[askmess](askmess.md "Display a message and wait for the user's response.")

message

[putmess](putmess.md "Append text to the message frame.")

[$putmess](putmess.md "Return or set the contents of the message frame.")