[📋 Table of Contents](../toc.md)

---

# How Uniface Prints

When printing a form or report, Uniface begins with the first occurrence it encounters in the component, reading vertically from top to bottom. When necessary, field and entity frames are expanded, so that data that does not fit in the frame is also sent to the print file. 

Printing takes place on a per line basis. As Uniface prints, it scans the component from left to right, top to bottom. 

  1. When it encounters the top left corner of an occurrence of an entity, Uniface activates the Occurrence Gets Focus trigger for that entity. 

  2. If the current occurrence of that entity has not yet been fetched, Uniface activates the Read trigger to fetch the data. 

  3. As Uniface proceeds through the form, it formats each line into the print file. When printing with print modes All or Clear, field and entity frames are expanded, so that data that does not fit in the frame is also sent to the print file.

  4. For each occurrence that has been formatted to the print file, Uniface activates the Leave Printed Occurrence trigger before proceeding to the next occurrence of the entity. 

  5. If necessary, the Read trigger is activated again to fetch the next occurrence of data.

**Related Information**  

[Designing Components for Printing](componentsForPrinting.md "Any presentation component can be used for printing, but report components are the most appropriate choice when you need to provide specialized print control or batch processing. A report component does not allow user interaction or database I/O.")

Layouts for Printing

Triggers for Printing