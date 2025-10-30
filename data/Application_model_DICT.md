[📋 Table of Contents](../toc.md)

---

# DICT

The entities of the application model DICT contain the source definitions for your applications. Applications which access the entities of DICT, primarily the Uniface Development Environment, locate the associated tables or files on the path $IDF. 

The Uniface Development Environment is responsible for maintaining the information stored in the entities of DICT. It uses this information to compile your definitions: 

  * Compiled components (Uniface Server Pages, forms, reports, session services, entity services, and services) and startup shells occur in operating system files with extensions .usp, .frm, .rpt, .ssv, .esv, .svc, and .aps, respectively. 

  * Compiled component signatures, also called signature descriptors, and information on your analyzed application models, also called entity descriptors, are stored in the tables or files associated with the entity ULANA.DICT. 

  * Compiled global objects are stored in the tables or files associated with the entity UOBJ.TEXT. For more information, see TEXT. 

Your applications do not usually need to access the entities of DICT, because applications generally require access only to the compiled versions of your definitions. However, if you have installed the meta dictionary and have created components which use the meta dictionary definitions to access entities of DICT, your applications will need to access the entities of DICT. For more information, see Meta Dictionary.

The entities of the application model DICT are summarized in the table and described in the sections that follow. The relationships between the entities are illustrated in the figures.

Table 1. Entities of the DICT application model Entity  |  Can create overflow table or file?  |  Description   
---|---|---  
_Application model definitions:_  
UCDTYP  |  Y  |  Definitions for DTDs.   
UCFIELD  |  Y  |  Definitions for fields.   
UCGROUP  |  Y  |  Definitions for entity subtypes.   
UCKEY  |  Y  |  Key definitions for entities.   
UCRELSH  |  Y  |  Relationships between entity subtypes.   
UCSCH  |  Y  |  Definitions for application models.   
UCTABLE  |  Y  |  Definitions for entities (supertypes).   
_Component definitions:_  
UFORM  |  Y  |  Definitions for components and component templates.   
UXFIELD  |  Y  |  Definitions for component variations of fields.   
UXGROUP  |  Y  |  Definitions for component variations of entities.   
UXREGS  |  Y  |  Definitions for component variables.   
_Signature definitions:_  
USICPLB  |  Y  |  Definitions for type libraries.   
USILBCP  |  Y  |  Definitions for signatures in type libraries.   
USILBSS  |  Y  |  Definitions for subsystems in type libraries.   
USILINK  |  Y  |  Definitions for implementation to interface interactions.   
USIMPKW  |  N  |  Links between implementations and keywords.   
USIMPL  |  Y  |  Definitions for implementations.   
USIOPER  |  Y  |  Definitions for operations for implementations.   
USIPARM  |  Y  |  Definitions for operation parameters for implementations.   
USKEYWD  |  Y  |  Definitions for keywords.   
USLINK  |  Y  |  Definitions for interface to interface interactions.   
USOPER  |  Y  |  Definitions for operations for interfaces.   
USPARM  |  Y  |  Definitions for operations for interfaces.   
USSPCKW  |  N  |  Links between interfaces and keywords.   
USSPEC  |  Y  |  Definitions for component interfaces.   
USTMP  |  Y  |  Definitions for cross-reference entries from component compiler.   
USUBS  |  Y  |  Definitions for component subsystems.   
_Startup shell definitions:_  
UAPPL  |  Y  |  Definitions for startup shells.   
_Global definitions and templates:_  
UGFIF  |  Y  |  Interface templates for fields.   
UGFLAY  |  Y  |  Layout templates for fields.   
UGFSYN  |  Y  |  Syntax templates for fields.   
UGGIF  |  Y  |  Interface templates for entities.   
UGLYPH  |  Y  |  Glyph definitions.   
UGREGS  |  Y  |  Definitions for global variables.   
ULIBR  |  N  |  Definitions for libraries.   
USITEM  |  Y  |  Definitions for menu items.   
USMENU  |  Y  |  Definitions for menus.   
USOURCE  |  Y  |  Source for other global objects (global Procs, messages, and so on).   
UTPLFLD  |  Y  |  Templates for fields.   
_Support for utilities:_  
UAPLLST  |  N  |  Application distribution lists.   
UDICVER  |  N  |  Record of current Repository version.   
UXCROSS  |  N  |  Cross-reference information.   
ULANA  |  Y  |  Descriptors for entities (analyzed application models) and for compiled signatures.   
  
## UAPLLST.DICT

UAPLLST contains information on the objects selected by the application distribution facility. These objects are associated with the startup shell. Each occurrence is identified by the name of the distribution list and identification for the selected object. 

Occurrences are created by Application Distribution as the selected objects are located. 

## UAPPL.DICT

