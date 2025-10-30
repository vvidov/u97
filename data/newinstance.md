[📋 Table of Contents](../toc.md)

---

# newinstance

Creates a new instance of a component. 

newinstance{/sync | /async}{ /attached} ComponentName, Handle | InstanceName {, InstProperties} 

## Switches

  * /async and /syncspecify the communications mode for the operation; that is, the operation communicates either synchronously or asynchronously. These switches cannot be used if you specify a Handle. For more information, see Communication Modes.

  * /attachedattaches the new instance to the current component instance, that is, it becomes a child of the current (displayed) instance. For more information, see Attached Instances.

## Parameters

  * ComponentNamestring, or field (or indirect reference to a field), variable, or function that evaluates to a string containing the component name.

If ComponentName is a Uniface component, the string has a maximum length of 16 bytes. Otherwise, the string has a maximum length of 32 bytes. 

  * Handlean empty variable of type handle. Uniface generates a handle to the instance that is unique within the application and stores it in that variable. For more information, see Using Handles.

![Note icon](../images/note_icon.gif)Note: Handles cannot be used for asynchronous communication. Thus, they cannot be used for components that are started asynchronously, and they cannot be used for dynamic or static server pages. These must be activated using the component instance name.

  * InstanceNamestring, or field (or indirect reference to a field), variable, or function that evaluates to a string contain the instance name. The string has a maximum length of 32 bytes; trailing blanks are removed. For more information, see Using Instance Names. 

  * InstancePropertiesstring, or field (or indirect reference to a field), variable, or function that evaluates to a string that contains an associative list defining the properties for this instance. For more information, see Component Instance Properties.

## Return Values

Table 1. Values returned in $status Value |  Description  
---|---  
<0 |  An error occurred. $procerror contains the exact error.   
0 |  Component instance was successfully created.  
  
Table 2. Values commonly returned by $procerror following newinstance Value  |  Error constant  |  Meaning   
---|---|---  
-50  |  <UACTERR_NO_SIGNATURE> |  Signature descriptor for the current component not found (in ULANA.DICT, USYSANA.DICT, URR file, or resource file). For example, the component name provided is not valid.  Signature descriptor found, but an interface is missing or invalid.  
-51  |  <UACTERR_SIGNATURE_ID> |  The identifier of the compiled component does not match the identifier in the signature descriptor (in ULANA.DICT, USYSANA.DICT, URR file, or resource file).   
-58  |  <UACTERR_NO_COMPONENT> |  The named component cannot be found.   
-154 |  <UACTERR_INSTANCE_NAME_EXISTS> |  An instance with this name already exists. This error code is returned, for example, in the following cases: 

  * When a modal form which is already active is activated again
  * When an attempt is made to activate a modal form from a non-modal form

-155  |  <UACTERR_CREATE_INSTANCE> |  An error occurred while creating an instance:  An unknown property occurs in the instance properties. A property in the instance properties has a value that is not valid. The component could not be loaded. An exit statement was executed in the operation INIT.   
-166  |  <UACTERR_STATELESS> |  Component instance could not be created by the newinstance statement because the component is stateless.   
-1105  |  <UPROCERR_INSTANCE> |  The instance name provided is not valid. for example, the argument contains incorrect characters.   
-1106  |  <UPROCERR_COMPONENT> |  The component name provided is not valid; for example, the argument contains an empty string ("").   
-1110  |  <UPROCERR_TOPIC> |  Topic name not known.   
-1410  |  <UPROCERR_PROPERTY_VALUE> |  A property has been assigned an incorrect value.   
  
## Use

Allowed in all Uniface component types.

## Description

The newinstance statement creates an instance of the component identified by ComponentName. When a component instance name is specified it creates a new instance with that name. 

When a handle is specified, the identifier of the new instance is returned as a handle and all communication with the instance is done via the handle. The reference count of the handle is 1 after the newinstance statement is complete. The compiled component is loaded and added to the component pool. Control then returns to the component that issued the newinstance statement. 

By default, an instance is created as a synchronous process. 

Before creating the new instance, Uniface locates a signature descriptor for ComponentName (in a resource file, URR file, or in the descriptor information of the Repository). This information is used to create the new instance. 

