[📋 Table of Contents](../toc.md)

---

# pathscrambler.exe

The pathscrambler.exe executable takes an assignment file, text string, or path definition as input, and returns an assignment file or string in which specific data is encrypted and/or encoded. The returned file or string is used to obfuscate sensitive information in Uniface assignment files, Java Servlet settings, an the Proc open command. 

pathscrambler.exe {-inStr String } | {-inFile AsnFile} | {-path "Path"} | {-asn AsnFile}

Table 1. Switches Option  |  Description   
---|---  
-inStr "Text" |  Encrypt any strings in the specified path that are delimited by double parentheses: (( and )). Data is encrypted using AES-256 and then encoded using Base64. The generated string can only be used in the [PATHS] section of an assignment file.  
-inFile AsnFile |  Encrypt any strings in the specified assignment file that are delimited by double parentheses: (( and )). Data is encrypted using AES-256 and then encoded using Base64.  
-path "Path" |  Obfuscate the provided path specification using Base64 encoding. Use this for scrambling paths in WRD settings.   
-asn AsnFile |  Obfuscate path specifications in the [PATHS] section of the specified assignment file, using Base64 encoding. (Provided for backward compatibility.)  
  
## Description

Pathscrambler was originally designed to obfuscate path specifications used for automatic logon to resources. Using the -path and -asn switches, you can still do so. However, these switches only work with path specifications, and there may be other sensitive information that needs to be hidden, such as values of application logicals, or logon information for connectors. Furthermore, Base64 encoding is less secure than encryption. 

Using the -inStr and -inFile switches, you can encrypt (rather than just encode) path specifications. Using -inFile, you can also do this for logical values, and other login or connection strings that must remain secure. 

To do so, you must add the encryption delimiters (( and )) to mark the strings to be encrypted. Pathscrambler replaces the encryption delimiters with the decryption delimiters (! and !). The encryption delimiters only have meaning for Pathscrambler. The decryption delimiters have meaning for all other Uniface executables that read assignment files and servlet settings.

The Pathscrambler utility uses AES-256 to encrypt the input. Each time the same text is encrypted with the Pathscrambler, it generates a different string. It is not possible to copy an encrypted string and paste it in different sections of the assignment file.

AES-encrypted data is binary, so it is further encoded with Base64, which turns binary data into printable characters that can be put in the assignment file.

## Output

For -asn and -inFile, Pathscrambler generates an assignment file AsnFile.enc containing encrypted data.  On iSeries, two dots are not supported, so _ENC is appended to the physical file name ASN. You can copy and paste the contents of this file into the application assignment file.

For -inStr and -path, the encrypted or scrambled data is returned to the screen, STDOUT. You can copy and paste it to the open Proc statement, the /log (logon) switch, or into a line in the [PATHS] section of an assignment file. 

For more information, see [/log](log.md "Provide logon information to a database or network."), [open](open.md "Open the specified DBMS or path, or connect to the Uniface Router."), and [[PATHS]](_PATHS__B0236B10C625722C3F49EB784E470F60.html "Settings in the \[PATHS\] section direct paths to DBMS, network, or GUI connectors. Path assignments can include path-to-connector assignments and path-to-path assignments.").

## Example: Using Pathscrambler

For more information, see Encrypting Path Definitions. 

For example: 

  * `pathscrambler -asn myasn.asn`

Results in: myasn.asn.enc containing scrambled paths in the [PATHS] section.

  * `pathscrambler -path "localhost|UUSR_C1565|PASS-C156|ASV_ACME"`

Results in: (fC=n]S|kf7J4bBRRQ5NbU~A5JnR<QABPQ}5@IPQ6bABPRh=FU45B) in the console window. 

  * Given the following assignment file with encryption delimiters: 
        
        ; ASN file myapp.asn
        [PATHS]
        $DB       ORA:database|((username))|((password))
        $REM_DB   TCP:((machine1+port|user|passwd)) + DB2:((database.schema|db2user|db2passwd))

The following command: 

`pathscrambler -infile D:uniface\projects\myapp.asn`

Generates the assignment file myapp.asn.enc in D:uniface\projects with contents something like this:
        
        [PATHS]
        $DB       ORA:database|(!AY9WoJPqwtjmFMtDVGVjR2c=!)|(!AYV+uhYMTyQuRvCkDhUpgEY=!)
        $REM_DB   TCP:(!AcJLdYGkG7hWWuG8BOHD2vBXeQ3oVNdJhoCayGBC1yl9!) + DB2:(!Af46Mb3EmIYtXLOWbH6plKty0Ggz97A3YwzKp8QtjldvaqwniPDKQTugjZ3nqVimXg==!)

## Marking Data for Encryption

To mark the data to be encrypted, add double parentheses (( and )) as start and end delimiters for each string in the assignment file or input text that needs to be encrypted. Note the following:

  * The (( and )) delimiters must be on one line. However, you can have multiple delimited parts in one line. For example:

ORA:database|((username))|((password))

  * If the data for encryption contains the delimiter characters ((, )), (! or!), use the caret symbol (^) to escape them. For example: ^(( and ^(!.

  * When using -instr, if the whole string is to be encrypted, enclose the whole string with the delimiters. 

  * When delimiting data to be encrypted, ensure that you do not delimit section headings, such as ([SETTINGS], [PATHS], and so on. Otherwise, it will not be possible to use Pathscrambler a second time to encrypt added assignments. 

  * You can add assignments to an assignment file that has already been encrypted using Pathscrambler, and then use Pathscrambler again to encrypt the new assignments without re-encrypting the text that was already encrypted.

  * An assignment file containing the encryption delimiters (( and )) cannot be used by Uniface executables. 

When Pathscrambler is executed, it replaces the encryption delimiters with the decryption delimiters and resolves ^-escaped characters within the delimited text, before encrypting the data and returning the resulting output. 

## Escaping Literal Characters

Use the caret (^) to escape characters that must be treated as part of the data rather than interpreted by Uniface. The caret can be used to escape any non-alphanumeric and non-whitespace character. This applies to:

  * Encryption or decryption delimiters: (()), (! or!). 

For example, `^!)` will be treated as literal !) and not a decryption end marker.

  * Line continuation characters: %\

For example, `%^\` will be a literal %\ and not a line continuation marker. 

  * The caret symbol itself, when it is not followed by an alphanumeric character or whitespace. 

For example, `^^\` will be literal ^\

![Note icon](../images/note_icon.gif)Note: There is no need to escape the caret in trigger names such as ^retrieve

  * Other non-alphanumeric and non-whitespace characters that must be treated as a literals.

It is good practice to always escape delimiter characters that must be treated as literals, but it is not always required. For example:

  * The start delimiter (( has no special meaning inside an encryption delimiter pair, for example ((abc((def)), so you can choose to escape it or not. 

  * A start delimiter that is not followed by an end delimiter on the same line is always a literal string, and does not have to be escaped.

The end delimiter )) _does_ have a special meaning when it occurs inside a an encryption delimiter pair, so it must be escaped: ((abc^))def)).

## Line Continuation

Uniface has a limit of 1023 characters per line. Encryption has a tendency to lengthen the line, which can be a problem on some operating systems or when specifying many parameters. 

When the Pathscrambler detects that the length of the line after encryption exceeds 1023 on Windows and Unix,  and 228 on iSeries,  it writes a line of maximum length minus two, ends that line with %\, and writes the remainder on the next line. If the remainder is still too long it will do the same again. The 1023-character limit applies to the individual lines that make up the whole line, so this provides a useful way of handling lines that are too long as a result of encryption. 

If the Pathscrambler is invoked with -infile and it sees lines with a (( delimiter that ends with the %\  marker, it first concatenates the line(s) that follows before doing the encryption. The marker is not put back in the assignment file produced, unless the maximum length of 1023  (or 228) characters is exceeded. Lines containing no (( delimiter and ending with a %\ marker are not changed, but are written to the .enc file unchanged. 

The same applies for the -asn switch but only for the [PATHS] section. Any lines in that section using the %\ marker are first concatenated before encoding and the %\ marker is not put back. In any other section the lines remain unchanged. 

For more information, see [Line Continuation in Assignment Files](Assignment__file_E66AE7198742685354C8E9A18F395A5D.html#concept_E66AE7198742685354C8E9A18F395A5D__section_A237F0D303E74C31A69F6D3435976CBA).

## Example: Scrambling the MIDDLEWARE Setting

This example shows how to scramble the MIDDLEWARE setting in the web.xml file using the -path option. 

  1. Locate the MIDDLEWARE setting in the web.xml file. For example:
         
         <init-param>
         <param-name>MIDDLEWARE</param-name>
         <param-value>UV8:host.domain.com+13001|userver|userver|webasv</param-value>
         </init-param>

  2. Copy the substring after the string UV8:, which is host.domain.com+13001|userver|userver|webasv.

  3. Run pathscrambler from the command line, using the -path switch plus the pasted string within double quotes, and direct it to an output file: 

`pathscrambler.exe -path "host.domain.com+13001|userver|userver|webasv" >output.txt`

  4. Copy the scrambled data from the text file.

(eC=~`G1of65leS0q]6=pO~A~I@EsbLR~^\N6^\N<`\Jhgj^hgj|7^SNlg7]9)

then paste it back into the MIDDLEWARE setting using a CDATA section.

  5. Insert a CDATA section (in the web.xml file), which starts with '<![CDATA[' and ends with ']]>':

  6. Paste the scrambled path into the MIDDLEWARE setting:
         
         <param-value>
         <![CDATA[UV8:(eC=~`G1of65leS0q]6=pO~A~I@EsbLR~^\N6^\N<`\Jhgj^hgj|7^SNlg7]9)]]>
         </param-value>

**Related Information**  

Encrypting Path Definitions

[Pathscrambler](Pathscrambler.md "The Pathscrambler is command-line utility for encrypting sensitive information and values in assignment files and login strings. These may be used in assignment files, servlet settings, the open Proc statement, and the /log \(login\) command line switch. Uniface automatically decrypts any data that has been encrypted with the Pathscrambler.")