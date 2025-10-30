[📋 Table of Contents](../toc.md)

---

# /urr

Create or re-create the USYS:uana.urr or USYS:udesc.urr files used for classic deployment. 

/urr {ULANA} {USYSANA} {UDESC} {UANA} {FileList} 

## Arguments

  * ULANAtake occurrences from the table ULANA.DICT. 

  * USYSANAtake occurrences from the table USYSANA.TEXT. 

  * UDESCtake occurrences from the file USYS:udesc.urr. 

  * UANAtake occurrences from an existing USYS:uana.urr

  * FileListtake occurrences from one or more URR files, where each entry in FileList is a path to an URR file (before assignment file translation). 

## Use With

idf.exeDevelopment Environment

## Description

![Note icon](../images/note_icon.gif)Note: Use this switch if you are using the classic deployment approach. 

The assignments that are in effect when they are created or referenced determine the location of the generated Uniface Runtime Repository (URR) files. 

If no arguments are present, this switch creates or re-creates the file USYS:udesc.urr from the ULANA.DICT and USYSANA.TEXT tables or files. When an occurrence with the same key occurs in both tables, the occurrence from ULANA.DICT takes precedence over the one from USYSANA.TEXT. 

If one or more arguments are present, this switch creates or re-creates USYS:uana.urr from the sources specified. Occurrences from sources that appear earlier in the argument list take precedence over occurrences from sources that appear later. 

If the output file already exists, it is removed before the new file is created. 

Create a new uana.urr: 

     /urr ulana usysana
    udesc

Update an existing uana.urr: 

     /urr ulana uana

**Related Information**  

[Standardized vs. Classic Deployment](ResrouceBasedDeployment.md "Uniface provides two ways for deploying applications. By default, the standardized approach is used, but if required, the classic deployment approach is still available.")

[Flow of Information from Repository to Runtime Objects](infoFlowFromDevToRuntimeRepositories.md "You can add, recreate, and copy information from the development repository to the runtime environment using command line switches.")

[URR Files](UNIFACE_RUNTIME_REPOSITORY.md "A Uniface Runtime Repository \(URR\) file is a zip file that contains the descriptors needed for deployment in distributed environments. URR files are used only in classic deployment, and can be generated using the /urr command switch.")