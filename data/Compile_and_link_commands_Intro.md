[📋 Table of Contents](../toc.md)

---

# 3GL Compile and Link Commands

Compile and link commands are provided for each platform supported by Uniface.

Uniface provides include files for the C compiler and libraries in the \uniface\3gl directory. Depending on the API being used, one or more of these files will be required for compiling. All of the libraries can be specified to the linker.

The \uniface\3gl (or equivalent) directory of the installation contains a makefile.inc, and on VMS we provide a command file called cclink.com. These files contain the basic compile and link commands and qualifiers used to build Uniface on that platform. Optionally a symbol defining the platform libraries used in link Uniface is also provided. Please examine these files carefully when considering how to compile and link your own 3GL.

These commands use the minimum set of compile flags and link libraries needed to produce simple call-in and call-out code. Depending on what your code does, you might need additional flags or link libraries.

![Note icon](../images/note_icon.gif)Note: We consistently link with all the core Uniface shared libraries (ucall, urtl, ulib, and yrtl) even if they are not necessary. For example, a call-in program typically needs to link only with the ucall library, but there is no harm in specifying all of them; doing so will keep your scripts or makefiles easier to maintain.

## OpenVMS

On OpenVMS, you must always create an options file (Optfile) before you can link an executable or shared library. The function of this file is to specify entry points and to match information (for a shared library) and additional link libraries (both for a shared library and executable). By convention, an Optfile has the suffix .opt. 

An Optfile for a shared library will look like the following:

     SYMBOL_VECTOR=(FUNCTION1=PROC, FUNCTION2=PROC, ...)
    GSMATCH=EQUAL,82,0
    [.LIB]USL_UCALL.EXE/SHARE
    [.LIB]USL_URTL.EXE/SHARE
    [.LIB]USL_ULIB.EXE/SHARE
    [.LIB]USL_YRTL.EXE/SHARE

whereas an opt-file for an executable needs to contain only the following:

     [.LIB]USL_UCALL.EXE/SHARE
    [.LIB]USL_URTL.EXE/SHARE
    [.LIB]USL_ULIB.EXE/SHARE
    [.LIB]USL_YRTL.EXE/SHARE

On OpenVMS, a shared image can be dynamically loaded only if a logical has been defined for it. The name of that logical is then what you use in the [[USER_3GL]](USER_3GL_D79F549DEBB80ED75C694906D46F5ACD.html "Assignments in the section \[USER_3GL\] specify the Uniface 3GL extensions to be made available to Uniface.") section, rather than the physical file name. You must use the fully qualified name for the shared image. For example, you might define:

     define my3gllib d$user:[uniface.8401.lib]my3gl.exe

and use an assignment like this:

     [USER_3GL]
    my3gllib(function1, function2, ...)

## iSeries

If you need to compile more than one C source, you must repeat the crtcmod command for each source (you can compile only one source at a time). Object files in the crtsrvpgm and crtpgm commands must be specified in the format Library/Program.

Before you can create the service program with the crtsrvpgm command, you must create an export file that contains a list of functions that will be exported by this service program (this is very similar to the .opt file on OpenVMS). By default, crtsrvpgm looks for a member in the file QSRVSRC with the same name as the service program, but you can specify another location by using the SRCFILE parameter. You might have to create the QSRVSRC file with the crtsrcpf command.

For example, suppose you want to create a service program called ALL3GL that exports the function USCALLOUTCALLOUTSIG. You then create the source physical file QSRVSRC in your current library, and, in this file, you create the member ALL3GL containing the following lines:

     STRPGMEXP PGMLVL(*CURRENT) LVLCHK(*NO)
    EXPORT SYMBOL(USCALLOUTCALLOUTSIG)
    ENDPGMEXP

![Note icon](../images/note_icon.gif)Note: There should be _no_ white space between the keyword SYMBOL and the following left parenthesis.

If you are compiling call-out or call-in stub files, be aware of the 10-character limitation on member names. Because Uniface adds the uo_ or ui_ prefix, this limitation can easily be exceeded. Of course, you can always rename these files before compiling them. (If you do, remember to change the #include statements in the uo_*.c or uo_*.c files accordingly).