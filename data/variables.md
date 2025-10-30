[📋 Table of Contents](../toc.md)

---

# Variables

Variables are placeholders for data and are defined in a variables block designated by the variables and endvariables Proc statements. Variables can be defined as part of other Proc modules, such as entries, triggers, and operations. The scope of variables is determined by where they are declared.

Uniface recognizes the following types of variables:

  * Local variablesdefined in a Proc module (Operation, Trigger, or Entry); such variables have scope within the Proc module.

  * Component variablesdefined in a component (choose Go to ► Component Variables).

  * Global variablesdefined in a library and available throughout an application. They can be used in any Uniface trigger and in global Proc entries that use the same library or the system library. Component-level definitions of any component that uses a global variable must provide the library where it is located. Failure to do so will generate a Proc compiler error. 

  * General variablesvariables $1 through $99 do not need to be declared and are available throughout the application. It is best to agree on a consistent use of general variables, to prevent them being accidentally overwritten. 

![Note icon](../images/note_icon.gif)Note: In a large complex application, the risk of several components overwriting the value of global and general variables increases. When using global variables it is important to clear them when they are no longer required. It is usually preferable to use component and local variables, rather than global variables.

## Declaring and Referencing Variables

To declare variables in Proc, use the variables Proc statement. 

To refer to variables in Proc:

  * For global variables, use the name of the variable preceded with 2 $-characters, for example: $$myGlobalVariable.

  * For component variables, use the name of the variable preceded and followed with a $-character, for example: $myComponentVariable$.

  * For local variables, use the name of the variable, for example: myVariable.

  * For general variables, use a number from 1 to 99 preceded with a $-character, for example: $1.

Although references to variables are not case sensitive, it is good practice to refer to variables in lower case if you use upper case for references to fields (or visa versa). 

## General Variables ($1 through $99)

A general variable does not have a predefined type; values of any type can be assigned to them. When a value of a specific type is assigned to a general variable, the general variable takes on this new type. If the assigned value came from a variable or field, the defined display format (DIS format) for the field or variable is inherited by the general variable. 

The following example shows a Proc entry with a declaration of and references to local variables:

    entry myProcEntry
    
    ; Parameter declaration first
    params
       numeric myFirstParameter : IN
       string mySecondParameter : IN
       string myThirdParameter : OUT
    endparams
    
    ; Variables declaration second
    variables
       numeric myNumber1, myNumber2
       string myString1, myString2, myString3
    endvariables
    
    myNumber1 = $length(mySecondParameter)
    myNumber2 = FIELD1 + myNumber1
    ; More Proc code...
    end

**Related Information**  

[variables](variables.md "Define the variables for an application, component, or Proc module.")