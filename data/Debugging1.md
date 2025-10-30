[📋 Table of Contents](../toc.md)

---

# Debugging Uniface Applications

Debugging is the process of finding and fixing errors in applications. Usually this occurs during development, but you may also need to debug applications that are experiencing performance problems. Uniface provides tools and Proc instructions to help you debug applications during development and to monitor and control the execution of Proc code in a running application.

Uniface provides the following support for debugging applications:

  * Proc compileridentifies syntax errors in Proc code.

  * Uniface Debuggerenables you to monitor and control the execution of Proc code. You can interactively to step through Proc code, trace I/O and Proc execution, browse Proc modules, set watches on expressions, and set breakpoints. 

  * Proc instructionsProc functions such as $status, $procerror, and $procerrorcontext, enable you to retrieve and analyze Proc execution and errors.

  * Diagnosticsyou can determine the detail of messages and specify their destination using Proc instructions and assignment settings, such as $ioprint and /pri.

  * Proc Profiling and Tracinganalyze performance problems by logging trigger processing time.

**Related Information**  

[Compilation](compilation.md "During compilation, Uniface checks the definition, syntax, and integrity of the object, and generates compiled runtime objects on the $RSO path.")