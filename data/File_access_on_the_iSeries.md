[📋 Table of Contents](../toc.md)

---

# File Access on the iSeries

File access on the iSeries occurs via a Uniface Server (USERVER) of type ANY or FIL. 

In client assignment files, you can redirect files, such as component files (for classic deployment), HTML or JavaScript files, text files, and so forth, to a Uniface Server of type ANY or to FIL on the iSeries. 

For text files such as HTML or JavaScript files, it is recommended that you store such files in the IFS, because files in libraries have a fixed maximum record length, whereas IFS files do not. When storing such files in file members in the library system, one runs the risk of writing lines of text longer than the record length of the file, causing the line to be broken into two lines, which could cause errors when the file is used later.

![Note icon](../images/note_icon.gif)Note: Uniface is multi-threaded, so only IFS file systems that are thread-safe are supported by Uniface. Accessing files on non-threadsafe file systems might cause unpredictable errors and is not supported. (The / root file system and /QopenSys are thread-safe.) 

## Example: Classic Deployment

For example:

     [PATHS]
    $FIL = TCP:Machine+Port|User|Password + FIL:||
    
    [FILES]
    *.frm $FIL:*.frm
    *.aps $FIL:MYLIB/*.aps
    *.rpt $FIL:IFS:*.rpt
    *.svc $FIL:IFS:/home/somewhere/*.svc

This assignment file causes all .frm, .aps, .rpt and .svc files to be located on the iSeries, but in four distinct ways:

  * .frm files will be located as members of file FRM, which is in the installation library UNIFxxxx

  * .aps files will be located as members of file APS in library MYLIB

  * .rpt files will be located in the integrated file system (IFS), in the current directory of the USERVER, that is, in the home directory of the user owning the USERVER

  * .svc files will also be located in the IFS, in the absolute path /home/somewhere/*.svc

If you put these paths in the assignment file of the Development Environment (IDF), you can compile or generate all your forms, services, server pages, DOL files, URR files, and so on, directly onto the iSeries. The Uniface Server on the iSeries can then use these files to run the services or server pages, or use the DOL file or URR file thus generated, by appropriate redirections in its assignment file.

![Note icon](../images/note_icon.gif)Note: Uniface uses file extensions to distinguish between file types. If you are not using the IFS, the extension becomes the file name and the file name without the extension will be the member name. For example, mylib/userver.asn means member USERVER in file ASN in library MYLIB. This is in contrast to the normal iSeries notation, which would use mylib/asn.userver. This is done for compatibility reasons with previous versions of Uniface and with other platforms.

**Related Information**  

Path-to-Connector Assignments

Standardized vs. Classic Deployment

UAR, DOL, and URR Files on OpenVMS and iSeries