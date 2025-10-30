[📋 Table of Contents](../toc.md)

---

# UROUTER_ASNRELOAD

Reload the Uniface Routers assignment file. 

operation UROUTER_ASNRELOAD

## Parameters

None.

## Return Values

If successful, $status is set to 0. Otherwise, see [Table 1. Uniface Router Monitor Operation Return Codes](UROUTMON_875FBCE5525ACB3014071A297A762B4D.html#concept_875FBCE5525ACB3014071A297A762B4D__table_7312F41A29EF37D0365C2D70280D8DC1).

## Use

Allowed in all Uniface component types. 

## Description

The privileged-user operation UROUTER_ASNRELOAD causes the Uniface Router to reread its assignment file. All settings are set to those specified in the assignment file. All dynamically altered values in the Uniface Router and the USTs are reset. 

Although all values are reset, only those values that pertain to starting and stopping servers have an effect. Changing the $DEFAULT_NET setting has no effect, because the Uniface Router that uses that setting is not re-executed.