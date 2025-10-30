[📋 Table of Contents](../toc.md)

---

# RadioButton

USP widget that displays a set of mutually exclusive choices, each of which is a radio button. 

Characteristic |  Description  
---|---  
Name:|  RadioButton  
XHTML placeholder:|  <x-subst type="radio"> For more information, see <x-subst type="WidgetType">.  
  
## USP Widget Properties

Table 1. USP Widget Properties Property |  Description  
---|---  
Value/Representation |  Specify the values and their representations of the items in the widget ![Note icon](../images/note_icon.gif)Note:  The format of the values in the ValRep must be same as the display format of the field.  
[Exclude](LD_FLDS_EXCLUDE.md "Exclude the field or entity if it does not need to be sent to the browser.") |  Do not load the field in the server page if it does not need to be sent to the browser.   
  
## Description

When the field definition is copied to the layout, the XHTML source code similar to the following:

    <x-subst name="RADIO.MY_ENTITY.MY_MODEL" type="radio">
      <input name="RADIO.MY_ENTITY.MY_MODEL" type="radio"> Radio Button
    </x-subst>

The generated XHTML that is substituted for this definition at runtime consists of a group of elements, one for each ValRep item. For example, the field COLOR.ENTITYA.MODELA has the ValRep list B=Blue;R=Red" would result in the following XHTML code:

     <input type="radio" name="COLOR.ENTITYA.MODELA" value="B" />Blue<br />
    <input type="radio" name="COLOR.ENTITYA.MODELA" value="R" />Red 

## Customizing Radio Buttons

You can edit the <x-subst> definition by adding other attributes to control the appearance of the resulting radio buttons. For example, use the offset attribute to specify the number of spaces from the beginning of the line where a radio group appears. 

You can also configure Uniface to generate separate label elements for each radio button. This makes it possible to select a value by clicking the associated label, instead of the button itself. To do so, both the x-id and x-for attribute placeholders must be set to 1 (true). The resulting XHTML code would be:

     <input type="radio" id="E1.COLOR.ENTITYA.MODELA.1" 
           name="COLOR.ENTITYA.MODELA.1" value="B" />
    <label for="E1.COLOR.ENTITYA.MODELA.1">Blue</label><br/>
    
    <input type="radio" id="E2.COLOR.ENTITYA.MODELA.1" 
           name="COLOR.ENTITYA.MODELA.1" value="R" />
    <label for="E2.COLOR.ENTITYA.MODELA.1">Red</label>

For more information, see <x-subst type="WidgetType"> and [Customizing the XHTML Generated for USPs](CustomizingXHTMLGeneratedForUSPs.md "The webgen command generates the XHTML document that is displayed in the browser in response to request for a static server page. You can influence the XHTML that it generates by manually editing the server page layout, and by editing settings in the application assignment file.").