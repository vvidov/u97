[📋 Table of Contents](../toc.md)

---

# Named Area Frames

A named area frame can be used to define a logical unit that can be formatted in forms or used in reports to add and protect text as part of an entity. 

If no other name is given, an area frame is assumed to have the name FRAME. This and any other name can be used to format the frame in forms using settings in the application initialization file. For more information, see [Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.").

## Controlling Printing using Named Area Frames

Named area frames can be used in reports to control printing, When an area frame encloses an entity and has the same name as the entity, the entity and any other text that is enclosed by the area frame is treated as a single unit for printing purposes. This enables you to:

  * Provide column titles that are treated as part of the entity, but are not repeated with every occurrence. 

![Note icon](../images/note_icon.gif)Note: When printing flows over onto another page, the contents of the named area frame above the enclosed entity is not automatically repeated. To repeat this information on a following page, you must use a break frame.

  * Suppress the complete contents of the named area frame if, for example, the enclosed entity contains no data. 

This behavior is applicable only when the following rules are applied

  * The area frame is given the same name as an entity it encloses. 

  * The named area frame cannot enclose multiple down (many) entities. There is no limit to the number of up (one) entities it may contain.

  * The enclosed entity frame cannot be inside another entity within the borders of the named area frame.

**Related Information**  

[Printing from Uniface](printing.md "Uniface supports printing from presentation components, which determine the content and layout of the data to be printed.")