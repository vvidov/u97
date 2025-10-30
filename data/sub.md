[📋 Table of Contents](../toc.md)

---

# /sub

Specify the Uniface subsystem(s) containing signatures for input to /sto. 

/sub {/dfs} ... {SubsystemList}

## Used With

[/sto](sto.md "Export interface definitions to integrate call-in from various types of middleware, or generate Java files for Java call-in, or generate C call-out stub code.")

## Parameters

SubsystemListlist of one or more Uniface subsystems containing the signatures.

## Description

When you use /sto to generate Java files for Java call-in, you can use this subswitch to specify the Uniface subsystem(s) containing the signatures that /sto will use as input, instead of a list of signatures. 

The generated Java files will be placed in one or more subdirectories (named after the subsystems) within your current working directory. If you have also used the [/pkg](pkg.md "Specify the name of the Java package into which /sto should generate Java source files for Java call-in.") subswitch to specify a Java package directory, each subsystem subdirectory is created within that Java package directory. 

When you use the /sub switch, you must place the SubsystemList at the end of the command line, in place of the list of signatures.

You can also use the /dfs subswitch (relevant only if used with the /sub switch) to specify signatures in the default Uniface subsystem named Default.

If you do _not_ use the /sub switch, you must provide a list of signatures at the end of the /sto command line. 

Assuming the Uniface subsystems Father and Mother contain signatures, the following command line creates Java source files in the directories work\Father and work\Mother:

    /sto /lan=jav /pth=work /sub ExportFile Father Mother