UAPPL contains information on your startup shells. Each occurrence is identified by the name of the startup shell and includes the definitions and trigger contents that you provided for the shell. 

## UCDTYP.DICT

UCDTYP contains information on DTDs in application models. Each occurrence is identified by the name of the DTD, and the application model. 

## UCFIELD.DICT

UCFIELD contains information on fields associated with entities in application models. Each occurrence is identified by the name of the field, the entity, and the application model. 

Each occurrence of UCFIELD contains the information which defines the field; this information is inherited when the field is painted on a component. The definitions include the following: 

  * Data type for the field. 

  * Feld label, used by the Load Fields form to create a label for the field. 

  * Names of templates used for the interface, syntax, and layout definitions, as well as the shorthand definitions. 

  * Widget information for the field. 

  * Contents of field-level triggers. 

## UCGROUP.DICT

UCGROUP contains information on the subtypes for each entity that is defined in application models. Every entity, even if it has no subtype, occurs in UCGROUP as a subtype of itself. Each occurrence is identified by the name of the subtype and the application model to which it is related. 

When you initially define an entity on the Define Entity form, an occurrence is created in UCTABLE as well as UCGROUP. (UCTABLE is described below.) Each new subtype that you define for an entity results in a new occurrence in UCGROUP. 

Each occurrence of UCGROUP contains the information which defines the subtype; this information is inherited when the subtype is painted on a component. The definitions include the following: 

  * Name of the entity of which this is a subtype; this is sometimes called the supertype. 

  * Default path associated with the subtype. Only the default path on the actual entity is used. (The default path is defined in the DBMS entry of the Define Entity form. This is the first step in the path from the entity to a table or file in the target DBMS.) 

  * Actual interface definitions for the subtype. 

  * Contents of entity-level triggers. 

## UCKEY.DICT

UCKEY contains information on the primary keys, candidate keys, and indexes you have defined for each entity in an application model. Each occurrence is identified by the name of the entity, the application model, and the key sequence number. 

Occurrences are created as you define keys on the Define Key form. 

Each occurrence contains information defining the field, including the list of key fields and an indication of the key type (that is, whether this is a primary key or an index). 

## UCRELSH.DICT

UCRELSH contains information on the relationships defined between entity subtypes in application models. Each occurrence is identified by the name of the subtype for the one entity, the application model associated with the one entity, and the subtype of the many entity. (In other words, UCRELSH is used to implement the many-to-many relationship of UCGROUP, which contains the entity subtypes, with itself.) 

Occurrences are created as you define relationships on the Define Relationship form. 

Each occurrence of UCRELSH contains information describing the relationship, including the following: 

  * List of fields in the many entity that make up the foreign key. 

  * Indication of whether a DBMS index should be created for the foreign key in the table or file associated with the many entity. 

  * Delete constraint to be implemented for the relationship. 

## UCSCH.DICT

UCSCH contains information on application models. Each occurrence is identified by the name of the application model. 

Each occurrence of UCSCH contains information describing the application model. 

## UCTABLE.DICT

UCTABLE contains information on the entities defined in each application model. Each occurrence is identified by the name of the entity and the related application model. Assignments for DBMS entities operate on the entity name from UCTABLE, rather than the subtype name from UCGROUP. 

Occurrences are added whenever fields are defined for the entity. 

## UDICVER.DICT

UDICVER contains a single occurrence that identifies the version of the Application Objects Repository in use by this Uniface installation. 

## UFORM.DICT

UFORM contains information on the components and component templates you have defined. Each occurrence is identified by the name of the component or component template. 

Each occurrence of UFORM contains information describing the component or template, such as: 

  * Indication whether this is a component or component template. 

  * Component type (form, service, or report). 

  * Component behavior (normal, limited, record, and so on). 

  * Indication whether the component is self-contained. 

  * Communication attributes (synchronous or asynchronous). 

  * HTML properties. 

  * Video attributes, position, and dimensions for the component. 

  * Keyboard translation tables for input and output. 

  * Contents of component-level triggers. 

  * Component structure

## UGFIF.DICT

UGFIF contains field interface templates. Each occurrence is identified by the name of the template. 

Each occurrence of UGFIF contains the definition for that field interface template. 

## UGFLAY.DICT

UGFLAY contains field layout templates. Each occurrence is identified by the name of the template. 

Each occurrence of UGFLAY contains the definition for that field layout template. 

## UGFSYN.DICT

UGFSYN contains field syntax templates. Each occurrence is identified by the name of the template. 

Each occurrence of UGFSYN contains the definition for that field syntax template. 

## UGGIF.DICT

UGGIF contains entity interface templates. Each occurrence is identified by the name of the template. 

Each occurrence of UGGIF contains the definition for that entity interface template. 

