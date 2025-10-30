[📋 Table of Contents](../toc.md)

---

# Command Line Interface

Uniface provides a command line interface that enables you to access many functions without actually opening the user interface. By running a Uniface executable (such as idf.exe or uniface) with command line switches you can compile objects, debug applications, import and export, specify assignment files, and more. 

The command line interface is useful in many situations, including:

  * Shortcuts, specifying configuration files and other startup options 

  * Batch processing

  * Targeted compilation

  * Testing and debugging

## Command Line Switches

Command line switches can be used to specify configuration files, run utilities, supply parameters, apply operating constraints, and otherwise qualify the session. They remain in effect for the duration of that application session. 

Some switches can take one or more additional sub-switches. Sub-switches have no meaning if they are entered without the accompanying switch. Some switches are intended for use only with a specific application, such as the Uniface Router.

You can enter command line switches either directly on the command line, in the command line dialog box, in UST definitions, and scripts. For example:

     "C:\uniface 9\uniface.exe" /asn=myapp.asn /pri=63 MYAPP

For more information, see Passing Parameters to an Application and Command Line Switches.

## Windows

For example, on Windows, the following command starts the Uniface Development Environment using the settings specified in the usys.ini and idf.asn configuration files, and starts the command line dialog box: 

     "C:\Uniface\Uniface 9\bin\idf.exe" /ini=usys.ini /asn=usysadm:idf.asn ?

The default shortcut for the Uniface Development Environment makes use of command line switches to present a dialog box in which you can enter command line switches. For example:

![Graphical content.](../images/CommandLineDialog.gif)

You can perform actions without starting the user interface. For example, you can compile all components by entering the following at in the Microsoft Windows Run dialog box:

     D:\Uniface\Uniface 9\bin\idf.exe /all 

## Unix

On Unix, every parameter that contains Uniface wildcards must be enclosed in quotes to prevent the shell from expanding before passing them on to Uniface. 

## OpenVMS

To be able to add parameters on the command line on OpenVMS, and invoke Uniface without run, you must first run the DCL script [.adm]insunis.com, which sets the foreign commands necessary for this.

**Subtopics**

  * Entering Command Line Switches  
You can enter command line switches either directly on the command line, in the command line dialog box, in UST definitions, and scripts.
  * Passing Parameters to an Application  
When you invoke a startup shell, Uniface searches the information on the command line from left to right, looking for command line switches. 
  * Wildcards in Parameters  

**Related Information**  

Command Line Switches