[📋 Table of Contents](../toc.md)

---

# Encrypting Path Definitions

Use pathhcrambler.exe to encrypt logon strings and other sensitive information in assignment files, servlet settings, the /log (login) command line switch, and the open Proc command. 

For more information, see [pathscrambler.exe](pathscrambler_exe.md "The pathscrambler.exe executable takes an assignment file, text string, or path definition as input, and returns an assignment file or string in which specific data is encrypted and/or encoded. The returned file or string is used to obfuscate sensitive information in Uniface assignment files, Java Servlet settings, an the Proc open command.").

  1. To encrypt sensitive information in an assignment file:

     1. Edit the assignment file, marking strings for encryption using the encryption delimiters (( and )). 

For example:
            
            ; ASN file myapp.asn
            [DRIVER_SETTINGS]
            MQL     U4.0
            DB2					U4.0
            
            [PATHS]
            $DB       MQL:database|((username))|((password))
            $REM_DB   TCP:((machine1+port|user|passwd)) + DB2:((database.schema|db2user|db2passwd))
            
            [LOGICALS] 
            main = ((prettycat))

     2. Run the pathscrambler executable and specify the assignment file.

For example: `pathscrambler -inFile D:uniface\projects\myapp.asn`

Pathscrambler creates a file called FileName.asn.enc with the designated strings encrypted and encoded. The encryption delimiters have been replaced by decryption delimiters (! and !). For example:
            
            ; ASN file myapp.asn
            [DRIVER_SETTINGS]
            MQL     U4.0
            DB2					U4.0
            
            [PATHS]
            $DB       MQL:database|(!AY9WoJPqwtjmFMtDVGVjR2c=!)|(!AYV+uhYMTyQuRvCkDhUpgEY=!)
            $REM_DB   TCP:(!AcJLdYGkG7hWWuG8BOHD2vBXeQ3oVNdJhoCayGBC1yl9!) + DB2:(!Af46Mb3EmIYtXLOWbH6plKty0Ggz97A3YwzKp8QtjldvaqwniPDKQTugjZ3nqVimXg==!)
            
            [LOGICALS] 
            main = (!ASl4K8FAaXujDGZEnAf7nCJl1uyma4QaQsGl2w6/j9Ot!)

     3. Copy the encrypted definitions into the original assignment file, or rename the files to ensure that the assignment file read by the Uniface application contains the encrypted information.

![Note icon](../images/note_icon.gif)Note: It is not possible for a Uniface application to use an assignment file that contains encryption delimiters (( and )). These are meaningful only to the Pathscrambler. Conversely, the decryption parameters (! and !) are meaningful only to other Uniface applications, but not the Pathscrambler, which ignores them.

  2. To encrypt all or parts of a connection string for use in the open Proc command or the /log (login) command line switch:

     1. Run pathscrambler with the -inStr switch and specify a text string that contains the encryption delimiters (( and )) to designate the data to be encrypted.

`pathscrambler -instr "$ora:|((scott))|((tiger))"`

Pathscrambler returns the encrypted string to STDOUT.

![Tip icon](../images/tip_icon.jpg)Tip: 

To make it easier to copy the returned string, direct the output to a file. For example:

`pathscrambler -instr "$ora:|((scott))|((tiger))" >path.txt`

  3. To encode only the paths in the [PATHS] section of an assignment file using Base64:

     1. Run pathscrambler and specify the assignment file containing the path definitions:

`pathscrambler -asn FileName.asn`

Pathscrambler creates a file called FileName.asn.enc

     2. Copy the encoded path definition into the original assignment file.

For example, for an assignment file called data.asn that contains the following:
            
            [DRIVER_SETTINGS]
            MQL     U4.0
            
            [PATHS]
            $MQL    MQL: mydb:|admin|secretpw

Pathscrambler creates a file called data.asn.enc containing the following:
            
            [DRIVER_SETTINGS]
            MQL     U4.0
            
            [PATHS]
            $MQL=MQL:(g6lp^S4cf\ho]nt<]SVpeS1<g6RngiR4gLg9)

  4. To encode a path definition using Base64:

     1. Run the pathscrambler executable and specify the path definition. For example:

`pathscrambler -path "host.domain.com+13001|userver|userver|webasv" >path.txt`

Pathscrambler returns an encoded string, for example: 

(eC=~`G1of65leS0q]6=pO~A~I@EsbLR~^\N6^\N<`\Jhgj^hgj|7^SNlg7]9)

     2. Copy the string to the required location in your Proc or in web.xml.

For more information on copying an encrypted path into the MIDDLEWARE setting, see [Scrambling the MIDDLEWARE Setting](pathscrambler_exe_7174A281A6B6F624B8377FD037BBB2CF.html#reference_7174A281A6B6F624B8377FD037BBB2CF__example_D057E1C94CFFF50AE742DCE7F2E84F6D).