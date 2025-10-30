[📋 Table of Contents](../toc.md)

---

# System Lists

A Uniface system list is a predefined list of objects or codes available for use in the Uniface Development Environment. System lists are stored as messages in the USYS library.

When you add a new occurrence to a system list, it is stored in UOBJ by default and you must rebuild uobj.dol to include the new occurrence. Alternatively you can save it on the file system and add it to a UAR file using the Resource Manager or a zip utility.

A system list is displayed as a drop-down list on a form or as a list of forms which you can run

**Related Information**  

[DOL Files](Dynamic_Object_Libraries.md "A Dynamic Object Library \(DOL\) contains compiled global objects needed by Uniface at run time. DOL files are used only for classic deployment, and can be generated using the /dol command switch.")

[Global Objects Storage](GLOBAL_OBJECTS_AND_UOBJ.md "All Uniface object definitions, including those for global objects, are stored in the Repository. When compiled, they are stored as resource files in the location specified by the $RESOURCES_OUTPUT assignment setting. This location is then also used for testing and debugging components.")

[Resource Manager](ResourceManager.md "The Uniface Resource Manager \(URM\) is a command-line utility for manipulating Uniface application resources. It features zip file manipulation functions, conversion operations for updating UAR, DOL, URR, and DIS files, and support for the standardized archive directory structure and file redirection mechanisms.")