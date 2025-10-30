[📋 Table of Contents](../toc.md)

---

# /passwd

Creates a password for the newly created Uniface Server or Uniface Router account.

/passwd Password

## Use With

[/newacc](newacc.md "Create a new account on Windows platforms for the Uniface Router or Uniface Server.")

## Parameters

Passworda password of at least 4 characters

## Description

You cannot use /passwd to change the password of an existing account. However, you can use /delacc to remove it, and then recreate it with /newacc and /passwd.

**Related Information**  

[Manually Creating and Deleting Uniface Router and Server Accounts](ManuallyCreateServerAccounts.md "If the installer was unable to create accounts for the Uniface Router and Uniface Server on Microsoft Windows, you can manually create these accounts.")

[/delacc](delacc.md "Delete a Uniface Router or Uniface Server account on Windows platforms.")