For Uniface components, the signature and signature descriptor are created (and updated) automatically whenever the component is compiled. For other types of component, such as 3GL components, you must use the Signature Editor to create the signature and the compiled descriptor. 

A component instance remains in the component pool until one of the following situations occurs: 

  * The instance executes an [exit](exit.md "Exits the current component instance and return to the previous or specified instance.") statement. 

  * The ACCEPT or QUIT operation of an instance returns a nonnegative value. 

  * A [deleteinstance](deleteinstance.md "Deletes an instance of a component.") statement naming the instance is executed. 

  * For an instance created using a handle, there is no longer a handle that refers to the instance.

Before an instance is removed, if it contains an operation named CLEANUP, that operation is executed. 

Using newinstance allows you to start several instances of the same component, each known by its own instance name. If, for example, the component is a service or report, assignments in the [SERVICES_EXEC] or [REPORTS_EXEC] section of the assignment file determine if the instance is created on the client or server machine. (Instances of form components are always created on the client machine.) 

## Communication Modes

When the first instance of a component is created, the communications mode for that component is determined; that is, the new instance and all further instances of the same component run either synchronously or asynchronously. The communication mode affects the execution as follows: 

  * If the new instance runs synchronously, each time an operation of the instance is activated, the component that requests the operation waits until the operation completes before proceeding. 

  * If the new instance runs asynchronously, the component that requests an operation does not wait for the operation to complete; it simply proceeds with its next Proc statement. 

By default, an instance is created as a synchronous process. You can override this by choosing setting the component's Communication Default property to Asynchronous. This information is included in the component descriptor. 

You can override the information in the component descriptor by using either the /sync or /async switch in the newinstance statement. Note that:

  * The /async and /sync switches cannot be used if you specify a Handle, which is, by definition, a pointer to a synchronous instance. 

  * If one of these switches is used on the activate statement, it gets precedence over the switch on the newinstance statement and the component property as specified in the Signature Editor. If neither are present, the information in the component descriptor is considered. 

  * All form components run synchronously. The /sync and /async switches, and the Communication Default property is ignored. 

## Attached Instances

The new instance is attached to the current instance in the following circumstances:

  * The window property Modality & Attachment for ComponentName is set to Modal, Attached or Non-Modal, Attached. 

When set to Non-Modal, Attached, the new instance can be viewed as a child of the startup shell. In this case, the new, detached instance remains active until it exits itself or until the application exits. 

  * The /attached switch is used to create a child instance. 

When /attached is used:

  * If the current instance exits, the child instance and all other child instances that still exist are removed before the current instance exits. 

  * If the current instance is iconized, the child instance and all other child instances that still exist are also iconized. When the current instance is restored, all its child instances are restored with it. 

![Note icon](../images/note_icon.gif)Note: The /attached switch has no meaning in a trigger of the startup shell. In this case, all new instances can be considered as attached to the application screen. 

When using /attached in client/server environments, note the following:

  * Be careful when using deleteinstance on attached, remote instances that were created on a server, that is, with newinstance/attached. Although there is an implied advantage that you can use a single deleteinstance statement to delete many remote instances, the handles returned to the client become invalid. When one of these handle variables is assigned a new value, Uniface performs an implicit deleteinstance, because no other reference to the instance exists, which will fail with $procerror -88 (instance already deleted). 

  * A similar problem can occur when a shared server has been started with a /maxidle or /maxreq switch and all the instances are deletedthe Uniface Router may shut down the server. If an invalid handle to a child instance exists, Uniface performs an implicit deleteinstance and the Router will log error messages such as: 
        
        err=-25: Problems handling request
        err=-25: Server gone

To avoid these problems, do not use attached instances, or delete them before the parent is deleted (although this incurs extra network traffic).

## Using Handles

If the following Proc code is used to create a new instance of the component MYCOMPONENT, Uniface returns a unique identifier in myHandle: 

     variables
       handle myHandle
    endvariables
    newinstance "MYCOMPONENT", myHandle

This identifier can be used to activate operations of the component instance. For example: 

     myHandle->myOperation(myParam)

