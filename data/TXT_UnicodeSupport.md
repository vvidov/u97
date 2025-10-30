[📋 Table of Contents](../toc.md)

---

# Support for Unicode in TXT Connector

The TXT U2.0 connector supports Unicode. It is possible to specify different types of Unicode encoding in the same application.

Uniface provides the following mechanisms for using Unicode for data handed by the TXT connector: 

  * Use the W (wide-character) packing code for all fields in the entity definition. 

  * For an existing application that currently uses ASCII text files, you can switch to a default Unicode encoding of the TXT connector by setting the uni connector option for the TXT connector. 

  * To override the default encoding for selected entities, you can add the /uni switch to the entity's path setting.

  * You can set Unicode as the default character set with $DEF_CHARSET. 

For more information, see uni and [$DEF_CHARSET](DEF_CHARSET.md "Specify the default character set used for storing data in String fields with C packing code.").

**Related Information**  

Unicode

[Unicode in Uniface Applications](Developing_a_Unicode_Application.md "Unicode characters can be used in fields, variables, parameters, and the user interface, but there are some restrictions.")