[📋 Table of Contents](../toc.md)

---

# Importing a Type Library

To simplify communication with external objects, you can import type library information using the command line switch /sti with /mwr=com.

You can import a type library either by entering the PathToTypeLibrary, or by using the /pid subswitch with the logical name (ProgId) that maps to the type library. For example, enter a command according to the following syntax in the command line:

/sti {/verbose} /mwr=com PathToTypeLibrary

or

/sti {/verbose} /mwr=com /pid ProgId{:Prefix}

where:

  * /verboseproduces a detailed description of the imported data. By default, a brief description is shown. Optional.

  * PathToTypeLibrarypath to a type library.

  * /pidindicates that ProgId is a logical name that maps to a type library, for example word.document

  * :Prefixcauses the prefix name to precede the signature names for each type definition found in the type library.

**Related Information**  

/sti