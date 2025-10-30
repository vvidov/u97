[📋 Table of Contents](../toc.md)

---

# urun

Run a Uniface form, similar to using the run Proc statement. 

long urun (unsigned char* Form, int Vpos, int Hpos, int Vsize, int Hsize);

## Parameters

  * Formname of the form to be executed, in uppercase or lowercase. It makes a difference whether you use the .frm suffix, as described below. 

  * Vposvertical position of the form (Character mode only) 

  * Hposhorizontal position of the form (Character mode only) 

  * Vsizeheight of the form (Character mode only) 

  * Hsizewidth of the form (Character mode only) 

## Return Values

Under normal working conditions, the urun function returns the value returned by the Execute trigger if it contains a return or exit statement. If these are not encountered, the following values can be returned: 

Table 1. Values returned by urun Value  |  Meaning   
---|---  
10  |  The user left the form with ^QUIT   
9  |  The user left the form with ^ACCEPT   
0  |  The form did not contain an edit or display statement in the Execute trigger.   
-1  |  The form could not be found.   
-3  |  The form is non-modal and, therefore, cannot be executed with urun.   
  
If the form name does not contain the .frm suffix, and something fails when starting the form, urun can return error codes related to the activate command.

## Use

Library yrtl

## Description

urun is used to start a Uniface form. If your main application is a 3GL application, it is required that you have successfully called unifbeg before you call urun. Once a form has started, Uniface has control until the form ends execution. Control then returns to the 3GL program or module. 

![Note icon](../images/note_icon.gif)Note: Only modal forms can be started by urun.

Beginning with Uniface V8, urun uses the activate Proc command internally to run the form, which is different behavior when compared to Uniface V7 and earlier: 

  * You must have a compiled signature for the form available, for example, in your URR or UAR file.

  * The parameters for form position and size are ignored.

  * urun can return a variety of error codes related to activate, as described in [Call-In API Return Codes](Call_in_API_return_codes_Intro.md "Codes that can possibly be returned by functions from the 3GL call-in API are consistent with the values returned by the Proc function $procerror, unless noted otherwise.").

  * urun sets the value of $SEARCH_DESCRIPTOR to DBMS_FIRST, even if you specify differently in your assignment file.

To make urun behave the way it did in Uniface V7 and earlier in a character-mode screen, specify the form name with the .frm suffix, for example:

    urun("ent.frm", 2, 2, 70, 20);

The Vpos and Hpos parameters are used to position the top left corner of the form in the character-mode screen. The top left-hand corner of a screen is at position (0,0). Similarly, the Vsize and Hsize parameters can be used to alter the height and width of the form. All these parameters have no effect in a GUI application. If Vpos, Hpos, Vsize, and Hsize are zero, the default values defined for the form are used.

The following character mode call-in program starts the Uniface environment and runs two different forms of different sizes, one after the another, positioning them at different places on the screen. This has the visual effect of two forms on one screen, although of course only one is active at any one given time. This program was tested on Sun Solaris.

    #include <h3gl.h>
    
    #define ENT1 (unsigned char*)"ENT1.frm"
    #define ENT2 (unsigned char*)"ENT2.frm"
    
    void main ()
    {
    (void)unifbeg(0); /* Initialize Uniface in interactive mode */
    
    (void)urun(ENT1, 2, 10, 0, 0); /* Run ENT1 on row 2, col 10 */
    (void)urun(ENT2, 12, 30, 0, 0); /* Run ENT2 on row 12, col 30 */
    
    (void)unifend(-1); /* Shutdown and terminate program */
    }

**Related Information**  

[unifbeg](UNIFBEG.md "Start an application, or initialize the Uniface environment, so forms can be executed.")

[unifend](UNIFEND.md "Shut down or suspend the Uniface environment started by unifbeg")

[Call-In Using unifbeg and urun](Callin_using_UNIFBEG_and_URUN.md "The simplest way of calling a Uniface component from 3GL code is to use the 3GL functions unifbeg, urun, and unifend.")