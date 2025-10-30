[📋 Table of Contents](../toc.md)

---

# System Requirements for OpenVMS

To install any Uniface product on OpenVMS, you must have:

  * Supported version of DIGITAL Alpha OpenVMS. For the currently supported OpenVMS platforms, functionality, and connector versions, see thePlatform Availability Matrix.

  * TCP Services (DECnet is not supported)

  * Installation directory with 120,000 blocks of free disk space

  * Read and write privileges for the installation directory

  * MAXFILES quota must be set to 100

  * SYSPRV, IMPERSONATE, and NETMBX privileges for Uniface Router. The SYSPRV privilege is needed when the user is not the owner. The IMPERSONATE privilege is needed whenever the Uniface Router must start a Uniface Server for a user other than the one running the Uniface Router. 

## CBU

CBU is an archive tool specifically written for use with Uniface on OpenVMS. Uniface for OpenVMS is distributed in CBU format (file extension .CBU), so to install it, you must use the CBU tool. 

The CBU tool is available from the Uniface e-distribution file for OpenVMS.

To install CBU on your OpenVMS system, download the following two files from one of the locations mentioned above: CBU$INST.COM and CBU$INST.RME

The CBU$INST.RME file contains the installation instructions. The CBU$INST.COM file is a self-extracting program that installs the various CBU files on your system. 

For general CBU usage instructions, use the HELP command within the CBU prompt. For specific instructions how to install a patch or service pack using CBU, refer to the readme file for that patch or service pack. 

## Licenses

The Distributed License Management (DLM) software is bundled with Uniface. 

Before installing Uniface, you must install DLM. For details, refer to the DLM documentation. 

During installation, you are prompted for the DLM location, which will be added to the library path in the file insunis so that Uniface can find the required DLM libraries.