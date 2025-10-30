[📋 Table of Contents](../toc.md)

---

# Forms

Form components provide the user interface for Windows applications. They are always executed on the local client system and can be modal (form retains focus until it is closed) or non-modal (users can switch focus to other forms). They can also be used for character-based applications.

A form definition defines the entities and fields used in the form, the layout and appearance, the number of occurrences displayed, window properties, procedural code, calls to global variables and code, and so on. Fields in the form have widget properties that determine the type and appearance of the user interface controls. Compiling the form creates a file with the extension .frm. 

To make it easier to partition an application, forms should provide only functionality needed for the user to interact with the application. Specific processing behavior should be provided by services. 

**Related Information**  

[Constructing Forms and Reports](definingFormsAndReports.md "Forms and resports are presentation components used in client/server applications.")

[Defining Forms for Windows CE Applications](definingFormsforMobile.md "When creating forms for mobile applications, it is recommended that you define templates that set the dimensions and properties as recommended in the these guidelines.")