## UGLYPH.DICT

UGLYPH contains bitmaps and other definitions for glyphs. Each occurrence is identified by the name of the glyph, library, and language, as well as the glyph class. The glyph class includes the size and GUI platform; this means that a single image with different sizes is created as separate occurrences in UGLYPH. 

## UGREGS.DICT

UGREGS contains the definitions for your global variables. Each occurrence is identified by the name of the variable and the library in which it occurs. 

## ULANA.DICT

ULANA contains entity descriptors (local analyzed application model information) and signature descriptors (from compiled component signatures). There are two occurrences for each entity from an analyzed model, identified by the model and entity name plus an occurrence identifier. There is also one occurrence for each compiled component signature, identified by the component name. 

Occurrences are added to ULANA when you analyze application models and when you compile a component signature. 

![Note icon](../images/note_icon.gif)Note: It is possible for compiled descriptors and signatures to be stored in files rather than in ULANA. For more information, see Resources Output Path ($RSO)..

## ULIBR.DICT

ULIBR contains information on your libraries. Each occurrence is identified by the library name. 

## USICPLB.DICT

USICPLB contains information on type libraries. Each occurrence is identified by the type library name, and includes the GUI ID for libraries and configurations in a Microsoft Windows OLE type library. 

## USILBCP.DICT

USILBCP contains information on component signatures in type libraries. Each occurrence is identified by the component interface name and type library name, and includes the GUI ID for components, operations, and events. 

## USILBSS.DICT

USILBSS contains information on signature subsystems in type libraries. Each occurrence is identified by the subsystem name and the type library name, and includes a list of public signatures for each subsystem in the type library. 

## USILINK.DICT

USILINK stores the actual, implementation-specific interactions between component implementations and component interfaces. Component implementations (the source components) call each other by activating their corresponding component interfaces (the target components). The entity USLINK models these interactions in the abstract, whereas USILINK models them in the concrete. 

Each occurrence of USILINK is identified by the source components implementation name, its type (that is, Uniface component, 3GL, or O/S), a link sequence number, and the target components interface name and target operation. 

Other information includes: 

  * The component interface name of the source component. 

  * The link type (that is, modeled, unidentified, resolved, or unresolved). 

  * Application model-specific data, if any, about the source component, such as the model name, entity name, field name, trigger mnemonic, and Proc line number. 

## USIMPKW.DICT

USIMPKW contains all the keyword links for component implementations. That is, it represents the many-to-many relationship between keywords and the component implementations. 

Each occurrence is identified by a keyword ID and the implementations name and type (see USIMPL.DICT). 

## USIMPL.DICT

USIMPL stores all possible implementations for a given component interface. For each component interface (the abstract model of the component), there can be: 

  * At the least, no implementations, meaning the component exists only as an interface model. 

  * At the most, one implementation for each supported type (that is, a Uniface form, service, or report; 3GL routine; or operating system service). 

Each occurrence of USIMPL is identified by the implementation name and its type, and contains the name of its parent component interface and an identifier. This identifier is used at deployment time to check that the source implementation (the activating component) is synchronized with the target component interface (the activated component), that is, that their corresponding operations and parameters match. 

## USIOPER.DICT

USIOPER contains information on the operations belonging to component implementations. 

Each occurrence is identified by the operation name, and the implementation name and type (see USIMPL.DICT). The operation information includes: 

  * The literal, case- and context-sensitive physical function name to be used for 3GL and O/S implementations. 

  * The return method to be used (for example, in $status, in the nth parameter, or as void). 

  * The body of the operation (for example, actual Uniface Proc code, or implementation of a C++ class method). 

## USIPARM.DICT

USIPARM contains information on the parameters belonging to a given operation of a component implementation. 

Each occurrence is identified by the parameter name, operation name, and the name and type of the implementation (see USIMPL). The parameter information includes: 

  * Interface template or shorthand describing a packing code, which provides a mapping of the Uniface logical data type to the physical, implemented data type. 

  * The fixed array size. 

  * A list of parameter attributes, such as the data type (for example, long, short, or double), the display format, the length, and so on. 

## USITEM.DICT

USITEM contains the definitions for items which occur on menus. Each occurrence is identified by the name of the menu, library, and language, as well as a sequence number. 

Occurrences are added during menu definition. 

Each occurrence of USITEM contains the definition for a menu item, including: 

  * Contents of menu item level triggers. 

  * Hint text for the menu item. 

  * Whether the menu item is enabled, checked, and hidden. 

  * Name of another menu, if this item is a cascading menu. 

## USKEYWD.DICT

USKEYWD contains all the keywords used in the signature entities of the Repository. 

Each occurrence is identified by a keyword ID, the technical name of the keyword which is associated with the keyword itself. Other information includes a description and a keyword category that can be used to group keywords for retrieval. 

