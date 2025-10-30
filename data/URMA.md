[📋 Table of Contents](../toc.md)

---

#  Uniface Deployment Environment

The Deployment Environment is a program for maintaining Uniface applications in a runtime environment. You can use it to change keyboard translation tables, translate messages, and so on. It is not possible to make changes to components, application models. or any Proc code. 

The Deployment Environment needs access compiled global objects, which may be located on the file system, in a UAR file, or in a DOL file.

A deployment-only installation does not create a usys.dol file, but a typical runtime setup should have a UAR file containing global objects or a uobj.dol file as part of the application distribution. 

You need to verify that the usys.asn points to an existing .uar or .dol file. As a simple workaround, you can copy the usys.dol from a development installation to the usys subdirectory of a deployment installation.

The Deployment Environment is also known as the Uniface Runtime Manager or URMA.