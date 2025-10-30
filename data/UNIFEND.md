[📋 Table of Contents](../toc.md)

---

# unifend

Shut down or suspend the Uniface environment started by unifbeg

int unifend (level);

## Parameters

levelnumber specifying whether Uniface should be shut down or suspended. 

Table 1. Level for unifend Value of Level  |  Meaning   
---|---  
-1  |  Shut down Uniface and terminate the program   
0  | Return control of keyboard to the 3GL application  
1 | Clear screen and return control of keyboard and screen to the 3GL application  
  
## Return Values

Table 2. Values returned by unifend Value  |  Meaning   
---|---  
1  |  The Uniface environment was successfully shut down   
  
## Use

Library ulib

## Description

unifend can be called from a 3GL call-in application to shut down or suspend the Uniface environment. If the level parameter is -1, unifend will shut down the Uniface environment as well as terminate the program (so control is not passed back to your application). If level is one, the screen is cleared and control of the keyboard and screen is returned to the calling 3GL. Additionally, for a character-mode application only, the *Busy* indicator will be turned off, and the cursor will be positioned on the bottom line of the screen.

The Uniface environment must be reinitialized with unifbeg if Uniface service routines are required after a unifend. 

## Example: unifbeg, unifend, and urun for simple call-in

The following C code performs a straight-forward call-in: 

    #include <h3gl.h>
    void main (void)
    {
    /* Tell unifbeg to use myapp.aps/myapp.asn */
    usetparm(0, "myapp.aps", "");
    unifbeg(0); /* Start Uniface interactive environment */
    urun("FRM", 0, 0, 0, 0); /* Run form FRM with default size/position */
    unifend(-1); /* Shut down the Uniface environment */
    }

## Example: unifbeg, unifend, and urun with multiple forms

The following character mode call-in program starts the Uniface environment and executes two different forms. It then instructs Uniface to suspend itself and position the cursor on the bottom left corner of the screen so it can print a message there and read a keystroke from the keyboard. It then re-initializes the environment and executes two more forms before finally shutting down. 

    #include <h3gl.h>
    #include <stdio.h>
    #define PROMPT "User: Please enter a keyboard character > "
    main()
    {
    char ch;
    unifbeg(0); /* Initialize Uniface in interactive mode */
    
    /* Run FORM1 with default size and position */
    urun("FORM1", 0, 0, 0, 0);
    /* Run FORM2 with default size and position */
    urun("FORM2", 0, 0, 0, 0);
    
    unifend(1); /* Position cursor in bottom left corner */
    
    printf(PROMPT); /* Prompt user */
    ch = getchar(); /* Read character from keyboard */
    
    unifbeg(0); /* Resume Uniface */
    
    /* Run FORM3 with default size and position */
    urun("FORM3", 0, 0, 0, 0);
    /* Run FORM4 with default size and position */
    urun("FORM4", 0, 0, 0, 0);
    
    unifend(-1); /* Shutdown and terminate program */
    }

**Related Information**  

[unifbeg](UNIFBEG.md "Start an application, or initialize the Uniface environment, so forms can be executed.")

urun