[📋 Table of Contents](../toc.md)

---

# Defining Map Widgets

Use the map widget to define areas of an image that are potentially sensitive to mouse action. 

  1. Set the component field's Widget Type to Map.

  2. Set the size and position of the field by drawing it in the layout editor or setting the properties. 

  3. Specify the background image and other widget properties.

  4. Define the areas (called polygons) of the user's screen that are potentially sensitive to mouse action.

For each polygon you define, specify its associated tag name and tag title. The tag name is the value returned in the widget field when the tag is selected. 

The Area indicates the number of areas that have been defined for the tag. The tag's title is used in the pop-up menu and as tool tip text. Use the Enable field to specify whether a tag is available to the user at run time. 

The extended trigger rollover is fired when a user moves into a map polygon after the Sense property has been set to rollover. At this point the specified rollover image demarcates the polygon.

**Related Information**  

Map

rollover