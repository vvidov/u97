[📋 Table of Contents](../toc.md)

---

# Menu (Server Page Layout Editor)

The Server Page Layout Editor has its own menu.

## File

Menu Item Name | Description  
---|---  
Import HTML | Select a HTML file from your local disks or network to import it into the current server page.  
Export HTML | Select a HTML file to export the current server page into the file.  
  
## Edit

Menu Item Name | Description  
---|---  
Undo | Undo the last editing action in the Layout Editor.   
Redo | Redo the most recently undone action.  
Cut | Cut selected text from the editor area and store it in the clipboard.   
Copy | Copy the selected text to the clipboard.  
Paste | Paste the text from the clipboard copied using Cut or Copy command to the current cursor location.  
Paste Without Formatting | Paste the text from the clipboard copied using Cut or Copy command to the current cursor position as simple text, for example, formatting information of clipboard text is discarded.  
Delete | Deletes the selected text from the current server page.  
Select All | Select All  
Find and Replace... | Search the current server page for a text string and replace it with another.   
Find Again | Search for the next occurrence of a text specified in Find and Replace...  
Find Previous | Search for the previous occurrence of the text specified with Find and Replace...  
Check Spelling | Spell check the text on the current page.  
Bind to Uniface Object | Bind the current selected XHTML element to a Uniface object.  
Look up bound Uniface object | For the selected XHTML element in the Server Page Layout Editor, go to the Uniface object that it is bound to in the Component Editor   
  
## View

Menu Item Name | Description  
---|---  
Show or Hide ► Format Toolbar | Toggles the visibility of the format toolbar, which contains various formatting buttons.  
Show or Hide ► Edit Mode Toolbar | Toggles the visibility of edit mode toolbar. Edit Mode Toobar is at the bottom of the Server Page Layout Editor just above the status bar. You can change to different views such as Normal and HTML Tags view with it.  
Show or Hide ► Status Bar | Toggles the visibility of the Status Bar situated at the bottom of the Server Page Layout Editor.  
Show or Hide ► Rulers | Toggles the visibility of horizontal and vertical rulers.  
Normal Edit Mode | Changes to the Normal Edit Mode viewing mode.  
HTML Tags | Changes to the HTML Tags viewing mode.  
Preview | Changes to the Preview viewing mode.  
Block Outline | Toggles the visibility of outline of block level elements on the server page.  
Text Zoom | Makes the text smaller on the server page. To restore the text size, press Ctrl+0. Displays the text one size larger on the server page. To restore the text size to the default, press Ctrl+0.  
  
## Insert

Menu Item Name | Description  
---|---  
Image... | Opens a dialog box to insert an image in the server page.  See [Adding Images to a Server Page](Adding_Images_to_Server_Page.md "You can insert GIF, JPEG, BMP, and PNG images into your server page. You can also use them to create links. Once you have inserted an image into your server page, you can edit its properties such as the height, width, spacing, and text alignment.").  
Table... | Opens a dialog box to insert an image in the server page.  See [Adding and Editing Tables in a Server Page](Adding_Tables_to_Server_Page.md "Tables are commonly used to organize data in a server page.").  
Form... | Opens a sub menu that opens a properties dialog box to insert a form, or a form object in the server page.  
Link... | Opens a dialog box to create a link. If clicked after selecting text in current server page, the selected text will be made the link. You can also define Friendship(XFN) properties by clicking More Properties in the dialog box.  See [Creating and Removing Links in Server Pages](Creating_Links_in_the_Same_Page.md).  
Named Anchor... | Opens a dialog for typing-in the name to insert a Named Anchor at the current position of the cursor. See [Creating and Removing Links in Server Pages](Creating_Links_in_the_Same_Page.md).  
Horizontal Line | Inserts a horizontal line in the current server page. See [Adding Horizontal Lines](Horizontal_Lines.md).  
HTML... | Opens a dialog to insert HTML code manually. This can also be used to insert comments, script code, and so on.  
Characters and Symbols... | Opens a dialog box to select special characters or symbols to insert in the current server page. See [Adding Horizontal Lines](Horizontal_Lines.md).  
Comment | Insert a comment in the server page.  
Break Below Image(s) | Inserts a break below images to make the text written besides the image to appear below it.  
Subst | Opens a XSubst Properties dialog box to enter a name of a field, select its type and set the value to insert in the current server page. See [Substituting Proc Functions and Including Files in Static Server Pages](Defining_Field_Check_Function_Including_file.md "You can use the <x-subst> tag to substitute some Proc functions \($formtitle, $putmess and $text\) or include files on a static server page.").  
Option | Opens an XOption Properties dialog box to insert an option in the current server page.  
Insert Uniface Object | Opens a dialog in which you can choose the Uniface object or objects to insert in the server page. See [Insert Uniface Objects in the Server Page Layout](InsertUnifaceObjectsInLayout.md "When creating the layout, elements in the layout must be bound to the component data structure as defined in the Component Editor. You can do this by copying the Uniface objects and inserting them into the layout as HTML elements.")  
  
## Format

