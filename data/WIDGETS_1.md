[📋 Table of Contents](../toc.md)

---

# [WIDGETS]

The [WIDGETS] section specifies logical to physical widget mappings in character mode.

LogicalName {=} PhysicalName

## Arguments

  * LogicalName is the logical widget name as used in Uniface.

  * PhysicalName is the name of the physical widget.

## Description

Default settings for character mode are contained in the file USYSADM:usyschr.asn

The following example assignment file maps logical widgets to physical widgets as they are defined in the file usysadm:usyschr.asn:

    [WIDGETS]
    EditBox=ueditbox
    CheckBox=ucheckbox
    RadioGroup=uradiogroup
    DropDownList=udropdownlist
    ListBox=ulistbox
    CommandButton=ucmdbutton

The following example assignment file includes the file usysadm:usyschr.asn:

    ; Some assignment file
    #file usysadm:usyschr.asn

**Related Information**  

[Assignment Settings](Assignments.md "An assignment setting is a setting or definition in an assignment file that determines one aspect of the behavior or environment of a Uniface application. Assignment settings can specify the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior.")