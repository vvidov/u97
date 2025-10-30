[📋 Table of Contents](../toc.md)

---

# ucnvint

Convert from external to meta character set. 

long ucnvint(uctrl,src,dst,max)

struct uctrl *uctrl;

unsigned char *src;

unsigned char *dst;

int max;

## Parameters

  * uctrlUniface I/O control block. 

  * srcpointer to the source buffer to convert. 

  * dstpointer to the destination buffer. 

  * maxmaximum number of bytes to write to the destination. 

## Return Values

The number of bytes written to the destination or when the destination was not large enough, the return value will be negative. The value still indicates the number of bytes written to the destination. 

## Description

Convert from external to meta character set. The destination buffer will be null-terminated. 

When the destination byte limit (maximum) equals zero, the destination is assumed large enough to always contain all converted source data. 

Partial conversion will always result in valid output, the end of the destination will always contain a complete meta character and not only an attribute byte. 

For more information, see [Double-Byte Character Strings](Double_byte_character_strings.md "Multibyte character sets are available for use with Uniface. Only connectors for databases that support double-byte data need to be changed.").