## USLINK.DICT

USLINK stores the modeled interactions between component interfaces. Component implementations (the source components) call each other by activating their corresponding component interfaces (the target components). USLINK models these interactions in the abstract, whereas the entity USILINK models them in the concrete. 

Each occurrence of USLINK is identified by the interface name of the source component, plus the interface name and operation name of the target component. It includes a description, comments, and a code that identifies the owner of the link (that is, the component compiler or the component assembly workbench). 

## USMENU.DICT

USMENU contains definitions for menus. Each occurrence is identified by the name of the menu, library, and language. Occurrences are added when the menu is defined. 

## USOPER.DICT

USOPER contains information on the modeled set of operations belonging to each component interface. 

Each occurrence is identified by the operation name and the component interface name. The operation information includes free-form explanations of preconditions, post-conditions, and possible return values. 

## USOURCE.DICT

USOURCE contains the source definitions for your global objects, such as your panels, translation tables, messages, and so on. Each occurrence is identified by a code for the object type, the object name, and library, as well as by language, if applicable. 

Each occurrence of USOURCE contains the necessary source definitions for that object. 

## USPARM.DICT

USPARM contains information on the modeled set of parameters for each modeled operation belonging to a component interface. Each occurrence is identified by the parameter name, the operation name, and the component interface name. The information for each parameter includes: 

  * The parameter type (that is, basic or constructed). 

  * The direction (IN, OUT, or INOUT). 

  * The position of the parameter within the formal parameter list of the operation. 

## USSPCKW.DICT

USSPCKW contains all the keyword links for component interfaces, that is, it represents the many-to-many relationship between the keywords and the component interfaces. 

Each occurrence is identified by a keyword ID and the component interface name. 

## USSPEC.DICT

USSPEC contains information on component interfaces, the modeled, abstract specifications for components. Each occurrence is identified by the component interface name, and includes the following: 

  * An identifier which is used at run time to check that the source component implementation is synchronized with the target component interface, that is, that their corresponding operations and parameters match. 

  * The default implementation type, specified by the signature editor or component compiler. 

  * The communication default (that is, synchronous or asynchronous) 

  * The scope (that is, public or private) within the subsystem to which this interface belongs. 

## USTMP.DICT

USTMP is used by the Uniface component compiler to store its cross-reference entries. Each occurrence is identified by the name and type of the source component implementation, and includes all information needed by the component assembly workbench to update the data in the entities USLINK and USILINK. 

## USUBS.DICT

USUBS contains information on component subsystems, which partition component interfaces into logical groups. Each occurrence is identified by the subsystem name, and contains a description and comments. 

## UTPLFLD.DICT

UTPLFLD contains definitions for field templates. Each occurrence is identified by the name of the template. 

Each occurrence of UTPLFLD contains the definitions for that field template, including: 

  * The name of any interface, syntax, and layout templates used. 

  * Interface, syntax, and layout definitions. 

  * Contents of field-level triggers. 

## UXCROSS.DICT

UXCROSS is a repository table that is used to create cross-reference reports. It is populated with information in symbol tables. For more information, see UXCROSS and Cross-Reference Data and Facilities.

## UXFIELD.DICT

UXFIELD contains variations for field definitions appearing on components. In addition, it contains occurrences for the fields of the header, trailer, break, and area frames that you paint on a component, as well as the fields for areas of the startup shell screen that you paint for character mode applications. 

Each occurrence is identified by the name of the field, entity, application model, and component. 

Occurrences are added when you make a component variation to a field definition. 

Each occurrence of UXFIELD contains the definitions for the component variation of the field. These definitions include the following: 

  * Names of templates used for the interface, syntax, and layout definitions, as well as the shorthand definitions. 

  * Contents of field-level triggers. 

  * Widget information for the field. 

## UXGROUP.DICT

UXGROUP contains variations for entity subtype definitions appearing on components. In addition, it contains occurrences for the header, trailer, break, and area frames that you paint on a component, as well as the areas of the startup shell screen that you paint for character mode applications. 

Each occurrence is identified by the name of the entity (or frame), application model, and component. 

Occurrences are added when you make a component variation to an entity definition. 

Each occurrence of UXGROUP contains the definitions for the component variation of the entity. These definitions include the following: 

  * Default path associated with the entity subtype. 

  * Name of the entity interface template used and an indication of whether its definitions are copied or linked to the subtype, as well as the shorthand definitions. 

  * Contents of entity-level triggers. 

## UXREGS.DICT

UXREGS contains definitions for your component variables. Each occurrence is identified by the name of the component and variable. Component variables can be used only on the related component. 

Each occurrence of UXREGS contains the definitions for a component variable, including the data type and layout.