[📋 Table of Contents](../toc.md)

---

# Define Signature Profile

Define a reusable retrieve profile for performing global updates on signatures. 

Specify a retrieve profile in any combination of fields on the form. Click OK to save the profile and enable it. The retrieve profile is valid only for the current Uniface session. 

## Fields

  * [Component Name](GLOBUP_SIG_COMPONENT.md "Specify the name of the component signature that you want to update, or specify a retrieve profile.")

  * [Description](GLOBAL_UPDATES_DESC.md "A description that you can use for information and retrieval purposes.")

  * [Subsystem](USUBSYSTEM_Subsystem.md "Name of subsystem to which the component belongs")

  * Default Implementation

  * Communication Default

  * Access Point

  * Statelesssee [Component is Stateless](USNOSTATE_Stateless.md "Defines the component whether the component is stateless.")

  * [Use Transactions](UTRANS_UseTransaction.md "For TUXEDO implementations only, enables the use of transactions for the component described by this signature. Note: Tuxedo is no longer supported.")

## How to

[Modifying Multiple Objects](GLOBAL_UPDATE_SINGLE_OBJECT.md "You can simultaneously update many objects in an application using the Global Updates facility.")

**Related Information**  

[Retrieve Profile Characters](PROFILE_CHARACTERS.md "A retrieve profile is used to control the scope of the data to be retrieved from the database. It consists of one or more values for one or more fields in an entity, often containing profile characters. In essence, a retrieve profile is a search query.")