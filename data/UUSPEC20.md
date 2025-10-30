[📋 Table of Contents](../toc.md)

---

# Define Signature

Use the Signature Editor (Define Signature) to create or edit the signatures for Uniface and non-Uniface components. 

To compile a signature, choose File ► Compile Signature. 

## Buttons

  * Allow Editenable entity-level signatures to be edited or deleted. 

![Note icon](../images/note_icon.gif)Note: We recommend that you do not use the Signature Editor to manage entity-level signatures. By default, it is not possible to modify or delete entity-level signatures. If you must do so, first click Allow Edit.

  * Propertiesdefine signature properties, including the call-in properties of a component. 

  * + add an operation or parameter to the signature

  * >>display and other dialog box in which you can select an item or define additional properties

## Fields

  * [Description](Description_UDESCR.md "Brief description of the development object.")

  * [Keywords](Keywords.md "List of keywords associated with the component or implementation.")

  * [Implementations](UImplementations.md "Lists the implementations that have been selected for the component, and indicates the default implementation.")

  * [Comments](Comments_UCOMMENT.md "Extended description of the development object.")

  * [Operation](Operation.md "Operations for the current component.")

  * [Comments (tab)](Comments_tab.md "Enter comments about the operation that is selected in the Operation field.")

  * [Pre-Conditions](UDOCPRE_PreConditionsDoc.md "User documentation for the operation pre-conditions")

  * [Post-Conditions](UDOCPOST_PostConditionsDoc.md "User documentation for the operation's post conditions")

  * [Return Value](UDOCRETVAL_ReturnValDoc.md "User documentation for the operation's return value")

  * [Parameter](Parameter.md "Parameters that exist for the selected operation.")

  * [In/Out](In_Out.md "Direction of the selected operation parameter.")

  * [Data Type](Data_Type.md "Data type of the selected parameter. The default value is String.")

For Uniface components, the Description, Keywords, and Comments fields are not overwritten when the component is compiled using the component editor. 

## How to

  * [Defining Signatures](Creating_a_new_signature.md "Use the Signature Editor to define signatures for non-Uniface components that Uniface must call, or to create modeled components.")

  * To define the properties of a signature, click the Properties button. This also enables you to maintain the call-in properties of a component. 

  * To modify entity-level signatures, click Allow Edit, then choose the desired action from the File or Edit menu. (When performing global updates, it is not necessary to first click Allow Edit.)

**Related Information**  

[Exporting and Importing SCCS-Managed Files](ExportingAnImportingSourceFiles.md "If Uniface is configured to use an SCCS, you can access its functionality from Uniface editors used to define development object definitions. The most common actions are to export and check in files check out and import files.")