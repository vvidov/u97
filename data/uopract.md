[📋 Table of Contents](../toc.md)

---

# uopract

Activate a component operation.

int uopract (UHACT hOpr, long* pStatus, long* pProcErr);

## Parameters

hOprThe handle to the operation to be activated, as returned by uinstopr

pStatus(Output) The activation status ($status). 

If you are not interested in this output, supply a zero value instead of a pointer. 

pProcErr(Output) The activation error status ($procerror). 

If you are not interested in this output, supply a zero value instead of a pointer. 

## Return Values

For more information, see [Call-In API Return Codes](Call_in_API_return_codes_Intro.md "Codes that can possibly be returned by functions from the 3GL call-in API are consistent with the values returned by the Proc function $procerror, unless noted otherwise.").

## Use

Library ucall

## Description

With this function, you can activate an operation in an instantiated component, after you have obtained a handle to the operation by a call to uinstopr and (optionally) provided parameters. The function uopract is the 3GL equivalent of the 4GL activate Proc statement, and can return the same error codes. 

Note that, although the pStatus and pProcErr variables are optional, it is good programming practice to supply them, and to examine the status codes after return from uopract. If you do not use these parameters, you have no way of knowing whether your operation was successfully activated or what its return status was.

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

[uinstopr](uinstopr.md "Return the handle to an operation.")

[activate](activate.md "Starts an operation on a specified component.")