If the argument that is specified in the position of Handle or InstanceName is an empty generic variable, by default, Uniface returns a handle in that generic variable. For example, if the following Proc code is used to create a new instance of the component MYCOMPONENT, Uniface returns a unique identifier in $1 of type handle:

     $1 = ""
    newinstance "MYCOMPONENT", $1

This identifier can be used to activate operations of the component instance. For example: 

     $1->myOperation(myParam)

When the identification of a component instance that is created in a Uniface server has to be returned to a client application, a handle must be used: 

On the server: 

     operation createInstance
    params
       handle myHandle : OUT
    endparams
    newinstance "COMPONENT", myHandle
    end ; operation createInstance

And on the client: 

     variables
       handle myHandle
    endvariables
    ; Suppose that $handleToServerInstance$ is a handle to an instance living in a Uniface server.
    ; The createInstance operation creates a new instance on the server side.
    $handleToServerInstance$->createInstance(myHandle)
    ; Do something with the instance
    myHandle->someOperation(17);
    ; When finished remove the reference to the instance
    myHandle = 0;

## Using Instance Names

Use component instance names when creating new dynamic or static server pages. For other types of components, you are advised to use handles rather than component instance names. 

If you specify an instance name, it can contain letters (A-Z), digits (0-9), and underscores (_); the first character must be a letter. 

If you specify a variable or field containing an empty string (""), Uniface generates a name for the instance that is unique within the application and stores it in that variable or field. For example, if the following Proc code is used to create a new instance of the component MYCOMPONENT, Uniface returns a unique identifier in vInstanceName: 

     variables
       string vInstanceName
    endvariables
    newinstance "MYCOMPONENT", vInstanceName

This identifier can be used to activate operations of component instance. For example: 

     activate vInstanceName.myOperation(myParam)

The instance name of an instance is valid only within the context where it is created. This means that it is not guaranteed that when an instance name is used in another context, the correct instance will be addressed. When instance identifications need to be transferred between contexts, handles have to be used. Contexts can include:

  * All Uniface components in a client process. 

  * All Uniface components in one server. 

  * All component instances created with the C Call-in API. 

## Component Instance Properties

Most instance properties are meaningful only for form components; they are ignored for other component types. 

Table 3. Instance Properties Property  |  Form only?  |  Possible values  |  Default value, if omitted   
---|---|---|---  
[Display](DISPLAY_DisplayOnly.md "Sets the component instance to display-only.") |  Y  |  True | False |  False  
[Dimension](DIMENSION.md "Determines the size and location of the form window.") |  Y  |  HorizPos, VertPos, HorizSize, VertSize |  0, 0, 0, 0   
Query |  Y  |  True | False |  False  
[Modality](MODALITY.md "Sets the form instance as modal or nonmodal.") |  Y  |  MODAL, NON-MODAL |  Determined by the component window property [Modality & Attachment](MODALITY_AND_ATTACHMENT.md "Specify the modality of a form, and whether it is attached or detached to its parent.").   
Transaction |  N  |  True | False |  False  
[InitialFocus](InitialFocus.md "Determines whether the new component instance gets focus \(the default\) or that focus initially remains with component instance that already had it. Applicable only to non-modal forms.") |  Y |  True | False |  True  
![Note icon](../images/note_icon.gif)Note: The following properties are only applicable to popup windows. For more information, see Popup Window.  
WindowType (Window Type) |  Y |  POPUP, " " |  None.   
[FieldName](FieldName.md "The field that the popup form is bound to.") |  Y  |  FieldName |  Name of current field  
Position |  Y |  TOPLEFT_DOWNLEFT | TOPLEFT_UPRIGHT | TOPRIGHT_DOWNRIGHT | TOPRIGHT_UPLEFT | BOTTOMLEFT_DOWNRIGHT | BOTTOMLEFT_UPLEFT | BOTTOMRIGHT_DOWNLEFT | BOTTOMRIGHT_UPRIGHT |  BOTTOMLEFT_DOWNRIGHT  
AutoClose ([Auto Close](AutoClose.md "Property of a popup form instance that determines what happens when it loses input focus. It may be automatically closed and the Quit or Accept trigger fired, or it may stay open and be explicitly closed.")) |  Y |  True | False |  False  
[InheritWinProps](InheritWinProps.md "Determines whether the popup window inherits the window properties that have been explicitly defined for the form.") |  Y |  True | False |  False  
  
