[📋 Table of Contents](../toc.md)

---

# Severity

Severity level of the message.

Attribute | Value  
---|---  
Physical Property Name| UAUDIO  
Property Type| choice  
Value | Representation  
---|---  
0| None  
1| Informational  
2| Warning  
3| Error  
4| Serious error  
  
## Description

Depending on the platform, the Severity property determines they type of audio signal, or beep, produced when the message is displayed. The default value is None.

This value can be overridden by the askmess/nobeep Proc statement. 

**Related Information**  

[Messages and Help Texts](messages_and_help_texts.md "Messages and help texts are language-specific objects that define text to be displayed to the user. They can be anything from a small message or label to a large block of text.")

[askmess](askmess.md "Display a message and wait for the user's response.")