[📋 Table of Contents](../toc.md)

---

# Entering Command Line Switches

You can enter command line switches either directly on the command line, in the command line dialog box, in UST definitions, and scripts.

The command line switch question mark (?) causes the command line dialog box to appear. 

Figure 1. Command Line Dialog Box  
![Graphic: Command line dialog](../images/CommandLineDialog2.png)

When you combine command line switches, sub-switches, and parameters, be sure that any parameters appear at the end of the line, following the switches and sub-switches. For example: 

     /asn=testing /log=syb:testing|kaye|kayepass /cpy xml:data syb:

If a subswitch occurs more than once in a command line, the right-most occurrence is accepted. 

![Note icon](../images/note_icon.gif)Note:  If a parameter is given on the command line, but no switch that requires a parameter is found, the switch /frm is assumed.