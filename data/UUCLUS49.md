[📋 Table of Contents](../toc.md)

---

# Clustering Preferences

Specify how Repository definitions are grouped in target files when saved in a source code control system, as well as the naming conventions for those files. 

The preferences specified here are used in the Source Code Control form and may also be used in the Export Repository Objects form as an option. 

## Guidelines

  * If your SCCS and operating system support file names that are case-sensitive, be aware that Uniface objects are all upper case. The prefix and suffix fields are used as entered.

  * Uniface does not check for valid characters in the Pre and Post fields, so you must ensure that you do not use characters - that may have special meaning for the SCCS or operating system.

  * Avoid renaming Uniface export/import files or renaming objects in the SCCS. The SCCI uses the names as specified in the Clustering Preferences form to identify the objects for all SCCS actions.

## Preferences

Clustering by

Specify how development objects are grouped in export files. Depending on the object, the options can be:

  * single objecteach object of that type is exported to a single file

  * all in oneall objects of that type are exported to a single file

  * libraryall global objects of that type belonging to the same library are exported to a single file

  * languageall objects of that type with the same language are exported to a single file

  * library + languageall objects of that type belonging to the same language and library are exported to a single file

File Name

Specifies the naming conventions for exported files, consisting of:

  * Preprefix, including optional directory. 

Maximum of 30 characters. The characters must be valid for the SCCS and the operating system.

The prefix can specify a directory if you want to organize files in directories. All specified directories will be subdirectories of the Default project path (work area) and they must exist before you export.

For example, you could specify the following prefix to put export all component definitions to the components\ directory, using cmp_ as the prefix for each file name: `components\cmp_`

Do not begin the prefix field with a backslash (\)

  * Bodymain part of the file name, which is determined by the Clustering by option

  * Postsuffix for the file name, including the including the file extension.

Maximum of 15 characters. The characters must be valid for the SCCS and the operating system.

It is recommended that you specify some value in each field, or accept the default values. Do not end the suffix with a backslash. \.

Include signature

For components, specifies whether the component signature is included in the export file.

Include all objects

For libraries, specifies whether all objects in the specified library are exported to a single file.

Include component

For signatures, specifies whether the (Uniface) component is included in the export file

## How to

[Configuring Uniface to Use the Source Code System](IntegratingAnSCCSwithUniface.md "When integrating a source code control system \(SCCS\) with Uniface, you need to configure Uniface to find the SCCS and its work area. You also need to define the how development object definitions are grouped in export files and the naming conventions for those files.")