[📋 Table of Contents](../toc.md)

---

# Call-Out to COM

Using the COM connector, Uniface can call out to COM objects.

![Note icon](../images/note_icon.gif)Note: Call-out does not work if the COM component depends on old versions of common controls DLLs (version 5.8 and older). In this case, consider upgrading the COM component to a version that supports version 6.0 or higher.

To convert Uniface parameter types to and from the COM environment, see COM and Uniface Parameter Data Types.

## Activating COM Components

COM components are activated from Uniface using the activate or newinstance Proc statements. 

COM components are released by using the deleteinstance Proc statement. 

For more information, see newinstance, [activate](activate.md "Starts an operation on a specified component."), and deleteinstance.

## Using newinstance

The following code creates an instance of the MYOBJ component, sending the Uniface associative property list, CLASS=Excel.Sheet, to the constructor of the object. 

     newinstance "MYOBJ", $2, "CLASS=Excel.Sheet"

To enable Proc to use the extended features of COM, the associative list can contain additional or overriding values for the new instance that is created by the COM connector. 

The following are the keys for the property list: 

  * CLASSCLSID or ProgID of the desired COM class. This value overrides all other COM class specifications in the Repository and the assignment file. 

  * CONTEXTdetermines where the COM object is run. It can be set to one of the following values: 

    * LOCALrun the object in a separate process on the same computer 

    * INPROCrun the object in the same process space as the COM client 

    * REMOTErun the object on a remote workstation 

  * PASSWORDpassword 

  * SERVERnetwork workstation name at which the object should be created 

  * USERuser name for the creation context. For a Microsoft Windows domain based login ID, you need to also specify the domain, for example, USER=lab\eddieg. 

The class is set using the CLSID in the following way: 

     newinstance "SVC4", $1,"CLASS={E7F86B89-6331-11D2-9825-006097FEA80D}"

The following example shows how to set the server, user name, and password in the property list of the newinstance statement: 

     newinstance "SVC4",$1,"SERVER=CZ444; USER=lab\crew;PASSWORD=secret"

The COM class for the above example must be specified in the assignment file or the Signature Editor. 

After obtaining the object instance, methods can be invoked on the object using the ->operator. For example:

ObjectName->methodname

## Stateless Components

A stateless COM component is activated by creating a single instance, calling the operation, then releasing the object. This allows stateless component functionality, even though the design of COM does not include the concept of statelessness. 

## Component-Object Parameters

When a COM method returns an object through a parameter, an entry is created in the Uniface instance table and a new Handle is created for the object. The Proc code can then invoke the object via the activate statement. Because the Proc code has ownership of the object, it must explicitly call deleteinstance on the returned Handle to free the object reference. For example: 

      $ComObj$->ReturnsAnObject($1) 
    . . . 
    deleteinstance $1

When a Uniface string Handle is passed to a COM method that expects an object reference for a parameter, the Uniface service is temporarily wrapped in a COM shell and an object reference to the shell is sent. 

## Passing Optional Parameters 

It is possible to mark a parameter of a COM Call-Out operation as optional by specifying a hyphen (-) or the string "UT_OPTIONAL". For example:

     hHandle -> FIND (RESULT_, "WHAT", "UT_OPTIONAL", -, -, -, -, -, -, -)

## Asynchronous Operations

Asynchronous operations are not supported. Instead, they are handled as synchronous operations. 

**Subtopics**

  * Defining COM Components  
To define COM components, make the appropriate definitions in the Signature Editor.
  * Importing a Type Library  
To simplify communication with external objects, you can import type library information using the command line switch /sti with /mwr=com.

**Related Information**  

Configuring Uniface for COM Support

uComDrv.dll and uComSkl.dll

[activate](activate.md "Starts an operation on a specified component.")

newinstance

deleteinstance