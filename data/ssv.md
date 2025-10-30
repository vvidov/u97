[📋 Table of Contents](../toc.md)

---

# /ssv

Compile Uniface session service components. 

/ssv {/inf | /war} {/lis{=2}} {/aft=Datetime} {/bef=Datetime} {/nodebug} {SessionService} 

## Switches

  * /inf

  * /war

  * /lis

  * /aft= or /bef=

  * /nodebug

## Parameters

SessionServicename of the session service to compile; if omitted, all session services are compiled (after considering any subswitches). You can use wildcard characters to specify a group of services. 

## Use With

idf.exeDevelopment Environment

## Description

The location of compiled components (files with the a .ssv extension) is determined by the $RSO path.

By default, /ssv displays only error messages. (Compiling interactively displays both error and warning messages by default.) Use the /inf, /war, and /lis subswitches to increase the amount of information displayed. 

Use the /nodebug subswitch to specify that the compiled component(s) cannot be debugged.

The following example compiles all services changed since 15 September 2008: 

    /ssv /aft=15-09-2008

**Related Information**  

[Session Services](sessionServiceComponents.md "Session Service components define task-specific behavior for components in the presentation tier. For example, a user enters information to update a customer using a form component, but the session service actually performs the data update.")