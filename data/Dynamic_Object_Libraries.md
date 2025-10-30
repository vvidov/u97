[📋 Table of Contents](../toc.md)

---

# DOL Files

A Dynamic Object Library (DOL) contains compiled global objects needed by Uniface at run time. DOL files are used only for classic deployment, and can be generated using the /dol command switch. 

![Note icon](../images/note_icon.gif)Note: DOL files are not required when using the standardized deployment approach. For more information, see Standardized Deployment.

Like UAR file, DOL files serve as a portable central library of objects that provide better performance than repository-based objects. However DOL files can only contain global objects, whereas UAR files can contain any type of Uniface runtime object, including components and descriptors. For more information, see [UAR Files](deploymentArchives.md "A Uniface Deployment Archive \(UAR\) file is compressed file containing application resources, such as compiled components, global objects, descriptors, and other application files.")..

Table 1. Uniface DOL Files File |  Contents |  Description  
---|---|---  
usys.dol |  Global objects needed by Uniface itself |  Stored in the Uniface installation directory (USYS). It is automatically created when Uniface is installed and contains none of your own global objects.  
uobj.dol |  Application-specific objects |  Contains both the global objects you have created and the objects needed by Uniface in usys.dol.   
  
DOL files use the zip compression format and can be examined using the Uniface Resource Manager or other zip tool. (Prior to Uniface 9.3, DOL files were the _only_ file-based mechanism for distributing global objects, and they used a proprietary format rather than the zip format. DOL files must be regenerated for use in the current Uniface version. )

**Related Information**  

Global Objects

Global Objects Storage

Create or Update the DOL File

[/dol](dol.md "Create or re-create the USYS:uobj.dol file for classic deployment.")

UAR, DOL, and URR Files on OpenVMS and iSeries