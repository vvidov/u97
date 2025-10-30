[📋 Table of Contents](../toc.md)

---

# Field Syntax Type

Indicates data should be entered in the fieldas shorthand codes or using a template 

Attribute | Value  
---|---  
Physical Property Name| U_SYNTYPE  
Property Type| choice  
Value | Representation | Description  
---|---|---  
S| Shorthand| Field syntax is defined using shorthand codes in the the Field Syntax Shorthand property. For more information, see Field Syntax Shorthand.  
T| Template|  Field syntax is defined in the template specified in the Field Syntax Template property. For more information, see [Field Syntax Template](TPLSYN_FieldSyntaxTemplate.md "Field syntax template to use for the field").  
  
## Description

Field syntax definitions specify the checks and formatting that Uniface performs on data entered in the field at run time. You can define field syntax directly for each field using shorthand codes or define it in a template and then reference the template from the field definition. 

You can define the field syntax in a field syntax template or directly 

**Related Information**  

[Field Syntax](Field_syntax.md "Field syntax defines the input format for data, including the entry format \(for example, 1-Dec-05 or 20051201\), the allowed characters, and whether fields are mandatory or read-only.")