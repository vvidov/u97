[📋 Table of Contents](../toc.md)

---

# $instancechildren

Return a list of instances attached to an instance. 

$instancechildren{(InstName)} 

## Parameters

InstNamecomponent instance name; optional; can be a literal name, string, variable, function, parameter, or indirect reference to a field containing the name. If omitted, the current instance (started with newinstance or activate) is used. 

## Return Values

  * List of the child instances attached to the specified instance. The list includes instances that are running remotely; it does not include forms that were started with the run statement. 

  * Empty string ("") in the following cases: 

    * InstName has no child instances. 

    * InstName was omitted and the current instance is a form started with run. 

    * No instance named InstName can be found in the component pool. 

    * InstName is not correct; that is, the field or variable is not found or the string is not a valid instance name. 

## Use

Allowed in all Uniface component types.

## Description

An instance is attached to InstName if one of these statements is true: 

  * It was created by a newinstance/attached statement. 

  * It was created by a newinstance statement (or by an activate statement that did an implicit newinstance) and the Modality & Attachment property is set to Non-Modal, Attached. 

The list returned by $instancechildren can be manipulated with Proc statements such as getitem, getlistitems, and so on. 

## Example: Assigning Child Instances to a ValRep List

The following example fills the field LISTBOX with a list of the child instances of the current instance: 

    $valrep(LISTBOX) = $instancechildren

**Related Information**  

newinstance

run

[$detachedinstances](detachedinstances.md "Return a list of detached instances.")

$instanceparent