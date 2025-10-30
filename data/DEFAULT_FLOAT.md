[📋 Table of Contents](../toc.md)

---

# $DEFAULT_FLOAT

Set the default floating point storage format (OpenVMS only). 

$DEFAULT_FLOAT {=} 79 | 251

## Arguments

  * 79use floating point storage format G_floating. 

  * 251use floating point storage format D_floating. 

## Defaults

Assignment file: | client assignment files  
---|---  
Section: | [SETTINGS]  
Default value: | None  
  
## Description

$DEFAULT_FLOAT is only valid on OpenVMS platforms. It determines the floating point storage method used by Uniface for packing code F8. For some DBMS connectors (notably RMS), packing code F8 is mapped to the default floating point storage for the operating system. This can be either D_floating or G_floating, depending on the platform. (G_floating has more bits allocated to the exponent than D_floating; this means that G_floating values have a larger range, while D_floating values have a larger precision.) 

The $DEFAULT_FLOAT setting does not affect connectors (such as Rdb) that explicitly map packing code F8 to either D_floating or G_floating. 

$DEFAULT_FLOAT is especially useful if you need to process data that does not match the systems default for floating point storage, or if you need to access data in an OpenVMS cluster that contains both Alpha and VAX platforms. 

The following options allow you to choose the default floating point storage method that is required: 

  * On systems where the default is D_floating, setting Unifaces default floating point storage to G_floating means that low-order bits are lost from the larger fractional part offered by D_floating. 

  * On systems where the default is G_floating, setting Unifaces default floating point storage to D_floating means that low-order bits are lost from the larger exponent offered by G_floating. 

![Caution icon](../images/caution_icon.jpg)Caution:

If you change this setting in the assignment file, F8 data stored before the change becomes invalid.

![Note icon](../images/note_icon.gif)Note:  Using $DEFAULT_FLOAT to alter the floating point storage format can result in the loss of precision or range. If the format expected by Uniface does not match the systems default storage method, any value stored with packing code F8 cannot be bigger than the smaller of the exponent and fractional parts provided by both D_floating and G_floating 

## Example: $DEFAULT_FLOAT

The following assignment sets the default floating point storage format to D_floating: 

    $DEFAULT_FLOAT = 251