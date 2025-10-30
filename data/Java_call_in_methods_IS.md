[📋 Table of Contents](../toc.md)

---

# APIs: Java Call-In Classes and Methods

Java applications call in to the operations of a Uniface component via the URB. Uniface generates Java classes and methods based on the the components signature.

The following classes and beans provide the methods you need to call-in to Uniface:

  * [ConfigManagerBean](ConfigManagerBean.md "Use the ConfigurationManagerBean to specify the properties of the Uniface environment within which the Uniface component runs.")

  * [configManager.putProp](configManager_putProp.md "Sets a property to a specified value, but only if it has not been set yet. However, it is not possible to set a property that has already been set.")

  * UnifaceComponent

  * UnifaceDateTime

  * UnifaceEntity

  * UnifaceOccurrence

ConfigManagerBean  
---  
[configManager.putProp](configManager_putProp.md)| Sets a property to a specified value, but only if it has not been set yet. However, it is not possible to set a property that has already been set.   
[ConfigManagerBean](ConfigManagerBean.md)| Use the ConfigurationManagerBean to specify the properties of the Uniface environment within which the Uniface component runs.   
[ConfigManagerBean.getApsName](ConfigManagerBean_getApsName.md)| Return the startup shell name.   
[ConfigManagerBean.getAsnFile](ConfigManagerBean_getAsnFile.md)|  This method returns the assignment file name.   
[ConfigManagerBean.getCommandLine](ConfigManagerBean_getCommandLine.md)| Returns the command line.   
[ConfigManagerBean.getComponentName](ConfigManagerBean_getComponentName.md)|  This method returns the Component name.   
[ConfigManagerBean.getHandler](ConfigManagerBean_getHandler.md)|  This method returns the component handler.   
[ConfigManagerBean.getIniName](ConfigManagerBean_getIniName.md)|  This method returns the .ini file name.   
[ConfigManagerBean.getRMIServerName](ConfigManagerBean_getRMIServerName.md)|  This method returns the RMI server name.   
[ConfigManagerBean.getRMIServerPort](ConfigManagerBean_getRMIServerPort.md)|  This returns the RMI server port number.   
[ConfigManagerBean.getWorkDir](ConfigManagerBean_getWorkDir.md)|  This method returns the working directory.   
[ConfigManagerBean.setApsName](ConfigManagerBean_setApsName.md)| Set the name of the startup shell.   
[ConfigManagerBean.setAsnFile](ConfigManagerBean_setAsnFile.md)|  This method sets the assignment file name.   
[ConfigManagerBean.setCommandLine](ConfigManagerBean_setCommandLine.md)| Sets the command line.   
[ConfigManagerBean.setComponentName](ConfigManagerBean_setComponentName.md)| Sets the component name.   
[ConfigManagerBean.setHandler](ConfigManagerBean_setHandler.md)| Sets the component handler.   
[ConfigManagerBean.setIniName](ConfigManagerBean_setIniName.md)|  This method sets the .ini file name.   
[ConfigManagerBean.setRMIServerName](ConfigManagerBean_setRMIServerName.md)|  This method sets the RMI server name.   
[ConfigManagerBean.setRMIServerPort](ConfigManagerBean_setRMIServerPort.md)|  This sets the RMI server port number.   
[ConfigManagerBean.setWorkDir](ConfigManagerBean_setWorkDir.md)|  This method sets the working directory.   
UnifaceComponent  
UnifaceComponent|  Base class from which individual Uniface component classes are derived.   
UnifaceComponent.accept| This method calls the Accept trigger.   
UnifaceComponent.activate| This method activates the requested operation.   
UnifaceComponent.exec| This method call the EXEC trigger.   
UnifaceComponent.quit| This method calls the Quit trigger.   
UnifaceComponent.remove|  The method remove deletes the component instance.   
UnifaceDateTime  
UnifaceDateTime| Class used to convert date and time values from Java to Uniface and back.   
UnifaceDateTime.dateString|  Return a string representing the date in Uniface format, CCYYMMDD   
UnifaceDateTime.dateTimeString|  Returns a string representing the date and time in Uniface format, CCYYMMDDHHMMSSTT.   
UnifaceDateTime.getDate|  Return a two-digit, int value representing the date.   
UnifaceDateTime.getHours|  Return a two-digit, int value representing the hour.   
UnifaceDateTime.getMinutes|  Returns a two-digit, int value representing the minute.   
UnifaceDateTime.getMonth|  Return a two-digit, int value representing the month.   
UnifaceDateTime.getSeconds|  Returns a two-digit, int value representing the second.   
UnifaceDateTime.getTicks|  Returns a two-digit, int value representing the tick   
UnifaceDateTime.getYear|  Returns a four-digit, int value representing the year.   
UnifaceDateTime.timeString|  Returns a string representing the time in Uniface format, (HHMMSSTT)   
UnifaceEntity  
UnifaceEntity|  This constructor is used to create an instance for an entity with specific types of fields.   
UnifaceEntity.createOccurrence|  The createOccurrence method creates an occurrence.   
UnifaceEntity.getfieldType| This method returns the type of a field.   
UnifaceEntity.getNumberOfFields| This method retrievves the number of fields each occurrence has.   
UnifaceEntity.getNumberOfOccurrences| This method retrieves the current number of occurrences in this entity.   
UnifaceEntity.getOccurrenceField|  Return the contents of the specified field as a Java object.   
UnifaceEntity.removeOccurrence|  Remove the specified occurrence from the set of occurrences.   
UnifaceEntity.removeOccurrences|  This method removes all occurrences from an entity.   
UnifaceEntity.setOccurrenceField|  Insert new contents into the specified field.   
UnifaceEntity.toString| This method returns a string with the contents of the entity.   
UnifaceOccurence  
UnifaceOccurrence| This constructor is used to create an occurrence for an entity with specific types of fields.   
UnifaceOccurrence.getField| This method returns the specific field as an object.   
UnifaceOccurrence.getFieldType|  Returns the field type of a specific field.   
UnifaceOccurrence.getFieldTypes| This method returns the types of the occurrences fields.   
UnifaceOccurrence.getNumberOfFields| this method returns the number of fields in the occurrence.   
UnifaceOccurrence.setField|  Sets the specified fields data as an object.   
UnifaceOccurrence.toString|  Thismethod returns a string with the contents of the entity or single occurrence