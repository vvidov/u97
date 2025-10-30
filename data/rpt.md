[📋 Table of Contents](../toc.md)

---

# /rpt

Compile Uniface report components. 

/rpt {/inf | /war} {/lis{=2}} {/aft=DateTime} {/bef=DateTime} {/nodebug} {Report} 

## Switches

  * /inf

  * /war

  * /lis

  * /aft= or /bef=

  * /nodebug

## Parameters

Reportname of the report to compile; if omitted, all reports are compiled (after considering any subswitches). You can use wildcard characters to specify a group of reports. 

## Use With

idfDevelopment Environment

## Description

The location of compiled components (files with the a .rpt extension) is determined by the $RSO path.

By default, /rpt displays only error messages. (Compiling interactively displays both error and warning messages by default.) Use the /inf, /war, and /lis subswitches to increase the amount of information displayed. 

Use the /nodebug subswitch to specify that the compiled component(s) cannot be debugged.

Compile all reports: 

    /rpt *

Compile all reports with names ending with LST: 

    /rpt *lst

Compile the report SHOWINFO and create a Proc module listing: 

    /rpt /lis showinfo

Compile all reports _except_ SHOWINFO, displaying warning messages. Try double quotation marks (") if your system does not allow the wildcard character exclamation point (!). 

    /rpt /war "!showinfo"

**Related Information**  

[Reports](reportComponents.md "Report components are used to print data. They have no user interface and cannot be used to update the database. Because they are intended for print output, reports make use of headers, trailers, and break frames to format data and control printing.")