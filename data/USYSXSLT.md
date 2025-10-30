[📋 Table of Contents](../toc.md)

---

# USYSXSLT

USYSXSLT is a Uniface component that provides services for transforming XML streams at runtime using XSLT stylesheets. 

USYSXSLT uses the Xalan XSLT processor from the  Apache Software Foundation . Xalan is a Java-based application that implements the XSLT specification issued by the World Wide Web Consortium. 

![Note icon](../images/note_icon.gif)Note: Uniface is not committed to supporting any Xalan XSLT extensions such as embedding Java in the XSL stylesheets. We support the XSL Transformation Version 1.0 standard. 

## System requirements

USYSXSLT has the following system requirements: 

  * Operating systemUnix, or Microsoft Windows (versions 95, 98, 2000 and NT) 

  * Java runtime environmentSun Java Runtime, versions 1.2.2 or higher. 

For your convenience, the Sun Java Runtime environment is included on your Uniface distribution (Microsoft Windows installations only). 

![Note icon](../images/note_icon.gif)Note: On Microsoft Windows systems, ensure that the path to JVM.dll is declared in the PATHS environment variable. 

## Operations

For a description of the XMLTRANSFORM operation, see the sub-topic.

## Remote Execution

You can specify remote execution of the USYSXSLT component in your assignment file. 

**Subtopics**

  * XMLTRANSFORM  
Transform an XML stream using an XSLT style sheet. 

**Related Information**  

[Assignments for Remote Services and Reports](Assignments_for_remote_services_and_reports.md "Assignments in the sections \[SERVICES_EXEC\] and \[REPORTS_EXEC\] direct the execution of each service or report component to a path specified in the \[PATHS\] section; the component is then executed by the Uniface server indicated by the path.")