[📋 Table of Contents](../toc.md)

---

# show

Display breakpoint settings

SHow

## Description

Display the current settings for debugger commands break, call, return, and run.

    DebugCommandLine > sh

If there are breakpoints on call statement and on line 2 of the Proc module GP_STORE, this command shows:

    break on: gp_store:2 call on

**Related Information**  

[break](debug_break.md "Set or clear a break point")

[call](debug_call.md "Set or cancel breakpoints on call Proc statements")

[return](debug_return.md "Set or clear breakpoints on return and done Proc statements.")

[run](debug_run.md "Set or clear breakpoints on run statements")