[📋 Table of Contents](../toc.md)

---

# Oracle Requirements

You must install the Pro*C/C++ precompiler before you can use Uniface with Oracle. In particular, you should make sure that the following are present: 

  * The Pro*C/C++ libraries to which Uniface links. 

  * The link utility or link description files for the operating system (for example, loutl.com for Alpha OpenVMS, and makefiles on Unix). The Uniface installation program analyzes these files to determine the link information it needs. 

User-defined 3GL can use both the precompiler interface and the Oracle Call Interface (OCI). 

![Note icon](../images/note_icon.gif)Note: You must have the Pro*C/C++ libraries and the relevant link description files before you can use Uniface with Oracle8. However, it is not necessary to install the Pro*C/C++ precompiler interface. For more information, consult the Oracle documentation.