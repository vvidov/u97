[📋 Table of Contents](../toc.md)

---

# Authorizing Users on Microsoft Windows Platforms

To authorize users to access the Uniface Server, you need to create a local user group on the Microsoft Windows system on which the Uniface Server will run. You can then add to the group the user accounts that are allowed to access the Server.

If only specific users are allowed to access the Uniface Server, you can add them individually. Often, however, users already belong to a group that you can then add to the local group. This can be a global group from a completely different domain.

The installation program automatically provides a default authorization that automates some of the tasks of a basic configuration. It creates the user group Uniface Server Users, which has the necessary permissions for you to run the Uniface Server, Uniface Router, and Web Request Dispatcher. 

You can use this group as a model for adding others yourself. However, for more customized development and deployment purposes, you need to create and authorize user groups and user accounts for your own environment.

**Subtopics**

  * [Add User Accounts and Groups](Add_users_and_user_groups.md)  
Users must have the appropriate privileges to access the Uniface Server account (by default, this is userver), and you can do this by creating a group with the appropriate permissions.
  * [Assign User Rights](Assign_user_rights.md)  
The Uniface installer automatically assigns the group Uniface Server Users to the Log on as a batch job policy, so every member user of the group Uniface Server Users inherits this policy. If this group is adequate for your situation, you don't need to perform this task. 

**Related Information**  

[Add User Accounts and Groups](Add_users_and_user_groups.md "Users must have the appropriate privileges to access the Uniface Server account \(by default, this is userver\), and you can do this by creating a group with the appropriate permissions.")

[Assign User Rights](Assign_user_rights.md "The Uniface installer automatically assigns the group Uniface Server Users to the Log on as a batch job policy, so every member user of the group Uniface Server Users inherits this policy. If this group is adequate for your situation, you don't need to perform this task.")