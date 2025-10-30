[📋 Table of Contents](../toc.md)

---

# /tst

Run a component or startup shell in test mode. 

/tst ComponentName  | ApplicationName.aps

## Parameters

  * ComponentName name of a form, report, or service

  * ApplicationName.apsname of a startup shell.

## Description

Start the named component (or startup shell) in test mode. The Execute trigger of the component is started with an activate statement. For example: 

     activate "myform".EXEC

Since the component runs in the Uniface Development Environment, rather than in your own application, it maintains the behavior of the Development Environment. For example, assignment settings such as $MESSAGE_LINE and $MENU_BAR do not affect the component.

![Note icon](../images/note_icon.gif)Note:  When you use /tst, if the table associated with UOBJ.TEXT (on the path $UUU) requires logon information, you must provide that information on a path-to-connector assignment in an assignment file. The path-to-connector assignment cannot contain questions marks (?). It is not possible for /tst to display a DBMS or Network Log On form while it is starting the Uniface Development Environment. 

The following example tests the form named GENINFO: 

     /tst geninfo