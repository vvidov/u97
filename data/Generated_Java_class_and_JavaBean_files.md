[📋 Table of Contents](../toc.md)

---

# Generated Java Class and JavaBean Files

Uniface can generate Java code that exposes the Uniface components signature to Java as classes, with methods corresponding to the components operations. 

Uniface can generate Java code based on signature information. The Proc compiler automatically creates signatures for Uniface components that you can use without modification, or you can modify existing signatures using the Signature Editor. The generated Java code exposes the Uniface components signature to Java as classes, with methods corresponding to the components operations. 

To generate Java files from multiple Uniface components or from multiple Uniface subsystems use the /sto /lan=jav command line switch. Uniface then generates a number of files that are used by the Java compiler and the Jar archive program.

## Uniface and JavaBeans

JavaBeans are components in a Java environment which conform to the Java component model definition. Uniface can generate JavaBean files which can then be edited by a JavaBean development tool. This also means that JavaBeans from different manufacturers can be combined with Uniface-generated JavaBeans in a development tool to produce a working application. 

Individual JavaBeans function quite differently, but unifying features that distinguish a JavaBean are: 

  * Introspectionenables a builder tool to analyze how a JavaBean works. 

  * Customizationenables a developer to use a JavaBean development tool to customize the appearance and behavior of a JavaBean. 

  * Persistenceenables developers to customize JavaBeans in a Java development tool, and then retrieve those JavaBeans for future use, with customized features intact. 

The JavaBeans that represent Uniface components are packaged in .jar files. These files contain information needed by your Java development tool, information that consists of a JavaBean info file and two .gif files per JavaBean. 

## Generated Files

The following files are generated for each component signature: 

  * Java source file named Signature.java

  * JavaBean file named SignatureBean.java

  * JavaBean info file named SignatureBeanBeanInfo.java

Other single files are also generated, which are:

  * Batch file named ExportFile.bat

  * Manifest file named ExportFile.mf

  * Icon files UnfComponent_Color16.gif and UnfCompoent_Color32.gif

If the components signature is defined in a subsystem, all generated files (except the batch file and the manifest file) are put into a subdirectory, which corresponds to a Java package, using the name of the subsystem. If you use the subswitch /pkg to specify a package name, it is used as a prefix for the fully qualified package name. 

## Batch file

You run the .bat file that is generated to compile the Java source files and build the Java archive file named ExportFile.jar. For processing of the batch file, you must install Sun Microsystems JDK 1.3 or higher. The PATH environment variable must include the \bin directory of the JDK to run the Java compiler javac.exe, and the Java archive program jar.exe. 

Both programs are called from the batch file. The JDK compiles the .java files, converting them to .class files, then jar.exe packages them into the .jar file. 

## Java files

The Java code generator produces a single Java file from each Uniface signature. The generated Java file defines one class that corresponds to the Uniface component signature. Java implementation signature information is used, if it is provided; if it is not, the Uniface signature information is used. 

A list of all the default mappings between 4GL and Java data types are shown in the table: 

Table 1. Default Data Type Mappings Between Uniface and Java 4GL data type  |  Default Java data type  |  Remarks   
---|---|---  
String | String |  Java uses unicode   
Numeric | int |  Limited to Java capacity   
Float | double |  Limited to Java capacity   
Boolean | boolean |    
Date | UnifaceDateTime |  A Uniface class   
Time | UnifaceDateTime |  A Uniface class   
Datetime | UnifaceDateTime |  A Uniface class   
Entity | UnifaceEntity |  A Uniface class   
Raw |  array of byte |    
Occurrence | UnifaceOccurrence |  A Uniface class   
Image | java.awt.Image |    
  
The data types mappings for Java-specific signature information are shown in the table: 

Table 2. Other Data Type Mappinge Between Uniface and Java 4GL data type  |  Java data types   
---|---  
String  |  char, Character, String (Default)   
Numeric  |  byte, Byte, short, Short, int (Default), Integer, long, Long, String   
Float  |  float, Float, double (Default), Double, String   
Boolean  |  boolean (Default), Boolean   
  
## Packages

