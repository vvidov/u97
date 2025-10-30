[📋 Table of Contents](../toc.md)

---

# filter

Disable or enable debugging in a trigger.

filter { Trigger | off }

## Arguments

  * Triggertrigger abbreviation; causes all Proc statements in the trigger to be executed without pausing for debugging commands.

  * offremove the filter and restore debugging in Trigger.

  * nonedisplay the trigger currently being filtered

## Description

While a filter is in effect, the debugger does not step through Proc instructions in the trigger or any Proc modules called from the trigger. Any breakpoints in the trigger are ignored. Only one filter can be active at a time.

By default there is a filter on the Predisplay trigger. This avoids the need to step through these triggers for items on the menu bar each time a component is first displayed.

To disable the debugger while the Read trigger is active:

    filter READ

**Related Information**  

Trigger Name Abbreviations