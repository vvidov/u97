[📋 Table of Contents](../toc.md)

---

# ADMLOGON

Become a privileged administrative user of the Uniface Router.

operation ADMLOGON  
params  
   string User     : IN ; (C40)  
   string Password : IN ; (C40)  
endparams

## Parameters

  * Useradministrators user name

  * Passwordpassword for the user name

The user name and password must be a valid combination on the host machine and the user name must be the same as the account under which the Uniface Router is running, or urouter.

## Return Values

If successful, $status is set to 0. Otherwise, see [Table 1. Uniface Router Monitor Operation Return Codes](UROUTMON_875FBCE5525ACB3014071A297A762B4D.html#concept_875FBCE5525ACB3014071A297A762B4D__table_7312F41A29EF37D0365C2D70280D8DC1).

## Use

Allowed in all Uniface component types. 

## Description

The ADMLOGON operation is used to log on to become a privileged administrative user of the Uniface Router. If successful, privileged operations are allowed.