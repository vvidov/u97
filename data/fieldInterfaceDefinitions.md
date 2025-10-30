[📋 Table of Contents](../toc.md)

---

# Field Interface Definitions

In field interface definitions, you can specify the data types, packing codes, variable-length techniques, and shorthand codes.

## Data Types, Default Packing Codes, and Layouts

The following table shows the default packing codes and layouts for each Uniface data type: 

Table 1. Data Types, Default Packing Codes and LayoutsUniface Data Type | Code | Default Packing Code | Default Layout, where applicable  
---|---|---|---  
![Note icon](../images/note_icon.gif)Note: The Raw data type allows the full Uniface character set. The default character set for all other data types is CP1252 (on Microsoft Windows). This default can be changed by specifying an allowed character set in the syntax model (see $DEF_CHARSET).  
Boolean |  B  |  B  |  T|F   
Date |  D  |  D  |  DIS(ddmmyyyy)   
Datetime |  E  |  E  |  DIS(dd-MMM-yyyy hhnnss)   
Float |  F  |  F  |   
Image ![Note icon](../images/note_icon.gif)Note: The Image data type can be used only for images and glyphs. |  I  |  R  |   
Linear Date  |  LD  |  D  |  DIS(ddmmyyyy)   
Linear Datetime |  LE  |  E  |  DIS(dd-MMM-yyyy hhnnss)   
Linear Time |  LT  |  T  |  DIS(hh:nn:ss)   
Numeric |  N  |  F  |   
Raw |  R  |  R  |   
String |  S  |  C40  |   
Time |  T  |  T  |  DIS(hh:nn:ss)   
XML stream | XM |  |   
  
## Packing Codes

Packing codes determine how the data should be presented to the DBMS driver or drivers for packing and storing in the DBMS, and how the data should be interfaced with 3GL routines. Packing codes are specified in the Define Field Interface form or the Define Field form. 

Table 2. Boolean Packing Codes Uniface Packing Code |  Explanation  
---|---  
B  |  Optimum DBMS Boolean default   
B1  |  ASCII Boolean (0|1)  
B2  |  ASCII Boolean (F|T)  
B3  |  ASCII Boolean (N|Y)  
B4  |  Binary Boolean (0|1)   
B5  |  Binary Boolean (0|-1)   
  
Table 3. Numeric Packing Codes Uniface Packing Code |  Explanation |  Uniface Data Types  | Scaling Allowed  
---|---|---|---  
Numeric  |  Float   
C (C20), C1-C32  |  Number, stored sign left, right-aligned, decimal point included, to a maximum of 9 decimal places  |  Y  |  Y  |    
F |  F is mapped to a default of C20  |  Y  |  Y  |  Y   
F4 |  Single precision F-float  |  Y  |  Y  |  Y   
F8 |  Double-precision D-float  |  Y  |  Y  |  Y   
G8  |  VMS private G-format  |  Y  |  Y  |    
H4  |  IEEE 4-byte float  |  Y  |  Y  |    
H8  |  IEEE 8-byte float  |  Y  |  Y  |    
I(12) |  Integer  |  Y  |  |  Y   
I1 |  1-byte integer  |  Y  |  |  Y   
I2 |  2-byte integer  |  Y  |  |  Y   
I3 |  3-byte integer  |  Y  |  |  Y   
I4 |  4-byte integer  |  Y  |  |  Y   
I8 |  8-byte integer  |  Y  |  |  Y   
I16 |  16-byte integer  |  Y  |  |  Y   
M1  |  Money: 8-byte integer  |  Y  |  |    
M2  |  Money: double-precision floating point storage  |  Y  |  |    
M3  |  Reserved for future use |  Y  |  |    
M4  |  Sybase internal money data type  |  Y  |  |    
M5  |  Reserved for future use |  Y  |  |    
M6  |  Sybase small money format  |  Y  |  |    
M7  |  Reserved for future use |  Y  |  |    
M8  |  Reserved for future use |  Y  |  |    
N (N20), N1-N32  |  Number, stored without decimal point  |  Y  |  |    
O (O20), O1-O32  |  Zoned numeric encoding of OpenVMS VAX trailing numeric  |  Y  |  |    
P (P4), P1-P8 |  Packed decimal, +/- at beginning of field  |  Y  |  |  Y   
Q (Q4), Q1-Q8 |  Packed decimal, +/- at end of field  |  Y  |  |  Y   
Y1-Y32  |  User-defined packing code  |  Y  |  |    
  
