[📋 Table of Contents](../toc.md)

---

# Structure Editor Functions that Change the Active Path

Structure editor functions such as ^FIRST, ^LAST, ^NEXT, or ^PREV can change the active path, as can ^STORE and ^ACCEPT.

Structure editor functions that change the active path include:

  * ^FIRST, ^LAST, ^NEXT, or ^PREV used in combination with ^FIELD. For each pair, this includes both the function pair (for example, ^NEXT^FIELD) and combined function (for example, ^NEXT_FIELD). These functions act on the field node (that is, the field that is being left). 

  * ^FIRST, ^LAST, ^NEXT, or ^PREV used in combination with ^OCCURRENCE or ^OCC_WINDOW. For each pair, this includes both the function pair (for example, ^NEXT^OCCURRENCE) and combined function (for example, ^NEXT_OCC). These functions act on the last field node (that is, the field that is being left) and the last entity node (that is, the occurrence that is being left). 

  * ^CURSOR_DOWN, ^CURSOR_UP, ^CURSOR_FAST_UP, and ^CURSOR_FAST_DOWN, in character mode. These functions act on the last field node (that is, the field that is being left) and the last entity node (that is, the occurrence that is being left), if appropriate. 

  * ^STORE and ^ACCEPT. These functions act on all the nodes on the active path (that is, the last field and all entity occurrences). 

**Related Information**  

[Active Path](Active_path.md "The active path is the path to the data on which all your processing takes place, and where all the rules of that processing are applied. When the active path changes, the appropriate validation triggers are activated.")