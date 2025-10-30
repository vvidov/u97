[📋 Table of Contents](../toc.md)

---

# Call-Out Using activate

Call-out using the activate statement is the preferred way of calling 3GL functions from Uniface Proc code. It is a bit more work than using perform, but it has many benefits, such as the ability to activate named operations, pass parameters, and execute operations remotely.

The details about a function and its parameters are encapsulated in a _signature_ , which is an object in the Uniface Repository that describes a component and its operations. For details about creating signatures, see Defining Signatures. 

Before activating a 3GL routine, you must create a signature, compile that signature, and, if necessary, update your UAR or URR file. Most of the work in interfacing with existing 3GL code is in the manual creation of the signatures. Unfortunately, there is no command that generates a signature from a given shared library. In fact, this would not be possible, because information about parameters is not included in a shared library.

If a certain legacy function has parameters that have no equivalent in Uniface, you cannot activate it directly via the signature. For example, certain Windows API functions have Windows-specific parameter types. In cases like this, you need an intermediate layer of C code (also known as a wrapper) to resolve the incompatibility.

The following simple example is identical to the example we gave for perform, except that we'll now use activate. The environment is MS Windows, and we assume that your current directory is the top-level Uniface directory. Here are the steps to follow:

  1. Create a new signature with the name CONV

  2. Change the implementation from Modeled Component to C Component

  3. Create a new operation with the name UPCASE

  4. In the Details section of the Define Operation form for this operation, change the literal name from conv_upcase to UPCASE

  5. Add a IN/OUT parameter with name TEXT and data type String 

  6. Quit the IDF, then run idf.exe with the following commands to compile the signature. If you are using URR files, update the URR: 
         
         idf /sig conv
         idf /urr

  7. Create a form containing the following Proc code in the EXEC operation: 
         
         $1 = "the quick brown fox jumps over the lazy dog"
         ; perform UPCASE
         activate "CONV".UPCASE($1)
         message/info "%%$1"

  8. Create the C source acttest.c:
         
         #include <h3gl.h>
         #include <ctype.h>
         
         EXPORT void UPCASE ( char *buf )
         {
         char *p;
         for ( p=buf; *p; p++ ) /* Uppercase string */
         {
         if ( islower(*p) )
         *p = toupper(*p);
         }
         }

  9. Compile the C source with the command:
         
         cl acttest.c -LD -Felib\acttest.dll -I3gl\include

  10. Add the following entry to your assignment file:
         
         [USER_3GL]
         acttest(UPCASE)

  11. Test the form by running idf.exe with the switch /tst conv. You should see a pop-up form with the string in uppercase.

## Comparison to Perform

If you were to compare this with the perform example, you might notice these differences:

  * The C code is not calling Uniface functions, and the link command does not specify any Uniface libraries. In fact, with activate, you can call functions in any existing shared library that adheres to the standard C calling convention. For example, you can directly call Windows API functions in the kernel32.dll this way. The only reason we still include h3gl.h is because we would like to use the EXPORT macro to keep the code portable across platforms.

  * The pop-up window does not show the full string in uppercase, but only the first 40 characters of it. To understand this, look at the signature: the STRING parameter we added has the default length of 40 (like all Uniface Character fields for which we have not defined a size). So you always need to think about how long a string can be. This is inherent to the design of activate, because data must have the potential to be wrapped into network packets and transferred to a remote server. 

## Activate on a Remote Machine

If you activate a component on a remote machine using the Uniface Application Server, be aware that your compiled signature must be available both on the client and on the server. The reason why the server also needs it is because it can contain machine-specific information (such as the name of a DLL or a shared library). We recommend that you import your 3GL signature on the server, compile it, and update the local URR file. If you do not, the client-side activate will fail with status -50 (signature descriptor not found).

## Activate using Handles

You can use handles to component instances as parameters to 3GL callout operations. 

For an IN parameter, use the the C datatype UHACT. For OUT and INOUT parameters use UHACT*. In the 3GL code you can call operations on the IN and INOUT handles; for OUT handles you can do uinstnew() to create them in your 3GL code, and afterwards the returned handle can be used by the 4GL to call operations on the handle.

It is necessary to keep your own instance administration. Any instance created in 3GL is not deleted by Uniface until uinstdel() is called on it in 3GL, or deleteinstance in Prco.. You could leak instances if not careful.

**Related Information**  

[activate](activate.md "Starts an operation on a specified component.")

[Calling Windows GetLastError() Function](CallingWinApiFunctions.md "In a 3GL signature used to call Windows API functions, you can define a pseudo-operation with the name ULASTERROR rather than calling GetLastError\(\).")

[Activate on Non-Windows Platforms](Activate_on_non_Windows_platforms.md "On non-Windows platforms, you need to create call-out stub files, which are intermediate layers of C code.")

[Activate Using Occurrence and Entity Parameters](Activate_using_occurrence_and_entity_parameters.md "When you activate a 4GL service, you have the possibility to pass parameters of type OCCURRENCE and ENTITY. The same possibility exists when activating a 3GL function, although 3GL code has no notion of a Uniface occurrence or entity.")

Call-Out Using perform

Signatures