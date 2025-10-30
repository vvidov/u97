[📋 Table of Contents](../toc.md)

---

# Entity Widget Properties

In Form and Dynamic Server Page components, you can manipulate the appearance of an entity or occurrence by setting its representation properties, even if there is no entity widget explicitly available. 

You can control the runtime values of these entity widget properties in Proc using the $EntityProperties and $CurEntProperties functions. These functions can only return properties that have been explicitly set, either by a previous Proc function, or declaratively in the Development Environment. If no properties are explicitly set, the default property values are used and the Proc functions return an empty string. 

All the properties associated with an object can be changed, up until the time that the component is presented to the user. After this, only changes made to dynamic properties have an effect.

In Form components, you can choose to use a Grid widget or rely on the default entity representation (that is, the Widget Type property set to none). In both cases, you can set widget properties declaratively or in Proc. For more information, see [Default Entity Widget](DefEntityWin.md "In Form components on Windows, when Widget Type = none, the entity uses a multi-occurrence list \(with a minimum of one occurrence\) as the default entity-level widget.") and Grid.

For entities and occurrences, Dynamic Server Page components support the same property set as the AttributesOnly widget. The entity widget properties can only be set in Proc or JavaScript. They can not be set declaratively in the Development Environment. For more information, see [Entity and Occurrence Properties in Dynamic Server Pages](dsp_DefEntity.md "In Dynamic Server Page components, you can manipulate the widget properties of entities and occurrences in the runtime component using Proc or JavaScript. It is not possible to set these properties declaratively.") and uniface.Entity.

**Related Information**  

[Default Entity Widget](DefEntityWin.md "In Form components on Windows, when Widget Type = none, the entity uses a multi-occurrence list \(with a minimum of one occurrence\) as the default entity-level widget.")

Grid

[Entity and Occurrence Properties in Dynamic Server Pages](dsp_DefEntity.md "In Dynamic Server Page components, you can manipulate the widget properties of entities and occurrences in the runtime component using Proc or JavaScript. It is not possible to set these properties declaratively.")

[$entityproperties](entityproperties.md "Return or set the current widget properties of an entity.")

[$CurEntProperties](CurEntProperties.md "Sets properties for an inner entity within the current occurrence of its parent entity.")