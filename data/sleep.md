[📋 Table of Contents](../toc.md)

---

# sleep

Set the current Uniface process in sleep mode for the specified amount of time.

sleep Ticks

## Parameters

Tickstime period, specified in hundredths of a second. There is no default value; you must specify a positive integer.

## Return Values

None

## Description

The sleep Proc statement requests the current Uniface application to pause execution for _approximately_ the specified period of time. The actual clock time blocked is dependent on the underlying operating system. 

![Caution icon](../images/caution_icon.jpg)Caution:

sleep is guaranteed to block for at least the requested time, but, depending on the operating system, the actual blocking time could be longer, because not all systems support time resolution in ticks. 

![Note icon](../images/note_icon.gif)Note: On Microsoft Windows, while a process is blocked using sleep, the screen is not repainted, which could result in parts of the application screen going blank until the sleep finishes. When you wish to use sleep for more than a few seconds, consider using multiple sleep commands, or putting them in a loop, so the screen can be repainted in between. 

## Example: sleep

The following example sets the application to sleep for at least 5 seconds: 

sleep 500