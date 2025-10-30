[📋 Table of Contents](../toc.md)

---

# Add User Accounts and Groups

Users must have the appropriate privileges to access the Uniface Server account (by default, this is userver), and you can do this by creating a group with the appropriate permissions.

The following steps are for Windows 7, but they are similar for other Windows versions.

  1. On the Windows Control Panel, choose User Accounts and then Manage User Accounts.

The list of User Accounts will show the name of Uniface Server created during installation. By default, this is userver.

Figure 1. User Accounts  
![User Accounts dialog box](../images/UserAccounts.png)

  2. To assign a new user to one of more user groups, click the Advanced tab, and then the Advanced button.

This displays the Local Users and Groups dialog box.

Figure 2. Local Users and Groups  
![Local Users and Groupd window](../images/LocalUsersAndGroups.png)

  3. Select Groups, and double-click the group Uniface Server Users to display the properties form for the group.

  4. Click Add to and enter users or groups in the object names edit box, for example CWNL-LAB\cwnl-replicat.

Figure 3. Select Users or Groups  
![Select Users and Groupd dialog box](../images/SelectUsersDialog.png)

Alternatively click Advanced to select users or groups.

Figure 4. Select Users or Groups  
![Select Users and Groups Advanced dialog box](../images/SelectUsersAdvancedDialog.png)

     1. Click Object Types to select the filter for Users and/or Groups. Select or clear the check boxes as desired.

     2. Click Locations to select the filter for machine or network location.

     3. Click Find Now to display a list of users or groups.

  5. Select the desired users and/or groups in the Name list and click OK to assign them to the group Uniface Server Users.

![Note icon](../images/note_icon.gif)Note: You can select and clear multiple items in the Name list in the standard MS Windows manner.