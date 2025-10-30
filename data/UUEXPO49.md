[📋 Table of Contents](../toc.md)

---

# Export Repository Objects

Copy Repository definitions for selected objects to an export file. 

The exported definitions can then be imported into a Repository on the same platform or on a different platform. 

For each field, enter a retrieve profile for the objects to include in the export. You can do any of the following:

  * Click Browse to browse for and select an object.

  * Specify a GOLD ; separated list of component names; for example, UGRID_FRM1;UGRID_FRM2

  * Enter a retrieve profile using GOLD * ; for example UGRID*

  * Click Select All to enter the wildcard GOLD * in every field, thereby exporting the entire Repository

## Repository Object Fields

  * Uniface Componentsspecify the components to export by name. The following Component Options can also be selected:

    * Include signaturesexport the signatures of the specified components

    * Include Component name Include Procsexport any Include Procs stored in a library that has the same name as the component.

    * Scoperestrict the components to a particular type, or include or exclude component templates on which the components are based 

  * Subsystems and Signaturesspecify the components to export by subsytem. A logical AND is performed between the signature profile and the subsystem profile. The following Component Options can also be selected:

    * Export Default Subsysteminclude all components that do not belong to a user-defined subsystem

    * Include Uniface Componentsif a profile is entered Signatures, also export the Uniface component implementations as well as the signatures.Only relevant signatures from relevant subsystems are exported. 

  * Application Modelsapplication models to export

  * Startup Shellsstartup shells to export

  * Librarieslibrary and library objects to export

  * Deployment Archivesdeployment archive definitions to export

## Export File Fields

  * File Nameenter or select a destination file for the export. By default, the file extension is .xml.

  * Appendif the export file already exists, specify whether the objects should be appended to the existing file. If this check box is cleared, the the existing file is overwritten. 

  * Exclude Uniface Defaultsindicate whether Uniface default objects should be exported. Uniface defaults are located in the Repository and are used when Uniface generates and creates components, entities, and fields. 

  * Use File Clustering Defaultsif you are managing repository objects using source code control, indicate whether to use the clustering defaults. This option is only available if source code control is enabled.

## Buttons

  * Browsebrowse for objects in the current field. 

  * Select Allexport all Repository objects. This automatically enters GOLD * (the profile character to retrieve all) in every field on the form. 

  * Exportexport the specified Repository objects to a file. 

  * Closeclose the form 

## How to

  * Use retrieve profiles in specific fields to retrieve only selected objects for export or click Browse to select an object in the current field. 

  * [Exporting Repository Objects](Export_Repository_objects.md "You can export Repository objects using the Export Utility.")