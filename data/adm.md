[📋 Table of Contents](../toc.md)

---

# /adm

Specify the directory where the application's configuration files are located

/adm=AdmDirectory

## Use

All Uniface applications. 

## Description

The Uniface installation has an adm directory in both the \common and \uniface subdirectories. To ensure that the correct configuration files are used, each Uniface application, such as the Development Environment, must be started with the /adm switch to set the correct context.

/adm should be specified before /asn or /ini

**Related Information**  

/asn

/ini