Table 4. Date and Time Packing Codes Uniface Packing Code |  Explanation | Uniface Data Type  
---|---|---  
D  LD  |  E  LE  |  T  LT   
D  |  Optimum DBMS Date default  |  Y  |  |    
D1  |  ASCII Date dd-mmm-yyyy |  Y  |  |    
D2  |  ASCII Date yyyymmdd |  Y  |  |    
D3  |  ASCII Date ddmmyyyy |  Y  |  |    
D4  |  ASCII Date yymmdd |  Y  |  |    
D5  |  ASCII Date ddmmyy |  Y  |  |    
D6  |  Binary Date yymd |  Y  |  |    
D7  |  Binary Date dmyy |  Y  |  |    
D8  |  Binary Date ymd |  Y  |  |    
D9  |  Binary Date dmy |  Y  |  |    
D10  |  Binary Date yymmdd |  Y  |  |    
D11  |  Binary Date ddmmyy |  Y  |  |    
D12  |  ASCII Date mm/dd/yyyy |  Y  |  |    
D13  |  ASCII Date yyyy-mm-dd |  Y  |  |    
E  |  Optimum DBMS combined Datetime default  |  Y  |  Y  |  Y   
E1  |  Sybase linear 4-byte Date and 4-byte Time  |  Y  |  Y  |  Y   
E2  |  RMS linear Datetime  |  Y  |  Y  |  Y   
E3  |  ASCII Date ddmmyyyy hh:nn:ss |  Y  |  Y  |  Y   
E4  |  ASCII Date ddmmyyyy hhnnss |  Y  |  Y  |  Y   
E5  |  Ingres Date dd-mmm-yyyy hh:nn:ss |  Y  |  Y  |  Y   
E6  |  ORACLE internal Datetime format  |  Y  |  Y  |  Y   
E7  |  Sybase ASCII Date mm/dd/yyyy hh:nn:ss.tt |  Y  |  Y  |  Y   
E8  |  ASCII Datetime yyyymmdd hhnnss (likeD2+T2)  |  Y  |  Y  |  Y   
E9  |  Sybase binary Small Datetime  |  Y  |  Y  |  Y   
E10  |  ASCII Datetime yyyy-mm-dd hh:nn:ss |  Y  |  Y  |  Y   
E11  |  Rdb and Oracle date yyyy-mm-dd:hh:nn:ss |  Y  |  Y  |  Y   
E12  | Rdb date, Oracle timestamp yyyy-mm-dd:hh:nn:ss.t |  Y  |  Y  |  Y   
E13  |  Rdb date, Oracle timestamp yyyy-mm-dd:hh:nn:ss.tt  |  Y  |  Y  |  Y   
E15 | EDB Date dd-mm-yyyy hh:nn:ss | Y | Y | Y  
T  |  Optimum DBMS Time default  |  |  |  Y   
T1  |  ASCII Time hh:nn:ss |  |  |  Y   
T2  |  ASCII Time hhnnss |  |  |  Y   
T3  |  ASCII ddmmyyyy:hhmmss (mapped to E4)  |  |  |  Y   
T4  |  Time hh:nn:ss |  |  |  Y   
T5  |  Time hh:nn:ss.t |  |  |  Y   
T6  |  Time hh:nn:ss.tt |  |  |  Y   
Z1-Z8  |  User-defined packing code. (Not for Linear Date, Linear Datetime, or Linear Time.)  |  Y  |  Y  |  Y   
  
Table 5. String, Raw, and Variable Packing Codes. 

When a packing code is used without a length or *, Uniface assumes the default length, which is shown in parentheses following the packing code. 

 |  |  Uniface Data Types   
---|---|---  
Uniface Packing Code |  Explanation |  S  |  R  |  I   
C (C40), C1-C*  | Character string |  Y  |  Y  |  Y   
R (R40), R1-R*  |  Binary (raw)  |  Y  |  Y  |  Y   
S (S40), S1-S*  |  Character string  |  Y  |  Y  |  Y   
SC (SC40),SC1 SC*  |  Segmented character string  |  Y  |  Y  |  Y   
SR (SR40), SR1-SR*  |  Segmented binary (raw)  |  Y  |  Y  |  Y   
SU (SU40), SU1-SU*  |  Segmented TRX character string  |  Y  |  Y  |  Y   
U (U40), U1-U*  |  TRX character string  |  Y  |  Y  |  Y   
VC (VC40), VC1-VC*  |  Variable-length character string  |  Y  |  Y  |  Y   
VR (VR40), VR1-VR*  |  Variable-length binary (raw)  |  Y  |  Y  |  Y   
W | Unicode characters |  Y  |  |   
  
## Shorthand Codes for Interface Definitions

  * Enter shorthand codes in the Interface field on the Define Field form. 

  * Click the More button to define a shorthand definition. 

The syntax for shorthand codes is as follows: 

PLs{.n}{(Lt)}VTy\FI\1SI\SS

Where V is a constant that indicates where the variable part of the definition begins. The other variables are explained in the following table: 

Table 6. Syntax for Field Interface Definitions Code  |  Meaning   
---|---  
P |  Packing code type. For example, C, VC.   
Ls |  Length of each subfield in the field. If subfields are not defined, Ls is the total field length (no subfields = 1).   
.n |  Optional decimal point and scaling.   
Lt |  Total length of field if subfields are defined.   
Ty |  Variable-length identifier type.   
FI |  Field identifier.   
1SI |  First subfield identifier.   
SS |  Subfield separator.