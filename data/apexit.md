[📋 Table of Contents](../toc.md)

---

# apexit

Ends the application session immediately. 

apexit

## Return Values

None

## Use

Allowed in form components, and in service and report components that are not self-contained.

## Description

The apexit statement ends the application session immediately. It has the same effect as pressing Control+C or Break. 

It is recommended that you use a close statement before apexit, to ensure all data is stored or updated. 

Terminating the application results in any triggers that would normally be reactivated (such as Application Execute) not being activated. 

If the component that issues the apexit statement has any child instances that were started with the newinstance (or with activate and an implicit newinstance), these instances are deleted before the application session ends. Before they are removed, any CLEANUP operation that is present is executed. 

![Note icon](../images/note_icon.gif)Note:  If this statement is executed while testing a component from within the Development Environment, the Development Environment application is terminated. This is also true when you enter quit in the debugger. 

The following example uses the apexit statement to exit an application from the Quit trigger: 

    ; trigger: Quit
    
    askmess "Do you want to leave this application?"
    if ($status = 1)
       rollback
       close
       apexit
    endif

**Related Information**  

break

done

exit

return