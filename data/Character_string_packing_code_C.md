[📋 Table of Contents](../toc.md)

---

# Numeric Strings (C20)

C20 is the default packing code and storage format for the Numeric data type.

When this is specified, Uniface allows the following properties in numeric fields: 

  * All arithmetic functions 

  * Fractions (scaling) 

  * Storage of the decimal point 

  * Positive and negative values 

## Scaling

The syntax for scaling with the C packing code is: 

Cm{.n} 

where m is the total length of the field to be stored in bytes and n is the (optional) number of digits after the decimal. If n is present, a period (.) must separate n from m. 

Uniface maps the C packing code for numeric data to the most suitable numeric storage format in the underlying DBMS. 

![Caution icon](../images/caution_icon.jpg)Caution:

Depending on your DBMS and how the connector maps these packing codes, it may not be possible to use the selectdb with aggregate functions on character-packed numeric fields.