## New Instances of Stateless Components

You are not allowed to create an instance of a component that is marked as stateless in the Signature Editor. An error is issued if you do this. For more information, see [activate](activate.md "Starts an operation on a specified component.").

## INIT and CLEANUP Operations

If the Operations trigger of the new component instance contains an operation named INIT, the operation is executed before the new instance is created. Since the new instance does not really exist at this point, the INIT operation should not perform any action that involves the new instance. For example, it should not use deleteinstance on the instance or activate for an operation contained in the instance. 

If the Operations trigger of the component instance contains an operation named CLEANUP, that operation is executed as the instance is removed (by an exit statement, by executing an ACCEPT operation, or a deleteinstance statement, and so on). Since the instance being deleted no longer exists at this point, the CLEANUP operation should not perform any action that involves its own instance. For example, it should not use deleteinstance on the instance or activate for an operation contained in the instance. 

The return values of INIT and CLEANUP have no effect on further processing. 

## Use of Functions

When referring to an instance created with newinstance, the following functions return the requested information for the current instance:

  * [$componentname](componentname.md "Return the name of the component from which the specified instance was created.")

  * [$componenttype](componenttype.md "Return the type of the specified component instance.")

  * [$instancechildren](instancechildren.md "Return a list of instances attached to an instance.")

  * [$instancename](instancename.md "Return the name of the current component instance.")

  * [$instanceparent](instanceparent.md "Return the name of the parent instance of the requested instance.")

The following functions return various modification statuses associated with the instance:

  * [$instancedb](instancedb.md "Return an indication whether data in the current instance has been retrieved from a database.")

  * [$instancedbmod](instancedbmod.md "Return the modification status of database fields in the current component instance.")

  * [$instancemod](instancemod.md "Return the modification status of data in the current component instance.")

When referring to a form created with run:

  * [$formname](formname.md "Return the name of the current form.") returns an empty string (""). 

  * [$formdb](formdb.md "Return a value that indicates whether data in the current form has been retrieved from a database."), [$formdbmod](formdbmod.md "Return the modification status of database fields in the current form."), and [$formmod](formmod.md "Return the modification status of data in the current form.") return -1. 

![Note icon](../images/note_icon.gif)Note: These functions are meaningful only in forms started with the run statement. 

## Example: Creating and Deleting Instances

In the following example, the Application Execute trigger starts a sequence of non-modal forms before allowing the user to take control of the application. When control returns to this trigger, the Proc code removes any detached instances that are still in the component pool. 

    ; trigger: Application Execute
    
    ; start the initial forms
    newinstance "form10",$1,"MODALITY=NON-MODAL"
    newinstance "form20",$2,"MODALITY=NON-MODAL"
    newinstance "form40",$3,"MODALITY=NON-MODAL"
    ; show them
    $1->EXEC()
    $2->EXEC()
    $3->EXEC()
    ; let the user play
    ; control returns to me, so clean up any detached instances
    getitem $1, $detachedinstances, 1
    while ( $status > 0 )
       deleteinstance $1
       getitem $1, $detachedinstances, 1
    endwhile

Table 4. History Version |  Change  
---|---  
9.6.01 |  Added instance properties for popup windows.  
  
**Proc**  

[activate](activate.md "Starts an operation on a specified component.")

[deleteinstance](deleteinstance.md "Deletes an instance of a component.")

**Related Information**  

[Handles](Handles2.md "A handle is a reference to an object, such as a synchronous component instance, entity, occurrence, or field. Handles can be used to call operations on the referenced object, or to pass these objects as variables and parameters.")

[Attached Component Instances](closingAttachedInstances.md "Uniface uses a two-phase close mechanism for attached component instances.")

[Component Memory Management](componentMemoryManagement.md "At runtime, component instances require memory to handle the component definition and component data. This memory is not necessarily freed when the component instance is deleted. Memory used to initially execute a component can be reused by subsequent executions of the same component, depending on the component properties Drop Component from Memory and Keep Data in Memory.")