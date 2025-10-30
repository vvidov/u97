[📋 Table of Contents](../toc.md)

---

# Passing Parameters to an Application

When you invoke a startup shell, Uniface searches the information on the command line from left to right, looking for command line switches. 

When the first parameter is found that is not recognized as a switch or subswitch, that parameter is the name of the startup shell that is to be invoked. All the following parameters are placed in general variables, starting with $1, $2, and so on. This information is then available to the application for processing.

![Note icon](../images/note_icon.gif)Note:  The parameters to be passed to your application must be the last parameters entered on the command line. 

Instead of specifying the startup shells name on the command line, you can copy the Uniface executable and give the copy the same name as your startup shell. You can then invoke the copy with just the Uniface switches and application parameters. For example: 

     myappl /asn=myasn /pri=63 name password

If you use the Uniface executable, add the desired switches between the name of the Uniface runtime application and your own startup shell. For example: 

     uniface /asn=myasn /pri=63 myappl name password

![Note icon](../images/note_icon.gif)Note:  You cannot pass parameters to the Uniface Development Environment using the command line, because the Development Environment assumes that any unidentified information is to be a component name and tries to compile it. 

**Related Information**  

[Command Line Interface](commandLineInterface.md "Uniface provides a command line interface that enables you to access many functions without actually opening the user interface. By running a Uniface executable \(such as idf.exe or uniface\) with command line switches you can compile objects, debug applications, import and export, specify assignment files, and more.")