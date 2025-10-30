[📋 Table of Contents](../toc.md)

---

# Restrictions on Testing Client/Server Components

When testing a Uniface form, service, or report the following restrictions apply:

  * Uniface uses the values for [$variation](variation.md "Return or set the name of the library to use for the application or component.") and [$language](language.md "Return or set the current language code.") as defined in the project default preferences for library and language.

  * Uniface clears $1 through $99 before activating the Execute trigger of a component. If the component cannot run correctly without these values, run the component in debug mode.

  * If a path to a DBMS or network is needed, you are prompted for the path. In addition, problems can occur when the Repository is using the same DBMS as the entities in the component. The Repository entities should be kept separate from user data.

  * If the [apexit](apexit.md "Ends the application session immediately.") statement is used in any Proc code while testing a component, control is returned to the operating system and not to Uniface.

  * Components that contain [perform](perform.md "Call the specified 3GL function.") instructions or that make external library calls cannot be tested.

  * To register changes to an interface definition when you test a component, you must exit the Development Environment and restart it. This is because the control blocks from the first session are not dropped.

  * You cannot test a non-modal form or tab widget from within the Uniface Development Environment. To test your non-modal forms, you can either build a special application for testing or use the /tst command line switch when running the form.

![Note icon](../images/note_icon.gif)Note: These restrictions do not apply to Uniface server pages, which have a different testing procedure.