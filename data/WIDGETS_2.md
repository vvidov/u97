[📋 Table of Contents](../toc.md)

---

# [widgets]

The [widgets] section defines the logical widgets supported by Form and Report components. It is used to map logical to physical widgets, to set default widget properties, and to define custom logical widgets..

Entries in this section have the following format:

LogicalWidget=PhysicalWidget{Properties} 

  * LogicalWidgetalpha-numeric name for a widget; maximum 16 characters and starting with a letter.

  * PhysicalWidgetname of a physical widget implemented using the Open Widget Interface (OWI). Uniface widget names begin with the letter u

  * Propertiessemi-colon separated string of property-value pairs. The maximum length is 1024 characters.

## Description

If a logical widget definition specifies a widget property value, it overrides the hard coded defaults of the physical widget, and is used as the default value for the widget in all components. Widget property values specified here can be overridden in component definitions and Proc. 

When defining your own logical widgets, observe the following guidelines: 

  * Maximum length: 16 characters 

  * Valid characters: A-Z, 0-9

  * First character must be a letter (A-Z) 

  * Uniface reserved words are not allowed 

  * Do not use widget names that begin with IDF. These are reserved for internal use. 

  * Do not use a name that is the same as a physical widgets (and do not add a custom physical widget using the same name as any existing logical widget) 

  * Avoid names starting with the letter U to prevent conflicts with Uniface objects 

## Uniface Widgets

The usys.ini for Uniface includes some definitions are used only in the Uniface Development Environment and Debugger. These must be present for these applications to work properly.

     ; Logical widgets for development environment
    NoEditBox=ueditbox(font=editfont;3d=off;dimmedbackcolor=off)
    MessageBox=ueditbox(font=editfont)
    UnifaceButton=ucmdbutton(tooltip=on;font=buttonfont;representation=uniface)
    HeaderButton=ucmdbutton(tooltip=on;font=buttonfont;representation=header)
    
    ; Logical widgets Uniface 9.7:
    ; Note: These widgets cannot be used from the Uniface development environment.
    IDFSpeedSearch=ueditbox(font=editfont;onedit=T)
    IDFTextCell=ueditbox(font=editfont)
    IDFButtonBottom=ucmdbutton(representation=Uniface;cursor=uhand;frametype=off;font=IDFButtonText;
       labelfont=IDFButtonText;backcolor=#01A7E1;backcolorselect=#97D5EC;backcolorhover=#55C1E8;
       backcolorfocus=#0084CC;forecolor=white;forecolorselect=black;vsize=80;autolabel=F;position=center;valign=center)
    IDFButtonSide=ucmdbutton(representation=Uniface;cursor=uhand;frametype=off;font=IDFButtonText;
       labelfont=IDFButtonText;backcolor=#01A7E1;backcolorselect=#97D5EC;backcolorhover=#55C1E8;
       backcolorfocus=#0084CC;forecolor=white;forecolorselect=black;vsize=80;autolabel=F;osition=top)
    IDFButtonHeader=ucmdbutton(representation=Header;cursor=uhand;halign=left;valign=center;font=label)
    IDFButtonImage=ucmdbutton(representation=Uniface;cursor=uhand;frametype=off;transparency=T)
    IDFButtonSpecial=ucmdbutton(representation=Uniface;cursor=uhand;frametype=off;font=IDFButtonText;
       labelfont=IDFButtonText;backcolor=#01A7E1;backcolorselect=#97D5EC;backcolorhover=#55C1E8;
       backcolorfocus=#0084CC;forecolor=white;forecolorselect=black;vsize=80;POSITION=CENTER)
    IDFOpenProfile=ueditbox(frame=T;font=editfont;autoselect=on;dimmedbackcolor=off;dblclk=detail;multiline=F)
    
    ; Custom widgets for development environment
    RichEdit=urichedit(font=procboxfont;maxtags=20;procbox=on)
    HtmlEdit=urichedit(font=procboxfont;procbox=on;language=html)
    HotSpot=uhotspot(cursor=on)
    UniForm=uniform
    Nav=unav(font=label)
    Gab=ugab
    UComposer=ucomposer
    
    ; Special frames
    .L=ulabel(transparency=off;labelfont=label;inheritcolors=false;anchor=false)
    .P=ucmdbutton(tooltip=on;autolabel=off)
    .C=ucheckbox(v52=on)
    .I=upicture

## Example: Changing Widget Defaults

In the following example:

  * The MonthCalendar logical name has been changed to Calendar

  * The order of the widgets has been changed. This changes the order in which widgets are listed in the Widget Type field in the Development Environment.

The EditBox is first item so it remains the default value, but the others are now displayed in alphabetical order.

     [widgets]
    ; Logical to physical widget mapping
    EditBox=ueditbox(font=editfont;autoselect=on;dimmedbackcolor=off)
    CheckBox=ucheckbox(font=label;fittotext=off)
    Calendar=umonthcalendar
    ColorBox=ucolorbox(font=editfont;frame=on;3d=on;dimmedbackcolor=off)
    ; colortype = web | system
    ColorList=ucolorlist(colortype=web;font=listfont;dimmedbackcolor=off) 
    CommandButton=ucmdbutton(tooltip=on;font=buttonfont;actoneachclick=on)
    Combobox=ucombobox(font=listfont;dimmedbackcolor=off;autoselect=on)
    DragSource=udragdrop(source=on;label=on;sourcefeedback=icon)
    DropTarget=udragdrop(target=on;label=on;targetfeedback=copy,move;targethilite=halftone)
    DropDownList=udropdownlist(font=listfont;forcefit=on;dimmedbackcolor=off;v8_printing=on)
    Egrid=egrid(font=editfont;labelfont=editfont)
    FormContainer=ucontainer
    HTML=uhtml
    Hyperlink=uhyperlink(font=HyperLabel;transparency=on)
    ListBox=ulistbox(font=listfont;dimmedbackcolor=off)
    Map=umap(font=label)
    Meter=umeter
    OleContainer=uOleContainer
    OcxContainer=uOcxContainer
    OutputBox=uoutputbox(font=monosmall)
    Picture=upicture
    Progressbar=uprogressbar(orientation=horizontal;smooth=false;range=100)
    RadioGroup=uradiogroup(font=label)
    RichEditBox=urtfeditbox(font=editfont;dimmedbackcolor=off;toolbar=font,textcolor,attribute)
    Slider=uslider
    SpinButton=uspinbutton(font=editfont;autoselect=on;dimmedbackcolor=off)
    Tree=utree
    Tab=utab
    TabEx=utabex
    ...