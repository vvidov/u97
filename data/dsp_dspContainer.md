[📋 Table of Contents](../toc.md)

---

# DspContainer

The DspContainer DSP widget provides a mechanism for embedding multiple DSPs in a Web page. 

Attribute  |  Value  
---|---  
Logical Widget Name  |  DspContainer  
Physical Widget Name |  DspContainer  
Standard Triggers |   
Extended Triggers |  OnChangeexecuted by the browser when a new DSP instance is assigned to the field. It is not fired when Proc is used to assign a new DSP instance to the field.  
  
## Description

The DspContainer allows you to implement your web page using multiple DSP components. This enables you to:

  * Isolate and limit the data that needs to be updated in a web page. For example, while one DSP is being updated, the rest of the page remains the same and the user can continue with other activities. 

  * Control page loading by adding or changing components in your page dynamically. For example, you can postpone loading components that are initially not visible. This is called on-demand or delayed loading, and increases the response of the initial page loading. 

  * Build tab constructions, in which each tab page is a DSP component that is loaded into a DspContainer field, or each tab is a different instance of the same DSP. 

  * Show multiple instances of the same component in a single web page. 

  * Define the same entity more than once in a web page. 

You need to define one DSP that acts as the master component. It can have one or more fields that are defined as DspContainers. 

The value of a DspContainer field is mapped to the instance name of a DSP component. Assigning the instance name to the field attaches the instance to the DspContainer and displays the layout of the instance inside the DspContainer. The DspContainer automatically instantiates the contained DSP component if this is not yet done. 

The other component becomes a child of the first DSP. At runtime, the layout of the child component is displayed at the location of the DspContainer field in the layout of the parent. 

The componentname widget property specifies the DSP component to instantiate. If the componentname is not defined, the instance name is used as component name. 

## Assigning a DSP to the DspContainer

  1. In a DSP component that will be used as the parent or master DSP, create a field and select DspContainer as the Widget Type. 

  2. Assign the instance name of another DSP component to this field's value. You can do this in the Initial Value field or in Proc, for example in the Execute trigger.

  3. If you intend to assign different instances of the same DSP to the field, set the componentname property to the DSP component name and assign an instance name to the field value. 

## Instantiating, Attaching, and Detaching the DSP Instance

When DSP component instance name is assigned to the DspContainer:

  * If the instance does not yet exist, it is instantiated and its Execute trigger is fired. The Execute trigger is responsible for returning a layout, web definitions, and data, just as it does for normal DSP components. 

  * If the instance is already available on the browser, and it has an Attach operation defined, the Attach operation is executed (instead of the Execute trigger). If no attach operation is implemented, the Execute trigger is fired. 

  * If an instance is already attached to the DspContainer, it is detached and replaced by the new DSP component instance. If the old DSP component instance has the Detach operation defined, it is executed. The old DSP component instance is then no longer attached to any DspContainer and therefore not visible. To make it visible again, simply assign it to a DspContainer field. 

  * If a DSP component instance is moved from one DspContainer to another, its original DspContainer fires its OnChange trigger because it no longer contains a DSP component instance and its field value will be empty. 

Only attached DSP component instances are visible. 

The Attach and Detach operations are predefined operations that you can optionally implement in the contained DSP to perform desired actions such as refreshing the data when the instance is attached, or issuing a message about unsaved data when it is detached. For more information, see [Attach](attach_1.md "Defines the component behavior for a contained DSP instance after it is attached to a parent DSP.") and [Detach](detach.md "Defines the component behavior when a contained DSP component instance is detached from the parent DSP.").

## Layout

The location of the DspContainer widget in the layout determines where the layout of the contained DSP component instance will be shown in the web page. If the contained DSP has a header, it is removed when the contained DSP is displayed in the master DSP. Only the _content_ within the <body> tags is usedattributes set on the <body> tag are also removed.

The layout of both components (the parent and child) is handled by merging the HTML; no IFRAMES are used. This means that style properties defined in the layout of the parent are also inherited by the layout of the child. 

Any link elements included in the layout of a contained DSP will be included in the whole page at runtime. If this link is to a CSS style sheet, all styles defined in the CSS are applied to the whole page, not just to the contained DSP. 

## Widget Properties

The DSP container widget supports the specified HTML attribute and style properties. For more information, see [Widget Properties for Dynamic Server Pages](dspWidgetProperties.md "DSP widget properties control the appearance of the Entity, Occurrence, and Field objects in the browser. Most are style-related properties that are converted to HTML attributes.").

It also supports the Uniface Component Name (componentname) property. For more information, see [Component Name](dsp_ComponentName.md "Name of a DSP component to embed in another DSP.").