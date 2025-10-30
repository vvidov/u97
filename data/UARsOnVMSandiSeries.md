[📋 Table of Contents](../toc.md)

---

# UAR, DOL, and URR Files  on OpenVMS and iSeries

On some platforms, Uniface may encounter performance problems with reading UAR, DOL, and URR files if they have been transferred using FTP.

## Symptom

"Warning: cannot optimize search in FileName; scanning sequentially, see Uniface Documentation." 

## Cause

As of Uniface 9.3, the Uniface UAR, DOL, and URR files are stored in standard ZIP format. To quickly locate and access an object in these files, Uniface searches the zip header, which is located in the last 22 bytes of the file (before the end-of-file marker). If the zip header cannot be found in the expected location, Uniface reports the warning and reverts to a global scan of the zip file, which can severely degrade performance if the file is large. 

When FTP is used to transfer a binary file from a Windows or Unix environment, the length and format of the file depends on the platform. For example:

  * In an OpenVMS environment, the file is written in fixed-length format of 512 bytes. 

  * On iSeries, the record length is the fixed record length of the physical file (which can be anything, but is usually 92). 

The EOF marker is written at the end of the last block, but the zip header is located at the end of the data stream that was transferred. As a consequence, the start of the zip header is not found at the expected position (22 bytes backwards from the EOF marker). 

## Resolution

To prevent this problem from occurring, you can do one of the following:

  * Configure Uniface to write the UAR, DOL, or URR file directly to the platform via a Uniface Server acting in the role of file server. 

  * On iSeries: FTP the UAR, DOL and URR files into the  IFS or instead of into a physical file on iSeries

To convert a file from fixed-length to variable-length record format, you can. 

  * Use the Uniface Resource Manager's file and directory operations. For example:

urm copy SourceFile:* DestinationFile:

If the parameters do not include the colons and asterisk (:* and :), the file is copied without changing the record format

DestinationFile must not exist. If it designates a PDS member, the PDS itself must not exist or it must have record format V, because the record format will be the same as the pre-existing dataset or PDS.

  * On OpenVMS: Use OS-specific utilities. Refer to the documentation on convert/fdl.

**Related Information**  

Uniface Server

[File Access on the iSeries](File_access_on_the_iSeries.md "File access on the iSeries occurs via a Uniface Server \(USERVER\) of type ANY or FIL.")

[UAR Files](deploymentArchives.md "A Uniface Deployment Archive \(UAR\) file is compressed file containing application resources, such as compiled components, global objects, descriptors, and other application files.")

[DOL Files](Dynamic_Object_Libraries.md "A Dynamic Object Library \(DOL\) contains compiled global objects needed by Uniface at run time. DOL files are used only for classic deployment, and can be generated using the /dol command switch.")

URR Files