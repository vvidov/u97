[📋 Table of Contents](../toc.md)

---

# Diagram Properties

Choose the entities to be displayed on the diagram and choose the details to be shown.

Use the Diagram Properties dialog to choose which entities of your model are to be displayed on the diagram. For each diagram, you can also provide a description and comments, and specify a background image or color.

For a new diagram, all entities from your model are shown in the selection list (under Selected Entities), from which you can pick which entities to display on the diagram. For an existing diagram, you can change which entities are displayed by deselecting some and selecting others.

Alternatively, you can choose Entity name profile to enter a profile string (for example, ENT?66 or EN*;DE*) to display only those entities that fit the profile. If you then click Selected Entities, you can see the list of entities that fit the profile, so you can further refine the list.

![Note icon](../images/note_icon.gif)Note: If you choose not to show certain entities and relationships, they are not removed from the application model, but only not displayed on the diagram.

## Fields

  * Selected Entities

Click the check boxes next to the entities you want to display on the diagram. Click the Select All/Deselect All button to set all check boxes on or off.

  * Entity name profile

Enter a profile string to display all entities fitting the profile. Using profile strings is especially handy when you are still modelling your application and want to use the diagram dynamically to see what you have doneusing the Selected Entities mode is static. 

The default profile is * (GOLD *), which will retrieve all entities from the model. 

Be aware of the following when you use profile strings with an existing diagram:

    * A particular profile string might result in an entirely different selection of entities for display, so you will be asked first before the diagram is updated.

    * If you add entities to the model after you have used a profile to display a set of entities, synchronization (both automatic and manual, explained below) will detect those added entities whose names match the profile used. You will be asked whether the matching entities should be added to the diagramanswer "Yes" (to allow entities one-by-one), "Yes for All", "No" (one-by-one), or "No for All".

Click Show functional subtypes and Show component subtypes if you want to see these on the diagram. 

  * [Description](Description_UDESCR.md "Brief description of the development object.")

  * [Comments](Comments_UCOMMENT.md "Extended description of the development object.")

  * Entity View Options

These check boxes are self-explanatory. 

  * Relationship View Options

    * Show inter-model relationships

If selected, relationships from entities in your model to entities outside your model are displayed, as well as the Many entities in the relationship.

    * Show one arrow per relationship

The default is to show all relationship arrows, drawn from the key field in the One entity to the key field in the Many entity, which is very useful for examining the exact constituents of the relationships, but can cause your diagram to become very cluttered with arrows.

If you choose to show only one arrow per relationship, arrows are simply drawn between the midpoints of the entity boxes in the relationship.

  * Diagram options

These check boxes are self-explanatory. 

  * Background Image filename

You can choose your own image for the diagrams background. Enter the complete path to your image file, or click >> to browse for one.

  * Background color

You can specify the color for the diagrams background color. Click >> to open the Microsoft Windows Color dialog box. If you specify both a background image and a background color, the image takes precedence.

  * Synchronization Mode

When you make changes to your model, the model diagram must be synchronized to show the latest information. The default for new diagrams is Automatic Synchronization, which initiates synchronization each time you return from a UDE property form where you have changed your model objects (for example, adding, deleting, or changing entities, fields, and so on). 

If your model is very large, such automatic synchronization can be interruptive and time-consuming, so it is handy to make several changes to your model, then synchronize when you want to. In this case, click Manual Synchronization Mode, and when you are ready to synchronize the diagram with your changed model, choose File ► Synchronize.

If all you want to do is navigate your diagram, it is best to choose Manual Synchronization Mode.

![Note icon](../images/note_icon.gif)Note: Automatic synchronization is also performed each time an existing diagram is opened.

**Related Information**  

[Subtype Entities](functionalSubtypes.md "Subtype entities \(also referred to as subtypes\) are specializations of entities. A subtype is the equivalent of an alias for a relational table and does not exist as a physical table in its own right. Fields and relationships defined for the supertype entity \(the entity specialized by the subtype\) are reproduced in the subtype. Uniface distinquishes between functional subtypes and component subtypes.")

[Component Subtypes](Component_subtypes_for_three_tier_development.md "A component subtype is an entity subtype for use within a particular component. Uniface can generate a set of component subtypes from each entity defined as a business object in the application model, regardless of whether it is an entity supertype or a functional subtype.")

[Subfield Separator and Profile Characters](Subfield_separator_and_profile_characters_IS.md "Uniface uses part of the reserved area of each meta character set \(that is, the first 32 characters plus the last character\) to store characters with special meaning within Uniface.")