[📋 Table of Contents](../toc.md)

---

# dump

Dump Proc instructions to the screen or message frame.

DUMP {Module} | /all

## Arguments

  * Modulename of a global Proc, entry, operation, or an internally-generated label. If omitted, the current module is assumed.

  * /alldump all modules of the current component

## Description

Dump the statements of the Proc module to the message frame (if putmess on has been used previously) or to the screen (putmess off).

    dump gp_store

    dump/all

    dump

**Related Information**  

putmess