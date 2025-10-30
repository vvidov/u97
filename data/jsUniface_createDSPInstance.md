[📋 Table of Contents](../toc.md)

---

# createDSPInstance

Asynchronously creates a DSP component instance and executes the specified operation (if any). 

![Note icon](../images/note_icon.gif)Note: This function is deprecated. Use create instance instead

uniface.createDSPInstance(ComponentName, {InstanceName {,OperationName{, Parameters}}})

## Arguments

  * ComponentNamename of the DSP component definition

  * InstanceNameDSP instance name; if omitted an instance with the name of the component will be created (if it does not exist)

  * Operationname of an operation on the component; value can be EXEC, ACCEPT, QUIT, or a named operation in the Operations trigger; if not specified, default is EXEC

  * Parameterscomma-separated list of arguments to the operation

## Return Value

Returns the newly created uniface.Instance object.

## Errors and Exceptions

At runtime, errors may occur in the following situations.

  * The syntax of the Instance name string used to call the function is invalid. 

  * An instance with the specified name already exists (either explicitly specified or with the component name, if it was omitted). This results in an DuplicateDSPInstanceNameException.

  * The specified component is not available on the server

  * The specified operation cannot be found

  * The specified parameters do not match or are invalid

## Description

When the createDSPInstance function is called in JavaScript, the following actions occur:

  1. The request is put on the queue to be sent asynchronously to the server.

  2. When the Uniface Server receives the request, it creates the instance and executes the specified operation (if specified). However, if the instance already exists, an exception is thrown.

  3. The server returns the new instance object to the browser, where it is added to the collection of instances available in the browser. 

It can then be addressed using the functions available on the uniface.Instance object.

The createDSPInstance function can only apply output scope, not input scope, and ignores any references to scope in other operations. This is because, at the moment createDSPInstance is executed, the client side does not yet have the definition of the instance to be created, so it does not have the input scope of the specified operation. 

**Available On**  

uniface

**Related Information**  

uniface.Instance

[DSP Component Instances](dspComponentInstances.md "DSP component instances differ from those of other components in that they are splita non-persistent part runs on the server, and a persistent part runs on the browser. Communication between the two parts is asynchronous, via HTTP requests and responses over the internet. Uniface automatically handles communication and synchronization.")