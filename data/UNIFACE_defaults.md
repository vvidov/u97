[📋 Table of Contents](../toc.md)

---

# Uniface Defaults for New Model Objects

Defaults are used when you create or generate a new application shell, component, entity, or field. The defaults are stored in the Repository as regular definitions under a reserved name. 

Defaults include:

  * Defaults for entities, functional subtypes, component subtypes, and fields

  * Defaults for Uniface component types and the startup shell

  * Default include Proc modules

At startup, Uniface checks whether the defaults are available in the Repository. If the defaults are not found, you are prompted to import them. The defaults _must_ be loaded in your Repository. All defaults are imported from the export file udefault.xml found in the \misc folder. If you want to import an alternative set of defaults, click Browse to find and import them. 

All defaults can be edited and modified, using the Model Editor or Component Editor. Changes take effect immediately. 

##  Defaults for Entities, Subtypes, and Fields

Default values that are used when creating entities, functional subtypes, component subtypes, and fields are kept in an application model U. 

  * USUPERTYPEDEF.Udefault values for entities (supertypes) 

  * UFUNCTIONALSUBTYPEDEF.Udefault values for functional subtypes 

  * UCOMPONENTSUBTYPEDEFFRM.Udefault values for FRM subtypes 

  * UCOMPONENTSUBTYPERDEFRPT.Udefault values for RPT subtypes 

  * UCOMPONENTSUBTYPEDEFDSP.Udefault values for DSP subtypes 

  * UCOMPONENTSUBTYPEDEFUSP.Udefault values for USP subtypes 

  * UCOMPONENTSUBTYPEDEFSVC.Udefault values for SVC subtypes 

  * UCOMPONENTSUBTYPEDEFESV.Udefault values for ESV subtypes 

  * UCOMPONENTSUBTYPEDEFSSV.Udefault values for SSV subtypes 

  * UBUTTONDEF.Udefault values for the entity (supertype) on UUSPDEFBUTTONS and UFRMDEFBUTTONS (described below) 

  * UMENUDEF.Udefault values for the entity (supertype) on UUSPDEFMENU (described below) 

Similarly, each of the default entities has a default for its fields. 

  * UFIELDDEFdefault values for fields 

Note that component subtypes inherit from their supertype, as do the functional subtypes. 

##  Defaults for Uniface Component Types

Defaults for all Uniface component types are available as component definitions and, in the case of entity services, as a component template. Each component type contains default entities for component variations on a model entity. These inherit from the entities in the application model U. 

  * UFRMDEFdefault component for forms 

  * URPTDEFdefault component for reports 

  * UDSPDEFdefault component for dynamic server pages

  * UUSPDEFdefault component for static server pages

  * USVCDEFdefault component for services 

  * USSVDEFdefault component for session services 

  * UESVDEFcomponent template for entity services 

Each component type contains a default dummy entity and fields: 

  * UNONMODELENTITYDEFdefault dummy entity and fields 

Defaults for the startup shell are available in UAPPLDEF.

## Defaults for Server Page Buttons and Navigation

For Uniface Server Pages and forms, defaults for the creation of buttons and navigation drop-down lists are provided: 

  * UFRMDEFBUTTONSdefault component for buttons on forms 

  * UUSPDEFBUTTONSdefault component for buttons on Uniface Server Pages 

  * UUSPDEFMENUdefault component for navigation drop-down lists for Uniface Server Pages 

## Default Include Proc

Include Procs are kept in a library U. These include Procs are used by the generated session services to load, save and delete data. In addition, an include Proc is provided for Proc errors in the generated forms and generated Uniface Server Pages. 

By using the include Procs provided in the U library, you can simply recompile components after modifying their Proc code, instead of regenerating them. 

**Related Information**  

[Customizing Default Proc Code for Triggers](customizing_Proc_code_for_triggers.md "By importing the udefault.xml file in your misc installation directory, you can access and modify the default Proc code that is supplied by Uniface.")