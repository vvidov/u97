[📋 Table of Contents](../toc.md)

---

# Define Signature Property Updates

Define the signature properties for which you want to perform a global update. 

Select the check box for the properties you want to update and specify the changes. If you select an item and leave the adjacent field empty, all instances of that property will be cleared when applied.

Click OK to update the properties. Updates are applied to all entities currently retrieved in the Global Updates form. 

![Caution icon](../images/caution_icon.jpg)Caution:

Exercise great care in modifying multiple objects. Changes you make can significantly alter the behavior of your application. lso, any data constraints that normally apply to parameters are not checked when performing global updates. Therefore, perform global updates only if you are an expert user.

## Fields

  * [Description](Description_UDESCR.md "Brief description of the development object.")

  * [Subsystem](USUBSYSTEM_Subsystem.md "Name of subsystem to which the component belongs")

  * [Default Implementation](UUSPEC31_FIELDS_DEFIMPLEM.md "Choose a default implementation type for the retrieve profile.")

  * [Communication Default](UUSPEC31_FIELDS_COMMDEF.md "Specify whether the signatures or opertations that you retrieve use synchronous or asynchronous communication.")

  * [Access Point](UUSPEC30USSPECCHECK1.md "Define the component as an access point in the subsystem")

  * Statelesssee [Component is Stateless](USNOSTATE_Stateless.md "Defines the component whether the component is stateless.")

  * [Use Transactions](UTRANS_UseTransaction.md "For TUXEDO implementations only, enables the use of transactions for the component described by this signature. Note: Tuxedo is no longer supported.")

  * [Transaction Properties](transactionProperties.md "List of transaction properties for the signature; items are delimited with GOLD ;")

  * [Call-in Properties](callinProperties.md "Specify which call-in properties to update for a certain signature profile.")

  * [Comments](Comments_UCOMMENT.md "Extended description of the development object.")

## How to

  * [Modifying Multiple Objects](GLOBAL_UPDATE_SINGLE_OBJECT.md "You can simultaneously update many objects in an application using the Global Updates facility.")