[📋 Table of Contents](../toc.md)

---

# xtrace

Start or stop the extended trace facility

XTRACE {off}

## Arguments

offstop extended traced mode

## Description

While in extended trace mode, the debugger copies each Proc instruciton, as it is executed, to the message frame or screen (depending on how the debugger putmess command has been used). The information the trigger and module where the Proc instruction is located, as well as any arguments given to the Proc instruction.

If the debugger encounters a nodebug Proc statement, it stops copying the Proc statements to the message frame. 

**Related Information**  

[putmess](debug_putmess.md "Specify the destination of the message frame output")