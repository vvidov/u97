[📋 Table of Contents](../toc.md)

---

# exit

Exits the current component instance and return to the previous or specified instance. 

exit {Expression}{, InstName} 

## Parameters

  * Expressionexpression that results in a number. Uniface evaluates the expression, converts it to an integer if necessary, and places the result in $status. The simplest form of Expression is a constant. To improve readability, parentheses (()) are often included as a part of Expression. 

  * InstNamestring, or field (or indirect reference to a field), variable, or function that evaluates to a string containing the name of the target component instance. If InstanceName is longer than 32 characters, it is truncated to that length. Trailing blanks are removed. 

If InstanceName is present, it must be an instance in the component pool that the user would return to at some point if the exit statement had not been used. Uniface returns to the named instance; intervening instances are closed. (Any assignments for renaming components are not considered by exit.) 

## Return Values

The result of evaluating Expression is placed in $status. If Expression is omitted, $status defaults to 0. In either case, $procerror is 0. 

## Use

exit {Expression} is allowed in all components. 

exit {Expression}{, InstName} is allowed in all components except self-contained service and report components. 

## Description

The exit statement immediately exits the current component and returns to the previous component or to the InstanceName specified. It overrides the normal processing of events by the structure editor. Any outstanding data validation is not performed and triggers that would otherwise be executed are not activated. In addition, the Form Loses Focus trigger is not activated. 

For example, an exit statement in the Quit trigger of a component does not cause the Execute trigger of the component to be reactivated. If you want the Execute trigger to be reactivated (for example, to execute any statements after the edit statement in the Execute trigger), you should use a return statement instead of exit. 

## deleteinstance and exit 

If the current component is a local component instance (started with activate), an implicit deleteinstance is executed after the exit to remove the instance. 

If the component instance is a remote synchronous service, it is deleted on both the server and the client. However, it is strongly recommended that you use the return statement and have the client perform an explicit deleteinstance, rather than to rely on the implicit behavior of exit.

![Note icon](../images/note_icon.gif)Note: If the component instance is a remote _asynchronous_ service, it is deleted on the server onlythe client is _not_ informed of the deletion. For that reason, the exit statement is not allowed in a remote asynchronous service. Instead, you should perform an explicit deleteinstance on the client side.

Before the current instance exits, any child instances attached to it are removed. In each of the attached instances that contains an operation named CLEANUP, that operation is executed before the instance is removed. If the current instance (the one that issued the exit statement) contains an operation named CLEANUP, that operation is performed before the component is removed. 

## Exiting to a Named Instance

Exiting to a named component instance bypasses any triggers that would ordinarily be executed in the current instance, as well as in any intervening instances. In each instance that is exited, if it contains an operation named CLEANUP, that operation is executed before the instance is removed. 

Exiting to a named component instance is generally used to skip quickly back to a specific instance. Trying to exit to an instance that is not in the component pool or that is not a parent of the current instance is a logical error in the application. In this case, the InstanceName argument is ignored and the current instance exits normally, as if the InstanceName argument were not present. 

The following example returns to the previous component: 

    ; trigger: Accept
    
    $1 = CUSTNAME
    exit (1)

The following example returns to the form MAINMENU, if the user enters Y: 

    ; trigger: Quit
    
    askmess "Return to Main Menu?"
    if ($status = 1) ;if answer is "Y"
        exit (0), "MAINMENU"
    else
        return (-1)
    endif

**Related Information**  

[Component Memory Management](componentMemoryManagement.md "At runtime, component instances require memory to handle the component definition and component data. This memory is not necessarily freed when the component instance is deleted. Memory used to initially execute a component can be reused by subsequent executions of the same component, depending on the component properties Drop Component from Memory and Keep Data in Memory.")

[apexit](apexit.md "Ends the application session immediately.")

[break](break.md "Unconditionally exit a loop initiated by for, forentity, forlist, repeat, or while, .")

[done](done.md "Exit from the Proc module without changing $status.")

[end](end.md "Marks the end of a Proc module, operation, or trigger.")

[deleteinstance](deleteinstance.md "Deletes an instance of a component.")

return