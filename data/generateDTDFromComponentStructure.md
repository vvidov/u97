[📋 Table of Contents](../toc.md)

---

# Generating a DTD from a Component's Data Structure

Generating a DTD from the component's structure overwrites all declarations already stored in the DTD. Fields that are not painted on the component are not added to the DTD. 

To generate a DTD from a component's data structure:

  1. In the DTD Editor, choose File ► Load Component Structure and select the component.

This generates a DTD for an XML stream with a structure corresponding to the component structure.

  2. Optionally add other fields from your application model using the DTD Wizard.

**Related Information**  

[Uniface DTDs](Document_Type_Definition_DTD.md "A Document Type Definition \(DTD\) defines rules for the structure of an XML stream. In Uniface, a DTD is a development object that includes DTD definitions and a default mapping between the elements defined by the DTD and component fields and entities.")

Examples of DTDs and XML Streams

[Generating a DTD From an Application Model Entity](generateDTDFromApplicationModelEntity.md "You can use the DTD Wizard to create DTDs based on entities in the application model.")