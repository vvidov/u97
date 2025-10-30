[📋 Table of Contents](../toc.md)

---

# Attach

Defines the component behavior for a contained DSP instance after it is attached to a parent DSP.

operation Attach

{scopeBlock}

{variablesBlock}

Your code here ...

{end}

## Return Values

## Use

Dynamic Server Pages only.

## Description

The Attach operation is useful for refreshing the contents of the child DSP before it is displayed. For example, you can set the default data values, issue a message, or apply styles. 

A DSP that is contained in another DSP by means of the DspContainer widget is attached to the parent DSP when the component instance name is assigned to the DspContainer field. If the DSP component instance is already available on the browser and the Attach operation is defined, the Attach operation is fired instead of the Execute trigger. 

Following this, the attached component is displayed, and the Attach trigger is executed.

The Attach operation can only be implemented in the Operations trigger of a contained DSP component. 

![Note icon](../images/note_icon.gif)Note: Although you can define scope and variables in an Attach operation, you cannot define parameters. 

    operation attach
      partner web
      FIELD1 = "This is the %%$componentname%%% component, with instance name %%$instancename%%%"
    end

**Related Information**  

DspContainer