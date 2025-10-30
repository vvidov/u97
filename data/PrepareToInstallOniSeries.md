[📋 Table of Contents](../toc.md)

---

# Prepare to Install on iSeries

You need to extract the contents of the Uniface self-extracting zip file to an IFS (Integrated File System) share on iSeries and restore the installer. 

![Note icon](../images/note_icon.gif)Note: Installing from an NFS-mounted drive is not recommended, and is not supported. The Uniface installer uses the CPY CL command. This command is known to have problems copying from NFS-mounted directories to the local system. The installer might fail to run, or might fail to copy some or all files when the Uniface distribution resides on an NFS-mounted directory. 

It is recommended that you extract the distribution to the / Root file system or to the /QopenSys file system. 

To run the installer from the share, you need to restore the AS400INS program, and start it. 

  1. To extract the distribution:

     1. Use iSeries Navigator (or Client Access) to create an share on the iSeries, or use an existing share. 

     2. Map this share as a drive to your Windows PC. 

     3. Run the self-extracting zip file on the PC, extracting the Uniface distribution into the iSeries IFS.

     4. Make a note of the exact location in the IFS into which you have extracted the Uniface distribution; you will need it to restore and run the Uniface installer.

  2. To restore the installer into library QTEMP, run the following CL commands:

     1. Copy the savefile into library QTEMP. 

For IBM i 6.1 and 7.1, specify uniface/AS3 as the savefile location; for i5/OS V5, specify uniface/AS2. 

For example, for IBM i 6.1 and 7.1:
            
            CPYFRMSTMF FROMSTMF('/uniface/AS3/AS400INS.SVF')
                       TOMBR('/QSYS.LIB/QTEMP.LIB/INSTALL.FILE')
                       MBROPT(*REPLACE)

![Note icon](../images/note_icon.gif)Note: It is assumed that you have extracted the distribution into the IFS directory /uniface. If you extracted to a different directory, replace /uniface in the CL commands with the path you have extracted to. 

     2. Restore the AS400INS program and its display file into library QTEMP:
            
            RSTOBJ OBJ(*ALL) SAVLIB(UNIFLIB) DEV(*SAVF)
                   OBJTYPE(*ALL) SAVF(QTEMP/INSTALL) RSTLIB(QTEMP)

This extracts the installer program from the savefile.

## What to Do Next

You can now install Uniface DLM and Uniface.

**Related Information**  

Install Uniface on iSeries