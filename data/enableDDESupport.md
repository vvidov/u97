[📋 Table of Contents](../toc.md)

---

# Enable DDE Support

Uniface DDE support requires the udde.dll.

To enable DDE support:

  1. Set the [DDE](DDE.md "Controls whether DDE support is available within a Uniface application.") setting in the [[udde]](_UDDE__FAE40806F34CDA0AFA7E998DC8FDF417.html "The \[udde\] section controls the use of Dynamic Data Exchange \(DDE\) support from within a Uniface application.") section of your .ini file to `on`.
         
         [udde]
         DDE=on

  2. Edit the application's assignment file to add udde.dll to the [[USER_3GL]](USER_3GL_D79F549DEBB80ED75C694906D46F5ACD.html "Assignments in the section \[USER_3GL\] specify the Uniface 3GL extensions to be made available to Uniface.") section. Use the /preload setting.

For example:
         
         [USER_3GL]
         D:\Uniface9\common\jre\bin\client\jvm.dll(JNI_CreateJavaVM)
         D:\Uniface9\common\bin\udde.dll /preload 

**Subtopics**

  * Get Information About DDE Supported System Topics  

  * [Formating Data in Cells](DDE_DATA_FORMATTING.md)  

**Related Information**  

[DDE Support](DDE_SUPPORT.md "Dynamic Data Exchange \(DDE\) a communication technology that enables applications running under Microsoft Windows to dynamically exchange data with another via a defined link between them. The communication between such applications is referred to as a conversation.")