Menu Item Name | Description  
---|---  
Font | You can choose the font face to apply to the selected text in the current server page. You can select the desired font face from the list containing all the available fonts installed on your system.  
Size | By selecting Smaller or Larger you can change the size of text being viewed in the Server Page Layout Editor. Selecting x-small, small, medium, large, x-large, or xx-large changes the font size of selected text in the current server page.  
Text Style | You can select the HTML Text Style which will be applied to the selected text in the server page.  
Text Color... | Opens the color picker popup window to choose the color for selected text.  
Discontinuing Text Styles | Discontinues the application of any text styles being used from the current position of the cursor.  
Discontinue Link | Discontinues the text to be link text from current position of cursor.  
Remove Named Anchors | Removes the selected named anchor.  
Paragraph | Gives the option to tag the selected text as Body Text, Paragraph, Heading Level-1 to Level-6, Address, or preformatted text.  
List | Start a list with an option for various list types such as Bulleted, Numbered, Term or Definition. Choosing List Properties opens a dialog box to manually edit list properties.  
Increase Indent | Increases the indent of the selected block of text.  
Decrease Indent | Decreases the indent of the selected block of text.  
Align | Lets you select the alignment for the selected text. You can make the text to be center aligned, left aligned, right aligned or simply justified text.  
Positioning Grid | Opens a dialog box to set the resolution in pixels for moving a layer.  
Advanced Properties | Opens the Advanced Property Editor where you can manually edit/add HTML attributes, Inline Styles, or even Javascript events. See Using the Advanced Property Editor.  
Page Colors and Background... | Opens a window to select Page Colors and Background. You can select the color of Normal text, Link text, and Active and Visited link text. You can also choose the background color for your server page and optionally attach a background image to the page.  
Page Title and Properties... | Opens up the Page Properties window where you can add the Title, Author, and Description information for your server page. You can also specify the language and the writing direction you will be using in the current server page.  See Setting Server Page Properties.  
  
For information on formating a server page, see [Formatting a Server Page](Formatting_Server_Pages.md) and Using Status Bar for Formatting a Server Page.

## Table

Menu Item Name | Description  
---|---  
Insert ► Table | Opens a dialog box to choose various properties of table to be inserted at the current location of the cursor. Users can choose the size of table by clicking on the shown table grid or choose precise table size. Other cell properties like cellspacing, cellpadding, etc can also be set.  
Insert ► Row Above | Inserts an empty row above the currently active table row.  
InsertRow Below | Inserts an empty row below the currently active table row.  
InsertColumn Before | Inserts an empty column before the currently active table column.  
InsertColumn After | Inserts an empty column after the currently active table column.  
InsertCell Before | Inserts an empty cell before the currently active table cell.  
InsertCell After | Inserts an empty cell after the currently active table cell.  
SelectTable | Select the whole table.  
SelectRow | Select the currently active row.  
SelectColumn | Select the currently active column.  
SelectCell | Select the currently active cell.  
SelectAll Cells | Select all cells. This is different from selecting the whole table, as changes will be applied individually to all cells rather than the table.  
DeleteTable | Delete currently active table. User with caution, all table data will be lost.  
DeleteRow(s) | Delete currently active row or selected rows of table.  
DeleteColumn(s) | Delete currently active column or selected columns of table.  
DeleteCell(s) | Delete currently active cell or selected cells of table.  
DeleteCell Contents | Delete contents of active cell.  
Join With Cell to the Right | Merge current table cell with the cell immediately to its right.  
Split Cell | Split a cell which has a colspan value of more than 1.  
Create Table from Selection | Creates a table from the selected text. A row is created for each paragraph of selected text. Column separations can be chosen to be either of comma (,), space ( ), or a user defined character.  
Table or Cell Background Color... | Opens a dialog box to edit table or cell background color.  
Table Properties... | Opens the table and cell properties editing window. You can change all table and cell properties using the simple GUI.  
  
For information on creating tables, see [Adding and Editing Tables in a Server Page](Adding_Tables_to_Server_Page.md "Tables are commonly used to organize data in a server page.").

## Tools

Menu Item Name | Description  
---|---  
Markup Cleaner | Opens the Markup Cleaner window. Markup cleaner tidies up the html code by removing extra <br> tags, empty blocks, etc.  
CSS Editor | Opens CaScadeS the inbuilt CSS editor for editing CSS style rules.  
HTML Resource Editor | Opens the HTML source of the current server page. See [Layout of Static Server Pages](HTML_Source_Editor.md "Static server page layouts are XHTML-based and include Uniface-specific tags to define the component data structure, as well as standard XHTML for defining the layout and appearance.").  
Extensions | Opens the Extension manager which can be used to install or remove installed extensions. Extensions adds new features to the Server Page Layout Editor.  
Themes | Opens the Theme Manager which can be used to install or uninstall themes for the Server Page Layout Editor.  
Web DevelopmentJavascript Console | Opens Javascript console window.  
Web DevelopmentJava Console | Opens Java console window.  
Preferences | Opens the Preferences window to change personal preferences for the Server Page Layout Editor. See Setting Preferences for the Server Page Layout Editor.