[📋 Table of Contents](../toc.md)

---

# Manually Creating and Deleting Uniface Router and Server Accounts

If the installer was unable to create accounts for the Uniface Router and Uniface Server on Microsoft Windows, you can manually create these accounts.

When you install Uniface on Windows, the installer normally creates two user accounts named URouter and UServer, with their passwords set to the account name. 

However, if your Windows system has a password policy that does not allow passwords to be the same as the account name, or that requires the password to follow certain rules, creation of these accounts fails. 

Even if the accounts were created, you may want to change the passwords to something that is more secure. In this case, you need to delete the accounts and recreate them with the new password.

  1. Open a command prompt and navigate to the common\bin directory of your Uniface installation.

For example: `cd \Uniface 9\common\bin`

  2. If you are changing the password of an existing account, run the urouter.exe executable with the /delacc switch.

For example:
         
          urouter/delacc userver

  3. Run the urouter.exe executable with the /newacc switch and optional parameters.

For example:
         
         urouter/newacc userver /passwd my2userv&c

  4. If you have specified a different password for userver, modify the userver password in web.xml, and in any assignment files where it is specified.

For example, in web.xml, edit the MIDDLEWARE parameter: 
         
         <init-param>
               <param-name>MIDDLEWARE</param-name>
               <param-value>UV8:localhost+13003|userver|my2userv&c|wasv</param-value>
             </init-param>

**Related Information**  

[/delacc](delacc.md "Delete a Uniface Router or Uniface Server account on Windows platforms.")

/newacc

/passwd