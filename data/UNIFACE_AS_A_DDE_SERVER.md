[📋 Table of Contents](../toc.md)

---

# Uniface as a DDE Server

When Uniface acts as a DDE server, the DDE link must be defined in the client application. 

When you next select the Paste Link command in a program that can act as a DDE client (for example, Microsoft Excel), a DDE link is established. After that, whenever the linked data changes in Uniface, it changes in Microsoft Excel. And whenever you load a Microsoft Excel worksheet with a link to Uniface, Microsoft Excel attempts to refresh the linked data.

Microsoft Excel can only obtain data from Uniface when it is running and the referenced component is current. If Uniface is not running, Microsoft Excel offers to start it. Unfortunately, Microsoft Excel cannot run the correct component automatically.

Only the "field.entity" item syntax is supported for poke transactions. Poke transactions cannot operate on fields that have focus.

Execute transactions result in activation of the Asynchronous Interrupt trigger. The command string is available in [$result](result.md "Return the result of certain Proc statements and tree widget events.").

**Subtopics**

  * [Programmed Links](PROGRAMMED_LINKS.md)  
If you want to define links with multiple fields or even multiple occurrences, you must use a programmed link. This is because it is not possible to select more than one field in Uniface for copying to the Microsoft Windows clipboard.

**Related Information**  

[DDE Syntax Rules](DDE_ADDRESS_SPECIFICATION.md)

[Programmed Links](PROGRAMMED_LINKS.md "If you want to define links with multiple fields or even multiple occurrences, you must use a programmed link. This is because it is not possible to select more than one field in Uniface for copying to the Microsoft Windows clipboard.")

[DDE Links](DDE_BASICS.md "Applications that communiicate via DDE do so using links that can be defined by copying and pasting them to the destination application or programming them using the DDE syntax rules.")