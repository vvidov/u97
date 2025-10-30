[📋 Table of Contents](../toc.md)

---

# Edit Modes

The appearance of an object in the Preview edit mode is close to what it is during deployment. In the Normal edit mode, the boundary of an object is marked. In the HTML Tags edit mode the boundary and the type-tag of an object is marked. The Source edit mode allows you to edit the HTML source code.

The illustrations show the contents of a dyanmic server page displayed in the different modes.

## Normal Edit Mode

In the Normal edit mode, the boundary of an object is marked. 

Figure 1. Normal Edit Mode  
![Graphical content.](../images/normal_view.png)

## HTML Tags

In the HTML Tags edit mode the boundary and the type-tag of an object is marked. It is often easier to position the cursor in this mode than in normal mode.

Objects are represented in a hierarchical structure rooted by the <body> tag. Double-click an object to edit the properties of the object.

Figure 2. HTML Tags Edit Mode  
![Graphical content.](../images/html_view.png)

The table lists several types of objects in the editing area in the HTML Tags edit mode.

HTML Tag |  DSP Object |  USP Object |  Explanation  
---|---|---|---  
![Graphical content.](../images/body_tag.JPG) |  <body> |  <body> |  It is in the upper left corner of the editing area. It cannot be removed and its position cannot be changed. You cannot insert objects outside the <body> tag.  To edit its properties, choose Format ► Page Title and Properties from the main menu of the Layout Editor. Selecting the <body> tag in the Status Bar selects all objects. If you now click press the Delete key, all objects are deleted. Choose Edit  ► Undo to recover them.  
![Graphical content.](../images/field_tag.gif) |  |  <input> |  Used in dynamic server pages, it is usually located inside a <td> or <div> tag.  
![Graphical content.](../images/label_tag.gif) |  |  <label> |  Used in dynamic server pages, it is usually located inside a <td> or <div> tag.  
![Graphical content.](../images/form_tag.JPG) |  |  <form> |  Used in static server pages, it is located inside the <body> tag.  
![Graphical content.](../images/entity_tag.JPG) |  |  <x-entity> |  If its content needs to be submitted to the Web server, it is inside the <form> tag of USP or the <div> or other tag of a DSP.  You can insert it inside a table cell. You can also insert tables inside an <x-entity> to arrange the layout of your data.  
![Graphical content.](../images/occurrence_tag.JPG) |  |  <x-occurrence> |  Used in static server pages, it is inside the <x-entity> tag and its name must be the same with its parent <x-entity>'s name.  
for example,  ![Graphical content.](../images/subst_tag.JPG) |  |  <x-subst> |  Used in static server pages, it is inside an <x-occurrence> tag, if it needs to be repeated.  
  
## Source

The Source edit mode allows you to examine and edit the HTML source code. To use this approach, you should understand XHTML and have a good understanding of the layout structure of a server page. If you know how to work with XHTML source code, you can insert additional tags, style attributes, and JavaScript into your server page. If not, it is best not to edit the XHTML source. 

![Note icon](../images/note_icon.gif)Note: Although changes you make to the code itself are save when you edit in Source mode, formatting such as spacing and line breaks are not. The HTML code is generated each time you switch to this view. 

The <head> of a server page can only be edited in this edit mode. It does not appear in the editing area of the Layout Editor.

![Graphical content.](../images/source_view.png)

## Preview Edit Mode

The appearance of an object in the Preview edit mode may resemble the runtime appearance. However, because the actual HTML that Uniface generates for the server page, there can be significant differences. The text of labels bound to the label object is displayed, as well as the content of the edit box. 

In dynamic server pages, widgets that are defined as Command Buttons 

Figure 3. Preview Edit Mode  
![Graphical content.](../images/preview_view.png)