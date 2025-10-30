[📋 Table of Contents](../toc.md)

---

# Component Layout

A presentation component's layout is the way it presents data to the user, either on screen or in print. The layout usually reflects the component's data structure, although this is not visible in the runtime component. For form components, it is possible to change the layout at runtime using Proc, for example repositioning fields to ignore entity boundaries. 

## Layout of Server Pages

The layout and appearance of server pages is defined as HTML. The layout definition can be stored in the Repository, but it can also be stored as one or more separate files with an .hts extension. This makes it possible for web designers to maintain the appearance of server pages, while developers control the data and interactions. 

In dynamic server pages, the IDs of elements representing component entities and fields bind the HTML element to the Uniface object in the component structure. In static server pages, Uniface-specific tags define the component entities and fields. 

Figure 1. Layout of Dynamic Server Page (Source View)  
![HTML layout of DSP showing source view.](../images/webLayoutSource.png)

The layout editor for web pages supports several views of the layout.

Figure 2. Layout of Dynamic Server Page (Normal View)  
![HTML layout of DSP showing the normal view. It is not WYSIWYG, but does give an apporximate indication of the appearance of the web page.](../images/webLayoutNormal.png)

Figure 3. Layout of Dynamic Server Page (Runtime)  
![Dynamic server page at runtime](../images/webLayoutRuntime.png)

For more information, see Developing Web Applications.

## Layout of Forms and Reports

The basic elements in a component layout are:

  * Canvasrepresents the true physical dimensions of the component.

  * Entity and field rectanglesrepresent the dimensions of entities and fields on the component. 

  * Labelscontain text that appears on the form. Labels can be associated with a field, integrated in a field widget (for example, a radio group), or can be freestanding text.

  * Widgets or HTML Controlsuser interface controls for presenting data, including entity-level widgets such as grids, and field-level widgets such as text fields and check boxes.

  * Frames, lines, splitsborders, divisions, splits, page breaks, headers and footers and so, which can add clarity or additional processing to the layout. 

In creating a component layout, you _draw_ the elements you want onto the canvas. 

Figure 4. Development Form  
![Graphical content.](../images/formLayout.png)

Figure 5. Runtime Form   
![Graphical content.](../images/formLayoutRuntime.png)