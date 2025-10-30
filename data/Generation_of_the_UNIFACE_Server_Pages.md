[📋 Table of Contents](../toc.md)

---

# Generation of Static Server Pages

Unifaces Application Generator can generate a basic Uniface server page from each USP subtype in the application model. 

The name of the generated Uniface server page is derived from the subtypes parents entity abbreviation, and it is extended with the suffix USP. 

Uniface server pages are generated from default components. The default component UUSPDEF is used to generate Uniface server pages. Note that component-level properties and triggers are not inherited but copied once when the component is created, because UUSPDEF is not a component template. 

The generated Uniface server page structure contains one type of entitythe USP subtype. Properties and triggers at the entity and field level are inherited from the application model. 

The DTD generated from the session service is used by the Application Generator to create the fields and labels on the Uniface server page. 

Operations are provided in the Collection Operations trigger to enable the Uniface server page to receive XML streams from the session service and to return the modified XML streams. To make these operations work, the Application Generator generates one or more #define statements in the Defines triggers. Examine the component level, entity level and field levels of the Defines triggers, to see how the trigger is used. 

You can customize the generated Uniface server page to your own requirements. Generally it is recommended to keep the generated Uniface server pages as simple access paths to the data. 

Uniface server pages are automatically compiled after they have been generated. 

**Related Information**  

Static Server Pages