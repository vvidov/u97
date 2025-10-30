[📋 Table of Contents](../toc.md)

---

# 3GL Migration Issues 

When you migrate from Uniface V7 (or earlier) to Uniface V8 (or later), you are likely to encounter differences affects 3GL. If you build Uniface applications on non-Windows platforms, this will affect you even if you do not do any 3GL development.

## Linking

The major 3GL-related change in Uniface V8 is the use, on all platforms, of shared libraries. In previous versions, shared libraries were used only on Windows platforms (known locally as DLLs). This obviously changes the way in which you build and link your user 3GL code, but it also means that there is no longer a step required to link your application.

With Uniface V7 on Unix and OpenVMS, you needed to link every Uniface application into an executable. This was necessary because Uniface V7 did not do any dynamic loading, and everything had to be linked together, using a so-called dispatch table containing a table of function names and addresses. In Uniface V8 and up, you no longer link an application. Instead, you use a pre-linked executable named uniface to run your startup shell code. Connectors and 3GL code (which in Uniface V7 you needed to specify in the startup shell definition) are now located dynamically by means of entries in the assignment file. 

In Uniface V8 it is not possible, as it was in Uniface V7, to specify an assignment file in the Startup Shell definition. Beginning with Uniface V8.4, this field has been removed from the Startup Shell Editor form, together with the fields for 3GL Modules and Libraries and Connectors and the command button 3GL List. This again makes it clear that the startup shell is used only to define runtime behavior, and not for configuration or linking. 

Because there is no longer the need to link an application on Unix and OpenVMS, the installation of Uniface no longer requires a C compiler. You need a C compiler only when you want to do 3GL development. In fact, we require a C++ compiler even if you do not use any C++, because Uniface itself is partly written in C++.

## Call-out

When you develop 3GL code to be called by Uniface (call-out code), you no longer link the compiled object code into an executable. Instead, you link the compiled code into a shared library, which is then loaded dynamically by Uniface. Entry points in the shared library must be specified in the [[USER_3GL]](USER_3GL_D79F549DEBB80ED75C694906D46F5ACD.html "Assignments in the section \[USER_3GL\] specify the Uniface 3GL extensions to be made available to Uniface.") section of the assignment file. Note that this is also the case on Windows, where there is no longer a [DEMANDLOAD] section in the .ini file, as there was in Uniface V7.

## Call-in

When you create a call-in application, you do need to link an executable. The difference between Uniface V7 and earlier versions is that you do not need to create a dummy startup shell and dummy application. The Uniface run-time executable will locate connector and 3GL code in the same way as a normal application, that is, by using entries in the assignment file. It is also possible to link a shared library and use the service program u3gl to execute the code (see Using the u3gl Program). The commands necessary to compile C sources, link a shared library, and link an executable, can be found in [3GL Compile and Link Commands](Compile_and_link_commands_Intro.md "Compile and link commands are provided for each platform supported by Uniface.").

If you migrate call-in code from Uniface V7 to Uniface V8, be sure to remove the dummy UXMAIN function. This was necessary in Uniface V7, but is not longer needed in Uniface V8. In fact, if you do not take it out, your program will not work.