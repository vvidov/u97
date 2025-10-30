[📋 Table of Contents](../toc.md)

---

# C, C++, and Other 3GLs

Uniface provides an API that makes it possible to integrate Uniface applications and programs created in 3GL programming languages such as C, C++, Visual Basic, Cobol, Fortran, and Pascal.

Uniface is a fourth-generation language (4GL) tool. A typical feature of 4GLs is that compiled intermediate code is dynamically executed by a runtime interpreter. While 4GLs typically offer a broad range of high-level functionality, they generally lack the basic functionality that is commonly provided by a so-called third-generation language (3GL). Many applications might need to have both types of functionality4GL code for productivity and portability, and 3GL code for specialized low-level tasks, or to interface with other code written in a 3GL. 

The most common 3GLs are C, C++, Visual Basic, Cobol, Fortran, and Pascal. It is possible for Uniface to interface with code written in any of these languages, but because Uniface is itself written in C and C++, the interface is heavily biased towards C. Uniface provides include files only for C. 

Although the Java and C# language can be considered 3GLs, their dependency on their respective runtime environments makes for a different type of interfacing that falls outside the scope of this documentation.

At one time, 3GL was also used to build a Uniface application, but this is no longer the case. The current Uniface architecture uses shared libraries to access 3GL code, rather than a dispatch table that must be linked into a user executable. Customers who do not make explicit use of 3GL code no longer need to have a C compiler, and need not be concerned with linking an application. However, because there are differences between the current version of Uniface and earlier versions (Uniface V7 and earlier), there is still useful information to be found here.

Uniface can use, or be used by, 3GL code in the following ways:

  * Calling 3GL code from the Uniface Proc language (commonly called 3GL call-out) 

  * Executing Uniface components from 3GL code (commonly called 3GL call-in) 

  * Implementing a user-defined packing code for a data type not supported by Uniface 

  * Implementing a user-defined database driver to access a database not supported by Uniface 

  * Implementing user-defined data encryption using the Encrypt and Decrypt triggers 

  * Implementing custom password validation and/or network data encryption via the security driver 

  * Posting asynchronous messages to Uniface using the Postmessage API 

**Subtopics**

  * Uniface and 3GL  
When you build a Uniface application, you might occasionally find that some tasks cannot be done optimally, or even not at all, in Proc code. You might also find that the Uniface application needs to use legacy code that is available only in 3GL, or it might be required to embed Uniface components in a new or existing 3GL application.
  * [Call-Out to 3GL](Call_out_to_3GL_Intro.md)  
You can call out to 3GL functions from Proc using the activate statement. The 3GL functions called could be your own functions, functions in existing libraries (legacy code), or even functions in operating system libraries.
  * [Call-In From 3GL](Call_in_from_3GL_code_intro.md)  
_Call-in from 3GL_ is the Uniface terminology for executing Uniface components from 3GL code, which could be either a stand-alone 3GL program, or a 3GL function that is called from Uniface with perform or activate.
  * Obsolete 3GL Functions  
Some Uniface 3GL functions that were previously available or documented are obsolete. 
  * [3GL Compile and Link Commands](Compile_and_link_commands_Intro.md)  
Compile and link commands are provided for each platform supported by Uniface.

**Related Information**  

APIs: 3GL Functions

Database Connector Interface

Security Drivers for SMTP Authentication

[Encrypt](Encrypt.md "Used to encrypt data in a field when writing to the database, so the developer can implement secure systems.")

[Decrypt](Decrypt.md "Used to decrypt data for a field when reading from the database, so that the developer can implement secure systems.")