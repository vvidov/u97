[📋 Table of Contents](../toc.md)

---

# $FILELOAD_SINGLE_LINE

Strip end-of-line character from empty input file when fileload or lfileload is used.

$FILELOAD_SINGLE_LINE {=} TRUE | FALSE

## Description

When $FILELOAD_SINGLE_LINE is set to TRUE, fileload or lfileload will strip the end-of-line character from an otherwise empty input file, so the resulting data is truly empty.

**Related Information**  

fileload

lfileload