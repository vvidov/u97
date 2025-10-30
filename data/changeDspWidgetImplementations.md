[📋 Table of Contents](../toc.md)

---

# Change Widget Mappings for Dynamic Server Pages

Prior to Uniface 9.7.01, many widgets for dynamic server pages were mapped to Dojo JavaScript widgets. By default, these DSP logical widgets are now mapped to HTML5 controls. However, Uniface continues to deliver the JavaScript widgets, and you may wish to continue using them. 

To change the mappings, edit the [webwidgets] section of usys.ini:

  1. Comment out the mapping to HTML widgets by inserting a semi-colon at the beginning of each line:
         
         [webwidgets]
         ; Logical to physical widget mapping for DSPs
         ; HTML widgets
         ; EditBox=htmlinput(html:type=text;detail=dblclick)
         ; TextArea=htmltextarea(detail=dblclick)
         ; CommandButton=htmlinput(html:type=button;clientsyntaxcheck=false)[syntax=ned]
         ; CommandButton_updatable=htmlinput(html:type=button;clientsyntaxcheck=false)
         ; CheckBox=htmlinput(html:type=checkbox)
         ; DropDownList=htmlselect(html:size=1)
         ; ListBox=htmlselect(html:size=3)
         ; DatePicker=htmlinput(html:type=date)
         ; RadioGroup=htmlradiogroup(style:display=inline-block)
         ; Password=htmlinput(html:type=password)

  2. Uncomment the Dojo widget mappings:
         
         ; DOJO widgets
         EditBox=dojoeditbox(theme=tundra;css=$LIBURL/dijit/themes/tundra/tundra.css)
         Password=dojopassword(theme=tundra;css=$LIBURL/dijit/themes/tundra/tundra.css)
         TextArea=dojotextarea(theme=tundra;css=$LIBURL/dijit/themes/tundra/tundra.css)
         CommandButton=dojocommandbutton(theme=tundra;css=$LIBURL/dijit/themes/tundra/tundra.css;clientsyntaxcheck=false)[syntax=ned]
         CommandButton_updatable=dojocommandbutton(theme=tundra;css=$LIBURL/dijit/themes/tundra/tundra.css;clientsyntaxcheck=false)
         CheckBox=dojocheckbox(theme=tundra;css=$LIBURL/dijit/themes/tundra/tundra.css)
         DropDownList=dojodropdownlist(theme=tundra;css=$LIBURL/dijit/themes/tundra/tundra.css)
         ListBox=dojolistbox(theme=tundra;css=$LIBURL/dijit/themes/tundra/tundra.css)
         DatePicker=dojodatepicker(theme=tundra;css=$LIBURL/dijit/themes/tundra/tundra.css)
         RadioGroup=dojoradiogroup(theme=tundra;css=$LIBURL/dijit/themes/tundra/tundra.css)

  3. Restart the Uniface Router.

**Related Information**  

Widgets for Dynamic Server Pages