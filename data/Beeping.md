[📋 Table of Contents](../toc.md)

---

# Sound Mnemonic

Used to emit a sound, typically a beep.

## Arguments

Mnemonic  |  Explanation   
---|---  
buzz |  Emit a beep.   
  
## Description

If a single command can tell the device to beep several times, include %p in the output sequence. Otherwise, Uniface activates the command p times. Most devices use ASCII character 007 to beep. 

The following example shows the definition for the standard VT display: 

    ^007 ^BUZZ

Instead of using the character code (^007), you can use the ^BEL mnemonic. For example: 

    ^bel ^BUZZ

**Related Information**  

Mnemonics for Nonprintable ASCII