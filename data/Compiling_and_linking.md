[📋 Table of Contents](../toc.md)

---

# Compiling and Linking 3GL

How you build your 3GL code depends on the purpose of the code.

  * If you are writing a call-in program (a 3GL application that executes Uniface components using either unifbeg or uecreate), you will compile your sources and then link them into an executable. In cases where this link is not possible, you might want to create a shared library rather than an executable, and use the u3gl program to call into your shared library. See Using the u3gl Program.

  * In all other situations (call-out, user-written connector, etc.) you will compile your sources and then link them into a shared library.

The commands used to compile and link a shared library or executable vary considerably across platforms. See [3GL Compile and Link Commands](Compile_and_link_commands_Intro.md "Compile and link commands are provided for each platform supported by Uniface.").

![Note icon](../images/note_icon.gif)Note: We support only the ANSI C compiler provided by the operating system vendor. On Microsoft Windows, Visual Studio 2005 (Visual C++ 2005) is required. On some platforms, an ANSI C compiler is not bundled with the operating system, and needs to be purchased separately. In particular, we do not support using the GNU C compiler, except on Linux where this is the default compiler. 

This is not to say that you cannot compile 3GL with another compiler. You are free to use the compiler of your choice, but you must discover for yourself how to do it, and we cannot guarantee that we can help you when problems arise. This is also the case if you use a language other than C. We have not done tests with other languages, and cannot tell you how to compile and link COBOL, Fortran, Basic, or Pascal code. 

When you create a shared library for use with Uniface, we recommend that you put that library in the Uniface lib directory (or on Windows, in the Uniface bin directory), together with all the other Uniface shared libraries, and that you include it in the [[USER_3GL]](USER_3GL_D79F549DEBB80ED75C694906D46F5ACD.html "Assignments in the section \[USER_3GL\] specify the Uniface 3GL extensions to be made available to Uniface.") section without a path name and without a suffix. Uniface knows what the suffix is for any given platform, and will add it for you if necessary. The operating system will know where to find the shared library by using the relevant environment variable. In a working Uniface installation, that environment variable is already set correctly, and your shared library will be found easily. If you follow these rules, you do not need to worry about platform-dependent path names or file suffixes, and it will be easier to keep your assignment files portable across multiple platforms.