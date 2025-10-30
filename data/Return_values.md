[📋 Table of Contents](../toc.md)

---

# Return Values and Proc Errors

Return values from Proc modules can be accessed via the $status function. This function always contains any value given as an argument to the return or exit statement. 

For example:

     return -1
    exit -5

Using either of these statements without an argument sets $status to 0. 

## Return Values from Triggers

The return value from a trigger affects the process in which the trigger was activated. For example, if a negative value is returned by a Write trigger, the store process stops and no further Write and Delete triggers are activated. For more information, see Trigger Activation. 

When a series of _nested_ trigger activations (started, for example, with the statement retrieve, store, erase, or validate) is stopped because the Proc code has placed a negative value in $status, the $procerror function contains the error constant <UGENERR_4GL_SAYS_ERROR>. This allows you to determine if the triggers stopped with a _real_ error or with a _user-defined_ error. 

## Return Values from Statements and Functions

If an error occurs during the execution of a Proc statement or function, the function $procerror is set to a unique negative value; the function $procerrorcontext gives details about where the error occurred. 

For compatibility with versions of Uniface prior to V7.2, the function $status is also set to a negative value. However, because $status can also be set directly with Proc code, it is recommended that you use this only in combination with $procerror to determine the exact cause of an error. 

Some Proc statements and functions return a non-negative value in $status. These usually provide extra information about the result of the statement or function, for example, the number of items copied from a list. In addition, some Proc statements return data in $result. (The return values for individual statements and functions are given in the command descriptions. For more information, see [Proc: Statements](Proc_statements_IS.md "The Uniface Proc language consists of a series of Proc statements that cause Uniface to perform specified actions, such as running a form, retrieving data, locking an occurrence, calling another Proc module, and so on.") and [Proc: Functions](Proc_functions_IS.md).)

## Return Values from Operations

The operation declaration itself does not return a value. However, you can use the return statement to have the operation return a value in $status, which is used to control further processing. 

**Related Information**  

[$procerror](procerror.md "Return the reason for an error in Proc execution.")

[$status](status.md "Return or set the current condition code.")

[$result](result.md "Return the result of certain Proc statements and tree widget events.")

[operation](operation.md "Define an operation that will be executed on the server.")