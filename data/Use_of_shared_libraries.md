[📋 Table of Contents](../toc.md)

---

# Shared Libraries

A shared library is a library of compiled 3GL code that is built in such a way that it can be loaded at run time, the code (though not the data) being shared by different applications. This is in contrast with static linking of relocatable code in the executable, where each process had its own copy of the code. 

Prior to Uniface V8, shared libraries were used only on Windows platforms. Beginning with Uniface V8, shared libraries are used on all platforms, but they are called differently on different platforms.

Table 1. Names for Shared Libraries per PlatformPlatform | Name  
---|---  
Windows | DLL (Dynamic Link Library)  
Unix / Linux | Shared library or shared executable  
OpenVMS | Shared image  
iSeries (AS/400) | Service program  
  
We use the neutral term _shared library_ , except when discussing platform-specific issues, in which case we will use the local terminology.

The use of shared libraries has the following impact:

  * You make a shared library and its entry points known to Uniface by adding an entry to the assignment file. On all platforms, this is now done in the assignment file using a new assignment section called [USER_3GL]. For more information, see [[USER_3GL]](USER_3GL_D79F549DEBB80ED75C694906D46F5ACD.html "Assignments in the section \[USER_3GL\] specify the Uniface 3GL extensions to be made available to Uniface.").

  * Shared libraries will work only if the environment is set correctly, and if the shared libraries are compatible with those of the software Uniface communicates with (for example, the Oracle shared libraries). The error messages, and the way to set the environment, are platform-specific. For more information, see [Loading Shared Libraries](Loading_of_shared_libraries.md "Shared libraries can be loaded statically at startup or dynamically at runtime.").

  * Any 3GL code that is called from Uniface must reside in a shared library. Most third-party code will be available in shared library format, but you might encounter older legacy software that is only available in relocatable archives. It will not be possible to call such code from Uniface directly, although it might be possible to wrap a shared library around it so it can be called indirectly.