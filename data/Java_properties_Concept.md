[📋 Table of Contents](../toc.md)

---

# Setting Java Properties

The Configuration Manager provided with the Java Call-In API provides property look-up facilities and allows you to set properties in your Java applications. You can set properties from the command line,with a properties file, or using the putProp method of the Configuration Manager. The ConfigManagerBean exposes the Configuration Managers properties so that you can set and look up the properties of the Configuration Manager and the API. 

A Java property has a name and a value. The property name is a series of period-separated identifiers. For example, all Java classes that make up the Java call-in use the prefix uniface.component. (with the period); the RMI server uses the prefix uniface.rmiserver . 

The accessible properties fall into two categories:

  * General properties define something relevant to the package as a whole. For example, uniface.component.orderservice.class is a property for the component ORDERSERVICE.

Specialized properties apply to a subset of the package only. For example uniface.rmiserver.port is a property for the RMI server itself. 

There is a wildcard feature for specialized properties if a property for a specific subset cannot be found. In this event, the configuration manager tries to find a property with the same name but with the subset asterisk (*). 

![Note icon](../images/note_icon.gif)Note:  Java property names are always lowercase. 

To set properties, you can:

  * Use the command line

  * Use a properties file

  * From within the Java program, call the method ConfigManager.putProp

To set the properties of the Configuration Manager and the RMI Server, use the properties and methods provided by ConfigManagerBean.

## Setting Properties From the Command Line

The command line to set properties takes the following format: 

/d:PropertyName=Value

For example, on Microsoft Windows: /d:uniface.component.average.name=CALCAVERAGE

## Setting Properties With Property Files

It is also possible to specify properties in a property file. On initialization, the Configuration Manager looks for a property named properties, with the correct prefix. If this property is found, it is assumed to be the name of a file containing properties. These properties do not override the current set of properties, but are added to them. 

The example shows the use of property files, where myprops.props is the property file: 

    uniface.component.properties=myprops.props
    myprops.props:
    uniface.component.*.commandline=/ini=usys.ini
    uniface.component.average.name=CALCAVERAGE

## Setting Properties From Within a Java Program

You can set properties from within the Java program with the method [configManager.putProp](configManager_putProp.md "Sets a property to a specified value, but only if it has not been set yet. However, it is not possible to set a property that has already been set."). This method sets a property to a specified value. However, it is not possible to set a property that has already been set. This prevents program defaults from overriding command-line properties. 

For example, the following line of Java code shows the use of the putprop method with the commandline property. It sets the commandline property for all subsets: 

    ConfigManager.putProp (null, "commandline",
    "/ini=c:/uniface/adm/usys.ini" + "/asn=c:/uniface/adm/usys.asn");

## Setting Configuration Manager Properties

The [ConfigManagerBean](ConfigManagerBean.md "Use the ConfigurationManagerBean to specify the properties of the Uniface environment within which the Uniface component runs.") is a wrapper for the Configuration Manager. It exposes the Configuration Managers properties to a Java development tool. The ConfigManagerBean provides methods for setting the following properties: 

Table 1. Configuration Manager PropertiesProperty | Description  
---|---  
apsName | Name of the application startup shell  
asnFile | Name of the assignment file  
commandline | Command line instrucvtions  
componentName | Component name   
iniName | Name of the initialization file  
rmiServerName | Name of the RMI server.  
rmiServerPort | RMI server port number. Default value is 2009.  
workDir |  Working directory for the Configuration Manager  
  
The ConfigManagerBean provides set and get methods for these properties.