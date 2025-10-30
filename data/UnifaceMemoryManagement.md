[📋 Table of Contents](../toc.md)

---

# Uniface Memory Use 

Uniface runs on a wide range of platforms with different memory management characteristics, so Uniface includes its own memory management system. This enables Uniface to ignore the underlying memory management details of the operating system. However, this means that it is not always possible to optimize Uniface for a specific platform. 

The Uniface memory management software claims the memory needed for the Uniface program. It manages and reuses this memory throughout the life cycle of the program. Rather than explicitly releasing this memory, Uniface relies on the operating system to release all memory at the end of the program. As a result, common memory-checking tools often indicate a large number of false errors in Uniface. Conversely, common tools might not be able to identify all the genuine memory errors in Uniface. 

Furthermore, the memory usage of a running Uniface application can increase during the lifetime of the application, without necessarily indicating that the application has a real memory leak. The increasing demand on memory resources is explained by the following facts: 

  * Uniface loads data files (forms, services, reports) into a memory cache for performance reasons. When a new data file is read, the new file is stored in the cache, which is expanded if necessary. 

  * Uniface can require more memory to be allocated when processing a large data set for the first time. 

  * Uniface allocates memory for use by internal kernel data structures. The performance optimization of the kernel sometimes results in these data structures not being released for re-use after a given user action completes Some data structures remain resident in memory, so the same user action will be faster the second time. 

**Subtopics**

  * [Memory Leaks](MemoryLeaks.md)  
Detecting real memory leaks in complex Uniface applications can be difficult. One indication that a problem exists is that the memory usage continues to grow when repeating exactly the same set of actions.
  * [Memory Allocation](RealMemory.md)  
Real memory (internal to the processor) can be accessed much more quickly than virtual memory (on disk). Falling back on virtual memory (that is, swapping) must therefore be kept to a minimum.
  * [Increasing Virtual Memory on Windows](IncreasingVirtualMemoryOnWindows.md)  
Uniface can take advantage of extra memory on Windows systems that have 1 GB or more of physical memory available. 
  * [Freeing Memory](FreeingMemory.md)  
You can use memory efficiently by using appropriate component implementation techniques and configuring the application and servers appropriately. Using handles allows Uniface to help with automatic garbage collection.

**Related Information**  

[Proc Code and Memory](Proc_code_and_memory.md "When a component is compiled, any Proc code is compiled into a tokenized intermediate format. This intermediate format code is then interpreted by Uniface at run time. When a component is loaded, Uniface places the compiled Proc code into memory. This is then interpreted by Uniface, one statement at a time.")