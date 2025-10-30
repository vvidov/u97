[📋 Table of Contents](../toc.md)

---

# nulldefault

Specifies how to handle null values when storing data.

USYS$LDP_PARAMS nulldefault{ : N1 | N}

## Arguments

  * N1 write empty attributes; this is the default

  * N do not write empty attributes on insert; remove empty attributes on update. 

![Note icon](../images/note_icon.gif)Note: However, empty values are written when storing multiple values listed with the GOLD & separator.