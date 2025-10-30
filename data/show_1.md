[📋 Table of Contents](../toc.md)

---

# /show

Show the parameters used by an installed Uniface Router.

/show {= "ServiceName"}

## Description

The /show switch is used only on the command line with urouter.exe to display the parameters with which a Uniface Router service was installed. 

ServiceName is the name of a Uniface Router service previously installed using the /inst switch. If you do not specify the ServiceName clause, the default name Uniface9 URouter is used.

The /show switch is useful for determining errors in unsuccessful attempts to install the Uniface Router.

**Related Information**  

[/inst](inst.md "Specify a unique service name by which the Uniface Router should be installed and registered on Microsoft Windows.")