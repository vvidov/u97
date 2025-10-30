[📋 Table of Contents](../toc.md)

---

# $proc_profiling

Activate Uniface profiling, or check whether it is already enabled.

Return = $proc_profiling

$proc_profiling =  Expression

set | reset $proc_profiling

## Arguments

Expressionan expression that evaluates to true or false; for example, $proc_tracing = 1 to enable Proc tracing, or $proc_profiling = !$proc_profiling to toggle between enabling and disabling Proc profiling.

## Return Values

The function $proc_profiling returns: 

  * 1 if Proc profiling is currently enabled

  * 0 if Proc profiling is currently not enabled

## Use

Allowed in form components and in service, session service, entity service, and report components that are not self-contained.

## Description

![Caution icon](../images/caution_icon.jpg)Caution:

Proc profiling has a significant impact upon performance and generates large log files. It should only be used when trying to debug a performance problem, preferably in a development or test environment. 

You can enable and disable Proc profiling for the whole application using the $PROC_PROFILING assignment setting, or selectively in Proc code using $proc_profiling. The Proc function overrides the assignment setting.

Setting Proc profiling in Proc enables you to limit Proc tracing to modules where you suspect a problem, but it is only feasible in a development or testing environment. Before deploying the application, you should remove Proc tracing commands from the application.

When profiling is enabled, profiling information is directed to the Message Frame (or message log file) as a Uniface list. You can specify a different log file using the $PROC_LOG_FILE assignment setting, and a different separator using the $PROC_PROFILING_SEPARATOR assignment setting.

For more information, see Proc Profiling and Tracing.

**Related Information**  

Proc Profiling and Tracing

[$PROC_PROFILING](PROC_PROFILING.md "Enable Proc profiling in your application.")

[$PROC_LOG_FILE](PROC_LOGFILE.md "Specify the profiling log file.")

$PROC_PROFILING_SEPARATOR