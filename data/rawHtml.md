[📋 Table of Contents](../toc.md)

---

# Raw HTML

Determines whether HTML code in the field is interpreted and formatted or is displayed as plain text.

Attribute |  Value  
---|---  
Physical Property Name| rawhtml  
Property Type| boolean  
Dynamic?| Yes  
Default value| Depends on widget  
  
## Description

If true, HTML is interpreted and formatted. If false, HTML is shown as text.

Field Contents |  Raw HTML = True |  Raw HTML = False  
---|---|---  
<em>Italic text</em> and <strong>bold text<strong> |  _Italic text_ and bold text |  <em>Italic text</em> and <strong>bold text<strong>  
  
## Applies To

  * [FlatButton](dsp_FlatButton.md "The FlatButton DSP widget represents a field as hyperlink.")

  * [RawHTML](dsp_rawhtml.md "The RawHTML DSP widget displays HTML-encoded data in read-only fields as formatted text.")

  * [StaticText](dsp_statictext.md "The StaticText DSP widget represents a field as non-editable text.")