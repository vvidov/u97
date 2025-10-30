[📋 Table of Contents](../toc.md)

---

# userver.template

Generic DCL script used to generate actual DCL scripts for starting the Uniface Server on OpenVMS.

Type| Value  
---|---  
Default location: | Directory specified by the logical USYSBIN, usually UnifaceInstallDir\common\bin  
  
## Description

The Uniface Router uses the userver.template file to generate a script to start the Uniface Server. The name of the generated script is the name of the user that starts the Uniface Server, with the extension .tmp.

The template contains macros, which are replaced with actual values by the Uniface Router in the UserName.tmp file. This file contains DCL code to start the Uniface Server, but you can extend it with logging or debugging functionality. 

## Macros

The following macros can be used in userver.template:

  * %jjobname, name of the Uniface Server job

  * %ccommand name; file name of the Uniface Server executable that is specified in the [SERVERS] section of the Uniface Router assignment file.

  * %wworking directory, the directory specified at the -dir= flag in the Uniface Router assignment file. Empty if not specified.

  * %ttime, the creation time of the script and start of the Uniface Server

  * %llogfile, file name of Uniface Server log to which sys$output is redirected

  * %uusername, name of the user who started the Uniface Server

  * %aarguments, the arguments with which the Uniface Server must be invoked

  * %line continuation, a % followed by a new line character

  * %%single percent sign; when you need a % in a DCL command, use %%

## Default Template and Generated Script

If there is no userver.template file, the default template contains:

    %j :== "$%c"
    set def %w
    %j %a

The values substituted for these macros depend on the settings in the Uniface Router assignment file. By default, it contains the following [SERVERS] section:

    [SERVERS]
    default = userver.exe -asn=userver.asn- dir=Disk:[Installdir]

The generated script contains the following:

    userverANY85463 :== "$disk:[Installdir.bin]userver.exe"
    set def disk:[Installdir]
    userverANY85463 -drv=ANY -dnp=TCP:+12345||| -asn=userver.asn

where:

  * Line 1 creates a foreign command according to the specification in the Uniface Router assignment file. Since the default entry in the [SERVERS] section does not contain a fully qualified path, the logical usysbin is prefixed. 

  * Line 2 sets the default directory. 

  * Line 3 invokes the foreign command created by line one, with the proper arguments.