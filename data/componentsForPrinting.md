[📋 Table of Contents](../toc.md)

---

# Designing Components for Printing

Any presentation component can be used for printing, but report components are the most appropriate choice when you need to provide specialized print control or batch processing. A report component does not allow user interaction or database I/O. 

When designing components for printing, consider the following: 

  * Keep the component simple. Do not define too many component entities and fieldsthis impairs maintenance and performance. 

  * Design your components so that the maximum degree of selection and sorting occurs before you manipulate the data and format it for printing. 

  * You do not need to draw more than two occurrences vertically. Uniface automatically expands any entity that contains more than one occurrence when you print with print mode All or Clear. 

  * When drawing fields and labels, take into account that Uniface expands fields if they contain more data than is visible in the component when printing with print mode All or Clear.

  * Be careful when drawing labels. For entities that show one occurrence only, the labels are repeated for each instance of entity expansion. If more than one occurrence of an entity has been drawn (vertical repetition), the label is only repeated (as drawn) for the last painted occurrence. 

  * To handle entities and the labels they contain as single units, draw a named area frame around an entity. This protects text as part of the entity, and allows you to drop the complete contents of the named area frame if, for example, the enclosed entity does not contain data. 

  * When printing runs onto another page, use a break frame to repeat the contents of a named area frame above the associated enclosed entity. 

  * If you draw two or more entity (or named area) frames next to each other, draw the bottom lines of each entity frame on the same line. 

## Field Layout

Fields are expanded if they contain more data than is visible on screen, except in the following instances: 

  * Fields in header and trailer frames are not expanded because the dimensions of header and trailer frames are fixed and cannot change at runtime. 

  * Fields that are declared as single-line edit boxes are not expanded vertically when printing.

For example, if a field frame has a horizontal size of ten and the field contains 30 characters of data, not all the data can be printed on the first line. Uniface expands the field frame to print the field over three lines, each line containing ten characters of the data in the field. Uniface breaks a line on a space character whenever possible. 

Labels are not repeated on the additional lines, and more than one field on a line can have additional data. 

## Entity Layout

Uniface uses the depth of an entity as drawn on the component (that is, the value of $framedepth for that entity) to determine when the last line has been printed. After printing the last line, Uniface checks whether there are more occurrences to be printed. If so, the additional occurrences are printed before Uniface goes to the next line on the form.

If you draw an entity with no fields, and this entity is populated with data when you start printing, Uniface prints an empty line for each occurrence of that entity. This can cause your printout to contain seemingly meaningless empty space.

If an entity is nested inside another entity, Uniface prints an occurrence of the outer entity and all associated occurrences of the inner entity before printing the next occurrence of the outer entity. This process continues to as deep a level as has been drawn. 

## Borders

Uniface expands the borders of frames during the printing process, if necessary. The general rule is that if a line contains vertical border characters, these are repeated as necessary. When the borders are interrupted by a page break, Uniface closes them off as drawn on the component canvas and reopens them on the following page.

If you draw two or more entity frames (or named area frames) next to each other, draw the bottom lines of each entity frame on the same line to avoid ygly print results.

## Label Placement

Uniface prints the labels according to strict rules, depending on where they are placed, and whether the label is set to repeat. You can place labels in any of the following places: 

  * In the entityIf the entity is drawn with only one occurrence, labels are repeated for each instance of entity expansion. If the entity is drawn with multiple occurrences, labels are printed for the first occurrence but are not repeated in subsequent occurrences. However, you can change this behavior by setting the label's repetition property. (Right-click the label and choose Label ► Repeat or Label ► Repeat if not empty.)

  * In a named area frame that surrounds the entityThis allows you to protect text as part of the entity, provide column titles that are treated as part of the entity, or suppress printing of the entity, for example, if it contains no data. However, Uniface does not automatically repeat the contents of a named area frame above the associated enclosed entity when printing flows over onto another page. To repeat this information on a following page, you must use a break frame.

  * In an outer entityDrawing labels for an inner entity in the surrounding outer entity is similar to painting the text in a named area frame. However, text and occurrences of the inner entity is not protected against page breaks if the page break occurs between the text and the inner entity. Also, if the inner entity is suppressed because there is no data, the detached label text remains. 

  * On the component, outside all entitiesThe label is not contained by any kind of frame. This causes Uniface to print the label once, in the position that it occupies after all expansion of entities and fields has taken place. An unnamed area frame enclosing the text does not affect this rule. 

  * In a break framePlacing a label in a break frame gives you the freedom to print the text at any point where an (entity-level) Occurrence Gets Focus or Leave Printed Occurrence trigger is activated. The printbreak statement is only allowed in the these triggers. 

**Subtopics**

  * Layouts for Printing  

  * Triggers for Printing  
Much report writing is data-drivenyou might want to print a number of different things in different situations, depending on the data in the report. This involves using conditional Proc code that checks what is happening in the form and directs the print process accordingly.
  * Proc for Printing and Reports  
The Proc language provides print-specific statements and functions, but there are also instructions that should be avoided in reports.
  * Selecting and Sorting Data for Printing  
Selecting and sorting your data before printing is critical to good reports. 
  * Suppressing and Manipulating Occurrences During Printing  
You can determine whether or not Uniface prints an occurrence present in the component by using conditional Proc code in the Occurrence Gets Focus trigger. 
  * Controlling Page Breaks  
A page break is the point at which Uniface inserts a trailer frame (if drawn), issues an eject instruction, and continues printing on the following page. 
  * Printing Headers, Footers, and Inline Headers  
You can use header, trailer, and break frames to print titles, column headings, date and time, page numbers, subtotals and totals, or to suppress printing.
  * Initiating Printing  
You initiate the print process from within Uniface using the Proc print command or the ^Print structure editor function.

**Related Information**  

Constructing Forms and Reports

Defining the Layout of Reports