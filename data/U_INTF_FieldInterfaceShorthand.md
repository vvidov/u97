[📋 Table of Contents](../toc.md)

---

# Field Interface Shorthand

FIeld interface definition consisting of shorthand codes

Attribute | Value  
---|---  
Physical Property Name| U_INTF  
Property Type| single-line string  
  
## Description

Shorthand codes summarize the field interface definitions, including data type, packing code, field length, and variable length behavior. 

You can enter the shorthand code directly, or assemble it by clicking the ...  button and selecting the desired values. 

The syntax for shorthand codes is as follows: 

PLs{.n}{(Lt)}VTy\FI\1SI\SS

where V is a constant which indicates where the variable part of the definition begins. 

Table 1. Syntax for Field Interface Definitions Code  |  Meaning   
---|---  
P |  Packing code type. For example, C, VC.   
Ls |  Length of each subfield in the field. If subfields are not defined, Ls is the total field length (no subfields = 1).   
.n |  Optional decimal point and scaling.   
Lt |  Total length of field if subfields are defined.   
Ty |  Variable-length identifier type.   
FI |  Field identifier.   
1SI |  First subfield identifier.   
SS |  Subfield separator.   
  
**Related Information**  

[Packing Codes](UNIFACE_packing_codes.md "Packing codes are mappings between Uniface data types and DBMS data types \(storage formats\). When writing a field, Uniface passes the data and a valid packing code to the DBMS connector, which uses the packing code to determine the appropriate storage format for storing the data in the target DBMS. Packing codes also determine how data is interfaced with 3GL routines")