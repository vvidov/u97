[📋 Table of Contents](../toc.md)

---

# uinstopn

Get a handle to an existing component instance 

long uinstopn (UHACT hEnv, UCHAR* instName, UHACT* phInst);

## Parameters

hEnvThe environment handle as returned by uecreate or ueopen

instNameThe name of the existing instance of which we want the handle

phInst(Output) The instance handle

## Return Values

See [Call-In API Return Codes](Call_in_API_return_codes_Intro.md "Codes that can possibly be returned by functions from the 3GL call-in API are consistent with the values returned by the Proc function $procerror, unless noted otherwise.")

## Use

Library ucall

## Description

uinstopn can be used to get a handle to an existing instance.

In Uniface V7, every instance could be uniquely identified by its name. So it was always possible to use uinstopn to get a handle to any instance. However, in Uniface V8, instance names are no longer globally unique. For example, the instance name on the client might or might not match the instance name on the server. So it is not always possible to know the real name of a given instance. 

![Note icon](../images/note_icon.gif)Note: Therefore, uinstopn is _deprecated_. If you need a handle to an existing instance, you should have the 4GL pass this handle to your 3GL code as a handle parameter. You can then directly use that handle to activate operations in that instance. For more information, see [Handles](Handles2.md "A handle is a reference to an object, such as a synchronous component instance, entity, occurrence, or field. Handles can be used to call operations on the referenced object, or to pass these objects as variables and parameters.")..

**Related Information**  

[uinstnew](uinstnew.md "Create a new instance of a Uniface 4GL component.")