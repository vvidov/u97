[📋 Table of Contents](../toc.md)

---

# Resources Deployment Path ($RES) 

The resources deployment path ($RES) is a logical path on which deployed runtime objects are found. By default, $RES points to the UAR files listed under the [RESOURCES] section of the assignment file. 

When classic deployment is used, $RES points to various locations, each depending on the type of runtime object: 

  * Components and startup shells as files listed in the [FILES] section of the assignment file.

  * Global objects, central Proc, constants, and variables in uobj.dol. 

  * Entity descriptors and component signatures in usys.urr.

You can check how the $RES path is configured using the /who command line switch. For more information, see /who.

**Related Information**  

Standardized vs. Classic Deployment

Application Resources