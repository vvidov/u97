[📋 Table of Contents](../toc.md)

---

# [webwidgets]

The [webwidgets] section is used to map logical and physical web widgets for DSPs.

Entries in this section have the following format:

LogicalWidgetName=PhysicalWidgetName{(WidgetProperty1=Value1; WidgetProperty2=Value2;...)} 

## Description

The property values defined in this section overwrite the hard coded defaults of the physical widget. They are used as defaults for the widget on DSP components. 

    [webwidgets]
    ; Logical to physical widget mapping
    ...
    StaticText=plain(theme=tundra;rawhtml=false;clientsyntaxcheck=false)[syntax=ned,npr]
    RawHtml=plain(theme=tundra;rawhtml=true;clientsyntaxcheck=false)[syntax=ned,npr]
    FlatButton=plain(theme=tundra;rawhtml=false;clientsyntaxcheck=false)[syntax=ned]
    AttributesOnly=genericHTML(theme=tundra)
    DspContainer=dspcontainer

**Related Information**  

[Widgets for Dynamic Server Pages](dspWidgets.md "The Dynamic Server Page \(DSP\) features a rich set of widgets for presenting data in the browser.")