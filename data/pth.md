[📋 Table of Contents](../toc.md)

---

# /pth

Specify the path name for generation of Java files for Java call-in, or for stub-code generation for C call-in and C call-out..

/pth=WorkDir

## Used With

  * [/sti](sti.md "Import interface definitions to integrate call-out to web services, various types of middleware, or to generate C call-in stub code for all types of components.")

  * [/sto](sto.md "Export interface definitions to integrate call-in from various types of middleware, or generate Java files for Java call-in, or generate C call-out stub code.")

## Description

When you use /sto to generate Java files for Java call-in, or you use /sti or /sto to generate C call-in or C call-out stub code, use this subswitch to specify the path where the output will be written. If this subswitch is not supplied, the output will be written into the current working directory.