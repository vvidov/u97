[📋 Table of Contents](../toc.md)

---

# Print Queue

The Print Queue specifies the destination of the printed output.

You can use the Print Queue to create a print file, spawn an operating system command, or print the output and delete the print file.

Table 1. Valid Print Queue Values Entry |  Meaning  
---|---  
No value |  Writes the output to a Uniface print file in the current working directory (unless redirected through the assignment file).   
PRINTMAN |  Sends the output to the Microsoft Windows Print Manager, which displays the Print dialog box that allows you to specify printer properties.  If you do not want this dialog box to appear, specify /NODIALOG in Print Options.  
PORT |  Sends the output directly to the logical printer specified in the Print Options field, for example, LPT1:.   
@Command |  Spawns an operating system Command, passing the printed output to Command as a parameter. (The @ can be omitted on Microsoft Windows.) More parameters can be added in the Print Options field.  
#Command |  Spawns the Commandsynchronously, passing the printed output to Command as a parameter. Uniface waits for the command to complete before continuing.   
Other value |  Generates the print command for the operating system, appending any Print Options specified. The generated command depends on the operating system, version, and Uniface version. For example, on Unix it would be: lp -s -d PrintQueue PrintFileName PrintOptions  
  
## Spawning Commands

If the first character is the @ symbol, Uniface spawns the subsequent text as a command to the operating system and passes the name of the print file as a parameter, followed by any Print Options. This feature enables you to write your own printing procedures and shell scripts.

## Command Parameters

The constituent parts of the command that Uniface spawns can be accessed in a script using the following parameters:

  * $0value of Print Queue

  * $1PrintFileName

  * $2 through $noptions given in Print Options

## Example: Windows: Executing Commands in a Windows Command Window

In this example, the Print Queue starts a command window and the Print Options specify further instructions to redirect the standard input (coming from Uniface) to a file myfile.ps.

![User-defined print job model that opens a command window](../images/printJobModel_UserDefined.png)

## Example: OpenVMS: Calling a User-Defined Procedure

You can use the Print Queue to call your own scripts. For example, the following OpenVMS DCL procedure: 

  1. Clears the screen with form feeds

  2. Sends the print file named in p1 to the screen 

  3. Deletes the file

  4. Clears the screen again

     $ write sys$output "<FF><FF><FF>"
    $ type 'p1'
    $ del 'p1';*
    $ write sys$output "<FF><FF><FF>"

To call the procedure, enter `@@SCREEN` in the Print Queue field. 

**Related Information**  

[Print Job Models](PRINT_JOB_MODEL.md "A print job model is a named collection of printer attributes that determine how and where Uniface forms or reports are printed, including details of the device type, margins, and so on. A print job model must be available before you can print.")

[Print Files](PRINT_FILES.md "A print file is created by Uniface using the specified print job model and print mode.")

[Print Options](PRINTOPTIONS.md "Print options provide additional parameters for the operating system print command, or the command specified in Print Queue.")