[📋 Table of Contents](../toc.md)

---

# Using Status Bar for Formatting a Server Page

The Server Page Layout Editor enables yout to edit inline styles and apply class or id tags to selected text using the status bar. 

The status bar shows the position of the cursor with respect to the HTML tag hierarchy. Select a tag in the status bar, right-click, and choose a formatting function.

Figure 1. Server Page Layout Editor Status Bar  
![Graphical content.](../images/status_bar_formatting_page.jpg)

Menu item | Explanation  
---|---  
Select |  Selects the entire text bounded by the style tag.  
Remove tag | Removes the style tag, and in turn all the styles for that tag will be removed.  
Change tag | Change the tag used for the text with the least effort. Choosing Change Tag makes the text for the corresponding tag editable in the status bar. Type in the desired tag and press Enter. The default properties of the tag will be applied to the text in the Web page.  
Inline styles | While in any of the Normal, HTML Tags, or Preview viewing modes the tags surrounding the current position of the cursor are shown in the status bar. Style properties of any of the tags can be changed by choosing an option from submenus.   
ID | Shows ID tags (if available) from the current style sheet applied to the document. To apply a particular tag to the selected text, just click on that ID tag. For elements that are bound to Uniface objects, it shows the object name.  
Classes | Shows the class tags (if available) from the current style sheet applied to the document. To apply a class to the selected text just click on that Class tag.  
Advanced Properties | Use the Advanced Property editor for adding HTML attributes and Javascript to objects such as tables, images, links, and so on.   
  
To change inline style properties:

  1. Right click on the tag you wish to edit.

  2. Choose Inline Styles and the properties section you want to edit:

     * Text Properties

     * Border Properties

     * Background Properties

     * Box Properties

     * Aural Properties

     * Extract and create Generic Style

Selecting any of the options except Extract and create Generic Style opens the corresponding tab from CSS editor. With the corresponding section open, you can define your own styles which will be saved according to W3C CSS coding style.

The Extract and create Generic Style option allows you to extract the style information into an style rule and save it in the external/internal style sheet.