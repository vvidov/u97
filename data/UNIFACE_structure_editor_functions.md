[📋 Table of Contents](../toc.md)

---

# Structure Editor Function Mappings

A keyboard translation table maps physical keyboard codes to logical Uniface structure editor functions. The keyboard codes can be found by looking in the documentation for your keyboard. 

Each structure editor function has a mnemonic and a corresponding numeric value 1, which are used for defining keyboard translation tables and for the macro Proc statement. You can use either the mnemonic or the internal value, although mnemonics are much easier to read and remember than the codes they represent. 

For example, to map the keystrokes Escape S to the Uniface structure editor function ^STORE, you can use either of the following lines, enter the following line in the keyboard translation table (for a VT100-compatible keyboard): 

    ^ESC^sS ^STORE
    ^ESC^sS ^127^011

**Related Information**  

[Structure Editor Functions](structureEditorFunctions.md "A structure editor function is a request for the structure editor to perform the indicated action. It is processed by the structure editor when its associated event reaches the front of the event input queue.")

____________________

1| The numeric value is the internal Uniface representation of the function, not the code from the keyboard.  
---|---