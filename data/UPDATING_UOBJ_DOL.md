[📋 Table of Contents](../toc.md)

---

# Create or Update the DOL File

For classic deployment, create or update the uobj.dol file before distributing and deploying an application. You can do so from the Uniface Development Environment or using the /dol command line switch.

To update uobj.dol from the Uniface Development Environment:

  1. Choose Utilities ► Update DOL File. 

  2. In the Update DOL File dialog, click Create. 

This generates a hitlist of all the records in usys.dol and UOBJ.TEXT. The hitlist is used to build a new, duplicate-free uobj.dol in the USYS: directory. If duplicates are found during this process, the newest version is used.

  3. Click Close to exit the form.

**Next topic:** [Deploy a UAR with the Deployment Utility](Deploy_contents_of_Archive_Deployment_file.md "Used only for classic deployment, the Deployment Utility enables you to extract and deploy the application objects from a Uniface Deployment Archive \(UAR\) file.")

**Related Information**  

[DOL Files](Dynamic_Object_Libraries.md "A Dynamic Object Library \(DOL\) contains compiled global objects needed by Uniface at run time. DOL files are used only for classic deployment, and can be generated using the /dol command switch.")

[Creating DOL Files for Windows CE Applications](creatingDOLForMobile.md "If you are deploying a CE mobile application using the classic approach, you need to ensure that the uobj.dol does not include the glyphs that are included in a normal DOL file.")