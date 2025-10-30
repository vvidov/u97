[📋 Table of Contents](../toc.md)

---

# Image Type

Type of image to use.

Value  |  Description  
---|---  
(Default) |  If not set, the default value is used  
Glyph |  Use the specified glyph   
File |  Use the specified file   
  
## Usage

Dynamic? |  No  
---|---  
Supported in Grid? |  No  
Dependencies: |  Image File or Background Image  
  
## Applies to

  * [Drag and Drop Formats](Format_1.md "Drag and drop formats are global objects that define drag and drop behavior, including the default action, pop-up menu, and icon that are available when performing drag and drop actions in the tree and picture widgets. They are not used for drag-and-drop widgets.")
  * [Map](Map.md "The map widget defines areas of an image field that are potentially sensitive to mouse action.")
  * [Forms](formComponents.md "Form components provide the user interface for Windows applications. They are always executed on the local client system and can be modal \(form retains focus until it is closed\) or non-modal \(users can switch focus to other forms\). They can also be used for character-based applications.")
  * [Startup Shells](startupShell.md "A startup shell is an application module used to initialize and run an application \(Windows or character-based\) or application server. For mobile apps, it is a development object that specifies the properties required to generate a deployable mobile app.")
  * [Entities](entities.md "An entity defines a logical data aggregation. It usually represents a relational database table, although it is possible to define non-database entities for transient application data. If you define your model correctly, Uniface manages the data according to the relational model, regardless of the DBMS you use.")
  * [Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.")

## Drag and Drop Format

For drag and drop formats, this property defines the type of image to use as the drag and drop icon. The default is none. You should define a secondary glyph with white pixels at the places where you want the cursor to be transparent. 

Specify the image to use in the Glyph or Image File property, as appropriate.

## Map Widget

For map widgets, this property defines the type of image to use as the background image on the map widget. The default is Glyph.

Specify the image to use in the Image Name property.

## Startup Shell, Form, and Default Entity Widget

For startup shells, forms, and entities, this property defines the type of image to use as a background image. Uniface automatically resizes the image to fit the window (subject to the Preserve Aspect Ratio property). 

Specify the image to use in the Background Image property.