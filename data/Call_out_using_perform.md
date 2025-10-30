[📋 Table of Contents](../toc.md)

---

# Call-Out Using perform

Call-out using the perform Proc statement is the traditional way of calling 3GL functions from Uniface Proc code. However, you cannot specify parameters, so data is commonly passed to and from 3GL code via Uniface general variables (also known as _registers_).

To enable user 3GL code to access Unifaces general variables, as well as occurrences and fields, the Uniface runtime provides 3GL service functions, such as ugetregs and uputregs, to read and write Uniface general variables.

## Modifying Data Using ugetregs and uputregs

The following is a simple example of modifying data using these 3GL service functions:

Proc code:

    $1 = "the quick brown fox jumps over the lazy dog"
    perform UPCASE
    message/info "%%$1"

C code in source file

perform.c contains the following:

    #include <h3gl.h>
    #include <ctype.h>
    
    EXPORT void UPCASE ()
    {
    char buf[101];
    char *p;
    long len;
    
    /* Get string from $1 */
    len = ugetregs(1, (unsigned char*)buf, sizeof(buf)-1);
    buf[len] = 0;
    
    for ( p=buf; *p; p++ ) /* Uppercase string */
    {
    if ( islower(*p) )
    *p = toupper(*p);
    }
    
    uputregs(1, buf); /* Put string back in $1 */
    }

The macro EXPORT is defined in h3gl.h. On MS Windows, this macro is defined as __declspec(dllexport), which is what you need to use on Windows if you want a function to be visible (exported) in a DLL. 

On other platforms, where a C function is automatically exported, the macro EXPORT expands to an empty string. This way you can keep your C code portable across platforms (provided it does not do any operating system-specific things). 

## Microsoft Windows

Build commands for various platforms are described in 3GL Compile and Link Commands, but, as a quick start example, here are the steps needed to make this work on Microsoft Windows. You must have Microsoft Visual Studio 2005 (Visual C++ 2005) installed and you must have the PATH variable set correctly (do this by executing the file VCVARS32.BAT that comes with Visual Studio).

  * Create a Uniface form and put the 4GL code in the above example into the EXEC operation, then compile the form 

  * Go to the top-level directory of your Uniface installation 

  * Create the file perftest.c containing the C code above 

  * Compile the source with the command: 
        
        cl perftest.c -LD -Felib\perftest.dll -I3gl\include 3gl\lib\yrtl.lib

  * Add the following entry to your assignment file: 
        
        [USER_3GL]
        perftest(UPCASE)

  * Test the form by starting idf.exe with the /tst switch. You should see a pop-up form with the string in uppercase. 

Note that we have put our shared library in the Uniface lib directory, together with all the other Uniface shared libraries, so we do not need to specify a path name in the [USER_3GL] section. 

Note also that you do not need to specify the .dll suffix to the file name, because Uniface knows what the suffix is on any given platform, and will add it for you if necessary. 

If you follow these rules, you do not need to worry about platform-dependent path names or file suffixes, and it will be easier to keep your assignment files portable across multiple platforms.

**Related Information**  

perform