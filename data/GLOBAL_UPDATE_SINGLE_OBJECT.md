[📋 Table of Contents](../toc.md)

---

# Modifying Multiple Objects 

You can simultaneously update many objects in an application using the Global Updates facility. 

## Before You Begin

The Global Updates  facility must first be enabled in the Development Environment. For more information, see [Enabling Global Actions and Updates](EnablingGlobalActionsandUpdates.md "By default, the menu options that provide access to the Global Actions and Global Updates facilities are not visible in the Development Environment.").

![Caution icon](../images/caution_icon.jpg)Caution:

Exercise great care in modifying multiple objects. If the retrieve profile used to identify objects for global update results in objects being retrieved that should not be changed, or if an important property is modified, the application may no longer work. Once changes have been applied and saved, they cannot be revoked. Also, data constraints that normally apply to parameters are not checked when performing global updates. 

  1. To start Global Updates:, choose Go To ► Administration ► Global Updates and select the type of object you want to update. 

The Global Updates form for the object is displayed.

  2. To retrieve objects for updating, enter a retrieve profile, using profile characters if required. Right-click and choose Retrieve Data (or click the Retrieve Data icon in the toolbar).

For example, to retrieve all objects beginning with AB, enter: `AB*` using Gold, * (Num +, *) as the wildcard. 

Alternatively, define a reusable retrieve profile and use it. 

This is useful if you want to retrieve objects using criteria that are not available in the Global Updates form itself, for example, if you want to retrieve all fields with the same data type.

     1. Click Profile. 

     2. In the Define Profile form, enter any combination of properties on the form, using profile characters if required, then click OK. 

This _enables_ the retrieve profile so that it is used when you retrieve data in the Global Updates form. 

To disable the profile (without losing the profile definitions), choose View ► Use Profile to toggle it off. .

A retrieve profile is available only for the current Uniface session. It is not permanently stored.

     3. In the Global Updates form, right-click and choose Retrieve Data (or click the Retrieve Data icon in the toolbar).

This retrieves the objects that meet the critiera of the enabled retrieve profile.

  3. To update the properties and triggers of objects:

     1. Retrieve the objects you want to update. 

     2. Click Set Props or Set Triggers. 

     3. In the Define Object Updates form, select each property or trigger you want to update and enter the desired values. 

If you select an item and leave the adjacent field empty, all instances of that property will be cleared when applied.

     4. To apply the update, click Update. 

     5. To save the changes, click OK, or click Cancel to revoke the changes.

  4. To apply field templates to multiple fields: 

     1. Choose Go To ► Administration ► Global Updates ► Fields. 

     2. Retrieve the desired fields and select a field. 

     3. Choose FileApply Field Template and select a template.

     4. At the message prompt, click one of the following:

        * Apply to apply the template to the selected object

        * Apply to All to apply the template to all objects retrieved

        * Skip to skip the current object (the prompt moves to the next object retrieved)

        * Cancel to close the prompt.

**Related Information**  

Retrieve Profile Characters