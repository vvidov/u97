[📋 Table of Contents](../toc.md)

---

# Auto Jump

Specify whether the cursor automatically jumps to the next field in the prompt sequence when the field is full. 

This definition only applies to edit box and Unifield widgets.

If selected, the cursor moves automatically to the next field in the prompting sequence. If cleared, the cursor is left in the field (Default). 

If incorrect data is entered, the structure editor overrides the Auto Jump definition. The cursor remains in the field until the data is correct. 

Auto jump is affected by the maximum field length, which is counted in characters, not bytes. For example, when you enter 10 characters in a C10 field, the cursor jumps to the next field but not 10 bytes.