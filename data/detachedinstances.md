[📋 Table of Contents](../toc.md)

---

# $detachedinstances

Return a list of detached instances. 

$detachedinstances

## Return Values

  * List of all instances that are not attached to another instance. 

  * For a remote component (that is, a service or report running on a server), returns the list of detached instances running on that server; it does not return the list from the client. 

## Use

Allowed in form, service, session service, entity service, and report components. 

## Description

Instances that are not attached to another instance can either be explicitly or implicitly detached: 

An explicitly detached instance is one that is started by newinstance without the /attached switch and that has the Modality & Attachment property set to Non-Modal, Detached. Each detached instance can be considered a child of the application screen. 

An implicitly detached instance is one that is defined as attached but has been created by Uniface as detached. This is true in the following cases: 

  * The first form is always instantiated detached even when it is activated by the application. 

  * The first service which is activated on the server is always instantiated detached even when it is defined as attached. This is because there is nothing to which it can be attached while its parent is on the client. 

## Example: Building a List of Detached Instances

$detachedinstances can be used to build a ValRep list, as the following example demonstrates: 

    ; Detail trigger of a command button MORE_INFO
    ; FORMLIST is a drop-down list
    ; Note that the list produced by $detachedinstances could
    ; be processed with getlistitems and putlistitems
    ; to associate form names with representations meaningful
    ; to the end user.
    
    if ($1 = "")
       $1 = 1
    endif
    newinstance "DETAILS", "DETAILS%%$1%%%"
    $valrep("FORMLIST.CONTROLS") = $detachedinstances
    activate "DETAILS%%$1%%%"
    $1 = $1 + 1

**Related Information**  

newinstance

$instancechildren

$instanceparent