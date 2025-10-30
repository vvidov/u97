[📋 Table of Contents](../toc.md)

---

# Memory Management for Windows CE Devices 

The memory available to applications on Windows Mobile 5.0 is limited. In designing mobile applications, you need to understand Uniface's default memory allocation, and how you can configure it to meet your application requirements.

## Windows Mobile Memory

On Windows CE, each process has a virtual address space of 2G, but most of this is inaccessible to the process. Only 64 MB contains application-specific data, of which:

  * 32 MB is shared memory, reserved for execute-in-place (XIP) system DLLs that are shared among all processes

  * 32 MB is application process memory, containing the application executable itself, all the DLLs it loads, and its runtime memory

Each (non-XIP) DLL loaded by any process subtracts memory from the address space of every other process. When a DLL is loaded by multiple processes, it is actually loaded only once, and its virtual address must be the same in all processes. Therefore, a new process that loads its own DLLs is not allowed to store these DLLs in its virtual storage space at a location where another process has its DLLs loaded. The result is that the first process started has the most memory available in its virtual address space. Any memory left over is used for the runtime memory heap and stack.

This means that there is very little virtual memory available to the process, even though there may be plenty of physical memory in the device. This severely limits the capability of Uniface to handle large amounts of data such as big hitlists or large blobs. 

The amount of physical memory available is also limited. Most Windows Mobile devices have 64MB of RAM. The operating system uses about 10MB, some is used by the manufacturer, and the rest is shared between all active applications. 

For more information about memory management on Windows Mobile devices, see Windows CE .NET Advanced Memory Management. 

## Uniface's Use of Windows Mobile Memory

Uniface uses shared memory (known as the Large Memory Area, or LMA) for its default memory allocation, rather than using the limited application process memory. The LMA is part of the process address space, but outside of the limited application process memory. LMA is shared memory, which other applications may also access. 

By default, Uniface reserves 256MB of LMA for its use. This is used for both Uniface Segmented Memory (USM) and for regular memory allocations that exceed 16KB, or fit exactly in a 4096-byte multiple (the PDA page size). If Uniface is unable to reserve the specified number of bytes, it reduces the value by half, and attempts to reserve memory again until successful, or until the value drops below 2MB, in which case LMA usage is switched off. In this case, Uniface uses memory from the heap in the dedicated process memory.

Because LMA is accessible to any other process, there are drawbacks associated with using it. It can constitute a security risk, so it should not be used for storing authentication information. Other programs may inadvertently overwrite data in the LMA, or claim all available memory in it before Uniface has had a chance to claim some of it. 

You can address these issues by configuring your application's memory allocation using the [$MEMORY](MEMORY.md "Control memory allocation for Uniface application.") assignment setting. You can use $MEMORY to switch LMA usage off, or specify the size of the LMA block to be initially reserved. Such a reserved block is not actually allocated, but it prevents other applications from claiming the same block of memory. You can also configure the amount of unused USM memory that Uniface must have available and set the minimum amount of memory the application must have to run successfully.