[📋 Table of Contents](../toc.md)

---

# unifmes

Get the text of a Uniface error message. 

int unifmes (unsigned char* Buffer);

## Parameters

Bufferthe message (Output) 

## Return Values

The number of bytes returned (not including the zero terminator) 

## Use

Library yrtl

## Description

unifmes copies the text of the Uniface startup error message, which would normally be displayed on standard output or the transcript window, to the specified buffer. This function can be called from a 3GL call-in application when the call to unifbeg has failed, so it can display the error message. buffer should be large enough to hold a typical Uniface startup error message (200 bytes is a safe size).

The following call-in program starts the Uniface environment with unifbeg, deliberately asking for a non-existing startup shell to cause it to fail, then uses unifmes to print the exact error message.

    #include <h3gl.h>
    #include <stdio.h>
    
    void main (void)
    {
    char buf[200];
    
    usetparm(0, "a_nonexisting_startup_shell.aps", "");
    unifbeg(0);
    unifmes(buf);
    printf(msg, "unifbeg() failed, error %d (%s)\n", ret, buf);
    }

**Related Information**  

[unifbeg](UNIFBEG.md "Start an application, or initialize the Uniface environment, so forms can be executed.")