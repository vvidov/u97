[📋 Table of Contents](../toc.md)

---

# TRX Character Packing Codes (U, VU, and SU)

The U, VU, and SU packing codes should be specified for any data that is to be stored in the Uniface transfer format (TRX). TRX is not used in Uniface 9, so these packing codes are only available to ensure compatibility with older applications.

Be sure to specify a length or use an asterisk (*). Uniface supplies an impractical default length if you do not specify one. 

**Related Information**  

Variable-Length Packing Codes

[Segmented Fields: String Packing Codes (SC and SU)](Segmented_string_packing_codes_SC_and_SU.md "Segmented fields provide an alternative storage method for large amounts of data that would be impractical to store in a normal database column. Large data objects can include audio- and video clips, or objects that functionally belong to other applications but are under the control of Uniface. Such objects are referred to as Binary Large Objects \(BLOBs\).")