[📋 Table of Contents](../toc.md)

---

# Path-to-Path Assignments 

Path-to-path assignments are used to direct one path to another path. This enables several paths to be directed to one path which opens a single channel to a DBMS. 

The syntax of a path-to-path assignment is: 

$Path1 {=} $Path2

Entities that travel down $Path1 are directed to $Path2. Each path can be either a default path (for example, $SYB), an installation path (for example, $INS_SYB) or a user-defined path (for example, $NETPATH).