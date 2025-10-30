[📋 Table of Contents](../toc.md)

---

# A

Enable alignment mode to define entities up to 2000 bytes. 

USYS$INS_PARAMS A

## Description

Setting this connector option causes the INS connector to align fields within strict boundaries in a local buffer, so that the Uniface I/O buffer remains unaligned. It is possible to create entities that use up to the maximum number of 2000 bytes.

![Note icon](../images/note_icon.gif)Note: Prior to INS U3.0, Uniface would occasionally issue an error message when creating large tables that were smaller than the 2000 bytes maximum. This was caused by Uniface aligning the fields (as required by Ingres) in the Uniface I/O buffer, which led to slack bytes being considered as actual bytes used.