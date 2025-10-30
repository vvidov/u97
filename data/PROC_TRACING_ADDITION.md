[📋 Table of Contents](../toc.md)

---

# $proc_tracing_addition

Return the current value of $proc_tracing_addition, or add a prefix, which can contain a string or expression, to each line of Proc tracing information.

Return = $proc_tracing_addition

$proc_tracing_addition =AdditionalInfo

## Arguments

AdditionalInfo can be any string or expression. 

## Return Values

$proc_tracing_addition returns the current value of the additional information previously assigned using $proc_tracing_addition.

## Use

Allowed in form components and in service, session service, entity service, and report components that are not self-contained.

## Description

You can add a prefix to Proc tracing information for the whole application using the $PROC_TRACING_ADDITIONAL assignment setting, or selectively in Proc code using the $proc_tracing_additional function. The Proc function overrides the assignment setting.

For more information, see Proc Profiling and Tracing.

    $proc_tracing = 1
    $proc_tracing_addition = "Status:%% $status"

![Note icon](../images/note_icon.gif)Note: The space between Status:%% and $status is necessary to keep the Proc engine from evaluating $status.

![Note icon](../images/note_icon.gif)Note: The information in the log file may be truncated, depending on the length of the additional information.

**Related Information**  

Proc Profiling and Tracing

[$proc_tracing](proc_tracing.md "Return the current status of Proc tracing, or activate or deactivate Proc tracing.")