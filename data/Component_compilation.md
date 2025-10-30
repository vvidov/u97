[📋 Table of Contents](../toc.md)

---

# Component Compilation 

The Proc compiler uses the compiled trigger object code to build a cross-reference table that is used to resolve references to labels. Labels in one trigger can be referenced by another, as can global Procs.

The cross-reference table includes all the user-defined labels, plus generated labels for modules that are not named explicitly with an entry statement. The size of the cross-reference table is unlimited. 

## Generated Labels

The compiler generates a label for each trigger that contains Proc code (including comments), but which does not start with an entry statement. To minimize the number of generated labels, you should avoid creating triggers that only contain comments. 

For example, since the following Proc code does not start with an entry statement, the compiler generates a unique label for it: 

    ; trigger: Help
    help $text(HELP_START_DATE)

The format of a generated label is Yn, where n can range from 1 through 65,535. The first 20 labels (Y1 to Y20) are used for the component's triggers. The compiler then generates labels for each trigger that contains Proc code in each field and entity painted. 

During the compilation process, the value of n is increased by 20 for each field or entity painted. For example, the first entity painted on the component uses labels Y21 to Y40. The first field in the first entity uses labels Y41 to Y60. The second field in the first entity uses labels Y61 to Y80. 

Because the value of n can range from 1 through 65,535, and the value is incremented by 20 for each field or entity compiled, there is a limit to the number of fields and entities that can be painted. This limit is shown in the figure: 

Figure 1. Maximum Number of Fields and Entities that can be Compiled  
![Graphical content.](../images/maximumnumberoffieldsandentities.jpg)

If the limit of 3275 fields and entities is exceeded, the compiler generates an error message.