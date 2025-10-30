[📋 Table of Contents](../toc.md)

---

# Testing Desktop Application Components

To test a client/server component:

  1. If necessary, specify the test mode preferences. Choose Utilities ► Preferences ► Test mode.

For information about the available settings, press F1.

  2. To start testing, do one of the following: 

     * In the Start Page, select a shortcut, right-click and choose Test or Test with Debug File

     * In the Component Editor or Component Integration Editor, choose File ► Test (orFile ► Test with Debug).

  3. If prompted, click Yes or No  to recompile before testing. 

The prompt appears if the component definition has been modified since its last compilation.

  4. If necessary, specify an alternative command line when prompted to do so in the Test Dialog. 

The Test Dialog is shown if the [Show Testing Dialog](Show_Testing_Dialog.md "Have Uniface display a dialog box for command line parameters before starting the separate development or runtime environment.") setting is selected.

When you test a component, any DBMS that you are using is accessed in the same way as in a production environment. Data can be retrieved, stored, and erased.

  5. To test non-modal forms, do one of the following:

     * Set the test mode to start a separate Development or Runtime Environment.

     * Use the /tst command line switch when running the form.

     * Build a special application for testing.

**Subtopics**

  * [Specifying Testing Preferences](Specify_test_mode_preferences_for_components.md)  

  * [Restrictions on Testing Client/Server Components](RESTRICTIONS_WHEN_TESTING_A_COMPONENT.md)