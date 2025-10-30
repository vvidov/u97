[📋 Table of Contents](../toc.md)

---

# Call-In Using unifbeg and urun

The simplest way of calling a Uniface component from 3GL code is to use the 3GL functions unifbeg, urun, and unifend. 

Using unifbeg and urun has been available in Uniface from the very beginning. Using this method, you can only run a form or service via the EXEC operation; there is no possibility to call specific operations, pass parameters, or execute remotely. Code to do call-in using this method typically looks like this:

    #include <umsw3gl.h>
    unifbeg(...); /* Initialize the Uniface environment */
    urun(...); /* Run some form or service */
    unifend(...); /* Shut down the Uniface environment */

Here is a working example that runs the form ENT.

    #include <h3gl.h>
    void main (void)
    {
    (void)unifbeg(1); /* Start Uniface environment in batch mode */
    (void)urun("ent", 0, 0, 0, 0); /* Run form ENT with default size/position */
    (void)unifend(-1); /* Shut down the Uniface environment */
    }

For a detailed description of each function and its parameters, see APIs: 3GL Functions. Because urun can be used only to run only forms (not services or reports), and does not allow for calling arbitrary operations, passing parameters, and executing remotely, we strongly recommend that you use the functions provided by the Call-in API. 

## Assignment File and Startup Shell

There is an issue regarding which assignment file and startup shell to be used by this program. In Uniface V7 and earlier versions, this information was contained in the dummy application that you had to link to. However, in Uniface V8 and beyond, there is no longer such a thing as a linked dummy application. Unlike uecreate, unifbeg does not have parameters for these. So how do we specify which assignment file and startup shell to use? 

The solution is to insert a call to the usetparm function with code zero, and the name of the startup shell as a parameter, before the call to unifbeg. You must specify the name of the startup shell file, that is, including the .aps suffix, rather than just the name of the startup shell. For example, if you specify foobar.aps, Uniface will first read foobar.asn and then foobar.aps.

The example given above now looks like this 

    #include <h3gl.h>
    void main (void)
    {
    /* Tell unifbeg use foobar.aps/foobar.asn */
    (void)usetparm(0, "foobar.aps", "");
    (void)unifbeg(1); /* Start Uniface environment in batch mode */
    (void)urun("ENT", 0, 0, 0, 0); /* Run form ENT with default size/position */
    (void)unifend(-1); /* Shut down the Uniface environment */
    }

With this added code, the application will attempt to process foobar.aps as well as foobar.asn, if they can be found. If the .aps file cannot be found, you will get the message 0008 - Failed to activate Start-up shell screen. 

It will still work, except that you have no way of executing any initializing 4GL code (this is normally done in the EXEC operation of the startup shell). If the assignment file is missing, there is no error message and the program continues as normal, using usys.asn only.

**Related Information**  

unifbeg

urun