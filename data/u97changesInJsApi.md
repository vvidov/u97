[📋 Table of Contents](../toc.md)

---

# Uniface 9.7: Changes in the JavaScript API

New JavaScript API objects and functions have been added and existing functions have been enhanced. 

Table 1. New APIs  API |  Change |   
---|---|---  
[uniface.Label](jsUniface_Label.md "The uniface.Label object provides access to selected properties of the label it represents. It is returned by the getLabel function of uniface.Occurrence and the uniface.Field objects.") |  New uniface.Label object. The setValue and getValue functions can be used to set and get the text of the label.  |  9.7.01  
[focus()](jsUniface_setFocus.md "Gives focus to the HTML input widget of the field.") |  Gives the field focus. |  9.7.02  
[hasFocus](jsUniface_hasFocus.md "Returns true if the field's HTML input widget has focus.") |  Checks whether the field has focus. |  9.7.02  
[getDeclarativeSyntax](jsUniface_getDeclarativeSyntax.md "Return a JavaScript object containing the field syntax properties as defined in the field's definition.") |  Returns a JavaScript object containing the field syntax properties, as defined in the field's definition.  |  9.7.02  
[getError](jsUniface_getError.md "Returns a uniface.SyntaxError object for the field, if a syntax error occurred.") |  Returns a uniface.SyntaxError object for the field, if a syntax error occurred. |  9.7.02  
[uniface.SyntaxError](jsUniface_SyntaxError.md "The uniface.SyntaxError object provides access to the error number and message of a field syntax error, and to the incorrect field value that caused the error. It is returned by the Field.getError function when used in the OnSyntaxError and OnSyntaxErrorResolved web triggers.") |  Error object returned by getError, which contains the exceptionCode, error message, and valueInError. |  9.7.02  
[uniface.datastore](jsUniface_Datastore.md "The uniface.datastore API provides access to the local browser-based database used for client-side data storage.") |  JavaScript object that represents a browser-based datastore. Provides functions to create, update, retrieve, and delete access to browser-based databases. |  9.7.03 G304  
[getData()](jsUniface_getData.md "Serialize the component data from the specified component instance into a string with JSON content.") |  Serialize the component data from the specified component instance into a JSON stream.  |  9.7.03 G304  
[setData()](jsUniface_setData.md "Load component data from a JSON stream into the specified uniface.Instance object.") |  Load component data from a JSON stream into the specified component instance. |  9.7.03 G304  
  
Table 2. Changed APIs  API |  Change  
---|---  
[uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.") |  The following functions have been added:

  * focus()
  * hasFocus()
  * getDeclarativeSyntax
  * getError
  * getLabel

[uniface.Occurrence](jsUniface_Occurrence.md "The uniface.Occurrence object provides access to selected properties of the occurrence that it represents. It is returned by the getOccurrence function of the uniface.Entity object.") |  The following functions have been added: getLabel  
[activate()](jsUniface_activateDSPinstance.md "Asynchronously activates an operation on the current component instance, or the main instance.") |  Returns a JavaScript Promise object.  
[createInstance](jsUniface_createInstance.md "Asynchronously creates a DSP component instance and executes the specified operation \(if any\).") |  Returns a JavaScript Promise object.