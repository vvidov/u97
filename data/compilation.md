[📋 Table of Contents](../toc.md)

---

# Compilation

During compilation, Uniface checks the definition, syntax, and integrity of the object, and generates compiled runtime objects on the $RSO path. 

Compilation messages and errors are displayed in the Message Frame, or they can be configured to write to a log file.

**Subtopics**

  * Resources Output Path ($RSO)  
The location of runtime objects under development is provided by the resources output path ($RSO). This can be to the file system, or to a mixture of file system and Repository tables.
  * Compiling Objects  
When you compile objects (or analyze models), Uniface checks the definition, syntax, and integrity of the object, generates descriptors, and stores the compiled object, either on the file system or in the Repository. 
  * Proc Listings  
A Proc listing is an ASCII file containing a concatenated list of all the compiled Proc in a component, startup shell, menu, or global Proc. Separate Proc listings are generated for Proc in entity collection and entity occurrence triggers.
  * Compilation Process  
Most editors have a Compile menu option that starts the compilation process. For some objects (such as components, services, global objects, and startup shells), compilation results in compiled objects that can be used in the Uniface runtime environment. For other objects (such as templates and include Procs), the compiler only checks the definition, syntax, and/or integrity. 
  * Proc Code and Memory  
When a component is compiled, any Proc code is compiled into a tokenized intermediate format. This intermediate format code is then interpreted by Uniface at run time. When a component is loaded, Uniface places the compiled Proc code into memory. This is then interpreted by Uniface, one statement at a time. 

**Related Information**  

Inheritance