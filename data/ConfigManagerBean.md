[📋 Table of Contents](../toc.md)

---

# ConfigManagerBean

Use the ConfigurationManagerBean to specify the properties of the Uniface environment within which the Uniface component runs.

ConfigManagerBean()

## Description

The ConfigManagerBean is a wrapper for the Configuration Manager. It exposes the Configuration Managers properties to a Java development tool. 

The Configuration Manager manages the Uniface environment within which the Uniface component runs. ConfigManagerBean allows you to specify items such as the .ini and .asn files to be used, and the working directory to run in. 

## Constructor

    ConfigManagerBean()

## Properties

The ConfigManagerBean provides the following properties: 

  * componentName

  * commandline

  * asnFile

  * workDir

  * apsName

  * handler

  * iniName

## Methods

The ConfigManagerBean has the following methods for specifying and looking up properties:

Table 1. ConfigManagerBean MethodsSet Method | Get Method | Description  
---|---|---  
ConfigManagerBean.setApsName | ConfigManagerBean.getApsName | Specify or look up the name of the Uniface startup shell  
ConfigManagerBean.setAsnFile | ConfigManagerBean.getAsnFile | Specify or look up the name of assignment file  
ConfigManagerBean.setCommandLine | ConfigManagerBean.getCommandLine | Specify or look up command line instructions  
ConfigManagerBean.setComponentName | ConfigManagerBean.getComponentName | Specify or look up the component name  
ConfigManagerBean.setHandler | ConfigManagerBean.getHandler | Specify or look up the Java call handler  
ConfigManagerBean.setIniName | ConfigManagerBean.getIniName | Specify or look up the name of initialization file  
ConfigManagerBean.setWorkDir | ConfigManagerBean.getWorkDir | Specify or look up the name of the working directory