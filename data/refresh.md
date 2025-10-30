[📋 Table of Contents](../toc.md)

---

# refresh

Redraw the screen. 

refresh

## Return Values

None

## Use

Allowed in form components (and in service, session service, entity service, and report components that are not self-contained). 

## Description

The refresh statement causes Uniface to repaint the current form. The principle use is after a spawn statement to clean up the screen. This statement has the same effect as the user using the structure editor function ^REFRESH. 

![Note icon](../images/note_icon.gif)Note:  This function has no effect when running your application under a GUI. 

The following example under OpenVMS uses the spawn statement to list all the directories, then uses refresh to redraw the screen: 

    ; trigger: Detail
    
    spawn "dir *.dir"
    askmess "Press space bar to return."," ",-1
    refresh

**Related Information**  

spawn