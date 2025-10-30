[📋 Table of Contents](../toc.md)

---

# line

Execute a number of Proc statements, without called modules.

Line { Number }

## Arguments

Numbernumber of Proc instructions to execute, without stepping through called modules. If not specified, one Proc statement is executed.

## Description

This command considers a call statement as a complete unit; the statements in the called module are not stepped trhough individually.

The following command executeds 10 Proc statements, treating any called modules as a unit.

    l 10

**Related Information**  

step