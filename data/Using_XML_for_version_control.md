[📋 Table of Contents](../toc.md)

---

# Managing Uniface Sources in a Source Code Control System

You can manage Uniface sources in a third-party source code control system making team development possible. 

  1. Export the repository objects from your Repository into individual files.

  2. Understand the structure of the data in the export file.

  3. Put the data into a source code control system. Set the locking units for the source code control system to a logical level. For example, some organizations may wish to lock a component to a single developer, but other organizations may wish to enable more than one team to work on the same component.

Use of file comparison programs and utilities can overcome the issue of locking to an extent. For example, file comparison can indicate whether separate teams have made changes to overlapping areas of code.

File comparison also enables merging of parallel development efforts on a component. This technique is particularly useful for parallel development on Proc in components and in global objects.

**Related Information**  

[Source Code Control in Uniface](Source_code_control_in_UNIFACE.md "To manage Uniface source definitions in a source code control system, the definitions must be exported and imported under control of the Uniface SCC Interface \(SCCI\). From the Uniface Development Environment, developers can export and check in files, check out and import files to the Repository, and perform other SCCS actions.")

[Configuring Uniface to Use the Source Code System](IntegratingAnSCCSwithUniface.md "When integrating a source code control system \(SCCS\) with Uniface, you need to configure Uniface to find the SCCS and its work area. You also need to define the how development object definitions are grouped in export files and the naming conventions for those files.")

[Using a Source Code Control System in Uniface](UsingAnSCCS.md "Once Uniface has been configured to work with a source code control system \(SCCS\), you can access the SCCS functionality from within Uniface. For example, you can open and close projects and check source files in and out. Other functionality may also be available, depending on the SCCS.")