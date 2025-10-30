[📋 Table of Contents](../toc.md)

---

# $MEMORY

Control memory allocation for Uniface application.

$MEMORY {=} USMFREE= MinimumUnusedMemory | nofree {,LMA= ReservedSharedMemory | off } {,MIN= MinimumMemory | off } {,MAXINST= MaximumInstanceMemory | NOMAX } {ZIP= {ON } | OFF | ALL}

## Arguments

Argument |  Description |  Windows Default |  Windows Mobile Default  
---|---|---|---  
USMFREE |  Minimum amount of unused Uniface Segmented Memory (USM) that Uniface needs to have available; Uniface frees unused USM memory above this amount.  The value of MinimumUnusedMemory can be expressed in bytes, kilobytes (K) or megabytes (M). For example, 65535, 100K, 1M.  If set to nofree, unused USM memory is never freed, which is equivalent to Uniface behavior prior to Uniface 9.2.01.  |  usmfree=163840 bytes |  usmfree=16384 bytes (4 pages)  
LMA |  Amount of large memory area (LMA) to reserve for use by the application.  The minimum value of ReservedSharedMemory is 2M, the maximum is 992M; default is 256MB. Applicable only to Windows CE.  |  N/A |  lma=256M (all available)  
MIN |  Minimum amount of memory required by the application to run successfully. Applicable only to Windows CE. |  N/A |  min=off  
MAXINST |  Set the maximum memory pool available for component instances. The default is 32768 bytes (32K). The minimum value is 1024 bytes (1K) |  maxinst=32768 maxinst=32K |  maxinst=32768 maxinst=32K  
ZIP |  Determine whether ZIP files (including UAR, URR, and DOL files) are mapped to memory. Possible values are:

  * Ononly the zip directory is mapped in memory
  * Offno memory mapping
  * All entire zip file is mapped in memory

|  zip=on |  zip=on  
  
Assignment file: |  client assignment files  
---|---  
Section: |  [SETTINGS]  
Default value: |  Depends on platform  
  
## USMFREE

The $MEMORY USMFREE setting enables you to set the minimum amount of unused USM memory that Uniface must have available to it. 

For normal operation, Uniface requires only a few megabytes of memory. However, it occasionally needs to claim more memory, for example, to load and display a big picture, and then doesn't need this claimed memory anymore. This claimed but unused, memory gives Uniface fast access to memory when it needs it, but makes it unavailable to other programs. 

On most systems, this is not a problem, but on mobile devices, this could cause problems for other programs, if Uniface does not free it again. Therefore, do not set USMFREE to off for mobile applications.

## LMA

On Windows CE platforms, Uniface uses the Large Memory Area(LMA) for USM memory, rather than using process memory, which is only 32 MB. LMA is shared memory, which other applications may also require, so you can use the LMA setting to specify the size of the LMA block to be initially reserved. Such a reserved block is not actually allocated, but it prevents other applications from claiming the same block of memory. If Uniface is unable to reserve the specified number of bytes, it reduces the value by half, and attempts to reserve memory again until successful, or until the value drops below 2M, in which case LMA usage is switched off.

Unfortunately, LMA memory area is not private to a process. It is accessible to any other process and may therefore constitute a security risk. Also, other programs may inadvertently overwrite data in the LMA, or claim all available memory in it before Uniface has had a chance to claim some of it. Depending on your application requirements, you may want to turn LMA usage off $MEMORY LMA=off. 

## MIN

The MIN setting enables you to specify the minimum amount of memory required to successfully run your application. If, after initialization, there is less than this amount of physical memory available, Uniface quits with a message to this effect in the transcript window or log file. Use this setting to ensure that your application has enough memory to run successfully. This is preferable to having the application start successfully but fail during a transaction, possibly leaving the machine or data in an inconsistent state.

## MAXINST

Uniface can create a maximum of 4096 component instances, which consumes 32768 bytes of memory. After this point, an out-of-memory error occurs. It is unusual for such a large number of instances to be required, and reaching this maximum often indicates an instance leak, such as a loop in Proc code that creates, but does not destroy, instances. 

However, there may be circumstances when such a large number of instances are needed. In this case you can use the MAXINST option to specify the maximum. You can specify the number as bytes or as kilobytes, for example MAXINST=32768 or MAXINST=32K. 

Setting the value to NOMAX allows Uniface to consume all resources on the system. 

## ZIP

By default, Uniface maps the central directory (table of contents) of ZIP files (including UAR, DOL, and URR files) into memory. When Uniface needs a piece of the file, it looks at this memory, which triggers a page-fault, causing the OS to read in that page of the file as if it were a piece of memory that was swapped to disk. Thus, only those pages that are actually addressed by Uniface are read, even though the whole file is mapped to memory. 

The central directory is always read in its entirety, but the rest is only accessed if a particular zipped file is needed from the ZIP archive. This improves the performance when applications access these files.

Memory is released as soon as the central directory has been processed. However, if $MEMORY ZIP=ALL has been specified, the memory is not released until the zip file is closed. For UAR, DOL and URR files, this is typically when the application or Uniface Server ends.

If the application environment that has memory resource limitations, you can set $MEMORY ZIP=OFF to prevent this behavior.

On VMS, memory mapping is not applied if the file has a fixed record length. Uniface does not generate such files, but FTP does, so an FTP'd DOL or URR will have a fixed record length. In this case, normal file I/O is used. You can regenerate such a file by copying it using the URM: urm copy bad.urr:* good.urr:* 

On iSeries, memory mapping works only on files in the IFS, not for physical files that reside in a library. For such files, normal file I/O is used.

## Example: $MEMORY

     $MEMORY usmfree=65535 
    ; Free only when more than 65535 bytes of complete USM clusters are unused

     $MEMORY usmfree=100K 
    ; Free only when more than 100 kilo bytes of complete USM clusters are unused

     $MEMORY usmfree=1M 
    ; Free only when more than 1 megabyte of complete USM clusters are unused

     $MEMORY usmfree=nofree 
    ; Never free USM memory, as in V8

     $MEMORY maxinst=80K
    ;reserve 80 kilobytes for component instances

**Related Information**  

Memory Management for Windows CE Devices