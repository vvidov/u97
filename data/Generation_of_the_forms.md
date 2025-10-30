[📋 Table of Contents](../toc.md)

---

# Generation of Forms

Unifaces Application Generator can generate a basic form from each FRM subtype in the application model. 

The name of the generated form is derived from the subtypes parents entity abbreviation, and it is extended with the suffix FRM. 

Forms are generated from default components. The default component UFRMDEF is used to generate forms. Note that component-level properties and triggers are not inherited but copied once when the component is created, because UFRMDEF is not a component template. 

The generated form structure contains one type of entitythe FRM subtype. Properties and triggers at the entity and field level are inherited from the application model. 

The DTD generated from the session service is used by the Application Generator to create the fields and labels on the form. 

Operations are provided in the Collection Operations trigger to enable the form to receive XML streams from the session service and to return the modified XML streams. To make these operations work, the Application Generator generates one or more #Define statements in the Defines triggers. Examine the component level, entity level and field levels of the Defines trigger to see how the trigger is used. 

You can customize the generated form to your own requirements. Generally it is recommended to keep the generated forms as simple access paths to the data. 

Forms are automatically compiled after they have been generated. 

**Related Information**  

[Forms](formComponents.md "Form components provide the user interface for Windows applications. They are always executed on the local client system and can be modal \(form retains focus until it is closed\) or non-modal \(users can switch focus to other forms\). They can also be used for character-based applications.")