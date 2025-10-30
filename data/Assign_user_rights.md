[📋 Table of Contents](../toc.md)

---

# Assign User Rights

The Uniface installer automatically assigns the group Uniface Server Users to the Log on as a batch job policy, so every member user of the group Uniface Server Users inherits this policy. If this group is adequate for your situation, you don't need to perform this task. 

The following steps are for Windows 7, but they are similar for other Windows versions.

  1. In the Control Panel, choose Administrative Tools ► Local Security Policy. 

Figure 1. Local Security Settings  
![Local Security Settings \(Windows 7\)](../images/localSecuritySettings.png)

  2. Open Local Policies, then select User Rights Assignment.

  3. Double-click the Log on as batch job policy in the list view on the right, or right-click and choose Properties. The property form for the policy is displayed.

Figure 2. Log on as batch job Properties  
![Log on as batch job Properties dialog box](../images/LogOnAsBatchJobProperties.png)

  4. Click Add User or Group and enter users and/or groups directly in the object names edit box.

Alternatively, click Advanced to select the users or groups.

Figure 3. Select Users, Computers, Service Accounts, or Groups   
![Select Users, Computers, Service Accounts, or Groups dialog box](../images/SelectUsersDialog.png)

     1. Click Advanced

     2. Click Object Types to select the filter for Users and/or Groups, selecting or clearing the desired check boxes.

     3. Click Locations to select the filter for machine or network location.

     4. Click Find Now to display a list of users or groups.

  5. To enter users and/or groups directly in the object names edit box, follow the examples pop-up box for guidance.

  6. Select the desired users and/or groups in the Name list and click OK to grant the Policy.