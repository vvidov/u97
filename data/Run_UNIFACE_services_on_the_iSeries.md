[📋 Table of Contents](../toc.md)

---

# Running Uniface Services on the iSeries

To run a service, the Uniface Server must be able to find the signature of the service and it must be able to find the correct .svc file for it.

For standardized deployment, the .svc, signatures, and any global objects needed by the service are located in a Uniface archive file (.uar).

For classic deployment, the .svc files are uncompressed binary files, the signatures are located in URR files, and the global objects needed by the service are in a DOL file. All these files can be copied over to the iSeries. 

The .svc, .dol, and .urr files can be compiled or generated directly onto the iSeries for use by the Uniface Server (USERVER).

  1. Use the Uniface Deployment Utility to deploy services with their signatures and all other requisite files, or even entire applications, from a deployment archive.

Alternatively, you can:

     * FTP these files onto the iSeries, but this is not recommended because it is easy to make mistakes. If you choose to do so:

       * Use FTP in binary mode to transfer all component files, *.urr, and *.dol files. 

       * Use FTP in ASCII mode to transfer *.dsc and *.hts files (if the are required).

     * Map an iSeries IFS directory as a drive on your Microsoft Windows PC and use Windows Explorer to drag and drop all your Uniface-generated files onto the mapped IFS drive. 

Remember to change the server assignment file on the iSeries so the USERVER can access these files from the mapped IFS drive.

  2. In the client assignment file, redirect service activation to the iSeries Uniface Router (UROUTER). For example:
         
         [PATHS]
         $DB2 = TCP:Machinename+13001|User|Password
         
         [SERVICES_EXEC]
         A* $DB2:A*

In this example, activation by the client of any service whose name starts with an A will be routed to an ANY USERVER on the iSeries. For more information, see [Assignments for Remote Services and Reports](Assignments_for_remote_services_and_reports.md "Assignments in the sections \[SERVICES_EXEC\] and \[REPORTS_EXEC\] direct the execution of each service or report component to a path specified in the \[PATHS\] section; the component is then executed by the Uniface server indicated by the path.")..