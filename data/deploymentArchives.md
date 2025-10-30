[📋 Table of Contents](../toc.md)

---

# UAR Files

A Uniface Deployment Archive (UAR) file is compressed file containing application resources, such as compiled components, global objects, descriptors, and other application files.

UAR files are compressed using the ZIP compression format. They can be examined and manipulated with any standard file compression utility.

You can create UAR files in the Development Environment, or you can use a standard compression utility. In this case, the contents must be organized according to the standardized file structure. For more information, see Standardized Directory Structure.

Uniface application resources can be packaged into a single UAR file, or subsets can be grouped into multiple UAR files. 

For standardized deployment, each UAR file can be deployed directly by copying it to the desired location. For classic deployment, you must use the Deployment Utility to extract distribute the contents of a UAR file to the preferred locations.

![Note icon](../images/note_icon.gif)Note: UAR files created with versions of Uniface prior to Uniface 9.3 use a proprietary format rather than the zip format. They do not contain global objects or descriptors (which were put into DOL and URR files). 

**Related Information**  

[Define and Create UAR Files in the Development Environment](Define_the_Deployment_Archive_file.md "Before deploying a Uniface application, you need to create a Uniface Archive \(UAR\) file containing the runtime files.")

UAR, DOL, and URR Files on OpenVMS and iSeries