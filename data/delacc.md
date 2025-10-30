[📋 Table of Contents](../toc.md)

---

# /delacc

Delete a Uniface Router or Uniface Server account on Windows platforms.

/delacc AccountName

## Parameters

AccountNamename of the account to be deleted.

## Description

Use /delacc to delete an account. This is required if you want to change the password of an existing account; for example, if you want to change the password of the default urouter or userver accounts.

In this case, use /delacc to remove the account, and then recreate it with /newacc and /passwd.

**Related Information**  

/newacc

/passwd

Manually Creating and Deleting Uniface Router and Server Accounts