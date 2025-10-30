[📋 Table of Contents](../toc.md)

---

# Using the Grid Widget

Use the grid widget to display multiple occurrences in a tabular format.

The grid widget is an entity-level widget. Although it is possible to set the default Widget Type when creating the application model, it is more common to set the Widget Type when defining the component entity.

  1. In a form component, draw an entity frame that represents the size you want the grid widget to occupy.

You only need to draw one occurrence of the entity. If you draw more, they will be ignored.

  2. Edit the component entity properties and set the Widget Type to Grid.

![Tip icon](../images/tip_icon.jpg)Tip: If you have an existing form that you want to convert to use a grid widget, changing the widget type of a component entity automatically changes the entity to a grid in the layout. Note that some widgets are not supported in the grid. See [Widgets and Properties Supported in Grid Widget](SupportedFieldLevelProperties.md "The Check Box, Color Box, Combo Box, Command Button, Drop-Down List, Edit Box, Picture, and Spin Button are supported in the Grid widget, but many of their properties are not.").

  3. Load the fields into the entity, including the labels.

The labels are required if you want the grid widget to display column headings.

You can choose any layout, although the horizontal layout makes the most senseat runtime the fields are shown in columns, regardless of the layout selected in the Load Fields dialog. 

  4. To make the appearance in the layout editor more closely reflect the runtime appearance, arrange the sequence and size of fields as desired.

At runtime, users can resize the columns so this is just for the default size.

  5. For layout management in a resizable form, use split bars to define the fixed areas of the form and the Attach to Window grid widget properties to control in which directions a grid widget can be resized.

For example, the following layout uses three split bars, with the properties set to Locked and Attach to the Top, Bottom and Right, respectively. The Attach to Window grid widget properties are also set to Top, Bottom, and Right.

![Split bars in Grid widget](../images/gridSplitBars.png)

When the component is resized at runtime, the areas at the top, bottom, and right of the form remain a constant size, but the size of the grid changes as the size of the form size changes. By setting the Style property of the split bars to Hidden, you can make this behavior complete transparent to the user. 

Figure 1. Runtime Grid With Hidden Split Bars  
![Runtimw component with data. Split bars are hidden.](../images/gridSplitBarsRuntime.png)

  6. If you want to enable sorting by clicking column or row headings, program the extended triggers ColumnHeader_LClicked and RowHeader_LClicked.

For example:
         
         trigger ColumnHeader_LClicked 
         params 
           string fieldName: in 
           numeric shiftKey: in 
         endparams
         
           ; clear the selected occurrences
           call clearOccurrenceSelection("<$entname>.<$modelname>")
           ; Clear any first selected occurrence
           $firstSelectedOccurrence$ = 0
           ; sort occurrences based on the clicked column
           if ($sortOrder$ = "%%fieldName%%%:a")
             $sortOrder$ = "%%fieldName%%%:d"
           else
             $sortOrder$ = "%%fieldName%%%:a"
           endif
           sort/e "<$entName>", $sortOrder$
           $prompt = fieldName
         
         end ; trigger ColumnHeader_LClicked 

  7. If you want to have automatically resize columns proportionally when the width of a column or the entire grid is changed, you can use the extended triggers Column_Resized or Viewport_Resized. 

These triggers give enable you to completely control how the columns are resized. For example, when the grid widget is resized, a product number column may need to remain a fixed size while the width of the comments field needs to be changed.

**Related Information**  

[Grid](Grid.md "An entity-level widget that represents the fields and occurrences of the entity within a grid framework, resembling a spreadsheet.")

[Defining Split Bars](definingSplitBars.md)

[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.")