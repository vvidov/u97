[📋 Table of Contents](../toc.md)

---

# version

Specifies which version of MS-SQL Server Mobile/Compact the MSM driver must use.

USYS$MSM_PARAMS version=" Version "

## Description

Use the version option to specify the version of MS-SQL Server Mobile/Compact that the MSM connector must use, when more than one version is installed on the device. 

![Note icon](../images/note_icon.gif)Note: The quotes around the version number are mandatory.

On a Windows Mobile device you can have version 3.5 installed, as well as version 3.0 or 3.1. (Versions 3.0 and 3.1 cannot both be installed). 

If no version is specified, the connector first attempts 3.5. If this fails, it will fall back to 3.0 / 3.1 (for the connector, 3.0 and 3.1 are the same). 

    USYS$MSM_PARAMS version="3.1"