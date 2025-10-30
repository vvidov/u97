[📋 Table of Contents](../toc.md)

---

# Browsing Proc Modules in the Uniface Debugger

You can navigate to specific Proc modules in components or global Proc using the Browser and use it to set breakpoints and watches. 

  1. From the Debugger main window, choose View ► Browser. 

The Browser window is displayed.

  2. Double-click the appropriate icon to expand its structure. If Proc code is present, the code is displayed in the Trigger/Module pane.

  3. To open another structure, click the open icon in the Browser's toolbar, and select a structure.

     1. Choose a structure Type.

     2. If you chose Global Proc in the Type field, choose the source from the Look in field. 

     3. Optionally specify a Subsytem and Structure Name or a Library. 

You can enter a name, a retrieve profile, or leave it blank (the same as GOLD *).

     4. Click Retrieve to retrieve all structures matching your retrieve profiles and click Open. 

  4. To toggle in a displayed Proc module select the Proc line in the Trigger/Module pane and click the breakpoints icon in the Browser's toolbar.

  5. To watch a field or variable, highlight the field or variable name in the Structure pane, right-click and choose Add Watch.

  6. To edit the value of a field or variable, double-click the field or variable name.

Alternatively, highlight the field or variable name in the Structure pane, right-click, and choose Edit

The Edit Field, Variable, or Watch  form is displayed.

**Related Information**  

Monitoring Proc Modules