The Java code generator adds the package name to the generated code if the signature is defined in a subsystem. For 4GL signatures, if the signature is in the default subsystem, no package name is provided. Otherwise, the subsystem name is converted to the package name, the name is made lowercase, and the underscores are replaced by dot separators. 

![Note icon](../images/note_icon.gif)Note:  Uniface subsystem names can be a maximum of 16 characters long. Literal subsystem names are not available for Java signatures. 

The generated files are placed in subdirectories according to the name of the package. For example, a component MY_SVC in the subsystem COM_ACME will be generated as a Java file called MySvc.java in the directory com\acme or com/acme. 

## Public and Private classes

If a component is defined as Public (default) in the Signature Editor, the corresponding generated Java class is defined as follows: 

    public class MySvc extends UnifaceComponent

and is visible outside the package. 

If the component is defined as Private, the class is defined as follows: 

    class MySvc extends UnifaceComponent

and is not visible outside the package. 

## $procerror

If $procerror is not equal to zero after activating an operation, the exception UnifaceException is thrown. 

## Return types

Three return types are supported in the Java-specific signature information. If the return type is not specified in the Signature Editor, the default option Return void is used. This means that $status is returned only if explicitly specified. Return void is used so the return value can be reserved for passing one OUT value, if the operation has only one INOUT or OUT parameter. 

## OUT parameters

Java has no real support for IN parameters, so holder classes are used to support them. The table shows a list of classes for IN parameters and a list for OUT parameters: 

Table 3. IN and OUT data types IN data type  |  OUT data type   
---|---  
boolean | BooleanHolder  
Boolean | _BooleanHolder  
byte | ByteHolder  
Byte | _ByteHolder  
byte[] | UnifaceRawHolder  
char | CharHolder  
Character | CharacterHolder  
double | DoubleHolder  
Double | _DoubleHolder  
float | FloatHolder  
Float | _FloatHolder  
int | IntHolder  
Integer | IntegerHolder  
Image | ImageHolder  
long | LongHolder  
Long | _LongHolder  
short | ShortHolder  
Short | _ShortHolder  
String | StringHolder  
UnifaceDateTime | UnifaceDateTimeHolder  
UnifaceEntity | UnifaceEntityHolder  
UnifaceOccurrence | UnifaceOccurrenceHolder  
  
These classes are contained in the ujci20.jar file in the \bin directory of your Uniface installation. 

Avoid passing of OUT parameters through holder classes when possible. Passing one OUT value as a return value is preferable, but is possible if there is only one OUT or INOUT parameter in the operation. 

If the 4GL signature information is used, and there is only one OUT or INOUT parameter, the Java code generator automatically selects this parameter as the return value in the generated Java source files. 

## Naming conflicts

An underscore is added to the beginning of a name, if that name is a keyword in Java or is one of the Uniface data type classes. (A name is defined as being a name derived from a subsystem, component, operation, or parameter.) 

For a list of reserved words, see the table: 

Table 4. Uniface-Java reserved words Reserved words  |  Reserved words  |  Reserved words   
---|---|---  
_BooleanHolder | extends | protected  
_ByteHolder | final | public  
_FloatHolder | finally | return  
_LongHolder | float | short  
_ShortHolder | FloatHolder | static  
abstract | for | StringHolder  
boolean | goto | super  
BooleanHolder | if | switch  
break | ImageHolder | synchronized  
byte | implements | this  
case | import | throw  
catch | instanceof | throws  
char | int | transient  
CharHolder | interface | try  
class | long | UnifaceEntityHolder  
const | LongHolder | UnifaceOccurrenceHolder  
continue | native | UnifaceRawHolder  
default | new | void  
do | null | volatile  
double | ObjectHolder | while  
DoubleHolder | package |    
else | private |    
  
For example, a long OUT parameter is represented as a LongHolder, while a Long OUT parameter is represented as _LongHolder. If you used a parameter called _BooleanHolder, it would be given a second underscore at the beginning of the word, because it is a reserved word, making it __BooleanHolder. 

**Related Information**  

/sto

[$procerror](procerror.md "Return the reason for an error in Proc execution.")

[$status](status.md "Return or set the current condition code.")