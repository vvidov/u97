[📋 Table of Contents](../toc.md)

---

# break

Unconditionally exit a loop initiated by for, forentity, forlist, repeat, or while, . 

break

## Return Values

None 

## Use

Allowed in all Uniface component types.

## Description

When used, in repeat or while loops, flow passes to the statement immediately following the nearest until or endwhile statement. This means that when a break statement appears inside several nested loops, only the innermost loop is exited. 

In for loops, a break statement is typically used in an if block. In this case, flow passes to the command following the endif statement.

**Related Information**  

for

forentity

forlist

forlist /id

repeat

while