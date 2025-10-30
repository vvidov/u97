[📋 Table of Contents](../toc.md)

---

# Integer Packing Code (I)

The I packing codes are used to store binary integers. Storage size in bytes is indicated by the number attributed to the packing code; for example, I4 is a 4-byte binary integer field. 

By definition, integers are whole numbers. Therefore, no scaling is allowed in a conventional DBMS storage format. However, scaling can be specified in Uniface with an I packing code. 

## Range of Values

The values shown here differ between DBMSs because some DBMSs have two values for zero (+0 and -0) while others only have one (0). Refer to your DBMS documentation for more information. 

Table 1. Range of Values for I Packing Codes Packing codes (no scaling)  |  Range of possible values  (DBMS-dependent)  
---|---  
I1  |  -2 7 through (2 7 )-1   
I2  |  -2 15  through (2 15 )-1   
I3  |  -2 23  through (2 23 )-1   
I4  |  -2 31  through (2 31  )-1   
I8 |  -2 63  through (2 63 )-1   
I16  |  -2 127  through (2 127 )-1   
  
## Scaling

The syntax for scaling with the I packing code is: 

Im{.n} 

where m is the total length of the field to be stored in bytes and n is the (optional) number of digits after the decimal. If n is present, a period (.) must separate n from m. 

Table 2. Examples of Scaling with I Packing Codes Examples (with scaling)  |  Range of possible values (DBMS-dependent)  
---|---  
I2.2  |  -327.68 through 327.67   
I4.5  |  -21,474.83648 through 21,474.83647   
  
![Note icon](../images/note_icon.gif)Note:  Defining scaling for integer fields is a contradiction in terms, because integers are, by definition, whole numbers. If the underlying DBMS can handle scaled integers, they are stored in this way. However, only Uniface is likely to understand that scaling has been specified, and carry out the necessary conversion. 

Scaled integers packed with an I packing code are not likely to be understood by any other software as scaled unless that software is explicitly programmed to treat the stored integer as scaled. It might be useful in some circumstances, however, to set the default field layout definition. 

## Packing Code I8

I8 is a packing code for 8-byte integers, which are supported by Rdb and SQLite. Uniface passes this packing code to the database unchanged; this is stored as the conventional quadword.

You can specify I8 for other DBMSs, but the Uniface DBMS drivers adjust it to a suitable alternative. Conventional quadwords are whole numbers between :263 and (263 ) : 1. All arithmetic functions are possible.

**Related Information**  

Packing Codes for Numeric Data