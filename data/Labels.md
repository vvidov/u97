[📋 Table of Contents](../toc.md)

---

# Labels

Labels are development objects that contain text that appears on a presentation component. 

Labels have properties, such as font, alignment, and transparency that can be set using the pop-up menu in the layout editor. Unlike widget properties, most label properties cannot be set in Proc. 

You can draw labels anywhere on a form component. They do not have to be contained inside an entity or any other object. Labels can overlap the borders of other objects (if the Border property for those objects has been set to Yes or Occurrence). They can also overlap area frames and line frames. 

![Note icon](../images/note_icon.gif)Note: If a label is not completely filled and its background color matches that of the component, Uniface reduces the label to fit the text, exposing any borders otherwise covered by the field. Uniface does not shrink labels that do not meet these criteria, so borders could be obscured, even though the contents of the fields fit within the borders. 

By default, the label rectangle includes a 2 pixel margin around the text, which can cause the label to wrap, even if there appears to be enough space for the text. To prevent this from happening, you can set Label Font to FormText. If you choose to do this, ensure that the FormText font defined in usys.ini is the same as Font0.

Labels support alternate language text using the $text Proc function. This enables you to provide alternate texts, such as a different spelling for American or British audiences, or a translated label for multilingual applications.

## Attached Labels

A label that has the same name as a specific field is said to be an attached label (even if it is not physically attached to the field). At run time, clicking an attached label gives focus to its associated field. In the case of check boxes, clicking the attached label modifies the field value.

Figure 1. Defining Attached Labels  
![Structure and Layout showing labels attached to fields](../images/attachedLabels.png)

Attached labels inherit the Label Font and Transparency properties of the widget used for the field. You can change the text of an attached label dynamically using the $labelproperties Proc function.

You can also define an access key for a label (if supported by the GUI), enabling the associated field to be activated by a keystroke.

## Internalized Labels

Attached labels of check box and command button widgets can be internalized so that the label becomes part of the widget. For example, by moving the attached labels in the previous figure so that they are physically attached to the widget, the label becomes part of the widget and takes on the widget properties. 

The check box label can only be attached to the right side of the widget. The command button label can be attached to any side of the widget. The dimension of the widget on the side where they attach must be the same.

For a label to be internalized on a command button, the following properties must also be met:

  * Representation is Uniface

  * Data Type is Image (any source), or one of the specific Image source data types

  * Field value specifies an image, for example: @D:\images\Save_16x16.png

Figure 2. Internalized Labels, in Layout Editor and in Runtime. 

The background color of the labels is still visible in the Layout Editor, but not in the runtime view.

![Internalized labels](../images/internalizedLabels_runtime.png)

## Dynamic Labels

Except for the text of attached labels (which can be set with $labelproperties), it is not possible to set labels or their properties dynamically. However, it is possible to create dynamic labels using the Hyperlink widget and setting its properties so that it mimics a label. You can manipulate the Hyperlink field in Proc, just as you would any other field. This makes it possible to program its value, location, dimensions, and so on.

**Subtopics**

  * [Defining Labels](definingLabels.md)  

  * [Using Transparent Hyperlinks as Labels](definingLabelsAsHyperlinks.md)  

**Related Information**  

Label

[Defining Labels](definingLabels.md)

[Access Keys](ALT_keystroke_access_keys.md "An access key is a key or combination of keys that, when pressed, gives focus to or activates a field or widget. Access keys help users to navigate Uniface components. Labels and some widgets support access keys.")

[Hyperlink](Hyperlink_1.md "The hyperlink widget activates the Detail trigger for the corresponding field.")