[📋 Table of Contents](../toc.md)

---

# Call-Out to 3GL

You can call out to 3GL functions from Proc using the activate statement. The 3GL functions called could be your own functions, functions in existing libraries (legacy code), or even functions in operating system libraries.

The activate Proc statement enables you to make use of named operations, parameters, and remote execution. It provides more flexiblity than the perform statement. 

When using the activate statement, you need to create a signature and deploy it (in a UAR file or URR file). Signatures are created using the Signature Editor, within the Uniface Development Environment (the IDF). 

Both methods require that you create a shared library, and make the appropriate entries in the [USER_3GL] section of your assignment file. 

If you are migrating older Uniface code to Uniface V8 or higher, and you do not require any new functionality, you will probably want to keep using perform. For new development, however, we strongly recommend that you use activate.

**Subtopics**

  * Call-Out Using perform  
Call-out using the perform Proc statement is the traditional way of calling 3GL functions from Uniface Proc code. However, you cannot specify parameters, so data is commonly passed to and from 3GL code via Uniface general variables (also known as _registers_).
  * Call-Out Using activate  
Call-out using the activate statement is the preferred way of calling 3GL functions from Uniface Proc code. It is a bit more work than using perform, but it has many benefits, such as the ability to activate named operations, pass parameters, and execute operations remotely.
  * [Activate on Non-Windows Platforms](Activate_on_non_Windows_platforms.md)  
On non-Windows platforms, you need to create _call-out stub_ files, which are intermediate layers of C code.
  * [Activate Using Occurrence and Entity Parameters](Activate_using_occurrence_and_entity_parameters.md)  
When you activate a 4GL service, you have the possibility to pass parameters of type OCCURRENCE and ENTITY. The same possibility exists when activating a 3GL function, although 3GL code has no notion of a Uniface occurrence or entity. 
  * [Calling Windows GetLastError() Function](CallingWinApiFunctions.md)  
In a 3GL signature used to call Windows API functions, you can define a pseudo-operation with the name ULASTERROR rather than calling GetLastError().
  * Call-Out From Encrypt and Decrypt Triggers  
You can use the Encrypt and Decrypt triggers to encrypt data before storing and to decrypt data after retrieval. The Encrypt and Decrypt triggers typically (although not necessarily) call out to 3GL functions to do their job.

**Related Information**  

Specifying Libraries and Functions