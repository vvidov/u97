[📋 Table of Contents](../toc.md)

---

# /newacc

Create a new account on Windows platforms for the Uniface Router or Uniface Server.

/newacc AccountName {GroupName} {/passwd Password}

## Subswitches

/passwd

## Parameters

  * AccountNamename of the account to create. 

  * GroupNamename of the group to which this account belongs. If the group does not exist, it is created with the required privileges to run userver. If omitted, it is added to the group UNIFACE Server Users, which is automatically created during installation.

## Description

When you install Uniface on Windows, the installer normally creates two user accounts named URouter and UServer, with their passwords set to the account name. However, if your Windows system has a password policy that does not allow passwords to be the same as the account name, or that requires the password to follow certain rules, creation of these accounts fails. 

You can create these accounts manually by starting the Uniface Router from the command line using the /newacc switch.

![Note icon](../images/note_icon.gif)Note: You may also have to modify the userver password in some of the assignment files, and in web.xml.

The following illustration shows how you can create new Uniface Server accounts.

Figure 1. Creating a New Server Account  
![Command prompt executing urouter with /newacc](../images/createRouterAccount.png)

**Related Information**  

[Manually Creating and Deleting Uniface Router and Server Accounts](ManuallyCreateServerAccounts.md "If the installer was unable to create accounts for the Uniface Router and Uniface Server on Microsoft Windows, you can manually create these accounts.")