[📋 Table of Contents](../toc.md)

---

# Activating Operations Using Handles

After obtaining the handle of an object, you can activate the object's exposed operations using the handle operator (->). The return value of an operation that has been activated using a handle is returned inline.

Use the following syntax: 

Handle->Operation({Parameter 1{, ... ,Parameter n}})

For more information, see Access Operators.

## Example: Activating Operations

Some examples of invoking an operation on a handle: 

  * vDetailForm->exec($collhandle("myEntityCollection"))

The operation exec($collhandle("myEntityCollection")) is invoked on the handle vDetailForm

  * $vCollection$->getCurrent($vOccurrence$)

The operation getCurrent($vOccurrence$) is invoked on the handle $vCollection$

  * $vOccurrence$->setName(accname.accdt)

The operation setName(accname.accdt) is invoked on the handle $vOccurrence$

  * $collhandle("MyEntity")->clear()

The clear() operation is invoked on the entity collection using the handle value returned by $collhandle("MyEntity").

## Capturing Operation Return Values

When an operation is activated using a handle, the return value is returned inline, making it possible to capture an operation's return value. For example, in the following instruction the variable vReturn is used to capture the value returned by myOperation:

     vReturn = myHandle->myOperation(vParam)

If the operation was successful, vReturn contains the return value and $status is set to 0. 

If an error occurred in calling the operation (the operation could not be found or an incorrect parameter was supplied), vReturn contains the error code and $status is not set.

If you don't redirect the handle's return value, it is placed in $status. 

![Caution icon](../images/caution_icon.jpg)Caution:

Although you can explicitly assign the operations result to $status, this is not recommended because it resets the value of $procerror to 0.

## Example: Return Values

The following code examples demonstrate how return values are treated when activating operations using handles. In these examples:

  * The operation setPosition returns a value of 5.

  * The operation setPos does not exist.

  * The value of $status is explicitly set to -99 prior to each activation.

  1. Activate setPosition, but do not capture the return value:
         
         $status = -99
         vHandle->setPosition(vStr)
         
         ; Result: $status = 5
         ; The return value is placed in $status

  2. Activate setPosition and assign return value to vReturn:
         
         $status = -99
         vReturn= vHandle->setPosition(vStr)
         
         ; Result: vReturn = 5, $status = 0
         ; The return value is places in vReturn and $status is reset to indicate success

  3. Activate setPos, but do not capture the return value:
         
         $status = -99
         vHandle->setPos(vStr)
         
         ; Result: $status = -1
         ; An error is returned, which is placed in $status, overriding the value -99

  4. Activate setPos, and assign the return value to vReturn:
         
         $status = -99
         vReturn= vHandle->setPos(vStr)
         
         ; Result: vReturn = -1, $status = -99
         ; The error is cpatured in vReturn and the value of $status remains unchanged

**Related Information**  

Access Operators

Passing Handles as Variables and Parameters