[📋 Table of Contents](../toc.md)

---

# Migrate Dynamic Server Page Properties

You can choose how the default values for the dynamic server page widget type and properties are set in field definitions in application models and templates. 

Uniface 9.4 introduces a new Dynamic Server Page (DSP) component type. As a result, a new widget type field has been added to field definitions and field template definitions. Each new widget has its own widget properties that also have initial values.

Figure 1. Widget Type in Field Definitions  
![Graphical content.](../images/DSPWidgetTypeInFieldDefs.gif)

You can choose how to populate the initial values of these fields.

If you are planning to develop rich internet applications using DSPs, you may wish to set the initial values of these fields based on your current application. For example, if you already have web applications built with static server pages, it may be preferable to base the initial values on the USP widgets rather than the form widgets.

DSP widgets are more numerous and richer than those available for static server pages, so it is possible to have a DSP widget that more closely matches a form widget than a static server page (USP) widget. For example, there is a DatePicker widget that is similar to the MonthCalendar widget.

Table 1. Action on missing widget type and missing widget propertiesAction | Description  
---|---  
Copy Form/Report widget type and properties  | Choose this option if your current applications are client/server and you plan to develop rich web applications using DSPs.  
Copy Static Server Pages widget type and properties | Choose this option if your current applications are web applications the use static server pages (USPs) and you plan to develop rich internet  
Copy Dynamic Server Page widget type and properties from defaults |  In the Uniface defaults, the default Widget Type for DSPs is the EditBox. Choose this option, only if you have loaded the Uniface 9.4 defaults. You can, of course, customize the defaults.   

**Related Information**  

[Widgets for Dynamic Server Pages](dspWidgets.md "The Dynamic Server Page \(DSP\) features a rich set of widgets for presenting data in the browser.")

Uniface Defaults for New Model Objects