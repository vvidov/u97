[📋 Table of Contents](../toc.md)

---

# Run Uniface Batch Applications on the iSeries

A batch application consists of at least an application startup shell (.aps file). 

## Before You Begin

You can make them available on the iSeries using the methods described in Running Uniface Services on the iSeries.

  1. Ensure that the DLM installation directory is in the library list.

  2. Call the Uniface program using the following syntax:

CALL PGM(UNIFLIB/UNIFACE) PARM(UnifaceFlags StartUpShell ApplicationParameters)

     * UnifaceFlagsUniface command line switches, as required. Each switch must be enclosed in single quotes. All Uniface flags must precede the application startup shell name.

To run a pure batch application, use the /bat flag. It must be followed by another Uniface flag, such as /pri=0.

If you do _not_ use the /bat flag, it is technically not a batch application. In this case, a form is drawn internally, but is not displayed. Such applications will work as long as they do not require any user interaction. As soon as user interaction is required, the application is locked forever waiting for a mutex. 

If you do not use /bat, you must take care in your Proc that your application never requires any user interaction.

     * StartUpShellname of the application startup shell (without the .aps extension)

     * ApplicationParametersapplication-specific parameters, as required. Each parameter must be enclosed in single quotes.

  3. Submit the job using the ALWMLTTHD(*YES) option.

This option is required because the Uniface program is multi-threaded. 

An assignment file member with the same name as the startup shell is read, as well as member USYS, unless the /asn flag is used.

For example, to run a batch application compiled into mybatch.aps, submit it to the job queue QBATCH as follows:

    ADDLIBLE DLM41
    SBMJOB   CMD(CALL PGM(UNIFLIB/UNIFACE) PARM('/pri=63'
                 MYBATCH 'arg1' 'arg2'))
             JOB(MYBATCH)
             CURLIB(UNIFLIB)
             ALWMLTTHD(*YES)

This example assumes that the application needs two arguments and you want $ioprint=63 output in your log file.

**Related Information**  

[/bat](bat.md "Start the application in batch mode.")