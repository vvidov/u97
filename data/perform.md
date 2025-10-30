[📋 Table of Contents](../toc.md)

---

# perform

Call the specified 3GL function. 

perform{/noterm} "{_}Lit3GLFunctionName"

## Switches

/noterm the following sequence of processing is performed: 

  1. Keyboard input driver and *busy* indicator are disabled. 

  2. Keyboard setup is reset to its original value. 

  3. Lit3GLFunctionName is performed. 

  4. Keyboard is set to application mode. 

  5. Input driver and *busy* indicator are enabled. 

## Parameters

  * Lit3GLFunctionNameliteral name of the 3GL function to call. 

  * _ (underscore)puts the Lit3GLFunctionName in the dispatch list in lowercase characters (without the underscore). In this case, Lit3GLFunctionName can contain up to 15 characters. 

Otherwise, Lit3GLFunctionName is put in the dispatch list in uppercase characters and Lit3GLFunctionName can contain up to 16 characters. 

## Return Values

Table 1. Values returned in $statusValue | Description  
---|---  
-1 | An error occurred. $procerror contains the exact error.   
>=0 | Value returned by Lit3GLFunctionName. (Since Uniface expects -1 to be an error, it is not a good idea to return that value from the 3GL function.)   
  
Table 2. Values returned in $procerror following perform Value  |  Symbolic error  |  Meaning   
---|---|---  
-1121  |  <UPROCERR_3GL> |  The requested 3GL function was not found.   
  
## Use

Allowed in form components, and in service and report components that are not self-contained.

## Description

![Note icon](../images/note_icon.gif)Note: The perform statement has been superceded by activate for C call-out. For more information, see [Call-Out to 3GL](Call_out_to_3GL_Intro.md "You can call out to 3GL functions from Proc using the activate statement. The 3GL functions called could be your own functions, functions in existing libraries \(legacy code\), or even functions in operating system libraries.") and [Call-Out Using activate](Call_out_using_activate.md "Call-out using the activate statement is the preferred way of calling 3GL functions from Uniface Proc code. It is a bit more work than using perform, but it has many benefits, such as the ability to activate named operations, pass parameters, and execute operations remotely.").

The perform statement calls the specified 3GL Lit3GLFunctionName. A 3GL function can access and modify variables, fields, and occurrences in the form. 

![Note icon](../images/note_icon.gif)Note:  Any 3GL function that you call with perform should be declared to return a long value (in C). 

Although perform "%%variable" is accepted by the Proc compiler, it is not substituted at run time. 

## Function Name Limitations

The name of the Lit3GLFunctionName can up to 15 or 16 characters, depending on whether you use an underscore to change the case of the function name. You cannot combine uppercase and lowercase in a function name. 

The limits on the length of Lit3GLFunctionName are Uniface limitations and do not imply that the linker can handle functions of this length. 

## Example: Calling a 3GL Function 

The following example calls the 3GL function stringcheck: 

    ; trigger: Leave Field
    
    if ($fieldendmod = 0)
       done
    endif
    perform "_stringcheck"

**Related Information**  

[Call-Out Using perform](Call_out_using_perform.md "Call-out using the perform Proc statement is the traditional way of calling 3GL functions from Uniface Proc code. However, you cannot specify parameters, so data is commonly passed to and from 3GL code via Uniface general variables \(also known as registers\).")