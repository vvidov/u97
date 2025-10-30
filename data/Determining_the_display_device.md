[📋 Table of Contents](../toc.md)

---

# Determining the Display Device

Uniface use the several mechanisms to determine which device translation table to use for display.

  * Assignment filesif the device translation table you want to use is not in the default library (USYS), the $VARIATION and $DISPLAY settings must specify the library and device translation table to use for screen output. 

If specific applications use different values, it is better to define them in a Uniface assignment file than rely on the other mechanisms. 

  * Environment variablesthe UDISP variable, if defined, overrides the system default for the display device.

If the devices used are applicable for everyone at your site, it is advisable to use operating system symbols to define the assignments. These assignments should be placed in a system-wide logon script, if there is one. Refer to the documentation for your operating system to see how to do this. 

  * Operating system defaultsfor example, on Unix the TERM environment variable indicates terminal being used. Under OpenVMS, a system service call provides the same information. Under MS-DOS, information must be obtained from the BIOS. 

If no other assignments are present, Uniface uses the default obtained from the operating system to determine the device translation table used. 

## Setting UDISP 

The UDISP symbol overrides the system display default. It has different names under each operating system and is set in different ways. For example: 

  * Under Windows, set the UDISP environment variable. 

  * Under the Unix shell (sh), use the following command to set the environment variable: 
        
        UDISP=SUN;export UDISP

Uppercase variables have priority over lowercase ones.

  * Under OpenVMS, define a logical name or a symbol. Logical names have priority. 

  * Under MS-DOS, use the set command to define an environment string. 

Refer to the operating system documentation for details.