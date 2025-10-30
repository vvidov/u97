[📋 Table of Contents](../toc.md)

---

# Programmed Links

If you want to define links with multiple fields or even multiple occurrences, you must use a programmed link. This is because it is not possible to select more than one field in Uniface for copying to the Microsoft Windows clipboard.

The exact syntax for defining a programmed link is different for every client application. Some applications use a formula in a field or a cell, others use macros. An example of a programmed link in Microsoft Excel is:

    {=IDF|FORM!"FIELD1,FIELD2.ENTITY[5:10]"}

The same example in Microsoft Word would be:

    {DDEAUTO IDF FORM FIELD1,FIELD2.ENTITY[5:10]\*MERGEFORMAT}

All DDE applications have the service, topic, and item names requirement in common. For this reason, you should refer to your application documentation for information on how to establish a programmed link.

**Related Information**  

[DDE Links](DDE_BASICS.md "Applications that communiicate via DDE do so using links that can be defined by copying and pasting them to the destination application or programming them using the DDE syntax rules.")

[DDE Syntax Rules](DDE_ADDRESS_SPECIFICATION.md)

Uniface as a DDE Server