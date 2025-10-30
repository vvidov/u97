[📋 Table of Contents](../toc.md)

---

# /noc

Compile and save components to disk without compressing them.

/noc

## Use With

/all, /frm, /srv, or /rpt

## Description

The /noc switch compiles and saves components to disk without compressing them. It can also be used as a subswitch with other compilation command line switches.

![Note icon](../images/note_icon.gif)Note: The switch does not work if the Development Environment has been deployed using the standardised approach, or if it has been configured to compile components in preparation for standardized deployment (using the [$RESOURCES_OUTPUT](RESOURCE_OUTPUT.md "Specifies the location to which Uniface compiles objects during development, and from which objects are read by the Development Environment in test mode and by the Debugger.") assignment setting).

When used alone, the /noc switch starts the Uniface Development Environment application with compressed components disabled. A non-compressed component is then created each time a component is compiled during the Development Environment application session. 

The /noc switch can also be used in combination with /all to create non-compressed components when compiling all components, or with /frm, /srv, and /rpt when compiling those component types. 

By default, components are compressed between 25% and 30% of their original size when stored to disk, which can save a great deal of disk space for large applications. The extra time required to decompress a component when it is first loaded at runtime is negligible. Once a component has been decompressed and loaded, it remains in memory until you leave the application. 

**Related Information**  

[Compiling Objects](Compile_a_component.md "When you compile objects \(or analyze models\), Uniface checks the definition, syntax, and integrity of the object, generates descriptors, and stores the compiled object, either on the file system or in the Repository.")

Compilation Process

Standardized Deployment