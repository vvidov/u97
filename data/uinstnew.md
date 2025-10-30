[📋 Table of Contents](../toc.md)

---

# uinstnew

Create a new instance of a Uniface 4GL component.

long uinstnew (UHACT hEnv, UCHAR* compName, UCHAR* compID,

      UCHAR* instName, int mode, UCHAR* propList,

      UHACT* phInst, long* pProcError);

## Parameters

  * hEnvenvironment handle as returned by uecreate or ueopen

  * compNamename of the component to be instantiated

  * compIDcomponent ID of the component specified in compName. This parameter is optional. If you provide a component ID, it will be checked against the ID of the compiled signature in the URR or UAR file. 

  * instNamename of the instance. This parameter is optional.

  * modedesired communication mode of the instance. Allowed values are:

    * UDEFAULT_COMM_MODEmode as specified in the signature definition

    * USYNC_COMM_MODEsynchronous mode

    * UASYNC_COMM_MODEasynchronous mode

  * propListAn optional, zero-separated list of instance properties. This mimics the functionality of the Proc command newinstance.Multiple instance properties must be separated by a zero character, and the list must he terminated by two zero characters, for example transaction=F\0attached\0\0. 

  * phInst(Output) the instance handle

  * pProcError(Output) the Proc error status, that is, the same value that would be returned by newinstance in $procerror. If you are not interested in this output, supply a zero value instead of a pointer. 

## Return Values

See [Call-In API Return Codes](Call_in_API_return_codes_Intro.md "Codes that can possibly be returned by functions from the 3GL call-in API are consistent with the values returned by the Proc function $procerror, unless noted otherwise.")

## Use

Library ucall

## Description

uinstnew is the 3GL counterpart of the Proc command newinstance. The functionality is largely the same, except that uinstnew works only with a handle, whereas newinstance can also work with an instance name.

Your application is responsible for deleting the instance, _as well as_ freeing the instance handle. Typically, you would use the following call sequence:

    uinstnew(hEnv, "SVC", 0, 0, /* Create the instance */
    UDEFAULT_COMM_MODE, 0, &hInst, 0);
    
    /* Do something with the instance ... */
    
    uinstdel(hInst, 0); /* Destroy the instance */
    ufreeh(&hInst); /* Free the instance handle */

## Example: uecreate, uedelete, ufreeh, uinstdel, uinstnew, uinstopr, and uopract

The following simple call-in program shows how to activate the EXEC operation of the service MYSVC. As usual, error checking has been omitted for the sake of brevity. 

     #include <h3gl.h>
    
    void main (void)
    {
    UHACT hEnv; /* Uniface environment */
    UHACT hIn; /* Instance handle */
    UHACT hOp; /* Operation handle */
    long opStat; /* Activate status return parameter */
    
    /* Create the environment */
    uecreate(1, 0, 0, "my.asn", 0, 0, &hEnv);
    /* Instantiate service MYSVC */
    uinstnew(hEnv, "MYSVC", 0, 0, UDEFAULT_COMM_MODE, 0, &hIn, 0);
    
    uinstopr(hIn, "EXEC", 0, &hOp); /* Instantiate the EXEC operation */
    uopract (hOp, &opStat, 0); /* Activate the operation */
    uinstdel(hIn, 0); /* Destroy the instance */
    
    uedelete(hEnv, 0); /* Shut down the environment */
    ufreeh (&hOp); /* Free the operation */
    ufreeh (&hIn); /* Free the instance */
    ufreeh (&hEnv); /* Free the environment handle */
    }

**Related Information**  

[uecreate](uecreate.md "Initialize the Uniface runtime for component call-in.")

[ufreeh](ufreeh.md "Free \(delete\) a handle.")

[uinstdel](uinstdel.md "Delete a component instance.")

uinstopr