[📋 Table of Contents](../toc.md)

---

# Header, Trailer, and Break Frame Level Processing 

Form and report components can contain header, trailer, and break frames that are used to show temporary variable information, such as the current date, page number, running totals and so on. By programming the Frame Gets Focus trigger of these frames, you can influence the printing behavior and the contents of these frames.

Such frames get focus as the print line that they appear on is entered in the print file. 

Header, trailer, and break frames contain non-modeled (dummy) fields that are used to show temporary variable information, such as the current date, page number, running totals, or temporary calculations. They should not contain database fields.

**Related Information**  

[Frame Gets Focus](FrameGetsFocus.md "Location for handling the event of the frame getting focus \(this is usually when the frame is about to be printed\).")