[📋 Table of Contents](../toc.md)

---

# $PROC_TRACING

Activate Proc tracing in your application

$PROC_TRACING= TRUE

## Defaults

Assignment file: |  client assignment files  
---|---  
Section: |  [SETTINGS]  
Default value: |  None  
  
## Description

![Caution icon](../images/caution_icon.jpg)Caution:

Proc tracing has a significant impact upon performance and generates large log files, so it should only be used when trying to trace and debug a problem, preferably in a development or test environment. 

Proc tracing enables you to log the Proc code that was executed. You can enable and disable Proc tracing for the whole application using the $PROC_TRACING assignment setting, or selectively in Proc code using the $proc_tracing function. The Proc function overrides the assignment setting.

You can enhance the information produced by tracing by specifying a string or expression to precede the tracing data using $PROC_TRACING_ADDITION.

By default, Proc tracing information is written to the log file specified by the $PUTMESS_LOG_FILE assignment setting. To set a different log file for Proc tracing (and profiling), use the $PROC_LOG_FILE assignment setting, 

For more information, see Proc Profiling and Tracing.

**Related Information**  

Proc Profiling and Tracing

[$proc_tracing](proc_tracing.md "Return the current status of Proc tracing, or activate or deactivate Proc tracing.")

[$PROC_TRACING_ADDITION](PROC_TRACING_ADDITION.md "Add a prefix, which can contain a string or expression, to each line of Proc tracing information.")

[$PROC_LOG_FILE](PROC_LOGFILE.md "Specify the profiling log file.")

$PUTMESS_LOG_FILE